> Documentation template: v0.4.1

# <center>react-native-safe-area-context</center>

This project is based on [react-native-safe-area-context](https://github.com/react-native-oh-library/react-native-safe-area-context).

| Third-party library name | Third-party library version | Release information | Supported RN version | Autolink | Compiled API version | Community baseline version | npm address |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-safe-area-context  | ~ 5.1.1    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-safe-area-context/releases) | 0.61.* | No | API12+ | 5.1.0 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-safe-area-context) |

## Introduction

react-native-safe-area-context is mainly used to uniformly obtain the device safe area margin information, helping developers deal with UI occlusion problems caused by status bars, notches, bottom navigation bars, and other system interfaces.

## Download and Installation

Enter the project directory and enter the following command:

**npm**

```bash
npm install @react-native-ohos/react-native-safe-area-context
```

**yarn**

```bash
yarn add @react-native-ohos/react-native-safe-area-context
```

## Link

|                                      | Whether to support autolink | RN framework version |
|--------------------------------------|----------------------------|----------------------|
| ~ 5.1.1                               |  No                        |  0.61              |

Projects using AutoLink need to be configured according to this document. Autolink framework guidance document: https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

If your version supports Autolink and the project has already been integrated with Autolink, you can skip the ManualLink configuration.

<details>
  <summary>ManualLink: This step is a guide for manually configuring native dependencies</summary>

  First, open the HarmonyOS project `harmony` in the project using DevEco Studio.

  ### 1. Overrides RN SDK

  In order to make the project depend on the same version of the RN SDK, it is necessary to add the overrides field in the `oh-package.json5` in the root directory of the project, pointing to the RN SDK version that the project needs to use. The replacement version can be a specific version number, a fuzzy version, or a local HAR package or source code directory.

  For the function of this field, please read [official description](https://developer.huawei.com/consumer/en/doc/harmonyos-guides-V5/ide-oh-package-json5-V5#en-us_topic_0000001792256137_overrides)

  ```json
  {
    "overrides": {
      "@rnoh/react-native-openharmony": "^0.77.64" // ohpm online version
      // "@rnoh/react-native-openharmony" : "./react_native_openharmony.har" // pointing to the local har package path
      // "@rnoh/react-native-openharmony" : "./react_native_openharmony" // pointing to the source code path
    }
  }
  ```

  ### 2. Introduce Native Code

  Currently there are two methods:

  - Introduce through har package;
  - Directly link source code.

  Method 1: Introduce through har package (recommended)

  > [!TIP] The har package is located in the `harmony` folder under the third-party library installation path.

  Open `entry/oh-package.json5` and add the following dependency

  ```json
  "dependencies": {
      "@react-native-ohos/react-native-safe-area-context": "file:../../node_modules/@react-native-ohos/react-native-safe-area-context/harmony/safe_area.har"
    }
  ```

  Click the `sync` button in the upper right corner

  Or execute in the command line terminal:

  ```bash
  cd entry
  ohpm install
  ```

  Method 2: Directly link source code

  > [!TIP] If you need to directly link the source code, please refer to [Directly Linking Source Code Instructions](https://gitcode.com/OpenHarmony-RN/usage-docs/blob/master/zh-cn/link-source-code.md)

  ### 3. Configure CMakeLists and Introduce SafeAreaViewPackage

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
  + add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-safe-area-context/src/main/cpp" ./safe-area)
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
  + target_link_libraries(rnoh_app PUBLIC rnoh_safe_area)
  # RNOH_END: manual_package_linking_2
  ```

  Open `entry/src/main/cpp/PackageProvider.cpp` and add:

  ```diff
  #include "RNOH/PackageProvider.h"
  #include "SamplePackage.h"
  + #include "SafeAreaViewPackage.h"

  using namespace rnoh;

  std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
      return {
        std::make_shared<SamplePackage>(ctx),
  +     std::make_shared<SafeAreaViewPackage>(ctx)
      };
  }
  ```

  ### 4. Introduce SafeAreaViewPackage on the ArkTs Side

  Open `entry/src/main/ets/RNPackagesFactory.ts` and add:

  > [!TIP] Version 6.4.1-0.1.13 and above require

  ```diff
    ...
  + import {SafeAreaViewPackage} from '@react-native-ohos/react-native-safe-area-context/ts';

  export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
    return [
  +   new SafeAreaViewPackage(ctx)
    ];
  }
  ```
</details>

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

The content of this document is based on the following versions verified:

1. RNOH: 0.61; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

## Usage Example

The following code demonstrates the basic usage scenario of this library:

> [!WARNING] When using, the imported library name remains unchanged.

```javascript
import React from "react";
import { Text, View } from "react-native";
import {
  SafeAreaProvider,
  SafeAreaView,
  initialWindowMetrics,
} from "react-native-safe-area-context";

