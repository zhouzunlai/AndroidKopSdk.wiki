## 1 开始嵌入SDK
### 安装和部署
欢迎使用思建科技Android开放平台SDK，您可以按照下面6步开始SDK的部署。

#### Step 1 获取AppKey

开发者通过开放平台注册app信息，并获取appid以及appsecret&nbsp;[点此注册](http://open.kartor.cn/)

名称　　　　　　　&nbsp;&nbsp;类型

appid　　　　　　　String

appsecret　　　　　&nbsp;String

#### Step 2 向工程中导入SDK(依赖方式)

（为了让开发者方便快捷的接入我们的SDK，我们已将SDK集成进入项目工程中（位于cstonlibray中JniLibs目录中（CstSDKV1.4.1.1.jar）），开发者只需将我们的工程拷贝到您的工程目录下，并添加依赖，就可以方便的使用我们的Sdk了）

下载SDK压缩包，解压至本地目录，将其中cstonlibray复制到您的应用工程根目录中。以Studio为例：右键点击工程根目录→选择open Module Settings → Dependencies →Libraries →点击右边+号…选择Module Dependency→ 选择我们刚才导入的cstonlibray 点击“OK”按钮即依赖成功。

#### Step 3 配置AndroidManifest.xml文件

Appkey和渠道设置

Meta-Data　　　　　　　 　　&nbsp;类型　　　　　　　 　　　　　　　用途　　　　　 　　　　　　　        　      　　&nbsp;必选

com.cston.app.APP_Id　 　　　&nbsp;String　 　　　平台提供给每个app的appid，用来对用户进行唯一认证　 　　    　√
  
com.cston.app.APP_SECRET　　String　 　　　平台提供给每个app的appsecret，用来对用户进行唯一认证　 　  &nbsp;  √

#### 权限设置

需要的权限　　　　　 　　　　　　　        　      　  　　  　　  　　　　　　用途　 　　　　　　　        　      　　     　　　　　　 　      　 　      　 　　　必选

INTERNET　　　　　　        　      　  　  　 　 　允许应用程序联网，以便向我们的服务器端发送数据　　 　　        　      　 　      　 　      　 　      　 　      　 　      &nbsp;√

READ_PHONE_STATE	获取用户手机的IMEI，用来唯一的标识用户。(运行在平板上的应用会读取mac地址作为用户的唯一标识)	  √

ACCESS_NETWORK_STATE　　&nbsp;&nbsp;&nbsp;获取设备的网络状态	　　 　　　 　 　　　 　　　 　　　 　　　 　　　 　　        　      　 　      　 　      　 　      　　&nbsp;√

ACCESS_WIFI_STATE　　　　　&nbsp;&nbsp;获取设备的WIFI网络状态	　　 　　　 　 　　　 　　　 　　　 　　　 　　　 　　        　      　 　      　 　      　 　      &nbsp;√

WRITE_EXTERNAL_STORAGE　　获取SD卡信息　　 　　　 　 　　　 　　　 　　　 　　　 　　　 　　        　      　 　      　 　      　 　      　 　      　 　      &nbsp;√

CHANGE_NETWORK_STATE　　&nbsp;&nbsp;获取设备的网络状态	　　 　　　 　 　　　 　　　 　　　 　　　 　　　 　　        　      　 　      　 　      　 　      　　&nbsp;√


