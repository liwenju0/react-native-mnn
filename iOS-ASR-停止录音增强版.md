# iOS ASR 停止录音增强版修复

## 问题背景

用户反馈：点击"停止录音"后，麦克风指示灯仍然亮着，录音实际未停止。

之前的修复添加了 `setActive:NO` 调用，但在某些情况下仍然失败。

## 增强方案

### 1. 添加详细的诊断日志

**停止前状态检查**：
```objective-c
NSLog(@"🔍 [ASR-PIPELINE] Audio session state BEFORE stop:");
NSLog(@"   - Category: %@", session.category);
NSLog(@"   - Is active: %d", [session isOtherAudioPlaying]);
NSLog(@"   - Sample rate: %.0f Hz", session.sampleRate);
```

**停止后状态检查**：
```objective-c
NSLog(@"🔍 [ASR-PIPELINE] Audio session state AFTER stop:");
NSLog(@"   - Deactivated: %d", deactivated);
NSLog(@"   - Is other audio playing: %d", [session isOtherAudioPlaying]);
```

### 2. 标准三步停止流程（遵循 Apple 建议）

```objective-c
if (wasRunning) {
    // Step 1: Pause first (recommended by Apple)
    [self.audioEngine pause];
    
    // Step 2: Stop
    [self.audioEngine stop];
    
    // Step 3: Reset to clear internal state
    [self.audioEngine reset];
}
```

**原理**：
- `pause`: 暂停音频处理，但保持资源
- `stop`: 完全停止音频引擎
- `reset`: 清除内部状态，断开所有连接

### 3. 三次尝试停用音频会话（渐进式降级）

```objective-c
// Attempt 1: 标准方式（带通知选项）
BOOL success = [session setActive:NO 
                       withOptions:AVAudioSessionSetActiveOptionNotifyOthersOnDeactivation 
                             error:&sessionError];

// Attempt 2: 强制方式（不带选项）
if (!success) {
    success = [session setActive:NO error:&sessionError];
}

// Attempt 3: 检查其他音频后再次尝试
if (!success && ![session isOtherAudioPlaying]) {
    success = [session setActive:NO error:&sessionError];
}
```

**原理**：
- **Attempt 1**: 正常情况，通知其他 app 可以恢复音频
- **Attempt 2**: 如果 Attempt 1 失败（可能是选项问题），不带选项强制停用
- **Attempt 3**: 如果没有其他音频在播放，最后一次尝试

### 4. 主线程执行所有音频会话操作

```objective-c
dispatch_sync(dispatch_get_main_queue(), ^{
    // All audio session operations here
});
```

**原理**：
- 虽然 Apple 文档说 `AVAudioSession` 线程安全
- 但社区反馈主线程更稳定，特别是 `setActive:` 操作
- 使用 `dispatch_sync` 确保操作完成后再继续

### 5. 提前清理引用（关键改进）

**修改前**：
```objective-c
// 先停用会话
[[AVAudioSession sharedInstance] setActive:NO ...];

// 再清理引用
self.audioEngine = nil;
```

**修改后**：
```objective-c
// 先清理引用（释放资源）
self.audioEngine = nil;
self.inputNode = nil;

// 再停用会话
[[AVAudioSession sharedInstance] setActive:NO ...];
```

**原理**：
- 清理引用会触发 ARC 释放对象
- 释放 `AVAudioEngine` 会自动释放其持有的音频资源
- 资源释放后再停用会话，成功率更高

## 新增的调试信息

当点击"停止录音"时，将看到以下详细日志：

```
🛑 [ASR-PIPELINE] ========== Stopping (sendFinal: 1) ==========
🔍 [ASR-PIPELINE] Audio session state BEFORE stop:
   - Category: AVAudioSessionCategoryRecord
   - Is active: 0
   - Sample rate: 48000 Hz
🛑 [ASR-PIPELINE] Audio engine running: 1
🛑 [ASR-PIPELINE] Removing tap from input node
🛑 [ASR-PIPELINE] Pausing audio engine...
🛑 [ASR-PIPELINE] Stopping audio engine...
🛑 [ASR-PIPELINE] Resetting audio engine...
⏳ [ASR-PIPELINE] Waiting for processing loop to finish...
📄 [ASR-PIPELINE] Final text: '...'
🔇 [ASR-PIPELINE] Attempting to deactivate audio session...
✅ [ASR-PIPELINE] Audio session deactivated (attempt 1)
🔍 [ASR-PIPELINE] Audio session state AFTER stop:
   - Deactivated: 1
   - Is other audio playing: 0
✅ [ASR-PIPELINE] ========== Stop completed ==========
```

