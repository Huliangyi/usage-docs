> Template version: v0.4.0



# `react-native-exit-app`



This project is based on [react-native-exit-app](https://github.com/wumke/react-native-exit-app).

This third-party library has been migrated to Gitcode and is now available for direct download from npm. The new package name is `@react-native-ohos/react-native-exit-app`. The version correspondence details are as follows:


| Name                                       | Version                   | Release Information                                                                                      | Supported RN Version | Supported Autolink | Compile API Version | Community Baseline Version | npm Address                                                                             |
| ------------------------------------------ | ------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------- | ------------------ | ------------------- | -------------------------- | --------------------------------------------------------------------------------------- |
| @react-native-ohos/react-native-exit-app   | ~ 2.2.0                   | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-exit-app/releases)             | 0.82.*               | Yes                | API12+              | 2.0.0                      | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-exit-app)   |
| @react-native-ohos/react-native-exit-app   | ~ 2.1.0                   | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-exit-app/releases)             | 0.77.*               | No                 | API12+              | 2.0.0                      | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-exit-app)   |
| @react-native-ohos/react-native-exit-app   | ~ 2.0.1                   | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-exit-app/releases)             | 0.72.*               | Yes                | API12+              | 2.0.0                      | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-exit-app)   |
| @react-native-oh-tpl/react-native-exit-app | <= 2.0.0-0.0.1@deprecated | [Github Releases(deprecated)](https://github.com/react-native-oh-library/react-native-exit-app/releases) | 0.72.*               | No                 | API12+              | 2.0.0                      | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-exit-app) |


## 1. Installation and Usage

Go to the project directory and execute the following instruction:

<!-- tabs:start -->

#### **npm**

```bash
npm install @react-native-ohos/react-native-exit-app
```

#### **yarn**

```bash
yarn add @react-native-ohos/react-native-exit-app
```

<!-- tabs:end -->

The following code shows the basic use scenario of the repository:

> [!WARNING] The name of the imported repository remains unchanged.

```js
import React from 'react';
import {
  SafeAreaView,
  StatusBar,
  useColorScheme,
  Button,
} from 'react-native';
import RNExitApp from 'react-native-exit-app';
import { Colors } from 'react-native/Libraries/NewAppScreen';

function App(): React.JSX.Element {
  const isDarkMode = useColorScheme() === 'dark';

  return (
    <SafeAreaView style={{ backgroundColor: isDarkMode ? Colors.darker : Colors.lighter }}>
      <StatusBar barStyle="dark-content" />
      <Button
        title="exitApp"
        onPress={() => {
          RNExitApp.exitApp();
        }}
      />
    </SafeAreaView>
  );
}

export default App;
```

## 2. Link


|                           | Supported Autolink | Supported RN Version |
| ------------------------- | ------------------ | -------------------- |
| ~2.2.0                    | Yes                | 0.82                 |
| ~2.1.0                    | No                 | 0.77                 |
| ~2.0.1                    | Yes                | 0.72                 |
| <= 2.0.0-0.0.1@deprecated | No                 | 0.72                 |


Projects using AutoLink need to be configured according to this document, AutoLink framework guide: [https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md](https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md)

If the version you are using supports Autolink and the project has integrated Autolink, you can skip the ManualLink configuration.
<details>
  <summary>ManualLink: This step provides guidance for manually configuring native dependencies.</summary>

Open the `harmony` directory of the HarmonyOS project in DevEco Studio.

### 2.1. Overrides RN SDK

To ensure the project relies on the same version of the RN SDK, you need to add an `overrides` field in the project's root `oh-package.json5` file, specifying the RN SDK version to be used. The replacement version can be a specific version number, a semver range, or a locally available HAR package or source directory.

For more information about the purpose of this field, please refer to the [official documentation](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides-V5/ide-oh-package-json5-V5#zh-cn_topic_0000001792256137_overrides).

```json
{
  "overrides": {
    "@rnoh/react-native-openharmony": "^0.82.0" // ohpm version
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

Open the `entry/oh-package.json5` file and add the following dependencies:

```json
"dependencies": {
    "@react-native-ohos/react-native-exit-app": "file:../../node_modules/@react-native-ohos/react-native-exit-app/harmony/exit_app.har"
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

### 2.3. Configuring CMakeLists and Introducing ExitAppPackage

> [!TIP] Version 2.0.1 and above requires running Codegen to generate third-party library bridge code before use. For details, see [Codegen Usage Documentation](/codegen.md).

Open `entry/src/main/cpp/CMakeLists.txt` and add the following code:

```diff
+ set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")

# RNOH_BEGIN: manual_package_linking_1
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-exit-app/src/main/cpp" ./exit_app)
# RNOH_END: manual_package_linking_1

# RNOH_BEGIN: manual_package_linking_2
+ target_link_libraries(rnoh_app PUBLIC rnoh_exit_app)
# RNOH_END: manual_package_linking_2
```

Open `entry/src/main/cpp/PackageProvider.cpp` and add the following code:

```diff
#include "RNOH/PackageProvider.h"
#include "generated/RNOHGeneratedPackage.h"
+ #include "ExitAppPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
        std::make_shared<RNOHGeneratedPackage>(ctx),
+       std::make_shared<ExitAppPackage>(ctx),
    };
}
```

### 2.4. Introducing ExitAppPackage to ArkTS

Open the `entry/src/main/ets/RNPackagesFactory.ts` file and add the following code:

```diff
  ...
+ import { ExitAppPackage } from '@react-native-ohos/react-native-exit-app/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
+   new ExitAppPackage(ctx)
  ];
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

Check the release version information in the release address of the third-party library: [@react-native-ohos/react-native-exit-app Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-exit-app/releases)

This document is verified based on the following versions:

1. RNOH: 0.82.1; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
2. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
3. RNOH: 0.72.96; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
4. RNOH: 0.72.33; SDK: HarmonyOS NEXT B1; IDE: DevEco Studio 5.0.3.900; ROM: Next.0.0.71;

## 4. Static Methods

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.


| Name    | Description    | Type     | Required | Platform    | HarmonyOS Support |
| ------- | -------------- | -------- | -------- | ----------- | ----------------- |
| exitApp | close/exit App | Function | no       | iOS/Android | yes               |


## 5. Known Issues

## 6. Others

## 7. License

This project is licensed under [The MIT License (MIT)](https://gitcode.com/openharmony-sig/rntpc_react-native-exit-app/blob/master/LICENSE).
