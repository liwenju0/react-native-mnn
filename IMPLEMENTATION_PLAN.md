# React Native MNN 实施计划

## 项目目录说明

本项目位于 `/Users/milter/react-native-mnn`，包含以下资源：

```
react-native-mnn/
├── IMPLEMENTATION_PLAN.md          # 本实施计划文档
├── MNN/                            # MNN 推理引擎源码
│   ├── include/MNN/                # MNN 头文件（包含 Express API）
│   ├── apps/frameworks/sherpa-mnn/ # Sherpa-MNN ASR 框架（参考）
│   ├── apps/iOS/MNNLLMChat/        # iOS 示例（参考）
│   └── transformers/               # Transformers 示例（参考）
├── PaddleOCR/                      # PaddleOCR 项目
│   └── deploy/android_demo/        # Android Demo（OCR+ASR 参考实现）
│       ├── app/src/main/cpp/       # C++ 实现（DB/CRNN 算法）
│       ├── app/src/main/java/      # Kotlin/Java 代码
│       └── app/MNN/libs/           # 预编译 MNN 库
├── models/                         # 模型文件目录
│   ├── ch_PP-OCRv5/                # OCR 模型（检测+识别）
│   └── sherpa-ncnn-...mnn/         # ASR MNN 模型
├── OpenCV-android-sdk/             # OpenCV Android SDK
├── opencv-4.8.0-android-sdk.zip    # OpenCV Android 压缩包
├── opencv-4.8.0-ios-framework.zip  # OpenCV iOS 压缩包
├── opencv2.framework/              # OpenCV iOS framework
├── react-native/                   # React Native 源码（参考）
└── sherpa-onnx/                    # Sherpa-ONNX 项目（参考）
```

**说明**:
- **MNN**: 阿里巴巴的移动端推理引擎，提供 Express API
- **PaddleOCR**: 百度的 OCR 工具包，android_demo 是我们的主要参考
- **Sherpa-MNN**: 基于 MNN 的 ASR 框架，在 `MNN/apps/frameworks/` 中
- **models**: 包含 OCR 和 ASR 的预训练模型
- **OpenCV**: 图像处理库，OCR 需要使用

## 目标

创建 `react-native-mnn` 模块，第一阶段实现 Android OCR + ASR：
- **OCR**: PP-OCRv5 中文识别
- **ASR**: 流式语音识别（基于 Sherpa-MNN）
- **技术**: MNN 推理引擎 + 本地参考实现
- **特点**: 离线运行、跨平台架构、模型打包进 npm

## 核心架构

### 技术栈
```
JavaScript/TypeScript (Turbo Module)
    ↓
Kotlin (Android) / Swift (iOS 未来)
    ↓
C++ (MNN Express API) ← 跨平台核心代码
    ↓
MNN 推理引擎
```

### 参考本地实现

**学习参考**（android_demo）:
- **OCR 算法参考**: `/Users/milter/react-native-mnn/PaddleOCR/deploy/android_demo/app/src/main/cpp/`
  - DB 后处理算法: `ocr_db_post_process.cpp` (复用)
  - CRNN 处理算法: `ocr_crnn_process.cpp` (复用)
  - 预处理逻辑: `preprocess.cpp` (复用)
  - 图像工具: `common/image_utils.cpp` (参考)

**我们的方案**（使用 MNN Express API）:
- **OCR Engine**: 自己实现，使用 Express API（跨平台）
- **ASR Engine**: 自己实现，使用 Express API（跨平台）
- **算法复用**: 前后处理算法从 android_demo 复制

**ASR 参考**:
- **Sherpa-MNN 框架**: `/Users/milter/react-native-mnn/MNN/apps/frameworks/sherpa-mnn`
  - 特征提取参考: `sherpa-mnn/csrc/features/`
  - 解码算法参考: `sherpa-mnn/csrc/`

