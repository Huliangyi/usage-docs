> Template version: v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-send-intent</code> </h1>
</p>

This project is based on [react-native-send-intent](https://github.com/lucasferreira/react-native-send-intent).

This third-party library has been migrated to Gitcode and is now available for direct download from npm, the new package name is: `@react-native-ohos/react-native-send-intent`, The version correspondence details are as follows:

| Name                                           | Version                   | Release Information                                                                                          | Supported RN Version | Supported Autolink | Compile API Version | Community Baseline Version | npm Address                                                                                 |
| ---------------------------------------------- | ------------------------- | ------------------------------------------------------------------------------------------------------------ | -------------------- |--------------------| ------------------- | -------------------------- | ------------------------------------------------------------------------------------------- |
| @react-native-ohos/react-native-send-intent   | ~ 1.5.0                  | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-send-intent/releases)      | 0.82.* | Yes                | API12+  | 1.3.0  | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-send-intent)   |
| @react-native-ohos/react-native-send-intent   | ~ 1.4.0                  | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-send-intent/releases)      | 0.77.* | No                 | API12+  | 1.3.0  | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-send-intent)   |
| @react-native-ohos/react-native-send-intent   | ~ 1.3.1                  | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-send-intent/releases)      | 0.72.* | Yes                | API12+  | 1.3.0  | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-send-intent)   |
| @react-native-oh-tpl-native-send-intent | <=1.3.0-0.0.5@deprecated | [Github Releases（已弃用）](https://github.com/react-native-oh-library/react-native-send-intent/releases) | 0.72.* | No                  | API12+  | 1.3.0 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-send-intent) |

## 1. Installation and Usage

Go to the project directory and execute the following instruction:

<!-- tabs:start -->

#### **npm**

```bash
npm install @react-native-ohos/react-native-send-intent
```

#### **yarn**

```bash
yarn add @react-native-ohos/react-native-send-intent
```

<!-- tabs:end -->

The following code shows the basic use scenario of the repository:

> \[!WARNING] The name of the imported repository remains unchanged.

```tsx
import React, { useState, useEffect } from 'react';
import {Button, Text} from 'react-native';
import NativeSendIntent from 'react-native-send-intent'

function SendIntent() {

    return (
        <>
            <>
                <Text style={{ color: "red" }}>NativeSendIntent.sendPhoneDial</Text>
                <Button
                    onPress={() => {
                        NativeSendIntent.sendPhoneDial('10086', false);
                    }}
                    title=""
                    color="#841584"
                />
            </>
            <>
                <Text style={{ color: "red" }}>NativeSendIntent.sendSms</Text>
                <Button
                    onPress={() => {
                        NativeSendIntent.sendSms('100010', 'text SMS');
                    }}
                    title=""
                    color="#DC143C"
                />
            </>
            <>
                <Text style={{ color: "red" }}>NativeSendIntent.openCalendar</Text>
                <Button
                    onPress={() => {
                        NativeSendIntent.openCalendar();
                    }}
                    title=""
                    color="#D2691E"
                />
            </>
            <>
                <Text style={{ color: "red" }}>NativeSendIntent.sendMail</Text>
                <Button
                    onPress={() => {
                        NativeSendIntent.sendMail('someone@example.com', 'This%20is%20the%20subject', 'This%20is%20the%20body');
                    }}
                    title=""
                    color="#B8860B"
                />
            </>
            <>
                <Text style={{ color: "red" }}>NativeSendIntent.openMaps</Text>
                <Button
                    onPress={() => {
                        NativeSendIntent.openMaps('武昌火车站');
                    }}
                    title=""
                    color="#FF0000"
                />
            </>
            <>
                <Text style={{ color: "red" }}>NativeSendIntent.openCamera</Text>
                <Button
                    onPress={() => {
                        NativeSendIntent.openCamera();
                    }}
                    title=""
                    color="#FF1493"
                />
            </>
            <>
                <Text style={{ color: "red" }}>NativeSendIntent.openSettings</Text>
                <Button
                    onPress={() => {
                        NativeSendIntent.openSettings('bluetooth_entry');
                    }}
                    title=""
                    color="#8B4513"
                />
            </>
            <>
                <Text style={{ color: "red" }}>NativeSendIntent.gotoHomeScreen</Text>
                <Button
                    onPress={() => {
                        NativeSendIntent.gotoHomeScreen();
                    }}
                    title=""
                    color="#006400"
                />
            </>
        </>
    );
};
export default SendIntent;
```

## 2. Manual Link

| <br />                     | Supported Autolink | Supported RN Version |
| -------------------------- | ------------------ | -------------------- |
| ~ 1.5.0                   | Yes      | 0.82   |
| ~ 1.4.0                   | No       | 0.77   |
| ~ 1.3.1                   | Yes      | 0.72   |
| <=1.3.0-0.0.5@deprecated    | No       | 0.72   |

Projects using AutoLink need to be configured according to this document, AutoLink framework guide: <https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md>

If the version you are using supports Autolink and the project has integrated Autolink, you can skip the ManualLink configuration.

<details>
  <summary>ManualLink: This step provides guidance for manually configuring native dependencies.</summary>

Open the HarmonyOS project directory (`harmony`) in DevEco Studio.

### 2.1 Overrides React Native SDK

To ensure the project relies on the same version of the React Native SDK, you need to add an `overrides` field in the project's root `oh-package.json5` file, specifying the React Native SDK version to be used. The replacement version can be a specific version number, a semver range, or a locally available HAR package or source directory.

For more information about the purpose of this field, please refer to the [official documentation](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides-V5/ide-oh-package-json5-V5#zh-cn_topic_0000001792256137_overrides).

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
- Directly link to the source code。

Method 1 (recommended): Use the HAR file.

> \[!TIP] The HAR file is stored in the `harmony` directory of the third-party library installation path.

Open `entry/oh-package.json5` file and add the following dependencies:

```json
"dependencies": {
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony",
    "@react-native-ohos/react-native-send-intent": "file:../../node_modules/@react-native-ohos/react-native-send-intent/harmony/send_intent.har"
  }
```

Click the `sync` button in the upper right corner.

Alternatively, run the following instruction on the terminal:

```bash
cd entry
ohpm install
```

Method 2: Directly link to the source code.

> \[!TIP] For details, see [Directly Linking Source Code](/link-source-code.md).

### 2.3 Configuring CMakeLists and Introducing SendIntentPackage

Open `entry/src/main/cpp/CMakeLists.txt` and add the following code:

```diff
+ set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")

# RNOH_BEGIN: manual_package_linking_1
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-send-intent/src/main/cpp" ./send_intent)
# RNOH_END: manual_package_linking_1

# RNOH_BEGIN: manual_package_linking_2
+ target_link_libraries(rnoh_app PUBLIC rnoh_send_intent)
# RNOH_END: manual_package_linking_2
```

Open `entry/src/main/cpp/PackageProvider.cpp` and add the following code:

```diff
#include "RNOH/PackageProvider.h"
#include "generated/RNOHGeneratedPackage.h"
+ #include "SendIntentPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
        std::make_shared<RNOHGeneratedPackage>(ctx),
+       std::make_shared<SendIntentPackage>(ctx),
    };
}
```

### 2.4 Introducing RNSendIntentPackage to ArkTS

Open the `entry/src/main/ets/RNPackagesFactory.ts` file and add the following code:

```diff
  ...
+ import {RNSendIntentPackage} from '@react-native-ohos/react-native-send-intent/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
+    new RNSendIntentPackage(ctx)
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

To use this repository, you need to use the correct React-Native and RNOH versions. In addition, you need to use DevEco Studio and the ROM on your phone.

Verified in the following versions.

1. RNOH: 0.72.96; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
2. RNOH: 0.72.33; SDK: HarmonyOS NEXT B1; IDE: DevEco Studio: 5.0.3.900; ROM: Next.0.0.71;
3. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
4. RNOH: 0.82.7;  SDK: HarmonyOS 6.0.1 Release SDK; IDE: DevEco Studio 6.0.1.260; ROM: 6.0.0.130 SP15;



## 4. Static Methods

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **not supported** means the opposite; **partial support** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

| Name                                   | Description                                            | Type     | Required | Platform | HarmonyOS Support |
| -------------------------------------- | ------------------------------------------------------ | -------- | -------- | -------- | ----------------- |
| sendText                               | Usage of Text (Share)                                  | Function | no       | Android  | yes               |
| sendMail                               | Usage of Send Mail (text/plain only)                   | Function | no       | Android  | yes               |
| sendSms                                | Usage of SMS                                           | Function | no       | Android  | yes               |
| sendPhoneCall                          | Usage of Phone Dial Screen                             | Function | no       | Android  | yes               |
| sendPhoneDial                          | sage of Phone Dial Screen                              | Function | no       | Android  | yes               |
| addCalendarEvent                       | Create Calendar Event                                  | Function | no       | Android  | no                |
| isAppInstalled                         | Check if an application is installed                   | Function | no       | Android  | no                |
| installRemoteApp                       | Install a remote APK                                   | Function | no       | Android  | no                |
| openApp                                | Open App                                               | Function | no       | Android  | yes               |
| openAppWithData                        | Open App with Data                                     | Function | no       | Android  | no                |
| openChromeIntent                       | browser opened                                         | Function | no       | Android  | yes               |
| openCalendar                           | Open Camera Intent                                     | Function | no       | Android  | yes               |
| openCamera                             | Open Camera                                            | Function | no       | Android  | yes               |
| openEmailApp                           | Open Email Application                                 | Function | no       | Android  | yes               |
| openAllEmailApp                        | Will open all the Email app's that available in device | Function | no       | Android  | yes               |
| openDownloadManager                    | Open Download Manager                                  | Function | no       | Android  | yes               |
| openChooserWithOptions                 | Open Share With dialog                                 | Function | no       | Android  | yes               |
| openChooserWithMultipleOptions         | Open Multiple Files Share With dialog                  | Function | no       | Android  | yes               |
| openMaps                               | Open Maps                                              | Function | no       | Android  | yes               |
| openMapsWithRoute                      | Open Maps With Route                                   | Function | no       | Android  | yes               |
| shareTextToLine                        | Share text to line                                     | Function | no       | Android  | no                |
| shareImageToInstagram                  | Share Image to Instagram                               | Function | no       | Android  | no                |
| openSettings                           | Open Settings                                          | Function | no       | Android  | yes               |
| getVoiceMailNumber                     | Get voiceMail number                                   | Function | no       | Android  | no                |
| openFileChooser                        | Open File Chooser                                      | Function | no       | Android  | yes               |
| openFilePicker                         | Opens Android own file selector callback path from     | Function | no       | Android  | yes               |
| getPhoneNumber                         | Get phone number                                       | Function | no       | Android  | no                |
| requestIgnoreBatteryOptimizations      | Request 'ignore battery optimizations'                 | Function | no       | Android  | no                |
| showIgnoreBatteryOptimizationsSettings | Show battery optimizations settings                    | Function | no       | Android  | no                |
| gotoHomeScreen                         | Jump to main screen                                    | Function | no       | Android  | yes               |
| openAppWithUri                         | Open the app and go to the app store                   | Function | no       | Android  | yes               |

[!Note] The parameters of the sendMail interface previously required the "mailto" copyright header to be passed. However, compatibility modifications have been made in versions after 1.5.0, allowing the "mailto" copyright header to be omitted while still maintaining compatibility with previous usage.

## 5. Known Issues

- [ ] react-native-send-intent 部分方法未实现 HarmonyOS 化 [issue#2](https://github.com/react-native-oh-library/react-native-send-intent/issues/2)

## 6. Others

- installRemoteApp(); 不支持通过一个链接下载一个包，进行安装，只能通过应用市场
- shareTextToLine(); 共享的应用 android 源码为海外应用,无法打开
- shareImageToInstagram(); Instagram 为海外应用,无法打开
- getVoiceMailNumber(); ICCID 和号码信息为敏感数据，不开放(https://developer.huawei.com/consumer/cn/doc/harmonyos-references-V5/js-apis-sim-V5)
- getPhoneNumber(); ICCID 和号码信息为敏感数据，不开放(https://developer.huawei.com/consumer/cn/doc/harmonyos-references-V5/js-apis-sim-V5)

## 7. License

This project is licensed under [The MIT License (MIT)](https://github.com/lucasferreira/react-native-send-intent?tab=readme-ov-file#license).