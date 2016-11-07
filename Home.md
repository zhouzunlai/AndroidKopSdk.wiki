## 1 开始嵌入SDK
### 安装和部署
欢迎使用思建科技Android开放平台SDK，您可以按照下面4步开始SDK的部署。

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

Meta-Data　　　　　　　 　&nbsp;类型　　　　　　　 　用途

com.cston.app.APP_Id　 　　&nbsp;String　 平台提供给每个app的appid，用来对用户进行唯一认证
  
com.cston.app.APP_SECRET　String　 平台提供给每个app的appsecret，用来对用户进行唯一认证

#### 权限设置

需要的权限　　　　　 　　　　　　　        　      　  　用途

INTERNET　　　　　　        　      　  　  允许应用程序联网，以便向我们的服务器端发送数据

READ_PHONE_STATE　　　　　&nbsp;获取用户手机的IMEI，用来唯一的标识用户。

ACCESS_NETWORK_STATE　　&nbsp;&nbsp;&nbsp;获取设备的网络状态

ACCESS_WIFI_STATE　　　　　&nbsp;&nbsp;获取设备的WIFI网络状态

WRITE_EXTERNAL_STORAGE　　获取SD卡信息

CHANGE_NETWORK_STATE　　&nbsp;&nbsp;获取设备的网络状态

该Manifest文件可参照下载demo中的Manifest文件。由于此项目使用了百度地图进行地图界面展示，在cstonlibray已集成了百度地图SDK，开发者的项目中存在百度地图sdk，可以直接使用项目中提供的百度地图sdk，也可以删除cstonlibray中jnilibs目录下的百度地图相应jar包和so文件，并将cstonlibray中的相关类复制到自己的工程中使用。建议直接使用module：cstonlibray中提供的百度地图sdk，并添加相应依赖！

#### Step 4 在代码中初始化SDK

        SDKInitializer.initialize(this);//初始化百度地图SDK
        Cston.Auth.init(this);//初始化CstSdk
        ImageLoader.getInstance().init(config.build());

由于module中使用了第三方图片加载框架，在application中您也需要初始化该框架，同时初始化百度地图sdk。

## 2 基于SDK数据访问

SDK数据访问接口文档详见：&nbsp;[SDK接口文档](http://open.kartor.cn/page/devdoc.html?page=9)



