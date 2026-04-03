> Template version: v0.4.0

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

| Library Version | Release Info | Supported RN Version |
| --------------- | ------------------------------------------------------------ | -------------------- |
| 1.2.6-rc.1 | [@react-native-ohos/react-native-extra-dimensions](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-extra-dimensions/releases) | 0.72, 0.77|

## 1. Installation and Usage

Enter the project directory and enter the following command:

<!-- tabs:start -->

#### **npm**

```bash
npm install @react-native-ohos/react-native-extra-dimensions
```

#### **yarn**

```bash
yarn add @react-native-ohos/react-native-extra-dimensions
```

<!-- tabs:end -->

The following code demonstrates the basic usage scenarios of this library:

> [!WARNING] The import library name remains unchanged when using.

```js
import React, { useState, useEffect } from 'react';
import {
  SafeAreaView,
  ScrollView,
  StatusBar,
  StyleSheet,
  Text,
  View,
} from 'react-native';
import ExtraDimensions from 'react-native-extra-dimensions';

function App(): JSX.Element {
  const realWindowHeight = ExtraDimensions.getRealWindowHeight();
  const realWindowWidth = ExtraDimensions.getRealWindowWidth();
  const statusBarHeight = ExtraDimensions.getStatusBarHeight();
  const softMenuBarHeight = ExtraDimensions.getSoftMenuBarHeight();
  const softMenuBarEnabled = !!ExtraDimensions.isSoftMenuBarEnabled();

  return (
    <SafeAreaView style={styles.container}>
      <StatusBar barStyle="dark-content" backgroundColor="#f5f5f5" />
      <ScrollView contentContainerStyle={styles.scrollContent}>
        <View style={styles.header}>
          <Text style={styles.title}>ExtraDimensions Demo</Text>
          <Text style={styles.subtitle}>React Native for HarmonyOS</Text>
        </View>

        <View style={styles.section}>
          <Text style={styles.sectionTitle}>Screen Dimensions</Text>
          <InfoRow label="REAL_WINDOW_HEIGHT(Height)" value={`${realWindowHeight.toFixed(2)} vp`} />
          <InfoRow label="REAL_WINDOW_WIDTH(Width)" value={`${realWindowWidth.toFixed(2)} vp`} />
        </View>

        <View style={styles.section}>
          <Text style={styles.sectionTitle}>System Bar Heights</Text>
          <InfoRow label="STATUS_BAR_HEIGHT(Status Bar)" value={`${statusBarHeight.toFixed(2)} vp`} />
          <InfoRow label="SOFT_MENU_BAR_HEIGHT(Navigation Bar)" value={`${softMenuBarHeight.toFixed(2)} vp`} />
        </View>

        <View style={styles.section}>
          <Text style={styles.sectionTitle}>Navigation Bar Status</Text>
          <InfoRow 
            label="SOFT_MENU_BAR_ENABLED" 
            value={softMenuBarEnabled ? 'Enabled' : 'Disabled'} 
            highlight={softMenuBarEnabled} 
          />
        </View>

      </ScrollView>
    </SafeAreaView>
  );
}

interface InfoRowProps {
  label: string;
  value: string;
  highlight?: boolean;
}

function InfoRow({ label, value, highlight }: InfoRowProps): JSX.Element {
  return (
    <View style={styles.infoRow}>
      <Text style={styles.label}>{label}</Text>
      <Text style={[styles.value, highlight && styles.highlightValue]}>{value}</Text>
    </View>
  );
}

interface CodeBlockProps {
  code: string;
}

function CodeBlock({ code }: CodeBlockProps): JSX.Element {
  return (
    <View style={styles.codeBlock}>
      <Text style={styles.code}>{code}</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#f5f5f5',
  },
  scrollContent: {
    padding: 16,
  },
  header: {
    marginBottom: 24,
    paddingVertical: 16,
    backgroundColor: '#fff',
    borderRadius: 12,
    paddingHorizontal: 20,
    shadowColor: '#000',
    shadowOffset: { width: 0, height: 2 },
    shadowOpacity: 0.1,
    shadowRadius: 4,
    elevation: 3,
  },
  title: {
    fontSize: 28,
    fontWeight: 'bold',
    color: '#333',
  },
  subtitle: {
    fontSize: 14,
    color: '#666',
    marginTop: 4,
  },
  section: {
    backgroundColor: '#fff',
    borderRadius: 12,
    padding: 16,
    marginBottom: 16,
    shadowColor: '#000',
    shadowOffset: { width: 0, height: 1 },
    shadowOpacity: 0.05,
    shadowRadius: 2,
    elevation: 2,
  },
  sectionTitle: {
    fontSize: 18,
    fontWeight: '600',
    color: '#333',
    marginBottom: 12,
  },
  infoRow: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    alignItems: 'center',
    paddingVertical: 8,
    borderBottomWidth: 1,
    borderBottomColor: '#f0f0f0',
  },
  label: {
    fontSize: 14,
    color: '#666',
    flex: 1,
  },
  value: {
    fontSize: 16,
    fontWeight: '500',
    color: '#333',
  },
  highlightValue: {
    color: '#007AFF',
    fontWeight: '600',
  },
  codeBlock: {
    backgroundColor: '#f8f8f8',
    borderRadius: 8,
    padding: 12,
    marginTop: 8,
    borderLeftWidth: 3,
    borderLeftColor: '#007AFF',
  },
  code: {
    fontFamily: 'monospace',
    fontSize: 13,
    color: '#333',
    lineHeight: 20,
  },
});

export default App;
```

