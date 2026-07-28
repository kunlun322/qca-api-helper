# Qoder Cloud Agents 三层 API 统一目录

> 更新日期：2026-07-20
> Forward 层源：`/Users/murphytian/Documents/MurphyHeadWorkS/GithubProj/workspace-task/pending/forward-api`
> Managed / Resources 层源：`Qoder-Cloud-Agents-API竞品分析.md`

```
Qoder Cloud Agents API
│
├── 📖 使用指引  (产品入口 — 先读这里)
│   └─ 两种 Mode 的定位、适用场景与选型指引
│      详见: Qoder-Cloud-Agents-API概览.md
|
├── 📖 通用约定
│   └─ 鉴权、错误参考、通用数据结构
|
├── 🟢 Forward Mode  (面向业务集成 / 被嵌入)
│   Base URL: https://api.qoder.com/api/v1/forward
│   定位:     在 Managed Mode 之上封装三级配置体系与 IM / 定时 / 身份等业务能力
│             自带 API 说明、认证与通用约定，可独立使用
│
├── 🟡 Managed Mode  (面向 Agent 开发者 / 编排者)
│   Base URL: https://api.qoder.com/api/v1/cloud
│   定位:     提供全托管的 Agent 定义与运行能力，开放原子化的运行时接口
│             自带通用约定、认证与错误规范，可独立使用
│
└── 🔵 Resources 层  (面向资产 / 平台管理员)
    Base URL: https://api.qoder.com/api/v1/cloud   (路径与 Managed Mode 同根)
    定位:     组织级资产、凭证、文件；被 Forward Mode 与 Managed Mode 按 ID 共同引用
```

---

## 🟢 Forward 层 (60 端点 / 7 资源族)

