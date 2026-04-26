# <center>react-native-smart-refresh</center>

本项目基于 [react-native-smart-refresh](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-smart-refresh) 开发。

该第三方库的仓库已迁移至 Gitcode，且支持直接从 npm 下载，新的包名为：`@react-native-ohos/react-native-smart-refresh` 版本所属关系如下：
| 三方库名称    | 三方库版本    | 发布信息     | 支持RN版本    | Autolink     | 编译API版本     | 社区基线版本    | npm地址                |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-smart-refresh |  ~ 1.1.7    | [Gitcode Releases](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-smart-refresh/releases) | 0.72，0.77 | 否 | API12+ | 1.1.6 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-smart-refresh) |

## 简介

react-native-smart-fresh 组件用于 React Native 应用中实现下拉刷新、上拉加载更多功能，支持自定义刷新 / 加载动画、灵活的样式配置，适配多端交互逻辑，为移动端应用提供流畅的刷新加载体验。

## 下载安装

本库 HarmonyOS 侧实现依赖@react-native-ohos/lottie-react-native的原生端代码，如已在 HarmonyOS 工程中引入过这些库，则无需再次引入，可跳过本章节步骤，直接使用。

如未引入请参考[@react-native-ohos/react-native-smart-refresh文档](https://gitcode.com/OpenHarmony-RN/usage-docs/blob/master/zh-cn/lottie-react-native.md)。

进入到工程目录并输入以下命令：

**npm**

```bash
npm install @react-native-ohos/react-native-smart-refresh
```

**yarn**

```bash
yarn add @react-native-ohos/react-native-smart-refresh
```


## Link

|  三方库版本 | 是否支持autolink | RN框架版本 |
|------------|------------------|-----------|
| ~ 1.1.7  |       No         | 0.72/0.77 |

使用AutoLink的工程需要根据该文档配置，Autolink框架指导文档：https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

如您使用的版本支持 Autolink，并且工程已接入 Autolink，可跳过ManualLink配置。
<details>
  <summary>ManualLink: 此步骤为手动配置原生依赖项的指导</summary>

首先需要使用 DevEco Studio 打开项目里的 HarmonyOS 工程 `harmony`。

### 2.1. Overrides RN SDK

为了让工程依赖同一个版本的 RN SDK，需要在工程根目录的 `oh-package.json5` 添加 overrides 字段，指向工程需要使用的 RN SDK 版本。替换的版本既可以是一个具体的版本号，也可以是一个模糊版本，还可以是本地存在的 HAR 包或源码目录。

关于该字段的作用请阅读[官方说明](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides-V5/ide-oh-package-json5-V5#zh-cn_topic_0000001792256137_overrides)

```json
{
  "overrides": {
    "@rnoh/react-native-openharmony": "^0.72.38" // ohpm 在线版本
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony.har" // 指向本地 har 包的路径
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony" // 指向源码路径
  }
}
```

### 2.2. 引入原生端代码

目前有两种方法：

- 通过 har 包引入；
- 直接链接源码。

方法一：通过 har 包引入（推荐）

> [!TIP] har 包位于三方库安装路径的 `harmony` 文件夹下。

打开 `entry/oh-package.json5`，添加以下依赖

```json
"dependencies": {
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony",
    "@react-native-ohos/react-native-smart-fresh": "file:../../node_modules/@react-native-ohos/react-native-smart-fresh/harmony/smart-fresh.har"
  }
```

点击右上角的 `sync` 按钮

或者在命令行终端执行：

```bash
cd entry
ohpm install
```

方法二：直接链接源码

> [!TIP] 如需使用直接链接源码，请参考[直接链接源码说明](/zh-cn/link-source-code.md)

### 2.3. 配置 CMakeLists 和引入 SmartFreshPackage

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

打开 `entry/src/main/cpp/PackageProvider.cpp`，添加：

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

### 2.4. 在 ArkTs 侧引入 SmartFresh 组件

找到 **function buildCustomComponent()**，一般位于 `entry/src/main/ets/pages/index.ets` 或 `entry/src/main/ets/rn/LoadBundle.ets`，添加：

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

> [!TIP] 本库使用了混合方案，需要添加组件名。

在`entry/src/main/ets/pages/index.ets` 或 `entry/src/main/ets/rn/LoadBundle.ets` 找到常量 `arkTsComponentNames` 在其数组里添加组件名

```diff
const arkTsComponentNames: Array<string> = [
  SampleView.NAME,
  GeneratedSampleView.NAME,
  PropsDisplayer.NAME,
+ SMART_FRESH_TYPE
  ];
```

### 2.5. 在 ArkTs 侧引入 SmartFreshPackage 组件

打开 entry/src/main/ets/RNPackagesFactory.ts，添加：

> [!TIP] 版本 1.0.1-0.1.5 及以上需要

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

1. RNOH：0.72.133-1; SDK：HarmonyOS 6.0.2.57 (API Version 22); IDE：DevEco Studio 6.0.1.112; ROM：5.1.1.45;
2. RNOH：0.72.133-1; SDK：HarmonyOS 6.0.2.57 (API Version 22); IDE：DevEco Studio 6.0.1.112; ROM：5.0.0.102;
3. RNOH：0.77.18-1; SDK：HarmonyOS 6.0.2.57 (API Version 22); IDE：DevEco Studio 6.0.1.112; ROM：5.1.1.45;
4. RNOH：0.77.18-1; SDK：HarmonyOS 6.0.2.57 (API Version 22); IDE：DevEco Studio 6.0.1.112; ROM：5.0.0.102;

### 权限要求

- 无特殊权限要求，若刷新逻辑中涉及网络请求（如拉取最新数据），需在
  `entry/src/main/module.json5`中添加网络权限：

```json
    requestPermissions: [
  {
    name: "ohos.permission.INTERNET",
  },
],
```
  
## 使用示例

下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名不变。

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

## UI组件

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "OpenHarmony Support"列为 Yes 表示 OpenHarmony平台支持 该属性；No 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

### SmartRefresh下拉刷新容器组件

| 名称       | 参数类型     | 必填  | 平台  | OpenHarmony平台支持| 描述 |
|------------|------------|----------------------|------|-----|----------------|
| style | `Object` | No  | all | Yes | 容器样式，Android默认{flex: 1}，iOS默认{position: 'absolute', left: 0, top: 0, right: 0} |
| onRefresh | `() => void` | No  | all | Yes | 刷新时触发的回调函数 |
| onChangeState | `(event: {nativeEvent: {state: number}}) => void`| No  | all | Yes | 状态变化时触发的回调 |
| onChangeOffset | `(event: {nativeEvent: {offset: number}}) => void` | No  | all | Yes | 下拉偏移量变化时触发的回调 |
| refreshing | `boolean` | No  | all | Yes | 是否正在刷新，默认false |

### SmartRefreshHeader自定义刷新头部组件

基于 RTCView 的画中画封装组件，支持设置画中画开启后原位置的占位视图。

| 名称       | 参数类型     | 必填  | 平台  | OpenHarmony平台支持| 描述 |
|------------|------------|----------------------|------|-----|----------------|
| style | `Object` |  No  | all | Yes | 头部样式，默认高度100 |

### RefreshNormalHeader普通样式刷新头部组件

| 名称       | 参数类型     | 必填  | 平台  | OpenHarmony平台支持| 描述 |
|------------|------------|----------------------|------|-----|----------------|
| refreshing | `boolean` | Yes  | all | Yes | 是否正在刷新 |
| onRefresh | `(state: number) => void` | No  | all | Yes | 刷新时触发的回调 |
| activityIndicatorProps | `Object`| No  | all | Yes | 状态变化时触发的回调 |
| arrowIcon | `ImageSource` | No  | all | Yes | 下拉偏移量变化时触发的回调 |
| containerStyle | `Object` | No  | all | Yes | 是否正在刷新，默认false |
| titleStyle | `Object` | No  | all | Yes | 标题文字样式 |
| timeStyle | `Object` | No  | all | Yes | 时间文字样式 |
| leftContainerStyle | `Object`| No  | all | Yes | 左侧容器样式 |
| rightContainerStyle | `Object` | No  | all | Yes | 右侧容器样式 |
| imageStyle | `Object` | No  | all | Yes | 图片样式 |

### RefreshAnimateHeaderLottie动画刷新头部组件

| 名称       | 参数类型     | 必填  | 平台  | OpenHarmony平台支持| 描述 |
|------------|------------|----------------------|------|-----|----------------|
| refreshing | `boolean` | Yes  | all | Yes | 是否正在刷新 |
| onRefresh | `(state: number) => void` | No  | all | Yes | 刷新时触发的回调 |
| source | `LottieSource` | No  | all | Yes | Lottie动画JSON资源 |
| containerStyle | `Object`| No  | all | Yes | 容器样式 |
| lottieStyle | `Object` | No  | all | Yes | Lottie动画样式，默认高度80 |
| lottieOptions | `Object` | No  | all | Yes | Lottie组件额外配置选项 |

## 遗留问题

无

## 其他

无
  
## 目录结构
````
/rntpc_react-native-smart-fresh  # 项目根目录
├── harmony              # 鸿蒙适配代码
│    └─ smart-fresh.har          # har包
│    └─ smart-fresh              # 鸿蒙适配核心代码
│          └─ index.ets    # 鸿蒙适配代码入口    
│          └─ src/main/ets  
│              └─ SmartFreshView  # 刷新组件核心实现   
├── src                  # RN代码
│    └─ index.tsx  # 入口文件 
│    └─ SmartFreshViewNativeComponent.ts # 类型文件
│    └─ utils.ts # 工具函数文件          
├── README.md           # 英文安装使用方法    
├── README_zh.md   # 中文安装使用方法

````
  
## 贡献代码

使用过程中发现任何问题都可以提交 [Issue](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-smart-refresh/issues)，当然，也非常欢迎提交 [PR](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-smart-refresh/pulls) 。
  
## 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/gaokaikai/react-native-smart-refresh)@1.1.6，请自由地享受和参与开源。
