> Template version: v0.4.0

<p align="center">
  <h1 align="center"> <code>@react-native-ohos/react-native-screens</code> </h1>
</p>

This project is based on [react-native-screens](https://github.com/software-mansion/react-native-screens).

Please refer to the Releases page of the third-party library for the corresponding version information

| Name | Version | Release Information       | Supported RN Version | Supported Autolink | Compile API Version | Community Baseline Version | npm Address     |
| --------------| ---------- | ------------------------------------------------------------ | ---------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-screens | ~ 4.9.0 | [@react-native-ohos/react-native-screens Releases](https://github.com/react-native-oh-library/react-native-harmony-screens/releases) | 0.82.* | No | API12+ | 4.17.1 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-screens) |
| @react-native-ohos/react-native-screens | ~ 4.8.1              | [@react-native-ohos/react-native-screens Releases](https://github.com/react-native-oh-library/react-native-harmony-screens/releases)   | 0.77.*       | No | API12+ | 4.8.0 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-screens) |
| @react-native-ohos/react-native-screens | ~ 3.34.1             | [@react-native-ohos/react-native-screens Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-screens/releases)   | 0.72.*       | Yes | API12+ | 3.34.0 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-screens) |
| @react-native-oh-tpl/react-native-screens | <= 3.34.0-0.0.2@deprecated  | [@react-native-oh-tpl/react-native-screens Releases(deprecated)](https://github.com/react-native-oh-library/react-native-harmony-screens/releases) | 0.72.*       | No | API12+ | 3.34.0 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-screens) |

## Installation and Usage

### 3.34.0
The implementation of this library depends on the native  code from @react-navigation/native and @react-navigation/native-stack and @react-native-oh-tpl/react-native-safe-area-context and @react-native-oh-tpl/react-native-gesture-handler. If this library is included into your application, there is no need to include it again; you can skip the steps in this section and use it directly.

Note: If the `@react-native-oh-tpl/native-stack` library has been introduced, please uninstall it. Otherwise, this library will fail to be referenced and cannot be used.

If it is not included, follow the guide provided in [@react-navigation/native](/react-navigation-native.md) and [@react-native-oh-tpl/react-native-safe-area-context](/react-native-safe-area-context.md) and [@react-native-oh-tpl/react-native-gesture-handler](/react-native-gesture-handler.md) to add it to your project.

### 3.34.1
The implementation of this library depends on the native  code from @react-navigation/native and @react-navigation/native-stack and @react-native-ohos/react-native-safe-area-context and @react-native-ohos/react-native-gesture-handler and @react-native-ohos/react-native-reanimated. If this library is included into your application, there is no need to include it again; you can skip the steps in this section and use it directly.

Note: If the `@react-native-oh-tpl/native-stack，@react-native-ohos/native-stack` library has been introduced, please uninstall it. Otherwise, this library will fail to be referenced and cannot be used.

If it is not included, follow the guide provided in [@react-navigation/native](/react-navigation-native.md) and [@react-native-ohos/react-native-safe-area-context](/react-native-safe-area-context.md) and [@react-native-ohos/react-native-gesture-handler](/react-native-gesture-handler.md)  and [@react-native-ohos/react-native-reanimated](/react-native-reanimated.md) to add it to your project.



Go to the project directory and execute the following instruction:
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

The following code shows the basic use scenario of the repository:

> [!WARNING] The name of the imported repository remains unchanged.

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


## Use Codegen

This library has been adapted for `Codegen`. Before using it, you need to proactively generate the bridge code for the third-party library. For details, please refer to the [Codegen Usage Documentation](/codegen.md).

## Link

|                                      | Is supported autolink | Supported RN Ve|
|--------------------------------------|------------------|------------|
| ~4.9.0 | No | 0.82 |
| ~4.8.1                               |  No              |  0.77     |
| ~3.34.1                              |  Yes             |  0.72     |
| <= 3.34.0-0.0.2@deprecated           |  No              |  0.72     |

Using AutoLink need to be configured according to this document, Autolink Framework Guide Documentation: https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

If the version you use supports Autolink and the project has been connected to Autolink, skip the ManualLink configuration.
<details>
  <summary>ManualLink: this step is a guide to manually configure native dependencies.</summary>

First, use DevEco Studio to open the HarmonyOS project `harmony` in the project directory.

### 1. Adding the overrides Field to oh-package.json5 File in the Root Directory of the Project

```json
{
  ...
  "overrides": {
    "@rnoh/react-native-openharmony" : "file:../node_modules/@rnoh/react-native-harmony/harmony/react_native_openharmony.har"
  }
}
```
### 2. Introducing Native Code

Currently, two methods are available:


Method 1 (recommended): Use the HAR file.

> [!TIP] The HAR file is stored in the `harmony` directory in the installation path of the third-party library.

Open `entry/oh-package.json5` file and add the following dependencies:

```json
"dependencies": {
    "@rnoh/react-native-openharmony": "file:../../node_modules/@rnoh/react-native-harmony/harmony/react_native_openharmony.har",
    "@react-native-ohos/react-native-screens": "file:../../node_modules/@react-native-ohos/react-native-screens/harmony/screens.har"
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

### 3. Configuring CMakeLists and Introducing Package

> If you are using version <= 3.34.0-0.0.2, please skip this chapter.

Open `entry/src/main/cpp/CMakeLists.txt` and add the following code:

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

Open `entry/src/main/cpp/PackageProvider.cpp`, add:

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

### 4. Introducing Component to ArkTS

Find `function buildCustomRNComponent()`, which is usually located in `entry/src/main/ets/pages/index.ets` or `entry/src/main/ets/rn/LoadBundle.ets`, and add the following code:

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

> [!TIP] If the repository uses a mixed solution, the component name needs to be added. 

Find the constant `arkTsComponentNames` in `entry/src/main/ets/pages/index.ets` or `entry/src/main/ets/rn/LoadBundle.ets` and add the component name to the array.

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

### 5. Introducing Package to ArkTS

Open `src/main/ets/RNOHPackagesFactory.ets`, add:

```diff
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

To use this repository, you need to use the correct React-Native and RNOH versions. In addition, you need to use DevEco Studio and the ROM on your phone.

Verified in the following versions.

1. RNOH: 0.72.96; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
2. RNOH: 0.72.33; SDK: HarmonyOS NEXT B1; IDE: DevEco Studio: 5.0.3.900; ROM: Next.0.0.71;
3. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;


## Properties

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

| Name                                                      | Description                                                  | Type     | Required | Platform    | HarmonyOS Support |
| --------------------------------------------------------- | ------------------------------------------------------------ | -------- | -------- | ----------- | ----------------- |
| enableScreens                                             | Supports native and React Native View components                               | function | No       | iOS Android | Yes               |
| enableFreeze                                              | Support for react-freeze, using React Suspense mechanism to prevent partial rendering of React component tree | function | No       | iOS Android | Yes               |
| createNativeStackNavigator                                | Provides screen switching capabilities                                           | function | No       | iOS Android | NO                |
| NativeStackNavigationProp                                 | Encapsulation of page switching properties                                           | object   | No       | iOS Android | Yes               |
| NativeStackNavigationOptions                              | Encapsulation of navigation bar property settings                                           | object   | No       | iOS Android | NO                |
| FullWindowOverlay                                         | A component that can place its child components on top of other components                     | object   | No       | iOS Android | NO                |
| useTransitionProgress                                     | Provides animation interpolator for screen transitions                                     | function | No       | iOS Android | NO                |
| userReanimatedTransitionProgress ReanimatedScreenProvider | Frame callback called during screen transitions, used for react-native-reanimated 2.0 and above versions, and encapsulated using ReanimatedScreenProvider | function | No       | iOS Android | NO                |
| userHeaderHeight                                          | Calculates the height of static title bar, this value changes when screen orientation changes     | function | No       | iOS Android | NO                |
| userAnimatedHeaderHeight                                  | Dynamically calculates the height of title bar, this value changes with each view layout change       | function | No       | iOS Android | NO                |
| type                                                      | Subtitle type                                                   | property | No       | iOS Android | Yes               |

# ScreenProps Property List

| Name                                         | Description                                                  | Type                                                         | Required | Platform    | HarmonyOS Support |
| -------------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ | -------- | ----------- | ----------------- |
| onClose                                      | Close search                                                     | function                                                     | No       | iOS Android | Yes               |
| onOpen                                       | Show search                                                     | function                                                     | No       | iOS Android | Yes               |
| onSearchFocus                                | Search bar focus                                                   | function                                                     | No       | iOS Android | Yes               |
| onSearchBlur                                 | Search bar blur                                               | function                                                     | No       | iOS Android | Yes               |
| onSearchButtonPress                          | Search                                                         | function                                                     | No       | iOS Android | Yes               |
| onCancelButtonPress                          | Cancel search                                                     | function                                                     | No       | iOS Android | Yes               |
| onChangeText                                 | Search bar text change                                               | function                                                     | No       | iOS Android | Yes               |
| customAnimationOnSwipe<sup>4.8.1</sup>       | Boolean indicating whether swipe dismissal should trigger the animation provided by 'stackAnimation'. Defaults to 'false'. | `boolean`                                                    | No       | iOS         | No                |
| fullScreenSwipeEnabled                       | Full screen swipe                                                     | `boolean`                                                    | No       | iOS         | Yes               |
| fullScreenSwipeShadowEnabled<sup>4.8.1</sup> | Boolean indicating whether the full-screen dismissal gesture has a shadow under the view during transition. Gestures use custom transitions, so there is no shadow by default. When enabled, a custom shadow view is added during transition to mimic the default iOS shadow. Defaults to 'true'. | `boolean`                                                    | No       | iOS         | No                |
| gestureEnabled                               | Whether to enable gesture sliding                                             | `boolean`                                                    | No       | iOS         | Yes               |
| gestureResponseDistance                      | Effective area for gesture sliding                                           | `GestureResponseDistanceType`                                | No       | iOS         | Yes               |
| homeIndicatorHidden<sup>4.8.1</sup>          | Whether the home indicator should be hidden on this screen. Defaults to 'false'.              | `boolean`                                                    | No       | iOS         | No                |
| hideKeyboardOnSwipe<sup>4.8.1</sup>          | Whether the keyboard should be hidden when swiping to the previous screen. Defaults to 'false'.              | `boolean`                                                    | No       | iOS         | No                |
| scrollEdgeEffects<sup>4.9.0</sup>            | Configures scroll edge effects for content ScrollView                           | scrollEdgeEffects                                            | No       | iOS         | No                |
| onAppear                                     | Page show                                                     | function                                                     | No       | All         | Yes               |
| onDisappear                                  | Page disappear                                                     | function                                                     | No       | All         | Yes               |
| onSheetDetentChanged                         | Callback called when the current screen is in `formSheet` presentation state and its detent has changed | function                                                     | No       | All         | No                |
| onWillAppear                                 | Page will show                                                   | function                                                     | No       | All         | Yes               |
| onWillDisappear                              | Page will disappear                                                   | function                                                     | No       | All         | Yes               |
| preventNativeDismiss                         | Indicates whether to prevent the current screen from being dismissed, defaults to `false`               | `boolean`                                                    | No       | iOS         | Yes               |
| replaceAnimation                             | Stack entry/exit type                                                   | `ScreenReplaceTypes`                                         | No       | All         | Yes               |
| screenId                                     | Way to identify the screen in native code                                   | `string \| undefined`                                        | No       | iOS         | Yes               |
| screenOrientation                            | Screen display direction                                                 | `ScreenOrientationTypes`                                     | No       | All         | Yes               |
| sheetAllowedDetents                          | Describes the heights at which the sheet can rest, only valid when `presentation` is set to `formSheet` | `number[] \| 'fitToContents' \| 'medium' \| 'large' \| 'all'` | No       | All         | No                |
| sheetElevation                               | Describes the elevation of the sheet, affecting the shadow on the top edge of the sheet           | `number`                                                     | No       | Android     | No                |
| sheetExpandsWhenScrolledToEdge               | Indicates whether the sheet should expand to a larger detent when scrolled to the edge, defaults to `true` | `boolean`                                                    | No       | iOS         | No                |
| sheetCornerRadius                            | The corner radius that the sheet will attempt to render                                   | `number`                                                     | No       | iOS         | No                |
| sheetGrabberVisible                          | Indicates whether the sheet shows a grabber at the top, defaults to `false`              | `boolean`                                                    | No       | iOS         | No                |
| stackAnimation                               | Appearance/disappearance animation when the screen is pushed or popped from the top of the stack                  | `StackAnimationTypes`                                        | No       | All         | Yes               |
| stackPresentation                            | How the screen should be presented                                             | `StackPresentationTypes`                                     | No       | All         | Yes               |
| statusBarAnimation<sup>4.8.1</sup>           | Sets the status bar animation (similar to the `StatusBar` component)                    | `'none' \| 'fade' \| 'slide'`                                | No       | All         | No                |
| statusBarColor                               | Sets the status bar color (deprecated)                                     | `ColorValue`                                                 | No       | All         | No                |
| statusBarHidden                              | Indicates whether the status bar should be hidden on this screen, defaults to `false`             | `boolean`                                                    | No       | All         | Yes               |
| statusBarStyle                               | Sets the status bar style (similar to the `StatusBar` component)                    | `'inverted' \| 'auto' \| 'light' \| 'dark'`                  | No       | All         | Yes               |
| statusBarTranslucent                         | Sets whether the status bar is translucent                                         | `boolean`                                                    | No       | All         | Yes               |
| transitionDuration                           | Changes the duration (in milliseconds) of `slide_from_bottom`, `fade_from_bottom`, `fade`, and `simple_push` transitions on iOS, defaults to `500` | `number`                                                     | No       | iOS         | Yes               |
| onGestureCancel                              | Callback called after swipe back is cancelled                                   | function                                                     | No       | All         | Yes               |

# ScreenStackHeaderSubviewProps Property List

| Name                  | Description                                                  | Type      | Required | Platform | HarmonyOS Support |
| --------------------- | ------------------------------------------------------------ | --------- | -------- | -------- | ----------------- |
| hidesSharedBackground | Indicates whether the background that this item may share with other items in the bar should be hidden. Only applicable to type="right" and type="left" subviews. Available only from iOS 26.0 and above | `boolean` | No       | All      | No                |

# ScreenStackHeaderConfigProps Property List

| Name                                             | Description                                                  | Type                    | Required | Platform | HarmonyOS Support |
| ------------------------------------------------ | ------------------------------------------------------------ | ----------------------- | -------- | -------- | ----------------- |
| backButtonInCustomView<sup>4.8.1</sup>           | Whether to show the back button when customizing the left title                           | `boolean`               | No       | All      | No                |
| backgroundColor                                  | Controls the color of the navigation title                                           | `ColorValue`            | No       | All      | Yes               |
| backTitle                                        | Back button text content                                             | `string`                | No       | iOS      | Yes               |
| backTitleFontSize                                | Back button text font size                                         | `number`                | No       | iOS      | Yes               |
| backTitleVisible<sup>deprecated from 4.8.1</sup> | Whether back button text is displayed                                         | `boolean`               | No       | iOS      | Yes               |
| blurEffect<sup>4.8.1</sup>                       | Blur effect applied to the title, used with backgroundColor alpha < 1 | `BlurEffectTypes`       | No       | iOS      | Yes               |
| color<sup>4.8.1</sup>                            | Controls the color of items rendered on the title, including back icon, back text, and title text | `ColorValue`            | No       | All      | Yes               |
| direction                                        | Whether the stack should use rtl or ltr form                             | `'rtl' \| 'ltr'`        | No       | All      | No                |
| disableBackButtonMenu<sup>4.8.1</sup>            | Controls whether to show a menu on long press of the back button on iOS >= 14                | `boolean`               | No       | iOS      | No                |
| backButtonDisplayMode<sup>4.8.1</sup>            | Controls the behavior of the back button                                           | `BackButtonDisplayMode` | No       | iOS      | No                |
| headerLeftBarButtonItems<sup>4.9.0</sup>         | Array of UIBarButtomItems on the left side of the title                             | `HeaderBarButtonItem[]` | No       | iOS      | No                |
| headerRightBarButtonItems<sup>4.9.0</sup>        | Array of UIBarButtomItems on the right side of the title                             | `HeaderBarButtonItem[]` | No       | iOS      | No                |
| hidden                                           | Hides the title bar                                                   | `boolean`               | No       | All      | Yes               |
| hideBackButton                                   | Hides the title bar back button                                           | `boolean`               | No       | All      | Yes               |
| hideShadow                                       | Controls whether to hide the title bar shadow or bottom border                           | `boolean`               | No       | All      | Yes               |
| largeTitle<sup>4.8.1</sup>                       | Sets native property to prefer large title (as in iOS settings)                | `boolean`               | No       | iOS      | No                |
| largeTitleBackgroundColor                        | Controls the color of the navigation title when the edge of any scrollable content reaches the matching edge of the navigation bar | `ColorValue`            | No       | All      | No                |
| largeTitleColor<sup>4.8.1</sup>                  | Custom color used for large title, defaults to titleColor property             | `ColorValue`            | No       | iOS      | No                |
| largeTitleFontFamily<sup>4.8.1</sup>             | Custom font family used for large title                                   | `string`                | No       | iOS      | No                |
| largeTitleFontSize<sup>4.8.1</sup>               | Custom font size used for large title                                   | `number`                | No       | iOS      | No                |
| largeTitleFontWeight<sup>4.8.1</sup>             | Custom font weight used for large title                                   | `string`                | No       | iOS      | No                |
| largeTitleHideShadow<sup>4.8.1</sup>             | Allows disabling the drop shadow under the navigation title when the edge of any scrollable content reaches the matching edge of the navigation bar | `boolean`               | No       | All      | No                |
| title                                            | Title bar title                                                   | `string`                | No       | All      | Yes               |
| titleColor                                       | Allows setting the text color of the title                                       | `ColorValue`            | No       | All      | Yes               |
| titleFontFamily                                  | Custom font family used for the title                                     | `string`                | No       | All      | Yes               |
| titleFontSize                                    | Custom font size used for the title                                     | `number`                | No       | All      | Yes               |
| titleFontWeight                                  | Custom font weight used for the title                                     | `string`                | No       | All      | Yes               |
| topInsetEnabled<sup>4.8.1</sup>                  | Deprecated, setting this property has no effect                                     | `boolean`               | No       | All      | No                |
| translucent                                      | Whether the title bar is transparent                                             | `boolean`               | No       | All      | Yes               |

# SearchBarProps Property List

| Name                                      | Description                                                  | Type                                                         | Required | Platform | HarmonyOS Support |
| ----------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ | -------- | -------- | ----------------- |
| autoCapitalize<sup>4.8.1</sup>            | Auto-capitalization behavior, defaults to `systemDefault`                         | `'systemDefault' \| 'none' \| 'words' \| 'sentences' \| 'characters'` | No       | All      | No                |
| autoFocus<sup>4.9.0</sup>                 | Auto-focus search bar when mounted                                         | `boolean`                                                    | No       | Android  | Yes               |
| barTintColor                              | Search field background color                                             | `ColorValue`                                                 | No       | All      | Yes               |
| tintColor                                 | Color of cursor caret and cancel button text                             | `ColorValue`                                                 | No       | iOS      | Yes               |
| cancelButtonText                          | Text used to replace default `Cancel` button text                         | `string`                                                     | No       | iOS      | Yes               |
| disableBackButtonOverride<sup>4.8.1</sup> | Specifies whether the back button should close text input in search bar                     | `boolean`                                                    | No       | Android  | No                |
| hideNavigationBar<sup>4.8.1</sup>         | Indicates whether navigation bar should be hidden                                       | `boolean`                                                    | No       | iOS      | No                |
| hideWhenScrolling<sup>4.8.1</sup>         | Indicates whether search bar should be hidden when scrolling                                 | `boolean`                                                    | No       | iOS      | No                |
| inputType                                 | Sets input type, defaults to `text`                                  | `'text' \| 'phone' \| 'number' \| 'email'`                   | No       | Android  | Yes               |
| obscureBackground<sup>4.8.1</sup>         | Indicates whether underlying content should be blurred                                     | `boolean`                                                    | No       | iOS      | No                |
| placeholder                               | Text displayed when search field is empty                                   | `string`                                                     | No       | All      | Yes               |
| placement<sup>4.8.1</sup>                 | Position of search bar                                                 | `SearchBarPlacement`                                         | No       | iOS      | No                |
| allowToolbarIntegration<sup>4.9.0</sup>   | Indicates whether system can place search bar between other toolbar items on iPhone | `boolean`                                                    | No       | iOS      | No                |
| textColor                                 | Search field text color                                             | `ColorValue`                                                 | No       | All      | Yes               |
| hintTextColor                             | Search hint text color                                             | `ColorValue`                                                 | No       | Android  | Yes               |
| headerIconColor                           | Color of search and close icons displayed in header                               | `ColorValue`                                                 | No       | Android  | Yes               |
| shouldShowHintSearchIcon                  | Show search hint icon when search bar is focused                               | `boolean`                                                    | No       | Android  | Yes               |

# StackAnimationTypes Value List

| Name              | Description            | Type                  | Required | Platform | HarmonyOS Support |
| ----------------- | ---------------------- | --------------------- | -------- | -------- | ----------------- |
| default           | Default animation               | `'default'`           | No       | All      | Yes               |
| fade              | Fade in/out animation           | `'fade'`              | No       | All      | Yes               |
| fade_from_bottom  | Fade in/out from bottom animation     | `'fade_from_bottom'`  | No       | All      | Yes               |
| flip              | Slide in from right animation         | `'flip'`              | No       | All      | Yes               |
| none              | No animation                 | `'none'`              | No       | All      | Yes               |
| simple_push       | Simple push animation           | `'simple_push'`       | No       | All      | Yes               |
| slide_from_bottom | Slide in from bottom animation         | `'slide_from_bottom'` | No       | All      | Yes               |
| slide_from_right  | Slide in from right animation         | `'slide_from_right'`  | No       | All      | Yes               |
| slide_from_left   | Slide in from left animation         | `'slide_from_left'`   | No       | All      | Yes               |
| ios_from_right    | iOS style slide in from right animation | `'ios_from_right'`    | No       | All      | Yes               |
| ios_from_left     | iOS style slide in from left animation | `'ios_from_left'`     | No       | All      | Yes               |



# StackPresentationTypes Value List

| Name                      | Description        | Type                          | Required | Platform | HarmonyOS Support |
| ------------------------- | ------------------ | ----------------------------- | -------- | -------- | ----------------- |
| push                      | Standard push presentation       | `'push'`                      | No       | All      | Yes               |
| modal                     | Modal presentation           | `'modal'`                     | No       | All      | No                |
| transparentModal          | Transparent modal presentation       | `'transparentModal'`          | No       | All      | Yes               |
| containedModal            | Contained modal presentation     | `'containedModal'`            | No       | All      | Yes               |
| containedTransparentModal | Contained transparent modal presentation | `'containedTransparentModal'` | No       | All      | Yes               |
| fullScreenModal           | Full screen modal presentation       | `'fullScreenModal'`           | No       | All      | Yes               |
| formSheet                 | Form sheet presentation       | `'formSheet'`                 | No       | All      | No                |
| pageSheet                 | Page sheet presentation       | `'pageSheet'`                 | No       | All      | No                |

# ScreenReplaceTypes Value List

| Name | Description  | Type     | Required | Platform | HarmonyOS Support |
| ---- | ------------ | -------- | -------- | -------- | ----------------- |
| push | Push new screen   | `'push'` | No       | All      | Yes               |
| pop  | Pop current screen | `'pop'`  | No       | All      | Yes               |



# ScreenOrientationTypes Value List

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

# BlurEffectTypes Value List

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
| systemUltraThinMaterialLight | System ultra thin material (light) blur effect   | `'systemUltraThinMaterialLight'` | No       | All      | No                |
| systemThinMaterialLight      | System thin material (light) blur effect     | `'systemThinMaterialLight'`      | No       | All      | No                |
| systemMaterialLight          | System material (light) blur effect       | `'systemMaterialLight'`          | No       | All      | No                |
| systemThickMaterialLight     | System thick material (light) blur effect     | `'systemThickMaterialLight'`     | No       | All      | No                |
| systemChromeMaterialLight    | System Chrome material (light) blur effect | `'systemChromeMaterialLight'`    | No       | All      | No                |
| systemUltraThinMaterialDark  | System ultra thin material (dark) blur effect   | `'systemUltraThinMaterialDark'`  | No       | All      | No                |
| systemThinMaterialDark       | System thin material (dark) blur effect     | `'systemThinMaterialDark'`       | No       | All      | No                |
| systemMaterialDark           | System material (dark) blur effect       | `'systemMaterialDark'`           | No       | All      | No                |
| systemThickMaterialDark      | System thick material (dark) blur effect     | `'systemThickMaterialDark'`      | No       | All      | No                |
| systemChromeMaterialDark     | System Chrome material (dark) blur effect | `'systemChromeMaterialDark'`     | No       | All      | No                |

# GestureResponseDistanceType Property List

| Name   | Description        | Type     | Required | Platform | HarmonyOS Support |
| ------ | ------------------ | -------- | -------- | -------- | ----------------- |
| start  | Gesture response start distance | `number` | No       | All      | Yes               |
| end    | Gesture response end distance | `number` | No       | All      | Yes               |
| top    | Gesture response top distance | `number` | No       | All      | Yes               |
| bottom | Gesture response bottom distance | `number` | No       | All      | Yes               |

# SearchBarPlacement Value List

| Name               | Description                            | Type                   | Required | Platform | HarmonyOS Support |
| ------------------ | -------------------------------------- | ---------------------- | -------- | -------- | ----------------- |
| automatic          | Automatically select search bar position                     | `'automatic'`          | No       | All      | No                |
| inline             | Inline search bar position (deprecated since iOS 26) | `'inline'`             | No       | All      | No                |
| stacked            | Stacked search bar position                         | `'stacked'`            | No       | All      | No                |
| integrated         | Integrated search bar position                         | `'integrated'`         | No       | All      | No                |
| integratedButton   | Integrated button search bar position                     | `'integratedButton'`   | No       | All      | No                |
| integratedCentered | Integrated centered search bar position                     | `'integratedCentered'` | No       | All      | No                |

# SharedHeaderBarButtonItem Property List

| Name                  | Description                                            | Type                                                         | Required | Platform | HarmonyOS Support |
| --------------------- | ------------------------------------------------------ | ------------------------------------------------------------ | -------- | -------- | ----------------- |
| index                 | Position of the item in the navigation item array                             | `number`                                                     | No       | All      | No                |
| label                 | Label of the item                                             | `string`                                                     | No       | All      | No                |
| labelStyle            | Style of the item label                                         | `{ fontFamily?: string; fontSize?: number; fontWeight?: string; color?: ColorValue; }` | No       | All      | No                |
| icon                  | Icon of the item                                             | `PlatformIconIOS`                                            | No       | All      | No                |
| variant               | Variant of the item                                             | `'plain' \| 'done' \| 'prominent'`                           | No       | All      | No                |
| tintColor             | Tint color applied to the item                                 | `ColorValue`                                                 | No       | All      | No                |
| disabled              | Boolean indicating whether the item is disabled                       | `boolean`                                                    | No       | All      | No                |
| width                 | Width of the item                                             | `number`                                                     | No       | All      | No                |
| hidesSharedBackground | Indicates whether the background that this item may share with other items in the bar should be hidden     | `boolean`                                                    | No       | All      | No                |
| sharesBackground      | Indicates whether this item can share background with other items in the navigation bar or toolbar | `boolean`                                                    | No       | All      | No                |
| identifier            | Identifier used to match items during navigation bar or toolbar transitions           | `string`                                                     | No       | All      | No                |
| badge                 | Badge to be rendered on the item                                   | `{ value: string; style?: { color?: ColorValue; backgroundColor?: ColorValue; fontFamily?: string; fontSize?: number; fontWeight?: string; }; }` | No       | All      | No                |
| accessibilityLabel    | Accessibility label                                             | `string`                                                     | No       | All      | No                |
| accessibilityHint     | Accessibility hint                                             | `string`                                                     | No       | All      | No                |

# HeaderBarButtonItemWithAction Property List

| Name                            | Description                        | Type      | Required | Platform | HarmonyOS Support |
| ------------------------------- | ---------------------------------- | --------- | -------- | -------- | ----------------- |
| onPress                         | Callback function when the item is pressed             | function  | Yes      | All      | No                |
| selected                        | Boolean indicating whether the item is selected   | `boolean` | No       | All      | No                |
| changesSelectionAsPrimaryAction | Boolean indicating whether the item represents an action or selection | `boolean` | No       | All      | No                |

# HeaderBarButtonItemMenuAction Property List

| Name                 | Description                     | Type                                                         | Required | Platform | HarmonyOS Support |
| -------------------- | ------------------------------- | ------------------------------------------------------------ | -------- | -------- | ----------------- |
| type                 | Type of menu action, fixed as 'action' | `'action'`                                                   | Yes      | All      | No                |
| label                | Label of the menu action                  | `string`                                                     | No       | All      | No                |
| onPress              | Callback function when the menu action is pressed      | function                                                     | Yes      | All      | No                |
| icon                 | Icon of the menu action                  | `PlatformIconIOSSfSymbol`                                    | No       | All      | No                |
| state                | State of the menu item                    | `'on' \| 'off' \| 'mixed'`                                   | No       | All      | No                |
| attributes           | Attributes of the menu item                    | `'destructive' \| 'disabled' \| 'hidden' \| 'keepsMenuPresented'` | No       | All      | No                |
| discoverabilityLabel | Discoverability label of the menu item            | `string`                                                     | No       | All      | No                |

# HeaderBarButtonItemSubmenu Property List

| Name  | Description                    | Type                                           | Required | Platform | HarmonyOS Support |
| ----- | ------------------------------ | ---------------------------------------------- | -------- | -------- | ----------------- |
| type  | Type of submenu, fixed as 'submenu' | `'submenu'`                                    | Yes      | All      | No                |
| label | Label of the submenu                   | `string`                                       | No       | All      | No                |
| icon  | Icon of the submenu                   | `PlatformIconIOSSfSymbol`                      | No       | All      | No                |
| items | Item list of the submenu               | `HeaderBarButtonItemWithMenu['menu']['items']` | Yes      | All      | No                |

# HeaderBarButtonItemWithMenu Property List

| Name | Description    | Type                                                         | Required | Platform | HarmonyOS Support |
| ---- | -------------- | ------------------------------------------------------------ | -------- | -------- | ----------------- |
| menu | Menu configuration of the button | `{ label?: string; items: (HeaderBarButtonItemMenuAction \| HeaderBarButtonItemSubmenu)[]; }` | Yes      | All      | No                |

# HeaderBarButtonItemSpacing Property List

| Name    | Description    | Type     | Required | Platform | HarmonyOS Support |
| ------- | -------------- | -------- | -------- | -------- | ----------------- |
| spacing | Spacing between buttons | `number` | Yes      | All      | No                |

# HeaderBarButtonItem Value List

| Name                          | Description              | Type                            | Required | Platform | HarmonyOS Support |
| ----------------------------- | ------------------------ | ------------------------------- | -------- | -------- | ----------------- |
| HeaderBarButtonItemWithAction | Navigation bar button with click action | `HeaderBarButtonItemWithAction` | No       | All      | No                |
| HeaderBarButtonItemWithMenu   | Navigation bar button with menu     | `HeaderBarButtonItemWithMenu`   | No       | All      | No                |
| HeaderBarButtonItemSpacing    | Spacing between navigation bar buttons     | `HeaderBarButtonItemSpacing`    | No       | All      | No                |

# BottomTabs Value List

| Name                               | Description                | Type                                               | Required | Platform | HarmonyOS Support |
| ---------------------------------- | -------------------------- | -------------------------------------------------- | -------- | -------- | ----------------- |
| `tabBarBackgroundColor`            | Tab bar background color             | `ColorValue`                                       | No       | Android  | No                |
| `tabBarItemTitleFontFamily`        | Tab item title font family             | `string`                                           | No       | Android  | No                |
| `tabBarItemTitleFontSize`          | Tab item title font size         | `number`                                           | No       | Android  | No                |
| `tabBarItemTitleFontSizeActive`    | Selected tab item title font size | `number`                                           | No       | Android  | No                |
| `tabBarItemTitleFontWeight`        | Tab item title font weight         | `string`                                           | No       | Android  | No                |
| `tabBarItemTitleFontStyle`         | Tab item title font style         | `string`                                           | No       | Android  | No                |
| `tabBarItemTitleFontColor`         | Tab item title font color         | `ColorValue`                                       | No       | Android  | No                |
| `tabBarItemTitleFontColorActive`   | Selected tab item title font color | `ColorValue`                                       | No       | Android  | No                |
| `tabBarItemIconColor`              | Tab item icon color             | `ColorValue`                                       | No       | Android  | No                |
| `tabBarItemIconColorActive`        | Selected tab item icon color     | `ColorValue`                                       | No       | Android  | No                |
| `tabBarItemActiveIndicatorColor`   | Tab item active indicator color       | `ColorValue`                                       | No       | Android  | No                |
| `tabBarItemActiveIndicatorEnabled` | Whether to enable tab item active indicator   | `boolean`                                          | No       | Android  | No                |
| `tabBarItemRippleColor`            | Tab item ripple effect color         | `ColorValue`                                       | No       | Android  | No                |
| `tabBarItemLabelVisibilityMode`    | Tab item label visibility mode       | `'auto' \| 'selected' \| 'labeled' \| 'unlabeled'` | No       | Android  | No                |

# BottomTabsScreen Value List

| Name                             | Description                                      | Type                                        | Required | Platform     | HarmonyOS Support |
| -------------------------------- | ------------------------------------------------ | ------------------------------------------- | -------- | ------------ | ----------------- |
| `tabKey`                         | Unique identifier for tab page (required)                         | `string`                                    | **Yes**  | Android, iOS | No                |
| `title`                          | Tab page title                                       | `string`                                    | No       | Android, iOS | No                |
| `isFocused`                      | Focused tab page                                     | `boolean`                                   | No       | Android, iOS | No                |
| `badgeValue`                     | Tab page badge text                                   | `string`                                    | No       | Android, iOS | No                |
| `orientation`                    | Screen orientation of tab page                                 | `BottomTabsScreenOrientation`               | No       | iOS          | No                |
| `iconImageSource`                | Normal icon resource for tab                               | `ImageSourcePropType`                       | No       | Android, iOS | No                |
| `selectedIconImageSource`        | Selected icon resource for tab                               | `ImageSourcePropType`                       | No       | Android, iOS | No                |
| `tabBarItemBadgeTextColor`       | Tab item badge text color                               | `ColorValue`                                | No       | Android      | No                |
| `tabBarItemBadgeBackgroundColor` | Tab item badge background color                               | `ColorValue`                                | No       | Android, iOS | No                |
| `systemItem`                     | System icon type used by tab item                           | `BottomTabsSystemItem`                      | No       | iOS          | No                |
| `tabBarBlurEffect`               | Tab bar blur effect                                   | `BottomTabsScreenBlurEffect`                | No       | iOS          | No                |
| `standardAppearance`             | Single tab custom properties, aligned with iOS                        | `BottomTabsScreenAppearance`                | No       | iOS          | No                |
| `onWillAppear`                   | Triggered when page is about to enter foreground and become visible                 | `BottomTabsScreenEventHandler<EmptyObject>` | No       | Android, iOS | No                |
| `onDidAppear`                    | Triggered after page is fully displayed and enters foreground                 | `BottomTabsScreenEventHandler<EmptyObject>` | No       | Android, iOS | No                |
| `onWillDisappear`                | Triggered when page is about to leave foreground and become invisible (but not yet disappeared) | `BottomTabsScreenEventHandler<EmptyObject>` | No       | Android, iOS | No                |
| `onDidDisappear`                 | Triggered after page is completely invisible (exited foreground)             | `BottomTabsScreenEventHandler<EmptyObject>` | No       | Android, iOS | No                |

## Known Issues

- [ ] The formSheet page is currently using a regular page, and the Context.openBindSheet system method used on this page has a misalignment of the binding position of the JS page, resulting in unresponsive button events. Need to be supplemented after system correction.  [issue#4](https://github.com/react-native-oh-library/react-native-harmony-screens/issues/4)

- [ ] RNSScreenFooter depends on formSheet. This function needs to be added after the formSheet function is implemented.  [issue#28](https://github.com/react-native-oh-library/react-native-harmony-screens/issues/28)

- [ ] GestureDetectorProvider cannot be referenced in the 77 environment according to the original library reference method, and requires system framework positioning processing。  [issue#29](https://github.com/react-native-oh-library/react-native-harmony-screens/issues/29)

- [ ] When different properties are set in Option in Screen and its subcomponents, the properties received by ETS side in 77 environment are lost. System framework positioning processing is required.  [issue#30](https://github.com/react-native-oh-library/react-native-harmony-screens/issues/30)

- [ ] sheetInitialDetent: Index of the detent the sheet should expand to after being opened. Attributes of the formsheet function. Not implemented
- [ ] sheetElevation: Integer value describing elevation of the sheet, impacting shadow on the top edge of the sheet.Attributes of the formsheet function. Not implemented
- [ ] sheetAllowedDetents:  Describes heights where a sheet can rest. Attributes of the formsheet function. Not implemented
- [ ] sheetLargestUndimmedDetent: The largest sheet detent for which a view underneath won't be dimmed. Attributes of the formsheet function. Not implemented
- [ ] sheetGrabberVisible: Boolean indicating whether the sheet shows a grabber at the top. Attributes of the formsheet function. Not implemented
- [ ] sheetCornerRadius: The corner radius that the sheet will try to render with. Attributes of the formsheet function. Not implemented
- [ ] sheetExpandsWhenScrolledToEdge: Whether the sheet should expand to larger detent when scrolling. Attributes of the formsheet function. Not implemented
- [ ] onSheetDetentChanged: A callback that gets called when the current screen is in `formSheet` presentation and its detent has changed. Callback for formsheet function. Not implemented
- [ ] scrollEdgeEffects，BottomTabThe current architecture is not supported. Not implemented

## Others

## License

This project is licensed under [The MIT License (MIT)](https://github.com/software-mansion/react-native-screens/blob/main/LICENSE).