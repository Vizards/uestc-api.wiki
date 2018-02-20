# 成绩

> 按学年学期获取成绩数据

通过解析 [http://eams.uestc.edu.cn/eams/teach/grade/course/person!search.action](http://eams.uestc.edu.cn/eams/teach/grade/course/person!search.action) 获取成绩数据

#### Url

```
POST /api/user/grade
```

#### Header
|参数|类型|必需|描述|示例|
|---|---|---|---|---|
|`Content-Type`|string|是|`application/json`|`application/json`|
|`Accept`|string|是|`application/json`|`application/json`|
|`Authorization`|string|是| Bearer Token | `Bearer [Your Token]`

#### Body

根据学校学年划分安排，从每年九月到第二年的七月为一个学年，例如，2017.9 - 2018.7 为 2017 - 2018 学年。为简化请求，约定 2017 - 2018 学年的年份为 2017，2016 - 2017 学年的年份为 2016，以此类推。

学期约定为 1、2 两个学期，暑假 - 寒假之间的学期为 1 学期，寒假 - 暑假之间的学期为 2 学期

|    参数    | 类型   | 必需 | 描述                  |
|----------|--------|------|-----------------------|
| `year` | string | 是   | 年份     |
| `semester` | string | 是   | 学期 |

```json
{
	"year": "2017",
	"semester": "1"
}
```

#### Response

```
status: 200 OK
```

```json
{
    "code": 201,
    "data": [
        {
            "name": "生产实习",
            "type": "实践类核心课程",
            "credit": "1",
            "overall": "85",
            "resit": "--",
            "final": "85",
            "gpa": "4"
        },
        ...
        {
            "name": "心理学漫谈",
            "type": "核心通识课程",
            "credit": "2",
            "overall": "89",
            "resit": "--",
            "final": "89",
            "gpa": "4"
        }
    ],
    "time": "2018-02-19T09:59:56Z",
    "msg": "Post Success"
}
```

| 参数名     | 描述  | 类型   |
|------------|-------|--------|
| `data`       | 成绩数据 | Array |
| `data.name` | 课程名称 | String |
| `data.type`       | 课程类型  | String |
| `data.credit` | 学分 | String |
| `data.overall`        | 总评成绩 | String |
| `data.resit`        | 补考总评 | String |
| `data.final`        | 最终成绩 | String |
| `data.gpa`        | 绩点 | String |


