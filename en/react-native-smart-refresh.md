# <center>react-native-smart-refresh</center>

This project is based on [react-native-smart-refresh](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-smart-refresh).

This third-party library has been migrated to Gitcode and is Now available for direct download from npm, the new package name is: `@react-native-ohos/react-native-smart-refresh`, The version correspondence details are as follows:

| Name | Version | Release Information | Supported RN Version | Supported Autolink | Compile API Version | Community Baseline Version | npm Address     |
| --------------| -------------- | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-smart-refresh |  ~ 1.1.7    | [Gitcode Releases](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-smart-refresh/releases) | 0.72，0.77 | 否 | API12+ | 1.1.6 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-smart-refresh) |

## Introduction

The react-native-smart-fresh component is used to implement pull-to-refresh and pull-up-to-load-more functionalities in React Native applications. It supports custom refresh/loading animations, flexible style configuration, adapts to multi-terminal interaction logic, and provides a smooth refresh and loading experience for mobile applications.

The HarmonyOS-side implementation of this repository depends on the native code of [@react-native-ohos/react-native-smart-refresh文档](https://gitcode.com/OpenHarmony-RN/usage-docs/blob/master/en/lottie-react-native.md). If these libraries have already been introduced in your HarmonyOS project, you do not need to introduce them again, and you can skip the steps in this section and use them directly.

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

|         Repository Version         | Supported Autolink  | Supported RN Version |
|------------|------------------|-----------|
| ~ 1.1.7  |       No         | 0.72/0.77 |

Projects using AutoLink need to be configured according to this document, AutoLink framework guide: https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

If the version you are using supports Autolink and the project has integrated Autolink, you can skip the ManualLink configuration.

<details>
  <summary>ManualLink: This step provides guidance for manually configuring native dependencies.</summary>

Open the `harmony` directory of the OpenHarmony project in DevEco Studio.

### 2.1. Overrides RN SDK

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
    "@react-native-ohos/react-native-smart-fresh": "file:../../node_modules/@react-native-ohos/react-native-smart-fresh/harmony/smart-fresh.har"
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

### 2.3. Configuring CMakeLists and Introducing SmartFreshPackage

Open `entry/src/main/cpp/CMakeLists.txt` and add the following code:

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
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-smart-fresh/src/main/cpp" ./smart-fresh)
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
+ target_link_libraries(rnoh_app PUBLIC rnoh_smart_fresh)
# RNOH_END: manual_package_linking_2
```

Open `entry/src/main/cpp/PackageProvider.cpp` and add the following code:

```diff
#include "RNOH/PackageProvider.h"
#include "SamplePackage.h"
+ #include "SmartFreshPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
      std::make_shared<SamplePackage>(ctx),
+     std::make_shared<SmartFreshPackage>(ctx)
    };
}
```

### 2.4. Introducing SmartFresh Component to ArkTS

Find **function buildCustomComponent()**, which is usually located in `entry/src/main/ets/pages/index.ets` or `entry/src/main/ets/rn/LoadBundle.ets`, and add the following code:

```diff
  ...
+ import { SmartFreshView, SMART_FRESH_TYPE } from "@react-native-ohos/react-native-smart-fresh"

@Builder
export function buildCustomRNComponent(ctx: ComponentBuilderContext) {
  ...
+ if (ctx.componentName === SMART_FRESH_TYPE) {
+   SmartFreshView({
+     ctx: ctx.rnComponentContext,
+     tag: ctx.tag
+   })
+ }
 ...
}

> [!TIP] This repository uses a hybrid architecture and requires the component name to be specified.

在`entry/src/main/ets/pages/index.ets` 或 `entry/src/main/ets/rn/LoadBundle.ets` 找到常量 `arkTsComponentNames` 在其数组里添加组件名

```diff
const arkTsComponentNames: Array<string> = [
  SampleView.NAME,
  GeneratedSampleView.NAME,
  PropsDisplayer.NAME,
+ SMART_FRESH_TYPE
  ];
```

### 2.5. Introducing SmartFreshPackage Component to ArkTS

Open the file `entry/src/main/ets/RNPackagesFactory.ts` and add:

> [!TIP] Required for version `1.0.1-0.1.5` and above.
```diff
  ...

+ import {SmartFreshPackage} from '@react-native-ohos/react-native-smart-fresh/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
+    new SmartFreshPackage(ctx)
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

This document is verified based on the following versions:

1. RNoH：0.72.133-1; SDK：HarmonyOS 6.0.2.57 (API Version 22); IDE：DevEco Studio 6.0.1.112; ROM：5.1.1.45;
2. RNoH：0.72.133-1; SDK：HarmonyOS 6.0.2.57 (API Version 22); IDE：DevEco Studio 6.0.1.112; ROM：5.0.0.102;
3. RNoH：0.77.18-1; SDK：HarmonyOS 6.0.2.57 (API Version 22); IDE：DevEco Studio 6.0.1.112; ROM：5.1.1.45;
4. RNoH：0.77.18-1; SDK：HarmonyOS 6.0.2.57 (API Version 22); IDE：DevEco Studio 6.0.1.112; ROM：5.0.0.102;

### Permission Requirements

- There are no special permission requirements. If your refresh logic involves network requests (such as fetching the latest data), you need to add network permissions in 
  `entry/src/main/module.json5` file:

```json
    requestPermissions: [
  {
    name: "ohos.permission.INTERNET",
  },
],
```

- If the JSON file used has dependent image resources or uses the imageAssetsFolder property, the resource files need to be placed in the corresponding path under the OpenHarmony project rawfile directory.

rawfile path: `entry/src/main/resources/rawfile`
  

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
        hasMoreData={true} // 是否还有更多数据
        refreshText="下拉刷新"
        refreshingText="正在刷新..."
        loadMoreText="上拉加载更多"
        loadingMoreText="正在加载..."
      >
        <FlatList
          data={data}
          renderItem={({ item }) => (
            <View style={{ height: 60, alignItems: "center", justifyContent: "center" }}>
              <Text>列表项 {item}</Text>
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

If you find any problem when using react-native-smart-refresh, submit an [Issue](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-smart-refresh/issues)or a[PR](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-smart-refresh/pulls).
  
## License

This project is based on [The MIT License (MIT)](https://github.com/gaokaikai/react-native-smart-refresh)@1.1.6. Feel free to enjoy and contribute to the open source community.
