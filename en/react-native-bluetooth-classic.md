> Template version: v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-bluetooth-classic</code> </h1>
</p>

This project is based on [@react-native-ohos/react-native-bluetooth-classic](https://github.com/react-native-oh-library/react-native-bluetooth-classic).

It is available for direct download from npm. The new package name is: `@react-native-ohos/react-native-bluetooth-classic`. The version correspondence details are as follows:

| Name    | Version    | Release Information     | Supported RN Version    | Supported Autolink     | Compile API Version     | Community Baseline Version    | npm Address                |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-bluetooth-classic | ~1.74.0    | [@react-native-ohos/react-native-bluetooth-classic Releases](https://github.com/react-native-oh-library/react-native-bluetooth-classic/releases) | 0.82.* | Yes | API12+ | 1.73.0 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-bluetooth-classic?activeTab=versions) |

| @react-native-ohos/react-native-bluetooth-classic | ~1.73.0    | [@react-native-ohos/react-native-bluetooth-classic Releases](https://github.com/react-native-oh-library/react-native-bluetooth-classic/releases) | 0.77.* | No | API12+ | 1.73.0 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-bluetooth-classic?activeTab=versions) |
| @react-native-ohos/react-native-bluetooth-classic | ~1.73.0    | [@react-native-ohos/react-native-bluetooth-classic Releases](https://github.com/react-native-oh-library/react-native-bluetooth-classic/releases) | 0.72.* | Yes | API12+ | 1.73.0 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-bluetooth-classic?activeTab=versions) |

## 1. Installation and Usage

Go to the project directory and execute the following instruction:

<!-- tabs:start -->

#### **npm**

```bash
npm install @react-native-ohos/react-native-bluetooth-classic
```

#### **yarn**

```bash
yarn add @react-native-ohos/react-native-bluetooth-classic
```

<!-- tabs:end -->

The following code shows the basic use scenario of the repository:

> [!WARNING] The name of the imported repository remains unchanged.

```js
import React, { useState } from 'react';
import { View, Text, TouchableOpacity, StyleSheet, ScrollView } from 'react-native';
import RNBluetoothClassic from 'react-native-bluetooth-classic';

const BluetoothDemo = () => {
  const [result, setResult] = useState('');
  const [isLoading, setIsLoading] = useState(false);
  const runQuickCheck = async () => {
    setIsLoading(true);
    try {
      let testResult = '';
      const available = await RNBluetoothClassic.isBluetoothAvailable();
      const enabled = await RNBluetoothClassic.isBluetoothEnabled();
      testResult += `Bluetooth available: ${available}\n`;
      testResult += `Bluetooth enabled: ${enabled}\n\n`;
      const bonded = await RNBluetoothClassic.getBondedDevices();
      testResult += `Bonded devices:  ${bonded.length}\n`;
      if (bonded.length > 0) {
        testResult += `Example: ${bonded[0].name || '(no name)'} / ${bonded[0].address}\n`;
      }
      setResult(testResult);
    } catch (error) {
      setResult(`failed: ${error.message}`);
    } finally {
      setIsLoading(false);
    }
  };
  return (
    <ScrollView style={styles.container}>
      <Text style={styles.title}>react-native-bluetooth-classic</Text>
      <TouchableOpacity 
        style={[styles.button, isLoading && styles.buttonDisabled]} 
        onPress={runQuickCheck}
        disabled={isLoading}
      >
        <Text style={styles.buttonText}>
          {isLoading ? 'loading...' : 'Click to test'}
        </Text>
      </TouchableOpacity>
      <Text style={styles.resultTitle}>result:</Text>
      <View style={styles.resultBox}>
        <Text style={styles.resultText}>{result || 'Click the button to start testing'}</Text>
      </View>
    </ScrollView>
  );
};
const styles = StyleSheet.create({
  container: {
    flex: 1,
    padding: 20,
    backgroundColor: '#f5f5f5',
  },
  title: {
    fontSize: 20,
    fontWeight: 'bold',
    marginBottom: 20,
    textAlign: 'center',
    color: '#333',
  },
  button: {
    backgroundColor: '#2196F3',
    padding: 16,
    borderRadius: 8,
    alignItems: 'center',
    marginBottom: 16,
  },
  buttonDisabled: {
    backgroundColor: '#999',
    opacity: 0.6,
  },
  buttonText: {
    color: 'white',
    fontSize: 16,
    fontWeight: '600',
  },
  resultTitle: {
    fontSize: 16,
    fontWeight: 'bold',
    marginBottom: 10,
    color: '#555',
  },
  resultBox: {
    backgroundColor: 'white',
    borderWidth: 1,
    borderColor: '#ddd',
    borderRadius: 8,
    padding: 15,
    minHeight: 300,
  },
  resultText: {
    fontSize: 14,
    lineHeight: 22,
    color: '#333',
  },
});

export default BluetoothDemo;

```
## 2. Link

|                                      | Is supported autolink  | Supported RN Version |
|--------------------------------------|-----------------------|----------------------|
| ~1.74.0               |  Yes                   |  0.82                |
| ~1.73.0               |  No                   |  0.77                |
| ~1.73.0               |  Yes                   |  0.72                |

Using AutoLink need to be configured according to this document, Autolink Framework Guide Documentation: https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

If the version you use supports Autolink and the project has been connected to Autolink, skip the ManualLink configuration.
<details>
  <summary>ManualLink: this step is a guide to manually configure native dependencies.</summary>

First, use DevEco Studio to open the HarmonyOS project `harmony` in the project directory.

This step provides guidance for manually configuring native dependencies.

Open the `harmony` directory of the HarmonyOS project in DevEco Studio.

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
    "@react-native-ohos/react-native-bluetooth-classic": "file:../../node_modules/@react-native-ohos/react-native-bluetooth-classic/harmony/rn_bluetooth_classic.har"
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

### 2.3 Configuring CMakeLists and Introducing BluetoothClassicPackage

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
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-bluetooth-classic/src/main/cpp" ./rn_bluetooth_classic)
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
+ target_link_libraries(rnoh_app PUBLIC rn_bluetooth_classic)
# RNOH_END: manual_package_linking_2
```

Open `entry/src/main/cpp/PackageProvider.cpp` and add the following code:

```diff
#include "RNOH/PackageProvider.h"
#include "generated/RNOHGeneratedPackage.h"
#include "SamplePackage.h"
+ #include "BluetoothClassicPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
        std::make_shared<RNOHGeneratedPackage>(ctx),
        std::make_shared<SamplePackage>(ctx),
+       std::make_shared<BluetoothClassicPackage>(ctx),
    };
}
```

### 2.4 Introduce the BluetoothClassic Package component on the ArkTs side

Open the `entry/src/main/ets/RNPackagesFactory.ts` file and add the following code:

```diff
...
+ import { BluetoothClassicPackage } from '@react-native-ohos/react-native-bluetooth-classic/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
    new SamplePackage(ctx),
+   new BluetoothClassicPackage(ctx)
  ];
}

