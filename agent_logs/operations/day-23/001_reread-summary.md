# GIM 通读理解摘要（Day 23，只读）

> 依据：README.md、docs/v2-scope.md、validation-status.md、known-issues.md、interview/design-questions.md §1–2、architecture-deep-dive.md §1–4，及第 4 章列出的 6 功能源码。未读 `reference/`，未运行/未改码/未提交。

## 4.1 项目骨架

**11 个 `cmd/` 入口（一行一个）**
1. `cmd/gateway/main.go` — Gateway：清伪造头/路由/调 Auth/注入身份/etcd 发现/反代，唯一对外 API 入口，不注册 etcd。
2. `cmd/auth-api/main.go` — Auth API：注册/登录/注销/JWT 签发与校验/Redis 撤销，供 Gateway 每请求调用。
3. `cmd/user-api/main.go` — User API：资料、好友、Admin 用户，注册 userhttp/friendhttp/useradminhttp 路由。
4. `cmd/user-rpc/main.go` — User RPC：唯一 gRPC 服务（9091），供 Auth/Chat/Group 查用户。
5. `cmd/chat-api/main.go` — Chat API：私聊 WS + 消息/session/撤回 + Presence + friendnotify + delivery 订阅。
6. `cmd/group-api/main.go` — Group API：群 HTTP + Group WS + 群消息扇出；不写 Presence、不发好友通知。
7. `cmd/file-api/main.go` — File API：流式上传、SHA-256 去重、所有权/授权下载、文件 Admin。
8. `cmd/settings-api/main.go` — Settings API：公开设置 + Admin 概览。
9. `cmd/logs-api/main.go` — Logs API：审计查询 + Kafka consumer 幂等落库。
10. `cmd/migrate/main.go` — 一次性 migration CLI（up/down/status/down-all），无 etcd/HTTP。
11. `cmd/admin-bootstrap/main.go` — 一次性创建首个 Admin（tools profile），无 etcd/HTTP。

**8 个逻辑服务 ↔ `server/internal/` 子包**
- `auth/` → Auth（`service/`、`credential/`、`token/`、`revocation/`、`transport/http/`、`userclient/`）
- `user/` → User（`domain/`、`repository/mysql/`、`service/`、`transport/grpc|http/`、`friend/`、`admin/`）
- `chat/` → Chat（`hub.go`、`client.go`、`handler.go`、`protocol/`、`presence/`、`friendnotify/`、`delivery/`、`message/`、`message/admin/`）
- `group/` → Group（`domain/`、`repository/mysql/`、`service/`、`mute/`、`ws/`、`message/`、`delivery/`、`admin/`）
- `file/` → File（`domain/`、`repository/mysql/`、`service/`、`storage/`、`transport/http/`、`admin/`）
- `settings/` → Settings（`domain/`、`repository/mysql/`、`service/`、`transport/http/`、`overview/`）
- `logs/` → Logs（`domain/`、`repository/mysql/`、`service/`、`consumer/`、`transport/http/`）
- `gateway/` → Gateway（`handler.go`、`route/`、`proxy/`、`authclient/`、`config/`）
- 横切 `platform/`（apperror、httpresponse、config、process、discovery、etcd、redis、mysql、audit、kafkaaudit、rediskeys、adminapi、debugserver）不属于 8 个逻辑服务。

## 4.2 两条主链路

**HTTP**：`gateway/handler.go:ServeHTTP` → `scrubIdentityHeaders`（删 `User-ID/Role/ValidPath/X-Request-ID`）→ `audit.NewRequestID` → `route.Parse` → `authclient.Client.Authenticate`（POST Auth `/api/auth/authentication`，头 `Token`/`ValidPath`）→ 认证成功注入 `User-ID/Role` → `resolver.Resolve`（etcd `*_api`，取 `endpoints[0]`）→ `proxy.Forwarder.ServeHTTP` → 目标服务 `transport/http` Handler（`trustedUserID` 读可信头）→ `service` → `repository` → MySQL/Redis；Admin 路径再由 `adminapi.Identity` 校验 `Role==1`。业务错误原样透传，Gateway 不重写 code。

