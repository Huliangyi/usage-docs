> 模板版本：v0.2.1

<p align="center">
  <h1 align="center"> <code>react-navigation-shared-element</code> </h1>
</p>
<p align="center">
    <a href="https://github.com/IjzerenHein/react-navigation-shared-element">
        <img src="https://img.shields.io/badge/platforms-android%20|%20ios%20|%20harmony%20-lightgrey.svg" alt="Supported platforms" />
    </a>
    <a href="https://github.com/IjzerenHein/react-navigation-shared-element/blob/main/LICENSE.md">
        <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License" />
    </a>
</p>

> [!TIP] [Github 地址](https://github.com/IjzerenHein/react-navigation-shared-element)


## 安装与使用

进入到工程目录并输入以下命令：

<!-- tabs:start -->

#### **npm**

```bash
npm install react-navigation-shared-element@3.1.2 
npm install react-native-shared-element@0.8.9
```

#### **yarn**

```bash
yarn add react-navigation-shared-element@3.1.2 
yarn add react-native-shared-element@0.8.9 
```

<!-- tabs:end -->

下面的代码展示了这个库的基本使用场景：

>[!WARNING] 使用时 import 的库名不变。

```js
import React, { Component } from 'react';
import {
    AppRegistry,
    StyleSheet,
    TextInput,
    View,
    Text,
    Platform,
    StatusBar
} from 'react-native';
import { SafeAreaProvider } from "react-native-safe-area-context";

//以下文件引用自：https://github.com/react-native-oh-library/RNOHDCS/tree/main/react-navigation-shared-element/reactNativeShared
import { Router } from "./reactNativeShared/components";
import { MainScreen } from "./reactNativeShared/screens";

const TEST_ANDROID_STATUSBAR_OFFSET = false;

if (Platform.OS === "android") {
    StatusBar.setTranslucent(!TEST_ANDROID_STATUSBAR_OFFSET);
    StatusBar.setBackgroundColor("transparent");
}

export default class ReactNavigationSharedElementDemo extends Component {

    render() {
        return (
            <View style={[styles.container]}>
                <SafeAreaProvider>
                    <View style={{ flex: 1, marginTop: 0, transform: [{ translateY: 0 }] }}>
                        <Router initialNode={<MainScreen />} />
                    </View>
                </SafeAreaProvider>
            </View>
        )
    }
}

const styles = StyleSheet.create({
    container: {
        flex: 1,
        paddingTop: 15,
        backgroundColor: '#ffffff'
    }
});

```
## 约束与限制

### 兼容性

要使用此库，需要使用正确的 React-Native 和 RNOH 版本。另外，还需要使用配套的 DevEco Studio 和 电脑ROM。

本文档内容基于以下版本验证通过：

1. RNOH：0.72.26-CAPI; SDK：HarmonyOS NEXT Developer Beta1 B.0.22、IDE：DevEco Studio 5.0.3.300; ROM：2.0.0.18;

## 属性

> [!tip] "Platform"列表示该属性在原三方库上支持的平台。

> [!tip] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

| Prop   | Description   | Type       | Required | Platform | HarmonyOS Support |
| ----- | ----- | -------- | -------- | -------- | -------- |
| `start`  | Start node- and ancestor. |  node: SharedElementNode, ancestor: SharedElementNode  | no     | All  | yes      |
| `end`  | End node- and ancestor. |node: SharedElementNode, ancestor: SharedElementNode |  no     | All   | yes      |
| `position`  |Interpolated position (0..1), between the start- and end nodes| number or Animated.Value or Reanimated.Value | no     | All | yes      |
| `animation`  | Type of animation, e.g move start element or cross-fade between start- and end elements (default = move).| move or fade or fade-in or fade-out  |  no     | All   | yes      |
| `resize`  | 	Resize behavior (default = auto).| 	auto or stretch or clip or none   |  no     | All   | yes      |
| `align`  | 	Align behavior of the transition (default = auto).| 	auto or top-left    |  no     | All   | yes      |
| `debug`  | 	Renders debug overlays for diagnosing measuring and animations.| 	boolean |  no     | All   | yes      |
| `onMeasure`  | Event handler that is called when nodes have been measured and snapshotted.| function |  no     | All   | yes      |

## 遗留问题

## 其他

## 开源协议
本项目基于 [The MIT License (MIT)](https://github.com/IjzerenHein/react-navigation-shared-element/blob/main/LICENSE.md) ，请自由地享受和参与开源。