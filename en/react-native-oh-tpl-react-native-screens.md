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
+ "RNSSafeAreaView", 
+ "RNSStackScreen", 
+ "RNSScreenStackHost", 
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
| enableScreens                                             | Supports native and React Native View                        | function | No       | iOS Android | Yes               |
| enableFreeze                                              | Support for react-freeze, using ReactSuspense mechanism to prevent partial rendering of React component tree | function | No       | iOS Android | Yes               |
| createNativeStackNavigator                                | Provides screen switching capability                         | function | No       | iOS Android | NO                |
| NativeStackNavigationProp                                 | Encapsulation of page switching properties                   | object   | No       | iOS Android | Yes               |
| NativeStackNavigationOptions                              | Encapsulation of navigation bar property settings            | object   | No       | iOS Android | NO                |
| FullWindowOverlay                                         | A component that can place its child components above other components | object   | No       | iOS Android | NO                |
| useTransitionProgress                                     | Provides animation interpolator for screen transitions       | function | No       | iOS Android | NO                |
| userReanimatedTransitionProgress ReanimatedScreenProvider | Frame callback called during screen switching, used for react-native-reanimated 2.0 and above versions, and encapsulated using ReanimatedScreenProvider | function | No       | iOS Android | NO                |
| userHeaderHeight                                          | Calculates the height of the static title bar, which changes when the screen orientation changes | function | No       | iOS Android | NO                |
| userAnimatedHeaderHeight                                  | Dynamically calculates the height of the title bar, which changes with each view layout change | function | No       | iOS Android | NO                |
| type                                                      | Subtitle type                                                | property | No       | iOS Android | Yes               |

# ScreenProps 属性列表

