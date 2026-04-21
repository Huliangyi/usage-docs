> Template version: v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-compass-heading</code> </h1>
</p>

This project is based on [react-native-compass-heading](https://github.com/firofame/react-native-compass-heading).

This third-party library has been migrated to Gitcode and is now available for direct download from npm, the new package name is:`@react-native-ohos/react-native-compass-heading`.The version correspondence details are as follows:

| Name | Version | Release Information | Supported RN Version | Supported Autolink | Compile API Version | Community Baseline Version | npm Address     |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-compass-heading | ~ 2.1.0    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-compass-heading/releases) | 0.82.* | Yes | API12+ | 2.0.2 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-compass-heading) | 
| @react-native-ohos/react-native-compass-heading | ~ 2.0.3    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-compass-heading/releases) | 0.77.* | No | API12+ | 2.0.2 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-compass-heading) | 
| @react-native-ohos/react-native-compass-heading | ~ 1.5.1    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-compass-heading/releases) | 0.72.* | Yes | API12+ | 1.5.0 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-compass-heading) | 
| @react-native-oh-tpl/react-native-compass-heading | <= 1.5.0-0.0.2@deprecated | [Github Releases(deprecated)](https://github.com/react-native-oh-library/react-native-compass-heading/releases) | 0.72.* | No | API12+ | 1.5.0 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-compass-heading) | 

## 1. Installation and Usage

Go to the project directory and execute the following instruction:

<!-- tabs:start -->

#### npm

```bash
npm install @react-native-ohos/react-native-compass-heading
```

#### yarn

```bash
yarn add @react-native-ohos/react-native-compass-heading
```

<!-- tabs:end -->

The following code shows the basic use scenario of the repository:

> [!WARNING] The name of the imported repository remains unchanged.

```js
import * as React from "react";
import { useState, useEffect } from "react";
import { StyleSheet, View, Text, Button, ScrollView } from "react-native";
import CompassHeading from "react-native-compass-heading";

export function RNCompassHeading() {
  const [heading, setHeading] = useState(0);
  const [accuracy, setAccuracy] = useState(0);

  interface Data {
    heading: number;
    accuracy: number;
  }

  useEffect(() => {
    const degree_update_rate = 3;
    CompassHeading.start(degree_update_rate, (data: Data) => {
      setHeading(data.heading);
      setAccuracy(data.accuracy);
    });
    return () => {
      CompassHeading.stop();
    };
  }, []);

  return (
    <ScrollView>
      <View
        style={{
          width: "100%",
          height: "100%",
          backgroundColor: "white",
          flex: 1,
        }}
      >
        <View style={styles.container}>
          <Text>{"heading: " + heading}</Text>
          <Text>{"headings: " + accuracy}</Text>
        </View>
      </View>
    </ScrollView>
  );
}

const styles = StyleSheet.create({
  container: {
    backgroundColor: "#fff",
    alignItems: "center",
    justifyContent: "center",
    height: 400,
  },
});
```

## 2. Link

|                                      | Is supported autolink  | Supported RN Version |
|--------------------------------------|-----------------------|----------------------|
| ~2.1.0                              |  Yes              |  0.82     |
| ~2.0.3                              |  No              |  0.77     |
| ~1.5.1                              |  Yes             |  0.72     |
| <= 1.5.0-0.0.2@deprecated            |  No              |  0.72     |

Projects using AutoLink need to be configured according to this document, AutoLink framework guide.: https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

If the version you are using supports Autolink and the project has integrated Autolink, you can skip the ManualLink configuration.

<details>
  <summary>ManualLink: This step provides guidance for manually configuring native dependencies.</summary>

Open the `harmony` directory of the HarmonyOS project in DevEco Studio.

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

Currently, two methods are available:

- Use the HAR file.
- Directly link to the source code.

Method 1 (recommended): Use the HAR file.

> [!TIP] The HAR file is stored in the `harmony` directory in the installation path of the third-party library.

Open `entry/oh-package.json5` file and add the following dependencies:

```json
"dependencies": {
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony",
    "@react-native-ohos/react-native-compass-heading": "file:../../node_modules/@react-native-ohos/react-native-compass-heading/harmony/compass_heading.har"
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

### 2.3. Configuring CMakeLists and Introducing RNCompassHeadingPackage

> If you are using version <= 1.5.0-0.0.2, please skip this chapter.

Open `entry/src/main/cpp/CMakeLists.txt` and add the following code:

```diff
+ set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")

# RNOH_BEGIN: manual_package_linking_1
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-compass-heading/src/main/cpp" ./compass_heading)
# RNOH_END: manual_package_linking_1

# RNOH_BEGIN: manual_package_linking_2
+ target_link_libraries(rnoh_app PUBLIC rnoh_compass_heading)
# RNOH_END: manual_package_linking_2
```

Open `entry/src/main/cpp/PackageProvider.cpp` and add the following code:

```diff
#include "RNOH/PackageProvider.h"
#include "generated/RNOHGeneratedPackage.h"
+ #include "RNCompassHeadingPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
      std::make_shared<RNOHGeneratedPackage>(ctx),
+     std::make_shared<RNCompassHeadingPackage>(ctx)
    };
}
```

### 2.4. Introducing RNCompassHeadingPackage to ArkTS

Open the `entry/src/main/ets/RNPackagesFactory.ts` file and add the following code:

```diff
  ...
+ import {RNCompassHeadingPackage} from '@react-native-ohos/react-native-compass-heading/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
+   new RNCompassHeadingPackage(ctx)
  ];
}
```
</details>

## 2.5. Running

Click the `sync` button in the upper right corner.

Alternatively, run the following instruction on the terminal:

```bash
cd entry
ohpm install
```

Then build and run the code.

## 3. Constraints

### 3.1. Compatibility

This document is verified based on the following versions:

1. RNOH: 0.72.96; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
2. RNOH: 0.72.33; SDK: HarmonyOS NEXT B1; IDE: DevEco Studio: 5.0.3.900; ROM: Next.0.0.71;
3. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
4. RNOH: 0.82.1; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

## 4. Static Methods

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

| Name  | Description   | Type                                                  | Required | Platform    | HarmonyOS Support |
| ----- | ------------- | ----------------------------------------------------- | -------- | ----------- | ----------------- |
| start | start compass | (filter: number, callback: CompassCallback) | yes      | Android/iOS | yes               |
| stop  | stop compass  | void                                                  | no       | Android/iOS | yes               |

**start(filter, callback)**

| Name               | Description               | Type                                          | Required | Platform    | HarmonyOS Support |
| ------------------ | ------------------------- | --------------------------------------------- | -------- | ----------- | ----------------- |
| filter | compass refresh threshold | number                                        | yes      | Android/iOS | yes               |
| callback           | compass callback          | ({heading: number;accuracy: number;}) => void | yes      | Android/iOS | yes               |

## 5. Known Issues

## 6. Others

## 7. License

This project is licensed under [The MIT License (MIT)](https://github.com/firofame/react-native-compass-heading/blob/master/LICENSE).
