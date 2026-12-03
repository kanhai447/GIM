# Day 24 / 005 — .workbuddy/memory/ 跟踪与忽略状态调查（只报告，未处理）

日期：2026-12-03
要求：先报告，不擅自处理；等用户确认后再操作。

## 1. 调查命令与真实输出

| 命令 | 输出 |
|---|---|
| `git ls-files .workbuddy` | 空（无输出） |
| `git ls-tree -r --name-only HEAD .workbuddy` | 空（无输出） |
| `git status --short .workbuddy` | `?? .workbuddy/` |
| `git check-ignore -v .workbuddy/memory/2026-12-03.md` | 无匹配（`no ignore rule matched`） |
| `grep -n -i workbuddy .gitignore` | 无匹配（`.gitignore` 全文无相关条目） |

`.workbuddy/` 目录内容（Glob）：仅 `memory/2026-12-03.md` 一个文件，
为项目工作日志 / 记忆文件（工具产物），**不含用户笔记或其他非工具内容**。

## 2. 结论

- **是否被 Git 跟踪**：否（索引与 HEAD tree 均无此目录）。
- **是否已忽略**：否（`.gitignore` 无 `.workbuddy/` 条目，`check-ignore` 无匹配，
  `git status` 显示为 untracked `??`）。
- **是否有未提交文件**：有，即上述 `memory/2026-12-03.md`（untracked）。
- 属于用户预设的第三种情况：「未被跟踪也未忽略 → 建议加入 `.gitignore`，等确认」。
- 未触发停止条件「已被跟踪且含非工具内容」：目录未被跟踪，且内容已确认为工具产物。

## 3. 建议（等待确认，本轮未执行）

在 `.gitignore` 增加一行 `.workbuddy/`，使本地记忆 / 工具产物不进入仓库与 `git status`。
理由：该目录是会话级工作日志与工具状态，不是项目交付物；
且项目约定 `.workbuddy` 存项目相关数据、**不应删除**，忽略比删除或入库更合适。

**本轮未修改 `.gitignore`、未执行 `git rm --cached`、未 commit 任何相关改动。**
如用户确认，只需加 `.gitignore` 一行即可；由于目录从未被跟踪，**无需** `git rm --cached -r .workbuddy`。
（仅当未来发现它已被跟踪时，才需要从索引移除。）

## 4. 与其他 untracked 目录的区分

`?? agent_logs/operations/day-22/`、`day-23/`、`day-24/` 同样为 untracked，
但属于操作日志（历史 `agent_logs/` 有 170 个 tracked 文件），
与 `.workbuddy/` 的工具产物性质不同；本轮一并保持原状、未处理。
