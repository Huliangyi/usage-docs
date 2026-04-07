> Template version: v0.4.0

<p align="center">
  <h1 align="center"> <code>@baronha/ting</code> </h1>
</p>
<p align="center">
    <a href="https://github.com/<Original library source repository address>">
        <img src="https://img.shields.io/badge/platforms-android%20|%20ios%20|%20harmony%20-lightgrey.svg" alt="Supported platforms" />
    </a>
    <a href="https://github.com/baronha/ting/blob/main/LICENSE">
        <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License" />
    </a>
</p>

> [!TIP] [Github Address](https://github.com/react-native-oh-library/ting)

This project is based on [@baronha/ting](https://github.com/baronha/ting).

This third-party library has been migrated to Gitcode and is now available for direct download from npm. The new package name is: `@react-native-ohos/ting`. The version correspondence details are as follows:

| Name | Version | Release Information | Supported RN Version | Supported Autolink | Compile API Version | Community Baseline Version | npm Address |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/ting | ~1.4.0 | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_ting/releases) | 0.82.* | Yes | API12+ | 1.2.3 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/ting) |
| @react-native-ohos/ting | ~1.3.0 | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_ting/releases) | 0.77.* | No | API12+ | 1.2.3 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/ting) |
| @react-native-ohos/ting | ~1.2.3 | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_ting/releases) | 0.72.* | Yes | API12+ | 1.2.2 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/ting) |
| @react-native-oh-tpl/ting@deprecated | <= 1.2.2-0.0.3 | [Github Releases(deprecated)](https://github.com/react-native-oh-library/ting/releases) | 0.72.* | No | API12+ | 1.2.2 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/ting) |

## 1. Installation and Usage

Go to the project directory and execute the following instruction:

<!-- tabs:start -->

#### npm

```bash
npm install @react-native-ohos/ting
```

#### yarn

```bash
yarn add @react-native-ohos/ting
```

<!-- tabs:end -->

The following code demonstrates basic usage scenarios of this library:

> [!WARNING] The library name in the import statement remains unchanged.

```tsx
import { View, Button } from "react-native";
import {
    ToastOptions,
    toast
} from '@baronha/ting';

function handleToast(options: ToastOptions) {
    toast(options);
}

const App = () => {
  return (
    <View style={{ justifyContent: 'center', alignItems: 'center', flex: 1 }}>
      <Button
        title="defalut"
        onPress={() => {
          const options: ToastOptions = {
            title: 'title-Toast',
            message: 'message-Toast',
          };
          handleToast(options);
        }}
      />
    </View>
  );
};

export default App;
```

## 2. Link

|                                      | Is supported autolink  | Supported RN Version |
|--------------------------------------|-----------------------|----------------------|
| ~1.4.0                               |  Yes                  |  0.82                |
| ~1.3.0                               |  No                   |  0.77                |
| ~1.2.3                               |  Yes                  |  0.72                |
| <= 1.2.2-0.0.3@deprecated            |  No                   |  0.72                |

Using AutoLink need to be configured according to this document, Autolink Framework Guide Documentation: https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

If the version you use supports Autolink and the project has been connected to Autolink, skip the ManualLink configuration.
<details>
  <summary>ManualLink: this step is a guide to manually configure native dependencies.</summary>

First, use DevEco Studio to open the HarmonyOS project `harmony` in the project directory.

### 2.1. Overrides RN SDK

To ensure the project relies on the same version of the RN SDK, you need to add an `overrides` field in the project's root `oh-package.json5` file, specifying the RN SDK version to be used. The replacement version can be a specific version number, a semver range, or a locally available HAR package or source directory.

For more information about the purpose of this field, please refer to the [official documentation](https://developer.huawei.com/consumer/en/doc/harmonyos-guides-V5/ide-oh-package-json5-V5#en-us_topic_0000001792256137_overrides).

```json
{
  ...
  "overrides": {
    "@rnoh/react-native-openharmony" : "./react_native_openharmony"
  }
}
```

### 2.2. Introducing Native Code

There are currently two methods:

- Use the HAR file.
- Directly link to the source code.

Method 1 (recommended): Use the HAR file.

> [!TIP] The har package is located in the `harmony` folder of the third-party library installation path.

Open `entry/oh-package.json5` and add the following dependencies:

```json
"dependencies": {
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony",
    "@react-native-ohos/ting": "file:../../node_modules/@react-native-ohos/ting/harmony/ting.har"
}
```

Click the `sync` button in the top right corner.

Or run the following command in the terminal:

```bash
cd entry
ohpm install
```

Method 2: Directly link to the source code.

> [!TIP] For details, see [Directly Linking Source Code](/link-source-code.md).

### 2.3. Configuring CMakeLists and Introducing RNTingPackage

> If you are using version <=1.2.2-0.0.3, please skip this chapter.

Open `entry/src/main/cpp/CMakeLists.txt` and add:

```diff
...

project(rnapp)
cmake_minimum_required(VERSION 3.4.1)
set(RNOH_APP_DIR "${CMAKE_CURRENT_SOURCE_DIR}")
+ set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")
set(RNOH_CPP_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../../../../../../react-native-harmony/harmony/cpp")

add_subdirectory("${RNOH_CPP_DIR}" ./rn)

# RNOH_END: manual_package_linking_1
add_subdirectory("../../../../sample_package/src/main/cpp" ./sample-package)
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/Ting/src/main/cpp" ./ting)
# RNOH_END: manual_package_linking_1

add_library(rnoh_app SHARED
    "./PackageProvider.cpp"
    "${RNOH_CPP_DIR}/RNOHAppNapiBridge.cpp"
)

target_link_libraries(rnoh_app PUBLIC rnoh)

# RNOH_BEGIN: manual_package_linking_2
target_link_libraries(rnoh_app PUBLIC rnoh_sample_package)
+ target_link_libraries(rnoh_app PUBLIC rnoh_ting)
# RNOH_BEGIN: manual_package_linking_2
```

Open `entry/src/main/cpp/PackageProvider.cpp` and add:

```diff
#include "RNOH/PackageProvider.h"
+ #include "TingPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
+        std::make_shared<TingPackage>(ctx)
}
```

### 2.4. Introducing RNTingPackage to ArkTS

Open `entry/src/main/ets/RNPackagesFactory.ets` and add:

```diff
  ...
+ import {RNTingPackage} from '@react-native-ohos/ting';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
    new SamplePackage(ctx),
+   new RNTingPackage(ctx)
  ];
}
```

## 2.5. Running

Click the `sync` button in the top right corner.

Or run the following command in the terminal:

```bash
cd entry
ohpm install
```

Then compile and run.
</details>

## 3. Constraints

### 3.1. Compatibility

To use this repository, you need to use the correct React-Native and RNOH versions. In addition, you need to use DevEco Studio and the ROM on your phone.

This document is verified based on the following versions:

1. RNOH: 0.72.96; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
2. RNOH: 0.72.33; SDK: HarmonyOS NEXT B1; IDE: DevEco Studio: 5.0.3.900; ROM: Next.0.0.71;
3. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
4. RNOH: 0.82.1; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

## 4. Properties

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

### ToastOptions

| Name                | Description                                                                                                                    | Type    | Required | Platform | HarmonyOS Support |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------ | ------- | -------- | -------- | ----------------- |
| title               | The text for the toast’s title                                                                                                 | string  | no       | All      | yes               |
| message             | The text for the toast’s message                                                                                               | string  | no       | All      | yes               |
| titleColor          | The color of the title text in hexadecimal format                                                                              | string  | no       | All      | yes               |
| messageColor        | The color of the message text in hexadecimal format                                                                            | string  | no       | All      | yes               |
| preset              | The preset style of the toast. Options include done (success), error (error), none (no style), or spinner (loading spinner)    | string  | no       | All      | partially         |
| duration            | The lifetime of the toast (seconds)                                                                                            | number  | no       | All      | yes               |
| haptic              | The type of haptic feedback. Options include success (success), warning (warning), error (error), or none (no haptic feedback) | string  | no       | iOS      | yes               |
| shouldDismissByDrag | Whether the toast can be dismissed by dragging                                                                                 | boolean | no       | All      | yes               |
| position            | Toast is displayed from top or bottom                                                                                          | string  | no       | All      | yes               |
| backgroundColor     | The background color of the toast in hexadecimal format                                                                        | string  | no       | All      | yes               |
| icon                | A custom icon for the toast                                                                                                    | object  | no       | All      | yes               |
| progressColor       | The color of the progress spinner for the spinner preset style                                                                 | string  | no       | Android  | yes               |

### AlertOptions

| Name               | Description                                                                                                                    | Type    | Required | Platform | HarmonyOS Support |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------ | ------- | -------- | -------- | ----------------- |
| title              | The text for the toast’s title                                                                                                 | string  | no       | All      | yes               |
| message            | The text for the toast’s message                                                                                               | string  | no       | All      | yes               |
| titleColor         | The color of the title text in hexadecimal format                                                                              | string  | no       | All      | yes               |
| messageColor       | The color of the message text in hexadecimal format                                                                            | string  | no       | All      | yes               |
| preset             | The preset style of the toast. Options include done (success), error (error), none (no style), or spinner (loading spinner)    | string  | no       | All      | partially         |
| duration           | The lifetime of the toast (seconds)                                                                                            | number  | no       | All      | yes               |
| haptic             | The type of haptic feedback. Options include success (success), warning (warning), error (error), or none (no haptic feedback) | string  | no       | iOS      | yes               |
| shouldDismissByTap | Whether the toast can be dismissed by tapping                                                                                  | boolean | no       | All      | yes               |
| backgroundColor    | The background color of the toast in hexadecimal format                                                                        | string  | no       | All      | yes               |
| borderRadius       | The border radius of the toast box, which determines how rounded the corners are                                               | number  | no       | All      | yes               |
| blurBackdrop       | The intensity of the background blur effect on Android platforms                                                               | number  | no       | Android  | no                |
| backdropOpacity    | The opacity of the background blur effect on Android platforms, with a range from 0 (fully transparent) to 1 (fully opaque)    | number  | no       | All      | yes               |
| icon               | A custom icon for the toast                                                                                                    | object  | no       | All      | yes               |
| progressColor      | The color of the progress spinner for the spinner preset style                                                                 | string  | no       | Android  | yes               |

## 5. API

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

| Name         | Description                                    | Type     | Required | Platform | HarmonyOS Support |
| ------------ | ---------------------------------------------- | -------- | -------- | -------- | ----------------- |
| toast        | Displays a Toast notification                  | function | yes      | All      | yes               |
| alert        | Displays an Alert dialog                       | function | yes      | All      | yes               |
| dismissAlert | Closes the currently displayed Alert dialog    | function | yes      | All      | yes               |
| setup        | Configures global settings for Toast and Alert | function | yes      | All      | yes               |

## 6. Known Issues

- [ ] preset in AlertOptions and ToastOptions: The animation effect for 'done' is not implemented. [issue#3](https://github.com/react-native-oh-library/ting/issues/3)

## 7. Others

- After configuring the blurBackdrop parameter in AlertOptions, it is not supported on iOS and has no effect on Android.

## 8. License

This project is licensed under [The MIT License (MIT)](https://github.com/baronha/ting/blob/main/LICENSE).