| Name                                         | Description                                                  | Type                                                         | Required | Platform    | HarmonyOS Support |
| -------------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ | -------- | ----------- | ----------------- |
| onClose                                      | Close search                                                  | function                                                     | No       | iOS Android | Yes               |
| onOpen                                       | Show search                                                  | function                                                     | No       | iOS Android | Yes               |
| onSearchFocus                                | Search bar focus                                              | function                                                     | No       | iOS Android | Yes               |
| onSearchBlur                                 | Search bar lose focus                                         | function                                                     | No       | iOS Android | Yes               |
| onSearchButtonPress                          | Search                                                        | function                                                     | No       | iOS Android | Yes               |
| onCancelButtonPress                          | Cancel search                                                 | function                                                     | No       | iOS Android | Yes               |
| onChangeText                                 | Search bar text change                                        | function                                                     | No       | iOS Android | Yes               |
| customAnimationOnSwipe<sup>4.8.1</sup>       | Boolean value indicating whether the swipe dismiss should trigger the animation provided by "stackAnimation". Defaults to "false". | `boolean`                                                    | No       | iOS         | No                |
| fullScreenSwipeEnabled                       | Full screen swipe                                             | `boolean`                                                    | No       | iOS         | Yes               |
| fullScreenSwipeShadowEnabled<sup>4.8.1</sup> | Boolean value indicating whether the full screen dismiss gesture should have a shadow under the view during transition. The gesture uses a custom transition, so there is no shadow by default. When enabled, a custom shadow view is added during the transition to try to mimic the default iOS shadow. Defaults to "true". | `boolean`                                                    | No       | iOS         | No                |
| gestureEnabled                               | Whether to enable gesture swipe                               | `boolean`                                                    | No       | iOS         | Yes               |
| gestureResponseDistance                      | Effective area for gesture swipe                              | `GestureResponseDistanceType`                                | No       | iOS         | Yes               |
| homeIndicatorHidden<sup>4.8.1</sup>          | Whether the home indicator should be hidden on this screen. Defaults to "false". | `boolean`                                                    | No       | iOS         | No                |
| hideKeyboardOnSwipe<sup>4.8.1</sup>          | Whether the keyboard should be hidden when swiping to the previous screen. Defaults to "false". | `boolean`                                                    | No       | iOS         | No                |
| scrollEdgeEffects<sup>4.9.0</sup>            | Configures scroll edge effects for ScrollView content        | scrollEdgeEffects                                            | No       | iOS         | No                |
| onAppear                                     | Page appears                                                 | function                                                     | No       | All         | Yes               |
| onDisappear                                  | Page disappears                                              | function                                                     | No       | All         | Yes               |
| onSheetDetentChanged                         | Callback called when the current screen is in `formSheet` presentation state and its detent changes | function                                                     | No       | All         | No                |
| onWillAppear                                 | Page will appear                                             | function                                                     | No       | All         | Yes               |
| onWillDisappear                              | Page will disappear                                          | function                                                     | No       | All         | Yes               |
| preventNativeDismiss                         | Indicates whether to prevent the current screen from being dismissed, defaults to `false` | `boolean`                                                    | No       | iOS         | Yes               |
| replaceAnimation                             | Stack entry/exit type                                        | `ScreenReplaceTypes`                                         | No       | All         | Yes               |
| screenId                                     | Way to identify the screen in native code                    | `string \| undefined`                                        | No       | iOS         | Yes               |
| screenOrientation                            | Screen display orientation                                   | `ScreenOrientationTypes`                                     | No       | All         | Yes               |
| sheetAllowedDetents                          | Describes the heights where the sheet can rest, only effective when `presentation` is set to `formSheet` | `number[] \| 'fitToContents' \| 'medium' \| 'large' \| 'all'` | No       | All         | No                |
| sheetElevation                               | Describes the elevation of the sheet, affecting the shadow on the top edge of the sheet | `number`                                                     | No       | Android     | No                |
| sheetExpandsWhenScrolledToEdge               | Indicates whether the sheet should expand to a larger detent when scrolled to the edge, defaults to `true` | `boolean`                                                    | No       | iOS         | No                |
| sheetCornerRadius                            | The corner radius the sheet will try to render               | `number`                                                     | No       | iOS         | No                |
| sheetGrabberVisible                          | Indicates whether the sheet should show a grabber at the top, defaults to `false` | `boolean`                                                    | No       | iOS         | No                |
| stackAnimation                               | Appear/disappear animation when the screen is pushed or popped from the top of the stack | `StackAnimationTypes`                                        | No       | All         | Yes               |
| stackPresentation                            | How the screen should be presented                           | `StackPresentationTypes`                                     | No       | All         | Yes               |
| statusBarAnimation<sup>4.8.1</sup>           | Sets status bar animation (similar to `StatusBar` component) | `'none' \| 'fade' \| 'slide'`                                | No       | All         | No                |
| statusBarColor                               | Sets status bar color (deprecated)                           | `ColorValue`                                                 | No       | All         | No                |
| statusBarHidden                              | Indicates whether the status bar should be hidden on this screen, defaults to `false` | `boolean`                                                    | No       | All         | Yes               |
| statusBarStyle                               | Sets status bar style (similar to `StatusBar` component)     | `'inverted' \| 'auto' \| 'light' \| 'dark'`                  | No       | All         | Yes               |
| statusBarTranslucent                         | Sets whether the status bar is translucent                   | `boolean`                                                    | No       | All         | Yes               |
| transitionDuration                           | Changes the duration (in milliseconds) of `slide_from_bottom`, `fade_from_bottom`, `fade`, and `simple_push` transitions on iOS, defaults to `500` | `number`                                                     | No       | iOS         | Yes               |
| onGestureCancel                              | Callback called when swipe back is canceled                  | function                                                     | No       | All         | Yes               |



# ScreenStackHeaderConfigProps 属性列表

