# iOS OCR 真机测试指南 📱

## ✅ 前提条件检查

在开始测试前，确认以下条件：

```bash
# 1. 验证编译成功
cd /Users/milter/react-native-mnn/react-native-mnn-lib/example/ios
xcodebuild -workspace MnnLibExample.xcworkspace \
  -scheme MnnLibExample \
  -configuration Debug \
  -destination 'generic/platform=iOS' \
  build | grep "BUILD SUCCEEDED"

# 2. 检查模型文件是否存在
ls -lh ../android/src/main/assets/models/ocr/
# 应该看到：
# - PP-OCRv5_mobile_det.mnn
# - PP-OCRv5_mobile_rec.mnn  
# - ppocr_keys_ocrv5.txt

# 3. 验证 MNN framework
file ios/Frameworks/MNN.framework/MNN
# 应该显示：current ar archive (arm64)
```

---

## 📱 步骤 1：连接设备并配置签名

### 1.1 连接 iPhone

1. 使用 Lightning/USB-C 线缆连接 iPhone 到 Mac
2. 在 iPhone 上点击"信任此电脑"
3. 输入设备密码

### 1.2 配置开发者签名

```bash
# 在 Xcode 中打开项目
cd /Users/milter/react-native-mnn/react-native-mnn-lib/example/ios
open MnnLibExample.xcworkspace
```

**在 Xcode 中**：

1. 选择项目导航器中的 **MnnLibExample** 项目（蓝色图标）
2. 选择 **TARGETS** → **MnnLibExample**
3. 点击 **Signing & Capabilities** 标签
4. 勾选 **"Automatically manage signing"**
5. 在 **Team** 下拉菜单中选择你的开发团队
   - 如果没有团队，点击 "Add an Account..." 添加你的 Apple ID
   - 使用免费的个人开发者账号即可

6. 确认 **Bundle Identifier** 是唯一的：
   - 默认：`org.reactjs.native.example.MnnLibExample`
   - 建议改为：`com.yourname.MnnLibExample`（避免冲突）

7. 验证签名配置：
   - **Provisioning Profile**: 应显示 "Xcode Managed Profile"
   - **Signing Certificate**: 应显示 "Apple Development: ..."
   - **Status**: 应显示绿色 ✓

### 1.3 信任开发者证书（首次运行）

**在 iPhone 上**：

1. 打开 **设置** → **通用** → **VPN与设备管理**
2. 找到你的 Apple ID 对应的开发者证书
3. 点击 **信任 "你的 Apple ID"**
4. 确认信任

---

## 🚀 步骤 2：部署应用到真机

### 2.1 在 Xcode 中运行

1. 在 Xcode 顶部工具栏，选择设备：
   - 点击 **MnnLibExample** 旁边的设备选择器
   - 选择你连接的 iPhone（不是模拟器）
   - 应该显示类似 "iPhone 13 (iOS 17.x)"

2. 点击 **运行按钮** ▶️ 或按 **Cmd + R**

3. 观察构建过程：
   ```
   ⚙️ Building...
   📦 Signing...
   📲 Installing...
   🚀 Launching...
   ```

4. **首次运行可能较慢**（需要安装依赖、编译 JavaScript bundle）

### 2.2 常见问题排查

#### 问题 1：Code Signing 错误

```
❌ Signing for "MnnLibExample" requires a development team.
```

**解决方案**：
- 返回步骤 1.2，确保选择了 Team
- 修改 Bundle Identifier 为唯一值

#### 问题 2：设备未信任

```
❌ The operation couldn't be completed. Unable to launch ...
```

**解决方案**：
- 检查 iPhone 是否信任了开发者证书（步骤 1.3）
- 重新运行应用

#### 问题 3：网络连接问题（Metro Bundler）

```
⚠️ Could not connect to development server
```

**解决方案**：
```bash
# 在终端启动 Metro Bundler
cd /Users/milter/react-native-mnn/react-native-mnn-lib/example
yarn start --reset-cache

# 或
npx react-native start --reset-cache
```

---

## 🧪 步骤 3：测试 OCR 功能

### 3.1 启动应用

应用启动后，你应该看到测试界面（根据 `example/src/App.tsx` 的实现）。

### 3.2 测试模型加载

1. **点击 "Load OCR Model" 按钮**

2. **观察日志输出**：
   ```bash
   # 在 Xcode 底部的控制台查看
   # 或在终端查看 Metro Bundler 日志
   
   [COMBINED_OCR] DEBUG: Loading OCR models...
   [COMBINED_OCR] DEBUG: Det model path: /path/to/PP-OCRv5_mobile_det.mnn
   [COMBINED_OCR] DEBUG: Rec model path: /path/to/PP-OCRv5_mobile_rec.mnn
   [COMBINED_OCR] DEBUG: Keys path: /path/to/ppocr_keys_ocrv5.txt
   [COMBINED_OCR] DEBUG: OCR models loaded successfully
   ```

3. **预期结果**：
   - ✅ 显示成功提示："OCR model loaded successfully"
   - ✅ 控制台无错误日志
   - ❌ 如果失败，检查模型文件是否正确打包（见下方排查）

