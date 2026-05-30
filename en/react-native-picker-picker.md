> 文档模板：v0.4.1

# <center>@react-native-picker/picker</center>

This project is based on [@react-native-picker/picker](https://github.com/react-native-picker/picker) develop。

| Name | Version | Release Information | Supported RN Version | Supported Autolink | Compile API Version | Community Baseline Version | npm Address     |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/picker   | ~2.10.2             | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_picker/releases) | 0.61.*     | No       | API12+      | 2.11.1       | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/picker) |

## Introduction

@react-native-picker/picker is used select one item from multiple sub-items.

## Installation and Usage

Go to the project directory and execute the following instruction:

**npm**

```bash
npm install @react-native-ohos/picker
```

**yarn**

```bash
yarn add @react-native-ohos/picker
```

## Link

|   Version                      | Supported Autolink	 | Supported RN Version |
|--------------------------------------|-----------------|------------|
| ~ 2.10.2                             |  No              |  0.61     |

Projects using AutoLink need to be configured according to this document, AutoLink framework guide:https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

If the version you are using supports Autolink and the project has integrated Autolink, you can skip the ManualLink configuration.

<details>
  <summary>ManualLink: This step provides guidance for manually configuring native dependencies. </summary>

Open the `harmony` directory of the HarmonyOS project in DevEco Studio.

### 1. Overrides RN SDK

To ensure the project relies on the same version of the RN SDK, you need to add an `overrides` field in the project's root `oh-package.json5` file, specifying the RN SDK version to be used. The replacement version can be a specific version number, a semver range, or a locally available HAR package or source directory.

For more information about the purpose of this field, please refer to the [official documentation](https://developer.huawei.com/consumer/en/doc/harmonyos-guides-V5/ide-oh-package-json5-V5#en-us_topic_0000001792256137_overrides).

```json
{
  "overrides": {
    "@rnoh/react-native-openharmony": "^0.77.64" // ohpm version
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony.har" // a locally available
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony" // source code directory
  }
}
```

### 2. Introducing Native Code

Currently, two methods are available:

- Use the HAR file.
- Directly link to the source code.

Method 1 (recommended): Use the HAR file.

> [!TIP] The HAR file is stored in the `harmony` directory in the installation path of the third-party library.

Open `entry/oh-package.json5` file and add the following dependencies:

```json
"dependencies": {
    "@react-native-ohos/picker": "file:../../node_modules/@react-native-ohos/picker/harmony/picker.har",
  }
```

Click the `sync` button in the upper right corner.

Alternatively, run the following instruction on the terminal:

```bash
cd entry
ohpm install
```

Method 2: Directly link to the source code.

> [!TIP] For details, see [Directly Linking Source Code]([/link-source-code.md](https://gitcode.com/OpenHarmony-RN/usage-docs/blob/master/zh-cn/link-source-code.md)).

### 3. Configuring CMakeLists and Introducing PickerPackage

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
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/picker/src/main/cpp" ./picker)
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
+ target_link_libraries(rnoh_app PUBLIC rnoh_picker)
# RNOH_END: manual_package_linking_2
```

Open `entry/src/main/cpp/PackageProvider.cpp` and add the following code:

```diff
#include "RNOH/PackageProvider.h"
#include "SamplePackage.h"
+ #include "PickerPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
      std::make_shared<SamplePackage>(ctx),
+     std::make_shared<PickerPackage>(ctx)
    };
}
```
### 4. Introduce RNCPickerPackage on the ArkTs side

Open the `entry/src/main/ets/RNPackagesFactory.ts` file and add the following code:

```diff
  ...
+ import { RNCPickerPackage } from '@react-native-ohos/picker/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
+    new RNCPickerPackage(ctx)
  ];
}
```

### 5. Introducing picker Component to ArkTS

Find `function buildCustomRNComponent()`, which is usually located in `entry/src/main/ets/pages/index.ets` or `entry/src/main/ets/rn/LoadBundle.ets`, and add the following code:

```diff
  ...
+ import { RNCPicker, PICKER_TYPE } from "@react-native-ohos/picker"

 @Builder
 export function buildCustomRNComponent(ctx: ComponentBuilderContext) {
  ...
+ if (ctx.componentName === PICKER_TYPE) {
+   RNCPicker({
+     ctx: ctx.rnComponentContext,
+     tag: ctx.tag
+   })
+ }
...
}
...
```

Find the constant `arkTsComponentNames` in `entry/src/main/ets/pages/index.ets` or `entry/src/main/ets/rn/LoadBundle.ets` and add the component name to the array.

```diff
const arkTsComponentNames: Array<string> = [
  SampleView.NAME,
+ PICKER_TYPE
  ];
```

</details>

###  Running

Click the `sync` button in the upper right corner.

Alternatively, run the following instruction on the terminal:

```bash
cd entry
ohpm install
```

Then build and run the code.


## Constraints

### Compatibility

Verified in the following versions: 

1. RNOH: 0.61; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

## Usage example

The following code shows the basic use scenario of the repository:

> [!WARNING] The name of the imported repository remains unchanged.

```javascript
import * as React from "react";
import { Picker } from "picker";

import { View } from "react-native";

