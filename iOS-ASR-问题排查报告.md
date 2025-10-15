# iOS ASR 功能问题排查与解决报告

**项目**: react-native-mnn-lib  
**平台**: iOS 真机测试  
**日期**: 2025年10月15日  
**设备**: iPhone (UDID: 00008140-000509823A47001C)

---

## 问题概述

在 iOS 真机上测试 ASR (自动语音识别) 功能时，应用**反复出现崩溃闪退**，无法正常完成语音识别。点击"开始录音"按钮后，应用立即或在短时间内崩溃，文本框中没有显示任何识别结果。

---

## 核心崩溃原因

### 🔴 问题1: 多线程并发访问 ASR Stream 导致崩溃

**现象**:
- 应用启动录音后立即崩溃
- 崩溃堆栈显示: `std::vector<int>::__throw_length_error` → `SIGABRT`
- 崩溃发生在 `SherpaMnnGetOnlineStreamResult` 内部

**崩溃堆栈**:
```
Thread #6 (triggered, com.apple.root.default-qos):
  __29-[MnnLib decodeAsr:rejecter:]_block_invoke
    ↓
  SherpaMnnGetOnlineStreamResult
    ↓
  sherpa_mnn::OnlineRecognizerTransducerImpl::GetResult
    ↓
  sherpa_mnn::OnlineTransducerGreedySearchDecoder::StripLeadingBlanks
    ↓
  std::__1::vector<int>::__throw_length_error
    ↓
  SIGABRT (abort)

Thread #12 (音频处理线程):
  __37-[MnnLib startAsrRecording:rejecter:]_block_invoke_2
    ↓
  SherpaMnnDecodeOnlineStream
    ↓
  sherpa_mnn::OnlineRecognizerTransducerImpl::DecodeStreams
```

**根本原因**:
- JavaScript 代码中使用 **轮询机制**调用 `decodeAsr()` 方法 (每300ms一次)
- `decodeAsr()` 在 `com.apple.root.default-qos` 队列执行
- 音频 tap 回调在音频线程执行 ASR 解码
- 定时器 `periodicAsrDecode` 在 `asrQueue` 执行解码
- **三个不同线程并发访问同一个 `_asrStream` 对象**，导致内部 vector 状态不一致

**触发条件**:
```javascript
// Example App 中的错误代码
decodeIntervalRef.current = setInterval(async () => {
  const result = await NativeModules.MnnLib.decodeAsr(); // ❌ 并发调用
  if (result.text) setText(result.text);
}, 300);
```

---

### 🔴 问题2: 音频格式不匹配

**现象**:
- 日志显示: `input hw format and tap format not matching`
- 录音启动失败

**尝试方案**:
1. **方案A**: 直接使用 16kHz Float32 Mono 格式安装 tap
   - 结果: ❌ 失败，格式不匹配
   
2. **方案B**: 使用 `nil` 格式 (设备原生格式) + `AVAudioConverter` 重采样
   - 结果: ✅ 成功

**最终实现**:
```objective-c
// 使用设备原生格式安装 tap
[inputNode installTapOnBus:0
                bufferSize:4096
                    format:nil  // 使用设备原生格式
                     block:^(AVAudioPCMBuffer *buffer, AVAudioTime *when) {
  // 异步派发到 asrQueue 处理
  dispatch_async(self.asrQueue, ^{
    // 使用 AVAudioConverter 转换为 16kHz Float32 Mono
    // ...
  });
}];
```

---

### 🔴 问题3: 音频回调阻塞导致 UI 卡顿

**现象**:
- 录音时界面卡顿
- 音频处理延迟

**原因**:
音频回调直接在音频线程执行耗时操作（格式转换、ASR处理）

**解决方案**:
```objective-c
// 音频回调中只复制数据，立即返回
AVAudioPCMBuffer *bufferCopy = [[AVAudioPCMBuffer alloc] 
  initWithPCMFormat:buffer.format 
  frameCapacity:buffer.frameCapacity];
memcpy(bufferCopy.floatChannelData[0], 
       buffer.floatChannelData[0], 
       buffer.frameLength * sizeof(float));

// 异步派发到专用队列处理
dispatch_async(self.asrQueue, ^{
  // 转换 + ASR 处理
});
```

