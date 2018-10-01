# 设置个人信息（头像、昵称、个性签名）

此接口用于设置用户个人信息，目前仅可以设置头像、昵称和个性签名。数据保存在 MongoDB

#### Url

```
POST /api/user/profile
```

#### Header
|参数|类型|必需|描述|示例|
|---|---|---|---|---|
|`Content-Type`|string|是|`application/json`|`application/json`|
|`Accept`|string|是|`application/json`|`application/json`|
|`Authorization`|string|是| Bearer Token | `Bearer [Your Token]`

#### Body

可以单独设置头像、昵称或个性签名，也可以设置其中两个或三个。
至少设置一个，且头像、昵称和个性签名的值不得为空

|参数|类型|必需|描述|
|---|---|---|---|
|`avatarUrl`|string|否|头像图片链接|
|`nickName`|string|否|昵称|
|`bio`|string|否|个性签名|

#### Response

```
status: 200 OK
```

```json
{
    "code": 201,
    "data": "set success",
    "time": "2018-10-01T03:53:56Z",
    "msg": "Post Success"
}
```