### 包结构
```
android/src/main/
├── assets/models/          # 模型文件 (~43MB)
│   ├── ocr/               # PP-OCRv5 检测+识别 (~30MB)
│   └── asr/               # Transducer 模型 (~13MB)
├── jniLibs/arm64-v8a/     # 原生库
│   └── libMNN.so          # MNN 引擎 (~3MB)
└── cpp/                   # C++ 源码（使用 Express API）
    ├── OcrEngine.h/cpp          # OCR 引擎（Express API）
    ├── AsrEngine.h/cpp          # ASR 引擎（Express API）
    ├── ocr_db_post_process.cpp  # DB 后处理（复用 android_demo）
    ├── ocr_crnn_process.cpp     # CRNN 处理（复用 android_demo）
    ├── fbank.h/cpp              # Fbank 特征提取（参考 sherpa-mnn）
    └── MnnJni.cpp               # JNI 桥接
```

---

## 实施步骤

### 阶段 0: 项目初始化 (30分钟)

```bash
npx create-react-native-library@latest react-native-mnn
```

选择配置：
- Type: **Turbo module**
- Languages: **Kotlin & Objective-C**
- Test app: **Yes**

### 阶段 1: 依赖准备 (1小时)

#### 1.1 复制 MNN 库
```bash
# MNN 库（OCR 和 ASR 共用）
cp PaddleOCR/deploy/android_demo/app/MNN/libs/arm64-v8a/libMNN.so \
   android/src/main/jniLibs/arm64-v8a/

# MNN 头文件（包含 Express API）
cp -r MNN/include/MNN android/src/main/cpp/include/
```

#### 1.2 集成 OpenCV (OCR 用)
```bash
# 使用本地 OpenCV SDK
cp -r OpenCV-android-sdk android/
```

编辑 `android/build.gradle`:
```gradle
dependencies {
    implementation project(':opencv')
}

settings.gradle.kts:
include ':opencv'
project(':opencv').projectDir = file('../OpenCV-android-sdk/sdk')
```

#### 1.3 打包模型文件
```bash
# OCR 模型
cp -r models/ch_PP-OCRv5/* android/src/main/assets/models/ocr/

# ASR 模型 (MNN 格式)
cp -r models/sherpa-ncnn-streaming-zipformer-zh-14M-2023-02-23_mnn \
      android/src/main/assets/models/asr/
```

更新 `package.json`:
```json
{
  "files": [
    "android/src/main/assets/",
    "android/src/main/jniLibs/"
  ]
}
```

### 阶段 2: C++ 实现 (使用 Express API) (10-15小时)

#### 2.1 复制前后处理算法
```bash
cd android/src/main/cpp

# 复制 OCR 前后处理（算法复用）
cp /Users/milter/react-native-mnn/PaddleOCR/deploy/android_demo/app/src/main/cpp/ocr_db_post_process.* .
cp /Users/milter/react-native-mnn/PaddleOCR/deploy/android_demo/app/src/main/cpp/ocr_crnn_process.* .
cp /Users/milter/react-native-mnn/PaddleOCR/deploy/android_demo/app/src/main/cpp/preprocess.* .
cp /Users/milter/react-native-mnn/PaddleOCR/deploy/android_demo/app/src/main/cpp/ocr_clipper.* .
cp /Users/milter/react-native-mnn/PaddleOCR/deploy/android_demo/app/src/main/cpp/common.h .
```

#### 2.2 实现 OCR Engine (使用 Express API)

**OcrEngine.h**:
```cpp
#pragma once
#include <MNN/expr/Module.hpp>
#include <opencv2/opencv.hpp>

namespace mnn {

struct OcrResult {
    std::vector<std::string> texts;
    std::vector<float> scores;
    std::vector<std::vector<cv::Point>> boxes;
};

class OcrEngine {
public:
    bool loadModel(const std::string& detPath, 
                   const std::string& recPath,
                   const std::string& keysPath);
    OcrResult recognize(const cv::Mat& image);
    void release();
    
private:
    std::shared_ptr<MNN::Express::Module> detModule_;
    std::shared_ptr<MNN::Express::Module> recModule_;
    std::vector<std::string> keys_;
};

} // namespace mnn
```

