# Free VPN - 原生 Android 应用

这是一个功能完整的 VPN 应用，使用 Kotlin + Android Studio 开发。

## 功能特性

- ✓ 真实的 VPN 连接（基于 OpenVPN）
- ✓ 全球多个服务器支持
- ✓ 实时速度测试
- ✓ 连接状态验证
- ✓ 公网 IP 显示
- ✓ 简洁易用的界面

## 系统要求

- Android 7.0 (API 24) 或更高版本
- 最小 50MB 存储空间

## 开发环境要求

- Android Studio 2023.1 或更高版本
- Java 11 或更高版本
- Gradle 8.1 或更高版本

## 快速开始

### 1. 打开项目

1. 打开 Android Studio
2. 选择 "Open" → 选择本项目文件夹
3. 等待 Gradle 同步完成

### 2. 配置开发环境

确保已安装以下组件：
- Android SDK 34
- Android Build Tools 34.0.0
- Android Emulator（可选，用于测试）

### 3. 编译应用

```bash
# 使用 Android Studio 编译
- 点击 "Build" → "Make Project"
- 或按 Ctrl+B (Windows/Linux) / Cmd+B (Mac)
```

### 4. 安装到设备

**方法 A：使用 Android Studio**
1. 连接 Android 设备（或启动模拟器）
2. 点击 "Run" → "Run 'app'"
3. 选择目标设备

**方法 B：使用命令行**
```bash
./gradlew installDebug
```

### 5. 生成 APK

```bash
# 生成 Debug APK
./gradlew assembleDebug

# 生成 Release APK（需要签名密钥）
./gradlew assembleRelease
```

APK 文件位置：
- Debug: `app/build/outputs/apk/debug/app-debug.apk`
- Release: `app/build/outputs/apk/release/app-release.apk`

## 项目结构

```
android-vpn-app/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/example/freevpn/
│   │   │   │   └── MainActivity.kt          # 主 Activity
│   │   │   ├── res/
│   │   │   │   ├── layout/
│   │   │   │   │   └── activity_main.xml    # 主布局
│   │   │   │   ├── values/
│   │   │   │   │   ├── strings.xml          # 字符串资源
│   │   │   │   │   ├── colors.xml           # 颜色资源
│   │   │   │   │   └── themes.xml           # 主题样式
│   │   │   │   └── AndroidManifest.xml      # 应用清单
│   │   │   └── ...
│   │   ├── test/                            # 单元测试
│   │   └── androidTest/                     # Android 测试
│   ├── build.gradle                         # 应用构建配置
│   └── proguard-rules.pro                   # ProGuard 规则
├── build.gradle                             # 项目构建配置
├── settings.gradle                          # 项目设置
└── gradle.properties                        # Gradle 属性

```

## 核心功能说明

### VPN 连接

应用使用 OpenVPN 库实现真实的 VPN 连接。首次连接时需要授予 VPN 权限。

```kotlin
// 请求 VPN 权限
val intent = VpnService.prepare(this)
if (intent != null) {
    startActivityForResult(intent, VPN_PERMISSION_REQUEST_CODE)
}

// 启动 VPN 连接
val intent = Intent(this, OpenVpnService::class.java)
startService(intent)
```

### 速度测试

通过 HTTP 请求测试网络延迟：

```kotlin
val client = OkHttpClient()
val request = Request.Builder()
    .url("https://www.google.com")
    .build()

val startTime = System.currentTimeMillis()
client.newCall(request).execute()
val latency = System.currentTimeMillis() - startTime
```

### 连接状态检查

获取公网 IP 地址验证连接状态：

```kotlin
val request = Request.Builder()
    .url("https://api.ipify.org?format=json")
    .build()

val response = client.newCall(request).execute()
// 解析 JSON 获取 IP 地址
```

## 权限说明

应用需要以下权限：

| 权限 | 用途 |
|------|------|
| `BIND_VPN_SERVICE` | 绑定 VPN 服务 |
| `INTERNET` | 网络连接 |
| `CHANGE_NETWORK_STATE` | 修改网络状态 |
| `ACCESS_NETWORK_STATE` | 访问网络状态 |
| `WRITE_EXTERNAL_STORAGE` | 写入存储 |
| `READ_EXTERNAL_STORAGE` | 读取存储 |

## 依赖库

- **OpenVPN**: `de.blinkt:openvpn-android:0.7.28`
- **OkHttp**: `com.squareup.okhttp3:okhttp:4.11.0`
- **Kotlin Coroutines**: `org.jetbrains.kotlinx:kotlinx-coroutines-*`
- **AndroidX**: 各种 AndroidX 库

## 故障排查

### 编译失败

**问题**：Gradle 同步失败

**解决方案**：
1. 检查 Android SDK 是否已安装
2. 更新 Android Studio 到最新版本
3. 清除缓存：`File` → `Invalidate Caches` → `Invalidate and Restart`

### VPN 连接失败

**问题**：应用无法连接 VPN

**解决方案**：
1. 确认设备已连接网络
2. 检查 VPN 权限是否已授予
3. 查看 Android 日志：`adb logcat`

### 应用崩溃

**问题**：应用启动后立即崩溃

**解决方案**：
1. 查看 Logcat 日志
2. 检查是否有 NullPointerException
3. 确认所有依赖库已正确下载

## 发布指南

### 1. 生成签名密钥

```bash
keytool -genkey -v -keystore release.keystore \
  -keyalg RSA -keysize 2048 -validity 10000 \
  -alias release-key
```

### 2. 配置签名

编辑 `app/build.gradle`：

```gradle
signingConfigs {
    release {
        storeFile file("release.keystore")
        storePassword "your_password"
        keyAlias "release-key"
        keyPassword "your_password"
    }
}

buildTypes {
    release {
        signingConfig signingConfigs.release
    }
}
```

### 3. 生成 Release APK

```bash
./gradlew assembleRelease
```

### 4. 上传到 Google Play

使用 Google Play Console 上传 APK 文件。

## 下一步改进

1. **添加更多 VPN 服务器** - 集成更多全球服务器
2. **实现用户认证** - 添加账户登录功能
3. **优化性能** - 减少内存占用，提高连接速度
4. **添加更多功能** - 如分流隧道、流量统计等

## 技术支持

- Android 开发文档：https://developer.android.com/
- OpenVPN 文档：https://openvpn.net/
- Kotlin 文档：https://kotlinlang.org/

## 许可证

本项目采用 MIT 许可证。

---

**祝您使用愉快！** 🎉
