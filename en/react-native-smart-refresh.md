# <center>react-native-smart-refresh</center>

This project is based on [react-native-smart-refresh](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-smart-refresh).

Please check the release information of the corresponding version at the third-party library's Releases page:

| Name | Version | Release Information | Supported RN Version | Supported Autolink | Compile API Version | Community Baseline Version | npm Address     |
| --------------| -------------- | ------------------------------ | ------------- |--------------------|------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-smart-refresh |  ~ 1.1.7    | [Gitcode Releases](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-smart-refresh/releases) | 0.72/0.77 | No                 | API12+ | 1.1.6 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-smart-refresh) |

## Introduction

The react-native-smart-fresh component is used to implement pull-to-refresh and pull-up-to-load-more functionalities in React Native applications. It supports custom refresh/loading animations, flexible style configuration, adapts to multi-terminal interaction logic, and provides a smooth refresh and loading experience for mobile applications.

## Installation

Go to the project directory and execute the following instruction:

**npm**

```bash
npm install @react-native-ohos/react-native-smart-refresh
```

**yarn**

```bash
yarn add @react-native-ohos/react-native-smart-refresh
```

## Link

|          | Supported Autolink  | Supported RN Version |
|----------|------------------|-----------|
| ~ 1.1.7  |       No         | 0.72/0.77 |

Projects using AutoLink need to be configured according to this document. Autolink framework guide: https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

First, you need to open the HarmonyOS project `harmony` in the project using DevEco Studio.

### 1. Overrides RN SDK

To ensure the project depends on the same version of RN SDK, you need to add an overrides field in the `oh-package.json5` at the project root directory, pointing to the RN SDK version the project needs to use. The replacement version can be a specific version number, a fuzzy version, or a local HAR package or source code directory.