const App = () => {
  return (
    <SafeAreaProvider initialMetrics={initialWindowMetrics}>
      <SafeAreaView style={{ flex: 1, backgroundColor: "red" }}>
        <View style={{ flex: 1, justifyContent: 'center', alignItems: 'center' }}>
          <Text>hello</Text>
        </View>
      </SafeAreaView>
    </SafeAreaProvider>
  );
};

export default App;
```

## Interface Description

> [!TIP] The "Platform" column indicates the platforms supported by the original third-party library for this attribute.

> [!TIP] The "HarmonyOS Support" column indicates whether the HarmonyOS platform supports this attribute: "yes" means supported, "no" means not supported, and "partially" means partially supported. The usage method is consistent across platforms, and the effect is consistent with iOS or Android.

### SafeAreaProvider Component

You should add SafeAreaProvider to the root component of your application. When using react-native-screens, you may also need to add it elsewhere, such as at the root of modals and routes.

Please note that the Provider should not be placed inside a View using Animated animations or inside a ScrollView, as this may cause very frequent updates.

| Name       | Parameter Type     | Required | Platform | HarmonyOS Support | Description |
|------------|--------------------|----------|----------|-------------------|-------------|
| `Props` |  object | no | All | yes | Accepts all View properties. Default style is {flex: 1}. |
| `initialMetrics` |  object | no | All | yes | Can be used to provide initial values for frame and insets, allowing immediate rendering. For more information on how to use this property, see the optimization section. |

### SafeAreaView Component

SafeAreaView is a regular View component that applies safe area insets as padding or margin.

| Name       | Parameter Type     | Required | Platform | HarmonyOS Support | Description |
|------------|--------------------|----------|----------|-------------------|-------------|
| `Props` | object | no | All | yes | Accepts all View properties. Default style is {flex: 1}. |
| `edges` | array  | no | All | yes | Sets the edges to which safe area insets should be applied. Defaults to all. |
| `mode`  | string | no | All | yes | Optional, padding (default) or margin. Applies the safe area to padding or margin. | 

### API Component

| Name       | Type     | Required | Platform | HarmonyOS Support | Description |
| ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------ | -------- | -------- | -------- |
| useSafeAreaInsets |  object | no | All | yes | Returns the safe area insets from the nearest Provider. |
| useSafeAreaFrame  |  object | no | All | yes | Returns the frame from the nearest Provider. This can be used as an alternative to the Dimensions module. |
| SafeAreaInsetsContext | object | no | All | yes | Provides the safe area insets value as a React Context. |
| withSafeAreaInsets<sup>5.1.1+</sup> | function | no | All | yes | Higher-order component that provides safe area insets as the insets prop. |
| SafeAreaFrameContext | object | no | All | yes | Provides the safe area frame value as a React Context. |
| initialWindowMetrics | object | no | All | yes | The insets and frame of the window at initial rendering. This can be used together with the initialMetrics of SafeAreaProvider. |
| SafeAreaListener<sup>5.6.3+</sup>  | object | no | All | yes | Listens for changes in the safe area of the rendered position. |

## Remaining Issues

## Other

## Directory Structure
````
/rntpc_react-native-safe-area-context # Project root directory
├── harmony  # HarmonyOS adaptation code
│    └─ safe_area.har  # har package
│    └─ safe_area  # HarmonyOS adaptation core code
│          └─ index.ets  # HarmonyOS adaptation code entry    
│          └─ src/main/ets # Specific functional implementation   
│              └─ SafeViewTurboModule.ts  
│              └─ SafeAreaProvider.ets  
│              └─ SafeAreaProviderModifier.ets 
│              └─ SafeAreaViewPackage.s 
│              └─ SafeAreaViewModifier.ets 
│              └─ SafeViewTurboModule.ets 
├── src
│    └─ index.tsx  # Type declaration file
│    └─ NativeReactNativeOrientation.tsx  # Type declaration file
│    └─ SafeArea.types.ts  # Type file
│    └─ SafeAreaView.tsx  # Functional code
│    └─ index.tsx  # Entry file
├── README.md  # Documentation
├── package.json  # Package configuration              
````

## Contributing Code

If you encounter any problems during use, you can submit an [Issue](https://gitcode.com/openharmony-sig/rntpc_react-native-safe-area-context/issues), and we also welcome you to submit a [PR](https://gitcode.com/openharmony-sig/rntpc_react-native-safe-area-context/pulls).

## Open Source License

This project is based on [Apache License 2.0](https://github.com/th3rdwave/react-native-safe-area-context/blob/main/LICENSE), please feel free to enjoy and participate in open source.