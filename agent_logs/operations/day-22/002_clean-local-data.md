# 002 / 删除目标目录中的 .local-data

- **日期**：2026-11-14（Asia/Shanghai）
- **目标路径**：`C:\Users\hfhy0\Desktop\GIM-delivery`
- **删除对象**：`C:\Users\hfhy0\Desktop\GIM-delivery\.local-data`
- **源目录**：`K:\it\gim`（未修改）

## 删除前检查

| 项 | 结果 |
|---|---|
| 目标目录存在 | True |
| `.local-data` 存在 | True |
| 解析后绝对路径 | `C:\Users\hfhy0\Desktop\GIM-delivery\.local-data` |
| 位于目标目录内 | True |
| 叶子名为 `.local-data` | True |

## 删除操作

```powershell
Remove-Item -LiteralPath 'C:\Users\hfhy0\Desktop\GIM-delivery\.local-data' -Recurse -Force
```

- 删除后 `Test-Path`：False。
- 未对源目录执行任何删除/写入（本操作日志除外）。

## 目标目录大小变化

| 时点 | 文件数 | 大小 |
|---|---|---|
| 删除前 | 6884 | 806.85 MB |
| 删除后 | 647 | 2.83 MB |

## 删除后目标顶层内容

`.github/`、`admin/`、`agent_logs/`、`docker/`、`docs/`、`scripts/`、`server/`、`web/`、`.dockerignore`、`.env.compose.example`、`.env.example`、`.gitignore`、`AGENTS.md`、`compose.yaml`、`FINAL_AGENT_INSTRUCTION.md`、`README.md`、`START_AGENT.md`。

## 源目录确认

| 项 | 结果 |
|---|---|
| `K:\it\gim\.local-data` 存在 | True |
| 源 `.local-data` 文件数 | 6243 |
| 源 `.local-data` 大小 | 804.08 MB |
| 源业务文件修改 | 无 |

## 说明

- 仅删除目标目录内的 `.local-data/`；源目录业务文件、`.local-data/`、Git 状态均未改动。
- 未 commit、未 push、未打 tag。
