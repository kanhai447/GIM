# Day 26 / 002 — 阶段一环境检查 + 阶段二构建与单测

日期：2026-12-03
性质：只读记录 + 本地构建/单测，未启动服务、未改业务代码。

## 1. 阶段一：环境检查

### 版本（真实输出摘要）

| 项 | 结果 | EXIT |
|---|---|---|
| `docker version` | Client 29.4.0 / API 1.54 / go1.26.1 / windows-amd64 / context `desktop-linux`；**Server 段失败**：`failed to connect to the docker API at npipe:////./pipe/dockerDesktopLinuxEngine; The system cannot find the file specified` | 1 |
| `docker compose version` | Docker Compose version v5.1.1 | 0 |
| `go version` | go1.25.2 windows/amd64 | 0 |
| `node --version` | v22.22.2 | 0 |
| `npm --version` | 10.9.7 | 0 |
| `pnpm --version` | **command not found**（未安装，影响前端 build 脚本） | 127 |
| `docker info` | daemon 不可达（同上 npipe 错误），0 running | 1 |

### 端口占用（PowerShell Get-NetTCPConnection / Get-Process）

| 端口 | 状态 | 说明 |
|---|---|---|
| 8080 | FREE | Gateway |
| 5173 | FREE | Web |
| 4174 | FREE | Admin |
| 3306 | **LISTEN** | `mysqld` pid 11092（另有 pid 9980），本机 MySQL 8.0 |
| 6379 | **LISTEN** | `redis-server` pid 10200 |
| 2379 | FREE | etcd 进程未运行 |
| 9092 | FREE | Kafka 未运行 |

### Docker daemon

**未运行**（`npipe:////./pipe/dockerDesktopLinuxEngine` 不存在）。Docker Desktop 程序已安装
（`C:\Program Files\Docker\Docker\Docker Desktop.exe` 存在），但启动尝试见 003。

### 本机可用基础组件（只读探测）

- etcd 3.6.10 + etcdctl：`D:\describe\etcd\etcd-v3.6.10-windows-amd64\...`，`etcdctl version` = 3.6.10 / API 3.6，EXIT=0。
- `mysql` CLI：MySQL Server 8.0；`redis-cli`：可用。
- MySQL root 无密码连接：`ERROR 1045 (28000): Access denied for user 'root'@'localhost' (using password: NO)`，EXIT=1 → **需要密码，本机凭据未知**。
- Redis 无密码 `PING` → `PONG`，EXIT=0。
- `web/node_modules`、`admin/node_modules` 均已存在；`go env GOMODCACHE` 有模块缓存。

### 网络

`curl https://github.com` → `curl: (35) schannel: failed to receive handshake, SSL/TLS connection failed`（code=000）；
`git ls-remote`（直连通道）→ 同样 handshake 失败 EXIT=128。**整体网络不通**（非仅 git 端点）。
按 E-10 方法 unset 全部大小写代理变量后仍不通。

## 2. 阶段二：构建与单测

| 范围 | 命令 | 结果 |
|---|---|---|
| server | `go build ./...` | **PASS** EXIT=0 |
| server | `go vet ./...` | **PASS** EXIT=0 |
| server | `go test ./... -count=1` | **PASS** EXIT=0；全部包 `ok`（含 `server/tests`），无 FAIL、无 skip 标记 |
| web | `npm run type-check` | **PASS** EXIT=0 |
| web | `npm run test` | **PASS** EXIT=0；21 files / 135 tests passed |
| web | `npm run build` | **FAIL** EXIT=1；`'pnpm' 不是内部或外部命令`（build 脚本为 `pnpm run type-check && vite build`，本机缺 pnpm） |
| web | 等效 `npx vite build` | **PASS** EXIT=0；1758 modules，dist 产出（6.80s） |
| admin | `npm run type-check` | **PASS** EXIT=0 |
| admin | `npm run test` | **PASS** EXIT=0；11 files / 25 tests passed |
| admin | `npm run build` | **FAIL** EXIT=1；同上 pnpm 缺失 |
| admin | 等效 `npx vite build` | **PASS** EXIT=0；1348 modules，dist 产出（5.29s），含 >500 kB chunk 警告（非错误） |
| 根 | `docker compose config --quiet` | **PASS** EXIT=0 |

### FAIL 判定

两个 `npm run build` 的 FAIL 根因是**环境缺 pnpm（工具链）**，不是业务代码问题；
等效 `npx vite build` 均成功产出可部署 dist，且 type-check 已单独 PASS。
因此**不触发**「构建/单测 FAIL 且需改业务代码」的停止条件，未改任何业务代码；
按用户「有 FAIL 先停止报告」的要求，已在最终汇总中如实单列该 FAIL 与等效验证结果。
未安装 pnpm、未改系统配置。