```
forward/
│
├── API 说明
│
├── Templates  ── 6 个
│   ├── POST   /templates  — 创建 Template
│   ├── GET    /templates  — 列出 Template
│   ├── GET    /templates/{template_id}  — 获取 Template 详情
│   ├── POST   /templates/{template_id}  — 更新 Template (merge-patch)
│   ├── POST   /templates/{template_id}/archive  — 归档 Template
│   └── POST   /templates/{template_id}/clone  — 克隆 Template
│
├── Identities  ── 15 个
│   ├── POST   /identities  — 创建 Identity
│   ├── GET    /identities  — 列出 Identity
│   ├── GET    /identities/{identity_id}  — 获取 Identity
│   ├── POST   /identities/{identity_id}  — 更新 Identity
│   ├── DELETE /identities/{identity_id}  — 删除 Identity
│   ├── POST   /identities/{identity_id}/clear  — 清理 Identity
│   ├── POST   /identities/{identity_id}/enable  — 启用 Identity
│   ├── POST   /identities/{identity_id}/disable  — 停用 Identity
│   ├── GET    /identities/{identity_id}/agents  — 查询 Identity 使用的 Template
│   ├── GET    /identities/stats  — 查询 Identity 统计
│   ├── POST   /identities/admin/ensure  — 确保管理员 Identity
│   ├── GET    /identities/{identity_id}/templates  — 查询该 Identity 下所有 Template 配置
│   ├── POST   /identities/{identity_id}/templates/{template_id}/config  — 创建/更新 Identity Config
│   ├── GET    /identities/{identity_id}/templates/{template_id}/config  — 获取 Identity Config
│   └── GET    /identities/{identity_id}/templates/{template_id}/effective  — 查询 Effective Config (合成结果)
│
├── Sessions  ── 13 个
│   ├── POST   /sessions  — 创建 Session
│   ├── GET    /sessions  — 列出 Session
│   ├── GET    /sessions/{session_id}  — 获取 Session 详情
│   ├── POST   /sessions/{session_id}  — 更新 Session
│   ├── POST   /sessions/{session_id}/archive  — 归档 Session
│   ├── POST   /sessions/{session_id}/cancel  — 取消当前 Turn
│   ├── POST   /sessions/{session_id}/events  — 发送 Session Event
│   ├── GET    /sessions/{session_id}/events  — 查询 Event 历史
│   ├── GET    /sessions/{session_id}/events/stream  — 订阅 Event SSE
│   ├── GET    /sessions/{session_id}/threads  — 查询 Thread 列表
│   ├── POST   /sessions/{session_id}/threads/{thread_id}/archive  — 归档子 Thread
│   ├── GET    /sessions/{session_id}/threads/{thread_id}/events  — 查询 Thread Events
│   └── GET    /sessions/{session_id}/threads/{thread_id}/stream  — 订阅 Thread Event SSE
│
├── Schedules  ── 10 个
│   ├── POST   /schedules  — 创建 Schedule
│   ├── GET    /schedules  — 列出 Schedule
│   ├── GET    /schedules/{schedule_id}  — 获取 Schedule
│   ├── POST   /schedules/{schedule_id}  — 更新 Schedule
│   ├── POST   /schedules/{schedule_id}/archive  — 归档 Schedule
│   ├── POST   /schedules/{schedule_id}/pause  — 暂停
│   ├── POST   /schedules/{schedule_id}/unpause  — 恢复
│   ├── POST   /schedules/{schedule_id}/run  — 立即执行
│   ├── GET    /schedule_runs  — 列出所有运行历史
│   └── GET    /schedule_runs/{run_id}  — 获取单次运行
│
├── Channels  ── 9 个  (IM 渠道接入)
│   ├── POST   /channels  — 创建 Channel
│   ├── GET    /channels  — 列出 Channel
│   ├── GET    /channels/{channel_id}  — 获取 Channel
│   ├── POST   /channels/{channel_id}  — 更新 Channel
│   ├── DELETE /channels/{channel_id}  — 删除 Channel
│   ├── POST   /channel_pairings  — 完成 Channel 配对
│   ├── DELETE /channel_pairings/{pairing_id}  — 解除 Channel 配对
│   ├── POST   /channels/{channel_id}/qr_sessions  — 创建扫码授权会话
│   └── GET    /qr_sessions/{session_key}  — 查询扫码会话状态
│
├── Batches  ── 5 个  (异步批量任务)
│   ├── POST   /batches  — 创建 Batch
│   ├── GET    /batches  — 列出 Batch
│   ├── GET    /batches/{batch_id}  — 获取 Batch 详情
│   ├── POST   /batches/{batch_id}/cancel  — 取消 Batch
│   └── GET    /batches/{batch_id}/output  — 获取输出文件下载链接
│
└── Resources Registry  ── 2 个  (注册 CAS 资产到 Forward)
    ├── POST   /resources/registry  — 注册 (upsert) CAS 资源到 Forward
    └── GET    /resources  — 查询租户级 Forward Resource 列表
```

---

## 🟡 Managed 层 (43 端点 / 4 资源族)

