# 快速开始指南

## 5 分钟快速上手

### 第 1 步：打开项目（1 分钟）

1. 打开 Android Studio
2. 点击 "Open"
3. 选择 `android-vpn-app` 文件夹
4. 等待 Gradle 同步完成

### 第 2 步：配置设备（1 分钟）

**选项 A：使用真实设备**
- 连接 Android 手机到电脑
- 在手机上启用"开发者模式"
- 允许 USB 调试

**选项 B：使用模拟器**
- 在 Android Studio 中创建虚拟设备
- `Tools` → `Device Manager` → `Create Device`

### 第 3 步：编译应用（2 分钟）

1. 点击 Android Studio 顶部的 "Run" 按钮
2. 或按快捷键：
   - Windows/Linux：`Shift + F10`
   - Mac：`Control + R`
3. 选择目标设备
4. 等待编译完成

### 第 4 步：测试应用（1 分钟）

应用启动后，您会看到：
- **VPN 连接** - 点击按钮连接/断开 VPN
- **速度测试** - 测试网络延迟
- **连接状态** - 查看当前 IP 地址

## 常见问题

### Q: 编译时出现错误怎么办？

A: 尝试以下步骤：
1. `File` → `Invalidate Caches` → `Invalidate and Restart`
2. `Build` → `Clean Project`
3. `Build` → `Rebuild Project`

### Q: 如何在真实设备上测试？

A: 
1. 用 USB 线连接设备
2. 在设备上启用"开发者模式"
3. 允许 USB 调试
4. 点击 Android Studio 的 "Run" 按钮

### Q: 如何生成 APK 文件？

A:
1. `Build` → `Build Bundle(s) / APK(s)` → `Build APK(s)`
2. 或在终端运行：`./gradlew assembleDebug`
3. APK 文件位置：`app/build/outputs/apk/debug/app-debug.apk`

### Q: VPN 连接失败怎么办？

A:
1. 确认设备已连接网络
2. 检查是否已授予 VPN 权限
3. 查看 Logcat 日志寻找错误信息

## 项目文件说明

| 文件 | 说明 |
|------|------|
| `MainActivity.kt` | 应用主界面和逻辑 |
| `activity_main.xml` | 应用布局 |
| `AndroidManifest.xml` | 应用配置和权限 |
| `build.gradle` | 依赖库配置 |

## 下一步

1. **阅读完整文档** - 查看 `README.md`
2. **修改应用名称** - 编辑 `AndroidManifest.xml`
3. **添加自定义功能** - 修改 `MainActivity.kt`
4. **发布到 Google Play** - 按照 `README.md` 的发布指南

## 需要帮助？

- Android 官方文档：https://developer.android.com/
- Stack Overflow：https://stackoverflow.com/questions/tagged/android
- GitHub Issues：提交问题

---

**祝您开发愉快！** 🚀
