> 文档模板：v0.4.1

# <center>@react-native-community/blur</center>

This project is based on [@react-native-community/blur](https://github.com/react-native-community/react-native-blur) develop。

| Name | Version | Release Information | Supported RN Version | Supported Autolink | Compile API Version | Community Baseline Version | npm Address     |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/blur | ~4.4.0    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-blur/releases) | 0.61.* | No | API12+ | 4.4.1 | [Npm Address](https://www.npmjs.com/package/@react-native-community/blur) | 

## Introduction

@react-native-community/blur is used to display different mask effects.

## Installation and Usage

Go to the project directory and execute the following instruction:

**npm**

```bash
npm install @react-native-ohos/blur
```

**yarn**

```bash
yarn add @react-native-ohos/blur
```

## Link

|   Version                         | Supported Autolink	 | Supported RN Version |
|--------------------------------------|-----------------|------------|
| ~4.4.0                               |  No              |  0.61     |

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
    "@react-native-ohos/blur": "file:../../node_modules/@react-native-ohos/blur/harmony/blur.har"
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

### 3. Configuring CMakeLists and Introducing BlurPackage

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
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/blur/src/main/cpp" ./blur)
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
+ target_link_libraries(rnoh_app PUBLIC rnoh_blur)
# RNOH_END: manual_package_linking_2
```

Open `entry/src/main/cpp/PackageProvider.cpp` and add the following code:

```diff
#include "RNOH/PackageProvider.h"
#include "SamplePackage.h"
+ #include "BlurPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
      std::make_shared<SamplePackage>(ctx),
+     std::make_shared<BlurPackage>(ctx)
    };
}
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
import React, { useState} from 'react';
import {
  Image,
  StyleSheet,
  Platform,
  Switch,
  Text,
  View,
  SafeAreaView,
  Dimensions,
} from 'react-native';

import {
  BlurView,
  BlurViewProps,
} from '@react-native-community/blur';

export const Blurs = () => {
  const [blurBlurType, setBlurBlurType] = useState<BlurViewProps['blurType']>('dark');
  const [blurAmount, setBlurAmount] = useState<number>(100);
  useState<BlurViewProps['blurType']>('dark');
  const tintColor = blurBlurType === 'dark' ? 'white' : 'black';

  return (
    <View style={styles.container}>
      <View style={styles.blurContainer}>
        <BlurView
          blurType={blurBlurType}
          blurAmount={blurAmount}
          reducedTransparencyFallbackColor='red'
          style={[styles.blurView]}
        />
        <Text style={[styles.text, { color: tintColor }]}>
          Blur component ({Platform.OS})
        </Text>

        <View style={styles.row}>
          <Text onPress={() => {
            setBlurBlurType('light')
          }}>light</Text>

          <Text onPress={() => {
            setBlurBlurType('dark')
          }}>dark</Text>

          <Text onPress={() => {
            setBlurBlurType('chromeMaterialLight')
          }}>chromeMaterialLight click will crash</Text>
        </View>
        <View style={styles.row}>
          <Text onPress={() => {
            setBlurAmount(20)
          }}>20</Text>

          <Text onPress={() => {
            setBlurAmount(40)
          }}>40</Text>

          <Text onPress={() => {
            setBlurAmount(60)
          }}>60</Text>
          <Text onPress={() => {
            setBlurAmount(80)
          }}>80</Text>

          <Text onPress={() => {
            setBlurAmount(100)
          }}>100</Text>
        </View>
      </View>
    </View>
  );
};

export const BlurDemo = () => {
  const [showBlurs, setShowBlurs] = React.useState(false);
    //'../assets/bgimage.jpeg' This path refers to a local image. When using the demo, replace this image path with your own local image path.
  return (
    <View style={styles.container}>
      <Image
      
        source={require('../assets/bgimage.jpeg')}
        resizeMode="cover"
        style={styles.img}
      />
      {showBlurs ? <Blurs /> : null}

      <SafeAreaView style={styles.blurToggle}>
        <Switch
          onValueChange={(value) => setShowBlurs(value)}
          value={showBlurs}
        />
      </SafeAreaView>
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: 'transparent',
  },
  blurContainer: {
    flex: 1,
    backgroundColor: 'transparent',
    justifyContent: 'center',
    alignItems: 'stretch',
  },
  row: {
    marginTop: 50,
    flex: 1,
    width: '100%',
    flexDirection: 'row',
    justifyContent: 'space-between',
    alignItems: 'stretch',
  },
  blurView: {
    position: 'absolute',
    left: 0,
    right: 0,
    top: 0,
    bottom: 0,
    width: Dimensions.get('window').width,
  },

  blurView2: {
    position: 'absolute',
    left: 0,
    right: 0,
    top: 0,
    bottom: 0,
  },
  img: {
    position: 'absolute',
    left: 0,
    right: 0,
    top: 0,
    bottom: 0,
    height: Dimensions.get('window').height,
    width: Dimensions.get('window').width,
  },
  text: {
    fontSize: 20,
    fontWeight: 'bold',
    textAlign: 'center',
    margin: 10,
    color: 'white',
  },
  blurToggle: {
    position: 'absolute',
    top: 30,
    right: 10,
    alignItems: 'flex-end',
  },
});
```

## Instructions for Use
**display mask effects**
```javascript
  <BlurView
    blurType={blurBlurType}
    blurAmount={blurAmount}
    reducedTransparencyFallbackColor='red'
    style={[styles.blurView]}
  />
  const [blurBlurType, setBlurBlurType] = useState<BlurViewProps['blurType']>('dark');
