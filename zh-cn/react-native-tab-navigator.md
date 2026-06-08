> 文档模板：v0.4.1

# <center>react-native-tab-navigator</center>

本项目基于 [react-native-tab-navigator](https://github.com/ptomasroos/react-native-tab-navigator) 开发。

| 三方库名称    | 三方库版本    | 发布信息     | 支持RN版本    | Autolink     | 编译API版本     | 社区基线版本    | npm地址                |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-tab-navigator  | ~ 0.4.0     | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-tab-navigator/releases) | 0.61.* | 否 | API12+ | 0.3.4 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-tab-navigator) |


## 简介

react-native-tab-navigator 可用于应用中实现标签栏切换场景。

## 下载安装

使用RNOH0.61框架的工程需要根据该文档配置，RNOH0.61框架指导文档：https://gitcode.com/CPF-RN/usage-docs/blob/br_rnoh0.61/zh-cn/rnoh0.61_usage.md

进入到工程目录并输入以下命令：

**npm**

```bash
npm install @react-native-ohos/react-native-tab-navigator
```

**yarn**

```bash
yarn add @react-native-ohos/react-native-tab-navigator
```

## 约束与限制

### 兼容性

本文档内容基于以下版本验证通过：

1. RNOH: 0.61; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

## 使用示例
下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名不变。

```javascript
import React, { useState } from "react";
import { View, StyleSheet, Text, Image } from "react-native";
import TabNavigator from "react-native-tab-navigator";

const HOME_IMAGE = [
  require("../assets/tab-navigator/home_unselected.svg"),
  require("../assets/tab-navigator/home_selected.svg"),
];
const PROFILE_IMAGE = [
  require("../assets/tab-navigator/profile_unselected.svg"),
  require("../assets/tab-navigator/profile_selected.svg"),
];

const App = () => {
  const [selectedTab, setSelectedTab] = useState("home");
  return (
    <View style={styles.container}>
      <TabNavigator style={styles.tabContainer}>
        <TabNavigator.Item
          selected={selectedTab === "home"}
          title="Home"
          selectedTitleStyle={{ color: "#3496f0" }}
          renderIcon={() => (
            <Image source={HOME_IMAGE[0]} style={styles.iconSize} />
          )}
          renderSelectedIcon={() => (
            <Image source={HOME_IMAGE[1]} style={styles.iconSize} />
          )}
          onPress={() => setSelectedTab("home")}
        >
          <Home />
        </TabNavigator.Item>
        <TabNavigator.Item
          selected={selectedTab === "profile"}
          title="Profile"
          selectedTitleStyle={{ color: "#3496f0" }}
          renderIcon={() => (
            <Image source={PROFILE_IMAGE[0]} style={styles.iconSize} />
          )}
          renderSelectedIcon={() => (
            <Image source={PROFILE_IMAGE[1]} style={styles.iconSize} />
          )}
          onPress={() => setSelectedTab("profile")}
        >
          <Profile />
        </TabNavigator.Item>
      </TabNavigator>
    </View>
  );
};

function Home() {
  return (
    <View style={styles.tabContainer}>
      <Text style={styles.welcome}>Home</Text>
    </View>
  );
}

function Profile() {
  return (
    <View style={styles.tabContainer}>
      <Text style={styles.welcome}>Profile</Text>
    </View>
  );
}

export default App;
```
## 属性

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS平台支持 该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

### TabNavigator props
| 名称       | 参数类型     | 必填  | 平台  | HarmonyOS平台支持 | 描述 |
|------------|------------|----------------------|------|-----|----------------|
| sceneStyle        |  object (style) | No       | iOS/Android | Yes               | 定义渲染场景的样式 |
| tabBarStyle       |  object (style) | No       | iOS/Android | Yes               | 定义TabBar的样式  |
| tabBarShadowStyle |  object (style) | No       | iOS/Android | Yes               | 定义tabBar的阴影样式 |
| hidesTabTouch     |  boolean        | No       | iOS/Android | Yes               | 禁用Tab的onPress透明度 |

### TabNavigator.Item props

| 名称       | 参数类型     | 必填  | 平台  | HarmonyOS平台支持 | 描述 |
|------------|------------|----------------------|------|-----|----------------|
| renderIcon         |  function         | No       | iOS/Android | Yes               | 返回Item图标 |
| renderSelectedIcon |  function         | No       | iOS/Android | Yes               | 返回选中的Item图标 |
| badgeText          |  string or number | No       | iOS/Android | Yes               | Item徽章的文本 |
| renderBadge        |  function         | No       | iOS/Android | Yes               | 返回Item徽章 |
| title              |  string           | No       | iOS/Android | Yes               | Item标题 |
| titleStyle         |  style            | No       | iOS/Android | Yes               | Item标题的样式 |
| selectedTitleStyle |  style            | No       | iOS/Android | Yes               | 选中Item标题的样式 |
| tabStyle           |  style            | No       | iOS/Android | Yes               | tab的样式 |
| selected           |  boolean          | No       | iOS/Android | Yes               | 返回item是否被选中 |
| onPress            |  function         | No       | iOS/Android | Yes               | Item的onPress方法 |
| allowFontScaling   |  boolean          | No       | iOS/Android | Yes               | 允许标题字体缩放 |
| accessible         |  boolean          | No       | iOS/Android | Yes               | 指示此item是否为辅助功能元素 |
| accessibilityLabel |  string           | No       | iOS/Android | Yes               | 覆盖屏幕阅读器的文本 |
| testID             |  string           | No       | iOS/Android | Yes               | 用于在端到端测试中定位此item |

## 遗留问题

## 其他
  
## 目录结构
````
rntpc_react-native-tab-navigator
├── example/ # 示例项目
├── TabNavigator.harmony.js  # 功能实现
├── TabNavigator.js  # 组件入口
├── TabNavigatorItem.js
├── StaticContainer.js
├── Tab.js  # Tab
├── TabBar.js  # TabBar
├── package.json  # npm 包配置         
├── LICENSE  # MIT 许可证
├── README.md  # 项目说明文档  
````
  
## 贡献代码

使用过程中发现任何问题都可以提交 [Issue](https://gitcode.com/openharmony-sig/rntpc_react-native-tab-navigator/issues)，当然，也非常欢迎提交 [PR](https://gitcode.com/openharmony-sig/rntpc_react-native-tab-navigator/pulls) 。
  
## 开源协议

本项目基于 [The MIT License(MIT)](https://github.com/ptomasroos/react-native-tab-navigator/blob/master/LICENSE) ，请自由地享受和参与开源。
