# Hermes-Engine 编译错误问题描述

## 📋 问题现象

在 Xcode 中编译 React Native 0.74.5 项目时，**hermes-engine** 构建失败：

### 错误信息
```
❌ hermes-engine 1 issue
❌ Command PhaseScriptExecution failed with a nonzero exit code
```

### 详细错误日志
```
CMake Error: CMake was unable to find a build program corresponding to "Unix Makefiles"
CMAKE_MAKE_PROGRAM is not set. You probably need to select a different build tool.
CMake Error: CMAKE_C_COMPILER not set, after EnableLanguage
CMake Error: CMAKE_CXX_COMPILER not set, after EnableLanguage
-- Configuring incomplete, errors occurred!
```

### 构建阶段
错误发生在：
```
PhaseScriptExecution [CP-User] [RN] [1] Build Hermesc
```

---

## 🖥️ 环境信息

### 系统环境
- **操作系统**: macOS 15.0 (Sequoia)
- **芯片架构**: Apple Silicon (M1/M2/M3 - arm64)
- **Xcode 版本**: 16.0 (Build 17A400)
- **iOS SDK**: 26.0

### React Native 环境
- **React Native 版本**: 0.74.5
- **CocoaPods 版本**: 最新版
- **Node.js**: v18+
- **目标平台**: iOS 真机 (arm64)
- **新架构**: 已关闭 (`ENV['RCT_NEW_ARCH_ENABLED'] = '0'`)

### 编译工具
- **CMake**: 可能未安装或未正确配置
- **Xcode Command Line Tools**: 已安装
- **编译器**: Xcode 自带的 clang

---

## 📂 项目背景

### 项目类型
React Native 0.74.5 应用，包含原生模块（OCR 功能）

### 依赖情况
- **原生模块**: `react-native-mnn-lib`（自定义 OCR 模块）
- **核心依赖**:
  - MNN 3.2.0 framework（手动集成）
  - OpenCV 4.10.0 framework（手动集成）
  - React Native 0.74.5 及其标准依赖
  - hermes-engine 0.74.5（通过 CocoaPods）

### 项目结构
```
react-native-mnn-lib/
├── example/                    # 测试应用
│   └── ios/
│       ├── MnnLibExample.xcworkspace
│       ├── Podfile
│       └── Pods/
│           └── hermes-engine/  # 构建失败的组件
├── ios/
│   ├── Frameworks/
│   │   └── MNN.framework      # 手动集成
│   ├── MnnLib.h
│   └── MnnLib.mm              # Objective-C++ 桥接代码
└── opencv2.framework          # 手动集成
```

---

## 🔍 问题分析

### 1. hermes-engine 是什么？
- React Native 的 JavaScript 引擎（替代 JSC - JavaScriptCore）
- 优化了启动时间和内存占用
- 需要在构建时通过 CMake 编译 hermesc（Hermes 编译器）

### 2. 为什么会失败？
hermes-engine 在构建时需要：
- ✅ **C/C++ 编译器** - Xcode 已提供
- ❌ **CMake** - 可能未安装或路径未配置
- ❌ **Make/Ninja** - CMake 的构建工具

### 3. 错误发生的时机
```
Build Hermesc → CMake 配置 → 查找编译器 → ❌ 失败
```

### 4. 为什么命令行编译也失败？
```bash
xcodebuild -workspace MnnLibExample.xcworkspace \
  -scheme MnnLibExample \
  -configuration Debug \
  -destination 'generic/platform=iOS' \
  build

# 结果：同样的 hermes-engine 错误
```

---

## 🚫 已尝试的方案

### 方案 1: 禁用代码签名
```bash
CODE_SIGN_IDENTITY="" CODE_SIGNING_REQUIRED=NO CODE_SIGNING_ALLOWED=NO
```
**结果**: ❌ 依然遇到 hermes-engine 错误

### 方案 2: 在 Xcode GUI 中构建
- 配置了开发团队（Development Team）
- 选择了真机设备
- 点击运行按钮
**结果**: ❌ 同样的 hermes-engine CMake 错误

### 方案 3: 清理并重新安装依赖
```bash
rm -rf Pods Podfile.lock
rm -rf ~/Library/Developer/Xcode/DerivedData/*
pod install
```
**结果**: ❌ 问题依旧

---

## ✅ 已成功的部分

### 1. 自定义原生模块编译成功
- ✅ MnnLib 模块编译通过
- ✅ OpenCV 4.10.0 集成成功（NO 宏冲突已解决）
- ✅ MNN 3.2.0 集成成功
- ✅ 所有 C++/Objective-C++ 代码无编译错误

