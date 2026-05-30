> 文档模板：v0.4.1

# <center>@react-native-community/push-notification-ios</center>

本项目基于 [@react-native-community/push-notification-ios](https://github.com/react-native-push-notification/ios) 开发。

| 三方库名称    | 三方库版本    | 发布信息     | 支持RN版本    | Autolink     | 编译API版本     | 社区基线版本    | npm地址                |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
|@react-native-ohos/push-notification-ios| ~1.10.0 | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_ios/releases) | 0.61.*     |否|API12+|1.11.0 |[Npm Address](https://www.npmjs.com/package/@react-native-ohos/push-notification-ios)|

## 简介

@react-native-community/push-notification-ios 用于发送/删除通知，获取/重置通知数量。

## 下载安装

进入到工程目录并输入以下命令：

**npm**

```bash
npm install @react-native-ohos/push-notification-ios
```

**yarn**

```bash
yarn add @react-native-ohos/push-notification-ios
```


## Link

|   版本                     | 是否支持autolink | RN框架版本 |
|--------------------------------------|-----------------|------------|
| ~1.10.0                              |  No              |  0.61     |

使用AutoLink的工程需要根据该文档配置，Autolink框架指导文档：https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

如您使用的版本支持 Autolink，并且工程已接入 Autolink，可跳过ManualLink配置。
<details>
  <summary>ManualLink: 此步骤为手动配置原生依赖项的指导</summary>

首先需要使用 DevEco Studio 打开项目里的 HarmonyOS 工程 `harmony`。

### 1. Overrides RN SDK

为了让工程依赖同一个版本的 RN SDK，需要在工程根目录的 `oh-package.json5` 添加 overrides 字段，指向工程需要使用的 RN SDK 版本。替换的版本既可以是一个具体的版本号，也可以是一个模糊版本，还可以是本地存在的 HAR 包或源码目录。

关于该字段的作用请阅读[官方说明](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides-V5/ide-oh-package-json5-V5#zh-cn_topic_0000001792256137_overrides)

```json
{
  "overrides": {
    "@rnoh/react-native-openharmony": "^0.77.64" // ohpm 在线版本
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony.har" // 指向本地 har 包的路径
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony" // 指向源码路径
  }
}
```

### 2. 引入原生端代码

目前有两种方法：

- 通过 har 包引入；
- 直接链接源码。

方法一：通过 har 包引入（推荐）

> [!TIP] har 包位于三方库安装路径的 `harmony` 文件夹下。

打开 `entry/oh-package.json5`，添加以下依赖

```json
"dependencies": {
    "@react-native-ohos/push-notification-ios": "file:../../node_modules/@react-native-ohos/push-notification-ios/harmony/push_notification.har"
  }
```

点击右上角的 `sync` 按钮

或者在命令行终端执行：

```bash
cd entry
ohpm install
```

方法二：直接链接源码

> [!TIP] 如需使用直接链接源码，请参考[直接链接源码说明](https://gitcode.com/OpenHarmony-RN/usage-docs/blob/master/zh-cn/link-source-code.md)

### 3. 配置 CMakeLists 和引入 PushNotificationPackage

打开 `entry/src/main/cpp/CMakeLists.txt`，添加：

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

打开 `entry/src/main/cpp/PackageProvider.cpp`，添加：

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
### 4. 在 ArkTs 侧引入 PushNotificationPackage

打开 `entry/src/main/ets/RNPackagesFactory.ts`，添加：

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

## 必要的配置项

> [!TIP] 该模块的内容无法通过autolink自动生成，始终需要手动配置。

### 3.1. 在 ArkTs 侧Ability中添加（该模块始终需要手动配置）

打开 `entry/src/main/ets/entryability/EntryAbility.ets`，在onNewWant回调中添加：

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

### 运行

点击右上角的 `sync` 按钮

或者在命令行终端执行：

```bash
cd entry
ohpm install
```

然后编译、运行即可。

## 约束与限制

### 兼容性

本文档内容基于以下版本验证通过：

1. RNOH: 0.61; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

 ## 使用示例
下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名不变。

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

## 使用说明
**发送/删除/获取消息APP**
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

## 接口说明

> [!TIP] "平台"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS平台支持"列为 yes 表示 HarmonyOS平台支持 该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

### API
| 名称     | 参数 | 返回值 | 必填 | 平台 | HarmonyOS平台支持 | 描述  |
|--------|-----|-------|-------|--------|-----|-----------------|
| addNotificationRequest |NotificationRequest|void | no | iOS | yes | 按指定的触发时间（firedate）向通知中心发送通知请求（notificationRequest）。若未设置触发时间，则立即发送。 |
| getDeliveredNotifications |notifications| DeliveredNotification | no | iOS | yes | 返回仍显示在通知中心的应用通知列表 |
| removeAllDeliveredNotifications |/| void | no | iOS | yes | 从通知中心移除所有已送达的通知 |
| removeDeliveredNotifications |identifiers| void | no | iOS | yes | 从通知中心移除指定的已送达通知 |
| setApplicationIconBadgeNumber |number| void | no | iOS | yes | 设置主屏幕上应用图标的角标数字 |
| getApplicationIconBadgeNumber |badge| void | no | iOS | no | 获取主屏幕上应用图标的当前角标数字 |
| cancelLocalNotifications |userInfo| void | no | iOS | no | 取消本地通知 |
| requestPermissions |permissions| PushNotificationPermissions | no | iOS | no | 向 iOS 申请通知权限，触发用户授权弹窗。默认情况下会申请所有通知权限，也可通过传入权限映射对象申请部分权限。 支持的权限如下 |
| abandonPermissions |/| void | no | iOS | no | 取消注册通过 Apple 推送通知服务（Apple Push Notification service）接收的所有远程通知 |
| checkPermissions |permissions| void | no | iOS | no | 查看当前已启用的推送权限 |
| getInitialNotification |/| PushNotification | no | iOS | no | 若应用是通过推送通知启动的，该 Promise 会解析为 PushNotificationIOS 类型的对象；否则解析为 null。 |
| getScheduledLocalNotifications |notifications| void | no | iOS | no | 获取当前已调度（待发送）的本地通知 |

## 7. 属性

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。


**Parameters:**

_NotificationRequest:_
| 名称     | 类型 | 必填 | 平台 | HarmonyOS平台支持 | 描述  |
|:----- | :----- | :----- | :----- | :----- | :----- |
| `id` | string | yes | All | yes | 通知的唯一标识 |
| `title` | string | yes | All | yes | 通知事由的简要描述 |
| `subtitle` | string | no | All | no | 通知事由的次要描述 |
| `body` | string | yes | All | yes | 通知中显示的消息内容 |
| `badge` | number | no | All | yes | 应用图标上显示的角标数字 |
| `fireDate` | object | no | All | no | 系统应送达通知的日期和时间 |
| `repeats` | boolean | no | All | no | 设置通知是否重复发送 |
| `repeatsComponent` | object | no | All | no | 定义 fireDate 中需重复的时间部分的对象 |
| `sound` | string | no | All | no | 通知触发时播放的音效 |
| `category` | string | no | All | no | 通知的分类，可交互通知（actionable notifications）必需配置此参数 |
| `isSilent` | boolean | no | All | yes | 若为 true，通知将无音效显示 |
| `isCritical` | boolean | no | All | no | 若为 true，即使设备处于锁定、静音或勿扰模式，通知音效仍会播放 |
| `criticalSoundVolume` | number | no | All | no | 重要通知（critical notification）的音量值（取值范围 0-1）。未指定时使用默认音量 |
| `userInfo` | object | no | All | yes | 包含额外通知数据的对象 |
| `isTimeZoneAgnostic` | boolean | no | All | no | 若为 true，时区变更时 fireDate 会自动调整（例如闹钟场景） |
| `interruptionLevel` | string | no | All | no | 指定通知干扰级别（interruption level）的字符串。有效值为 `'active'`（主动）、`'passive'`（被动）、`'timeSensitive'`（时间敏感）或 `'critical'`（重要） |

## 遗留问题

- [ ] HarmonyOS 的 NotificationManager 的规格和 IOS 不一致，其 NotificationRequest 所含参数，在 HarmonyOS 上部分没有适配对应参数，问题: [issue#1](https://github.com/react-native-oh-library/react-native-push-notification-ios/issues/4)
- [ ] 原库部分接口在 HarmonyOS 中没有对应接口处理相关逻辑，问题: [issue#2](https://github.com/react-native-oh-library/react-native-push-notification-ios/issues/3)

## 其他
  
## 目录结构
````
/rntpc_ios  # 项目根目录
├── harmony              # 鸿蒙适配代码
│    └─ push_notification.har              # har包
│    └─ push_notification                  # 鸿蒙适配核心代码
│          └─ index.ets                    # 鸿蒙适配代码入口    
│          └─ src/main/ets
│              └─ PushNotificationTurboModule.ts  # 主要功能实现   
├── src
│    └─ NativePushNotification.ts  # 入口文件       
├── README.md      # 中文安装使用方法
├── README_en.md   # 英文安装使用方法                     
````
  
## 贡献代码

使用过程中发现任何问题都可以提交 [Issue](https://gitcode.com/openharmony-sig/rntpc_ios/issues)，当然，也非常欢迎提交 [PR](https://gitcode.com/openharmony-sig/rntpc_ios/pulls) 。
  
## 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/react-native-push-notification/ios/blob/master/LICENSE) ，请自由地享受和参与开源。
