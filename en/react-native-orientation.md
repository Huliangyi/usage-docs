> Template version: v0.4.1

# <center>react-native-orientation</center>

This project is developed based on [react-native-orientation](https://github.com/yamill/react-native-orientation).

| Third-party Library Name | Third-party Library Version | Release Information | Supported RN Versions | Autolink | Compile API Version | Community Baseline Version | npm Address |
| - | - | - | - | - | - | - | - |
| @react-native-ohos/react-native-orientation | ~3.2.0 | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-orientation/releases) | 0.61.* | No | API12+ | 3.1.3 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-orientation) |


## Introduction

react-native-orientation provides core functionality for listening to device orientation changes and setting preferred orientation based on the screen.

## Installation and Usage

Projects using the RNOH0.61 framework need to be configured according to this document. RNOH0.61 Framework Guidance Document: https://gitcode.com/CPF-RN/usage-docs/blob/br_rnoh0.61/en/rnoh0.61_usage.md

Enter the project directory and enter the following command:

**npm**

```bash
npm install @react-native-ohos/react-native-orientation
```

**yarn**

```bash
yarn add @react-native-ohos/react-native-orientation
```

## Link

|                                      | Whether autolink is supported | RN framework version |
|--------------------------------------|-----------------------------|------------|
| ~3.2.0                               |  No             |  0.61     |

Projects using AutoLink need to be configured according to this document. Autolink framework guide: https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

First, you need to open the HarmonyOS project `harmony` in the project using DevEco Studio.

### 1. Overrides RN SDK

To make the project depend on the same version of the RN SDK, you need to add the overrides field in the `oh-package.json5` file in the project root directory, pointing to the RN SDK version that the project needs to use. The replacement version can be a specific version number, a fuzzy version, or a HAR package or source code directory that exists locally.

For more information about the function of this field, please refer to [official description](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides-V5/ide-oh-package-json5-V5#zh-cn_topic_0000001792256137_overrides)

```json
{
  "overrides": {
    "@rnoh/react-native-openharmony": "^0.77.64" // ohpm online version
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony.har" // pointing to the path of the local har package
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony" // pointing to the source code path
  }
}
```

### 2. Introduce native code

Currently, there are two methods:

- Introduce through har package;
- Directly link source code.

Method 1: Introduce through har package (recommended)

> [!TIP] The har package is located in the `harmony` folder of the third-party library installation path.

Open `entry/oh-package.json5` and add the following dependency

```json
"dependencies": {
    "@react-native-ohos/react-native-orientation": "file:../../node_modules/@react-native-ohos/react-native-orientation/harmony/rn_orientation.har"
  }
```

Click the `sync` button in the upper right corner

Or execute in the command line terminal:

```bash
cd entry
ohpm install
```

Method 2: Directly link source code

> [!TIP] If you need to use direct source code linking, please refer to [Direct Source Code Linking Explanation](https://gitcode.com/OpenHarmony-RN/usage-docs/blob/master/zh-cn/link-source-code.md)

### 3. Configure CMakeLists and introduce LottieAnimationViewPackage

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
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-orientation/src/main/cpp" ./rn_orientation)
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
+ target_link_libraries(rnoh_app PUBLIC rnoh_orientation)
# RNOH_END: manual_package_linking_2
```

Open `entry/src/main/cpp/PackageProvider.cpp` and add:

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

### 4. Introduce RNOrientationPackage on the ArkTs side

Open `entry/src/main/ets/RNPackagesFactory.ts` and add:

```diff
  ...
+ import { RNOrientationPackage } from '@react-native-ohos/react-native-orientation/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
+   new RNOrientationPackage(ctx)
  ];
}
```

### Running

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

## Usage Examples
The following code demonstrates the basic usage scenario of this library:

> [!WARNING] When using, the imported library name remains unchanged.

```javascript
import Orientation from 'react-native-orientation';
import {Alert, StyleSheet, Text, TouchableOpacity, View} from 'react-native';
import {useEffect, useState} from 'react';

