> 文档模板：v0.4.1

# <center>react-native-slider</center>

本项目基于 [react-native-slider](https://github.com/jeanregisser/react-native-slider) 开发。

该第三方库的仓库已迁移至 Gitcode，且支持直接从 npm 下载，新的包名为：`@react-native-ohos/lottie-react-native` 版本所属关系如下：
| 三方库名称    | 三方库版本    | 发布信息     | 支持RN版本    | Autolink     | 编译API版本     | 社区基线版本    | npm地址                |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-slider  | ~ 0.12.0      | [Gitcode Releases](https://gitcode.com/OpenHarmony-RN/jeanregisser-react-native-slider/releases) | 0.61.* | 否 | API12+ | 0.11.0 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-slider) |


## 简介

react-native-slider 是一个纯 JS 实现的 React Native 滑块组件。

## 下载安装

使用RNOH0.61框架的工程需要根据该文档配置，RNOH0.61框架指导文档：https://gitcode.com/CPF-RN/usage-docs/blob/br_rnoh0.61/zh-cn/rnoh0.61_usage.md

进入到工程目录并输入以下命令：

**npm**

```bash
npm install @react-native-ohos/react-native-slider
```

**yarn**

```bash
yarn add @react-native-ohos/react-native-slider
```

## 约束与限制

### 兼容性

本文档内容基于以下版本验证通过：

1. RNOH: 0.61; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

## 使用示例
下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名不变。

```javascript
import React, { useState} from 'react';
import {Button, View, StyleSheet, Text } from 'react-native';
import Slider from 'react-native-slider';


export function SliderExample() {
    const [isCheckerboardVisible, setIsCheckerboardVisible] = useState(false);
    const [value, setValue] = useState(0.200);
    return (
        <View style={styles.sectionContainer}>
        <Text>default style</Text>
        <Slider value={0.2}/>

        <Text>with min,max and custom tints</Text>
        <Slider
         value={0.2}
         minimumTrackTintColor = '#1A9274'
         maximumTrackTintColor = '#D3D3D3'
         thumbTintColor = '#1A9274'
         />

        <Text>with style,thumbStyle,thumbStyle</Text>
        <Slider
         value={0.2}
         minimumTrackTintColor = '#1073FF'
         thumbTintColor = '#FFFFFF'
         style = {styles.style}
         trackStyle = {styles.trackStyle}
         thumbStyle = {styles.thumbStyle}
         />

        <Text>with thumbTouchSize,event</Text>
        <Slider
            value={0.2}
            thumbTintColor = '#1A9FF4'
            thumbTouchSize = {{width: 40, height: 40}}
            onValueChange={(val: number) => {
                console.log('===Slider onValueChange: ' + value);
            }}

            onSlidingStart={() => {
                console.log('===Slider onSlidingStart');
            }}

            onSlidingComplete={() => {
                console.log('===Slider onSlidingComplete');
            }}
        />

        <Text>with thumbImage</Text>
        <Slider
            value={0.2}
            thumbTouchSize = {{width: 40, height: 40}}
            thumbStyle = {styles.thumbStyle}
            thumbImage = {require('./resources/slider.png')}
        />

        <Text>with animateTransitions</Text>
        <Slider
            value={value}
            thumbTouchSize = {{width: 40, height: 40}}
            trackStyle = {styles.trackStyle}
            thumbStyle = {styles.thumbStyle}
          // thumbImage = {{uri: 'https://developer.harmonyos.com/assets/image/diqiu.png'}}
            animateTransitions = {true}
            animationType = 'timing'
            animationConfig = {{
              toValue: 1,
              duration: 1500,
              useNativeDriver: false,
            }}
        />

        <Button onPress={()=>{
            setValue(0.9);
        }}
        title="动画测试"
        color="#841584"
        />
        </View>
    );
}

const styles = StyleSheet.create({
    sectionContainer: {
        marginTop: 32,
        paddingHorizontal: 24,
    },
    style: {
        backgroundColor: '#EECBA8',
    },
    trackStyle: {
        backgroundColor: '#D2D2D2',
        height:3
    },
    thumbStyle: {
        backgroundColor: '#F3F3F3',
        width: 30,
        height: 30,
        borderRadius: 15,
    }
  });
```


## 接口说明

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS平台支持 该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。


### 组件

| 名称 |  参数类型 | 必填 | 平台 | HarmonyOS平台支持  |描述 |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| value |  number| No | iOS Android | yes |滑块的初始值。|
| disabled              |  boolean                                                        | No       | iOS Android | yes               |如果为 true，用户将无法移动滑块。                            |
| minimumValue          | number                                                       | No       | iOS Android | yes               |滑块的初始最小值。| 
| maximumValue          |  number                                                       | No       | iOS Android | yes               |滑块的初始最大值。                                           |
| step                | number                                                       | No       | iOS Android | yes               |滑块的步长值。该值应在 0 到 (maximumValue - minimumValue) 之间。 | 
| minimumTrackTintColor |  string                                                       | No       | iOS Android | yes               |滑块按钮左侧轨道的颜色。                                     |
| maximumTrackTintColor |  string                                                       | No       | iOS Android | yes               |滑块按钮右侧轨道的颜色。|
| thumbTintColor        |  string                                                       | No       | iOS Android | yes               |滑块按钮（thumb）的颜色。|
| thumbTouchSize        |  object                                                       | No       | iOS Android | yes               |允许移动滑块按钮的触摸区域大小。触摸区域的中心与可见的滑块按钮相同。这使得滑块按钮在视觉上可以很小，同时仍允许用户轻松移动它。 |
| onValueChange         |  function                                                     | No       | iOS Android | yes               |当用户拖动滑块时持续调用的回调函数。                         |
| onSlidingStart        | function                                                     | No       | iOS Android | yes               | 当用户开始更改值时调用的回调函数（例如，当滑块被按下时）。   |
| onSlidingComplete     |  function                                                     | No       | iOS Android | yes               |当用户完成更改值时调用的回调函数（例如，当滑块被释放时）。   |
| style                 |  [style](http://facebook.github.io/react-native/docs/view.html#style) | No       | iOS Android | yes               |应用于滑块容器的样式。                                       |
| trackStyle            |  [style](http://facebook.github.io/react-native/docs/view.html#style) | No       | iOS Android | yes               |应用于轨道的样式。                                           |
| thumbStyle            |  [style](http://facebook.github.io/react-native/docs/view.html#style) | No       | iOS Android | yes               |应用于滑块按钮的样式。                                       |
| thumbImage            | [source](http://facebook.github.io/react-native/docs/image.html#source) | No       | iOS Android | yes               |为滑块按钮设置一张图片。                                     | 
| debugTouchArea        | boolean                                                         | No       | iOS Android | yes               |设置为 true 可以在视觉上看到绿色的滑块按钮触摸矩形区域。     | 
| animateTransitions    |  boolean                                                         | No       | iOS Android | yes               |如果希望使用默认的'spring' 动画，请设置为 true。             |
| animationType         | string                                                       | No       | iOS Android | yes               |设置为'spring' 或 'timing'，以使用这两种动画类型之一，并使用默认的 [动画属性](https://facebook.github.io/react-native/docs/animations.html)。 | 
| animationConfig       | object                                                       | No       | iOS Android | yes               |用于配置动画参数。这些参数与 [Animated 库](https://facebook.github.io/react-native/docs/animations.html) 中的参数相同。 | 

## 遗留问题

## 其他

## 目录结构

````
/jeanregisser-react-native-slider # 项目根目录 
├── src                  # RN代码
│    └─ Slider.js  # Slider组件
├── index.d.ts #  类型声明
├── README.md           #  中文安装使用方法
├── README_zh.md   #  英文安装使用方法                    
````
  
## 贡献代码

使用过程中发现任何问题都可以提交 [Issue](https://gitcode.com/OpenHarmony-RN/jeanregisser-react-native-slider/issues)，当然，也非常欢迎提交 [PR](https://gitcode.com/OpenHarmony-RN/jeanregisser-react-native-slider/pulls) 。
  
## 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/jeanregisser/react-native-slider/blob/master/LICENSE) ，请自由地享受和参与开源。
