> 文档模板：v0.4.1

# <center>@react-native-community/toolbar-android</center>

This project is based on [@react-native-community/toolbar-android](https://github.com/react-native-community/toolbar-android) development.

| Third-party Library Name | Third-party Library Version | Release Information | Supported RN Version | Autolink | Compile API Version | Community Baseline Version | npm Address |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/toolbar-android  | ~ 0.3.0      | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_toolbar-android/releases) | 0.61.* | No | API12+ | 0.2.1 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/toolbar-android) |


## Introduction

toolbar-android provides a top toolbar component with a title, navigation icons, and action buttons.

## Download and Installation

Projects using the RNOH0.61 framework need to be configured according to this document. RNOH0.61 Framework Guidance Document: https://gitcode.com/CPF-RN/usage-docs/blob/br_rnoh0.61/en/rnoh0.61_usage.md

Enter the project directory and enter the following command:

**npm**

```bash
npm install @react-native-ohos/toolbar-android
```

**yarn**

```bash
yarn add @react-native-ohos/toolbar-android
```

## Link

|                                      | Whether autolink is supported | RN framework version |
|--------------------------------------|-----------------------------|------------|
| ~ 0.3.0                            |  No              |  0.61     |

Projects using AutoLink need to configure according to this document. Autolink framework guidance document: https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

First, you need to open the HarmonyOS project `harmony` in the project using DevEco Studio.

### 1. Overrides RN SDK

In order for the project to depend on the same version of the RN SDK, you need to add the overrides field in the `oh-package.json5` file in the project root directory, pointing to the RN SDK version that the project needs to use. The replacement version can be a specific version number, a fuzzy version, or a locally existing HAR package or source code directory.

For the function of this field, please refer to the [official explanation](https://developer.huawei.com/consumer/en/doc/harmonyos-guides-V5/ide-oh-package-json5-V5#en-us_topic_0000001792256137_overrides)

```json
{
  "overrides": {
    "@rnoh/react-native-openharmony": "^0.77.64" // ohpm online version
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony.har" // Pointing to the local har package path
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony" // Pointing to the source code path
  }
}
```

### 2. Introduce Native Code

Currently there are two methods:

- Import via har package;
- Directly link source code.

Method 1: Import via har package (recommended)

> [!TIP] The har package is located in the `harmony` folder of the third-party library installation path.

Open `entry/oh-package.json5` and add the following dependency

```json
"dependencies": {
    "@react-native-ohos/toolbar-android": "file:../../node_modules/@react-native-ohos/toolbar-android/harmony/toolbar_android.har"
  }
```

Click the `sync` button in the upper right corner

Or execute in the command line terminal:
```bash
cd entry
ohpm install
```

Method 2: Directly link source code

> [!TIP] If you need to use direct source code linking, please refer to [Direct Source Code Linking Instructions](https://gitcode.com/OpenHarmony-RN/usage-docs/blob/master/zh-cn/link-source-code.md)

### 3. Configure CMakeLists and Import ToolbarAndroidPackage

Open `entry/src/main/cpp/CMakeLists.txt` and add:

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
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/toolbar-android/src/main/cpp" ./toolbar-android)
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
+ target_link_libraries(rnoh_app PUBLIC rnoh_toolbar_android)
# RNOH_END: manual_package_linking_2
```

Open `entry/src/main/cpp/PackageProvider.cpp` and add:

```diff
#include "RNOH/PackageProvider.h"
#include "SamplePackage.h"
+ #include "ToolbarAndroidPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
  return {
    std::make_shared<SamplePackage>(ctx),
+     std::make_shared<ToolbarAndroidPackage>(ctx),
  };
}
```

### 4. Import RNCToolbarAndroid Component on ArkTS Side

Find **function buildCustomComponent()**, usually located in `entry/src/main/ets/pages/index.ets` or `entry/src/main/ets/rn/LoadBundle.ets`, and add:

```diff
  ...
+ import { RNCToolbarAndroid} from '@react-native-ohos/toolbar-android/src/main/ets/RNCToolbarAndroid'

@Builder
export function buildCustomRNComponent(ctx: ComponentBuilderContext) {
  ...
  +   if (ctx.componentName === RNCToolbarAndroid.NAME) {
  +     RNCToolbarAndroid({
  +      ctx: ctx.rnComponentContext,
  +      tag: ctx.tag
  +     })
  +   }
  ...
}
```

> [!TIP] This library uses a mixed scheme, so you need to add the component name.

In `entry/src/main/ets/pages/index.ets` or `entry/src/main/ets/rn/LoadBundle.ets`, find the constant `arkTsComponentNames` and add the component name to its array.

```diff
const arkTsComponentNames: Array<string> = [
  SampleView.NAME,
  GeneratedSampleView.NAME,
  PropsDisplayer.NAME,
+ RNCToolbarAndroid.NAME
  ];
```

### 5. Import ToolbarAndroidPackage on ArkTS Side

Open `entry/src/main/ets/RNPackagesFactory.ts` and add:

```diff
  ...
  + import {ToolbarAndroidPackage} from '@react-native-ohos/toolbar-android/src/main/ets/ToolbarAndroidPackage';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
  +   new ToolbarAndroidPackage(ctx)
  ];
}
```

### Run

Click the `sync` button in the upper right corner

Or execute in the command line terminal:
```bash
cd entry
ohpm install
```

Then compile and run.


## Constraints and Limitations

### Compatibility

The content of this document is based on the following versions verified:

1. RNOH: 0.61; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

## Usage Example

The following code demonstrates the basic usage scenario of this library:

> [!WARNING] When using, the imported library name remains unchanged.

```javascript
import React, { useState } from "react";
import { StyleSheet, View, Text } from "react-native";
import ToolbarAndroid from "@react-native-community/toolbar-android";
function App({}): JSX.Element {
  const [state, setState] = useState<{
    message?: string;
  }>({
    message: undefined,
  });

  const { message } = state;

  return (
    <View style={styles.container}>
      <ToolbarAndroid
        navIcon={require("./assets/ic_menu_black_24dp.png")}
        logo={require("./assets/icon_app.png")}
        title={"ToolbarAndroid Example"}
        subtitle={"ToolbarAndroid Subtitle"}
        titleColor={"#FFFFFF"}
        subtitleColor={"#FF00FF"}
        contentInsetStart={10}
        contentInsetEnd={10}
        rtl={false}
        style={styles.toolbar}
        actions={[
          {
            title: "Action1",
            icon: require("./assets/icon_phone.png"),
            show: "ifRoom",
            showWithText: true,
          },
        ]}
        overflowIcon={require("./assets/relay.png")}
        onIconClicked={() => setState({ message: "Clicked nav icon" })}
        onActionSelected={(position: number) =>
          setState({ message: `Clicked Menu-${position}` })
        }
      />
      <View style={styles.centerContainer}>
        <Text style={styles.headText}>
          Click nav or action icon will trigger some events!
        </Text>
        <Text style={styles.contentText}>{message}</Text>
      </View>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
  },
  toolbar: {
    backgroundColor: "#E9EAED",
    height: 56,
  },
  centerContainer: {
    flex: 1,
    justifyContent: "center",
    alignItems: "center",
    backgroundColor: "#F5FCFF",
  },
  headText: {
    fontSize: 16,
  },
  contentText: {
    fontSize: 18,
    fontWeight: "bold",
    color: "#ff681f",
  },
});