```

## Interface Description

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

### API
| Name           | Type | Required | Platform | HarmonyOS Support | Description |
| -------------- | ---- | -------- | -------- | ----------------- | ----------------- |
| `BlurView` | component | no | iOS,Android | yes | Preload images to display later. e.g. |
| `VibrancyView` | component | no | iOS | no | The vibrancy effect lets the content underneath a blurred view show through more vibrantly |

## Properties

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

| Name | Type | Required | Platform | HarmonyOS Support | Description |
| ---- | ---- | ------- | ------- | ----------------- | ------------------- |
| `blurType` | enum | yes | iOS,Android | yes | blur type |
| `blurAmount?` | number | no | iOS,Android | yes | 0 - 100 (The maximum blurAmount on Android is 32, so higher values will be clamped to 32) |
| `reducedTransparencyFallbackColor?` | Any color | no | iOS | no | Reduce transparency fallback color |
| `blurRadius?` | number | no | Android | no | Matches iOS blurAmount |
| `downsampleFactor?` | number | no | Android | no | Matches iOS blurAmount |
| `overlayColor?` | Any color | no | Android | no | Default color based on iOS blurType |

#### blurType

> [!TIP] To use the adaptive blur effect, you need to configure dark mode. [Configuration Document](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-dark-light-color-adaptation)If dark mode is not configured, the adaptive blur effect will not support dark mode and will only work in light mode.

| Name | Platform | HarmonyOS Support | Description |
| ---- |----------| ----------------- | ----------- |
| `xlight` | iOS,Android | yes | extra light blur type |
| `light` | iOS,Android | yes | light blur type |
| `dark` | iOS,Android | yes | dark blur type |
| `extraDark` | iOS | yes | extra dark blur type (tvOS only) |
| `regular` | iOS | yes | regular blur type (iOS 10+ and tvOS only) |
| `prominent` | iOS | yes | prominent blur type (iOS 10+ and tvOS only) |
| `chromeMaterial` | iOS 13 only | yes | An adaptable blur effect that creates the appearance of a material with normal thickness |
| `material` | iOS 13 only | yes | An adaptable blur effect that creates the appearance of a material with normal thickness |
| `thickMaterial` | iOS 13 only | yes | An adaptable blur effect that creates the appearance of a material that is thicker than normal |
| `thinMaterial` | iOS 13 only | yes | An adaptable blur effect that creates the appearance of an ultra-thin material |
| `ultraThinMaterial` | iOS 13 only | yes | An adaptable blur effect that creates the appearance of an ultra-thin material |
| `chromeMaterialDark` | iOS 13 only | yes | A blur effect that creates the appearance of an ultra-thin material and is always dark |
| `materialDark` | iOS 13 only | yes | A blur effect that creates the appearance of a thin material and is always dark |
| `thickMaterialDark` | iOS 13 only | yes | A blur effect that creates the appearance of a material with normal thickness and is always dark |
| `thinMaterialDark` | iOS 13 only | yes | A blur effect that creates the appearance of a material that is thicker than normal and is always dark |
| `ultraThinMaterialDark` | iOS 13 only | yes | A blur effect that creates the appearance of the system chrome and is always dark |
| `chromeMaterialLight` | iOS 13 only | yes | An adaptable blur effect that creates the appearance of the system chrome |
| `materialLight` | iOS 13 only | yes | An adaptable blur effect that creates the appearance of a material with normal thickness |
| `thickMaterialLight` | iOS 13 only | yes | An adaptable blur effect that creates the appearance of a thin material |
| `thinMaterialLight` | iOS 13 only | yes | An adaptable blur effect that creates the appearance of a thin material |
| `ultraThinMaterialLight` | iOS 13 only | yes | An adaptable blur effect that creates the appearance of an ultra-thin material |

## Known Issues

## Other
  
## Directory Structure
````
/rntpc_react-native-blur  # Project root directory
├── harmony               # HarmonyOS adaptation code

│    └─ blur.har           # Har
│    └─ blur               # HarmonyOS Adaptation Core Code
│          └─ index.ets    # entry file   
│          └─ src/main/cpp  
│              └─ BlurViewNode.cpp  # Main Function Implementation   
├── src/fabric
│    └─ BlurViewNativeComponentHarmony.ts  # entry file       
├── README.md      # Chinese installation and usage instructions
├── README_en.md   # English installation and usage instructions                    
````
  
## Contribution code

Any issues found during use can be submitted as an [Issue](https://gitcode.com/openharmony-sig/rntpc_react-native-blur/issues), and of course, [PR](https://gitcode.com/openharmony-sig/rntpc_react-native-blur/pulls) submissions are also welcome.
  
## License

This project is licensed under [The MIT License (MIT)](https://github.com/Kureev/react-native-blur/blob/master/LICENSE) ，Please enjoy and participate freely in open source.
