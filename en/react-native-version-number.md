> Template version: v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-version-number</code> </h1>
</p>

<p align="center">
    <a href="https://github.com/APSL/react-native-version-number">
        <img src="https://img.shields.io/badge/platforms-android%20|%20ios%20|%20harmony%20-lightgrey.svg" alt="Supported platforms" />
    </a>
    <a href="https://github.com/APSL/react-native-version-number/blob/master/LICENSE">
        <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License" />
         <!-- <img src="https://img.shields.io/badge/license-Apache-blue.svg" alt="License" /> -->
    </a>
</p>

This project is based on [react-native-version-number](https://github.com/APSL/react-native-version-number)。

This third-party library supports direct installation from npm, the new package name is: `@react-native-ohos/react-native-version-number`, The version correspondence details are as follows:

| Name | Version | Release Information | Supported RN Version | Supported Autolink | Compile API Version | Community Baseline Version | npm Address |
| - | - | - | - | - | - | - | - |
| @react-native-ohos/react-native-version-number | ~0.5.0 | [Github Releases](https://github.com/react-native-oh-library/react-native-version-number/releases) | 0.82.* | Yes | API12+ | 0.3.6 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-version-number) |
| @react-native-ohos/react-native-version-number | ~0.4.0 | [Github Releases](https://github.com/react-native-oh-library/react-native-version-number/releases) | 0.77.* | No | API12+ | 0.3.6 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-version-number) |
| @react-native-ohos/react-native-version-number | ~0.3.7 | [Github Releases](https://github.com/react-native-oh-library/react-native-version-number/releases) | 0.72.* | Yes | API12+ | 0.3.6 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-version-number) |
| @react-native-oh-tpl/react-native-version-number | <= 0.3.6-0.0.1@deprecated | [Gitcode Releases(deprecated)](https://github.com/react-native-oh-library/react-native-version-number/releases) | 0.72.* | No | API12+ | 0.3.6 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-version-number) |

## 1. Installation and Usage

Run the following command in your project directory:

<!-- tabs:start -->

#### **npm**

```bash
npm install @react-native-ohos/react-native-version-number
```

#### **yarn**

```bash
yarn add @react-native-ohos/react-native-version-number
```

<!-- tabs:end -->

The following code shows the basic use scenario of the repository:

> [!WARNING] The name of the imported repository remains unchanged.

```jsx
import { Text, View } from "react-native";
import VersionNumber from "react-native-version-number";

export default function () {
  return (
    <View style={{ marginTop: 50, flex: 1, flexDirection: "column", gap: 20 }}>
      <Text>{VersionNumber.appVersion}</Text>
      <Text>{VersionNumber.buildVersion}</Text>
      <Text>{VersionNumber.bundleIdentifier}</Text>
    </View>
  );
}
```

## Use Codegen

This library has been adapted for `Codegen`. Before using it, you need to proactively generate the bridge code for the third-party library. For details, please refer to the [Codegen Usage Documentation](/codegen.md).

## 2. Link

|                                      | is supporte autolink  | Supported RN Version |
|--------------------------------------|-----------------------|----------------------|
| ~0.5.0                               |  Yes                   |  0.82                |
| ~0.4.0                               |  No                   |  0.77                |
| ~0.3.7                               |  Yes                  |  0.72                |
| <= 0.3.6-0.0.1@deprecated            |  No                   |  0.72                |

Using AutoLink need to be configured according to this document, Autolink Framework Guide Documentation: https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

If the version you use supports Autolink and the project has been connected to Autolink, skip the ManualLink configuration.
<details>
  <summary>ManualLink: this step is a guide to manually configure native dependencies.</summary>

First, use DevEco Studio to open the HarmonyOS project `harmony` in the project directory.

### 2.1 Adding the overrides Field to oh-package.json5 File in the Root Directory of the Project

```json
{
  ...
  "overrides": {
    "@rnoh/react-native-openharmony" : "./react_native_openharmony"
  }
}
```

### 2.2 Introducing Native Code

Currently, two methods are available:

Method 1 (recommended): Use the HAR file.

> [!TIP] The HAR file is stored in the `harmony` directory in the installation path of the third-party library.

Open `entry/oh-package.json5` file and add the following dependencies:

```json
"dependencies": {
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony",

    "@react-native-ohos/react-native-version-number": "file:../../node_modules/@react-native-ohos/react-native-version-number/harmony/rnoh_version_number.har"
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

### 2.3. Introducing RNVersionNumberPackage to ArkTS

Open the `entry/src/main/ets/RNPackagesFactory.ts` file and add the following code:

```diff
  ...
+ import {RNVersionNumberPackage} from '@react-native-ohos/react-native-version-number/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
    new SamplePackage(ctx),
+   new RNVersionNumberPackage(ctx)
  ];
}
```

### 2.4. Configuring CMakeLists and Introducing RTNCameraKitPackage

> If you are using version <= 0.3.6-0.0.1, please skip this chapter.

Open `entry/src/main/cpp/CMakeLists.txt` and add the following code:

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
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-version-number/src/main/cpp" ./rnoh_version_number)
# RNOH_END: manual_package_linking_1

add_library(rnoh_app SHARED
    "./PackageProvider.cpp"
    "${RNOH_CPP_DIR}/RNOHAppNapiBridge.cpp"
)

target_link_libraries(rnoh_app PUBLIC rnoh)

# RNOH_BEGIN: manual_package_linking_2
target_link_libraries(rnoh_app PUBLIC rnoh_sample_package)
+ target_link_libraries(rnoh_app PUBLIC rnoh_version_number)
# RNOH_BEGIN: manual_package_linking_2
```
Open `entry/src/main/cpp/PackageProvider.cpp` and add the following code:

```diff
#include "RNOH/PackageProvider.h"
+ #include "RNVersionNumberPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
+        std::make_shared<RNVersionNumberPackage>(ctx)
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

Verified in the following versions:

1. RNOH: 0.72.96; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
2. RNOH: 0.72.33; SDK: HarmonyOS NEXT B1; IDE: DevEco Studio: 5.0.3.900; ROM: Next.0.0.71;
3. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
4. RNOH: 0.82.7; SDK: HarmonyOS 6.0.1 Release SDK; IDE: DevEco Studio 6.0.1 Release; ROM:6.0.0.328 SP26;

## 4. Properties

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

| Name             | Description  | Type   | Required | Platform | HarmonyOS Support |
| ---------------- | ------------ | ------ | -------- | -------- | ----------------- |
| appVersion       | App Version | string | yes      | all      | yes               |
| buildVersion     | Build Version     | string | yes      | all      | yes               |
| bundleIdentifier | App Identifier   | string | yes      | all      | yes               |

## 5. Known Issues

## 6. Others

## 7.License

This project is licensed under [The MIT License (MIT)](https://github.com/APSL/react-native-version-number/blob/master/LICENSE).
