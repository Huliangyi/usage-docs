> Template version: v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-date-picker</code> </h1>
</p>

This project is based on [react-native-date-picker](https://github.com/react-native-oh-library/react-native-date-picker).

The repository of this third-party library has been migrated to Gitcode, and it supports direct download from npm. The new package name is: @react-native-ohos/react-native-date-picker. The version mapping is as follows:

| Third-party Library Name | Third-party Library Version | Release Information | Supported RN Version | Autolink | API Version | Community Baseline Version | npm Address |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-date-picker | ~ 5.2.0    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-datepicker/releases) | 0.82.* | Yes | API12+ | 5.2.0 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-date-picker) | 
| @react-native-ohos/react-native-date-picker | ~ 5.1.0    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-datepicker/releases) | 0.77.* | No | API12+ | 5.1.0 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-date-picker) | 
| @react-native-ohos/react-native-date-picker | ~ 5.0.6    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-datepicker/releases) | 0.72.* | Yes | API12+ | 5.0.6 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-date-picker) | 
| @react-native-oh-tpl/react-native-date-picker | <= 5.0.5@deprecated | [Github Releases(deprecated)](https://github.com/react-native-oh-library/react-native-date-picker/releases) | 0.72.* | No | API12+ | 5.0.5 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-date-picker) | 

## Installation and Usage

Go to the project directory and execute the following instruction:

<!-- tabs:start -->

#### **npm**

0.72
```bash
npm install @react-native-oh-tpl/react-native-date-picker
```

0.77/0.82
```bash
npm install @react-native-ohos/react-native-date-picker
```

#### **yarn**

0.72
```bash
yarn add @react-native-oh-tpl/react-native-date-picker
```

0.77/0.82
```bash
yarn add @react-native-ohos/react-native-date-picker
```

<!-- tabs:end -->

The following code shows the basic use scenario of the repository:

> [!WARNING] The name of the imported repository remains unchanged.

```js
import React, { useState } from 'react'
import { Button, View } from 'react-native'
import DatePicker from 'react-native-date-picker'

export default () => {
  const [date, setDate] = useState(new Date())
  const [open, setOpen] = useState(false)

  return (
    <View style={{flex:1, flexDirection:'column', justifyContent:'center'}}>
      <Button title="Open" onPress={() => setOpen(true)} />
      <DatePicker
        mode='date'
        modal
        open={open}
        date={date}
        onConfirm={(date) => {
          setOpen(false)
          setDate(date)
        }}
        onCancel={() => {
          setOpen(false)
        }}
      />
    </View>
  )
}


```

## 2. Link

|                     | Is supported autolink | Supported RN Version |
|---------------------|-----------------------|----------------------|
| ~5.2.0              | Yes                   |  0.82                |
| ~5.1.0              | No                    |  0.77                |
| ~5.0.6              | Yes                   |  0.72                |
| <= 5.0.5@deprecated | No                    |  0.72                |

Using AutoLink need to be configured according to this document, Autolink Framework Guide Documentation: https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

If the version you use supports Autolink and the project has been connected to Autolink, skip the ManualLink configuration.
<details>
  <summary>ManualLink: this step is a guide to manually configure native dependencies.</summary>

First, use DevEco Studio to open the HarmonyOS project harmony in the project directory.

### 2.1. Overrides RN SDK

To ensure the project relies on the same version of the RN SDK, you need to add an `overrides` field in the project's root `oh-package.json5` file, specifying the RN SDK version to be used. The replacement version can be a specific version number, a semver range, or a locally available HAR package or source directory.
 	 
For more information about the purpose of this field, please refer to the [official documentation](https://developer.huawei.com/consumer/en/doc/harmonyos-guides-V5/ide-oh-package-json5-V5#en-us_topic_0000001792256137_overrides).

```json
{
  "overrides": {
    "@rnoh/react-native-openharmony" : "./react_native_openharmony"
  }
}
```

### 2.2. Introducing Native Code

Currently, two methods are available:

- Use the HAR file.
- Directly link to the source code。

Method 1 (recommended): Use the HAR file.

> [!TIP] The HAR file is stored in the harmony directory in the installation path of the third-party library.

Open entry/oh-package.json5 file and add the following dependencies:

```json
"dependencies": {
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony",
    "@react-native-ohos/react-native-date-picker": "file:../../node_modules/@react-native-ohos/react-native-date-picker/harmony/date_picker.har"
  }
```

Click the sync button in the upper right corner.

Alternatively, run the following instruction on the terminal:

```bash
cd entry
ohpm install
```

Method 2: Directly link to the source code.

> [!TIP] For details, see [Directly Linking Source Code](/link-source-code.md).

### 2.3. Configure CMakeLists and introduce DatePickerPackage

> If you are using version <= 5.0.5, please skip this chapter.

Open entry/src/main/cpp/CMakeLists.txt  and add the following code:

```diff
project(rnapp)
cmake_minimum_required(VERSION 3.4.1)
set(RNOH_APP_DIR "${CMAKE_CURRENT_SOURCE_DIR}")
+ set(OH_MODULE "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")
set(RNOH_CPP_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../../../../../../react-native-harmony/harmony/cpp")

add_subdirectory("${RNOH_CPP_DIR}" ./rn)

# RNOH_BEGIN: add_package_subdirectories
add_subdirectory("../../../../sample_package/src/main/cpp" ./sample-package)

+ add_subdirectory("${OH_MODULE}/@react-native-ohos/react-native-date-picker/src/main/cpp" ./date_picker)

# RNOH_END: add_package_subdirectories

add_library(rnoh_app SHARED
    "./PackageProvider.cpp"
    "/RNOHAppNapiBridge.cpp"
)

target_link_libraries(rnoh_app PUBLIC rnoh)

# RNOH_BEGIN: link_packages
target_link_libraries(rnoh_app PUBLIC rnoh_sample_package)
+ target_link_libraries(rnoh_app PUBLIC rnoh_date_picker)
# RNOH_END: link_packages
```

Open entry/src/main/cpp/PackageProvider.cpp and add the following code:

```diff
#include "RNOH/PackageProvider.h"
#include "SamplePackage.h"
+ #include "DatePickerPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
      std::make_shared<SamplePackage>(ctx),
+     std::make_shared<DatePickerPackage>(ctx), 
    };
}
```

### 2.4. Introducing RNDatePicker Component to ArkTS

Find function buildCustomRNComponent(), which is usually located in entry/src/main/ets/pages/index.ets or entry/src/main/ets/rn/LoadBundle.ets, and add the following code:

```diff
  ...
+ import { RNDatePicker } from "@react-native-ohos/react-native-date-picker"

@Builder
export function buildCustomRNComponent(ctx: ComponentBuilderContext) {
  ...
+ if (ctx.componentName === RNDatePicker.NAME) {
+   RNDatePicker({
+        ctx: ctx.rnComponentContext,
+        tag: ctx.tag
+   })
+ }
 ...
}
...
```
> [!TIP] If the repository uses a mixed solution, the component name needs to be added.

Find the constant arkTsComponentNames in entry/src/main/ets/pages/index.ets or entry/src/main/ets/rn/LoadBundle.ets and add the component name to its array:

```diff
  ...
const arkTsComponentNames: Array<string> = [
  "SampleView",
  "GeneratedSampleView",
  "PropsDisplayer",
+ RNDatePicker.NAME, 
  ];
```

### 2.5. Introducing RNDatePickerPackage to ArkTS

Open the entry/src/main/ets/RNPackagesFactory.ts file and add the following code:

```diff
  ...
+ import {RNDatePickerPackage} from '@react-native-ohos/react-native-date-picker/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
    new SamplePackage(ctx),
+   new RNDatePickerPackage(ctx)
  ];
}
```
</details>

## 2.6. Running

Click the sync button in the upper right corner.

Alternatively, run the following instruction on the terminal:

```bash
cd entry
ohpm install
```

Then build and run the code.

## 3. Constraints

### 3.1. Compatibility

To use this repository, you need to use the correct React-Native and RNOH versions. In addition, you need to use the matching DevEco Studio and ROM.

Verified in the following versions:

1. RNOH: 0.72.96; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
2. RNOH: 0.72.33; SDK: HarmonyOS NEXT B1; IDE: DevEco Studio: 5.0.3.900; ROM: Next.0.0.71;
3. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
4. RNOH: 0.82.1; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

## 4. Properties

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

| props                   | Description                                                  | Type                                                        | Required | Platform | HarmonyOS Support |
| ----------------------- | ------------------------------------------------------------ | ----------------------------------------------------------- | -------- | -------- | ----------------- |
| date                    | The currently selected date   | Date                                                        | no       | all      | yes               |
| onDateChange            | Date change handler (Available only in inline mode)    | (date: Date) => void                                        | no       | all      | yes               |
| maximumDate             | Maximum selectable date. Example: new Date("2021-12-31")     | Date                                                        | no       | all      | yes               |
| minimumDate             | Minimum selectable date. Example: new Date("2021-01-01")     | Date                                                        | no       | all      | yes               |
| mode                    | The date picker mode. Optional values: "datetime", "date", "time" | 'date' \|'time' \| 'datetime'                             | yes      | all      | yes               |
| onConfirm               | Modal only: Date callback when user presses confirm button   | (date: Date) => void                                        | no       | all      | yes               |
| onCancel                | Modal only: Callback for when user presses cancel button or closing the modal by pressing outside it | () => void                                                  | no       | all      | yes               |
| is24hourSource          | Change how the 24h mode (am/pm) should be determined. Optional values: {'locale', 'device'} (Android only, default: 'device') | 'locale' \| 'device'                                      | no       | all      | no                |
| modal                   | Boolean indicating if modal should be used. Default: "false". When enabled, the other modal props needs to be used | boolean                                                     | no       | all      | yes               |
| open                    | Modal only: Boolean indicating if modal should be open     | boolean                                                     | no       | all      | yes               |
| minuteInterval          | The interval at which minutes can be selected. Optional values: 1, 2, 3, 4, 5, 6, 10, 12, 15, 20, 30 | 1 \| 2 \| 3 \| 4 \| 5 \| 6 \|  10 \|  12 \| 15 \|  20 \| 30 | no       | all      | no                |
| title                   | Modal only: Title text. Can be set to null to remove text    | string                                                      | no       | all      | no                |
| confirmText             | Modal only: Confirm button text                              | string                                                      | no       | all      | no                |
| cancelText              | Modal only: Cancel button text                               | string                                                      | no       | all      | no                |
| theme                   | Modal only: The theme of the modal. Optional values: "light", "dark", "auto". Defaults to "auto" | 'light' \| 'dark' \| 'auto'                                 | no       | all      | no                |
| buttonColor             | Color of the confirm and cancel buttons (Android modal only) | string                                                      | no       | Android  | no                |
| dividerColor            | Color of the divider / separator (Android only)              | string                                                      | no       | Android  | no                |
| onStateChange           | Spinner state change handler. Triggered on changes between "idle" and "spinning" state (Android inline only) | (state: 'spinning' \| 'idle') => void                       | no       | Android  | no                |
| locale                  | The locale for the date picker. Changes language, date order and am/pm preferences. Value needs to be a Locale ID (e.g. "zh-CN", "en-US") | string                                                      | no       | all      | no                |
| timeZoneOffsetInMinutes | Timezone offset in minutes (default: device's timezone)      | number                                                      | no       | all      | no                |


## 5. Known Issues
 
- [ ] confirmText property is not supported. [issue#11](https://github.com/react-native-oh-library/react-native-date-picker/issues/11)
- [ ] cancelText property is not supported. [issue#12](https://github.com/react-native-oh-library/react-native-date-picker/issues/12)
- [ ] theme property is not supported. [issue#13](https://github.com/react-native-oh-library/react-native-date-picker/issues/13)
- [ ] locale property is not supported. [issue#17](https://github.com/react-native-oh-library/react-native-date-picker/issues/17)
- [ ] timeZoneOffsetInMinutes property is not supported. [issue#18](https://github.com/react-native-oh-library/react-native-date-picker/issues/18)
- [ ] When modal is false and mode is datetime, HarmonyOS does not support the inline datetime component. [issue#22](https://github.com/react-native-oh-library/react-native-date-picker/issues/22)
- [ ] is24hourSource property is not supported. [issue#30](https://github.com/react-native-oh-library/react-native-date-picker/issues/30)
- [ ] minuteInterval property is not supported. [issue#34](https://github.com/react-native-oh-library/react-native-date-picker/issues/34)

## 6. Others

- The third-party library encapsulates the ArkUI DatePicker component, which has some specific behaviors. Please refer to the [Official Description](https://developer.huawei.com/consumer/en/doc/harmonyos-references-V13/ts-basic-components-datepicker-V13#datepickeroptions%E5%AF%B9%E8%B1%A1%E8%AF%B4%E6%98%8E). Dates that slide out of the set range will not bounce back until the trailing animation ends.

## 7. License

This project is licensed under [The MIT License (MIT)](https://github.com/henninghall/react-native-date-picker/blob/master/LICENSE).
