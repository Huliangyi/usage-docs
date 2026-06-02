> 文档模板：v0.4.1

# <center>react-native-safe-area-context</center>

本项目基于 [react-native-safe-area-context](https://github.com/react-native-oh-library/react-native-safe-area-context) 开发。

| 三方库名称    | 三方库版本    | 发布信息     | 支持RN版本    | Autolink     | 编译API版本     | 社区基线版本    | npm地址                |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-safe-area-context  | ~ 5.1.1    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-safe-area-context/releases) | 0.61.* | 否 | API12+ | 5.1.0 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-safe-area-context) |


## 简介

react-native-safe-area-context 主要作用是统一获取设备安全区域（Safe Area）边距信息，帮助开发者处理状态栏、挖孔、底部导航条等系统界面导致的UI遮挡问题。

## 下载安装

进入到工程目录并输入以下命令：

**npm**

```bash
npm install @react-native-ohos/react-native-safe-area-context
```

**yarn**

```bash
yarn add @react-native-ohos/react-native-safe-area-context
```

## Link

|                                      | 是否支持autolink | RN框架版本 |
|--------------------------------------|-----------------|------------|
| ~ 5.1.1                               |  No              |  0.61     |

使用AutoLink的工程需要根据该文档配置，Autolink框架指导文档：https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

如您使用的版本支持 Autolink，并且工程已接入 Autolink，可跳过ManualLink配置。
<details>
  <summary>ManualLink: 此步骤为手动配置原生依赖项的指导</summary>

首先需要使用 DevEco Studio 打开项目里的 HarmonyOS 工程 `harmony`。

### 1. Overrides RN SDK

为了让工程依赖同一个版本的 RN SDK，需要在工程根目录的 `oh-package.json5` 添加 overrides 字段，指向工程需要使用的 RN SDK 版本。替换的版本既可以是一个具体的版本号，也可以是一个模糊版本，还可以是本地存在的 HAR 包或源码目录。

关于该字段的作用请阅读[官方说明](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides-V5/ide-oh-package-json5-V5#zh-cn_topic_0000001792256137_overrides)

```json
{
  "overrides": {
    "@rnoh/react-native-openharmony": "^0.77.64" // ohpm 在线版本
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony.har" // 指向本地 har 包的路径
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony" // 指向源码路径
  }
}
```

### 2. 引入原生端代码

目前有两种方法：

- 通过 har 包引入；
- 直接链接源码。

方法一：通过 har 包引入（推荐）

> [!TIP] har 包位于三方库安装路径的 `harmony` 文件夹下。

打开 `entry/oh-package.json5`，添加以下依赖

```json
"dependencies": {
    "@react-native-ohos/react-native-safe-area-context": "file:../../node_modules/@react-native-ohos/react-native-safe-area-context/harmony/safe_area.har"
  }
```

点击右上角的 `sync` 按钮

或者在命令行终端执行：

```bash
cd entry
ohpm install
```

方法二：直接链接源码

> [!TIP] 如需使用直接链接源码，请参考[直接链接源码说明](https://gitcode.com/OpenHarmony-RN/usage-docs/blob/master/zh-cn/link-source-code.md)

### 3. 配置 CMakeLists 和引入 SafeAreaViewPackage

打开 `entry/src/main/cpp/CMakeLists.txt`，添加：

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
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-safe-area-context/src/main/cpp" ./safe-area)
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
+ target_link_libraries(rnoh_app PUBLIC rnoh_safe_area)
# RNOH_END: manual_package_linking_2
```

打开 `entry/src/main/cpp/PackageProvider.cpp`，添加：

```diff
#include "RNOH/PackageProvider.h"
#include "SamplePackage.h"
+ #include "SafeAreaViewPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
      std::make_shared<SamplePackage>(ctx),
+     std::make_shared<SafeAreaViewPackage>(ctx)
    };
}
```
### 4. 在 ArkTs 侧引入 SafeAreaViewPackage

打开 `entry/src/main/ets/RNPackagesFactory.ts`，添加：

> [!TIP] 版本 6.4.1-0.1.13 及以上需要

```diff
  ...
+ import {SafeAreaViewPackage} from '@react-native-ohos/react-native-safe-area-context/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
+    new SafeAreaViewPackage(ctx)
  ];
}
```
</details>

### 运行

点击右上角的 `sync` 按钮

或者在命令行终端执行：

```bash
cd entry
ohpm install
```

然后编译、运行即可。

## 约束与限制

### 兼容性

本文档内容基于以下版本验证通过：

1. RNOH: 0.61; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

## 使用示例
下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名不变。

```javascript
import React from "react";
import { Text, View } from "react-native";
import {
  SafeAreaProvider,
  SafeAreaView,
  initialWindowMetrics,
} from "react-native-safe-area-context";

