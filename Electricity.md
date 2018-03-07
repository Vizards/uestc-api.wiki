# 电费

查询房间电费信息

#### Url

```
POST /api/xifu/electricity
```

#### Header
|参数|类型|必需|描述|示例|
|---|---|---|---|---|
|`Content-Type`|string|是|`application/json`|`application/json`|
|`Accept`|string|是|`application/json`|`application/json`|
|`Authorization`|string|是| Bearer Token | `Bearer [Your Token]`

#### Body

|    参数    | 类型   | 必需 | 描述                  |
|:----------:|--------|------|-----------------------|
| `room` | string | 是   | 房间代码     |

```js
{
    "room": "YOUR_ROOM_ID", // YOUR_ROOM_ID 可以为空，为空时默认使用喜付 APP 内绑定的房间号
}
```

#### Response

```json
{
    "code": 201,
    "data": {
        "room": "YOUR_ROOM_ID",
        "balance": "16.95",
        "amount": "7.80",
        "stuNo": null,
        "schoolCode": null,
        "feeName": null,
        "endDate": null,
        "remark": null,
        "chargeDetailIds": null,
        "existRoom": "1",
        "status": "1",
        "orgDesc": null
    },
    "time": "2018-02-19T12:57:50Z",
    "msg": "Post Success"
}
```

| 参数名     | 描述  | 类型   |
|------------|-------|--------|
| `data.room`| 房间号 | String |
| `data.balance` | 剩余电量（度） | String |
| `data.amount`    | 剩余电费（￥）  | String |

其余数据均为喜付接口返回的数据，暂时无法确定用途，保险起见一并返回给客户端

#### Note

房间号规则（引用自喜付 APP）：

房间号构成：学历 + 楼栋号 + 单元号 + 房间号

- 本科生学历：1
- 研究生学历：2
- 博士生学历：3

例如：您是博士生住在 1 栋 2 单元 305 房间，那么您需要绑定的房间号则为：30102305

提示：如果您非博士生，单元号忽略不填即可

