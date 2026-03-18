> Template version:：v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-view-overflow</code> </h1>
</p>

This project is based on [react-native-view-overflow](https://github.com/entria/react-native-view-overflow)。

This third-party library has been migrated to Gitcode and is now available for direct download from npm, the new package name is:`@react-native-ohos/react-native-view-overflow`

The version correspondence details are as follows：

| Name | Version | Release Information | Supported RN Version | Supported Autolink | Compile API Version | Community Baseline Version | npm Address     |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-view-overflow | 0.1.0 | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-view-overflow/releases) | 0.77/0.82 | no | API12+ | 0.0.5| [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-view-overflow) |
| @react-native-oh-tpl/react-native-view-overflow | 0.0.5 | [Github Releases(deprecated)](https://github.com/react-native-oh-library/react-native-view-overflow/releases) | 0.72 | no | API12+ | 0.0.5 | [Npm Address](hhttps://www.npmjs.com/package/@react-native-oh-tpl/react-native-view-overflow) |


## 1. Installation and Usage

Go to the project directory and execute the following instruction:

<!-- tabs:start -->

#### **npm**

```bash
# 0.72
npm install @react-native-oh-tpl/react-native-view-overflow

# 0.77/0.82
npm install @react-native-ohos/react-native-view-overflow
```

#### **yarn**

```bash
# 0.72
yarn add @react-native-oh-tpl/react-native-view-overflow

# 0.77/0.82
yarn add @react-native-ohos/react-native-view-overflow
```

<!-- tabs:end -->

The following code shows the basic use scenario of the repository:

> [!WARNING] The name of the imported repository remains unchanged.

```js
import React from 'react';
import {View} from 'react-native';

import ViewOverflow from 'react-native-view-overflow';

export function ViewOverflowDemo() {
  return (
  <View style={{height: '100%', backgroundColor: 'white', padding: 10}}>

    <View style={{width: 200, height: 100, backgroundColor: 'red'}}>
      <ViewOverflow style={{width: 100, height: 50, backgroundColor: 'blue'}}>
          <ViewOverflow style={{width: 50, height: 25, backgroundColor: 'skyblue', left: 60, top: 30}}>
            <View style={{backgroundColor: 'yellow', height: '100%', left: 20, top: 10}} />
          </ViewOverflow>
      </ViewOverflow>
    </View>

  </View>
  );
}
```

## 2. Constraints

### 2.1 Compatibility

This document is verified based on the following versions:

1. RNOH: 0.72.20; SDK: HarmonyOS NEXT Developer Beta1; IDE: DevEco Studio 5.0.3.200; ROM: 3.0.0.18;
2. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.868; ROM: 6.0.0.112;
3. RNOH: 0.82.1; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

## 3. Properties
[!TIP] This library can be used as a container component similar to the View component, allowing child controls to overflow and be displayed outside the parent layout. It can be used with public properties only and does not involve private properties or API methods.

## 4. Known Issues

## 5. Others

## 6. License

This project is licensed under [The MIT License (MIT)](https://github.com/entria/react-native-view-overflow/blob/master/LICENSE).
