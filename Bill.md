# 账单

查看近 30 天的一卡通消费流水

#### Url

```
GET /api/xifu/bill
```

#### Header
|参数|类型|必需|描述|示例|
|---|---|---|---|---|
|`Content-Type`|string|是|`application/json`|`application/json`|
|`Accept`|string|是|`application/json`|`application/json`|
|`Authorization`|string|是| Bearer Token | `Bearer [Your Token]`

#### Response

```
status: 200 OK
```

```json
{
    "code": 200,
    "data": {
        "total_consume": "0.00",
        "total_recharge": "0.00",
        "consumes": []
    },
    "time": "2018-02-19T11:47:39Z",
    "msg": "Get Success"
}
```


