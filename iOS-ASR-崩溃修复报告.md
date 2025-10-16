# iOS ASR 崩溃问题修复报告

## 问题症状

应用在点击"开始录音"后立即崩溃。

## 崩溃分析

### 崩溃日志关键信息

```
线程 6 崩溃堆栈：
__pthread_kill
↓
abort
↓
std::__1::vector<int>::__throw_length_error
↓
sherpa_mnn::OnlineTransducerGreedySearchDecoder::StripLeadingBlanks
↓
sherpa_mnn::OnlineRecognizerTransducerImpl::GetResult
↓
SherpaMnnGetOnlineStreamResult
↓
[ASRAudioPipeline 处理循环]
```

**异常类型**: `EXC_CRASH / SIGABRT`  
**根本原因**: `std::length_error` - vector 尝试分配非法大小

## 根本原因

在 `ASRAudioPipeline.mm` 中，代码违反了 Sherpa-MNN API 的使用规范：

### 错误的代码（第 341-344 行）：
```objective-c
// ❌ 直接调用解码，没有检查流是否准备好
SherpaMnnDecodeOnlineStream(strongSelf->_recognizer, strongSelf->_stream);
const SherpaMnnOnlineRecognizerResult *result = SherpaMnnGetOnlineStreamResult(...);
```

### Sherpa-MNN API 文档要求：
```c
/// Precondition: SherpaMnnIsOnlineStreamReady() MUST return 1.
///
/// Usage example:
///  while (SherpaMnnIsOnlineStreamReady(recognizer, stream)) {
///     SherpaMnnDecodeOnlineStream(recognizer, stream);
///  }
```

**问题说明**：
- 在流还没有准备好的情况下调用解码函数
- Sherpa-MNN 内部状态不一致
- `StripLeadingBlanks` 函数尝试分配非法大小的 vector
- 抛出 `length_error` 异常，导致应用崩溃

## 修复方案

### 修复 1: 处理循环中的解码（第 340-343 行）

**修改前**：
```objective-c
SherpaMnnDecodeOnlineStream(strongSelf->_recognizer, strongSelf->_stream);

const SherpaMnnOnlineRecognizerResult *result = SherpaMnnGetOnlineStreamResult(...);
```

**修改后**：
```objective-c
// Decode only when stream is ready (CRITICAL: prevents crashes!)
while (SherpaMnnIsOnlineStreamReady(strongSelf->_recognizer, strongSelf->_stream)) {
    SherpaMnnDecodeOnlineStream(strongSelf->_recognizer, strongSelf->_stream);
}

// Get result after decoding
const SherpaMnnOnlineRecognizerResult *result = SherpaMnnGetOnlineStreamResult(...);
```

### 修复 2: 停止时的最终结果获取（第 404-416 行）

**修改前**：
```objective-c
if (sendFinalResult && _stream && _recognizer) {
    const SherpaMnnOnlineRecognizerResult *result = SherpaMnnGetOnlineStreamResult(_recognizer, _stream);
    // ...
}
```

**修改后**：
```objective-c
if (sendFinalResult && _stream && _recognizer) {
    // Signal that no more audio will be fed
    SherpaMnnOnlineStreamInputFinished(_stream);
    
    // Decode any remaining audio in the buffer
    while (SherpaMnnIsOnlineStreamReady(_recognizer, _stream)) {
        SherpaMnnDecodeOnlineStream(_recognizer, _stream);
    }
    
    // Get final result
    const SherpaMnnOnlineRecognizerResult *result = SherpaMnnGetOnlineStreamResult(_recognizer, _stream);
    // ...
}
```

## 修复的关键点

1. **使用 `SherpaMnnIsOnlineStreamReady` 检查**：在每次调用 `SherpaMnnDecodeOnlineStream` 之前，必须检查流是否准备好
2. **使用 while 循环**：可能需要多次解码才能处理完所有缓冲的音频数据
3. **标记输入结束**：停止录音时调用 `SherpaMnnOnlineStreamInputFinished` 通知流不再有新数据
4. **解码剩余数据**：在获取最终结果前，解码所有剩余的音频缓冲区

## 影响的文件

- `/Users/milter/react-native-mnn/react-native-mnn-lib/ios/ASRAudioPipeline.mm`

## 测试步骤

1. 清理并重新编译：
   ```bash
   cd /Users/milter/react-native-mnn/react-native-mnn-lib/example/ios
   rm -rf Pods build
   pod install
   ```

2. 使用部署脚本测试：
   ```bash
   cd /Users/milter/react-native-mnn/react-native-mnn-lib
   ./deploy-and-monitor-ios.sh
   ```

3. 在应用中：
   - 点击"加载 ASR 模型"
   - 点击"开始录音"
   - 说话测试
   - 点击"停止录音"
   - 确认应用不崩溃，且能正确识别语音

## 预期结果

- ✅ 应用不再在点击"开始录音"后崩溃
- ✅ 能够正常进行语音识别
- ✅ 停止录音时能获取最终的识别结果

## 技术说明

这是一个典型的 API 使用不当导致的崩溃。Sherpa-MNN 是一个流式识别引擎，需要：
1. 持续接收音频数据（`AcceptWaveform`）
2. 在数据充足时解码（`IsReady` + `DecodeStream`）
3. 获取识别结果（`GetResult`）

如果跳过步骤 2 的检查，直接调用解码或获取结果，会导致内部状态不一致，引发崩溃。

---

**修复时间**: 2025-10-16  
**修复人**: AI Assistant  
**状态**: ✅ 已修复，待测试

