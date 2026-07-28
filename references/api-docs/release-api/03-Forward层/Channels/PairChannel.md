# 完成 Channel 配对

> 使用配对码为 Channel 消息范围绑定 Identity 与 Template。

`POST /api/v1/forward/channel_pairings`

仅适用于 `identity_resolution.mode=pairing` 的 Channel。

## 请求头

| Header | 是否必填 | 说明 |
| --- | --- | --- |
| Authorization | 是 | `Bearer <PAT>` |
| Content-Type | 是 | `application/json` |
| Idempotency-Key | 否 | 由客户端生成的唯一幂等键，用于安全重试同一次配对请求。 |

## 请求体参数

| 参数 | 类型 | 是否必填 | 说明 |
| --- | --- | --- | --- |
| code | string | 是 | Channel 消息中显示的 6 位配对码。 |
| identity_id | string | 是 | 要绑定的 Forward Identity ID。 |
| template_id | string | 是 | 要绑定的 Forward Template ID。 |

## 示例请求

```bash theme={null}
curl -s -X POST 'https://api.qoder.com.cn/api/v1/forward/channel_pairings' \
  -H "Authorization: Bearer $QODER_PAT" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: pairing-K7MP92" \
  -d '{
  "code": "K7MP92",
  "identity_id": "idn_019eabc123",
  "template_id": "tmpl_workspace_dev"
}'
```

## 示例响应

**HTTP 200 OK**

```json theme={null}
{
  "id": "pair_019eabc123",
  "type": "channel_pairing",
  "channel_id": "channel_019eabc123",
  "identity_id": "idn_019eabc123",
  "template_id": "tmpl_workspace_dev",
  "status": "active",
  "paired_at": "2026-07-16T10:00:00Z"
}
```

## 响应字段

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| id | string | Pairing ID，解除配对时使用。 |
| type | string | 固定为 `channel_pairing`。 |
| channel_id | string | Channel ID。 |
| identity_id | string | 已绑定的 Forward Identity ID。 |
| template_id | string | 已绑定的 Forward Template ID。 |
| status | string | 配对成功时为 `active`。 |
| paired_at | string | 配对完成时间。 |

## 错误码

| HTTP | Type | 触发条件 |
| --- | --- | --- |
| 400 | `invalid_request_error` | 配对码格式无效、不存在，或对应 Channel 不是 `pairing` 模式。 |
| 401 | `authentication_error` | PAT 无效或已过期。 |
| 404 | `not_found_error` | Channel、Identity 或 Template 不存在或当前调用方不可见。 |
| 409 | `conflict_error` | 配对码已绑定其他 Identity 或 Template。 |

## 备注

* 服务端使用 PAT 解析的 `user_id` 与规范化后的 `code` 定位待配对记录，请求不需要 `channel_id`。
* 配对码在同一用户范围内唯一，响应继续返回服务端解析出的 `channel_id`。
* 同一配对码重复提交相同 Identity 和 Template 时幂等返回已有 Pairing；任一绑定值不同都返回冲突。
* Channel 是传输连接；Pairing 才是该 direct/room 范围实际使用的执行上下文绑定。
* 配对成功后，Forward 会尽力向触发配对的原会话发送成功通知；通知失败不会回滚 Pairing。

## 相关

<CardGroup cols={2}>
  <Card title="创建 Channel" icon="plus" href="/cloud-agents/api/channels/create" />
  <Card title="解除 Channel 配对" icon="unlink" href="/cloud-agents/api/channels/unpair" />
</CardGroup>
