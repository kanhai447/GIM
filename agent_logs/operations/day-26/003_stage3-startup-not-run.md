# Day 26 / 003 — 阶段三：启动（NOT RUN 及根因）

日期：2026-12-03
结论：**服务未启动，NOT RUN**。未执行 migration、未创建管理员、未创建任何容器或 volumes、未改业务代码。

## 1. Compose 优先路径（按用户指定顺序）

| 命令 | 真实结果 | EXIT |
|---|---|---|
| `docker compose up -d --build` | `unable to get image 'redis:7.4-alpine': failed to connect to the docker API at npipe:////./pipe/dockerDesktopLinuxEngine; ... daemon is not running` | 1 |
| `docker compose ps` | 同样 daemon 不可达 | 1 |

### 尝试让 daemon 就绪（被安全策略阻止）

- Docker Desktop exe 存在，尝试启动 → 返回 `STARTED Docker Desktop PID=15736`，
  但随即被工具层安全策略拦截：
  `PROGRAM BLOCKED BY SECURITY POLICY - wsl.exe (C:\Windows\System32\wsl.exe) 在 Program Blacklist`。
- 工具明确要求：**不得重试该程序、不得换 shell/脚本、不得做等效绕过**；
  需用户自行在 Security Center → Command Security → Program Blacklist 移除 `wsl.exe` 才可允许。
- 已遵守：未重试、未绕过、未改系统配置。

### 即使 daemon 可用的额外阻碍

- 网络整体不通（curl / git 均 `schannel: failed to receive handshake`）。
- `compose.yaml` 的 `--build` 需要：基础镜像 `golang:1.25.0-alpine` / `alpine:3.22` /
  `node:24-alpine` / `nginxinc/nginx-unprivileged:1.29-alpine` / `mysql:8.4` /
  `redis:7.4-alpine` / `registry.k8s.io/etcd:3.5.17-0` / `apache/kafka:4.2.2`；
  `docker/server.Dockerfile` 有 `go mod download`（带 cache mount），
  `docker/frontend.Dockerfile` 有 `npm install -g pnpm@11.25.0` + `pnpm install --frozen-lockfile`（带 store cache）。
  若基础镜像/缓存未命中，网络不通时构建必然失败。

## 2. 本机降级路径评估（用户指定：MySQL / Redis / etcd）

| 依赖 | 状态 | 可用性 |
|---|---|---|
| MySQL 8.x :3306 | 进程在跑 | **不可用**：root 无密码连接 `ERROR 1045 Access denied`，本机密码未知 → **migration 无法执行** |
| Redis 7.x :6379 | 进程在跑 | 可用（无密码 `PING → PONG`） |
| etcd 3.x :2379 | 进程未运行 | 二进制 3.6.10 本机具备（可启动），但单独启动无意义（MySQL 已阻塞） |
| Kafka :9092 | 未运行 | 可选，README 说明未配置时审计 producer/consumer 自动禁用 |
| `.env.local` / `.env.compose.local` | **均不存在** | Glob 仅见 `.env.example`、`.env.compose.example`、`web/.env.example`、`admin/.env.example`；README 要求复制 example 并替换全部 `CHANGE_ME`（含 MySQL/Redis 密码、JWT_SECRET、各端口） |

用户红线「跑不通不改业务代码，先报告根因等我确认」+ 停止条件「配置缺失」「需改系统配置」：
**未擅自创建本地配置、未猜/设置数据库密码、未启动 etcd 与 9 个 Go 服务**。

## 3. 访问地址（仅文档值，未实际监听）

- Gateway `http://127.0.0.1:8080`；Web `http://127.0.0.1:5173`；Admin `http://127.0.0.1:4174`
  （来源 README 第 111–113 行 / compose.yaml 端口映射）。本轮**均未监听**，8080/5173/4174 端口 FREE。

## 4. 根因汇总（一句话）

Docker daemon 未运行且启动被 `wsl.exe` 黑名单硬阻止 + 网络 TLS 握手全失败（无法拉镜像/构建）+
本机 MySQL 凭据未知且本地 env 配置缺失 → Compose 与降级两条路径均不可用。
