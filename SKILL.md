---
name: qca-api-helper
description: >-
  Qoder Cloud Agents（QCA，Agent as a Service 平台）REST API 集成助手。当用户要在自己的代码/项目中集成、调用
  或调试 Qoder Cloud Agents API 时使用——例如创建 Agent、启动 Session、收发事件（SSE 流）、管理
  Environment / Skill / Vault / File / Memory Store 等共享资产，或使用 Forward 模式的
  Template / Identity / Channel（飞书/钉钉/微信 IM 接入）/ Schedule / Batch。触发词包括：
  Qoder Cloud Agents、QCA、cloud agents api、api.qoder.com、pt- 令牌、agent_ / sess_ / env_
  等 ID、Managed Mode、Forward Mode、"集成 Qoder 的 Agent API"、"调 Qoder 云 Agent"、
  "帮我写调用 Qoder Cloud Agents 的代码"。本 skill 内置该平台完整官方 API 文档（三层 / 17 资源族 /
  约 136 端点）作为参考资料，用于在编程时准确查阅端点、请求体、字段与错误码并生成正确的集成代码。
---

# Qoder Cloud Agents API 集成助手

本 skill 帮助你在任意工程里正确集成 **Qoder Cloud Agents (QCA)** 平台的 REST API。
完整官方文档已随 skill 打包在 `references/api-docs/` 下（Markdown，请勿修改，作为只读事实来源）。

**核心用法：不要试图记住全部端点。** 本文件（SKILL.md）是「路由器 + 通用约定」；具体端点的请求体 / 响应字段 / 错误细节，
永远以 `references/api-docs/` 下对应文档为准——按下方路由表 `Read` 相关文件后再写代码。

## 平台架构：三层 / 三种心智

QCA 由两种 Mode + 一层共享资产组成，**Forward 与 Managed 均可独立使用**，Resources 被两者共同引用。

| 层 | Base URL | 面向 | 心智 |
| --- | --- | --- | --- |
| 🟢 Forward Mode | `https://api.qoder.com/api/v1/forward` | 业务集成方 / SaaS / 被嵌入 | 在 Managed 之上封装「企业·模板·用户」三级配置 + IM 渠道 / 定时 / 身份隔离，调用方只传 `template_id + identity_id` 拿来即用 |
| 🟡 Managed Mode | `https://api.qoder.com/api/v1/cloud` | Agent 开发者 / 编排者 | 全托管的原子化运行时：显式定义 Agent、挂载 Environment/Skill/File、启动 Session 执行 |
| 🔵 Resources 层 | `https://api.qoder.com/api/v1/cloud` | 平台管理员 / 资产维护 | 组织级共享资产（Environment/Skill/Vault/File/Memory/Model），被上面两层按 ID 引用 |

**选型判断**（先帮用户确认走哪条线，再查文档写代码）：
- 要把 Agent 快速交付给终端用户 / 大量 C 端调用方 / 需要 IM 接入或终端用户身份隔离 → **Forward Mode**。
- 要完全掌控 Agent 运行时、自建上层产品逻辑 → **Managed Mode**。
- 只是维护环境、凭证、技能包、记忆库等被复用的资产 → **Resources 层**。

架构与选型细节见 `references/api-docs/release-api/01-使用指引/Qoder-Cloud-Agents-API概览.md`
与总目录 `references/api-docs/Qoder-Cloud-Agents-三层API目录.md`（含全部端点的一页速查树）。

## 通用约定（写任何请求前都适用）

