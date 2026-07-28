---
title: "获取 Deployment"
description: "根据 ID 获取单个 Deployment 的详细信息。"
---

`GET /api/v1/cloud/deployments/{id}`

根据 ID 获取完整的 Deployment 对象。

## 路径参数

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `id` | string | Deployment ID（`dep_` 前缀） |

## 请求头

| 头部 | 必选 | 说明 |
| --- | --- | --- |
| `Authorization` | 是 | `Bearer <PAT>` |

## 示例请求

```bash
curl -X GET "https://api.qoder.com/api/v1/cloud/deployments/dep_019ec55a2b687b3f94eee77dd77e4b2a" \
  -H "Authorization: Bearer $QODER_PAT"
```

## 示例响应

**HTTP 200 OK**

返回完整 Deployment 对象（结构同 [创建 Deployment](/zh/cloud-agents/api/deployments/create) 的响应）。

```json
{
  "agent": {
    "id": "agent_019ebb21ef8e7df6a559052c94875160",
    "type": "agent",
    "version": 1
  },
  "archived_at": null,
  "created_at": "2026-06-14T08:58:01Z",
  "description": "Deployment created for API documentation verification",
  "environment_id": "env_019e49a1780171daac1e6b01f290ac2b",
  "environment_variables": "",
  "id": "dep_019ec55a2b687b3f94eee77dd77e4b2a",
  "initial_events": [
    {
      "content": [
        {
          "type": "text",
          "text": "Generate today's status report"
        }
      ],
      "type": "user.message"
    }
  ],
  "metadata": {},
  "name": "api-doc-verification-deployment",
  "paused_reason": null,
  "resources": [],
  "schedule": {
    "expression": "0 9 * * *",
    "timezone": "Asia/Shanghai",
    "type": "cron",
    "upcoming_runs_at": [
      "2026-06-15T01:00:00Z",
      "2026-06-16T01:00:00Z",
      "2026-06-17T01:00:00Z",
      "2026-06-18T01:00:00Z",
      "2026-06-19T01:00:00Z"
    ]
  },
  "status": "active",
  "type": "deployment",
  "updated_at": "2026-06-14T08:58:01Z",
  "vault_ids": []
}
```

## 错误码

| HTTP | type | 触发条件 |
| --- | --- | --- |
| 401 | `authentication_error` | PAT 无效或过期 |
| 404 | `not_found_error` | Deployment 不存在 |

完整错误信封说明详见 [错误参考](/zh/cloud-agents/api/conventions/errors)。