**WS**：Upgrade（`chat/handler.go:ServeHTTP` 校验 Origin + 可信 `User-ID`/`Role`）→ `Hub.Register`（本地 0→1 触发 `transitions.LocalUserOnline`）→ `client.go:readPump` 读帧 `protocol.Decode` → `message/inbound.go:Inbound.Handle` → `service.SendPrivateMessage` → `repository.PersistWithSessions`（事务落库）→ ACK 经 `Hub.SendToClient` 进入发送方 `writePump` → `delivery.Publish` → `LocalDeliveryHandler` → `Hub.SendToUser` → 接收方 `writePump`。业务侧禁止直接写 Conn。

**Chat 与 Group 差异**：两条独立 WS、各自 Hub/Client + readPump/writePump；Group 同构（`group/ws/handler.go` + `group/message/inbound.go`）但无 Presence observer、不参与 friendnotify，群消息 `PersistWithSessions` 写全群 `group_sessions` 并按成员扇出。Presence（`chat/presence/service.go` 写 Redis ZSET）与好友上线提醒（`chat/friendnotify/notifier.go`）只由 Chat WS 维护/触发，避免两套 socket 互相误判。

## 4.3 六个核心功能（入口 → service → repository）

**① 私聊文本消息**
- 入口 `chat/handler.go:ServeHTTP` → `client.go:readPump` → `chat/message/inbound.go:Inbound.Handle`（`chat.send`）；协议 `chat/protocol/envelope.go:Envelope/ChatSendData/MessagePayload/AckData`。
- service `chat/message/service.go:SendPrivateMessage`：`validate` → `GetBySenderAndClientMsgID` 幂等预查（`sameLogicalMessage` 不一致 2205）→ `CanChat`/`GetByID`/`AreFriends` → `PersistWithSessions`。
- repository `chat/message/repository/mysql/repository.go:PersistWithSessions/persistWithSessionsOnce`：单事务 INSERT `chat_messages`（1062 回查赢家、`CreatedNew=false`；1213 三次 10/20ms 重试）+ `session.go:upsertSession` 按 userID 升序 upsert 两条 `chat_sessions`（接收方 unread+1、清 hidden_at）；`history.go:ListHistory`、`friendship.go:AreFriends/CanChat`。
- ACK 在事务提交后由 `inbound.go` 发 `chat.ack`；仅 `CreatedNew` 才 `delivery.Publish`。测试：`service_test.go:TestSendPrivateMessageIsIdempotentAndDetectsConflict`、`inbound_test.go:TestInboundAckAfterPersistenceAndDuplicateDoesNotRepublish`、`tests/chat_message_integration_test.go:TestChatMessageMySQLAndWebSocketReliability`。

**② 文件上传与下载授权**
- 入口 `file/transport/http/handler.go:UploadFile/UploadImage → upload`（Content-Length 预检 + `MaxBytesReader` + multipart）与 `Download`（`GET /api/file/:id` → `ServeContent`）。
- service `file/service/service.go:Upload`：`SanitizeFilename` → `storage.CreateTemp` → `io.CopyBuffer(io.MultiWriter(temp,sha256,prefix), LimitReader)`（不 `ReadAll`）→ SHA-256 内容寻址 → `hashLocks.lock` → `GetBySHA256`/`Exists`/`Commit` → `Attach`；`GetAccessible`/`Open`/`ContentDisposition`（attachment + nosniff）。
- repository `file/repository/mysql/repository.go:Attach`（单事务：`file_objects` ON DUPLICATE KEY + `FOR UPDATE` 回读 + `user_files` ON DUPLICATE KEY）、`FindAccessibleByID`、`canAccessImage`（chat/group `JSON_EXTRACT` + `NOT EXISTS` 排除撤回）、`GetBySHA256`/`DeleteReference`；storage `file/storage/local.go:CreateTemp/Commit/Abort/Open`。
- 落库点 = `file_objects` + `user_files`；先落盘再写库，失败补偿 `storage.Delete`（孤儿对象 K-7）。测试：`service_test.go:TestUploadConcurrentDedupAndOwnershipReferences`、`local_test.go:TestLocalCommitOpenDedupAndTraversal`、`tests/file_service_integration_test.go:TestFileServiceMySQLFilesystemIntegration`。

