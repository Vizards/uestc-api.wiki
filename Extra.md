# 其他

`/api/extra/` 的 10 个 API 目前都 302 跳转到响应的网页，考虑应当作为应用内 webview 提供给客户端，都无需鉴权，直接请求即可。

如果您有兴趣提供相同功能的数据接口，欢迎 [Pull Request](https://github.com/Vizards/uestc-api/pull)

### 出行信息

**注：清水河畔偶尔会关闭外网访问（比如开会期间），当服务器位于外网时此 API 将会失效**

```
GET /api/extra/traffic 
```

直接获取自 [校车 396 路 通勤车时刻表 - 新生专区 -  清水河畔－电子科技大学官方论坛](http://bbs.uestc.edu.cn/bus)

外挂了一个 CSS 文件，方便移动设备浏览


### 教务处常用信息

```
GET /api/extra/info
```

访问后将 302 至 http://wx.jwc.uestc.edu.cn/wx/toIndex.action

### 教务处教学管理公告

```
GET /api/extra/stu
```

访问后将 302 至 http://wx.jwc.uestc.edu.cn/wx/SchAbout!findNewsInfo.action?partId=37,62,4028811d56bccc720156bcf9a16f0004,4028811d5688c21501568db010930007

### 教务处教研教改公告

```
GET /api/extra/edu
```

访问后将 302 至 http://wx.jwc.uestc.edu.cn/wx/SchAbout!findNewsInfo.action?partId=4028811d54f83c720154ff69e1890002,39

### 教务处实践交流公告

```
GET /api/extra/communication
```

访问后将 302 至 http://wx.jwc.uestc.edu.cn/wx/SchAbout!findNewsInfo.action?partId=38,4028811d5688c21501568daf83b20006

### 教务处教学新闻

```
GET /api/extra/news
```

访问后将 302 至 http://wx.jwc.uestc.edu.cn/wx/SchAbout!findNewsInfo.action?partId=40

### 空闲教室查询

```
GET /api/extra/room
```

访问后将 302 至 https://jwc.uestc.ga/wx/SchAbout!toClassroom.action

### 当日课程查询

```
GET /api/extra/today-course
```

访问后将 302 至 https://jwc.uestc.ga/wx/CourseAbout!toTodayCourse.action

### 全校课程查询

```
GET /api/extra/search-course
```

访问后将 302 至 https://jwc.uestc.ga/wx/CourseAbout!toSearchCourse.action

### 教师信息查询

```
GET /api/extra/search-teacher
```

访问后将 302 至 https://jwc.uestc.ga/wx/SchAbout!toSearchTeach.action