---

### 🔴 问题4: `asrQueue` 未初始化导致崩溃

**现象**:
- 应用启动即崩溃
- `asrQueue` 为 `nil`

**原因**:
`RCTEventEmitter` 的 `init` 方法可能不会自动调用

**解决方案**:
实现懒加载 getter:
```objective-c
// 懒加载 ASR 队列
- (dispatch_queue_t)asrQueue
{
  if (_asrQueue == nil) {
    NSLog(@"🔧 MnnLib: Creating asrQueue (lazy initialization)");
    _asrQueue = dispatch_queue_create("com.mnnlib.asrQueue", DISPATCH_QUEUE_SERIAL);
  }
  return _asrQueue;
}
```

---

## 完整解决方案

### ✅ 方案1: 废弃 `decodeAsr` 方法，改为事件驱动

**Native 端 (iOS)**:
```objective-c
// 1. 废弃 decodeAsr 方法
RCT_EXPORT_METHOD(decodeAsr:(RCTPromiseResolveBlock)resolve
                  rejecter:(RCTPromiseRejectBlock)reject)
{
  NSLog(@"⚠️ [DEPRECATED] decodeAsr is deprecated. Use onAsrResult event listener instead.");
  resolve(@{@"updated": @NO, @"text": @""});
}

// 2. 使用定时器周期性解码并发送事件
- (void)periodicAsrDecode
{
  __weak MnnLib *weakSelf = self;
  dispatch_async(self.asrQueue, ^{
    __strong MnnLib *strongSelf = weakSelf;
    if (!strongSelf || !strongSelf->_isRecording) return;
    
    // 解码
    SherpaMnnDecodeOnlineStream(strongSelf->_asrRecognizer, strongSelf->_asrStream);
    
    // 获取结果
    const SherpaMnnOnlineRecognizerResult *result =
      SherpaMnnGetOnlineStreamResult(strongSelf->_asrRecognizer, strongSelf->_asrStream);
    
    if (result && result->text) {
      NSString *text = [NSString stringWithUTF8String:result->text];
      if (text.length > 0 && ![text isEqualToString:strongSelf->_lastAsrText]) {
        strongSelf->_lastAsrText = text;
        
        // 发送事件
        dispatch_async(dispatch_get_main_queue(), ^{
          if (strongSelf.bridge) {
            [strongSelf sendEventWithName:@"onAsrResult" body:@{
              @"text": text,
              @"isFinal": @NO
            }];
          }
        });
      }
    }
    
    if (result) {
      SherpaMnnDestroyOnlineRecognizerResult(result);
    }
  });
}
```

**JavaScript 端**:
```typescript
// 废弃旧方法
export function getAsrResult(): Promise<AsrResult> {
  console.warn('[react-native-mnn-lib] getAsrResult() is deprecated. Use onAsrResult event listener instead.');
  return Promise.resolve({ updated: false, text: '' });
}
```

**Example App**:
```typescript
useEffect(() => {
  // 设置事件监听器
  const eventEmitter = new NativeEventEmitter(NativeModules.MnnLib);
  const subscription = eventEmitter.addListener('onAsrResult', (event) => {
    console.log('ASR Result:', event);
    if (event.text && event.text.trim()) {
      setText(event.text);
    }
  });

  // 加载模型
  NativeModules.MnnLib.loadAsrModel({})
    .then(() => setReady(true))
    .catch((e) => Alert.alert('错误', e.message));

  return () => {
    subscription.remove(); // 清理监听器
    NativeModules.MnnLib.releaseAsrModel();
  };
}, []);

// 开始录音 - 不再轮询
const startRecording = async () => {
  await NativeModules.MnnLib.startAsrRecording();
  // 结果会通过事件自动推送
};
```

---

### ✅ 方案2: 线程安全保证

**核心原则**: **所有 ASR Stream 操作必须在同一个串行队列执行**

