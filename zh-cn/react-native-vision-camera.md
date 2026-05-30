> 文档模板：v0.4.1

# <center>react-native-vision-camera</center>

本项目基于 [react-native-vision-camera](https://github.com/mrousavy/react-native-vision-camera) 开发。

| 三方库名称    | 三方库版本    | 发布信息     | 支持RN版本    | Autolink     | 编译API版本     | 社区基线版本    | npm地址                |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-vision-camera | 4.6.1 | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-vision-camera/releases)   | 0.61.*       | 否 | API12+ | 4.7.0  | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-vision-camera) |

## 简介

react-native-vision-camera 用于打开摄像机并拍照/录视频等。

## 下载安装

进入到工程目录并输入以下命令：

**npm**

```bash
npm install @react-native-ohos/react-native-vision-camera
```

**yarn**

```bash
yarn add @react-native-ohos/react-native-vision-camera
```


## Link

|  版本                         | 是否支持autolink | RN框架版本 |
|--------------------------------------|-----------------|------------|
| ~ 4.6.1                              |  No              |  0.61     |

使用AutoLink的工程需要根据该文档配置，Autolink框架指导文档：https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

如您使用的版本支持 Autolink，并且工程已接入 Autolink，可跳过ManualLink配置。
<details>
  <summary>ManualLink: 此步骤为手动配置原生依赖项的指导</summary>

首先需要使用 DevEco Studio 打开项目里的 HarmonyOS 工程 `harmony`。

### 1. Overrides RN SDK

为了让工程依赖同一个版本的 RN SDK，需要在工程根目录的 `oh-package.json5` 添加 overrides 字段，指向工程需要使用的 RN SDK 版本。替换的版本既可以是一个具体的版本号，也可以是一个模糊版本，还可以是本地存在的 HAR 包或源码目录。

