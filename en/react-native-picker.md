> Template version: v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-picker</code> </h1>
</p>
<p align="center">
    <a href="https://github.com/beefe/react-native-picker">
        <img src="https://img.shields.io/badge/platforms-android%20|%20ios%20|%20harmony%20-lightgrey.svg" alt="Supported platforms" />
    </a>
    <a href="https://mit-license.org/">
        <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License" />
    </a>
</p>
This project is based on [react-native-picker](https://github.com/beefe/react-native-picker).

This third-party library has been migrated to Gitcode and is now available for direct download from npm, the new package name is: `@react-native-ohos/react-native-picker`, The version correspondence details are as follows:

| Name                                     | Version                   | Release Information                                          | Supported RN Version | Supported Autolink | Compile API Version | Community Baseline Version | npm Address                                                  |
| ---------------------------------------- | ------------------------- | ------------------------------------------------------------ | -------------------- | ------------------ | ------------------- | -------------------------- | ------------------------------------------------------------ |
| @react-native-ohos/react-native-picker   | ~ 4.5.0                   | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-picker/releases) | 0.82.*               | Yes                | API12+              | 4.3.7                      | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-picker) |
| @react-native-ohos/react-native-picker   | ~ 4.4.0                   | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-picker/releases) | 0.77.*               | No                 | API12+              | 4.3.7                      | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-picker) |
| @react-native-ohos/react-native-picker   | ~ 4.3.10                  | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-picker/releases) | 0.72.*               | Yes                | API12+              | 4.0.3                      | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-picker) |
| @react-native-oh-tpl/react-native-picker | <= 4.3.9-0.0.8@deprecated | [Github Releases(deprecated)](https://github.com/react-native-oh-library/react-native-picker/releases) | 0.72.*               | No                 | API12+              | 4.0.3                      | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-picker) |

## 1. Installation and Usage

Go to the project directory and execute the following instruction:

<!-- tabs:start -->

#### **npm**

```bash
npm install @react-native-ohos/react-native-picker
```

#### **yarn**

```bash
yarn add @react-native-ohos/react-native-picker
```

<!-- tabs:end -->

The following code shows the basic use scenario of the repository:

> [!WARNING] The name of the imported repository remains unchanged.

```js
import React from 'react';
import { View, Button } from 'react-native';
import Picker from 'react-native-picker';

const MyPicker = () => {
  let data = {
    pickerData:
      [{
        a: [
          {
            a1: [1, 2, 3, 4]
          },
          {
            a2: [5, 6, 7, 8]
          },
          {
            a3: [9, 10, 11, 12]
          }
        ]
      },
      {
        b: [
          {
            b1: [11, 22, 33, 44]
          },
          {
            b2: [55, 66, 77, 88]
          },
          {
            b3: [99, 1010, 1111, 1212]
          }
        ]
      },
      {
        c: [
          {
            c1: ['a', 'b', 'c']
          },
          {
            c2: ['aa', 'bb', 'cc']
          },
          {
            c3: ['aaa', 'bbb', 'ccc']
          }
        ]
      },],
    isLoop: false,
    selectedValue: ['b', 'b1', 22],
    onPickerConfirm: data => {
      console.log('onPickerConfirm:', data)
    },
    onPickerCancel: data => {
      console.log('onPickerCancel:', data);
    },
    onPickerSelect: data => {
      console.log('onPickerSelect:', data);
    }
  }
  return (
    <View>
      <Button title='initPicker' onPress={() => Picker.init(data)} />
      <Button title='showPicker' onPress={() => Picker.show()} />
    </View>
  );
};

export default MyPicker;
```

## 2. Link

|                                      | Is supported autolink  | Supported RN Version |
|--------------------------------------|-----------------------|----------------------|
| ~4.5.0 | Yes | 0.82 |
| ~4.4.0                               |  No                   |  0.77                |
| ~4.3.10                              |  Yes                  |  0.72                |
| <= 4.3.9-0.0.8@deprecated            |  No                   |  0.72                |

Projects using AutoLink need to be configured according to this document, AutoLink framework guide.：https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

If the version you are using supports Autolink and the project has integrated Autolink, you can skip the ManualLink configuration.

<details>
  <summary>ManualLink: this step is a guide to manually configure native dependencies.</summary>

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
- Directly link to the source code。

Method 1 (recommended): Use the HAR file.

> [!TIP] The HAR file is stored in the `harmony` directory in the installation path of the third-party library.

Open `entry/oh-package.json5` file and add the following dependencies:

```json
"dependencies": {
    "@react-native-ohos/Package_Name": "file:../../node_modules/@react-native-ohos/Package_Name/harmony/xxx.har"
    // NOTE: "@react-native-ohos/react-native-safe-area-context": "file:../../node_modules/@react-native-ohos/react-native-safe-area-context/harmony/safe_area.har"(Delete)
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

### 2.3 Configuring CMakeLists and Introducing PickerPackage

> If you are using version <= 4.3.9-0.0.8, please skip this chapter.

Open `entry/src/main/cpp/CMakeLists.txt` and add the following code:

```diff
+ set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")

# RNOH_BEGIN: manual_package_linking_1
add_subdirectory("../../../../sample_package/src/main/cpp" ./sample-package)
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-picker/src/main/cpp" ./picker)

# RNOH_BEGIN: manual_package_linking_1
+ target_link_libraries(rnoh_app PUBLIC rnoh_picker)
# RNOH_END: manual_package_linking_2
```

Open `entry/src/main/cpp/PackageProvider.cpp` and add the following code:

```diff
#include "RNOH/PackageProvider.h"
#include "generated/RNOHGeneratedPackage.h"
+ #include "PickerPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
        std::make_shared<RNOHGeneratedPackage>(ctx),
+       std::make_shared<PickerPackage>(ctx),
    };
}
```

### 2.4. Introducing PickerViewPackage to ArkTS

Open the `entry/src/main/ets/RNPackagesFactory.ts` file and add the following code:

```diff
  ...