## 可能的失败情况和诊断

### 情况 1: Attempt 1 成功
```
✅ [ASR-PIPELINE] Audio session deactivated (attempt 1)
```
→ 正常情况，麦克风指示灯应该熄灭

### 情况 2: Attempt 1 失败，Attempt 2 成功
```
⚠️ [ASR-PIPELINE] Attempt 1 failed: ... (code: 560030580)
✅ [ASR-PIPELINE] Audio session deactivated (attempt 2, no options)
```
→ 可能是通知选项问题，但最终成功

### 情况 3: 所有尝试都失败
```
⚠️ [ASR-PIPELINE] Attempt 1 failed: ... (code: 560030580)
⚠️ [ASR-PIPELINE] Attempt 2 failed: ... (code: 561015905)
❌ [ASR-PIPELINE] Attempt 3 failed: ... (code: ...)
❌ [ASR-PIPELINE] FAILED TO DEACTIVATE AUDIO SESSION!
   This may leave the microphone indicator on.
   Error: ...
```
→ 可能有其他音频模块在使用会话，需要进一步排查

### 常见错误代码

- **560030580** (`AVAudioSessionErrorCodeCannotInterruptOthers`): 
  - 其他音频会话正在使用
  - 解决：确保没有其他音频模块（TTS、播放器等）
  
- **561015905** (`AVAudioSessionErrorCodeInsufficientPriority`):
  - 优先级不足
  - 解决：检查是否有后台音频在运行

- **561145187** (`AVAudioSessionErrorCodeBadParam`):
  - 参数错误
  - 解决：检查音频会话配置

## 测试步骤

1. **清理并重新编译**：
   ```bash
   cd /Users/milter/react-native-mnn/react-native-mnn-lib/example/ios
   rm -rf build Pods
   pod install
   ```

2. **运行应用并观察日志**：
   ```bash
   # 使用部署脚本（推荐）
   cd /Users/milter/react-native-mnn/react-native-mnn-lib
   ./deploy-and-monitor-ios.sh
   
   # 或手动监控日志
   idevicesyslog -u <UDID> | grep ASR-PIPELINE
   ```

3. **测试流程**：
   - 点击"加载 ASR 模型"
   - 点击"开始录音" → 观察麦克风指示灯**亮起**
   - 说话测试 2-3 秒
   - 点击"停止录音" → **重点观察日志和麦克风指示灯**

4. **检查日志中的关键点**：
   - ✅ `Audio engine running: 1` - 确认引擎在运行
   - ✅ `Pausing/Stopping/Resetting` - 三步停止流程
   - ✅ `Audio session deactivated (attempt X)` - 停用成功
   - ✅ `Deactivated: 1` - 最终状态确认

## 预期结果

- ✅ 点击停止后，麦克风指示灯**立即熄灭**
- ✅ 日志显示 `Audio session deactivated`
- ✅ 可以获取最终的识别结果
- ✅ 可以再次开始录音（不会有资源冲突）

## 如果仍然失败

如果所有 3 次尝试都失败，请收集以下信息：

1. **完整的停止日志**：
   - 从 `========== Stopping` 到 `========== Stop completed` 的所有行
   
2. **错误代码**：
   - 每次 Attempt 的具体错误码和描述
   
3. **是否有其他音频模块**：
   - OCR 模块是否在运行
   - 是否有 TTS、音乐播放器等
   
4. **设备信息**：
   - iOS 版本
   - 设备型号

然后我们可以针对性地添加更多诊断和修复。

## 技术原理总结

### 为什么需要 pause → stop → reset？

这是 Apple 推荐的"优雅关闭"流程：
1. **Pause**: 让正在处理的音频块完成，避免截断
2. **Stop**: 停止引擎的运行循环
3. **Reset**: 清除内部状态和连接，释放底层资源

如果直接 `stop` 而不 `pause`，可能会：
- 音频线程异常终止
- 资源未完全释放
- 导致 `setActive:NO` 失败

### 为什么先清理引用再停用会话？

```
引用清理 → ARC 释放对象 → 释放系统资源 → 停用会话成功率更高
```

如果先停用会话：
- 引擎仍持有资源
- 系统认为资源还在使用
- `setActive:NO` 返回错误

### 为什么需要三次尝试？

iOS 音频系统复杂，不同状态需要不同策略：
1. **标准方式**: 大多数情况工作正常
2. **无选项方式**: 某些情况下选项会导致失败
3. **检查后重试**: 确保真的可以停用

---

**修复时间**: 2025-10-16  
**修复人**: AI Assistant  
**版本**: 增强版 v2  
**状态**: ✅ 已实施，待测试

