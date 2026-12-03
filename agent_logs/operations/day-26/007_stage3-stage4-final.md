# Day 26 / 007 — 阶段三、四最终结果（8 步全部 PASS）

日期：2026-12-03（第三轮）

## 一、补推结果（前一轮已完成）

- `git push origin main` → `43d6050..1e46549 main -> main`，EXIT=0。
- `origin/main == HEAD == 1e465496c7021602b8a2bea3785eb4224e95a9f8`。

## 二、阶段三：启动结果

### docker compose ps（完整）

| 容器 | 状态 |
|---|---|
| gim-admin-1 | Up (healthy)，127.0.0.1:4174->8080 |
| gim-auth-api-1 | Up (healthy) |
| gim-chat-api-1 | Up (healthy) |
| gim-etcd-1 | Up (healthy)，127.0.0.1:12379->2379 |
| gim-file-api-1 | Up (healthy) |
| gim-gateway-1 | Up (healthy)，127.0.0.1:8080->8080 |
| gim-group-api-1 | Up (healthy) |
| gim-kafka-1 | Up (healthy)，127.0.0.1:19092->9092 |
| gim-logs-api-1 | Up (healthy) |
| gim-mysql-1 | Up (healthy)，127.0.0.1:13306->3306 |
| gim-redis-1 | Up (healthy)，127.0.0.1:16379->6379 |
| gim-settings-api-1 | Up (healthy) |
| gim-user-api-1 | Up (healthy) |
| gim-user-rpc-1 | Up (healthy) |
| gim-web-1 | Up (healthy)，127.0.0.1:5173->8080 |
| gim-migration-1 | **Exited (0)**（一次性 job） |
| gim-storage-init-1 | **Exited (0)**（一次性 job） |

全部业务服务 healthy；migration、storage-init 为一次性 job，exit 0 视为成功。

### migration 结果

- `gim-migration-1` ExitCode=0（成功），日志无输出（正常）。compose 已在启动时自动执行 001–008 migration。
- 额外手动执行 `docker compose --profile tools run --rm admin-bootstrap` 创建管理员：`administrator gimadmin created with role admin`（EXIT=0）。

### 访问地址与监听

- Gateway：`http://127.0.0.1:8080`（healthz → 200）
- Web：`http://127.0.0.1:5173`（→ 200）
- Admin：`http://127.0.0.1:4174`（→ 200）
- 端口监听：8080 / 5173 / 4174 均 LISTEN。

## 三、阶段四：8 步结果（全部 PASS）

测试账号：A=usera(userID 303)、B=userb(userID 304)、C=userc(userID 305)；管理员 gimadmin(userID 302, role 1)。
密码只在最终对话给出，未写入任何文件（本日志亦不含）。

| # | 步骤 | 结果 | 关键证据 |
|---|---|---|---|
| 1 | 注册 A/B/C + 登录 | **PASS** | 注册返回 userID 303/304/305；登录返回 JWT token（3 个，均 code=0） |
| 2 | A 搜 B → 申请 → B 同意 → 双方好友可见 | **PASS** | search 返回 B(304,isFriend=false)；申请 id=9；B 同意(status=1)；双方 friends 列表互相可见 |
| 3 | A 发文本 → B 收到；A 撤回 → B 见"已撤回"原文不可见 | **PASS** | A chat.send 文本 messageId=6880，B 收 chat.message；A 撤回(type=4,msgID=6880) messageId=6881；历史中 6880 替换为 type=4 占位，原文 grep=0 |
| 4 | A 传图并发送 → B 见缩略图/预览 | **PASS** | 上传 image fileID=69；A 发 type=2，B 收 imageMsg(url=/api/file/69,mime=image/png)；B 下载 200(69B)，C 下载 2503 |
| 5 | A 传普通文件并发送 → B 下载成功；C 被拒 | **PASS** | 上传 file fileID=70；A 发 type=3，B 收 fileMsg；B 下载 200(原文57B)，C 下载 2503 |
| 6 | A 建群邀 B → 群发文本/图片 → 群撤回 → B 见占位 | **PASS** | 建群 groupId=19(memberCount=2)；群发文本 2110+图片 2111 B 均收；群撤回 2110(type=4,msgID=2110)，历史中 2110 替换为占位 |
| 7 | A 在线 B 显示在线；A 断开 B 显示离线 | **PASS** | A 保持 Chat WS 时 B friends 列表 isOnline=true；A 断开后 isOnline=false |
| 8 | 管理员登录 → 5 类接口 | **PASS** | gimadmin 登录(role=1)；users/chat.admin.history/groups/files/logs 全 code=0；普通用户 C 访问 users 返回 1111 无权限 |

### 补充验证

- **好友上线提醒（friend.online/offline）**：第 3/4/5 步监听时，B 均收到 `friend.online`（A 连接建立）与 `friend.offline`（A 断开），事件 userID=303，与 §5.7 单机语义一致。
- **文件授权联动**：非参与者 C 下载图片/文件均返回 `2503 文件不存在`（不区分存在但无权，防枚举）。
- **管理员权限**：普通用户 C 访问 admin 接口被服务端 `Role==1` 校验拒绝（code=1111）。

## 四、无 FAIL

8 步全部 PASS，无 FAIL 步骤，无需要改业务代码的根因，未改 server/web/admin 代码。

## 五、收尾

- 测试密码：仅在最终对话给出（A/B/C 及 admin），未写入本文件或任何仓库文件。
- 临时文件：`/tmp/gim_pw.sh`、`/tmp/gim_tokens.sh`、`/tmp/gim_admin_token.sh`（本机临时，含 token/密码）、
  `C:/Users/hfhy0/AppData/Local/Temp/gim_test.png`、`gim_test.txt`、`gim_ws_test/`（ws 库 + 脚本）、
  旧的 `gim_ws_lib.mjs`、`gim_flow.mjs`。均不在仓库内，需在清理步骤删除。
