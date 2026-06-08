> Template version: v0.4.1

# <center> @react-native-community/netinfo</center>

This project is based on [react-native-community/netinfo](https://github.com/react-native-netinfo/react-native-netinfo) development.

| Third-party Library Name | Third-party Library Version | Release Information | Supported RN Versions | Autolink | Compiled API Version | Community Baseline Version | npm Address |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/netinfo | ~11.4.2   | [GitCode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-netinfo/releases) | 0.61 | no | API12+ | 11.4.1 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/netinfo) |

## Introduction

react-native-netinfo is the officially recommended and most commonly used network status monitoring library in the React Native ecosystem, used to obtain the device's current network connection status, network type, network quality, and other information.

## Download and Installation

Projects using the RNOH0.61 framework need to be configured according to this document. RNOH0.61 Framework Guidance Document: https://gitcode.com/CPF-RN/usage-docs/blob/br_rnoh0.61/en/rnoh0.61_usage.md

Enter the project directory and input the following command:

**npm**

```bash
npm install @react-native-ohos/netinfo
```

**yarn**

```bash
yarn add @react-native-ohos/netinfo
```

## Link

|                                      | Whether to Support Autolink | RN Framework Version |
|--------------------------------------|-----------------|------------|
| ~11.4.2                              |  No              |  0.61     |

Using AutoLink need to be configured according to this document, Autolink Framework Guide Documentation: https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

First, you need to open the HarmonyOS project `harmony` in the project using DevEco Studio.

### 1. Overrides RN SDK

To make the project depend on the same version of the RN SDK, you need to add the overrides field in the `oh-package.json5` file in the project root directory, pointing to the RN SDK version that the project needs to use. The replaced version can be either a specific version number, a fuzzy version, or a local HAR package or source code directory.

For the function of this field, please read the [official instructions](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides-V5/ide-oh-package-json5-V5#zh-cn_topic_0000001792256137_overrides)

```json
{
  "overrides": {
    "@rnoh/react-native-openharmony": "^0.77.64" // ohpm online version
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony.har" // Pointing to the local har package path
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony" // Pointing to the source code path
  }
}
```

### 2. Import Native Code

Currently, there are two methods:

1. Import through har package (this method will be abandoned after the IDE improves related functions, and this method is currently preferred);
2. Directly link source code.

Method 1: Import through har package

> [!TIP] The har package is located in the `harmony` folder under the third-party library installation path.

Open `entry/oh-package.json5`, add the following dependencies

```json
"dependencies": {
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony",
    "@react-native-ohos/netinfo": "file:../../node_modules/@react-native-ohos/netinfo/harmony/netinfo.har"
  }
```

Click the `sync` button in the upper right corner

Or execute in the terminal:

```bash
cd entry
ohpm install
```

Method 2: Directly link source code

> [!TIP] If you need to use direct source code linking, please refer to [Direct Source Code Linking Instructions](/link-source-code.md)

### 3. Configure CMakeLists and Introduce RNCNetInfoPackage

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

Open `entry/src/main/cpp/PackageProvider.cpp`, add:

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

### 4. Import NetInfoPackage on ArkTs Side

Open `entry/src/main/ets/RNPackagesFactory.ts`, add:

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

### 5. Run

Click the `sync` button in the upper right corner

Or execute in the terminal:

```bash
cd entry
ohpm install
```

Then compile and run.

## Constraints and Limitations

### Compatibility

The content of this document is based on the following versions verified:

1. RNOH: 0.61; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

## Usage Example

The following code demonstrates the basic usage scenarios of this library:

> [!WARNING] When importing, the library name is `@react-native-community/netinfo`.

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

## Usage Instructions

### Using netinfo static methods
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
    console.log('Got data!!!!!');
    const fetchState = await NetInfo.fetch()
    setNetInfoState(fetchState)
  }
  const refresh = async () => {
    console.log('Data refreshed!!!!!');
    const refreshState = await NetInfo.refresh();
    setNetInfoState(refreshState)
  }
  const toListen = () => {
    let listener = NetInfo.addEventListener((listenerState) => {
      console.log('Listening to data update!!!!!');
      setNetInfoState(listenerState)
    });
  }

  const [netUseInfoState, setUseNetInfoState] = React.useState({});
  let netInfo = useNetInfo();
  const getUseNetInfo = () => {
    setUseNetInfoState(netInfo);
  }