**OcrEngine.cpp** (使用 Express API):
```cpp
#include "OcrEngine.h"
#include "ocr_db_post_process.h"  // 复用 android_demo 的算法
#include "ocr_crnn_process.h"     // 复用 android_demo 的算法

bool OcrEngine::loadModel(...) {
    // 使用 Express API 加载模型
    detModule_ = MNN::Express::Module::load(
        {"x"}, {"sigmoid_0.tmp_0"}, 
        detPath.c_str()
    );
    
    recModule_ = MNN::Express::Module::load(
        {"x"}, {"softmax_0.tmp_0"}, 
        recPath.c_str()
    );
    
    // 加载字典
    loadKeys(keysPath);
    return true;
}

OcrResult OcrEngine::recognize(const cv::Mat& image) {
    // 1. 文本检测（使用 Express API 推理）
    auto input = MNN::Express::_Input({1, 3, h, w}, MNN::Express::NCHW);
    // ... 预处理
    auto detOut = detModule_->forward(input);
    
    // 2. DB 后处理（复用 android_demo 的算法）
    auto boxes = dbPostProcess(detOut);
    
    // 3. 文本识别
    OcrResult result;
    for (auto& box : boxes) {
        auto roi = cropBox(image, box);
        auto recInput = preprocessRoi(roi);
        auto recOut = recModule_->forward(recInput);
        
        // CRNN 解码（复用 android_demo 的算法）
        auto text = crnnDecode(recOut, keys_);
        result.texts.push_back(text);
    }
    
    return result;
}
```

**参考**:
- android_demo 的 DB/CRNN 算法（复用）
- MNN Express API 文档: https://www.yuque.com/mnn/cn/express

#### 2.3 实现 ASR Engine (使用 Express API)

**AsrEngine.h**:
```cpp
#pragma once
#include <MNN/expr/Module.hpp>

namespace mnn {

struct AsrResult {
    std::string text;
    float score;
};

class AsrEngine {
public:
    bool loadModel(const std::string& encoderPath,
                   const std::string& decoderPath,
                   const std::string& joinerPath,
                   const std::string& tokensPath);
    
    void* createStream();
    void acceptWaveform(void* stream, const float* samples, int numSamples);
    bool isReady(void* stream);
    void decode(void* stream);
    AsrResult getResult(void* stream);
    void release();
    
private:
    std::shared_ptr<MNN::Express::Module> encoderModule_;
    std::shared_ptr<MNN::Express::Module> decoderModule_;
    std::shared_ptr<MNN::Express::Module> joinerModule_;
    std::map<int, std::string> tokens_;
};

} // namespace mnn
```

**AsrEngine.cpp** (使用 Express API):
```cpp
#include "AsrEngine.h"
#include "fbank.h"  // 参考 sherpa-mnn 的特征提取

bool AsrEngine::loadModel(...) {
    // 使用 Express API 加载 Transducer 模型
    encoderModule_ = MNN::Express::Module::load(..., encoderPath.c_str());
    decoderModule_ = MNN::Express::Module::load(..., decoderPath.c_str());
    joinerModule_ = MNN::Express::Module::load(..., joinerPath.c_str());
    
    loadTokens(tokensPath);
    return true;
}

void AsrEngine::acceptWaveform(void* stream, const float* samples, int numSamples) {
    // 1. 提取 Fbank 特征（参考 sherpa-mnn）
    auto features = extractFbank(samples, numSamples, 16000, 80);
    
    // 2. Encoder 推理（Express API）
    auto encoderOut = encoderModule_->forward(features);
    
    // 缓存到 stream
}

void AsrEngine::decode(void* stream) {
    // 3. Decoder 推理（Express API）
    auto decoderOut = decoderModule_->forward(context);
    
    // 4. Joiner 推理（Express API）
    auto logits = joinerModule_->forward({encoderOut, decoderOut});
    
    // 5. Greedy Search 解码
    int tokenId = argmax(logits);
    updateResult(stream, tokens_[tokenId]);
}
```

**参考**:
- Sherpa-MNN 特征提取: `/Users/milter/react-native-mnn/MNN/apps/frameworks/sherpa-mnn/sherpa-mnn/csrc/features/`
- Sherpa-MNN 解码逻辑: `/Users/milter/react-native-mnn/MNN/apps/frameworks/sherpa-mnn/sherpa-mnn/csrc/`

