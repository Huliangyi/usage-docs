> Template version: v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-orientation</code> </h1>
</p>
<p align="center">
    <a href="https://github.com/yamill/react-native-orientation">
        <img src="https://img.shields.io/badge/platforms-android%20|%20ios%20|%20harmony%20-lightgrey.svg" alt="Supported platforms" />
    </a>
    <a href="https://github.com/react-native-orientation/blob/sig/LICENSE.md">
        <img src="https://img.shields.io/badge/license-ISC-green.svg" alt="License" />
    </a>
</p>

This project is based on [react-native-orientation](https://github.com/yamill/react-native-orientation)

This third-party library has been migrated to Gitcode and is now available for direct download from npm, the new package name is: @react-native-ohos/react-native-orientation, The version correspondence details are as follows:

| Name | Version | Release Information | Supported RN Version | Supported Autolink | Compile API Version | Community Baseline Version | npm Address |
| - | - | - | - | - | - | - | - |
| @react-native-ohos/react-native-orientation | ~3.3.0 | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-orientation/releases) | 0.82.* | Yes | API12+ | 3.1.3 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-orientation) |
| @react-native-ohos/react-native-orientation | ~3.2.0 | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-orientation/releases) | 0.77.* | No | API12+ | 3.1.3 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-orientation) |
| @react-native-ohos/react-native-orientation | ~3.1.4 | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-orientation/releases) | 0.72.* | Yes | API12+ | 3.1.3 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-orientation) |
| @react-native-oh-tpl/react-native-orientation | <= 3.1.3-0.0.4@deprecated | [Github Releases(deprecated)](https://github.com/react-native-oh-library/react-native-orientation/releases) | 0.72.* | No | API12+ | 3.1.3 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-orientation) |

## 1. Installation and Usage

Go to the project directory and execute the following instruction:

<!-- tabs:start -->

#### npm

```bash
npm install @react-native-ohos/react-native-orientation
```

#### yarn

```bash
yarn add @react-native-ohos/react-native-orientation
```

<!-- tabs:end -->

react-native-orientation is used as an example.

> [!WARNING] The name of the imported repository remains unchanged.

```tsx
import Orientation from "react-native-orientation";
import { Alert, StyleSheet, Text, TouchableOpacity, View } from "react-native";
import { useEffect, useState } from "react";

export default function OrientationDemo() {
  const [orientation, setOrientation] = useState<string>();
  const [SpecificOrientation, setSpecificOrientation] = useState<string>();
  const updateOrientation = (orientation: string) => {
    console.info("orientation", orientation);
    setOrientation(orientation);
  };
  const UpdateSpecificOrientation = (SpecificOrientation: string) => {
    console.info("SpecificOrientation", SpecificOrientation);
    setSpecificOrientation(SpecificOrientation);
  };
  useEffect(() => {
    Orientation.addOrientationListener(updateOrientation);
    Orientation.addSpecificOrientationListener(UpdateSpecificOrientation);
    return () => {
      Orientation.removeOrientationListener(updateOrientation);
      Orientation.removeSpecificOrientationListener(UpdateSpecificOrientation);
    };
  }, []);
  const getOrientationInt = () => {
    Orientation.getOrientation((err: string, orientation: string) => {
      if (orientation) {
        Alert.alert(`The current screen orientation is${orientation}`);
      } else {
        Alert.alert(err);
      }
    });
  };
  const getSpecificOrientationInt = () => {
    Orientation.getSpecificOrientation((err: string, orientation: string) => {
      if (orientation) {
        Alert.alert(`The current screen orientation is${orientation}`);
      } else {
        Alert.alert(err);
      }
    });
  };
  const setLockToPortrait = () => {
    Orientation.lockToPortrait();
  };
  const setLockToLandscape = () => {
    Orientation.lockToLandscape();
  };
  const setLockToLandscapeLeft = () => {
    Orientation.lockToLandscapeLeft();
  };
  const setLockToLandscapeRight = () => {
    Orientation.lockToLandscapeRight();
  };
  const unlockAllOrientations = () => {
    Orientation.unlockAllOrientations();
  };
  return (
    <View style={styles.container}>
      <Text>{`Current Orientation: ${orientation}`}</Text>
      <Text>{`Current SpecificOrientation: ${SpecificOrientation}`}</Text>
      <TouchableOpacity onPress={getOrientationInt} style={styles.button}>
        <Text style={styles.instructions}>
          Get the current screen orientation
        </Text>
      </TouchableOpacity>
      <TouchableOpacity
        onPress={getSpecificOrientationInt}
        style={styles.button}
      >
        <Text style={styles.instructions}>
          Get the specific direction of the current screen
        </Text>
      </TouchableOpacity>
      <TouchableOpacity onPress={setLockToPortrait} style={styles.button}>
        <Text style={styles.instructions}>
          Lock the current screen to portrait mode
        </Text>
      </TouchableOpacity>
      <TouchableOpacity onPress={setLockToLandscape} style={styles.button}>
        <Text style={styles.instructions}>
          Lock the current screen to landscape mode
        </Text>
      </TouchableOpacity>
      <TouchableOpacity onPress={setLockToLandscapeLeft} style={styles.button}>
        <Text style={styles.instructions}>
          Lock the current screen to landscape and rotate it to the left
        </Text>
      </TouchableOpacity>
      <TouchableOpacity onPress={setLockToLandscapeRight} style={styles.button}>
        <Text style={styles.instructions}>
          Lock the current screen to landscape and rotate it to the right
        </Text>
      </TouchableOpacity>
      <TouchableOpacity onPress={unlockAllOrientations} style={styles.button}>
        <Text style={styles.instructions}>
          Unlock the current screen rotation lock
        </Text>
      </TouchableOpacity>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: "flex-start",
    alignItems: "center",
    backgroundColor: "#F5FCFF",
    marginTop: 20,
  },
  welcome: {
    fontSize: 20,
    textAlign: "center",
    margin: 10,
  },
  instructions: {
    textAlign: "center",
    color: "#eeeeee",
    marginBottom: 0,
  },
  buttonContainer: {
    flex: 0,
    flexDirection: "row",
    justifyContent: "space-around",
  },
  button: {
    padding: 5,
    margin: 5,
    borderWidth: 1,
    borderColor: "white",
    borderRadius: 3,
    backgroundColor: "grey",
  },
});
```

## 2. Link

| | Is supported autolink | Supported RN Version |
| - | - | - |
| ~3.3.0 | Yes | 0.82 |
| ~3.2.0 | No | 0.77 |
| ~3.1.4 | Yes | 0.72 |
| <= 3.1.3-0.0.4@deprecated | No | 0.72 |

Using AutoLink need to be configured according to this document, Autolink Framework Guide Documentation: https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

If the version you use supports Autolink and the project has been connected to Autolink, skip the ManualLink configuration.
<details>
  <summary>ManualLink: this step is a guide to manually configure native dependencies.</summary>

First, use DevEco Studio to open the HarmonyOS project `harmony` in the project directory.

### 2.1 Adding the overrides Field to oh-package.json5 File in the Root Directory of the Project

```json
{
  ...
  "overrides": {
    "@rnoh/react-native-openharmony" : "./react_native_openharmony"
  }
}
```

### 2.2 Introducing Native Code

Currently, two methods are available:

Method 1 (recommended): Use the HAR file.

> [!TIP] The HAR file is stored in the `harmony` directory in the installation path of the third-party library.

Open `entry/oh-package.json5` file and add the following dependencies:

```json
"dependencies": {
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony",
    "@react-native-ohos/react-native-orientation": "file:../../node_modules/@react-native-ohos/react-native-orientation/harmony/rn_orientation.har"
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

run the following instruction on the terminal:

```bash
cd entry
ohpm install --no-link
```

### 2.3 Configuring CMakeLists and Introducing RNOrientationPackage

> If you are using version <= 3.1.3-0.0.4, please skip this chapter.

Open `entry/src/main/cpp/CMakeLists.txt`，add：

```diff
project(rnapp)
cmake_minimum_required(VERSION 3.4.1)
set(RNOH_APP_DIR "${CMAKE_CURRENT_SOURCE_DIR}")
+ set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")
set(RNOH_CPP_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../../../../../../react-native-harmony/harmony/cpp")

add_subdirectory("${RNOH_CPP_DIR}" ./rn)

# RNOH_BEGIN: manual_package_linking_1
add_subdirectory("../../../../sample_package/src/main/cpp" ./sample-package)
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-orientation/src/main/cpp" ./rn_orientation)
# RNOH_END: manual_package_linking_1

add_library(rnoh_app SHARED
    ${GENERATED_CPP_FILES}
    "./PackageProvider.cpp"
    "${RNOH_CPP_DIR}/RNOHAppNapiBridge.cpp"
)

target_link_libraries(rnoh_app PUBLIC rnoh)

# RNOH_BEGIN: manual_package_linking_2
target_link_libraries(rnoh_app PUBLIC rnoh_sample_package)
+ target_link_libraries(rnoh_app PUBLIC rnoh_orientation)
# RNOH_END: manual_package_linking_2
```

Open `entry/src/main/cpp/PackageProvider.cpp`，add：

```diff
#include "RNOH/PackageProvider.h"
#include "SamplePackage.h"
+ #include "RNOritentionPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
      std::make_shared<SamplePackage>(ctx),
+     std::make_shared<RNOritentionPackage>(ctx),
    };
}
```

### 2.4 Introducing RNOrientationPackage to ArkTS

Open the `entry/src/main/ets/RNPackagesFactory.ts` file and add the following code:

```diff
  ...
