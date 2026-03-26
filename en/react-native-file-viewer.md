> Template version：v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-file-viewer</code> </h1>
</p>


This project is developed based on the [original npm package](original repository link).

The repository for this third-party library has been migrated to Gitcode and can be downloaded directly from npm. The new package name is: `@react-native-ohos/react-native-file-viewer`. The version compatibility is as follows:
| Package Name    | Package Version    | Release Information     | Supported RN Version    | Autolink     | Compile API Version     | Community Baseline Version    | npm Address                |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-file-viewer | 2.3.0 | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-file-viewer/releases) | 0.82.* | Yes | API12+ | 2.1.5 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-file-viewer) |
| @react-native-ohos/react-native-file-viewer | 2.2.0 | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-file-viewer/releases) | 0.77.* | No | API12+ | 2.1.5 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-file-viewer) |
| @react-native-ohos/react-native-file-viewer | 2.1.7 | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-file-viewer/releases) | 0.72.* | Yes | API12+ | 2.1.5 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-file-viewer) |
| @react-native-oh-tpl/react-native-file-viewer | <= 2.1.6@deprecated | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-file-viewer/releases) | 0.72.* | No | API12+ | 2.1.5 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-file-viewer) |


## 1. Installation and Usage

Navigate to your project directory and run the following command:

<!-- tabs:start -->

#### **npm**

```bash
npm install @react-native-ohos/react-native-file-viewer
```

#### **yarn**

```bash
yarn add @react-native-ohos/react-native-file-viewer
```

<!-- tabs:end -->

The following code demonstrates the basic usage of this library:

> [!WARNING] The import library name remains unchanged when using this library.

```js
import { StyleSheet, ScrollView, Text, TouchableOpacity } from "react-native";
import DocumentPicker from "react-native-document-picker";
import FileViewer from "react-native-file-viewer";

export function FlieViewerExample() {
  const FileViewerTest = async (option?: any) => {
    try {
      const res: any = await DocumentPicker.pick({
        type: [DocumentPicker.types.allFiles],
      });
      await FileViewer?.open(res[0].uri, option);
    } catch (e) {
      // error
    }
  };

  const onDismissCb = () => {
    // do sth ...
  };

  return (
    <ScrollView style={{ backgroundColor: "skyblue" }}>
      <TouchableOpacity onPress={() => FileViewerTest()} style={styles.btn}>
        <Text style={styles.btnText}>Toogle Status Bar</Text>
      </TouchableOpacity>
      <TouchableOpacity
        onPress={() => FileViewerTest("show_displayName string")}
        style={styles.btn}
      >
        <Text style={styles.btnText}>Toogle Status Bar (displayName str)</Text>
      </TouchableOpacity>
      <TouchableOpacity
        onPress={() =>
          FileViewerTest({ displayName: "show_displayName option" })
        }
        style={styles.btn}
      >
        <Text style={styles.btnText}>Toogle Status Bar (displayName opt)</Text>
      </TouchableOpacity>
      <TouchableOpacity
        onPress={() =>
          FileViewerTest({ showOpenWithDialog: true, onDismiss: onDismissCb })
        }
        style={styles.btn}
      >
        <Text style={styles.btnText}>Toogle Status Bar (onDismiss)</Text>
      </TouchableOpacity>
      <TouchableOpacity
        onPress={() => FileViewerTest({ showOpenWithDialog: true })}
        style={styles.btn}
      >
        <Text style={styles.btnText}>
          Toogle Status Bar (showOpenWithDialog)
        </Text>
      </TouchableOpacity>
      <TouchableOpacity
        onPress={() => FileViewerTest({ showAppsSuggestions: true })}
        style={styles.btn}
      >
        <Text style={styles.btnText}>
          Toogle Status Bar (showAppsSuggestions)
        </Text>
      </TouchableOpacity>
    </ScrollView>
  );
}

const styles = StyleSheet.create({
  TextInput: {
    height: 40,
    borderColor: "#ccc",
    borderWidth: 1,
    borderRadius: 4,
    width: "90%",
  },
  btn: {
    borderRadius: 10,
    display: "flex",
    justifyContent: "center",
    alignItems: "center",
    padding: 10,
    margin: 10,
    backgroundColor: "blue",
  },
  btnText: {
    fontWeight: "bold",
    color: "#fff",
    fontSize: 20,
  },
  selectBtn: {
    padding: 8,
    margin: 3,
    fontSize: 18,
    borderWidth: 1,
    borderRadius: 8,
    borderColor: "#753c13",
  },
  selectBtnActive: {
    padding: 8,
    margin: 3,
    backgroundColor: "#e2803b",
    fontSize: 18,
    borderRadius: 8,
    borderWidth: 1,
  },
});
```

## 2. Linking

|                                      | Autolink Supported | RN Framework Version |
|--------------------------------------|------------------|-----------|
| ~2.3.0                         |  Yes           |  0.82     |
| ~2.2.0               |  No              |  0.77     |
| ~2.1.7                         |  Yes             |  0.72     |
| <= 2.1.6@deprecated |  No              |  0.72     |

Projects using AutoLink need to be configured according to this document. Autolink framework guide: https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

