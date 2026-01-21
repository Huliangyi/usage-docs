> Template version: v0.2.2

<p align="center">
  <h1 align="center"> <code>react-native-screen-capture</code> </h1>
</p>
<p align="center">
    <a href="https://github.com/recepkocur/react-native-screen-capture">
        <img src="https://img.shields.io/badge/platforms-android%20|%20ios%20|%20harmony%20-lightgrey.svg" alt="Supported platforms" />
    </a>
    <a href="https://github.com/recepkocur/react-native-screen-capture?tab=readme-ov-file#license">
        <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License" />
    </a>
</p>

> [!TIP] [GitHub address](https://github.com/react-native-oh-library/react-native-screen-capture)

## Installation and Usage

Please refer to the Releases page of the third-party library for the corresponding version information

| Version                           | Release Information                        |Supported RN Version  |
|-----------------------------------|--------------------------------------------| -------------------- |
| <= 4.4.1-0.0.3@deprecated   | [@react-native-oh-tpl/react-native-screen-capture Releases(deprecated)](https://github.com/react-native-oh-library/react-native-screen-capture/releases) | 0.72                 |
| 4.4.2 | [@react-native-ohos/react-native-screen-capture Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-screen-capture/releases)                        | 0.72       |
| 4.5.0 | [@react-native-ohos/react-native-screen-capture Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-screen-capture/releases)                        | 0.77       |

For older versions not published on npm, please refer to the [Installation Guide](/en/tgz-usage-en.md) to install the tgz package.

Go to the project directory and execute the following instruction:


<!-- tabs:start -->

#### **npm**

```bash
npm install @react-native-ohos/react-native-screen-capture
```

#### **yarn**

```bash
yarn add @react-native-ohos/react-native-screen-capture
```


<!-- tabs:end -->

The following code shows the basic use scenario of the repository:

> [!WARNING] The name of the imported repository remains unchanged.

```js
import React, { Component, useState } from 'react';
import { Alert, View, Button, Text } from 'react-native';
import {disallowScreenshot,keepAwake} from 'react-native-screen-capture';

class AppDemo extends React.Component {
  state = {
    isVisible: true,
    screenOn: false, // false 表示允许截屏，true 表示禁止截屏
  };

  handleDisallowScreenshot = () => {
    // 切换状态：如果当前是 false（允许截屏），点击后变为 true（禁止截屏）
    const newState = !this.state.screenOn;
    this.setState({ screenOn: newState });
    disallowScreenshot(newState);
    console.log('Disallow Screenshot state:', newState);
  };

  handleKeepAwake = () => {
    const newState = !this.state.isVisible;
    this.setState({ isVisible: newState });
    keepAwake(newState);
    console.log('Keep Awake state:', newState);
  };

  render() {
    return (
      <View style={styles.container}>
        <Text style={styles.status}>
          防截屏状态: {this.state.screenOn ? '已禁止' : '已允许'}
        </Text>
        <Button
          title={this.state.screenOn ? "允许截屏" : "禁止截屏"}
          onPress={this.handleDisallowScreenshot}
        />
        <Text style={styles.status}>
          屏幕常亮状态: {this.state.isVisible ? '已开启' : '已关闭'}
        </Text>
        <Button
          title={this.state.isVisible ? "关闭屏幕常亮" : "开启屏幕常亮"}
          onPress={this.handleKeepAwake}
        />
        <Text style={styles.label}>岁月静好</Text>
      </View>
    )
  };
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    flexDirection: 'column',
    alignItems: 'center'
  },
  label: {
    fontSize: 30
  },
  status: {
    fontSize: 18,
    marginVertical: 10,
    color: '#333'
  }
})

export default AppDemo;

```
## Use Codegen

This library has been adapted for `Codegen`. Before using it, you need to proactively generate the bridge code for the third-party library. For details, please refer to the [Codegen Usage Documentation](/en/codegen.md).

## Link

|                                      | is supporte autolink  | Supported RN Version |
|--------------------------------------|-----------------------|----------------------|
| ~4.5.0                               |  No                   |  0.77                |
| ~4.4.2                               |  Yes                  |  0.72                |
| <= 4.4.1-0.0.3@deprecated            |  No                   |  0.72                |

Using AutoLink need to be configured according to this document, Autolink Framework Guide Documentation: https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

If the version you use supports Autolink and the project has been connected to Autolink, skip the ManualLink configuration.
<details>
  <summary>ManualLink: this step is a guide to manually configure native dependencies.</summary>

First, use DevEco Studio to open the HarmonyOS project `harmony` in the project directory.

### 1.Open `entry/oh-package.json5` file and add the following dependencies:

```json
{
  ...
  "overrides": {
    "@rnoh/react-native-openharmony": "file:react-native-openharmony-0.72.90.har"
  }
}
```

### 2. Introducing Native Code

Currently, two methods are available:

 

Method 1 (recommended): Use the HAR file.

> [!TIP] The HAR file is stored in the `harmony` directory in the installation path of the third-party library.

Open `entry/oh-package.json5` file and add the following dependencies:

```json
"dependencies": {
    "@rnoh/react-native-openharmony": "file:../react-native-openharmony-0.72.90.har",
    "@react-native-oh-tpl/react-native-safe-area-context": "file:../../node_modules/@react-native-oh-tpl/react-native-safe-area-context/harmony/safe_area.har",
    "react-native-screen-capture": "file:../screen_capture"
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

### 3. Configuring CMakeLists and Introducing TouchIdPackage

> If you are using version <= 4.4.1-0.0.3, please skip this chapter.

Open `entry/src/main/cpp/CMakeLists.txt` and add the following code:

```diff
project(rnapp)
cmake_minimum_required(VERSION 3.4.1)
set(CMAKE_SKIP_BUILD_RPATH TRUE)
set(RNOH_APP_DIR "${CMAKE_CURRENT_SOURCE_DIR}")
+ set(NODE_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../../../node_modules")
+ file(REAL_PATH "${NODE_MODULES}" NODE_MODULES)
set(OH_MODULE_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")
set(RNOH_CPP_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules/@rnoh/react-native-openharmony/src/main/cpp")
set(RNOH_GENERATED_DIR "${CMAKE_CURRENT_SOURCE_DIR}/generated")
file(REAL_PATH "${RNOH_CPP_DIR}" RNOH_CPP_DIR)
set(LOG_VERBOSITY_LEVEL 1)
set(CMAKE_ASM_FLAGS "-Wno-error=unused-command-line-argument -Qunused-arguments")
set(CMAKE_CXX_FLAGS "-fstack-protector-strong -Wl,-z,relro,-z,now,-z,noexecstack -s -fPIE -pie")
set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")

set(WITH_HITRACE_SYSTRACE 1) # for other CMakeLists.txt files to use
add_compile_definitions(WITH_HITRACE_SYSTRACE)

# Add include directory for screen_capture generated headers
include_directories("${CMAKE_CURRENT_SOURCE_DIR}/../../../../screen_capture/src/main/cpp/generated")

add_subdirectory("${RNOH_CPP_DIR}" ./rn)

# RNOH_BEGIN: manual_package_linking_1
add_subdirectory("${OH_MODULES}/@react-native-oh-tpl/react-native-safe-area-context/src/main/cpp" ./safe-area)
# add_subdirectory("${CMAKE_CURRENT_SOURCE_DIR}/../../../../screen_capture/src/main/cpp" ./screen-capture)
# RNOH_END: manual_package_linking_1

# Add screen_capture generated cpp files directly
set(SCREEN_CAPTURE_GENERATED_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../../../../screen_capture/src/main/cpp/generated")
file(GLOB SCREEN_CAPTURE_GENERATED_CPP "${SCREEN_CAPTURE_GENERATED_DIR}/RNOH/generated/turbo_modules/*.cpp")
message(STATUS "ScreenCapture generated cpp files: ${SCREEN_CAPTURE_GENERATED_CPP}")

file(GLOB GENERATED_CPP_FILES "${CMAKE_CURRENT_SOURCE_DIR}/generated/*.cpp") # this line is needed by codegen v1

add_library(rnoh_app SHARED
    ${GENERATED_CPP_FILES}
    ${SCREEN_CAPTURE_GENERATED_CPP}
    "./PackageProvider.cpp"
    "${RNOH_CPP_DIR}/RNOHAppNapiBridge.cpp"
)
target_link_libraries(rnoh_app PUBLIC rnoh)

# RNOH_BEGIN: manual_package_linking_2
+ target_link_libraries(rnoh_app PUBLIC rnoh_safe_area)
+ target_link_libraries(rnoh_app PUBLIC screen_capture)
# RNOH_END: manual_package_linking_2
```

### 4. Introducing TouchIdPackage to ArkTS

Open the `entry/src/main/ets/RNPackagesFactory.ts` file and add the following code:

```diff
  ...
+ import type {RNPackageContext, RNPackage} from '@rnoh/react-native-openharmony/ts';
+ import {SafeAreaViewPackage} from '@react-native-oh-tpl/react-native-safe-area-context/ts'
+ import {ScreenCapturePackage} from '../../../../screen_capture/src/main/ets/ScreenCapturePackage'

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
    + new SafeAreaViewPackage(ctx),
    + new ScreenCapturePackage(ctx),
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


To use this repository, you need to use the correct React-Native and RNOH versions. In addition, you need to use DevEco Studio and the ROM on your phone.

Verified in the following versions.

1. RNOH: 0.72.96; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
2. RNOH: 0.72.33; SDK: HarmonyOS NEXT B1; IDE: DevEco Studio: 5.0.3.900; ROM: Next.0.0.71;
3. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

### Permission Requirements

(Enter the related permission configuration.)

Add the following permissions to their respective files:

In your `module.json5`

```
 "requestPermissions": [
      {
        "name": "ohos.permission.PRIVACY_WINDOW"
      }
    ]
```

## API

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

| Name | Description | Type | Required | Platform | HarmonyOS Support  |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| disallowScreenshot  | Whether to disallow screenshots | function  | yes | ios/andriod      | yes |
| keepAwake  | Whether to keep the device awake | function  | yes | ios/andriod      | yes |
## API Parameters Introduction
### disallowScreenshot(newState: boolean);
* **newState**: A parameter of type boolean, used to switch the state.
  <!-- * **AuthenticateConfig**:
	| Name | Description | Type | Required | Platform | HarmonyOS Support  |
	| ---- | ----------- | ---- | -------- | -------- | ------------------ |
	| title  | **Android only** - Title of the confirmation dialog | string  | no | ios/android      | yes |
	| imageColor  | **Android only** - Color of the fingerprint image | string  | no | ios/android      | no |
	| imageErrorColor  | **Android only** - Color of the fingerprint image after a failed attempt | string  | no | ios/android      | no |
	| sensorDescription  | **Android only** - Text displayed next to the fingerprint image | string  | no | ios/android      | no |
	| sensorErrorDescription  | **Android only** - Text displayed next to the fingerprint image after a failed attempt | string  | no | ios/android      | no |
	| cancelText  | **Android only** - Cancel button text | string  | no | ios/android      | yes |
	| fallbackLabel  | **iOS only** - By default shows "Show Password" label. If set to empty string, the label will be invisible | string  | no | ios/android      | no |
	| passcodeFallback  | **iOS only** - Defaults to false. If set to true, will allow fallback to passcode | boolean  | no | ios/android      | no |
    | unifiedErrors| Returns unified error messages | boolean | no | ios/android      | yes |
    | useFaceID | Whether to use faceID. Default is false, fingerprint will be used. If set to true, faceID will be used. | boolean | no | no      | yes | -->
### keepAwake(newState: boolean);
* **newState**: A parameter of type boolean, used to switch the state.
 <!-- * **IsSupportedConfig**:
 	| Name | Description | Type | Required | Platform | HarmonyOS Support  |
	| ---- | ----------- | ---- | -------- | -------- | ------------------ |
    | unifiedErrors| Returns unified error messages | boolean | no | ios/android      | yes |
    | useFaceID | Whether to use faceID. Default is false, fingerprint will be used. If set to true, faceID will be used. | boolean | no | no      | yes | -->
## Properties

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

<!-- ### Errors

| Name | Description | Type | Required | Platform | HarmonyOS Support  |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| 201  | Permission verification failed | string  | no | harmonry      | yes |
| 401  | Incorrect parameters | string  | no | harmonry      | no |
| 12500001  | Authentication failed  | string  | no | harmonry  | yes |
| 12500002  | General operation error   | string  | no | harmonry  | no |
| 12500003  | The operation is canceled   | string  | no | harmonry  | yes |
| 12500004  | The operation is time-out | string  | no | harmonry  | no |
| 12500005  | The authentication type is not supported   | string | no | harmonry  | no |
| 12500006  | The authentication trust level is not supported | string  | no | harmonry      | no |
| 12500007  | The authentication task is busy | string  | no | harmonry      | no |
| 12500009  | The authenticator is locked  | string  | no | harmonry  | yes |
| 12500010  | The type of credential has not been enrolled   | string | no | harmonry  | yes |
| 12500011  | The authentication is canceled from widget's navigation button   | string | no | harmonry  | yes |
| 12500013  | Indicates that current authentication failed because of PIN expired   | string | no | harmonry  | no |

## Known Issues

- [ ] The config parameter is partially supported.[issue#13](https://github.com/react-native-oh-library/react-native-screen-capture/issues/13)
- [ ] Error is partially supported.[issue#12](https://gitcode.com/openharmony-sig/rntpc_react-native-screen-capture/issues/12)

## Others

- ios/android does not support the `useFaceID` parameter, which is only applicable to the HarmonyOS platform and is used to control whether the facial recognition feature is enabled. -->

## License

This project is licensed under [The MIT License (MIT)](https://github.com/recepkocur/react-native-screen-capture?tab=readme-ov-file#license).
