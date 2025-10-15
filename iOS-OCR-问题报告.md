# iOS OCR 移植问题报告

## 项目背景

### 目标
将已在 Android 平台成功运行的 OCR 功能移植到 iOS 平台，使用 React Native 框架。

### 技术栈
- **React Native**: 0.74.5
- **核心依赖**: 
  - MNN (推理引擎)
  - OpenCV (图像处理)
- **开发环境**: M1/M2/M3 Mac (arm64 架构)
- **目标平台**: iOS 真机 + 模拟器

### 现有实现
- ✅ Android OCR 已完成并通过验证
- ✅ 使用 C++ 核心引擎（MNN + OpenCV）
- ✅ 通过 JNI 桥接到 React Native (Android)
- ✅ 测试应用正常运行

### 移植策略
采用**最小侵入**方式：
1. 复用 Android 的全部 C++ 核心代码
2. 通过 Objective-C++ 桥接到 React Native (iOS)
3. 使用 CocoaPods 管理依赖
4. 保持与 Android 一致的 API

---

## 遇到的问题及解决过程

### 问题 1: 平台日志系统不兼容

**现象**:
```
error: 'android/log.h' file not found
```

**原因分析**:
- C++ 引擎代码使用 Android 特有的日志系统 `__android_log_print`
- iOS 平台没有这个 API

**解决方案**:
创建跨平台日志头文件 `platform_log.h`：

```cpp
#pragma once
#ifdef __ANDROID__
#include <android/log.h>
#define PLATFORM_LOGD(TAG, ...) __android_log_print(ANDROID_LOG_DEBUG, TAG, __VA_ARGS__)
#define PLATFORM_LOGE(TAG, ...) __android_log_print(ANDROID_LOG_ERROR, TAG, __VA_ARGS__)
#else
#include <iostream>
#define PLATFORM_LOGD(TAG, ...) std::cout << "[" << TAG << "] DEBUG: " << __VA_ARGS__ << std::endl
#define PLATFORM_LOGE(TAG, ...) std::cerr << "[" << TAG << "] ERROR: " << __VA_ARGS__ << std::endl
#endif
```

修改了以下文件：
- `CombinedOcrEngine.cpp`
- `BaseEngine.cpp`
- `DetEngine.cpp`
- `RecEngine.cpp`

**状态**: ✅ 已解决

---

### 问题 2: CocoaPods 依赖版本不可用

**现象 2.1 - MNN 版本**:
```
[!] Unable to find a specification for `MNN (~> 2.4.0)`
```

**原因**: CocoaPods 上 MNN 最新版本为 1.2.0，没有 2.4.0

**解决方案**: 降级到 `MNN (~> 1.2.0)`

**状态**: ✅ 已解决（但引入了问题 5）

---

**现象 2.2 - OpenCV 版本**:
```
[!] Unable to find a specification for `OpenCV (~> 4.8.0)`
```

**原因**: CocoaPods 上 OpenCV 最新版本为 4.3.0

**解决方案**: 降级到 `OpenCV (~> 4.3.0)`

**状态**: ⚠️ 表面解决，但引入了问题 3

---

### 问题 3: OpenCV 与 Apple 系统宏冲突（核心问题）

**现象**:
```cpp
error: expected identifier
enum { NO, GAIN, GAIN_BLOCKS, CHANNELS, CHANNELS_BLOCKS };
       ^
```

发生在以下 OpenCV 头文件：
- `stitching/detail/exposure_compensate.hpp:66`
- `stitching/detail/seam_finders.hpp:62`
- `stitching/detail/blenders.hpp:68`

**根本原因**:
1. **Apple 系统宏定义**: macOS/iOS 系统头文件中定义了 `#define NO 0`
2. **OpenCV 枚举冲突**: OpenCV 代码中有 `enum { NO, ... }`
3. **预处理展开**: 宏展开后变成 `enum { 0, ... }` → 编译错误

**尝试的解决方案**:

