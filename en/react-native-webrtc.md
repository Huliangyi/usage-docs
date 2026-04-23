# <center>react-native-webrtc</center>

This project is based on [react-native-webrtc](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-webrtc).

This third-party library has been migrated to Gitcode and is now available for direct download from npm, the new package name is: `@react-native-ohos/react-native-webrtc`, The version correspondence details are as follows:

| Name | Version | Release Information | Supported RN Version | Supported Autolink | Compile API Version | Community Baseline Version | npm Address     |
| --------------| -------------- | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-webrtc |  ~ 124.0.8    | [Gitcode Releases](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-webrtc/releases) | 0.72，0.77 | 否 | API12+ | 124.0.7 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-webrtc) |

## Introduction

react-native-webrtc is the most popular WebRTC native wrapper library in the React Native ecosystem, used to implement:<br/>
One-on-one / group real-time audio and video calls<br/>
P2P data channels<br/>
Camera, microphone, and screen sharing capture<br/>
STUN/TURN traversal, SDP negotiation, and ICE candidate management<br/>
Low-latency, cross-device, cross-network real-time communication<br/>

## Installation

Go to the project directory and execute the following instruction:

**npm**

```bash
npm install @react-native-ohos/react-native-webrtc
```

**yarn**

```bash
yarn add @react-native-ohos/react-native-webrtc
```

## Link

|         Repository Version         | Supported Autolink  | Supported RN Version |
|------------|------------------|-----------|
| ~ 124.0.8  |       No         | 0.72/0.77 |

Projects using AutoLink need to be configured according to this document, AutoLink framework guide: https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

If the version you are using supports Autolink and the project has integrated Autolink, you can skip the ManualLink configuration.

<details>
  <summary>ManualLink: This step provides guidance for manually configuring native dependencies.</summary>

Open the `harmony` directory of the OpenHarmony project in DevEco Studio.

### 2.1. Overrides RN SDK

To ensure the project relies on the same version of the RN SDK, you need to add an `overrides` field in the project's root `oh-package.json5` file, specifying the RN SDK version to be used. The replacement version can be a specific version number, a semver range, or a locally available HAR package or source directory.

