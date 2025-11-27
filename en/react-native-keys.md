> Template Version: v0.2.2

<p align="center">
  <h1 align="center"> <code>react-native-keys</code> </h1>
</p>
<p align="center">
    <a href="https://github.com/numandev1/react-native-keys">
        <img src="https://img.shields.io/badge/platforms-android%20|%20ios%20|%20harmony%20-lightgrey.svg" alt="Supported platforms" />
    </a>
    <a href="https://github.com/numandev1/react-native-keys/blob/main/LICENSE">
        <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License" />
    </a>
</p>

> [!TIP] [Github Address](https://github.com/react-native-oh-library/react-native-keys)

## Installation & Usage

Please check the corresponding version information in the third-party library's Releases:

| Third-party Version | Release Information | Supported RN Version |
| ------------------- | ------------------- | -------------------- |
| 0.7.11 | [@react-native-oh-library/react-native-keys Releases](https://github.com/react-native-oh-library/react-native-keys/releases) | 0.72 |
| 0.8.0 | [@react-native-ohos/react-native-keys Releases](https://github.com/react-native-oh-library/react-native-keys/releases) | 0.77 |

For older versions not published to npm, please refer to the [Installation Guide](/zh-cn/tgz-usage.md) to install the tgz package.

Navigate to your project directory and run the following command:

<!-- tabs:start -->

#### **npm**

```bash
# 0.72
npm install @react-native-oh-tpl/react-native-keys

# 0.77
npm install @react-native-ohos/react-native-keys
```

#### **yarn**

```bash
# 0.72
yarn add @react-native-oh-tpl/react-native-keys

# 0.77
yarn add @react-native-ohos/react-native-keys
```

<!-- tabs:end -->

The following code demonstrates basic usage scenarios of this library:

> [!WARNING] The import library name remains unchanged during use.

1. Create a new file named `keys.development.json` in the root directory of your React Native app. Add environment variables that need protection in the secure object, and add environment variables for public use in the public object, as shown below:

```json
{
  "secure": {
    "GOOGLE_API": "ABCD",
    "BRANCH_API": "ABCDEF"
  },
  "public": {
    "APP_NAME": "Keys Example",
    "BUNDLE_ID": "com.example.rnkeys.dev",
    "ANDROID_CODE": "50",
    "PACKAGE_ID": "com.example.rnkeys.dev"
  }
}
```

2. Use Public Keys & Secure Keys

```js
import Keys from 'react-native-keys';

Keys.API_URL;
Keys.URI_SCHEME;

Keys.secureFor('API_TOKEN');
Keys.secureFor('GOOGLE_API_KEY');
Keys.secureFor('SECRET_KEY');
```

## Link

Currently, HarmonyOS does not support AutoLink, so the Link step requires manual configuration.

First, you need to open the HarmonyOS project `harmony` within your project using DevEco Studio.

### 1. Add the overrides field to the root `oh-package.json`

```json
{
  ...
  "overrides": {
    "@rnoh/react-native-openharmony" : "./react_native_openharmony"
  }
}
```

### 2. Import Native Code

There are currently two methods:

1. Import via har package (Recommended until IDE functionality is improved);
2. Link source code directly.

Method 1: Import via har package (Recommended)

> [!TIP] The har package is located in the `harmony` folder of the installed third-party library path.

Open `entry/oh-package.json5` and add the following dependencies:

v0.7.11

```json
"dependencies": {
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony",
    "@react-native-oh-tpl/react-native-keys": "file:../../node_modules/@react-native-oh-tpl/react-native-keys/harmony/rnoh_keys.har"
  }
```

v0.8.0

```json
"dependencies": {
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony",
    "@react-native-ohos/react-native-keys": "file:../../node_modules/@react-native-ohos/react-native-keys/harmony/rnoh_keys.har"
  }
```

Click the `sync` button in the top right corner.

Or execute in the terminal:

```bash
cd entry
ohpm install
```

Method 2: Link Source Code Directly

> [!TIP] If you need to link source code directly, please refer to the [Direct Link Source Code Guide](/zh-cn/link-source-code.md).

### 3. Configure CMakeLists and Import RNOHKeysPackage

Open `entry/src/main/cpp/CMakeLists.txt` and add:

```cmake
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
// v0.77.11
+ add_subdirectory("${OH_MODULES}/@react-native-oh-tpl/react-native-keys/src/main/cpp" ./rnohkeys)
// v0.8.0
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-keys/src/main/cpp" ./rnohkeys)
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
+ target_link_libraries(rnoh_app PUBLIC rnoh_keys)
# RNOH_END: manual_package_linking_2
```

Open `entry/src/main/cpp/PackageProvider.cpp` and add:

```c++
#include "RNOH/PackageProvider.h"
#include "generated/RNOHGeneratedPackage.h"
#include "SamplePackage.h"
+ #include "RNKeysPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
        std::make_shared<RNOHGeneratedPackage>(ctx),
        std::make_shared<SamplePackage>(ctx),
+       std::make_shared<RNOHKeysPackage>(ctx),
    };
}
```

### 4. Import RNKeysPackage on the ArkTS Side

Open `entry/src/main/ets/RNPackagesFactory.ts` and add:

```typescript
  ...
  // v0.7.11
+ import { RNKeysPackage } from '@react-native-oh-tpl/react-native-keys';
  // v0.8.0
+ import { RNKeysPackage } from '@react-native-ohos/react-native-keys';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
    new SamplePackage(ctx),
+   new RNKeysPackage(ctx)
  ];
}
```

### 5. Create Pre-run Script in DevEco (Generate Encryption/Decryption Code and Build Configuration Files)

> [!TIP] Remember to click the Apply button to make the configuration take effect after completing the following steps.

1. Click entry in the top right corner -> Edit Configurations... to open the configuration panel
2. Click the + in the top left corner of the panel, select Shell Script, open the new script configuration panel, and configure according to the following image prompts:
   ![shell script config](../img/rnkeys/RNKeys_Script_Config.PNG)
3. Configure entry -> Before Launch, click the plus sign to select Run Another Configuration, select the Shell Script configured in the previous step, and drag the configuration above Hvigor-Build Make:
   ![entry config](../img/rnkeys/entry_config.PNG)

### 6. Run

Click the `sync` button in the top right corner.

Or execute in the terminal:

```bash
cd entry
ohpm install
```

Then compile and run.

## Constraints & Limitations

### Compatibility

To use this library, you need the correct React-Native and RNOH versions. Additionally, you need to use the matching DevEco Studio and phone ROM.

Verified in the following versions:

1. RNOH: 0.72.38; SDK: HarmonyOS-5.0.0(API12); ROM: 5.0.0.107;
2. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.868; ROM: 6.0.0.112;

## API

> [!TIP] The "Platform" column indicates the platforms supported by the original third-party library for that property.

> [!TIP] The "HarmonyOS Support" column: 'Yes' means the property is supported on the HarmonyOS platform; 'No' means it is not supported; 'partially' means partial support. The usage method is consistent across platforms, with effects benchmarked against iOS or Android.

| Name | Description | Type | Required | Platform | HarmonyOS Support |
|-----------------|----------------------|----------|----------|-------------|-------------------|
| Keys attributes | Get public value | object | No | iOS/Android | Yes |
| Keys.publicKeys | Get all public values | function | No | iOS/Android | Yes |
| Keys.secureFor | Get secret value | function | No | iOS/Android | Yes |

## Known Issues

## Others

## License

This project is based on [The MIT License (MIT)](https://github.com/numandev1/react-native-keys/blob/main/LICENSE). Feel free to enjoy and contribute to open source.