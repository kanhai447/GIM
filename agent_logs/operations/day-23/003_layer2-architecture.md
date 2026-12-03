# Day 23 / 操作 2：第二层「架构深度」阅读

- 类型：只读（不运行、不改码、不提交）
- 阅读文件：`docs/architecture-deep-dive.md` 第 1–4 章（同文件第 9/10 章的边界表与文件索引顺带读到，仅用于第三层定位）
- 参考了原项目的什么行为/接口：无。深度文档自述「只描述 GIM 自身源码，不引用 `reference/`」；本阶段未打开 `reference/`。
- 覆盖内容：
  - 第 1 章：11 个 `cmd/` 入口、统一启动骨架（`LoadValues` → 各配置 `FromValues` → 打开依赖 → module/service → `rest.NewServer` + `RegisterRoutes` → etcd `registry.Register` → `ServeREST`）、初始化顺序、优雅关闭、一次性命令不注册 etcd。
  - 第 2 章：Gateway `ServeHTTP` → Auth → 目标服务 → service → repository → DB/Redis；服务映射、三条代表性链路、错误码产生与透传。
  - 第 3 章：Chat/Group WS Upgrade → Auth → Hub → readPump/writePump → inbound → service → delivery.Publish → writePump；Chat 独有 Presence + friendnotify，Group 不写 Presence、无好友通知。
  - 第 4 章：16 个功能的「涉及文件 / 调用顺序 / 事务边界 / 错误码 / 已知边界」，作为第三层唯一的文件清单依据。
- 得到的关键边界：A5（Group 无 1213 重试）、A6（`/api/auth/open_login` 在 Allowlist 但无路由）、A1/A2（删除表只读、`HideSession` 未接线）、E-8/E-9。
- 结论：第二层完成；第三层严格按第 4 章列出的文件抽查，不扩展读未列出的文件。
