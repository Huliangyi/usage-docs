> Template version: v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-file-selector</code> </h1>
</p>

This project is based on [react-native-file-selector](https://github.com/prscX/react-native-file-selector).

This third-party library has been migrated to Gitcode and is now available for direct download from npm, the new package name is: `@react-native-ohos/react-native-file-selector`, The version correspondence details are as follows:

| Name | Version | Release Information | Supported RN Version | Supported Autolink | Compile API Version | Community Baseline Version | npm Address     |
| --------------| -------------- | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-file-selector | ~1.2.0    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-file-selector/releases) | 0.82.* | Yes | API12+ | 1.0.3 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-file-selector) | 
| @react-native-ohos/react-native-file-selector | ~1.1.0    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-file-selector/releases) | 0.77.* | No | API12+ | 1.0.3 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-file-selector) | 
| @react-native-ohos/react-native-file-selector | ~1.0.3    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-file-selector/releases) | 0.72.* | Yes | API12+ | 1.0.3 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-file-selector) | 
| @react-native-oh-tpl/react-native-file-selector | <= 1.0.2-0.0.3@deprecated | [Github Releases(deprecated)](https://github.com/react-native-oh-library/react-native-file-selector/releases) | 0.72.* | No | API12+ | 1.0.3 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-file-selector) | 

## 1. Installation and Usage

Go to the project directory and execute the following instruction:

<!-- tabs:start -->

#### **npm**

```bash
npm install @react-native-ohos/react-native-file-selector
```

#### **yarn**

```bash
yarn add @react-native-ohos/react-native-file-selector
```

<!-- tabs:end -->

For older versions that are not published to npm, please refer to the [installation guide](/tgz-usage-en.md) to install the tgz package.

The following code shows the basic use scenario of the repository:

> [!WARNING] The name of the imported repository remains unchanged.

```jsx
import FileSelector from 'react-native-file-selector';
import React from 'react';
function App(): React.JSX.Element {
  
  return (
    <FileSelector
      onDone={(path) => {console.log("file selected: " + path);}}
      onCancel={() => {console.log("cancelled");}}
    />)
};
export default App;
```

## Use Codegen

This library has been adapted for `Codegen`. Before using it, you need to proactively generate the bridge code for the third-party library. For details, please refer to the [Codegen Usage Documentation](/codegen.md).

## 2. Manual Link

|                                      | Supported Autolink | Supported RN Version |
|--------------------------------------|------------------|-----------|
| ~1.2.0                               |  Yes             |  0.82    |
| ~1.1.0                               |  No              |  0.77     |
| ~1.0.3                               |  Yes             |  0.72     |
| <= 1.0.2-0.0.3@deprecated            |  No              |  0.72     |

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
    "@react-native-ohos/react-native-file-selector": "file:../../node_modules/@react-native-ohos/react-native-file-selector/harmony/file_selector.har"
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

### 2.3 Configuring CMakeLists and Introducing FileSelectorPackage

Open `entry/src/main/cpp/CMakeLists.txt` and add the following code:

```diff
+ set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")

# RNOH_BEGIN: manual_package_linking_1
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-file-selector/src/main/cpp" ./file-selector)
# RNOH_END: manual_package_linking_1

# RNOH_BEGIN: manual_package_linking_2
+ target_link_libraries(rnoh_app PUBLIC rnoh_file_selector)
# RNOH_END: manual_package_linking_2
```

Open `entry/src/main/cpp/PackageProvider.cpp` and add the following code:

```diff
#include "RNOH/PackageProvider.h"
#include "generated/RNOHGeneratedPackage.h"
+ #include "FileSelectorPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
        std::make_shared<RNOHGeneratedPackage>(ctx),
+       std::make_shared<FileSelectorPackage>(ctx),
    };
}
```

### 2.5 Introducing RNFileSelectorPackage to ArkTS

Open the `entry/src/main/ets/RNPackagesFactory.ts` file and add the following code:

```diff
  ...
+ import {RNFileSelectorPackage}  from '@react-native-ohos/react-native-file-selector/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
+   new RNFileSelectorPackage(ctx)
  ];
}
```
</details>

### 2.6 Running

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
4. RNOH: 0.82.7; SDK: HarmonyOS 6.0.1 Release SDK; IDE: DevEco Studio 6.0.1 Release; ROM:6.0.0.328 SP26;

## 4. Properties

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

FileSelector

| Name              | Description                                                  | Type   | Required | Platform    | HarmonyOS Support |
| :---------------- | ------------------------------------------------------------ | ------ | -------- | ----------- | ----------------- |
| filter            | Filter to sort the files                                     | string | no       | All         | yes               |
| path              | Path of directory                                            | string | no       | All         | yes               |
| onDone            | Function called when file is selected                        | func   | no       | All         | yes               |
| onCancel          | Function called when file selector is closed without selecting any file | func   | no       | All         | yes               |
| title             | Title on the toolbar                                         | string | no       | Android iOS | no                |
| closeMenu         | Color of tint                                                | string | no       | Android iOS | no                |
| hiddenFiles       | If true it shows hidden files as well                        | bool   | no       | Android     | no                |
| filterDirectories | Filter should be applied on directories or not               | bool   | no       | Android     | no                |

## 5. APIs

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

| Name | Description            | Type     | Required | Platform | HarmonyOS Support |
| ---- | ---------------------- | -------- | -------- | -------- | ----------------- |
| Show | present a fileselector | function | no       | All      | yes               |

 Show

```js
Show(filter?: string, path?: string, onDone?: func, onCancel?: func, title?: string, closeMenu?: string, hiddenFiles?: bool, filterDirectories?: bool);
```

| Name              | Description                                                  | Type   | Required | Platform    | HarmonyOS Support |
| :---------------- | ------------------------------------------------------------ | ------ | -------- | ----------- | ----------------- |
| filter            | Filter to sort the files                                     | string | no       | All         | yes               |
| path              | Path of directory                                            | string | no       | All         | yes               |
| onDone            | Function called when file is selected                        | func   | no       | All         | yes               |
| onCancel          | Function called when file selector is closed without selecting any file | func   | no       | All         | yes               |
| title             | Title on the toolbar                                         | string | no       | Android iOS | no                |
| closeMenu         | Color of tint                                                | string | no       | Android iOS | no                |
| hiddenFiles       | If true it shows hidden files as well                        | bool   | no       | Android     | no                |
| filterDirectories | Filter should be applied on directories or not               | bool   | no       | Android     | no                |

## 6. Known Issues

- [ ] FileSelector title: Harmony issue: [issue#4](https://github.com/react-native-oh-library/react-native-file-selector/issues/4)
- [ ] FileSelector closeMenu: Harmony issue: [issue#5](https://github.com/react-native-oh-library/react-native-file-selector/issues/5)
- [ ] FileSelector hiddenFiles: Harmony issue: [issue#6](https://github.com/react-native-oh-library/react-native-file-selector/issues/6)
- [ ] FileSelector filterDirectories: Harmony issue: [issue#7](https://github.com/react-native-oh-library/react-native-file-selector/issues/7)

- [ ] Show title: Harmony issue: [issue#4](https://github.com/react-native-oh-library/react-native-file-selector/issues/4)
- [ ] Show closeMenu: Harmony issue: [issue#5](https://github.com/react-native-oh-library/react-native-file-selector/issues/5)
- [ ] Show hiddenFiles: Harmony issue: [issue#6](https://github.com/react-native-oh-library/react-native-file-selector/issues/6)
- [ ] Show filterDirectories: Harmony issue: [issue#7](https://github.com/react-native-oh-library/react-native-file-selector/issues/7)

## 7. Others

## 8. License

This project is licensed under [Apache License 2.0](https://github.com/prscX/react-native-file-selector/blob/master/LICENSE).