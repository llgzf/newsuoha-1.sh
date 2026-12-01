# New-Suoha: 全协议一键梭哈部署脚本 (14协议全栈 + 全链路0-RTT + 4K内核调优 + Sing-box主力 + 单Argo双路径 + Snell双栈 + SS-IPv6)

轻量、极速、全自动零交互、开箱即用的全协议代理一键部署脚本。每次运行前自动彻底清理旧进程与历史残留，前置应用 **1080P / 4K 高码率视频流媒体 TCP & UDP 与全链路 0-RTT 内核级网络调优**，基于 **官方原版 Sing-box 核心** 与 **Cloudflare Argo 隧道（支持临时隧道与固定 Named Tunnel 双模式）**，结合轻量级异步路径分发器、**Snell v4** 官方双栈服务端及 **Juicity / Brook / Mieru / Sudoku** 独立守护引擎，一条命令即可在主流 Linux VPS 上全自动部署 **14 种主流直连与 CDN 隧道协议**。内置**永久固定订阅端口**托管服务，重新梭哈后客户端无需重新导入，直接刷新订阅即可无缝切换。

---

## 致谢与致敬 (Acknowledgments)

本项目基于开源社区优秀成果深度重构与升级，在此特别鸣谢：

- **原版梭哈脚本**：感谢 [jwfst5088/suoha.sh](https://github.com/jwfst5088/suoha.sh) 开拓性的灵感启发与基础实现，经典梭哈模式为轻量化 Argo 部署奠定了极简实用的体验基础。
- **Cloudflare 优选节点提供方**：感谢社区与站长们无私维护并分享的高质量 Cloudflare 优选 CDN 域名（如 `cf.090227.xyz`、`cloudflare.182682.xyz` 等），极大改善了国内到 Cloudflare 边缘网络的延迟与连接质量。
- **底层核心与协议项目**：感谢 [SagerNet/sing-box](https://github.com/SagerNet/sing-box)、[cloudflare/cloudflared](https://github.com/cloudflare/cloudflared)、[Surge Snell](https://kb.nssurge.com/surge-knowledge-base/release-notes/snell)、[juicity/juicity](https://github.com/juicity/juicity)、[txthinking/brook](https://github.com/txthinking/brook)、[enfein/mieru](https://github.com/enfein/mieru) 与 [SUDOKU-ASCII/sudoku](https://github.com/SUDOKU-ASCII/sudoku) 提供的底层核心技术支持。

---

## 核心特性

- **全链路 0-RTT 极速握手加速（VPS 服务端 + 通用订阅 + Clash 订阅全覆盖）**：
  - **WebSocket 0-RTT (`EarlyData 2048`)**：Sing-box 服务端启用 `max_early_data: 2048` 与 `Sec-WebSocket-Protocol` 头部承载；通用 URI 订阅链接自动附加 `?ed=2048`，`clash.yaml` 自动写入 `max-early-data: 2048`，首包即传输有效载荷；
  - **QUIC 0-RTT (`TUIC v5`)**：服务端开启 `zero_rtt_handshake: true`，通用链接自动附加 `reduce_rtt=1`，`clash.yaml` 同步开启 `reduce-rtt: true`；
  - **TCP Fast Open (`TFO 0-RTT`)**：Linux 内核写入 `net.ipv4.tcp_fastopen = 3` 双向开启服务端与客户端支持，Sing-box 入站开启 `tcp_fast_open: true`，通用直连链接附加 `tfo=1`，`clash.yaml` 与 Surge 配置全量开启 `tfo: true`。

- **前置 1080P / 4K 视频流媒体 TCP & UDP 内核级调优**：
  - 部署前自动写入 `/etc/sysctl.d/99-suoha-4k.conf` 并即时生效（卸载时自动清理）；
  - 强制开启 **BBR 拥塞控制 + FQ 公平队列调度**，显著提升跨洋高延迟链路的大码率吞吐与抗丢包能力；
  - **内存自适应读写缓冲窗口**：自动识别 VPS 物理内存（小于 `512MB` 机型启用 `8MB` 安全缓冲防 OOM，大于等于 `512MB` 机型启用 `32MB` 大窗口缓冲），充分喂饱 4K 60fps 视频流的高 BDP 窗口；
  - 针对 **UDP / QUIC**（Hysteria2 / TUIC v5 / Juicity）增大收发队列与 `netdev_max_backlog` 防止突发丢包，关闭 `tcp_slow_start_after_idle` 避免视频暂停恢复播放时降速。

- **单 Argo 隧道双路径复用（支持固定隧道与多机批量部署）**：
  - 通过内置轻量级 Python `asyncio` 本地分流守护进程（`argo_router.py`），在本地自定义端口（默认随机，可通过 `ARGO_PORT` 指定，如 `1284`）接收流量并按路径分发至 **VLESS-WS** (`/vl-xxx?ed=2048`) 与 **Trojan-WS** (`/tr-xxx?ed=2048`) 双协议；
  - 原生支持通过环境变量 `ARGO_PORT`、`CF_DOMAIN`、`CF_TUNNEL_TOKEN` 零交互绑定 Cloudflare 固定隧道（Named Tunnel），配置自动持久化至 `/etc/suoha_cf/tunnel.env`；
  - 自动矩阵式生成 **3 组节点**（`默认 Argo 域名`、`cf.090227.xyz`、`cloudflare.182682.xyz`）的 443 TLS 配置。

- **14 协议全栈直连矩阵并发**：
  - 单一官方 Sing-box 进程并发监听：**VLESS-Reality-Vision**、**VLESS-Reality-gRPC**、**AnyTLS**、**NaiveProxy**、**Hysteria2**、**TUIC v5**、**Shadowsocks IPv6**；
  - 同步拉起独立守护引擎：**Snell v4 双栈**、**Mieru (mita)**、**Sudoku**、**Juicity**、**Brook**。

- **永久固定订阅端口（免重复导入）**：
  - 首次运行自动分配并持久化记录订阅端口（存储于 `/etc/suoha_sub_port`），静态文件托管于 `/var/www/suoha_sub/`，重装刷新后客户端无需重新导入链接，直接刷新订阅即可。

---

## 一键部署与多机管理指南

### 1. 标准一键部署（默认模式 / 交互式配置隧道）

登录 VPS 终端（root 用户），执行以下命令启动部署（若 5 秒内无交互则自动使用 `trycloudflare.com` 临时隧道）：

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/llgzf/newsuoha-1.sh/refs/heads/main/suoha.sh | sed 's|bash -c "\$(curl -fsSL |bash -c "\\\$(curl -fsSL |g')"
```

> **说明**：内联的 `sed` 过滤器会在内存中自动对生成 `/opt/suoha_quick/v2ray.txt` 时的 `$(curl ...)` 进行转义，防止最终输出的“快捷卸载命令”被意外展开成整段脚本源码。

### 2. 多台 VPS 固定隧道零交互部署（推荐）

在多台香港或海外 VPS 上批量部署固定隧道时，通过环境变量直接传入 `ARGO_PORT`、`CF_DOMAIN` 与 `CF_TUNNEL_TOKEN`：

```bash
ARGO_PORT="1284" \
CF_DOMAIN="hk3.llg88.ccwu.cc" \
CF_TUNNEL_TOKEN="你的该隧道Token" \
bash -c "$(curl -fsSL https://raw.githubusercontent.com/llgzf/newsuoha-1.sh/refs/heads/main/suoha.sh | sed 's|bash -c "\$(curl -fsSL |bash -c "\\\$(curl -fsSL |g')"
```

#### 多机部署前置对齐三要素（防 `error code: 1033` 核心原则）

1. **一机一隧道一端口**：每台 VPS 必须在 Cloudflare Zero Trust 后台分配独立的隧道与 Token，切勿多台机器共用同一个未区分的隧道 Token。
2. **后台路由端口与 `ARGO_PORT` 一致**：在 Cloudflare Zero Trust -> 网络 -> 连接器 -> 对应隧道的 **Public Hostname（公共主机名）** 路由中，确认 `Service` 指向 `http://localhost:1284`（与命令中的 `ARGO_PORT` 完全一致）。
3. **DNS 记录与隧道 ID 匹配**：域名在 Cloudflare DNS 中的解析记录（类型 `隧道` 或 `CNAME` 指向 `<隧道ID>.cfargotunnel.com`，代理状态必须为**已代理 / 橙色云朵**）必须归属于当前 `CF_TUNNEL_TOKEN` 对应的隧道。

### 3. 单独配置/更新固定隧道信息

如需在不重装全套环境的情况下单独重新交互配置 `/etc/suoha_cf/tunnel.env`，可执行：

```bash
curl -fsSL https://raw.githubusercontent.com/llgzf/newsuoha-1.sh/refs/heads/main/suoha.sh | bash -s -- tunnel
```

---

## 卸载与彻底清理脚本

### 1. 标准一键卸载

停止所有代理、隧道与 HTTP 订阅守护进程，卸载 `mita` 包，并清理 `/opt/suoha_quick`、`/var/www/suoha_sub`、`/etc/suoha_sub_port` 与 `/etc/sysctl.d/99-suoha-4k.conf` 内核调优参数：

```bash
curl -fsSL https://raw.githubusercontent.com/llgzf/newsuoha-1.sh/refs/heads/main/suoha.sh | bash -s -- uninstall
```

### 2. 连带清理固定隧道凭证目录（可选）

如果该 VPS 准备彻底弃用或更换为其他 Cloudflare 隧道，在卸载后可一并删除持久化隧道环境变量目录：

```bash
rm -rf /etc/suoha_cf
```

### 3. 卸载结果验证

```bash
ls -d /opt/suoha_quick /var/www/suoha_sub /etc/suoha_sub_port /etc/suoha_cf 2>/dev/null || echo "所有服务与配置文件已彻底清理"
```

---

## 部署后连通性验证与排障流程

部署完成后，终端会自动打印 `/opt/suoha_quick/v2ray.txt`。随时可通过 `cat /opt/suoha_quick/v2ray.txt` 查阅节点与订阅链接，并按以下步骤完成端到端验收：

### 第一步：核对本地端口监听与隧道连接状态

在 VPS 上检查自定义 `ARGO_PORT`（如 `1284`）、顺延的 Sing-box 本地端口（`1285` VLESS、`1286` Trojan）以及 `cloudflared` 连接日志：

```bash
# 1. 检查本地 Argo 路由与 Sing-box 入站端口监听
ss -tlnp | grep -E "1284|1285|1286"

# 2. 检查 cloudflared 运行进程与注册日志
ps aux | grep cloudflared | grep -v grep
tail -n 15 /opt/suoha_quick/argo_main.log
```
* **预期结果**：`python3`（`argo_router.py`）监听 `127.0.0.1:1284`，`sing-box` 监听 `127.0.0.1:1285` 与 `127.0.0.1:1286`；`argo_main.log` 中出现 `Registered tunnel connection` 且配置显示 `"service":"http://localhost:1284"`。

### 第二步：提取短 ID 路径并验证 Cloudflare 边缘穿透

从配置中提取脚本生成的 8 位短 ID 路径（如 `/vl-70f51d4d`），直接从外部请求你的固定域名进行穿透测试：

```bash
# 提取 VLESS WebSocket 路径
VL_PATH=$(grep -oE '/vl-[0-9a-f]+' /opt/suoha_quick/singbox.json | head -n 1)
echo "当前 VLESS 路径: ${VL_PATH}"

# 发起 HTTPS 边缘穿透测试
curl -s --max-time 8 "https://hk3.llg88.ccwu.cc${VL_PATH}"; echo ""
```

* **返回 `handshake error: bad "Upgrade" header`（正常通过）**：说明流量已成功穿透 Cloudflare 边缘节点并经由 `argo_router.py` 准确抵达本地 `sing-box` VLESS WebSocket 入站（普通 `curl` 未携带 WebSocket 升级头因此被后端拒绝，证明隧道与路由完全畅通）。
* **返回 `error code: 1033`（需排查对齐）**：说明 Cloudflare 边缘未找到活跃隧道连接，请核对 DNS 记录指向的隧道 ID 与当前运行的 `CF_TUNNEL_TOKEN` 是否为同一条隧道（可通过 Base64 解码 Token 的 payload 查看 `"t"` 字段的 UUID）。

### 第三步：客户端测速与优选 IP 验证

1. 将 `/opt/suoha_quick/v2ray.txt` 中的在线订阅地址（`http://<VPS_IP>:<固定端口>/sub.txt` 或 `clash.yaml`）导入客户端（v2rayN / Clash Verge Rev / Mihomo / Shadowrocket）。
2. 先对**默认 Argo 节点**（地址为固定隧道域名，如 `hk3.llg88.ccwu.cc`）与**直连节点**（如 `VLESS-Reality-Vision`、`AnyTLS`、`Hysteria2`、`TUIC v5`）执行真连接测速，确认均返回正常毫秒延迟。
3. 若使用 **Cloudflare 优选 IP 或优选域名**（如 `cf.090227.xyz`、`cloudflare.182682.xyz` 或自选 IP），请确保节点属性中的 **`Host`（伪装域名）** 与 **`SNI`** 始终保持为你的固定隧道域名（如 `hk3.llg88.ccwu.cc`），仅替换连接地址即可。

---

## 支持协议一览

| 协议类型 | 传输层 / 伪装特性 | 适用场景 |
| --- | --- | --- |
| **VLESS-Reality-Vision** | TCP + `xtls-rprx-vision` + Reality (`www.bing.com`) | 晚高峰主力直连、4K 秒开、高抗封锁 |
| **VLESS-Reality-gRPC** | gRPC (`gun`) + Reality (`www.bing.com`) | 适配需要多路复用或特定网络环境的客户端 |
| **AnyTLS** | TLS (`www.bing.com` 自签) + 动态 Padding 策略 | 新一代抗特征检测协议，适配 Mihomo / Sing-box |
| **Hysteria2** | QUIC + `h3` + TLS (`www.bing.com` 自签) | 高丢包、跨洲际长距离物理链路 4K 提速 |
| **TUIC v5** | QUIC + BBR + `0-RTT` + Native UDP Relay | 低延迟 UDP 转发、游戏与实时音视频 |
| **NaiveProxy** | HTTPS/2 + `www.bing.com` 自签 + Padding + `TFO` | 高隐蔽性 HTTPS 流量伪装直连 |
| **Snell v4** | 原生 Snell v4 (`ipv6 = true`，独立输出 v4/v6) | Surge、Clash Verge Rev、Mihomo 专属协议 |
| **Shadowsocks** | `aes-128-gcm` (双栈监听，IPv6 节点输出) | 轻量级原生加密、纯 IPv6 线路直连备用 |
| **Mieru (mita)** | TCP + `MULTIPLEXING_LOW` + `HANDSHAKE_STANDARD` | Mihomo / Mieru 专用抗阻断直连通道 |
| **Sudoku** | AEAD `aes-128-gcm` + 动态 Padding | Mihomo 原生适配混淆协议 |
| **Juicity / Brook** | QUIC + BBR / 轻量单端口加密隧道 | 多协议冗余直连备选 |
| **VLESS-Argo** | WebSocket (`?ed=2048`) + 443 TLS | 宿主机 IP 被阻断时的应急兜底与 CDN 加速 |
| **Trojan-Argo** | WebSocket (`?ed=2048`) + 443 TLS | 复用同一条 Argo 隧道，提供双协议冗余备份 |

---

## 本地持久化文件结构

* **持久订阅目录**：`/var/www/suoha_sub/`
  * `nodes.txt`：当前所有可用节点的明文 URI 连接串
  * `sub.txt`：Base64 编码的通用客户端订阅源
  * `clash.yaml`：适用于 Clash Verge Rev / Mihomo 的完整策略组配置文件（已启用 `ipv6: true`）
  * `surge.conf`：适用于 Surge 的 Snell v4 双栈节点配置片段
* **固定隧道配置**：`/etc/suoha_cf/tunnel.env`（保存 `FIXED_ARGO_PORT`、`FIXED_CF_DOMAIN`、`FIXED_CF_TUNNEL_TOKEN` 等持久化参数）
* **内核网络调优配置**：`/etc/sysctl.d/99-suoha-4k.conf`
* **固定订阅端口记录**：`/etc/suoha_sub_port`
* **运行主目录**：`/opt/suoha_quick/`
  * `sing-box` & `singbox.json`：官方 Sing-box 主力二进制文件与全协议配置文件
  * `cloudflared-linux`：Cloudflare Argo 隧道组件
  * `argo_router.py`：本地轻量级异步 WebSocket 路径分流守护脚本
  * `snell-server` / `juicity-server` / `brook` / `mita` / `sudoku`：各独立协议守护引擎与配置
  * `cert/bing.crt` & `cert/bing.key`：自动签发的 `www.bing.com` TLS 证书与私钥
  * `v2ray.txt`：完整的节点信息、参数说明与客户端导入链接汇总

---

## 免责声明

本脚本仅供技术研究、网络运维测试及协议学习使用。使用者请严格遵守当地法律法规，切勿用于任何违反法律或危害网络安全的行为。
