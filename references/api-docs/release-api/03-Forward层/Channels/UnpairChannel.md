# 解除 Channel 配对

> 解除 Channel 会话与 Identity 的配对关系。

`DELETE /api/v1/forward/channel_pairings/{pairing_id}`

## 请求头

| Header | 是否必填 | 说明 |
| --- | --- | --- |
| Authorization | 是 | `Bearer <PAT>` |

## 路径参数

| 参数 | 类型 | 是否必填 | 说明 |
| --- | --- | --- | --- |
| pairing_id | string | 是 | 完成配对时返回的 Pairing ID。 |

## 示例请求

```bash theme={null}
curl -s -X DELETE 'https://api.qoder.com.cn/api/v1/forward/channel_pairings/pair_019eabc123' \
  -H "Authorization: Bearer $QODER_PAT"
```

## 示例响应

**HTTP 200 OK**

```json theme={null}
{
  "id": "pair_019eabc123",
  "deleted": true
}
```

## 响应字段

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| id | string | Pairing ID。 |
| deleted | boolean | 是否已解除，成功时为 `true`。 |

## 错误码

| HTTP | Type | 触发条件 |
| --- | --- | --- |
| 401 | `authentication_error` | PAT 无效或已过期。 |

## 备注

* Pairing 不存在或已被解除时仍返回 `deleted=true`。
* 解除后，该会话下次发送消息时会重新收到配对码。

## 相关

<CardGroup cols={2}>
  <Card title="完成 Channel 配对" icon="link" href="/cloud-agents/api/channels/pair" />
  <Card title="获取 Channel" icon="file-text" href="/cloud-agents/api/channels/get" />
</CardGroup>