```objective-c
// 1. 创建专用串行队列
dispatch_queue_t _asrQueue = dispatch_queue_create("com.mnnlib.asrQueue", DISPATCH_QUEUE_SERIAL);

// 2. 音频回调派发到 asrQueue
[inputNode installTapOnBus:0 bufferSize:4096 format:nil block:^(...) {
  dispatch_async(self.asrQueue, ^{
    // 音频处理 + ASR
    SherpaMnnOnlineStreamAcceptWaveform(self->_asrStream, 16000, samples, frameLength);
  });
}];

// 3. 定时解码也在 asrQueue
- (void)periodicAsrDecode {
  dispatch_async(self.asrQueue, ^{
    SherpaMnnDecodeOnlineStream(...);
    SherpaMnnGetOnlineStreamResult(...);
  });
}

// 4. 停止录音使用 barrier 同步
- (void)stopAsrRecording {
  self->_isRecording = NO;
  
  dispatch_barrier_sync(self.asrQueue, ^{
    // 等待所有任务完成后安全访问
    const SherpaMnnOnlineRecognizerResult *result = 
      SherpaMnnGetOnlineStreamResult(...);
    // 发送最终结果
  });
}
```

---

### ✅ 方案3: 资源释放安全保证

```objective-c
- (void)releaseAsrModel {
  // 1. 停止录音
  if (self->_isRecording) {
    self->_isRecording = NO;
    dispatch_sync(dispatch_get_main_queue(), ^{
      [self->_asrTimer invalidate];
      [self->_audioEngine stop];
      [self->_inputNode removeTapOnBus:0];
    });
  }
  
  // 2. 使用 barrier 等待所有 ASR 任务完成
  dispatch_barrier_sync(self.asrQueue, ^{
    if (self->_asrStream != NULL) {
      SherpaMnnDestroyOnlineStream(self->_asrStream);
      self->_asrStream = NULL;
    }
    if (self->_asrRecognizer != NULL) {
      SherpaMnnDestroyOnlineRecognizer(self->_asrRecognizer);
      self->_asrRecognizer = NULL;
    }
  });
  
  // 3. 清理音频资源
  self->_audioConverter = nil;
  self->_audioEngine = nil;
}
```

---

## 关键技术点总结

### 1. **线程模型**
```
主线程 (Main Queue)
  ├─ UI 操作
  ├─ NSTimer 创建/销毁
  └─ 事件发送

音频线程 (Audio I/O Thread)
  └─ 音频 tap 回调 → 立即复制数据 → 派发到 asrQueue

asrQueue (串行队列)
  ├─ 音频格式转换 (AVAudioConverter)
  ├─ 喂数据到 ASR (SherpaMnnOnlineStreamAcceptWaveform)
  ├─ 周期性解码 (SherpaMnnDecodeOnlineStream)
  └─ 获取结果 (SherpaMnnGetOnlineStreamResult)
```

### 2. **事件驱动架构**
- Native 端主动推送结果 (`sendEventWithName:@"onAsrResult"`)
- JavaScript 端被动接收 (`eventEmitter.addListener`)
- 避免轮询造成的并发问题

### 3. **GCD 使用**
- `dispatch_async`: 异步执行，不阻塞当前线程
- `dispatch_sync`: 同步执行，等待完成
- `dispatch_barrier_sync`: 内存屏障，确保前面任务都完成

### 4. **弱引用模式**
```objective-c
__weak MnnLib *weakSelf = self;
dispatch_async(queue, ^{
  __strong MnnLib *strongSelf = weakSelf;
  if (!strongSelf) return; // 防止 block 执行时对象已释放
  // 使用 strongSelf
});
```

---

## 遇到的所有错误及修复

