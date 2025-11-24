> Template version: v0.2.2

<p align="center">
  <h1 align="center"> <code>react-native-touch-id</code> </h1>
</p>
<p align="center">
    <a href="https://github.com/naoufal/react-native-touch-id">
        <img src="https://img.shields.io/badge/platforms-android%20|%20ios%20|%20harmony%20-lightgrey.svg" alt="Supported platforms" />
    </a>
    <a href="https://github.com/naoufal/react-native-touch-id?tab=readme-ov-file#license">
        <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License" />
    </a>
</p>

> [!TIP] [GitHub address](https://github.com/react-native-oh-library/react-native-touch-id)

This third-party library has been migrated to Gitcode and is now available for direct download from npm, the new package name is: `@react-native-ohos/react-native-touch-id`, After introducing the new version of the third-party library, The version correspondence details are as follows:

| Version               | Package Name                                     | Repository                                                                               | Release                                                                                                    |
| --------------------- | ------------------------------------------------ | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| <= 4.4.1-0.0.3 | @react-native-oh-tpl/react-native-touch-id | [Github(deprecated)](https://github.com/react-native-oh-library/react-native-touch-id) | [Github Releases(deprecated)](https://github.com/react-native-oh-library/react-native-touch-id/releases) |
| >= 4.4.2  | @react-native-ohos/react-native-touch-id   | [GitCode](https://gitcode.com/openharmony-sig/rntpc_react-native-touch-id)             | [GitCode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-touch-id/releases)             |

## Installation and Usage

Find the matching version information in the release address of a third-party library：[@react-native-ohos/react-native-touch-id Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-touch-id/releases).For older versions that are not published to npm, please refer to the [installation guide](/en/tgz-usage-en.md) to install the tgz package.


Go to the project directory and execute the following instruction:


<!-- tabs:start -->

#### **npm**

```bash
npm install @react-native-ohos/react-native-touch-id
```

#### **yarn**

```bash
yarn add @react-native-ohos/react-native-touch-id
```

<!-- tabs:end -->

The following code shows the basic use scenario of the repository:

> [!WARNING] The name of the imported repository remains unchanged.

```js
import React, { Component, useState } from 'react';
import { Alert, View, Button, Text } from 'react-native';
import TouchID from 'react-native-touch-id';

const App = () => {
  const [result, setResult] = useState<string>('')
  return (
     <View>
      <Text style={{ height: 40, backgroundColor: 'white', textAlign: 'center' }}>{result}</Text>
      <Button title='check whether you have fingerprint permission'
        onPress={() => {
          TouchID.isSupported({ unifiedErrors: false }).then((res: any) => {
            setResult(res)
          }).catch((err: any) => {
            setResult(err.message)
          })
        }}
      ></Button>
      <Button title='check fingerprint'
        onPress={() => {
          TouchID.authenticate().then((res: boolean) => {
            setResult('Authentication successful')
          }).catch((err: any) => {
            setResult(err.message)
          })
        }}
      ></Button>
    </View>
  )
};

export default App;

```
## Use Codegen

Version >= @react-native-ohos/react-native-touch-id@4.4.2, compatible with codegen-lib for generating bridge code.

If this repository has been adapted to `Codegen`, generate the bridge code of the third-party library by using the `Codegen`. For details, see [Codegen Usage Guide](/en/codegen.md).

## Link

Version >= @react-native-ohos/react-native-touch-id@4.4.2 now supports Autolink without requiring manual configuration, currently only supports 72 frameworks. Autolink Framework Guide Documentation: https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

Version <= @react-native-oh-tpl/react-native-touch-id@4.4.1-0.0.3 does not support AutoLink. Therefore, you need to manually configure the linking.

Open the `harmony` directory of the HarmonyOS project in DevEco Studio.

### 1.Open `entry/oh-package.json5` file and add the following dependencies:

```json
{
  ...
  "overrides": {
    "@rnoh/react-native-openharmony" : "./react_native_openharmony"
  }
}
```

### 2. Introducing Native Code

Currently, two methods are available:

 

Method 1 (recommended): Use the HAR file.

> [!TIP] The HAR file is stored in the `harmony` directory in the installation path of the third-party library.

Open `entry/oh-package.json5` file and add the following dependencies:

```json
"dependencies": {
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony",
    "@react-native-ohos/react-native-touch-id": "file:../../node_modules/@react-native-ohos/react-native-touch-id/harmony/touch_id.har"
  }
```

Click the `sync` button in the upper right corner.

Alternatively, run the following instruction on the terminal:

```bash
cd entry
ohpm install
```

Method 2: Directly link to the source code.

> [!TIP] For details, see [Directly Linking Source Code](/en/link-source-code.md).


### 3. Introducing TouchIdPackage to ArkTS

Open the `entry/src/main/ets/RNPackagesFactory.ts` file and add the following code:

```diff
  ...
+ import { TouchIdPackage } from "@react-native-ohos/react-native-touch-id/ts";

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
    new SamplePackage(ctx),
+   new TouchIdPackage(ctx)
  ];
}
```

### 4. Running

Click the `sync` button in the upper right corner.

Alternatively, run the following instruction on the terminal:

```bash
cd entry
ohpm install
```

Then build and run the code.

## Constraints

### Compatibility


To use this repository, you need to use the correct React-Native and RNOH versions. In addition, you need to use DevEco Studio and the ROM on your phone.

Check the release version information in the release address of the third-party library: 

| Version               | Package Name                                     | Repository                                                                               | Release                                                                                                    |
| --------------------- | ------------------------------------------------ | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| <= 4.4.1-0.0.3 | @react-native-oh-tpl/react-native-touch-id | [Github(deprecated)](https://github.com/react-native-oh-library/react-native-touch-id) | [Github Releases(deprecated)](https://github.com/react-native-oh-library/react-native-touch-id/releases) |
| >= 4.4.2  | @react-native-ohos/react-native-touch-id   | [GitCode](https://gitcode.com/openharmony-sig/rntpc_react-native-touch-id)             | [GitCode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-touch-id/releases)             |

This document is verified based on the following versions:
1. RNOH：0.72.96; SDK：HarmonyOS 5.1.1 Release SDK; IDE：DevEco Studio 5.1.1.840; ROM：6.0.0;
2. RNOH：0.77.18; SDK：HarmonyOS 5.1.1 Release SDK; IDE：DevEco Studio 5.1.1.840; ROM：6.0.0;

### Permission Requirements

(Enter the related permission configuration.)

Add the following permissions to their respective files:

In your `module.json5`

```
 "requestPermissions": [
      {
        "name": "ohos.permission.ACCESS_BIOMETRIC"
      }
    ]
```

## API

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

| Name | Description | Type | Required | Platform | HarmonyOS Support  |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| isSupported  | Whether touchid is supported | function  | yes | ios/andriod      | yes |
| authenticate  | Verify touchid | function  | yes | ios/andriod      | yes |

## API Parameters Introduction
### authenticate(reason?: string, config?: AuthenticateConfig);
* **reason**: A string providing a clear reason for requesting authentication
* **config**: A configuration object for more detailed dialog settings
  * **AuthenticateConfig**:
	| Name | Description | Type | Required | Platform | HarmonyOS Support  |
	| ---- | ----------- | ---- | -------- | -------- | ------------------ |
	| title  | **Android only** - Title of the confirmation dialog | string  | no | ios/android      | yes |
	| imageColor  | **Android only** - Color of the fingerprint image | string  | no | ios/android      | no |
	| imageErrorColor  | **Android only** - Color of the fingerprint image after a failed attempt | string  | no | ios/android      | no |
	| sensorDescription  | **Android only** - Text displayed next to the fingerprint image | string  | no | ios/android      | no |
	| sensorErrorDescription  | **Android only** - Text displayed next to the fingerprint image after a failed attempt | string  | no | ios/android      | no |
	| cancelText  | **Android only** - Cancel button text | string  | no | ios/android      | yes |
	| fallbackLabel  | **iOS only** - By default shows "Show Password" label. If set to empty string, the label will be invisible | string  | no | ios/android      | no |
	| passcodeFallback  | **iOS only** - Defaults to false. If set to true, will allow fallback to passcode | boolean  | no | ios/android      | no |
### isSupported(config?: IsSupportedConfig): `Promise<BiometryType>`;
* **config** - Returns a `Promise` that rejects if TouchID is not supported. On iOS, resolves to a `biometryType` string with value `FaceID` or `TouchID`
 * **IsSupportedConfig**:
 	| Name | Description | Type | Required | Platform | HarmonyOS Support  |
	| ---- | ----------- | ---- | -------- | -------- | ------------------ |
    | unifiedErrors| Returns unified error messages | boolean | no | ios/android      | yes |

## Properties

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

### Errors

| Name | Description | Type | Required | Platform | HarmonyOS Support  |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| Touch ID Error  | Permission verification failed | string  | no | harmonry      | yes |
| Touch ID Error  | Incorrect parameters | string  | no | harmonry      | yes |
| Touch ID Error  | Authentication failed  | string  | no | harmonry  | yes |
| Touch ID Error  | The operation is canceled   | string  | no | harmonry  | yes |
| Touch ID Error  | The operation is time-out | string  | no | harmonry  | yes |
| Touch ID Error  | The authentication type is not supported   | string | no | harmonry  | yes |
| Touch ID Error  | The authentication trust level is not supported | string  | no | harmonry      | yes |
| Touch ID Error  | The authentication task is busy | string  | no | harmonry      | yes |
| Touch ID Error  | The authenticator is locked  | string  | no | harmonry  | yes |
| Touch ID Error  | General operation error   | string  | no | harmonry  | no |
| Touch ID Error  | The authentication type is not supported | string  | no | harmonry  | yes |
| Touch ID Error  | The type of credential has not been enrolled   | string | no | harmonry  | yes |
| Touch ID Error  | The authentication is canceled from widget's navigation button   | string | no | harmonry  | yes |
| Touch ID Error  | Indicates that current authentication failed because of PIN expired   | string | no | harmonry  | yes |

## Known Issues

- [ ] The config parameter is partially supported.[issue#13](https://github.com/react-native-oh-library/react-native-touch-id/issues/13)
## Others

## License

This project is licensed under [The MIT License (MIT)](https://github.com/naoufal/react-native-touch-id?tab=readme-ov-file#license).
