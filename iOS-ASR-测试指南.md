# iOS ASR 测试指南

> **前置条件**: 所有代码实施已完成  
> **下一步**: 编译、部署和测试

---

## 🚀 快速开始

### 1. 安装 CocoaPods 依赖

```bash
cd /Users/milter/react-native-mnn/react-native-mnn-lib/example/ios
pod install
```

**预期输出**:
```
Analyzing dependencies
Downloading dependencies
Installing MnnLib (0.x.x)
...
Pod installation complete!
```

---

### 2. 编译项目

```bash
xcodebuild -workspace MnnLibExample.xcworkspace \
           -scheme MnnLibExample \
           -configuration Debug \
           -sdk iphoneos \
           -arch arm64 \
           build
```

**预期输出**:
```
** BUILD SUCCEEDED **
```

**如果编译失败**, 检查:
- Sherpa-MNN 库是否正确复制到 `ios/Frameworks/sherpa-mnn/lib/`
- 头文件路径是否正确
- MNN.framework 是否存在

---

### 3. 部署到真机

```bash
# 查看已连接设备
xcrun devicectl list devices

# 安装应用（替换 <DEVICE_ID> 和 <APP_PATH>）
xcrun devicectl device install app \
  --device <DEVICE_ID> \
  /path/to/Build/Products/Debug-iphoneos/MnnLibExample.app

# 启动应用
xcrun devicectl device process launch \
  --device <DEVICE_ID> \
  mnnlib.example
```

---

## 🧪 功能测试

### 测试代码示例

在 `example/src/App.tsx` 中添加:

```typescript
import React, { useState } from 'react';
import { View, Button, Text, ScrollView } from 'react-native';
import {
  initializeAsr,
  startRecording,
  stopRecording,
  getAsrResult,
  releaseAsr,
} from 'react-native-mnn-lib';

export default function App() {
  const [asrText, setAsrText] = useState('');
  const [isRecording, setIsRecording] = useState(false);
  const [status, setStatus] = useState('未初始化');
  let resultInterval: any = null;

  const handleLoadModel = async () => {
    try {
      setStatus('加载模型中...');
      await initializeAsr();
      setStatus('模型已加载 ✅');
    } catch (error) {
      setStatus(`加载失败: ${error}`);
    }
  };

  const handleStartRecording = async () => {
    try {
      setStatus('开始录音...');
      await startRecording();
      setIsRecording(true);
      setStatus('正在录音 🎤');
      
      // 每300ms轮询一次结果
      resultInterval = setInterval(async () => {
        try {
          const result = await getAsrResult();
          if (result.updated && result.text) {
            setAsrText(result.text);
            setStatus(`识别中: ${result.text.length} 字`);
          }
        } catch (error) {
          console.error('获取结果失败:', error);
        }
      }, 300);
    } catch (error) {
      setStatus(`录音失败: ${error}`);
      setIsRecording(false);
    }
  };

  const handleStopRecording = async () => {
    try {
      if (resultInterval) {
        clearInterval(resultInterval);
        resultInterval = null;
      }
      
      await stopRecording();
      setIsRecording(false);
      
      // 获取最终结果
      const final = await getAsrResult();
      setAsrText(final.text);
      setStatus(`录音已停止 ✅ 共 ${final.text.length} 字`);
    } catch (error) {
      setStatus(`停止失败: ${error}`);
    }
  };

  const handleRelease = async () => {
    try {
      if (resultInterval) {
        clearInterval(resultInterval);
        resultInterval = null;
      }
      
      await releaseAsr();
      setStatus('模型已释放');
      setAsrText('');
      setIsRecording(false);
    } catch (error) {
      setStatus(`释放失败: ${error}`);
    }
  };

  return (
    <ScrollView style={{ flex: 1, padding: 20 }}>
      <Text style={{ fontSize: 18, fontWeight: 'bold', marginBottom: 10 }}>
        ASR 语音识别测试
      </Text>
      
      <Text style={{ marginBottom: 20 }}>状态: {status}</Text>
      
      <Button title="1. 加载模型" onPress={handleLoadModel} />
      <View style={{ height: 10 }} />
      
      <Button
        title={isRecording ? "3. 停止录音" : "2. 开始录音"}
        onPress={isRecording ? handleStopRecording : handleStartRecording}
        color={isRecording ? "red" : "green"}
      />
      <View style={{ height: 10 }} />
      
      <Button title="4. 释放模型" onPress={handleRelease} />
      
      <Text style={{ 
        marginTop: 30, 
        fontSize: 16, 
        fontWeight: 'bold' 
      }}>
        识别结果:
      </Text>
      <Text style={{ 
        marginTop: 10, 
        padding: 15, 
        backgroundColor: '#f0f0f0',
        borderRadius: 8,
        minHeight: 100
      }}>
        {asrText || '（暂无内容）'}
      </Text>
    </ScrollView>
  );
}
```