For information about this field, please read the [official documentation](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides-V5/ide-oh-package-json5-V5#zh-cn_topic_0000001792256137_overrides)

```json
{
  "overrides": {
    "@rnoh/react-native-openharmony": "^0.72.38" // ohpm online version
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony.har" // path to local har package
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony" // path to source code
  }
}
```

### 2. Import native code

There are currently two methods:

- Import via har package;
- Directly link source code.

Method 1: Import via har package (Recommended)

> [!TIP] The har package is located in the `harmony` folder of the third-party library installation path.

Open `entry/oh-package.json5` and add the following dependencies:

```json
"dependencies": {
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony",
    "@react-native-ohos/react-native-smart-refresh": "file:../../node_modules/@react-native-ohos/react-native-smart-refresh/harmony/smart_refresh.har"
  }
```

Click the `sync` button in the upper right corner

Or execute in the terminal:

```bash
cd entry
ohpm install
```

Method 2: Directly link source code

> [!TIP] To use directly linking source code, please refer to [Direct Source Code Linking Guide](/zh-cn/link-source-code.md)

### 3. Configure CMakeLists and import SmartRefreshPackage

Open `entry/src/main/cpp/CMakeLists.txt` and add:

```diff
project(rnapp)
cmake_minimum_required(VERSION 3.4.1)
set(RNOH_APP_DIR "${CMAKE_CURRENT_SOURCE_DIR}")
+ set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")
set(RNOH_CPP_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../../../../../../react-native-harmony/harmony/cpp")

# RNOH_BEGIN: manual_package_linking_1
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-smart-refresh/src/main/ets/cpp" ./smart_refresh)
# RNOH_END: manual_package_linking_1

# RNOH_BEGIN: manual_package_linking_2
+ target_link_libraries(rnoh_app PUBLIC rnoh_smart_refresh)
# RNOH_END: manual_package_linking_2
```

Open `entry/src/main/cpp/PackageProvider.cpp` and add:

```diff
#include "RNOH/PackageProvider.h"
#include "generated/RNOHGeneratedPackage.h"
+ #include "SmartRefreshPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
        std::make_shared<RNOHGeneratedPackage>(ctx),
+       std::make_shared<SmartRefreshPackage>(ctx),
    };
}
```

### 4. Introducing RNSmartRefresh and RNSmartRefreshHeader Component to ArkTS
Find `function buildCustomRNComponent()`, which is usually located in `entry/src/main/ets/pages/index.ets` or `entry/src/main/ets/rn/LoadBundle.ets`, and add the following code:

```diff
  ...
+ import { RN_SMART_REFRESH,RNSmartRefresh,RN_SMART_REFRESH_HEADER,RNSmartRefreshHeader } from '@react-native-ohos/react-native-smart-refresh';

@Builder
export function buildCustomRNComponent(ctx: ComponentBuilderContext) {
  ...
+ if (ctx.componentName === RN_SMART_REFRESH) {
+   RNSmartRefresh({
+     ctx:ctx.rnComponentContext,
+     tag:ctx.tag,
+   })
+ }
+ else if (ctx.componentName === RN_SMART_REFRESH_HEADER) {
+   RNSmartRefreshHeader({
+     ctx:ctx.rnComponentContext,
+     tag:ctx.tag,
+   })
+ }
...
}
...
```

### 5. Import SmartRefreshPackage on the ArkTs side

Open `entry/src/main/ets/RNPackagesFactory.ts` and add:

```diff
import type {RNPackageContext, RNPackage} from '@rnoh/react-native-openharmony/ts';
+ import { SmartRefreshPackage } from '@react-native-ohos/react-native-smart-refresh/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
+   new SmartRefreshPackage(ctx)
  ];
}
```

## Run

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

1. RNoH：0.72.133-1; SDK：HarmonyOS 6.0.2.57 (API Version 22); IDE：DevEco Studio 6.0.1.112; ROM：5.1.1.45;
2. RNoH：0.72.133-1; SDK：HarmonyOS 6.0.2.57 (API Version 22); IDE：DevEco Studio 6.0.1.112; ROM：5.0.0.102;
3. RNoH：0.77.18-1; SDK：HarmonyOS 6.0.2.57 (API Version 22); IDE：DevEco Studio 6.0.1.112; ROM：5.1.1.45;
4. RNoH：0.77.18-1; SDK：HarmonyOS 6.0.2.57 (API Version 22); IDE：DevEco Studio 6.0.1.112; ROM：5.0.0.102;
  
## Example

The following code shows the basic use scenario of the repository:

> [!WARNING] The name of the imported repository remains unchanged.

```javascript
import React, { useState, useRef } from "react";
import { View, Text, FlatList } from "react-native";
import SmartFreshView from "react-native-smart-fresh";

const App = () => {
  const [data, setData] = useState([1, 2, 3, 4, 5]);
  const freshRef = useRef<SmartFreshView>(null);

  const onRefresh = () => {
    setTimeout(() => {
      setData([...Array(5).keys()].map(i => i + Math.random()));

      freshRef.current?.finishRefresh();
    }, 1500);
  };

  const onLoadMore = () => {
    setTimeout(() => {
      setData([...data, ...Array(3).keys()].map(i => i + Math.random()));

      freshRef.current?.finishLoadMore(false);
    }, 1500);
  };

  return (
    <View style={{ flex: 1 }}>
      <SmartFreshView
        ref={freshRef}
        onRefresh={onRefresh}
        onLoadMore={onLoadMore}
        hasMoreData={true}
        refreshText="Pull to refresh"
        refreshingText="Refreshing..."
        loadMoreText="Pull up to load more"
        loadingMoreText="Loading..."
      >
        <FlatList
          data={data}
          renderItem={({ item }) => (
            <View style={{ height: 60, alignItems: "center", justifyContent: "center" }}>
              <Text>list item {item}</Text>
            </View>
          )}
          keyExtractor={(item) => item.toString()}
        />
      </SmartFreshView>
    </View>
  );
};

export default App;
```

### Components

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **Yes**, it means that the OpenHarmony platform supports this property; **No** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

### SmartRefresh

| Name         | Parameter Type                 | Required  | Platform  | OpenHarmony Platform Support |Description|
|------------|------------|----------------------|------|-----|----------------|
| style | `Object` | No  | all | Yes | Container style, default to { flex: 1 } on Android, { position: 'absolute', left: 0, top: 0, right: 0 } on iOS |
| onRefresh | `() => void` | No  | all | Yes | Callback function triggered on refresh |
| onChangeState | `(event: {nativeEvent: {state: number}}) => void`| No  | all | Yes | Callback triggered when state changes |
| onChangeOffset | `(event: {nativeEvent: {offset: number}}) => void` | No  | all | Yes | Callback triggered when pull-down offset changes |
| refreshing | `boolean` | No  | all | Yes | Whether it is currently refreshing, default false |

### SmartRefreshHeader

| Name         | Parameter Type                 | Required  | Platform  | OpenHarmony Platform Support |Description|
|------------|------------|----------------------|------|-----|----------------|
| style | `Object` |  No  | all | Yes | Header style, default height is 100 |

### RefreshNormalHeader

| Name         | Parameter Type                 | Required  | Platform  | OpenHarmony Platform Support |Description|
|------------|------------|----------------------|------|-----|----------------|
| refreshing | `boolean` | Yes  | all | Yes | 	Whether it is currently refreshing |
| onRefresh | `(state: number) => void` | No  | all | Yes | Callback triggered on refresh |
| activityIndicatorProps | `Object`| No  | all | Yes | Props for the ActivityIndicator component |
| arrowIcon | `ImageSource` | No  | all | Yes | Custom arrow icon |
| containerStyle | `Object` | No  | all | Yes | Container style，default false |
| titleStyle | `Object` | No  | all | Yes | Title text style |
| timeStyle | `Object` | No  | all | Yes | Time text style |
| leftContainerStyle | `Object`| No  | all | Yes | Left container style |
| rightContainerStyle | `Object` | No  | all | Yes | Right container style |
| imageStyle | `Object` | No  | all | Yes | Image style |

### RefreshAnimateHeaderLottie

| Name         | Parameter Type                 | Required  | Platform  | OpenHarmony Platform Support |Description|
|------------|------------|----------------------|------|-----|----------------|
| refreshing | `boolean` | Yes  | all | Yes | Whether it is currently refreshing |
| onRefresh | `(state: number) => void` | No  | all | Yes | Callback triggered on refresh |
| source | `LottieSource` | No  | all | Yes | Lottie animation JSON resource |
| containerStyle | `Object`| No  | all | Yes | Container style |
| lottieStyle | `Object` | No  | all | Yes | Lottie animation style, default height is 80 |
| lottieOptions | `Object` | No  | all | Yes | Additional configuration options for the Lottie component |

## Known Issues

## Other
  
## Directory Structure
````
/rntpc_react-native-smart-fresh  # Project root
├── harmony              # HarmonyOS adaptation code
│    └─ smart-fresh.har          # HAR package
│    └─ smart-fresh              # Core HarmonyOS adaptation
│          └─ index.ets    # Entry point for HarmonyOS adaptation
│          └─ src/main/ets  
│              └─ SmartFreshView  # Core refresh component implementation
├── src                  # React Native code
│    └─ index.tsx  # Main entry file
│    └─ SmartFreshViewNativeComponent.ts # Type definitions
│    └─ utils.ts # Utility functions
├── README.md           # English documentation
└── README_zh.md   # Chinese documentation
````
  
## How to Contribute

If you find any problem when using the project, submit an [Issue](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-smart-refresh/issues)or a[PR](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-smart-refresh/pulls).
  
## License

The repository is based on [MIT License](https://github.com/gaokaikai/react-native-smart-refresh/blob/master/package.json).
