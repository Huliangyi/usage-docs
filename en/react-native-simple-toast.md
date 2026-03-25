Template Version: v0.4.0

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

This project is based on [react-native-simple-toast](https://github.com/vonovak/react-native-simple-toast) .

Please go to the Releases release address of the third-party library to view the supporting version information: [@react-native-ohos/react-native-simple-toast Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-simple-toast/releases). For older versions that are not published to npm, install the tgz package by referring to the [Installation Guide](/tgz-usage-en.md).

|Name| Version | Release Information | Supported RN Version |Supported Autolink|Compile API Version|Community Baseline Version|npm Address|
|-------|-------|-----| ---------- |---------- |---------- |---------- |---------- |
|@react-native-ohos/react-native-simple-toast | ~3.4.0 | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-simple-toast/releases)               | 0.77/0.82       |否|API12+|3.3.2 |[Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-simple-toast)|
|@react-native-oh-tpl/react-native-simple-toast| ~3.3.1 | [Github Releases](https://github.com/react-native-oh-library/react-native-simple-toast/releases)               | 0.72       |否|API12+|3.3.1 |[Npm Address](https://www.npmjs.com/package/@react-native-oh-library/react-native-simple-toast)|

## 1. Installation and Usage

Go to the project directory and execute the following instruction:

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

The following code shows the basic use scenario of the repository:

>[!WARNING] The name of the imported repository remains unchanged.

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
## 2. Constraints

### 2.1. Compatibility

To use this repository, you need to use the correct React-Native and RNOH versions. In addition, you need to use DevEco Studio and the ROM on your phone.

This document is verified based on the following versions:
1. RNOH:0.72.23; SDK:HarmonyOS NEXT Developer Beta1; IDE:DevEco Studio 5.0.3.200; ROM:3.0.0.19
2. RNOH:0.77.18; SDK:HarmonyOS 5.1.1 Release SDK; IDE:DevEco Studio 5.1.1.840; ROM:6.0.0;
3. RNOH:0.72.96; SDK:HarmonyOS 5.1.1 Release SDK; IDE:DevEco Studio 5.1.1.840; ROM:6.0.0;
4. RNOH: 0.82.1; SDK: HarmonyOS 6.0.1 Release SDK; IDE: DevEco Studio 6.0.1 Release; ROM:6.0.0.328 SP26

## 3. API

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.


| Name                                                         | Description                                                 | Required | Platform | HarmonyOS Support |
| ------------------------------------------------------------ | ----------------------------------------------------------- | -------- | -------- | ----------------- |
| show(message, duration, options)                             | show toast (only supports the `message` and `duration` parameters, does not support the `options` parameter) | No       | All      | partially         |
| showWithGravity(message, duration, gravity, options)         | Toast that can be set to top, bottom, and center positions (only supports the `message` and `duration` parameters, does not support the `gravity` and `options` parameters) | No       | All      | partially                |
| showWithGravityAndOffset(message,duration,gravity,xOffset,yOffset,options) | Toast that can be set with x-axis and y-axis offsets (only supports the `message` and `duration` parameters, does not support the `gravity`, `xOffset`, `yOffset` and `options` parameters) | No       | All      | partially                |

### 3.1 options

| Name                | Description     | Type       | Required  | HarmonyOS Support |
| ------------------- | ---------------- | ---------- |  -------- | ----------------- |
| backgroundColor     | toast background color | ColorValue | No       | no   |
| textColor           | toast text color | ColorValue | No       | no   |
| tapToDismissEnabled | whether to allow dismissing toast by tapping | boolean    | No       | no  |

## 4. Properties 

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

| Name | Description      | Type             | Required |   HarmonyOS Support  |
| ---- |------------------|------------------| -------- |  ------------------ |
|LONG  | Toast Display Duration: LONG | number           | / | yes|
|SHORT | Toast Display Duration: SHORT | number | / | yes|
|TOP | Toast Display Position:TOP | number | / | no|
|BOTTOM | Toast Display Position: BOTTOM | number | / | no|
|CENTER | Toast Display Position: CENTER | number | / | no|

## 5. Known Issues
- [ ]  Does not support modifying font, background color in HarmonyOS [issue#3](https://github.com/react-native-oh-library/react-native-simple-toast/issues/3)
- [ ]  The Toast component in the RNOH framework does not support setting position or offset. [issue#2](https://github.com/react-native-oh-library/react-native-simple-toast/issues/2)
- [ ]  The Toast component in the RNOH framework does not support setting text color or tap-to-dismiss. [issue#6](https://gitcode.com/openharmony-sig/rntpc_react-native-simple-toast/issues/6)

## 6. Others

## 7. License

This project is licensed under [The MIT License (MIT)](https://github.com/vonovak/react-native-simple-toast/blob/master/LICENSE).