For more information about the purpose of this field, please refer to the [official documentation](https://developer.huawei.com/consumer/en/doc/harmonyos-guides-V5/ide-oh-package-json5-V5#en-us_topic_0000001792256137_overrides).

```json
{
  "overrides": {
    "@rnoh/react-native-openharmony": "^0.72.38" // ohpm version
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony.har" // a locally available HAR package
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony" // source code directory
  }
}
```

### 2.2. Introducing Native Code

Currently, two methods are available:

- Use the HAR file.
- Directly link to the source code.

Method 1 (recommended): Use the HAR file.

> [!TIP] The HAR file is stored in the `harmony` directory in the installation path of the third-party library.

Open `entry/oh-package.json5` file and add the following dependencies:

```json
"dependencies": {
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony",
    "@react-native-ohos/react-native-webrtc": "file:../../node_modules/@react-native-ohos/react-native-webrtc/harmony/webrtc.har"
  }
```

Click the `sync` button in the upper right corner.

Alternatively, run the following instruction on the terminal:

```bash
cd entry
ohpm install
```

Method 2: Directly link to the source code.

> [!TIP] For details, see [Directly Linking Source Code](/en/link-source-code.md).

### 2.3. Configuring CMakeLists and Introducing WebRTCPackage

Open `entry/src/main/cpp/CMakeLists.txt` and add the following code:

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

Open `entry/src/main/cpp/PackageProvider.cpp` and add the following code:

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

### 2.4. Introducing RTCVideoView Component to ArkTS

Find **function buildCustomComponent()**, which is usually located in `entry/src/main/ets/pages/index.ets` or `entry/src/main/ets/rn/LoadBundle.ets`, and add the following code:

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

> [!TIP] This library uses a mixed solution, the component name needs to be added.

Find the constant `arkTsComponentNames` in `entry/src/main/ets/pages/index.ets` or `entry/src/main/ets/rn/LoadBundle.ets` and add the component name to the array.

```diff
const arkTsComponentNames: Array<string> = [
  SampleView.NAME,
  GeneratedSampleView.NAME,
  PropsDisplayer.NAME,
+ RTCVideoView.NAME
  ];
```

</details>

## Running

Click the `sync` button in the upper right corner.

Alternatively, run the following instruction on the terminal:

```bash
cd entry
ohpm install
```

Then build and run the code.


## Constraints

### Compatibility

This document is verified based on the following versions:

1. RNOH：0.72.133-1; SDK：HarmonyOS 6.0.2.57 (API Version 22); IDE：DevEco Studio 6.0.1.112; ROM：5.1.1.45;
2. RNOH：0.72.133-1; SDK：HarmonyOS 6.0.2.57 (API Version 22); IDE：DevEco Studio 6.0.1.112; ROM：5.0.0.102;
3. RNOH：0.77.18-1; SDK：HarmonyOS 6.0.2.57 (API Version 22); IDE：DevEco Studio 6.0.1.112; ROM：5.1.1.45;
4. RNOH：0.77.18-1; SDK：HarmonyOS 6.0.2.57 (API Version 22); IDE：DevEco Studio 6.0.1.112; ROM：5.0.0.102;

### Permission Requirements

- Most features of this repository require network, microphone, and camera permissions.

  Include applicable permissions in the `entry/src/main/module.json5` file within the entry directory.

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

- If the JSON file used has dependent image resources or uses the imageAssetsFolder property, the resource files need to be placed in the corresponding path under the OpenHarmony project rawfile directory.

rawfile path: `entry/src/main/resources/rawfile`
  

## Example

The following code shows the basic use scenario of the repository:

> [!WARNING] The name of the imported repository remains unchanged.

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

### Components

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the OpenHarmony platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

### RTCView
| Name         | Parameter Type                 | Required  | Platform  | OpenHarmony Platform Support |
|------------|------------|----------------------|------|-----|----------------|
| streamURL | `string` | No  | all | Yes | 
| mirror | `boolean` | No  | all | Yes |
| objectFit | `contain` \| `cover` | No  | all | Yes |
| zOrder | `number` | No  | all | Yes |
| iosPIP | `RTCIOSPIPOptions` | No  | all | Yes |
| onDimensionsChange | `(event: DimensionsChangeEvent) => void` | No  | all | Yes |

### RTCPIPView
Encapsulated Picture-in-Picture Component Based on RTCView, Supporting Custom Placeholder Views for the Original Position After Picture-in-Picture Is Enabled

| Name         | Parameter Type                 | Required  | Platform  | OpenHarmony Platform Support |
|------------|------------|----------------------|------|-----|
| / | / |  No  | all | No |


## Properties

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the OpenHarmony platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

### PeerConnection Connection Management

### MediaDevices

| Name         | Parameter Type                 | Required  | Platform  | OpenHarmony Platform Support |
|--------------------|---------------------------------|----------|------|--------------|--------------------|
|  ondevicechange   |   `(event: Event) => void`     | `null` | Yes | iOS, Android |          Yes          |

### MediaStream

| Name         | Parameter Type                 | Required  | Platform  | OpenHarmony Platform Support |
|--------------------|---------------------------------|----------|------|--------------|--------------------|
|  id   |   `string`     | / | Yes | iOS, Android |          Yes          |
|  active   |   `boolean`    | `false` | Yes | iOS, Android |          Yes          |
|  onaddtrack   |   `(event: MediaStreamTrackEvent) => void`     | `undefine` | Yes | iOS, Android |          Yes          |
|  onremovetrack   |   `(event: MediaStreamTrackEvent) => void`     | `undefine` | Yes | iOS, Android |          Yes          |

### MediaStreamTrack

| Name         | Parameter Type                 | Required  | Platform  | OpenHarmony Platform Support |
|--------------------|---------------------------------|----------|------|--------------|--------------------|
|       id     | `string` |   `null`  |  No  | iOS, Android |         Yes        |
|      kind     | `audio`\| `video` |   null   |  No  | iOS, Android |         Yes        |
|   label  |      `string`        | 'stable' |  No  | iOS，Android |         Yes        |
|       remote       |     `boolean`      | 'stable' |  No  | iOS, Android |         Yes        |
| enabled |    `boolean`     |  'new'   |  No  | iOS, Android |         Yes        |
| muted  |    `boolean`      |  'new'   |  No  | iOS, Android |         Yes        |
|     readyState    | `live` \| `ended` |  No  | iOS, Android |         Yes        |
|   onended   | `(event: Event) => void` | null | No  | iOS, Android |         No        |
|       onmute        | `(event: Event) => void` | null |No  | iOS, Android |         No        | 
|           onunmute          | `(event: Event) => void` |   null   |  No  | iOS, Android |         No        |

### RTCDataChannel

| Name         | Parameter Type                 | Required  | Platform  | OpenHarmony Platform Support |
|--------------------|---------------------------------|----------|------|--------------|--------------------|
|       label     | `string` |   `""`   |  No  | iOS, Android |         Yes        |
|      id     | `number` |   `null`   |  No  | iOS, Android |         Yes        |
|   readyState  |      `connecting` \| `open` \| `closing` \| `closed`        | `connecting` |  No  | iOS，Android |         Yes        |
|       bufferedAmount       |     `number`      | `0` |  No  | iOS, Android |         Yes        |
| bufferedAmountLowThreshold |    `number`     |  `0`   |  No  | iOS, Android |         Yes        |
| binaryType  |    `arraybuffer`      |  'new'   |  `arraybuffer`  | iOS, Android |         Yes        |
|     ordered    | `boolean` |  true  | iOS, Android |         Yes        | 是否有序传输 |
|   maxPacketLifeTime   | `number` \| `undefined` | `undefined` | No  | iOS, Android |         No        |
|       maxRetransmits        | `number` \| `undefined` | null |No  | iOS, Android |         No        |
|           protocol          | `string` |   `""`   |  No  | iOS, Android |         No        | 协议 |
|       negotiated     | `boolean` |   `false`   |  No  | iOS, Android |         Yes        | 是否协商 |
|      onmessage     | `(event: MessageEvent) => void` |   `undefined`   |  No  | iOS, Android |         Yes        |
|   oNopen  |      `(event: RTCDataChannelEvent) => void`        | `undefined` |  No  | iOS，Android |         Yes        |
|       onclose       |     `(event: RTCDataChannelEvent) => void`      | `undefined` |  No  | iOS, Android |         Yes        |
| onbufferedamountlow |    `(event: RTCDataChannelEvent) => void`     |  `undefined`   |  No  | iOS, Android |         Yes        |
| onclosing  |    `(event: RTCDataChannelEvent) => void`      |  `undefined`   |  No  | iOS, Android |         Yes        |
|     onerror    | `(event: RTCDataChannelEvent) => void` |`undefined`|  No  | iOS, Android |         Yes        |

### RTCIceCandidate

| Name         | Parameter Type                 | Required  | Platform  | OpenHarmony Platform Support |
|--------------------|---------------------------------|----------|------|--------------|--------------------|
|       candidate     | `string` |   `""`   |  No  | iOS, Android |         Yes        |
|      sdpMLineIndex     | `number` \|   `null`| `null`  |  No  | iOS, Android |         Yes        |
|   sdpMid  |      `string` \| `null`        | `null` |  No  | iOS，Android |         Yes        |

### RTCPeerConnection

| Name         | Parameter Type                 | Required  | Platform  | OpenHarmony Platform Support |
|--------------------|---------------------------------|----------|------|--------------|--------------------|
|        signalingState      |      `RTCSignalingState`        | `stable` |  No  | iOS，Android |         Yes        |
|      iceGatheringState     |     `RTCIceGatheringState`      | `new` |  No  | iOS, Android |         Yes        |
|        connectionState     |    `RTCPeerConnectionState`     |  `new`   |  No  | iOS, Android |         Yes        |
|      iceConnectionState    |    `RTCIceConnectionState`      |  `new`   |  No  | iOS, Android |         Yes        |
|       localDescription     | `RTCSessionDescription \| null` |   `null`   |  No  | iOS, Android |         Yes        |
|      remoteDescription     | `RTCSessionDescription \| null` |   `null`   |  No  | iOS, Android |         Yes        |
|   onconnectionstatechange  |      `RTCSignalingState`        | `null` |  No  | iOS，Android |         Yes        |
|       onicecandidate       |     `(event: Event) => void`      | `null` |  No  | iOS, Android |         Yes        |
| oniceconnectionstatechange |    `(event: Event) => void`     |  `null`   |  No  | iOS, Android |         Yes        |
| onicegatheringstatechange  |    `(event: Event) => void`      |  `null`   |  No  | iOS, Android |         Yes        |
|     onnegotiationneeded    | `(event: Event) => void` | `null` |No  | iOS, Android |         Yes        |
|   onsignalingstatechange   | `(event: Event) => void` |  `null`|No  | iOS, Android |         Yes        |
|       ondatachannel        | `(event: RTCDataChannelEvent) => void`| `null`|  No  | iOS, Android |         Yes        |
|           ontrack          | `(event: RTCTrackEvent) => void` |   `null`   |  No  | iOS, Android |         Yes        |

### RTCRtpReceiver

| Name         | Parameter Type                 | Required  | Platform  | OpenHarmony Platform Support |
|--------------------|---------------------------------|----------|------|--------------|--------------------|
|  id   |           `string`         | / | Yes | iOS, Android |          Yes          | 接收器的唯一标识符 |
| track | `MediaStreamTrack \| null` |    null   | No  | iOS, Android |          Yes          | 接收器关联的远端媒体轨道 |


### RTCRtpSender

| Name         | Parameter Type                 | Required  | Platform  | OpenHarmony Platform Support |
|--------------------|---------------------------------|----------|------|--------------|--------------------|
|  id   |           `string`         | / | Yes | iOS, Android |          Yes          |
| track | `MediaStreamTrack \| null` |    `null`   | No  | iOS, Android |          Yes          |

### Transceiver

| Name         | Parameter Type                 | Required  | Platform  | OpenHarmony Platform Support |
|--------------------|---------------------------------|----------|------|--------------|--------------------|
|  mid   | `string` \| `null` | `null` | Yes | iOS, Android |          Yes          |
| sender | `RTCRtpSender` |    `null`   | No  | iOS, Android |          Yes          |
| receiver | `sendrecv` \| `sendonly` \| `recvonly` \| `inactive` |    null   | No  | iOS, Android |          Yes          |
| direction | `MediaStreamTrack` \| `null` |    `null`   | No  | iOS, Android |          Yes          |
| currentDirection | `string` \| `null` |    `null`   | No  | iOS, Android |          Yes          |
| stopped | `boolean` |    `null`   | No  | iOS, Android |          Yes          |

### RTCSessionDescription

| Name         | Parameter Type                 | Required  | Platform  | OpenHarmony Platform Support |
|--------------------|---------------------------------|----------|------|--------------|--------------------|
|  type   | `string` \| `null` | `` | Yes | iOS, Android |          Yes          |
| sdp | `string` |    `null`   | No  | iOS, Android |          Yes          |

### API

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the OpenHarmony platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

### MediaDevices

| Name         | Parameter Type                 | Required  | Platform  | OpenHarmony Platform Support |
|--------------------|---------------------------------|----------|------|--------------|--------------------|
| enumerateDevices | function |    /    | `Promise<MediaDeviceInfo[]>` |  No  | iOS/Android |         Yes        |
| getDisplayMedia  | function |    /    |   `Promise<MediaStream>`     |  No  | iOS/Android |         Yes        |
|   getUserMedia   | function |    `constraints: Constraints`    |   `Promise<MediaStream>`     |  No  | iOS/Android |         Yes        |

### MediaStream

| Name         | Parameter Type                 | Required  | Platform  | OpenHarmony Platform Support |
|--------------------|---------------------------------|----------|------|--------------|--------------------|
|  constructor   | function |    `arg`: `MediaStream` \| `MediaStreamTrack[]` | `{streamId: string, streamReactTag: string, tracks: MediaStreamTrackInfo[]}`     | `MediaStream` |  No  | iOS/Android |         Yes        |
|  addTrack   | function |     `track: MediaStreamTrack`    | `void` |  No  | iOS/Android |         Yes        |
| removeTrack | function |     `track: MediaStreamTrack`    | `void` |  No  | iOS/Android |         Yes        |
|  getTracks   | function |     /    | `MediaStreamTrack[]` |  No  | iOS/Android |         Yes        | 获取所有轨道 |
| getTrackById | function |     `trackId: string`    | `MediaStreamTrack` \| `null` |  No  | iOS/Android |         Yes        |
|  getAudioTracks   | function |     /    | `MediaStreamTrack[]` |  No  | iOS/Android |         Yes        |
| getVideoTracks | function |     /    | `MediaStreamTrack[]` |  No  | iOS/Android |         Yes        |
|   toURL   | function |     /    | `string` |  No  | iOS/Android |         Yes        |
|   release   | function |     `releaseTracks: boolean`    | `void` |  No  | iOS/Android |         Yes        |

### MediaStreamTrack

| Name         | Parameter Type                 | Required  | Platform  | OpenHarmony Platform Support |
|--------------------|---------------------------------|----------|------|--------------|--------------------|
|  stop   | function |   / | `undefined` |  No  | iOS/Android |         Yes        |
|  applyConstraints   | function |     `constraints: MediaTrackConstraints`    | `Promise<void>` |  No  | iOS/Android |         No        |
| getSettings | function |     /    | `MediaTrackSettings` |  No  | iOS/Android |         Yes        |
|  release   | function |     /    | `undefined` |  No  | iOS/Android |         Yes        |

### Permissions

| Name         | Parameter Type                 | Required  | Platform  | OpenHarmony Platform Support |
|--------------------|---------------------------------|----------|------|--------------|--------------------|
|  query  | function |    `permissionDesc: PermissionDescriptor`    | `void` |  No  | iOS/Android |         Yes        |
| request | function |    `permissionDesc: PermissionDescriptor`    | `void` |  No  | iOS/Android |         Yes        |

### AudioSession

| Name         | Parameter Type                 | Required  | Platform  | OpenHarmony Platform Support |
|--------------------|---------------------------------|----------|------|--------------|--------------------|
|  audioSessionDidActivate  |  function |    /    |   `void`    |  No  | iOS/Android |         No        |
| audioSessionDidDeactivate |  function |    /    |   `void`    |  No  | iOS/Android |         No        |

### RTCDataChannel

| Name         | Parameter Type                 | Required  | Platform  | OpenHarmony Platform Support |
|--------------------|---------------------------------|----------|------|--------------|--------------------|
|  send  | function |    `data: string` \| `ArrayBuffer` \| `ArrayBufferView`    | `void` |  No  | iOS/Android |         Yes        |
| close | function |    /    | `void` |  No  | iOS/Android |         Yes        |

### RTCIceCandidate

| Name         | Parameter Type                 | Required  | Platform  | OpenHarmony Platform Support |
|--------------------|---------------------------------|----------|------|--------------|--------------------|
|  constructor  | function |    `info`: {`candidate`: `string`, `sdpMLineIndex`: `number` \| `null`, `sdpMid`: `string` \| `null`}    | `void` |  No  | iOS/Android |         Yes        |
| toJSON | function |    /    | `void` |  No  | iOS/Android |         Yes        |

### RTCPeerConnection

| Name         | Parameter Type                 | Required  | Platform  | OpenHarmony Platform Support |
|--------------------|---------------------------------|----------|------|--------------|--------------------|
|     constructor      | function |    `RTCConfiguration` | `Promise<RTCSessionDescriptionInit>` | `RTCPeerConnection`| No  | iOS/Android |         Yes        |
|     createOffer      | function |    `RTCOfferOptions` | `Promise<RTCSessionDescriptionInit>` |  `Promise<RTCSessionDescriptionInit>`|No  | iOS/Android |         Yes        |
|    createAnswer      | function |    /    | `Promise<RTCSessionDescriptionInit>` |`Promise<RTCSessionDescriptionInit>`|  No  | iOS/Android |         Yes        |
| setLocalDescription  | function |    `sessionDescription`: `RTCSessionDescription` \| `RTCSessionDescriptionInit`    |            `Promise<void>`           |  No  | iOS/Android |         Yes        |
| setRemoteDescription | function |    `sessionDescription`: `RTCSessionDescription` \| `RTCSessionDescriptionInit`    |            `Promise<void>`           |  No  | iOS/Android |         Yes        |
|   addIceCandidate    | function |    `any`    |            `Promise<void>`           |  No  | iOS/Android |         Yes        |
|      restartIce      | function |    /    |               `void`                 |  No  | iOS/Android |         Yes        |
|      addTrack        | function |    `track: MediaStreamTrack, ...streams: MediaStream[]`    |           `RTCRtpSender`             |  No  | iOS/Android |         Yes        |
|     removeTrack      | function |    `sender: RTCRtpSender`    |               `void`                 |  No  | iOS/Android |         Yes        |
|   addTransceiver     | function |    `source`: `'audid'` \| `'video'` \| `MediaStreamTrack` , `init: init`    |          `RTCRtpTransceiver`         |  No  | iOS/Android |         Yes        |
|  createDataChannel   | function |    `label: string, dataChannelDict: RTCDataChannelInit`    |           `RTCDataChannel`           |  No  | iOS/Android |         Yes        |
|       getStats       | function |    `selector: MediaStreamTrack`    \|       `Promise<RTCStatsReport>`      |  No  | iOS/Android |         Yes        |
|   setConfiguration   | function |    `any`    |               `void`                 |  No  | iOS/Android |         Yes        |
|        close         | function |    /    |               `void`                 |  No  | iOS/Android |         Yes        |
|   getTransceivers    | function |    /    |          `RTCRtpTransceiver[]`       |  No  | iOS/Android |         Yes        |
|      getSenders      | function |    /    |           `RTCRtpSender[]`           |  No  | iOS/Android |         Yes        |
|     getReceivers     | function |    /    |          `RTCRtpReceiver[]`          |  No  | iOS/Android |         Yes        |

### RTCRtpReceiver

| Name         | Parameter Type                 | Required  | Platform  | OpenHarmony Platform Support |
|--------------------|---------------------------------|----------|------|--------------|--------------------|
|  getCapabilities   | function |    `kind`: `audio` \| `video`     |    `RTCRtpCapabilities`     |  No  | iOS/Android |         Yes         |
| getStats | function |    /     |  `Promise<RTCStatsReport>`  |  No  | iOS/Android |         Yes         |
|  getParameters  | function |    /     |  `RTCRtpReceiveParameters`  |  No  | iOS/Android |         Yes         |

### RTCRtpSender

| Name         | Parameter Type                 | Required  | Platform  | OpenHarmony Platform Support |
|--------------------|---------------------------------|----------|------|--------------|--------------------|
|  replaceTrack | function |    `track`: `MediaStreamTrack` \| `null`     |      `Promise<void>`      |  No  | iOS/Android |         Yes        |
|    getStats   | function |    `kind`: `audio` | `video`     |   `RTCRtpCapabilities`    |  No  | iOS/Android |         Yes        |
| setParameters | function |    `parameters`: `RTCRtpSendParameters`     |     `Promise<void>`       |  No  | iOS/Android |         Yes        |
|    getStats   | function |    /     | `Promise<RTCStatsReport>` |  No  | iOS/Android |         Yes        |
| getParameters | function |    /     |  `RTCRtpSendParameters`   |  No  | iOS/Android |         Yes        |

### Transceiver

| Name         | Parameter Type                 | Required  | Platform  | OpenHarmony Platform Support |
|--------------------|---------------------------------|----------|------|--------------|--------------------|
|         stop        | function |    /    |          `void`              |  No  | iOS/Android |         Yes        |
| setCodecPreferences | function |    `codecs: RTCRtpCodecCapability[]`    |          `void`              |  No  | iOS/Android |         Yes        |

### RTCSessionDescription

| Name         | Parameter Type                 | Required  | Platform  | OpenHarmony Platform Support |
|--------------------|---------------------------------|----------|------|--------------|--------------------|
|         constructor        | function |    `info`: {`type`: `string` \| `null`, `sdp`: `string`}    |          /              |  No  | iOS/Android |         Yes        |
| toJSON | function |    /    |          `RTCSessionDescriptionInit`              |  No  | iOS/Android |         Yes        |

### Global Function

| Name         | Parameter Type                 | Required  | Platform  | OpenHarmony Platform Support |
|--------------------|---------------------------------|----------|------|--------------|--------------------|
| startIOSPIP  | function |    /    | `void` |  No  | iOS/Android |         Yes         |
|  stopIOSPIP  | function |    /    | `void` |  No  | iOS/Android |         Yes         |
|  registerGlobals  | function |    /    | `void` |  No  | iOS/Android |         Yes         |

## Known Issues

## Other
  
## Directory Structure
````
/rntpc_react-native-webrtc
├── harmony             # HarmonyOS adaptation code
│    ├── webrtc.har     # HAR package
│    └── src/main/ets   # Component implementation
├── src                 # RN bridge code
├── README.md           # English installation & usage guide
└── README_zh.md        # Chinese installation & usage guide
  
## How to Contribute

If you find any problem when using react-native-webrtc, submit an [issue](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-webrtc/issues)or a[PR](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-webrtc/pulls).
  
## License

This project is based on [MIT License](https://github.com/react-native-webrtc/react-native-webrtc/blob/master/LICENSE). Feel free to enjoy and contribute to the open source community.
