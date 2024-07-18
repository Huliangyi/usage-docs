<!-- {% raw %} -->
> 模板版本：v0.2.0

<p align="center">
  <h1 align="center"> <code>react-native-walkthrough-tooltip</code> </h1>
</p>

> [!tip] [Github 地址](https://github.com/jasongaare/react-native-walkthrough-tooltip)

## 安装与使用

<!-- tabs:start -->

进入到工程目录并输入以下命令：

#### **npm**

```bash
npm install react-native-walkthrough-tooltip
```

#### **yarn**

```bash
yarn add react-native-walkthrough-tooltip
```
快速使用：

```js
import React, { useState } from "react";
import { View, Text, } from "react-native";
import Tooltip from 'react-native-walkthrough-tooltip';

export const TestTooltip = ({ text, style }) => {
  const [toolTipVisible, setToolTipVisible] = useState(false);

  return (
   <Tooltip
   isVisible={toolTipVisible}
   content={<Text>Check this out!</Text>}
   placement="top"
   onClose={() => setToolTipVisible(false)}
    >
  <TouchableHighlight onPress={() => setToolTipVisible(!toolTipVisible)}>
    <Text>Press me</Text>
  </TouchableHighlight>
</Tooltip>
};
```
## 约束与限制

### 兼容性

在下述版本验证通过:

1. RNOH：0.72.5;	
2. ROM版本： 3.0.0.25 
3. SDK：HarmonyOS-NEXT-DB1 5.0.0.25;
4. IDE：DevEco Studio 5.0.3.403; 

## API列表

**以下 `Tooltip` 均为qrcode-generator导出的对象，即：**

```js
import Tooltip from "react-native-walkthrough-tooltip";
```
**api**
"HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。
| Name                 | Description                                    | Type   | Platform | HarmonyOS Support |
| -------------------- | ---------------------------------------------- | ------ | -------- | ----------------- |
| accessible  | 默认为true（屏幕朗读）如果你不希望气泡可触控元素是可访问的，请将其设置为false。 | bool | All  |Yes  |
| allowChildInteraction | 默认情况下，用户可以触摸并与子元素进行交互。如果此prop为false，提示中下面的元素点击时无黑色背景色。  | bool | All    | Yes    |
| arrowSize |指向高亮显示元素的气泡上的箭头的尺寸    | Size | All    | Yes   
| backgroundColor | 工具提示下的全屏背景颜色。改变backgroundStyle样式    | string | All    | Yes   
| childContentSpacing | 工具提示渲染的子对象与指向它的箭头之间的距离    | number | All    | Yes   
| closeOnContentInteraction | 	这个prop决定了当用户与内容元素交互时，是否应该调用onClose。默认值为true（通常意味着一旦用户触摸气泡内容元素，工具提示就会消失）    | bool | All    | Yes   
| content | 	这是工具提示弹出窗口中显示的视图    | function/Element | All    | Yes  
| displayInsets | 	在屏幕上插入工具提示的像素数（可以把它想象成填充）。工具提示气泡永远不会呈现在这些插图之外，因此您可能需要相应地调整内容    | object | All    | Yes  
| disableShadow | 	默认为true，设置为false,气泡周围有阴影    | bool | All    | Yes  
| isVisible | 如果为true，则显示工具提示    | bool | All    | Yes  
| onClose | 当用户点击工具提示背景覆盖时激发的回调    | function | All    | Yes  
| placement | 在哪里定位工具提示-选项：顶部，底部，左，右，中心。对于使用子项呈现的工具提示，默认值为顶部对于不使用子项呈现的工具提示，默认值为中心。注意：center只适用于无子元素的位置，并且内容将在displayInsets定义的边界内居中    | string | All    | Yes 
| showChildInTooltip | 如果不想在工具提示可见时在其旁边显示子项，则将此值设置为false    | bool | All    | Yes   
| showChildInTooltip | 如果不想在工具提示可见时在其旁边显示子项，则将此值设置为false    | bool | All    | Yes   
| topAdjustment | 值，该值为工具提示中显示的子元素提供额外的垂直方向 | number | All    | Yes   
| horizontalAdjustment | 值，该值为工具提示中显示的子元素提供附加的水平偏移量。这对于在需要时调整突出显示的子元素的水平位置很有用 | number | All    | Yes   
| useInteractionManager | 如果您希望工具提示在执行完InteractiveManager.runAfterInteractions的回调后才显示，请将此值设置为true。如果您需要等待导航转换完成等，则可能很有用 | bool | All    | Yes  
| useReactNativeModal | 默认情况下，这个库使用React Native的<Modal>组件。如果你需要禁用它，并简单地渲染一个绝对定位的全屏视图，设置useReactNativeModal={false}。如果您希望在渲染不同的模态时渲染工具提示，这将特别有用。 | bool | All    | Yes  
## 遗留问题
1.supportedOrientations属性，原生RNiOS未生效
2.closeOnChildInteraction属性，源库未生效
## 其他

## 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/jasongaare/react-native-walkthrough-tooltip/blob/master/LICENSE) ，请自由地享受和参与开源。
<!-- {% endraw %} -->