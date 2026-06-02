# <center>react-native-webrtc</center>

This project is based on [react-native-webrtc](https://github.com/react-native-webrtc/react-native-webrtc).

Please check the release information of the corresponding version at the third-party library's Releases page:

| Name | Version | Release Information | Supported RN Version | Supported Autolink | Compile API Version | Community Baseline Version | npm Address |
| - | - | - | - | - | - | - | - |
| @react-native-ohos/react-native-webrtc | ~ 124.0.8 | [Gitcode Releases](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-webrtc/releases) | 0.72/0.77/0.82 | partially(0.72/0.82) | API12+ | 124.0.7 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-webrtc) |

## Introduction

react-native-webrtc is a WebRTC module for React Native, supporting video/audio/data channels, instant scaling, and maximum bitrate setting.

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

| Repository Version | Supported Autolink | Supported RN Version |
| - | - | - |
| ~ 124.0.8 | partially(0.72/0.82) | 0.72/0.77/0.82 |

Projects using AutoLink need to be configured according to this document, AutoLink framework guide: https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

If the version you use supports Autolink and the project has been connected to Autolink, skip the ManualLink configuration.
<details>
  <summary>ManualLink: this step is a guide to manually configure native dependencies.</summary>

First, you need to open the HarmonyOS project `harmony` in the project using DevEco Studio.

### 1. Overrides RN SDK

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

### 2. Import native code

There are currently two methods:

- Import via har package;
- Directly link source code.

Method 1: Import via har package (Recommended)

> [!TIP] The har package is located in the `harmony` folder of the third-party library installation path.

Open `entry/oh-package.json5` and add the following dependencies:

```json
"dependencies": {
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony",
    "@react-native-ohos/react-native-webrtc": "file:../../node_modules/@react-native-ohos/react-native-webrtc/harmony/webrtc.har"
}
```

Click the `sync` button in the upper right corner.

Or execute in the terminal:

```bash
cd entry
ohpm install
```

Method 2: Directly link source code

> [!TIP] To use directly linking source code, please refer to [Direct Source Code Linking Guide](/zh-cn/link-source-code.md)

### 3. Configure CMakeLists and import WebRTCPackage

Open `entry/src/main/cpp/CMakeLists.txt` and add:

```diff
project(rnapp)
cmake_minimum_required(VERSION 3.4.1)
set(RNOH_APP_DIR "${CMAKE_CURRENT_SOURCE_DIR}")
+ set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")
set(RNOH_CPP_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../../../../../../react-native-harmony/harmony/cpp")

# RNOH_BEGIN: manual_package_linking_1
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-webrtc/src/main/ets/cpp" ./webrtc)
# RNOH_END: manual_package_linking_1

# RNOH_BEGIN: manual_package_linking_2
+ target_link_libraries(rnoh_app PUBLIC rnoh_webrtc)
# RNOH_END: manual_package_linking_2
```

Open `entry/src/main/cpp/PackageProvider.cpp` and add:

```diff
#include "RNOH/PackageProvider.h"
#include "generated/RNOHGeneratedPackage.h"
+ #include "WebRTCPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
      std::make_shared<SamplePackage>(ctx),
+     std::make_shared<WebRTCPackage>(ctx)
    };
}
```

### 4. Introducing RTCVideoView Component to ArkTS
Find `function buildCustomRNComponent()`, which is usually located in `entry/src/main/ets/pages/index.ets` or `entry/src/main/ets/rn/LoadBundle.ets`, and add the following code:

```diff
  ...
+ import { RTCVideoView } from '@react-native-ohos/react-native-webrtc';

@Builder
export function buildCustomRNComponent(ctx: ComponentBuilderContext) {
  ...
+ if (ctx.componentName === RTCVideoView.NAME) {
+   RTCVideoView({
+     ctx: ctx.rnComponentContext,
+     tag: ctx.tag
+   })
+ }
...
}
...
```

### 5. Import WebRTCPackage on the ArkTs side

Open `entry/src/main/ets/RNPackagesFactory.ets` and add:

```diff
import type {RNPackageContext, RNPackage} from '@rnoh/react-native-openharmony/ts';
+ import { WebRTCPackage } from '@react-native-ohos/react-native-webrtc';

export function createRNPackages(ctx: RNPackageContext): RNOHPackage[] {
  return [
+   new WebRTCPackage(ctx),
  ];
}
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
5. RNOH: 0.82.1; SDK: HarmonyOS API Version 21 Release SDK; IDE: DevEco Studio 6.0.1.260; ROM: 6.0.0.130;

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
                setRequestResult(`${name}: denied，Have navigated to system settings. Please grant permissions and then try again.`);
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
                        <Button title="Request for camera" onPress={handleRequestCamera} />
                        <Button title="Request a microphone" onPress={handleRequestMic} />
                    </View>
                    <Text style={styles.resultText}>{requestResult || 'true = authorized, false = rejected'}</Text>
                </TestCase>

                <TestCase title="query">
                    <View style={{ flexDirection: 'row', gap: 8 }}>
                        <Button title="Query the camera" onPress={handleQueryCamera} />
                        <Button title="Search for microphone" onPress={handleQueryMic} />
                    </View>
                    <Text style={styles.resultText}>{queryResult || 'granted = authorized | prompt = not requested | denied = rejected'}</Text>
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
|  ondevicechange   |   `(event: Event) => void`     | `undefined` | Yes | iOS, Android |          Yes          |Device change event|

### MediaStream

| Name         | Parameter Type                 |       Default Value        |Required  | Platform  | OpenHarmony Platform Support |Description|
|--------------------|---------------------------------|----------|------|--------------|--------------------|--------------------|
|  id   |   `string`     | / | Yes | iOS, Android |          Yes          |	MediaStream unique identifier|
|  active   |   `boolean`    | `false` | Yes | iOS, Android |          Yes          |Whether the MediaStream is active|
|  onaddtrack   |   `(event: MediaStreamTrackEvent) => void`     | `undefined` | Yes | iOS, Android |          Yes          |Add track event|
|  onremovetrack   |   `(event: MediaStreamTrackEvent) => void`     | `undefined` | Yes | iOS, Android |          Yes          |Remove track event|

### MediaStreamTrack

| Name         | Parameter Type   |      Default Value        | Required  | Platform  | OpenHarmony Platform Support |Description|
|--------------------|---------------------------------|----------|------|--------------|--------------------|--------------------|
|       id     | `string` |   /  |  No  | iOS, Android |         Yes        | MediaStream track unique identifier |
|      kind     | `audio`\| `video` |   /   |  No  | iOS, Android |         Yes        | Track kind |
|   label  |      `string`        | `""` |  No  | iOS，Android |         Yes        | Track label |
|       remote       |     `boolean`      | / |  No  | iOS, Android |         Yes        | Whether the track is remote |
| enabled |    `boolean`     |  /    |  No  | iOS, Android |         Yes        | Track enabled |
| muted  |    `boolean`      |  `false`   |  No  | iOS, Android |         Yes        | Whether the track is muted |
|     readyState    | `live` \| `ended` | / |No  | iOS, Android |         Yes        | Track state |
|   onended   | `(event: Event) => void` | `undefined` | No  | iOS, Android |         No        | Track end event |
|       onmute        | `(event: Event) => void` | `undefined` |No  | iOS, Android |         No        | Mute event |
|           onunmute          | `(event: Event) => void` |   `undefined`   |  No  | iOS, Android |         No        | Unmute event |

### RTCDataChannel

| Name         | Parameter Type   |      Default Value        | Required  | Platform  | OpenHarmony Platform Support |Description|
|--------------------|---------------------------------|----------|------|--------------|--------------------|--------------------|
|       label     | `string` |   `""`   |  No  | iOS, Android |         Yes        |Data channel label|
|      id     | `number` |   `null`   |  No  | iOS, Android |         Yes        |Data channel ID|
|   readyState  |      `connecting` \| `open` \| `closing` \| `closed`        | `connecting` |  No  | iOS，Android |         Yes        |Channel ready state|
|       bufferedAmount       |     `number`      | `0` |  No  | iOS, Android |         Yes        |Buffered amount of data|
| bufferedAmountLowThreshold |    `number`     |  `0`   |  No  | iOS, Android |         Yes        |Buffered amount low threshold|
| binaryType  |    `arraybuffer`      |  `arraybuffer`   |  No  | iOS, Android |         Yes        |Binary type (fixed as arraybuffer)|
|     ordered    | `boolean` |  true  |  No  |iOS, Android |         Yes        | Whether ordered transmission |
|   maxPacketLifeTime   | `number` \| `undefined` | `undefined` | No  | iOS, Android |         No        |Maximum packet lifetime|
|       maxRetransmits        | `number` \| `undefined` | `undefined` |No  | iOS, Android |         No        |Maximum retransmits|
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
|        signalingState      |      `RTCSignalingState`        | 'stable' |  No  | iOS，Android |         Yes        | Signaling state |
|      iceGatheringState     |     `RTCIceGatheringState`      | 'new' |  No  | iOS, Android |         Yes        | ICE gathering state |
|        connectionState     |    `RTCPeerConnectionState`     | 'new' |  No  | iOS, Android |         Yes        | Connection state |
|      iceConnectionState    |    `RTCIceConnectionState`      | 'new' |  No  | iOS, Android |         Yes        | ICE connection state |
|       localDescription     | `RTCSessionDescription \| null` |   `null`   |  No  | iOS, Android |         Yes        |Local SDP|
|      remoteDescription     | `RTCSessionDescription \| null` |   `null`   |  No  | iOS, Android |         Yes        |Remote SDP|
|   onconnectionstatechange  |      `RTCSignalingState`        | `undefined` |  No  | iOS，Android |         Yes        |Connection state change event|
|       onicecandidate       |     `(event: Event) => void`      | `undefined` |  No  | iOS, Android |         Yes        |ICE candidate event|
| oniceconnectionstatechange |    `(event: Event) => void`     |  `undefined`   |  No  | iOS, Android |         Yes        |ICE connection state change event|
| onicegatheringstatechange  |    `(event: Event) => void`      |  `undefined`   |  No  | iOS, Android |         Yes        |ICE gathering state change event|
|     onnegotiationneeded    | `(event: Event) => void` | `undefined` |No  | iOS, Android |         Yes        |Negotiation needed event|
|   onsignalingstatechange   | `(event: Event) => void` |  `undefined`|No  | iOS, Android |         Yes        |Signaling state change event|
|       ondatachannel        | `(event: RTCDataChannelEvent) => void`| `undefined`|  No  | iOS, Android |         Yes        |Data channel event|
|           ontrack          | `(event: RTCTrackEvent) => void` |   `undefined`   |  No  | iOS, Android |         Yes        |Track event|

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
|  mid   | `string` \| `null` | `null` | No | iOS, Android |          Yes          |Media ID (mid)|
| sender | `RTCRtpSender` |    /   | Yes  | iOS, Android |          Yes          |Associated sender|
| receiver | `RTCRtpReceiver` |    /   | Yes  | iOS, Android |          Yes          |Associated receiver|
| direction | `sendrecv` \| `sendonly` \| `recvonly` \| `inactive` |    /   | Yes  | iOS, Android |          Yes          |Transceiver direction (read/write)|
| currentDirection | `string` \| `null` |    `null`   | No  | iOS, Android |          Yes          |Current direction|
| stopped | `boolean` |    /   | Yes  | iOS, Android |          Yes          | Whether stopped |

### RTCSessionDescription

| Name         | Parameter Type   |      Default Value        | Required  | Platform  | OpenHarmony Platform Support |Description|
|--------------------|---------------------------------|----------|------|--------------|--------------------|--------------------|
|  type   | `string` \| `null` | `null` | Yes | iOS, Android |          Yes          | SDP type (offer/answer/pranswer/rollback)|
| sdp | `string` |    `''`   | No  | iOS, Android |          Yes          |SDP content|

### RTCIOSPIPOptions

| Name               | Parameter Type                    | Default Value      | Required    | Platform   | OpenHarmony Platform Support  | Description                                                        |
|--------------------|-----------------------------------|--------------------|-------------|------------|-------------------------------|--------------------------------------------------------------------|
| enabled            | `boolean`                         | `true`             | No          | iOS        | Yes                            | Whether PIP can be launched from this view                         |
| preferredSize      | `{ width: Int32; height: Int32 }` | -                  | No          | iOS        | Yes                            | The preferred size of the PIP window(Width and height only determine the aspect ratio; the actual dimensions are calculated by the system based on the current size combined with this aspect ratio)                             |
| startAutomatically | `boolean`                         | `true`             | No          | iOS        | Yes                            | Auto start PIP when app switches to background with inline content |
| stopAutomatically  | `boolean`                         | `true`             | No          | iOS        | Yes                            | Auto stop PIP when app returns to foreground                       |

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

- Some interfaces of the original library do not have corresponding properties and interface handling logic in OpenHarmony: [issue#5](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-webrtc/issues/5)

## Other

ScreenCapturePickerView is a dedicated iOS component. For OpenHarmony and Android, the implementation logic is the same and this component is not necessary.
  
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