+ import { RNOrientationPackage } from '@react-native-ohos/react-native-orientation/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
    new SamplePackage(ctx),
+   new RNOrientationPackage(ctx)
  ];
}
```
</details>

### 2.5Running

Click the `sync` button in the upper right corner.

Alternatively, run the following instruction on the terminal:

```bash
cd entry
ohpm install
```

Then build and run the code.

## 3. Constraints

### 3.1 Compatibility

To use this repository, you need to use the correct React-Native and RNOH versions. In addition, you need to use DevEco Studio and the ROM on your phone.

Verified in the following versions.

1. RNOH: 0.72.96; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
2. RNOH: 0.72.33; SDK: HarmonyOS NEXT B1; IDE: DevEco Studio: 5.0.3.900; ROM: Next.0.0.71;
3. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
4. RNOH: 0.82.7; SDK: HarmonyOS API Version 21 Release SDK; IDE: DevEco Studio 6.0.1.260; ROM: 6.0.0.130;

## 4. API

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

For details, see [react-native-orientation](https://github.com/yamill/react-native-orientation?tab=readme-ov-file#api)

| Name                   | Description                                                              | Type     | Required | Platform    | HarmonyOS Support |
| ---------------------- | ------------------------------------------------------------------------ | -------- | -------- | ----------- | ----------------- |
| lockToPortrait         | Lock the orientation of the application to portrait (portrait)           | function | No       | IOS/Android | yes               |
| lockToLandscape        | Lock the orientation of the application to landscape (landscape)         | function | No       | IOS/Android | yes               |
| lockToLandscapeLeft    | Lock the orientation of the app to landscape and rotated to the left     | function | No       | IOS/Android | yes               |
| lockToLandscapeRight   | Lock the orientation of the app to landscape and rotated to the right    | function | No       | IOS/Android | yes               |
| unlockAllOrientations  | Unlocks the orientation of the app, allowing the device to rotate freely | function | No       | IOS/Android | yes               |
| getOrientation         | Get the direction of the current device                                  | function | No       | IOS/Android | yes               |
| getSpecificOrientation | Obtains the direction of the current device                              | function | No       | IOS/Android | yes               |

## 5. Events

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

For details, see [react-native-orientation](https://github.com/yamill/react-native-orientation?tab=readme-ov-file#orientation-events)

| Name                              | Description                                       | Type     | Required | Platform    | HarmonyOS Support |
| --------------------------------- | ------------------------------------------------- | -------- | -------- | ----------- | ----------------- |
| addOrientationListener            | Enable monitoring of screen orientation changes   | function | No       | IOS/Android | yes               |
| addSpecificOrientationListener    | Start to monitor the change of screen orientation | function | No       | IOS/Android | yes               |
| removeOrientationListener         | Remove Listen Screen Orientation Change           | function | No       | IOS/Android | yes               |
| removeSpecificOrientationListener | Remove Monitor Screen Specific Orientation Change | function | No       | IOS/Android | yes               |

## 6. Others

## 7. License

This project is licensed under [ISC License](https://github.com/yamill/react-native-orientation/blob/master/LICENSE.md).
