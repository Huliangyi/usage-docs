# RNOH 0.61 Framework Usage Guide

## Introduction

RNOH 0.61 is based on RNOH 0.77 with patches, adding an adaptation bridging layer outside the original interfaces.

## Installation and Usage

#### 1. Enter the project directory and run the following commands:
> [!TIP] # Replace with the path to the tgz package

#### **npm**

```bash
npm install @react-native-oh/react-native-harmony@0.77.64

npm install @react-native-oh/react-native-harmony-61-interop@file:#
```

#### **yarn**

```bash
yarn add @react-native-oh/react-native-harmony@0.77.64

yarn add @react-native-oh/react-native-harmony-61-interop@file:#
```

#### 2. Override RN SDK

To make the project depend on the same RNOH 0.77 base version, add the overrides field in the `oh-package.json5` file in the project root directory, pointing to the RNOH 0.77 version the project needs to use. The replacement version can be a specific version number, a fuzzy version, or a local HAR package or source code directory.

For more information about this field, please read the [official documentation](https://developer.huawei.com/consumer/en/doc/harmonyos-guides-V5/ide-oh-package-json5-V5#en-us_topic_0000001792256137_overrides)

```json
{
  "overrides": {
    "@rnoh/react-native-openharmony": "^0.77.64" // ohpm online version
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony.har" // Path to local har package
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony" // Path to source code
  }
}
```

#### 3. Import Har Package

Open `entry/oh-package.json5` and add the following dependency:

```json
"dependencies": {
    "@rnoh/react-native-openharmony-61-interop": "file:./react_native_harmony_61_interop.har",
  }
```

#### 4. Configure CMakeLists and Import ReactNativeHarmony61InteropPackage

Open `entry/src/main/cpp/CMakeLists.txt` and add:

```diff
+ set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")

# RNOH_BEGIN: manual_package_linking_1
+ add_subdirectory("${OH_MODULES}/@rnoh/react-native-openharmony-61-interop/src/main/cpp" ./react-native-harmony-61-interop)
# RNOH_END: manual_package_linking_1

# RNOH_BEGIN: manual_package_linking_2
+ target_link_libraries(rnoh_app PUBLIC rnoh_interop_61)
# RNOH_END: manual_package_linking_2
```

Open `entry/src/main/cpp/PackageProvider.cpp` and add:

```diff
#include "RNOH/PackageProvider.h"
#include "generated/RNOHGeneratedPackage.h"
+ #include "ReactNativeHarmony61InteropPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
      std::make_shared<RNOHGeneratedPackage>(ctx),
+     std::make_shared<ReactNativeHarmony61InteropPackage>(ctx),
    };
}
```

#### 5. Import ReactNativeHarmony61InteropPackage in ArkTs Side

Open `entry/src/main/ets/RNPackagesFactory.ts` and add:

```diff
  ...
+ import ReactNativeHarmony61InteropPackage from "@rnoh/react-native-openharmony-61-interop";

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
+    new ReactNativeHarmony61InteropPackage(ctx)
  ];
}
```

#### 6. Run

Click the `sync` button in the upper right corner

Or execute in the terminal:

```bash
cd entry
ohpm install
```

Then compile and run.
