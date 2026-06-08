> 文档模板：v0.4.1

# <center>@react-native-community/netinfo</center>

本项目基于 [react-native-community/netinfo](https://github.com/react-native-netinfo/react-native-netinfo) 开发。

| 三方库名称    | 三方库版本    | 发布信息     | 支持RN版本    | Autolink     | 编译API版本     | 社区基线版本    | npm地址                |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/netinfo | ~11.4.2   | [GitCode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-netinfo/releases) | 0.61 | no | API12+ | 11.4.1 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/netinfo) |

## 简介

react-native-netinfo是 React Native 生态中官方推荐、最常用的网络状态监听库，用于获取设备当前的网络连接状态、网络类型、网络质量等信息。<br/>

## 下载安装

使用RNOH0.61框架的工程需要根据该文档配置，RNOH0.61框架指导文档：https://gitcode.com/CPF-RN/usage-docs/blob/br_rnoh0.61/zh-cn/rnoh0.61_usage.md

进入到工程目录并输入以下命令：

**npm**

```bash
npm install @react-native-ohos/netinfo
```

**yarn**

```bash
yarn add @react-native-ohos/netinfo
```
## Link

|                                      | 是否支持autolink | RN框架版本 |
|--------------------------------------|-----------------|------------|
| ~11.4.2                              |  No              |  0.61     |

使用AutoLink的工程需要根据该文档配置，Autolink框架指导文档：https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

首先需要使用 DevEco Studio 打开项目里的 HarmonyOS 工程 `harmony`。

此步骤为手动配置原生依赖项的指导。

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

1. 通过 har 包引入（在 IDE 完善相关功能后该方法会被遗弃，目前首选此方法）；
2. 直接链接源码。

方法一：通过 har 包引入

> [!TIP] har 包位于三方库安装路径的 `harmony` 文件夹下。

打开 `entry/oh-package.json5`，添加以下依赖

```json
"dependencies": {
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony",
    "@react-native-ohos/netinfo": "file:../../node_modules/@react-native-ohos/netinfo/harmony/netinfo.har"
  }
```

点击右上角的 `sync` 按钮

或者在终端执行：

```bash
cd entry
ohpm install
```

方法二：直接链接源码

> [!TIP] 如需使用直接链接源码，请参考[直接链接源码说明](/link-source-code.md)

### 3. 配置 CMakeLists 和引入 RNCNetInfoPackage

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

+ add_subdirectory("${OH_MODULES}/@react-native-ohos/netinfo/src/main/cpp" ./netinfo)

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
+ target_link_libraries(rnoh_app PUBLIC rnoh_netinfo)
# RNOH_END: manual_package_linking_2
```

打开 `entry/src/main/cpp/PackageProvider.cpp`，添加：

```diff
#include "RNOH/PackageProvider.h"
#include "generated/RNOHGeneratedPackage.h"
#include "SamplePackage.h"
+ #include "RNCNetInfoPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
        std::make_shared<RNOHGeneratedPackage>(ctx),
        std::make_shared<SamplePackage>(ctx),
+       std::make_shared<RNCNetInfoPackage>(ctx)
    };
}
```

### 4. 在 ArkTs 侧引入 NetInfoPackage

打开 `entry/src/main/ets/RNPackagesFactory.ts`，添加：

```diff
...
+ import {NetInfoPackage} from '@react-native-ohos/netinfo/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
    new SamplePackage(ctx),
+   new NetInfoPackage(ctx)
  ];
}
```

### 5. 运行

点击右上角的 `sync` 按钮

或者在终端执行：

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

> [!WARNING] 使用时 import 的库名为 `@react-native-community/netinfo`。

```javascript
import React from "react";
import { View, Text } from "react-native";
import NetInfo, { useNetInfo } from "@react-native-community/netinfo";

