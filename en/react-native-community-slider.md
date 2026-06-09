> Template version: v0.4.1

# <center>@react-native-community/slider</center>

This project is based on [react-native-slider](https://github.com/callstack/react-native-slider).

| Third-party Library Name | Third-party Library Version | Release Information | Supported RN Versions | Autolink | Compiled API Version | Community Baseline Version | npm Address |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/slider | ~ 5.0.1     | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-slider/releases) | 0.61.* | No | API12+ | 5.0.0 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/slider ) |

## Introduction

React native slider is a slider component that allows users to select within a numerical range by dragging and dropping.

## Installation and Usage

Projects using the RNOH0.61 framework need to be configured according to this document. RNOH0.61 Framework Guidance Document: https://gitcode.com/CPF-RN/usage-docs/blob/br_rnoh0.61/en/rnoh0.61_usage.md

Go to the project directory and enter the following command:

**npm**

```bash
npm install @react-native-ohos/slider
```

**yarn**

```bash
yarn add @react-native-ohos/slider
```

## Link

|                                      | Supports Autolink | RN Framework Version |
|--------------------------------------|-------------------|----------------------|
| ~ 5.0.1                              |  No             |  0.61     |

Projects using AutoLink need to configure according to this document. Autolink framework guidance document: https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

First, you need to use DevEco Studio to open the HarmonyOS project `harmony` in the project.

### 1. Overrides RN SDK

To make the project depend on the same version of RN SDK, you need to add the overrides field in the `oh-package.json5` file in the project root directory, pointing to the RN SDK version that the project needs to use. The replacement version can be a specific version number, a fuzzy version, or a local HAR package or source code directory.

For more information about this field, please refer to the [official explanation](https://developer.huawei.com/consumer/en/doc/harmonyos-guides-V5/ide-oh-package-json5-V5#en-us_topic_0000001792256137_overrides)

```json
{
  "overrides": {
    "@rnoh/react-native-openharmony": "^0.77.64" // ohpm online version
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony.har" // Points to the local har package path
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony" // Points to the source code path
  }
}
```

### 2. Import Native Code

Currently, there are two methods:

- Import through har package;
- Directly link source code.

Method 1: Import through har package (Recommended)

> [!TIP] The har package is located in the `harmony` folder under the third-party library installation path.

Open `entry/oh-package.json5` and add the following dependencies

```json
"dependencies": {
    "@react-native-ohos/slider": "file:../../node_modules/@react-native-ohos/slider/harmony/slider.har"
  }
```

Click the `sync` button in the upper right corner

Or execute in the command line terminal:

```bash
cd entry
ohpm install
```

Method 2: Directly link source code

> [!TIP] If you need to use direct source code linking, please refer to the [Direct Source Code Linking Explanation](/link-source-code.md)

### 3. Configure CMakeLists and Import SliderPackge

Open `entry/src/main/cpp/CMakeLists.txt` and add:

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
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/slider/src/main/cpp" ./slider)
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
+ target_link_libraries(rnoh_app PUBLIC rnoh_slider)
# RNOH_END: manual_package_linking_2
```

Open `entry/src/main/cpp/PackageProvider.cpp` and add:

```diff
#include "RNOH/PackageProvider.h"
#include "SamplePackage.h"
+ #include "SliderPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
      std::make_shared<SamplePackage>(ctx),
+     std::make_shared<SliderPackage>(ctx)
    };
}
```

### 4. Import slider component on ArkTs side

Find the **function buildCustomComponent()**, generally located in `entry/src/main/ets/pages/index.ets` or `entry/src/main/ets/rn/LoadBundle.ets`, and add:

```diff
  ...
+ import { RNCSlider, SLIDER_TYPE } from "@react-native-ohos/slider"

@Builder
export function buildCustomRNComponent(ctx: ComponentBuilderContext) {
  ...
+ if (ctx.componentName === SLIDER_TYPE) {
+   RNCSlider({
+     ctx: ctx.rnComponentContext,
+     tag: ctx.tag,
+   })
+ }
 ...
}
```

> [!TIP] This library uses a mixed solution, so you need to add the component name.

In `entry/src/main/ets/pages/index.ets` or `entry/src/main/ets/rn/LoadBundle.ets`, find the constant `arkTsComponentNames` and add the component name to its array

```diff
const arkTsComponentNames: Array<string> = [
  SampleView.NAME,
  GeneratedSampleView.NAME,
  PropsDisplayer.NAME,
+ SLIDER_TYPE
  ];
