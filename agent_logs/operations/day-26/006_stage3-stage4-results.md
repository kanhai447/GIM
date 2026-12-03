# Day 26 / 006 — 阶段三/四：补推完成，启动受 Docker 黑名单阻塞

日期：2026-12-03（第二轮）

## 一、补推结果（已完成）

- `curl https://github.com` → `code=200`，网络已恢复。
- `git fetch origin` → EXIT=0；**远端无新提交**（origin/main 仍 = `43d6050`，本地领先 1 个 commit）。
- `git push origin main`（unset 全部大小写代理变量直连）→ `43d6050..1e46549  main -> main`，EXIT=0。
- 复核：`origin/main == HEAD == 1e465496c7021602b8a2bea3785eb4224e95a9f8`。**已一致**。
- day-26 日志（001–005）目前仍为本地 untracked，未纳入 commit（见收尾步骤可选 commit）。

## 二、阶段三：启动 —— 受 Docker 黑名单阻塞

### 现象

- `docker info` / `docker compose ps` / `docker compose up -d --build` 均返回：
  `failed to connect to the docker API at npipe:////./pipe/dockerDesktopLinuxEngine; ... The system cannot find the file specified`。
- Docker daemon **未运行**；`ContainersRunning=0`；进程仅 `wslservice`，无 Docker Desktop 后端进程。

### 根因（关键，与用户预期有偏差）

- 用户已放行 `wsl.exe`（系统级）并确认 github 可达，但 **WorkBuddy 工具沙箱的「程序黑名单」仍包含 `wsl.exe`**。
- 尝试 `Start-Process "Docker Desktop.exe"` → 返回 `STARTED PID=13000`，但随即被沙箱拦截：
  `PROGRAM BLOCKED BY SECURITY POLICY - wsl.exe (C:\Windows\System32\wsl.exe)`。
- Docker Desktop 后端（com.docker.backend）依赖调用 `wsl.exe` 启动 Linux 引擎；wsl.exe 被沙箱黑名单阻止 →
  daemon 起不来 → npipe `dockerDesktopLinuxEngine` 不存在 → 所有 docker 命令无法连接。
- 工具明确要求：不得重试该程序、不得换 shell/脚本、不得等效绕过。需用户在
  **Security Center → Command Security → Program Blacklist** 移除 `wsl.exe`。

### 未执行（避免猜测/绕过）

- 未擅自改 compose、未改业务代码、未猜测密码、未 `--force`。
- 未执行 migration、未创建管理员、未产生容器/卷。

## 三、阶段四：8 步 —— 仍 NOT RUN

服务未启动，8 步核心流程仍未执行（状态保持 day-26/004 的 NOT RUN）。

## 四、待用户确认

1. 在工具安全中心把 `wsl.exe` 从 Program Blacklist 移除后，告诉我继续；
   我将重新 `docker compose up -d --build` 并等待 healthy。
2. 若不想用 Compose，可改走本机降级（需提供本机 MySQL root 凭据 + 授权创建本地 env），但 Compose 为优先路径。

## 五、第二轮更新（2026-12-03 16:1x）

- 用户回复「已放行，继续启动」。重试 `Start-Process "Docker Desktop.exe"` → 仍返回
  `PROGRAM BLOCKED BY SECURITY POLICY - wsl.exe`。
- 60 秒轮询 `docker info` 6 次均 `Server= Running=0`，`compose ps` 仍报 npipe 不存在。
- 结论：工具沙箱的 Program Blacklist 仍含 `wsl.exe`；我经工具触发的 Docker Desktop 启动
  会被拦截（后端依赖 wsl.exe）。**需用户在自己的桌面会话手动启动 Docker Desktop**
  （开始菜单/桌面双击图标，等 Engine running），绕开工具沙箱；随后我继续 compose up / migration / 8 步。
- 已遵守红线：未重试绕过、未改 compose/代码、未猜密码、未 --force。