#### 2.4 CMakeLists.txt
```cmake
cmake_minimum_required(VERSION 3.13)
project(react-native-mnn)

set(CMAKE_CXX_STANDARD 17)

# OpenCV
set(OpenCV_DIR "../OpenCV-android-sdk/sdk/native/jni")
find_package(OpenCV REQUIRED)

# MNN（包含 Express API）
include_directories(${CMAKE_CURRENT_SOURCE_DIR}/src/main/cpp/include)
add_library(MNN SHARED IMPORTED)
set_target_properties(MNN PROPERTIES
    IMPORTED_LOCATION ${CMAKE_CURRENT_SOURCE_DIR}/src/main/jniLibs/${ANDROID_ABI}/libMNN.so
)

# 源文件
file(GLOB SOURCES "src/main/cpp/*.cpp")

add_library(${CMAKE_PROJECT_NAME} SHARED ${SOURCES})

target_link_libraries(
    ${CMAKE_PROJECT_NAME}
    MNN              # OCR 和 ASR 共用
    ${OpenCV_LIBS}   # OCR 使用
    android
    log
)
```

### 阶段 3: JNI + Kotlin 模块 (2小时)

#### 3.1 JNI 桥接层

**MnnJni.cpp**:
```cpp
#include <jni.h>
#include <android/asset_manager_jni.h>
#include "OcrEngine.h"
#include "AsrEngine.h"

extern "C" {

// OCR JNI 方法
JNIEXPORT jlong JNICALL
Java_com_reactnativemnn_MnnModule_nativeLoadOcrModel(...) {
    auto* engine = new OcrEngine();
    // 从 AssetManager 加载
    bool success = engine->loadModel(...);
    return success ? reinterpret_cast<jlong>(engine) : 0;
}

JNIEXPORT jobject JNICALL
Java_com_reactnativemnn_MnnModule_nativeRecognizeImage(...) {
    auto* engine = reinterpret_cast<OcrEngine*>(enginePtr);
    auto result = engine->recognize(mat);
    return convertToJavaObject(env, result);
}

// ASR JNI 方法
JNIEXPORT jlong JNICALL
Java_com_reactnativemnn_MnnModule_nativeLoadAsrModel(...) {
    auto* engine = new AsrEngine();
    bool success = engine->loadModel(...);
    return success ? reinterpret_cast<jlong>(engine) : 0;
}

JNIEXPORT jlong JNICALL
Java_com_reactnativemnn_MnnModule_nativeCreateAsrStream(...) {
    auto* engine = reinterpret_cast<AsrEngine*>(enginePtr);
    return reinterpret_cast<jlong>(engine->createStream());
}

JNIEXPORT void JNICALL
Java_com_reactnativemnn_MnnModule_nativeAcceptWaveform(...) {
    auto* engine = reinterpret_cast<AsrEngine*>(enginePtr);
    engine->acceptWaveform(stream, samples, numSamples);
}

JNIEXPORT jstring JNICALL
Java_com_reactnativemnn_MnnModule_nativeGetAsrResult(...) {
    auto* engine = reinterpret_cast<AsrEngine*>(enginePtr);
    auto result = engine->getResult(stream);
    return env->NewStringUTF(result.text.c_str());
}

} // extern "C"
```

#### 3.2 Kotlin 模块

