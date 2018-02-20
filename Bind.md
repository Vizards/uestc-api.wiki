# 绑定喜付账户

登录喜付账户，获取 Cookies 后保存到数据库中

#### Url

```
POST /api/xifu/bind
```

#### Header
|参数|类型|必需|描述|示例|
|---|---|---|---|---|
|`Content-Type`|string|是|`application/json`|`application/json`|
|`Accept`|string|是|`application/json`|`application/json`|
|`Authorization`|string|是| Bearer Token | `Bearer [Your Token]`

#### Body

|    参数    | 类型   | 必需 | 描述                  |
|-----------|--------|------|-----------------------|
| `mobile` | string | 是   | 喜付账号，必须为手机号     |
| `password` | string | 是   | 喜付账户密码 |

```json
{
    "username": "YOUR_PHONE_NUMBER",
    "password": "YOUR_PASSWORD"
}
```

#### Response

如果之前没有绑定过喜付账号，则会返回：

```json
{
    "code": 201,
    "data": "已将喜付账号与学号 {student_no} 绑定",
    "time": "2018-02-19T11:29:06Z",
    "msg": "Post Success"
}
```

如果此前已经绑定过喜付账号，则会返回：

```json
{
    "code": 201,
    "data": "已更新学号 {student_no} 的喜付账户",
    "time": "2018-02-19T11:29:06Z",
    "msg": "Post Success"
}
```

#### Note

喜付的 Cookies 有过期时间（当前测试为 2018 年 8 月过期），目前还未处理过期时间问题

