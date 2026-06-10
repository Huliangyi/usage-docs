> Template version: v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-device-info</code> </h1>
</p>

This project is based on [react-native-device-info](https://github.com/react-native-oh-library/react-native-device-info) 。

This third-party library has been migrated to Gitcode and is now available for direct download from npm, the new package name is：`@react-native-ohos/react-native-device-info` The version correspondence details are as follows：
| Name | Version | Release Information | Supported RN Version | Supported Autolink | Compile API Version | Community Baseline Version | npm Address     |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-device-info |   ~ 14.1.2    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-device-info/releases) | 0.82.* | No | API12+ | 14.1.1 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-device-info) |
| @react-native-ohos/react-native-device-info |   ~ 14.0.5    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-device-info/releases) | 0.77.* | No | API12+ | 14.0.4 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-device-info) |
| @react-native-ohos/react-native-device-info | ~ 11.1.1   | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-device-info/releases) | 0.72.* | Yes | API12+ | 11.1.0 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-device-info) |
| @react-native-oh-tpl/react-native-device-info | <= 11.1.0-0.0.8@deprecated    | [Github Releases](https://github.com/react-native-oh-library/react-native-device-info/releases) | 0.72.* | No | API12+ | 11.1.0 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-device-info) |


## 1. Installation and Usage

Go to the project directory and execute the following instruction:

<!-- tabs:start -->

#### npm

```bash
npm install @react-native-ohos/react-native-device-info
```

#### yarn

```bash
yarn add @react-native-ohos/react-native-device-info
```

<!-- tabs:end -->

The following code shows the basic use scenario of the repository:

> [!WARNING] The name of the imported repository remains unchanged.

```tsx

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

## 2. Manual Link

|                                      | Supported Autolink | Supported RN Version |
|--------------------------------------|--------------|--------|
| ~14.1.2                    | No           | 0.82   |
| ~14.0.5                    | No           | 0.77   |
| ~11.1.1                     | Yes          | 0.72   |
| <= 11.1.0-0.0.8@deprecated | No           | 0.72   |

Projects using AutoLink need to be configured according to this document, AutoLink framework guide.：https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

If the version you are using supports Autolink and the project has integrated Autolink, you can skip the ManualLink configuration.

<details>
  <summary>ManualLink: This step provides guidance for manually configuring native dependencies.</summary>

Open the `harmony` directory of the HarmonyOS project in DevEco Studio.

### 2.1. Overrides RN SDK

To ensure the project relies on the same version of the RN SDK, you need to add an `overrides` field in the project's root `oh-package.json5` file, specifying the RN SDK version to be used. The replacement version can be a specific version number, a semver range, or a locally available HAR package or source directory.

For more information about the purpose of this field, please refer to the [official documentation](https://developer.huawei.com/consumer/en/doc/harmonyos-guides-V5/ide-oh-package-json5-V5#en-us_topic_0000001792256137_overrides).
```json
{
  "overrides": {
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony"
  }
}
```

### 2.2. Introducing Native Code

Currently, two methods are available:

- Use the HAR file.
- Directly link to the source code。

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

### 2.3. Configuring CMakeLists and Introducing RNDeviceInfoPackage

> If you are using version <= 11.1.0-0.0.8, please skip this chapter.

Open `entry/src/main/cpp/CMakeLists.txt` and add the following code:

```diff
+ set(REACT_NATIVE_DEVICE_INFO_CPP_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules/@react-native-ohos/react-native-device-info/src/main/cpp")

# RNOH_BEGIN: manual_package_linking_1
+ add_subdirectory("${REACT_NATIVE_DEVICE_INFO_CPP_DIR}" ./device_info)
# RNOH_END: manual_package_linking_1

# RNOH_BEGIN: manual_package_linking_2
+ target_link_libraries(rnoh_app PUBLIC device_info)
# RNOH_END: manual_package_linking_2
```

Open `entry/src/main/cpp/PackageProvider.cpp` and add the following code:

```diff
#include "RNOH/PackageProvider.h"
#include "generated/RNOHGeneratedPackage.h"
+ #include "RNDeviceInfoPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
        std::make_shared<RNOHGeneratedPackage>(ctx),
+       std::make_shared<RNDeviceInfoPackage>(ctx),
    };
}
```

### 2.4. Introducing RNDeviceInfoPackage to ArkTS

Open the `entry/src/main/ets/RNPackagesFactory.ts` file and add the following code:

```diff
  ...
