# iOS ASR 停止录音问题修复

## 问题症状

点击"停止录音"按钮后，录音仍在继续，麦克风指示灯不熄灭。

## 问题分析

### 原始代码问题

在 `ASRAudioPipeline.mm` 的 `stop:` 方法中存在以下问题：

1. **操作顺序错误**：
   ```objective-c
   // ❌ 错误：先停止引擎，再移除 tap
   [self.audioEngine stop];
   [self.inputNode removeTapOnBus:0];
   ```
   正确的顺序应该是：先移除 tap，再停止引擎。

2. **线程问题**：
   - 音频引擎操作在后台线程（asrQueue）执行
   - AVAudioEngine 的某些操作应该在主线程执行

3. **音频会话未停用**：
   - 只停止了音频引擎，但没有停用 `AVAudioSession`
   - 导致麦克风权限/指示灯保持激活状态

4. **等待时间不足**：
   - 只等待 50ms 让处理循环退出
   - 可能导致资源清理不彻底

## 修复方案

### 修改点 1：正确的停止顺序和线程处理

**修改前**：
```objective-c
self.isRecording = NO;
self.processingLoopRunning = NO;

usleep(50000); // 50ms

// 后面才停止音频引擎（在后台线程）
if (self.audioEngine && [self.audioEngine isRunning]) {
    [self.audioEngine stop];
}
if (self.inputNode) {
    [self.inputNode removeTapOnBus:0];
}
```

**修改后**：
```objective-c
// Stop recording flags first
self.isRecording = NO;
self.processingLoopRunning = NO;

// Stop audio engine immediately on main thread
dispatch_sync(dispatch_get_main_queue(), ^{
    if (self.inputNode) {
        NSLog(@"🛑 [ASR-PIPELINE] Removing tap from input node");
        [self.inputNode removeTapOnBus:0];
    }
    
    if (self.audioEngine && [self.audioEngine isRunning]) {
        NSLog(@"🛑 [ASR-PIPELINE] Stopping audio engine");
        [self.audioEngine stop];
    }
});

// Wait for processing loop to finish
NSLog(@"⏳ [ASR-PIPELINE] Waiting for processing loop to finish...");
usleep(100000); // 100ms - give more time for loop to exit
```

### 修改点 2：停用音频会话

**添加**：
```objective-c
// Deactivate audio session
NSError *sessionError = nil;
[[AVAudioSession sharedInstance] setActive:NO 
                                withOptions:AVAudioSessionSetActiveOptionNotifyOthersOnDeactivation 
                                      error:&sessionError];
if (sessionError) {
    NSLog(@"⚠️ [ASR-PIPELINE] Failed to deactivate audio session: %@", sessionError);
} else {
    NSLog(@"✅ [ASR-PIPELINE] Audio session deactivated");
}
```

## 修复的关键点

1. **使用 `dispatch_sync` 到主线程**：
   - 确保音频引擎操作在主线程执行
   - 使用 `dispatch_sync` 而不是 `dispatch_async`，确保操作完成后再继续

2. **正确的停止顺序**：
   ```
   1. 设置标志位（isRecording = NO, processingLoopRunning = NO）
   2. 在主线程移除 tap
   3. 在主线程停止音频引擎
   4. 等待处理循环退出（100ms）
   5. 处理最终结果
   6. 清理缓冲区
   7. 停用音频会话
   8. 清理引用
   ```

3. **增加等待时间**：
   - 从 50ms 增加到 100ms
   - 确保处理循环有足够时间完全退出

4. **停用音频会话**：
   - 使用 `setActive:NO` 停用会话
   - 使用 `NotifyOthersOnDeactivation` 选项通知其他音频会话
   - 这会关闭麦克风并熄灭指示灯

## 影响的文件

- `/Users/milter/react-native-mnn/react-native-mnn-lib/ios/ASRAudioPipeline.mm`
  - `stop:` 方法（第 392-462 行）

## 测试步骤

1. 重新编译应用
2. 点击"加载 ASR 模型"
3. 点击"开始录音" - 观察麦克风指示灯亮起
4. 说话测试
5. 点击"停止录音" - **观察麦克风指示灯立即熄灭**
6. 检查控制台日志确认停止流程完整

## 预期结果

- ✅ 点击停止后，麦克风指示灯立即熄灭
- ✅ 音频引擎正确停止
- ✅ 处理循环完全退出
- ✅ 音频会话被正确停用
- ✅ 可以获取最终的识别结果

## 日志输出示例

成功停止时的日志：
```
🛑 [ASR-STOP] ==== stopAsrRecording called ====
   - isRecording: 1, pipeline: 0x...
🛑 [ASR-PIPELINE] Stopping (sendFinal: 1)
🛑 [ASR-PIPELINE] Removing tap from input node
🛑 [ASR-PIPELINE] Stopping audio engine
⏳ [ASR-PIPELINE] Waiting for processing loop to finish...
✅ [ASR-PIPELINE] Processing loop exited
📄 [ASR-PIPELINE] Final text: '...'
✅ [ASR-PIPELINE] Audio session deactivated
✅ [ASR-PIPELINE] Stopped successfully
✅ [ASR-STOP] Recording stopped successfully
```

## 技术说明

### 为什么要在主线程停止音频引擎？

`AVAudioEngine` 和 `AVAudioNode` 的某些操作（特别是 `removeTapOnBus:`）需要在创建它们的线程上执行。通常音频引擎在主线程创建，因此停止操作也应该在主线程执行。

### 为什么使用 `dispatch_sync` 而不是 `dispatch_async`？

使用同步调度确保音频引擎完全停止后，才继续执行后续的清理操作。如果使用异步调度，可能会在音频引擎还在运行时就开始清理资源。

### 为什么要停用音频会话？

iOS 系统通过 `AVAudioSession` 管理音频资源。即使停止了音频引擎，如果会话仍然活跃，系统可能会保持麦克风激活。显式停用会话确保完全释放音频资源。

---

**修复时间**: 2025-10-16  
**修复人**: AI Assistant  
**状态**: ✅ 已修复，待测试  
**关联问题**: iOS ASR 崩溃修复

