> 文档模板：v0.4.1

# <center>react-native-safe-area-view</center>

## 简介

react-native-safe-area-view 是一个轻量级的 React Native 组件库，它的核心作用就是自动为界面元素（子组件）添加内边距，确保内容不会被现代手机屏幕上的刘海、状态栏、底部 Home 指示器等不安全区域遮挡。

## 下载安装

使用RNOH0.61框架的工程需要根据该文档配置，RNOH0.61框架指导文档：https://gitcode.com/CPF-RN/usage-docs/blob/br_rnoh0.61/zh-cn/rnoh0.61_usage.md

进入到工程目录并输入以下命令：

**npm**

```bash
npm install react-native-safe-area-view
```

**yarn**

```bash
yarn add react-native-safe-area-view
```
## 约束与限制

### 兼容性

本文档内容基于以下版本验证通过：

1. RNOH: 0.61; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

## 使用示例

下面的代码展示了这个库的基本使用场景：

```javascript
import React from "react";
import { View, Text } from "react-native";
import SafeAreaView from "react-native-safe-area-view";

const App = () => {
  return (
    <SafeAreaView style={{ flex: 1, backgroundColor: '#fff' }}>
      <View>
        <Text>Look, I'm safe!</Text>
      </View>
    </SafeAreaView>
  );
};

export default App;
```

## 使用说明

### SafeAreaView 组件

```jsx
<SafeAreaView>
  <View>
    <Text>Safe Area View</Text>
  </View>
</SafeAreaView>
```

### 获取特定边的安全区域高度

```javascript
const { width, height } = Dimensions.get('window');
import { getInset } from 'react-native-safe-area-view';

const landScape = width > height;
const bottomPadding = getInset('bottom', landScape);
```

### 与 HOC 一起使用

```js
withSafeArea()(Component);
withSafeArea({ top: 'always' })(Component);
```

## 接口说明

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS平台支持 该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

### 组件

| 名称       | 参数类型     | 必填  | 平台  | HarmonyOS平台支持 | 描述 |
|------------|------------|----------------------|------|-----|----------------|
| SafeAreaView | SafeAreaViewProps | Yes  | All | Yes | SafeAreaView组件。 |

### SafeAreaViewProps

| 名称       | 参数类型     | 必填  | 平台  | HarmonyOS平台支持 | 描述 |
|------------|------------|----------------------|------|-----|----------------|
|  forceInset| { <br> &nbsp; top?: SafeAreaViewForceInsetValue; <br> &nbsp; bottom?: SafeAreaViewForceInsetValue; <br> &nbsp; left?: SafeAreaViewForceInsetValue <br> &nbsp; right?: SafeAreaViewForceInsetValue; <br> &nbsp; horizontal?: SafeAreaViewForceInsetValue; <br> &nbsp; vertical?: SafeAreaViewForceInsetValue; <br> } |  No | All | Yes | 允许覆盖特定方向的安全区域边距。 |

### SafeAreaViewForceInsetValue

| 名称       | 参数类型     | 必填  | 平台  | HarmonyOS平台支持 | 描述 |
|------------|------------|----------------------|------|-----|----------------|
| SafeAreaViewForceInsetValue |'always' \| 'never' | No | All | Yes | 控制安全区内边距布局是否强制生效。 |

### API

| 名称     | 类型     | 参数类型 | 返回值 | 必填    | 平台 | HarmonyOS平台支持 | 描述  |
|--------|---------|-----|-------|-------|--------|-----|-----------------|
| getInset   | function | 'top' \| 'bottom' \| 'left' \| 'right', isLandscape?: boolean  | number | No | All | Yes | 获取指定方向的安全区边距数值。|
| getStatusBarHeight | function | isLandscape?: boolean | number | No | All | Yes | 获取状态栏的高度。|
| withSafeArea | function | SafeAreaViewProps |  React.ComponentType | No     | All | Yes   | 高阶组件，接收 `forceInset`（同 `SafeAreaView` 的配置）并返回一个新组件，自动在内部包裹 `SafeAreaView`。|

## 遗留问题

## 其他

## 目录结构
````
react-native-safe-area-view
├── index.js  # 入口文件
├── index.web.js  # Web 平台入口
├── index.d.ts  # TypeScript 类型定义
├── index.js.flow  # Flow 类型定义
├── LICENSE 
├── README.md  # 使用文档
└── package.json  # 包配置
````
## 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/react-community/react-native-safe-area-view/blob/master/LICENSE) ，请自由地享受和参与开源。