# <center>react-native-webrtc</center>

本项目基于 [react-native-webrtc](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-webrtc) 开发。

该第三方库的仓库已迁移至 Gitcode，且支持直接从 npm 下载，新的包名为：`@react-native-ohos/react-native-webrtc` 版本所属关系如下：
| 三方库名称    | 三方库版本    | 发布信息     | 支持RN版本    | Autolink     | 编译API版本     | 社区基线版本    | npm地址                |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-webrtc |  ~ 124.0.8    | [Gitcode Releases](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-webrtc/releases) | 0.72，0.77 | 否 | API12+ | 124.0.7 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-webrtc) |

## 简介

react-native-webrtc 是 React Native 生态中最主流的 WebRTC 原生封装库，用于实现：<br/>
一对一 / 群组实时音视频通话<br/>
P2P 数据通道（DataChannel）<br/>
摄像头、麦克风、屏幕共享采集<br/>
STUN/TURN 穿透、SDP 协商、ICE 候选管理<br/>
低延迟、跨设备、跨网络实时通信<br/>

## 下载安装

进入到工程目录并输入以下命令：

**npm**

```bash
npm install @react-native-ohos/react-native-webrtc
```

**yarn**

```bash
yarn add @react-native-ohos/react-native-webrtc
```


## Link

|                                      | 是否支持autolink | RN框架版本 |
|--------------------------------------|-----------------|------------|
| ~ 124.0.8                             | No           |  0.72/0.77     |

使用AutoLink的工程需要根据该文档配置，Autolink框架指导文档：https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

如您使用的版本支持 Autolink，并且工程已接入 Autolink，可跳过ManualLink配置。
<details>
  <summary>ManualLink: 此步骤为手动配置原生依赖项的指导</summary>

首先需要使用 DevEco Studio 打开项目里的 HarmonyOS 工程 `harmony`。

### 2.1. Overrides RN SDK

为了让工程依赖同一个版本的 RN SDK，需要在工程根目录的 `oh-package.json5` 添加 overrides 字段，指向工程需要使用的 RN SDK 版本。替换的版本既可以是一个具体的版本号，也可以是一个模糊版本，还可以是本地存在的 HAR 包或源码目录。

