# Day 24 / 001 — README 内部矛盾修复、全文自检与冲突 3 确认

日期：2026-12-03
模式：Agent（可写），但严格限定改动范围
本轮目标：修 README 两处冲突 + 确认 validation-status E2E 说明 + 打 `gim-v2.2` tag

## 红线执行情况

- 只改 `README.md`；`server/`、`web/`、`admin/`、`docs/` 其他文件均未修改。
- 未读 `reference/`、`.local-data/`、`node_modules/`、`dist/`。
- 未运行 Docker / 服务 / 测试 / 构建。
- 未使用 `git tag -f`、`git push --force`、未删除或移动任何已有 tag。
- 未虚构任何测试、commit、push、tag 结果；网络错误均记录真实输出。
- 本目录 `agent_logs/operations/day-24/` 记录每个操作。

## 1. 读取清单（只读）

| 文件 | 用途 |
|---|---|
| `README.md`（全文 261 行） | 定位冲突、改后通读自检 |
| `docs/validation-status.md`（全文 176 行） | 冲突 3：「E2E 证据链说明」第 88–103 行 |
| `docs/known-issues.md`（grep K-14~K-17/A5/E-8/E-9） | 核实 K-15 / K-16 措辞，避免虚构 |
| `docs/06_WEBSOCKET_PROTOCOL.md`（grep 5.6/撤回/授权） | 核实 `§5.6` 引用属实 |
| `git branch/status/tag/log/remote` | 改动前基线 |

改动前基线：分支 `main`，与 `origin/main` 同步；HEAD `83be206`；本地 7 个 tag
（`gim-v1` ~ `gim-v2.1`）；工作区仅 3 个既有 untracked 目录（`.workbuddy/`、`day-22/`、`day-23/`）。

## 2. 冲突 1：头部状态行（README.md 第 5 行）

改前：
```
当前状态：**V1 = COMPLETED**（文本 IM + 文件 + 好友闭环 + Admin + 审计）。基线 tag 为 `gim-v1`，本轮整理与补验证后的版本为 `gim-v1.1`；真实验证范围见 [验证状态](docs/validation-status.md)。
```
改后：
```
当前状态：**V2.1 = COMPLETED**（V2 核心四 Phase 已完成：图片消息、普通文件消息、撤回消息、好友上线提醒单机）。最新稳定 tag 为 `gim-v2.1`；V2 完整范围见 [V2 范围](docs/v2-scope.md)，真实验证范围见 [验证状态](docs/validation-status.md)。
```
- 保留原有「当前状态：**…**」格式、反引号 tag、文档链接风格。
- 保留原有第 3 行项目描述（不含版本完成状态），头部无第二处旧状态行。
- 未写「全量验证通过」「支持百万连接」。

## 3. 冲突 2：已知限制段（README.md 第 226–227 行）

该段标题为 `## 已知限制`，按用户给的「已知限制」分支改写，不删段、只修正与事实不符的分句。

改前：
```
- 好友 `isOnline` 在页面加载时读取，不是实时推送；申请列表只提供接收方向。
- pending 消息不跨浏览器刷新持久化；File 尚未与消息协议集成。
```
改后：
```
- 好友上线提醒为单机语义（Chat WS 推送 `friend.online` / `friend.offline`，多实例全局 Presence 未实现，见 K-15）；`friend.offline` 为 best-effort（K-16），HTTP 好友列表 `isOnline` 仍是权威恢复路径；申请列表只提供接收方向。
- pending 消息不跨浏览器刷新持久化；图片/文件消息已接入消息协议（`type=2/3`），撤回与下载授权联动见 [WebSocket 协议](docs/06_WEBSOCKET_PROTOCOL.md) §5.6。
```
- 保留「申请列表只提供接收方向」（K-4，真实边界）与「pending 消息不跨浏览器刷新持久化」（未证实有误，保守保留）。
- 不再出现「不是实时推送」「尚未与消息协议集成」「未接入协议」。
- 核实依据：`docs/known-issues.md` K-15 = 好友上线提醒仅单机、K-16 = offline best-effort；
  `docs/06_WEBSOCKET_PROTOCOL.md` 第 283 行 `### 5.6 撤回消息（已实现，第十一轮）`，
  第 317/327 行明确文件授权联动与 `NOT EXISTS` 排除撤回原消息，引用属实。

## 4. 全文自检（改后通读 README.md 全文）

- `git diff --check`：EXIT=0，无空白错误。
- `git diff -- README.md`：仅 2 个 hunk（第 5 行、第 226–227 行），3 insertions / 3 deletions。
- rg 残留搜索 `V1 = COMPLETED|gim-v1.1|不是实时推送|尚未与消息协议|未接入协议|全量验证通过|支持百万连接|V1 完成|不是实时|File 尚未`：
  - **命中 1 处**：第 216 行 `` - `gim-v1.1`：项目整理 + 补验证… ``。
    属于 `## Tag` 章节的历史 checkpoint 清单，是**历史记录**（该行描述 2026-11 的 tag 语义，非当前状态声明），
    按验收要求「历史 changelog 类内容除外」保留，未修改。若需在 README 内显式标注「历史记录」字样，需用户另行确认（本轮按「只改两处」未动）。
  - 其余关键词均无残留。