export default function OrientationDemo() {
  const [orientation, setOrientation] = useState<string>();
  const [SpecificOrientation, setSpecificOrientation] = useState<string>();
  const updateOrientation = (orientation: string) => {
    console.info('orientation', orientation);
    setOrientation(orientation);
  };
  const UpdateSpecificOrientation = (SpecificOrientation: string) => {
    console.info('SpecificOrientation', SpecificOrientation);
    setSpecificOrientation(SpecificOrientation);
  };
  useEffect(() => {
    // Start listening for orientation changes
    Orientation.addOrientationListener(updateOrientation);
    Orientation.addSpecificOrientationListener(UpdateSpecificOrientation);
    return () => {
      // Remove orientation change listeners
      Orientation.removeOrientationListener(updateOrientation);
      Orientation.removeSpecificOrientationListener(UpdateSpecificOrientation);
    };
  }, []);
  // Get orientation
  const getOrientationInt = () => {
    Orientation.getOrientation((err: string, orientation: string) => {
      if (orientation) {
        Alert.alert(`Current screen orientation is ${orientation}`);
      } else {
        Alert.alert(err);
      }
    });
  };
  // Get specific orientation
  const getSpecificOrientationInt = () => {
    Orientation.getSpecificOrientation((err: string, orientation: string) => {
      if (orientation) {
        Alert.alert(`Current screen orientation is ${orientation}`);
      } else {
        Alert.alert(err);
      }
    });
  };
  // Lock orientation to portrait (vertical screen)
  const setLockToPortrait = () => {
    Orientation.lockToPortrait();
  };
  // Lock orientation to landscape (horizontal screen)
  const setLockToLandscape = () => {
    Orientation.lockToLandscape();
  };
  // Lock orientation to landscape and left rotation direction
  const setLockToLandscapeLeft = () => {
    Orientation.lockToLandscapeLeft();
  };
  // Lock orientation to landscape and right rotation direction
  const setLockToLandscapeRight = () => {
    Orientation.lockToLandscapeRight();
  };
  // Release orientation lock, allowing free rotation
  const unlockAllOrientations = () => {
    Orientation.unlockAllOrientations();
  };
  return (
    <View style={styles.container}>
      <Text>{`Current Orientation: ${orientation}`}</Text>
      <Text>{`Current SpecificOrientation: ${SpecificOrientation}`}</Text>
      <TouchableOpacity onPress={getOrientationInt} style={styles.button}>
        <Text style={styles.instructions}>Get current screen orientation</Text>
      </TouchableOpacity>
      <TouchableOpacity
        onPress={getSpecificOrientationInt}
        style={styles.button}>
        <Text style={styles.instructions}>Get current specific screen orientation</Text>
      </TouchableOpacity>
      <TouchableOpacity onPress={setLockToPortrait} style={styles.button}>
        <Text style={styles.instructions}>Lock current screen to portrait</Text>
      </TouchableOpacity>
      <TouchableOpacity onPress={setLockToLandscape} style={styles.button}>
        <Text style={styles.instructions}>Lock current screen to landscape</Text>
      </TouchableOpacity>
      <TouchableOpacity onPress={setLockToLandscapeLeft} style={styles.button}>
        <Text style={styles.instructions}>Lock current screen to landscape, left rotation</Text>
      </TouchableOpacity>
      <TouchableOpacity onPress={setLockToLandscapeRight} style={styles.button}>
        <Text style={styles.instructions}>Lock current screen to landscape, right rotation</Text>
      </TouchableOpacity>
      <TouchableOpacity onPress={unlockAllOrientations} style={styles.button}>
        <Text style={styles.instructions}>Unlock screen rotation lock</Text>
      </TouchableOpacity>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'flex-start',
    alignItems: 'center',
    backgroundColor: '#F5FCFF',
    marginTop: 20,
  },
  welcome: {
    fontSize: 20,
    textAlign: 'center',
    margin: 10,
  },
  instructions: {
    textAlign: 'center',
    color: '#eeeeee',
    marginBottom: 0,
  },
  buttonContainer: {
    flex: 0,
    flexDirection: 'row',
    justifyContent: 'space-around',
  },
  button: {
    padding: 5,
    margin: 5,
    borderWidth: 1,
    borderColor: 'white',
    borderRadius: 3,
    backgroundColor: 'grey',
  },
});
```

## Usage Instructions
**Set screen orientation**
```javascript
  Orientation.lockToPortrait();