**③ 撤回与授权联动**
- 入口 WS `chat.send` type=4 → `Inbound.Handle` → `chat/message/service.go:SendPrivateMessage` → `sendWithdraw`；协议 `chat/protocol/envelope.go:WithdrawMessage{msgID}`。
- service `sendWithdraw`：`GetWithdrawBySenderAndTarget`（同 sender+target 幂等）→ `GetByIDForRecall`（含 tombstone）→ 参与者/本人/tombstone/`IsRecalled`/`RecallWindow`（默认 120s）→ `PersistWithSessions`（type=4、preview `[撤回]`）；读侧 `recalledSet`/`markRecalled` 把原消息替换为占位。
- repository `chat/message/repository/mysql/repository.go:GetByIDForRecall/IsRecalled/GetWithdrawBySenderAndTarget/RecalledTargets`（`JSON_EXTRACT(msg,'$.withdrawMsg.msgID')`）；授权联动 `file/repository/mysql/repository.go:canAccessImage` 的 `NOT EXISTS` 撤回排除 → 非所有者下载 2503、owner 仍可下载。
- 落库点 = 撤回消息作为一等消息写入 `chat_messages` + 双方 session（原消息不改写、不物理删）。测试：`service_test.go:TestRecallMessageReplacesHistoryAndIsIdempotent/TestConcurrentRecallSameTargetIsSafe`、`tests/recall_integration_test.go:TestRecallMessageWebSocketHistoryAndAuthorization`。

**④ 好友闭环**
- 入口 `user/friend/transport/http/handler.go:RegisterRoutes`（`GET /api/user/search`、`GET/POST/PUT/DELETE /api/user/friends`、`/api/user/friend_info`、`GET /api/user/valid`、`PUT /api/user/valid_status`）→ `Search/SendRequest/ListRequests/Respond/ListFriends/FriendInfo/UpdateRemark/DeleteFriend`；DTO `user/friend/friend.go:Friend/Request/SearchResult/FriendRow/VerificationRow`。
- service `friend.go:Service.*`：`Search`（排除自己 + `FriendshipFlags`）、`SendRequest`（`validatePair` + `directory.GetUserByID`）、`Respond`、`ListFriends`（`friendDTO` 读 Presence `IsOnline`，500ms 超时降级 false）、方向性 `UpdateRemark`、双向 `DeleteFriend`。
- repository `user/friend/repository/mysql/repository.go:CreateRequest`（事务查双向好友 + INSERT `friend_verifies`，1062 → 1116）、`Respond`（`FOR UPDATE` 锁申请行 + 双向 INSERT `friends` + 更新状态，单事务）、`DeleteFriend`（双向 DELETE 单事务）、`SearchUsers/ListFriends/GetFriend/FriendshipFlags/UpdateRemark/ListRequests`。
- 落库点 = `friend_verifies` + `friends` 双向两行。测试：`friend/service_test.go:TestSendRequestPaths/TestRespondMapsReviewErrors`、`friend/transport/http/handler_test.go:TestAllRoutesRejectMissingIdentity`、`tests/friend_integration_test.go:TestFriendLifecycleMySQLAndConcurrency`、`web/src/stores/friend.test.ts`。

**⑤ 好友上线提醒**
- 入口/装配 `cmd/chat-api/main.go:run`：`friendnotify.New(chatmysql.NewFriendshipRepository(db), ...)` + `SetSender(chatModule.Hub)` + `Start`；`transitionObservers{presenceService, friendNotifier}`；触发点 `chat/hub.go:registerClient/removeClient`（本地 0→1/1→0）。
- 协议 `chat/protocol/envelope.go:EventFriendOnline/EventFriendOffline/FriendPresenceData`；service `chat/friendnotify/notifier.go:LocalUserOnline/LocalUserOffline → enqueue → run → handle → notificationEnvelope → Sender.SendToUser`（`singleInstancePresence.ShouldNotify` 恒 true，K-15）；Presence `chat/presence/service.go:setDesired/flush` + `presence/redis.go:MarkOnline/MarkOffline/IsOnline`（Redis ZSET）。
- repository（只读）`chat/message/repository/mysql/friendship.go:FriendIDs`（`friends JOIN users status=1`，排除自己/禁用）；无新增业务表写入，落点 = 好友关系查询 + Redis Presence。
- Hub 内只做 O(1) 入队、I/O 在 worker；有界队列 256 满则丢弃（K-16）。测试：`friendnotify/notifier_test.go:TestNotifierSendsOnlineAndOfflineToFriends/TestNotifierDropsWithoutBlockingWhenQueueIsFull`、`tests/friend_presence_integration_test.go:TestFriendPresenceNotifications`、`chat/hub_test.go:TestHubPresenceTransitionsFollowUserConnectionCount`。