- **认证**：所有请求头带 `Authorization: Bearer $QODER_PAT`。PAT 以 `pt-` 前缀开头，在 Qoder 控制台「设置 → API 令牌」创建，只显示一次。**永远用环境变量，禁止硬编码或提交进仓库。**
- **Content-Type**：写操作带 `Content-Type: application/json`（推荐但非强制）。
- **请求体上限 4 MB**，超出会被截断并报 400 `invalid_request_error`。
- **分页**：游标分页。响应含 `data / next_page / first_id / last_id / has_more`；翻页把上次的 `next_page` 作为下次的 `page` 传入。`limit` 默认 20，范围 1–100；`page`/`before_id`/`after_id` 三者互斥。
- **错误信封**：统一结构 `{ "type":"error", "request_id":..., "error":{ "type":..., "message":..., "param":... } }`。**用 `error.type` 而非 HTTP 码做程序化判断**；记录 `request_id` 便于排查。
- **重试策略**：4xx 不要重试（除非改了参数）；5xx / 429 用指数退避（1s → 2s → 4s，最多 3 次）。
- **时间戳**：UTC ISO 8601 / RFC 3339，如 `2026-05-18T15:26:39.61669Z`。
- **ID 前缀**（快速识别对象类型）：`agent_` `env_` `sess_` `evt_`(事件) `sthr_`(thread) `turn_` `file_` `vault_` `vcred_` `skill_` `memstore_` `mem_` `memver_` `work_`；Forward：`tmpl_` `idn_` `cfg_` `channel_` `qr_` `sched_` `srun_`。
- **并发控制**：Managed 层 Agents 更新走 OCC，更新时须回传 `version`；创建类接口支持 `Idempotency-Key` 头做幂等。

约定原文（需要精确措辞 / 完整错误码表时读）：
`references/api-docs/release-api/02-通用约定/` 下 `authentication.md` `overview.md` `errors.md` `pagination.md` `schemas.md` `ip-addresses.md`。

## 路由表：按任务定位文档目录

先判断任务属于哪一层哪个资源族，`Read` 对应目录下的文件再动手。所有路径相对 `references/api-docs/`。

### 🟡 Managed Mode — `release-api/04-Managed层/`
| 想做什么 | 读这里 |
| --- | --- |
| 端到端跑通第一个 Agent（curl 全流程，强烈建议先读） | `quickstart.md` |
| Managed 层总览 / 关系 | `overview.md` |
| 定义/增改查/归档/版本 Agent（`model`/`system`/`tools`/`skills`/`mcp_servers`/`multiagent`） | `agents/`（`create.md` `get.md` `list.md` `update.md` `archive.md` `list-versions.md`；概念见 `overview.md` `managed-agents.md` `tools.md` `permission-policies.md` `schemas.md`） |
| Session 生命周期、发/收事件、SSE 流、Thread、挂载 resources | `sessions/`（`create.md` `send-event.md` `list-events.md` `stream-events.md` `events-stream.md` `*-resource.md` `*-thread*.md` `github-repositories.md` `schemas.md` `overview.md`） |
| 定时/触发部署（cron/手动）、运行记录 | `deployments/`（`create.md` `run.md` `list-runs.md` `pause.md` …） |
| 异步记忆整理任务（Dream） | `dreams/`（`create.md` `get.md` `list.md` `cancel.md` `overview.md` `schemas.md`） |
| Webhook 回调结构 | `webhooks.md` |

### 🟢 Forward Mode — `release-api/03-Forward层/`
| 想做什么 | 读这里 |
| --- | --- |
| Agent 形态模板（创建/克隆/归档） | `Templates/` |
| 终端用户身份、启停、Identity Config、Effective Config（三级配置合成） | `Identities/`（尤其 `UpsertIdentityConfig.md` `GetEffectiveConfig.md`） |
| Forward Session 生命周期 / 事件 / SSE | `Sessions/`（数据结构见 `Session&Event数据结构.md`） |
| 定时任务与运行历史 | `Schedules/` |
| IM 渠道接入（飞书/钉钉/微信/企微，扫码绑定） | `Channels/`（`CreateChannelQrSession.md` `PairChannel.md` `MessageChannelIntegration.md` …） |
| 异步批量任务 | `Batches/` |
| 把 CAS 资产注册到 Forward | `Resources/`（`RegisterResource.md` `ListResources.md`） |
| 用量统计 | `Usage/` |

