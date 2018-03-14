# 其他

`/api/extra/` 的 4 个 API 目前都考虑作为应用内 webview 提供给客户端，都无需鉴权，直接请求即可。

如果您有兴趣提供相同功能的数据接口，欢迎 [Pull Request](https://github.com/Vizards/uestc-api/pull)

### 出行信息

**注：清水河畔偶尔会关闭外网访问（比如开会期间），当服务器位于外网时此 API 将会失效**

```
GET /api/extra/traffic 
```

直接获取自 [校车 396 路 通勤车时刻表 - 新生专区 -  清水河畔－电子科技大学官方论坛](http://www.uesct.edu.cn/bus)

外挂了一个 CSS 文件，方便移动设备浏览


### 教务处学生通知

```
GET /api/extra/notification
```

访问后将 302 至 [http://wx.jwc.uestc.edu.cn/wx/SchAbout!findNewsInfo.action?partId=37,62,4028811d56bccc720156bcf9a16f0004,4028811d5688c21501568db010930007](http://wx.jwc.uestc.edu.cn/wx/SchAbout!findNewsInfo.action?partId=37,62,4028811d56bccc720156bcf9a16f0004,4028811d5688c21501568db010930007)

### 学校联系方式

```
GET /api/extra/contact
```

访问后将 302 至 [http://wx.jwc.uestc.edu.cn/wx/SchAbout!findWxInfo.action?t=104](http://wx.jwc.uestc.edu.cn/wx/SchAbout!findWxInfo.action?t=104)

### 学院信息

```
GET /api/extra/dept
```

访问后将 302 至 [http://wx.jwc.uestc.edu.cn/wx/SchAbout!getWxInfo.action?t=103](http://wx.jwc.uestc.edu.cn/wx/SchAbout!getWxInfo.action?t=103)