export default App;
```
## Interface Description

> [!TIP] The "Platform" column indicates the platforms supported by this property in the original third-party library.
> [!TIP] The "HarmonyOS Support" column being "yes" indicates that the HarmonyOS platform supports this property; "no" indicates not supported; "partially" indicates partial support. The usage method is consistent across platforms, and the effect corresponds to iOS or Android effects.

### Properties

Inherits [View Props](https://reactnative.dev/docs/view#props).

| Name                           | Parameter Type    |  Required        | Platform | HarmonyOS Platform Support | Description |
|------------------------------|--------------------|---------------|------|------------------|---------------|
| actions           | object array: {title: string,icon: ImageSource,show: enum('always', 'ifRoom', 'never'),showWithText: bool}| No | Android  | Yes | Set possible actions on the toolbar in the action menu. These actions are displayed as icons or text on the right side of the widget. If there is not enough space, they will be placed in the "overflow" menu. |
| contentInsetStart | number | No | Android  | Yes | Set the content inset of the toolbar's start edge.|
| contentInsetEnd   | number | No | Android  | Yes | Set the content inset of the toolbar's end edge.|
| logo              | ImageSource | No | Android  | Yes | Set the toolbar logo. |
| navIcon           | ImageSource  | No | Android  | Yes |  Set the navigation icon.|
| onActionSelected  | function | No | Android  | Yes | Callback function called when an action is selected. The only argument passed to the callback is the position of the action in the actions array.|
| onIconClicked     | function | No | Android  | Yes | Callback function called when the icon is clicked.| 
| overflowIcon      | ImageSource | No | Android  | Yes | Set the overflow icon.|
| rtl               | bool  | No | Android | Yes |Used to set the toolbar direction to right-to-left.| 
| subtitle          | string | No | Android | Yes | Set the toolbar subtitle.| 
| subtitleColor     | string | No | Android | Yes | Set the toolbar subtitle color.| 
| title             | string | No | Android | Yes |Set the toolbar title.|
| titleColor        | string | No | Android | Yes |  Set the toolbar title color.|
### Props of ImageSource

| Name                           | Parameter Type    |  Required        | Platform | HarmonyOS Platform Support | Description |
|------------------------------|--------------------|---------------|------|------------------|---------------|
| uri    |  string | Yes      | android  | Yes               | Load image from URL, for example require('./some_icon.png') |
| width  |  number | No       | android  | Yes               | Image width |
| height |  number | No       | android  | Yes               | Image height |

## Outstanding Issues

## Others

## Directory Structure
````
/rntpc_toolbar-android  # 项目根目录
├── example  # 示例工程
├── harmony  # 鸿蒙适配代码
│    └─ toolbar_android.har  # har包
│    └─ toolbar_android  # 鸿蒙适配核心代码
│          └─ index.ets  # 鸿蒙适配代码入口    
│          └─ src/main/ets  
│              └─ Toolbar.ets  # 功能实现  
├── js
│    └─ ToolbarAndroid.harmony.js  # 入口文件
├── README.md  # 中文安装使用方法
├── README_en.md  # 英文安装使用方法
├── package.json  # 包配置                
````
   
## Contribute Code

If you encounter any issues during use, you can submit an [Issue](https://gitcode.com/openharmony-sig/rntpc_toolbar-android/issues); of course, we also very much welcome submitting a [PR](https://gitcode.com/openharmony-sig/rntpc_toolbar-android/pulls).

## Open Source License

This project is based on the [The MIT License (MIT)](https://gitcode.com/openharmony-sig/rntpc_toolbar-android/blob/master/LICENSE); please feel free to enjoy and participate in open source.