关于该字段的作用请阅读[官方说明](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides-V5/ide-oh-package-json5-V5#zh-cn_topic_0000001792256137_overrides)

```json
{
  "overrides": {
    "@rnoh/react-native-openharmony": "^0.72.38" // ohpm 在线版本
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony.har" // 指向本地 har 包的路径
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony" // 指向源码路径
  }
}
```

### 2.2. 引入原生端代码

目前有两种方法：

- 通过 har 包引入；
- 直接链接源码。

方法一：通过 har 包引入（推荐）

> [!TIP] har 包位于三方库安装路径的 `harmony` 文件夹下。

打开 `entry/oh-package.json5`，添加以下依赖

```json
"dependencies": {
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony",
    "@react-native-ohos/react-native-webrtc": "file:../../node_modules/@react-native-ohos/react-native-webrtc/harmony/webrtc.har"
  }
```

点击右上角的 `sync` 按钮

或者在命令行终端执行：

```bash
cd entry
ohpm install
```

方法二：直接链接源码

> [!TIP] 如需使用直接链接源码，请参考[直接链接源码说明](/zh-cn/link-source-code.md)

### 2.3. 配置 CMakeLists 和引入 WebRTCPackage

打开 `entry/src/main/cpp/CMakeLists.txt`，添加：

```diff
project(rnapp)
cmake_minimum_required(VERSION 3.4.1)
set(CMAKE_SKIP_BUILD_RPATH TRUE)
set(RNOH_APP_DIR "${CMAKE_CURRENT_SOURCE_DIR}")
set(NODE_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../../../node_modules")
+ set(OH_MODULES_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")
set(RNOH_CPP_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../../../../../../react-native-harmony/harmony/cpp")
set(LOG_VERBOSITY_LEVEL 1)
set(CMAKE_ASM_FLAGS "-Wno-error=unused-command-line-argument -Qunused-arguments")
set(CMAKE_CXX_FLAGS "-fstack-protector-strong -Wl,-z,relro,-z,now,-z,noexecstack -s -fPIE -pie")
set(WITH_HITRACE_SYSTRACE 1) # for other CMakeLists.txt files to use
add_compile_definitions(WITH_HITRACE_SYSTRACE)

add_subdirectory("${RNOH_CPP_DIR}" ./rn)

# RNOH_BEGIN: manual_package_linking_1
add_subdirectory("../../../../sample_package/src/main/cpp" ./sample-package)
+ add_subdirectory("${OH_MODULES_DIR}/@react-native-ohos/react-native-webrtc/src/main/cpp" ./webrtc)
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
+ target_link_libraries(rnoh_app PUBLIC rnoh_webrtc)
# RNOH_END: manual_package_linking_2
```

打开 `entry/src/main/cpp/PackageProvider.cpp`，添加：

```diff
#include "RNOH/PackageProvider.h"
#include "SamplePackage.h"
+ #include "WebRTCPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
      std::make_shared<SamplePackage>(ctx),
+     std::make_shared<WebRTCPackage>(ctx)
    };
}
```

打开 `entry/src/main/ets/RNPackagesFactory.ts`，添加：

```diff
  ...
+ import { WebRTCPackage } from '@react-native-ohos/react-native-webrtc/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
+    new WebRTCPackage(ctx)
  ];
}
```

### 2.4. 在 ArkTs 侧引入 RTCVideoView 组件

找到 **function buildCustomComponent()**，一般位于 `entry/src/main/ets/pages/index.ets` 或 `entry/src/main/ets/rn/LoadBundle.ets`，添加：

```diff
  ...
+ import { RTCVideoView } from '@react-native-ohos/react-native-webrtc';

@Builder
export function buildCustomRNComponent(ctx: ComponentBuilderContext) {
  ...
+  if (ctx.componentName === RTCVideoView.NAME) {
+    RTCVideoView({
+      ctx: ctx.rnComponentContext,
+      tag: ctx.tag
+    })
+  }
 ...
}
```

> [!TIP] 本库使用了混合方案，需要添加组件名。

在`entry/src/main/ets/pages/index.ets` 或 `entry/src/main/ets/rn/LoadBundle.ets` 找到常量 `arkTsComponentNames` 在其数组里添加组件名

```diff
const arkTsComponentNames: Array<string> = [
  SampleView.NAME,
  GeneratedSampleView.NAME,
  PropsDisplayer.NAME,
+ RTCVideoView.NAME
  ];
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

1. RNOH：0.72.101; SDK：HarmonyOS 6.0.2.57 (API Version 22); IDE：DevEco Studio 6.0.1.112; ROM：5.1.1.45;
2. RNOH：0.72.101; SDK：HarmonyOS 6.0.2.57 (API Version 22); IDE：DevEco Studio 6.0.1.112; ROM：5.0.0.102;
3. RNOH：0.77.18; SDK：HarmonyOS 6.0.2.57 (API Version 22); IDE：DevEco Studio 6.0.1.112; ROM：5.1.1.45;
4. RNOH：0.77.18; SDK：HarmonyOS 6.0.2.57 (API Version 22); IDE：DevEco Studio 6.0.1.112; ROM：5.0.0.102;

### 权限要求

- 该库大部分功能需要申请网络权限、麦克风权限、相机权限

  在`entry/src/main/module.json5`中添加

```json
    "requestPermissions": [
      {
        "name":  "ohos.permission.INTERNET"
      },
      {
        "name" : "ohos.permission.CAMERA",
        "reason": "$string:camera",
        "usedScene": {
          "abilities": [
            "EntryAbility"
          ],
          "when": "inuse"
        }
      },
      {
        "name": "ohos.permission.MICROPHONE",
        "reason": "$string:microphone",
        "usedScene": {
          "abilities": [
            "EntryAbility"
          ],
          "when": "inuse"
        }
      }
    ],
```
  
## 使用示例

下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名不变。

```javascript
import { permissions } from '@react-native-ohos/react-native-webrtc';
import React, { useState } from 'react';
import { ScrollView, StyleSheet, Text, View, Button, Linking } from 'react-native';

const TestCase = ({ title, children }: { title: string; children: any }) => (
    <View style={styles.testCase}>
        <Text style={styles.testCaseTitle}>{title}</Text>
        <View style={styles.testCaseContent}>{children}</View>
    </View>
);

const PermissionsExample = () => {
    const [requestResult, setRequestResult] = useState<string>('');
    const [queryResult, setQueryResult] = useState<string>('');

    const requestWithRecovery = async (name: 'camera' | 'microphone') => {
        try {
            const granted = await permissions.request({ name });

            if (granted) {
                setRequestResult(`${name}: true`);
                return;
            }

            const status = await permissions.query({ name });
            if (status === 'denied') {
                setRequestResult(`${name}: denied，已跳转系统设置，请打开权限后返回重试`);
                await Linking.openSettings();
                return;
            }

            setRequestResult(`${name}: false (status=${status})`);
        } catch (error: any) {
            setRequestResult(`${name}: request failed (${error?.message || 'unknown error'})`);
        }
    };

    const handleRequestCamera = async () => {
        await requestWithRecovery('camera');
    };

    const handleRequestMic = async () => {
        await requestWithRecovery('microphone');
    };

    const handleQueryCamera = async () => {
        const result = await permissions.query({ name: 'camera' });
        setQueryResult(`camera: ${result}`);
    };

    const handleQueryMic = async () => {
        const result = await permissions.query({ name: 'microphone' });
        setQueryResult(`microphone: ${result}`);
    };

    return (
        <ScrollView style={styles.container}>
            <View>

                <TestCase title="request">
                    <View style={{ flexDirection: 'row', gap: 8 }}>
                        <Button title="请求摄像头" onPress={handleRequestCamera} />
                        <Button title="请求麦克风" onPress={handleRequestMic} />
                    </View>
                    <Text style={styles.resultText}>{requestResult || 'true=已授权, false=被拒绝'}</Text>
                </TestCase>

                <TestCase title="query">
                    <View style={{ flexDirection: 'row', gap: 8 }}>
                        <Button title="查询摄像头" onPress={handleQueryCamera} />
                        <Button title="查询麦克风" onPress={handleQueryMic} />
                    </View>
                    <Text style={styles.resultText}>{queryResult || 'granted=已授权 | prompt=未请求 | denied=已拒绝'}</Text>
                </TestCase>

            </View>
        </ScrollView>
    );
}

const styles = StyleSheet.create({
    container: { flex: 1, padding: 10, backgroundColor: '#fff' },
    testCase: {
        borderWidth: 1,
        borderColor: '#ddd',
        marginBottom: 15,
        borderRadius: 5,
    },
    testCaseTitle: {
        backgroundColor: '#f5f5f5',
        padding: 8,
        fontWeight: 'bold',
        borderBottomWidth: 1,
        borderBottomColor: '#ddd',
    },
    testCaseContent: { padding: 10 },
    resultText: { fontSize: 12, marginTop: 5, color: '#333' },
});

export default PermissionsExample;
```

## 接口说明

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "OpenHarmony Support"列为 yes 表示 OpenHarmony平台支持 该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

## UI组件

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

### RTCView组件

| 名称       | 参数类型     | 必填  | 平台  | OpenHarmony平台支持| 描述 |
|------------|------------|----------------------|------|-----|----------------|
| streamURL | `string` | no  | all | yes | 要显示的媒体流URL |
| mirror | `boolean` | no  | all | yes | 是否镜像显示 |
| objectFit | `'contain' \| 'cover'` | no  | all | yes | 视频填充模式 |
| zOrder | `number` | no  | all | yes | 视频层级顺序 |
| iosPIP | `RTCIOSPIPOptions` | no  | all | yes | 画中画配置选项 |
| onDimensionsChange | `(event: DimensionsChangeEvent) => void` | no  | all | yes | 视频尺寸变化时触发的回调 |

### RTCPIPView组件

基于 RTCView 的画中画封装组件，支持设置画中画开启后原位置的占位视图。

| iosPIP.fallbackView | `Component` | no  | all | yes | 画中画开启后原位置的占位视图 |

### 属性

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

### PeerConnection 连接管理

| 名称               |              参数类型            |   默认值  | 必填 |     平台     | OpenHarmony平台支持 |     描述    |
|--------------------|---------------------------------|----------|------|--------------|--------------------|------------|
|   signalingState   |      `RTCSignalingState`        | 'stable' |  No  | iOS，Android |         Yes        |  信令状态   |
| iceGatheringState  |     `RTCIceGatheringState`      | 'stable' |  No  | iOS, Android |         Yes        | ICE收集状态 |
|  connectionState   |    `RTCPeerConnectionState`     |  'new'   |  No  | iOS, Android |         Yes        | 连接状态    |
| iceConnectionState |    `RTCIceConnectionState`      |  'new'   |  No  | iOS, Android |         Yes        | ICE连接状态 |
|  localDescription  | `RTCSessionDescription \| null` |   null   |  No  | iOS, Android |         Yes        | 本地 SDP    |
|  remoteDescription | `RTCSessionDescription \| null` |   null   |  No  | iOS, Android |         Yes        | 远端 SDP    |

### Receiver 接收器

| 名称 |           参数类型           |   默认值   | 必填 |     平台    | OpenHarmony平台支持    |          描述          |
|------|-----------------------------|-----------|------|-------------|-----------------------|------------------------|
|  id   |           `string`         | undefined | Yes | iOS, Android |          Yes          |    接收器的唯一标识符   |
| track | `MediaStreamTrack \| null` |    null   | No  | iOS, Android |          Yes          | 接收器关联的远端媒体轨道 |


### Sender 发送器

| 名称                           | 参数类型          | 默认值       | 必填            | 平台   | OpenHarmony平台支持    | 描述 |
|------------------------------|--------------------|------------|---------------|------|------------------|---------------|
| 名称 |           参数类型           |   默认值   | 必填 |     平台    | OpenHarmony平台支持    |          描述          |
|------|-----------------------------|-----------|------|-------------|-----------------------|------------------------|
|  id   |           `string`         | undefined | Yes | iOS, Android |          Yes          |    发送器唯一标识符     |
| track | `MediaStreamTrack \| null` |    null   | No  | iOS, Android |          Yes          | 发送器关联的本地媒体轨道 |

### API

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

### MediaDevices 媒体设备

|      名称        |  类型     | 参数类型 |            返回值            | 必填 |    平台      | OpenHarmony平台支持 |      描述         |
|------------------|----------|---------|------------------------------|------|-------------|--------------------|-------------------|
| enumerateDevices | function |    /    | `Promise<MediaDeviceInfo[]>` |  no  | iOS/Android |         yes        |    枚举媒体设备    |
| getDisplayMedia  | function |    /    |   `Promise<MediaStream>`     |  no  | iOS/Android |         yes        |    获取屏幕分享流  |
|   getUserMedia   | function |    /    |   `Promise<MediaStream>`     |  no  | iOS/Android |         yes        |   获取音视频采集流 |

### PeerConnection 连接管理

|         名称         |  类型     | 参数类型 |               返回值                 | 必填 |    平台      | OpenHarmony平台支持 |      描述         |
|----------------------|----------|---------|--------------------------------------|------|-------------|--------------------|-------------------|
|     createOffer      | function |    /    | `Promise<RTCSessionDescriptionInit>` |  no  | iOS/Android |         yes        |   创建提议 (SDP)   |
|    createAnswer      | function |    /    | `Promise<RTCSessionDescriptionInit>` |  no  | iOS/Android |         yes        |   创建应答 (SDP)   |
| setLocalDescription  | function |    /    |            `Promise<void>`           |  no  | iOS/Android |         yes        |   设置本地描述     |
| setRemoteDescription | function |    /    |            `Promise<void>`           |  no  | iOS/Android |         yes        |   设置远程描述     |
|   addIceCandidate    | function |    /    |            `Promise<void>`           |  no  | iOS/Android |         yes        |   添加ICE候选地址   |
|      restartIce      | function |    /    |               `void`                 |  no  | iOS/Android |         yes        |   重启ICE流程      |
|      addTrack        | function |    /    |           `RTCRtpSender`             |  no  | iOS/Android |         yes        |   添加轨道         |
|     removeTrack      | function |    /    |               `void`                 |  no  | iOS/Android |         yes        |   移除轨道         |
|   addTransceiver     | function |    /    |          `RTCRtpTransceiver`         |  no  | iOS/Android |         yes        |   添加收发器       |
|  createDataChannel   | function |    /    |           `RTCDataChannel`           |  no  | iOS/Android |         yes        |   创建数据通道     | 
|       getStats       | function |    /    |       `Promise<RTCStatsReport>`      |  no  | iOS/Android |         yes        |   获取统计信息     |
|   setConfiguration   | function |    /    |               `void`                 |  no  | iOS/Android |         yes        |   更改连接配置     |
|        close         | function |    /    |               `void`                 |  no  | iOS/Android |         yes        |   关闭连接         |
|   getTransceivers    | function |    /    |          `RTCRtpTransceiver[]`       |  no  | iOS/Android |         yes        |   获取收发器列表   |
|      getSenders      | function |    /    |           `RTCRtpSender[]`           |  no  | iOS/Android |         yes        |   获取发送器列表   |
|     getReceivers     | function |    /    |          `RTCRtpReceiver[]`          |  no  | iOS/Android |         yes        |   获取接收器列表   |

### Transceiver 收发器

|        名称         |   类型    | 参数类型 |           返回值             | 必填 |    平台      | OpenHarmony平台支持 |     描述       |
|---------------------|----------|---------|------------------------------|------|-------------|--------------------|-----------------|
|         stop        | function |    /    |          `void`              |  no  | iOS/Android |         yes        |    停止收发器    |
| setCodecPreferences | function |    /    |          `void`              |  no  | iOS/Android |         yes        |  设置编解码偏好  |
|      direction      | function |    /    | `RTCRtpTransceiverDirection` |  no  | iOS/Android |         yes        |    设置收发方向  |

### Receiver 接收器

|      名称       |  类型     | 参数类型 |            返回值            | 必填 |    平台      | OpenHarmony平台支持 |      描述       |
|-----------------|----------|----------|-----------------------------|------|-------------|---------------------|-----------------|
|  replaceTrack   | function |    /     |    `RTCRtpCapabilities`     |  no  | iOS/Android |         yes         |  获取接收端能力  |
| getCapabilities | function |    /     |  `Promise<RTCStatsReport>`  |  no  | iOS/Android |         yes         | 获取接收统计信息 |
|  setParameters  | function |    /     |  `RTCRtpReceiveParameters`  |  no  | iOS/Android |         yes         |   获取接收参数   |

### Sender 发送器

|     名称      |  类型     | 参数类型 |          返回值            | 必填 |    平台      | OpenHarmony平台支持 |      描述      |
|---------------|----------|----------|---------------------------|------|-------------|--------------------|----------------=|
|  replaceTrack | function |    /     |      `Promise<void>`      |  no  | iOS/Android |         yes        |  替换发送轨道    |
|    getStats   | function |    /     |   `RTCRtpCapabilities`    |  no  | iOS/Android |         yes        |  获取发送端能力  |
| setParameters | function |    /     |     `Promise<void>`       |  no  | iOS/Android |         yes        |   设置发送参数   |
|    getStats   | function |    /     | `Promise<RTCStatsReport>` |  no  | iOS/Android |         yes        | 获取发送统计信息 |
| getParameters | function |    /     |  `RTCRtpSendParameters`   |  no  | iOS/Android |         yes        |   获取发送参数   |

### AudioSession 音频会话

|         名称              |  类型     | 参数类型 |  返回值 | 必填 |    平台      | OpenHarmony平台支持 |      描述         |
|---------------------------|-----------|---------|-------|------|-------------|--------------------|-------------------|
|  audioSessionDidActivate  |  function |    /    |   `void`    |  no  | iOS/Android |         yes        |    音频会话已激活    |
| audioSessionDidDeactivate |  function |    /    |   `void`    |  no  | iOS/Android |         yes        |    音频会话已停用  |

### MediaStream 媒体流

|     名称    |  类型     | 参数类型 | 返回值  | 必填 |    平台      | OpenHarmony平台支持 |  描述     |
|-------------|----------|----------|--------|------|-------------|--------------------|-----------|
|  addTrack   | function |     /    | `void` |  no  | iOS/Android |         yes        | 添加流轨道 |
| removeTrack | function |     /    | `void` |  no  | iOS/Android |         yes        | 移除流轨道 |
|   release   | function |     /    | `void` |  no  | iOS/Android |         yes        | 释放媒体流 |

### MediaStreamTrack 轨道

|      名称        |  类型     | 参数类型 |    返回值        | 必填 |    平台      | OpenHarmony平台支持 |      描述         |
|------------------|----------|----------|-----------------|------|-------------|--------------------|-------------------|
|     enabled      | function |    /     |    `boolean`    |  no  | iOS/Android |         yes        | 设置轨道启用状态 |
| applyConstraints | function |    /     | `Promise<void>` |  no  | iOS/Android |         yes        |   应用轨道约束   |
|     release      | function |    /     |      `void`     |  no  | iOS/Android |         yes        |   释放轨道实例   |
|    setVolume     | function |    /     |      `void`     |  no  | iOS/Android |         yes        |   设置轨道音量   |
| setVideoEffects  | function |    /     |      `void`     |  no  | iOS/Android |         yes        |   设置视频特效   |
|   switchCamera   | function |    /     |      `void`     |  no  | iOS/Android |         yes        |    切换摄像头    |


### DataChannel 数据通道
| 名称  |   类型   | 参数类型 | 返回值 | 必填 |    平台      | OpenHarmony平台支持 |      描述         |
|-------|----------|--------|--------|------|-------------|--------------------|-------------------|
|  send | function |   /    | `void` |  no  | iOS/Android |         yes        |    发送数据消息    |
| close | function |   /    | `void` |  no  | iOS/Android |         yes        |    关闭数据通道    |

### 权限管理

|  名称   |   类型   | 参数类型 | 返回值 | 必填 |    平台      | OpenHarmony平台支持 |       描述        |
|---------|----------|---------|--------|------|-------------|--------------------|-------------------|
|  query  | function |    /    | `void` |  no  | iOS/Android |         yes        |    查询权限状态    |
| request | function |    /    | `void` |  no  | iOS/Android |         yes        |      请求权限      |

### 画中画

|     名称     |   类型   | 参数类型 | 返回值  | 必填 |    平台      | OpenHarmony平台支持 |      描述         |
|--------------|----------|---------|--------|------|-------------|---------------------|-------------------|
| startIOSPIP  | function |    /    | `void` |  no  | iOS/Android |         yes         |    启动画中画      |
|  stopIOSPIP  | function |    /    | `void` |  no  | iOS/Android |         yes         |    停止画中画      |

## 遗留问题

无

## 其他
无
  
## 目录结构
````
/rntpc_react-native-webrtc
├── harmony             # 鸿蒙适配代码
│    ├── webrtc.har     # har包
│    └── src/main/ets   # 组件实现
├── src                 # RN 桥代码
├── README.md           # 英文安装使用方法  
└── README_zh.md        # 中文安装使用方法  
````
  
## 贡献代码

使用过程中发现任何问题都可以提交 [Issue](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-webrtc/issues)，当然，也非常欢迎提交 [PR](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-webrtc/pulls) 。
  
## 开源协议

本项目基于 [MIT License](https://github.com/react-native-webrtc/react-native-webrtc/blob/master/LICENSE) ，请自由地享受和参与开源。
