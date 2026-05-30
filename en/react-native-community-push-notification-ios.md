> 文档模板：v0.4.1

# <center>@react-native-community/push-notification-ios</center>

This project is based on [@react-native-community/push-notification-ios](https://github.com/react-native-push-notification/ios) develop。

| Name | Version | Release Information | Supported RN Version | Supported Autolink | Compile API Version | Community Baseline Version | npm Address     |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
|@react-native-ohos/push-notification-ios| ~1.10.0 | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_ios/releases) | 0.61.*     |否|API12+|1.11.0 |[Npm Address](https://www.npmjs.com/package/@react-native-ohos/push-notification-ios)|

## Introduction

@react-native-community/push-notification-ios is used to send/delete notifications, obtain/reset the number of notifications.

## Installation and Usage

Go to the project directory and execute the following instruction:

**npm**

```bash
npm install @react-native-ohos/push-notification-ios
```

**yarn**

```bash
yarn add @react-native-ohos/push-notification-ios
```

## Link

|  Version                   | Supported Autolink	 | Supported RN Version |
|--------------------------------------|-----------------|------------|
| ~1.10.0                              |  No              |  0.61     |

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
    "@react-native-ohos/push-notification-ios": "file:../../node_modules/@react-native-ohos/push-notification-ios/harmony/push_notification.har"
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

### 3. Configuring CMakeLists and Introducing PushNotificationPackage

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
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/push-notification-ios/src/main/cpp" ./push_notification)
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
+ target_link_libraries(rnoh_app PUBLIC rnoh_push_notification)
# RNOH_END: manual_package_linking_2
```

Open `entry/src/main/cpp/PackageProvider.cpp` and add the following code:

```diff
#include "RNOH/PackageProvider.h"
#include "SamplePackage.h"
+ #include "PushNotificationPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
      std::make_shared<SamplePackage>(ctx),
+     std::make_shared<PushNotificationPackage>(ctx)
    };
}
```
### 4. Introduce PushNotificationPackage on the ArkTs side

Open the `entry/src/main/ets/RNPackagesFactory.ts` file and add the following code:

```diff
  ...
+ import { PushNotificationPackage } from '@react-native-ohos/push-notification-ios/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
+    new PushNotificationPackage(ctx)
  ];
}
```
</details>

## Necessary configuration items

> [!TIP] The content of this module cannot be automatically generated by autolink and must always be manually configured.

### 1.Configuring EntryAbility(This module always requires manual configuration)

Open `entry\src\main\ets\entryability\EntryAbility.ets` and add the following code:

```diff
import {RNAbility} from '@rnoh/react-native-openharmony';
+ import Want from '@ohos.app.ability.Want';
+ import AbilityConstant from '@ohos.app.ability.AbilityConstant';
+ import { PushNotificationModule } from '@react-native-ohos/push-notification-ios/ts';

export default class EntryAbility extends RNAbility {
  ...
  onNewWant(want: Want, _launchParam: AbilityConstant.LaunchParam): void {
+   PushNotificationModule.getInstance().didReceiveRemoteNotification(want);
  }
}
```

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
import React, { useState } from "react";
import { View, Text, Button } from "react-native";

import PushNotification from "@react-native-community/push-notification-ios";

export const App = () => {
  const [data, setData] = useState({});

  const addNotificationRequest = () => {
    PushNotification.addNotificationRequest({
      id: "test",
      title: "title",
      subtitle: "subtitle",
      body: "body",
      fireDate: new Date(new Date().valueOf() + 1000),
      repeats: true,
    });
  };

  const addSilentNotificationRequest = () => {
    PushNotification.addNotificationRequest({
      id: "test-4",
      title: "title",
      subtitle: "subtitle",
      body: "body",
      isSilent: true,
      fireDate: new Date(new Date().valueOf() + 2000),
      repeats: true,
      userInfo: {
        data: "123456",
      },
    });
  };

  const addMultipleRequests = () => {
    PushNotification.addNotificationRequest({
      id: "test-1",
      title: "First",
      subtitle: "subtitle",
      body: "First Notification out of 3",
      fireDate: new Date(new Date().valueOf() + 10000),
      repeats: true,
    });

    PushNotification.addNotificationRequest({
      id: "test-2",
      title: "Second",
      subtitle: "subtitle",
      body: "Second Notification out of 3",
      fireDate: new Date(new Date().valueOf() + 12000),
      repeats: true,
    });

    PushNotification.addNotificationRequest({
      id: "test-3",
      title: "Third",
      subtitle: "subtitle",
      body: "Third Notification out of 3",
      fireDate: new Date(new Date().valueOf() + 14000),
      repeats: true,
    });
  };

  const removeAllDeliveredNotifications = () => {
    PushNotification.removeAllDeliveredNotifications();
  };

  const removeDeliveredNotifications = () => {
    PushNotification.removeDeliveredNotifications(["test-1", "test-2"]);
  };

  const getDeliveredNotifications = () => {
    PushNotification.getDeliveredNotifications((data) => {
      if (data) {
        setData(data);
      } else {
        console.log("failed");
      }
    });
  };

  return (
    <View style={{ flexDirection: "column", justifyContent: "space-between" }}>
      <Button
        title="Add Notification Request"
        onPress={addNotificationRequest}
      />
      <Button
        title="Add Slient Notification Request"
        onPress={addSilentNotificationRequest}
      />
      <Button
        title="Add Multiple Notification Requests"
        onPress={addMultipleRequests}
      />
      <Button
        title="Set app's icon badge to 42"
        onPress={() => PushNotification.setApplicationIconBadgeNumber(42)}
      />
      <Button
        title="Clear app's icon badge"
        onPress={() => PushNotification.setApplicationIconBadgeNumber(0)}
      />
      <Button
        title="Remove All Delivered Notification Requests"
        onPress={removeAllDeliveredNotifications}
      />
      <Button
        title="Remove Delivered Notification Requests"
        onPress={removeDeliveredNotifications}
      />
      <View>
        <Button
          title="Get Delivered Notification"
          onPress={getDeliveredNotifications}
        />
        <Text>{JSON.stringify(data)}</Text>
      </View>
    </View>
  );
};
```

