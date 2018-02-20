# 订阅通知

1. 一卡通余额低于某个设定金额时，通过极光推送推送通知
2. 房间电费余额低于某个设定金额时，通过极光推送推送通知

#### Url

```
POST /api/xifu/subscribe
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
| `type` | string | 是   | 需要订阅的提醒类型，只能为 `ecard` 或 `electricity`    |
| `limit` | number | 是 | 最低金额，检测到余额低于此金额时推送通知 |
| `platform` | string | 是 | 需要推送的客户端平台，只能为 `ios` 或 `android` |
| `registration_id` | string | 是 | 由极光推送 SDK 生成的用于设备识别的 `registration_id` |

```json
{
	"type": "ecard",
	"limit": 10,
	"platform": "ios",
	"registration_id": "1212312312312121"
}
```

#### Response

```json
{
    "code": 201,
    "data": "成功添加了定时任务",
    "time": "2018-02-19T14:00:30Z",
    "msg": "Post Success"
}
```

#### Note

1. 添加定时任务是异步的操作，极光推送没有提供很好的办法去确认 `registration_id` 参数的有效性。为了防止添加无效的定时任务，要求客户端确保 `registration_id` 有效

2. 本地开发时，定时任务默认为每分钟执行 1 次，你可以在配置文件中修改定时任务的执行频率

3. 定时任务是通过系统 `cron` 来管理和执行的，因此 Windows 开发环境可能不支持。流程如下：

    - 客户端请求外部接口 `POST /api/xifu/subscribe`，调用 subscribe 服务
    - subscribe 服务会设定一个系统定时任务，定时请求 `POST /api/xifu/cron` 内部接口，调用 cron 服务
    - cron 服务中执行检查是否满足推送条件、执行推送

4. `POST /api/xifu/cron` 是一个内部接口，为了防止外部非法调用，请求的 Body 中加入了一个 `cronMasterKey` 参数，这个参数是配置文件中的 `config.keys`




