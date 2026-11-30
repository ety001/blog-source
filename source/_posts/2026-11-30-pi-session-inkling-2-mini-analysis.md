---
author: ety001
title: 用懒猫算力仓x2跑完 15.6 小时编码会话后，我把 4MB 日志拆了一遍
date: 2026-11-30 21:40:00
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

最近我在[懒猫算力仓x2](https://lazycat.cloud/ai-pod)上部署了 `Inkling 2 Mini Uncensored`，通过自建中转代理（Magpie）接入 `pi coding agent`，干了一整天真实的全栈开发活——给我的自托管音乐播放器项目 MultiTune 补齐 MCP 服务能力并发布 `v0.0.11`。

先说让人意外的结论：**这个本地模型的工程交付质量相当稳**。

在长达 15.6 小时的单条会话里，它端到端完成了：
- MCP 架构设计与 24 个工具实现（含单测、HTTP 冒烟测试、两轮自审修复，合并 PR #34）；
- 新增「播放模式按歌单记忆」功能（含数据库迁移、完整版与车机版前端同步、弹层透明背景样式修复，合并 PR #35）；
- 懒猫微服网关 `public_path` 放行、文件浏览权限对齐、MCP Provider / Skill 打包适配；
- 更新 README 与 CHANGELOG、打 `v0.0.11` tag 发 GitHub Release、构建 LPK 包并完成真机部署与分发。

全程没有发生致命跑偏，也没有不可恢复的误操作。

但体验上有一个绕不开的痛点：**慢**。整场会话光等模型响应就花了 **322.8 分钟（约 5.4 小时）**，累计消耗 **1.13 亿 input tokens**，中途触发了 **5 次耗时 5~7 分钟的上下文压缩**。

为了搞清楚时间究竟烧在了哪里、到底是模型慢还是我的 Agent 用法有问题，我把这次会话生成的 4.0 MB JSONL 日志（1,405 行）完整解析了一遍。结果发现：**至少一半以上的耗时根本不是模型能力上限导致的，而是框架配置、思考机制与工作流习惯叠加出来的系统性浪费。**

如果你也在用本地算力/边缘设备跑 Coding Agent，这份日志解剖里的数字和优化方案应该可以直接抄作业。

---

# 一、全景数据：5.4 小时都花在哪了？

先看这场 15.63 小时会话的核心指标：

| 维度 | 实测数据 | 关键信号 |
|---|---|---|
| 对话规模 | 28 条用户消息 / 698 轮模型响应 / 667 次工具调用 | 5 个完全独立的大阶段塞进了同一个会话 |
| LLM 等待耗时 | 合计 **322.8 分钟**（691 次有效响应） | 单轮中位 12.6s，P90 **64.4s**，P99 **278.0s**，最慢单轮 **454.4s（7.5 分钟）** |
| Token 消耗 | Input **1.13 亿** / Output **43.9 万** / Reasoning **24.2 万** | **第 1 轮还没读代码就占了 40,196 input tokens**；思考占总输出 **55.3%** |
| 上下文压缩 | **5 次**（均在 239k–246k 触发） | 单次压缩 **5.2~7.1 分钟** + 压缩后首轮重 prefill **1.5~3 分钟**，纯损耗 **~38 分钟** |
| 工具分布 | `bash`: **664**（99.55%）、`read`: 2、`write`: 1、`edit`: **0** | **100% 单工具串行**（0 并行），但 `bash` 报错率仅 **2.9%** |
| Cache 统计 | `cacheRead = 0`（698/698 轮） | 160k–240k 短输出轮中位 4.8–6.0s，说明后端实际命中了前缀 KV Cache，但中间层未透传统计 |

另外一组非常能说明本地推理硬件特性的数据，是**解码速度随上下文长度的衰减曲线**（统计所有输出 ≥300 tokens 的轮次）：

| 上下文区间（Input Tokens） | 解码速度中位数 | 最高速度 |
|---|---:|---:|
| 80k – 120k | **27.2 tok/s** | **50.9 tok/s** |
| 120k – 160k | **24.2 tok/s** | 41.0 tok/s |
| 160k – 200k | **21.1 tok/s** | 38.4 tok/s |
| 200k – 240k | **18.0 tok/s** | 36.2 tok/s |

结论很直观：在[懒猫算力仓x2](https://lazycat.cloud/ai-pod)上，上下文一旦超过 160k，KV Cache 读写压力会让解码速度直接腰斩（从 30–50 tok/s 跌到 18 tok/s 左右）。**让本地模型长期泡在高上下文里，是双倍惩罚——既吃显存带宽，又拉高每轮延迟。**

---

# 二、日志拆解出的六大核心瓶颈

按对总耗时的实际影响排序，问题集中在六个地方。

## 1. 【P0】System Prompt 塞进 351 个 Skills，开局白送 3.8 万 tokens

翻开会话第 4 行（System Prompt），我发现 `<skills>` 块竟然长达 **114,933 字符**，一口气注册了 **351 个技能**。这导致第 1 轮用户刚发了一句 59 个字的需求，请求输入就已经飙到 **40,196 tokens**（吃掉了 262k 窗口的 15.3%）。

但统计整个 698 轮会话，模型实际只读取过 **3 个技能**（懒猫移植、Docker 构建、基础运维知识）。剩下 348 个技能从头陪跑到尾。

更致命的是连锁反应：哪怕触发了上下文压缩，压缩后的起点也只能降回 **~80k**（38k skills + ~10k 摘要 + ~30k 保留轮次），永远回不到 30k 以内的轻快区间，既拖慢解码速度，又多触发了至少 1~2 次压缩。

## 2. 【P0】思考失控 + 历史 `reasoning` 全量回放，跨轮从未剥离

之前调优本地 27B 模型时踩过一次坑：`pi` 的 `models.json` 里写 `"reasoning": false` 只是告诉客户端不要发送 effort 参数，并不会阻止默认带思考能力的本地模型自己思考。这次在 Inkling 2 Mini 上，这个问题叠加了一个更隐蔽的放大器。

**第一层：单轮过度思考。**
698 轮里有 **456 轮** 输出了思考过程，累计 **242,418 reasoning tokens**（占全部输出的 55.3%）。其中 23 轮单次思考超过 2,000 tokens，7 轮超过 5,000 tokens：
- 最夸张的一轮：我已经把 `SKILL.md` 的精确修改结构和文案都贴给它了，它依然思考了 **10,125 tokens（23,651 字符）**，单轮卡住 **454.4 秒（7.5 分钟）**；
- 另一轮仅仅是为了执行一条 `cat lzc-manifest.yml`，它先想了 **6,041 tokens**，耗时 **349 秒**。

**第二层：历史思考链从未在跨轮时裁剪。**
我核对了 `pi` v1.6.0 的源码（`pi-ai/dist/api/openai-completions.js`）：当流式响应里的思考块带有 `"reasoning"` 标记时，`pi` 会在后续请求中把历史 assistant 消息里的 `reasoning` 字段原样回传。同时我检查了日志里全部 28 次新用户发言后的 `input` token 变化——**没有任何一次出现回落**，说明本地推理服务端的 chat template 在跨 user turn 时也没有把旧推理链剥离掉。

直接后果就是：那轮思考了 10,125 tokens 的回复，直接让下一轮的 `input` 暴涨了 **+14,204 tokens**；整场会话累计约 **24 万 tokens 的过期内心独白** 被硬塞进上下文里反复喂给模型，几乎白白吃掉一整个 262k 窗口。

## 3. 【P0】15.6 小时单会话串联 5 个大任务，触发 5 次慢速压缩

这次我偷懒把「架构设计 → PR #34 实现与审计 → PR #35 功能与样式修复 → 懒猫 MCP Hub 适配 → v0.0.11 发版打包」全部放在同一条会话里跑。

`pi` 默认 `compaction.reserveTokens = 16384`，对 262k 窗口来说直到 **245k** 才触发自动压缩。而每次压缩都是让本地 Inkling 2 Mini 自己生成 **8,800–10,800 tokens 的长摘要（11KB–16.4KB 文本）**：

| 压缩次数 | 触发前 Tokens | 摘要字符数 | 压缩耗时 | 压缩后首轮重 Prefill 耗时 |
|---:|---:|---:|---:|---:|
| #1 | 245,886 | 11,126 | 312.7s | 106.1s |
| #2 | 246,819 | 16,444 | 426.0s | 184.3s |
| #3 | 245,986 | 15,449 | 364.6s | 89.3s |
| #4 | 239,295 | 15,203 | 416.7s | （含人工间隔） |
| #5 | 246,673 | 15,726 | 319.0s | 128.0s |

**光是等压缩 + 压缩后重建 KV Cache，就纯白等了约 38 分钟。** 而且迭代式摘要会滚雪球——到晚上做 v0.0.11 发版时，15.7KB 的摘要里还背着 10 小时前 PR #34 的历史细节。

## 4. 【P1】启动目录错位 + 99.55% 纯 `bash` 调用的隐性代价

- **从家目录 `~` 启动了 `pi`**：导致项目根目录的 `AGENTS.md` 没有被自动注入 System Prompt，模型只能手动 `cat` 进对话并在压缩后遗忘；同时 **509/664 条** bash 命令都在机械重复 `cd ~/workspace/... &&`。
- **极度偏好 `bash`**：667 次工具调用里 `bash` 占了 664 次（`cat/sed/head/tail` 读文件 162 次、`python3 - <<'EOF'` 改文件 83 次），内置 `read` 只用了 2 次，`edit` 更是 **0 次**。虽然它用 `&&` 串联命令的习惯很稳（报错率仅 2.9%），但带来两个隐性坑：
  1. `pi` 压缩时的文件变更追踪只认 `read`/`edit`/`write`，走 `bash` 会让 `readFiles` 记录彻底失效；
  2. 没有行数/大小保护的 `bash` 极易把上下文打爆——中间为了查懒猫官方文档，模型连续跑了 5 次 `curl ... | sed`，直接把 **104.7 KB 原始网页文本**（5 轮暴涨 **+61,760 tokens**）灌进了对话历史。
- **零并行工具调用**：667 轮工具调用 100% 是一轮调一个工具，零碎的 `sed`/`grep`/`git status` 每一步都要等一次高上下文往返。

## 5. 【P1】本地多模型路由组的 KV Cache 亲和风险

我之前在 `settings.json` 里把默认模型设成了 Magpie 的一个本地路由组 `group/local-x3`（背后挂了三个本地模型端点）。日志里能看到中间发生过一次服务重启引发的 4 连 `connection refused`，恢复后的第一轮 162k 输入因为冷启动重 prefill 直接耗时 **278 秒**。

在长上下文 Agent 场景里，如果路由组同时有多个本地模型在线且发生轮询/漂移，**每一次跨模型切换都会瞬间击穿前缀 KV Cache**，把单轮响应拖成 3~5 分钟的灾难。

## 6. 【P2】工程流程里的低效重复动作

- 整场会话执行了 10 次 LPK 打包、9 次卸载重装，显式 `sleep` 累计 **379 秒**——其中最后调优 `SKILL.md` 文案时，每改一两句就走一遍完整打包重装；
- 一次 `go test -race` 没带超时参数，卡满默认的 **600 秒超时**；
- `docs/mcp-design.md` 被 `bash` 反复访问了 53 次，`docs/development-plan.md` 访问了 26 次。

---

# 三、三层优化方案（可直接抄作业）

基于上面的量化证据，可以把优化分成三个层次，从「5 分钟立刻生效」到「服务端根治」逐步推进。

## 第一层：`pi` 客户端配置优化（收益最大，预计总耗时砍半）

### 1. 裁剪常驻 Skills，把首轮上下文从 40k 压到 < 5k

`pi` v1.6.0 的 `settings.json` 原生支持在 `skills` 数组中使用 `!glob` 排除，也可以在低频技能的 frontmatter 里加 `disable-model-invocation: true`（仍然可以用 `/skill:name` 手动触发）。

在 `~/.pi/agent/settings.json` 中默认屏蔽非高频大目录：

```json
{
  "skills": [
    "!~/.agents/skills/ecc/**",
    "!~/.agents/skills/creative/**",
    "!~/.agents/skills/gaming/**",
    "!~/.agents/skills/media/**",
    "!~/.agents/skills/mlops/**",
    "!~/.agents/skills/note-taking/**",
    "!~/.agents/skills/understand-anything/**",
    "!~/.agents/skills/openclaw-migrated/**"
  ]
}
```

更极致的做法是在项目内建 `.pi/settings.json`，只按项目挂载相关的 5~10 个技能，或者启动时用 `pi --no-skills --skill <路径>` 按需加载。仅这一步，就能永久释放 ~35k 显存 KV 容量。

### 2. 固定单一本地模型 + 给思考加上硬上限

- 长会话不要走多模型路由组，直接固定指向 `Inkling 2 Mini Uncensored`（或者干脆在 `models.json` 配一个直连[懒猫算力仓x2](https://lazycat.cloud/ai-pod)的独立 provider，省掉代理层过滤字段、吞掉 `cached_tokens` 的问题）。
- `pi` v1.6.0 已原生支持 `compat.thinkingTokenBudgetField`，可直接向本地推理引擎传递单轮思考上限：
  - **vLLM**：`"thinkingTokenBudgetField": "thinking_token_budget"`
  - **llama.cpp**：`"thinkingTokenBudgetField": "thinking_budget_tokens"`
  - **SGLang**：`"thinkingTokenBudgetField": "thinking_budget"`
- 配合 `settings.json` 的 `thinkingBudgets`（例如 `low: 512, medium: 1536, high: 3072`），把日常编码的单轮思考硬封顶在 **1,500–2,048 tokens**，彻底消灭「改两行 Markdown 想 7 分钟」的极端长尾。
  > 落地前记得先用 `curl` 实测本地端点实际接受哪个字段名，避免配置静默失效。

### 3. 提前 Compaction 阈值 + 把压缩任务外包给高速模型

在 `~/.pi/agent/settings.json` 中为本地模型单独覆盖压缩参数：

```json
{
  "compaction": {
    "modelOverrides": {
      "magpie/local-inkling-2-mini/inkling-2-mini-uncensored": {
        "reserveTokens": 110000,
        "keepRecentTokens": 16000
      }
    }
  }
}
```

这样自动压缩会从 246k 提前到 **152k** 触发，配合 Skills 精简，会话上下文会稳定运行在 **25k–150k 的高速区（27–50 tok/s）**，不再掉进 18 tok/s 的带宽泥潭。

**进阶提速**：利用 `pi` 的扩展机制写一个轻量 extension 监听 `session_before_compact`，把耗时的压缩摘要调用转发给云端高速便宜模型（如 Flash 类模型），原本 5~7 分钟的本地压缩可以直接压到 **10~15 秒**。

---

## 第二层：懒猫算力仓x2与代理层优化

1. **跨 User Turn 自动剥离历史 Reasoning**
   - **服务端根治**：检查本地推理端点的 Jinja chat template，参考 DeepSeek-R1 / Qwen3 的标准做法——**只保留当前 user turn 内多步工具调用之间的 interleaved thinking，丢弃更早 user turn 的历史 `reasoning`/`reasoning_content`**。既不破坏单轮工具链的前缀 KV 命中，又彻底根治几十万过期思考堆积上下文的问题。
   - **客户端兜底**：如果不方便改服务端模板，可以在 `~/.pi/agent/extensions/` 写一个约 30 行的 extension 监听 `context` 事件，在发请求前把**最后一条用户消息之前**的所有 assistant `thinking` 块滤掉。
2. **确认 Prefix Caching 与 KV 量化**
   - vLLM 确认开启 `--enable-prefix-caching`；若 100k+ 长上下文下显存带宽吃紧，可评估 `--kv-cache-dtype fp8` 以拉高 decode 吞吐。
   - 代理层如果保留本地路由组，对长会话务必开启 session sticky routing，严禁半路切模型击穿 KV Cache。
3. **代理层透传 `prompt_tokens_details.cached_tokens`**
   - 补齐 `cached_tokens` 透传后，在 `pi` 中开启 `"showCacheMissNotices": true`，就能在 TUI 里实时看到 KV Cache 有没有被意外击穿，不用等跑完 15 小时再翻日志复盘。

---

## 第三层：面向本地模型的工作流与 Prompt 护栏

1. **永远在项目根目录启动 `pi`，按 PR / 里程碑切分会话**
   - `cd ~/workspace/<project> && pi`：自动注入项目 `AGENTS.md`，省掉 500 多次 `cd`。
   - **一任务一会话**：靠 `docs/development-plan.md` 和 git log 做阶段交接，把 5 个阶段拆成 4~5 条独立会话。每条会话都能在 `< 10k` 上下文、45–50 tok/s 满速开跑，基本能做到 **0 次自动压缩**，总耗时预计能从 5.4 小时压到 **1.5 小时以内**。
2. **在项目 `AGENTS.md` 或 `--append-system-prompt` 加 4 条短护栏**
   - **禁止原始网页直接打印到 stdout**：`curl` 拉外部文档先落 `/tmp/`，只提取需要的章节，避免 5 次 curl 灌进 6 万 tokens；
   - **优先 `read`/`edit`，测试强制超时**：激活框架内置文件追踪，跑 `go test` 一律带 `-timeout 120s`；
   - **纯文档迭代先定稿再打包部署**：不要每改一句话就走一遍全量构建 + 卸载重装 + `sleep 30`；
   - **明确指令克制思考**：用户已给出精确修改内容或常规 git/部署操作时，直接执行，不做长篇自我确认。

---

# 结语

把 4MB 日志拆完之后，我最大的感受是：**本地模型跑 Coding Agent 已经完全跨过了「能不能干真活」的门槛，现在的瓶颈更多在「上下文工程与基础设施适配」上。**

同样一个本地 Inkling 2 Mini 模型：
- 放任 351 个 Skills 常驻 + 思考无上限 + 历史推理全量回放 + 单会话硬撑 245k，它会变成一台每步要等半分钟、压缩一次卡 7 分钟的慢吞吞机器；
- 把常驻上下文压到 5k 以内、按 PR 切分会话、封顶思考预算并跨轮剥离旧推理链，它就能一直跑在 30–50 tok/s 的甜点区，真正成为一块随叫随到、零 API 账单的本地编码算力。

接下来我准备先把上面第一、二层的配置和轻量扩展落地到我的 `pi` 环境里，等跑完下一轮大任务再把优化前后的实测对比补上来。
