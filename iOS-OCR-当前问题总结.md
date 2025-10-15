# iOS OCR 实现 - 当前问题总结

## 📋 项目背景

在 React Native 项目中集成 OCR 功能，使用：
- **MNN**（阿里巴巴推理引擎）运行 PaddleOCR 模型
- **OpenCV** 进行图像预处理和后处理
- Android 端已完成并验证成功，现在需要移植到 iOS

## ✅ 已解决的问题

### 1. ~~OpenCV `NO` 宏冲突~~ (已解决 🎉)

**问题**：OpenCV 的 `stitching` 模块中定义了 `enum { NO, YES }`，与 Objective-C 的系统宏冲突

**解决方案**：
- 在所有 C++ 头文件中，将 `#include <opencv2/opencv.hpp>` 改为只包含需要的模块：
  ```cpp
  #include <opencv2/core.hpp>        // Mat, Point, Rect, Scalar
  #include <opencv2/imgproc.hpp>     // resize, cvtColor, threshold, warpPerspective
  #include <opencv2/imgcodecs.hpp>   // imread, imwrite
  ```
- OCR 功能不需要 `stitching`（图像拼接）模块，只需要基础的图像处理

**修改的文件**：
- `ios/MnnLib.mm` (Objective-C++ 桥接代码)
- `android/src/main/cpp/CombinedOcrEngine.h`
- `android/src/main/cpp/DetEngine.h`
- `android/src/main/cpp/RecEngine.h`
- `android/src/main/cpp/ocr_crnn_process.h`
- `android/src/main/cpp/ocr_db_post_process.h`

**验证结果**：编译时不再出现 `error: expected identifier` 错误 ✅

### 2. ~~`hermes-engine` CMake 错误~~ (已解决 🎉)

**问题**：`hermes-engine` 编译时找不到 CMake

**解决方案**：在 `Podfile` 的 `post_install` 中设置 CMake 路径
```ruby
if target.name == 'hermes-engine'
  config.build_settings['CMAKE_EXECUTABLE'] = '/opt/homebrew/bin/cmake'
end
```

---

## 🔴 当前阻塞问题：MNN Framework 链接错误

### 问题现象

编译失败，链接错误：

```
Undefined symbols for architecture arm64:
  "_CountMinMaxValue_FP16", referenced from:
      MNN::ARM82CountMinMaxValue(float*, float*, float*, unsigned long) in MNN[29](Arm82Functions.o)
      MNN::ARM82CountMinMaxValue(float*, float*, float*, unsigned long) in MNN[29](Arm82Functions.o)
      MNN::ARM82CountMinMaxValue(float*, float*, float*, unsigned long) in MNN[29](Arm82Functions.o)
ld: symbol(s) not found for architecture arm64
```

### 问题分析

1. **使用的 MNN 版本**：
   - 手动下载的 MNN 3.2.0：`mnn_3.2.0_ios_armv82_cpu_metal_coreml.zip`
   - 架构：arm64（真机）
   - 包含特性：ARM v8.2、CPU、Metal、CoreML

2. **问题原因**：
   - MNN framework 内部引用了 `_CountMinMaxValue_FP16` 符号（ARM v8.2 FP16 指令集）
   - 该符号应该在 MNN 内部定义，但似乎缺失
   - 可能是下载的 framework 不完整，或者构建配置有问题

3. **已尝试的方案**：
   - ✅ 添加系统框架：`CoreML`, `Accelerate`, `Metal`, `MetalPerformanceShaders`
   - ❌ 仍然缺少 `_CountMinMaxValue_FP16` 符号

### 当前采取的措施

**方案 A：回退到 CocoaPods MNN 1.2.0**（正在尝试）

```ruby
# MnnLib.podspec
s.dependency 'MNN', '~> 1.2.0'
s.vendored_frameworks = 'opencv2.framework'
s.frameworks = 'Accelerate'
```

**优点**：
- CocoaPods 版本经过验证，依赖关系完整
- 1.2.0 是最后一个公开的 CocoaPods 版本

**缺点**：
- 版本较老（1.2.0 vs 3.2.0）
- 可能缺少一些新特性
- 仍然可能有 arm64 模拟器支持问题

---

## 🤔 需要咨询的问题

### 问题 1：如何获取完整的 MNN iOS Framework？

**选项 A**：使用 CocoaPods MNN 1.2.0（虽然老但可能稳定）
- 是否足够运行 PaddleOCR v5 模型？
- 性能是否会有明显差异？

**选项 B**：自己编译 MNN 3.2.0
```bash
git clone https://github.com/alibaba/MNN.git
cd MNN
# 编译 iOS 版本，只包含 CPU 后端，避免 ARM82/CoreML 依赖
./schema/generate.sh
mkdir build_ios && cd build_ios
cmake .. -DCMAKE_TOOLCHAIN_FILE=../cmake/ios.toolchain.cmake \
  -DMNN_METAL=OFF \
  -DMNN_COREML=OFF \
  -DMNN_ARM82=OFF \
  -DARCHS="arm64"
make -j8
```
- 编译 iOS framework 的正确步骤是什么？
- 如何只启用 CPU 后端，禁用 ARM82/CoreML？