**MnnModule.kt**:
```kotlin
package com.reactnativemnn

import android.content.res.AssetManager
import android.media.AudioFormat
import android.media.AudioRecord
import android.media.MediaRecorder
import com.facebook.react.bridge.*
import com.facebook.react.modules.core.DeviceEventManagerModule
import java.util.concurrent.Executors
import java.util.concurrent.atomic.AtomicBoolean

class MnnModule(reactContext: ReactApplicationContext) : 
    ReactContextBaseJavaModule(reactContext) {
    
    override fun getName() = "Mnn"
    
    companion object {
        private const val TAG = "MnnModule"
        private const val SAMPLE_RATE = 16000
        init {
            System.loadLibrary("react-native-mnn")
        }
    }
    
    // OCR
    private var ocrEnginePtr: Long = 0
    
    // ASR
    private var asrEnginePtr: Long = 0
    private var asrStreamPtr: Long = 0
    private var audioRecord: AudioRecord? = null
    private var isRecording = AtomicBoolean(false)
    private val executorService = Executors.newSingleThreadExecutor()
    
    // ========================================
    // OCR 方法
    // ========================================
    
    @ReactMethod
    fun loadOcrModel(promise: Promise) {
        try {
            ocrPipelinePtr = nativeLoadOcrModel(
                reactApplicationContext.assets,
                "models/ocr/det.mnn",
                "models/ocr/rec.mnn",
                "models/ocr/keys.txt"
            )
            promise.resolve("OCR loaded")
        } catch (e: Exception) {
            promise.reject("OCR_ERROR", e.message, e)
        }
    }
    
    @ReactMethod
    fun recognizeImage(imagePath: String, promise: Promise) {
        try {
            val bitmap = android.graphics.BitmapFactory.decodeFile(imagePath)
            val result = nativeRecognizeImage(ocrPipelinePtr, bitmap)
            promise.resolve(result)
        } catch (e: Exception) {
            promise.reject("OCR_ERROR", e.message, e)
        }
    }
    
    // ========================================
    // ASR 方法（使用 android_demo 的 Sherpa-MNN API）
    // ========================================
    
    @ReactMethod
    fun loadAsrModel(promise: Promise) {
        try {
            val modelDir = "models/asr/sherpa-ncnn-streaming-zipformer-zh-14M-2023-02-23_mnn"
            
            asrEnginePtr = nativeLoadAsrModel(
                reactApplicationContext.assets,
                "$modelDir/encoder-epoch-99-avg-1.mnn",
                "$modelDir/decoder-epoch-99-avg-1.mnn",
                "$modelDir/joiner-epoch-99-avg-1.mnn",
                "$modelDir/tokens.txt"
            )
            
            if (asrEnginePtr == 0L) {
                promise.reject("ASR_ERROR", "Failed to load model")
                return
            }
            
            promise.resolve("ASR loaded")
        } catch (e: Exception) {
            promise.reject("ASR_ERROR", e.message, e)
        }
    }
    
    @ReactMethod
    fun startAsrRecording(promise: Promise) {
        if (asrEnginePtr == 0L) {
            promise.reject("ASR_ERROR", "ASR not loaded")
            return
        }
        
        asrStreamPtr = nativeCreateAsrStream(asrEnginePtr)
        
        val bufferSize = AudioRecord.getMinBufferSize(
            SAMPLE_RATE,
            AudioFormat.CHANNEL_IN_MONO,
            AudioFormat.ENCODING_PCM_16BIT
        )
        
        audioRecord = AudioRecord(
            MediaRecorder.AudioSource.MIC,
            SAMPLE_RATE,
            AudioFormat.CHANNEL_IN_MONO,
            AudioFormat.ENCODING_PCM_16BIT,
            bufferSize
        )
        
        audioRecord?.startRecording()
        isRecording.set(true)
        
        executorService.execute { processAudio() }
        promise.resolve("Recording started")
    }
    
    @ReactMethod
    fun stopAsrRecording(promise: Promise) {
        isRecording.set(false)
        audioRecord?.stop()
        audioRecord?.release()
        audioRecord = null
        
        asrStream?.let { stream ->
            val result = asrRecognizer?.getResult(stream)
            sendEvent("onAsrFinalResult", Arguments.createMap().apply {
                putString("text", result?.text ?: "")
            })
        }
        
        promise.resolve("Recording stopped")
    }
    
    private fun processAudio() {
        val buffer = ShortArray(3200)  // 0.2秒
        
        while (isRecording.get()) {
            val read = audioRecord?.read(buffer, 0, buffer.size) ?: 0
            if (read > 0) {
                val samples = FloatArray(read) { buffer[it] / 32768.0f }
                
                nativeAcceptWaveform(asrEnginePtr, asrStreamPtr, samples)
                
                while (nativeIsReady(asrEnginePtr, asrStreamPtr)) {
                    nativeDecode(asrEnginePtr, asrStreamPtr)
                }
                
                val text = nativeGetAsrResult(asrEnginePtr, asrStreamPtr)
                sendEvent("onAsrPartialResult", Arguments.createMap().apply {
                    putString("text", text)
                })
            }
        }
    }
    
    private fun sendEvent(eventName: String, params: WritableMap) {
        reactApplicationContext
            .getJSModule(DeviceEventManagerModule.RCTDeviceEventEmitter::class.java)
            .emit(eventName, params)
    }
    
    // Native 方法声明
    private external fun nativeLoadOcrModel(...): Long
    private external fun nativeRecognizeImage(...): WritableMap
    private external fun nativeReleaseOcrModel(enginePtr: Long)
    
    private external fun nativeLoadAsrModel(...): Long
    private external fun nativeCreateAsrStream(enginePtr: Long): Long
    private external fun nativeAcceptWaveform(enginePtr: Long, streamPtr: Long, samples: FloatArray)
    private external fun nativeIsReady(enginePtr: Long, streamPtr: Long): Boolean
    private external fun nativeDecode(enginePtr: Long, streamPtr: Long)
    private external fun nativeGetAsrResult(enginePtr: Long, streamPtr: Long): String
    private external fun nativeReleaseAsrStream(enginePtr: Long, streamPtr: Long)
    private external fun nativeReleaseAsrModel(enginePtr: Long)
}
```