```

## Running

Click the `sync` button in the upper right corner

Or execute in the command line terminal:

```bash
cd entry
ohpm install
```

Then compile and run.

## Constraints and Limitations

### Compatibility

The content of this document is verified based on the following versions:

1. RNOH: 0.61; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

## Usage Example

The following code demonstrates the basic usage scenarios of this library:

> [!WARNING] When using, the imported library name remains unchanged.

```javascript
import Slider from "@react-native-community/slider"
import { View } from 'react-native'

export default function SliderExample() {
    return (
        <View style={{ backgroundColor: 'red', width: 200, height: 100 }}>
            <Slider
                style={{ width: 200, height: 40 }}
                minimumValue={0}
                maximumValue={1}
                minimumTrackTintColor="#FFFFFF"
                maximumTrackTintColor="#000000"
            />
        </View>
    );
};
```

### Slider Component Properties

| Name | Parameter Type | Required | Platform | HarmonyOS Platform Support | Description |
| ----------------------- | ------------------------ | -------------------------------------------- | ---- | ------------ | ----------------- |
| `style`         |  View.style  | No   | All | Yes       | Used to set the style and layout of `Slider`. See `StyleSheet.js` and `ViewStylePropTypes.js`.    |
| `disabled`      |  bool    | No   | All | Yes     | If true, the user cannot move the slider.<br/>Default value is false. |
| `maximumValue`      |  number      | No   | All | Yes       | Initial maximum value of the slider.<br/>Default value is 1.                      |
| `minimumTrackTintColor` |  [color](https://reactnative.dev/docs/colors) | No   | All | Yes       | Color of the track to the left of the slider button.<br/>On iOS, it overrides the default blue gradient image.  |
| `minimumValue`      |  number      | No   | All | Yes       | Initial minimum value of the slider.<br/>Default value is 0.       |
| `lowerLimit`        |  number      | No   | Android, iOS | Yes      | Slide lower limit. Users cannot slide below this limit.              |
| `upperLimit`        |  number      | No   | Android, iOS | Yes        | Slide upper limit. Users cannot slide above this limit.              |
| `onSlidingStart`    |  function    | No   | All | Yes       | Callback function called when the user starts dragging the slider.<br/>The initial value is passed as a parameter to the callback handler.       |
| `onSlidingComplete`     |  function    | No   | All | Yes       | Callback function called when the user releases the slider, regardless of whether the value has changed.<br/>The current value is passed as a parameter to the callback handler.    |
| `onValueChange`     | function    | No   | All | Yes       | Callback function continuously called when the user drags the slider.| 
| `step`          |  number      | No   | All | Yes       | Step value of the slider. This value should be between 0 and (maximumValue - minimumValue). Default value is 0.<br/>On Windows operating system, the default value is 1% of the slider range (from `minimumValue` to `maximumValue`).       |
| `maximumTrackTintColor` |  [color](https://reactnative.dev/docs/colors) | No   | All | Yes       | Color of the track to the right of the slider button.<br/>On iOS, it overrides the default gray gradient image.        |
| `value`         | number      | No   | All | Yes       | Write-only property representing the slider value. Can be used to programmatically control the position of the slider thumb. Inputting once at the beginning still serves as the initial value. Changing the value programmatically does not trigger any events.<br/>This value should be between minimumValue and maximumValue, default values are 0 and 1 respectively. Default value is 0.<br/>_This is not a controlled component_, so there is no need to update the value during dragging. | 
| `tapToSeek`         |  bool    | No   | iOS      | No        | Allows setting the thumb position by clicking the slider track.<br/>On iOS, defaults to false. Not effective on Android or Windows.       |
| `inverted`      | bool    | No   | All | Yes       | Inverts the slider direction.<br/>Default value is false.  | 
| `vertical`      | bool    | No   | Windows      | Yes       | If set to `true`, changes the slider direction to vertical.<br/>Default value is false.   | 
| `thumbTintColor`    | [color](https://reactnative.dev/docs/colors) | No   | Android      | Yes       | Color of the foreground slider handle.<br/>**Note:** This property overrides the setting of the `thumbImage` property, which means that if both `thumbImage` and `thumbTintColor` are set, the image used for the thumb may not display correctly!|
| `maximumTrackImage`     |  Image<br/>.propTypes<br/>.source         | No   | iOS      | No        | Assigns the maximum track image. Only static images are supported. The leftmost pixel of the image is stretched to fill the track.              |
| `minimumTrackImage`     |  Image<br/>.propTypes<br/>.source         | No   | iOS      | No        | Assigns the minimum track image. Only static images are supported. The rightmost pixel of the image is stretched to fill the track.             |
| `thumbImage`        | Image<br/>.propTypes<br/>.source         | No   | All | Yes       | Sets the image for the thumb. Only static images are supported. Needs to be a URI of a local or network image; base64-encoded SVG is not supported.     | 
| `trackImage`        |  Image<br/>.propTypes<br/>.source         | No   | iOS      | No        | Assigns a single image to the track. Only static images are supported. The center pixel of the image is stretched to fill the track.         |
| `ref`           |  MutableRefObject                     | No   | web      | No        | Reference object. |
| `View`          |          |      |      |  |[Inherited `View` properties...](https://github.com/facebook/react-native-website/blob/master/docs/view.md#props)      |
| `StepMarker` |  FC\<MarkerProps\> | No | iOS, Android, Windows | Yes | Used to render each step on the track, allowing dynamic style changes for the step based on slider position. |
| `renderStepNumber` | bool | No | iOS, Android, Windows | Yes | Enables step number display functionality. Step numbers are displayed below the track. |

### StepMarker Parameters

The custom component is rendered on each step of the slider, including the slider's thumb and the remaining steps along the slider's full length. This StepMarker property accepts a custom component and provides the following parameters:

| Name | Parameter Type | Required | Platform | OpenHarmony Platform Support | Description |
|----------------------------- |--------------------|--------------|------|------------------|---------------|
| stepMarked   |  boolean | No  |	iOS, Android, Windows|Yes| Identifies whether the current step is the slider's position. If the user drags or clicks this step, the slider will move here and the stepMarked parameter will become true. Can be used to distinguish rendering custom slider components or custom step markers.|
| currentValue | number  | No       | iOS, Android, Windows | Yes | Contains the numerical value of the slider's current position. Can be used to display the slider's numerical value on the step marker, or to render different variants of step markers based on the slider's position.|
| index        | number  | No       | iOS, Android, Windows | Yes               | The rendering index number of the current custom step marker instance. Can be used to display the step sequence number within the step marker, or to render multiple variants of step markers based on their position on the track. |
| min          | number  | No       | iOS, Android, Windows | Yes               | The minimum value of the slider, same as the minimumValue attribute, defaults to the same value if not set. |
| max          |  number  | No       | iOS, Android, Windows | Yes               | The maximum value of the slider, same as the maximumValue attribute, defaults to the same value if not set. |

## Outstanding Issues

- [ ] Does not support setting track images: [issue#3](https://github.com/react-native-oh-library/react-native-slider/issues/3)
- [ ] Not adapted for accessibility: [issue#9](https://github.com/react-native-oh-library/react-native-slider/issues/9)
- [ ] Does not support clicking the slider track to set thumb position, does not support specifying maximum track image, does not support assigning minimum track image: [issue#10](https://github.com/react-native-oh-library/react-native-slider/issues/10)

## Other

## Directory Structure
````
/rntpc_react-native-slider  # Project root directory
├── example              # Example project
├── harmony              # HarmonyOS adaptation code
│    └─ slider.har          # har package
│    └─ slider                  # HarmonyOS adaptation core code
│          └─ index.ets    # HarmonyOS adaptation code entry    
│          └─ src/main/ets  
│              └─ Slider.ets  # Functional implementation code   
│              └─ SliderDescriptorWrapper.ets # Functional implementation code
├── src                  # RN code
│    └─ index.ts  # Entry file 
│    └─ RNCSliderNativeComponent.ts  Type file
│    └─ Slider.tsx # Main slider component          
├── README.md           #  Chinese installation and usage instructions
├── README_en.md   #  English installation and usage instructions                   
````

## Contributing Code

If you encounter any problems during use, you can submit an [Issue](https://gitcode.com/openharmony-sig/rntpc_react-native-slider/issues), and we also welcome you to submit a [PR](https://gitcode.com/openharmony-sig/rntpc_react-native-slider/pulls).

## Open Source License

This project is based on the [The MIT License (MIT)](https://github.com/callstack/react-native-slider/blob/main/LICENSE.md), please feel free to enjoy and participate in open source.