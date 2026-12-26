# 噼里啪啦 Android 工程

这是「噼里啪啦」的 Android Studio 工程源码，目标为 Android 6.0+。它将原播放器界面打包进原生 Android 应用容器，安装后有独立桌面图标，不需要浏览器或添加到主屏幕。

## 构建 APK
1. 在电脑安装 Android Studio（建议稳定版）和 Android SDK Platform 35。
2. Android Studio 选择 Open，打开本目录。
3. 等待 Gradle Sync 完成。
4. 选择 Build > Build Bundle(s) / APK(s) > Build APK(s)。
5. APK 通常生成在 `app/build/outputs/apk/debug/app-debug.apk`。

## 功能与限制
- B站听歌：搜索视频并在线播放声音（访客权限，不登录、不下载）。使用的是非官方接口，可能随时失效，仅供个人使用。
- 收藏和自定义音源名称/URL保存在应用 WebView 的本地存储。
- 不下载音频文件。需要网络连接。
- 不破解会员或抓取受保护音源。
- 本工程目前是可导入 Android Studio 的初版工程，尚未在本环境完成 Android SDK 编译与真机测试。WebView 对后台播放、锁屏媒体控制和部分 HLS 音源的支持有限，不能将这些功能视为已验证。