## Instructions for Use
**send/delete notifications, obtain notifications**
```javascript
  PushNotification.addNotificationRequest({
      id: "test",
      title: "title",
      subtitle: "subtitle",
      body: "body",
      fireDate: new Date(new Date().valueOf() + 1000),
      repeats: true,
    });
  PushNotification.removeAllDeliveredNotifications();
  PushNotification.removeDeliveredNotifications(["test-1", "test-2"]);
  PushNotification.getDeliveredNotifications((data) => {
    if (data) {
      setData(data);
    } else {
      console.log("failed");
    }
  });
```

## Interface Description

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

### API
| Name | Type | Parameter Type | Return Value | Required | Platform | OpenHarmony Platform Support | Description |
|:----------------|:--------|:-------------|:-------------|:---------|:-----------|:----------|:-----------------|
| configure | function | | void | No | iOS/Android | Yes | Configure notification |
| unregister | function | / | void | No | iOS/Android | Yes | Unregister notification listener |
| localNotification | function | | void | No | iOS/Android | Yes | Show local notification |
| localNotificationSchedule | function | details: {date: Date} | void | No | iOS/Android | Yes | Schedule local notification |
| requestPermissions | function | / | any | No | iOS/Android | Yes | Request notification permissions |
| subscribeToTopic | function | / | any | No | Android | No | Subscribe to Firebase topic |
| unsubscribeFromTopic | function | / | any | No | Android | No | Unsubscribe from Firebase topic |
| presentLocalNotification | function | / | any | No | iOS/Android | Yes | Present local notification |
| scheduleLocalNotification | function | / | any | No | Android | No | Schedule local notification (Android) |
| cancelLocalNotifications | function | userInfo: any | any | No | Deprecated | No | Cancel local notifications |
| cancelLocalNotification | function | notificationId: any | any | No | iOS/Android | Yes | Cancel single local notification |
| clearLocalNotification | function | / | any | No | iOS/Android | Yes | Clear local notification |
| cancelAllLocalNotifications | function | / | any | No | iOS/Android | Yes | Cancel all local notifications |
| setApplicationIconBadgeNumber | function | / | any | No | iOS/Android | Yes | Set application icon badge number |
| getApplicationIconBadgeNumber | function | / | any | No | iOS/Android | Yes | Get application icon badge number |
| popInitialNotification | function | handler: any | any | No | iOS/Android | Yes | Get initial notification |
| checkPermissions | function | / | any | No | iOS/Android | Yes | Check notification permissions |
| abandonPermissions | function | / | any | No | iOS/Android | Yes | Abandon notification permissions |
| clearAllNotifications | function | / | any | No | iOS/Android | Yes | Clear all notifications |
| removeAllDeliveredNotifications | function | / | any | No | iOS/Android | Yes | Remove all delivered notifications |
| getDeliveredNotifications | function | / | any | No | iOS/Android | Yes | Get delivered notification list |
| getScheduledLocalNotifications | function | callback: any | any | No | iOS/Android | Yes | Get scheduled notification list |
| removeDeliveredNotifications | function | / | any | No | iOS/Android | Yes | Remove specified delivered notifications |
| invokeApp | function | / | any | No | iOS/Android | Yes | Launch application |
| getChannels | function | / | any | No | iOS/Android | Yes | Get notification channel list |
| channelExists | function | / | any | No | iOS/Android | Yes | Check if notification channel exists |
| createChannel | function | / | any | No | iOS/Android | Yes | Create notification channel |
| channelBlocked | function | / | any | No | iOS/Android | Yes | Check whether the specified channel is blocked |
| deleteChannel | function | / | any | No | iOS/Android | Yes | Delete notification channel |
| setNotificationCategories | function | / | any | No | iOS | No | Set notification categories (iOS) |

## Known Issues

## Other
  
## Directory Structure
````
/react-native-push-notification  # Project root directory
├── harmony                      # HarmonyOS adaptation code
│    └─ push_notification.har               # Har
│    └─ push_notification                   # HarmonyOS Adaptation Core Code
│          └─ Index.ets                     # entry file
│          └─ src/main/ets  
│              └─ PushNotificationPackage.ets  # Main Function Implementation   
├── src                  
│    └─ NativePushNotification.ts  # Entry file
├── README.md      # Chinese installation and usage instructions
├── README_en.md   # English installation and usage instructions            
````
  
## Contribution code

Any issues found during use can be submitted as an [Issue](https://gitcode.com/openharmony-sig/rntpc_ios/issues), and of course, [PR](https://gitcode.com/openharmony-sig/rntpc_ios/pulls) submissions are also welcome.
  
## License

This project is licensed under [The MIT License (MIT)](https://github.com/react-native-push-notification/ios/blob/master/LICENSE) ，Please enjoy and participate freely in open source.
