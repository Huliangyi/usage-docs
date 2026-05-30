> 文档模板：v0.4.1

# <center>react-native-tab-view</center>

本项目基于 [react-native-tab-view](https://github.com/react-navigation/react-navigation/tree/main/packages/react-native-tab-view) 开发。

| 三方库名称    | 三方库版本    | 发布信息     | 支持RN版本    | Autolink     | 编译API版本     | 社区基线版本    | npm地址                |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-tab-view | ~3.9.12     | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-navigation/tree/master/packages/react-native-tab-view/releases) | 0.61.* | 否 | API12+ | 4.0.10 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-tab-view) |

## 简介

react-native-tab-view 用于以选项卡的方式显示视图。

## 下载安装

进入到工程目录并输入以下命令：

**npm**

```bash
npm install @react-native-ohos/react-native-tab-view
```

**yarn**

```bash
yarn add @react-native-ohos/react-native-tab-view
```


另外本库依赖三方库[react-native-pager-view](https://gitcode.com/openharmony-sig/rntpc_react-native-pager-view)，请按照[react-native-pager-view指导文档](https://gitcode.com/OpenHarmony-RN/usage-docs/blob/master/zh-cn/react-native-pager-view.md)引入此依赖库。

## Link

|  版本                         | 是否支持autolink | RN框架版本 |
|--------------------------------------|-----------------|------------|
| ~ 3.9.12                             |  No              |  0.61     |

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

## Tip
本库依赖react-native-pager-view的能力，react-native-pager-view的能力已从ArkTS切换至CAPI。开启CAPI配置后过渡动画功能才能正常生效。

请在entry目录下的src/main/ets/pages/index.ets中的build函数中修改配置
```js
   RNApp({   
      rnInstanceConfig: {
       ...,
       //enableCAPIArchitecture 默认为false 需改成true 
       enableCAPIArchitecture: true
      },
    ...
    })
```
</details>

### 2. 运行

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

## 使用说明
**选项卡视图**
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

## 接口说明

> [!TIP] "平台"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS平台支持"列为 yes 表示 HarmonyOS平台支持 该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

### API
| 名称     | 参数 | 返回值 | 必填 | 平台 | HarmonyOS平台支持 | 描述  |
|--------|-----|-------|-------|--------|-----|-----------------|
| `<TabView/>`   | 属性列表  | /   | 是     | iOS/Android | Yes   | 选项卡视图标签。 |

## 4. 属性

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

**TabView**：选项卡组件
| 名称     | 类型 | 必填 | 平台 | HarmonyOS平台支持 | 描述  |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `navigationState` | fucntion | yes | all | yes | 标签页视图的状态 |
| `onIndexChange` | function | yes | all | yes | 标签切换时调用的回调函数，接收新标签的索引作为参数。调用时需要更新导航状态，否则更改将被丢弃 |
| `renderScene` | function | yes | all | yes | 返回要渲染为标签页面的React元素的回调函数 |
| `renderTabBar` | function | no | all | yes | 返回要用作标签栏的自定义React元素的回调函数 |
| `tabBarPosition` | 'top'\|'bottom' | no | all | yes | 标签栏在标签页视图中的位置 |
| `lazy` | function | no | all | yes | 接收当前路由对象并返回布尔值的函数，指示是否延迟渲染场景 |
| `lazyPreloadDistance` | number | no | all | yes | 当启用`lazy`时，可指定应预加载多少相邻路由。此值默认为`0`，表示延迟页面在进入视口时加载 |
| `renderLazyPlaceholder` | string | no | all | yes | 返回要为尚未渲染的路由渲染的自定义React元素的回调函数。接收包含路由的对象作为参数。还需要启用`lazy`属性 |
| `keyboardDismissMode` | 'auto'\|'on-drag'\|'none' | no | all | yes | 指示键盘是否响应拖拽手势而关闭的字符串 |
| `swipeEnabled` | boolean | no | all | yes | 指示是否启用手势滑动的布尔值。默认启用手势滑动。传递`false`将禁用手势滑动，但用户仍可通过按下标签栏切换标签 |
| `animationEnabled` | boolean | no | all | yes | 切换标签时启用动画。默认为true |
| `onSwipeStart` | boolean | no | all | yes | 手势滑动开始时调用的回调函数，即用户触摸屏幕并移动时 |
| `onSwipeEnd` | boolean | no | all | yes | 手势滑动结束时调用的回调函数，即用户在滑动手势后从屏幕抬起手指时 |
| `initialLayout` | object | no | all | yes | 包含屏幕初始高度和宽度的对象。传递此对象将提高初始渲染性能 |
| `overScrollMode` | 'auto'\|'always'\|'never' | no | Android | yes | 用于覆盖页面滚动器的overScroll模式默认值。可以是`auto`、`always`或`never`（仅Android） |
| `sceneContainerStyle` | object | no | all | yes | 应用于包装每个屏幕的视图的样式。可传递此属性以覆盖某些默认样式，如溢出裁剪 |
| `pagerStyle` | object | no | all | yes | 应用于包装所有场景的页面视图的样式 |
| `style` | object | no | all | yes | 应用于标签页视图容器的样式 |
| `options` | Record<string, TabDescriptor<T>> | no | all | yes | 配置项 |
| `commonOptions` | TabDescriptor<T> | no | all | yes | 共有配置项 |
| `direction` | LocaleDirection | no | all | yes | 布局的书写方向 |

**TabBar**：选项卡标签栏
| 名称     | 类型 | 必填 | 平台 | HarmonyOS平台支持 | 描述  |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `getLabelText` | function | no | all | yes | 接收当前路由对象并返回标签文本的函数。默认使用`route.title` |
| `getAccessible` | function | no | all | yes | 接收当前路由对象并返回布尔值的函数，指示是否将标签标记为`accessible`。默认为`true` |
| `getAccessibilityLabel` | function | no | all | yes | 接收当前路由对象并返回标签按钮的无障碍标签的函数。如果指定了`route.accessibilityLabel`则默认使用，否则使用路由标题 |
| `renderIcon` | function | no | all | yes | 接收当前路由对象、聚焦状态和颜色并返回要用作图标的自定义React元素的函数 |
| `renderLabel` | function | no | all | yes | 接收当前路由对象、聚焦状态和颜色并返回要用作标签的自定义React元素的函数 |
| `renderTabBarItem` | function | no | all | yes | 接收`TabBarItemProps`对象并返回要用作标签按钮的自定义React元素的函数 |
| `renderIndicator` | function | no | all | yes | 接收当前路由对象并返回要用作标签指示器的自定义React元素的函数 |
| `renderBadge` | function | no | all | yes | 接收当前路由对象并返回要用作徽章的自定义React元素的函数 |
| `onTabPress` | function | no | all | yes | 标签按下时执行的函数。接收按下标签的场景，可用于滚动到顶部等操作 |
| `onTabLongPress` | function | no | all | yes | 标签长按时执行的函数，用于显示包含更多选项的菜单等操作 |
| `activeColor` | string | no | all | yes | 活动标签中图标和标签的自定义颜色 |
| `inactiveColor` | string | no | all | yes | 非活动标签中图标和标签的自定义颜色 |
| `pressColor` | string | no | Android | no | Material涟漪效果的颜色（仅Android >= 5.0） |
| `pressOpacity` | number | no | all | yes | 按下标签的不透明度（仅iOS和Android < 5.0） |
| `scrollEnabled` | boolean | no | all | yes | 指示是否使标签栏可滚动的布尔值 |
| `bounces` | boolean | no | iOS | no | 指示标签栏滚动时是否具有弹跳效果的布尔值 |
| `tabStyle` | object | no | all | yes | 应用于标签栏中各个标签项的样式 |
| `indicatorStyle` | object | no | all | yes | 应用于活动指示器的样式 |
| `indicatorContainerStyle` | object | no | all | yes | 应用于指示器容器视图的样式 |
| `labelStyle` | object | no | all | yes | 应用于标签项标签的样式 |
| `contentContainerStyle` | object | no | all | yes | 应用于标签内部容器的样式 |
| `style (TabBar)` | object | no | all | yes | 应用于标签栏容器的样式 |
| `gap` | number | no | all | yes | 定义标签之间的间距 |
| `direction` | LocaleDirection | no | all | yes | 布局的书写方向 |
| `layout` | Layout | no | all | yes | TabBar的布局信息包含width、height |
| `options` | Record<string, TabDescriptor<T>> | no | all | yes | 配置项 |

## 遗留问题

- [ ] TabBar中的bounces属性，不生效，无法实现滚动回弹效果[issue#34](https://github.com/react-native-oh-library/react-navigation/issues/34)

## 其他

- TabBar中的pressColor属性，不生效，无法实现按下更改颜色。 pressColor属性，是专门为Android平台设计的，这个属性在PlatformPressable中直接传递，在IOS上，pressColor属性没有直接对应的实现，IOS使用不同的机制来处理触摸反馈。

## 目录结构
````
/rntpc_react-navigation/tree/master/packages/react-native-tab-view  # 项目根目录
├── harmony              # 鸿蒙适配代码 
├── src
│    └─ index.tsx  # 入口文件       
├── README.md      # 中文安装使用方法
├── README_en.md   # 英文安装使用方法                     
````
  
## 贡献代码

使用过程中发现任何问题都可以提交 [Issue](https://gitcode.com/openharmony-sig/rntpc_react-navigation/issues)，当然，也非常欢迎提交 [PR](https://gitcode.com/openharmony-sig/rntpc_react-navigation/pulls) 。
  
## 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/react-navigation/react-navigation/blob/main/packages/react-native-tab-view/LICENSE) ，请自由地享受和参与开源。