export const PickerExample = ()=>{
  const [selectedLanguage, setSelectedLanguage] = React.useState();

  return (
    <View style={{backgroundColor:"#fff",padding:40}}>
      <Picker
        selectedValue={selectedLanguage}
        onValueChange={(itemValue, itemIndex) => setSelectedLanguage(itemValue)}>
        <Picker.Item label="Java" value="java" />
        <Picker.Item label="JavaScript" value="js" />
      </Picker>
    </View>
  )
}
```

## Instructions for Use
**Select one item**
```javascript
  <Picker
    selectedValue={selectedLanguage}
    onValueChange={(itemValue, itemIndex) => setSelectedLanguage(itemValue)}>
    <Picker.Item label="Java" value="java" />
    <Picker.Item label="JavaScript" value="js" />
  </Picker>
```

## Interface Description

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

### API
| Name | Params | Return | Required | Platform | HarmonyOS Support | Description  |
|--------|-----|-------|-------|--------|-----|-----------------|
| `blur` | NativeSyntheticEvent<TargetedEvent> | void | No | Android | No | Called when picker is blurred |
| `focus` | NativeSyntheticEvent<TargetedEvent> | void | No | Android | No | Called when picker is focused |

## 4. Properties

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

### PickerProps

| Name | Type | Required | Platform | HarmonyOS Support | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `onValueChange` | function | No | All | Yes | Callback for when an item is selected. |
| `selectedValue` | any | No | All | Yes | Value matching value of one of the items. Can be a string or an integer. |
| `style` | pickerStyleType | No | All | Yes | NA |
| `testID` | string | No | All | Yes | Used to locate this view in end-to-end tests. |
| `enabled` | boolean | No | Android, Web, Windows | Yes | If set to false, the picker will be disabled, i.e. the user will not be able to make a selection. |
| `mode` | enum('dialog', 'dropdown') | No | Android | No | On Android, specifies how to display the selection items when the user taps on the picker |
| `dropdownIconColor` | ColorValue | No | Android | No | On Android, specifies color of dropdown triangle. |
| `dropdownIconRippleColor` | ColorValue | No | Android | No | On Android, specifies ripple color of dropdown triangle. |
| `prompt` | string | No | Android | No | Prompt string for this picker, used on Android in dialog mode as the title of the dialog. |
| `itemStyle` | [text styles](https://reactnative.dev/docs/text-style-props) | No | iOS, Windows | partially | Style to apply to each of the item labels. |
| `numberOfLines` | number | No | Android, iOS | No | On Android & iOS, used to truncate the text with an ellipsis after computing the text layout. |
| `onBlur` | function | No | Android | No | NA |
| `onFocus` | function | No | Android | No | NA |
| `selectionColor` | ColorValue | No | iOS | Yes | Color to apply to the selection indicator. |
| `themeVariant` | enum('light', 'dark') | No | iOS | No | NA |

### PickerItemProps

| Name | Type | Required | Platform | HarmonyOS Support | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `label` | string | Yes | All | Yes | Displayed value on the Picker Item. |
| `value` | number,string | Yes | All | Yes | Actual value on the Pickmodeler Item. |
| `color` | ColorValue | No | All | No | Displayed color on the Picker Item. |
| `fontFamily` | string | No | All | No | Displayed fontFamily on the Picker Item. |
| `style` | ViewStyleProp | No | Android | No | Style to apply to individual item labels. |
| `enabled` | boolean | No | Android | No | If set to false, the specific item will be disabled, i.e. the user will not be able to make a selection. |
| `contentDescription` | string | No | Android | No | Sets the content description to the Picker Item. |

## Known Issues

- [ ] The `numberOfLines` property is not supported.[issue#2](https://github.com/react-native-oh-library/picker/issues/2)
- [ ] `color` and `fontFamily` in `PickerItemProps` are not supported.(OpenHarmony's Picker component does not support styling individual `PickerItem` separately.) [issue#21](https://github.com/react-native-oh-library/picker/issues/21)
- [ ] The `themeVariant` property is not supported. [issue#22](https://github.com/react-native-oh-library/picker/issues/22)
- [ ] `itemStyle` does not support setting `textAlign`.(Not supported by OpenHarmony's Picker.)[issue#23](https://github.com/react-native-oh-library/picker/issues/23)

## Other
  
## Directory Structure
````
/rntpc_picker  # Project root directory
├── harmony                   # HarmonyOS adaptation code
│    └─ picker.har          # Har
│    └─ picker              # HarmonyOS Adaptation Core Code
│          └─ index.ets       # entry file   
│          └─ src/main/ets  
│              └─ RNCPicker.ets  # Main Function Implementation   
├── js                  
│    └─ RNCPickerNativeComponent.js  # entry file       
├── README.md      # Chinese installation and usage instructions
├── README_en.md   # English installation and usage instructions                    
````
  
## Contribution code

Any issues found during use can be submitted as an [Issue](https://gitcode.com/openharmony-sig/rntpc_picker/issues), and of course, [PR](https://gitcode.com/openharmony-sig/rntpc_picker/pulls) submissions are also welcome.
  
## License

This project is licensed under [The MIT License (MIT)](https://gitcode.com/openharmony-sig/rntpc_picker/blob/master/LICENSE) ，Please enjoy and participate freely in open source.
