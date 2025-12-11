> Template version: v0.2.2

<p align="center">
  <h1 align="center"> <code>react-native-callkeep</code> </h1>
</p>

<p align="center">
    <a href="https://github.com/react-native-webrtc/react-native-callkeep">
        <img src="https://img.shields.io/badge/platforms-android%20|%20ios%20|%20harmony%20-lightgrey.svg" alt="Supported platforms" />
    </a>
    <a href="https://github.com/react-native-webrtc/react-native-callkeep/blob/master/LICENSE">
        <img src="https://img.shields.io/badge/license-ISC-green.svg" alt="License" />
    </a>
</p>



> [!TIP] [Github 地址](https://github.com/react-native-oh-library/react-native-callkeep)


## Installation and Usage

Find the matching version information in the release address of a third-party library:

| Third-party Library Version | Release Information                                                                                                             | Supported RN Version |
|----------------------------| ----------------------------------------------------------- | ---------- |
| <= 4.3.14-0.0.1 | @react-native-oh-tpl/react-native-callkeep | [Github](https://github.com/react-native-oh-library/react-native-callkeep)|[Github Releases](https://github.com/react-native-oh-library/react-native-callkeep/releases)| 0.72 |
| 4.3.15-rc.1          | @react-native-ohos/react-native-callkeep         | [Github](https://github.com/react-native-oh-library/react-native-callkeep/releases) |[Github Releases]() | 0.72 |

For older versions that are not published to npm, please refer to the [installation guide](/en/tgz-usage-en.md) to install the tgz package.

Go to the project directory and execute the following instruction:
<!-- tabs:start -->

#### **npm**

```bash
npm install @react-native-ohos/react-native-callkeep
```

#### **yarn**

```bash
yarn add @react-native-ohos/react-native-callkeep
```

<!-- tabs:end -->

The following code shows the basic use scenario of the repository:

> [!WARNING] The name of the imported repository remains unchanged.
> [!WARNING] The token value used in the code needs to be obtained from the project settings on the[ Mixpanel website](https://mixpanel.com),After an event is sent, you can view the corresponding data in the project analytics on the[ Mixpanel website](https://mixpanel.com)


```js
import React, { useState, useEffect } from 'react';
import {
    Button,
    View,
    Alert,
    Text,
} from 'react-native';

import RNCallKeep from 'react-native-callkeep';

export function CallKeepExample() {
    const handleClick = (buttonId: number) => {
        switch (buttonId) {
            case 1:
                RNCallKeep.startCall("0x123456", "10086");
                break;
            case 2:
                RNCallKeep.isCallActive("0x123456").then(res => {
                    Alert.alert('isCallActive value:' + res);
                });
                break;
            case 3:
                RNCallKeep.checkIfBusy().then(res => {
                    Alert.alert('checkIfBusy value:' + res);
                });
                break;

            default:
                break;
        }
    };
    return (
        <>
            <Text style={{ color: "red" }}>RNCallKeep.startCall</Text>
            <Button title='startCall' onPress={() => handleClick(1)} ></Button>

            <Text style={{ color: "red" }}>RNCallKeep.isCallActive</Text>
            <Button title='isCallActive' onPress={() => handleClick(2)} ></Button>

            <Text style={{ color: "red" }}>RNCallKeep.checkIfBusy</Text>
            <Button title='checkIfBusy' onPress={() => handleClick(3)} ></Button>
        </>
    );
}

```
## Use Codegen

Version >= @react-native-ohos/react-native-callkeep@4.3.15, compatible with codegen-lib for generating bridge code.

If this repository has been adapted to `Codegen`, generate the bridge code of the third-party library by using the `Codegen`. For details, see [Codegen Usage Guide](/en/codegen.md).

## Link

Version >= @react-native-ohos/react-native-callkeep@4.3.15, now supports Autolink without requiring manual configuration, currently only supports 72 frameworks. Autolink Framework Guide Documentation: https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

This step provides guidance for manually configuring native dependencies.

Open the `harmony` directory of the HarmonyOS project in DevEco Studio.

### 1. Adding the overrides Field to oh-package.json5 File in the Root Directory of the Project

```json
{
  ...
  "overrides": {
    "@rnoh/react-native-openharmony" : "file:./react_native_openharmony"
  }
}
```

### 2.Introducing Native Code

Currently, two methods are available:

Method 1 (recommended): Use the HAR file.

> [!TIP] The HAR file is stored in the `harmony` directory in the installation path of the third-party library.

Open `entry/oh-package.json5` file and add the following dependencies:


```json
"dependencies": {
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony",
    "@react-native-ohos/react-native-callkeep": "file:../../node_modules/@react-native-ohos/react-native-callkeep/harmony/call_keep.har"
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

### 3.Configuring CMakeLists and Introducing RNCallKeepPackage

If you are using version <= 4.3.14-0.0.1, please skip this chapter.

Open `entry/src/main/cpp/CMakeLists.txt` and add the following code:

```diff
...
project(rnapp)
cmake_minimum_required(VERSION 3.4.1)
set(RNOH_APP_DIR "${CMAKE_CURRENT_SOURCE_DIR}")
+ set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")
set(RNOH_CPP_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../../../../../../react-native-harmony/harmony/cpp")

add_subdirectory("${RNOH_CPP_DIR}" ./rn)

# RNOH_END: manual_package_linking_1
add_subdirectory("../../../../sample_package/src/main/cpp" ./sample-package)
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-callkeep/src/main/cpp" ./callkeep)
# RNOH_END: manual_package_linking_1

add_library(rnoh_app SHARED
    "./PackageProvider.cpp"
    "${RNOH_CPP_DIR}/RNOHAppNapiBridge.cpp"
)

target_link_libraries(rnoh_app PUBLIC rnoh)

# RNOH_BEGIN: manual_package_linking_2
target_link_libraries(rnoh_app PUBLIC rnoh_sample_package)
+ target_link_libraries(rnoh_app PUBLIC rnoh_callkeep)
# RNOH_BEGIN: manual_package_linking_2
```

Open `entry/src/main/cpp/PackageProvider.cpp` and add the following code:

```diff
#include "RNOH/PackageProvider.h"
+ #include "RNCallKeepPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
+        std::make_shared<RNCallKeepPackage>(ctx)
}
```


### 4.Introducing RNCallKeepPackage to ArkTS

Open `entry/src/main/ets/RNPackagesFactory.ts`，add：

```diff
  ...
+ import { RNCallKeepPackage } from '@react-native-ohos/react-native-callkeep';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
    new SamplePackage(ctx),
+   new RNCallKeepPackage(ctx),
  ];
}
```

### 5.Running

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



## API

> [!tip] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!tip] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

#### Mixpanel

| Name | Description | Type | Required | Platform | HarmonyOS Support  |
| ---- | ----------- | ---- | :------: | :------: | :----------------: |
| isCallActive() | The call exists  user has already answered the call | RNCallKeep.isCallActive(uuid) |    NO    |   iOS    |        YES        |
| checkIfBusy() | Checks if there are any active calls on the device | RNCallKeep.checkIfBusy() | NO | iOS | YES |
| getCalls() | Returns a Promise. The result will be an array with all current calls and their states | RNCallKeep.getCalls() | NO | iOS | NO |
| checkSpeaker() | Checks if the device speaker is on and returns a promise with a boolean value | RNCallKeep.checkSpeaker() | NO | iOS | NO |
| startCall() | Make an outgoing call | RNCallKeep.startCall(uuid, handle, contactIdentifier, handleType, hasVideo) | NO | ALL | YES |
| displayIncomingCall() | Display system UI for incoming calls | RNCallKeep.displayIncomingCall() | NO | ALL | NO |
| answerIncomingCall() | Use this to tell the sdk a user answered a call from the app UI | RNCallKeep.answerIncomingCall(uuid) | NO | ALL | NO |
| updateDisplay() | Use this to update the display after an outgoing call has started | RNCallKeep.updateDisplay(uuid, displayName, handle) | NO | ALL | NO |
| endCall() | When finish an incoming/outgoing call | RNCallKeep.endCall(uuid) | NO | ALL | NO |
| endAllCalls() | End all ongoing calls | RNCallKeep.endAllCalls() | NO | ALL | NO |
| rejectCall() | When you reject an incoming call | RNCallKeep.rejectCall(uuid) | NO | ALL | NO |
| reportEndCallWithUUID() | Report that the call ended without the user initiating | RNCallKeep.reportEndCallWithUUID(uuid, reason) | NO | ALL | NO |
| setMutedCall() | Switch the mic on/off | RNCallKeep.setMutedCall(uuid, true) | NO | ALL | NO |
| setOnHold() | Set a call on/off hold | RNCallKeep.setOnHold(uuid, true) | NO |   ALL    | NO |
| removeEventListener() | Allows to remove the listener on an event | RNCallKeep.removeEventListener() | NO |   ALL    |        NO         |
| setup()                        | Doing this allows capturing events prior to the react native event bridge being up | RNCallKeep.setup()                                           |    NO    |   ALL    |        NO         |
| setSettings()                  | Initialize Operation Settings                                | RNCallKeep.setSettings()                                     |    NO    |   ALL    |        NO         |
| getAudioRoutes()               | Get the list of available audio routes. i.e. bluetooth, wired/ear-piece, speaker and phone | RNCallKeep.getAudioRoutes()                                  |    NO    |   ALL    |        NO         |
| setAudioRoute()                | Set audio route using a route                                | RNCallKeep.setAudioRoute(uuid, routeName)                    |    NO    |   ALL    |        NO         |
| getInitialEvents()             | This is alternative to     event                             | RNCallKeep.getInitialEvents()                                |    NO    |   ALL    |        NO         |
| clearInitialEvents()           | Clear all pending actions returned                           | RNCallKeep.clearInitialEvents()                              |    NO    |   ALL    |        NO         |
| setAvailable()                 | Tell *ConnectionService* that the device is ready to make outgoing calls via the native Phone app | RNCallKeep.setAvailable(true)                                |    NO    | Android  |        NO         |
| setForegroundServiceSettings() | Configures the Foreground Service                            | RNCallKeep.setForegroundServiceSettings()                    |    NO    | Android  |        NO         |
| canMakeMultipleCalls()         | Disable the "Add call" button in ConnectionService UI        | RNCallKeep.canMakeMultipleCalls(false)                       |    NO    | Android  |        NO         |
| setCurrentCallActive()         | Mark the current call as active                              | RNCallKeep.setCurrentCallActive(uuid)                        |    NO    | Android  |        NO         |
| checkIsInManagedCall()         | Returns true if there is an active native call               | RNCallKeep.checkIsInManagedCall()                            |    NO    | Android  |        NO         |
| setConnectionState()           | Change the state of the call                                 | RNCallKeep.setConnectionState(uuid, state)                   |    NO    | Android  |        NO         |
| toggleAudioRouteSpeaker()      | Update the audio route of Audio Service                      | RNCallKeep.toggleAudioRouteSpeaker(uuid, true)               |    NO    | Android  |        NO         |
| backToForeground()             | Use this to display the application in foreground if the application was in background state | RNCallKeep.backToForeground()                                |    NO    | Android  |        NO         |
| registerPhoneAccount()         | Registers Android phone account manually                     | RNCallKeep.registerPhoneAccount(options)                     |    NO    | Android  |        NO         |
| registerEvents()               | Registering Initialization Events | RNCallKeep.registerAndroidEvents() | NO | Android | NO |
| sendDTMF()                     | On Play Dtmf Tone | RNCallKeepModule.sendDTMF(uuid, key) | NO | Android | NO |
| unregisterEvents()             | Unregistering Initialization Events | RNCallKeep.unregisterAndroidEvents() | NO | Android | NO |
| setReachable()                 | Check if the application is reachable before making a call from the native phone application. | RNCallKeep.setReachable() | NO | Android | NO |
| supportConnectionService()     | Tells if `ConnectionService` is available on the device      | RNCallKeep.supportConnectionService()                        |    NO    | Android  |        NO         |
| hasPhoneAccount()              | Checks if the user has enabled the phone account for your application | RNCallKeep.hasPhoneAccount()                                 |    NO    | Android  |        NO         |
| hasOutgoingCall()              | When waking up the Android application in background mode    | RNCallKeep.hasOutgoingCall()                                 |    NO    | Android  |        NO         |
| hasDefaultPhoneAccount()       | Checks if the user has set a default phone account           | RNCallKeep.hasDefaultPhoneAccount(options)                   |    NO    | Android  |        NO         |
| checkPhoneAccountEnabled()     | Checks if the user has set a default phone account and it's enabled | RNCallKeep.checkPhoneAccountEnabled()                        |    NO    | Android  |        NO         |
| isConnectionServiceAvailable() | Check if the device support ConnectionService                | RNCallKeep.isConnectionServiceAvailable() |    NO    | Android  |        NO         |

## Known Issues
- [ ] Some interfaces have not been developed yet: [issue#5](https://github.com/react-native-oh-library/mixpanel-react-native/issues/5)



## Others

## License

This project is licensed under [Apache License2.0](https://github.com/mixpanel/mixpanel-react-native/blob/master/LICENSE.md).
