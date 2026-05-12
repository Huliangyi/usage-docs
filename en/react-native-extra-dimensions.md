> Document Template: v0.4.1

<p align="center">
  <h1 align="center"> <code>react-native-extra-dimensions</code> </h1>
</p>
<p align="center">
    <a href="https://github.com/Sunhat/react-native-extra-dimensions-android">
        <img src="https://img.shields.io/badge/platforms-android%20%7C%20harmony%20-lightgrey.svg" alt="Supported platforms" />
    </a>
    <a href="https://github.com/Sunhat/react-native-extra-dimensions-android/blob/master/LICENSE.md">
        <img src="https://img.shields.io/badge/license-ISC-green.svg" alt="License" />
    </a>
</p>

This project is based on [react-native-extra-dimensions-android@1.2.5](https://github.com/Sunhat/react-native-extra-dimensions-android)。

Please check the release information of the corresponding version at the third-party library's Releases page:

| Name | Version | Release Information | Supported RN Version | Supported Autolink | Compile API Version | Community Baseline Version | npm Address                |
| ------------ |-------| ------------------------------ |-----------|--------------------|------------------------ |--------| ------------- |
| @react-native-ohos/react-native-extra-dimensions | 1.2.6 | [Gitcode Releases](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-extra-dimensions/releases) | 0.72，0.77 | No                 | API12+ | 1.2.5  | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-extra-dimensions) |

## Introduction

react-native-extra-dimensions is a utility library for React Native.<br/>
react-native-extra-dimensions is used to obtain more display metrics on the device: status bar height, soft navigation bar height, actual screen size, detection of whether the soft navigation bar is enabled, and acquisition of the smart bar height.

## Installation

Go to the project directory and execute the following instruction:

**npm**

```bash
npm install @react-native-ohos/react-native-extra-dimensions
```

**yarn**

```bash
yarn add @react-native-ohos/react-native-extra-dimensions
```

## Link

|        | Auto-link Support | RN Framework Version |
|--------|-------------------|----------------------|
| 1.2.6  | No               | 0.72/0.77                 |

Projects using AutoLink need to be configured according to this document. Autolink framework guide: https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

If your version supports Autolink and the project has already integrated Autolink, you can skip the ManualLink configuration.
<details>
  <summary>ManualLink: This step is a guide for manually configuring native dependencies</summary>

First, you need to open the HarmonyOS project `harmony` in the project using DevEco Studio.

### 1. Overrides RN SDK

To ensure the project depends on the same version of RN SDK, you need to add an overrides field in the `oh-package.json5` at the project root directory, pointing to the RN SDK version the project needs to use. The replacement version can be a specific version number, a fuzzy version, or a local HAR package or source code directory.