### 3.3 测试图像识别

#### 方式 1：使用相册图片

1. 点击 **"从相册选择"** 按钮
2. 选择一张包含中文文字的图片（如截图、海报、书页）
3. 等待识别完成（通常 1-3 秒）
4. 查看识别结果

#### 方式 2：拍照识别

1. 点击 **"拍照识别"** 按钮
2. 允许相机权限（首次）
3. 对准包含文字的物体拍照
4. 等待识别完成
5. 查看识别结果

### 3.4 验证识别结果

**应该显示**：
- **检测框**：在图片上标注检测到的文字区域
- **识别文字**：每个检测框对应的文字内容
- **置信度分数**：每个文字的识别置信度（0-1）

**示例输出**：
```json
{
  "texts": ["欢迎使用", "MNN OCR"],
  "scores": [0.98, 0.95],
  "boxes": [
    [{"x": 10, "y": 20}, {"x": 100, "y": 20}, ...],
    [{"x": 10, "y": 50}, {"x": 100, "y": 50}, ...]
  ]
}
```

---

## 📊 步骤 4：性能测试

### 4.1 测试识别速度

准备几张不同复杂度的图片：
- **简单**：1-2 行文字（如菜单、标签）
- **中等**：半页 A4 文字（如文档截图）
- **复杂**：满页密集文字（如书页、报纸）

**测量时间**：
```javascript
// 在应用中添加计时（或查看日志）
console.time('OCR Recognition');
await MnnLib.recognizeImage(imagePath);
console.timeEnd('OCR Recognition');
```

**预期性能**（iPhone 12 及以上，使用 Metal）：
- 简单图片：100-300ms
- 中等图片：300-800ms
- 复杂图片：800-1500ms

### 4.2 测试内存使用

1. 在 Xcode 中打开 **Debug Navigator**（Cmd + 7）
2. 选择 **Memory**
3. 观察内存使用情况：
   - 加载模型后：约增加 50-100MB（正常）
   - 识别图片时：临时增加 10-50MB（正常）
   - 释放模型后：应恢复到初始状态

### 4.3 测试 CPU/GPU 使用

1. 在 **Debug Navigator** 中选择 **CPU** 或 **GPU**
2. 进行识别操作
3. 观察：
   - **Metal（GPU）加速**：GPU 使用率应升高（60-90%）
   - **CPU 使用**：主线程保持响应（<50%）

---

## 🐛 步骤 5：问题排查

### 问题 A：模型加载失败

**错误信息**：
```
❌ MODEL_NOT_FOUND: MnnLibModels.bundle not found
```

**排查步骤**：

1. **检查 Resource Bundle 是否正确打包**：
   ```bash
   # 查看构建产物
   find ~/Library/Developer/Xcode/DerivedData/MnnLibExample-*/Build/Products/Debug-iphoneos/ -name "*.bundle"
   
   # 应该看到：
   # .../MnnLib.framework/MnnLibModels.bundle
   ```

2. **验证 bundle 内容**：
   ```bash
   # 找到 .app 文件
   APP_PATH=$(find ~/Library/Developer/Xcode/DerivedData/MnnLibExample-*/Build/Products/Debug-iphoneos/ -name "*.app" | head -1)
   
   # 检查模型文件
   find "$APP_PATH" -name "*.mnn"
   find "$APP_PATH" -name "*.txt"
   ```

3. **如果模型文件缺失**，检查 `MnnLib.podspec`：
   ```ruby
   # 确认这行存在：
   s.resource_bundles = {
     'MnnLibModels' => ['android/src/main/assets/models/**/*']
   }
   ```

4. **重新安装 Pod**：
   ```bash
   cd /Users/milter/react-native-mnn/react-native-mnn-lib/example/ios
   rm -rf Pods
   pod install
   ```

### 问题 B：图片转换失败

**错误信息**：
```
❌ IMAGE_CONVERSION_FAILED: Failed to convert UIImage to cv::Mat
```

**可能原因**：
1. OpenCV 未正确链接
2. 图片格式不支持
3. 内存不足

**解决方案**：

1. **检查 OpenCV 是否正确安装**：
   ```bash
   cd /Users/milter/react-native-mnn/react-native-mnn-lib/example/ios
   ls -la Pods/opencv2/
   ```

2. **尝试不同格式的图片**：
   - PNG（推荐）
   - JPEG
   - 避免 HEIC（需要额外转换）

3. **检查图片大小**：
   - 建议 < 5MB
   - 分辨率 < 4K

### 问题 C：识别结果为空

**错误信息**：
```
✓ 识别成功，但 texts: []
```

**可能原因**：
1. 图片质量太低（模糊、曝光）
2. 文字太小或倾斜角度过大
3. 模型未正确加载

**解决方案**：

1. **使用高质量测试图片**：
   - 清晰度高
   - 光线充足
   - 文字水平（倾斜 < 30°）