| Name                                             | Description                                                  | Type                    | Required | Platform | HarmonyOS Support |
| ------------------------------------------------ | ------------------------------------------------------------ | ----------------------- | -------- | -------- | ----------------- |
| backButtonInCustomView<sup>4.8.1</sup>           | Whether to show back button when customizing left title      | `boolean`               | No       | All      | No                |
| backgroundColor                                  | Controls the color of the navigation title                   | `ColorValue`            | No       | All      | Yes               |
| backTitle                                        | Back button text content                                     | `string`                | No       | iOS      | Yes               |
| backTitleFontSize                                | Back button text font size                                  | `number`                | No       | iOS      | Yes               |
| backTitleVisible<sup>deprecated from 4.8.1</sup> | Whether back button text is visible                          | `boolean`               | No       | iOS      | Yes               |
| blurEffect<sup>4.8.1</sup>                       | Blur effect applied to the title, used with backgroundColor alpha < 1 | `BlurEffectTypes`       | No       | iOS      | Yes               |
| color<sup>4.8.1</sup>                            | Controls the color of items rendered on the title, including back icon, back text, and title text | `ColorValue`            | No       | All      | Yes               |
| direction                                        | Whether the stack should be in rtl or ltr form               | `'rtl' \| 'ltr'`        | No       | All      | No                |
| disableBackButtonMenu<sup>4.8.1</sup>            | Controls whether to show menu on long press of back button on iOS >= 14 | `boolean`               | No       | iOS      | No                |
| backButtonDisplayMode<sup>4.8.1</sup>            | Controls the behavior of the back button                     | `BackButtonDisplayMode` | No       | iOS      | No                |
| headerLeftBarButtonItems<sup>4.9.0</sup>         | Array of UIBarButtomItems on the left side of the title     | `HeaderBarButtonItem[]` | No       | iOS      | No                |
| headerRightBarButtonItems<sup>4.9.0</sup>        | Array of UIBarButtomItems on the right side of the title    | `HeaderBarButtonItem[]` | No       | iOS      | No                |
| hidden                                           | Hide the title bar                                           | `boolean`               | No       | All      | Yes               |
| hideBackButton                                   | Hide the back button in the title bar                        | `boolean`               | No       | All      | Yes               |
| hideShadow                                       | Controls whether to hide the shadow or bottom border of the title bar | `boolean`               | No       | All      | Yes               |
| largeTitle<sup>4.8.1</sup>                       | Sets native property to prefer large title (as in iOS Settings) | `boolean`               | No       | iOS      | No                |
| largeTitleBackgroundColor                        | Controls the color of the navigation title when the edge of any scrollable content reaches the matching edge of the navigation bar | `ColorValue`            | No       | All      | No                |
| largeTitleColor<sup>4.8.1</sup>                  | Custom color for large title, defaults to titleColor property | `ColorValue`            | No       | iOS      | No                |
| largeTitleFontFamily<sup>4.8.1</sup>             | Custom font family for large title                           | `string`                | No       | iOS      | No                |
| largeTitleFontSize<sup>4.8.1</sup>               | Custom font size for large title                             | `number`                | No       | iOS      | No                |
| largeTitleFontWeight<sup>4.8.1</sup>             | Custom font weight for large title                           | `string`                | No       | iOS      | No                |
| largeTitleHideShadow<sup>4.8.1</sup>             | Allows disabling the drop shadow under the navigation title when the edge of any scrollable content reaches the matching edge of the navigation bar | `boolean`               | No       | All      | No                |
| title                                            | Title bar title                                              | `string`                | No       | All      | Yes               |
| titleColor                                       | Allows setting the text color of the title                   | `ColorValue`            | No       | All      | Yes               |
| titleFontFamily                                  | Custom font family for title                                | `string`                | No       | All      | Yes               |
| titleFontSize                                    | Custom font size for title                                  | `number`                | No       | All      | Yes               |
| titleFontWeight                                  | Custom font weight for title                                | `string`                | No       | All      | Yes               |
| topInsetEnabled<sup>4.8.1</sup>                  | Deprecated, setting this property has no effect             | `boolean`               | No       | All      | No                |
| translucent                                      | Whether the title bar is translucent                         | `boolean`               | No       | All      | Yes               |

# SearchBarProps 属性列表

