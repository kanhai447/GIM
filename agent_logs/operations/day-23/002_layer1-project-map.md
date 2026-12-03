# Day 23 / 操作 1：第一层「项目地图」阅读

- 类型：只读（不运行、不改码、不提交、不读 reference/）
- 时间：2026-12-03
- 阅读文件（严格按用户指定顺序）：
  1. `README.md`
  2. `docs/v2-scope.md`
  3. `docs/validation-status.md`
  4. `docs/known-issues.md`
  5. `docs/interview/design-questions.md`（第 1–2 节；全文读取后聚焦 1–2 节）
- 参考了原项目的什么行为/接口：无。本阶段只读 GIM 自身文档，未打开 `reference/`，未复制/迁移/批量改名任何参考源码，未把 reference 作为编译依赖。
- 得到的信息：
  - V1 基线 `gim-v1` → `gim-v1.1`；V2 核心四 Phase（图片 `type=2`、普通文件 `type=3`、撤回 `type=4`、好友上线提醒单机）已收口为 `gim-v2.0`；V2 后期/不做项清单见 v2-scope 第 2 节。
  - 验证口径必须区分：真跑过（单测/集成/race/Compose/Kafka/浏览器 E2E）、临时脚本执行未入库、NOT RUN、NOT OBSERVED。
  - K/A/E 编号边界清单；A1–A11、D1–D9 差异汇总；E2E 证据链说明。
  - 一分钟介绍与 2.1–2.9 横向问题（信任边界、Hub 单写+双 pump、幂等/ACK、事务、锁顺序、错误码、Migration、部署、V2 范围）。
- 本阶段发现（只记录，不修改）：
  - `README.md:5` 头部状态行仍为「V1 = COMPLETED / gim-v1.1」，与同文件 `:19–24`、`:220` 及 v2-scope 的 V2 收口不一致。
  - `README.md:226–227`「已知限制」段仍写「isOnline 非实时推送」「File 尚未与消息协议集成」，与同文件 `:21–24` 自述已实现矛盾。
- 结论：第一层完成，进入第二层。
