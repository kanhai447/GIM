# Day 23 / 操作 3：第三层「6 功能源码抽查」+ 收尾核验

- 类型：只读（Grep 仅取函数/测试名；未编译、未运行、未构建、未提交、未启动服务）
- 参考了原项目的什么行为/接口：无。未打开 `reference/`，未读 `.local-data/`、`node_modules/`、`dist/`。
- 抽查顺序（逐个功能，不混批）：
  1. 私聊文本消息（深度文档 4.4）：`chat/handler.go`、`client.go`、`message/inbound.go`、`message/service.go`、`message/transport/http/handler.go`、`protocol/envelope.go`、`message/repository/mysql/{repository.go,session.go,history.go,friendship.go}`；测试 `service_test.go`/`inbound_test.go`/`hub_test.go`/`tests/chat_message_integration_test.go`。
  2. 文件上传与下载授权（4.9）：`file/transport/http/handler.go`、`file/service/service.go`、`file/repository/mysql/repository.go`、`file/storage/local.go`、`file/domain/file.go`；测试 `service_test.go`/`local_test.go`/`tests/file_service_integration_test.go`/`tests/file_gateway_integration_test.go`。
  3. 撤回与授权联动（4.7）：入口/协议/service/repository 与 1、2 同文件；补读 `tests/recall_integration_test.go`；核对 `canAccessImage` 的 `NOT EXISTS` 撤回排除。
  4. 好友闭环（4.3）：`user/friend/transport/http/handler.go`、`user/friend/friend.go`、`user/friend/repository/mysql/repository.go`；测试 `friend/service_test.go`/`friend/transport/http/handler_test.go`/`tests/friend_integration_test.go`/`web/src/stores/friend.test.ts`。
  5. 好友上线提醒（4.10）：`cmd/chat-api/main.go`（装配）、`chat/hub.go`、`chat/friendnotify/notifier.go`、`chat/presence/service.go`、`chat/presence/redis.go`、`chat/message/repository/mysql/friendship.go`、`chat/protocol/envelope.go`；测试 `notifier_test.go`/`hub_test.go`/`presence/service_test.go`/`tests/friend_presence_integration_test.go`/`tests/chat_presence_redis_integration_test.go`。
  6. Gateway 鉴权与路由（第 2 章 + 4.1 + 10.1）：`gateway/handler.go`、`gateway/route/route.go`、`gateway/proxy/proxy.go`、`gateway/authclient/client.go`、`auth/service/allowlist.go`、`auth/transport/http/handler.go:Authentication`、`auth/service/service.go:Authenticate`；测试 `gateway/handler_test.go`/`tests/gateway_auth_user_integration_test.go`。
- 结论：6/6 功能均找到深度文档描述的入口与持久层落点。其中「好友上线提醒」为只读通知（落点 = `friendship.go:FriendIDs` 查 `friends` + Redis Presence），「Gateway」为代理/鉴权（落点 = Auth Redis 撤销黑名单 + etcd 发现），二者无新增业务表写入，与文档描述一致；不触发「找不到入口或落库点」的停止条件。
- 文档与源码冲突：共 3 条，只记录不修改，见 `001_reread-summary.md` §4.5；均可依据源码 + 同文档其他章节判断，不触发「无法判断谁对」的停止条件。
- 敏感信息核验：对 `docs/` 扫描 `-----BEGIN` / `PRIVATE KEY` / `JWT_SECRET=` / `MYSQL_PASSWORD=` 无匹配；已读源码中 JWT/DSN 均为环境变量键名或 `CHANGE_ME` 占位说明，未发现明文密钥、私钥或真实密码，不触发停止条件。
- 所读 GIM 代码均可由 GIM 自身文档/源码解释，无需读 `reference/`，不触发停止条件。
- 备注（非冲突，仅口径差异）：用户背景称「V2.1 已交付」，仓库 README / v2-scope 的 tag 语义只到 `gim-v2.0`；本轮只读，不判断谁对，不阻塞任务。
