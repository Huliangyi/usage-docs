> Document Template: v0.4.1

<p align="center">
  <h1 align="center"> <code>react-native-push-notification</code> </h1>
</p>

<p align="center">
    <a href="https://github.com/zo0r/react-native-push-notification">
        <img src="https://img.shields.io/badge/platforms-ios%20%7C%20android%20%7C%20harmony%20-lightgrey.svg" alt="Supported platforms" />
    </a>
    <a href="https://github.com/zo0r/react-native-push-notification/blob/master/LICENSE">
        <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License" />
    </a>
</p>

This project is based on [react-native-push-notification@8.1.1](https://github.com/zo0r/react-native-push-notification)。

Please check the release information of the corresponding version at the third-party library's Releases page:

| Name | Version | Release Information | Supported RN Version | Supported Autolink | Compile API Version | Community Baseline Version | npm Address                |
| ------------ |-------| ------------------------------ |-----------|--------------------|------------------------ |--------| ------------- |
| @react-native-ohos/react-native-push-notification | 8.1.2 | [Gitcode Releases](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-push-nRNotification/releases) | 0.72，0.77 | No                 | API12+ | 8.1.1  | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-push-notification) |


## Introduction

react-native-push-notification is a utility library for React Native.<br/>
react-native-push-notification is a notification push library that offers comprehensive notification management capabilities.

## Installation

Go to the project directory and execute the following instruction:

**npm**

```bash
npm install @react-native-ohos/react-native-push-notification
```

**yarn**

```bash
yarn add @react-native-ohos/react-native-push-notification
```

## Link

|        | Auto-link Support | RN Framework Version |
|--------|-------------------|----------------------|
| 8.1.2  | No               | 0.72/0.77                 |

Projects using AutoLink need to be configured according to this document. Autolink framework guide: https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

If your version supports Autolink and the project has already integrated Autolink, you can skip the ManualLink configuration.
<details>
  <summary>ManualLink: This step is a guide for manually configuring native dependencies</summary>

First, you need to open the HarmonyOS project `harmony` in the project using DevEco Studio.

### 1. Overrides RN SDK

To ensure the project depends on the same version of RN SDK, you need to add an overrides field in the `oh-package.json5` at the project root directory, pointing to the RN SDK version the project needs to use. The replacement version can be a specific version number, a fuzzy version, or a local HAR package or source code directory.

