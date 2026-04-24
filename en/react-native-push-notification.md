# React Native Push Notification

A React Native push notification library designed for the OpenHarmonyOS platform, providing comprehensive notification management functionality.

## Download and Usage

### npm

```bash
npm install @react-native-oh-tpl/react-native-push-notification
```

### yarn

```bash
yarn add @react-native-oh-tpl/react-native-push-notification
```

The following code demonstrates the basic usage scenario of this library:

When using it, the imported library name remains the same.

```jsx
import PushNotification from '@react-native-oh-tpl/react-native-push-notification';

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

#### ## Link

|                            | Autolink Support | RN Framework Version |
| -------------------------- | ------------ | ------ |
| ~8.7.0                     | No           | 0.77   |
| ~8.6.4                     | Yes          | 0.72   |
| <= 8.6.3-0.4.17@deprecated | No           | 0.72   |

Projects using AutoLink need to be configured according to this document. Autolink framework guide: [https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/en/Autolinking.md](https://gitee.com/link?target=https%3A%2F%2Fgitcode.com%2Fopenharmony-sig%2Fohos_react_native%2Fblob%2Fmaster%2Fdocs%2Fen%2FAutolinking.md)  
Projects using AutoLink need to be configured according to this document. Autolink framework guide: https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/en/Autolinking.md

If your version supports Autolink and the project has already integrated Autolink, you can skip the ManualLink configuration.

<details>
  <summary>ManualLink: This step is guidance for manually configuring native dependencies</summary>

First, you need to open the HarmonyOS project `harmony` in DevEco Studio.

### 1. Add overrides field to `oh-package.json5` in the project root directory

```json
{
  ...
  "overrides": {
    "@rnoh/react-native-openharmony" : "./react_native_openharmony"
  }
}
```

### 2. Introduce native code

There are currently two methods:

1. Import via har package (this method will be deprecated after IDE完善相关功能, currently preferred method);
2. Directly link source code.

Method 1: Import via har package (recommended)

> [!TIP] har packages are located in the `harmony` folder of the third-party library installation path.

Open `entry/oh-package.json5`, add the following dependencies:

```json
"dependencies": {
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony",
    "@react-native-ohos/react-native-fast-image": "file:../../node_modules/@react-native-oh-tpl/react-native-push-notification/harmony/push_notification.har"
  }
```

Click the `sync` button in the upper right corner

Or execute in the terminal:

```bash
cd entry
ohpm install
```

Method 2: Directly link source code

To use direct source code linking, please refer to [Direct Source Code Linking Instructions](/en/link-source-code.md)

### 3. Configure CMakeLists and introduce PushNotificationPackage

> If using <= 8.6.3-0.4.17 version, please skip this chapter.

Open `entry/src/main/cpp/CMakeLists.txt`, add:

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
+ add_subdirectory("${OH_MODULES}/@react-native-oh-tpl/react-native-push-notification/src/main/cpp" ./fast-image)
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

Open `entry/src/main/cpp/PackageProvider.cpp`, add:

```diff
#include "RNOH/PackageProvider.h"
#include "generated/RNOHGeneratedPackage.h"
#include "SamplePackage.h"
+ #include "RTNPushNotificationPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
        std::make_shared<RNOHGeneratedPackage>(ctx),
        std::make_shared<SamplePackage>(ctx),
+       std::make_shared<RTNPushNotificationPackage>(ctx),
    };
}
```

### 4. Introduce PushNotificationPackage on the ArkTs side

Open `entry/src/main/ets/RNPackagesFactory.ts`, add:

```diff
  ...
+ import {PushNotificationPackage} from '@react-native-oh-tpl/react-native-push-notification/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
    new SamplePackage(ctx),
+   new FastImagePackage(ctx)
  ];
}
```

</details>

#### Run

Click the `sync` button in the upper right corner

Or execute in the terminal:

```bash
cd entry

