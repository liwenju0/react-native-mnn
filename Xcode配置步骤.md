# Xcode 配置和运行步骤

Xcode 已经打开了 `MnnLibExample.xcworkspace`

## 🔧 必须先配置（只需一次）

### 1. 设置开发团队（Development Team）

在 Xcode 中：

1. **选择项目**：点击左侧导航栏最上方的 `MnnLibExample`（蓝色图标）
2. **选择 Target**：在中间栏选择 `MnnLibExample`（应用图标）
3. **打开签名页面**：点击顶部的 `Signing & Capabilities` 标签
4. **勾选自动签名**：确保 `Automatically manage signing` 被勾选
5. **选择团队**：
   - 在 `Team` 下拉菜单中选择你的 Apple ID
   - 如果没有，点击 `Add Account...` 添加你的 Apple ID
   - 使用个人免费账号即可（不需要付费开发者账号）

### 2. 选择设备

在 Xcode 顶部工具栏：
- 点击设备选择器（默认显示 "Any iOS Device"）
- 选择你连接的 iPhone

---

## 🚀 运行步骤

### 方法 1：使用 Xcode GUI（推荐）

1. **确保已选择真机设备**（顶部工具栏）
2. **点击运行按钮**：点击左上角的 ▶️ 播放按钮
   - 或按快捷键：`Cmd + R`
3. **首次运行会提示**：
   - 在 iPhone 上信任开发者证书
   - 设置 → 通用 → VPN与设备管理 → 开发者应用 → 信任

### 方法 2：使用命令行

配置好团队后，可以用命令行构建：

```bash
cd /Users/milter/react-native-mnn/react-native-mnn-lib/example/ios

# 查看你的团队 ID
security find-identity -v -p codesigning

# 使用你的团队 ID 构建（替换 YOUR_TEAM_ID）
xcodebuild -workspace MnnLibExample.xcworkspace \
  -scheme MnnLibExample \
  -configuration Debug \
  -destination 'generic/platform=iOS' \
  DEVELOPMENT_TEAM=YOUR_TEAM_ID \
  build
```

---

## 🧪 测试 OCR 功能

应用启动后：

1. **加载模型**：
   - 点击 "Load OCR Model" 按钮
   - 等待加载成功提示

2. **测试识别**：
   - 点击 "Take Photo" 拍照
   - 或点击 "Choose from Library" 选择图片
   - 查看识别结果

3. **验证结果**：
   - 检查识别的文字是否正确
   - 对比 Android 版本的结果
   - 查看控制台日志

---

## 📋 常见问题

### Q: "Signing for "MnnLibExample" requires a development team"
**A**: 按照上面的步骤 1 配置开发团队

### Q: "Could not launch MnnLibExample"
**A**: 在 iPhone 上信任开发者证书（设置 → 通用 → VPN与设备管理）

### Q: hermes-engine 构建失败
**A**: 
- 这是已知问题，在 Xcode GUI 中构建时会自动处理
- 或安装构建工具：`xcode-select --install`

### Q: 应用闪退
**A**: 
1. 检查 Xcode 控制台的错误日志
2. 确认模型文件是否正确加载
3. 检查相机和相册权限

---

## 🔍 调试技巧

### 查看日志

在 Xcode 底部的控制台中：
- 查找包含 "COMBINED_OCR" 的日志
- 查找包含 "MnnLib" 的日志
- 检查是否有红色的错误信息

### 断点调试

在 `MnnLib.mm` 中：
- 在 `loadOcrModel` 方法设置断点
- 在 `recognizeImage` 方法设置断点
- 逐步调试查看变量值

### 检查模型文件

在 Xcode 左侧导航栏：
- 展开 `Pods` → `Development Pods` → `MnnLib`
- 查找 `MnnLibModels.bundle`
- 确认包含 `models/ocr/` 目录和 `.mnn` 文件

---

## ✅ 预期结果

成功运行后应该看到：
- ✅ 应用正常启动
- ✅ 可以加载 OCR 模型
- ✅ 可以拍照或选择图片
- ✅ 能够识别图片中的文字
- ✅ 识别结果与 Android 版本一致

---

**创建时间**: 2025-10-15 15:15

