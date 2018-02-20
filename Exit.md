# 退出登录

通过携带 Cookies 访问 [http://idas.uestc.edu.cn/authserver/logout?service=/authserver/login
](http://idas.uestc.edu.cn/authserver/logout?service=/authserver/login) 实现退出登录

#### Url

```
POST /api/user/exit
```

#### Header
|参数|类型|必需|描述|示例|
|---|---|---|---|---|
|`Content-Type`|string|是|`application/json`|`application/json`|
|`Accept`|string|是|`application/json`|`application/json`|
|`Authorization`|string|是| Bearer Token | `Bearer [Your Token]`

#### Body

空

#### Response

```
status: 200 OK
```

```json
{
    "code": 201,
    "data": "已成功退出统一身份认证系统",
    "time": "2018-02-19T07:54:14Z",
    "msg": "Post Success"
}
```