For information about this field, please read the [official documentation](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides-V5/ide-oh-package-json5-V5#zh-cn_topic_0000001792256137_overrides)

```json
{
  "overrides": {
    "@rnoh/react-native-openharmony": "^0.72.38" // ohpm online version
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony.har" // path to local har package
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony" // path to source code
  }
}
```

### 2. Import native code

There are currently two methods:

- Import via har package;
- Directly link source code.

Method 1: Import via har package (Recommended)

> [!TIP] The har package is located in the `harmony` folder of the third-party library installation path.

Open `entry/oh-package.json5` and add the following dependencies:

```json
"dependencies": {
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony",
    "@react-native-ohos/react-native-push-notification": "file:../../node_modules/@react-native-ohos/react-native-push-notification/harmony/push_notification.har"
  }
```

Click the `sync` button in the upper right corner

Or execute in the terminal:

```bash
cd entry
ohpm install
```

Method 2: Directly link source code

> [!TIP] To use directly linking source code, please refer to [Direct Source Code Linking Guide](/zh-cn/link-source-code.md)

### 3. Configure CMakeLists and import PushNotificationPackage

Open `entry/src/main/cpp/CMakeLists.txt` and add:

```diff
project(rnapp)
cmake_minimum_required(VERSION 3.4.1)
set(RNOH_APP_DIR "${CMAKE_CURRENT_SOURCE_DIR}")
+ set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")
set(RNOH_CPP_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../../../../../../react-native-harmony/harmony/cpp")

# RNOH_BEGIN: manual_package_linking_1
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-push-notification/src/main/ets/cpp" ./push_notification)
# RNOH_END: manual_package_linking_1

# RNOH_BEGIN: manual_package_linking_2
+ target_link_libraries(rnoh_app PUBLIC rnoh_push_notification)
# RNOH_END: manual_package_linking_2
```

Open `entry/src/main/cpp/PackageProvider.cpp` and add:

```diff
#include "RNOH/PackageProvider.h"
#include "generated/RNOHGeneratedPackage.h"
+ #include "RTNPushNotificationPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
        std::make_shared<RNOHGeneratedPackage>(ctx),
+       std::make_shared<RTNPushNotificationPackage>(ctx),
    };
}
```

### 4. Import PushNotificationPackage on the ArkTs side

Open `entry/src/main/ets/RNPackagesFactory.ts` and add:

```diff
import type {RNPackageContext, RNPackage} from '@rnoh/react-native-openharmony/ts';
+ import { PushNotificationPackage } from '@react-native-ohos/react-native-push-notification/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
+   new PushNotificationPackage(ctx)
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
+ import { AbilityConstant, Want } from '@kit.AbilityKit';

export default class EntryAbility extends RNAbility {

+   onCreate(want: Want) {
+     super.onCreate(want)
+     this.saveNotificationWant(want);
+   }

  getPagePath() {
    return 'pages/Index';
  }

+  onNewWant(want: Want, _launchParam: AbilityConstant.LaunchParam): void {
+    this.saveNotificationWant(want);
+    if (want?.parameters?.['action_button_click']) {
+      setTimeout(() => {
+        this.context.eventHub.emit('onActionButtonClick', {});
+      }, 300);
+    }
+  }

+  private saveNotificationWant(want: Want) {
+    if (want?.parameters?.['notification_click'] || want?.parameters?.['action_button_click']) {
+      AppStorage.setOrCreate('PushNotificationWant', JSON.stringify(want));
+    }
+  }
}

```

### Run

Click the `sync` button in the upper right corner.

Alternatively, run the following instruction on the terminal:

```bash
cd entry
ohpm install
```
Then build and run the code.

## Constraints

### Compatibility

This document is validated on the following versions:

1. RNOH: 0.72.96; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
2. RNOH: 0.72.33; SDK: HarmonyOS NEXT B1; IDE: DevEco Studio: 5.0.3.900; ROM: Next.0.0.71;
3. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

## Example

The following code shows the basic use scenario of the repository:

> [!WARNING] The name of the imported repository remains unchanged.

```jsx
import PushNotification from '@react-native-ohos/react-native-push-notification';

  const sendBasicNotification = async () => {
    try {
      if (!PushNotification) {
        showAlert('Error', 'PushNotification module unavailable');
        return;
      }
      const options = {
        title: 'This is a regular message',
        text: 'This is the content of the regular message',
        id: Date.now(),
        notificationType: NotificationType.TEXT,
        isFloatingIcon: true,
        sound: 'rawfile/sound.mp3',
        notificationSlotType: SlotType.SOCIAL_COMMUNICATION,
      };

      const id = await PushNotification.localNotification(JSON.stringify(options));
      if (id !== undefined) {
        console.info(`Basic notification sent with id: ${id}`);
        showAlert('Success', `Notification sent, ID: ${id}`);
      } else {
        console.error('Send basic notification failed');
        showAlert('Failed', 'Sending notification failed');
      }
    } catch (error) {
      console.error('Send basic notification failed:', error);
      showAlert('Exception', `Sending notification exception: ${error}`);
    }
  };
```
## Available APIs

> [!TIP] The "Platform" column indicates the platforms supported by the property in the original third-party library.

> [!TIP] The "OpenHarmony Support" column: yes means the OpenHarmony platform supports this property; no means it is not supported; partially means partial support. The usage method is cross-platform consistent, and the effect corresponds to iOS or Android.


|          Name                   | Type     |    Parameter Type     | Return Value  | Required  |  Platform   | OpenHarmony Platform Support  |                  Description                   |
|:-------------------------------:|:--------:|:---------------------:|:-------------:|:---------:|:-----------:|:-----------------------------:|:----------------------------------------------:|
|            configure            | function |                       |     void      |    No     | iOS/Android |              Yes              |            Configure notification              |
|           unregister            | function |           /           |     void      |    No     | iOS/Android |              Yes              |        Unregister notification listener        |
|        localNotification        | function |                       |     void      |    No     | iOS/Android |              Yes              |            Show local notification             |
|    localNotificationSchedule    | function | details: {date: Date} |     void      |    No     | iOS/Android |              Yes              |          Schedule local notification           |
|       requestPermissions        | function |           /           |      any      |    No     | iOS/Android |              Yes              |        Request notification permissions        |
|        subscribeToTopic         | function |           /           |      any      |    No     |   Android   |              No               |          Subscribe to Firebase topic           |
|      unsubscribeFromTopic       | function |           /           |      any      |    No     |   Android   |              No               |        Unsubscribe from Firebase topic         |
|    presentLocalNotification     | function |           /           |      any      |    No     | iOS/Android |              Yes              |           Present local notification           |
|    scheduleLocalNotification    | function |           /           |      any      |    No     |   Android   |              No               |     Schedule local notification (Android)      |
|    cancelLocalNotifications     | function |     userInfo: any     |      any      |    No     | Deprecated  |              No               |           Cancel local notifications           |
|     cancelLocalNotification     | function |  notificationId: any  |      any      |    No     | iOS/Android |              Yes              |        Cancel single local notification        |
|     clearLocalNotification      | function |           /           |      any      |    No     | iOS/Android |              Yes              |            Clear local notification            | 
|   cancelAllLocalNotifications   | function |           /           |      any      |    No     | iOS/Android |              Yes              |         Cancel all local notifications         |
|  setApplicationIconBadgeNumber  | function |           /           |      any      |    No     | iOS/Android |              Yes              |       Set application icon badge number        |
|  getApplicationIconBadgeNumber  | function |           /           |      any      |    No     | iOS/Android |              Yes              |       Get application icon badge number        |
|     popInitialNotification      | function |     handler: any      |      any      |    No     | iOS/Android |              Yes              |            Get initial notification            |
|        checkPermissions         | function |           /           |      any      |    No     | iOS/Android |              Yes              |         Check notification permissions         |
|       abandonPermissions        | function |           /           |      any      |    No     | iOS/Android |              Yes              |        Abandon notification permissions        |
|      clearAllNotifications      | function |           /           |      any      |    No     | iOS/Android |              Yes              |            Clear all notifications             |
| removeAllDeliveredNotifications | function |           /           |      any      |    No     | iOS/Android |              Yes              |       Remove all delivered notifications       |
|    getDeliveredNotifications    | function |           /           |      any      |    No     | iOS/Android |              Yes              |        Get delivered notification list         |
| getScheduledLocalNotifications  | function |     callback: any     |      any      |    No     | iOS/Android |              Yes              |        Get scheduled notification list         |
|  removeDeliveredNotifications   | function |           /           |      any      |    No     | iOS/Android |              Yes              |    Remove specified delivered notifications    |
|            invokeApp            | function |           /           |      any      |    No     | iOS/Android |              Yes              |               Launch application               |
|           getChannels           | function |           /           |      any      |    No     | iOS/Android |              Yes              |         Get notification channel list          |
|          channelExists          | function |           /           |      any      |    No     | iOS/Android |              Yes              |      Check if notification channel exists      |
|          createChannel          | function |           /           |      any      |    No     | iOS/Android |              Yes              |          Create notification channel           |
|         channelBlocked          | function |           /           |      any      |    No     | iOS/Android |              Yes              | Check whether the specified channel is blocked |
|          deleteChannel          | function |           /           |      any      |    No     | iOS/Android |              Yes              |          Delete notification channel           |
|    setNotificationCategories    | function |           /           |      any      |    No     |     iOS     |              No               |       Set notification categories (iOS)        |

## Known Issues

None

## Other

None

## Directory Structure
```
/react-native-push-notification  # Project root directory
├── harmony              # OpenHarmony adaptation code
│    └─ push_notification.har          # har package
│    └─ push_notification                  # OpenHarmony adaptation core code
│          └─ Index.ets   # OpenHarmony adaptation code entry point   
│          └─ src/main/ets  
│              └─ PushNotificationPackage.ets  # push_notification package encapsulation   
├── src                  # React Native code
│    └─ NativePushNotification.ts  # Entry file
├── README.md           # readme                
```

## How to Contribute

If you find any problem when using the project, submit
an [issue](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-push-nRNotification/issues) or
a [PR](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-push-nRNotification/pulls).

## License

This project is licensed under [The MIT License (MIT)](https://github.com/zo0r/react-native-push-notification/blob/master/LICENSE).