关于该字段的作用请阅读[官方说明](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides-V5/ide-oh-package-json5-V5#zh-cn_topic_0000001792256137_overrides)

```json
{
  "overrides": {
    "@rnoh/react-native-openharmony": "^0.77.64" // ohpm 在线版本
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony.har" // 指向本地 har 包的路径
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony" // 指向源码路径
  }
}
```

### 2. 引入原生端代码

目前有两种方法：

- 通过 har 包引入；
- 直接链接源码。

方法一：通过 har 包引入（推荐）

> [!TIP] har 包位于三方库安装路径的 `harmony` 文件夹下。

打开 `entry/oh-package.json5`，添加以下依赖

```json
"dependencies": {
    "@react-native-ohos/react-native-vision-camera": "file:../../node_modules/@react-native-ohos/react-native-vision-camera/harmony/vision_camera.har",
  }
```

点击右上角的 `sync` 按钮

或者在命令行终端执行：

```bash
cd entry
ohpm install
```

方法二：直接链接源码

> [!TIP] 如需使用直接链接源码，请参考[直接链接源码说明](https://gitcode.com/OpenHarmony-RN/usage-docs/blob/master/zh-cn/link-source-code.md)

### 3. 配置 CMakeLists 和引入 VisionCameraPackage

打开 `entry/src/main/cpp/CMakeLists.txt`，添加：

```diff
project(rnapp)
cmake_minimum_required(VERSION 3.4.1)
set(CMAKE_SKIP_BUILD_RPATH TRUE)
set(RNOH_APP_DIR "${CMAKE_CURRENT_SOURCE_DIR}")
set(NODE_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../../../node_modules")
+ set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")
set(RNOH_CPP_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../../../../../../react-native-harmony/harmony/cpp")
set(LOG_VERBOSITY_LEVEL 1)
set(CMAKE_ASM_FLAGS "-Wno-error=unused-command-line-argument -Qunused-arguments")
set(CMAKE_CXX_FLAGS "-fstack-protector-strong -Wl,-z,relro,-z,now,-z,noexecstack -s -fPIE -pie")
set(WITH_HITRACE_SYSTRACE 1) # for other CMakeLists.txt files to use
add_compile_definitions(WITH_HITRACE_SYSTRACE)

add_subdirectory("${RNOH_CPP_DIR}" ./rn)

# RNOH_BEGIN: manual_package_linking_1
add_subdirectory("../../../../sample_package/src/main/cpp" ./sample-package)
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-vision-camera/src/main/cpp" ./vision-camera)
# RNOH_END: manual_package_linking_1

file(GLOB GENERATED_CPP_FILES "./generated/*.cpp")

add_library(rnoh_app SHARED
    ${GENERATED_CPP_FILES}
    "./PackageProvider.cpp"
    "${RNOH_CPP_DIR}/RNOHAppNapiBridge.cpp"
)
target_link_libraries(rnoh_app PUBLIC rnoh)

# RNOH_BEGIN: manual_package_linking_2
target_link_libraries(rnoh_app PUBLIC rnoh_sample_package)
+ target_link_libraries(rnoh_app PUBLIC rnoh_vision_camera)
# RNOH_END: manual_package_linking_2
```

打开 `entry/src/main/cpp/PackageProvider.cpp`，添加：

```diff
#include "RNOH/PackageProvider.h"
#include "SamplePackage.h"
+ #include "VisionCameraPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
      std::make_shared<SamplePackage>(ctx),
+     std::make_shared<VisionCameraPackage>(ctx),
    };
}
```

### 4.在 ArkTs 侧引入 VisionCameraModulePackage

打开 `entry/src/main/ets/RNPackagesFactory.ts`，添加：

```diff
  ... 
+ import { VisionCameraModulePackage } from "@react-native-ohos/react-native-vision-camera/ts";

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
    new SamplePackage(ctx),
+   new VisionCameraModulePackage(ctx),
  ];
}
```

### 5. 在 ArkTs 侧引入 VisionCameraView

找到 `function buildCustomRNComponent()`，一般位于 `entry/src/main/ets/pages/index.ets` 或 `entry/src/main/ets/rn/LoadBundle.ets`，添加：

```diff
  ...
+ import { VisionCameraView } from "@react-native-ohos/react-native-vision-camera";

@Builder
export function buildCustomRNComponent(ctx: ComponentBuilderContext) {
  ...
+ if (ctx.componentName === VisionCameraView.NAME) {
+   VisionCameraView({
+     ctx: ctx.rnComponentContext,
+     tag: ctx.tag,
+   })
+ }
...
}
...
```

在`entry/src/main/ets/pages/index.ets`中，如果当前文件中存在`arkTsComponentNames`数组(后续版本新增内容)，则需要在其中追加：`VisionCameraView.NAME`;

```ts
  ...
 const arkTsComponentNames: Array<string> = [..., VisionCameraView.NAME]; 
  ...
```

</details>

### 运行

点击右上角的 `sync` 按钮

或者在命令行终端执行：

```bash
cd entry
ohpm install
```

然后编译、运行即可。

## 约束与限制

### 兼容性

本文档内容基于以下版本验证通过：

1. RNOH: 0.61; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

### 权限要求

以下权限中有`system_basic` 权限，而默认的应用权限是 `normal` ，只能使用 `normal` 等级的权限，所以可能会在安装hap包时报错**9568289**，请参考 [文档](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides-V5/bm-tool-V5#ZH-CN_TOPIC_0000001884757326__%E5%AE%89%E8%A3%85hap%E6%97%B6%E6%8F%90%E7%A4%BAcode9568289-error-install-failed-due-to-grant-request-permissions-failed) 修改应用等级为 `system_basic`

####  在 entry 目录下的module.json5中添加权限

打开 `entry/src/main/module.json5`，添加：

```diff
...
"requestPermissions": [
+  {
+    "name": "ohos.permission.CAMERA",
+    "reason": "$string:camera_reason",
+    "usedScene": {
+      "abilities": [
+        "EntryAbility"
+      ],
+      "when":"inuse"
+    }
+  },
+  {
+    "name": "ohos.permission.MICROPHONE",
+    "reason": "$string:microphone_reason",
+    "usedScene": {
+      "abilities": [
+        "EntryAbility"
+      ],
+      "when":"inuse"
+    }
+  },
+  {
+    "name": "ohos.permission.APPROXIMATELY_LOCATION",
+    "reason": "$string:location_reason",
+    "usedScene": {
+      "abilities": [
+        "EntryAbility"
+      ],
+      "when":"inuse"
+    }
+  },
+  {
+    "name" : "ohos.permission.ACCELEROMETER",
+  },
+  {
+    "name" : "ohos.permission.GYROSCOPE",
+    "reason": "$string:sensor_reason",
+    "usedScene": {
+       "abilities": [
+           "EntryAbility"
+        ],
+        "when":"inuse"
+    }
+ }
]
```

#### 在 entry 目录下添加申请以上权限的原因

打开 `entry/src/main/resources/base/element/string.json`，添加：

```diff
...
{
  "string": [
+    {
+      "name": "camera_reason",
+      "value": "使用相机"
+    },
+    {
+      "name": "location_reason",
+      "value": "获取当前位置"
+    },
+    {
+      "name": "microphone_reason",
+      "value": "使用麦克风"
+    },
+    {
+      "name": "sensor_reason",
+      "value": "使用传感器"
+    }
  ]
}
```

 ## 使用示例
下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名不变。

```javascript
import { Button, Text, View } from 'react-native';
import React, { useRef } from 'react';
import { Camera, useCameraDevice, useCameraFormat, useCameraPermission } from 'react-native-vision-camera';

export default function VisionCameraDemo() {
  const device = useCameraDevice('back');
  const format = useCameraFormat(device, [
    { videoResolution: { width: 3048, height: 2160 } },
    { fps: 60 },
  ]);
  const { hasPermission, requestPermission } = useCameraPermission();
  const camera = useRef<Camera>(null);

  if (!device) {
    return <Text>No Devices</Text>;
  }

  if (!hasPermission) {
    requestPermission();
  }

  const onTakePhoto = async () => {
    const photoFile = await camera.current?.takePhoto();
    console.log("takePhoto photoFile:" + photoFile);
  };

  return (
    <View style={{ flex: 1 }}>
      <Camera
        style={{ flex: 1 }}
        ref={camera}
        device={device}
        format={format}
        isActive={true}
        preview={true}
        photo={true}
      />
      <View style={{ width: '100%', position: 'absolute', bottom: 0, left: 0, zIndex: 999 }}>
        <Button title="拍照" onPress={onTakePhoto}></Button>
      </View>
    </View>
  );
}
```

## 使用说明
**打开摄像机，拍照**
```javascript
  <Camera
    style={{ flex: 1 }}
    ref={camera}
    device={device}
    format={format}
    isActive={true}
    preview={true}
    photo={true}
  />
```

## 接口说明

> [!TIP] "平台"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS平台支持"列为 yes 表示 HarmonyOS平台支持 该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

### 静态 API
| 名称     | 参数 | 返回值 | 必填 | 平台 | HarmonyOS平台支持 | 描述  |
|--------|-----|-------|-------|--------|-----|-----------------|
| takePhoto |viewRef,optionsJson| PhotoFile | no | All | yes | 拍摄一张照片并将其内容写入临时文件。 |
| focus |viewRef, pointJson| void | no | All | yes | 将相机聚焦到坐标系中的特定点。 |
| startRecording |viewRef,optionsJson| void | no | All | yes | 开始新的视频录制。 |
| stopRecording |viewRef| void | no | All | yes | 停止当前视频录制。 |
| pauseRecording |viewRef| void | no | All | yes | 暂停当前视频录制。 |
| resumeRecording |viewRef| void | no | All | yes | 恢复当前暂停的视频录制。 |
| getAvailableCameraDevices |viewRef| any | no | All | yes | 获取当前手机上所有可用摄像头设备的列表。 |
| getCameraPermissionStatus |viewRef| any | no | All | yes | 获取当前摄影机权限状态。 |
| requestCameraPermission |viewRef| any | no | All | yes | 向用户显示“请求权限”警报，并使用新的摄像机权限状态进行解决。 |
| getMicrophonePermissionStatus |viewRef| any | no | All | yes |获取当前的麦克风录制权限状态。 |
| requestMicrophonePermission |viewRef| any | no | All | yes | 向用户显示“请求权限”警报，并使用新的麦克风权限状态进行解决。 |
| getLocationPermissionStatus |viewRef| any | no | All | yes | 获取本机权限状态。 |
| requestLocationPermission |viewRef| any | no | All | yes | 向用户显示“请求权限”警报，并使用新的位置权限状态进行解决。 |
| takeSnapshot |viewRef| any | no | Android/iOS | no | 捕获“相机”视图的快照并将其内容写入临时文件。 |
| cancelRecording |viewRef| void | no | Android/iOS | no | 取消当前视频录制。临时视频文件将被删除 |
| addCameraDevicesChangedListener |viewRef| any | no | Android/iOS | no | 添加一个监听器，每次相机设备更改时都会调用该监听器 |

## API

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

| 名称     | 类型 | 必填 | 平台 | HarmonyOS平台支持 | 描述  |
| -------- | ---- | -------- | -------- | ---------- | ------------------- |
| useCameraDevice | hook | no | All | yes | 使用排序过滤器获取最能满足您要求的最佳匹配相机设备。 |
| useCameraDevices | hook | no | All | yes | 获取此手机的所有可用照相/摄像机设备。 |
| useCameraFormat | hook | no | All | yes | 使用排序过滤器获取满足您要求的给定设备的最佳匹配相机格式。默认情况下，格式按从高到低的分辨率排序。 |
| useCameraPermission | hook | no | All | yes | 返回用户是否已授予使用相机的权限。 |
| useMicrophonePermission | hook | no | All | yes | 返回用户是否已授予使用麦克风的权限。|
| useLocationPermission | hook | no | All | yes | 返回用户是否已授予使用位置的权限。 |
| useCodeScanner | hook | no | All | yes | 创建一个`CodeScanner`实例并将其传递给`<Camera>` |
| useFrameProcessor | hook | no | All | no | 返回保存的帧处理器函数，您可以将其传递给`<Camera>`。 |

## 属性

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

| 名称     | 类型 | 必填 | 平台 | HarmonyOS平台支持 | 描述  |
| --------------- | -------- | -------- | ----------- | ------- | ----------------------- |
| isActive | boolean | yes | All | 是 | 摄像头是否应主动流式传输视频帧 |
| device | object | yes | All | 是 | 要使用的摄像头设备 |
| preview | boolean | no | All | 是 | 启用**预览**流 |
| photo | boolean | no | All | 是 | 启用**拍照**功能（使用 `takePhoto` 方法） |
| video | boolean | no | All | 是 | 启用**视频录制**功能（使用 `startRecording` 方法） |
| audio | boolean | no | All | 是 | 为视频录制启用**音频采集** |
| enableLocation | boolean | no | All | 是 | 启用位置信息，为拍摄的照片和视频添加 GPS EXIF 标签 |
| torch | string | no | All | 是 | 设置当前闪光灯模式 |
| zoom | number | no | All | 是 | 指定当前摄像头的缩放因子（倍数/比例） |
| enableZoomGesture | boolean | no | All | 是 | 启用或禁用手势捏合缩放功能 |
| exposure | number | no | All | 是 | 指定当前摄像头的曝光补偿值。值越低图像越暗，值越高图像越亮 |
| format | object | no | All | 是 | 选择指定的格式。默认情况下会选择最佳匹配的格式 |
| resizeMode | string | no | All | 是 | 指定预览画面的缩放模式 |
| androidPreviewViewType | string | no | Android | 否 | 指定 Android 平台预览视图的实现模式 |
| fps | number | no | All | 是 | 指定摄像头每秒流式传输的帧数 |
| videoHdr | boolean | no | All | 是 | 通过 10 位宽色像素格式启用或禁用预览、视频和帧处理器的 HDR 视频流 |
| photoHdr | boolean | no | Android/iOS | 否 | 通过双重拍摄（结合低曝光和高曝光照片）启用或禁用 HDR 照片拍摄 |
| photoQualityBalance | string | no | All | 是 | 配置照片处理管道，以优先满足特定的画质平衡需求 |
| enableBufferCompression | boolean | no | Android/iOS | 否 | 启用或禁用视频流的有损缓冲区压缩 |
| lowLightBoost | boolean | no | Android/iOS | 否 | 在此摄像头设备上启用或禁用弱光增强功能 |
| videoStabilizationMode | string | no | All | 是 | 指定要使用的视频防抖模式 |
| enableDepthData | boolean | no | Android/iOS | 否 | 启用或禁用拍照时的深度数据传递 |
| enablePortraitEffectsMatteDelivery | boolean | no | Android/iOS | 否 | 指定照片渲染管道是否为人像效果蒙版传递做好准备 |
| enableFpsGraph | boolean | no | Android/iOS | 否 | 如果为 `true`，显示调试视图以展示视频管道的 FPS |
| onError | function | no | All | 是 | 发生任何运行时错误时调用 |
| onInitialized | function | no | All | 是 | 摄像头会话成功初始化时调用。每次设置新设备时都会调用此方法 |
| onStarted | function | no | All | 是 | 摄像头启动会话时调用（`isActive={true}`） |
| onStopped | function | no | All | 是 | 摄像头停止会话时调用（`isActive={false}`） |
| onShutter | function | no | All | 是 | 即将拍摄照片或快照时调用 |
| codeScanner | object | no | All | 是 | 使用平台原生 API 检测二维码或条形码的代码扫描器 |
| videoAspectRatio | number | no | no | 是 | 设置录制视频的宽高比，以适应各种设备场景（16:9、1:1） |
| photoAspectRatio | number | no | no | 是 | 设置拍摄照片的宽高比，以适应各种设备场景（4:3、1:1） |
| isMirrored | boolean | no | Android/iOS | 是 | 设置摄像头镜像 |

## 遗留问题

- [ ] 不支持拍照HDR [issue#1](https://github.com/react-native-oh-library/react-native-vision-camera/issues/1) 
- [ ] 不支持有损缓冲压缩 [issue#2](https://github.com/react-native-oh-library/react-native-vision-camera/issues/2) 
- [ ] 没有夜景模式 [issue#3](https://github.com/react-native-oh-library/react-native-vision-camera/issues/3) 
- [ ] 没有实现深度数据能力 [issue#4](https://github.com/react-native-oh-library/react-native-vision-camera/issues/4) 
- [ ] 依赖三方库skia未 HarmonyOS 化 [issue#5](https://github.com/react-native-oh-library/react-native-vision-camera/issues/5) 
- [ ] 不支持内容失真校正 [issue#6](https://github.com/react-native-oh-library/react-native-vision-camera/issues/6) 
- [ ] 不支持消除红眼 [issue#7](https://github.com/react-native-oh-library/react-native-vision-camera/issues/7) 
- [ ] 快门声音无法独立控制 [issue#8](https://github.com/react-native-oh-library/react-native-vision-camera/issues/8) 
- [ ] 不支持查询传感器旋转角度 [issue#9](https://github.com/react-native-oh-library/react-native-vision-camera/issues/9) 
- [ ] 不支持查询硬件级别 [issue#10](https://github.com/react-native-oh-library/react-native-vision-camera/issues/10) 
- [ ] 不支持查询设备正确对焦的最小距离 [issue#11](https://github.com/react-native-oh-library/react-native-vision-camera/issues/11) 
- [ ] 不支持查询设备名称 [issue#12](https://github.com/react-native-oh-library/react-native-vision-camera/issues/12) 
- [ ] 查询的CameraType一直是相机类型未指定 [issue#13](https://github.com/react-native-oh-library/react-native-vision-camera/issues/13) 
- [ ] 不支持查询传感器旋转角度 [issue#14](https://github.com/react-native-oh-library/react-native-vision-camera/issues/14) 
- [ ] 不支持查询是否支持弱光增强 [issue#15](https://github.com/react-native-oh-library/react-native-vision-camera/issues/15) 
- [ ]  HarmonyOS 侧相机无法获取视频视野 [issue#16](https://github.com/react-native-oh-library/react-native-vision-camera/issues/16) 
- [ ] 不支持查询maxISO和minISO [issue#17](https://github.com/react-native-oh-library/react-native-vision-camera/issues/17) 
- [ ] 不支持保存快照 [issue#18](https://github.com/react-native-oh-library/react-native-vision-camera/issues/18) 
- [ ] 视频录制取消时无法删除临时文件 [issue#19](https://github.com/react-native-oh-library/react-native-vision-camera/issues/19) 
- [ ] 无法监听相机设备变更 [issue#20](https://github.com/react-native-oh-library/react-native-vision-camera/issues/20) 

## 其他
  
## 目录结构
````
/rntpc_react-native-vision-camera  # 项目根目录
├── harmony              # 鸿蒙适配代码
│    └─ vision_camera.har          # har包
│    └─ vision_camera              # 鸿蒙适配核心代码
│          └─ index.ets            # 鸿蒙适配代码入口    
│          └─ src/main/ets/turbomodule  
│              └─ VisionCameraModule.ts  # 主要功能实现   
├── src
│    └─ NativeVisionCameraModule.ts  # 入口文件
│    └─ NativeVisionCameraView.ts    # 入口文件       
├── README.md      # 中文安装使用方法
├── README_en.md   # 英文安装使用方法                     
````
  
## 贡献代码

使用过程中发现任何问题都可以提交 [Issue](https://gitcode.com/openharmony-sig/rntpc_react-native-vision-camera/issues)，当然，也非常欢迎提交 [PR](https://gitcode.com/openharmony-sig/rntpc_react-native-vision-camera/pulls) 。
  
## 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/mrousavy/react-native-vision-camera/blob/main/LICENSE) ，请自由地享受和参与开源。