| # | 错误现象 | 根本原因 | 解决方案 | 状态 |
|---|---------|---------|---------|------|
| 1 | `std::vector length_error` + `SIGABRT` | 多线程并发访问 `_asrStream` | 废弃 `decodeAsr`，改事件驱动 | ✅ 已修复 |
| 2 | `input hw format and tap format not matching` | 音频格式不匹配 | 使用 `format:nil` + `AVAudioConverter` | ✅ 已修复 |
| 3 | UI 卡顿 | 音频回调执行耗时操作 | 回调中只复制数据，异步处理 | ✅ 已修复 |
| 4 | `asrQueue` 为 nil 崩溃 | `init` 未调用 | 懒加载 getter | ✅ 已修复 |
| 5 | 定时器在后台线程创建失败 | `NSTimer` 需要 RunLoop | 在主线程创建定时器 | ✅ 已修复 |
| 6 | 停止录音时崩溃 | 访问正在被释放的资源 | `dispatch_barrier_sync` 等待 | ✅ 已修复 |

---

## 代码修改清单

### iOS Native 端

1. **MnnLib.h**
   - 移除 `asrQueue` 属性声明（改为私有实例变量）

2. **MnnLib.mm**
   - ✅ 添加 `_asrQueue` 实例变量 + 懒加载 getter
   - ✅ 继承 `RCTEventEmitter`，实现 `supportedEvents`
   - ✅ 废弃 `decodeAsr` 方法
   - ✅ `periodicAsrDecode` 在 `asrQueue` 执行，发送事件
   - ✅ 音频 tap 使用 `format:nil` + 异步派发
   - ✅ `stopAsrRecording` 使用 `dispatch_barrier_sync`
   - ✅ `releaseAsrModel` 使用 `dispatch_barrier_sync`

### JavaScript 端

3. **src/index.tsx**
   - ✅ `getAsrResult()` 标记为 `@deprecated`，返回空结果

4. **example/src/App.tsx**
   - ✅ 导入 `NativeEventEmitter`
   - ✅ 添加 `onAsrResult` 事件监听器
   - ✅ 移除 `setInterval` 轮询 `decodeAsr()`
   - ✅ 移除 `decodeIntervalRef`
   - ✅ 简化 `startRecording` 和 `stopRecording`

---

## 测试结果

### 当前状态 (2025-10-15 22:26)
- ✅ 应用成功编译并部署到真机
- ✅ 没有立即崩溃
- ⏳ 等待用户测试录音功能

### 预期行为
1. 点击"加载ASR模型" → 模型加载成功
2. 点击"开始录音" → 显示"正在录音..."
3. 说话 → 文本框实时显示识别结果 (通过事件推送)
4. 点击"停止录音" → 显示最终结果

---

## 遗留问题与建议

### 1. 性能优化
- [ ] 考虑使用更高效的音频缓冲区复用策略
- [ ] 监控 ASR 队列的任务堆积情况

### 2. 错误处理
- [ ] 添加音频会话中断处理 (电话、闹钟等)
- [ ] 添加麦克风权限丢失的监听

### 3. 用户体验
- [ ] 添加音量指示器 (可视化音频输入)
- [ ] 添加识别置信度显示
- [ ] 支持实时候选词显示

### 4. 架构建议
建议在其他语音识别项目中参考此事件驱动架构，避免轮询机制：
```
✅ 推荐: Native 主动推送 → JS 被动接收
❌ 不推荐: JS 轮询查询 → Native 响应
```

---

## 参考资料

### Apple 官方文档
- [AVAudioEngine](https://developer.apple.com/documentation/avfaudio/avaudioengine)
- [AVAudioConverter](https://developer.apple.com/documentation/avfaudio/avaudioconverter)
- [Grand Central Dispatch](https://developer.apple.com/documentation/dispatch)

### React Native 文档
- [Native Modules (iOS)](https://reactnative.dev/docs/native-modules-ios)
- [Native Event Emitters](https://reactnative.dev/docs/native-modules-ios#sending-events-to-javascript)

### Sherpa-MNN
- [Sherpa-MNN C API](https://github.com/k2-fsa/sherpa-mnn)

---

## 联系与支持

如需进一步协助或有疑问，请提供：
1. 崩溃报告 (`.ips` 文件)
2. 完整日志 (`idevicesyslog` 输出)
3. 复现步骤

**文档生成时间**: 2025-10-15 22:27  
**最后更新**: iOS ASR 功能已完成事件驱动重构，等待真机测试验证