```

## Interface Description

> [!TIP] The "Platform" column indicates the platforms supported by this attribute in the original third-party library.

> [!TIP] The "HarmonyOS Support" column indicates whether the HarmonyOS platform supports this attribute: yes means supported, no means not supported, and partially means partially supported. The usage method is consistent across platforms, and the effect corresponds to iOS or Android.

#### NetInfoStateType

| Name | Parameter Type | Required | Platform | OpenHarmony Platform Support | Description |
| ---- | -------------- | -------- | -------- | ---------------------------- | ----------- |
| none | String | no | iOS Android | yes | No valid network connection |
| unknown | String | no | iOS Android | yes | Network status cannot be determined or not yet determined |
| cellular | String | no | iOS Android | yes | Cellular data network |
| wifi | String | no | iOS Android | yes | Wireless network Wi-Fi |
| bluetooth | String | no | Android | no | Active network via Bluetooth |
| ethernet | String | no | iOS Android | yes | Wired Ethernet |
| wimax | String | no | Android | no | Worldwide Interoperability for Microwave Access (WiMax) |
| vpn | String | no | Android | yes | Virtual Private Network (VPN) |
| other | String | no | iOS Android | yes | Other networks |

#### NetInfoCellularGeneration

| Name | Parameter Type | Required | Platform | OpenHarmony Platform Support | Description |
| ---- | -------------- | -------- | -------- | ---------------------------- | ----------- |
| null | String | no | iOS Android | yes | Not connected to cellular network or unable to determine type |
| 2g | String | no | iOS Android | yes | Connected to 2G cellular network. Supports CDMA, EDGE, GPRS, and IDEN connection types |
| 3g | String | no | iOS Android | yes | Connected to 3G cellular network. Includes EHRPD, EVDO, HSPA, HSUPA, HSDPA, and UTMS connection types |
| 4g | String | no | iOS Android | yes | Connected to 4G cellular network. Includes HSPAP and LTE connection types |
| 5g | String | no | iOS Android | yes | Connected to 5G cellular network. Includes NRNSA (iOS only) and NR connection types |

#### NetInfoState
| Name | Parameter Type | Required | Platform | OpenHarmony Platform Support | Description |
| ---- | -------------- | -------- | -------- | ---------------------------- | ----------- |
| type | NetInfoStateType | yes | iOS Android | yes | Current connection type |
| isConnected<sup>11.4.2+</sup> | boolean, null | yes | iOS Android | yes | Whether there is an active network connection. For unknown networks, it defaults to null on most platforms.<br/>Note: Web browsers report many other valid network types as unknown (https://caniuse.com/netinfo),<br/>so isConnected may be true or false, and in some cases, it indicates the actual connection state even for unknown network types.<br/>> 11.1.0: Connected:isConnected:true; Disconnected:isConnected:false<br/>11.4.2: Whether connected or disconnected:isConnected:boolean |
| isInternetReachable<sup>11.4.2+</sup> | boolean, null | yes | iOS Android | yes | Whether the current active network connection can access the Internet.<br/>If unknown, it defaults to null<br/>> 11.1.0: Connected:isConnected:true; Disconnected:isInternetReachable:false<br/>11.4.2: Whether connected or disconnected:isInternetReachable:boolean |
| isWifiEnabled | boolean | yes | iOS Android | yes | (Android only) Whether the device's WiFi is on or off. |
| details | object | yes | iOS Android | yes | This value depends on the type value. See below. |

### Details

#### Type is wifi

| Name | Parameter Type | Required | Platform | OpenHarmony Platform Support | Description |
| ---- | -------------- | -------- | -------- | ---------------------------- | ----------- |
| `isConnectionExpensive` | boolean | yes | iOS Android | yes | Whether the network connection is considered "expensive".<br/>This may involve power consumption or cost aspects. |
| `ssid` | string | yes | iOS Android | yes | The service set identifier (SSID) of the network.<br/>If it cannot be determined, this parameter may not exist, be null, or be an empty string.<br/>On iOS, the app must meet at least one of the following requirements and set the shouldFetchWiFiSSID configuration option, otherwise it will not attempt to retrieve the SSID.<br/>On Android, you need to configure the ACCESS_FINE_LOCATION permission in AndroidManifest.xml and obtain user consent. |
| `bssid` | string | yes | iOS Android | yes | The basic service set identifier (BSSID) of the network.<br/>If it cannot be determined, this parameter may not exist, be null, or be an empty string.<br/>On iOS, you need to ensure that the app meets at least one of the following requirements.<br/>On Android, you need to configure the ACCESS_FINE_LOCATION permission in AndroidManifest.xml and obtain user consent. |
| `strength` | number | yes | Android | yes | An integer value representing signal strength, ranging from 0 to 100.<br/>If the signal strength cannot be determined, this parameter may not exist. |
| `ipAddress` | string | yes | iOS Android | yes | External IP address, supporting IPv4 or IPv6 format.<br/>If it cannot be determined, this parameter may not exist. |
| `subnet` | string | yes | iOS Android | yes | IPv4 format subnet mask.<br/>If it cannot be determined, this parameter may not exist. |
| `frequency` | number | yes | Android | yes | Network frequency. For example: a 2.4GHz network will return 2457.<br/>If it cannot be determined, this parameter may not exist. |
| `linkSpeed` | number | yes | Android | yes | Link speed, in megabits per second (Mbps). |
| `rxLinkSpeed` | number | yes | Android | yes | Current receive link speed, in megabits per second (Mbps). |
| `txLinkSpeed` | number | yes | Android | yes | Current transmit link speed, in megabits per second (Mbps). |

#### Type is cellular

| Name | Parameter Type | Required | Platform | OpenHarmony Platform Support | Description |
| ---- | -------------- | -------- | -------- | ---------------------------- | ----------- |
| `isConnectionExpensive` | boolean | yes | iOS Android | yes | Whether the network connection is considered "expensive". This may involve power consumption or cost aspects. |
| `cellularGeneration` | NetInfoCellularGeneration | yes | iOS Android | yes | The cellular network generation the user is connected to. This can be used to indicate network speed, but does not provide any guarantees. |
| `carrier` | string | yes | iOS Android | yes | Network carrier name. If it cannot be determined, this parameter may not exist or be an empty string. |

#### Type is bluetooth, ethernet, wimax, vpn, or other

| Name | Parameter Type | Required | Platform | OpenHarmony Platform Support | Description |
| ---- | -------------- | -------- | -------- | ---------------------------- | ----------- |
| `isConnectionExpensive` | boolean | yes | iOS Android | yes | Whether the network connection is considered "expensive". This may involve power consumption or cost aspects. |

## 5. Static Methods

> [!TIP] The "Platform" column indicates the platforms supported by this attribute in the original third-party library.

> [!TIP] The "HarmonyOS Support" column indicates whether the HarmonyOS platform supports this attribute: yes means supported, no means not supported, and partially means partially supported. The usage method is consistent across platforms, and the effect corresponds to iOS or Android.

| Name | Parameter Type | Required | Platform | OpenHarmony Platform Support | Description |
| ---- | -------------- | -------- | -------- | ---------------------------- | ----------- |
| `fetch()` | function | yes | iOS Android | yes | Returns a Promise that resolves to a NetInfoState object. |
| `refresh()` | function | yes | iOS Android | yes | Updates NetInfo's internal state, then returns a Promise that resolves to a NetInfoState object.<br/>This method is similar to fetch(), but is only useful on platforms that do not natively provide network reachability detection. For example, if a network request unexpectedly fails, you can use this method to immediately re-run network reachability testing. |
| `addEventListener()` | function | yes | iOS Android | yes | Subscribes to network connection information.<br/>Whenever the connection status changes, the callback function receives a NetInfoState-type parameter.<br/>Shortly after subscription, the listener receives the latest information, and will also receive notifications for subsequent status changes.<br/>Do not assume that the listener is called in the same way on different devices or platforms. |
| `useNetInfo()` | function | yes | iOS Android | yes | A React Hook that can be used to obtain the latest state from the global instance.<br/>It returns a NetInfoState-type Hook. |
| `useNetInfoInstance()` | function | yes | iOS Android | yes | A React Hook that can be used to create and manage independent instances of the network manager class.<br/>It returns a refresh function and the current NetInfoState object. |

## Legacy Issues

## Other

## Directory Structure
```
react-native-netinfo  # Project root directory

├── harmony              # HarmonyOS adaptation code
│    └─ netinfo.har          # har package
│    └─ netinfo                  # HarmonyOS adaptation core code
│          └─ src/main/ets     
│                   └─ NetInfoPackage  # Main functionality implementation
├── src # Entrance file 
│    └─ index.js  # Entrance file
├── README.md  # Chinese installation and usage method
│              
```

## Contributing Code

If you encounter any problems during use, you can submit an [Issue](https://gitcode.com/openharmony-sig/rntpc_react-native-netinfo/issues), and we also welcome you to submit a [PR](https://gitcode.com/openharmony-sig/rntpc_react-native-netinfo/pulls).

## Open Source License

This project is based on the [MIT License](https://gitcode.com/openharmony-sig/rntpc_react-native-netinfo/blob/master/LICENSE), please feel free to enjoy and participate in open source.