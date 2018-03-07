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
        "total_consume": "5.50",
        "total_recharge": "10.00",
        "consumes": [
            {
                "transtime": "2018-03-06 21:13:26",
                "aftbala": "39.16",
                "amount": "-5.50",
                "position": "硕士20#校园6店超市POS2#",
                "type": "POS消费",
                "befbala": "44.66"
            },
            {
                "transtime": "2018-03-06 21:11:07",
                "aftbala": "44.66",
                "amount": "+10.00",
                "position": "清水河物管风雨球场超市IP机POS100",
                "type": "支付领取",
                "befbala": "34.66"
            },
            {
                "transtime": "2018-02-19 20:21:00",
                "aftbala": "0",
                "amount": "+0.00",
                "position": "电子科技大学",
                "type": "喜付下发",
                "befbala": "0"
            }
        ]
    },
    "time": "2018-03-07T09:47:02Z",
    "msg": "Get Success"
}
```


参数名 | 描述 | 类型
------- | ------- | ------
`data.total_consume` | 30 天内总消费金额（￥）| String
`data.total_recharge` | 30 天内总充值金额（￥）| String
`data.consumes` | 消费数据数组 | Array
`data.consumes[i].transtime` | 此次余额变化时间 | String
`data.consumes[i].aftbala` |  此次余额变化后卡余额 | String
`data.consumes[i].amount` | 此次变化金额 | String
`data.consumes[i].position` | 此次余额变化发生位置 | String
`data.consumes[i].type` | 此次余额变化类型 | String
`data.consumes[i].befbala` | 此次余额变化前卡余额 | String