```
cloud/  (Managed 部分)
│
├── 通用约定
│   ├── API 概览
│   ├── 认证
│   ├── 分页
│   ├── 通用数据结构
│   └── 错误参考
│
├── Agents  ── 6 个   (Agent 配置模板，OCC)
│   ├── POST   /agents  — 创建 Agent (支持 Idempotency-Key)
│   ├── GET    /agents  — 列出 Agent (默认不含 archived)
│   ├── GET    /agents/{agent_id}  — 获取 Agent (含 version)
│   ├── POST   /agents/{agent_id}  — 更新 Agent (强制 version)
│   ├── POST   /agents/{agent_id}/archive  — 归档
│   └── GET    /agents/{agent_id}/versions  — 版本历史
│
├── Sessions  ── 20 个
│   ├── POST   /sessions  — 创建 Session (绑定 Agent + Environment)
│   ├── GET    /sessions  — 列出 Session
│   ├── GET    /sessions/{session_id}  — 获取 Session
│   ├── PATCH  /sessions/{session_id}  — 更新 Session
│   ├── POST   /sessions/{session_id}/archive  — 归档 Session
│   ├── DELETE /sessions/{session_id}  — 永久删除 Session
│   ├── POST   /sessions/{session_id}/cancel  — 取消执行
│   ├── POST   /sessions/{session_id}/events  — 发送事件
│   ├── GET    /sessions/{session_id}/events  — 列出公开事件
│   ├── GET    /sessions/{session_id}/events/stream  — SSE 流 (Last-Event-ID 续传)
│   ├── POST   /sessions/{session_id}/resources  — 追加资源 (file/repo/memory)
│   ├── GET    /sessions/{session_id}/resources  — 列出资源
│   ├── GET    /sessions/{session_id}/resources/{resource_id}  — 获取资源
│   ├── PATCH  /sessions/{session_id}/resources/{resource_id}  — 更新资源 (如轮换 token)
│   ├── DELETE /sessions/{session_id}/resources/{resource_id}  — 删除资源
│   ├── GET    /sessions/{session_id}/threads  — 列出 Thread
│   ├── GET    /sessions/{session_id}/threads/{thread_id}  — 获取 Thread
│   ├── POST   /sessions/{session_id}/threads/{thread_id}/archive  — 归档 Thread
│   ├── GET    /sessions/{session_id}/threads/{thread_id}/events  — 列出 Thread 事件
│   └── GET    /sessions/{session_id}/threads/{thread_id}/events/stream  — Thread SSE 流
│
├── Deployments  ── 12 个
│   ├── POST   /deployments  — 创建 Deployment (cron / 手动)
│   ├── GET    /deployments  — 列出 Deployment
│   ├── GET    /deployments/{deployment_id}  — 获取 Deployment
│   ├── PATCH  /deployments/{deployment_id}  — 更新 Deployment
│   ├── POST   /deployments/{deployment_id}/archive  — 归档 (停所有调度)
│   ├── POST   /deployments/{deployment_id}/pause  — 暂停
│   ├── POST   /deployments/{deployment_id}/unpause  — 恢复
│   ├── POST   /deployments/{deployment_id}/run  — 手动触发一次
│   ├── GET    /deployments/{deployment_id}/runs  — 列出该 Deployment 的运行
│   ├── GET    /deployments/{deployment_id}/runs/{run_id}  — 获取单次运行
│   ├── GET    /deployment_runs  — 全局列出所有 Run
│   └── GET    /deployment_runs/{run_id}  — 全局获取单次 Run
│
└── Dreams  ── 5 个  (异步记忆整理任务)
    ├── POST   /dreams  — 创建 Dream
    ├── GET    /dreams  — 列出 Dream
    ├── GET    /dreams/{dream_id}  — 获取 Dream 状态
    ├── POST   /dreams/{dream_id}/cancel  — 取消 (pending/running)
    └── POST   /dreams/{dream_id}/archive  — 归档已完成
```

---

## 🔵 Resources 层 (35 端点 / 6 资源族)