### 阶段 4: TypeScript API (45分钟)

**src/NativeMnn.ts**:
```typescript
import type { TurboModule } from 'react-native';
import { TurboModuleRegistry } from 'react-native';

export interface OcrResult {
  texts: string[];
  scores: number[];
  boxes: number[][][];
}

export interface Spec extends TurboModule {
  // OCR
  loadOcrModel(): Promise<string>;
  recognizeImage(imagePath: string): Promise<OcrResult>;
  releaseOcrModel(): Promise<void>;
  
  // ASR
  loadAsrModel(): Promise<string>;
  startAsrRecording(): Promise<string>;
  stopAsrRecording(): Promise<string>;
  releaseAsrModel(): Promise<void>;
}

export default TurboModuleRegistry.getEnforcing<Spec>('Mnn');
```

**src/index.tsx**:
```typescript
import { NativeEventEmitter } from 'react-native';
import NativeMnn from './NativeMnn';

export type { OcrResult } from './NativeMnn';

// OCR API
export const loadOcrModel = () => NativeMnn.loadOcrModel();
export const recognizeImage = (path: string) => NativeMnn.recognizeImage(path);
export const releaseOcrModel = () => NativeMnn.releaseOcrModel();

// ASR API
export const loadAsrModel = () => NativeMnn.loadAsrModel();
export const startAsrRecording = () => NativeMnn.startAsrRecording();
export const stopAsrRecording = () => NativeMnn.stopAsrRecording();
export const releaseAsrModel = () => NativeMnn.releaseAsrModel();

// ASR 事件
const eventEmitter = new NativeEventEmitter(NativeMnn);
export const addAsrListener = (
  onPartial: (text: string) => void,
  onFinal: (text: string) => void
) => {
  const sub1 = eventEmitter.addListener('onAsrPartialResult', onPartial);
  const sub2 = eventEmitter.addListener('onAsrFinalResult', onFinal);
  return () => { sub1.remove(); sub2.remove(); };
};
```

### 阶段 5: 测试 (4-5小时)

**example/src/App.tsx**:
```tsx
import React, { useState } from 'react';
import { Button, Text, ScrollView } from 'react-native';
import * as Mnn from 'react-native-mnn';
import RNFS from 'react-native-fs';

export default function App() {
  const [ocrResult, setOcrResult] = useState('');
  const [asrText, setAsrText] = useState('');

  const testOcr = async () => {
    await Mnn.loadOcrModel();
    const testImage = `${RNFS.DocumentDirectoryPath}/test.jpg`;
    await RNFS.copyFileAssets('test.jpg', testImage);
    const result = await Mnn.recognizeImage(testImage);
    setOcrResult(result.texts.join('\n'));
  };

  const testAsr = async () => {
    await Mnn.loadAsrModel();
    Mnn.addAsrListener(
      (text) => setAsrText(text),
      (text) => setAsrText(text)
    );
    await Mnn.startAsrRecording();
    setTimeout(() => Mnn.stopAsrRecording(), 10000);
  };

  return (
    <ScrollView style={{ padding: 20 }}>
      <Button title="测试 OCR" onPress={testOcr} />
      <Text>OCR: {ocrResult}</Text>
      
      <Button title="测试 ASR" onPress={testAsr} />
      <Text>ASR: {asrText}</Text>
    </ScrollView>
  );
}
```