| Name                                      | Description                                                  | Type                                                         | Required | Platform | HarmonyOS Support |
| ----------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ | -------- | -------- | ----------------- |
| autoCapitalize<sup>4.8.1</sup>            | Auto-capitalization behavior, defaults to `systemDefault`    | `'systemDefault' \| 'none' \| 'words' \| 'sentences' \| 'characters'` | No       | All      | No                |
| autoFocus<sup>4.9.0</sup>                 | Auto-focus search bar when mounted                           | `boolean`                                                    | No       | Android  | Yes               |
| barTintColor                              | Search field background color                                | `ColorValue`                                                 | No       | All      | Yes               |
| tintColor                                 | Color of cursor caret and cancel button text                 | `ColorValue`                                                 | No       | iOS      | Yes               |
| cancelButtonText                          | Text to replace default `Cancel` button text                 | `string`                                                     | No       | iOS      | Yes               |
| disableBackButtonOverride<sup>4.8.1</sup> | Specifies whether back button should close search bar text input | `boolean`                                                    | No       | Android  | No                |
| hideNavigationBar<sup>4.8.1</sup>         | Indicates whether navigation bar should be hidden            | `boolean`                                                    | No       | iOS      | No                |
| hideWhenScrolling<sup>4.8.1</sup>         | Indicates whether search bar should be hidden when scrolling | `boolean`                                                    | No       | iOS      | No                |
| inputType                                 | Sets input type, defaults to `text`                          | `'text' \| 'phone' \| 'number' \| 'email'`                   | No       | Android  | Yes               |
| obscureBackground<sup>4.8.1</sup>         | Indicates whether underlying content should be blurred       | `boolean`                                                    | No       | iOS      | No                |
| placeholder                               | Text displayed when search field is empty                    | `string`                                                     | No       | All      | Yes               |
| placement<sup>4.8.1</sup>                 | Placement of the search bar                                  | `SearchBarPlacement`                                         | No       | iOS      | No                |
| allowToolbarIntegration<sup>4.9.0</sup>   | Indicates whether system can place search bar between other toolbar items on iPhone | `boolean`                                                    | No       | iOS      | No                |
| textColor                                 | Search field text color                                      | `ColorValue`                                                 | No       | All      | Yes               |
| hintTextColor                             | Search hint text color                                       | `ColorValue`                                                 | No       | Android  | Yes               |
| headerIconColor                           | Color of search and close icons displayed in title           | `ColorValue`                                                 | No       | Android  | Yes               |
| shouldShowHintSearchIcon                  | Show search hint icon when search bar is focused             | `boolean`                                                    | No       | Android  | Yes               |

# StackAnimationTypes 类型值列表

| Name              | Description            | Type                  | Required | Platform | HarmonyOS Support |
| ----------------- | ---------------------- | --------------------- | -------- | -------- | ----------------- |
| default           | Default animation      | `'default'`           | No       | All      | Yes               |
| fade              | Fade in/out animation  | `'fade'`              | No       | All      | Yes               |
| fade_from_bottom  | Fade in/out from bottom | `'fade_from_bottom'`  | No       | All      | Yes               |
| flip              | Slide in from right    | `'flip'`              | No       | All      | Yes               |
| none              | No animation           | `'none'`              | No       | All      | Yes               |
| simple_push       | Simple push animation  | `'simple_push'`       | No       | All      | Yes               |
| slide_from_bottom | Slide in from bottom   | `'slide_from_bottom'` | No       | All      | Yes               |
| slide_from_right  | Slide in from right    | `'slide_from_right'`  | No       | All      | Yes               |
| slide_from_left   | Slide in from left     | `'slide_from_left'`   | No       | All      | Yes               |
| ios_from_right    | iOS-style slide from right | `'ios_from_right'`    | No       | All      | Yes               |
| ios_from_left     | iOS-style slide from left | `'ios_from_left'`     | No       | All      | Yes               |



# StackPresentationTypes 类型值列表