**方案 A**: 在代码中取消宏定义
```objc
#undef NO
#undef YES
#import <opencv2/opencv.hpp>
#define NO __objc_no
#define YES __objc_yes
```
❌ **失败**: 冲突在头文件包含时就已发生

**方案 B**: 使用项目根目录的本地 `opencv2.framework`
- 检查发现该 framework 包含所有架构：`armv7 armv7s i386 x86_64 arm64`
- 但该 framework 是 Swift 风格的，不是标准 C++ OpenCV framework
❌ **失败**: 同样存在 NO 宏冲突

**方案 C**: 寻找更新的 OpenCV 版本
- CocoaPods 上只有 4.3.0
- 官方建议使用 4.5.0+ 或手动集成
❌ **未实施**: 需要手动下载和集成

**状态**: ❌ **未解决，阻塞编译**

---

### 问题 4: Android 专用代码混入 iOS 编译

**现象 4.1 - JNI 头文件**:
```
error: 'jni.h' file not found
```

**原因**: `preprocess.h` 中包含 Android 特有的 JNI 代码

**初步方案**: 条件编译
```cpp
#ifdef __ANDROID__
#include <jni.h>
cv::Mat bitmap_to_cv_mat(JNIEnv *env, jobject bitmap);
#endif
```

**状态**: ✅ 已解决

---

**现象 4.2 - ARM NEON intrinsics**:
```
error: use of undeclared identifier 'float32x4_t'
error: use of undeclared identifier 'vdupq_n_f32'
```

**原因**: `preprocess.cpp` 的 `neon_mean_scale` 函数使用 ARM NEON 优化，但在 x86_64 模拟器上不支持

**初步方案**: 条件编译
```cpp
#ifdef __ARM_NEON
  // NEON 优化代码
#else
  // fallback 实现
#endif
```

**状态**: ✅ 已解决

---

**最终发现**:
经过代码审查，发现 `preprocess.cpp` 中的函数：
- `bitmap_to_cv_mat()` - **仅 Android 需要**（JNI Bitmap 转换）
- `resize_img()` - **未被使用**
- `neon_mean_scale()` - **未被使用**

**最终方案**: 在 `MnnLib.podspec` 中完全排除这些文件
```ruby
s.exclude_files = "android/src/main/cpp/MnnJni*.cpp",
                  "android/src/main/cpp/jni_utils.h",
                  "android/src/main/cpp/mnn_error.h",
                  "android/src/main/cpp/preprocess.cpp",
                  "android/src/main/cpp/preprocess.h"
```

**状态**: ✅ 已解决

---

### 问题 5: MNN 1.2.0 不支持 arm64 模拟器（严重阻塞）

**现象**:
```
warning: None of the architectures in ARCHS (arm64) are valid.
EXCLUDED_ARCHS (arm64) which is not in VALID_ARCHS
```

编译失败：
```
error: ARCHS[@]: unbound variable
Command PhaseScriptExecution failed with a nonzero exit code
```

**根本原因**:
检查 CocoaPods 生成的配置文件：
```bash
$ grep EXCLUDED_ARCHS ios/Pods/Target\ Support\ Files/MNN/MNN.debug.xcconfig
EXCLUDED_ARCHS[sdk=iphonesimulator*] = arm64
```

**MNN 1.2.0 的 Podspec 明确排除了 arm64 模拟器架构！**

这是因为：
- MNN 1.2.0 发布于 2023 年，当时 M1 Mac 刚普及
- 该版本的预编译库不包含 arm64 simulator 支持
- 仅支持：真机 arm64 + 旧模拟器 x86_64

**尝试的解决方案**:

**方案 A**: 在 Podfile 的 post_install 中删除限制
```ruby
installer.pods_project.targets.each do |target|
  target.build_configurations.each do |config|
    config.build_settings.delete('EXCLUDED_ARCHS[sdk=iphonesimulator*]')
  end
end
```
❌ **失败**: 只能修改 project settings，不能修改 xcconfig 文件

**方案 B**: 搜索更新版本
```bash
$ pod search MNN
```
❌ **失败**: CocoaPods 上只有 1.2.0

