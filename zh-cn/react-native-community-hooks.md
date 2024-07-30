<!-- {% raw %} -->
> 模板版本：v0.2.2

<p align="center">
  <h1 align="center"> <code>react-native-community-hooks</code> </h1>
</p>
<p align="center">
    <a href="https://github.com/react-native-community/hooks">
        <img src="https://img.shields.io/badge/platforms-android%20|%20ios%20|%20harmony%20-lightgrey.svg" alt="Supported platforms" />
    </a>
    <a href="https://github.com/react-native-community/hooks/blob/main/LICENSE">
        <img src="https://img.shields.io/badge/license-ISC-green.svg" alt="License" />
        <!-- <img src="https://img.shields.io/badge/license-Apache-blue.svg" alt="License" /> -->
    </a>
</p>

> [!TIP] [Github 地址](https://github.com/react-native-community/hooks)

## 安装与使用

进入到工程目录并输入以下命令：

<!-- tabs:start -->

####  npm

```bash
npm install @react-native-community/hooks@0.2.2
```

#### yarn

```bash
yarn add @react-native-community/hooks@0.2.2
```

<!-- tabs:end -->

下面的代码展示了这个库的基本使用场景：

>[!WARNING] 使用时 import 的库名不变。

```tsx

import React, { useState, useEffect } from 'react';
import {
    Text,
    Image,
    TouchableOpacity,
    View,
    TextInput,
    ScrollView,
    StyleSheet,
    RefreshControl
} from 'react-native';
import { useImageDimensions, useAppState, useLayout, useKeyboard, useDeviceOrientation, useBackHandler, useRefresh, useAccessibilityInfo } from '@react-native-community/hooks'
export const HooksTest = () => {
    const {
        boldTextEnabled,
        screenReaderEnabled,
        reduceMotionEnabled, // requires RN60 or newer
        grayscaleEnabled, // requires RN60 or newer
        invertColorsEnabled, // requires RN60 or newer
        reduceTransparencyEnabled, // requires RN60 or newer
    } = useAccessibilityInfo()
    const [backText, setBackText] = useState('')
    const [refreshText, setRefreshText] = useState('下拉刷新')
    const fetch = () => {
        return new Promise((resolve) => setTimeout(() => { resolve(setRefreshText('刷新成功')) }, 500))
    }
    const { isRefreshing, onRefresh } = useRefresh(fetch);
    const source = require('../img/pravatar-131.jpg')
    const { dimensions, loading, error } = useImageDimensions(source)
    const { onLayout, ...layout } = useLayout()
    const [isBoldTextEnabled, setIsBoldTextEnabled] = useState(false)
    const [isscreenReaderEnabled, setIsscreenReaderEnabled] = useState(false)
    const [isReduceMotionEnabled, setIsReduceMotionEnabled] = useState(false)
    const [isGrayscaleEnabled, setIsGrayscaleEnabled] = useState(false)
    const [isInvertColorsEnabled, setIsInvertColorsEnabled] = useState(false)
    const [isReduceTransparencyEnabled, setIsReduceTransparencyEnabled] = useState(false)
    const useBackHandlerClick = (type: boolean) => {
        type ? setBackText('返回中断') : setBackText('')
    }
    useBackHandler(() => {
        if (backText) {
            return true
        }
        // false 返回 true:中断返回
        return false
    })
    let clearUseAccessibilityInfo = setTimeout(() => {
        setIsBoldTextEnabled(boldTextEnabled)
        setIsscreenReaderEnabled(screenReaderEnabled)
        setIsReduceMotionEnabled(reduceMotionEnabled)
        setIsGrayscaleEnabled(grayscaleEnabled)
        setIsInvertColorsEnabled(invertColorsEnabled)
        setIsReduceTransparencyEnabled(reduceTransparencyEnabled)
    },1000)
    useEffect(() => {
        return clearTimeout(clearUseAccessibilityInfo)
    },[])
    return (
        <View style={{ flex: 1 }}>
            <ScrollView refreshControl={
                <RefreshControl
                    refreshing={isRefreshing}
                    onRefresh={onRefresh}
                />
            }>
                {/* hooks-useAccessibilityInfo-demo */}
                    <View itShould="some-hooks" tags={['useAccessibilityInfo']}
                    >
                        <Text> boldTextEnabled: {`${isBoldTextEnabled}`} </Text>
                        <Text> screenReaderEnabled: {`${isscreenReaderEnabled}`}</Text>
                        <Text> reduceMotionEnabled: {`${isReduceMotionEnabled}`}</Text>
                        <Text> grayscaleEnabled: {`${isGrayscaleEnabled}`}</Text>
                        <Text> invertColorsEnabled: {`${isInvertColorsEnabled}`}</Text>
                        <Text> reduceTransparencyEnabled: {`${isReduceTransparencyEnabled}`}</Text>
                    </View>
      
                {/* hooks-useRefresh-demo */}
                   <View itShould="some-hooks" tags={['useRefresh']}
                    >
                      <Text> {refreshText} </Text>
                    </View>
                {/* hooks-useBackHandler-demo */}
                    <View itShould="some-hooks" tags={['useBackHandler']}
                    >
                        <Text> {backText} </Text>
                        <TouchableOpacity
                            onPress={() => useBackHandlerClick(false)}
                            style={styles.useBackHandlerBtn}>
                            <Text style={styles.btnText}>useBackHandler (false)</Text>
                        </TouchableOpacity>
                        <TouchableOpacity
                            onPress={() => useBackHandlerClick(true)}
                            style={styles.useBackHandlerBtn}>
                            <Text style={styles.btnText}>useBackHandler (true)</Text>
                        </TouchableOpacity>
                    </View>
                {/* hooks-useDeviceOrientation-demo */}
                    <View itShould="some-hooks" tags={['useDeviceOrientation']}
                    >
                        <Text>判断是横屏(landscape)还是纵屏(portrait)：{useDeviceOrientation()} </Text>
                    </View>
                {/* hooks-useImageDimensions-demo */}
                    <View itShould="some-hooks" tags={['useImageDimensions']}
                    >
                        {
                            (loading || error || !dimensions) ? <Text>失败</Text> : <View>
                                <Image
                                    style={{ width: 100, height: 100, margin: 4, borderRadius: 8 }}
                                    source={source}
                                />

                            </View>
                        }
                        <Text>返回图片宽高的比列,高,宽：{JSON.stringify(dimensions)} </Text>
                    </View>
                {/* hooks-useAppState-demo */}
                    <View itShould="some-hooks" tags={['useAppState']}
                    >
                        <Text>返回应用程序状态：{useAppState()} </Text>
                        <Text>状态有： "active" | "background" | "inactive" | "unknown" | "extension"</Text>
                    </View>
                {/* hooks-useLayout-demo */}
                    <View itShould="some-hooks" tags={['useLayout']}
                    >
                        <Text onLayout={onLayout}>返回元素的坐标和宽高 : {JSON.stringify(layout)}</Text>
                    </View>
                {/* hooks-useKeyboard-demo */}
                    <View itShould="some-hooks" tags={['useKeyboard']}
                    >
                        <TextInput></TextInput>
                        <Text>返回键盘收起状态，和键盘相关信息{JSON.stringify(useKeyboard())}</Text>
                    </View>
            </ScrollView>
        </View>
    );
}
const styles = StyleSheet.create({
    useBackHandlerBtn: {
        borderRadius: 6,
        height: 36,
        display: 'flex',
        justifyContent: 'center',
        alignItems: 'center',
        margin: 10,
        backgroundColor: 'rgb(61, 176, 236)',
    },
    TextInput: {
        height: 40,
        borderColor: '#fff',
        borderWidth: 1,
        borderRadius: 4,
        width: '90%',
        backgroundColor: '#fff'
    },
    btnText: { fontWeight: 'bold', color: '#fff', fontSize: 20 },
});

```

```tsx
import React, { useState, useEffect } from "react";
import {
  Alert,
  Animated,
  Platform,
  StyleSheet,
  Text,
  View,
} from "react-native";
import { useInteractionManager } from '@react-native-community/hooks'
const instructions = Platform.select({
  ios: "Press Cmd+R to reload,\n" + "Cmd+D or shake for dev menu",
  android:
    "Double tap R on your keyboard to reload,\n" +
    "Shake or press menu button for dev menu",
});
const useMount = (func: Function) => useEffect(() => func(), []);

const useFadeIn = (duration = 3500) => {
  const [opacity] = useState(new Animated.Value(0));
  useMount(() => {
    Animated.timing(opacity, {
      toValue: 1,
      duration,
    } as any).start();
  });

  return opacity;
};

const Ball = ({ onShown }: any) => {
  const opacity = useFadeIn();
  const interactionReady = useInteractionManager()
  console.log('interactionReady', interactionReady)
  useEffect(() => {
    if (interactionReady) {
      onShown()
    }
  },[interactionReady]);
  return <Animated.View style={[styles.ball, { opacity }]} />;
};

export const _useInteractionManager = () => {
  return (
    <View style={styles.container}>
      <Text>{instructions}</Text>
      <Ball onShown={() => Alert.alert("Animation is done")} />
    </View>
  );
};
const styles = StyleSheet.create({
  container: { flex: 1, justifyContent: "center", alignItems: "center" },
  ball: {
    width: 100,
    height: 100,
    backgroundColor: "salmon",
    borderRadius: 100,
  },
});

```

## 约束与限制

### 兼容性

1.RNOH: 0.72.27; SDK：HarmonyOS-Next-DB1 5.0.0.25; IDE：DevEco Studio 5.0.3.400SP7; ROM：3.0.0.25;


## API

> [!Tip] "Platform"列表示该属性在原三方库上支持的平台。

> [!Tip] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。


| Name           | Description                   | Type | Required | Platform    | HarmonyOS Support |
|----------------|-------------------------------| -- | -------- | ----------- | ----------------- |
| useAccessibilityInfo    | Check whether some configurations of the device are enabled.See useAccessibilityInfo Api | Function | False       | Android / Ios | Yes           |
| useAppState    | Tells you whether the application is in the foreground or background | Function | False       | Android / Ios | Yes           |
| useBackHandler  | Used to listen for the back button event on the device. You can call your own function to handle the back behavior. | Function | False       | Android / Ios | Yes               |
| useImageDimensions  | Used to listen for the back button event on the device. You can call your own function to handle the back behavior. | Function | False       | Android / Ios | Yes     |
| useKeyboard  | Return whether the keyboard is invoked and the keyboard width and height. | Function | False       | Android / Ios | Yes       |
| useInteractionManager  | Schedule some of the more time-consuming tasks for after all the interactions or animations have been completed. | Function | False       | Android / Ios | Yes       |
| useDeviceOrientation  | Check whether the device is in landscape or portrait mode. | Function | False       | Android / Ios | Yes       |
| useLayout  | Returns the x-axis and y-axis coordinates of an element and the width and height of the element. | Function | False       | Android / Ios | Yes       |
| useRefresh  | pull down to refresh. | Function | False       | Android / Ios | Yes       |

useAccessibilityInfo Api
| Name           | Description                   | Platform    | HarmonyOS Support |
|----------------|-------------------------------| -------- | ----------------- |
| isBoldTextEnabled  | whether bold text is enabled | Ios | Yes        |
| isScreenReaderEnabled    | Whether the Screen Reading Function Is Enabled | Android / Ios | No   |
| isGrayscaleEnabled  | Whether grayscale mode is enabled | Ios | Yes        |
| isInvertColorsEnabled  | Whether color inversion is enabled | Ios | Yes        |
| isReduceMotionEnabled  | Whether reduction animation is enabled | Android / Ios | Yes        |
| isReduceTransparencyEnabled  | Whether reduce transparency is enabled | Ios | Yes        |
## 其他

## 开源协议

本项目基于 [The ISC License (ISC)](https://github.com/react-native-community/hooks/blob/main/LICENSE) ，请自由地享受和参与开源。


<!-- {% endraw %} -->