If your version supports Autolink and your project has already integrated Autolink, you can skip the ManualLink configuration.
<details>
  <summary>ManualLink: This section provides guidance for manually configuring native dependencies</summary>

First, open the HarmonyOS project `harmony` in your project using DevEco Studio.

### 1. Add the overrides field to the root directory's `oh-package.json5`

```json
{
  ...
  "overrides": {
    "@rnoh/react-native-openharmony" : "./react_native_openharmony"
  }
}
```

### 2. Import native code

There are currently two methods:

- Import via har package;
- Link source code directly.

Method 1: Import via har package (Recommended)

> [!TIP] The har package is located in the `harmony` folder of the third-party library installation path.

Open `entry/oh-package.json5` and add the following dependencies:

```json
"dependencies": {
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony",
    "@react-native-ohos/react-native-file-viewer": "file:../../node_modules/@react-native-ohos/react-native-file-viewer/harmony/file_viewer.har"
  }
```

Click the `sync` button in the top-right corner

Or execute the following in the command line terminal:

```bash
cd entry
ohpm install
```

Method 2: Link source code directly

> [!TIP] For direct source code linking, please refer to the [Direct Source Code Linking Guide](/link-source-code.md)

### 3. Configure CMakeLists and import FileViewerPackage

If you are using version <= 2.1.6, skip this section.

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
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-file-viewer/src/main/cpp" ./file-viewer)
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
+ target_link_libraries(rnoh_app PUBLIC rnoh_file_viewer)
# RNOH_END: manual_package_linking_2
```

Open `entry/src/main/cpp/PackageProvider.cpp` and add:

```diff
#include "RNOH/PackageProvider.h"
#include "generated/RNOHGeneratedPackage.h"
#include "SamplePackage.h"
+ #include "FileViewerPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
        std::make_shared<RNOHGeneratedPackage>(ctx),
        std::make_shared<SamplePackage>(ctx),
+       std::make_shared<FileViewerPackage>(ctx)
    };
}
```

### 4. Import RNFileViewerTurboModule Package on ArkTs side

Open `entry/src/main/ets/RNPackagesFactory.ts` and add:

```diff
  ...
+ import { RNFileViewerPackage } from '@react-native-ohos/react-native-file-viewer/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
    new SamplePackage(ctx),
+   new RNFileViewerPackage(ctx)
  ];
}
```

### Run

Click the `sync` button in the top-right corner

Or execute the following in the command line terminal:

```bash
cd entry
ohpm install
```

Then compile and run the project.

## Constraints and Limitations

### Compatibility

To use this library, you need to use the correct React-Native and RNOH versions. Additionally, you need to use the matching DevEco Studio and device ROM.

This library has been verified to work with the following versions:

1. RNOH: 0.72.96; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
2. RNOH: 0.72.33; SDK: HarmonyOS NEXT B1; IDE: DevEco Studio: 5.0.3.900; ROM: Next.0.0.71;
3. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
4. RNOH: 0.82.7; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

## API

> [!TIP] The "Platform" column indicates which platforms this property supports in the original third-party library.

> [!TIP] The "HarmonyOS Support" column: "yes" means the property is supported on HarmonyOS; "no" means it is not supported; "partially" means it is partially supported. The usage is consistent across platforms, with effects aligned with iOS or Android.

### `open(filepath: string, options?: Object): Promise<void>`

| Name                   | Description                                                  | Type   | Required | Platform | HarmonyOS Support |
| ---------------------- | ------------------------------------------------------------ | ------ | -------- | -------- | ----------------- |
| **filepath**           | The absolute path where the file is stored. The file must have a valid extension to be detected successfully. Use [react-native-fs constants](https://github.com/itinance/react-native-fs#constants) to correctly determine the absolute path. | string | yes      | All      | yes               |
| **options** (optional) | Options for customizing behavior. See below for details.                         | Object | no       | All      | yes               |

#### Properties

| Name                               | Description                                                  | Type     | Required | Platform | HarmonyOS Support |
| ---------------------------------- | ------------------------------------------------------------ | -------- | -------- | -------- | ----------------- |
| **displayName** (optional)         | Customize the QuickLook title.                                        | string   | no       | iOS      | yes               |
| **onDismiss** (optional)           | Callback function called when the viewer is closed.                             | function | no       | All      | partially         |
| **showOpenWithDialog** (optional)  | Show the "Open with" dialog if multiple apps can open the file.           | boolean  | no       | Android  | yes               |
| **showAppsSuggestions** (optional) | Open the app store and show recommended apps if no app is installed to open the file. | boolean  | no       | Android  | partially         |

## Known Issues

- [x] HarmonyOS does not yet support callback function calls when closing the preview window: [issue#1](https://github.com/react-native-oh-library/react-native-file-viewer/issues/4)
- [x] HarmonyOS cannot directly jump to the recommended apps page in the app market; it can only jump to the app market homepage currently: [issue#2](https://github.com/react-native-oh-library/react-native-file-viewer/issues/5)

## Other

## Open Source License

This project is based on [The MIT License (MIT)](https://github.com/vinzscam/react-native-file-viewer/blob/master/LICENSE). Feel free to enjoy and participate in open source.
