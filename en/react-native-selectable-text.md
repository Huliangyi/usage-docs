> Template version: v0.3.0

<p align="center">
  <h1 align="center"> <code>react-native-selectable-text</code> </h1>
</p>
<p align="center">
    <a href="https://github.com/Astrocoders/react-native-selectable-text">
        <img src="https://img.shields.io/badge/platforms-iOS%20|%20Android%20|%20HarmonyOS-lightgrey.svg" alt="Supported platforms" />
    </a>
    <a href="https://github.com/Astrocoders/react-native-selectable-text/blob/master/LICENSE">
        <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License" />
    </a>
</p>

> [!TIP] [Github Address](https://github.com/Astrocoders/react-native-selectable-text)

## 1. Installation and Usage

Please check the releases address of the third-party library for the corresponding version information:

| Library Version | Release Information                                                     | Supported RN Version |
| ---------- | ------------------------------------------------------------ | ---------- |
| 1.5.2      | [@react-native-ohos/react-native-selectable-text Releases](https://github.com/react-native-oh-library/react-native-selectable-text/releases)     | 0.72/0.77     |

For older versions not published to npm, please refer to the [installation guide](/zh-cn/tgz-usage.md) to install the tgz package.

Go to the project directory and execute the following instruction:

<!-- tabs:start -->

#### **npm**

```bash
npm install @react-native-ohos/react-native-selectable-text
```

#### **yarn**

```bash
yarn add @react-native-ohos/react-native-selectable-text
```

<!-- tabs:end -->

The following code shows the basic usage scenario of this library:

> [!WARNING] The library name imported remains the same when using.

```js
import React from "react";
import { View, Alert } from "react-native";
import { SelectableText } from "react-native-selectable-text";

const App = () => {
  return (
    <View style={{ flex: 1, padding: 20 }}>
      <SelectableText
        value="This is a selectable text. Custom menu will pop up after long press selection."
        menuItems={["Copy", "Translate", "Search"]}
        onSelection={({ eventType, content, selectionStart, selectionEnd }) => {
          Alert.alert(
            eventType,
            `Selected: "${content}"\nRange: [${selectionStart}, ${selectionEnd}]`
          );
        }}
        style={{ fontSize: 16, color: "#333" }}
      />
    </View>
  );
};

export default App;
```
## 2. Link

|                                      | Supports Autolink | RN Framework Version |
|--------------------------------------|-----------------|------------|
| 1.5.2                              |  No              |  0.72/0.77     |

Projects using AutoLink need to configure according to this document. Autolink framework guide: https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

If the version you are using supports Autolink and the project has integrated Autolink, you can skip the ManualLink configuration.
<details>
  <summary>ManualLink: This step is a guide for manually configuring native dependencies</summary>

First, you need to use DevEco Studio to open the `harmony` project inside your project.

### 2.1. Overrides RN SDK

To ensure the project relies on the same version of the RN SDK, you need to add an `overrides` field in the project root's `oh-package.json5`, pointing to the RN SDK version used by the project. The replacement version can be a specific version number, a fuzzy version, or a local HAR package or source code directory.

Please read the [official explanation](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides-V5/ide-oh-package-json5-V5#zh-cn_topic_0000001792256137_overrides) for the function of this field.

```json
{
  "overrides": {
    "@rnoh/react-native-openharmony": "^0.72.38" // ohpm online version
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony.har" // Path to local har package
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony" // Path to source code
  }
}
```

### 2.2. Import Native Code

Currently, there are two methods:

- Import via har package;
- Link source code directly.

Method 1: Import via har package (Recommended)

> [!TIP] The har package is located in the `harmony` folder under the library installation path.

Open `entry/oh-package.json5` and add the following dependencies:

```json
"dependencies": {
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony",
    "@react-native-ohos/react-native-selectable-text": "file:../../node_modules/@react-native-ohos/react-native-selectable-text/harmony/selectable_text.har"
  }
```

Click the `sync` button in the top right corner.

Or execute in the command line terminal:

```bash
cd entry
ohpm install
```

Method 2: Link source code directly

> [!TIP] If you need to use direct source code linking, please refer to the [Direct Source Code Linking Guide](/zh-cn/link-source-code.md)

### 2.3. Configure CMakeLists and Import SelectableTextPackage

Open `entry/src/main/cpp/CMakeLists.txt` and add:

```diff
project(rnapp)
cmake_minimum_required(VERSION 3.4.1)
set(RNOH_APP_DIR "${CMAKE_CURRENT_SOURCE_DIR}")
+ set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")
set(RNOH_CPP_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../../../../../../react-native-harmony/harmony/cpp")

# RNOH_BEGIN: manual_package_linking_1
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-selectable-text/src/main/cpp" ./selectable-text)
# RNOH_END: manual_package_linking_1

# RNOH_BEGIN: manual_package_linking_2
+ target_link_libraries(rnoh_app PUBLIC rnoh_selectable_text)
# RNOH_END: manual_package_linking_2
```

Open `entry/src/main/cpp/PackageProvider.cpp` and add:

```diff
#include "RNOH/PackageProvider.h"
#include "generated/RNOHGeneratedPackage.h"
+ #include "SelectableTextViewPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
        std::make_shared<RNOHGeneratedPackage>(ctx),
+       std::make_shared<SelectableTextViewPackage>(ctx),
    };
}
```
</details>

## 3. Run

Click the `sync` button in the top right corner.

Or execute in the command line terminal:

```bash
cd entry
ohpm install
```

Then compile and run.

## 4. Constraints

### 4.1. Compatibility

Please check the corresponding Releases address of the third-party library for the matching Release version information: [@react-native-ohos/react-native-selectable-text Releases](https://github.com/react-native-oh-library/react-native-selectable-text/releases)

The content of this document has been verified based on the following versions:

1. RNOH: 0.72.108; SDK: HarmonyOS-6.0.2.129 (API Version 22 Beta1); IDE: DevEco Studio 6.0.2.636; ROM: 6.0.0.129;
2. RNOH: 0.77.18; SDK: HarmonyOS-6.0.2.129 (API Version 22 Beta1); IDE: DevEco Studio 6.0.2.636; ROM: 6.0.0.129;

## 5. Properties

> [!TIP] The "Platform" column indicates the platforms supported by the original third-party library.

> [!TIP] The "HarmonyOS Support" column indicates whether the property is supported on the HarmonyOS platform: "yes" means supported, "no" means not supported, and "partially" means partially supported. The usage is consistent across platforms, and the effect aligns with iOS or Android.

> [!TIP] The onSelection and menuItems props only take effect on devices with API level 22 or higher.
| Name               | Description                                                                 | Type                                                                                      | Required | Platform    | HarmonyOS Support |
|--------------------|-----------------------------------------------------------------------------|-------------------------------------------------------------------------------------------|----------|-------------|-------------------|
| value              | Text content                                                                    | string                                                                                    | yes      | iOS/Android | yes               |
| onSelection        | Callback when the user clicks a selection menu item                                                  | ({ eventType: string, content: string, selectionStart: int, selectionEnd: int }) => void | no       | iOS/Android | yes               |
| menuItems          | Array of custom menu items                                                            | array(string)                                                                             | no       | iOS/Android | yes               |
| style              | Additional style applied to text                                                        | Object                                                                                    | no       | iOS/Android | yes               |
| highlights         | Array of text ranges to highlight, can include id                                           | array({ id: string, start: int, end: int })                                               | no       | iOS/Android | yes               |
| highlightColor     | Highlight background color                                                                | string                                                                                    | no       | iOS/Android | yes               |
| onHighlightPress   | Callback when user clicks a highlighted area                                                    | (id: string) => void                                                                      | no       | iOS/Android | yes               |
| appendToChildren   | Elements appended to the end of the text                                                        | ReactNode                                                                                 | no       | iOS/Android | yes               |
| TextComponent      | Custom component used to render text                                                    | ReactNode                                                                                 | no       | iOS/Android | yes               |
| textValueProp      | The text property name passed to TextComponent, used with TextComponent, defaults to 'children' | string                                                                                    | no       | iOS/Android | yes               |
| textComponentProps | Additional properties passed to TextComponent                                             | object                                                                                    | no       | iOS/Android | yes               |

## 5. Known Issues

None

## 6. Others

None

## 7. License

This project is based on [The MIT License (MIT)](https://github.com/Astrocoders/react-native-selectable-text/blob/master/LICENSE), please freely enjoy and participate in open source.