**方案 C**: 编译 x86_64 模拟器
- M1/M2/M3 Mac 可以通过 Rosetta 运行 x86_64 模拟器
❓ **未验证**: 性能问题，且不是长期方案

**方案 D**: 直接在真机上测试
✅ **可行**: 绕过模拟器问题

**方案 E**: 手动集成 MNN 最新版本
- 从 GitHub Releases 下载支持 arm64 simulator 的版本
- 手动添加到项目中
❓ **未实施**: 需要额外工作

**状态**: ❌ **未解决，严重阻塞模拟器开发**

---

### 问题 6: React Native 新架构模块生成问题

**现象**:
```
error: 'MnnLibSpec/MnnLibSpec.h' file not found
```

**原因**: 
- Example 项目启用了新架构 `ENV['RCT_NEW_ARCH_ENABLED'] = '1'`
- 但 `react-native-mnn-lib` 没有提供 Codegen 规格文件

**解决方案**: 关闭新架构
```ruby
# Podfile
ENV['RCT_NEW_ARCH_ENABLED'] = '0'
```

同时修改 `MnnLib.h` 使用旧架构 API：
```objc
#import <React/RCTBridgeModule.h>

@interface MnnLib : NSObject <RCTBridgeModule>
@end
```

**状态**: ✅ 已解决

---

### 问题 7: C++ 标准冲突

**现象**:
```
error: invalid value 'c++17 c++20' in '-std=c++17 c++20'
```

**原因**: Podspec 和项目的 C++ 标准设置冲突

**解决方案**: 从 Podspec 中移除 C++ 标准设置，让 Xcode 自动管理
```ruby
# 删除这些配置
# 'CLANG_CXX_LANGUAGE_STANDARD' => 'c++17',
# 'CLANG_CXX_LIBRARY' => 'libc++'
```

**状态**: ✅ 已解决

---

## 当前状态总结

### 已完成的工作 ✅

1. **跨平台日志系统**
   - 创建 `platform_log.h`
   - 修改所有 C++ 引擎使用跨平台日志

2. **iOS 桥接层实现**
   - 完成 `MnnLib.h` 和 `MnnLib.mm`
   - 实现三个核心方法：
     - `loadOcrModel` - 加载 OCR 模型
     - `recognizeImage` - 图像识别
     - `releaseOcrModel` - 释放模型
   - 实现 `cvMatFromUIImage` 转换函数

3. **Podspec 配置**
   - 正确配置源文件和排除文件
   - 配置资源 Bundle (模型文件)
   - 设置头文件搜索路径

4. **Example 项目配置**
   - 关闭新架构
   - 添加相机和相册权限到 Info.plist

### 核心阻塞问题 ❌

#### 问题 A: OpenCV 宏冲突（高优先级）

**现象**: `enum { NO, ... }` 与 Apple 的 `#define NO 0` 冲突

**影响**: 无法编译任何使用 OpenCV 的代码

**可能的解决方案**:
1. 手动集成 OpenCV 4.5.0+ (从官网下载 iOS framework)
2. 寻找已修复宏冲突的第三方 CocoaPods 源
3. 修改 OpenCV 头文件（不推荐）

#### 问题 B: MNN 不支持 arm64 模拟器（中优先级）

**现象**: MNN 1.2.0 排除了 `arm64` 模拟器架构

**影响**: 无法在 M1/M2/M3 Mac 的模拟器上开发和调试

**可能的解决方案**:
1. 使用 x86_64 模拟器 + Rosetta（临时方案）
2. 直接在真机上开发（推荐短期方案）
3. 手动集成 MNN 最新版本（推荐长期方案）

---

## 项目文件结构

### 已修改的文件

