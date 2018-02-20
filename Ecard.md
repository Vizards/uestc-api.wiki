# 一卡通

查询一卡通基本信息

#### Url

```
GET /api/xifu/ecard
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
        "balance": "34.66",
        "buyer_id": 1234,
        "card_status": "正常",
        "memo": "查询成功",
        "retcode": 0,
        "school_id": 1,
        "student_name": YOUR_STU_NAME,
        "student_no": YOUR_STU_NO
    },
    "time": "2018-02-19T11:39:12Z",
    "msg": "Get Success"
}
```

| 参数名     | 描述  | 类型   |
|------------|-------|--------|
| `data.balance`| 一卡通余额 | String |
| `data.buyer_id` | 喜付给每个账户分配的唯一标识码 | Number |
| `data.card_status`    | 一卡通状态，挂失/正常  | String |
| `data.memo` | 查询状态 | String |
| `data.retcode` | 返回码 | Number |
| `data.school_id`        | 喜付给学校分配的唯一标识，<br>电子科大为 1  | Number |
| `data.student_name`        | 喜付账户实名的学生姓名 | String |
| `data.student_no`        | 喜付账户绑定的学生学号 | String |


