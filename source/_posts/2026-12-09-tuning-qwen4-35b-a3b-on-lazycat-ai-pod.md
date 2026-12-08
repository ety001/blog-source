---
author: ety001
title: 懒猫算力仓x2 上调优 Qwen4-35B-A3B 实录：从 earlyoom 强杀到 mmap 页缓存博弈
date: 2026-12-09 02:55:00
layout: post
tags:
- AI
- LLM
- Agent
- pi
- 性能调优
- 经验
---

# 引子

最近我在[懒猫算力仓x2](https://lazycat.cloud/ai-pod)（NVIDIA Jetson AGX Orin，64GB 统一内存，系统可用约 61 GiB）上把主力本地模型换成了 `Qwen4-35B-A3B`（Q4_K_M 主模型 32G + 视觉 mmproj 861M + MTP 草稿 1021M，合计约 33.9 GiB），通过 `Magpie` 中转代理接入 `pi coding agent`，用来跑日常的全栈编码会话。

过去几天经历了一次完整的调优周期：从最初 `0.1.0` 运行时开 256K 上下文被 `earlyoom` 半路杀掉，到摸清三层参数链和思考控制机制，再到今天升级 `v0.1.3`（Orin 运行时 `0.3.0`）后围绕 **128K vs 256K** 与 `mmap` 页缓存做了一轮实测博弈——最终在「64GB 统一内存」和「57+ tok/s 满速推理」之间找到了清晰的甜点边界。

这篇文章把整套踩坑过程、实测数据、内存账以及三层联调公式整理出来，供同样在边缘设备上跑本地 Coding Agent 的朋友参考。

---

# 一、整体链路与第一版基准（v0.1.0）

整条调用链由三层组成：

```text
pi coding agent（本地开发机）
  → Magpie 代理网关（仅做协议转发与模型目录暴露）
  → 懒猫算力仓x2：定制版 llama-server（--kv-unified + --spec-type draft-mtp）
```

刚切到 `llama-server`（`0.1.0`）栈时，先用两段总计两百多轮的真实编码会话摸了一遍基准：

- **速度与缓存**：Prefill 稳定在 **872–971 tok/s**，开启 MTP 投机解码后暖轮 Decode **37.7–46.3 tok/s**，服务端前缀缓存命中率高达 **99.1%**，没有出现以前用其他推理栈时的缓存冻结平台期。
- **瓶颈在哪**：每轮等待时间里大约 **87% 花在 Decode**，而思考输出（`<think>`）占了总输出 token 数的 **67%–68%**，并且历史思考会按接近 1:1 的比例回灌进后续上下文。

跑通功能之后，紧接着就撞上了稳定性问题。

---

# 二、第一道坑：256K 上下文触发 `earlyoom` 强杀

在 `0.1.0` 版本里，我一开始把算力仓上下文开到了 **256K（`-c 262144 -np 2 --kv-unified`）**。结果在一次长编码会话跑得正顺时，客户端突然报错 `server is shutting down`，上下文和服务端前缀缓存瞬间清空。

上算力仓查系统日志，时间精确到秒对上了：`lzc-earlyoom` 在检测到 `MemAvailable` 跌破 **5.21%（约 3.28 GiB）** 时，给 `llama-server`（当时常驻 RSS 高达 **~57 GiB**）发了 `SIGTERM`。

### 算清统一内存账

Jetson Orin 是统一内存架构，GPU/CUDA 侧分配全算进系统内存：

1. **权重常驻**：主模型 + mmproj + MTP 草稿 ≈ **33.9 GiB**。
2. **空白闲余量**：在 `0.1.0` 下开 `-c 262144` 时，空闲 `MemAvailable` 只剩约 **8.7 GiB**。
3. **长生成瞬时尖峰**：KV cache 按需增长加上解码缓冲，会带来约 **5.5 GiB** 的瞬时波动——8.7G 减 5.5G 直接压穿了 3.28G 的 `earlyoom` 红线。

把上下文降到 176K（`-c 180224`）做对照测试后，`MemAvailable` 回升到了 15.5 GiB 左右，由此实测出该模型 KV cache 真实增量大约是 **~83 KiB/token**。另外也顺便验证了一件事：启用 `--kv-unified` 后，`-c` 是统一 KV 池的容量，**不会**因为 `-np 2` 就翻倍占内存，因此没必要硬降成 `-np 1`。

为了给 `earlyoom` 红线留足 3~4 倍余量，当时先把上下文收紧到了 **128K（`-c 131072`）**，空闲可用内存回到约 `19 GiB`（长跑十余小时后仍有约 `14 GiB`），服务彻底稳住。

---

# 三、第二道坑：三层参数链与思考档位的暗礁

算力仓侧改完 `-c` 之后，踩出了第二个隐蔽坑：**三层上下文口径如果不一起改，客户端的行为会静默漂移**。

### 1. 三层参数链必须同步

`pi coding agent` 连接 `Magpie` 时读取的是本地静态配置文件 `~/.pi/agent/models.json` 和 `settings.json`，自动压缩的触发公式是：

$$\text{压缩触发阈值} = \text{contextWindow} - \text{reserveTokens}$$

并且存在一个硬底线：**`reserveTokens` 必须大于等于模型的单次输出上限 `maxTokens`**（这里设为 `32768`），否则满额回复会直接顶穿上下文窗口。

如果服务端把 `-c` 从 256K 降到 128K，而客户端忘记重算 `reserveTokens`：
- 沿用旧的 `reserveTokens: 112144`，压缩阈值会静默跌到六万多，导致对话动不动提前压缩；
- 反过来，如果客户端窗口写得比算力仓 `-c` 大，对话还没压缩就会先撞上 `llama-server` 的 `context overflow` 直接中断轮次。

在 128K 配置下，三层对齐的最终口径是：
- **算力仓 Web UI**：`128K`（`-c 131072`）
- **Magpie**：模型元数据上下文 `128000`
- **`pi` 客户端（所有使用机器同步）**：`contextWindow: 131072`、`maxTokens: 32768`、`reserveTokens: 35072`、`keepRecentTokens: 12000` → **压缩阈值 = 96,000**

### 2. 思考预算 vs `reasoning_effort`

在长会话日志里我们还观察到极端单轮「思考爆炸」：一轮只为了读个 CSS 文件，模型却生成了 2.7 万字符（约 7.6K tokens）的 `<think>` 内容。排查后发现：

- **Token 级预算（`thinkingBudgets`）在这条链路不生效**：服务端当前没有实现硬封顶，且 `usage` 里也不单独上报 `reasoning_tokens`（一直为 0）。
- **真正全链路生效的是 `reasoning_effort`**：通过查服务端 `/props` 的模板能力声明，发现当前 Qwen4 模板**只接受 `low` / `high` / `xhigh`**，而显式拒绝 `minimal` / `medium` / `max`。
- 反映在 `pi` 配置里就是：`thinkingLevelMap.medium` 如果设为 `null`，切到 `medium` 档其实不会降档；要真省时间，可以把 `medium` 映射成 `"low"`，或者直接按任务阶段切换 `low` / `high`。

---

# 四、升级 v0.1.3（运行时 0.3.0）：128K 与 256K 的 `mmap` 页缓存博弈

很快算力仓推送了 `Qwen4-35B-A3B v0.1.3`（AGX Orin 运行时 `0.3.0`），核心改动非常对症：
- 默认启用 `--load-mode mmap -lzm on --cache-ram 1024 --spec-draft-n-ubatch 256`；
- 升级无损 SM87 CUDA 内核 + 分块 QSA 计算缓冲 + MTP 动态 FR-Spec，原生上下文解锁到 512K。

我立刻升级并做了两轮实测，结果非常有意思。

### 1. 128K（`-c 131072`）下的表现：内存翻倍余量 + 57+ tok/s

升级到 `0.3.0` 后，先维持 128K 测了一组数据：

- **内存状态**：刚启动完 `MemAvailable` 直接跃升到 **32 GiB**（`used 29 GiB`、`buff/cache 20 GiB`），热身几轮后稳定在 **`29–30 GiB` 可用**（`used 31 GiB`、`buff/cache 21 GiB`），相比 `0.1.0` 的 `14–19 GiB` 宽裕了太多。
- **首轮冷启动陷阱**：因为开启了 `--load-mode mmap`，模型权重不会在启动时一股脑锁进内存，而是按需页错误（page-in）加载。**容器刚起好后的第 1 轮推理实测只有 `18.7 tok/s`**；但从第 2、第 3 轮开始，页缓存一旦热起来，单流 Decode 立刻稳在 **`57.0–57.9 tok/s`**（MTP 投机解码接收率约 61.5%–62.1%）。

### 2. 重新冲击 256K（`-c 262144`）：不 OOM 了，但为什么掉速？

看到 128K 下 `MemAvailable` 多出近一倍，我自然想把上下文重新拉回 256K，并同步把 Magpie 改到 `256000`、`pi` 改成 `contextWindow: 256000` + `reserveTokens: 76000`（180K 压缩阈值）。

确实不再触发 `earlyoom` 了——256K 空闲 `MemAvailable` 还有 `27 GiB`，热身后也还有 `23 GiB`。**但一跑实测，速度断崖下跌：**

- 首轮冷加载甚至触发 60 秒超时 / 跌到 `3.06 tok/s`；
- 暖态后连续多轮 128-token 生成，Decode 只有 **`22.8–26.1 tok/s`**（甚至同一组测试里先跑一轮也只到 `12.1 tok/s`，紧接着复测才到 `37.4 tok/s`），完全回不到 57+ tok/s。

查了一下 `/proc/meminfo` 和 `/proc/vmstat`，根因一目了然：

| 配置档位 | 非缓存 `used` 内存 | `buff/cache`（页缓存） | 物理内存余量 vs 32G 主模型 | 暖轮单流实测 Decode |
|---|---:|---:|---|---:|
| **128K (`-c 131072`)** | ~31 GiB | ~21 GiB（另 `free 9 GiB`） | 足够兜住 32G 活跃权重 | **54.2–57.9 tok/s** |
| **256K (`-c 262144`)** | ~38 GiB | ~21 GiB（`free` 仅 2.4 GiB） | `38 + 32 = 70 GiB > 61 GiB`，差 ~9G | **22.8–26.1 tok/s** |

这就是统一内存设备上 `mmap` 的代价：
- **`earlyoom` 看的是 `MemAvailable`（包含可回收的 `buff/cache`）**，所以 `23 GiB` 不会触发杀进程；
- **但推理速度看的是 `物理内存总量 - used` 能不能装得下 32G 的主模型文件**。在 256K 下，CUDA 侧与 KV 缓冲区把 `used` 顶到 38 GiB 后，页缓存最多只留得住约 21 GiB 权重；而 MoE 模型（35B-A3B）每次生成都会激活不同专家分片，导致内核几乎每轮都在从 SSD 重新 `page-in` 权重（实测每 128 tokens 盘读增长 10~14 MB），生生把算力卡死在磁盘 I/O 上。

### 3. 顺手验证两个常见疑问

1. **开 `high` 思考会让单 token 吐字掉速吗？**
   不会。同题实测 `low` vs `high`，两者走的完全是同一套权重与内核，只是系统提示词里多了一句 `Reasoning effort is set to low/high.`；`high` 只是输出思考 token 更多导致总墙钟时间变长，本身不降 `tok/s`。真正导致掉速的是 256K 挤压了 `mmap` 页缓存。
2. **折中开 192K（`196608`）行不行？**
   按 128K 与 256K 实测插值估算，192K 初始状态 `used` 大约在 `34–35 GiB`，浅上下文时速度会明显好于 256K；但随着对话推进，KV cache 按 `~83 KiB/token` 涨到十几万 token 时，后半段同样会逼近页缓存上限并开始掉速，且 192K 下最大安全压缩阈值也只能设到 150K–160K。

---

# 五、最终拍板与调优清单

权衡之后，我还是把**算力仓 UI（`-c 131072`）、Magpie（`128000`）和全部本地 `pi` 客户端（`contextWindow: 131072`, `reserveTokens: 35072`, 压缩阈值 `96,000`）统一稳定回 128K**。切回后热身两轮，单流 Decode 立刻恢复到 54+ tok/s 档位，`MemAvailable` 稳稳停在 29 GiB。

如果你也在 64GB 统一内存的边缘设备上部署类似的大 MoE 模型配合 Coding Agent，这几条经验可以直接复用：

1. **防 OOM 看 `MemAvailable`，防掉速看 `61G - used`**：开了 `--load-mode mmap` 之后，内存不够不会先挂，而是先「悄无声息地变慢」。保证空闲加页缓存空间装得下主模型 GGUF，才能稳住标称 TPS。
2. **容器重启后先预热 1~2 轮**：`mmap` 模式下首次推理要按需加载权重，速度只有十几 tok/s 是正常现象，别急着怀疑内核退化，连发一两条短请求拉进页缓存再测。
3. **三层窗口口径一定要配平**：推理引擎 `-c`、中转网关元数据、Agent 本地 `contextWindow` 与 `reserveTokens`（须 `>= maxTokens`）必须同步调整。
4. **摸清服务端的 `reasoning_effort` 白名单**：不同运行时模板支持的档位不一样，先打 `/props` 确认支持列表，再映射客户端的思考快捷键，避免切了档却没生效。
