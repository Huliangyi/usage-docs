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

|                                      | Supported Autolink  | Supported RN Version |
|--------------------------------------|-----------------|------------|
| ~ 124.0.8                            |       No        |  0.72/0.77 |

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

1. RNOH：0.72.101; SDK：HarmonyOS 6.0.2.57 (API Version 22); IDE：DevEco Studio 6.0.1.112; ROM：5.1.1.45;
2. RNOH：0.72.101; SDK：HarmonyOS 6.0.2.57 (API Version 22); IDE：DevEco Studio 6.0.1.112; ROM：5.0.0.102;
3. RNOH：0.77.18; SDK：HarmonyOS 6.0.2.57 (API Version 22); IDE：DevEco Studio 6.0.1.112; ROM：5.1.1.45;
4. RNOH：0.77.18; SDK：HarmonyOS 6.0.2.57 (API Version 22); IDE：DevEco Studio 6.0.1.112; ROM：5.0.0.102;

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

## Available APIs

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the OpenHarmony platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

### Components

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the OpenHarmony platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

### RTCView
| Name         | Parameter Type                 | Required  | Platform  | OpenHarmony Platform Support | Description          |
|--------------------|------------------------------------------|--- --|------|-------------------|------------------------|
|      streamURL     |              `string`                    |  no  | all  |        yes        |    URL of the media stream to display    |
|        mirror      |              `boolean`                   |  no  | all  |        yes        |     Whether to display in mirror mode        |
|       objectFit    |          `'contain' \| 'cover'`          |  no  | all  |        yes        |     Video fill mode        |
|        zOrder      |               `number`                   |  no  | all  |        yes        |     Video z-index order   |
|        iosPIP      |           `RTCIOSPIPOptions`             |  no  | all  |        yes        |     Picture-in-Picture (PiP) configuration options      |
| onDimensionsChange | `(event: DimensionsChangeEvent) => void` |  no  | all  |        yes        | Callback triggered when video dimensions change |

### RTCPIPView
Encapsulated Picture-in-Picture Component Based on RTCView, Supporting Custom Placeholder Views for the Original Position After Picture-in-Picture Is Enabled

| Name         | Parameter Type                 | Required  | Platform  | OpenHarmony Platform Support | Description          |
| iosPIP.fallbackView | `Component` |  no  | all  |        yes        | Placeholder view for the original position after Picture-in-Picture (PiP) is activated |


## Properties

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the OpenHarmony platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

### PeerConnection Connection Management

| Name         | Parameter Type                 | Required  | Platform  | OpenHarmony Platform Support |
|--------------------|---------------------------------|----------|------|--------------|--------------------|
|   signalingState   |      `RTCSignalingState`        | 'stable' |  No  | iOS，Android |         Yes        |
| iceGatheringState  |     `RTCIceGatheringState`      | 'stable' |  No  | iOS, Android |         Yes        |
|  connectionState   |    `RTCPeerConnectionState`     |  'new'   |  No  | iOS, Android |         Yes        |
| iceConnectionState |    `RTCIceConnectionState`      |  'new'   |  No  | iOS, Android |         Yes        |
|  localDescription  | `RTCSessionDescription \| null` |   null   |  No  | iOS, Android |         Yes        |
|  remoteDescription | `RTCSessionDescription \| null` |   null   |  No  | iOS, Android |         Yes        |

### Receiver
| Name | Description                    | Type                       | Required | Platform    | HarmonyOS Support |
|------|-------------------------------|----------------------------|----------|-------------|-------------------|
| id   | Unique identifier of receiver | `string`                   | no       | iOS/Android | yes               |
| track| Remote media track associated with receiver | `MediaStreamTrack | null` | no       | iOS/Android | yes               |

### Sender
| Name  | Description                              | Type                      | Required | Platform    | HarmonyOS Support |
| ----- | ---------------------------------------- | ------------------------- | -------- | ----------- | ----------------- |
| id    | Unique identifier of sender              | `string`                  | no       | iOS/Android | yes               |
| track | Local media track associated with sender | `MediaStreamTrack \| null` | no       | iOS/Android | yes               |

### Transceiver
| Name              | Description         | Type                           | Required | Platform    | HarmonyOS Support |
| ----------------- | ------------------- | ------------------------------ | -------- | ----------- | ----------------- |
| stop              | Stop transceiver    | `void`                         | no       | iOS/Android | yes               |
| setCodecPreferences| Set codec preferences | `void`                      | no       | iOS/Android | yes               |
| direction         | Set transmission direction | `RTCRtpTransceiverDirection` | no       | iOS/Android | yes               |

### Receiver
| Name              | Description         | Type                           | Required | Platform    | HarmonyOS Support |
| ----------------- | ------------------- | ------------------------------ | -------- | ----------- | ----------------- |
| getCapabilities   | Get receiver capabilities | `RTCRtpCapabilities`      | no       | iOS/Android | yes               |
| getStats          | Get receive statistics | `Promise<RTCStatsReport>`    | no       | iOS/Android | yes               |
| getParameters     | Get receive parameters | `RTCRtpReceiveParameters`   | no       | iOS/Android | yes               |

