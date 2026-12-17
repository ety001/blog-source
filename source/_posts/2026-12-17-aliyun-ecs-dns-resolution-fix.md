---
author: ety001
title: 阿里云 ECS 内网 DNS 失联排查与持久化修复：netplan + systemd-resolved 双层处理
date: 2026-12-17 23:30:00
layout: post
tags:
- Linux
- DNS
- 阿里云
- systemd
- 运维
- 踩坑
---

# 引子

某天夜里收到一波服务告警：多台阿里云 ECS 上一组通过 frp 做内网穿透的服务全部断连。检查发现一个很典型的症状组合——**所有直连 IP 的服务活着，所有依赖域名解析的服务全断**。

这种组合第一嫌疑就是 DNS。本文记录这次排查和最终的持久化修复方案，核心结论是两条：阿里云内网 DNS（`100.100.2.136/138`）存在对部分实例失联的老毛病；而这类镜像上的 `/etc/resolv.conf` 是 systemd-resolved 管理的软链，直接改文件是无效的，必须改到 netplan 和 resolved 层。

# 现象与排查

## 第一步：确认解析挂起

`getent hosts` 对任何域名都会挂起到超时，而不是快速失败。这是第一个信号：解析器本身有问题，而不是上游域名不存在。

```bash
timeout 8 getent hosts example.com
# 命令挂起，超时被砍
```

## 第二步：分辨"内网 DNS 挂了"还是"出站网络挂了"

看 `/etc/resolv.conf` 指向的解析器是阿里云内网 DNS：

```bash
cat /etc/resolv.conf
# nameserver 100.100.2.136
# nameserver 100.100.2.138
```

`100.100.2.136/138` 是阿里云文档里的内网 DNS 地址，所有 ECS 实例默认通过 DHCP 注入这两个。接下来直接测这两个地址的 53 端口连通性，再拿公共 DNS 做对照组：

```bash
for ns in 100.100.2.136 100.100.2.138 8.8.8.8 1.1.1.1; do
  timeout 4 bash -c "</dev/tcp/$ns/53" 2>/dev/null \
    && echo "$ns:53 OK" || echo "$ns:53 FAIL"
done
```

实测结果非常清晰：

```
100.100.2.136:53 FAIL
100.100.2.138:53 FAIL
8.8.8.8:53 OK
1.1.1.1:53 OK
```

**内网 DNS 从这台实例完全不可达，公共 DNS 一切正常**。也就是说实例的出站网络是好的，断的只是到内网 DNS 的路。同一批实例里还有一台的内网 DNS 是正常的，说明这是按实例粒度发生的故障（阿里云的老毛病，同一服务在不同实例上表现不一），而不是区域级事故。

frp 隧道之所以还活着，是因为 frps 的地址在部分配置里写的是 IP；而依赖域名转发的所有条目，在 frpc 每次拨号时都要过一遍 DNS——DNS 挂，它们就全挂。

## 第三个坑：/etc/resolv.conf 是软链

顺手修 DNS 时最容易踩的坑：`/etc/resolv.conf` 不是普通文件，而是指向 `/run/systemd/resolve/resolv.conf` 的软链：

```bash
ls -la /etc/resolv.conf
# lrwxrwxrwx ... /etc/resolv.conf -> /run/systemd/resolve/resolv.conf
```

`systemd-resolved` 服务是活的，它会按自己的上游配置刷新这个目标文件。直接编辑 `/etc/resolv.conf` 实际是透写进 `/run` 下的临时文件，resolved 下一次刷新就把它重写回内网 DNS——改动看起来生效了，几分钟后悄悄消失。这就是为什么这次修复完全绕开这个文件，改到上层。

# 修复方案

思路分两层：**netplan 层断掉 DHCP 注入的内网 DNS，resolved 层写死公共 DNS 上游**。两层都做才是持久化的——只做 runtime 修改（比如 `resolvectl dns`），DHCP 续约或重启后会被 DHCP 重新注入的内网 DNS 覆盖回去。

## 1. netplan：停止从 DHCP 注入 DNS