```
react-native-mnn-lib/
├── MnnLib.podspec                          # ✅ 配置依赖和源文件
├── ios/
│   ├── MnnLib.h                           # ✅ Objective-C 头文件
│   └── MnnLib.mm                          # ✅ Objective-C++ 实现
├── android/src/main/cpp/
│   ├── platform_log.h                     # ✅ 新建：跨平台日志
│   ├── CombinedOcrEngine.cpp             # ✅ 修改：使用跨平台日志
│   ├── BaseEngine.cpp                     # ✅ 修改：使用跨平台日志
│   ├── DetEngine.cpp                      # ✅ 修改：使用跨平台日志
│   ├── RecEngine.cpp                      # ✅ 修改：使用跨平台日志
│   ├── preprocess.cpp                     # ⛔ 已排除：Android 专用
│   └── MnnJni*.cpp                        # ⛔ 已排除：Android 专用
└── example/ios/
    ├── Podfile                            # ✅ 修改：关闭新架构
    └── MnnLibExample/
        └── Info.plist                     # ✅ 添加权限配置
```

### 依赖关系图

```
MnnLibExample (React Native App)
    └── MnnLib (Native Module)
        ├── MNN 1.2.0 (CocoaPods)          ❌ 不支持 arm64 simulator
        ├── OpenCV 4.3.0 (CocoaPods)       ❌ NO 宏冲突
        └── C++ Engine Code
            ├── CombinedOcrEngine.cpp       ✅ 跨平台
            ├── DetEngine.cpp               ✅ 跨平台
            ├── RecEngine.cpp               ✅ 跨平台
            └── ocr_*.cpp                   ✅ 跨平台
```

---

## 推荐的解决路径

### 短期方案：真机开发 + 验证功能

1. **使用真机进行开发和测试**
   - 绕过 arm64 模拟器问题
   - MNN 和 OpenCV 都支持真机 arm64
   
2. **解决 OpenCV 宏冲突**
   - 从 OpenCV 官网下载 iOS framework (4.5.0+)
   - 或使用项目中的 `opencv2.framework`（需验证是否有宏问题）

3. **验证功能正确性**
   - 测试模型加载
   - 测试图像识别
   - 对比 Android 结果

### 长期方案：手动集成依赖

1. **下载并集成 MNN 最新版**
   - GitHub: https://github.com/alibaba/MNN/releases
   - 选择支持 arm64 simulator 的版本
   
2. **下载并集成 OpenCV**
   - 官网: https://opencv.org/releases/
   - 选择 XCFramework 格式（支持所有架构）

3. **修改 Podspec**
   ```ruby
   # 使用本地 frameworks
   s.vendored_frameworks = 'Frameworks/MNN.xcframework',
                           'Frameworks/opencv2.xcframework'
   ```

4. **完善文档**
   - 说明手动集成步骤
   - 更新 README

---

## 需要的帮助

### 技术问题咨询

1. **OpenCV iOS 集成最佳实践**
   - 如何避免 NO 宏冲突？
   - CocoaPods 上有无已修复的版本？
   - 推荐使用哪个版本的 OpenCV for iOS？

2. **MNN iOS 集成**
   - 官方是否提供支持 arm64 simulator 的版本？
   - 如何获取或编译最新版本？
   - 有无替代的 iOS 推理引擎？

3. **React Native 0.74 新架构**
   - 是否应该迁移到新架构？
   - 新架构对 C++ 集成有何影响？

### 资源需求

1. **OpenCV iOS Framework**
   - 无宏冲突的版本
   - 支持 arm64 simulator + device

2. **MNN iOS Framework**
   - 支持 arm64 simulator 的版本
   - 或编译指南

---

## 附录

### 编译环境信息

```
OS: macOS 15.0 (25.0.0)
Xcode: 16.0
CocoaPods: 最新版本
React Native: 0.74.5
Node.js: v18+
Architecture: arm64 (M1/M2/M3 Mac)
```

### 相关文档

- 原始实施计划: `/ios-ocr-implementation.plan.md`
- 库依赖说明: `react-native-mnn-lib/库依赖与移植说明.md`
- Android 实现参考: `react-native-mnn-lib/android/src/main/cpp/`

### 联系方式

如需更多信息或代码审查，请查看项目目录：
`/Users/milter/react-native-mnn/`

---

**创建日期**: 2025-10-15
**最后更新**: 2025-10-15
**状态**: 阻塞中，等待依赖问题解决

