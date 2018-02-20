# 退订通知

按类型取消余额警告提醒的推送通知

#### Url

```
POST /api/xifu/unsubscribe
```

#### Header
|参数|类型|必需|描述|示例|
|---|---|---|---|---|
|`Content-Type`|string|是|`application/json`|`application/json`|
|`Accept`|string|是|`application/json`|`application/json`|
|`Authorization`|string|是| Bearer Token | `Bearer [Your Token]`

#### Body

|    参数    | 类型   | 必需 | 描述                  |
|----------|--------|------|-----------------------|
| `type` | string | 是   | 需要退订的提醒类型，只能为 `ecard` 或 `electricity` |

```json
{
    "type": "ecard"
}
```

#### Response

```json
{
    "code": 201,
    "data": "成功取消了定时任务",
    "time": "2018-02-19T14:00:57Z",
    "msg": "Post Success"
}
```

