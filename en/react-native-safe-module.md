> Template version: v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-safe-module</code> </h1>
</p>

This project is based on [react-native-safe-module](https://github.com/lelandrichardson/react-native-safe-module)。

This third-party library supports direct installation from npm, the new package name is: `@react-native-ohos/react-native-safe-module`, The version correspondence details are as follows:

| Name | Version | Release Information | Supported RN Version | Supported Autolink | Compile API Version | Community Baseline Version | npm Address |
| - | - | - | - | - | - | - | - |
| @react-native-ohos/react-native-safe-module | ~ 1.3.0    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-safe-module/releases) | 0.77.\*/0.82.\* | No | API12+ | 1.2.0 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-safe-module) | 
| @react-native-ohos/react-native-safe-module | ~ 1.2.1    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-safe-module/releases) | 0.72.* | No | API12+ | 1.2.0 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-safe-module) |
| @react-native-oh-tpl/react-native-safe-module | <= 1.2.0-0.0.1@deprecated    | [Github Releases(deprecated)](https://github.com/react-native-oh-library/react-native-safe-module/releases) | 0.72.* | No | API12+ | 1.2.0 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-safe-module) |

## 1. Installation and Usage

Run the following command in your project directory:

<!-- tabs:start -->

#### **npm**

```bash
npm install @react-native-ohos/react-native-safe-module
```

#### **yarn**

```bash
yarn add @react-native-ohos/react-native-safe-module
```

<!-- tabs:end -->

The following code shows the basic use scenario of the repository:

> [!WARNING] The name of the imported repository remains unchanged.

```js
import React from 'react';
import { View } from 'react-native';
import SafeModule from 'react-native-safe-module';

const App = () => {
  const NativeLottieView = SafeModule.component({
    viewName: 'LottieAnimationView',
    mockComponent: View,
  });
  return (
    <View style={{ flex: 1, justifyContent: 'center', alignItems: 'center' }}>
      <NativeLottieView
        style={{backgroundColor: 'red', width: 100, height: 100}}
      />
    </View>
  );
};

export default App;
```

## 2. Constraints

### 2.1. Compatibility

Verified in the following versions:

1. RNOH: 0.72.96; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
2. RNOH: 0.72.33; SDK: HarmonyOS NEXT B1; IDE: DevEco Studio: 5.0.3.900; ROM: Next.0.0.71;
3. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
4. RNOH: 0.82.22; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.878; ROM: 6.0.0.130;

## 3. Properties

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.


Name | Description | Type | Required | Platform | HarmonyOS   Support
-- | -- | -- | -- | -- | --
SafeModule.create(options) | create Module | Object | Yes | iOS/Android | Yes 

**options**：SafeModule.create(options)  Parameters

| Name                                                      | Description                                                                                                         | Type     | Required | Platform | HarmonyOS Support |
| --------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- | -------- | -------- | -------- | ----------------- |
| options.moduleName                                             |  The name, or array of names, to look for the module at on the NativeModules namespace.                                                                                      | string/Array<string> | Yes       | iOS/Android      | Yes               |
| options.mock                                              | The mock implementation of the native module.                                        | mixed | Yes       | iOS/Android      | Yes               |
| options.getVersion                                | A function that returns the version of the native module. Only needed if you are specifying overrides and not exporting a VERSION property on your native module. Defaults to x => x.VERSION.                                                                                                  | (module) => string/number | No       | iOS/Android      | Yes                |
| options.overrides                                 | A map of version numbers to overridden implementations of the corresponding property/method. If an overridden property or method is a function, it will be called during SafeModule.create(...) with two arguments, the original value of that property on the original module, and the original module itself. The return value of this function will be put on the return value of SafeModule.create(...).                                                                                                  | [version: string]: mixed   | No       | iOS/Android      | Yes               |
| options.isEventEmitter                              |  A flag indicating that the native module is expected to be an EventEmitter. Puts the EventEmitter instance on the emitter property of the resulting module. Defaults to false.                                                                                                  | bool   | No       | iOS/Android      | Yes                |

## 4. Known Issues

## 5. Others

## 6. License

This project is licensed under [MIT License](https://github.com/lelandrichardson/react-native-safe-module/blob/master/LICENSE).