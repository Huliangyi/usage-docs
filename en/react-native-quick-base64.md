> Template version: v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-quick-base64</code> </h1>
</p>

This project is based on [react-native-quick-base64](https://github.com/craftzdog/react-native-quick-base64)。

This third-party library supports direct installation from npm, the new package name is: `@react-native-ohos/react-native-quick-base64`, The version correspondence details are as follows:

| Name | Version | Release Information | Supported RN Version | Supported Autolink | Compile API Version | Community Baseline Version | npm Address |
| - | - | - | - | - | - | - | - |
| @react-native-ohos/react-native-quick-base64 | ~2.3.0 | [Github Releases](https://github.com/react-native-oh-library/react-native-quick-base64/releases) | 0.82.* | Yes | API12+ | 2.2.2 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-quick-base64) |
| @react-native-ohos/react-native-quick-base64 | ~2.2.0 | [Github Releases](https://github.com/react-native-oh-library/react-native-quick-base64/releases) | 0.77.* | No | API12+ | 2.1.2 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-quick-base64) |
| @react-native-ohos/react-native-quick-base64 | ~2.1.3 | [Github Releases](https://github.com/react-native-oh-library/react-native-quick-base64/releases) | 0.72.* | Yes | API12+ | 2.1.2 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-quick-base64) |
| @react-native-oh-tpl/react-native-quick-base64 | <=2.1.2-1.0.1@deprecated | [Github Releases(deprecated)](https://github.com/react-native-oh-library/react-native-quick-base64/releases) | 0.72.* | No | API12+ | 2.1.2 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-quick-base64) |

## 1. Installation and Usage

Run the following command in your project directory:

<!-- tabs:start -->

#### **npm**

```bash
npm install @react-native-ohos/react-native-quick-base64
```

#### **yarn**

```bash
yarn add @react-native-ohos/react-native-quick-base64
```

<!-- tabs:end -->

The following code shows the basic use scenario of the repository:

> [!WARNING] The name of the imported repository remains unchanged.

```js
import React, { useState } from 'react';
import { Text, View, TextInput, ScrollView, StyleSheet, Button } from 'react-native';

import { byteLength, trimBase64Padding } from 'react-native-quick-base64';

export function QuickBase64Test() {
  // Test string to base64 conversion
  const [base64ToTextLength, onChangeBase64TextLength] = useState(0);

  const [trimBase64PaddingText, onChangeTrimBase64PaddingText] = useState('');

  // Print the length of base64 converted to Unit8Array byte array
  const onPressBase64Length = (text: string) => {
    console.log(`Print base64 length ${text}`);
    onChangeBase64TextLength(byteLength(text))
  }

  /* trimBase64Padding: Remove padding characters from Base64 string */
  const onPressTrimBase64Padding = (text: string) => {
    let trimBase64 = trimBase64Padding(text);
    console.log(`trimBase64Padding ${trimBase64}`);
    onChangeTrimBase64PaddingText(trimBase64)
  }

  return (
    <ScrollView>
      <View style={styles.mainContainer}>
        <View>Takes a base64 string and returns the length of the byte array.</View>
        <View style={{ display: 'flex', flexDirection: 'column', marginBottom: 10 }}>
          <Text>get Unit8Array length form base64 transform, testing the text: {textTobase64}</Text>
          <Button
            title="base64ToTextLength"
            onPress={() => { onPressBase64Length(textTobase64) }}
          />
          <Text style={{ color: 'green' }}>{(base64ToTextLength)}</Text>
        </View>

        {/* trimBase64Padding: Remove padding characters from Base64 string */}
        <View>trimBase64Padding.</View>

        <View style={{ display: 'flex', flexDirection: 'column', marginBottom: 10 }}>
          <Text>trimBase64Padding clears the padding characters of a Base64 string, testing the text: {textTobase64}</Text>
          <Button title="test trimBase64Padding" onPress={() => { onPressTrimBase64Padding(textTobase64) }} />
          <Text style={{ color: 'green' }}>{trimBase64PaddingText}</Text>
        </View>
      </View>
    </ScrollView>
  );
}

const styles = StyleSheet.create({
  mainContainer: {
    flex: 1,
    paddingTop: 20,
    paddingLeft: 20,
    paddingRight: 20,
    paddingBottom: 20,
    backgroundColor: '#f5f5f5',
    color: '#674651',
  },
});
```

## Use Codegen

This library has been adapted for `Codegen`. Before using it, you need to proactively generate the bridge code for the third-party library. For details, please refer to the [Codegen Usage Documentation](/codegen.md).

## 2. Link

|                                      | Is supported autolink  | Supported RN Version |
|--------------------------------------|-----------------------|----------------------|
| ~2.3.0                               |  Yes                   |  0.82                |
| ~2.2.0                               |  No                   |  0.77                |
| ~2.1.3                              |  Yes                  |  0.72                |
| <= 2.1.2-1.0.1@deprecated            |  No                   |  0.72                |

Using AutoLink need to be configured according to this document, Autolink Framework Guide Documentation: https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

If the version you use supports Autolink and the project has been connected to Autolink, skip the ManualLink configuration.
<details>
  <summary>ManualLink: this step is a guide to manually configure native dependencies.</summary>

First, use DevEco Studio to open the HarmonyOS project `harmony` in the project directory.

### 2.1. Adding the overrides Field to oh-package.json5 File in the Root Directory of the Project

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

    "@react-native-ohos/react-native-quick-base64": "file:../../node_modules/@react-native-ohos/react-native-quick-base64/harmony/rn_quick_base64.har"
 }
```

Click the `sync` button in the upper right corner.

Alternatively, run the following instruction on the terminal:

```bash
cd entry
ohpm install
```

Method 2: Directly link to the source code.

> [!TIP] or details, see [Directly Linking Source Code](/link-source-code.md).

### 2.3. Configuring CMakeLists and Introducing RNQuickBase64Package

> If you are using version <=2.1.2-1.0.1, please skip this chapter.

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
+ add_subdirectory("${OH_MODULE_DIR}/@react-native-ohos/react-native-quick-base64/src/main/cpp" ./rn_quick_base64)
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
+ target_link_libraries(rnoh_app PUBLIC rnoh_quick_base64)
# RNOH_END: manual_package_linking_2
```

Open `entry/src/main/cpp/PackageProvider.cpp` and add the following code:

```diff
#include "RNOH/PackageProvider.h"
#include "SamplePackage.h"
+ #include "RNQuickBase64Package.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
      std::make_shared<SamplePackage>(ctx),
+     std::make_shared<RNQuickBase64Package>(ctx)
    };
}
```

### 2.4. Introducing RNQuickBase64Package to ArkTS

Open the `entry/src/main/ets/RNPackagesFactory.ts` file and add the following code:

```diff
+ import { RNQuickBase64Package } from '@react-native-ohos/react-native-quick-base64/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
    new SamplePackage(ctx),
+   new RNQuickBase64Package(ctx),
  ];
}
```

</details>

### 2.5. Running

Click the `sync` button in the upper right corner.

Alternatively, run the following instruction on the terminal:

```bash
cd entry
ohpm install
```

Then build and run the code.

## 3. Constraints

### 3.1. Compatibility

Verified in the following versions:

1. RNOH: 0.72.96; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
2. RNOH: 0.72.33; SDK: HarmonyOS NEXT B1; IDE: DevEco Studio: 5.0.3.900; ROM: Next.0.0.71;
3. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
4. RNOH: 0.82.22; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.878; ROM: 6.0.0.130;

## 4. Static Methods

> [!tip] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!tip] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

| NAME              | Description                                                                                                                                                                                                                               | TYPE     | Required | Platform | HarmonyOS Support |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- | -------- | -------- | ----------------- |
| btoa              | Encodes a string in base64.                                                                                                                                                                                                               | Function | no       | All      | yes               |
| atob              | Decodes a base64 encoded string.                                                                                                                                                                                                          | Function | no       | All      | yes               |
| toByteArray       | Takes a base64 string and returns a byte array. Optional `removeLinebreaks` removes all `\n` characters.                                                                                                                                  | Function | no       | All      | yes               |
| byteLength        | Takes a base64 string and returns length of byte array.                                                                                                                                                                                   | Function | no       | All      | yes               |
| fromByteArray     | Takes a byte array and returns a base64 string. Optional `urlSafe` flag `true` will use [the URL-safe dictionary](https://github.com/craftzdog/react-native-quick-base64/blob/9d02dfd02599ca104d2ed6c1e2d938ddd9d6cd15/cpp/base64.h#L75). | Function | no       | All      | yes               |
| shim              | Adds `btoa` and `atob` functions to `global`.                                                                                                                                                                                             | Function | no       | All      | yes               |
| trimBase64Padding | Trims the `=` padding character(s) off of the end of a base64 encoded string. Also, for base64url encoded strings, it will trim off the trailing `.` character(s).                                                                        | Function | no       | All      | yes               |
| getNative         | Obtain the native base64ToArrayBuffer and base64FromArrayBuffer functions.                                                                                                                                                                | Function | no       | All      | yes               |

## 5. Known Issues

## 6. Others

## 7. License

This project is licensed under [The MIT License (MIT)](https://github.com/react-native-oh-library/react-native-quick-base64/blob/sig/LICENSE).