For information about this field, please read the [official documentation](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides-V5/ide-oh-package-json5-V5#zh-cn_topic_0000001792256137_overrides)

```json
{
  "overrides": {
    "@rnoh/react-native-openharmony": "^0.72.38" // ohpm online version
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony.har" // path to local har package
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony" // path to source code
  }
}
```

### 2. Import native code

There are currently two methods:

- Import via har package;
- Directly link source code.

Method 1: Import via har package (Recommended)

> [!TIP] The har package is located in the `harmony` folder of the third-party library installation path.

Open `entry/oh-package.json5` and add the following dependencies:

```json
"dependencies": {
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony",
    "@react-native-ohos/react-native-extra-dimensions": "file:../../node_modules/@react-native-ohos/react-native-extra-dimensions/harmony/extra_dimensions.har"
  }
```

Click the `sync` button in the upper right corner

Or execute in the terminal:

```bash
cd entry
ohpm install
```

Method 2: Directly link source code

> [!TIP] To use directly linking source code, please refer to [Direct Source Code Linking Guide](/zh-cn/link-source-code.md)

### 3. Configure CMakeLists and import ExtraDimensionsPackage

Open `entry/src/main/cpp/CMakeLists.txt` and add:

```diff
project(rnapp)
cmake_minimum_required(VERSION 3.4.1)
set(RNOH_APP_DIR "${CMAKE_CURRENT_SOURCE_DIR}")
+ set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")
set(RNOH_CPP_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../../../../../../react-native-harmony/harmony/cpp")

# RNOH_BEGIN: manual_package_linking_1
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-extra-dimensions/src/main/ets/cpp" ./extra_dimensions)
# RNOH_END: manual_package_linking_1

# RNOH_BEGIN: manual_package_linking_2
+ target_link_libraries(rnoh_app PUBLIC rnoh_extra_dimensions)
# RNOH_END: manual_package_linking_2
```

Open `entry/src/main/cpp/PackageProvider.cpp` and add:

```diff
#include "RNOH/PackageProvider.h"
#include "generated/RNOHGeneratedPackage.h"
+ #include "RNOHExtraDimensionsPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
        std::make_shared<RNOHGeneratedPackage>(ctx),
+       std::make_shared<RNOHExtraDimensionsPackage>(ctx),
    };
}
```

### 4. Import ExtraDimensionsPackage on the ArkTs side

Open `entry/src/main/ets/RNPackagesFactory.ts` and add:

```diff
import type {RNPackageContext, RNPackage} from '@rnoh/react-native-openharmony/ts';
+ import { ExtraDimensionsPackage } from '@react-native-ohos/react-native-extra-dimensions/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
+   new ExtraDimensionsPackage(ctx)
  ];
}
```
</details>

### Run

Click the `sync` button in the upper right corner.

Alternatively, run the following instruction on the terminal:

```bash
cd entry
ohpm install
```
Then build and run the code.

## Constraints

### Compatibility

This document is validated on the following versions:

1. RNOH: 0.72.96; SDK: HarmonyOS-6.0.0.47 (API Version 22); IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
2. RNOH: 0.72.28; SDK: HarmonyOS-6.0.0.47 (API Version 22); IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
3. RNOH: 0.77.18; SDK: HarmonyOS-6.0.0.47 (API Version 22); IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

## Example

The following code shows the basic use scenario of the repository:

> [!WARNING] The name of the imported repository remains unchanged.


```
import React from 'react';
import { StyleSheet, Text, View, ScrollView, SafeAreaView } from 'react-native';
import ExtraDimensions from '@react-native-ohos/react-native-extra-dimensions';

type CaseBlockProps = {
  title: string;
  children: React.ReactNode;
};

function CaseBlock({ title, children }: CaseBlockProps): JSX.Element {
  return (
    <View style={styles.caseBlock}>
      <Text style={styles.caseTitle}>{title}</Text>
      {children}
    </View>
  );
}

function ExtraDimensionsExample(): JSX.Element {
  return (
    <SafeAreaView style={styles.container}>
      <ScrollView contentContainerStyle={styles.content}>
        <Text style={styles.suiteTitle}>ExtraDimensions API 测试</Text>

        <CaseBlock title="获取真实窗口高度 getRealWindowHeight - 返回设备屏幕的实际高度，包括状态栏和导航栏">
          <View style={styles.testCase}>
            <Text style={styles.label}>真实窗口高度:</Text>
            <Text style={styles.value}>{ExtraDimensions.getRealWindowHeight().toFixed(2)} vp</Text>
          </View>
        </CaseBlock>

        <CaseBlock title="获取真实窗口宽度 getRealWindowWidth - 返回设备屏幕的实际宽度">
          <View style={styles.testCase}>
            <Text style={styles.label}>真实窗口宽度:</Text>
            <Text style={styles.value}>{ExtraDimensions.getRealWindowWidth().toFixed(2)} vp</Text>
          </View>
        </CaseBlock>

        <CaseBlock title="获取状态栏高度 getStatusBarHeight - 返回设备顶部状态栏的高度">
          <View style={styles.testCase}>
            <Text style={styles.label}>状态栏高度:</Text>
            <Text style={styles.value}>{ExtraDimensions.getStatusBarHeight().toFixed(2)} vp</Text>
          </View>
        </CaseBlock>

        <CaseBlock title="获取软菜单栏高度 getSoftMenuBarHeight - 返回设备底部导航栏的高度">
          <View style={styles.testCase}>
            <Text style={styles.label}>软菜单栏高度:</Text>
            <Text style={styles.value}>{ExtraDimensions.getSoftMenuBarHeight().toFixed(2)} vp</Text>
          </View>
        </CaseBlock>

        <CaseBlock title="获取智能栏高度 getSmartBarHeight - 返回设备智能栏的高度（如有）">
          <View style={styles.testCase}>
            <Text style={styles.label}>智能栏高度:</Text>
            <Text style={styles.value}>{ExtraDimensions.getSmartBarHeight().toFixed(2)} vp</Text>
          </View>
        </CaseBlock>

        <CaseBlock title="检查软菜单栏是否启用 isSoftMenuBarEnabled - 返回软菜单栏是否启用的布尔值">
          <View style={styles.testCase}>
            <Text style={styles.label}>软菜单栏启用:</Text>
            <Text style={styles.value}>{ExtraDimensions.isSoftMenuBarEnabled() ? '是' : '否'}</Text>
          </View>
        </CaseBlock>

        <CaseBlock title="使用get方法获取尺寸 get - 通过字符串键获取各种尺寸值">
          <View style={styles.testCase}>
            <Text style={styles.label}>get('REAL_WINDOW_HEIGHT'):</Text>
            <Text style={styles.value}>{ExtraDimensions.get('REAL_WINDOW_HEIGHT').toFixed(2)} vp</Text>
          </View>
          <View style={styles.testCase}>
            <Text style={styles.label}>get('REAL_WINDOW_WIDTH'):</Text>
            <Text style={styles.value}>{ExtraDimensions.get('REAL_WINDOW_WIDTH').toFixed(2)} vp</Text>
          </View>
          <View style={styles.testCase}>
            <Text style={styles.label}>get('STATUS_BAR_HEIGHT'):</Text>
            <Text style={styles.value}>{ExtraDimensions.get('STATUS_BAR_HEIGHT').toFixed(2)} vp</Text>
          </View>
          <View style={styles.testCase}>
            <Text style={styles.label}>get('SOFT_MENU_BAR_HEIGHT'):</Text>
            <Text style={styles.value}>{ExtraDimensions.get('SOFT_MENU_BAR_HEIGHT').toFixed(2)} vp</Text>
          </View>
          <View style={styles.testCase}>
            <Text style={styles.label}>get('SMART_BAR_HEIGHT'):</Text>
            <Text style={styles.value}>{ExtraDimensions.get('SMART_BAR_HEIGHT').toFixed(2)} vp</Text>
          </View>
        </CaseBlock>
      </ScrollView>
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: 'black',
  },
  content: {
    paddingHorizontal: 12,
    paddingVertical: 16,
  },
  suiteTitle: {
    fontSize: 20,
    fontWeight: '700',
    color: '#ffffff',
    marginBottom: 12,
  },
  caseBlock: {
    backgroundColor: '#1f1f1f',
    borderRadius: 12,
    paddingVertical: 10,
    marginBottom: 10,
  },
  caseTitle: {
    fontSize: 13,
    color: '#d1d1d1',
    paddingHorizontal: 12,
    marginBottom: 6,
    lineHeight: 19,
  },
  testCase: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    alignItems: 'center',
    paddingVertical: 8,
    paddingHorizontal: 16,
    backgroundColor: '#f9f9f9',
    marginVertical: 4,
    borderRadius: 8,
  },
  label: {
    fontSize: 14,
    color: '#333',
    flex: 1,
  },
  value: {
    fontSize: 16,
    fontWeight: 'bold',
    color: '#007AFF',
  },
});

export default ExtraDimensionsExample;
```

## Available APIs

> [!TIP] The "Platform" column indicates the platforms supported by the property in the original third-party library.

> [!TIP] The "OpenHarmony Support" column: yes means the OpenHarmony platform supports this property; no means it is not supported; partially means partial support. The usage method is cross-platform consistent, and the effect corresponds to iOS or Android.


|       Name           | Type     | Parameter Type  | Return Value  | Required  | Platform     | OpenHarmony Platform Support   |                           Description                            |
|:--------------------:|:--------:|:---------------:|:-------------:|:---------:|:------------:|:------------------------------:|:----------------------------------------------------------------:|
|         get          | function |     string      |    number     |    No     |   Android    |              Yes               |     Get system size information based on the dimension name      |
| getRealWindowHeight  | function |        /        |    number     |    No     |   Android    |              Yes               |                      Get real window height                      |
|  getRealWindowWidth  | function |        /        |    number     |    No     |   Android    |              Yes               |                      Get real window width                       |
|  getStatusBarHeight  | function |        /        |    number     |    No     |   Android    |              Yes               |                      Get status bar height                       |
| getSoftMenuBarHeight | function |        /        |    number     |    No     |   Android    |              Yes               |                  Get soft navigation bar height                  |
| isSoftMenuBarEnabled | function |        /        |    number     |    No     |   Android    |              Yes               |             Check if soft navigation bar is enabled              |
|  getSmartBarHeight   | function |        /        |    number     |    No     |   Android    |              Yes               | Get the height of the smart bar (return 0 for non-Meizu devices) |

## Known Issues

None

## Other

None

## Directory Structure
```
/react-native-extra-dimensions  # Project root directory
├── harmony              # OpenHarmony adaptation code
│    └─ extra_dimensions.har          # har package
│    └─ extra_dimensions                  # OpenHarmony adaptation core code
│          └─ Index.ets    # OpenHarmony adaptation code entry point     
│          └─ src/main/ets  
│              └─ turbomodule/ExtraDimensionsTurboPackage.ets  # extra-dimensions package encapsulation   
├── src                  # React Native code
│    └─ index.ts  # Entry file  
├── README.md           # English document    
├── README_zh.md   # Chinese document                  
```

## How to Contribute

If you find any problem when using the project, submit
an [issue](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-extra-dimensions/issues) or
a [PR](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-extra-dimensions/pulls).

## License

This project is licensed under [The ISC License (ISC)](https://github.com/Sunhat/react-native-extra-dimensions-android/blob/master/LICENSE.md).