ohpm install
```

Then compile and run.

## Constraints and Limitations

### Compatibility

To use this library, you need to use the correct React-Native and RNOH versions. Additionally, you need to use compatible DevEco Studio and phone ROM.

Validated on the following versions:

1. RNOH: 0.72.96; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

2. RNOH: 0.72.33; SDK: HarmonyOS NEXT B1; IDE: DevEco Studio: 5.0.3.900; ROM: Next.0.0.71;

3. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

## Properties

### NotificationOptions

| Name                    | Type      | Description                                    | Required | Platform    | HarmonyOS Support |
|-------------------------|-----------|------------------------------------------------|----------|-------------|-------------------|
| id                      | string    | Notification ID                                | no       | iOS/Android | yes               |
| showDeliveryTime        | boolean   | Whether to show delivery time                  | no       | iOS/Android | yes               |
| tapDismissed            | boolean   | Whether notification is automatically cleared  | no       | iOS/Android | yes               |
| autoDeletedTime         | number    | Time for automatic clearing                    | no       | iOS/Android | yes               |
| wantAgent               | object    | WantAgent encapsulates the app's behavioral intentions, triggered when notification is clicked | no       | iOS/Android | yes               |
| extraInfo               | object    | Extended parameters                            | no       | iOS/Android | yes               |
| isAlertOnce             | boolean   | Set whether there is only one notification reminder | no       | iOS/Android | yes               |
| isStopwatch             | boolean   | Whether to show elapsed time                   | no       | iOS/Android | yes               |
| isCountDown             | boolean   | Whether to show countdown time                 | no       | iOS/Android | yes               |
| isFloatingIcon          | boolean   | Whether to show status bar icon                | no       | iOS/Android | yes               |
| label                   | string    | Notification label                             | no       | iOS/Android | yes               |
| smallIcon               | string    | Small icon (Base64 encoded or resource path)   | no       | iOS/Android | yes               |
| largeIcon               | string    | Large icon (Base64 encoded or resource path)   | no       | iOS/Android | yes               |
| lockscreenPicture       | string    | Picture displayed on lock screen               | no       | iOS/Android | yes               |
| notificationType        | string    | Notification type (TEXT, LONGTEXT, LINES, PICTURE, PROGRESS) | no       | iOS/Android | yes               |
| title                   | string    | Notification title                             | no       | iOS/Android | yes               |
| text                    | string    | Notification content                           | no       | iOS/Android | yes               |
| additionalText          | string    | Notification additional content                | no       | iOS/Android | yes               |
| briefText               | string    | Summary content of notification                | no       | iOS/Android | yes               |
| longText                | string    | Long text of notification                      | no       | iOS/Android | yes               |
| expandedTitle           | string    | Title when notification expands                | no       | iOS/Android | yes               |
| picture                 | string    | Picture for picture notification (Base64 encoded or resource path) | no       | iOS/Android | yes               |
| fileName                | string    | Download file name (progress bar notification) | no       | iOS/Android | yes               |
| progressValue           | number    | Download progress (progress bar notification)  | no       | iOS/Android | yes               |
| fireDate                | Date      | Scheduled notification trigger time            | no       | iOS/Android | yes               |
| actionButtons           | array     | Array of notification buttons                  | no       | iOS/Android | yes               |
| groupName               | string    | Group notification name                        | no       | iOS/Android | yes               |
| notificationSlotType    | string    | Notification channel type                      | no       | iOS/Android | yes               |
| repeatType              | string    | Repeat type (minute, hour, day, week, month, time) | no       | iOS/Android | yes               |
| repeatTime              | number    | Repeat interval time                           | no       | iOS/Android | yes               |
| repeatInterval          | number    | Repeat interval (milliseconds)                 | no       | iOS/Android | yes               |
| repeatCount             | number    | Number of repeats (-1 means infinite repeat)   | no       | iOS/Android | yes               |

### NotificationType Enum

| Name      | Type   | Description  | Required | Platform    | HarmonyOS Support |
|-----------|--------|--------------|----------|-------------|-------------------|
| TEXT      | string | Basic text notification    | no       | iOS/Android | yes               |
| LONGTEXT  | string | Long text notification     | no       | iOS/Android | yes               |
| LINES     | string | Multi-line text notification    | no       | iOS/Android | yes               |
| PICTURE   | string | Picture notification      | no       | iOS/Android | yes               |
| PROGRESS  | string | Progress bar notification     | no       | iOS/Android | yes               |

### SlotType Enum

| Name                  | Type   | Description  | Required | Platform    | HarmonyOS Support |
|-----------------------|--------|--------------|----------|-------------|-------------------|
| UNKNOWN_TYPE          | string | Unknown type      | no       | iOS/Android | yes               |
| SOCIAL_COMMUNICATION  | string | Social communication      | no       | iOS/Android | yes               |
| SERVICE_INFORMATION   | string | Service information      | no       | iOS/Android | yes               |
| CONTENT_INFORMATION   | string | Content information      | no       | iOS/Android | yes               |
| LIVE_VIEW             | string | Live viewing      | no       | iOS/Android | yes               |
| CUSTOMER_SERVICE      | string | Customer service      | no       | iOS/Android | yes               |
| OTHER_TYPES           | string | Other types      | no       | iOS/Android | yes               |

### SlotLevel Enum

| Name          | Type   | Description  | Required | Platform    | HarmonyOS Support |
|---------------|--------|--------------|----------|-------------|-------------------|
| LEVEL_NONE    | string | No level        | no       | iOS/Android | yes               |
| LEVEL_MIN     | string | Minimum level      | no       | iOS/Android | yes               |
| LEVEL_LOW     | string | Low level        | no       | iOS/Android | yes               |
| LEVEL_DEFAULT | string | Default level      | no       | iOS/Android | yes               |
| LEVEL_HIGH    | string | High level        | no       | iOS/Android | yes               |

## Static Methods

| Name                             | Description             | Type     | Required | Platform   | HarmonyOS Support |
| --------------------------------------- | ----------------------- | -------- | -------- | ---------- | ----------------- |
| configure                               | Configure push notification service | function | no       | iOS/Android | yes               |
| localNotification                       | Send local notification | function | no       | iOS/Android | yes               |
| cancelLocalNotification                 | Cancel local notification with specified ID | function | no       | iOS/Android | yes               |
| cancelAllLocalNotifications             | Cancel all local notifications | function | no       | iOS/Android | yes               |
| setApplicationIconBadgeNumber           | Set application icon badge number | function | no       | iOS/Android | yes               |
| getApplicationIconBadgeNumber           | Get application icon badge number | function | no       | iOS/Android | yes               |
| clearBadge                              | Clear badge             | function | no       | iOS/Android | yes               |
| clearAllNotifications                   | Clear all notifications | function | no       | iOS/Android | yes               |
| removeAllDeliveredNotifications         | Remove all delivered notifications | function | no       | iOS/Android | yes               |
| getDeliveredNotifications               | Get list of delivered notifications | function | no       | iOS/Android | yes               |
| getScheduledLocalNotifications          | Get scheduled local notifications | function | no       | iOS/Android | yes               |
| removeDeliveredNotifications            | Remove delivered notification with specified ID | function | no       | iOS/Android | yes               |
| getChannels                             | Get list of notification channels | function | no       | iOS/Android | yes               |
| channelExists                           | Check if specified type channel exists | function | no       | iOS/Android | yes               |
| createChannel                           | Create notification channel | function | no       | iOS/Android | yes               |
| channelBlocked                          | Check if specified type channel is blocked | function | no       | iOS/Android | yes               |
| deleteChannel                           | Delete notification channel | function | no       | iOS/Android | yes               |
| requestPermissions                      | Request notification permissions | function | no       | iOS/Android | yes               |
| checkPermissions                        | Check notification permissions status | function | no       | iOS/Android | yes               |
| openNotifictionSetting                  | Open notification settings page | function | no       | iOS/Android | yes               |
| unregister                              | Unregister push service | function | no       | iOS/Android | yes               |
| isConfigured                            | Check if configured     | function | no       | iOS/Android | yes               |
| popInitialNotification                  | Pop initial notification | function | no       | iOS/Android | yes               |
| createWantAgent                         | Create WantAgent        | function | no       | iOS/Android | yes               |
| registerActionButton                    | Register notification button action | function | no       | iOS/Android | yes               |
| getPushToken                            | Get push token          | function | no       | iOS/Android | yes               |

## License

This project is based on [The MIT License (MIT)](https://gitee.com/link?target=https%3A%2F%2Fgithub.com%2FDylanVann%2Freact-native-fast-image%2Fblob%2Fmain%2FLICENSE). Feel free to enjoy and participate in the open source.