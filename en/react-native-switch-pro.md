> Template version: v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-switch-pro</code> </h1>
</p>
<p align="center">
    <a href="https://github.com/poberwong/react-native-switch-pro">
        <img src="https://img.shields.io/badge/platforms-android%20|%20ios%20|%20harmony%20-lightgrey.svg" alt="Supported platforms" />
    </a>
    <a href="https://github.com/poberwong/react-native-switch-pro/blob/master/LICENSE">
        <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License" /> 
    </a>
</p>

This project is based on [react-native-switch-pro](https://github.com/poberwong/react-native-switch-pro) 

Please go to the Releases release address of the third-party library to view the supporting version information: [@react-native-ohos/react-native-switch-pro Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-switch-pro/releases). For older versions that are not published to npm, install the tgz package by referring to the [Installation Guide](/tgz-usage-en.md).

| Name | Version   | Release Information                                                                         | Supported RN Version | Supported Autolink | Compile API Version | Community Baseline Version | npm Address                      
| ------------ |--------|---------------------------------------------------------------------------------------------|----------------------|--------------------|---------|--------|----------------------------------|
|@react-native-ohos/react-native-switch-pro| ~1.1.0 | [GitCode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-switch-pro/releases) | 0.77/0.82                | No    | API12+  | 1.0.5  | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-switch-pro)|
|@react-native-oh-tpl/react-native-switch-pro| ~1.0.5  | [Github Releases](https://github.com/react-native-oh-library/react-native-switch-pro/releases) | 0.72      | No     | API12+  | 1.0.5  | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-switch-pro) |

## 1. Installation and Usage
Go to the project directory and execute the following instruction:

<!-- tabs:start -->

#### **npm**

```bash
#0.72
npm install @react-native-oh-tpl/react-native-switch-pro

#0.77/0.82
npm install @react-native-ohos/react-native-switch-pro
```

#### **yarn**

```bash
#0.72
yarn add @react-native-oh-tpl/react-native-switch-pro

#0.77/0.82
yarn add @react-native-ohos/react-native-switch-pro
```

<!-- tabs:end -->

The following code shows the basic use scenario of the repository:

> [!WARNING] The name of the imported repository remains unchanged.

```js
import Switch from 'react-native-switch-pro'
...
  render() {
    return (
      <View style={styles.container}>
        <Switch onSyncPress={value => {...}}/>
      </View>
    )
  }
...

```
## 2. Link

|  | Is supported autolink  | Supported RN Version |
| ------- | --------------  | ---------- |
| ~1.1.0 | No               | 0.77/0.82  |
| ~1.0.5 | No               | 0.72       |

## 3. Constraints

### 3.1. Compatibility

This document is verified based on the following versions:

1. RNOH: 0.72.23; SDK: HarmonyOS NEXT Developer Beta1; IDE: DevEco Studio: 5.0.3.27; ROM: 3.0.0.19;
2. RNOH: 0.72.38; SDK: HarmonyOS-5.0.0(API12); ROM: 5.0.0.107;
3. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio  6.0.0.868; ROM: 6.0.0.112;
4. RNOH: 0.82.7; SDK: HarmonyOS 6.0.1 Release SDK; IDE: DevEco Studio 6.0.1 Release; ROM:6.1.0.117;

## 4. Properties

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

| Name | Description | Type | Required | Platform | HarmonyOS Support  |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| width| width of switch  | number  | no | Android/IOS      | yes              |
| height  | height of switch         | number  | no | Android/IOS      | yes                |
| value  | state of switch which can be used to bidirectional binding | bool  | no | Android/IOS      | yes |
| disabled  | whether switch is clickable | bool  | no | Android/IOS      | yes |
| circleColorActive  | color for circle handler of switch when it is on | string  | no | Android/IOS      | yes |
| circleColorInactive  | color for circle handler of switch when it is off | string  | no | Android/IOS      | yes |
| style  | styles that will be applied for switch container | style  | no | Android/IOS      | yes |
| circleStyle  | styles that will be applied for the circle | style  | no | Android/IOS      | yes |
| backgroundActive  | color of switch when it is on | string  | no | Android/IOS      | yes |
| backgroundInactive  | color of switch when it is of | string  | no | Android/IOS      | yes |
| onSyncPress  | callback when switch is clicked | func  | no | Android/IOS      | yes |
| onAsyncPress | has a callback with result of async | func  | no | Android/IOS      | yes | 


## 5. Note
* You'd better not use onSyncPress and onAsyncPress together, otherwise only onSyncPress will be called.

* value is used with two-way binding, which can be redux, state, etc.
	In onAsyncPress, you should write like this (with state):

	```javascript
	<Switch
	  value={this.state.value}
	  onAsyncPress={(callback) => {
	    callback(false or true, value => this.setState({value}))
     }}
	/>
	```
	`value => this.setState({value})` will be invoked only when result is true.

## 6. Known Issues

## 7. Others

## 8. License

This project is licensed under [The MIT License (MIT)](https://github.com/poberwong/react-native-switch-pro/blob/master/LICENSE).