### 阶段 6: 编译和发布 (1小时)

```bash
cd example/android && ./gradlew assembleDebug
cd example && npx react-native run-android
npm pack  # ~51MB (包含 libsherpa-mnn-jni.so)
npm publish
```

---

## 时间估算

| 阶段 | 内容 | 时间 |
|------|------|------|
| 0 | 项目初始化 | 30分钟 |
| 1 | 依赖准备 | 1小时 |
| 2.1 | 复制前后处理算法 | 30分钟 |
| 2.2 | OCR Engine (Express API) | 4-5小时 |
| 2.3 | ASR Engine (Express API) | 8-12小时 |
| 2.4 | CMakeLists 配置 | 30分钟 |
| 3 | JNI + Kotlin 模块 | 2小时 |
| 4 | TypeScript API | 45分钟 |
| 5 | 测试 | 4-5小时 |
| 6 | 编译发布 | 1小时 |
| **总计** | **v0.1.0** | **22-28小时** |

---

## 版本规划

### v0.1.0 - Android OCR + ASR ✅
- 使用 MNN Express API 实现
- OCR: PP-OCRv5（复用 android_demo 算法）
- ASR: Transducer（参考 Sherpa-MNN）
- 包大小: ~46MB

### v0.2.0 - iOS 支持 (预估 6-8小时)
- **80% 代码复用**（OcrEngine.cpp, AsrEngine.cpp）
- 平台适配：
  - Objective-C++ 桥接
  - NSBundle 资源加载
  - AVAudioEngine 录音
- 参考: `/Users/milter/react-native-mnn/MNN/apps/iOS/MNNLLMChat`

### v0.3.0 - VLM 功能
- 参考 `/Users/milter/react-native-mnn/MNN/apps/Android/MnnLlmChat`

---

## 技术优势

### 1. 跨平台架构
- **80% C++ 代码在 Android/iOS 之间复用**
- 统一的 Express API
- iOS 移植仅需 6-8 小时

### 2. 算法复用
- 复用 android_demo 的 DB/CRNN 算法
- 参考 Sherpa-MNN 的特征提取和解码
- 减少算法开发时间

### 3. 离线运行
- 模型打包进 npm
- 无网络依赖
- 隐私安全

### 4. 高性能
- MNN Express API 优化
- ARM NEON 加速
- 自动内存管理

---

## 参考资源

### 本地实现
- **android_demo**: `/Users/milter/react-native-mnn/PaddleOCR/deploy/android_demo`
- **Sherpa-MNN**: `/Users/milter/react-native-mnn/MNN/apps/frameworks/sherpa-mnn`
- **MNN iOS**: `/Users/milter/react-native-mnn/MNN/apps/iOS/MNNLLMChat`
- **MNN transformers**: `/Users/milter/react-native-mnn/MNN/transformers`

### 官方文档
- **React Native 新架构**: https://reactnative.dev/docs/the-new-architecture/landing-page
- **Turbo Modules**: https://reactnative.dev/docs/the-new-architecture/pillars-turbomodules
- **MNN**: https://github.com/alibaba/MNN

---

## 常见问题

### Q: 为什么使用 Express API 而不是直接复用 android_demo？
A: **为了跨平台扩展性**。虽然当前工作量增加 10小时（22-28h vs 12-15h），但 iOS 移植只需 6-8 小时，而复用方案需要 10-12 小时。长期看更值得。

### Q: Express API 和底层 API 的区别？
A: 
- **Express API**: 高层 C++ API，跨平台，自动内存管理，类似 PyTorch
- **底层 API**: 需要手动管理 Session/Tensor，平台相关代码更多

### Q: iOS 移植要多久？
A: **6-8小时**。80% C++ 代码（OcrEngine, AsrEngine）直接复用，只需平台适配。

### Q: 包为什么是 46MB？
A: 模型 43MB + libMNN.so 3MB。不需要 libsherpa-mnn-jni.so（省 5MB）。

### Q: 能在线更新模型吗？
A: 可以，下载后用 `loadModel(localPath)` 加载。
