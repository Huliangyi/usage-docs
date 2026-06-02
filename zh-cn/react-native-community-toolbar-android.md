> 文档模板：v0.4.1

# <center>@react-native-community/toolbar-android</center>

本项目基于 [@react-native-community/toolbar-android](https://github.com/react-native-community/toolbar-android) 开发。

| 三方库名称    | 三方库版本    | 发布信息     | 支持RN版本    | Autolink     | 编译API版本     | 社区基线版本    | npm地址                |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/toolbar-android  | \~ 0.3.0      | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_toolbar-android/releases) | 0.61.* | 否 | API12+ | 0.2.1 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/toolbar-android) |


## 简介

toolbar-android 提供了带标题、导航图标和操作按钮的顶部工具栏组件。

## 下载安装

进入到工程目录并输入以下命令：

**npm**

```bash
npm install @react-native-ohos/toolbar-android
```

**yarn**

```bash
yarn add @react-native-ohos/toolbar-android
```

## Link

|                                      | 是否支持autolink | RN框架版本 |
|--------------------------------------|-----------------|------------|
| ~0.3.0                            |  No              |  0.61     |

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
    "@react-native-ohos/toolbar-android": "file:../../node_modules/@react-native-ohos/toolbar-android/harmony/toolbar_android.har"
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

### 3. 配置 CMakeLists 和引入 LottieAnimationViewPackage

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

打开 `entry/src/main/cpp/PackageProvider.cpp`，添加：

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

### 4. 在 ArkTs 侧引入 RNCToolbarAndroid 组件

找到 **function buildCustomComponent()**，一般位于 `entry/src/main/ets/pages/index.ets` 或 `entry/src/main/ets/rn/LoadBundle.ets`，添加：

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

> [!TIP] 本库使用了混合方案，需要添加组件名。

在`entry/src/main/ets/pages/index.ets` 或 `entry/src/main/ets/rn/LoadBundle.ets` 找到常量 `arkTsComponentNames` 在其数组里添加组件名

```diff
const arkTsComponentNames: Array<string> = [
  SampleView.NAME,
  GeneratedSampleView.NAME,
  PropsDisplayer.NAME,
+ RNCToolbarAndroid.NAME
  ];
```

### 5. 在 ArkTs 侧引入 ToolbarAndroidPackage

打开 `entry/src/main/ets/RNPackagesFactory.ts`，添加：

```diff
  ...
+ import {ToolbarAndroidPackage} from '@react-native-ohos/toolbar-android/src/main/ets/ToolbarAndroidPackage';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
+   new ToolbarAndroidPackage(ctx)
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
## 接口说明

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS平台支持 该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

### 属性

Inherits [View Props](https://reactnative.dev/docs/view#props).

| 名称                           | 参数类型          |  必填            | 平台   | HarmonyOS平台支持    | 描述 |
|------------------------------|--------------------|---------------|------|------------------|---------------|
| actions           | 对象数组: {title: string,icon: ImageSource,show: enum('always', 'ifRoom', 'never'),showWithText: bool}| No | Android  | Yes | 在操作菜单中设置工具栏上的可能操作。这些操作以图标或文本形式显示在小部件右侧。如果空间不足，它们会被放入"溢出"菜单中。 |
| contentInsetStart | number | No | Android  | Yes | 设置工具栏起始边缘的内容内边距。|
| contentInsetEnd   | number | No | Android  | Yes | 设置工具栏结束边缘的内容内边距。|
| logo              | ImageSource | No | Android  | Yes | 设置工具栏徽标。 |
| navIcon           | ImageSource  | No | Android  | Yes |  设置导航图标。|
| onActionSelected  | function | No | Android  | Yes | 选择操作时调用的回调函数。传递给回调的唯一参数是操作在操作数组中的位置。|
| onIconClicked     | function | No | Android  | Yes | 点击图标时调用的回调函数。| 
| overflowIcon      | ImageSource | No | Android  | Yes | 设置溢出图标。|
| rtl               | bool  | No | Android | Yes |用于将工具栏方向设置为从右到左。| 
| subtitle          | string | No | Android | Yes | 设置工具栏副标题。| 
| subtitleColor     | string | No | Android | Yes | 设置工具栏副标题颜色。| 
| title             | string | No | Android | Yes |设置工具栏标题。|
| titleColor        | string | No | Android | Yes | 设置工具栏标题颜色。|
### Props of ImageSource

| 名称                           | 参数类型          |  必填            | 平台   | HarmonyOS平台支持    | 描述 |
|------------------------------|--------------------|---------------|------|------------------|---------------|
| uri    |  string | Yes      | android  | Yes               | 从URL加载图片，例如 require('./some_icon.png') |
| width  |  number | No       | android  | Yes               | 图片宽度 |
| height |  number | No       | android  | Yes               | 图片高度 |
## 遗留问题

## 其他

## 目录结构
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
  
## 贡献代码

使用过程中发现任何问题都可以提交 [Issue](https://gitcode.com/openharmony-sig/rntpc_toolbar-android/issues)，当然，也非常欢迎提交 [PR](https://gitcode.com/openharmony-sig/rntpc_toolbar-android/pulls) 。
  
## 开源协议

本项目基于 [Apache License 2.0](https://gitcode.com/openharmony-sig/rntpc_toolbar-android/blob/master/LICENSE) ，请自由地享受和参与开源。
