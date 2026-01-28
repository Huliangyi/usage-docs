> Template version: v0.2.2

<p align="center">
  <h1 align="center"> <code>react-native-device-info</code> </h1>
</p>
<p align="center">
    <a href="https://github.com/react-native-device-info/react-native-device-info">
        <img src="https://img.shields.io/badge/platforms-android%20|%20ios%20|%20Windows%20|%20Web%20|%20visionOS%20|%20harmony%20-lightgrey.svg" alt="Supported platforms" />
    </a>
    <a href="https://github.com/react-native-device-info/react-native-device-info/blob/master/LICENSE">
        <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License" />
    </a>
</p>

> [!TIP] [GitHub address](https://github.com/react-native-oh-library/react-native-device-info)


## Installation and Usage

Please refer to the Releases page of the third-party library for the corresponding version information

| Third-party Library Version | Release Information                                                     | Supported RN Version |
|-------| ------------------------------------------------------------ | ---------- |
| <= 11.1.0-0.0.8@deprecated | [@react-native-oh-tpl/react-native-device-info Releases(deprecated)](https://github.com/react-native-oh-library/react-native-device-info/releases) | 0.72       |
| 11.1.1 | [@react-native-ohos/react-native-device-info Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-device-info/releases)                        | 0.72       |
| 14.0.5  | [@react-native-ohos/react-native-device-info Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-device-info/releases)                        | 0.77       |
| 14.1.2  | [@react-native-ohos/react-native-device-info Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-device-info/releases)                        | 0.82       |

For older versions that are not published to npm, please refer to the [installation guide](/en/tgz-usage-en.md) to install the tgz package.

Go to the project directory and execute the following instruction:

<!-- tabs:start -->

#### **npm**

```bash
npm install @react-native-ohos/react-native-device-info
```

#### **yarn**

```bash
yarn add @react-native-ohos/react-native-device-info
```

<!-- tabs:end -->

The following code shows the basic use scenario of the repository:

> [!WARNING] The name of the imported repository remains unchanged.

```js

import {
  SafeAreaView,
  ScrollView,
  StatusBar,
  StyleSheet,
  Text,
  useColorScheme,
  View,
} from 'react-native';
import React, { useState, useEffect } from 'react';
import DeviceInfo from 'react-native-device-info';
import { Colors } from 'react-native/Libraries/NewAppScreen';

function App() {
  const isDarkMode = useColorScheme() === 'dark';
  const [deviceInfo, setDeviceInfo] = useState({
    BundleId: '',
    Version: '',
    ReadableVersion: '',
    BuildNumber: '',
    Tablet: false,
    ApplicationName: '',
    Brand: '',
    Model: '',
    DeviceType: '',
    DeviceName: '',
  });

  useEffect(() => {
    const fetchDeviceInfo = async () => {
      const BundleId = await DeviceInfo.getBundleId();
      const Version = await DeviceInfo.getVersion();
      const ReadableVersion = await DeviceInfo.getReadableVersion();
      const BuildNumber = await DeviceInfo.getBuildNumber();
      const Tablet = await DeviceInfo.isTablet();
      const ApplicationName = await DeviceInfo.getApplicationName();
      const Brand = await DeviceInfo.getBrand();
      const Model = await DeviceInfo.getModel();
      const DeviceType = await DeviceInfo.getDeviceType();
      const DeviceName = await DeviceInfo.getDeviceName();

      setDeviceInfo({
        BundleId,
        Version,
        ReadableVersion,
        BuildNumber,
        Tablet,
        ApplicationName,
        Brand,
        Model,
        DeviceType,
        DeviceName,
      });
    };

    fetchDeviceInfo();
  }, []);

  const backgroundStyle = {
    backgroundColor: isDarkMode ? Colors.darker : Colors.lighter,
  };

  return (
    <SafeAreaView style={backgroundStyle}>
      <StatusBar
        barStyle={isDarkMode ? 'light-content' : 'dark-content'}
        backgroundColor={backgroundStyle.backgroundColor}
      />
      <ScrollView
        contentInsetAdjustmentBehavior="automatic"
        style={backgroundStyle}>
        <View
          style={{
            backgroundColor: isDarkMode ? Colors.black : Colors.white,
            padding: 16,
          }}>
          <Text style={styles.sectionTitle}>Device Information</Text>
          <Text style={styles.infoText}>BundleId: {deviceInfo.BundleId}</Text>
          <Text style={styles.infoText}>Version: {deviceInfo.Version}</Text>
          <Text style={styles.infoText}>ReadableVersion: {deviceInfo.ReadableVersion}</Text>
          <Text style={styles.infoText}>BuildNumber: {deviceInfo.BuildNumber}</Text>
          <Text style={styles.infoText}>Tablet: {deviceInfo.Tablet ? 'Yes' : 'No'}</Text>
          <Text style={styles.infoText}>ApplicationName: {deviceInfo.ApplicationName}</Text>
          <Text style={styles.infoText}>Brand: {deviceInfo.Brand}</Text>
          <Text style={styles.infoText}>Model: {deviceInfo.Model}</Text>
          <Text style={styles.infoText}>DeviceType: {deviceInfo.DeviceType}</Text>
          <Text style={styles.infoText}>DeviceName: {deviceInfo.DeviceName}</Text>
        </View>
      </ScrollView>
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  sectionTitle: {
    fontSize: 24,
    fontWeight: 'bold',
    marginBottom: 16,
  },
  infoText: {
    fontSize: 16,
    marginBottom: 8,
  },
});

export default App;

```
> [!TIP] if calling the getFontScale interface, the following configuration is required.
```
1. add a configurationion.json file to the Harmony/AppScope/resources/base/profile folder, with the following content：

{
  "configuration": {
    "fontSizeScale": "followSystem",
    "fontSizeMaxScale": "3.2"
  }
}

2.Configure "configuration" in the Harry/AppScope/app.json5 file as follows: "$profile: configuration"：
{
  "app": {
    "bundleName": "com.example.test",
    "vendor": "example",
    "versionCode": 1000000,
    "versionName": "1.0.0",
    "icon": "$media:app_icon",
    "label": "$string:app_name",
    "distributedNotificationEnabled": true,
  + "configuration": "$profile:configuration"
  }
}
```

## Use Codegen


This library has been adapted for `Codegen`. Before using it, you need to proactively generate the bridge code for the third-party library. For details, please refer to the [Codegen Usage Documentation](/en/codegen.md).

## Link

|                                      | Is supported autolink | Supported RN Version |
|--------------------------------------|-----------------------|----------------------|
| ~14.1.2                              |  No                   |  0.82                |
| ~14.0.5                              |  No                   |  0.77                |
| ~11.1.1                              |  Yes                  |  0.72                |
| <= 11.1.0-0.0.8@deprecated           |  No                   |  0.72                |

Using AutoLink need to be configured according to this document, Autolink Framework Guide Documentation: https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

If the version you use supports Autolink and the project has been connected to Autolink, skip the ManualLink configuration.
<details>
  <summary>ManualLink: this step is a guide to manually configure native dependencies.</summary>

First, use DevEco Studio to open the HarmonyOS project `harmony` in the project directory.

### 1. Adding the overrides Field to oh-package.json5 File in the Root Directory of the Project

```json
{
  ...
  "overrides": {
    "@rnoh/react-native-openharmony" : "./react_native_openharmony"
  }
}
```

### 2. Introducing Native Code

Currently, two methods are available:


Method 1 (recommended): Use the HAR file.

> [!TIP] The HAR file is stored in the `harmony` directory in the installation path of the third-party library.

Open `entry/oh-package.json5` file and add the following dependencies:

```json
"dependencies": {
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony",
    "@react-native-ohos/react-native-device-info": "file:../../node_modules/@react-native-ohos/react-native-device-info/harmony/device_info.har"
  }
```

Click the `sync` button in the upper right corner.

Alternatively, run the following instruction on the terminal:

```bash
cd entry
ohpm install
```

Method 2: Directly link to the source code.

> [!TIP] For details, see [Directly Linking Source Code](/en/link-source-code.md).

### 3.Configuring CMakeLists and Introducing RNDeviceInfoPackage

> If you are using version <= 11.1.0-0.0.8, please skip this chapter.

Open `entry/src/main/cpp/CMakeLists.txt` and add the following code

```diff
project(rnapp)
cmake_minimum_required(VERSION 3.4.1)
set(CMAKE_CXX_STANDARD 17)
set(RNOH_CPP_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../../../../oh_modules/@rnoh/react-native-openharmony/src/main/cpp")
+ set(REACT_NATIVE_DEVICE_INFO_CPP_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules/@react-native-ohos/react-native-device-info/src/main/cpp")
set(WITH_HITRACE_SYSTRACE 1)
add_compile_definitions(WITH_HITRACE_SYSTRACE)

add_subdirectory("${RNOH_CPP_DIR}" ./rn)
+ add_subdirectory("${REACT_NATIVE_DEVICE_INFO_CPP_DIR}" ./device_info)

add_library(rnoh_app SHARED
    "./PackageProvider.cpp"
    "${RNOH_CPP_DIR}/RNOHAppNapiBridge.cpp"
)
+ target_link_libraries(rnoh_app PUBLIC device_info)
```

Open `entry/src/main/cpp/PackageProvider.cpp` and add the following code:

0.77

```diff
#include "RNOH/PackageProvider.h"
#include "generated/RNOHGeneratedPackage.h"
+ #include "RNDeviceInfoPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
        std::make_shared<RNOHGeneratedPackage>(ctx),
        std::make_shared<SamplePackage>(ctx),
+       std::make_shared<RNDeviceInfoPackage>(ctx),
    };
}
```

0.72

```diff
#include "RNOH/PackageProvider.h"
#include "generated/RNOHGeneratedPackage.h"
+ #include "DeviceInfoPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
        std::make_shared<RNOHGeneratedPackage>(ctx),
        std::make_shared<SamplePackage>(ctx),
+       std::make_shared<DeviceInfoPackage>(ctx),
    };
}
```

### 4. Introducing RNDeviceInfoPackage to ArkTS

Open the `entry/src/main/ets/RNPackagesFactory.ts` file and add the following code:

0.77

```diff
  ...
+ import {RNDeviceInfoPackage} from '@react-native-ohos/react-native-device-info/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
    new SamplePackage(ctx),
+   new RNDeviceInfoPackage(ctx)
  ];
}
```

0.72

```diff
  ...
+ import {DeviceInfoPackage} from '@react-native-ohos/react-native-device-info/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
    new SamplePackage(ctx),
+   new DeviceInfoPackage(ctx)
  ];
}
```
</details>

## Running

Click the `sync` button in the upper right corner.

Alternatively, run the following instruction on the terminal:

```bash
cd entry
ohpm install
```

Then build and run the code.

## Constraints

### Compatibility

To use this repository, you need to use the correct React-Native and RNOH versions. In addition, you need to use DevEco Studio and the ROM on your phone.

Verified in the following versions.

1. RNOH: 0.72.96; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
2. RNOH: 0.72.33; SDK: HarmonyOS NEXT B1; IDE: DevEco Studio: 5.0.3.900; ROM: Next.0.0.71;
3. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

### Permission Requirements

#### Add permissions in the module.json5 file under the entry directory.

Open `entry/src/main/module.json5`, add the following permission：

```diff
...
"requestPermissions": [
  {
    "name": "ohos.permission.GET_NETWORK_INFO"
  },
  {
    "name": "ohos.permission.GET_WIFI_INFO"
  },
  {
    "name": "ohos.permission.DISTRIBUTED_DATASYNC",
    "reason": "$string:DATA_SYNC",
    "usedScene": {
      "abilities": [
        "EntryAbility"
      ],
      "when": "always"
    }
  }
]
```

## API

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

| Name | Description                                                                                                                                                                                                                                                                                                                                                                                     | Type | Required | Platform | HarmonyOS Support                             |
| ---- |-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------| ---- | -------- | -------- |-----------------------------------------------|
| getAndroidId  | Gets the ANDROID_ID. See API documentation for appropriate use.                                                                                                                                                                                                                                                                                                                                 | Promise<string>| No | Android      | no                                            |
| getApiLevel  | Gets the API level.                                                                                                                                                                                                                                                                                                                                                                             | Promise<number>| No | Android      | yes                                           |
| getApplicationName  | Gets the application name.                                                                                                                                                                                                                                                                                                                                                                      | string | No | IOS/Android/Windows/visionOS      | yes                                           |
| getAvailableLocationProviders  | Returns an object of platform-specfic location providers/servcies, with value whether or not they are currently available.boolean                                                                                                                                                                                                                                                               | Promise<object>  | No | IOS/Android/visionOS      | yes                                           |
| getBaseOs  | The base OS build the product is based on.                                                                                                                                                                                                                                                                                                                                                      | Promise<string>  | No | Android/Windows/Web      | yes                                           |
| getBuildId  | Gets build number of the operating system.                                                                                                                                                                                                                                                                                                                                                      | Promise<string>  | No | IOS/Android/Windows/visionOS      | yes                                           |
| getBatteryLevel  | Gets the battery level of the device as a float comprised between 0 and 1.                                                                                                                                                                                                                                                                                                                      | Promise<number>  | No | IOS/Android /Windows/Web/visionOS     | yes                                           |
| getBootloader  | The system bootloader version number.                                                                                                                                                                                                                                                                                                                                                           | Promise<string>  | No | Android      | yes                                           |
| getBrand  | Gets the device brand.                                                                                                                                                                                                                                                                                                                                                                          | string  | No | IOS/Android/Windows/visionOS      | yes                                           |
| getBuildNumber  | Gets the application build number.                                                                                                                                                                                                                                                                                                                                                              | string  | No | IOS/Android/Windows/visionOS      | yes                                           |
| getBundleId  | Gets the application bundle identifier.                                                                                                                                                                                                                                                                                                                                                         | string  | No | IOS/Android/Windows/visionOS      | yes                                           |
| isCameraPresent  | Tells if the device has any camera now.                                                                                                                                                                                                                                                                                                                                                         | Promise<boolean>  | No | Android/Windows/Web      | yes                                           |
| getCarrier  | Gets the carrier name (network operator).                                                                                                                                                                                                                                                                                                                                                       | Promise<string>  | No | IOS/Android      | yes                                           |
| getCodename  | The current development codename, or the string "REL" if this is a release build.                                                                                                                                                                                                                                                                                                               | Promise<string>  | No | Android      | yes                                           |
| getDevice  | The name of the industrial design.                                                                                                                                                                                                                                                                                                                                                              | Promise<string>  | No | Android      | yes                                           |
| getDeviceId  | Gets the device ID.                                                                                                                                                                                                                                                                                                                                                                             | string  | No | IOS/Android/Windows/visionOS     | no                                            |
| getDeviceType  | TReturns the device's type as a string                                                                                                                                                                                                                                                                                                                                                          | string  | No | IOS/Android/visionOS      | yes                                           |
| getDisplay  | A build ID string meant for displaying to the user.                                                                                                                                                                                                                                                                                                                                             | Promise<string>  | No | Android      | yes                                           |
| getDeviceName  | Gets the device name.                                                                                                                                                                                                                                                                                                                                                                           | Promise<string>  | No | IOS/Android/Windows/visionOS      | yes                                           |
| getDeviceNameSync  | Gets the device name.                                                                                                                                                                                                                                                                                                                                                                           | string  | No | No      | No                                            |
| getDeviceToken  | Gets the device token (see DeviceCheck). Only available for iOS 11.0+ on real devices. This will reject the promise when getDeviceToken is not supported, be careful with exception handling.                                                                                                                                                                                                   | Promise<string>  | No | IOS/visionOS      | no                                            |
| getFirstInstallTime  | Gets the time at which the app was first installed, in milliseconds.                                                                                                                                                                                                                                                                                                                            | Promise<number>  | No | IOS/Android/Windows/visionOS      | yes                                           |
| getFingerprint  | A string that uniquely identifies this build.                                                                                                                                                                                                                                                                                                                                                   | Promise<string>  | No | Windows      | no                                            |
| getFontScale  | Gets the device font scale. The font scale is the ratio of the current system font to the "normal" font size, so if normal text is 10pt and the system font is currently 15pt, the font scale would be 1.5 This can be used to determine if accessability settings has been changed for the device; you may want to re-layout certain views if the font scale is significantly larger ( > 2.0 ) | Promise<number>  | No | IOS/Android/Windows      | yes                                           |
| getFreeDiskStorage  | Method that gets available storage size, in bytes, taking into account both root and data file systems calculation.                                                                                                                                                                                                                                                                             | Promise<number>  | No | IOS/Android/Windows/Web/visionOS      | no                                            |
| getFreeDiskStorageOld  | Old implementation of method that gets available storage size, in bytes.                                                                                                                                                                                                                                                                                                                        | Promise<number>  | No | IOS/Android/Windows/Web/visionOS      | no                                            |
| getHardware  | The name of the hardware (from the kernel command line or /proc).                                                                                                                                                                                                                                                                                                                               | Promise<string>  | No | Android      | yes                                           |
| getHost  | Hostname                                                                                                                                                                                                                                                                                                                                                                                        | Promise<string>  | No | Android/Windows      | yes                                           |
| getHostNames  | Hostnames                                                                                                                                                                                                                                                                                                                                                                                       | Promise<string[]> | No | Windows      | no                                            |
| getIpAddress  | Deprecated Gets the device current IP address. (of wifi only) Switch to react-native-netinfo/netinfo or react-native-network-info                                                                                                                                                                                                                                                               | Promise<string>  | No |  IOS/Android/Windows/visionOS      | yes                                           |
| getIncremental  | The internal value used by the underlying source control to represent this build.                                                                                                                                                                                                                                                                                                               | Promise<string>  | No | Android      | yes                                           |
| getInstallerPackageName  | The internal value used by the underlying source control to represent this build.                                                                                                                                                                                                                                                                                                               | Promise<string>  | No | IOS/Android/Windows/visoinOS      | yes                                           |
| getInstallReferrer  | Gets the referrer string upon application installation.                                                                                                                                                                                                                                                                                                                                         | Promise<string>  | No | Android/Windows/Web      | no                                            |
| getInstanceId  | Gets the application instance ID.                                                                                                                                                                                                                                                                                                                                                               | Promise<string>  | No | Android      | yes                                           |
| getLastUpdateTime  | Gets the time at which the app was last updated, in milliseconds.                                                                                                                                                                                                                                                                                                                               | Promise<number>  | No | Android      | yes                                           |
| getMacAddress  | Gets the network adapter MAC address.                                                                                                                                                                                                                                                                                                                                                           | Promise<string>  | No | IOS/Android/visionOS      | no                                            |
| getManufacturer  | Gets the device manufacturer.                                                                                                                                                                                                                                                                                                                                                                   | Promise<string>  | No | IOS/Android/visoinOS      | yes                                           |
| getMaxMemory  | Returns the maximum amount of memory that the VM will attempt to use, in bytes.                                                                                                                                                                                                                                                                                                                 | Promise<number>  | No | Android/Windows/Web      | no                                            |
| getModel  | Gets the device model.                                                                                                                                                                                                                                                                                                                                                                          | string  | No | IOS/Android      | yes                                           |
| getPowerState  | Gets the power state of the device including the battery level, whether it is plugged in, and if the system is currently operating in low power mode.                                                                                                                                                                                                                                           | Promise<object>  | No | IOS/Android/Windows/Web/visionOS      | yes                                           |
| getProduct  | The name of the overall product.                                                                                                                                                                                                                                                                                                                                                                | Promise<string>  | No | Android      | yes                                           |
| getPreviewSdkInt  | The developer preview revision of a prerelease SDK.                                                                                                                                                                                                                                                                                                                                             | Promise<number>  | No | Android      | no                                            |
| getReadableVersion  | Gets the application human readable version (same as getVersion() + '.' + getBuildNumber())                                                                                                                                                                                                                                                                                                     | string  | No | IOS/Android/Windows/visionOS      | yes                                           |
| getSerialNumber  | Gets the device serial number. Will be 'unknown' in almost all cases unless you have a privileged app and you know what you're doing.                                                                                                                                                                                                                                                           | Promise<string>  | No | Android/Windows      | no                                            |
| getSecurityPatch  | The user-visible security patch level.                                                                                                                                                                                                                                                                                                                                                          | Promise<string>  | No | Android      | yes                                           |
| getSystemAvailableFeatures  | Returns a list of available system features on Android.                                                                                                                                                                                                                                                                                                                                         | Promise<string[]>  | No | Android      | no                                            |
| getSystemName  | Gets the device OS name.                                                                                                                                                                                                                                                                                                                                                                        | string  | No | IOS/Android/Windows/visoinOS      | yes                                           |
| getSystemVersion  | Gets the device OS version.                                                                                                                                                                                                                                                                                                                                                                     | string  | No | IOS/Android/Windows/visoinOS      | yes                                           |
| getTags  | Comma-separated tags describing the build.                                                                                                                                                                                                                                                                                                                                                      | Promise<string>  | No | Android      | no                                            |
| getType  | The type of build.                                                                                                                                                                                                                                                                                                                                                                              | Promise<string>  | No | Android      | yes                                           |
| getTotalDiskCapacity  | Method that gets full disk storage size, in bytes, taking into account both root and data file systems calculation.                                                                                                                                                                                                                                                                             | Promise<number>  | No | Android      | no                                            |
| getTotalDiskCapacityOld  | Old implementation of method that gets full disk storage size, in bytes.                                                                                                                                                                                                                                                                                                                        | Promise<number>  | No | Android      | no                                            |
| getTotalMemory  | Gets the device total memory, in bytes.                                                                                                                                                                                                                                                                                                                                                         | Promise<number>  | No | IOS/Android/Web/visionOS      | no                                            |
| getUniqueId  | Gets the device unique ID. On Android it is currently identical to in this module.                                                                                                                                                                                                                                                                                                              | Promise<string>  | No | IOS/Android/Windows/visionOS      | no                                            |
| getUsedMemory  | Gets the app memory usage, in bytes.                                                                                                                                                                                                                                                                                                                                                            | Promise<string>  | No | IOS/Android/Windows/Web/visionOs      | yes                                           |
| getUserAgent  | Gets the device User Agent.                                                                                                                                                                                                                                                                                                                                                                     | Promise<string>  | No | IOS/Android/Web/visionOs      | no                                            |
| getUserAgentSync  | Gets the device User Agent.                                                                                                                                                                                                                                                                                                                                                                     | string  | No | Android/Web     | no                                            |
| getVersion  | Gets the application version. Take into account that a version string is device/OS formatted and can contain any additional data (such as build number etc.). If you want to be sure about version format, you can use a regular expression to get the desired portion of the returned version string.                                                                                          | string  | No | IOS/Android/Windows/visionOS      | yes                                           |
| getBrightness  | Gets the current brightness level of the device's main screen. Currently iOS only. Returns a number between 0.0 and 1.0, inclusive.                                                                                                                                                                                                                                                             | Promise<number>  | No | IOS     | no                                            |
| hasGms  | Tells if the device supports Google Mobile Services.                                                                                                                                                                                                                                                                                                                                            | Promise<boolean>  | No | Android      | yes                                           |
| hasHms  | Tells if the device supports Huawei Mobile Services.                                                                                                                                                                                                                                                                                                                                            | Promise<boolean>  | No | Android      | yes                                           |
| hasNotch  | Tells if the device has a notch.                                                                                                                                                                                                                                                                                                                                                                | boolean  | No | IOS/Android/Windows/visionOS      | no                                            |
| hasDynamicIsland  | Tells if the device has a dynamic island.                                                                                                                                                                                                                                                                                                                                                       | boolean  | No | IOS/Android/Windows/visionOS      | no                                            |
| hasSystemFeature  | Tells if the device has a specific system feature.                                                                                                                                                                                                                                                                                                                                              | Promise<boolean>  | No | Android      | no                                            |
| isAirplaneMode  | Tells if the device is in Airplane Mode.                                                                                                                                                                                                                                                                                                                                                        | Promise<boolean>  | No | Android/ Web     | no                                            |
| isBatteryCharging  | Tells if the battery is currently charging.                                                                                                                                                                                                                                                                                                                                                     | Promise<boolean>  | No | IOS/Android/Windows/Web/visionOS      | yes                                           |
| isEmulator  | Tells if the application is running in an emulator.                                                                                                                                                                                                                                                                                                                                             | Promise<boolean>  | No | IOS/Android/Windows/visionOS      | no                                            |
| isKeyboardConnected  | Tells if the device has a keyboard connected.                                                                                                                                                                                                                                                                                                                                                   | Promise<boolean>  | No | Windows      | partially(Only supports asynchronous retrieval) |
| isLandscape  | Tells if the device is currently in landscape mode.                                                                                                                                                                                                                                                                                                                                             | Promise<boolean>  | No | IOS/Android/Windows/visionOs      | yes                                           |
| isLocationEnabled  | Allow access to user's location information                                                                                                                                                                                                                                                                                                                                                     | Promise<boolean>  | No | IOS/Android/Web/visionOS      | yes                                           |
| isMouseConnected  | Tells if the device has a mouse connected.                                                                                                                                                                                                                                                                                                                                                      | Promise<boolean>  | No | Windows   | partially(Only supports asynchronous retrieval)                                              |
| isHeadphonesConnected  | Tells if the device has a Headphones connected.                                                                                                                                                                                                                                                                                                                                                 | Promise<boolean>  | No | IOS/Android/visionOS      | yes                                           |
| isWiredHeadphonesConnected  | Tells if the device has a WiredHeadphones connected.                                                                                                                                                                                                                                                                                                                                            | Promise<boolean>  | No | IOS/Android/visionOS      | yes                                           |
| isBluetoothHeadphonesConnected  | Tells if the device has a BluetoothHeadphones connected.                                                                                                                                                                                                                                                                                                                                        | Promise<boolean>  | No | IOS/Android/visionOS      | yes                                           |
| isPinOrFingerprintSet  | Tells if a PIN number or a fingerprint was set for the device.                                                                                                                                                                                                                                                                                                                                  | Promise<boolean>  | No | IOS/Android/Windows/visoinOs      | yes                                           |
| isTablet  | Tells if the device is a tablet.                                                                                                                                                                                                                                                                                                                                                                | boolean  | No | IOS/Android/Windows/visoinOs      | yes                                           |
| isLowRamDevice  | Tells if the device has low RAM.                                                                                                                                                                                                                                                                                                                                                                | boolean  | No | Android      | yes                                           |
| isDisplayZoomed  | Tells if the user changed Display Zoom to Zoomed                                                                                                                                                                                                                                                                                                                                                | boolean  | No | IOS     | no                                            |
| isTabletMode  | Tells if the device is in tablet mode.                                                                                                                                                                                                                                                                                                                                                          | Promise<boolean>  | No | Windows     | no                                            |
| supported32BitAbis  | device support 32  Abis                                                                                                                                                                                                                                                                                                                                                                         | Promise<string[]>  | No | Windows     | yes                                           |
| supported64BitAbis  | device support 64 Abis                                                                                                                                                                                                                                                                                                                                                                          | Promise<string[]>  | No | Windows     | yes                                           |
| supportedAbis  | device support Abis                                                                                                                                                                                                                                                                                                                                                                             | Promise<string[]>  | No | IOS/Android/Windows/visoinOS     | yes                                           |
| syncUniqueId  | This method is intended for iOS,This synchronizes uniqueId with IDFV or sets new a random string,On iOS it uses the DeviceUID uid identifier. On other platforms it just call getUniqueId() in this module.                                                                                                                                                                                     | Promise<string>  | No | IOS/visionOS     | no                                            |
| getSupportedMediaTypeList  | This method gets the list of supported media codecs.                                                                                                                                                                                                                                                                                                                                            | Promise<string[]>  | No | IOS/Android      | yes                                           |
| getStartupTime<sup>14.0.4+</sup>     | Get the current application process startup time in milliseconds.                                                                                                                                                                                                                                                                                                                               | Promise\<number\> | Yes | iOS/Android/visionOS | yes |


## Known Issues

- [ ] Does not support getDeviceId() in harmony [issue#8](https://github.com/react-native-oh-library/react-native-device-info/issues/8)
- [ ] Does not support getDeviceToken() in harmony [issue#9](https://github.com/react-native-oh-library/react-native-device-info/issues/9)
- [ ] Does not support getFingerprint() in harmony [issue#10](https://github.com/react-native-oh-library/react-native-device-info/issues/10)
- [ ] Does not support getFreeDiskStorage() in harmony [issue#11](https://github.com/react-native-oh-library/react-native-device-info/issues/11)
- [ ] Does not support getFreeDiskStorageOld() in harmony [issue#12](https://github.com/react-native-oh-library/react-native-device-info/issues/12)
- [ ] Does not support getInstallReferrer() in harmony [issue#13](https://github.com/react-native-oh-library/react-native-device-info/issues/13)
- [ ] Does not support getMacAddress() in harmony [issue#14](https://github.com/react-native-oh-library/react-native-device-info/issues/14)
- [ ] Does not support getMaxMemory() in harmony [issue#15](https://github.com/react-native-oh-library/react-native-device-info/issues/15)
- [ ] Does not support getSerialNumber() in harmony [issue#16](https://github.com/react-native-oh-library/react-native-device-info/issues/16)
- [ ] Does not support getTags() in harmony [issue#17](https://github.com/react-native-oh-library/react-native-device-info/issues/17)
- [ ] Does not support getTotalDiskCapacity() in harmony [issue#18](https://github.com/react-native-oh-library/react-native-device-info/issues/18)
- [ ] Does not support getTotalDiskCapacityOld() in harmony [issue#19](https://github.com/react-native-oh-library/react-native-device-info/issues/19)
- [ ] Does not support getTotalMemory() in harmony [issue#20](https://github.com/react-native-oh-library/react-native-device-info/issues/20)
- [ ] Does not support getUniqueId() in harmony [issue#21](https://github.com/react-native-oh-library/react-native-device-info/issues/21)
- [ ] Does not support syncUniqueId() in harmony [issue#22](https://github.com/react-native-oh-library/react-native-device-info/issues/22)
- [ ] Does not support getUserAgent() in harmony [issue#23](https://github.com/react-native-oh-library/react-native-device-info/issues/23)
- [ ] Does not support getUserAgentSync() in harmony [issue#24](https://github.com/react-native-oh-library/react-native-device-info/issues/24) )
- [ ] Does not support hasNotch() in harmony [issue#25](https://github.com/react-native-oh-library/react-native-device-info/issues/25)
- [ ] Does not support hasDynamicIsland() in harmony [issue#26](https://github.com/react-native-oh-library/react-native-device-info/issues/26)
- [ ] Does not support hasSystemFeature() in harmony [issue#27](https://github.com/react-native-oh-library/react-native-device-info/issues/27)
- [ ] Does not support isEmulator() in harmony [issue#28](https://github.com/react-native-oh-library/react-native-device-info/issues/28) 
- [ ] Does not support isDisplayZoomed() in harmony [issue#29](https://github.com/react-native-oh-library/react-native-device-info/issues/29)
- [ ] Does not support getBrightness() in harmony [issue#30](https://github.com/react-native-oh-library/react-native-device-info/issues/30)
- [ ] Does not support isAirplaneMode() in harmony [issue#69](https://github.com/react-native-oh-library/react-native-device-info/issues/69)

## Others

## License

This project is licensed under [The MIT License (MIT)](https://github.com/react-native-device-info/react-native-device-info/blob/master/LICENSE).
