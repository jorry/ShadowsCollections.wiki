Tinker:                      
  https://github.com/Tencent/tinker

开发人员请认真阅读：    
  https://github.com/Tencent/tinker/wiki

  https://github.com/Tencent/tinker/issue

---

####黑马[完整的一套流程](https://drive.google.com/open?id=0B8ZZ3OYFn2moT3FNbUhmT1pxMm8)

---
####采集单个用户的信息
[具体流程 1.](https://drive.google.com/open?id=0B8ZZ3OYFn2moeHc0ZGZ3ZmdJUHc)

[具体流程2](https://drive.google.com/open?id=0B8ZZ3OYFn2moNHA4NkdqNFM3bEU)
* 通过push形式下发通知
* app到指定的地址获取dex文件或者其他形式的文件
* app更新代码（前后台切换或者锁屏/开屏可以更新apk代码）
* 等待用户使用此页面的app
* 页面销毁后，上传用户行为到Server并解析存储到数据库
* 后台管理页面来读取数据库把用户行为展示出来
* 排查用户的行为后更新通过热修复来修复此问题或者等待下次发版

---

人员分配：
     2人完成Tinker 的demo 运行
     1人负责接口,数据库
     1人负责后台管理页面的制作

石大人，Chuck  完成Tinker的集成      截止日期：10月21日之前完成
球哥：   完成个人信息采集功能的业务流程设计以及相关资源的协调   10月19日
韩：     完成资源采集的Native端的相关工作
高：     等我文档完成后，开始完成相关工作

---

10月24日，开始调试。开始做下个功能的实现

---

####需要统计哪些数据(用户的行为,从进入页面开始，每一步都需要统计,直到退出页面)
* 用户网络请求/服务器返回的数据
* 设备类型
* 当前网络请求
* 进入页面后，用户的点击事件

###TODO
* 需要推送账号，用于通知app获取补丁代码
* 需要服务器：1. 获取补丁安装包。2. 上传被统计的卖点代码
* 需要确定服务器用node写还是java