| Name                      | Description        | Type                          | Required | Platform | HarmonyOS Support |
| ------------------------- | ------------------ | ----------------------------- | -------- | -------- | ----------------- |
| push                      | Standard push presentation | `'push'`                      | No       | All      | Yes               |
| modal                     | Modal presentation       | `'modal'`                     | No       | All      | No                |
| transparentModal          | Transparent modal presentation | `'transparentModal'`          | No       | All      | Yes               |
| containedModal            | Contained modal presentation | `'containedModal'`            | No       | All      | Yes               |
| containedTransparentModal | Contained transparent modal presentation | `'containedTransparentModal'` | No       | All      | Yes               |
| fullScreenModal           | Full screen modal presentation | `'fullScreenModal'`           | No       | All      | Yes               |
| formSheet                 | Form sheet presentation   | `'formSheet'`                 | No       | All      | No                |
| pageSheet                 | Page sheet presentation   | `'pageSheet'`                 | No       | All      | No                |

# ScreenReplaceTypes 类型值列表

| Name | Description  | Type     | Required | Platform | HarmonyOS Support |
| ---- | ------------ | -------- | -------- | -------- | ----------------- |
| push | Push new screen   | `'push'` | No       | All      | Yes               |
| pop  | Pop current screen | `'pop'`  | No       | All      | Yes               |



# ScreenOrientationTypes 类型值列表

| Name            | Description  | Type                | Required | Platform | HarmonyOS Support |
| --------------- | ------------ | ------------------- | -------- | -------- | ----------------- |
| default         | Default screen orientation | `'default'`         | No       | All      | Yes               |
| all             | All screen orientations | `'all'`             | No       | All      | Yes               |
| portrait        | Portrait orientation     | `'portrait'`        | No       | All      | Yes               |
| portrait_up     | Portrait up orientation | `'portrait_up'`     | No       | All      | Yes               |
| portrait_down   | Portrait down orientation | `'portrait_down'`   | No       | All      | Yes               |
| landscape       | Landscape orientation     | `'landscape'`       | No       | All      | Yes               |
| landscape_left  | Landscape left orientation | `'landscape_left'`  | No       | All      | Yes               |
| landscape_right | Landscape right orientation | `'landscape_right'` | No       | All      | Yes               |

# BlurEffectTypes 类型值列表

| Name                         | Description                    | Type                             | Required | Platform | HarmonyOS Support |
| ---------------------------- | ------------------------------ | -------------------------------- | -------- | -------- | ----------------- |
| none                         | No blur effect                     | `'none'`                         | No       | All      | Yes               |
| extraLight                   | Extra light blur effect               | `'extraLight'`                   | No       | All      | Yes               |
| light                        | Light blur effect                 | `'light'`                        | No       | All      | Yes               |
| dark                         | Dark blur effect                   | `'dark'`                         | No       | All      | Yes               |
| regular                      | Regular blur effect                   | `'regular'`                      | No       | All      | Yes               |
| prominent                    | Prominent blur effect                   | `'prominent'`                    | No       | All      | No                |
| systemUltraThinMaterial      | System ultra thin material blur effect           | `'systemUltraThinMaterial'`      | No       | All      | No                |
| systemThinMaterial           | System thin material blur effect             | `'systemThinMaterial'`           | No       | All      | No                |
| systemMaterial               | System material blur effect               | `'systemMaterial'`               | No       | All      | No                |
| systemThickMaterial          | System thick material blur effect             | `'systemThickMaterial'`          | No       | All      | No                |
| systemChromeMaterial         | System Chrome material blur effect         | `'systemChromeMaterial'`         | No       | All      | No                |
| systemUltraThinMaterialLight | System ultra thin material (light) blur effect | `'systemUltraThinMaterialLight'` | No       | All      | No                |
| systemThinMaterialLight      | System thin material (light) blur effect | `'systemThinMaterialLight'`      | No       | All      | No                |
| systemMaterialLight          | System material (light) blur effect | `'systemMaterialLight'`          | No       | All      | No                |
| systemThickMaterialLight     | System thick material (light) blur effect | `'systemThickMaterialLight'`     | No       | All      | No                |
| systemChromeMaterialLight    | System Chrome material (light) blur effect | `'systemChromeMaterialLight'`    | No       | All      | No                |
| systemUltraThinMaterialDark  | System ultra thin material (dark) blur effect | `'systemUltraThinMaterialDark'`  | No       | All      | No                |
| systemThinMaterialDark       | System thin material (dark) blur effect | `'systemThinMaterialDark'`       | No       | All      | No                |
| systemMaterialDark           | System material (dark) blur effect | `'systemMaterialDark'`           | No       | All      | No                |
| systemThickMaterialDark      | System thick material (dark) blur effect | `'systemThickMaterialDark'`      | No       | All      | No                |
| systemChromeMaterialDark     | System Chrome material (dark) blur effect | `'systemChromeMaterialDark'`     | No       | All      | No                |