**⑥ Gateway 鉴权与路由**
- 入口 `gateway/handler.go:ServeHTTP`：`scrubIdentityHeaders` → `audit.NewRequestID` → `route.Parse` → `authclient.Authenticate` → 注入 `User-ID/Role` → `resolver.Resolve` → `Forwarder.ServeHTTP`；`authError`/`discoveryError` 映射 1301–1304。
- 路由 `gateway/route/route.go:Parse`（`/api/<service>/...` → `services` 映射 auth/user/chat/group/file/settings/logs → `*_api`）；转发 `gateway/proxy/proxy.go:Forwarder.ServeHTTP`（Upgrade 不设超时单独处理；502/504 映射 1305/1306）。
- Auth 客户端 `gateway/authclient/client.go:Authenticate`（发现 `auth_api` → POST `/api/auth/authentication`，头 `Token`/`ValidPath`；public 未认证放行）；Auth 服务端 `auth/transport/http/handler.go:Authentication` → `auth/service/service.go:Authenticate`（`allowlist.IsPublic` → `token.Parse` → `revocations.IsRevoked`）+ `auth/service/allowlist.go:DefaultAllowlist/IsPublic`。
- 无业务表写入；持久层落点 = Auth Redis 撤销黑名单 + etcd 服务发现。测试：`gateway/handler_test.go:TestHandlerOverwritesForgedIdentityHeaders/TestHandlerCannotForgeAdminRoleForLogs`、`tests/gateway_auth_user_integration_test.go:TestGatewayAuthUserChain`。

## 4.4 已知边界

- **K-14**：并发不同 clientMsgId 撤回同一目标，因 `chat_messages` 无 target 唯一索引可能落两条撤回消息；历史占位唯一、前端 `applyWithdrawals` 合并、文件授权不受影响，严格一条需 schema 变更。
- **K-15**：好友上线提醒仅单机（Hub 本地 0→1/1→0 + `singleInstancePresence.ShouldNotify` 恒 true），多实例可能重复/误报；Redis 全局 Presence 判断为 V2 占位。
- **K-16**：`friend.offline` 为 best-effort；进程崩溃/TTL 过期无 Hub 回调、有界队列满丢弃，不保证送达，靠 HTTP `isOnline` 恢复。
- **K-17**：好友/图片/文件/群聊/撤回/窗口/好友上线等浏览器 E2E 为临时脚本执行后删除，仓库仅 4 个通用 smoke，PASS 证据在操作日志但不可一键复现。
- **A5**：Group 消息仓库无 MySQL 1213 死锁重试（只处理 1062），Chat `PersistWithSessions` 有 3 次 10/20ms 有界重试；高竞争下群发送可能失败。
- **E-8**：文件下载授权跨读 `chat_messages`/`group_messages` 的 `JSON_EXTRACT` + `NOT EXISTS`，无索引且下载接口无限速；仅影响非所有者下载路径。
- **E-9**：浏览器已缓存的图片/文件副本无法回收；撤回/退群只阻止新的服务端下载。

## 4.5 文档与源码冲突（只记录，不修改）

1. `README.md:5` 头部仍写「当前状态：V1 = COMPLETED … 本轮整理与补验证后的版本为 `gim-v1.1`」，而同文件 `:19–24`、`:220` 与 `docs/v2-scope.md` 已收口 V2 核心四 Phase / `gim-v2.0`；源码 `chat/message/service.go:normalizeImage/normalizeFile/sendWithdraw` 与 `friendnotify/notifier.go` 证实 V2 已实现。→ 头部状态行过期，以源码与 `:19–24` 为准。
2. `README.md:226–227`「已知限制」段仍写「好友 `isOnline` 在页面加载时读取，不是实时推送」「File 尚未与消息协议集成」，与 `chat/protocol/envelope.go:EventFriendOnline/EventFriendOffline`、`friendnotify/notifier.go:handle`、`file/repository/mysql/repository.go:canAccessImage`、`chat/message/service.go:normalizeImage/normalizeFile` 直接冲突（且同文件 `:21–24` 已自述已实现）。→ 以源码为准。
3. `docs/validation-status.md` 多处「浏览器 E2E PASS」与 `docs/architecture-deep-dive.md` §8.4/§8.5「仓库仅 4 个 smoke、专项 E2E 临时脚本未入库」存在可复现性差异；validation-status 已用「E2E 证据链说明」澄清，属已记录差异，非实现错误。
