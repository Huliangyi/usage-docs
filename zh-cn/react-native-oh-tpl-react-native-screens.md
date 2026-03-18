> 模板版本：v0.4.0

<p align="center">
  <h1 align="center"> <code>@react-native-ohos/react-native-screens</code> </h1>
</p>

本项目基于 [react-native-screens](https://github.com/software-mansion/react-native-screens) 开发。

请到三方库的 Releases 发布地址查看配套的版本信息：

| 三方库名称    | 三方库版本  | 发布信息                                                  | 支持RN版本 |  Autolink     | 编译API版本     | 社区基线版本    | npm地址                |
| ------------ |--------| ------------------------------------------------------------ | ---------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-screens | ~ 4.9.0 | [@react-native-ohos/react-native-screens Releases](https://github.com/react-native-oh-library/react-native-harmony-screens/releases) | 0.82.* | 否 | API12+ | 4.17.1 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-screens) |
| @react-native-ohos/react-native-screens | ~ 4.8.1              | [@react-native-ohos/react-native-screens Releases](https://github.com/react-native-oh-library/react-native-harmony-screens/releases)   | 0.77.*       | 否 | API12+ | 4.8.0 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-screens) |
| @react-native-ohos/react-native-screens | ~ 3.34.1             | [@react-native-ohos/react-native-screens Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-screens/releases)   | 0.72.*       | 是 | API12+ | 3.34.0 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-screens) |
| @react-native-oh-tpl/react-native-screens | <= 3.34.0-0.0.2@deprecated  | [@react-native-oh-tpl/react-native-screens Releases(deprecated)](https://github.com/react-native-oh-library/react-native-harmony-screens/releases) | 0.72.*      | 否 | API12+ | 3.34.0 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-screens) |

## 安装与使用
### 3.34.0
本库实现依赖 @react-navigation/native 、 @react-navigation/native-stack 、 @react-native-oh-tpl/react-native-safe-area-context 、 @react-native-oh-tpl/react-native-gesture-handler 的原生端代码，如已在工程中引入过该库，则无需再次引入，可跳过本章节步骤，直接使用。

注：若已引入 `@react-native-oh-tpl/native-stack` 库，请务必卸载，否则本库将无法正确指向，导致无法使用。

如未引入请参照 [@react-navigation/native 文档的 Link 章节](/zh-cn/react-navigation-native.md) ，[@react-native-oh-tpl/react-native-gesture-handler 文档的 Link 章节](/zh-cn/react-native-gesture-handler.md) ，[@react-native-oh-tpl/react-native-safe-area-context 文档的 Link 章节](/zh-cn/react-native-safe-area-context.md)进行引入。

### 3.34.1
本库实现依赖 @react-navigation/native 、 @react-navigation/native-stack 、 @react-native-ohos/react-native-safe-area-context 、 @react-native-ohos/react-native-gesture-handler、@react-native-ohos/react-native-reanimated 的原生端代码，如已在工程中引入过该库，则无需再次引入，可跳过本章节步骤，直接使用。

注：若已引入 `@react-native-oh-tpl/native-stack，@react-native-ohos/native-stack` 库，请务必卸载，否则本库将无法正确指向，导致无法使用。

如未引入请参照 [@react-navigation/native 文档的 Link 章节](/zh-cn/react-navigation-native.md) ，[@react-native-ohos/react-native-gesture-handler 文档的 Link 章节](/zh-cn/react-native-gesture-handler.md) ，[@react-native-ohos/react-native-safe-area-context 文档的 Link 章节](/zh-cn/react-native-safe-area-context.md)，[@react-native-ohos/react-native-reanimated 文档的 Link 章节](/zh-cn/react-native-reanimated.md)进行引入。



进入到工程目录并输入以下命令：

#### **npm**

```bash
# 0.72
npm install @react-native-ohos/react-native-screens@3.34.1-X.X.X
npm install @react-navigation/native-stack@6.9.13
npm install @react-native-screens@3.34.0

# 0.77
npm install @react-native-ohos/react-native-screens@4.8.1-X.X.X
npm install @react-navigation/native-stack@7.2.0
npm install @react-native-screens@4.8.0

# 0.82
npm install @react-native-ohos/react-native-screens@4.9.0-X.X.X
npm install @react-navigation/native-stack@7.3.10
npm install @react-native-screens@4.17.1
```

#### **yarn**

```bash
# 0.72
yarn add @react-native-ohos/react-native-screens@3.34.1-X.X.X
yarn add @react-navigation/native-stack@6.9.13
yarn add @react-native-screens@3.34.0

# 0.77
yarn add @react-native-ohos/react-native-screens@4.8.1-X.X.X
yarn add @react-navigation/native-stack@7.2.0
yarn add @react-native-screens@4.8.0

# 0.82
yarn add @react-native-ohos/react-native-screens@4.9.0-X.X.X
yarn add @react-navigation/native-stack@7.3.10
yarn add @react-native-screens@4.17.1
```

下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名不变。

```js
import * as React from 'react';
import { Button, View } from 'react-native';
import { NavigationContainer } from '@react-navigation/native';
import { createNativeStackNavigator } from '@react-navigation/native-stack';
import { enableScreens } from "react-native-screens";
enableScreens(true);

function HomeScreen({ navigation }) {
  return (
    <View style={{ flex: 1, alignItems: 'center', justifyContent: 'center' }}>
      <Button
        title="Go to Profile"
        onPress={() => navigation.navigate('Profile')}
      />
    </View>
  );
}

function ProfileScreen({ navigation }) {
  return (
    <View style={{ flex: 1, alignItems: 'center', justifyContent: 'center' }}>
      <Button
        title="Go to Notifications"
        onPress={() => navigation.navigate('Notifications')}
      />
      <Button title="Go back" onPress={() => navigation.goBack()} />
    </View>
  );
}

function NotificationsScreen({ navigation }) {
  return (
    <View style={{ flex: 1, alignItems: 'center', justifyContent: 'center' }}>
      <Button
        title="Go to Settings"
        onPress={() => navigation.navigate('Settings')}
      />
      <Button title="Go back" onPress={() => navigation.goBack()} />
    </View>
  );
}

function SettingsScreen({ navigation }) {
  return (
    <View style={{ flex: 1, alignItems: 'center', justifyContent: 'center' }}>
      <Button title="Go back" onPress={() => navigation.goBack()} />
    </View>
  );
}

const Stack = createNativeStackNavigator();

function MyStack() {
  return (
    <Stack.Navigator
      initialRouteName="Home"
      screenOptions={{
        headerTintColor: '#999999',
        headerStyle: { backgroundColor: '#ff00ff' },
      }}
    >
      <Stack.Screen name="Home" component={HomeScreen} />
      <Stack.Screen name="Notifications" component={NotificationsScreen} />
      <Stack.Screen name="Profile" component={ProfileScreen} />
      <Stack.Screen name="Settings" component={SettingsScreen} />
    </Stack.Navigator>
  );
}

export default function App() {
  return (
    <NavigationContainer>
      <MyStack />
    </NavigationContainer>
  );
}

```

##  使用 Codegen

本库已经适配了 `Codegen` ，在使用前需要主动执行生成三方库桥接代码，详细请参考[Codegen 使用文档](/zh-cn/codegen.md)。

## Link

|                                      | 是否支持autolink | RN框架版本 |
|--------------------------------------|-----------------|------------|
| ~4.9.0 | No | 0.82 |
| ~4.8.1                               |  No              |  0.77     |
| ~3.34.1                              |  Yes             |  0.72     |
| <= 3.34.0-0.0.2@deprecated           |  No              |  0.72     |

使用AutoLink的工程需要根据该文档配置，Autolink框架指导文档：https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

如您使用的版本支持 Autolink，并且工程已接入 Autolink，可跳过ManualLink配置。

<details>
  <summary>ManualLink: 此步骤为手动配置原生依赖项的指导</summary>

首先需要使用 DevEco Studio 打开项目里的 HarmonyOS 工程 `harmony`。

### 1.在工程根目录的 `oh-package.json5` 添加 overrides 字段

```json
{
  ...
  "overrides": {
    "@rnoh/react-native-openharmony" : "file:../node_modules/@rnoh/react-native-harmony/harmony/react_native_openharmony.har"
  }
}
```

### 2.引入原生端代码

目前有两种方法：

1. 通过 har 包引入（在 IDE 完善相关功能后该方法会被遗弃，目前首选此方法）；
2. 直接链接源码。

方法一：通过 har 包引入（推荐）

> [!TIP] har 包位于三方库安装路径的 `harmony` 文件夹下。

打开 `entry/oh-package.json5`，添加以下依赖

```json
"dependencies": {
    "@rnoh/react-native-openharmony": "file:../../node_modules/@rnoh/react-native-harmony/harmony/react_native_openharmony.har",
    "@react-native-ohos/react-native-screens": "file:../../node_modules/@react-native-ohos/react-native-screens/harmony/screens.har"
  }
```

点击右上角的 `sync` 按钮

或者在终端执行：

```bash
cd entry
ohpm install
```

方法二：直接链接源码

> [!TIP] 如需使用直接链接源码，请参考[直接链接源码说明](/zh-cn/link-source-code.md)

### 3.配置 CMakeLists 和引入 Package

> 若使用的是 <= 3.34.0-0.0.2 版本，请跳过本章。

打开 `entry/src/main/cpp/CMakeLists.txt`，添加：

```diff
project(rnapp)
cmake_minimum_required(VERSION 3.4.1)
set(CMAKE_SKIP_BUILD_RPATH TRUE)
set(RNOH_APP_DIR "${CMAKE_CURRENT_SOURCE_DIR}")
set(NODE_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../../../node_modules")
set(RNOH_CPP_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules/@rnoh/react-native-openharmony/src/main/cpp")
+ set(OH_MODULES_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")
set(RNOH_GENERATED_DIR "${CMAKE_CURRENT_SOURCE_DIR}/generated")
set(LOG_VERBOSITY_LEVEL 1)
set(CMAKE_ASM_FLAGS "-Wno-error=unused-command-line-argument -Qunused-arguments")
set(CMAKE_CXX_FLAGS "-fstack-protector-strong -Wl,-z,relro,-z,now,-z,noexecstack -s -fPIE -pie")
set(WITH_HITRACE_SYSTRACE 1) # for other CMakeLists.txt files to use
add_compile_definitions(WITH_HITRACE_SYSTRACE)

add_subdirectory("${RNOH_CPP_DIR}" ./rn)

# RNOH_BEGIN: manual_package_linking_1
add_subdirectory("../../../../sample_package/src/main/cpp" ./sample-package)
+ add_subdirectory("${OH_MODULES_DIR}/@react-native-ohos/react-native-screens/src/main/cpp" ./rnoh_screens)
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
+ target_link_libraries(rnoh_app PUBLIC rnoh_screens)
# RNOH_END: manual_package_linking_2
```

打开 `entry/src/main/cpp/PackageProvider.cpp`，添加：

```diff
#include "RNOH/PackageProvider.h"
#include "generated/RNOHGeneratedPackage.h"
+ #include "RnohReactNativeHarmonyScreensPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
        std::make_shared<RNOHGeneratedPackage>(ctx),
        std::make_shared<SamplePackage>(ctx),
+        std::make_shared<rnoh::RnohReactNativeHarmonyScreensPackage>(ctx),
    };
}
```

### 4.在ArkTs侧导入组件

找到 function buildCustomRNComponent()，一般位于 entry/src/main/ets/pages/index.ets 或 entry/src/main/ets/rn/LoadBundle.ets，添加：

```diff
  ...
+ import { componentBuilder } from "@react-native-ohos/react-native-screens"

@Builder
export function buildCustomRNComponent(ctx: ComponentBuilderContext) {
  ...
  Stack() {
+    componentBuilder(ctx)
  }
  ...
}
...
```

> [!TIP] 本库使用了混合方案，需要添加组件名。

在entry/src/main/ets/pages/index.ets 或 entry/src/main/ets/rn/LoadBundle.ets 找到常量 arkTsComponentNames 在其数组里添加组件名

```diff
const arkTsComponentNames: Array<string> = [
+ "RNSScreen", 
+ "RNSFullWindowOverlay", 
+ "RNSModalScreen", 
+ "RNSScreenContainer", 
+ "RNSScreenNavigationContainer", 
+ "RNSScreenStack", 
+ "RNSScreenStackHeaderSubview", 
+ "RNSSearchBar", 
+ "RNSScreenStackHeaderConfig", 
];
```

### 5.在ArkTs侧引入Package

打开 `src/main/ets/RNOHPackagesFactory.ets`，添加：

```diff
  ...
import type { RNPackageContext, RNPackage } from '@rnoh/react-native-openharmony';
+ import RnohReactNativeHarmonyScreensPackage from '@react-native-ohos/react-native-screens';

export function createRNOHPackages(ctx: RNPackageContext): RNPackage[] {
  return [
    new SamplePackage(ctx),
+    new RnohReactNativeHarmonyScreensPackage(ctx),
  ];
}

```
</details>

## 运行

点击右上角的 `sync` 按钮

或者在终端执行：

```bash
cd entry
ohpm install
```

然后编译、运行即可。

## 约束与限制
### 兼容性

要使用此库，需要使用正确的 React-Native 和 RNOH 版本。另外，还需要使用配套的 DevEco Studio 和 手机 ROM。

在以下版本验证通过：

1. RNOH: 0.72.96; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
2. RNOH: 0.72.33; SDK: HarmonyOS NEXT B1; IDE: DevEco Studio: 5.0.3.900; ROM: Next.0.0.71;
3. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

## 属性

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。



| Name                                                      | Description                                                  | Type     | Required | Platform    | HarmonyOS Support |
| --------------------------------------------------------- | ------------------------------------------------------------ | -------- | -------- | ----------- | ----------------- |
| enableScreens                                             | 支持原生及其 React Native View                               | function | No       | iOS Android | Yes               |
| enableFreeze                                              | 对 react-freeze 的支持，使用 ReactSuspense 机制来防止 React 组件树的部分渲染 | function | No       | iOS Android | Yes               |
| createNativeStackNavigator                                | 提供屏幕切换的能力                                           | function | No       | iOS Android | NO                |
| NativeStackNavigationProp                                 | 切换页面属性的封装                                           | object   | No       | iOS Android | Yes               |
| NativeStackNavigationOptions                              | 导航栏属性设置封装                                           | object   | No       | iOS Android | NO                |
| FullWindowOverlay                                         | 一个组件，可以将其子组件放在其他组件之上                     | object   | No       | iOS Android | NO                |
| useTransitionProgress                                     | 提供屏幕过渡的动画插值器                                     | function | No       | iOS Android | NO                |
| userReanimatedTransitionProgress ReanimatedScreenProvider | 屏幕切换期间调用的帧回调，用于 react-native-reanimated 2.0 及其以上的版本，并使用 ReanimatedScreenProvider 进行封装 | function | No       | iOS Android | NO                |
| userHeaderHeight                                          | 计算静态标题栏的高度，当屏幕方向发生更改，此值会发生更改     | function | No       | iOS Android | NO                |
| userAnimatedHeaderHeight                                  | 动态计算标题栏的高度，此值会随着每个视图布局变化而变化       | function | No       | iOS Android | NO                |
| type                                                      | 子标题类型                                                   | property | No       | iOS Android | Yes               |

# ScreenProps 属性列表

| Name                                         | Description                                                  | Type                                                         | Required | Platform    | HarmonyOS Support |
| -------------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ | -------- | ----------- | ----------------- |
| onClose                                      | 关闭搜索                                                     | function                                                     | No       | iOS Android | Yes               |
| onOpen                                       | 展示搜索                                                     | function                                                     | No       | iOS Android | Yes               |
| onSearchFocus                                | 搜索栏聚焦                                                   | function                                                     | No       | iOS Android | Yes               |
| onSearchBlur                                 | 搜索栏失去焦点                                               | function                                                     | No       | iOS Android | Yes               |
| onSearchButtonPress                          | 搜索                                                         | function                                                     | No       | iOS Android | Yes               |
| onCancelButtonPress                          | 取消搜索                                                     | function                                                     | No       | iOS Android | Yes               |
| onChangeText                                 | 搜索栏文本变更                                               | function                                                     | No       | iOS Android | Yes               |
| customAnimationOnSwipe<sup>4.8.1</sup>       | 布尔值，表示滑动解除应触发“stackAnimation”提供的动画。默认为“false”。 | `boolean`                                                    | No       | iOS         | No                |
| fullScreenSwipeEnabled                       | 全屏滑动                                                     | `boolean`                                                    | No       | iOS         | Yes               |
| fullScreenSwipeShadowEnabled<sup>4.8.1</sup> | 布尔值，指示全屏解除手势在过渡期间是否在视图下有阴影。手势使用自定义过渡，因此默认情况下没有阴影。启用后，在转换过程中会添加一个自定义阴影视图，试图模仿默认iOS阴影。默认为“true”。 | `boolean`                                                    | No       | iOS         | No                |
| gestureEnabled                               | 是否开启手势滑动                                             | `boolean`                                                    | No       | iOS         | Yes               |
| gestureResponseDistance                      | 手势滑动的有效区域                                           | `GestureResponseDistanceType`                                | No       | iOS         | Yes               |
| homeIndicatorHidden<sup>4.8.1</sup>          | 主页指示器是否应在此屏幕上隐藏。默认为“false”。              | `boolean`                                                    | No       | iOS         | No                |
| hideKeyboardOnSwipe<sup>4.8.1</sup>          | 滑至上一屏幕时，键盘是否应隐藏。默认为“false”。              | `boolean`                                                    | No       | iOS         | No                |
| scrollEdgeEffects<sup>4.9.0</sup>            | 配置内容 ScrollView 的滚动边缘效果                           | scrollEdgeEffects                                            | No       | iOS         | No                |
| onAppear                                     | 页面显示                                                     | function                                                     | No       | All         | Yes               |
| onDisappear                                  | 页面消失                                                     | function                                                     | No       | All         | Yes               |
| onSheetDetentChanged                         | 当前屏幕处于 `formSheet` 呈现状态且其 detent 发生变化时调用的回调 | function                                                     | No       | All         | No                |
| onWillAppear                                 | 页面将显示                                                   | function                                                     | No       | All         | Yes               |
| onWillDisappear                              | 页面将消失                                                   | function                                                     | No       | All         | Yes               |
| preventNativeDismiss                         | 指示是否阻止当前屏幕被 dismiss，默认为 `false`               | `boolean`                                                    | No       | iOS         | Yes               |
| replaceAnimation                             | 进出栈类型                                                   | `ScreenReplaceTypes`                                         | No       | All         | Yes               |
| screenId                                     | 在原生代码中标识屏幕的方式                                   | `string \| undefined`                                        | No       | iOS         | Yes               |
| screenOrientation                            | 屏幕显示方向                                                 | `ScreenOrientationTypes`                                     | No       | All         | Yes               |
| sheetAllowedDetents                          | 描述 sheet 可以停留的高度，仅在 `presentation` 设置为 `formSheet` 时有效 | `number[] \| 'fitToContents' \| 'medium' \| 'large' \| 'all'` | No       | All         | No                |
| sheetElevation                               | 描述 sheet 的 elevation，影响 sheet 顶部边缘的阴影           | `number`                                                     | No       | Android     | No                |
| sheetExpandsWhenScrolledToEdge               | 指示 sheet 在滚动到边缘时是否应该扩展到更大的 detent，默认为 `true` | `boolean`                                                    | No       | iOS         | No                |
| sheetCornerRadius                            | sheet 将尝试渲染的圆角半径                                   | `number`                                                     | No       | iOS         | No                |
| sheetGrabberVisible                          | 指示 sheet 是否在顶部显示抓取器，默认为 `false`              | `boolean`                                                    | No       | iOS         | No                |
| stackAnimation                               | 屏幕在堆栈顶部被推送或弹出时的出现/消失动画                  | `StackAnimationTypes`                                        | No       | All         | Yes               |
| stackPresentation                            | 屏幕应该如何呈现                                             | `StackPresentationTypes`                                     | No       | All         | Yes               |
| statusBarAnimation<sup>4.8.1</sup>           | 设置状态栏动画（类似于 `StatusBar` 组件）                    | `'none' \| 'fade' \| 'slide'`                                | No       | All         | No                |
| statusBarColor                               | 设置状态栏颜色（已废弃）                                     | `ColorValue`                                                 | No       | All         | No                |
| statusBarHidden                              | 指示是否应该在此屏幕上隐藏状态栏，默认为 `false`             | `boolean`                                                    | No       | All         | Yes               |
| statusBarStyle                               | 设置状态栏样式（类似于 `StatusBar` 组件）                    | `'inverted' \| 'auto' \| 'light' \| 'dark'`                  | No       | All         | Yes               |
| statusBarTranslucent                         | 设置状态栏是否半透明                                         | `boolean`                                                    | No       | All         | Yes               |
| transitionDuration                           | 更改 iOS 上 `slide_from_bottom`、`fade_from_bottom`、`fade` 和 `simple_push` 过渡的持续时间（毫秒），默认为 `500` | `number`                                                     | No       | iOS         | Yes               |
| onGestureCancel                              | 滑动返回被取消后调用的回调                                   | function                                                     | No       | All         | Yes               |

# ScreenStackHeaderSubviewProps 属性列表

| Name                  | Description                                                  | Type      | Required | Platform | HarmonyOS Support |
| --------------------- | ------------------------------------------------------------ | --------- | -------- | -------- | ----------------- |
| hidesSharedBackground | 指示此项目可能与栏中其他项目共享的背景是否应该隐藏。仅适用于 type="right" 和 type="left" 子视图。仅从 iOS 26.0 及更高版本可用 | `boolean` | No       | All      | No                |

# ScreenStackHeaderConfigProps 属性列表

| Name                                             | Description                                                  | Type                    | Required | Platform | HarmonyOS Support |
| ------------------------------------------------ | ------------------------------------------------------------ | ----------------------- | -------- | -------- | ----------------- |
| backButtonInCustomView<sup>4.8.1</sup>           | 是否在自定义左侧标题时显示返回按钮                           | `boolean`               | No       | All      | No                |
| backgroundColor                                  | 控制导航标题的颜色                                           | `ColorValue`            | No       | All      | Yes               |
| backTitle                                        | 返回按钮文本内容                                             | `string`                | No       | iOS      | Yes               |
| backTitleFontSize                                | 返回按钮文本字号大小                                         | `number`                | No       | iOS      | Yes               |
| backTitleVisible<sup>deprecated from 4.8.1</sup> | 返回按钮文本是否显示                                         | `boolean`               | No       | iOS      | Yes               |
| blurEffect<sup>4.8.1</sup>                       | 应用于标题的模糊效果，与 backgroundColor 的 alpha < 1 一起使用 | `BlurEffectTypes`       | No       | iOS      | Yes               |
| color<sup>4.8.1</sup>                            | 控制标题上渲染的项目的颜色，包括返回图标、返回文本和标题文本 | `ColorValue`            | No       | All      | Yes               |
| direction                                        | 堆栈是否应该采用 rtl 或 ltr 形式                             | `'rtl' \| 'ltr'`        | No       | All      | No                |
| disableBackButtonMenu<sup>4.8.1</sup>            | 控制是否在 iOS >= 14 返回按钮的长按上显示菜单                | `boolean`               | No       | iOS      | No                |
| backButtonDisplayMode<sup>4.8.1</sup>            | 控制返回按钮的行为                                           | `BackButtonDisplayMode` | No       | iOS      | No                |
| headerLeftBarButtonItems<sup>4.9.0</sup>         | 标题左侧的 UIBarButtomItems 数组                             | `HeaderBarButtonItem[]` | No       | iOS      | No                |
| headerRightBarButtonItems<sup>4.9.0</sup>        | 标题右侧的 UIBarButtomItems 数组                             | `HeaderBarButtonItem[]` | No       | iOS      | No                |
| hidden                                           | 隐藏标题栏                                                   | `boolean`               | No       | All      | Yes               |
| hideBackButton                                   | 隐藏标题栏返回按钮                                           | `boolean`               | No       | All      | Yes               |
| hideShadow                                       | 控制是否隐藏标题栏的阴影或底部边框                           | `boolean`               | No       | All      | Yes               |
| largeTitle<sup>4.8.1</sup>                       | 设置原生属性以首选大标题标题（如 iOS 设置中）                | `boolean`               | No       | iOS      | No                |
| largeTitleBackgroundColor                        | 控制当任何可滚动内容的边缘到达导航栏的匹配边缘时导航标题的颜色 | `ColorValue`            | No       | All      | No                |
| largeTitleColor<sup>4.8.1</sup>                  | 自定义用于大标题的颜色，默认使用 titleColor 属性             | `ColorValue`            | No       | iOS      | No                |
| largeTitleFontFamily<sup>4.8.1</sup>             | 自定义用于大标题的字体系列                                   | `string`                | No       | iOS      | No                |
| largeTitleFontSize<sup>4.8.1</sup>               | 自定义用于大标题的字体大小                                   | `number`                | No       | iOS      | No                |
| largeTitleFontWeight<sup>4.8.1</sup>             | 自定义用于大标题的字体权重                                   | `string`                | No       | iOS      | No                |
| largeTitleHideShadow<sup>4.8.1</sup>             | 允许在任何可滚动内容的边缘到达导航栏的匹配边缘时禁用导航标题下的下拉阴影 | `boolean`               | No       | All      | No                |
| title                                            | 标题栏标题                                                   | `string`                | No       | All      | Yes               |
| titleColor                                       | 允许设置标题的文本颜色                                       | `ColorValue`            | No       | All      | Yes               |
| titleFontFamily                                  | 自定义用于标题的字体系列                                     | `string`                | No       | All      | Yes               |
| titleFontSize                                    | 自定义用于标题的字体大小                                     | `number`                | No       | All      | Yes               |
| titleFontWeight                                  | 自定义用于标题的字体权重                                     | `string`                | No       | All      | Yes               |
| topInsetEnabled<sup>4.8.1</sup>                  | 已废弃，设置此属性无效果                                     | `boolean`               | No       | All      | No                |
| translucent                                      | 标题栏是否透明化                                             | `boolean`               | No       | All      | Yes               |

# SearchBarProps 属性列表

| Name                                      | Description                                                  | Type                                                         | Required | Platform | HarmonyOS Support |
| ----------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ | -------- | -------- | ----------------- |
| autoCapitalize<sup>4.8.1</sup>            | 自动大写行为，默认为 `systemDefault`                         | `'systemDefault' \| 'none' \| 'words' \| 'sentences' \| 'characters'` | No       | All      | No                |
| autoFocus<sup>4.9.0</sup>                 | 挂载时自动聚焦搜索栏                                         | `boolean`                                                    | No       | Android  | Yes               |
| barTintColor                              | 搜索字段背景颜色                                             | `ColorValue`                                                 | No       | All      | Yes               |
| tintColor                                 | 光标插入符号和取消按钮文本的颜色                             | `ColorValue`                                                 | No       | iOS      | Yes               |
| cancelButtonText                          | 用于替代默认 `Cancel` 按钮文本的文本                         | `string`                                                     | No       | iOS      | Yes               |
| disableBackButtonOverride<sup>4.8.1</sup> | 指定返回按钮是否应该关闭搜索栏的文本输入                     | `boolean`                                                    | No       | Android  | No                |
| hideNavigationBar<sup>4.8.1</sup>         | 指示是否应该隐藏导航栏                                       | `boolean`                                                    | No       | iOS      | No                |
| hideWhenScrolling<sup>4.8.1</sup>         | 指示滚动时是否应该隐藏搜索栏                                 | `boolean`                                                    | No       | iOS      | No                |
| inputType                                 | 设置输入类型，默认为 `text`                                  | `'text' \| 'phone' \| 'number' \| 'email'`                   | No       | Android  | Yes               |
| obscureBackground<sup>4.8.1</sup>         | 指示是否应该模糊底层内容                                     | `boolean`                                                    | No       | iOS      | No                |
| placeholder                               | 当搜索字段为空时显示的文本                                   | `string`                                                     | No       | All      | Yes               |
| placement<sup>4.8.1</sup>                 | 搜索栏的位置                                                 | `SearchBarPlacement`                                         | No       | iOS      | No                |
| allowToolbarIntegration<sup>4.9.0</sup>   | 指示系统是否可以在 iPhone 上将搜索栏放置在其他工具栏项目之间 | `boolean`                                                    | No       | iOS      | No                |
| textColor                                 | 搜索字段文本颜色                                             | `ColorValue`                                                 | No       | All      | Yes               |
| hintTextColor                             | 搜索提示文本颜色                                             | `ColorValue`                                                 | No       | Android  | Yes               |
| headerIconColor                           | 标题中显示的搜索和关闭图标颜色                               | `ColorValue`                                                 | No       | Android  | Yes               |
| shouldShowHintSearchIcon                  | 当搜索栏聚焦时显示搜索提示图标                               | `boolean`                                                    | No       | Android  | Yes               |

# StackAnimationTypes 类型值列表

| Name              | Description            | Type                  | Required | Platform | HarmonyOS Support |
| ----------------- | ---------------------- | --------------------- | -------- | -------- | ----------------- |
| default           | 默认动画               | `'default'`           | No       | All      | Yes               |
| fade              | 淡入淡出动画           | `'fade'`              | No       | All      | Yes               |
| fade_from_bottom  | 从底部淡入淡出动画     | `'fade_from_bottom'`  | No       | All      | Yes               |
| flip              | 从右侧滑入动画         | `'flip'`              | No       | All      | Yes               |
| none              | 无动画                 | `'none'`              | No       | All      | Yes               |
| simple_push       | 简单推送动画           | `'simple_push'`       | No       | All      | Yes               |
| slide_from_bottom | 从底部滑入动画         | `'slide_from_bottom'` | No       | All      | Yes               |
| slide_from_right  | 从右侧滑入动画         | `'slide_from_right'`  | No       | All      | Yes               |
| slide_from_left   | 从左侧滑入动画         | `'slide_from_left'`   | No       | All      | Yes               |
| ios_from_right    | iOS 风格从右侧滑入动画 | `'ios_from_right'`    | No       | All      | Yes               |
| ios_from_left     | iOS 风格从左侧滑入动画 | `'ios_from_left'`     | No       | All      | Yes               |



# StackPresentationTypes 类型值列表

| Name                      | Description        | Type                          | Required | Platform | HarmonyOS Support |
| ------------------------- | ------------------ | ----------------------------- | -------- | -------- | ----------------- |
| push                      | 标准推送呈现       | `'push'`                      | No       | All      | Yes               |
| modal                     | 模态呈现           | `'modal'`                     | No       | All      | No                |
| transparentModal          | 透明模态呈现       | `'transparentModal'`          | No       | All      | Yes               |
| containedModal            | 包含式模态呈现     | `'containedModal'`            | No       | All      | Yes               |
| containedTransparentModal | 包含式透明模态呈现 | `'containedTransparentModal'` | No       | All      | Yes               |
| fullScreenModal           | 全屏模态呈现       | `'fullScreenModal'`           | No       | All      | Yes               |
| formSheet                 | 表单表单呈现       | `'formSheet'`                 | No       | All      | No                |
| pageSheet                 | 页面表单呈现       | `'pageSheet'`                 | No       | All      | No                |

# ScreenReplaceTypes 类型值列表

| Name | Description  | Type     | Required | Platform | HarmonyOS Support |
| ---- | ------------ | -------- | -------- | -------- | ----------------- |
| push | 推送新屏幕   | `'push'` | No       | All      | Yes               |
| pop  | 弹出当前屏幕 | `'pop'`  | No       | All      | Yes               |



# ScreenOrientationTypes 类型值列表

| Name            | Description  | Type                | Required | Platform | HarmonyOS Support |
| --------------- | ------------ | ------------------- | -------- | -------- | ----------------- |
| default         | 默认屏幕方向 | `'default'`         | No       | All      | Yes               |
| all             | 所有屏幕方向 | `'all'`             | No       | All      | Yes               |
| portrait        | 竖屏方向     | `'portrait'`        | No       | All      | Yes               |
| portrait_up     | 向上竖屏方向 | `'portrait_up'`     | No       | All      | Yes               |
| portrait_down   | 向下竖屏方向 | `'portrait_down'`   | No       | All      | Yes               |
| landscape       | 横屏方向     | `'landscape'`       | No       | All      | Yes               |
| landscape_left  | 向左横屏方向 | `'landscape_left'`  | No       | All      | Yes               |
| landscape_right | 向右横屏方向 | `'landscape_right'` | No       | All      | Yes               |

# BlurEffectTypes 类型值列表

| Name                         | Description                    | Type                             | Required | Platform | HarmonyOS Support |
| ---------------------------- | ------------------------------ | -------------------------------- | -------- | -------- | ----------------- |
| none                         | 无模糊效果                     | `'none'`                         | No       | All      | Yes               |
| extraLight                   | 极轻量级模糊效果               | `'extraLight'`                   | No       | All      | Yes               |
| light                        | 轻量级模糊效果                 | `'light'`                        | No       | All      | Yes               |
| dark                         | 深色模糊效果                   | `'dark'`                         | No       | All      | Yes               |
| regular                      | 常规模糊效果                   | `'regular'`                      | No       | All      | Yes               |
| prominent                    | 突出模糊效果                   | `'prominent'`                    | No       | All      | No                |
| systemUltraThinMaterial      | 系统超薄材质模糊效果           | `'systemUltraThinMaterial'`      | No       | All      | No                |
| systemThinMaterial           | 系统薄材质模糊效果             | `'systemThinMaterial'`           | No       | All      | No                |
| systemMaterial               | 系统材质模糊效果               | `'systemMaterial'`               | No       | All      | No                |
| systemThickMaterial          | 系统厚材质模糊效果             | `'systemThickMaterial'`          | No       | All      | No                |
| systemChromeMaterial         | 系统Chrome材质模糊效果         | `'systemChromeMaterial'`         | No       | All      | No                |
| systemUltraThinMaterialLight | 系统超薄材质（浅色）模糊效果   | `'systemUltraThinMaterialLight'` | No       | All      | No                |
| systemThinMaterialLight      | 系统薄材质（浅色）模糊效果     | `'systemThinMaterialLight'`      | No       | All      | No                |
| systemMaterialLight          | 系统材质（浅色）模糊效果       | `'systemMaterialLight'`          | No       | All      | No                |
| systemThickMaterialLight     | 系统厚材质（浅色）模糊效果     | `'systemThickMaterialLight'`     | No       | All      | No                |
| systemChromeMaterialLight    | 系统Chrome材质（浅色）模糊效果 | `'systemChromeMaterialLight'`    | No       | All      | No                |
| systemUltraThinMaterialDark  | 系统超薄材质（深色）模糊效果   | `'systemUltraThinMaterialDark'`  | No       | All      | No                |
| systemThinMaterialDark       | 系统薄材质（深色）模糊效果     | `'systemThinMaterialDark'`       | No       | All      | No                |
| systemMaterialDark           | 系统材质（深色）模糊效果       | `'systemMaterialDark'`           | No       | All      | No                |
| systemThickMaterialDark      | 系统厚材质（深色）模糊效果     | `'systemThickMaterialDark'`      | No       | All      | No                |
| systemChromeMaterialDark     | 系统Chrome材质（深色）模糊效果 | `'systemChromeMaterialDark'`     | No       | All      | No                |

# GestureResponseDistanceType 属性列表

| Name   | Description        | Type     | Required | Platform | HarmonyOS Support |
| ------ | ------------------ | -------- | -------- | -------- | ----------------- |
| start  | 手势响应的起始距离 | `number` | No       | All      | Yes               |
| end    | 手势响应的结束距离 | `number` | No       | All      | Yes               |
| top    | 手势响应的顶部距离 | `number` | No       | All      | Yes               |
| bottom | 手势响应的底部距离 | `number` | No       | All      | Yes               |

# SearchBarPlacement 类型值列表

| Name               | Description                            | Type                   | Required | Platform | HarmonyOS Support |
| ------------------ | -------------------------------------- | ---------------------- | -------- | -------- | ----------------- |
| automatic          | 自动选择搜索栏位置                     | `'automatic'`          | No       | All      | No                |
| inline             | 内联搜索栏位置（从 iOS 26 开始已弃用） | `'inline'`             | No       | All      | No                |
| stacked            | 堆叠搜索栏位置                         | `'stacked'`            | No       | All      | No                |
| integrated         | 集成搜索栏位置                         | `'integrated'`         | No       | All      | No                |
| integratedButton   | 集成按钮搜索栏位置                     | `'integratedButton'`   | No       | All      | No                |
| integratedCentered | 集成居中搜索栏位置                     | `'integratedCentered'` | No       | All      | No                |

# SharedHeaderBarButtonItem 属性列表

| Name                  | Description                                            | Type                                                         | Required | Platform | HarmonyOS Support |
| --------------------- | ------------------------------------------------------ | ------------------------------------------------------------ | -------- | -------- | ----------------- |
| index                 | 项目在导航项目数组中的位置                             | `number`                                                     | No       | All      | No                |
| label                 | 项目的标签                                             | `string`                                                     | No       | All      | No                |
| labelStyle            | 项目标签的样式                                         | `{ fontFamily?: string; fontSize?: number; fontWeight?: string; color?: ColorValue; }` | No       | All      | No                |
| icon                  | 项目的图标                                             | `PlatformIconIOS`                                            | No       | All      | No                |
| variant               | 项目的变体                                             | `'plain' \| 'done' \| 'prominent'`                           | No       | All      | No                |
| tintColor             | 应用于项目的 tint 颜色                                 | `ColorValue`                                                 | No       | All      | No                |
| disabled              | 指示项目是否处于禁用状态的布尔值                       | `boolean`                                                    | No       | All      | No                |
| width                 | 项目的宽度                                             | `number`                                                     | No       | All      | No                |
| hidesSharedBackground | 指示此项目可能与栏中其他项目共享的背景是否应该隐藏     | `boolean`                                                    | No       | All      | No                |
| sharesBackground      | 指示此项目是否可以与导航栏或工具栏中的其他项目共享背景 | `boolean`                                                    | No       | All      | No                |
| identifier            | 用于在导航栏或工具栏的过渡中匹配项目的标识符           | `string`                                                     | No       | All      | No                |
| badge                 | 要在项目上渲染的徽章                                   | `{ value: string; style?: { color?: ColorValue; backgroundColor?: ColorValue; fontFamily?: string; fontSize?: number; fontWeight?: string; }; }` | No       | All      | No                |
| accessibilityLabel    | 无障碍标签                                             | `string`                                                     | No       | All      | No                |
| accessibilityHint     | 无障碍提示                                             | `string`                                                     | No       | All      | No                |

# HeaderBarButtonItemWithAction 属性列表

| Name                            | Description                        | Type      | Required | Platform | HarmonyOS Support |
| ------------------------------- | ---------------------------------- | --------- | -------- | -------- | ----------------- |
| onPress                         | 项目被按下时的回调函数             | function  | Yes      | All      | No                |
| selected                        | 指示项目是否处于选中状态的布尔值   | `boolean` | No       | All      | No                |
| changesSelectionAsPrimaryAction | 指示项目是否表示操作或选择的布尔值 | `boolean` | No       | All      | No                |

# HeaderBarButtonItemMenuAction 属性列表

| Name                 | Description                     | Type                                                         | Required | Platform | HarmonyOS Support |
| -------------------- | ------------------------------- | ------------------------------------------------------------ | -------- | -------- | ----------------- |
| type                 | 菜单操作的类型，固定为 'action' | `'action'`                                                   | Yes      | All      | No                |
| label                | 菜单操作的标签                  | `string`                                                     | No       | All      | No                |
| onPress              | 菜单操作被按下时的回调函数      | function                                                     | Yes      | All      | No                |
| icon                 | 菜单操作的图标                  | `PlatformIconIOSSfSymbol`                                    | No       | All      | No                |
| state                | 菜单项的状态                    | `'on' \| 'off' \| 'mixed'`                                   | No       | All      | No                |
| attributes           | 菜单项的属性                    | `'destructive' \| 'disabled' \| 'hidden' \| 'keepsMenuPresented'` | No       | All      | No                |
| discoverabilityLabel | 菜单项的可发现性标签            | `string`                                                     | No       | All      | No                |

# HeaderBarButtonItemSubmenu 属性列表

| Name  | Description                    | Type                                           | Required | Platform | HarmonyOS Support |
| ----- | ------------------------------ | ---------------------------------------------- | -------- | -------- | ----------------- |
| type  | 子菜单的类型，固定为 'submenu' | `'submenu'`                                    | Yes      | All      | No                |
| label | 子菜单的标签                   | `string`                                       | No       | All      | No                |
| icon  | 子菜单的图标                   | `PlatformIconIOSSfSymbol`                      | No       | All      | No                |
| items | 子菜单的项目列表               | `HeaderBarButtonItemWithMenu['menu']['items']` | Yes      | All      | No                |

# HeaderBarButtonItemWithMenu 属性列表

| Name | Description    | Type                                                         | Required | Platform | HarmonyOS Support |
| ---- | -------------- | ------------------------------------------------------------ | -------- | -------- | ----------------- |
| menu | 按钮的菜单配置 | `{ label?: string; items: (HeaderBarButtonItemMenuAction \| HeaderBarButtonItemSubmenu)[]; }` | Yes      | All      | No                |

# HeaderBarButtonItemSpacing 属性列表

| Name    | Description    | Type     | Required | Platform | HarmonyOS Support |
| ------- | -------------- | -------- | -------- | -------- | ----------------- |
| spacing | 按钮之间的间距 | `number` | Yes      | All      | No                |

# HeaderBarButtonItem 类型值列表

| Name                          | Description              | Type                            | Required | Platform | HarmonyOS Support |
| ----------------------------- | ------------------------ | ------------------------------- | -------- | -------- | ----------------- |
| HeaderBarButtonItemWithAction | 带有点击动作的导航栏按钮 | `HeaderBarButtonItemWithAction` | No       | All      | No                |
| HeaderBarButtonItemWithMenu   | 带有菜单的导航栏按钮     | `HeaderBarButtonItemWithMenu`   | No       | All      | No                |
| HeaderBarButtonItemSpacing    | 导航栏按钮之间的间距     | `HeaderBarButtonItemSpacing`    | No       | All      | No                |

# BottomTabs类型值列表

| Name                               | Description                | Type                                               | Required | Platform | HarmonyOS Support |
| ---------------------------------- | -------------------------- | -------------------------------------------------- | -------- | -------- | ----------------- |
| `tabBarBackgroundColor`            | 标签栏背景颜色             | `ColorValue`                                       | No       | Android  | No                |
| `tabBarItemTitleFontFamily`        | 标签项标题字体             | `string`                                           | No       | Android  | No                |
| `tabBarItemTitleFontSize`          | 标签项标题字体大小         | `number`                                           | No       | Android  | No                |
| `tabBarItemTitleFontSizeActive`    | 选中状态标签项标题字体大小 | `number`                                           | No       | Android  | No                |
| `tabBarItemTitleFontWeight`        | 标签项标题字体粗细         | `string`                                           | No       | Android  | No                |
| `tabBarItemTitleFontStyle`         | 标签项标题字体样式         | `string`                                           | No       | Android  | No                |
| `tabBarItemTitleFontColor`         | 标签项标题文字颜色         | `ColorValue`                                       | No       | Android  | No                |
| `tabBarItemTitleFontColorActive`   | 选中状态标签项标题文字颜色 | `ColorValue`                                       | No       | Android  | No                |
| `tabBarItemIconColor`              | 标签项图标颜色             | `ColorValue`                                       | No       | Android  | No                |
| `tabBarItemIconColorActive`        | 选中状态标签项图标颜色     | `ColorValue`                                       | No       | Android  | No                |
| `tabBarItemActiveIndicatorColor`   | 标签项活动指示器颜色       | `ColorValue`                                       | No       | Android  | No                |
| `tabBarItemActiveIndicatorEnabled` | 是否启用标签项活动指示器   | `boolean`                                          | No       | Android  | No                |
| `tabBarItemRippleColor`            | 标签项涟漪效果颜色         | `ColorValue`                                       | No       | Android  | No                |
| `tabBarItemLabelVisibilityMode`    | 标签项标签可见性模式       | `'auto' \| 'selected' \| 'labeled' \| 'unlabeled'` | No       | Android  | No                |

# BottomTabsScreen类型值列表

| Name                             | Description                                      | Type                                        | Required | Platform     | HarmonyOS Support |
| -------------------------------- | ------------------------------------------------ | ------------------------------------------- | -------- | ------------ | ----------------- |
| `tabKey`                         | 标签页唯一标识符（必填）                         | `string`                                    | **Yes**  | Android, iOS | No                |
| `title`                          | 标签页标题                                       | `string`                                    | No       | Android, iOS | No                |
| `isFocused`                      | 聚焦的标签页                                     | `boolean`                                   | No       | Android, iOS | No                |
| `badgeValue`                     | 标签页徽章文本                                   | `string`                                    | No       | Android, iOS | No                |
| `orientation`                    | 标签页的屏幕方向                                 | `BottomTabsScreenOrientation`               | No       | iOS          | No                |
| `iconImageSource`                | 标签正常的图标资源                               | `ImageSourcePropType`                       | No       | Android, iOS | No                |
| `selectedIconImageSource`        | 标签选中的图标资源                               | `ImageSourcePropType`                       | No       | Android, iOS | No                |
| `tabBarItemBadgeTextColor`       | 标签项徽章文字颜色                               | `ColorValue`                                | No       | Android      | No                |
| `tabBarItemBadgeBackgroundColor` | 标签项徽章背景颜色                               | `ColorValue`                                | No       | Android, iOS | No                |
| `systemItem`                     | 标签项使用系统图标类型                           | `BottomTabsSystemItem`                      | No       | iOS          | No                |
| `tabBarBlurEffect`               | 标签栏模糊效果                                   | `BottomTabsScreenBlurEffect`                | No       | iOS          | No                |
| `standardAppearance`             | 单标签自定义属性，对标ios                        | `BottomTabsScreenAppearance`                | No       | iOS          | No                |
| `onWillAppear`                   | 页面即将进入前台、即将可见时触发                 | `BottomTabsScreenEventHandler<EmptyObject>` | No       | Android, iOS | No                |
| `onDidAppear`                    | 页面已经完全显示并进入前台后触发                 | `BottomTabsScreenEventHandler<EmptyObject>` | No       | Android, iOS | No                |
| `onWillDisappear`                | 页面即将离开前台、即将不可见时触发（但尚未消失） | `BottomTabsScreenEventHandler<EmptyObject>` | No       | Android, iOS | No                |
| `onDidDisappear`                 | 页面已经完全不可见（退出前台）后触发             | `BottomTabsScreenEventHandler<EmptyObject>` | No       | Android, iOS | No                |

## 遗留问题

- [ ] formSheet页面暂使用普通页面，该页面使用的Context.openBindSheet系统方法存在绑定的js页面绑定的位置错乱，造成按钮事件会无法响应。需要系统修正后补充。  [issue#4](https://github.com/react-native-oh-library/react-native-harmony-screens/issues/4)

- [ ] RNSScreenFooter依赖formSheet。需要实现formSheet功能后再补充该功能。  [issue#28](https://github.com/react-native-oh-library/react-native-harmony-screens/issues/28)

- [ ] GestureDetectorProvider按原库的引用方式在77环境上引用不到，需要系统框架定位处理。  [issue#29](https://github.com/react-native-oh-library/react-native-harmony-screens/issues/29)

- [ ] 在Screen和其子组件中通过Option有设置不同属性时，在77环境ets侧接收到的属性有丢失。需要系统框架定位处理后。  [issue#30](https://github.com/react-native-oh-library/react-native-harmony-screens/issues/30)

- [ ] sheetInitialDetent 打开后，表单的棘爪索引应扩展到。formsheet功能的属性。 未实现
- [ ] sheetElevation 描述表单标高的整数值，影响表单顶部边缘的阴影。formsheet功能的属性。 未实现
- [ ] sheetAllowedDetents 描述表单可以放置的高度。formsheet功能的属性。 未实现
- [ ] sheetLargestUndimmedDetent 最大的表单棘爪，其下方视图不会变暗。formsheet功能的属性。 未实现
- [ ] sheetGrabberVisible 布尔值，指示工作表顶部是否显示抓取器。formsheet功能的属性。 未实现
- [ ] sheetCornerRadius 表单将尝试渲染的角半径。formsheet功能的属性。 未实现
- [ ] sheetExpandsWhenScrolledToEdge 滚动时，表单是否应扩展到更大的棘爪。formsheet功能的属性。 未实现
- [ ] onSheetDetentChanged 当当前屏幕处于“formSheet”演示状态并且其定位符已更改时调用的回调。formsheet功能的回调。 未实现
- [ ] scrollEdgeEffects，BottomTabs当前架构不支持。 未实现

## 其他

## 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/software-mansion/react-native-screens/blob/main/LICENSE) ，请自由地享受和参与开源。