阿里云的镜像用 cloud-init 生成的 netplan 配置（`/etc/netplan/50-cloud-init.yaml`），在 `dhcp4: true` 的网卡下加 `dhcp4-overrides`：

```yaml
network:
    version: 2
    ethernets:
        eth0:
            dhcp4: true
            dhcp4-overrides:
                use-dns: false
```

这一步之后，DHCP 续约和重启都不会再把 `100.100.2.136/138` 塞给 resolved。

## 2. resolved.conf：写死全局 DNS 上游

编辑 `/etc/systemd/resolved.conf`，取消注释并填入公共 DNS：

```ini
[Resolve]
DNS=8.8.8.8 1.1.1.1
FallbackDNS=8.8.8.8 1.1.1.1
```

## 3. 应用并验证

```bash
netplan apply
systemctl restart systemd-resolved

# 确认网卡层 DNS 已切换
resolvectl dns
# Link 2 (eth0): 8.8.8.8 1.1.1.1

# 确认 /etc/resolv.conf 已被 resolved 重新生成
cat /etc/resolv.conf
# nameserver 8.8.8.8
# nameserver 1.1.1.1

# 端到端验证
timeout 8 getent hosts example.com && echo OK
```

注意 `netplan apply` 会重放网卡配置，DHCP 机器通常续到同一个 IP，SSH 会话不会断；但保险起见在业务低峰做，别在跑批任务的机器上动。

# 验证清单

修复完成后按顺序过一遍，任何一步不过都别算修完：

1. `resolvectl dns` —— 网卡的 DNS Servers 不再是 `100.100.2.136/138`
2. `cat /etc/resolv.conf` —— 内容是公共 DNS（由 resolved 自动再生，不要再手改）
3. `timeout 8 getent hosts <域名>` —— 秒级返回
4. 依赖域名解析的服务重启后恢复连接
5. 重启一次实例（或者等 DHCP 续约周期过后再看一眼）确认持久化生效

# 几点补充

**为什么不用 chattr +i 锁住 /etc/resolv.conf？** 网上很多文章给这个方案。它粗暴有效，但和 systemd-resolved 的设计是对抗关系：resolved 之后每次刷新都会写失败报错，日志里全是噪音，而且换一台没有这个锁的机器问题原样复现。把上游配置改对才是正路。

**要不要干脆关掉 systemd-resolved？** 可以（mask 掉服务、把 /etc/resolv.conf 换成普通文件），但 resolved 还承担本机 stub 解析（127.0.0.53）和 per-link 路由域的职责，容器和 VPN 场景下有依赖。这台机器上 Docker 网络都在跑，我选择保留 resolved、只改它的上游，代价最小。

**内网 DNS 什么时候还会用？** 阿里云内网 DNS 除了公网域名还负责解析阿里云内部服务端点（实例元数据、内网 yum 源等）。如果你的实例用到了这些内网服务，把公共 DNS 换成"公共 DNS 优先 + 内网 DNS 兜底"的组合，或者给内网端点在 resolved 里单独加路由域。纯自托管服务的实例可以放心全切公共 DNS。

**frp 这类穿透工具的建议**：frps 这类必须可达的端点直接写 IP（或自己维护 hosts），把 DNS 从关键路径上拿掉；frpc 里依赖域名的转发条目，上游域名尽量选解析稳定的。DNS 修好之后这一层也会一起恢复，但把关键路径从 DNS 解耦永远值得。

# 总结

这次故障的本质是：**一个平时没人看的底层依赖（DNS），在阿里云侧悄悄失联，把所有依赖域名解析的服务连环拖死**。排查的关键是那个症状组合——"直连 IP 正常、域名全断"——以及一个容易被忽视的坑：新版镜像的 `/etc/resolv.conf` 不再是普通文件。

修复的完整姿势是三层一起动：netplan 断 DHCP 注入、resolved 写死公共上游、最后靠 resolved 自动再生 `/etc/resolv.conf`。改完记得按验证清单过一遍，并确认跨重启仍然生效。