## 2. Link

|        | Auto-link Support | RN Framework Version |
|--------|-------------------|----------------------|
| 1.2.6-rc.1  | No               | 0.72/0.77                 |

Projects using AutoLink need to be configured according to this document. Autolink framework guide: https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

If your version supports Autolink and the project has already integrated Autolink, you can skip the ManualLink configuration.
<details>
  <summary>ManualLink: This step is a guide for manually configuring native dependencies</summary>

First, you need to open the HarmonyOS project `harmony` in the project using DevEco Studio.

### 2.1. Overrides RN SDK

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

### 2.2. Import native code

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

### 2.3. Configure CMakeLists and import ExtraDimensionsPackage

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

### 2.4. Import ExtraDimensionsPackage on the ArkTs side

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

### 2.5. Run

Click the `sync` button in the upper right corner

Or execute in the command-line terminal:

```bash
cd entry
ohpm install
```

Then compile and run.
</details>

## 3. Constraints and Limitations

### 3.1. Compatibility

This document is validated on the following versions:

1. RNOH: 0.72.96; SDK: HarmonyOS-6.0.0.47 (API Version 22); IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
2. RNOH: 0.72.28; SDK: HarmonyOS-6.0.0.47 (API Version 22); IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
3. RNOH: 0.77.18; SDK: HarmonyOS-6.0.0.47 (API Version 22); IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

## 4. API

> [!TIP] The "Platform" column indicates the platforms supported by the property in the original third-party library.

> [!TIP] The "HarmonyOS Support" column: yes means the HarmonyOS platform supports this property; no means it is not supported; partially means partial support. The usage method is cross-platform consistent, and the effect corresponds to iOS or Android.

|         Name         |                             Description                              |   Type    | Required | Platform | HarmonyOS Support |
|:--------------------:|:--------------------------------------------------------------------:|:---------:|:--------:|:--------:| :---------------: |
|         get          |       Get system size information based on the dimension name        | function  |    No    |   All    |        Yes        |
| getRealWindowHeight  |                        Get real window height                        | function  |    No    |   All    |        Yes        |
|  getRealWindowWidth  |                        Get real window width                         | function  |    No    |   All    |        Yes        |
|  getStatusBarHeight  |                        Get status bar height                         | function  |    No    |   All    |        Yes        |
| getSoftMenuBarHeight |                    Get soft navigation bar height                    | function  |    No    |   All    |        Yes        |
| isSoftMenuBarEnabled |               Check if soft navigation bar is enabled                | function  |    No    |   All    |        Yes        |
| getSmartBarHeight    |  Get the height of the smart bar (return 0 for non-Meizu devices)    | function  |    No    |   All    |        Yes        |

## 5. Known Issues

None

## 6. Others

None

## 7. License

This project is based on [The ISC License (ISC)](https://github.com/Sunhat/react-native-extra-dimensions-android/blob/master/LICENSE.md). Please freely enjoy and participate in open source.