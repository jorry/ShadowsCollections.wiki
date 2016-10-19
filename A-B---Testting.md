Tinker:                      
  https://github.com/Tencent/tinker

开发人员请认真阅读：    
  https://github.com/Tencent/tinker/wiki

  https://github.com/Tencent/tinker/issue

---

####黑马[完整的一套流程](https://drive.google.com/open?id=0B8ZZ3OYFn2moT3FNbUhmT1pxMm8)

---
#### 接口

sosoApi 

* push

* 提交：请查看“A/B testting 数据提交”

---

#### 具体步骤
* 确定a/b 的人数范围（可分为设备，版本）
* 在数据库中选定此人群
* 下发push，通知用户的设备到server获取需要更新的代码
* 更新程序
* 埋点
* 埋点上传给管理后台，供产品来分析

---

###流程图
![流程图](https://github.com/jorry/ShadowsImage/blob/master/A:B%20Testting/ab.jpg)

---
###后台管理
![后台管理页面](https://github.com/jorry/ShadowsImage/blob/master/A:B%20Testting/A:b.jpg)

---
###后台管理 a / b testting 的数据呈现
![数据呈现](https://github.com/jorry/ShadowsImage/blob/master/A:B%20Testting/A:B%20testting%20%E5%90%8E%E5%8F%B0%E5%91%88%E7%8E%B0.jpg)