### Sender
| Name              | Description         | Type                           | Required | Platform    | HarmonyOS Support |
| ----------------- | ------------------- | ------------------------------ | -------- | ----------- | ----------------- |
| replaceTrack      | Replace sending track | `Promise<void>`               | no       | iOS/Android | yes               |
| getCapabilities   | Get sender capabilities | `RTCRtpCapabilities`       | no       | iOS/Android | yes               |
| setParameters     | Set sending parameters | `Promise<void>`              | no       | iOS/Android | yes               |
| getStats          | Get sending statistics | `Promise<RTCStatsReport>`   | no       | iOS/Android | yes               |
| getParameters     | Get sending parameters | `RTCRtpSendParameters`      | no       | iOS/Android | yes               |

### AudioSession Audio Session
| Name                    | Description         | Type | Required | Platform | HarmonyOS Support |
| ----------------------- | ------------------- | ---- | -------- | -------- | ----------------- |
| audioSessionDidActivate | Audio session activated | `void` | no | iOS      | no                |
| audioSessionDidDeactivate | Audio session deactivated | `void` | no | iOS    | no                |

### MediaStream Media Stream
| Name      | Description         | Type   | Required | Platform    | HarmonyOS Support |
| --------- | ------------------- | ------ | -------- | ----------- | ----------------- |
| addTrack  | Add stream track    | `void` | no       | iOS/Android | yes               |
| removeTrack | Remove stream track | `void` | no       | iOS/Android | yes               |
| release   | Release media stream | `void` | no       | iOS/Android | yes               |

### MediaStreamTrack Track
| Name            | Description              | Type              | Required | Platform    | HarmonyOS Support |
| --------------- | ------------------------ | ----------------- | -------- | ----------- | ----------------- |
| enabled         | Set track enabled state  | `boolean`         | no       | iOS/Android | yes               |
| applyConstraints| Apply track constraints  | `Promise<void>`   | no       | iOS/Android | no                |
| release         | Release track instance   | `void`            | no       | iOS/Android | yes               |
| setVolume       | Set track volume         | `void`            | no       | iOS/Android | yes               |
| setVideoEffects | Set video effects        | `void`            | no       | iOS/Android | no                |
| switchCamera    | Switch camera            | `void`            | no       | iOS/Android | no                |

### DataChannel Data Channel
| Name | Description         | Type | Required | Platform    | HarmonyOS Support |
|------|--------------------|------|----------|-------------|-------------------|
| send | Send data message   | `void` | no | iOS/Android | yes               |
| close| Close data channel  | `void` | no | iOS/Android | yes               |

### Permission Management
| Name    | Description      | Type             | Required | Platform    | HarmonyOS Support |
|---------|------------------|------------------|----------|-------------|-------------------|
| query   | Query permission status | `Promise<string>` | no | iOS/Android | yes               |
| request | Request permission | `Promise<boolean>` | no | iOS/Android | yes               |

### Picture-in-Picture
| Name       | Description         | Type | Required | Platform | HarmonyOS Support |
|------------|---------------------|------|----------|----------|-------------------|
| startIOSPIP| Start picture-in-picture | `void` | no | iOS      | yes               |
| stopIOSPIP | Stop picture-in-picture  | `void` | no | iOS      | yes               |

### API

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the OpenHarmony platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

### MediaDevices Media Devices
| Name           | Description              | Type                             | Required | Platform    | HarmonyOS Support |
| -------------- | ------------------------ | -------------------------------- | -------- | ----------- | ----------------- |
| enumerateDevices | Enumerate media devices  | `Promise<MediaDeviceInfo[]>`     | no       | iOS/Android | yes               |
| getDisplayMedia| Get screen sharing stream| `Promise<MediaStream>`           | no       | iOS/Android | yes               |
| getUserMedia   | Get audio/video capture stream | `Promise<MediaStream>`       | no       | iOS/Android | yes               |

### PeerConnection Connection Management
| Name              | Description           | Type                                | Required | Platform    | HarmonyOS Support |
| ----------------- | --------------------- | ----------------------------------- | -------- | ----------- | ----------------- |
| createOffer       | Create offer (SDP)    | `Promise<RTCSessionDescriptionInit>`| no       | iOS/Android | yes               |
| createAnswer      | Create answer (SDP)   | `Promise<RTCSessionDescriptionInit>`| no       | iOS/Android | yes               |
| setLocalDescription| Set local description| `Promise<void>`                     | no       | iOS/Android | yes               |
| setRemoteDescription| Set remote description| `Promise<void>`                    | no       | iOS/Android | yes               |
| addIceCandidate   | Add ICE candidate address | `Promise<void>`                   | no       | iOS/Android | yes               |
| restartIce        | Restart ICE process   | `void`                              | no       | iOS/Android | yes               |
| addTrack          | Add track             | `RTCRtpSender`                      | no       | iOS/Android | yes               |
| removeTrack       | Remove track          | `void`                              | no       | iOS/Android | yes               |
| addTransceiver    | Add transceiver       | `RTCRtpTransceiver`                 | no       | iOS/Android | yes               |
| createDataChannel | Create data channel   | `RTCDataChannel`                    | no       | iOS/Android | yes               |
| getStats          | Get statistics        | `Promise<RTCStatsReport>`           | no       | iOS/Android | yes               |
| setConfiguration  | Change connection configuration | `void`                        | no       | iOS/Android | yes               |
| close             | Close connection      | `void`                              | no       | iOS/Android | yes               |
| getTransceivers   | Get transceiver list  | `RTCRtpTransceiver[]`               | no       | iOS/Android | yes               |
| getSenders        | Get sender list       | `RTCRtpSender[]`                    | no       | iOS/Android | yes               |
| getReceivers      | Get receiver list     | `RTCRtpReceiver[]`                  | no       | iOS/Android | yes               |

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
