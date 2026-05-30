> Template version: v0.4.1

# <center>@react-native-community/datetimepicker</center>

This project is based on [@react-native-community/datetimepicker](https://github.com/react-native-datetimepicker/datetimepicker).

| Name | Version | Release Information | Supported RN Version | Supported Autolink | Compile API Version | Community Baseline Version | npm Address     |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/datetimepicker |  ~8.3.0-0.61.1   | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_datetimepicker/releases) | 0.61.* | No | API12+ | 8.3.0 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/datetimepicker) |

## Introduction

React native app is used to pick date & time.

## Installation and Usage

Projects using the RNOH0.61 framework need to be configured according to this document. RNOH0.61 Framework Guidance Document: https://gitcode.com/CPF-RN/usage-docs/blob/br_rnoh0.61/en/rnoh0.61_usage.md

Go to the project directory and execute the following instruction:

**npm**

```bash
npm install @react-native-ohos/datetimepicker
```

**yarn**

```bash
yarn add @react-native-ohos/datetimepicker
```

## Link

|  Version                           | Supported Autolink	 | Supported RN Version |
|--------------------------------------|-----------------|------------|
| ~8.3.0-0.61.1                       |  No              |  0.61     |

Projects using AutoLink need to be configured according to this document, AutoLink framework guide:https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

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
    "@react-native-ohos/datetimepicker": "file:../../node_modules/@react-native-ohos/datetimepicker/harmony/datetimepicker.har"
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

### 3. Configuring CMakeLists and Introducing DateTimePickerPackage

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
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/datetimepicker/src/main/cpp" ./datetimepicker)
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
+ target_link_libraries(rnoh_app PUBLIC rnoh_datetime_picker)
# RNOH_END: manual_package_linking_2
```

Open `entry/src/main/cpp/PackageProvider.cpp` and add the following code:

```diff
#include "RNOH/PackageProvider.h"
#include "SamplePackage.h"
+ #include "DateTimePickerPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
      std::make_shared<SamplePackage>(ctx),
+     std::make_shared<DateTimePickerPackage>(ctx),
    };
}
```
### 4.Introducing DateTimePicker Component to ArkTS

Find `function buildCustomRNComponent()`, which is usually located in `entry/src/main/ets/pages/index.ets` or `entry/src/main/ets/rn/LoadBundle.ets`, and add the following code:

```diff
  ...
+ import { RNDateTimePicker, DATETIME_PICKER_VIEW_TYPE } from "@react-native-ohos/datetimepicker"

@Builder
export function buildCustomRNComponent(ctx: ComponentBuilderContext) {
  ...
+ if (ctx.componentName === DATETIME_PICKER_VIEW_TYPE) {
+   RNDateTimePicker({
+     ctx: ctx.rnComponentContext,
+     tag: ctx.tag,
+   })
+ }
 ...
}
...
```

> [!TIP] If the repository uses a mixed solution, the component name needs to be added.

Find the constant `arkTsComponentNames` in `entry/src/main/ets/pages/index.ets` or `entry/src/main/ets/rn/LoadBundle.ets` and add the component name to the array.

```diff
const arkTsComponentNames: Array<string> = [
  SampleView.NAME,
  GeneratedSampleView.NAME,
  PropsDisplayer.NAME,
+ DATETIME_PICKER_VIEW_TYPE
];
```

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
import React, { useState } from 'react'
import DateTimePicker from '@react-native-community/datetimepicker';
import { SafeAreaView, Button, Text } from 'react-native'

export const MDatetimepicker = () => {
  const [date, setDate] = useState(new Date(new Date()));
  const [mode, setMode] = useState('date');
  const [show, setShow] = useState(false);

  const onChange = (event: any, selectedDate: any) => {
    const currentDate = selectedDate;
    setShow(false);
    setDate(currentDate);
  };

  const showMode = (currentMode: React.SetStateAction<string>) => {
    setShow(true);
    setMode(currentMode);
  };

  const showDatepicker = () => {
    showMode('date');
  };

  const showTimepicker = () => {
    showMode('time');
  };

  return (
    <SafeAreaView>
      <Button onPress={showDatepicker} title="Show date picker!" />
      <Button onPress={showTimepicker} title="Show time picker!" />
      <Text>selected: {date.toLocaleString()}</Text>
      {show && (
        <DateTimePicker
          mode={mode}//partially (only support date/time module)
          style={{ width: 180, height: 80, backgroundColor: '#FFFFDD' }}
          display='default' //partially (support "default", "spinner", "compact", "inline")
          onChange={onChange}//partially (only support type of set)
          value={date}
          is24Hour={true} 
          disabled={false} 
          textColor={'#FFFFFF'}
        />
      )}
    </SafeAreaView>
  );
};
```

