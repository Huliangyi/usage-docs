> Template version: v0.2.2

<p align="center">
  <h1 align="center"> <code>react-native-simple-toast</code></h1>
</p>
<p align="center">
    <a href="https://github.com/vonovak/react-native-simple-toast">
        <img src="https://img.shields.io/badge/platforms-android%20|%20ios%20|%20harmony%20-lightgrey.svg" alt="Supported platforms" />
    </a>
    <a href="https://github.com/vonovak/react-native-simple-toast/blob/master/LICENSE">
        <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License" />
    </a>
</p>

> [!TIP] [Github address](https://github.com/react-native-oh-library/react-native-simple-toast)

The repository for this third-party library has been migrated to Gitcode, and it now supports direct download from npm. The new package name is: `@react-native-ohos/react-native-simple-toast`. The specific version relationships are as follows:

| Version                        | Package Name       | Repository          |  Release            |Supported RN Version  |
| ------------------------------ | ----------------   | ------------------- | ------------------- | -------------------- |
| 3.3.1  | @react-native-oh-tpl/react-native-simple-toast | [Github](https://github.com/react-native-oh-library/react-native-simple-toast) | [Github Releases](https://github.com/react-native-oh-library/react-native-simple-toast/releases) | 0.72 |
| 3.4.0 | @react-native-ohos/react-native-simple-toast   | [GitCode](https://gitcode.com/openharmony-sig/rntpc_react-native-simple-toast) | [GitCode Releases]() | 0.77/0.82 |

## Installation and Usage

For older versions that are not published to npm, please refer to the [installation guide](/tgz-usage-en.md) to install the tgz package.

Go to the project directory and execute the following instruction:

<!-- tabs:start -->

#### **npm**

```bash
# V3.3.1
npm install @react-native-oh-tpl/react-native-simple-toast

# V3.4.0
npm install @react-native-ohos/react-native-simple-toast
```

#### **yarn**

```bash
# V3.3.1
yarn add @react-native-oh-tpl/react-native-simple-toast

# V3.4.0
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
## Constraints

### Compatibility

To use this repository, you need to use the correct React-Native and RNOH versions. In addition, you need to use DevEco Studio and the ROM on your phone.

This document is verified based on the following versions:
1. RNOH:0.72.23; SDK:HarmonyOS NEXT Developer Beta1; IDE:DevEco Studio 5.0.3.200; ROM:3.0.0.19
2. RNOH:0.77.18; SDK:HarmonyOS 5.1.1 Release SDK; IDE:DevEco Studio 5.1.1.840; ROM:6.0.0;
3. RNOH:0.72.96; SDK:HarmonyOS 5.1.1 Release SDK; IDE:DevEco Studio 5.1.1.840; ROM:6.0.0;
4. RNOH: 0.82.1; SDK: HarmonyOS 6.0.1 Release SDK; IDE: DevEco Studio 6.0.1 Release; ROM:6.0.0.328 SP26

## API

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.


| Name                                                         | Description                                                 | Required | Platform | HarmonyOS Support |
| ------------------------------------------------------------ | ----------------------------------------------------------- | -------- | -------- | ----------------- |
| show(message, duration, options)                             | show toast                                                  | No       | All      | partially         |
| showWithGravity(message, duration, gravity, options)         | Toast that can be set to top, bottom, and center positions. | No       | All      | No                |
| showWithGravityAndOffset(message,duration,gravity,xOffset,yOffset,options,); | Toast that can be set with x-axis and y-axis offsets.       | No       | All      | No                |


## Properties 

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

| Name | Description      | Type             | Required |   HarmonyOS Support  |
| ---- |------------------|------------------| -------- |  ------------------ |
|LONG  | Toast Display Duration: LONG | number           | / | yes|
|SHORT | Toast Display Duration: SHORT | number | / | yes|
|TOP | Toast Display Position:TOP | number | / | no|
|BOTTOM | Toast Display Position: BOTTOM | number | / | no|
|CENTER | Toast Display Position: CENTER | number | / | no|

## Known Issues
- [ ]  Does not support modifying font, background color in HarmonyOS [issue#3](https://github.com/react-native-oh-library/react-native-simple-toast/issues/3)
- [ ]  The Toast component in the RNOH framework does not support setting position or offset. [issue#2](https://github.com/react-native-oh-library/react-native-simple-toast/issues/2)
- [ ]  The Toast component in the RNOH framework does not support setting text color or tap-to-dismiss. [issue#6](https://gitcode.com/openharmony-sig/rntpc_react-native-simple-toast/issues/6)

## Others

## License

This project is licensed under [The MIT License (MIT)](https://github.com/vonovak/react-native-simple-toast/blob/master/LICENSE).