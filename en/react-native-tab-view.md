> 文档模板：v0.4.1

# <center>react-native-tab-view</center>

This project is based on [react-native-tab-view](https://github.com/react-navigation/react-navigation/tree/main/packages/react-native-tab-view) develop。

| Name | Version | Release Information | Supported RN Version | Supported Autolink | Compile API Version | Community Baseline Version | npm Address     |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-tab-view | ~3.9.12     | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-navigation/tree/master/packages/react-native-tab-view/releases) | 0.61.* | No | API12+ | 4.0.10 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-tab-view) |

## Introduction

react-native-tab-view is used to show tab view.

## Installation and Usage

Go to the project directory and execute the following instruction:

**npm**

```bash
npm install @react-native-ohos/react-native-tab-view
```

**yarn**

```bash
yarn add @react-native-ohos/react-native-tab-view
```


The HarmonyOS implementation of this library depends on the native code from [react-native-pager-view](https://gitcode.com/openharmony-sig/rntpc_react-native-pager-view). Please follow the [react-native-pager-view guide](https://gitcode.com/OpenHarmony-RN/usage-docs/blob/master/zh-cn/react-native-pager-view.md) introduce this dependency library.
If this library is included into your HarmonyOS application, there is no need to include it again; you can skip the steps in this section and use it directly.

## Link

|   Version                      | Supported Autolink	 | Supported RN Version |
|--------------------------------------|-----------------|------------|
| ~ 3.9.12                             |  No              |  0.61     |

Projects using AutoLink need to be configured according to this document, AutoLink framework guide:https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

If the version you are using supports Autolink and the project has integrated Autolink, you can skip the ManualLink configuration.

<details>
  <summary>ManualLink: This step provides guidance for manually configuring native dependencies. </summary>

Open the `harmony` directory of the HarmonyOS project in DevEco Studio.

### 1. Overrides RN SDK

To ensure the project relies on the same version of the RN SDK, you need to add an `overrides` field in the project's root `oh-package.json5` file, specifying the RN SDK version to be used. The replacement version can be a specific version number, a semver range, or a locally available HAR package or source directory.

For more information about the purpose of this field, please refer to the [official documentation](https://developer.huawei.com/consumer/en/doc/harmonyos-guides-V5/ide-oh-package-json5-V5#en-us_topic_0000001792256137_overrides).

```json
{
  "overrides": {
    "@rnoh/react-native-openharmony": "^0.77.64" // ohpm version
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony.har" // a locally available
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony" // source code directory
  }
}
```

## Tip
This library relies on the capabilities of react-native-pager-view, which has switched from ArkTS to CAPI. The transition animation function can only take effect normally after enabling the CAPI configuration.

Please modify the configuration in the build function in entry/src/main/ets/pages/index.ets
```js
   RNApp({
	rnInstanceConfig: {
		...,
		// enableCAPIArchitecture defaults to false, needs to be changed to true
		enableCAPIArchitecture: true
	},
	...
})
```
</details>

###  Running

Click the `sync` button in the upper right corner.

Alternatively, run the following instruction on the terminal:

```bash
cd entry
ohpm install
```

Then build and run the code.


## Constraints

### Compatibility

Verified in the following versions: 

1. RNOH: 0.61; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

## Usage example

The following code shows the basic use scenario of the repository:

> [!WARNING] The name of the imported repository remains unchanged.

```javascript
import React from "react";
import { View, Text, Dimensions, StyleSheet } from "react-native";
import {
  TabView,
  TabBar,
  SceneMap,
  NavigationState,
  SceneRendererProps,
} from "react-native-tab-view";

type State = NavigationState<{
  key: string,
  title: string,
}>;

const FirstRoute = () => (
  <View
    style={{
      alignItems: "center",
      padding: 10,
      margin: 10,
      width: "80%",
      height: "80%",
      flex: 1,
      backgroundColor: "#62BBD4",
    }}
  >
    <Text
      style={{
        width: "100%",
        height: "100%",
        fontWeight: "bold",
      }}
    >
      First tab
    </Text>
  </View>
);

const SecondRoute = () => (
  <View
    style={{
      alignItems: "center",
      padding: 10,
      margin: 10,
      width: "80%",
      height: "80%",
      flex: 1,
      backgroundColor: "#A0D44E",
    }}
  >
    <Text
      style={{
        width: "100%",
        height: "100%",
        fontWeight: "bold",
      }}
    >
      Second tab
    </Text>
  </View>
);

const renderScene = SceneMap({
  first: FirstRoute,
  second: SecondRoute,
});
const TabViewTest = () => {
  const initialLayout = { width: Dimensions.get("window").width };
  const [index, setIndex] = React.useState(0);
  const renderTabBar = (
    props: SceneRendererProps & { navigationState: State }
  ) => (
    <TabBar
      {...props}
      scrollEnabled={true}
      indicatorStyle={styles.indicator}
      style={styles.tabbar}
      labelStyle={styles.label}
      tabStyle={styles.tabStyle}
    />
  );

  const [routes] = React.useState([
    { key: "first", title: "First" },
    { key: "second", title: "Second" },
  ]);

  return (
    <TabView
      style={{
        flex: 1,
        width: 350,
        height: 200,
        margin: 10,
        backgroundColor: "#6D8585",
      }}
      navigationState={{ index, routes }}
      renderScene={renderScene}
      renderTabBar={renderTabBar}
      onIndexChange={setIndex}
      initialLayout={initialLayout}
    />
  );
};

export default TabViewTest;

const styles = StyleSheet.create({
  tabbar: {
    backgroundColor: "#3f51b5",
    height: 70,
    width: 350,
  },
  indicator: {
    backgroundColor: "#ffeb3b",
    width: 175,
    height: 5,
  },
  label: {
    fontWeight: "400",
    fontSize: 20,
    width: 100,
    height: 50,
    color: "black",
  },
  tabStyle: {
    height: 65,
    width: 175,
    backgroundColor: "#BAFDAD",
  },
});
```

## Instructions for Use
**show tab view**
```javascript
  <TabView
    style={{
      flex: 1,
      width: 350,
      height: 200,
      margin: 10,
      backgroundColor: "#6D8585",
    }}
    navigationState={{ index, routes }}
    renderScene={renderScene}
    renderTabBar={renderTabBar}
    onIndexChange={setIndex}
    initialLayout={initialLayout}
  />
```

## Interface Description

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

### API
| Name | Params | Return | Required | Platform | HarmonyOS Support | Description  |
|--------|-----|-------|-------|--------|-----|-----------------|
| `<TabView/>`   | properties  | /   | yes     | iOS/Android | Yes   | tab view label. |

## Properties

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

**TabView**: Tab view component
| Name | Type | Required | Platform | HarmonyOS Support | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `navigationState` | function | yes | all | yes | State for the tab view. |
| `onIndexChange` | function | yes | all | yes | Callback which is called on tab change, receives the index of the new tab as argument. The navigation state needs to be updated when it's called, otherwise the change is dropped. |
| `renderScene` | function | yes | all | yes | Callback which returns a react element to render as the page for the tab. |
| `renderTabBar` | function | no | all | yes | Callback which returns a custom React Element to use as the tab bar |
| `tabBarPosition` | 'top'\|'bottom' | no | all | yes | Position of the tab bar in the tab view. |
| `lazy` | function | no | all | yes | Function which takes an object with the current route and returns a boolean to indicate whether to lazily render the scenes. |
| `lazyPreloadDistance` | number | no | all | yes | When `lazy` is enabled, you can specify how many adjacent routes should be preloaded with this prop. This value defaults to `0` which means lazy pages are loaded as they come into the viewport. |
| `renderLazyPlaceholder` | string | no | all | yes | Callback which returns a custom React Element to render for routes that haven't been rendered yet. Receives an object containing the route as the argument. The `lazy` prop also needs to be enabled. |
| `keyboardDismissMode` | 'auto'\|'on-drag'\|'none' | no | all | yes | String indicating whether the keyboard gets dismissed in response to a drag gesture. |
| `swipeEnabled` | boolean | no | all | yes | Boolean indicating whether to enable swipe gestures. Swipe gestures are enabled by default. Passing `false` will disable swipe gestures, but the user can still switch tabs by pressing the tab bar. |
| `animationEnabled` | boolean | no | all | yes | Enables animation when changing tab. By default it's true. |
| `onSwipeStart` | boolean | no | all | yes | Callback which is called when the swipe gesture starts, i.e. the user touches the screen and moves it. |
| `onSwipeEnd` | boolean | no | all | yes | Callback which is called when the swipe gesture ends, i.e. the user lifts their finger from the screen after the swipe gesture. |
| `initialLayout` | object | no | all | yes | Object containing the initial height and width of the screens. Passing this will improve the initial rendering performance. |
| `overScrollMode` | 'auto'\|'always'\|'never' | no | Android | yes | Used to override default value of pager's overScroll mode. Can be `auto`, `always` or `never` (Android only). |
| `sceneContainerStyle` | object | no | all | yes | Style to apply to the view wrapping each screen. You can pass this to override some default styles such as overflow clipping |
| `pagerStyle` | object | no | all | yes | Style to apply to the pager view wrapping all the scenes. |
| `style` | object | no | all | yes | Style to apply to the tab view container. |
| `options` | Record<string, TabDescriptor<T>> | no | all | yes | Configuration item |
| `commonOptions` | TabDescriptor<T> | no | all | yes | Common configuration items |
| `direction` | LocaleDirection | no | all | yes | Writing direction of the layout. |

**TabBar**: Tab bar component
| Name | Type | Required | Platform | HarmonyOS Support | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `getLabelText` | function | no | all | yes | Function which takes an object with the current route and returns the label text for the tab. Uses `route.title` by default. |
| `getAccessible` | function | no | all | yes | Function which takes an object with the current route and returns a boolean to indicate whether to mark a tab as `accessible`. Defaults to `true`. |
| `getAccessibilityLabel` | function | no | all | yes | Function which takes an object with the current route and returns a accessibility label for the tab button. Uses `route.accessibilityLabel` by default if specified, otherwise uses the route title. |
| `renderIcon` | function | no | all | yes | Function which takes an object with the current route, focused status and color and returns a custom React Element to be used as a icon. |
| `renderLabel` | function | no | all | yes | Function which takes an object with the current route, focused status and color and returns a custom React Element to be used as a label. |
| `renderTabBarItem` | function | no | all | yes | Function which takes a `TabBarItemProps` object and returns a custom React Element to be used as a tab button. |
| `renderIndicator` | function | no | all | yes | Function which takes an object with the current route and returns a custom React Element to be used as a tab indicator. |
| `renderBadge` | function | no | all | yes | Function which takes an object with the current route and returns a custom React Element to be used as a badge. |
| `onTabPress` | function | no | all | yes | Function to execute on tab press. It receives the scene for the pressed tab, useful for things like scroll to top. |
| `onTabLongPress` | function | no | all | yes | Function to execute on tab long press, use for things like showing a menu with more options |
| `activeColor` | string | no | all | yes | Custom color for icon and label in the active tab. |
| `inactiveColor` | string | no | all | yes | Custom color for icon and label in the inactive tab. |
| `pressColor` | string | no | Android | no | Color for material ripple (Android >= 5.0 only). |
| `pressOpacity` | number | no | all | yes | Opacity for pressed tab (iOS and Android < 5.0 only). |
| `scrollEnabled` | boolean | no | all | yes | Boolean indicating whether to make the tab bar scrollable. |
| `bounces` | boolean | no | iOS | no | Boolean indicating whether the tab bar bounces when scrolling. |
| `tabStyle` | object | no | all | yes | Style to apply to the individual tab items in the tab bar. |
| `indicatorStyle` | object | no | all | yes | Style to apply to the active indicator. |
| `indicatorContainerStyle` | object | no | all | yes | Style to apply to the container view for the indicator. |
| `labelStyle` | object | no | all | yes | Style to apply to the tab item label. |
| `contentContainerStyle` | object | no | all | yes | Style to apply to the inner container for tabs. |
| `style (TabBar)` | object | no | all | yes | Style to apply to the tab bar container. |
| `gap` | number | no | all | yes | Define a spacing between tabs. |
| `direction` | LocaleDirection | no | all | yes | Writing direction of the layout. |
| `layout` | Layout | no | all | yes | The layout information of TabBar includes width and height |
| `options` | Record<string, TabDescriptor<T>> | no | all | yes | Configuration item |

## Known Issues

- [ ] The bounces property in TabBar does not take effect and cannot achieve the scroll bounce effect [issue#34](https://github.com/react-native-oh-library/react-navigation/issues/34)

## Other

- The pressColor property in TabBar does not take effect and cannot change color on press. The pressColor property is specifically designed for the Android platform. This property is passed directly in PlatformPressable. On IOS, the pressColor property has no direct corresponding implementation; IOS uses a different mechanism to handle touch feedback.

## Directory Structure
````
/rntpc_react-navigation/tree/master/packages/react-native-tab-view  # Project root directory
├── harmony                   # HarmonyOS adaptation code
├── src                  
│    └─ index.tsx  # entry file       
├── README.md      # Chinese installation and usage instructions
├── README_en.md   # English installation and usage instructions
````
  
## Contribution code

Any issues found during use can be submitted as an [Issue](https://gitcode.com/openharmony-sig/rntpc_react-navigation/issues), and of course, [PR](https://gitcode.com/openharmony-sig/rntpc_react-navigation/pulls) submissions are also welcome.
  
## License

This project is licensed under [The MIT License (MIT)](https://github.com/react-navigation/react-navigation/blob/main/packages/react-native-tab-view/LICENSE), Please enjoy and participate freely in open source.
