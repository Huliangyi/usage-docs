> 模板版本：v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-simple-toast</code> </h1>
</p>
<p align="center">
    <a href="https://github.com/vonovak/react-native-simple-toast">
        <img src="https://img.shields.io/badge/platforms-ios%20|%20android%20|%20web%20|%20harmony%20-lightgrey.svg" alt="Supported platforms" />
    </a>
    <a href="https://github.com/vonovak/react-native-simple-toast/blob/master/LICENSE">
        <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License" />
    </a>
</p>

本项目基于 [react-native-simple-toast](https://github.com/vonovak/react-native-simple-toast) 开发。

请到三方库的 Releases 发布地址查看配套的版本信息：[@react-native-ohos/react-native-simple-toast Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-simple-toast/releases)。对于未发布到npm的旧版本，请参考[安装指南](/tgz-usage.md)安装tgz包。


|三方库名称| 三方库版本 | 发布信息 | 支持RN版本 |Autolink|编译API版本|社区基线版本|npm地址|
|-------|-------|-----| ---------- |---------- |---------- |---------- |---------- |
|@react-native-ohos/react-native-simple-toast | ~3.4.0 | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-simple-toast/releases)               | 0.77/0.82       |否|API12+|3.3.2 |[Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-simple-toast)|
|@react-native-oh-tpl/react-native-simple-toast| ~3.3.1 | [Github Releases](https://github.com/react-native-oh-library/react-native-simple-toast/releases)               | 0.72       |否|API12+|3.3.1 |[Npm Address](https://www.npmjs.com/package/@react-native-oh-library/react-native-simple-toast)|

## 1. 安装与使用

进入到工程目录并输入以下命令：

<!-- tabs:start -->

#### **npm**

```bash
# 0.72
npm install @react-native-oh-tpl/react-native-simple-toast

# 0.77/0.82
npm install @react-native-ohos/react-native-simple-toast
```

#### **yarn**

```bash
# 0.72
yarn add @react-native-oh-tpl/react-native-simple-toast

# 0.77/0.82
yarn add @react-native-ohos/react-native-simple-toast
```

<!-- tabs:end -->

下面的代码展示了这个库的基本使用场景：

>[!WARNING] 使用时 import 的库名不变。

```js
import * as React from 'react';
import { ScrollView, Button } from 'react-native';
import Toast from 'react-native-simple-toast';

function SimpleToastDemo() {
  return (
    <ScrollView>
      <Button
        title={'show SHORT'}
        onPress={() => {
          Toast.show('This is a SHORT toast.', Toast.SHORT);
        }}
      />
      <Button
        title={'show LONG'}
        onPress={() => {
          Toast.show('This is a LONG toast.', Toast.LONG);
        }}
      />
    </ScrollView>
  );
}

export default SimpleToastDemo;
```
## 2. 约束与限制

### 2.1. 兼容性
要使用此库，需要使用正确的 React-Native 和 RNOH 版本。另外，还需要使用配套的 DevEco Studio 和 手机ROM。

1. RNOH：0.72.23; SDK：HarmonyOS NEXT Developer Beta1; IDE：DevEco Studio 5.0.3.200; ROM：3.0.0.19
2. RNOH：0.72.96; SDK：HarmonyOS 5.1.1 Release SDK; IDE：DevEco Studio 5.1.1.840; ROM：6.0.0;
3. RNOH：0.77.18; SDK：HarmonyOS 5.1.1 Release SDK; IDE：DevEco Studio 5.1.1.840; ROM：6.0.0;
4. RNOH: 0.82.1; SDK: HarmonyOS 6.0.1 Release SDK; IDE: DevEco Studio 6.0.1 Release; ROM:6.0.0.328 SP26


## 3. API

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。


| Name                   | Description               | Required | Platform | HarmonyOS Support |
| ---------------------- |---------------------------| -------- |----------|-------------------|
| show(message, duration, options)        | 展示轻提示 (仅支持`message` 和 `duration` 参数，不支持`options`参数)                        | No       | All      | partially         |
| showWithGravity(message, duration, gravity, options)   | 可设置为顶部、底部和居中位置的轻提示 (仅支持`message` 和 `duration` 参数，不支持`gravity`和`options`参数) | No       | All      | partially                |
| showWithGravityAndOffset(message,duration,gravity,xOffset,yOffset,options) | 可设置x轴和y轴偏移的轻提示 (仅支持`message` 和 `duration` 参数，不支持`gravity`、`xOffset`、`yOffset`以及`options`参数)           | No       | All      | partially                |

### 3.1 options

| Name                | Description     | Type       | Required  | HarmonyOS Support |
| ------------------- | ---------------- | ---------- |  -------- | ----------------- |
| backgroundColor     | toast 背景颜色 | ColorValue | No       | no   |
| textColor           | toast 文字颜色 | ColorValue | No       | no   |
| tapToDismissEnabled | 是否允许点击 toast 使其消失  | boolean    | No       | no  |

## 4. 属性

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

| Name   | Description          | Type   | Required | HarmonyOS Support |
| ------ | -------------------- | ------ | -------- | ----------------- |
| LONG   | toast显示时间:LONG   | number | /        | yes               |
| SHORT  | toast显示时间：SHORT | number | /        | yes               |
| TOP    | toast显示位置:TOP    | number | /        | no                |
| BOTTOM | toast显示位置:BOTTOM | number | /        | no                |
| CENTER | toast显示位置:CENTER | number | /        | no                |

## 5. 遗留问题

- [ ]  HarmonyOS toast不支持修改字体，背景色等样式[issue#3](https://github.com/react-native-oh-library/react-native-simple-toast/issues/3)
- [ ]  HarmonyOS rn框架toast组件不支持设置位置及偏移[issue#2](https://github.com/react-native-oh-library/react-native-simple-toast/issues/2)
- [ ]  HarmonyOS rn框架toast组件不支持设置文字颜色和点击弹窗关闭弹窗[issue#6](https://gitcode.com/openharmony-sig/rntpc_react-native-simple-toast/issues/6)

## 6. 其他

## 7. 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/vonovak/react-native-simple-toast/blob/master/LICENSE) ，请自由地享受和参与开源。