+ import { PickerViewPackage } from "@react-native-ohos/react-native-picker/ts"

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
+  new PickerViewPackage(ctx),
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

### 3.1 Compatibility

This document is verified based on the following versions:

1. RNOH: 0.72.96; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
2. RNOH: 0.72.33; SDK: HarmonyOS NEXT B1; IDE: DevEco Studio: 5.0.3.900; ROM: Next.0.0.71;
3. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
4. RNOH: 0.82.1; SDK: HarmonyOS 6.0.1 Release SDK; IDE: DevEco Studio 6.0.1 Release; ROM: 6.0.0.120 SP7;

## 4. Properties

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

| Name | Description | Type | Required | Platform | HarmonyOS Support |
| --- |---------|---------| ------ | ----------- |-------------------|
|isLoop                | Whether the column content can be looped | boolean      | yes   |    Android   | yes               |
|pickerTextEllipsisLen | Starting ellipsis length of the text | number       | yes   |    Android   | yes<sup>changed in 4.5.0</sup> |
|pickerConfirmBtnText  | Text content of the confirm button | string       | yes   |iOS/Android  | yes               |
|pickerCancelBtnText   | Text content of the cancel button | string       | yes   |iOS/Android  | yes               |
|pickerTitleText       | Text content of the top title | string       | yes   |iOS/Android  | yes               |
|pickerConfirmBtnColor | Font color of the confirm button | array        | yes   |iOS/Android  | yes               |
|pickerCancelBtnColor  | Font color of the cancel button | array        | yes   |iOS/Android  | yes               |
|pickerTitleColor      | Font color of the top title | array        | yes   |iOS/Android  | yes               |
|pickerToolBarBg       | Background color of the top toolbar | array        | yes   |iOS/Android  | yes               |
|pickerBg              | Background color of the picker | array        | yes   |iOS/Android  | yes               |
|pickerToolBarFontSize | Font size of the top toolbar text | number       | yes   |iOS/Android  | yes               |
|wheelFlex             | Proportion of each column in the picker | array        | yes   |iOS/Android  | no                |
|pickerFontSize        | Font size of the picker content | number       | yes   |iOS/Android  | yes               |
|pickerFontColor       | Font color of the picker | array        | yes   |iOS/Android  | yes               |
|pickerFontFamily      | Font style of the picker | string       | no    |iOS/Android  | yes<sup>changed in 4.5.0</sup> |
|pickerRowHeight       | Row height of the picker | number       | yes   |iOS           | yes               |
|pickerData            | Data to be filled in the picker | array        |  no   |iOS/Android  | yes               |
|selectedValue         | Default selected value of the picker | array        |  no   |iOS/Android  | yes               |
|onPickerConfirm       | Callback triggered when the confirm button is clicked | function     |  no   |iOS/Android  | yes               |
|onPickerCancel        | Callback triggered when the cancel button is clicked | function     | no    |iOS/Android  | yes               |
|onPickerSelect        | Callback triggered when the picker selection changes | function     | no    |iOS/Android   | yes               |

## 5. Static Methods

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

| Name | Description | Type     | Required | Platform    | HarmonyOS Support |
| --- |----------|----------|----------|-------------|-------------------|
|init        |init and pass parameters to picker      | function | no       | iOS/Android | yes               |
|toggle      |show or hide picker                     | function | no       | iOS/Android | yes               |
|show        |show picker                             | function | no       | iOS/Android | yes               |
|hide        |hide picker                             | function | no       | iOS/Android | yes               |
|select      |select a row                            | function | no       | iOS/Android | yes                |
|isPickerShow|get status of picker, return a boolean  | function | no       | iOS/Android | yes               |

## 6. APIs 

## 7. Known Issues

- [ ] 当前picker是使用的TextPicker实现，TextPicker并未提供每列设置宽度的方法，因此暂不能支持wheelFlex。[issue#6](https://github.com/react-native-oh-library/react-native-picker/issues/6)

## 8. Others

1. Implement the `pickerTextEllipsisLen` property with reference to the Android effect; this property is not supported on iOS.
2. In the upstream community library, the implementations of the `select` and `isPickerShow` functions differ between Android and iOS. The OpenHarmony implementation is aligned with iOS.

## 9. License

This project is licensed under [The MIT License (MIT)](https://github.com/react-native-oh-library/react-native-picker/blob/sig/LICENSE).