```
</details>

### 2.5 Running

Click the `sync` button in the upper right corner.

Alternatively, run the following instruction on the terminal:

```bash
cd entry
ohpm install
```

Then build and run the code.

## 3. Constraints

### 3.1 Compatibility

Verified in the following versions.

1. RNOH: 0.72.33; SDK：OpenHarmony 5.0.0.71(API Version 12 Release); IDE：DevEco Studio 5.0.3.900; ROM：NEXT.0.0.71;
2. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
3. RNOH: 0.82.7; SDK: HarmonyOS 6.0.1 Release SDK; IDE: DevEco Studio 6.0.1 Release; ROM:6.0.0.328 SP26;

### 3.2 Permission Requirements

#### Include applicable permissions in the module.json5 file within the entry directory.

Open the `entry/src/main/module.json5` file and add the following code:

```diff
...
"requestPermissions": [
+  {
+    "name": "ohos.permission.ACCESS_BLUETOOTH",
+    "reason": "$string:Access_Bluetooth",
+    "usedScene": { "abilities": ["EntryAbility"], "when": "inuse" }
+  },
+  {
+    "name": "ohos.permission.DISCOVER_BLUETOOTH",
+    "reason": "$string:Access_Bluetooth",
+    "usedScene": { "abilities": ["EntryAbility"], "when": "inuse" }
+  },
+  {
+    "name": "ohos.permission.USE_BLUETOOTH",
+    "reason": "$string:Access_Bluetooth",
+    "usedScene": { "abilities": ["EntryAbility"], "when": "inuse" }
+  },
+  {
+    "name": "ohos.permission.APPROXIMATELY_LOCATION",
+    "reason": "$string:locationReason",
+    "usedScene": { "abilities": ["EntryAbility"], "when": "inuse" }
+  },
 ]