```

**Device orientation event listening**
```javascript
  Orientation.addOrientationListener((orientation: string) => {
    console.info('orientation', orientation);
  };);
  Orientation.addSpecificOrientationListener((orientation: string) => {
    console.info('orientation', orientation);
  };);
```

## API Reference

> [!TIP] The "Platform" column indicates the platforms supported by the original third-party library.

> [!TIP] The "HarmonyOS Support" column indicates whether the HarmonyOS platform supports this property: "yes" means supported, "no" means not supported, and "partially" means partially supported. Usage is consistent across platforms, and the effect corresponds to iOS or Android effects.

### API
| Name     | Type     |     Required    | Platform | HarmonyOS Platform Support | Description  |
|--------|---------|-------|--------|-----|-----------------|
| lockToPortrait  |  function | no       | IOS/Android | yes               | Lock the application orientation to portrait |
| lockToLandscape  |  function | no       | IOS/Android | yes               | Lock the application orientation to landscape
| lockToLandscapeLeft  |  function | no       | IOS/Android | yes               | Lock the application orientation to landscape and rotate left |
| lockToLandscapeRight  | function | no       | IOS/Android | yes               |  Lock the application orientation to landscape and rotate right |
| unlockAllOrientations  |  function | no       | IOS/Android | yes               |  Unlock the application orientation, allowing the device to rotate freely |
| getOrientation  |  callback | no       | IOS/Android | yes               | Get the current device orientation |
| getSpecificOrientation  | callback | no       | IOS/Android | yes               |   Get the current device specific orientation |

### Events
| Name     | Type     |     Required    | Platform | HarmonyOS Platform Support | Description  |
|--------|---------|-------|--------|-----|-----------------|
| addOrientationListener  |  callback | no       | IOS/Android | yes               | Enable listening for screen orientation change events |
| addSpecificOrientationListener  |  callback | no       | IOS/Android | yes               | Start listening for specific screen orientation change events |
| removeOrientationListener  | callback | no       | IOS/Android | yes               | Remove listening for screen orientation change events | 
| removeSpecificOrientationListener  |  callback | no       | IOS/Android | yes               | Remove listening for specific screen orientation change events |

## Remaining Issues

## Other

## Directory Structure
````
/rntpc_react-native-orientation  # Project root directory
├── harmony  # HarmonyOS adaptation code
│    └─ rn_orientation.har  # har package
│    └─ rn_orientation  # HarmonyOS adaptation core code
│          └─ index.ets  # HarmonyOS adaptation code entry    
│          └─ src/main/ets  
│              └─ RNOritentionTurboModule  # Function implementation  
├── src
│    └─ NativeReactNativeOrientation.tsx  # Type declaration file
├── index.js  # Entry file
├── README.md  # Chinese installation and usage instructions
├── README_en.md  # English installation and usage instructions
├── package.json  # Package configuration                
````
   

## Contributing Code

If you encounter any problems during use, you can submit an [Issue](https://gitcode.com/openharmony-sig/rntpc_react-native-orientation/issues), and we also welcome you to submit a [PR](https://gitcode.com/openharmony-sig/rntpc_react-native-orientation/pulls).

## Open Source License

This project is based on [ISC License](https://github.com/yamill/react-native-orientation/blob/master/LICENSE.md), please feel free to enjoy and participate in open source.