### 2. 大部分 React Native 组件正常
- ✅ React-Core 编译成功
- ✅ React-RCT* 系列组件编译成功
- ✅ 其他第三方库（react-native-image-picker）编译成功

### 3. 只有 hermes-engine 失败
在 58 个 CocoaPods 依赖中，**只有 hermes-engine 1 个失败**

---

## 🤔 疑问点

### 1. 为什么 hermes-engine 需要 CMake？
React Native 0.74.5 要求在构建时编译 hermesc（Hermes 编译器），这个过程需要 CMake。

### 2. 其他人是否遇到此问题？
- 在 M1/M2/M3 Mac 上较常见
- 通常与 CMake 安装或路径配置有关
- Xcode 16.0 是最新版本，可能有兼容性问题

### 3. 为什么 Xcode GUI 也失败？
理论上 Xcode 应该能自动处理工具链，但：
- 可能 CMake 路径未添加到 Xcode 的环境变量
- 或者 CMake 版本不兼容

---

## 💡 可能的解决方案（待验证）

### 方案 A: 安装 CMake
```bash
# 使用 Homebrew 安装
brew install cmake

# 验证安装
cmake --version
which cmake

# 重启 Xcode
```

### 方案 B: 安装/重装 Command Line Tools
```bash
# 重新安装
sudo rm -rf /Library/Developer/CommandLineTools
xcode-select --install

# 验证
xcode-select -p
```

### 方案 C: 禁用 Hermes（改用 JSC）
在 `Podfile` 中：
```ruby
use_react_native!(
  :path => config[:reactNativePath],
  :hermes_enabled => false  # 禁用 Hermes
)
```

然后：
```bash
pod install
```

### 方案 D: 降级 React Native
如果 0.74.5 有兼容性问题，考虑：
- React Native 0.73.x
- React Native 0.72.x

---

## 🎯 期望结果

### 理想情况
- ✅ hermes-engine 构建成功
- ✅ 应用能在真机上运行
- ✅ 可以测试 OCR 功能

### 可接受方案
- ✅ 使用 JSC 替代 Hermes（性能稍差但功能完整）
- ✅ 应用正常运行，OCR 功能可用

---

## 📊 日志和诊断信息

### CMake 检查
```bash
# 检查 CMake 是否安装
which cmake
cmake --version

# 检查环境变量
echo $PATH | grep cmake
```

### Xcode 工具链检查
```bash
# 检查 Command Line Tools
xcode-select -p
xcodebuild -version

# 检查编译器
which clang
clang --version

# 检查 Make
which make
make --version
```

### CocoaPods 诊断
```bash
# 检查 hermes-engine 配置
cd example/ios/Pods/hermes-engine
cat hermes-engine.podspec | grep -A 5 "script_phase"

# 查看构建脚本
ls -la build_host_hermesc/
```

---

## 🆘 求助问题

### 核心问题
**如何在 macOS 15.0 + Xcode 16.0 + Apple Silicon 环境下，成功编译 React Native 0.74.5 的 hermes-engine？**

### 具体问题
1. **CMake 相关**:
   - 是否需要特定版本的 CMake？
   - CMake 路径如何正确配置给 Xcode？
   - 是否需要特殊的 CMake 参数？

2. **Xcode 16.0 兼容性**:
   - React Native 0.74.5 是否与 Xcode 16.0 完全兼容？
   - 是否需要特殊配置或 workaround？

3. **替代方案**:
   - 禁用 Hermes 是否会影响功能？
   - 使用 JSC 的性能损失有多大？
   - 是否有预编译的 hermes-engine binary？

### 次要问题
- 为什么只有 hermes-engine 失败，其他 Pod 都成功？
- M1/M2/M3 Mac 用户是否都遇到此问题？
- 官方文档是否有相关说明？

---

## 📎 附加信息

### 相关链接
- React Native 版本: https://github.com/facebook/react-native/releases/tag/v0.74.5
- Hermes 文档: https://hermesengine.dev/
- 相关 issue: [需要搜索 GitHub Issues]

### 联系方式
- 项目地址: `/Users/milter/react-native-mnn`
- 详细日志: `/tmp/xcode_device_build.log`

---

**创建时间**: 2025-10-15 15:20  
**问题优先级**: 高（阻塞真机测试）  
**影响范围**: 仅影响构建，不影响已编译的代码质量



