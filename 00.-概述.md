## 开发说明

1. 应用基于 [Egg.js](https://eggjs.org) 框架开发，Node 版本应高于 v8.0.0

2. MongoDB 默认使用的 Database 名称是 `uestc`，可在 `config.default.js` 文件中修改 MongoDB 的配置

3. 处于 `dev` 分支的代码目前处于活跃更新中，有些更新可能更改默认的 API 请求行为，请留意

4. 高频率请求教务系统会导致 IP 被冻结，特提供了配置 HTTP(S) 代理的选项，实际使用时请注意调用频率

## API 列表

> 为保证数据安全，建议线上 API 仅接受 HTTPS 请求

### 1. 标准 API

|URL|功能|请求方式|访问是否<br>需要鉴权<br>（TOKEN）|数据格式|文档|
|:---:|:---:|:---:|:---:|:---:|:---:|
|`/api/user/login`|使用学号、密码<br>登录统一身份认证系统|POST|NO|`application/json`|[登录](https://github.com/Vizards/uestc-api/wiki/01.-%E7%99%BB%E5%BD%95)|
|`/api/user/exit`|退出登录|POST|YES|`application/json`|[退出登录](https://github.com/Vizards/uestc-api/wiki/02.-%E9%80%80%E5%87%BA%E7%99%BB%E5%BD%95)|
|`/api/user/delete`|删除账号信息<br>停止服务|POST|NO|`application/json`|[删除账户](https://github.com/Vizards/uestc-api/wiki/03.-%E5%88%A0%E9%99%A4%E8%B4%A6%E6%88%B7)|
|`/api/user/profile`|获取个人信息|GET|YES|`application/json`|[获取个人信息](https://github.com/Vizards/uestc-api/wiki/03.-%E5%88%A0%E9%99%A4%E8%B4%A6%E6%88%B7)|
|`/api/user/profile`|设置账户信息|POST|YES|`application/json`|[设置个人信息](https://github.com/Vizards/uestc-api/wiki/05.-%E8%AE%BE%E7%BD%AE%E4%B8%AA%E4%BA%BA%E4%BF%A1%E6%81%AF)|
|`/api/user/course`|按学年学期<br>获取用户课程表|POST|YES|`application/json`|[课程](https://github.com/Vizards/uestc-api/wiki/06.-%E8%AF%BE%E7%A8%8B)|
|`/api/user/exam`|按学年学期<br>获取用户考试安排数据|POST|YES|`application/json`|[考试](https://github.com/Vizards/uestc-api/wiki/07.-%E8%80%83%E8%AF%95)|
|`/api/user/grade`|按学年学期<br>获取用户成绩数据|POST|YES|`application/json`|[成绩](https://github.com/Vizards/uestc-api/wiki/08.-%E5%AD%A6%E6%9C%9F%E6%88%90%E7%BB%A9)|
|`/api/use`<br>`r/usualGrade`|按学年学期<br>获取用户平时成绩数据|POST|YES|`application/json`|[平时成绩](https://github.com/Vizards/uestc-api/wiki/09.-%E5%B9%B3%E6%97%B6%E6%88%90%E7%BB%A9)|
|`/api/user/grade`|获取用户<br>所有学期<br>成绩数据|GET|YES|`application/json`|[所有成绩](https://github.com/Vizards/uestc-api/wiki/10.-%E6%89%80%E6%9C%89%E6%88%90%E7%BB%A9)|
|`/api/user/gpa`|获取用户<br>所有学期<br>成绩统计数据<br>包括绩点（GPA）|GET|YES|`application/json`|[成绩统计](https://github.com/Vizards/uestc-api/wiki/11.-%E6%88%90%E7%BB%A9%E7%BB%9F%E8%AE%A1)|
|`/api/living/ecard`|获取一卡通信息|GET|YES|`application/json`|[一卡通](https://github.com/Vizards/uestc-api/wiki/12.-%E8%8E%B7%E5%8F%96%E4%B8%80%E5%8D%A1%E9%80%9A%E4%BF%A1%E6%81%AF)|
|`/api/living/bill`|查询消费账单|POST|YES|`application/json`|[账单](https://github.com/Vizards/uestc-api/wiki/13.-%E8%B4%A6%E5%8D%95)|
|`/api/liv`<br>`ing/electricity`|获取宿舍电费信息|POST|NO|`application/json`|[电费](https://github.com/Vizards/uestc-api/wiki/14.-%E7%94%B5%E8%B4%B9)|
|`/api/extra/traffic`|出行信息|GET|NO|`text/html`|[其他](https://github.com/Vizards/uestc-api/wiki/15.-%E5%85%B6%E4%BB%96#%E6%A0%A1%E8%BD%A6%E6%95%99%E8%81%8C%E5%B7%A5%E7%8F%AD%E8%BD%A6396-%E8%B7%AF%E5%85%AC%E4%BA%A4%E8%BD%A6b120-%E8%B7%AF%E5%85%AC%E4%BA%A4%E8%BD%A6%E6%97%B6%E5%88%BB%E8%A1%A8)|
|`/api/extra/traffic`|联系信息|GET|NO|`text/html`|[其他](https://github.com/Vizards/uestc-api/wiki/15.-%E5%85%B6%E4%BB%96#%E5%AD%A6%E6%A0%A1%E5%90%84%E9%83%A8%E9%97%A8%E5%8A%9E%E5%85%AC%E5%AE%A4%E8%81%94%E7%B3%BB%E6%96%B9%E5%BC%8F)|
|`/api/extra/info`|教务处常用信息|GET|NO|`text/html`|[其他](https://github.com/Vizards/uestc-api/wiki/15.-%E5%85%B6%E4%BB%96#%E6%95%99%E5%8A%A1%E5%A4%84%E5%B8%B8%E7%94%A8%E4%BF%A1%E6%81%AF)|
|`/api/extra/stu`|教务处<br>教学管理公告|GET|NO|`text/html`|[其他](https://github.com/Vizards/uestc-api/wiki/15.-%E5%85%B6%E4%BB%96#%E6%95%99%E5%8A%A1%E5%A4%84%E6%95%99%E5%AD%A6%E7%AE%A1%E7%90%86%E5%85%AC%E5%91%8A)|
|`/api/extra/edu`|教务处<br>教研教改公告|GET|NO|`text/html`|[其他](https://github.com/Vizards/uestc-api/wiki/15.-%E5%85%B6%E4%BB%96#%E6%95%99%E5%8A%A1%E5%A4%84%E6%95%99%E7%A0%94%E6%95%99%E6%94%B9%E5%85%AC%E5%91%8A)|
|`/api/extr`<br>`a/communication`|教务处<br>实践交流公告|GET|NO|`text/html`|[其他](https://github.com/Vizards/uestc-api/wiki/15.-%E5%85%B6%E4%BB%96#%E6%95%99%E5%8A%A1%E5%A4%84%E5%AE%9E%E8%B7%B5%E4%BA%A4%E6%B5%81%E5%85%AC%E5%91%8A)|
|`/api/extra/news`|教务处<br>教学新闻|GET|NO|`text/html`|[其他](https://github.com/Vizards/uestc-api/wiki/15.-%E5%85%B6%E4%BB%96#%E6%95%99%E5%8A%A1%E5%A4%84%E6%95%99%E5%AD%A6%E6%96%B0%E9%97%BB)|
|`/api/extra/room`|空闲教室查询|GET|NO|`text/html`|[其他](https://github.com/Vizards/uestc-api/wiki/15.-%E5%85%B6%E4%BB%96#%E7%A9%BA%E9%97%B2%E6%95%99%E5%AE%A4%E6%9F%A5%E8%AF%A2)|
|`/api/extra/today-course`|当日课程查询|GET|NO|`text/html`|[其他](https://github.com/Vizards/uestc-api/wiki/15.-%E5%85%B6%E4%BB%96#%E5%BD%93%E6%97%A5%E8%AF%BE%E7%A8%8B%E6%9F%A5%E8%AF%A2)|
|`/api/extra/search-course`|全校课程查询|GET|NO|`text/html`|[其他](https://github.com/Vizards/uestc-api/wiki/15.-%E5%85%B6%E4%BB%96#%E5%85%A8%E6%A0%A1%E8%AF%BE%E7%A8%8B%E6%9F%A5%E8%AF%A2)|
|`/api/extra/search-teacher`|教师信息查询|GET|NO|`text/html`|[其他](https://github.com/Vizards/uestc-api/wiki/15.-%E5%85%B6%E4%BB%96#%E6%95%99%E5%B8%88%E4%BF%A1%E6%81%AF%E6%9F%A5%E8%AF%A2)|

### 2. 开发者 API

|URL|功能|请求方式|访问是否<br>需要鉴权<br>（TOKEN）|数据格式|文档|
|:---:|:---:|:---:|:---:|:---:|:---:|
|`/api/dev/idas`|使用学号、密码<br>获取教务系统<br>Cookies|POST|NO|`application/json`|[教务系统 Cookies](https://github.com/Vizards/uestc-api/wiki/16.-%E5%BC%80%E5%8F%91%E8%80%85#%E8%8E%B7%E5%8F%96%E6%95%99%E5%8A%A1%E7%B3%BB%E7%BB%9F%E7%BD%91%E7%AB%99-cookies)|
|`/api/dev/ecard`|使用学号、密码<br>获取一卡通<br>Cookies|POST|NO|`application/json`|[一卡通 Cookies](https://github.com/Vizards/uestc-api/wiki/16.-%E5%BC%80%E5%8F%91%E8%80%85#%E8%8E%B7%E5%8F%96%E4%B8%80%E5%8D%A1%E9%80%9A%E7%BD%91%E7%AB%99-cookies)|
|`/api/liv`<br>`ing/electricity`|获取宿舍电费信息|POST|NO|`application/json`|[电费](https://github.com/Vizards/uestc-api/wiki/14.-%E7%94%B5%E8%B4%B9)|

## 响应格式

| 名称     | 类型      | 说明  |
|-------|----------|---|
| `code`   | number       | 状态码 |
| `msg`    | string    | 请求成功信息 |
| `err` | string | 错误信息 |
| `data` | mixed    | 响应结果  |
| `time`   | timestamp | UTC 时间戳 |

## HTTP 状态码

对于所有框架可以捕获的服务端错误，服务端都会返回 `200 OK`，具体状态信息将显示在响应 body 的 `code` 和 `err` 中，下表的状态码特指响应 body 的 `code`。

| 状态码 | 状态信息              | 请求方式 | 说明                                                                      |
|--------|-----------------------|--------------|---------------------------------------------------------------------------|
| 200    | OK                    | [GET]        | 服务器成功返回用户请求的<br>数据，该操作是幂等的（Idempotent）                |
| 201    | Created               | [POST]       | 用户新建或修改或删除数据成功                                              |
| 202    | Accept                | [POST]          | 定时任务已经进入后台排队                                                  |
| 400    | Invalid Request       | [*]          | 用户发出的请求参数错误/没有通过验证                                       |
| 401    | Unauthorized          | [*]          | 用户没有权限，一般为 Token 错误                                           |
| 403    | Forbidden             | [*]          | 由于后方教务系统等非常<br>不稳定，**故用 403 特指一些可以捕获的后方系统错误** |
| 404    | Not Found             | [*]          | 用户发出的请求针对的是不存在的<br>记录，服务器没有进行操作，该操作是幂等的    |
| 406    | Not Acceptable        | [GET]        | 用户请求的格式不可得（比如用户请求 XML 格式，但是只有 JSON 格式）         |
| 500    | Internal Server Error | [*]          | 服务器发生错误，用户将无法判断发出的请求是否成功                          |

## 数据库表结构

1. 不在数据库中保存非必要的有关用户隐私的数据，如课程、成绩、一卡通等信息，将缓存功能交给客户端

2. 由于一卡通数据源网站已更换为学校官方网站，因此取消了 xifus 用户表，请知悉

#### users 用户表

| 字段         | 类型   | 说明                                                      |
|--------------|--------|-----------------------------------------------------------|
| username     | String | 学号                                                      |
| finalCookies | String | 教务系统 Cookies                                          |
| avatarUrl    | String | 头像 URL                                                 |
| nickName     | String | 昵称                                                     |
| bio          | String | 签名/一句话说明                                            |
| createdAt    | Date   | 数据创建时间                                              |
| updatedAt    | Date   | 数据更新时间                                              |

## 部分依赖框架/库

1. [Egg.js](https://eggjs.org)

2. [cheerio](https://github.com/cheeriojs/cheerio)

3. [moment](https://momentjs.cn)

4. [request-promise-native](https://github.com/request/request-promise-native)

5. [underscore](http://underscorejs.org)

> 对于 Egg 框架中没有详细说明的内容，可以在 [Egg.js 官网](https://eggjs.org) 查阅