### 🔵 Resources 层 — `release-api/05-Resources层/`
| 想做什么 | 读这里 |
| --- | --- |
| 运行环境（网络/包管理/容器） | `environments/`（`create.md` `container-reference.md` `schemas.md`；自托管 work 队列见 `environments/work/`） |
| 技能包（.zip ≤5MB） | `skills/`（`create.md` `overview.md` `schemas.md` …） |
| MCP 凭证库 | `vaults/`（含 `*-credential.md`） |
| 文本类文件资产（≤5MB） | `files/`（`upload.md` `download.md` `overview.md`） |
| 跨 Session 持久记忆 + 版本 | `memory-stores/`（含 `*-memory.md`、`*-version*.md`） |
| 可用模型清单（含 effort / price_factor） | `models/list.md` `models/schemas.md` |

## 推荐工作流

1. **确认层与资源族**：用「选型判断」定位 Mode，再用路由表定位资源族。跨层任务（如"IM 群里定时跑一个 Agent"）拆成：Resources 备资产 → Managed 定义/运行 或 Forward 模板+身份+渠道+定时。
2. **读文档再写码**：`Read` 目标端点的 `.md`，核对 HTTP 方法、路径、必填字段、请求体形状、响应字段、可能的错误码。**不要凭记忆拼字段**——以文档为唯一事实来源。
3. **落地代码**：默认 `curl` 示例即可直接用；如用户指定语言（Python `requests`/`httpx`、Node `fetch`/`axios`、Go 等），据文档字段生成等价实现，并统一封装：Base URL、Bearer 头、错误信封解析、游标翻页、5xx 退避重试。
4. **SSE 事件流**：Managed/Forward 的 `.../events/stream` 是 Server-Sent Events；断线用 `Last-Event-ID` 头续传；历史事件用 `GET .../events?order=desc` 回补。事件类型（`user.message` / `agent.message` / `agent.thinking` / `agent.tool_use` / `agent.tool_result` / `session.status_*`）与 content 数组格式见 quickstart 与各 `schemas.md`。
5. **验证**：先用 `GET /agents?limit=1`（Managed）验证 PAT 与连通性；再按 quickstart 五步（环境→Agent→Session→发消息→收事件）跑通最小闭环。

## 关键坑点

- **创建 Session 必填**：Managed 需 `agent`(ID 或对象) + `environment_id`；新账号可能没有默认 Environment，需先创建。
- **发消息要包 `events` 数组**：`POST .../events` 请求体是 `{"events":[{"type":"user.message","content":[{"type":"text","text":"..."}]}]}`，不是裸消息。
- **Session 创建后是 `idle`**：必须发一条 `user.message` 才会触发 Agent 执行，否则 SSE 收不到内容。
- **`content` 恒为数组**：文本用 `[{"type":"text","text":"..."}]`，别传纯字符串。
- **更新 Agent 必带 `version`**（OCC）；版本不匹配会冲突。
- **限额**：请求体 4MB、Skill/File 上传 5MB、`limit` ≤100、`metadata` 最多 16 键（key≤64 / value≤512 字符，值必须是字符串）。
- **Windows/PowerShell**：环境变量用 `$env:QODER_PAT=...`；真实 curl 用 `curl.exe`（PowerShell `curl` 是 `Invoke-WebRequest` 别名）。

## 文档检索技巧

`references/api-docs/` 体量较大（约 190 个 md）。定位端点时优先用总目录树，或用 grep：
- 按路径找：在 `references/api-docs/` 内搜端点路径片段，如 `grep -rn "/sessions/{session_id}/events" .`。
- 按字段找：搜字段名，如 `grep -rn "environment_id" .`。
- 每个资源族目录下的 `overview.md` / `schemas.md` 是理解该族对象结构的最快入口。