+ import {RNDeviceInfoPackage} from '@react-native-ohos/react-native-device-info/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
+   new RNDeviceInfoPackage(ctx)
  ];
}
```
</details>

### 2.5. Running

Click the `sync` button in the upper right corner.

Alternatively, run the following instruction on the terminal:

```bash
cd entry
ohpm install
```

Then build and run the code.

## 3. Constraints

### 3.1. Compatibility

This document is verified based on the following versions:

1. RNOH: 0.72.96; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
2. RNOH: 0.72.33; SDK: HarmonyOS NEXT B1; IDE: DevEco Studio: 5.0.3.900; ROM: Next.0.0.71;
3. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

### 3.2. Permission Requirements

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

### 3.3. API requirements

> [!TIP] All versions of the current third-party libraries have implemented version isolation, supporting compilation in `API12+` projects and execution on `API12+` ROMs.

> [!TIP] The following features depend on specific API versions. Compiling the project with an API version lower than specified or running the ROM with an API version lower than specified may result in limited functionality.

1. Version 14.0.5-rc.4 introduced [getFontScale](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-app-ability-configuration#configuration), achieves the current system font scaling ratio retrieval functionality. This API requires compilation in a project that supports `API18+` and must run on a ROM that supports `API18+` to take effect.

## 4. API

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

| Name                                 | Description                                                                                                                                                                                                                                                                                                                                                                                     | Type | Required | Platform | HarmonyOS Support                               |
|--------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------| ---- | -------- | -------- |-------------------------------------------------|
| getAndroidId                         | Gets the ANDROID_ID. See API documentation for appropriate use.                                                                                                                                                                                                                                                                                                                                 | Promise<string>| No | Android      | no                                              |
| getAndroidIdSync                     | Gets the ANDROID_ID. See API documentation for appropriate use.                                                                                                                                                                                                                                                                                                                                 | Promise<string>| No | Android      | no                                              |
| getApiLevel                          | Gets the API level.                                                                                                                                                                                                                                                                                                                                                                             | Promise<number>| No | Android      | yes                                             |
| getApiLevelSync                      | Gets the API level.                                                                                                                                                                                                                                                                                                                                                                             | Promise<number>| No | Android      | yes                                             |
| getApplicationName                   | Gets the application name.                                                                                                                                                                                                                                                                                                                                                                      | string | No | IOS/Android/Windows/visionOS      | yes                                             |
| getAvailableLocationProviders        | Returns an object of platform-specfic location providers/servcies, with value whether or not they are currently available.boolean                                                                                                                                                                                                                                                               | Promise<object>  | No | IOS/Android/visionOS      | yes                                             |
| getAvailableLocationProvidersSync    | Returns an object of platform-specfic location providers/servcies, with value whether or not they are currently available.boolean                                                                                                                                                                                                                                                               | Promise<object>  | No | IOS/Android/visionOS      | yes                                             |
| getBaseOs                            | The base OS build the product is based on.                                                                                                                                                                                                                                                                                                                                                      | Promise<string>  | No | Android/Windows/Web      | yes                                             |
| getBaseOsSync                        | The base OS build the product is based on.                                                                                                                                                                                                                                                                                                                                                      | Promise<string>  | No | Android/Windows/Web      | yes                                             |
| getBuildId                           | Gets build number of the operating system.                                                                                                                                                                                                                                                                                                                                                      | Promise<string>  | No | IOS/Android/Windows/visionOS      | yes                                             |
| getBuildIdSync                       | Gets build number of the operating system.                                                                                                                                                                                                                                                                                                                                                      | Promise<string>  | No | IOS/Android/Windows/visionOS      | yes                                             |
| getBatteryLevel                      | Gets the battery level of the device as a float comprised between 0 and 1.                                                                                                                                                                                                                                                                                                                      | Promise<number>  | No | IOS/Android /Windows/Web/visionOS     | yes                                             |
| getBatteryLevelSync                  | Gets the battery level of the device as a float comprised between 0 and 1.                                                                                                                                                                                                                                                                                                                      | Promise<number>  | No | IOS/Android /Windows/Web/visionOS     | yes                                             |
| getBootloader                        | The system bootloader version number.                                                                                                                                                                                                                                                                                                                                                           | Promise<string>  | No | Android      | yes                                             |
| getBootloaderSync                    | The system bootloader version number.                                                                                                                                                                                                                                                                                                                                                           | Promise<string>  | No | Android      | yes                                             |
| getBrand                             | Gets the device brand.                                                                                                                                                                                                                                                                                                                                                                          | string  | No | IOS/Android/Windows/visionOS      | yes                                             |
| getBuildNumber                       | Gets the application build number.                                                                                                                                                                                                                                                                                                                                                              | string  | No | IOS/Android/Windows/visionOS      | yes                                             |
| getBundleId                          | Gets the application bundle identifier.                                                                                                                                                                                                                                                                                                                                                         | string  | No | IOS/Android/Windows/visionOS      | yes                                             |
| isCameraPresent                      | Tells if the device has any camera now.                                                                                                                                                                                                                                                                                                                                                         | Promise<boolean>  | No | Android/Windows/Web      | yes                                             |
| isCameraPresentSync                  | Tells if the device has any camera now.                                                                                                                                                                                                                                                                                                                                                         | Promise<boolean>  | No | Android/Windows/Web      | yes                                             |
| getCarrier                           | Gets the carrier name (network operator).                                                                                                                                                                                                                                                                                                                                                       | Promise<string>  | No | IOS/Android      | yes                                             |
| getCarrierSync                       | Gets the carrier name (network operator).                                                                                                                                                                                                                                                                                                                                                       | Promise<string>  | No | IOS/Android      | no                                              |
| getCodename                          | The current development codename, or the string "REL" if this is a release build.                                                                                                                                                                                                                                                                                                               | Promise<string>  | No | Android      | yes                                             |
| getCodenameSync                      | The current development codename, or the string "REL" if this is a release build.                                                                                                                                                                                                                                                                                                               | Promise<string>  | No | Android      | yes                                             |
| getDevice                            | The name of the industrial design.                                                                                                                                                                                                                                                                                                                                                              | Promise<string>  | No | Android      | yes                                             |
| getDeviceSync                        | The name of the industrial design.                                                                                                                                                                                                                                                                                                                                                              | Promise<string>  | No | Android      | yes                                             |
| getDeviceId                          | Gets the device ID.                                                                                                                                                                                                                                                                                                                                                                             | string  | No | IOS/Android/Windows/visionOS     | no                                              |
| getDeviceType                        | TReturns the device's type as a string                                                                                                                                                                                                                                                                                                                                                          | string  | No | IOS/Android/visionOS      | yes                                             |
| getDeviceTypeSync                    | TReturns the device's type as a string                                                                                                                                                                                                                                                                                                                                                          | string  | No | IOS/Android/visionOS      | yes                                             |
| getDisplay                           | A build ID string meant for displaying to the user.                                                                                                                                                                                                                                                                                                                                             | Promise<string>  | No | Android      | yes                                             |
| getDisplaySync                       | A build ID string meant for displaying to the user.                                                                                                                                                                                                                                                                                                                                             | Promise<string>  | No | Android      | yes                                             |
| getDeviceName                        | Gets the device name.                                                                                                                                                                                                                                                                                                                                                                           | Promise<string>  | No | IOS/Android/Windows/visionOS      | yes                                             |
| getDeviceNameSync                    | Gets the device name.                                                                                                                                                                                                                                                                                                                                                                           | string  | No | No      | No                                              |
| getDeviceToken                       | Gets the device token (see DeviceCheck). Only available for iOS 11.0+ on real devices. This will reject the promise when getDeviceToken is not supported, be careful with exception handling.                                                                                                                                                                                                   | Promise<string>  | No | IOS/visionOS      | no                                              |
| getFirstInstallTime                  | Gets the time at which the app was first installed, in milliseconds.                                                                                                                                                                                                                                                                                                                            | Promise<number>  | No | IOS/Android/Windows/visionOS      | yes                                             |
| getFirstInstallTimeSync              | Gets the time at which the app was first installed, in milliseconds.                                                                                                                                                                                                                                                                                                                            | Promise<number>  | No | IOS/Android/Windows/visionOS      | yes                                             |
| getFingerprint                       | A string that uniquely identifies this build.                                                                                                                                                                                                                                                                                                                                                   | Promise<string>  | No | Windows      | no                                              |
| getFingerprintSync                   | A string that uniquely identifies this build.                                                                                                                                                                                                                                                                                                                                                   | Promise<string>  | No | Windows      | no                                              |
| getFontScale                         | Gets the device font scale. The font scale is the ratio of the current system font to the "normal" font size, so if normal text is 10pt and the system font is currently 15pt, the font scale would be 1.5 This can be used to determine if accessability settings has been changed for the device; you may want to re-layout certain views if the font scale is significantly larger ( > 2.0 ) | Promise<number>  | No | IOS/Android/Windows      | yes                                             |
| getFontScaleSync                     | Gets the device font scale. The font scale is the ratio of the current system font to the "normal" font size, so if normal text is 10pt and the system font is currently 15pt, the font scale would be 1.5 This can be used to determine if accessability settings has been changed for the device; you may want to re-layout certain views if the font scale is significantly larger ( > 2.0 ) | Promise<number>  | No | IOS/Android/Windows      | yes                                             |
| getFreeDiskStorage                   | Method that gets available storage size, in bytes, taking into account both root and data file systems calculation.                                                                                                                                                                                                                                                                             | Promise<number>  | No | IOS/Android/Windows/Web/visionOS      | no                                              |
| getFreeDiskStorageSync               | Method that gets available storage size, in bytes, taking into account both root and data file systems calculation.                                                                                                                                                                                                                                                                             | Promise<number>  | No | IOS/Android/Windows/Web/visionOS      | no                                              |
| getFreeDiskStorageOld                | Old implementation of method that gets available storage size, in bytes.                                                                                                                                                                                                                                                                                                                        | Promise<number>  | No | IOS/Android/Windows/Web/visionOS      | no                                              |
| getHardware                          | The name of the hardware (from the kernel command line or /proc).                                                                                                                                                                                                                                                                                                                               | Promise<string>  | No | Android      | yes                                             |
| getHardwareSync                      | The name of the hardware (from the kernel command line or /proc).                                                                                                                                                                                                                                                                                                                               | Promise<string>  | No | Android      | yes                                             |
| getHost                              | Hostname                                                                                                                                                                                                                                                                                                                                                                                        | Promise<string>  | No | Android/Windows      | yes                                             |
| getHostSync                          | Hostname                                                                                                                                                                                                                                                                                                                                                                                        | Promise<string>  | No | Android/Windows      | yes                                             |
| getHostNames                         | Hostnames                                                                                                                                                                                                                                                                                                                                                                                       | Promise<string[]> | No | Windows      | no                                              |
| getIpAddress                         | Deprecated Gets the device current IP address. (of wifi only) Switch to react-native-netinfo/netinfo or react-native-network-info                                                                                                                                                                                                                                                               | Promise<string>  | No |  IOS/Android/Windows/visionOS      | yes                                             |
| getIpAddressSync                     | Deprecated Gets the device current IP address. (of wifi only) Switch to react-native-netinfo/netinfo or react-native-network-info                                                                                                                                                                                                                                                               | Promise<string>  | No |  IOS/Android/Windows/visionOS      | yes                                             |
| getIncremental                       | The unique identification code built by the system each time.                                                                                                                                                                                                                                                                                                               | Promise<string>  | No | Android      | yes                                             |
| getIncrementalSync                   | The unique identification code built by the system each time.                                                                                                                                                                                                                                                                                                               | Promise<string>  | No | Android      | yes                                             |
| getInstallerPackageName              | Retrieve which 'installer' application installed the current application from.                                                                                                                                                                                                                                                                                                               | Promise<string>  | No | IOS/Android/Windows/visoinOS      | yes                                             |
| getInstallerPackageNameSync          | Retrieve which 'installer' application installed the current application from.                                                                                                                                                                                                                                                                                                               | Promise<string>  | No | IOS/Android/Windows/visoinOS      | yes                                             |
| getInstallReferrer                   | Gets the referrer string upon application installation.                                                                                                                                                                                                                                                                                                                                         | Promise<string>  | No | Android/Windows/Web      | no                                              |
| getInstallReferrerSync               | Gets the referrer string upon application installation.                                                                                                                                                                                                                                                                                                                                         | Promise<string>  | No | Android/Windows/Web      | no                                              |
| getInstanceId                        | Gets the application instance ID.                                                                                                                                                                                                                                                                                                                                                               | Promise<string>  | No | Android      | yes                                             |
| getInstanceIdSync                    | Gets the application instance ID.                                                                                                                                                                                                                                                                                                                                                               | Promise<string>  | No | Android      | yes                                             |
| getLastUpdateTime                    | Gets the time at which the app was last updated, in milliseconds.                                                                                                                                                                                                                                                                                                                               | Promise<number>  | No | Android      | yes                                             |
| getLastUpdateTimeSync                | Gets the time at which the app was last updated, in milliseconds.                                                                                                                                                                                                                                                                                                                               | Promise<number>  | No | Android      | yes                                             |
| getMacAddress                        | Gets the network adapter MAC address.                                                                                                                                                                                                                                                                                                                                                           | Promise<string>  | No | IOS/Android/visionOS      | no                                              |
| getMacAddressSync                    | Gets the network adapter MAC address.                                                                                                                                                                                                                                                                                                                                                           | Promise<string>  | No | IOS/Android/visionOS      | no                                              |
| getManufacturer                      | Gets the device manufacturer.                                                                                                                                                                                                                                                                                                                                                                   | Promise<string>  | No | IOS/Android/visoinOS      | yes                                             |
| getManufacturerSync                  | Gets the device manufacturer.                                                                                                                                                                                                                                                                                                                                                                   | Promise<string>  | No | IOS/Android/visoinOS      | yes                                             |
| getMaxMemory                         | Returns the maximum amount of memory that the VM will attempt to use, in bytes.                                                                                                                                                                                                                                                                                                                 | Promise<number>  | No | Android/Windows/Web      | no                                              |
| getMaxMemorySync                     | Returns the maximum amount of memory that the VM will attempt to use, in bytes.                                                                                                                                                                                                                                                                                                                 | Promise<number>  | No | Android/Windows/Web      | no                                              |
| getModel                             | Gets the device model.                                                                                                                                                                                                                                                                                                                                                                          | string  | No | IOS/Android      | yes                                             |
| getPowerState                        | Gets the power state of the device including the battery level, whether it is plugged in, and if the system is currently operating in low power mode.                                                                                                                                                                                                                                           | Promise<object>  | No | IOS/Android/Windows/Web/visionOS      | yes                                             |
| getPowerStateSync                    | Gets the power state of the device including the battery level, whether it is plugged in, and if the system is currently operating in low power mode.                                                                                                                                                                                                                                           | Promise<object>  | No | IOS/Android/Windows/Web/visionOS      | yes                                             |
| getProduct                           | The name of the overall product.                                                                                                                                                                                                                                                                                                                                                                | Promise<string>  | No | Android      | yes                                             |
| getProductSync                       | The name of the overall product.                                                                                                                                                                                                                                                                                                                                                                | Promise<string>  | No | Android      | yes                                             |
| getPreviewSdkInt                     | The developer preview revision of a prerelease SDK.                                                                                                                                                                                                                                                                                                                                             | Promise<number>  | No | Android      | no                                              |
| getPreviewSdkIntSync                 | The developer preview revision of a prerelease SDK.                                                                                                                                                                                                                                                                                                                                             | Promise<number>  | No | Android      | no                                              |
| getReadableVersion                   | Gets the application human readable version (same as getVersion() + '.' + getBuildNumber())                                                                                                                                                                                                                                                                                                     | string  | No | IOS/Android/Windows/visionOS      | yes                                             |
| getSerialNumber                      | Gets the device serial number. Will be 'unknown' in almost all cases unless you have a privileged app and you know what you're doing.                                                                                                                                                                                                                                                           | Promise<string>  | No | Android/Windows      | no                                              |
| getSerialNumberSync                  | Gets the device serial number. Will be 'unknown' in almost all cases unless you have a privileged app and you know what you're doing.                                                                                                                                                                                                                                                           | Promise<string>  | No | Android/Windows      | no                                              |
| getSecurityPatch                     | The user-visible security patch level.                                                                                                                                                                                                                                                                                                                                                          | Promise<string>  | No | Android      | yes                                             |
| getSecurityPatchSync                 | The user-visible security patch level.                                                                                                                                                                                                                                                                                                                                                          | Promise<string>  | No | Android      | yes                                             |
| getSystemAvailableFeatures           | Returns a list of available system features on Android.                                                                                                                                                                                                                                                                                                                                         | Promise<string[]>  | No | Android      | no                                              |
| getSystemAvailableFeaturesSync       | Returns a list of available system features on Android.                                                                                                                                                                                                                                                                                                                                         | Promise<string[]>  | No | Android      | no                                              |
| getSystemName                        | Gets the device OS name.                                                                                                                                                                                                                                                                                                                                                                        | string  | No | IOS/Android/Windows/visoinOS      | yes                                             |
| getSystemVersion                     | Gets the device OS version.                                                                                                                                                                                                                                                                                                                                                                     | string  | No | IOS/Android/Windows/visoinOS      | yes                                             |
| getTags                              | Comma-separated tags describing the build.                                                                                                                                                                                                                                                                                                                                                      | Promise<string>  | No | Android      | no                                              |
| getTagsSync                          | Comma-separated tags describing the build.                                                                                                                                                                                                                                                                                                                                                      | Promise<string>  | No | Android      | no                                              |
| getType                              | The type of build.                                                                                                                                                                                                                                                                                                                                                                              | Promise<string>  | No | Android      | yes                                             |
| getTypeSync                          | The type of build.                                                                                                                                                                                                                                                                                                                                                                              | Promise<string>  | No | Android      | yes                                             |
| getTotalDiskCapacity                 | Method that gets full disk storage size, in bytes, taking into account both root and data file systems calculation.                                                                                                                                                                                                                                                                             | Promise<number>  | No | Android      | no                                              |
| getTotalDiskCapacitySync             | Method that gets full disk storage size, in bytes, taking into account both root and data file systems calculation.                                                                                                                                                                                                                                                                             | Promise<number>  | No | Android      | no                                              |
| getTotalDiskCapacityOld              | Old implementation of method that gets full disk storage size, in bytes.                                                                                                                                                                                                                                                                                                                        | Promise<number>  | No | Android      | no                                              |
| getTotalMemory                       | Gets the device total memory, in bytes.                                                                                                                                                                                                                                                                                                                                                         | Promise<number>  | No | IOS/Android/Web/visionOS      | no                                              |
| getTotalMemorySync                   | Gets the device total memory, in bytes.                                                                                                                                                                                                                                                                                                                                                         | Promise<number>  | No | IOS/Android/Web/visionOS      | no                                              |
| getUniqueId                          | Gets the device unique ID. On Android it is currently identical to in this module.                                                                                                                                                                                                                                                                                                              | Promise<string>  | No | IOS/Android/Windows/visionOS      | no                                              |
| getUsedMemory                        | Gets the app memory usage, in bytes.                                                                                                                                                                                                                                                                                                                                                            | Promise<string>  | No | IOS/Android/Windows/Web/visionOs      | yes                                             |
| getUsedMemorySync                    | Gets the app memory usage, in bytes.                                                                                                                                                                                                                                                                                                                                                            | Promise<string>  | No | IOS/Android/Windows/Web/visionOs      | yes                                             |
| getUserAgent                         | Gets the device User Agent.                                                                                                                                                                                                                                                                                                                                                                     | Promise<string>  | No | IOS/Android/Web/visionOs      | no                                              |
| getUserAgentSync                     | Gets the device User Agent.                                                                                                                                                                                                                                                                                                                                                                     | string  | No | Android/Web     | no                                              |
| getVersion                           | Gets the application version. Take into account that a version string is device/OS formatted and can contain any additional data (such as build number etc.). If you want to be sure about version format, you can use a regular expression to get the desired portion of the returned version string.                                                                                          | string  | No | IOS/Android/Windows/visionOS      | yes                                             |
| getBrightness                        | Gets the current brightness level of the device's main screen. Currently iOS only. Returns a number between 0.0 and 1.0, inclusive.                                                                                                                                                                                                                                                             | Promise<number>  | No | IOS     | no                                              |
| getBrightnessSync                    | Gets the current brightness level of the device's main screen. Currently iOS only. Returns a number between 0.0 and 1.0, inclusive.                                                                                                                                                                                                                                                             | Promise<number>  | No | IOS     | no                                              |
| hasGms                               | Tells if the device supports Google Mobile Services.                                                                                                                                                                                                                                                                                                                                            | Promise<boolean>  | No | Android      | yes                                             |
| hasGmsSync                           | Tells if the device supports Google Mobile Services.                                                                                                                                                                                                                                                                                                                                            | Promise<boolean>  | No | Android      | yes                                             |
| hasHms                               | Tells if the device supports Huawei Mobile Services.                                                                                                                                                                                                                                                                                                                                            | Promise<boolean>  | No | Android      | yes                                             |
| hasHmsSync                           | Tells if the device supports Huawei Mobile Services.                                                                                                                                                                                                                                                                                                                                            | Promise<boolean>  | No | Android      | yes                                             |
| hasNotch                             | Tells if the device has a notch.                                                                                                                                                                                                                                                                                                                                                                | boolean  | No | IOS/Android/Windows/visionOS      | no                                              |
| hasDynamicIsland                     | Tells if the device has a dynamic island.                                                                                                                                                                                                                                                                                                                                                       | boolean  | No | IOS/Android/Windows/visionOS      | no                                              |
| hasSystemFeature                     | Tells if the device has a specific system feature.                                                                                                                                                                                                                                                                                                                                              | Promise<boolean>  | No | Android      | no                                              |
| hasSystemFeatureSync                 | Tells if the device has a specific system feature.                                                                                                                                                                                                                                                                                                                                              | Promise<boolean>  | No | Android      | no                                              |
| isAirplaneMode                       | Tells if the device is in Airplane Mode.                                                                                                                                                                                                                                                                                                                                                        | Promise<boolean>  | No | Android/ Web     | no                                              |
| isAirplaneModeSync                   | Tells if the device is in Airplane Mode.                                                                                                                                                                                                                                                                                                                                                        | Promise<boolean>  | No | Android/ Web     | no                                              |
| isBatteryCharging                    | Tells if the battery is currently charging.                                                                                                                                                                                                                                                                                                                                                     | Promise<boolean>  | No | IOS/Android/Windows/Web/visionOS      | yes                                             |
| isBatteryChargingSync                | Tells if the battery is currently charging.                                                                                                                                                                                                                                                                                                                                                     | Promise<boolean>  | No | IOS/Android/Windows/Web/visionOS      | yes                                             |
| isEmulator                           | Tells if the application is running in an emulator.                                                                                                                                                                                                                                                                                                                                             | Promise<boolean>  | No | IOS/Android/Windows/visionOS      | no                                              |
| isEmulatorSync                       | Tells if the application is running in an emulator.                                                                                                                                                                                                                                                                                                                                             | Promise<boolean>  | No | IOS/Android/Windows/visionOS      | no                                              |
| isKeyboardConnected                  | Tells if the device has a keyboard connected.                                                                                                                                                                                                                                                                                                                                                   | Promise<boolean>  | No | Windows      | partially(Only supports asynchronous retrieval) |
| isLandscape                          | Tells if the device is currently in landscape mode.                                                                                                                                                                                                                                                                                                                                             | Promise<boolean>  | No | IOS/Android/Windows/visionOs      | yes                                             |
| isLandscapeSync                      | Tells if the device is currently in landscape mode.                                                                                                                                                                                                                                                                                                                                             | Promise<boolean>  | No | IOS/Android/Windows/visionOs      | yes                                             |
| isLocationEnabled                    | Allow access to user's location information                                                                                                                                                                                                                                                                                                                                                     | Promise<boolean>  | No | IOS/Android/Web/visionOS      | yes                                             |
| isLocationEnabledSync                | Allow access to user's location information                                                                                                                                                                                                                                                                                                                                                     | Promise<boolean>  | No | IOS/Android/Web/visionOS      | yes                                             |
| isMouseConnected                     | Tells if the device has a mouse connected.                                                                                                                                                                                                                                                                                                                                                      | Promise<boolean>  | No | Windows   | partially(Only supports asynchronous retrieval) |
| isHeadphonesConnected                | Tells if the device has a Headphones connected.                                                                                                                                                                                                                                                                                                                                                 | Promise<boolean>  | No | IOS/Android/visionOS      | yes                                             |
| isHeadphonesConnectedSync            | Tells if the device has a Headphones connected.                                                                                                                                                                                                                                                                                                                                                 | Promise<boolean>  | No | IOS/Android/visionOS      | yes                                             |
| isWiredHeadphonesConnected           | Tells if the device has a WiredHeadphones connected.                                                                                                                                                                                                                                                                                                                                            | Promise<boolean>  | No | IOS/Android/visionOS      | yes                                             |
| isWiredHeadphonesConnectedSync       | Tells if the device has a WiredHeadphones connected.                                                                                                                                                                                                                                                                                                                                            | Promise<boolean>  | No | IOS/Android/visionOS      | yes                                             |
| isBluetoothHeadphonesConnected       | Tells if the device has a BluetoothHeadphones connected.                                                                                                                                                                                                                                                                                                                                        | Promise<boolean>  | No | IOS/Android/visionOS      | yes                                             |
| isBluetoothHeadphonesConnectedSync   | Tells if the device has a BluetoothHeadphones connected.                                                                                                                                                                                                                                                                                                                                        | Promise<boolean>  | No | IOS/Android/visionOS      | yes                                             |
| isPinOrFingerprintSet                | Tells if a PIN number or a fingerprint was set for the device.                                                                                                                                                                                                                                                                                                                                  | Promise<boolean>  | No | IOS/Android/Windows/visoinOs      | yes                                             |
| isPinOrFingerprintSetSync            | Tells if a PIN number or a fingerprint was set for the device.                                                                                                                                                                                                                                                                                                                                  | Promise<boolean>  | No | IOS/Android/Windows/visoinOs      | yes                                             |
| isTablet                             | Tells if the device is a tablet.                                                                                                                                                                                                                                                                                                                                                                | boolean  | No | IOS/Android/Windows/visoinOs      | yes                                             |
| isLowRamDevice                       | Tells if the device has low RAM.                                                                                                                                                                                                                                                                                                                                                                | boolean  | No | Android      | yes                                             |
| isDisplayZoomed                      | Tells if the user changed Display Zoom to Zoomed                                                                                                                                                                                                                                                                                                                                                | boolean  | No | IOS     | no                                              |
| isTabletMode                         | Tells if the device is in tablet mode.                                                                                                                                                                                                                                                                                                                                                          | Promise<boolean>  | No | Windows     | no                                              |
| supported32BitAbis                   | device support 32  Abis                                                                                                                                                                                                                                                                                                                                                                         | Promise<string[]>  | No | Windows     | yes                                             |
| supported32BitAbisSync               | device support 32  Abis                                                                                                                                                                                                                                                                                                                                                                         | Promise<string[]>  | No | Windows     | yes                                             |
| supported64BitAbis                   | device support 64 Abis                                                                                                                                                                                                                                                                                                                                                                          | Promise<string[]>  | No | Windows     | yes                                             |
| supported64BitAbisSync               | device support 64 Abis                                                                                                                                                                                                                                                                                                                                                                          | Promise<string[]>  | No | Windows     | yes                                             |
| supportedAbis                        | device support Abis                                                                                                                                                                                                                                                                                                                                                                             | Promise<string[]>  | No | IOS/Android/Windows/visoinOS     | yes                                             |
| supportedAbisSync                    | device support Abis                                                                                                                                                                                                                                                                                                                                                                             | Promise<string[]>  | No | IOS/Android/Windows/visoinOS     | yes                                             |
| syncUniqueId                         | This method is intended for iOS,This synchronizes uniqueId with IDFV or sets new a random string,On iOS it uses the DeviceUID uid identifier. On other platforms it just call getUniqueId() in this module.                                                                                                                                                                                     | Promise<string>  | No | IOS/visionOS     | no                                              |
| getSupportedMediaTypeList            | This method gets the list of supported media codecs.                                                                                                                                                                                                                                                                                                                                            | Promise<string[]>  | No | IOS/Android      | yes                                             |
| getStartupTime<sup>14.0.4+</sup>     | Get the current application process startup time in milliseconds.                                                                                                                                                                                                                                                                                                                               | Promise\<number\> | Yes | iOS/Android/visionOS | yes                                             |
| getStartupTimeSync<sup>14.0.4+</sup> | Get the current application process startup time in milliseconds.                                                                                                                                                                                                                                                                                                                               | Promise\<object\> | Yes | iOS/Android/visionOS | yes                                             |
| getAppSetId                          | application set ID.                                                                                                                            | Promise\<number\> | Yes | Android | yes                                             |


## 5. Known Issues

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

## 6. Others

## 7. License

This project is licensed under [The MIT License (MIT)](https://github.com/react-native-device-info/react-native-device-info/blob/master/LICENSE).