#### Apply the reasons for applicable permission in the entry directory.

Open the `entry/src/main/resources/base/element/string.json` file and add the following code:

```diff
...
{
  "string": [
+    {
+      "name": "Access_Bluetooth",
+      "value": "access Bluetooth"
+    },
+    {
+      "name": "locationReason",
+      "value": "location reason"
+    }
  ]
}

#### Configure in EntryAbility

Open the  `entry/src/main/ets/entryability/EntryAbility.ets` file and add the following code:


```diff
import { RNAbility } from '@rnoh/react-native-openharmony';
+ import Want from '@ohos.app.ability.Want';
+ import abilityAccessCtrl, { Permissions, PermissionRequestResult } from '@ohos.abilityAccessCtrl';

export default class EntryAbility extends RNAbility {
+   private done = false;
+   onCreate(want: Want): void {
+     super.onCreate(want);
+   }
+   onForeground(): void {
+     super.onForeground();
+     if (this.done) return;
+     this.done = true;
+     const perms: Permissions[] = [
+       'ohos.permission.ACCESS_BLUETOOTH',
+       'ohos.permission.DISCOVER_BLUETOOTH',
+       'ohos.permission.USE_BLUETOOTH',
+       'ohos.permission.APPROXIMATELY_LOCATION',
+     ];
+     abilityAccessCtrl.createAtManager().requestPermissionsFromUser(this.context, perms)
+       .then((r: PermissionRequestResult) => console.info('[EntryAbility]', JSON.stringify(r)))
+       .catch((e: Error) => console.error('[EntryAbility]', String(e)));
+   }
  getPagePath(): string {
    return 'pages/Index';
  }
}
```

## 4. API

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

**RNBluetoothClassic**

| Name | Description | Required | Platform | HarmonyOS Support  |
| ---- | ----------- | -------- | -------- | ------------------ |
| isBluetoothAvailable  | Query whether Bluetooth is supported on the device     | no | all      | yes |
| isBluetoothEnabled  | Whether Bluetooth is enabled     | no | all      | yes |
| requestBluetoothEnabled  | Request the user to enable Bluetooth     | no | android      | yes |
| openBluetoothSettings  | Open system Bluetooth settings     | no | android      | yes |
| getBondedDevices  | Get list of bonded devices     | no | all      | yes |
| getConnectedDevices  | Get list of connected devices     | no | all      | yes |
| connectToDevice  | Connect to device at the given address     | no | all      | yes |
| getConnectedDevice  | Get connected device info for the given address     | no | all      | yes |
| disconnectFromDevice  | Disconnect from the given address     | no | all      | yes |
| isDeviceConnected  | Query device connection status     | no | all      | yes |
| availableFromDevice  | Query amount of readable data     | no | all      | yes |
| readFromDevice  | Read data from device     | no | all      | yes |
| clearFromDevice  | Clear device read buffer     | no | all      | yes |
| writeToDevice  | Write data to device     | no | all      | yes |
| startDiscovery  | Start discovering nearby devices     | no | android      | yes |
| cancelDiscovery  | Cancel discovery     | no | android      | yes |
| pairDevice  | Pair with the specified device     | no | android      | yes |
| unpairDevice  | Unpair from the specified device     | no | android      | yes |
| accept  | Accept inbound connection as server     | no | android      | yes |
| cancelAccept  | Cancel accept     | no | android      | yes |
| setBluetoothAdapterName  | Set local Bluetooth adapter name     | no | android      | no |
| addListener  | Increment native listener count for the event type     | no | all      | yes |
| removeListener  | Decrement native listener count for the event type     | no | all      | yes |
| removeAllListeners  | Clear listener count for the event type     | no | all      | yes |

## 5. Known Issues

- [ ] The setBluetoothAdapterName feature is unavailable: [issue#3](https://github.com/react-native-oh-library/react-native-bluetooth-classic/issues/3)
- [ ] The unpairDevice interface has functional limitations: [issue#4](https://github.com/react-native-oh-library/react-native-bluetooth-classic/issues/4)

## 6. Others

## 7. License

This project is licensed under [The MIT License (MIT)](https://github.com/kenjdavidson/react-native-bluetooth-classic/blob/master/LICENSE).

