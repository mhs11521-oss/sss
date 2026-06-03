# GitHub 上传和自动编译指南

## 第 1 步：创建 GitHub 账户

1. 访问 https://github.com/signup
2. 填写邮箱地址
3. 创建用户名和密码
4. 完成邮箱验证

## 第 2 步：创建新仓库

1. 登录 GitHub
2. 点击右上角的 "+" 图标
3. 选择 "New repository"
4. 填写以下信息：
   - **Repository name**: `android-vpn-app`
   - **Description**: Free VPN Android App
   - **Visibility**: 选择 "Public"
   - 其他选项保持默认
5. 点击 "Create repository"

## 第 3 步：上传项目到 GitHub

### 方法 A：使用 Git 命令（推荐）

如果您已安装 Git，在项目目录运行以下命令：

```bash
# 初始化 Git 仓库
git init

# 添加所有文件
git add .

# 提交文件
git commit -m "Initial commit: Free VPN Android App"

# 添加远程仓库（替换 YOUR_USERNAME 为您的 GitHub 用户名）
git remote add origin https://github.com/YOUR_USERNAME/android-vpn-app.git

# 推送到 GitHub
git branch -M main
git push -u origin main
```

### 方法 B：使用 GitHub Desktop（图形界面）

1. 下载 GitHub Desktop：https://desktop.github.com/
2. 登录您的 GitHub 账户
3. 点击 "File" → "Add Local Repository"
4. 选择 `android-vpn-app` 文件夹
5. 点击 "Publish repository"
6. 选择 "Public"
7. 点击 "Publish Repository"

### 方法 C：直接上传到 GitHub

1. 在 GitHub 仓库页面点击 "Add file" → "Upload files"
2. 将项目文件拖放到页面
3. 点击 "Commit changes"

## 第 4 步：等待自动编译

上传项目后，GitHub Actions 会自动开始编译：

1. 点击仓库的 "Actions" 标签
2. 您会看到 "Build APK" 工作流正在运行
3. 等待编译完成（通常需要 5-10 分钟）

## 第 5 步：下载 APK

编译完成后：

1. 点击最新的 "Build APK" 工作流
2. 在 "Artifacts" 部分找到 "app-debug"
3. 点击下载
4. 解压 ZIP 文件获取 `app-debug.apk`

## 第 6 步：安装到手机

### 方法 A：直接安装（推荐）

1. 将 APK 文件发送到手机
2. 在手机上打开文件管理器
3. 找到 `app-debug.apk` 文件
4. 点击安装
5. 允许安装来自未知来源的应用

### 方法 B：使用 ADB 安装

如果您有 Android SDK 工具：

```bash
adb install app-debug.apk
```

## 常见问题

### Q: 编译失败怎么办？

A: 
1. 检查 "Actions" 标签中的错误日志
2. 查看 "Build APK" 工作流的详细输出
3. 常见原因：
   - 依赖库下载失败 - 重新运行工作流
   - 代码错误 - 修复代码后重新推送

### Q: 如何重新编译？

A:
1. 对项目进行任何更改
2. 使用 `git add .` 和 `git commit` 提交更改
3. 使用 `git push` 推送到 GitHub
4. GitHub Actions 会自动重新编译

### Q: 如何手动触发编译？

A:
1. 点击 "Actions" 标签
2. 选择 "Build APK" 工作流
3. 点击 "Run workflow"
4. 选择分支
5. 点击 "Run workflow"

### Q: APK 文件在哪里？

A:
1. 编译完成后，点击工作流
2. 向下滚动找到 "Artifacts" 部分
3. 点击 "app-debug" 下载

### Q: 如何更新应用？

A:
1. 修改项目代码
2. 提交并推送到 GitHub
3. GitHub Actions 自动编译新版本
4. 下载新的 APK 文件
5. 在手机上卸载旧版本
6. 安装新的 APK 文件

## 下一步

- 修改应用名称、图标等
- 添加更多功能
- 发布到 Google Play Store

## 需要帮助？

- GitHub 文档：https://docs.github.com/
- Git 教程：https://git-scm.com/book/zh/v2
- Stack Overflow：https://stackoverflow.com/questions/tagged/github

---

**祝您使用愉快！** 🚀
