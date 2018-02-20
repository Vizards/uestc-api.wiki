# 绩点

> 获取每个学期的科目数、总学分、总绩点，以及所有学期的科目总数、总学分、总绩点统计数据

通过解析 [http://eams.uestc.edu.cn/eams/teach/grade/course/person!historyCourseGrade.action?projectType=MAJOR](http://eams.uestc.edu.cn/eams/teach/grade/course/person!historyCourseGrade.action?projectType=MAJOR) 获取

#### Url

```
GET /api/user/gpa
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
        "2015_2": {
            "subject": "8",
            "credit": "24",
            "gpa": "3.5"
        },
        "2015_1": {
            "subject": "10",
            "credit": "25",
            "gpa": "3.58"
        },
        ...
        "sum": {
            "subject": "52",
            "credit": "126.5",
            "gpa": "3.68"
        }
    },
    "time": "2018-02-19T10:21:07Z",
    "msg": "Get Success"
}
```

| 参数名     | 描述  | 类型   |
|------------|-------|--------|
| `data.{year}_{semester}.subject`| 学期考试门数 | String |
| `data.{year}_{semester}.credit` | 学期获得的总学分 | String |
| `data.{year}_{semester}.gpa`    | 学期平均绩点  | String |
| `data.sum.subject` | 总门数 | String |
| `data.sum.credit`        | 总学分 | String |
| `data.sum.gpa`        | 平均绩点 | String |

#### Note

`data` 中的学期数据是乱序的 





