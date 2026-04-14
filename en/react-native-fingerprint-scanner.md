> Template version: v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-fingerprint-scanner</code> </h1>
</p>

This project is based on [react-native-fingerprint-scanner](https://github.com/react-native-oh-library/react-native-fingerprint-scanner).

This third-party library has been migrated to Gitcode and is now available for direct download from npm, the new package name is: `@react-native-ohos/react-native-fingerprint-scanner`, The version correspondence details are as follows:

| Name | Version | Release Information | Supported RN Version | Supported Autolink | Compile API Version | Community Baseline Version | npm Address     |
| --------------| -------------- | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-fingerprint-scanner | ~ 6.2.0    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-fingerprint-scanner/releases) | 0.82.* | Yes | API12+ | 6.0.0 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-fingerprint-scanner) | 
| @react-native-ohos/react-native-fingerprint-scanner | ~ 6.1.0    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-fingerprint-scanner/releases) | 0.77.* | No | API12+ | 6.0.0 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-fingerprint-scanner) | 
| @react-native-ohos/react-native-fingerprint-scanner | ~ 6.0.1    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-fingerprint-scanner/releases) | 0.72.* | Yes | API12+ | 6.0.0 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-fingerprint-scanner) | 
| @react-native-oh-tpl/react-native-fingerprint-scanner | <= 3.0.0-0.5.0@deprecated | [Github Releases(deprecated)](https://github.com/react-native-oh-library/react-native-fingerprint-scanner/releases) | 0.72.* | No | API12+ | 6.0.0 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-fingerprint-scanner) | 

## 1. Installation and Usage

Go to the project directory and execute the following instruction:

<!-- tabs:start -->

#### **npm**

```bash
npm install @react-native-ohos/react-native-fingerprint-scanner
```

#### **yarn**

```bash
yarn add @react-native-ohos/react-native-fingerprint-scanner
```

<!-- tabs:end -->

The following code shows the basic use scenario of the repository:

> [!WARNING] The name of the imported repository remains unchanged.

```js
import { View, Button } from "react-native";
import FingerprintScanner from 'react-native-fingerprint-scanner';

export default function App() {
    const handleClick = () => {
    FingerprintScanner
      .isSensorAvailable()
      .then((Biometrics) => {
      }).catch((err) => {
      });
  }
  const handleScanner = () => {
    FingerprintScanner.authenticate({title: '1111'})
      .then(() => {
      }).catch((err) => {
      });
  }
  const handleAttempt = () => {
    let eror = FingerprintScanner.onAttempt()
  }
  const handleRelease = () => {
    FingerprintScanner.release()
  }
  return (
    <View>
       <Button title="authenticate"
          onPress={() => handleScanner()}
        />
      <Button title="isSensorAvailable"
          onPress={() => handleClick()}
        />
        <Button title="onAttempt"
          onPress={() => handleAttempt()}
        />
        <Button title="release"
          onPress={() => handleRelease()}
        />
    </View>
  );
}
```

## 2. Manual Link

|                                      | Supported Autolink | Supported RN Version |
|--------------------------------------|------------------|-----------|
| ~6.2.0                               |  Yes             |  0.82     |
| ~6.1.0                               |  No              |  0.77     |
| ~6.0.1                               |  Yes             |  0.72     |
| <= 6.0.0-0.0.4@deprecated            |  No              |  0.72     |

Projects using AutoLink need to be configured according to this document, AutoLink framework guide.：https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

If the version you are using supports Autolink and the project has integrated Autolink, you can skip the ManualLink configuration.

<details>
  <summary>ManualLink: This step provides guidance for manually configuring native dependencies.</summary>

Open the `harmony` directory of the HarmonyOS project in DevEco Studio.

### 2.1 Overrides RN SDK

To ensure the project relies on the same version of the RN SDK, you need to add an `overrides` field in the project's root `oh-package.json5` file, specifying the RN SDK version to be used. The replacement version can be a specific version number, a semver range, or a locally available HAR package or source directory.

For more information about the purpose of this field, please refer to the [official documentation](https://developer.huawei.com/consumer/en/doc/harmonyos-guides-V5/ide-oh-package-json5-V5#en-us_topic_0000001792256137_overrides).

```json
{
  "overrides": {
    "@rnoh/react-native-openharmony": "^0.72.38" // ohpm version
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony.har" // a locally available HAR package
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony" // source code directory
  }
}
```

### 2.2 Introducing Native Code

Currently, two methods are available:

- Use the HAR file.
- Directly link to the source code.

Method 1 (recommended): Use the HAR file.

> [!TIP] The HAR file is stored in the `harmony` directory in the installation path of the third-party library.

Open `entry/oh-package.json5` file and add the following dependencies:

```json
"dependencies": {
    "@react-native-ohos/react-native-fingerprint-scanner": "file:../../node_modules/@react-native-ohos/react-native-fingerprint-scanner/harmony/fingerprint_scanner.har"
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

### 2.3 Configuring CMakeLists and Introducing FingerprintScannerPackage

> If you are using version <= 6.0.0-0.0.4, please skip this chapter.

Open `entry/src/main/cpp/CMakeLists.txt` and add the following code:

```diff
+ set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")

# RNOH_BEGIN: manual_package_linking_1
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-fingerprint-scanner/src/main/cpp" ./fingerprint_scanner)
# RNOH_END: manual_package_linking_1

# RNOH_BEGIN: manual_package_linking_2
+ target_link_libraries(rnoh_app PUBLIC fingerprint_scanner)
# RNOH_END: manual_package_linking_2
```

Open `entry/src/main/cpp/PackageProvider.cpp` and add the following code:

```diff
#include "RNOH/PackageProvider.h"
#include "generated/RNOHGeneratedPackage.h"
+ #include "FingerprintScannerPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
        std::make_shared<RNOHGeneratedPackage>(ctx),
+       std::make_shared<FingerprintScannerPackage>(ctx),
    };
}
```

### 2.4 Introducing FingerprintScannerPackage to ArkTS

Open the `entry/src/main/ets/RNPackagesFactory.ts` file and add the following code:

```diff
  ...
