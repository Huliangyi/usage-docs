> 模板版本：v0.2.2

<p align="center">
  <h1 align="center"> <code>react-native-vector-drawable</code> </h1>
</p>
<p align="center">
    <a href="https://github.com/klarna-incubator/react-native-vector-drawable">
        <img src="https://img.shields.io/badge/platforms-android%20|%20ios%20|%20harmony%20-lightgrey.svg" alt="Supported platforms" />
    </a>
    <a href="https://github.com/klarna-incubator/react-native-vector-drawable/blob/master/LICENSE">
        <img src="https://img.shields.io/badge/license-Apache-blue.svg" alt="License" />
    </a>
</p>

> [!TIP] [Github 地址](https://github.com/react-native-oh-library/react-native-vector-drawable)

## 安装与使用

请到三方库的 Releases 发布地址查看配套的版本信息：[@react-native-oh-library/react-native-vector-drawable Releases](https://github.com/react-native-oh-library/react-native-vector-drawable/releases) 。对于未发布到npm的旧版本，请参考[安装指南](/zh-cn/tgz-usage.md)安装tgz包。

| 三方库名称 | 三方库版本  | 发布信息                                                                         | 支持RN版本 | Autolink | 编译API版本 | 社区基线版本 | npm地址                      
| ------------ |--------|---------------------------------------------------------------------------------------------|----------------------|--------------------|---------|--------|----------------------------------|
|@react-native-ohos/react-native-vector-drawable| ~0.6.1 | [Github Releases](https://Github.com/openharmony-sig/rntpc_react-native-vector-drawable/releases) | 0.82.*                | 否                  | API12+  | 0.5.1  | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-vector-drawable)|
|@react-native-ohos/react-native-vector-drawable| ~0.5.2 | [Github Releases](https://Github.com/openharmony-sig/rntpc_react-native-vector-drawable/releases) | 0.77.*               | 否                  | API12+  | 0.5.1  | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-vector-drawable)|
|@react-native-oh-tpl/react-native-vector-drawable| ~0.5.1 | [Github Releases](https://github.com/react-native-oh-library/react-native-vector-drawable/releases) | 0.72.*               | 否                  | API12+  | 0.5.0  | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-vector-drawable) |

进入到工程目录并输入以下命令：

<!-- tabs:start -->

####  npm

```bash
npm install @react-native-oh-tpl/react-native-vector-drawable
```

#### yarn

```bash
yarn add @react-native-oh-tpl/react-native-vector-drawable
```

<!-- tabs:end -->

下面的代码展示了这个库的基本使用场景：

>[!WARNING] 使用时 import 的库名不变。

```tsx

import React from "react";
import { View } from 'react-native';
import VectorDrawable from "react-native-vector-drawable";
export default function VectorDrawableDemo(): JSX.Element {
    return <View>
            <VectorDrawable
               resourceName="ic_drawable_name"
               style={{ width: 50, height: 50, tintColor: 'blue' }}
            />
    </View>
}
```


## Link

|                           | 是否支持autolink | RN框架版本 |
|---------------------------|-----------------|------------|
| ~0.6.2                    |  No              |  0.82     |
| ~0.5.2                    |  No              |  0.77     |
| ~0.5.1                    |  No             |  0.72     |


## 约束与限制

### 兼容性

要使用此库，需要使用正确的 React-Native 和 RNOH 版本。另外，还需要使用配套的 DevEco Studio 和 手机 ROM。

在以下版本验证通过：

1. RNOH: 0.72.96; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
2. RNOH: 0.72.33; SDK: HarmonyOS NEXT B1; IDE: DevEco Studio: 5.0.3.900; ROM: Next.0.0.71;
3. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
4. RNOH: 0.82.1; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

## 属性
原库中Android平台实现是通过android.graphics.drawable.Drawable方法加载[xml矢量图片](https://github.com/klarna-incubator/react-native-vector-drawable/blob/master/example/android/app/src/main/res/drawable/ic_klarna_logo.xml)文件，在iOS平台是通过[React-Native View](https://reactnative.cn/docs/view)来实现，HarmonyOS与iOS保持一致，属性见[React-Native View组件](https://reactnative.cn/docs/view)

> [!Tip] "Platform"列表示该属性在原三方库上支持的平台。

> [!Tip] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。


| Name           | Description                   | Type | Required | Platform    | HarmonyOS Support |
|----------------|-------------------------------| -- | -------- | ----------- | ----------------- |
| resourceName    | Name of the Android vector drawable resource. | string | true       | Android | No           |
| style    | See Style props. Note: border props are not supported. | object | false       | Android | No               |

style Props
| Name           | Description                   | Type | Required |Platform    | HarmonyOS Support |
|----------------|-------------------------------| -- | -------- | -------- | ----------------- |
| resizeMode    | 	Determines how to resize the image when the frame doesn't match the raw image dimensions. Possible values are cover, contain, stretch and center | string | false | Android | No        |
| tintColor    | Changes the color of all the non-transparent pixels to the tintColor. | string | false | Android | No   |
## 其他

## 开源协议

本项目基于 [The Apache License (Apache)](https://github.com/klarna-incubator/react-native-vector-drawable/blob/master/LICENSE) ，请自由地享受和参与开源。
