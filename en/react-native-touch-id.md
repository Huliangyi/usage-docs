> Template version: v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-touch-id</code> </h1>
</p>

This project is based on [react-native-touch-id](https://github.com/naoufal/react-native-touch-id).

The repository of this third-party library has been migrated to Gitcode, and it supports direct download from npm. The new package name is: @react-native-ohos/react-native-touch-id. The version mapping is as follows:

| Third-party Library Name | Third-party Library Version | Release Information     | Supported RN Version | Autolink | Compile API Version     | Community Baseline Version    | npm Address                |
| ------------ | ------------ | ------------------------------ | ------------- |----------|------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-touch-id |   ~ 4.6.0     | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-touch-id/releases) | 0.82.* | Yes      | API12+ | 4.4.1 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-touch-id) |
| @react-native-ohos/react-native-touch-id |   ~ 4.5.0     | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-touch-id/releases) | 0.77.* | No       | API12+ | 4.4.1 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-touch-id) |
| @react-native-ohos/react-native-touch-id | ~ 4.4.2   | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-touch-id/releases) | 0.72.* | Yes      | API12+ | 4.4.1 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-touch-id) |
| @react-native-oh-tpl/react-native-touch-id | <= 4.4.1-0.0.3@deprecated     | [Github Releases(deprecated)](https://github.com/react-native-oh-library/react-native-touch-id/releases) | 0.72.* | No       | API12+ | 4.4.1 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-touch-id) |


## 1. Installation and Usage

Go to the project directory and execute the following instruction:
<!-- tabs:start -->

#### **npm**

```bash
npm install @react-native-ohos/react-native-touch-id
```
If an error occurs during compilation indicating that the source library needs to be imported, you can run the following command

```bash
npm install --force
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
      <Button title='check whether you have FaceID permission'
        onPress={() => {
          TouchID.isSupported({ unifiedErrors: false, useFaceID: true }).then((res: any) => {
            setResult(res);
          }).catch((err: any) => {
            setResult(err.message);
          });
        }}
      ></Button>
      <Button title='check FaceID'
        onPress={() => {
          TouchID.authenticate(undefined, { useFaceID: true }).then(() => {
            setResult('Authentication successful')
          }).catch((err: any) => {
            setResult(err.message);
          });
        }}
      ></Button>
    </View>
  )
};

export default App;

```

## 2. Link

|                           | is supporte autolink  | Supported RN Version |
|---------------------------|-----------------------|----------------------|
| ~4.6.0                    |  Yes                   | 0.82                 |
| ~4.5.0                    |  No                   | 0.77                 |
| ~4.4.2                    |  Yes                  | 0.72                 |
| <= 4.4.1-0.0.3@deprecated |  No                   | 0.72                 |

Using AutoLink need to be configured according to this document, Autolink Framework Guide Documentation: https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

If the version you use supports Autolink and the project has been connected to Autolink, skip the ManualLink configuration.
<details>
  <summary>ManualLink: this step is a guide to manually configure native dependencies.</summary>

First, use DevEco Studio to open the HarmonyOS project `harmony` in the project directory.

### 2.1.Open `entry/oh-package.json5` file and add the following dependencies:

```json
{
  ...
  "overrides": {
    "@rnoh/react-native-openharmony" : "./react_native_openharmony"
  }
}
```

### 2.2. Introducing Native Code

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

> [!TIP] For details, see [Directly Linking Source Code](/link-source-code.md).

### 2.3. Configuring CMakeLists and Introducing TouchIdPackage

> If you are using version <= 4.4.1-0.0.3, please skip this chapter.

Open `entry/src/main/cpp/CMakeLists.txt` and add the following code:

```diff
project(rnapp)
cmake_minimum_required(VERSION 3.4.1)
set(CMAKE_SKIP_BUILD_RPATH TRUE)
set(RNOH_APP_DIR "${CMAKE_CURRENT_SOURCE_DIR}")
set(NODE_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../../../node_modules")
+ set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")
set(RNOH_CPP_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../../../../../../react-native-harmony/harmony/cpp")
set(LOG_VERBOSITY_LEVEL 1)
set(CMAKE_ASM_FLAGS "-Wno-error=unused-command-line-argument -Qunused-arguments")
set(CMAKE_CXX_FLAGS "-fstack-protector-strong -Wl,-z,relro,-z,now,-z,noexecstack -s -fPIE -pie")
set(WITH_HITRACE_SYSTRACE 1) # for other CMakeLists.txt files to use
add_compile_definitions(WITH_HITRACE_SYSTRACE)

add_subdirectory("${RNOH_CPP_DIR}" ./rn)

# RNOH_BEGIN: manual_package_linking_1
add_subdirectory("../../../../sample_package/src/main/cpp" ./sample-package)
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-touch-id/src/main/cpp" ./touch_id)
# RNOH_END: manual_package_linking_1

file(GLOB GENERATED_CPP_FILES "./generated/*.cpp")

add_library(rnoh_app SHARED
    ${GENERATED_CPP_FILES}
    "./PackageProvider.cpp"
    "${RNOH_CPP_DIR}/RNOHAppNapiBridge.cpp"
)
target_link_libraries(rnoh_app PUBLIC rnoh)

# RNOH_BEGIN: manual_package_linking_2
target_link_libraries(rnoh_app PUBLIC rnoh_sample_package)
+ target_link_libraries(rnoh_app PUBLIC rnoh_touch_id)
# RNOH_END: manual_package_linking_2
```

Open `entry/src/main/cpp/PackageProvider.cpp` and add the following code:

```diff
#include "RNOH/PackageProvider.h"
#include "generated/RNOHGeneratedPackage.h"
#include "SamplePackage.h"
+ #include "TouchIdPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
      std::make_shared<RNOHGeneratedPackage>(ctx),
      std::make_shared<SamplePackage>(ctx),
+     std::make_shared<TouchIdPackage>(ctx)
    };
}
```

### 2.4. Introducing TouchIdPackage to ArkTS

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
</details>

###  2.5. Running

Click the `sync` button in the upper right corner.

Alternatively, run the following instruction on the terminal:

```bash
cd entry
ohpm install
```

Then build and run the code.

## 3. Constraints

### 3.1. Compatibility


To use this repository, you need to use the correct React-Native and RNOH versions. In addition, you need to use DevEco Studio and the ROM on your phone.

Verified in the following versions.

1. RNOH: 0.72.96; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
2. RNOH: 0.72.33; SDK: HarmonyOS NEXT B1; IDE: DevEco Studio: 5.0.3.900; ROM: Next.0.0.71;
3. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
4. RNOH: 0.82.1; SDK: HarmonyOS 6.0.1 Release SDK; IDE: DevEco Studio 6.0.1 Release; ROM:6.0.0.120;

### 3.2. API requirements

> [!TIP] All versions of the current third-party libraries have implemented version isolation, supporting compilation in `API12+` projects and execution on `API12+` ROMs.

> [!TIP] The following features depend on specific API versions. Compiling the project with an API version lower than specified or running the ROM with an API version lower than specified may result in limited functionality.

1. v4.5.0(0.77), v4.6.2(0.82)  version start to use [UserAuthInstance.on('authTip')](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-useriam-userauth#onauthtip20)interface to return intermediate authentication results. such as
   tipCode = 1 means Authentication failed equal 12500001，tipCode = 7 means authenticator locked equal 12500009
   This API requires compilation in a project that supports `API12+` and must run on a ROM that supports `API20+` to take effect.

### 3.3. Permission Requirements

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

## 4. API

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
    | unifiedErrors| Returns unified error messages | boolean | no | ios/android      | yes |
    | useFaceID | Whether to use faceID. Default is false, fingerprint will be used. If set to true, faceID will be used. | boolean | no | no      | yes |
### isSupported(config?: IsSupportedConfig): `Promise<BiometryType>`;
* **config** - Returns a `Promise` that rejects if TouchID is not supported. On iOS, resolves to a `biometryType` string with value `FaceID` or `TouchID`
 * **IsSupportedConfig**:
 	| Name | Description | Type | Required | Platform | HarmonyOS Support  |
	| ---- | ----------- | ---- | -------- | -------- | ------------------ |
    | unifiedErrors| Returns unified error messages | boolean | no | ios/android      | yes |
    | useFaceID | Whether to use faceID. Default is false, fingerprint will be used. If set to true, faceID will be used. | boolean | no | no      | yes |
## 5. Properties

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

### Errors

| Name | Description | Type | Required | Platform | HarmonyOS Support  |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| 201  | Permission verification failed | string  | no | harmonry      | yes |
| 401  | Incorrect parameters | string  | no | harmonry      | no |
| 12500001  | Authentication failed  | string  | no | harmonry  | yes |
| 12500002  | General operation error   | string  | no | harmonry  | no |
| 12500003  | The operation is canceled   | string  | no | harmonry  | yes |
| 12500004  | The operation is time-out | string  | no | harmonry  | no |
| 12500005  | The authentication type is not supported   | string | no | harmonry  | no |
| 12500006  | The authentication trust level is not supported | string  | no | harmonry      | no |
| 12500007  | The authentication task is busy | string  | no | harmonry      | no |
| 12500009  | The authenticator is locked  | string  | no | harmonry  | yes |
| 12500010  | The type of credential has not been enrolled   | string | no | harmonry  | yes |
| 12500011  | The authentication is canceled from widget's navigation button   | string | no | harmonry  | yes |
| 12500013  | Indicates that current authentication failed because of PIN expired   | string | no | harmonry  | no |

## 6. Known Issues

- [ ] The config parameter is partially supported.[issue#13](https://github.com/react-native-oh-library/react-native-touch-id/issues/13)
- [ ] Error is partially supported.[issue#12](https://gitcode.com/openharmony-sig/rntpc_react-native-touch-id/issues/12)

## 7. Others

- ios/android does not support the `useFaceID` parameter, which is only applicable to the HarmonyOS platform and is used to control whether the facial recognition feature is enabled.

## 8. License

This project is licensed under [The MIT License (MIT)](https://github.com/naoufal/react-native-touch-id?tab=readme-ov-file#license).