# GestureResponseDistanceType 属性列表

| Name   | Description        | Type     | Required | Platform | HarmonyOS Support |
| ------ | ------------------ | -------- | -------- | -------- | ----------------- |
| start  | Gesture response start distance | `number` | No       | All      | Yes               |
| end    | Gesture response end distance | `number` | No       | All      | Yes               |
| top    | Gesture response top distance | `number` | No       | All      | Yes               |
| bottom | Gesture response bottom distance | `number` | No       | All      | Yes               |

# SearchBarPlacement 类型值列表

| Name               | Description                            | Type                   | Required | Platform | HarmonyOS Support |
| ------------------ | -------------------------------------- | ---------------------- | -------- | -------- | ----------------- |
| automatic          | Automatically select search bar position | `'automatic'`          | No       | All      | No                |
| inline             | Inline search bar position (deprecated from iOS 26) | `'inline'`             | No       | All      | No                |
| stacked            | Stacked search bar position | `'stacked'`            | No       | All      | No                |
| integrated         | Integrated search bar position | `'integrated'`         | No       | All      | No                |
| integratedButton   | Integrated button search bar position | `'integratedButton'`   | No       | All      | No                |
| integratedCentered | Integrated centered search bar position | `'integratedCentered'` | No       | All      | No                |

# SharedHeaderBarButtonItem 属性列表

| Name                  | Description                                            | Type                                                         | Required | Platform | HarmonyOS Support |
| --------------------- | ------------------------------------------------------ | ------------------------------------------------------------ | -------- | -------- | ----------------- |
| index                 | Position of the item in the navigation item array | `number`                                                     | No       | All      | No                |
| label                 | Label of the item | `string`                                                     | No       | All      | No                |
| labelStyle            | Style of the item label | `{ fontFamily?: string; fontSize?: number; fontWeight?: string; color?: ColorValue; }` | No       | All      | No                |
| icon                  | Icon of the item | `PlatformIconIOS`                                            | No       | All      | No                |
| variant               | Variant of the item | `'plain' \| 'done' \| 'prominent'`                           | No       | All      | No                |
| tintColor             | Tint color applied to the item | `ColorValue`                                                 | No       | All      | No                |
| disabled              | Boolean indicating whether the item is disabled | `boolean`                                                    | No       | All      | No                |
| width                 | Width of the item | `number`                                                     | No       | All      | No                |
| hidesSharedBackground | Indicates whether the background that this item may share with other items in the bar should be hidden | `boolean`                                                    | No       | All      | No                |
| sharesBackground      | Indicates whether this item can share a background with other items in the navigation bar or toolbar | `boolean`                                                    | No       | All      | No                |
| identifier            | Identifier used to match items during navigation bar or toolbar transitions | `string`                                                     | No       | All      | No                |
| badge                 | Badge to render on the item | `{ value: string; style?: { color?: ColorValue; backgroundColor?: ColorValue; fontFamily?: string; fontSize?: number; fontWeight?: string; }; }` | No       | All      | No                |
| accessibilityLabel    | Accessibility label | `string`                                                     | No       | All      | No                |
| accessibilityHint     | Accessibility hint | `string`                                                     | No       | All      | No                |

