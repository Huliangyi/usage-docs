> 模板版本：v0.4.0

<p align="center">
  <h1 align="center"> <code>@react-navigation/elements</code> </h1>
</p>
<p align="center">
    <a href="https://github.com/react-navigation/react-navigation/tree/main/packages/elements">
        <img src="https://img.shields.io/badge/platforms-android%20|%20ios%20|%20web%20|%20harmony%20-lightgrey.svg" alt="Supported platforms" />
    </a>
    <a href="https://github.com/react-navigation/react-navigation/blob/main/packages/elements/LICENSE">
        <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License" />
    </a>
</p>

本项目基于 [@react-navigation/bottom-tabs](https://github.com/react-navigation/react-navigation/tree/6.x/packages/bottom-tabs) 开发。

该第三方库的仓库已迁移至 Gitcode，且支持直接从 npm 下载，新的包名为：`@react-native-ohos/elements`，具体版本所属关系如下：
| 三方库名称    | 三方库版本    | 发布信息     | 支持RN版本    | Autolink     | 编译API版本     | 社区基线版本    | npm地址                |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/elements | 2.6.1    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-navigation/releases) | 0.82.* | 否 | API12+ | 2.6.0 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/elements) | 
| @react-native-ohos/elements | 2.3.9    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-navigation/releases) | 0.77.* | 否 | API12+ | 2.3.8 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/elements) | 
| @react-native-ohos/elements | 1.3.21    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-navigation/releases) | 0.72.* | 是 | API12+ | 1.3.20 | [Npm Address](https://www.npmjs.com/@react-native-oh-tpl/elements) | 


## 1.安装与使用

进入到工程目录并输入以下命令：

<!-- tabs:start -->

#### **npm**

```bash
npm install @react-native-ohos/elements
```

#### **yarn**

```bash
yarn add @react-native-ohos/elements
```

<!-- tabs:end -->


下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名不变。

```js
import { Header, getHeaderTitle } from "@react-navigation/elements";
import { createStackNavigator } from "@react-navigation/stack"
import { NavigationContainer } from "@react-navigation/native";
import { Text, View } from 'react-native';


const Stack = createStackNavigator();

function HomeScreen() {
    return (
        <View style={{ flex: 1, justifyContent: 'center', alignItems: 'center' }}>
            <Text>Home Screen</Text>
        </View>
    );
}

export function NavigationElements() {
    return (
        <NavigationContainer>
            <Stack.Navigator
                screenOptions={{
                    header: ({ options, route }) => (
                        <Header {...options} title={getHeaderTitle(options, route.name)} headerStyle={{ backgroundColor: 'red' }} />
                    ),
                }}
            >
                <Stack.Screen name="Home" component={HomeScreen} />
            </Stack.Navigator>
        </NavigationContainer>
    );
}

export default NavigationElements;
```

## 2. Link

|                                      | 是否支持autolink | RN框架版本 |
|--------------------------------------|------------------|-----------|
| 2.6.1                                |  No              |  0.82     |
| 2.3.9                                |  No              |  0.77     |
| 1.3.21                               |  Yes             |  0.72     |

使用AutoLink的工程需要根据该文档配置，Autolink框架指导文档：https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

如您使用的版本支持 Autolink，并且工程已接入 Autolink，可跳过ManualLink配置。
<details>
  <summary>ManualLink: 此步骤为手动配置原生依赖项的指导</summary>

首先需要使用 DevEco Studio 打开项目里的 HarmonyOS 工程 `harmony`。

此步骤为手动配置原生依赖项的指导。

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
    "@react-native-ohos/Package_Name": "file:../../node_modules/@react-native-ohos/Package_Name/harmony/xxx.har"
    // 提示: "@react-native-ohos/react-native-safe-area-context": "file:../../node_modules/@react-native-ohos/react-native-safe-area-context/harmony/safe_area.har"（删除）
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

### 2.3. 配置 CMakeLists 和引入 xxxPackge

打开 `entry/src/main/cpp/CMakeLists.txt`，添加：

```diff
+ set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")

# RNOH_BEGIN: manual_package_linking_1
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-safe-area-context/src/main/cpp" ./safe-area)
# RNOH_END: manual_package_linking_1

# RNOH_BEGIN: manual_package_linking_2
+ target_link_libraries(rnoh_app PUBLIC rnoh_safe_area)
# RNOH_END: manual_package_linking_2
```

打开 `entry/src/main/cpp/PackageProvider.cpp`，添加：

```diff
#include "RNOH/PackageProvider.h"
#include "generated/RNOHGeneratedPackage.h"
+ #include "SafeAreaViewPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
        std::make_shared<RNOHGeneratedPackage>(ctx),
+       std::make_shared<SafeAreaViewPackage>(ctx),
    };
}
```

### 2.4. 在 ArkTs 侧引入 xxx 组件（若本库已 CAPI 化则需要删除本段）

找到 `function buildCustomRNComponent()`，一般位于 `entry/src/main/ets/pages/index.ets` 或 `entry/src/main/ets/rn/LoadBundle.ets`，添加：

```diff
  ...
+ import { SAFE_AREA_VIEW_TYPE, SafeAreaView, SAFE_AREA_PROVIDER_TYPE, SafeAreaProvider } from "@react-native-ohos/react-native-safe-area-context"

@Builder
export function buildCustomRNComponent(ctx: ComponentBuilderContext) {
  ...
+ if (ctx.componentName === SAFE_AREA_VIEW_TYPE) {
+   SafeAreaView({
+     ctx: ctx.rnComponentContext,
+     tag: ctx.tag
+   })
+ }
...
}
...
```

在`entry/src/main/ets/pages/index.ets` 或 `entry/src/main/ets/rn/LoadBundle.ets` 找到常量 `arkTsComponentNames` 在其数组里添加组件名

```diff
const arkTsComponentNames: Array<string> = [
  SampleView.NAME,
+ RNC_VIDEO_TYPE
  ];
```

### 2.5. 在 ArkTs 侧引入 xxx Package

打开 `entry/src/main/ets/RNPackagesFactory.ts`，添加：

```diff
  ...
+ import {SafeAreaViewPackage} from '@react-native-ohos/react-native-safe-area-context/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
+   new SafeAreaViewPackage(ctx)
  ];
}
```
</details>

### 2.6. 运行

点击右上角的 `sync` 按钮

或者在命令行终端执行：

```bash
cd entry
ohpm install
```

然后编译、运行即可。

## 3. 约束与限制

### 3.1. 兼容性

请到三方库相应的 Releases 发布地址查看 Release 配套的版本信息：[<HarmonyOS npm 包名> Releases](https://gitcode.com/openharmony-sig/rntpc_react-navigation/releases)

本文档内容基于以下版本验证通过：

(示例)

1. RNOH: 0.72.27; SDK: HarmonyOS 5.1.1 Release SDK; IDE: DevEco Studio 5.1.1 Release; ROM: 5.0.1.120;
2. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
3. RNOH: 0.82.1;  SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

## 4.属性

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

以下属性已验证，更多使用详情请查看 [react-navigation/elements 的文档介绍](https://reactnavigation.org/docs/elements)

**Header Props**

| Name                                    | Description                                          | Type                | Required | Platform | HarmonyOS Support |
|-----------------------------------------|------------------------------------------------------|---------------------|----------|----------|-------------------|
| headerTitle                             | 字符串或返回要用作标题的 React 元素的函数                             |              string       | no       | all      | yes               |
| headerTitleAlign                        | 如何对齐标题                                               | 'left'&#124;'center' | no       | all      | yes               |
| headerTitleAllowFontScaling             | 标题字体是否应缩放以遵循文本大小的无障碍设置                               | boolean             | no       | all      | yes               |
| headerLeft                              | 返回要在标题左侧显示的 React 元素的函数                              | function            | no       | all      | yes               |
| headerRight                             | 返回要在标题右侧显示的 React 元素的函数                              | function            | no       | all      | yes               |
| headerShadowVisible                     | 是否隐藏标题的高度阴影（安卓）或底部边框（iOS）                            | boolean             | no       | all      | yes               |
| headerStyle                             | 标题的样式对象，可在此指定自定义背景颜色                                 | object              | no       | all      | yes               |
| headerTitleStyle                        | 标题组件的样式对象                                            | object              | no       | all      | yes               |
| headerLeftContainerStyle                | 自定义标题左侧组件容器的样式，例如添加内边距                               | object              | no       | all      | yes               |
| headerRightContainerStyle               | 自定义标题右侧组件容器的样式，例如添加内边距                               | object              | no       | all      | yes               |
| headerTitleContainerStyle               | 自定义标题标题组件容器的样式，例如添加内边距                               | object              | no       | all      | yes               |
| headerBackgroundContainerStyle          | 标题背景元素容器的样式对象                                        | object              | no       | all      | yes               |
| headerTintColor                         | 标题的着色颜色                                              | string              | no       | all      | yes               |
| headerPressColor                        | 材质涟漪效果的颜色（仅限安卓 5.0 及以上）                              | string              | no       | Android  | no                |
| headerPressOpacity                      | 标题按钮的按下透明度（安卓 5.0 以下和 iOS）                           | number              | no       | all      | yes               |
| headerTransparent                       | 默认为 false，若为 true，标题将没有背景，除非通过 headerBackground 显式提供 | boolean             | no       | all      | yes               |
| headerBackground                        | 返回用作标题背景的 React 元素的函数                                | function            | no       | all      | yes               |
| headerStatusBarHeight                   | 为适配半透明状态栏在标题顶部添加的额外内边距                               | number              | no       | all      | yes               |
| headerSearchBarOptions<sup>2.3.8+</sup> | 标题搜索栏的选项                                             | object | no | all | yes |
| HeaderButton<sup>2.3.8+</sup>           | 用于在标题中显示按钮的组件                                        | function | no | all | yes |
| Button<sup>2.3.8+</sup>                 | 渲染按钮的组件                                              | function | no | all | yes |
| Label<sup>2.3.8+</sup>                  | 标签组件用于渲染小段文本                                         | function | no | all | yes |
| HeaderButtonRef<sup>2.6.0+</sup>                 | HeaderButton可以拿到内部的ref本                                         | function | no | all | yes |
| PlatformPressableRef<sup>2.6.0+</sup>                 | PlatformPressableRef可以拿到内部的ref本                                         | function | no | all | yes |

**Header Components Props**

| Name               | Description                                        | Type     | Required | Platform | HarmonyOS Support |
|--------------------|----------------------------------------------------|----------|----------|----------|-------------------|
| HeaderBackground   | 用于包含标题背景样式（如背景色和阴影）的组件                             | function | no       | all      | yes               |
| HeaderTitle        | 用于显示标题栏标题文本的组件，它是 headerTitle 的默认组件，接受与 Text 相同的属性 | function | no       | all      | yes               |
| HeaderBackButton   | 用于显示标题栏返回按钮的组件，它是栈导航器中 headerLeft 的默认组件            | function | no       | all      | yes               |
| MissingIcon        | 渲染缺失图标符号的组件，可作为图标缺失时的备用显示                          | function | no       | all      | yes               |
| PlatformPressable  | 在 Pressable 基础上提供平台差异处理抽象的组件                       | function | no       | all      | yes               |
| ResourceSavingView | 通过利用 removeClippedSubviews 提升非活动屏幕性能的组件            | function | no       | all      | yes               |

**Utilities**

| Name                   | Description                                                                                                       | Type     | Required | Platform | HarmonyOS Support |
|------------------------|-------------------------------------------------------------------------------------------------------------------|----------|----------|----------|-------------------|
| SafeAreaProviderCompat | 对 react-native-safe-area-context 中 SafeAreaProvider 组件的封装，包含初始值 | function | no       | all      | yes               |
| HeaderBackContext      | React 上下文，可用于获取父屏幕的返回标题  | function | no       | all      | yes               |
| HeaderShownContext     | React 上下文，可用于检查父屏幕中标题栏是否可见 | function | no       | all      | yes               |
| HeaderHeightContext    | React 上下文，可用于获取父屏幕中最邻近可见标题栏的高度 | function | no       | all      | yes               |
| useHeaderHeight        | 钩子函数，返回父屏幕中最邻近可见标题栏的高度 | function | no       | all      | yes               |
| getDefaultHeaderHeight | 返回默认标题栏高度的辅助工具 | function | no       | all      | yes               |
| getHeaderTitle         | 返回标题栏中使用的标题文本的辅助工具 | function | no       | all      | yes               |


## 5.遗留问题

## 6.其他

示例代码依赖以下三方库，请查看对应文档：
+ [@react-navigation/stack](/zh-cn/react-navigation-stack.md)
+ [@react-navigation/native](/zh-cn/react-navigation-native.md)
+ [@react-native-oh-tpl/react-native-gesture-handler](/zh-cn/react-native-gesture-handler.md)
+ [@react-native-oh-library/react-native-safe-area-context](/zh-cn/react-native-safe-area-context.md)
  
## 7.开源协议

本项目基于 [The MIT License (MIT)](https://github.com/react-navigation/react-navigation/blob/main/packages/elements/LICENSE) ，请自由地享受和参与开源。