- 其他段落一致性判断（**未发现其他需修正的矛盾表述**）：
  - 第 7 行 `## V1 范围`：是版本范围回顾章节，内含 `**已实现**`(V1)、`**V2 Phase 1（已实现）**`、
    `**未实现（V2，不得声称完成）**`；第 28 行已注明「图片、普通文件与撤回已在 V2 Phase 1 实现」，
    与 V2 核心四 Phase 已完成不矛盾，属范围分层，保留。
  - 第 19–24 行 V2 Phase 1、第 35–39 行 `## V2 范围`、第 224 行已知限制首行，均与新头部 V2.1 口径一致。
  - 第 219 行 `gim-v1.4` 描述中的「多实例 Presence、user_confs、管理员撤回仍未实现」是该历史 tag 时点的事实，
    属历史 tag 说明，非当前状态声明，保留。
  - 第 213–220 行 `## Tag` 清单止于 `gim-v2.0`，**缺 `gim-v2.1`**（以及本轮新增的 `gim-v2.2`）。
    这是历史清单滞后，不是「V1 完成 / 未实现与 V2 矛盾」；按「只改 README 两处」未改动，
    在操作日志中列出供用户决定是否后续补齐。
- 结论：头部状态、V2 段、未实现/已知限制段三者口径一致；无「全量验证通过」「支持百万连接」。

## 5. 冲突 3 确认（不改写文件）

`docs/validation-status.md` 第 88–103 行「E2E 证据链说明（2026-11-14 核实）」逐项核对：

| 要求 | 是否写清楚 | 依据 |
|---|---|---|
| 哪些 E2E 在仓库（4 个 smoke） | 是 | 第 90 行列出 `private-chat-smoke.mjs` / `group-chat-smoke.mjs` / `file-management-smoke.mjs` / `admin-compose-smoke.mjs` |
| 哪些是临时脚本执行、未入库 | 是 | 第 90 行「专项 E2E 均为**临时脚本执行、未入库**（执行后删除）」；第 103 行再次强调 |
| 证据所在 `agent_logs/operations/day-N/` 路径 | 是 | 第 92–101 行表格列出 day-6 / day-10 / day-11 / day-12 / day-13 / day-14 / day-15 / day-16 共 8 个具体文件 |
| 复现需按文档重写 | 是 | 第 90 行「复现需按 docs/06/07 与操作日志重写脚本」；第 103 行「不是仓库内可一键复现的脚本」 |

**结论：已确认，4 项齐全，无需修改，`docs/validation-status.md` 未改动。**
（与 `docs/known-issues.md` K-17 口径一致。）

## 6. commit（本地）

- `git add README.md`（精确暂存，未使用 `git add -A`）。
- `git diff --cached --name-only` → 仅 `README.md`；确认无 `.env*` / `reference/` / 密钥进入 staged。
- `git diff --cached --check` → EXIT=0。
- `git commit -m "docs: align readme status with implemented V2 features"` → **`127ae955db6bb00ec4900058a3f3851071c65224`**（2026-12-03 12:46:52 +0800），1 file changed, 3 insertions(+), 3 deletions(-)。
- 未 commit 的 untracked 目录保持原状（`.workbuddy/`、`day-22/`、`day-23/`、新建的 `day-24/`）。

## 7. 网络诊断（为后续 push 准备，非虚构成功）

- `origin` = `https://github.com/kanhai447/GIM.git`。
- 环境变量存在代理 `HTTPS_PROXY=HTTP_PROXY=http://127.0.0.1:<port>`（git 自身未配置 http.proxy）。
- 首次 `git ls-remote --tags origin`：`schannel: server closed abruptly (missing close_notify)`（EXIT=128，SIGTERM）。
- 换 `http.version=HTTP/1.1`、`GIT_SSL_BACKEND=openssl` 重试：`CONNECT tunnel failed, response 502`（EXIT=128）。
- `curl -I https://github.com` 经代理返回 200；但 `curl` 请求 git smart-HTTP 端点返回 502 → 代理对 git 端点不稳定。
- **绕过代理直连**（unset `HTTPS_PROXY/HTTP_PROXY/ALL_PROXY/NO_PROXY`）与
  `git -c http.proxy=http://127.0.0.1:<port>` 两种方式 `git ls-remote --tags origin` 均 **EXIT=0 成功**。
- 故后续 push/tag 推送统一采用 unset 代理直连方式执行。

改动前远端 7 个 tag 的 peeled commit 基线已记录（见 002）。

（后续：打 tag、push、远端核验、汇总 → 002）