2. **检查模型版本**：
   ```bash
   # 确认使用的是 PP-OCRv5
   ls -lh react-native-mnn-lib/android/src/main/assets/models/ocr/
   ```

3. **查看详细日志**：
   ```objectivec
   // 在 MnnLib.mm 的 recognizeImage 方法中添加：
   NSLog(@"OCR Result - Texts count: %lu", (unsigned long)result.texts.size());
   NSLog(@"OCR Result - Boxes count: %lu", (unsigned long)result.boxes.size());
   ```

### 问题 D：应用崩溃

**崩溃信息**：查看 Xcode 控制台的 crash log

**常见原因**：

1. **MNN 后端不支持**：
   ```cpp
   // 在 CombinedOcrEngine.cpp 中确认：
   config.type = MNN_FORWARD_METAL;  // 使用 Metal
   config.backupType = MNN_FORWARD_CPU;  // 降级到 CPU
   ```

2. **内存溢出**：
   - 图片太大（> 10MB）
   - 未释放模型（多次加载）

3. **线程问题**：
   - 确保在后台线程执行推理
   - 在主线程更新 UI

---

## 📸 步骤 6：记录测试结果

### 6.1 截图保存

测试成功后，保存以下截图：

1. **模型加载成功**
2. **识别结果展示**（包含检测框）
3. **性能数据**（内存、CPU/GPU 使用）

### 6.2 填写测试报告

创建测试记录：

```markdown
# iOS OCR 真机测试结果

## 测试环境
- 设备：iPhone __（iOS __.x）
- MNN 版本：3.2.4
- OpenCV 版本：4.10.0
- 测试时间：2025-10-15

## 功能测试
- [ ] 模型加载：✅ 成功 / ❌ 失败
- [ ] 图片选择：✅ 成功 / ❌ 失败
- [ ] 拍照识别：✅ 成功 / ❌ 失败
- [ ] 文字检测：✅ 成功 / ❌ 失败
- [ ] 文字识别：✅ 成功 / ❌ 失败

## 性能测试
- 简单图片识别时间：___ ms
- 中等图片识别时间：___ ms
- 复杂图片识别时间：___ ms
- 内存占用：___ MB

## 识别准确率
- 测试图片数量：___
- 完全正确：___ 张
- 部分正确：___ 张
- 识别失败：___ 张

## 问题记录
（如有问题，详细描述）

## 总体评价
✅ 通过 / ⚠️ 有问题 / ❌ 失败
```

---

## 🎯 步骤 7：优化建议（可选）

### 7.1 改进识别准确率

**图片预处理**：
```swift
// 在 iOS 端添加预处理
func preprocessImage(_ image: UIImage) -> UIImage {
    // 1. 调整大小（提高速度）
    let maxSize: CGFloat = 1920
    if image.size.width > maxSize || image.size.height > maxSize {
        image = resizeImage(image, maxSize: maxSize)
    }
    
    // 2. 增强对比度（提高准确率）
    image = enhanceContrast(image)
    
    return image
}
```

### 7.2 优化性能

**1. 启用 Metal 加速**（已在 MNN 3.2.4 中启用）

**2. 图片缓存**：
```swift
// 缓存已处理的图片，避免重复处理
var imageCache: [String: cv::Mat] = [:]
```

**3. 异步处理**：
```swift
// 确保耗时操作在后台线程
DispatchQueue.global(qos: .userInitiated).async {
    // OCR 识别
    let result = MnnLib.recognizeImage(imagePath)
    
    DispatchQueue.main.async {
        // 更新 UI
        self.displayResult(result)
    }
}
```

---

## ✅ 测试清单

完成以下检查项：

### 基础功能
- [ ] 应用成功安装到真机
- [ ] 应用启动无崩溃
- [ ] OCR 模型加载成功
- [ ] 相册选择功能正常
- [ ] 拍照功能正常
- [ ] 文字检测正常
- [ ] 文字识别准确

### 性能指标
- [ ] 识别速度 < 2 秒（中等复杂度图片）
- [ ] 内存占用 < 200MB
- [ ] CPU/GPU 使用合理
- [ ] 无内存泄漏

### 稳定性
- [ ] 连续识别 10 张图片无崩溃
- [ ] 释放模型后内存恢复
- [ ] 重新加载模型正常
- [ ] 后台切换后恢复正常

---

## 🚀 下一步

测试成功后，可以：

1. **集成到主项目**：
   ```bash
   # 在主项目的 package.json 中添加：
   "react-native-mnn-lib": "file:../react-native-mnn-lib"
   ```

2. **优化 UI/UX**：
   - 添加加载动画
   - 实时预览检测框
   - 支持多语言识别

3. **发布到 TestFlight**：
   - 配置 Release 构建
   - 上传到 App Store Connect
   - 邀请测试用户

---

## 📞 需要帮助？

如果测试过程中遇到问题：

1. **查看 Xcode 控制台日志**
2. **检查 Metro Bundler 输出**
3. **参考问题排查部分**
4. **保存错误截图和日志**

---

**测试愉快！** 🎉

如有任何问题，随时提问！

