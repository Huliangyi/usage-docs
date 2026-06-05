> Template version: v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-audio</code> </h1>
</p>

This project is based on [react-native-audio](https://github.com/jsierles/react-native-audio).

This third-party library has been migrated to Gitcode and is now available for direct download from npm, the new package name is: `@react-native-ohos/react-native-audio`, The version correspondence details are as follows:

| Name | Version | Release Information | Supported RN Version | Supported Autolink | Compile API Version | Community Baseline Version | npm Address     |
| --------------| -------------- | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-audio | ~ 4.4.0    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-audio/releases) | 0.82.* | Yes | API12+ | 4.2.2 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-audio) | 
| @react-native-ohos/react-native-audio | ~ 4.3.0    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-audio/releases) | 0.77.* | No | API12+ | 4.2.2 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-audio) | 
| @react-native-ohos/react-native-audio | ~ 4.2.4    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-audio/releases) | 0.72.* | Yes | API12+ | 4.2.2 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-audio) | 
| @react-native-oh-tpl/react-native-audio | <= 4.3.1-0.1.0@deprecated | [Github Releases(deprecated)](https://github.com/react-native-oh-library/react-native-audio/releases) | 0.72.* | No | API12+ | 4.3.0 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-audio) | 

## 1. Installation and Usage

Go to the project directory and execute the following instruction:

<!-- tabs:start -->

#### **npm**

```bash
npm install @react-native-ohos/react-native-audio
```

#### **yarn**

```bash
yarn add @react-native-ohos/react-native-audio
```

<!-- tabs:end -->

The following code shows the basic use scenario of the repository:

> [!WARNING] The name of the imported repository remains unchanged.

```js
import React, { useState, useEffect } from 'react';
import { SafeAreaView, StatusBar, Text, Button, TextInput, View, Switch, StyleSheet, TouchableOpacity } from 'react-native';
import { AudioRecorder, AudioUtils } from 'react-native-audio';

type FileType = {
    [key: string]: any,
    base64: string;
    duration: number;
    status: string;
    audioFileSize: number;
    audioFileURL: string;
}

interface ProgressDataType {
  currentTime: number,
}

interface FinishedDataType {
  duration: number,
  status: string,
  audioFileSize: number,
  audioFileURL: string,
  base64: string,
}

export default () => {
    const [second, setSecond] = useState<number>(0);
    const [file, setFile] = useState<FileType>();

    const initAudio = async () => {

        // request microphone permission
        await AudioRecorder.requestAuthorization()

        // you can check permission at any time
        await AudioRecorder.checkAuthorizationStatus();

        // Initialize recording parameters
        await AudioRecorder.prepareRecordingAtPath(
            `${AudioUtils.FilesDirectoryPath}/audio_demo.m4a`,
            {
                SampleRate: 48000,
                Channels: 2,
                AudioQuality: 'High',//only ios
                AudioEncoding: 'aac',
                AudioEncodingBitRate: 100000,
                AudioSource: 1,
                OutputFormat: 'm4a',
                MeteringEnabled: false,//only ios
                MeasurementMode: false,//only ios
                IncludeBase64: true
            })
        AudioRecorder.onProgress = (data: ProgressDataType) => {
            setSecond(data.currentTime);
        }
        AudioRecorder.onFinished = (data: FinishedDataType) => {
            const { duration, status, audioFileSize, audioFileURL } = data
            let str = data.base64.slice(0, 20);
            setFile({ base64: str + '...', duration, status, audioFileSize, audioFileURL })
        }
    }
    const resetRecording = () => {
        setFile({
            base64: "",
            duration: 0,
            status: "",
            audioFileSize: 0,
            audioFileURL: ""
        })
        setSecond(0)
        initAudio()
    }
    const renderFileLinesComp = () => {
        if (!file?.base64) return false
        return Object.keys(file).map(name => (
            <View key={name} style={{ display: 'flex', flexDirection: 'row', justifyContent: 'space-between', alignItems: 'center', marginTop: 10 }}>
                <Text style={{ fontSize: 12 }}>{name}:</Text>
                <Text >{`${file[name]}`}</Text>
            </View>))
    }

    useEffect(() => {
        initAudio()
        return () => { }
    }, [])

    return (
        <SafeAreaView>
            <View style={{ marginTop: 10, borderColor: '#aaa', borderWidth: 1, padding: 10 }}>
                <View>
                    <Text>{`currentTime: ${parseInt(`${second}`)}`}</Text>
                </View>
            </View>
            <View style={{ marginTop: 10, display: 'flex', flexDirection: 'row', justifyContent: 'space-between', alignItems: 'center' }}>
                <View style={{ width: 80 }}>
                    <Button
                        title="start"
                        onPress={async () => {
                            await AudioRecorder.startRecording();
                        }}
                    />
                </View>
                <View style={{ width: 80 }}>
                    <Button
                        title="pause"
                        onPress={async () => {
                            await AudioRecorder.pauseRecording();
                        }}
                    />
                </View>
                <View style={{ width: 80 }}>
                    <Button
                        title="resume"
                        onPress={async () => {
                            await AudioRecorder.resumeRecording();
                        }}
                    />
                </View>
                <View style={{ width: 80 }}>
                    <Button
                        title="stop"
                        onPress={async () => {
                            await AudioRecorder.stopRecording();
                            !AudioRecorder.onFinished && resetRecording()
                        }}
                    />
                </View>
            </View>

            {!!file?.base64 && <View style={{ marginTop: 10, borderColor: '#aaa', borderWidth: 1, padding: 10 }}>
                <View style={{ marginTop: 10, display: 'flex', flexDirection: 'row', justifyContent: 'space-between', alignItems: 'center' }}>
                    <Text>Recording File:</Text>
                    <Text style={{ fontSize: 12 }}>{`audio_demo.m4a`}</Text>
                </View>
                {renderFileLinesComp()}
                <View style={{ marginTop: 10, display: 'flex', flexDirection: 'row', justifyContent: 'space-between', alignItems: 'center' }}>
                    <View style={{ width: 160 }}>
                        <Button
                            title="reset"
                            onPress={resetRecording}
                        />
                    </View>
                </View>
            </View>}

        </SafeAreaView >
    )
}
```

## 2. Manual Link

|                                      | Supported Autolink | Supported RN Version |
|--------------------------------------|--------------------|----------------------|
| ~4.4.0                               |  Yes               |  0.82                |
| ~4.3.0                               |  No                |  0.77                |
| ~4.2.4                               |  Yes               |  0.72                |
| <= 4.3.1-0.1.0@deprecated            |  No                |  0.72                |

Projects using AutoLink need to be configured according to this document, AutoLink framework guide.：https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

If the version you are using supports Autolink and the project has integrated Autolink, you can skip the ManualLink configuration.

<details>
  <summary>ManualLink: This step provides guidance for manually configuring native dependencies.</summary>

Open the `harmony` directory of the HarmonyOS project in DevEco Studio.

### 2.1 Overrides RN SDK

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

### 2.2 Introducing Native Code

Currently, two methods are available:

- Use the HAR file.
- Directly link to the source code.

Method 1 (recommended): Use the HAR file.

> [!TIP] The HAR file is stored in the `harmony` directory in the installation path of the third-party library.

Open `entry/oh-package.json5` file and add the following dependencies:

```json
"dependencies": {
    "@react-native-ohos/react-native-audio": "file:../../node_modules/@react-native-ohos/react-native-audio/harmony/audio.har"
  }
```

Click the `sync` button in the upper right corner.

Alternatively, run the following instruction on the terminal:

```bash
cd entry
ohpm install
```

Method 2: Directly link to the source code.

> [!TIP] For details, see [Directly Linking Source Code](/link-source-code.md).

### 2.3 Configuring CMakeLists and Introducing AudioPackage

> If you are using version <= 4.3.1-0.1.0, please skip this chapter.

Open `entry/src/main/cpp/CMakeLists.txt` and add the following code:

```diff
+ set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")

# RNOH_BEGIN: manual_package_linking_1
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-audio/src/main/cpp" ./audio)
# RNOH_END: manual_package_linking_1

# RNOH_BEGIN: manual_package_linking_2
+ target_link_libraries(rnoh_app PUBLIC rnoh_audio)
# RNOH_END: manual_package_linking_2
```

Open `entry/src/main/cpp/PackageProvider.cpp` and add the following code:

```diff
#include "RNOH/PackageProvider.h"
#include "generated/RNOHGeneratedPackage.h"
+ #include "AudioPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
        std::make_shared<RNOHGeneratedPackage>(ctx),
+       std::make_shared<AudioPackage>(ctx)
    };
}
```

### 2.4 Introducing AudioPackage to ArkTS

Open the `entry/src/main/ets/RNPackagesFactory.ts` file and add the following code:

```diff
  ...
+ import {AudioPackage} from '@react-native-ohos/react-native-audio/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
+   new AudioPackage(ctx)
  ];
}
```
</details>

### 2.5 Running

Click the `sync` button in the upper right corner.

Alternatively, run the following instruction on the terminal:

```bash
cd entry
ohpm install
```

Then build and run the code.

## 3. Constraints

### 3.1 Compatibility

This document is verified based on the following versions:

1. RNOH: 0.72.96; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
2. RNOH: 0.72.33; SDK: HarmonyOS NEXT B1; IDE: DevEco Studio: 5.0.3.900; ROM: Next.0.0.71;
3. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
4. RNOH: 0.82.7; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

## 4. Event Callbacks

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

| Name | Description | Type | Required | Platform | HarmonyOS Support  |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| onProgress | Recording progress callback function, receives { currentTime: number } | function | no | Android/IOS | yes |
| onFinished | Recording finished callback function, receives { base64(only available when IncludeBase64 is true), duration, status, audioFileURL, audioFileSize } | function | no | Android/IOS | yes |

## 5. APIs

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

| Name | Description | Type | Required | Platform | HarmonyOS Support  |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| requestAuthorization | Request microphone permission | function  | no | Android/IOS | yes |
| checkAuthorizationStatus | Check authorization status | function | no | Android/IOS | yes |
| prepareRecordingAtPath | Initialize recording instance parameters | function | no | Android/IOS | yes |
| startRecording | Start recording | function | no | Android/IOS | yes |
| pauseRecording | Pause recording | function | no | Android/IOS | yes |
| resumeRecording | Resume recording | function | no | Android/IOS | yes |
| stopRecording | Stop recording | function | no | Android/IOS | yes |
| removeListeners | Remove recording progress and recording completion event subscriptions; remove the native-to-JS event bridge subscriptions. stopRecording automatically calls removeListeners, so developers usually do not need to call it manually unless they want to clear listeners during recording. | function | no | Android/IOS | yes |
| clearCallback | Clear onProgress and onFinished callback functions, removing JS-side callback references. stopRecording automatically calls clearCallback, so developers usually do not need to call it manually unless they want to clear callbacks during recording. | function | no | HarmonyOS | yes |
| getAllPath | Get storage paths, returning a PathMap object containing three properties: { FilesDirectoryPath: string, CacheDirectoryPath: string, TempsDirectoryPath: string }. getAllPath is the method to retrieve storage paths on the HarmonyOS platform, and its return values correspond to the path properties in AudioUtils. | function | no | HarmonyOS | yes |

## 6. Known Issues

## 7. Others

## 8. License

This project is licensed under [MIT License](https://gitcode.com/openharmony-sig/rntpc_react-native-audio/blob/master/LICENSE).