## Instructions for Use
**pick date & time**
```javascript
  <DateTimePicker
    mode={mode}//partially (only support date/time module)
    style={{ width: 180, height: 80, backgroundColor: '#FFFFDD' }}
    display='default' //partially (support "default", "spinner", "compact", "inline")
    onChange={onChange}//partially (only support type of set)
    value={date}
    is24Hour={true} 
    disabled={false} 
    textColor={'#FFFFFF'}
  />
```

## Properties

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

For details, please refer to the [datetimepicker official documentation](https://github.com/react-native-datetimepicker/datetimepicker)

| Name | Type | Required | Platform | HarmonyOS Support | Description  |
|--------|--------------------|----------|----------|-----------------|-------------------|
| mode | string | No | All | partially (only supports date/time modes) | Defines the type of the picker |
| style | object | No | IOS only | yes | Sets style directly on picker component. |
| display | string   | No | All | partially (supports "default",<br/>"spinner", "compact", "inline") | Defines the visual display of the picker. The default value is "default". |
| design | string | No | Android only | No  | Defines whether the picker should use Material 3 components or the default picker. The default value is "default". |
| initialInputMode | string | No | Android only | No | Only takes effect when design is "material". Allows setting the initial input mode of the picker. |
| title | string   | No | Android only | No | Only takes effect when design is "material". Allows setting the title of the picker dialog. |
| fullscreen | boolean | No | Android only | No | Only takes effect when design is "material". Allows setting the date picker dialog to display in fullscreen. |
| onChange | function | No | All | partially (only supports event type 'set') | Date change handler. |
| value | Date | Yes | All | partially (only supports dynamic setting when mode=date and<br/>display=spinner) | Defines the date or time value used in the component. |
| is24Hour | boolean | No | Windows and Android only | yes | Allows changing of the time picker to a 24-hour format. |
| maximumDate | Date | No | All | partially (only supported when mode=date and<br/>display=spinner) | Defines the maximum date that can be selected |
| minimumDate | Date | No | All | partially (only supported when mode=date and<br/>display=spinner) | Defines the minimum date that can be selected. |
| disabled | boolean | No | IOS only | yes | If true, the user won't be able to interact with the view. |
| textColor | string   | No | IOS only | partially (only supported when mode=date and<br/>display=compact) | Allows changing of the textColor of the date picker. |
| timeZoneName | string   | No | iOS and Android only | yes | Allows changing of the time zone of the date picker. By default, <br/>it uses the device's time zone.<br/> Use the time zone name from the IANA (TZDB) database name in https://en.wikipedia.org/wiki/List_of_tz_database_time_zones. |
| timeZoneOffsetInMinutes | number | No | iOS and Android only | No | Allows changing of the time zone of the date picker.<br/> By default, it uses the device's time zone.<br/> We strongly recommend using timeZoneName prop instead; <br/>this prop has known issues in the android implementation (eg. #528). |
| timeZoneOffsetInSeconds | number   | No | Windows only | No | Allows changing of the time zone of the date picker. <br/>By default, it uses the device's time zone. |
| dayOfWeekFormat | string   | No | Windows only | No | Sets the display format for the day of the week headers.<br/> Reference: https://docs.microsoft.com/en-us/uwp/api/windows.<br/>ui.xaml.controls.calendarview.dayofweekformat?view=winrt-18362#remarks |
| dateFormat | string   | No | Windows only | No | Sets the display format for the date value in the picker's <br/>text box. Reference: https://docs.microsoft.com/en-us/uwp/api/windows.globalization.datetimeformatting.datetimeformatter?view=winrt-18362#examples |
| firstDayOfWeek | number   | No | Android and Windows only | No | Indicates which day is shown as the first day of the week. |
| accentColor | string | No | iOS only | No | Allows changing the accentColor (tintColor) of the date picker. <br/>Has no effect when display is "spinner". |
| themeVariant | string   | No | iOS only | No | Allows overriding system theme variant (dark or light mode) <br/>used by the date picker. However,<br/> we recommend that you instead control the theme of the whole application using react-native-theme-control. |
| locale | string | No | iOS only | No | Allows changing the locale of the component. <br/>This affects the displayed text and the date / time formatting. <br/>By default, the device's locale is used.<br/> Please note using this prop is discouraged due to not working <br/>reliably in all picker modes. Prefer localization as documented in Localization note. |
| positiveButton |  Object   | No | Android only | No | Set the positive button label and text color. |
| neutralButton | Object | No | Android only | No | Allows displaying neutral button on picker dialog. <br/>Pressing button can be observed in onChange handler<br/> as event.type === 'neutralButtonPressed' |
| negativeButton | Object   | No | Android only | No | Set the negative button label and text color. |
| minuteInterval | number | No | All | No | The interval at which minutes can be selected. <br/>Possible values are: 1, 2, 3, 4, 5, 6, 10, 12, 15, 20, 30On<br/> Windows, this can be any number between 0-59. |
| testID | string   | No | All | Yes | Usually used by app automation frameworks. <br/>Fully supported on iOS.<br/> On Android, only supported for mode="date". |
| ViewProps | Object   | No | iOS only | No | On iOS, you can pass any View props to the component.<br/> Given that the underlying component is a native view, <br/>not all of them are guaranteed to be supported,<br/> but testID and onLayout are known to work. |
| onError | function | No | Android only | No | Callback that is called when an error occurs inside <br/>the date picker native code (such as null activity). |
| startOnYearSelection<sup>8.6.1+</sup> | boolean | No | Android only | partially (only supported when mode=date and display=compact) | If true, the date picker will open with the year selector first. |

## Known Issues
- [ ] interface not support : [issue#20](https://github.com/react-native-oh-library/datetimepicker/issues/20#issue-2390348970)

## Other
  
## Directory Structure
````
/rntpc_datetimepicker    # Project root directory
├── harmony              # HarmonyOS adaptation code
│    └─ datetimepicker.har              # Har
│    └─ datetimepicker                  # HarmonyOS Adaptation Core Code
│          └─ index.ets                 # entry file   
│          └─ src/main/ets  
│              └─ RNDateTimePicker.ets  # Main Function Implementation   
├── src                  
│    └─ specs 
|         └─ NativeComponentDateTimePicker.js  # entry file 
├── README.md      # Chinese installation and usage instructions
├── README_en.md   # English installation and usage instructions                    
````
  
## Contribution code

Any issues found during use can be submitted as an [Issue](https://gitcode.com/openharmony-sig/rntpc_datetimepicker/issues), and of course, [PR](https://gitcode.com/openharmony-sig/rntpc_datetimepicker/pulls) submissions are also welcome.
  
## License

This project is licensed under [The MIT License (MIT)](https://github.com/react-native-datetimepicker/datetimepicker/blob/master/LICENSE.md) ，Please enjoy and participate freely in open source.
