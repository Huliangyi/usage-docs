> Template version: v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-clippath(CAPI)</code> </h1>
</p>

This project is based on [react-native-clippathview](https://github.com/Only-IceSoul/react-native-clippath) .

This third-party library has been migrated to Gitcode and is now available for direct download from npm, the new package name is: `@react-native-ohos/react-native-clippathview`, The version correspondence details are as follows:

| Name                                           | Version                   | Release Information                                          | Supported RN Version | Supported Autolink | Compile API Version | Community Baseline Version | npm Address                                                  |
| ---------------------------------------------- | ------------------------- | ------------------------------------------------------------ | -------------------- | ------------------ | ------------------- | -------------------------- | ------------------------------------------------------------ |
| @react-native-ohos/react-native-clippathview   | ~ 1.3.0                   | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-clippath/releases) | 0.82.*               | 是                 | API12+              | 1.1.8                      | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-clippathview) |
| @react-native-ohos/react-native-clippathview   | ~ 1.2.0                   | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-clippath/releases) | 0.77.*               | 否                 | API12+              | 1.1.8                      | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-clippathview) |
| @react-native-ohos/react-native-clippathview   | ~ 1.1.9                   | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-clippath/releases) | 0.72.*               | 是                 | API12+              | 1.1.8                      | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-clippathview) |
| @react-native-oh-tpl/react-native-clippathview | <= 1.1.8-0.1.6@deprecated | [Github Releases(deprecated)](https://github.com/react-native-oh-library/react-native-clippath/releases) | 0.72.*               | 否                 | API12+              | 1.1.8                      | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-clippathview) |

## 1. Installation and Usage

Go to the project directory and execute the following instruction:

<!-- tabs:start -->

#### **npm**

```bash
npm install @react-native-ohos/react-native-clippathview
```

#### **yarn**

```bash
yarn add @react-native-ohos/react-native-clippathview
```

<!-- tabs:end -->

The following code shows the basic use scenario of the repository:

> [!WARNING] The name of the imported repository remains unchanged.

```jsx
import { View, Text, ScrollView } from "react-native";
import React from "react";
import { ClipPathView } from "react-native-clippathview";

export default function index() {
  const viewBox = [0, 0, 400, 400];
  const path = "M 0 0 L 400 0 L 0 400 L 400 400 Z";

  return (
    <ScrollView style={{ width: "100%", height: "100%" }}>
      <ClipPathView d={path} style={{ backgroundColor: "#ff0" }}>
        <Text style={{ height: 800, fontSize: 26 }}>
          MMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMM
        </Text>
      </ClipPathView>
    </ScrollView>
  );
}
```

## 2. Link

|                                      | Is supported autolink  | Supported RN Version |
|--------------------------------------|-----------------------|----------------------|
| ~1.3.0 | Yes | 0.82 |
| ~1.2.0                               |  No              |  0.77     |
| ~1.1.9                               |  Yes             |  0.72     |
| <= 1.1.8-0.1.6@deprecated            |  No              |  0.72     |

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
    "@react-native-ohos/react-native-clippathview": "file:../../node_modules/@react-native-ohos/react-native-clippathview/harmony/clipPath.har"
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


### 2.3 Configuring CMakeLists and Introducing ClipPathViewPackage

> If you are using version <= 1.1.8-0.1.6, please skip this chapter.

Open `entry/src/main/cpp/CMakeLists.txt` and add the following code:

```diff
+ set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")

# RNOH_BEGIN: manual_package_linking_1
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-clippathview/src/main/cpp" ./clippath)
# RNOH_END: manual_package_linking_1

# RNOH_BEGIN: manual_package_linking_2
+ target_link_libraries(rnoh_app PUBLIC rnoh_clip_path )
# RNOH_END: manual_package_linking_2
```

Open `entry/src/main/cpp/PackageProvider.cpp` and add the following code:

```diff
#include "RNOH/PackageProvider.h"
#include "generated/RNOHGeneratedPackage.h"
+ #include "ClipPathViewPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
        std::make_shared<RNOHGeneratedPackage>(ctx),
+       std::make_shared<ClipPathViewPackage>(ctx)
    };
}
```

### 2.4 Introducing  ClipPathPackage to ArkTS

Open the `entry/src/main/ets/RNPackagesFactory.ts` file and add the following code:

```diff
  ...
+ import { ClipPathPackage } from '@react-native-ohos/react-native-clippathview/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
+   new ClipPathPackage(ctx),
  ];
}
```
</details>

## 2.5 Running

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
4. RNOH: 0.82.1; SDK: HarmonyOS 6.0.1 Release SDK; IDE: DevEco Studio 6.0.1 Release; ROM: 6.0.0.120 SP7;

## 4. Properties

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

| Name                 | Description                                                  | Type              | Required | Platform    | HarmonyOS Support |
| -------------------- | ------------------------------------------------------------ | ----------------- | -------- | ----------- | ----------------- |
| svgKey               | Unique key.                                                  | string            | No       | Web         | No                |
| d                    | Path shape defined by a series of commands (SVG path data).  | string            | No       | iOS/Android | Yes               |
| viewBox              | Defines the position and dimensions in user space.           | Array<Number>(4)  | No       | iOS/Android | Yes               |
| align                | **align** of the **preserveAspectRatio** property.           | string            | No       | iOS/Android | Yes               |
| aspect               | **meetOrSlice** of the **preserveAspectRatio** property.     | meet/slice/none   | No       | iOS/Android | Yes               |
| fillRule             | Path fill rule.                                              | nonzero/evenodd   | No       | iOS/Android | Yes               |
| strokeWidth          | Path stroke width.                                           | number            | No       | iOS/Android | Yes               |
| strokeCap            | Shape of the ends of open paths.                             | butt/round/square | No       | iOS/Android | Yes               |
| strokeJoin           | Shape used at corners of paths.                              | bevel/miter/round | No       | iOS/Android | Yes               |
| strokeMiter          | Miter length when **strokeJoin** is **miter**.               | number            | No       | iOS/Android | Yes               |
| strokeStart          | Percentage of the starting point of the **CAShapeLayer** stroke to the total path on iOS. The default value is **0**. | number            | No       | iOS/Android | Yes               |
| strokeEnd            | Percentage of the ending point of the **CAShapeLayer** stroke to the total path on iOS. The default value is **1**. If the value is less than or equal to that of **strokeStart**, no content is drawn. | number            | No       | iOS/Android | Yes               |
| translateZ           | Sets the positioning layer depth (similar to index).         | number            | No       | iOS/Android | Yes               |
| transX               | Horizontal translation in a 2D plane.                        | number            | No       | iOS/Android | Yes               |
| transY               | Vertical translation in a 2D plane.                          | number            | No       | iOS/Android | Yes               |
| transPercentageValue | Whether **transX** and **transY** use percentage values.     | boolean           | No       | iOS/Android | Yes               |
| rot                  | Rotation of an element around a specific point.              | number            | No       | iOS/Android | Yes               |
| rotO                 | position of the rotation origin.                             | number            | No       | iOS/Android | Yes               |
| rotOx                | Horizontal position of the rotation origin.                  | number            | No       | iOS/Android | Yes               |
| rotOy                | Vertical position of the rotation origin.                    | number            | No       | iOS/Android | Yes               |
| rotPercentageValue   | Whether **rotOx** and **rotOy** use percentage values.       | boolean           | No       | iOS/Android | Yes               |
| sc                   | Uniform scaling of an element.                               | number            | No       | iOS/Android | Yes               |
| scX                  | X-axis scaling.                                              | number            | No       | iOS/Android | Yes               |
| scY                  | Y-axis scaling.                                              | number            | No       | iOS/Android | Yes               |
| scO                  | Scaling origin point.                                        | number            | No       | iOS/Android | Yes               |
| scOx                 | Horizontal position of the scaling origin.                   | number            | No       | iOS/Android | Yes               |
| scOy                 | Vertical position of the scaling origin.                     | number            | No       | iOS/Android | Yes               |
| scPercentageValue    | Whether **scO**, **scOx**, and **scOy** use percentage values. | boolean           | No       | iOS/Android | Yes               |

## 5. Static Methods 

## 6. APIs 

## 7. Known Issues

## 8. Others

## 9. License

This project is licensed under [The MIT License (MIT)](https://github.com/Only-IceSoul/react-native-clippath/blob/main/LICENSE).