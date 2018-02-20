# 删除账户

1. 删除数据库 _User 表中对应数据
2. 删除数据库 Xifu 表中对应数据
3. 终止所有定时任务
4. 不影响统一身份认证系统账户、喜付账户的正常使用

#### Url

```bash
POST /api/user/delete
```

#### Header
|参数|类型|必需|描述|示例|
|---|---|---|---|---|
|`Content-Type`|string|是|`application/json`|`application/json`|
|`Accept`|string|是|`application/json`|`application/json`|


#### Body

安全起见，删除账户需要重新验证统一身份认证系统的账号和密码，不能通过 Token 认证删除

|    参数    | 类型   | 必需 | 描述                  |
|----------|--------|------|-----------------------|
| `username` | string | 是   | 学号/录取通知书号     |
| `password` | string | 是   | 密码，不少于 6 个字符 |

```json
{
    "username": "YOUR_STUDENT_NO",
    "password": "YOUR_PASSWORD"
}
```

#### Response

```
status: 200 OK
```

```json
{
    "code": 201,
    "data": "已删除账户 {YOUR_STUDENT_NO}",
    "time": "2018-02-14T14:40:50Z",
    "msg": "Post Success"
}
```