---

### 测试步骤

1. **启动应用**
   - 打开 MnnLibExample 应用
   
2. **加载模型**
   - 点击 "1. 加载模型"
   - 等待 1-2 秒
   - 状态应显示 "模型已加载 ✅"
   
3. **开始录音**
   - 点击 "2. 开始录音"
   - 允许麦克风权限（首次）
   - 状态应显示 "正在录音 🎤"
   
4. **说话测试**
   - 清晰地说: "你好世界"
   - 观察识别结果实时更新
   - 预期: 在1秒内显示 "你好世界"
   
5. **长句测试**
   - 说一段话（10-20秒）
   - 观察完整识别过程
   - 预期: 完整识别全部内容
   
6. **停止录音**
   - 点击 "3. 停止录音"
   - 状态应显示 "录音已停止 ✅"
   - 显示最终识别字数
   
7. **释放模型**
   - 点击 "4. 释放模型"
   - 状态应显示 "模型已释放"

---

## ✅ 验证清单

### 基础功能

- [ ] 模型加载成功（无报错）
- [ ] 录音开始成功（麦克风指示灯亮起）
- [ ] 实时识别显示文本
- [ ] 识别准确率 > 90%
- [ ] 停止录音正常
- [ ] 模型释放正常

### 性能指标

- [ ] 模型加载时间 < 2秒
- [ ] 首字延迟 < 1秒
- [ ] 内存占用 < 150MB
- [ ] CPU占用 < 30%（录音时）
- [ ] 无内存泄漏（多次测试后）

### 异常处理

- [ ] 未加载模型就录音 → 报错 "MODEL_NOT_LOADED"
- [ ] 重复加载模型 → 返回 "already loaded"
- [ ] 重复开始录音 → 报错 "Already recording"
- [ ] 未录音就停止 → 返回 "Not recording"

---

## 🐛 常见问题排查

### 问题 1: 编译失败 - 找不到 Sherpa-MNN 头文件

**错误**:
```
'sherpa-mnn/c-api/c-api.h' file not found
```

**解决**:
```bash
# 检查头文件是否存在
ls -la react-native-mnn-lib/ios/Frameworks/sherpa-mnn/include/sherpa-mnn/c-api/

# 如果不存在，重新复制
cp /Users/milter/react-native-mnn/MNN/apps/frameworks/sherpa-mnn/build-ios-arm64e/install/include/sherpa-mnn/c-api/c-api.h \
   /Users/milter/react-native-mnn/react-native-mnn-lib/ios/Frameworks/sherpa-mnn/include/sherpa-mnn/c-api/
```

---

### 问题 2: 链接失败 - 找不到 Sherpa-MNN 符号

**错误**:
```
Undefined symbols for architecture arm64:
  "_SherpaMnnCreateOnlineRecognizer", referenced from...
```

