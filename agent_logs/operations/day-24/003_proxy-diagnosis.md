# Day 24 / 003 — git push 代理间歇失败诊断（脱敏）

日期：2026-12-03
性质：本机环境/运维问题记录，**不涉及任何 GIM 业务代码或部署拓扑**
对应 `docs/known-issues.md` 编号：**E-10**

## 1. 现象

`git push` / `git ls-remote` 间歇失败，EXIT=128。真实错误输出（择要，脱敏）：

- `fatal: unable to access 'https://github.com/<owner>/<repo>.git/': schannel: server closed abruptly (missing close_notify)`
- `fatal: unable to access '...': CONNECT tunnel failed, response 502`
- 用户归纳的同类现象亦包含 `Recv failure: Connection was reset`。

特点：同一命令时而成功、时而失败；`curl -I https://github.com` 曾返回 200，
但请求 git smart-HTTP 端点（`info/refs?service=git-upload-pack`）返回 502，
说明并非 GitHub 不可达，而是本地代理链路对 git 端点不稳定。

## 2. 根因

环境**同时存在大写与小写代理变量**：`HTTP_PROXY` / `http_proxy`、
`HTTPS_PROXY` / `https_proxy` 指向同一个本地代理；另有 `NO_PROXY`（本地回环排除项）。

排查时只 unset 大写变量，`git`（经 libcurl）仍读取小写变量而继续走本地代理，
该代理对 git smart-HTTP 端点间歇返回 502 或提前关闭 TLS 连接，于是出现间歇失败。
`git config --get http.proxy` 为空，容易误判为「未配置代理」。

## 3. 解决

unset **全部大小写**代理变量并显式清空 `NO_PROXY` 后直连即可稳定可用：

```bash
# 诊断：确认代理变量（输出可能含平台会话级配置，注意不要复制进仓库）
env | grep -i proxy

# 解决：直连通道
https_proxy= http_proxy= HTTPS_PROXY= HTTP_PROXY= \
ALL_PROXY= all_proxy= NO_PROXY= no_proxy= \
GIT_TERMINAL_PROMPT=0 git ls-remote --tags origin
```

说明：示例中不含代理地址、端口与凭据；如需描述本机变量取值，
一律用 `http://127.0.0.1:<port>` 占位，不写入仓库文件。

## 4. 复现命令与验证结果（真实，脱敏）

| 步骤 | 命令要点 | 结果 |
|---|---|---|
| 走代理（默认环境变量） | `git ls-remote --tags origin` / `git push ...` | 间歇 `CONNECT tunnel failed, response 502` / `schannel: server closed abruptly`，EXIT=128 |
| 仅 unset 大写变量 | `HTTPS_PROXY= HTTP_PROXY= ... git ls-remote` | 仍间歇失败（小写变量继续生效） |
| 显式 `git -c http.proxy=<placeholder>` | 同上 | 同样间歇 502 |
| unset 全部大小写 + NO_PROXY | `https_proxy= http_proxy= HTTPS_PROXY= HTTP_PROXY= ALL_PROXY= all_proxy= NO_PROXY= no_proxy= git ls-remote --tags origin` | **EXIT=0**，返回 8 个 tag |
| 同通道 push main | `git push origin main` | `83be206..127ae95  main -> main`，EXIT=0 |
| 同通道 push tag | `git push origin gim-v2.2` | `* [new tag] gim-v2.2 -> gim-v2.2`，EXIT=0 |

两次成功 push 均伴随非致命告警 `fatal: unable to write credential store: Permission denied`
（credential helper 写缓存失败，认证凭据已读到，推送未中断），如实记录，未隐瞒。

## 5. 结论与边界

- 这是**本机网络环境**问题，不是 GIM 代码、Compose 或 GitHub 仓库的问题；
  不改变任何业务代码、配置基线或部署方式。
- 后续在本机执行 git 网络操作时，统一采用第 3 节的直连方式。
- 本记录未包含任何凭据、私钥、真实密码；代理地址与端口一律占位。
- 本轮（Day 24 收尾）沿用该直连方式完成 push，验证结果另见 `006_push-and-summary.md`。
