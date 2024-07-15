<!-- {% raw %} -->

> 模板版本：v0.2.2

<p align="center">
  <h1 align="center"> <code>react-native-share</code> </h1>
</p>
<p align="center">
    <a href="https://github.com/GeekyAnts/react-native-easy-grid">
        <img src="https://img.shields.io/badge/platforms-android%20|%20ios%20|%20harmony%20-lightgrey.svg" alt="Supported platforms" />
    </a>
    <a href="https://github.com/GeekyAnts/react-native-easy-grid/blob/master/LICENSE">
        <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License" />
    </a>
</p>

> [!TIP] [Github 地址](https://github.com/GeekyAnts/react-native-easy-grid)


## 安装与使用

进入到工程目录并输入以下命令：

#### **npm**

```bash
npm install react-native-easy-grid@0.2.2 --save
```

#### **yarn**

```bash
yarn add react-native-easy-grid@0.2.2 
```

<!-- tabs:end -->

#### **导入组件**

```js

import { Col, Row, Grid } from "react-native-easy-grid";
  
```

下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名不变。


1. 两列等宽(50% and 50%)布局

```js

import { Col, Row, Grid } from "react-native-easy-grid";

<Grid>
    <Col></Col>
    <Col></Col>
</Grid>
  
```
![](./images/image.png)
2.两行等高(50% and 50%)布局

```js


<Grid>
    <Row></Row>
    <Row></Row>
</Grid>
  
```
![](./images/1720267666464_image.png)
3. 两行占比(75% and 25%)布局

```js

<Grid>
    <Row size={3}></Row>
    <Row size={1}></Row>
</Grid>
  
```
![](./images/1720267680344_image.png)
4.三列占比（33.33%）布局

```js

<Grid>
    <Col size={1}></Col>
    <Col size={1}></Col>
    <Col size={1}></Col>
</Grid>
  
```
![](./images/1720420862660_image.png)
5.嵌套布局

```js
<Grid>
    <Col>
        <Text>1</Text>
    </Col>
    <Col>
        <Row>
            <Text>2</Text>
        </Row>
        <Row>
            <Text>3</Text>
        </Row>
    </Col>
</Grid>
  
```
![](./images/1720267731010_image.png)
6.固定宽度和动态宽度组合

```js
<Grid>
    <Col style={{ width: 40 }}>
        <Text>Fixed width</Text>
    </Col>
    <Col>
        <Text>Fluid width</Text>
    </Col>
</Grid>
  
```
![](./images/1720267758935_image.png)
7.固定高度和动态高度组合

```js
<Grid>
    <Row style={{ height: 40 }}>
        <Text>Fixed width</Text>
    </Row>
    <Row>
        <Text>Fluid width</Text>
    </Row>
</Grid>
  
```
![](./images/1720267901501_image.png)

## 约束与限制

##### 兼容性
本文档内容基于以下版本验证通过：
RNOH: 0.72.27; SDK: HarmonyOS-NEXT Developer Beta1; IDE: DevEco Studio 5.0.3.400SP7; ROM: 3.0.0.25;

## 组件

> [!tip] "Platform"列表示该属性在原三方库上支持的平台。

> [!tip] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

| Name | Description | Type | Required | Platform | HarmonyOS Support  |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
|  Grid  | 网格组件     | Component   | yes | iOS,Android      | yes |
| Col | 列块组件         | Component    | yes | iOS,Android      | yes |
|   Row | 行块组件        | Component  | yes | iOS,Android      | yes |


## 属性、方法

> [!tip] "Platform"列表示该属性在原三方库上支持的平台。

> [!tip] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

| Name | Description | Type | Required | Platform | HarmonyOS Support  |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
|   style  |组件CSS样式       | Object     | yes | iOS,Android      | no |
|   size  |组件布局占比   | number   | no | iOS,Android      | yes |
|   onPress：() => void  |点击事件        | function     | no | iOS,Android      | yes |



## 遗留问题

## 其他
注意：如果你在ScrollView 中使用Row ，那么组件的高度会根据内容灵活变化，尽管你总是可以应用高度样式。

## 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/GeekyAnts/react-native-easy-grid/blob/master/LICENSE) ，请自由地享受和参与开源。

<!-- {% endraw %} -->