+ import { RNFingerprintScannerPackage } from '@react-native-ohos/react-native-fingerprint-scanner/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
+   new RNFingerprintScannerPackage(ctx)
  ];
}
```
</details>

### 2.5 Running

Click the `sync` button in the upper right corner.

Alternatively, run the following instruction on the terminal:

```bash
cd entry
ohpm install
```

Then build and run the code.

## 3. Constraints

### 3.1 Compatibility

This document is verified based on the following versions:

1. RNOH: 0.72.96; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
2. RNOH: 0.72.33; SDK: HarmonyOS NEXT B1; IDE: DevEco Studio: 5.0.3.900; ROM: Next.0.0.71;
3. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
4. RNOH: 0.82.7; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

### 3.2 Permission Requirements

> [!tip] The permission level of **ohos.permission.ACCESS_BIOMETRIC** is <B>system_basic</B>.
> Add the configuration to the `YourProject/entry/src/main/module.json5` file.

```diff
{
  "module": {
    "name": "entry",
    "type": "entry",

  ···

    "requestPermissions": [
+     { "name": "ohos.permission.ACCESS_BIOMETRIC" },
    ]
  }
}
```

## 4. APIs

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

| Name                                                    | Description                                                  | Type     | Required | Platform  | HarmonyOS Support |
| ------------------------------------------------------- | ------------------------------------------------------------ | -------- | -------- | --------- | ----------------- |
| `authenticate: (value: authenticate) => Promise<void>;` | Starts Fingerprint authentication                            | function | No       | All       | YES               |
| `isSensorAvailable: () => Promise<string>`              | Checks if Fingerprint Scanner is able to be used by now.     | function | No       | All       | YES               |
| `release: () => void`                                   | Stops fingerprint scanner listener, releases cache of internal state in native code | function | No       | All       | YES               |
| `onAttempt: () => {message?: string}`                   | when users are trying to scan their fingerprint but failed   | function | No       | HarmonyOS | YES               |

###### **Parameters of the authenticate API**

| Name              | Description                                                  | Type     | Required | Platform | HarmonyOS Support |
| ----------------- | ------------------------------------------------------------ | -------- | -------- | -------- | ----------------- |
| `title`           | the title text to display in the native                      | string   | no       | Android  | yes               |
| `subTitle`        | the sub title text to display in the native                  | string   | no       | Android  | no                |
| `description`     | the description text to display in the native                | string   | no       | All      | no                |
| `cancelButton`    | e cancel button text to display in the native                | string   | no       | Android  | no                |
| `onAttempt`       | a callback function when users are trying to scan their fingerprint but failed. | function | no       | Android  | no                |
| `fallbackEnabled` | default to true, whether to display fallback button          | boolean  | no       | IOS      | no                |

## 5. Known Issues

- [ ] Only title can be modified for HarmonyOS fingerprint authentication. subTitle, description, cancelButton, fallbackEnabled are not supported: [issue#8](https://github.com/react-native-oh-library/react-native-fingerprint-scanner/issues/8)
- [ ] The callback function onAttempt should be separated out and not passed as a parameter to the authenticate method because authenticate does not support parameters of the function type: [issue#7](https://github.com/react-native-oh-library/react-native-fingerprint-scanner/issues/7)

## 6. Others

## 7. License

This project is licensed under [MIT License](https://www.mit-license.org)