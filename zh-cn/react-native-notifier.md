> 模板版本：v0.2.2

<p align="center">
  <h1 align="center"> <code>react-native-notifier</code> </h1>
</p>
<p align="center">
    <a href="https://github.com/seniv/react-native-notifier?tab=readme-ov-file">
        <img src="https://img.shields.io/badge/platforms-android%20|%20ios%20|%20harmony%20-lightgrey.svg" alt="Supported platforms" />
    </a>
    <a href="https://github.com/seniv/react-native-notifier/blob/main/LICENSE">
        <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License" />
        <!-- <img src="https://img.shields.io/badge/license-Apache-blue.svg" alt="License" /> -->
    </a>
</p>


>[!TIP] [Github 地址](https://github.com/seniv/react-native-notifier?tab=readme-ov-file)
## 安装与使用

进入到工程目录并输入以下命令：

#### **npm**

```bash
npm install react-native-notifier@1.9.0
```

#### **yarn**

```bash
yarn add react-native-notifier@1.9.0
```
HarmonyOS 中使用 react-native-notifier 需要配合 react-native-gesture-handler 使用，具体请参考[@react-native-oh-tpl/react-native-gesture-handler](https://gitee.com/react-native-oh-library/usage-docs/blob/382aafbaf9a25d04e5455807a1ac2f6437c5071f/zh-cn/react-native-gesture-handler.md#/react-native-oh-library/usage-docs/blob/382aafbaf9a25d04e5455807a1ac2f6437c5071f/zh-cn/codegen.md)

下面的代码展示了这个库的基本使用场景：

```js
import * as React from 'react';
import { View, Text,SafeAreaView,TouchableOpacity } from "react-native";

import {Notifier, NotifierWrapper  } from 'react-native-notifier';

import { GestureHandlerRootView } from 'react-native-gesture-handler';

export const Notifier = () => {
  return (
 <>
<SafeAreaView style={{ flex: 1 }}>
 <GestureHandlerRootView style={{ flex: 1 }}>
   <NotifierWrapper>
     <TouchableOpacity  
         style={{
         alignItems: 'center',
         borderRadius: 5,
         marginHorizontal: 10,
         backgroundColor: '#007BFF',
         padding: 15,
         marginTop: 10,
         marginBottom:10
         }}
         onPress={() =>
         Notifier.showNotification({
         title: '基本测试',
         description: '基本测试',
        })
    }>
       <Text >onPress</Text>
     </TouchableOpacity>
   </NotifierWrapper>
 </GestureHandlerRootView>
</SafeAreaView>
 </>
)
};
```

### 兼容性

本文档内容基于以下版本验证通过:

1. RNOH: 0.72.5; SDK: HarmonyOS-NEXT-DB1 5.0.0.25; IDE: DevEco Studio 5.0.3.403; ROM: 3.0.0.25;


### 属性
[!TIP]"Platform"列表示该属性在原三方库上支持的平台。

[!TIP]"HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果
| Name                | Description                                                  | Type     | Required | Platform    | HarmonyOS Support |
| ------------------- | ------------------------------------------------------------ | -------- | -------- | ----------- | ----------------- |
| title  | Title of notification. Passed to Component. | String| Yes | All  |Yes  |
| description |Description of notification. Passed to Component. | String | Yes | All    | Yes    |
| duration |Time after notification will disappear. Set to 0 to not hide notification automatically  | Number | No |All    | Yes   
| Component |Component of the notification body. You can use one of the [bin components](https://github.com/seniv/react-native-notifier/tree/main?tab=readme-ov-file#components), or your [custom component](https://github.com/seniv/react-native-notifier/tree/main?tab=readme-ov-file#custom-component).  | Component | No |All    | Yes   
| componentProps | Additional props that are passed to Component. See all available props of built-in components in the [components section](https://github.com/seniv/react-native-notifier/tree/main?tab=readme-ov-file#components).  | Object | No |All    | Yes   
| containerStyle |tyles Object or a Function that will receive translateY: Animated.Value as first parameter and should return Styles that will be used in container. Using this parameter it is possible to create[ your own animations of the notification](https://github.com/seniv/react-native-notifier/tree/main?tab=readme-ov-file#custom-animations).   | bool |No | All    | Yes   
| containerProps | 	Props of Animated Container  | Object |No | All    | Yes  
| queueMode | Determines the order in which notifications are shown. Read more in the [Queue Mode](https://github.com/seniv/react-native-notifier/tree/main?tab=readme-ov-file#queue-mode) section.  | String |No | All    | Yes  
| swipeEnabled |Can notification be hidden by swiping it out | bool |No | All    | No  
| animationDuration | How fast notification will appear/disappear | Number |No | All    | Yes  
| showAnimationDuration | How fast notification will appear.   | Number |No | All    | Yes  
| hideAnimationDuration	 | How fast notification will disappear.| Number |No | All    | Yes 
| easing | Animation easing. Details:[easing](https://reactnative.dev/docs/easing)  | Easing |No | All    | Yes   
| showEasing | Show Animation easing.| Easing |No | All    | Yes   
| hideEasing |Hide Animation easing. | Easing |No | All    | Yes   
| onShown | Function called when entering animation is finished | () => void |No | All    | Yes  
| onStartHiding | Function called when notification started hiding | () => void |No | All    | Yes  
| onHidden |Function called when notification completely hidden | () => void |No | All    | Yes  
| onPress | Function called when user press on notification | () => void |No | All    | Yes  
| hideOnPress | Should notification hide when user press on it| Boolean |No | All    | Yes  
| swipePixelsToClose	 | How many pixels user should swipe-up notification to dismiss it | Number |No | All    | No  
| swipeEasing	 | Animation easing after user finished swiping | Easing |No | All    | No  
| swipeAnimationDuration	 | How fast should be animation after user finished swiping | Number |No | All    | No  
| translucentStatusBar	 | Add additional top padding that equals to StatusBar.currentHeight. Android Only. | Number |No | Android    | No  

## API

> [!tip] "Platform"列表示该属性在原三方库上支持的平台。

> [!tip] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

| Name | Description | Type | Required | Platform | HarmonyOS Support  |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| showNotification  | Show notification with params. | Objects  | yes | All      | yes |
| hideNotification  |Hide notification and run callback function when notification completely hidden. | Objects  | yes | All      | yes |
| clearQueue  |Clear [notifications queue](https://github.com/seniv/react-native-notifier/tree/main?tab=readme-ov-file#queue-mode) and optionally hide currently displayed notification. Might be useful to run after logout, after which queued notifications should not be displayed.| Objects  | yes | All      | yes |
## 遗留问题

- [ ] translucentStatusBar在HarmonyOS不支持  

- [ ] swipeAnimationDuration在gesture-handler库的手势操作未生效

- [ ] swipeEasing在gesture-handler库的手势操作未生效

- [ ] swipePixelsToClose在gesture-handler库的手势操作未生效

- [ ] swipeEnabled在gesture-handler库的手势操作未生效
## 其他
- Custom Animations
可参考[ Github Custom Animations](https://github.com/seniv/react-native-notifier?tab=readme-ov-file#custom-animations)

It is easy to create your own animation using containerStyle param.
When you pass a function as containerStyle param, it will receive a translateY Animated Value as first parameter. This Animated Value is a Driver of all Animations in this library and varies between -1000(notification completely hidden) and 0 (notification is shown). By default this value is used as a Y position of the Notification.

So when you call showNotification — this value starts changing from -1000 to 0 and when the notification is starts hiding — the value is changing from 0 to -"height of the component"+50 (or -200, depending what is bigger) and when animation is finished, the values will be set to -1000 (just to make sure that the notification is completely hidden).

You need to remember three points of the animated value:

1. -1000 - Notification completely hidden;
2. -200 - Most likely notification is still hidden, but will be visible soon (depending on height of the notification);
3. 0 - Notification is shown.
I know, this all is complicated, so here is a Code Example with combination of scaling and transition:
```js
const getContainerStyleWithTranslateAndScale = (translateY: Animated.Value) => ({
  transform: [
    {
      // this interpolation is used just to "clamp" the value and didn't allow to drag the notification below "0"
      translateY: translateY.interpolate({
        inputRange: [-1000, 0],
        outputRange: [-1000, 0],
        extrapolate: 'clamp',
      }),
    },
    {
      // scaling from 0 to 0.5 when value is in range of -1000 and -200 because mostly it is still invisible,
      // and from 0.5 to 1 in last 200 pixels to make the scaling effect more noticeable.
      scale: translateY.interpolate({
        inputRange: [-1000, -200, 0],
        outputRange: [0, 0.5, 1],
        extrapolate: 'clamp',
      }),
    },
  ],
});

Notifier.showNotification({
  title: 'Custom animations',
  description: 'This notification is moved and scaled',
  containerStyle: getContainerStyleWithTranslateAndScale,
})

```

## 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/seniv/react-native-notifier/blob/main/LICENSE) ，请自由地享受和参与开源。
<!-- {% endraw %} -->