**解决**:
```bash
# 检查静态库是否存在
ls -lh react-native-mnn-lib/ios/Frameworks/sherpa-mnn/lib/

# 如果缺少，重新复制所有库
cp /Users/milter/react-native-mnn/MNN/apps/frameworks/sherpa-mnn/build-ios-arm64e/install/lib/*.a \
   /Users/milter/react-native-mnn/react-native-mnn-lib/ios/Frameworks/sherpa-mnn/lib/

# 重新安装 pod
cd example/ios
rm -rf Pods Podfile.lock
pod install
```

---

### 问题 3: 运行时崩溃 - 找不到模型文件

**错误**:
```
ASR model files not found. encoder:MISSING, decoder:MISSING...
```

**解决**:
```bash
# 检查模型文件
ls -la react-native-mnn-lib/android/src/main/assets/models/asr/

# 应该有4个文件:
# - encoder-epoch-99-avg-1.mnn
# - decoder-epoch-99-avg-1.mnn
# - joiner-epoch-99-avg-1.mnn
# - tokens.txt

# 检查 bundle 资源
cd example/ios
pod install  # 重新打包资源
```

---

### 问题 4: 麦克风权限被拒绝

**错误**:
```
Recording failed: Permission denied
```

**解决**:
1. 检查 `Info.plist` 是否有麦克风权限描述
2. 卸载应用，重新安装
3. 进入 iOS 设置 → MnnLibExample → 麦克风 → 开启

---

### 问题 5: 识别无结果或结果错误

**可能原因**:
- 音频采样率转换问题
- 模型版本不匹配
- 音频质量太低

**调试**:
```objc
// 在 MnnLib.mm 的 startAsrRecording 中添加日志
NSLog(@"Input format: %@", inputFormat);
NSLog(@"Recording format: %@", recordingFormat);
NSLog(@"Frame length: %u", frameLength);
```

---

## 📊 性能对比

### 预期性能（iPhone 12+）

| 指标 | iOS | Android | 说明 |
|------|-----|---------|------|
| 模型加载 | ~1.5s | ~1.5s | 相同 |
| 首字延迟 | ~800ms | ~800ms | 相同 |
| RTF | 0.2-0.3 | 0.25 | 略优于Android |
| 内存占用 | ~120MB | ~120MB | 相同 |
| 准确率 | 95% | 95% | 相同（同模型） |

---

## 📝 测试报告模板

测试完成后，请记录:

```
## ASR iOS 测试报告

**测试设备**: iPhone XX (iOS X.X)
**测试日期**: 2025-10-XX
**测试人员**: XXX

### 功能测试结果

- [ ] 模型加载: ✅/❌
- [ ] 开始录音: ✅/❌
- [ ] 实时识别: ✅/❌
- [ ] 停止录音: ✅/❌
- [ ] 释放模型: ✅/❌

### 性能数据

- 模型加载时间: XX秒
- 首字延迟: XX毫秒
- 内存占用: XXmb
- CPU占用: XX%

### 识别准确率

测试文本: "你好世界，这是一个语音识别测试"
识别结果: "XXX"
准确率: XX%

### 问题记录

1. XXX
2. XXX

### 总体评价

✅ 通过 / ❌ 失败

备注: XXX
```

---

## 🎯 成功标准

### 必须通过

- ✅ 编译无错误
- ✅ 模型加载成功
- ✅ 录音正常工作
- ✅ 能够识别中文语音
- ✅ 识别准确率 > 80%
- ✅ 无崩溃

### 期望达到

- ✅ 识别准确率 > 90%
- ✅ 首字延迟 < 1秒
- ✅ RTF < 0.3
- ✅ 与 Android 性能相当

---

**祝测试顺利！** 🚀

如有问题，请参考:
- [iOS-ASR-实施报告.md](./iOS-ASR-实施报告.md)
- [从Android移植到iOS实施指南.md](./从Android移植到iOS实施指南.md)