**选项 C**：寻找其他预编译的 MNN iOS framework
- GitHub Releases 中是否有纯 CPU 版本？
- 有没有社区维护的稳定版本？

### 问题 2：MNN 版本兼容性

- **PaddleOCR v5 模型** 转换为 MNN 格式时，使用的是什么版本的 MNN 工具？
- Android 端使用的 MNN 版本是多少？（需要确认以保持一致性）
- MNN 1.2.0 能否运行 MNN 3.x 导出的模型？

### 问题 3：备选方案

如果 MNN 在 iOS 上难以集成，是否考虑：

**方案 A**：使用其他推理引擎
- ONNX Runtime（官方支持 iOS，有 CocoaPods）
- TensorFlow Lite（官方支持 iOS）
- 需要重新转换模型

**方案 B**：使用 PaddleOCR 官方的 iOS 实现
- PaddleLite（百度官方推理引擎）
- 可能需要重新集成整个 OCR 流程

---

## 📊 当前项目状态

### 代码结构

```
react-native-mnn-lib/
├── android/src/main/cpp/          # C++ OCR 核心代码（跨平台）
│   ├── CombinedOcrEngine.cpp      # ✅ 已修复 OpenCV 头文件
│   ├── DetEngine.cpp              # ✅ 已修复 OpenCV 头文件
│   ├── RecEngine.cpp              # ✅ 已修复 OpenCV 头文件
│   ├── ocr_crnn_process.cpp       # ✅ 已修复 OpenCV 头文件
│   ├── ocr_db_post_process.cpp    # ✅ 已修复 OpenCV 头文件
│   └── preprocess.cpp/h           # ❌ 已排除（Android 专用）
├── ios/
│   ├── MnnLib.h                   # ✅ 旧架构桥接头文件
│   ├── MnnLib.mm                  # ✅ 已修复 OpenCV 头文件
│   └── Frameworks/
│       └── MNN.framework/         # ⚠️ 有链接问题
├── opencv2.framework/             # ✅ 本地 OpenCV 4.10.0
└── MnnLib.podspec                 # ⚠️ 正在调整 MNN 依赖
```

### 编译状态

| 组件 | 状态 | 备注 |
|------|------|------|
| OpenCV 集成 | ✅ 成功 | 不再有 `NO` 宏冲突 |
| C++ OCR 代码 | ✅ 编译通过 | 平台无关代码已隔离 |
| Objective-C++ 桥接 | ✅ 编译通过 | UIImage → cv::Mat 转换已实现 |
| MNN Framework | ❌ 链接失败 | 缺少 ARM82 符号 |
| hermes-engine | ✅ 编译通过 | CMake 问题已解决 |
| 整体项目 | ⏸️ 阻塞 | 等待 MNN 问题解决 |

---

## 🎯 下一步计划

### 短期方案（1-2天）

1. **验证 CocoaPods MNN 1.2.0 是否可用**
   - 完成当前编译
   - 测试模型加载和推理
   - 如果成功，暂时使用此版本

2. **如果 1.2.0 不可用，自己编译 MNN**
   - 克隆 MNN 仓库
   - 编译纯 CPU 版本（禁用 Metal、CoreML、ARM82）
   - 集成到项目中

### 长期方案（1周）

1. **优化依赖管理**
   - 确认 Android 和 iOS 使用相同版本的 MNN
   - 统一模型格式和转换工具链

2. **备选技术栈评估**
   - 如果 MNN 持续有问题，评估 ONNX Runtime 或 TensorFlow Lite
   - 对比性能、模型大小、集成难度

---

## 📎 相关资源

- **MNN 官方文档**：https://mnn-docs.readthedocs.io/en/latest/compile/ios.html
- **MNN GitHub**：https://github.com/alibaba/MNN
- **PaddleOCR iOS Demo**：https://github.com/PaddlePaddle/PaddleOCR/tree/main/deploy/ios_demo
- **OpenCV iOS**：https://docs.opencv.org/4.x/d5/da3/tutorial_ios_install.html

---

## 🔧 技术细节

### 当前使用的依赖版本

| 依赖 | 版本 | 来源 | 状态 |
|------|------|------|------|
| React Native | 0.74.5 | npm | ✅ |
| OpenCV | 4.10.0 | 本地 framework | ✅ |
| MNN | 1.2.0 → 尝试中 | CocoaPods | ⏳ |
| MNN (之前) | 3.2.0 | GitHub Release | ❌ 链接失败 |
| hermes-engine | 0.74.5 | CocoaPods | ✅ |

### 系统环境

- **macOS**：Sequoia (darwin 25.0.0)
- **Xcode**：16.x
- **iOS 目标**：15.1+
- **架构**：arm64（真机）

---

## ❓ 总结：需要帮助的核心问题

1. **如何获取可用的 MNN iOS framework？**
   - CocoaPods 1.2.0 能否胜任？
   - 如何编译纯 CPU 版本的 MNN 3.2.0？

2. **MNN 版本兼容性**
   - 模型是用哪个版本的 MNN 工具导出的？
   - 1.2.0 能否运行 3.x 的模型？

3. **是否有更稳定的技术方案？**
   - 其他推理引擎的可行性？
   - PaddleOCR 官方的 iOS 实现如何集成？

---

**联系方式**：如需更多信息或代码细节，请随时询问！



