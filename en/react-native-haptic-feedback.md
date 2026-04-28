> Template version: v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-haptic-feedback</code> </h1>
</p>

This project is based on [react-native-haptic-feedback](https://github.com/mkuczera/react-native-haptic-feedback).

The repository of this third-party library has been migrated to Gitcode, and it supports direct download from npm. The new package name is: @react-native-ohos/react-native-haptic-feedback. The version mapping is as follows:

| Third-party Library Name | Third-party Library Version | Release Information | Supported RN Version | Autolink | API Version | Community Baseline Version | npm Address |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-haptic-feedback | ~ 2.4.0    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-haptic-feedback/releases) | 0.82.* | Yes | API12+ | 2.3.3 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-haptic-feedback) | 
| @react-native-ohos/react-native-haptic-feedback | ~ 2.3.4    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-haptic-feedback/releases) | 0.77.* | No | API12+ | 2.3.3 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-haptic-feedback) | 
| @react-native-ohos/react-native-haptic-feedback | ~ 2.2.2    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-haptic-feedback/releases) | 0.72.* | Yes | API12+ | 2.2.0 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-haptic-feedback) | 
| @react-native-oh-tpl/react-native-haptic-feedback | <=2.2.1@deprecated | [Github Releases(deprecated)](https://github.com/react-native-oh-library/react-native-haptic-feedback/releases) | 0.72.* | No | API12+ | 2.2.0 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-haptic-feedback) |

## 1. Installation and Usage

Go to the project directory and execute the following instruction:

#### **npm**

```bash
npm install @react-native-ohos/react-native-haptic-feedback
```

#### **yarn**

```bash
yarn add @react-native-ohos/react-native-haptic-feedback
```

The following code shows the basic use scenario of the repository:

> [!WARNING] The name of the imported repository remains unchanged.

```js
import React from "react"
import { SafeAreaView, ScrollView, Button } from "react-native"
import ReactNativeHapticFeedback from "react-native-haptic-feedback"
const options = {
  enableVibrateFallback: false,
  ignoreAndroidSystemSettings: false,
}

const methods: Array<
  | "impactLight"
  | "impactMedium"
  | "impactHeavy"
  | "notificationSuccess"
  | "notificationWarning"
  | "notificationError"
  | "rigid"
  | "soft"
  | "selection"
  | "clockTick"
  | "contextClick"
  | "keyboardPress"
  | "keyboardRelease"
  | "keyboardTap"
  | "longPress"
  | "textHandleMove"
  | "virtualKey"
  | "virtualKeyRelease"
  | "effectClick"
  | "effectDoubleClick"
  | "effectHeavyClick"
  | "effectTick"
> = [
  "impactLight",
  "impactMedium",
  "impactHeavy",
  "notificationSuccess",
  "notificationWarning",
  "notificationError",
  "rigid",
  "soft",
  "selection",
  "clockTick",
  "contextClick",
  "keyboardPress",
  "keyboardRelease",
  "keyboardTap",
  "longPress",
  "textHandleMove",
  "virtualKey",
  "virtualKeyRelease",
  "effectClick",
  "effectDoubleClick",
  "effectHeavyClick",
  "effectTick",
]

export const HapticFeedbackExample = () => {
  return (
    <SafeAreaView>
      <ScrollView>
        {methods.map((item) => {
          return (
            <Button
              title={item}
              onPress={() => ReactNativeHapticFeedback.trigger(item, options)}
              key={item}
            ></Button>
          )
        })}
      </ScrollView>
    </SafeAreaView>
  )
}

export default HapticFeedbackExample;
```

## Use Codegen

This library has been adapted for `Codegen`. Before using it, you need to proactively generate the bridge code for the third-party library. For details, please refer to the [Codegen Usage Documentation](/codegen.md).

## 2. Link

|                     | Is supported autolink | Supported RN Version |
|---------------------|-----------------------|----------------------|
| ~2.4.0              | Yes                   |  0.82                |
| ~2.3.4              | No                    |  0.77                |
| ~2.2.2              | Yes                   |  0.72                |
| <= 2.2.1@deprecated | No                    |  0.72                |

Using AutoLink need to be configured according to this document, Autolink Framework Guide Documentation: https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

If the version you use supports Autolink and the project has been connected to Autolink, skip the ManualLink configuration.
<details>
  <summary>ManualLink: this step is a guide to manually configure native dependencies.</summary>

First, use DevEco Studio to open the HarmonyOS project `harmony` in the project directory.

### 2.1. Adding the overrides Field to oh-package.json5 File in the Root Directory of the Project

```json
{
  ...
  "overrides": {
    "@rnoh/react-native-openharmony" : "file:./react_native_openharmony"
  }
}
```

### 2.2. Introducing Native Code

Currently, two methods are available:

Method 1 (recommended): Use the HAR file.

> [!TIP] The HAR file is stored in the `harmony` directory in the installation path of the third-party library.

Open `entry/oh-package.json5` file and add the following dependencies:

```json
"dependencies": {
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony",
    "@react-native-ohos/react-native-haptic-feedback": "file:../../node_modules/@react-native-ohos/react-native-haptic-feedback/harmony/haptic_feedback.har"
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

### 2.3. Configure CMakeLists and import RNHapticFeedbackPackage

> If you are using version <= 2.2.1, please skip this chapter.

open `entry/src/main/cpp/CMakeLists.txt`，add：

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
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-haptic-feedback/src/main/cpp" ./haptic-feedback)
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
+ target_link_libraries(rnoh_app PUBLIC rnoh_haptic_feedback)
# RNOH_END: manual_package_linking_2
```

open `entry/src/main/cpp/PackageProvider.cpp`，add：

```diff
#include "RNOH/PackageProvider.h"
#include "generated/RNOHGeneratedPackage.h"
#include "SamplePackage.h"
+ #include "RNHapticFeedbackPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
        std::make_shared<RNOHGeneratedPackage>(ctx),
        std::make_shared<SamplePackage>(ctx),
+       std::make_shared<RNHapticFeedbackPackage>(ctx),
    };
}
```

### 2.4. Introducing RNImageColorsPackage to ArkTS

Open the `entry/src/main/ets/RNPackagesFactory.ts` file and add the following code:

```diff
...
+  import { RNHapticFeedbackPackage } from '@react-native-ohos/react-native-haptic-feedback/ts'

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
    new SamplePackage(ctx),
+   new RNHapticFeedbackPackage(ctx)
  ]
}
```

</details>

### 2.5. Running

Click the `sync` button in the upper right corner.

Alternatively, run the following instruction on the terminal:

```bash
cd entry
ohpm install
```

Then build and run the code.

## 3. Constraints

### 3.1. Compatibility

To use this repository, you need to use the correct React-Native and RNOH versions. In addition, you need to use DevEco Studio and the ROM on your phone.

Verified in the following versions.

1. RNOH: 0.72.96; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
2. RNOH: 0.72.33; SDK: HarmonyOS NEXT B1; IDE: DevEco Studio: 5.0.3.900; ROM: Next.0.0.71;
3. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
4. RNOH: 0.82.22; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.878; ROM: 6.0.0.130;

### Permission Requirements

#### Include applicable permissions in the module.json5 file within the entry directory.

Add the configuration to the **entry/src/main/module.json5** file.
```js
"requestPermissions": [ { "name": "ohos.permission.VIBRATE" }, ]
```

## 4. Static Methods

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

### 4.1. Available Methods

`trigger(method, options)`
Use this method to trigger haptic feedback

| Name                                  | Description                                                  | Type    | Required | Platform    | HarmonyOS Support |
| ------------------------------------- | ------------------------------------------------------------ | ------- | -------- | ----------- | ----------------- |
| `method`                              | Specifies the type of haptic feedback. See the list of available methods below. | string  | yes      | iOS/Android | yes               |
| `options.enableVibrateFallback`       | iOS only. If haptic feedback is unavailable (iOS < 10 OR Device < iPhone6s), vibrate with default method (heavy 1s) (default: false). | boolean | no       | iOS         | no                |
| `options.ignoreAndroidSystemSettings` | Ignoreing phone mute mode setting and triggering haptic feedback. (default: false). | boolean | no       | Android     | yes               |

### 4.2. method Overview

Here's an overview of the available methods and their compatibility
| Name                  |         Description          |  Type  | Required |  Platform   | HarmonyOS Support |
| --------------------- | :--------------------------: | :----: | :------: | :---------: | :---------------: |
| `impactLight`         |     impactLight feedback     | string |    no    | iOS/Android |        yes        |
| `impactMedium`        |    impactMedium feedback     | string |    no    | iOS/Android |        yes        |
| `impactHeavy`         |     impactHeavy feedback     | string |    no    | iOS/Android |        yes        |
| `rigid`               |        rigid feedback        | string |    no    | iOS/Android |        yes        |
| `soft`                |        soft feedback         | string |    no    | iOS/Android |        yes        |
| `notificationSuccess` | notificationSuccess feedback | string |    no    | iOS/Android |        yes        |
| `notificationWarning` | notificationWarning feedback | string |    no    | iOS/Android |        yes        |
| `notificationError`   |  notificationError feedback  | string |    no    | iOS/Android |        yes        |
| `selection`           |      selection feedback      | string |    no    |     iOS     |        yes        |
| `clockTick`           |      clockTick feedback      | string |    no    |   Android   |        yes        |
| `contextClick`        |    contextClick feedback     | string |    no    |   Android   |        yes        |
| `keyboardPress`       |    keyboardPress feedback    | string |    no    |   Android   |        yes        |
| `keyboardRelease`     |   keyboardRelease feedback   | string |    no    |   Android   |        yes        |
| `keyboardTap`         |     keyboardTap feedback     | string |    no    |   Android   |        yes        |
| `longPress`           |      longPress feedback      | string |    no    |   Android   |        yes        |
| `textHandleMove`      |   textHandleMove feedback    | string |    no    |   Android   |        yes        |
| `virtualKey`          |     virtualKey feedback      | string |    no    |   Android   |        yes        |
| `virtualKeyRelease`   |  virtualKeyRelease feedback  | string |    no    |   Android   |        yes        |
| `effectClick`         |     effectClick feedback     | string |    no    |   Android   |        yes        |
| `effectDoubleClick`   |  effectDoubleClick feedback  | string |    no    |   Android   |        yes        |
| `effectHeavyClick`    |  effectHeavyClick feedback   | string |    no    |   Android   |        yes        |
| `effectTick`          |     effectTick feedback      | string |    no    |   Android   |        yes        |

## 5. Known Issues

- [ ] Custom vibration file configuration: [issue#6](https://github.com/react-native-oh-library/react-native-haptic-feedback/issues/6)

## 6. Others

## 7. License

This project is licensed under [The MIT License (MIT)](https://github.com/mkuczera/react-native-haptic-feedback/blob/master/LICENSE).