```
cloud/  (Resources 部分 — 组织级共享资产)
│
├── Environments  ── 6 个   (运行环境)
│   ├── POST   /environments  — 创建环境
│   ├── GET    /environments  — 列出环境
│   ├── GET    /environments/{environment_id}  — 获取环境
│   ├── PATCH  /environments/{environment_id}  — 更新环境
│   ├── POST   /environments/{environment_id}/archive  — 归档环境
│   └── DELETE /environments/{environment_id}  — 永久删除 (admin PAT)
│
├── Skills  ── 5 个   (.zip 知识包)
│   ├── POST   /skills  — 上传创建 (multipart, ≤5MB)
│   ├── GET    /skills  — 列出 Skills
│   ├── GET    /skills/{skill_id}  — 获取 Skill
│   ├── PATCH  /skills/{skill_id}  — 更新 Skill
│   └── GET    /skills/{skill_id}/versions  — 版本历史
│
├── Vaults  ── 7 个   (MCP 凭证库)
│   ├── POST   /vaults  — 创建 Vault (1-20 个 credential)
│   ├── GET    /vaults  — 列出 Vault
│   ├── GET    /vaults/{vault_id}  — 获取 Vault
│   ├── POST   /vaults/{vault_id}/archive  — 归档 Vault
│   ├── POST   /vaults/{vault_id}/credentials  — 新增 credential
│   ├── GET    /vaults/{vault_id}/credentials  — 列出 credential
│   └── POST   /vaults/{vault_id}/credentials/{credential_id}/archive  — 归档单个 credential
│
├── Files  ── 4 个   (文本类文件资产)
│   ├── POST   /files  — 上传 (multipart, ≤5MB, 仅文本类)
│   ├── GET    /files  — 列出文件 (按 purpose 过滤)
│   ├── GET    /files/{file_id}  — 获取元数据
│   └── GET    /files/{file_id}/download  — 下载 (presigned URL)
│
├── Memory Stores  ── 12 个   (跨 Session 持久记忆)
│   ├── POST   /memory_stores  — 创建 Memory Store
│   ├── GET    /memory_stores  — 列出 Store
│   ├── GET    /memory_stores/{memory_store_id}  — 获取 Store
│   ├── POST   /memory_stores/{memory_store_id}/archive  — 归档 Store
│   ├── DELETE /memory_stores/{memory_store_id}  — 永久删除 Store
│   ├── POST   /memory_stores/{memory_store_id}/memories  — 创建 entry
│   ├── GET    /memory_stores/{memory_store_id}/memories  — 列出 active entries
│   ├── GET    /memory_stores/{memory_store_id}/memories/{memory_id}  — 获取单 entry
│   ├── PATCH  /memory_stores/{memory_store_id}/memories/{memory_id}  — 更新 entry (生成新版本)
│   ├── DELETE /memory_stores/{memory_store_id}/memories/{memory_id}  — 永久删除 entry
│   ├── GET    /memory_stores/{memory_store_id}/memories/{memory_id}/versions  — 版本列表
│   └── GET    /memory_stores/{memory_store_id}/memories/{memory_id}/versions/{ver}  — 获取单版本
│
└── Models  ── 1 个   (元数据查询)
    └── GET    /models  — 列出可用模型 (含 effort / price_factor)
```

---

## 三层关系 (一图速读)

```
                          ┌────────────────────────────────────────┐
                          │              C 端用户 / IM 群           │
                          └────────────────┬───────────────────────┘
                                           │ Identity AccessToken
                                           ▼
        ┌──────────────────────────────────────────────────────────┐
        │  🟢 Forward 层      Templates / Identities / Sessions /   │
        │                     Schedules / Channels / Batches /     │
        │                     Registry                             │
        │  心智:   B 端业务封装,  Template × Identity 合成 Effective │
        └────────────┬────────────────────────────┬────────────────┘
                     │ 编译/物化                   │ 注册引用
                     ▼                            ▼
        ┌─────────────────────────────┐   ┌──────────────────────────┐
        │  🟡 Managed 层               │   │  🔵 Resources 层          │
        │  Agents / Sessions /        │◀──│  Environments / Skills / │
        │  Deployments / Dreams       │   │  Vaults / Files /        │
        │  心智:  运行时执行体        │   │  Memory Stores / Models  │
        │                             │   │  心智:  组织级共享资产   │
        └─────────────────────────────┘   └──────────────────────────┘
```

---

## 端点总数

| 层 | 资源族数 | 端点数 |
|---|:---:|:---:|
| 🟢 Forward | 7 | 58 |
| 🟡 Managed | 4 | 43 |
| 🔵 Resources | 6 | 35 |
| **合计** | **17** | **136** |

---

## 本次核对补遗记录（2026-06-26）

> 与 `https://docs.qoder.com/zh/cloud-agents/api/conventions/overview`（llms.txt 全量索引）对照结果。

| 层 | 资源 | 端点 | 动作 |
|---|---|---|---|
| 🔵 Resources | Memory Stores | `DELETE /memory_stores/{memory_store_id}` | 已补入主资源 |
| 🔵 Resources | Memory Stores | `DELETE /memory_stores/{memory_store_id}/memories/{memory_id}` | 已补入 entries 子资源 |

Forward 层与 `pending/forward-api/` 目录下 7 份文档（API.md / Template / Identity / Session / Schedule / Channel / Resource / Batch）全量对齐，无遗漏。Managed 层 Sessions / Deployments / Dreams、Resources 层 Agents / Environments / Skills / Vaults / Files / Models 与官方文档全量对齐。
