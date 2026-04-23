# <center>react-native-webrtc</center>

This project is based on [react-native-webrtc](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-webrtc).

This third-party library has been migrated to Gitcode and is Now available for direct download from npm, the new package name is: `@react-native-ohos/react-native-webrtc`, The version correspondence details are as follows:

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
    "@rNoh/react-native-openharmony": "^0.72.38" // ohpm version
    // "@rNoh/react-native-openharmony" : "./react_native_openharmony.har" // a locally available HAR package
    // "@rNoh/react-native-openharmony" : "./react_native_openharmony" // source code directory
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
    "@rNoh/react-native-openharmony": "file:../react_native_openharmony",
    "@react-native-ohos/react-native-webrtc": "file:../../Node_modules/@react-native-ohos/react-native-webrtc/harmony/webrtc.har"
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
set(RNoH_APP_DIR "${CMAKE_CURRENT_SOURCE_DIR}")
set(NoDE_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../../../Node_modules")
+ set(OH_MODULES_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")
set(RNoH_CPP_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../../../../../../react-native-harmony/harmony/cpp")
set(LOG_VERBOSITY_LEVEL 1)
set(CMAKE_ASM_FLAGS "-WNo-error=unused-command-line-argument -Qunused-arguments")
set(CMAKE_CXX_FLAGS "-fstack-protector-strong -Wl,-z,relro,-z,Now,-z,Noexecstack -s -fPIE -pie")
set(WITH_HITRACE_SYSTRACE 1) # for other CMakeLists.txt files to use
add_compile_definitions(WITH_HITRACE_SYSTRACE)

add_subdirectory("${RNoH_CPP_DIR}" ./rn)

# RNoH_BEGIN: manual_package_linking_1
add_subdirectory("../../../../sample_package/src/main/cpp" ./sample-package)
+ add_subdirectory("${OH_MODULES_DIR}/@react-native-ohos/react-native-webrtc/src/main/cpp" ./webrtc)
# RNoH_END: manual_package_linking_1

file(GLOB GENERATED_CPP_FILES "./generated/*.cpp")

add_library(rNoh_app SHARED
    ${GENERATED_CPP_FILES}
    "./PackageProvider.cpp"
    "${RNoH_CPP_DIR}/RNoHAppNapiBridge.cpp"
)
target_link_libraries(rNoh_app PUBLIC rNoh)

# RNoH_BEGIN: manual_package_linking_2
target_link_libraries(rNoh_app PUBLIC rNoh_sample_package)
+ target_link_libraries(rNoh_app PUBLIC rNoh_webrtc)
# RNoH_END: manual_package_linking_2
```

Open `entry/src/main/cpp/PackageProvider.cpp` and add the following code:

```diff
#include "RNoH/PackageProvider.h"
#include "SamplePackage.h"
+ #include "WebRTCPackage.h"

using namespace rNoh;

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

1. RNoH：0.72.133-1; SDK：HarmonyOS 6.0.2.57 (API Version 22); IDE：DevEco Studio 6.0.1.112; ROM：5.1.1.45;
2. RNoH：0.72.133-1; SDK：HarmonyOS 6.0.2.57 (API Version 22); IDE：DevEco Studio 6.0.1.112; ROM：5.0.0.102;
3. RNoH：0.77.18-1; SDK：HarmonyOS 6.0.2.57 (API Version 22); IDE：DevEco Studio 6.0.1.112; ROM：5.1.1.45;
4. RNoH：0.77.18-1; SDK：HarmonyOS 6.0.2.57 (API Version 22); IDE：DevEco Studio 6.0.1.112; ROM：5.0.0.102;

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
            setRequestResult(`${name}: request failed (${error?.message || 'unkNown error'})`);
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

> [!TIP] If the value of **HarmonyOS Support** is **Yes**, it means that the OpenHarmony platform supports this property; **No** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

### RTCView
| Name         | Parameter Type                 | Required  | Platform  | OpenHarmony Platform Support |Description|
|------------|------------|----------------------|------|-----|----------------|
| streamURL | `string` | No  | all | Yes | URL of the media stream to display|
| mirror | `boolean` | No  | all | Yes |Whether to mirror the display|
| objectFit | `contain` \| `cover` | No  | all | Yes |Video fill mode|
| zOrder | `number` | No  | all | Yes |Video z-index order|
| iosPIP | `RTCIOSPIPOptions` | No  | all | Yes |Picture-in-Picture (PiP) configuration options|
| onDimensionsChange | `(event: DimensionsChangeEvent) => void` | No  | all | Yes |Callback triggered when video dimensions change|

### RTCPIPView
Encapsulated Picture-in-Picture Component Based on RTCView, Supporting Custom Placeholder Views for the Original Position After Picture-in-Picture Is Enabled

| Name         | Parameter Type                 | Required  | Platform  | OpenHarmony Platform Support |Description|
|------------|------------|----------------------|------|-----|--------------------|
| iosPIP | `RTCIOSPIPOptions` & `{ fallbackView?: Component; }` |  No  | all | Yes |Placeholder view for the original position after Picture-in-Picture is enabled|

### ScreenCapturePickerView组件
| Name         | Parameter Type                 | Required  | Platform  | OpenHarmony Platform Support |Description|
|------------|------------|----------------------|------|-----|----------------|
| / | / |  No  | all | No | Screen capture picker (iOS) |


## Properties

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **Yes**, it means that the OpenHarmony platform supports this property; **No** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

### PeerConnection Connection Management

### MediaDevices

| Name         | Parameter Type   |      Default Value        | Required  | Platform  | OpenHarmony Platform Support |Description|
|--------------------|---------------------------------|----------|------|--------------|--------------------|--------------------|
|  ondevicechange   |   `(event: Event) => void`     | `null` | Yes | iOS, Android |          Yes          |Device change event|

### MediaStream

| Name         | Parameter Type                 |       Default Value        |Required  | Platform  | OpenHarmony Platform Support |Description|
|--------------------|---------------------------------|----------|------|--------------|--------------------|--------------------|
|  id   |   `string`     | / | Yes | iOS, Android |          Yes          |	MediaStream unique identifier|
|  active   |   `boolean`    | `false` | Yes | iOS, Android |          Yes          |Whether the MediaStream is active|
|  onaddtrack   |   `(event: MediaStreamTrackEvent) => void`     | `undefine` | Yes | iOS, Android |          Yes          |Add track event|
|  onremovetrack   |   `(event: MediaStreamTrackEvent) => void`     | `undefine` | Yes | iOS, Android |          Yes          |Remove track event|

### MediaStreamTrack

| Name         | Parameter Type   |      Default Value        | Required  | Platform  | OpenHarmony Platform Support |Description|
|--------------------|---------------------------------|----------|------|--------------|--------------------|--------------------|
|       id     | `string` |   `null`  |  No  | iOS, Android |         Yes        |Track unique identifier|
|      kind     | `audio`\| `video` |   `null`   |  No  | iOS, Android |         Yes        |Track kindc|
|   label  |      `string`        | 'stable' |  No  | iOS，Android |         Yes        |Track label|
|       remote       |     `boolean`      | 'stable' |  No  | iOS, Android |         Yes        |Whether it is a remote track|
| enabled |    `boolean`     |  'new'   |  No  | iOS, Android |         Yes        |Whether the track is enabled (read/write)|
| muted  |    `boolean`      |  'new'   |  No  | iOS, Android |         Yes        |Whether the track is muted|
|     readyState    | `live` \| `ended`| /  |  No  | iOS, Android |         Yes        |	Track ready state|
|   onended   | `(event: Event) => void` | `null` | No  | iOS, Android |         No        |Track ended event|
|       onmute        | `(event: Event) => void` | `null` |No  | iOS, Android |         No        | Mute event|
|           onunmute          | `(event: Event) => void` |   `null`   |  No  | iOS, Android |         No        |Unmute event|

### RTCDataChannel

| Name         | Parameter Type   |      Default Value        | Required  | Platform  | OpenHarmony Platform Support |Description|
|--------------------|---------------------------------|----------|------|--------------|--------------------|--------------------|
|       label     | `string` |   `""`   |  No  | iOS, Android |         Yes        |Data channel label|
|      id     | `number` |   `null`   |  No  | iOS, Android |         Yes        |Data channel ID|
|   readyState  |      `connecting` \| `open` \| `closing` \| `closed`        | `connecting` |  No  | iOS，Android |         Yes        |Channel ready state|
|       bufferedAmount       |     `number`      | `0` |  No  | iOS, Android |         Yes        |Buffered amount of data|
| bufferedAmountLowThreshold |    `number`     |  `0`   |  No  | iOS, Android |         Yes        |Buffered amount low threshold|
| binaryType  |    `arraybuffer`      |  'new'   |  `arraybuffer`  | iOS, Android |         Yes        |Binary type (fixed as arraybuffer)|
|     ordered    | `boolean` |  true| no  | iOS, Android |         Yes        | Whether ordered transmission |
|   maxPacketLifeTime   | `number` \| `undefined` | `undefined` | No  | iOS, Android |         No        |Maximum packet lifetime|
|       maxRetransmits        | `number` \| `undefined` | `null` |No  | iOS, Android |         No        |Maximum retransmits|
|           protocol          | `string` |   `""`   |  No  | iOS, Android |         No        | Protocol |
|       negotiated     | `boolean` |   `false`   |  No  | iOS, Android |         Yes        | Whether negotiated |
|      onmessage     | `(event: MessageEvent) => void` |   `undefined`   |  No  | iOS, Android |         Yes        |Data channel received message|
|   onopen  |      `(event: RTCDataChannelEvent) => void`        | `undefined` |  No  | iOS，Android |         Yes        |Data channel opened|
|       onclose       |     `(event: RTCDataChannelEvent) => void`      | `undefined` |  No  | iOS, Android |         Yes        |	Data channel closed|
| onbufferedamountlow |    `(event: RTCDataChannelEvent) => void`     |  `undefined`   |  No  | iOS, Android |         Yes        |	Buffered amount below threshold|
| onclosing  |    `(event: RTCDataChannelEvent) => void`      |  `undefined`   |  No  | iOS, Android |         Yes        |	Beginning to close|
|     onerror    | `(event: RTCDataChannelEvent) => void` |`undefined`|  No  | iOS, Android |         Yes        |Error event|

### RTCIceCandidate

| Name         | Parameter Type   |      Default Value        | Required  | Platform  | OpenHarmony Platform Support |Description|
|--------------------|---------------------------------|----------|------|--------------|--------------------|--------------------|
|       candidate     | `string` |   `""`   |  No  | iOS, Android |         Yes        |Candidate description|
|      sdpMLineIndex     | `number` \|   `null`| `null`  |  No  | iOS, Android |         Yes        |SDP media line index|
|   sdpMid  |      `string` \| `null`        | `null` |  No  | iOS，Android |         Yes        |SDP media ID|

### RTCPeerConnection

| Name         | Parameter Type   |      Default Value        | Required  | Platform  | OpenHarmony Platform Support |Description|
|--------------------|---------------------------------|----------|------|--------------|--------------------|--------------------|
|        signalingState      |      `RTCSignalingState`        | `stable` |  No  | iOS，Android |         Yes        |Signaling state|
|      iceGatheringState     |     `RTCIceGatheringState`      | `new` |  No  | iOS, Android |         Yes        |ICE gathering state|
|        connectionState     |    `RTCPeerConnectionState`     |  `new`   |  No  | iOS, Android |         Yes        |Connection state|
|      iceConnectionState    |    `RTCIceConnectionState`      |  `new`   |  No  | iOS, Android |         Yes        |ICE connection state|
|       localDescription     | `RTCSessionDescription \| null` |   `null`   |  No  | iOS, Android |         Yes        |Local SDP|
|      remoteDescription     | `RTCSessionDescription \| null` |   `null`   |  No  | iOS, Android |         Yes        |Remote SDP|
|   onconnectionstatechange  |      `RTCSignalingState`        | `null` |  No  | iOS，Android |         Yes        |Connection state change event|
|       onicecandidate       |     `(event: Event) => void`      | `null` |  No  | iOS, Android |         Yes        |ICE candidate event|
| oniceconnectionstatechange |    `(event: Event) => void`     |  `null`   |  No  | iOS, Android |         Yes        |ICE connection state change event|
| onicegatheringstatechange  |    `(event: Event) => void`      |  `null`   |  No  | iOS, Android |         Yes        |ICE gathering state change event|
|     onnegotiationneeded    | `(event: Event) => void` | `null` |No  | iOS, Android |         Yes        |Negotiation needed event|
|   onsignalingstatechange   | `(event: Event) => void` |  `null`|No  | iOS, Android |         Yes        |Signaling state change event|
|       ondatachannel        | `(event: RTCDataChannelEvent) => void`| `null`|  No  | iOS, Android |         Yes        |Data channel event|
|           ontrack          | `(event: RTCTrackEvent) => void` |   `null`   |  No  | iOS, Android |         Yes        |Track event|

### RTCRtpReceiver

| Name         | Parameter Type   |      Default Value        | Required  | Platform  | OpenHarmony Platform Support |Description|
|--------------------|---------------------------------|----------|------|--------------|--------------------|--------------------|
|  id   |           `string`         | / | Yes | iOS, Android |          Yes          |Unique identifier of the receiver|
| track | `MediaStreamTrack \| null` |    `null`   | No  | iOS, Android |          Yes          | Remote media stream track associated with the receiver|


### RTCRtpSender

| Name         | Parameter Type   |      Default Value        | Required  | Platform  | OpenHarmony Platform Support |Description|
|--------------------|---------------------------------|----------|------|--------------|--------------------|--------------------|
|  id   |           `string`         | / | Yes | iOS, Android |          Yes          |	Unique identifier of the sender|
| track | `MediaStreamTrack \| null` |    `null`   | No  | iOS, Android |          Yes          |Local media stream track associated with the sender|

### Transceiver

| Name         | Parameter Type   |      Default Value        | Required  | Platform  | OpenHarmony Platform Support |Description|
|--------------------|---------------------------------|----------|------|--------------|--------------------|--------------------|
|  mid   | `string` \| `null` | `null` | Yes | iOS, Android |          Yes          |Media ID (mid)
| sender | `RTCRtpSender` |    `null`   | No  | iOS, Android |          Yes          |Associated sender|
| receiver | `sendrecv` \| `sendonly` \| `recvonly` \| `inactive` |    `null`   | No  | iOS, Android |          Yes          |Associated receiver|
| direction | `MediaStreamTrack` \| `null` |    `null`   | No  | iOS, Android |          Yes          |Transceiver direction (read/write)|
| currentDirection | `string` \| `null` |    `null`   | No  | iOS, Android |          Yes          |Current direction|
| stopped | `boolean` |    `null`   | No  | iOS, Android |          Yes          |Current direction|

### RTCSessionDescription

| Name         | Parameter Type   |      Default Value        | Required  | Platform  | OpenHarmony Platform Support |Description|
|--------------------|---------------------------------|----------|------|--------------|--------------------|--------------------|
|  type   | `string` \| `null` | `` | Yes | iOS, Android |          Yes          |SDP type (offer/answer/pranswer/rollback)|
| sdp | `string` |    `null`   | No  | iOS, Android |          Yes          |	SDP content|

### API

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **Yes**, it means that the OpenHarmony platform supports this property; **No** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

### MediaDevices

| Name         | Type|Parameter Type   |      Default Value        | Required  | Platform  | OpenHarmony Platform Support |Description|
|--------------------|---------------------------------|----------|------|--------------|--------------------|--------------------|----------|
| enumerateDevices | function |    /    | `Promise<MediaDeviceInfo[]>` |  No  | iOS/Android |         Yes        |Enumerate media devices|
| getDisplayMedia  | function |    /    |   `Promise<MediaStream>`     |  No  | iOS/Android |         Yes        |Get screen sharing stream|
|   getUserMedia   | function |    `constraints: Constraints`    |   `Promise<MediaStream>`     |  No  | iOS/Android |         Yes        |Get audio/video capture stream|

### MediaStream

| Name         | Type|Parameter Type   |      Default Value        | Required  | Platform  | OpenHarmony Platform Support |Description|
|--------------------|---------------------------------|----------|------|--------------|--------------------|--------------------|----------|
|  constructor   | function |    `arg`: `MediaStream` \| `MediaStreamTrack[]` |`MediaStream` |  No  | iOS/Android |         Yes        |Create a MediaStream|
|  addTrack   | function |     `track: MediaStreamTrack`    | `void` |  No  | iOS/Android |         Yes        |Add a track to the stream|
| removeTrack | function |     `track: MediaStreamTrack`    | `void` |  No  | iOS/Android |         Yes        |Remove a track from the stream|
|  getTracks   | function |     /    | `MediaStreamTrack[]` |  No  | iOS/Android |         Yes        | Get all tracks |
| getTrackById | function |     `trackId: string`    | `MediaStreamTrack` \| `null` |  No  | iOS/Android |         Yes        |Get track by ID|
|  getAudioTracks   | function |     /    | `MediaStreamTrack[]` |  No  | iOS/Android |         Yes        |Get all audio tracks|
| getVideoTracks | function |     /    | `MediaStreamTrack[]` |  No  | iOS/Android |         Yes        |Get all video tracks|
|   toURL   | function |     /    | `string` |  No  | iOS/Android |         Yes        |Get MediaStream URL (for RTCView)|
|   release   | function |     `releaseTracks: boolean`    | `void` |  No  | iOS/Android |         Yes        |	Release the MediaStream|

### MediaStreamTrack

| Name         | Type|Parameter Type   |      Default Value        | Required  | Platform  | OpenHarmony Platform Support |Description|
|--------------------|---------------------------------|----------|------|--------------|--------------------|--------------------|----------|
|  stop   | function |   / | `undefined` |  No  | iOS/Android |         Yes        |Stop the track|
|  applyConstraints   | function |     `constraints: MediaTrackConstraints`    | `Promise<void>` |  No  | iOS/Android |         No        |Apply track constraints|  
| getSettings | function |     /    | `MediaTrackSettings` |  No  | iOS/Android |         Yes        |Get current settings|  
|  release   | function |     /    | `undefined` |  No  | iOS/Android |         Yes        |Release the track instance|  

### Permissions

| Name         | Type|Parameter Type   |      Default Value        | Required  | Platform  | OpenHarmony Platform Support |Description|
|--------------------|---------------------------------|----------|------|--------------|--------------------|--------------------|----------|
|  query  | function |    `permissionDesc: PermissionDescriptor`    | `void` |  No  | iOS/Android |         Yes        |Query permission status|
| request | function |    `permissionDesc: PermissionDescriptor`    | `void` |  No  | iOS/Android |         Yes        |Request permission|

### AudioSession

| Name         | Type|Parameter Type   |      Default Value        | Required  | Platform  | OpenHarmony Platform Support |Description|
|--------------------|---------------------------------|----------|------|--------------|--------------------|--------------------|----------|
|  audioSessionDidActivate  |  function |    /    |   `void`    |  No  | iOS/Android |         No        |Audio session activated|
| audioSessionDidDeactivate |  function |    /    |   `void`    |  No  | iOS/Android |         No        |Audio session deactivated|

### RTCDataChannel

| Name         | Type|Parameter Type   |      Default Value        | Required  | Platform  | OpenHarmony Platform Support |Description|
|--------------------|---------------------------------|----------|------|--------------|--------------------|--------------------|----------|
|  send  | function |    `data: string` \| `ArrayBuffer` \| `ArrayBufferView`    | `void` |  No  | iOS/Android |         Yes        |Send data message|
| close | function |    /    | `void` |  No  | iOS/Android |         Yes        |Close data channel|

### RTCIceCandidate

| Name         | Type|Parameter Type   |      Default Value        | Required  | Platform  | OpenHarmony Platform Support |Description|
|--------------------|---------------------------------|----------|------|--------------|--------------------|--------------------|----------|
|  constructor  | function |    `info`: {`candidate`: `string`, `sdpMLineIndex`: `number` \| `null`, `sdpMid`: `string` \| `null`}    | `void` |  No  | iOS/Android |         Yes        |Create ICE candidate|
| toJSON | function |    /    | `void` |  No  | iOS/Android |         Yes        |Convert to JSON object|

### RTCPeerConnection

| Name         | Type|Parameter Type   |      Default Value        | Required  | Platform  | OpenHarmony Platform Support |Description|
|--------------------|---------------------------------|----------|------|--------------|--------------------|--------------------|----------|
|     constructor      | function |    `RTCConfiguration` | `Promise<RTCSessionDescriptionInit>` \| `RTCPeerConnection`| No  | iOS/Android |         Yes        |Create peer connection instance|
|     createOffer      | function |    `RTCOfferOptions` | `Promise<RTCSessionDescriptionInit>` \|  `Promise<RTCSessionDescriptionInit>`|No  | iOS/Android |         Yes        |Create Offer SDP|
|    createAnswer      | function |    /    | `Promise<RTCSessionDescriptionInit>` \|`Promise<RTCSessionDescriptionInit>`|  No  | iOS/Android |         Yes        |Create Answer SDP
| setLocalDescription  | function |    `sessionDescription`: `RTCSessionDescription` \| `RTCSessionDescriptionInit`    |            `Promise<void>`           |  No  | iOS/Android |         Yes        |Set local description|
| setRemoteDescription | function |    `sessionDescription`: `RTCSessionDescription` \| `RTCSessionDescriptionInit`    |            `Promise<void>`           |  No  | iOS/Android |         Yes        |Set remote description|
|   addIceCandidate    | function |    `any`    |            `Promise<void>`           |  No  | iOS/Android |         Yes        |Add ICE candidate address|
|      restartIce      | function |    /    |               `void`                 |  No  | iOS/Android |         Yes        |Restart ICE process|
|      addTrack        | function |    `track: MediaStreamTrack, ...streams: MediaStream[]`    |           `RTCRtpSender`             |  No  | iOS/Android |         Yes        |Add track|
|     removeTrack      | function |    `sender: RTCRtpSender`    |               `void`                 |  No  | iOS/Android |         Yes        |Remove track
|   addTransceiver     | function |    `source`: `'audid'` \| `'video'` \| `MediaStreamTrack` , `init: init`    |          `RTCRtpTransceiver`         |  No  | iOS/Android |         Yes        |Add transceiver|
|  createDataChannel   | function |    `label: string, dataChannelDict: RTCDataChannelInit`    |           `RTCDataChannel`           |  No  | iOS/Android |         Yes        |Create data channel|
|       getStats       | function |    `selector: MediaStreamTrack`    |       `Promise<RTCStatsReport>`      |  No  | iOS/Android |         Yes        |Get call statistics|
|   setConfiguration   | function |    `any`    |               `void`                 |  No  | iOS/Android |         Yes        |Change connection configuration|
|        close         | function |    /    |               `void`                 |  No  | iOS/Android |         Yes        |Close connection|
|   getTransceivers    | function |    /    |          `RTCRtpTransceiver[]`       |  No  | iOS/Android |         Yes        |Get transceiver list|
|      getSenders      | function |    /    |           `RTCRtpSender[]`           |  No  | iOS/Android |         Yes        |Get sender list|
|     getReceivers     | function |    /    |          `RTCRtpReceiver[]`          |  No  | iOS/Android |         Yes        |Get receiver list|

### RTCRtpReceiver

| Name         | Type|Parameter Type   |      Default Value        | Required  | Platform  | OpenHarmony Platform Support |Description|
|--------------------|---------------------------------|----------|------|--------------|--------------------|--------------------|----------|
|  getCapabilities   | function |    `kind`: `audio` \| `video`     |    `RTCRtpCapabilities`     |  No  | iOS/Android |         Yes         |Get receiver capabilities|
| getStats | function |    /     |  `Promise<RTCStatsReport>`  |  No  | iOS/Android |         Yes         |Get receiver statistics|
|  getParameters  | function |    /     |  `RTCRtpReceiveParameters`  |  No  | iOS/Android |         Yes         |Get receiver parameters|

### RTCRtpSender

| Name         | Type|Parameter Type   |      Default Value        | Required  | Platform  | OpenHarmony Platform Support |Description|
|--------------------|---------------------------------|----------|------|--------------|--------------------|--------------------|----------|
|  replaceTrack   | function |    `track`: `MediaStreamTrack` \| `null`     |    `Promise<void>`     |  No  | iOS/Android |         Yes         |Replace sending track|
| getCapabilities | function |    `kind`: `audio` \| `video`     |  `RTCRtpCapabilities`  |  No  | iOS/Android |         Yes         |Get sender capabilities|
|  setParameters  | function |    `parameters`: `RTCRtpSendParameters`     |  `Promise<void>`  |  No  | iOS/Android |         Yes         |	Set send parameters|
| getStats | function |    /     |  `Promise<RTCStatsReport>`  |  No  | iOS/Android |         Yes         |Get sending statistics|
|  getParameters  | function |    /     |  `RTCRtpReceiveParameters`  |  No  | iOS/Android |         Yes         | Get send parameters|

### Transceiver

| Name         | Type|Parameter Type   |      Default Value        | Required  | Platform  | OpenHarmony Platform Support |Description|
|--------------------|---------------------------------|----------|------|--------------|--------------------|--------------------|----------|
|         stop        | function |    /    |          `void`              |  No  | iOS/Android |         Yes        |Stop transceiver|
| setCodecPreferences | function |    `codecs: RTCRtpCodecCapability[]`    |          `void`              |  No  | iOS/Android |         Yes        |Set codec preferences|

### RTCSessionDescription

| Name         | Type|Parameter Type   |      Default Value        | Required  | Platform  | OpenHarmony Platform Support |Description|
|--------------------|---------------------------------|----------|------|--------------|--------------------|--------------------|----------|
|         constructor        | function |    `info`: {`type`: `string` \| `null`, `sdp`: `string`}    |          /              |  No  | iOS/Android |         Yes        |		Create SDP description|
| toJSON | function |    /    |          `RTCSessionDescriptionInit`              |  No  | iOS/Android |         Yes        |	Convert to JSON object|

### Global Function

| Name         | Type|Parameter Type   |      Default Value        | Required  | Platform  | OpenHarmony Platform Support |Description|
|--------------------|---------------------------------|----------|------|--------------|--------------------|--------------------|----------|
| startIOSPIP  | function |    /    | `void` |  No  | iOS/Android |         Yes         |Start iOS Picture-in-Picture (PiP)|
|  stopIOSPIP  | function |    /    | `void` |  No  | iOS/Android |         Yes         |Stop iOS Picture-in-Picture (PiP)|
|  registerGlobals  | function |    /    | `void` |  No  | iOS/Android |         Yes         |Register global WebRTC objects|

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
````
  
## How to Contribute

If you find any problem when using react-native-webrtc, submit an [Issue](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-webrtc/issues)or a[PR](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-webrtc/pulls).
  
## License

This project is based on [MIT License](https://github.com/react-native-webrtc/react-native-webrtc/blob/master/LICENSE). Feel free to enjoy and contribute to the open source community.
