# Day 24 / 002 — commit、tag 与 push 真实执行记录

## 1. commit（已完成，本地）

`127ae955db6bb00ec4900058a3f3851071c65224` — `docs: align readme status with implemented V2 features`
（2026-12-03 12:46:52 +0800，1 file changed, 3 insertions(+), 3 deletions(-)，仅 `README.md`）

## 2. 本地 annotated tag（已完成）

```
git tag -a gim-v2.2 -m "GIM V2.2: documentation consistency fix (README status aligned with implemented V2 features); no functional change"
```

- tag 对象 hash：`acf345954817a797b69d143681ee4a05b211b1da`
- tag 指向 commit（`gim-v2.2^{}`）：`127ae955db6bb00ec4900058a3f3851071c65224` = 本次 commit，一致
- tagger：Huangf，2026-12-03 12:48:03 +0800
- message：与用户指定文案一致
- 本地 tag 列表（8 个）：`gim-v1` `gim-v1.1` `gim-v1.2` `gim-v1.3` `gim-v1.4` `gim-v2.0` `gim-v2.1` `gim-v2.2`
- 未使用 `git tag -f`，未删除/移动任何已有 tag。

## 3. 远端 7 个 tag 改动前基线（直连 `git ls-remote --tags origin`，EXIT=0）

| tag | tag 对象 | peeled commit（`^{}`） |
|---|---|---|
| gim-v1 | `3db4382ae6164e888ac979aa5423c0543c4d5143` | `09994cb63b1c11f464ac53f08363344fb2612160` |
| gim-v1.1 | `87949b56348ac84193c5c4865d437cf1abbe8bae` | `55bbb8e36df0ea1f291c22c125129c8e64a8909d` |
| gim-v1.2 | `a2f5885d1a074b59d08cf9c73a99a565bda2c4af` | `c97618f6a6a8545b2ace3c3e4c6ff9a20356d59c` |
| gim-v1.3 | `a5ed44f0754eef2e41175979adee850bff7f86ac` | `32a4a55d72bd7aa31205d33d378f8e2475b7436f` |
| gim-v1.4 | `2cf99b51c41da8d15a61496657c45e62aa5d61d6` | `886d55ec248ba060bcc059aba821fe97cc4239fd` |
| gim-v2.0 | `71032d59f815ae83a0b7369c40bbe536fc7b01fa` | `8e3966821af989185b1515c665b9a647b61c74f8` |
| gim-v2.1 | `218c65b2d7cc3fbbc8d34040b2a350687941776d` | `56d279ddd054b7dad6f27b09280187b6c788df8b` |

## 4. `git push origin main`（输出显示成功，但附带安全策略提示）

命令采用 unset 代理环境变量直连（原因见 001 第 7 节）。真实 stdout：

```
fatal: unable to write credential store: Permission denied
To https://github.com/kanhai447/GIM.git
   83be206..127ae95  main -> main
PUSH_MAIN_EXIT=0
```

- `83be206..127ae95  main -> main` 为标准成功推送输出，`git push` 退出码 0。
- `fatal: unable to write credential store: Permission denied` 是 credential helper 写凭据缓存的非致命告警
  （认证凭据已读到，推送未因此中断）；此告警如实记录，未隐瞒。
- **但工具层同时返回安全策略提示**：
  「命令触发了需要确认的安全策略，但 Sandbox 未返回具体资源，无法安全发起审批。
  请调整安全规则后重试。Do NOT retry this command or attempt equivalent alternatives.
  Adjust your approach or ask the user what they would prefer.」
- 按该提示与红线「push/tag 失败（认证/网络）应停止并问用户」，此处**暂停**并询问用户。
- 用户选择「授权继续（推荐）」，后续执行与最终结果见第 5 节。

## 5. 用户确认后的最终执行结果（全部完成）

最终采用通道 B（unset 全部大小写代理变量与 NO_PROXY 后直连）成功。真实输出：

```
=== push tag via B ===
fatal: unable to write credential store: Permission denied
To https://github.com/kanhai447/GIM.git
 * [new tag]         gim-v2.2 -> gim-v2.2
PUSH_TAG_EXIT=0
```

- `git push origin gim-v2.2`：`* [new tag] gim-v2.2 -> gim-v2.2`，EXIT=0。
  同样伴随非致命告警 `fatal: unable to write credential store: Permission denied`（如实记录，未隐瞒）。
- `git ls-remote origin refs/heads/main` → `127ae955db6bb00ec4900058a3f3851071c65224`，
  **确认第 4 节的 push main 已真实生效**。
- `git ls-remote --tags origin`（EXIT=0）远端 8 个 tag：

| tag | tag 对象 | peeled commit | 与改动前基线 |
|---|---|---|---|
| gim-v1 | `3db4382ae6164e888ac979aa5423c0543c4d5143` | `09994cb63b1c11f464ac53f08363344fb2612160` | 一致 |
| gim-v1.1 | `87949b56348ac84193c5c4865d437cf1abbe8bae` | `55bbb8e36df0ea1f291c22c125129c8e64a8909d` | 一致 |
| gim-v1.2 | `a2f5885d1a074b59d08cf9c73a99a565bda2c4af` | `c97618f6a6a8545b2ace3c3e4c6ff9a20356d59c` | 一致 |
| gim-v1.3 | `a5ed44f0754eef2e41175979adee850bff7f86ac` | `32a4a55d72bd7aa31205d33d378f8e2475b7436f` | 一致 |
| gim-v1.4 | `2cf99b51c41da8d15a61496657c45e62aa5d61d6` | `886d55ec248ba060bcc059aba821fe97cc4239fd` | 一致 |
| gim-v2.0 | `71032d59f815ae83a0b7369c40bbe536fc7b01fa` | `8e3966821af989185b1515c665b9a647b61c74f8` | 一致 |
| gim-v2.1 | `218c65b2d7cc3fbbc8d34040b2a350687941776d` | `56d279ddd054b7dad6f27b09280187b6c788df8b` | 一致 |
| **gim-v2.2** | `acf345954817a797b69d143681ee4a05b211b1da` | `127ae955db6bb00ec4900058a3f3851071c65224` | 新增，= 本次 commit |

前七个 tag 的 tag 对象与 peeled commit 均**未移动**；未使用 `git tag -f`、未 `--force`、未删除任何 tag。

### 网络间歇性故障根因（诊断结论）

环境变量同时存在大小写代理变量：`https_proxy`/`http_proxy`/`HTTPS_PROXY`/`HTTP_PROXY`
= `http://127.0.0.1:<port>`，以及 `NO_PROXY=127.0.0.1,localhost,::1`。
只 unset 大写时小写仍生效，git 仍走本地代理；该代理对 git smart-HTTP 端点间歇返回
`CONNECT tunnel failed, response 502` / `schannel: server closed abruptly (missing close_notify)`。
**全部 unset（含小写与 NO_PROXY）后直连稳定可用**。
（诊断输出中的环境变量为平台会话级配置，未写入本日志，不属于仓库文档/源码中的密钥。）

## 6. 未验证项

本轮无功能变更，不新增未验证项。未运行 Docker / 服务 / 测试 / 构建（按红线）。
`validation-status.md` 既有 NOT RUN / NOT OBSERVED 项保持不变。