const App = () => {
  return (
    <SafeAreaProvider initialMetrics={initialWindowMetrics}>
      <SafeAreaView style={{ flex: 1, backgroundColor: "red" }}>
        <View style={{ flex: 1, justifyContent: 'center', alignItems: 'center' }}>
          <Text>hello</Text>
        </View>
      </SafeAreaView>
    </SafeAreaProvider>
  );
};

export default App;
```

## 接口说明

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS平台支持 该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

### 组件 SafeAreaProvider

您应该在应用的根组件中添加 SafeAreaProvider。在使用 react-native-screens 时，您可能还需要在其他地方添加它，例如模态框和路由的根部。

请注意，Provider 不应放在使用 Animated 动画的 View 内或 ScrollView 内，因为这可能导致非常频繁的更新。

| 名称       | 参数类型     | 必填  | 平台  | HarmonyOS平台支持 | 描述 |
|------------|------------|----------------------|------|-----|----------------|
| `Props` |  object | no | All | yes | 接受所有 View 属性。默认样式为 {flex: 1}。 |
| `initialMetrics` |  object | no | All | yes | 可用于提供 frame 和 insets 的初始值，这允许立即渲染。有关如何使用此属性的更多信息，请参阅优化部分。 |

### 组件 SafeAreaView

SafeAreaView 是一个常规的 View 组件，并将安全区域插入（insets）应用为 padding 或 margin。

| 名称       | 参数类型     | 必填  | 平台  | HarmonyOS平台支持 | 描述 |
|------------|------------|----------------------|------|-----|----------------|
| `Props` | object | no | All | yes | 接受所有 View 属性。默认样式为 {flex: 1}。 |
| `edges` | array  | no | All | yes | 设置要应用安全区域插入的边。默认为全部。 |
| `mode`  | string | no | All | yes | 可选，padding（默认）或 margin。将安全区域应用到 padding 或 margin。 | 

### 组件 API

| 名称       | 类型     | 必填  | 平台  | HarmonyOS平台支持 | 描述 |
| ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------ | -------- | -------- | -------- |
| useSafeAreaInsets |  object | no | All | yes | 返回最近 Provider 的安全区域插入（insets）。 |
| useSafeAreaFrame  |  object | no | All | yes | 返回最近 Provider 的 frame。这可以替代 Dimensions 模块使用。 |
| SafeAreaInsetsContext | object | no | All | yes | 提供安全区域插入（insets）值的 React Context。 |
| withSafeAreaInsets<sup>5.1.1+</sup> | function | no | All | yes | 高阶组件，将安全区域插入（insets）作为 insets 属性提供。 |
| SafeAreaFrameContext | object | no | All | yes | 提供安全区域 frame 值的 React Context。 |
| initialWindowMetrics | object | no | All | yes | 初始渲染时窗口的插入（insets）和 frame。这可以与 SafeAreaProvider 的 initialMetrics 一起使用。 |
| SafeAreaListener<sup>5.6.3+</sup>  | object | no | All | yes | 监听渲染位置的安全区域变化 |

## 遗留问题

## 其他
  
## 目录结构
````
/rntpc_react-native-safe-area-context # 项目根目录
├── harmony  # 鸿蒙适配代码
│    └─ safe_area.har  # har包
│    └─ safe_area  # 鸿蒙适配核心代码
│          └─ index.ets  # 鸿蒙适配代码入口    
│          └─ src/main/ets # 具体功能实现   
│              └─ SafeViewTurboModule.ts  
│              └─ SafeAreaProvider.ets  
│              └─ SafeAreaProviderModifier.ets 
│              └─ SafeAreaViewPackage.s 
│              └─ SafeAreaViewModifier.ets 
│              └─ SafeViewTurboModule.ets 
├── src
│    └─ index.tsx  # 类型声明文件
│    └─ NativeReactNativeOrientation.tsx  # 类型声明文件
│    └─ SafeArea.types.ts  # 类型文件
│    └─ SafeAreaView.tsx  # 功能代码
│    └─ index.tsx  # 入口文件
├── README.md  # 使用文档
├── package.json  # 包配置              
````
  
## 贡献代码

使用过程中发现任何问题都可以提交 [Issue](https://gitcode.com/openharmony-sig/rntpc_react-native-safe-area-context/issues)，当然，也非常欢迎提交 [PR](https://gitcode.com/openharmony-sig/rntpc_react-native-safe-area-context/pulls) 。
  
## 开源协议

本项目基于 [Apache License 2.0](https://github.com/th3rdwave/react-native-safe-area-context/blob/main/LICENSE) ，请自由地享受和参与开源。