# HeaderBarButtonItemWithAction 属性列表

| Name                            | Description                        | Type      | Required | Platform | HarmonyOS Support |
| ------------------------------- | ---------------------------------- | --------- | -------- | -------- | ----------------- |
| onPress                         | Callback function when the item is pressed | function  | Yes      | All      | No                |
| selected                        | Boolean indicating whether the item is selected | `boolean` | No       | All      | No                |
| changesSelectionAsPrimaryAction | Boolean indicating whether the item represents an action or selection | `boolean` | No       | All      | No                |

# HeaderBarButtonItemMenuAction 属性列表

| Name                 | Description                     | Type                                                         | Required | Platform | HarmonyOS Support |
| -------------------- | ------------------------------- | ------------------------------------------------------------ | -------- | -------- | ----------------- |
| type                 | Type of menu action, fixed as 'action' | `'action'`                                                   | Yes      | All      | No                |
| label                | Label of the menu action | `string`                                                     | No       | All      | No                |
| onPress              | Callback function when the menu action is pressed | function                                                     | Yes      | All      | No                |
| icon                 | Icon of the menu action | `PlatformIconIOSSfSymbol`                                    | No       | All      | No                |
| state                | State of the menu item | `'on' \| 'off' \| 'mixed'`                                   | No       | All      | No                |
| attributes           | Attributes of the menu item | `'destructive' \| 'disabled' \| 'hidden' \| 'keepsMenuPresented'` | No       | All      | No                |
| discoverabilityLabel | Discoverability label of the menu item | `string`                                                     | No       | All      | No                |

# HeaderBarButtonItemSubmenu 属性列表

| Name  | Description                    | Type                                           | Required | Platform | HarmonyOS Support |
| ----- | ------------------------------ | ---------------------------------------------- | -------- | -------- | ----------------- |
| type  | Type of submenu, fixed as 'submenu' | `'submenu'`                                    | Yes      | All      | No                |
| label | Label of the submenu | `string`                                       | No       | All      | No                |
| icon  | Icon of the submenu | `PlatformIconIOSSfSymbol`                      | No       | All      | No                |
| items | List of items in the submenu | `HeaderBarButtonItemWithMenu['menu']['items']` | Yes      | All      | No                |

# HeaderBarButtonItemWithMenu 属性列表

| Name | Description    | Type                                                         | Required | Platform | HarmonyOS Support |
| ---- | -------------- | ------------------------------------------------------------ | -------- | -------- | ----------------- |
| menu | Menu configuration for the button | `{ label?: string; items: (HeaderBarButtonItemMenuAction \| HeaderBarButtonItemSubmenu)[]; }` | Yes      | All      | No                |

# HeaderBarButtonItemSpacing 属性列表

| Name    | Description    | Type     | Required | Platform | HarmonyOS Support |
| ------- | -------------- | -------- | -------- | -------- | ----------------- |
| spacing | Spacing between buttons | `number` | Yes      | All      | No                |

# HeaderBarButtonItem 类型值列表

| Name                          | Description              | Type                            | Required | Platform | HarmonyOS Support |
| ----------------------------- | ------------------------ | ------------------------------- | -------- | -------- | ----------------- |
| HeaderBarButtonItemWithAction | Navigation bar button with click action | `HeaderBarButtonItemWithAction` | No       | All      | No                |
| HeaderBarButtonItemWithMenu   | Navigation bar button with menu | `HeaderBarButtonItemWithMenu`   | No       | All      | No                |
| HeaderBarButtonItemSpacing    | Spacing between navigation bar buttons | `HeaderBarButtonItemSpacing`    | No       | All      | No                |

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

## 其他

## 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/software-mansion/react-native-screens/blob/main/LICENSE) ，请自由地享受和参与开源。