const App = () => {
  const [fetchInfo, setFetchInfo] = React.useState("");
  const [refreshInfo, setRefreshInfo] = React.useState("");
  const netInfo = useNetInfo();

  NetInfo.fetch().then((state) => {
    setFetchInfo(JSON.stringify(state));
  });
  NetInfo.refresh().then((state) => {
    setRefreshInfo(JSON.stringify(state));
  });

  return (
    <View>
      <Text>Type: {netInfo.type}</Text>
      <Text>Is Connected? {netInfo.isConnected?.toString()}</Text>
      <Text style={{ fontSize: 16, fontWeight: "600" }}>fetch():</Text>
      <Text>{fetchInfo}</Text>
      <Text style={{ fontSize: 16, fontWeight: "600" }}>refresh():</Text>
      <Text>{refreshInfo}</Text>
    </View>
  );
};
export default App;
```

## 使用说明

### netinfo静态方法 使用
```javascript
import NetInfo, { useNetInfo, useNetInfoInstance } from "@react-native-community/netinfo";

export const NetInfoTest = () => {
  const [InstanceState, setInstanceState] = React.useState({});

  const netInfoInstance = useNetInfoInstance(false);
  const getInstanceState = () => {
    setInstanceState(netInfoInstance.netInfo)
  }
  const instanceRefrech = () => {
    netInfoInstance.refresh()
    setInstanceState(netInfoInstance.netInfo)
  }

  const [netInfoState, setNetInfoState] = React.useState({});
  const fetch = async () => {
    console.log('拿到数据啦！！！！！');
    const fetchState = await NetInfo.fetch()
    setNetInfoState(fetchState)
  }
  const refresh = async () => {
    console.log('数据刷新啦！！！！！');
    const refreshState = await NetInfo.refresh();
    setNetInfoState(refreshState)
  }
  const toListen = () => {
    let listener = NetInfo.addEventListener((listenerState) => {
      console.log('监听到数据更新啦！！！！！');
      setNetInfoState(listenerState)
    });
  }

  const [netUseInfoState, setUseNetInfoState] = React.useState({});
  let netInfo = useNetInfo();
  const getUseNetInfo = () => {
    setUseNetInfoState(netInfo);
```

## 接口说明

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

#### NetInfoStateType

| 名称                           | 参数类型          |         必填            | 平台   | OpenHarmony平台支持    | 描述 |
| ----------- | -------------------------- | ------ | -------- | ----------- | ----------------- |
| none | String | no | iOS Android | yes | 无有效网络连接 |
| unknown | String | no | iOS Android | yes | 网络状态无法确定或尚未确定 |
| cellular | String | no | iOS Android | yes | 蜂窝数据网络 |
| wifi | String | no | iOS Android | yes | 无线网络 Wi-Fi |
| bluetooth | String | no | Android | no | 通过蓝牙的活动网络 |
| ethernet | String | no | iOS Android | yes | 有线以太网 |
| wimax | String | no | Android | no | 全球微波互联接入（WiMax） |
| vpn | String | no | Android | yes | 虚拟专用网络（VPN） |
| other | String | no | iOS Android | yes | 其他网络 |

#### NetInfoCellularGeneration

| 名称                           | 参数类型          |         必填            | 平台   | OpenHarmony平台支持    | 描述 |
| ------ | ------------------------------------------------------------ | ------ | -------- | ----------- | ----------------- |
| null | String | no | iOS Android | yes | 未连接至蜂窝网络或无法确定类型 |
| 2g | String | no | iOS Android | yes | 连接到 2G 蜂窝网络。支持 CDMA、EDGE、GPRS 及 IDEN 类型的连接 |
| 3g | String | no | iOS Android | yes | 连接到 3G 蜂窝网络。包括 EHRPD、EVDO、HSPA、HSUPA、HSDPA 和 UTMS 类型的连接 |
| 4g | String | no | iOS Android | yes | 连接到 4G 蜂窝网络。包括 HSPAP 和 LTE 类型的连接 |
| 5g | String | no | iOS Android | yes | 连接到 5G 蜂窝网络。包括 NRNSA（仅限 iOS）和 NR 类型的连接 |

#### NetInfoState
| 名称                           | 参数类型          |         必填            | 平台   | OpenHarmony平台支持    | 描述 |
| --------------------------------------- | ----------------------------------------- | ---------------- | -------- | ----------- | ----------------- |
| type | NetInfoStateType | yes | iOS Android | yes | 当前连接的类型 |
| isConnected<sup>11.4.2+</sup> | boolean, null | yes | iOS Android | yes | 如果存在活动的网络连接。对于未知网络，在大多数平台上默认为 null。<br/>注意：Web 浏览器报告许多其他有效网络的网络类型未知 (https://caniuse.com/netinfo),<br/>因此，isConnected 可能为真或假，在某些情况下，即使对于未知的网络类型，也表示真实的连接状态。<br/>> 11.1.0 : 连接时:isConnected:true; 断开:isConnected:false<br/>11.4.2 : 不论连接还是断开：isConnected:boolean |
| isInternetReachable<sup>11.4.2+</sup> | boolean, null | yes | iOS Android | yes | 如果当前活动的网络连接可以访问互联网。<br/>如果未知默认为 null<br/>> 11.1.0 : 连接时:isConnected:true; 断开时:isInternetReachable:false<br/>11.4.2 : 不论连接还是断开：isInternetReachable:boolean |
| isWifiEnabled | boolean | yes | iOS Android | yes | (仅限 Android) 设备的 WiFi 是打开还是关闭。 |
| details | object | yes | iOS Android | yes | 该值取决于类型值。见下文。 |

### Details

#### Type is wifi

| 名称                           | 参数类型          |         必填            | 平台   | OpenHarmony平台支持    | 描述 |
| ----------------------- | ------------------------------------------------------------ | ------- | -------- | ----------- | ----------------- |
| `isConnectionExpensive` | boolean | yes   | iOS Android | yes  | 网络连接是否被视为 “高成本”。<br/>这可能涉及能耗或费用层面。 |
| `ssid`                  | string  | yes   | iOS Android | yes  | 网络的服务集标识（SSID）。<br/>若无法确定，该参数可能不存在、为 null 或为空字符串。<br/>在 iOS 上，应用需至少满足以下要求之一，且必须设置 shouldFetchWiFiSSID 配置选项，否则不会尝试获取 SSID。<br/>在 Android 上，需在 AndroidManifest.xml 中配置 ACCESS_FINE_LOCATION 权限，<br/>并获得用户同意。 |
| `bssid`                 | string  | yes   | iOS Android | yes  | 网络的基本服务集标识（BSSID）。 <br/>若无法确定，该参数可能不存在、为 null 或为空字符串。 <br/>在 iOS 上，需确保应用至少满足以下要求之一。 <br/>在 Android 上，需在 AndroidManifest.xml 中配置 ACCESS_FINE_LOCATION 权限。<br/>并获得用户同意。 |
| `strength`              | number  | yes   | Android     | yes  | 信号强度的整数值，范围为 0 至 100。 <br/>若无法确定信号强度，该参数可能不存在。 |
| `ipAddress`             | string  | yes   | iOS Android | yes  | 外部 IP 地址，支持 IPv4 或 IPv6 格式。 <br/>若无法确定，该参数可能不存在。 |
| `subnet`                | string  | yes   | iOS Android | yes  | IPv4 格式的子网掩码。 <br/>若无法确定，该参数可能不存在。 |
| `frequency`             | number  | yes   | Android     | yes  | 网络频率。例如：2.4GHz 网络会返回 2457。<br/>若无法确定，该参数可能不存在。 |
| `linkSpeed`             | number  | yes   | Android     | yes  | 链路速度，单位为兆比特每秒（Mbps）。 |
| `rxLinkSpeed`           | number  | yes   | Android     | yes  | 当前接收链路速度，单位为兆比特每秒（Mbps）。 |
| `txLinkSpeed`           | number  | yes   | Android     | yes  | 当前发送链路速度，单位为兆比特每秒（Mbps）。 |
#### Type is cellular

| 名称                           | 参数类型          |         必填            | 平台   | OpenHarmony平台支持    | 描述 |
| ----------------------- | ------------------------------------------------------------ | :-----------------------: | :------: | :---------: | :---------------: |
| `isConnectionExpensive` | boolean                   | yes   | iOS Android | yes  | 网络连接是否被视为 “高成本”。这可能涉及能耗或费用层面。 |
| `cellularGeneration`    | NetInfoCellularGeneration | yes   | iOS Android | yes  | 用户所连接的蜂窝网络代际。这可用于指示网络速度，但不提供任何保证 |
| `carrier`               | string                    | yes   | iOS Android | yes  | 网络运营商名称。若无法确定，该参数可能不存在或为空字符串。 |

#### Type is bluetooth, ethernet, wimax, vpn, or other

| 名称                           | 参数类型          |         必填            | 平台   | OpenHarmony平台支持    | 描述 |
| ----------------------- | ------------------------------------------------------------ | :-----: | :------: | :---------: | :---------------: |
| `isConnectionExpensive` | yes  | boolean |   yes    | iOS Android |       网络连接是否被视为 “高成本”。<br/>这可能涉及能耗或费用层面。      |

## 5. 静态方法

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

| 名称                           | 参数类型          |         必填            | 平台   | OpenHarmony平台支持    | 描述 |
| ---------------------- | ------------------------------------------------------------ | :------: | :------: | :---------: | :---------------: |
| `fetch()`             | function | yes   | iOS Android | yes  | 返回一个 Promise，该 Promise 会解析为 NetInfoState 对象。 |
| `refresh()`           | function | yes   | iOS Android | yes  | 更新 NetInfo 的内部状态，然后返回一个 Promise，该 Promise 会解析为 NetInfoState 对象。<br/>此方法与 fetch () 类似，但仅在不原生提供网络可达性检测的平台上有用。例如，若网络请求意外失败，你可使用此方法立即重新执行网络可达性测试。 |
| `addEventListener()`  | function | yes   | iOS Android | yes  | 订阅网络连接信息。<br/>每当连接状态发生变化时，回调函数会接收一个 NetInfoState 类型的参数。<br/>订阅后不久，监听器会收到最新信息，后续状态变化时也会收到通知。<br/>请勿假设监听器在不同设备或平台上的调用方式一致。 |
| `useNetInfo()`        | function | yes   | iOS Android | yes  | 一个 React Hook，可用于从全局实例获取最新状态。<br/>它会返回一个 NetInfoState 类型的 Hook。 |
| `useNetInfoInstance()`| function | yes   | iOS Android | yes  | 一个 React Hook，可用于创建和管理网络管理器类的独立实例。<br/>它会返回一个刷新函数和当前的 NetInfoState 对象。 |
## 遗留问题

## 其他

## 目录结构
````
/react-native-netinfo  # 项目根目录

├── harmony              # 鸿蒙适配代码
│    └─ netinfo.har          # har包
│    └─ netinfo                  # 鸿蒙适配核心代码
│          └─ src/main/ets     
│                   └─ NetInfoPackage  # 主要功能实现   
├── src # 入口文件 
│    └─ index.js  # 入口文件
├── README.md  # 中文安装使用方法
│              
````

## 贡献代码

使用过程中发现任何问题都可以提交 [Issue](https://gitcode.com/openharmony-sig/rntpc_react-native-netinfo/issues)，当然，也非常欢迎提交 [PR](https://gitcode.com/openharmony-sig/rntpc_react-native-netinfo/pulls) 。

## 开源协议

本项目基于 [MIT License](https://gitcode.com/openharmony-sig/rntpc_react-native-netinfo/blob/master/LICENSE) ，请自由地享受和参与开源。