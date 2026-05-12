> Document Template: v0.4.1

<p align="center">
  <h1 align="center"> <code>react-native-bluetooth-printer</code> </h1>
</p>

<p align="center">
    <a href="https://github.com/tonyzhcom/react-native-blue-printer">
        <img src="https://img.shields.io/badge/platforms-android%20%7C%20harmony%20-lightgrey.svg" alt="Supported platforms" />
    </a>
    <a href="https://github.com/tonyzhcom/react-native-blue-printer/blob/master/LICENSE">
        <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License" />
    </a>
</p>

This project is based on [react-native-blue-printer@0.0.1](https://github.com/tonyzhcom/react-native-blue-printer).

Please check the release information of the corresponding version at the third-party library's Releases page:

| Name | Version | Release Information | Supported RN Version | Supported Autolink | Compile API Version | Community Baseline Version | npm Address     |
| ------------ |---------| ------------------------------ |----------------|--------------------|------------------------ |--------| ------------- |
| @react-native-ohos/react-native-bluetooth-printer | ~ 0.0.2 | [Gitcode Releases](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-bluetooth-printer/releases) | 0.72/0.77/0.82 | No                 | API12+ | 0.0.1  | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-bluetooth-printer) |

## Introduction

Bluetooth-printer is a Bluetooth printing library for React Native. <br/>
It provides simple API, supporting quick connection and data communication between mobile phones and Bluetooth printing devices. It can efficiently and stably complete printing tasks, helping developers reduce the complexity of Bluetooth integration. <br/>

## Installation

Go to the project directory and execute the following instruction:

**npm**

```bash
npm install @react-native-ohos/react-native-bluetooth-printer
```

**yarn**

```bash
arn add @react-native-ohos/react-native-bluetooth-printer
```

## Link

|           | Auto-link Support | RN Framework Version |
|---------|-----------------|----------------|
| ~ 0.0.2 |  No              | 0.72/0.77/0.82 |

Projects using AutoLink need to be configured according to this document, AutoLink framework guide: https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

First, you need to open the HarmonyOS project `harmony` in the project using DevEco Studio.

### 1. Overrides RN SDK

To ensure the project relies on the same version of the RN SDK, you need to add an `overrides` field in the project's root `oh-package.json5` file, specifying the RN SDK version to be used. The replacement version can be a specific version number, a semver range, or a locally available HAR package or source directory.

For more information about the purpose of this field, please refer to the [official documentation](https://developer.huawei.com/consumer/en/doc/harmonyos-guides-V5/ide-oh-package-json5-V5#en-us_topic_0000001792256137_overrides).

```json
{
  "overrides": {
    "@rnoh/react-native-openharmony": "^0.72.38" // ohpm version
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony.har" // a locally available HAR package
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony" // source code directory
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
    "@react-native-ohos/react-native-bluetooth-printer": "file:../../node_modules/@react-native-ohos/react-native-bluetooth-printer/harmony/bluetooth_print.har"
}
```

Click the `sync` button in the upper right corner.

Or execute in the terminal:

```bash
cd entry
ohpm install
```

Method 2: Directly link source code

> [!TIP] To use directly linking source code, please refer to [Direct Source Code Linking Guide](/zh-cn/link-source-code.md)

### 3. Configure CMakeLists and import BluetoothPrintPackage

Open `entry/src/main/cpp/CMakeLists.txt` and add:

```diff
project(rnapp)
cmake_minimum_required(VERSION 3.4.1)
set(RNOH_APP_DIR "${CMAKE_CURRENT_SOURCE_DIR}")
+ set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")
set(RNOH_CPP_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../../../../../../react-native-harmony/harmony/cpp")

# RNOH_BEGIN: manual_package_linking_1
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-bluetooth-printer/src/main/ets/cpp" ./bluetooth_print)
# RNOH_END: manual_package_linking_1

# RNOH_BEGIN: manual_package_linking_2
+ target_link_libraries(rnoh_app PUBLIC rnoh_bluetooth_print)
# RNOH_END: manual_package_linking_2
```

Open `entry/src/main/cpp/PackageProvider.cpp` and add:

```diff
#include "RNOH/PackageProvider.h"
#include "SamplePackage.h"
+ #include "BluetoothPrintPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
      std::make_shared<SamplePackage>(ctx),
+     std::make_shared<BluetoothPrintPackage>(ctx)
    };
}
```

### 4. Import BluetoothPrintPackage on the ArkTs side

Open `entry/src/main/ets/RNPackagesFactory.ets` and add:

```diff
import type {RNPackageContext, RNPackage} from '@rnoh/react-native-openharmony/ts';
+ import { BluetoothPrintPackage } from '@react-native-ohos/react-native-bluetooth-printer';

export function createRNPackages(ctx: RNPackageContext): RNOHPackage[] {
  return [
+   new BluetoothPrintPackage(ctx),
  ];
}
```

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

This document is verified based on the following versions:

1. RNOH: 0.72.96; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
2. RNOH: 0.72.33; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
3. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
4. RNOH: 0.82.1; SDK: HarmonyOS 6.0.1 Release SDK; IDE: DevEco Studio 6.0.1 Release; ROM:6.0.0.120 SP7;

## Example

The following code shows the basic use scenario of the repository:

> [!WARNING] The name of the imported repository remains unchanged.

```javascript
 import React, { useMemo, useRef, useState } from 'react';
 import {
    Alert,
    Button,
    SafeAreaView,
    ScrollView,
    StyleSheet,
    Text,
    TouchableOpacity,
    View,
} from 'react-native';
 import BluetoothPrint, {
    type BluetoothDevice,
    type IDevices,
} from '@react-native-ohos/react-native-bluetooth-print'

 function App() {
    const [isBluetoothOpen, setIsBluetoothOpen] = useState<boolean>(false);
    const [isScanning, setIsScanning] = useState<boolean>(false);
    const [devices, setDevices] = useState<BluetoothDevice[]>([]);
    const [selectedDeviceId, setSelectedDeviceId] = useState<string>('');
    const [connectedDevice, setConnectedDevice] = useState<IDevices | null>(null);
    const [connecting, setConnecting] = useState<boolean>(false);
    const [printing, setPrinting] = useState<boolean>(false);
    const connectTimeoutRef = useRef<ReturnType<typeof setTimeout> | null>(null);

    const currentClientNumber = useMemo(() => connectedDevice?.socketId ?? -1, [connectedDevice]);

    const syncBluetoothState = () => {
        const open = BluetoothPrint.isOpenBluetooth();
        setIsBluetoothOpen(Boolean(open));
        if (!open) {
            Alert.alert('Hint', 'Bluetooth is not enabled. We have attempted to activate the system Bluetooth. Please manually confirm that Bluetooth is turned on and try again.');
        }
    };

    const requestPermission = () => {
        BluetoothPrint.requestBluetoothPermission();
        Alert.alert('Hint', 'The permission pop-up has been triggered. Please grant Bluetooth permission in the system.');
    };

    const startScan = () => {
        setDevices([]);
        setSelectedDeviceId('');
        setIsScanning(true);
        BluetoothPrint.startScanBluetoothDevices((list) => {
            setDevices(list);
        });
    };

    const stopScan = () => {
        BluetoothPrint.stopScanBluetoothDevices();
        setIsScanning(false);
    };

    const connectSelectedDevice = () => {
        if (!selectedDeviceId) {
            Alert.alert('Hint', 'Please select a device first');
            return;
        }
        setConnecting(true);
        if (isScanning) {
            // Stop scanning before connecting to reduce BLE connection conflicts.
            stopScan();
        }

        if (connectTimeoutRef.current) {
            clearTimeout(connectTimeoutRef.current);
            connectTimeoutRef.current = null;
        }

        connectTimeoutRef.current = setTimeout(() => {
            setConnecting(false);
            Alert.alert('Connection timeout', 'No connection success callback received. Please confirm that the device is pairable and that the Bluetooth permission has been granted.');
            connectTimeoutRef.current = null;
        }, 200000);

        try {
            BluetoothPrint.connect(selectedDeviceId, (device) => {
                if (connectTimeoutRef.current) {
                    clearTimeout(connectTimeoutRef.current);
                    connectTimeoutRef.current = null;
                }
                setConnectedDevice(device);
                setConnecting(false);
                Alert.alert('Connection successful', `${device.deviceName} (${device.deviceId})`);
            });
        } catch (e) {
            if (connectTimeoutRef.current) {
                clearTimeout(connectTimeoutRef.current);
                connectTimeoutRef.current = null;
            }
            setConnecting(false);
            Alert.alert('Connection Failed', String(e));
        }
    };

    const printText = async () => {
        if (!selectedDeviceId || currentClientNumber === -1) {
            Alert.alert('Hint', 'Please complete the device connection first');
            return;
        }
        try {
            setPrinting(true);
            await BluetoothPrint.printForFile(currentClientNumber, selectedDeviceId);
            Alert.alert('Hint', 'Text printing has been triggered');
        } catch (e) {
            Alert.alert('Error', `Text printing failed: ${String(e)}`);
        } finally {
            setPrinting(false);
        }
    };

    const printImage = async () => {
        if (!selectedDeviceId || currentClientNumber === -1) {
            Alert.alert('Hint', 'Please complete the device connection first');
            return;
        }
        try {
            setPrinting(true);
            await BluetoothPrint.printForImage(currentClientNumber, selectedDeviceId);
            Alert.alert('Hint', 'Image printing has been triggered');
        } catch (e) {
            Alert.alert('Error', `Image printing failed: ${String(e)}`);
        } finally {
            setPrinting(false);
        }
    };

    return (
        <SafeAreaView style={styles.container}>
        <ScrollView contentContainerStyle={styles.content}>
        <Text style={styles.title}>RNBluetoothPrint Harmony Demo</Text>
        <Text style={styles.status}>Bluetooth status：{isBluetoothOpen ? 'Opened' : 'Not Opened'}</Text>
        <Text style={styles.status}>
        Current connection：{connectedDevice ? `${connectedDevice.deviceName} (${connectedDevice.socketId})` : 'Not Connected'}
    </Text>
        <Text style={styles.status}>Scanning status：{isScanning ? 'Scanning' : 'Not Scanned'}</Text>

        <View style={styles.row}>
        <Button title="Check the Bluetooth status" onPress={syncBluetoothState} />
        </View>
        <View style={styles.row}>
        <Button title="Apply for Bluetooth permission" onPress={requestPermission} />
        </View>
        <View style={styles.row}>
        <Button title={isScanning ? 'Stop scanning' : 'Start scanning'} onPress={isScanning ? stopScan : startScan} />
        </View>
        <View style={styles.row}>
        <Button
    title={connecting ? 'Connecting...' : 'Selecting connected device'}
    onPress={connectSelectedDevice}
    disabled={connecting}
    />
        </View>
        <View style={styles.row}>
        <Button title={printing ? 'Printing...' : 'Printing text'} onPress={printText} disabled={printing} />
        </View>
        <View style={styles.row}>
        <Button title={printing ? 'Printing...' : 'Print picture'} onPress={printImage} disabled={printing} />
        </View>

        <Text style={styles.subtitle}>Scanned devices (click to select)</Text>
        {devices.length === 0 ? (
            <Text style={styles.empty}>No device. Please start the scanning process first.</Text>
            ) : (
            devices.map((item) => {
            const selected = selectedDeviceId === item.deviceId;
            const isConnected = connectedDevice?.deviceId === item.deviceId;
            return (
            <TouchableOpacity
            key={item.deviceId}
            style={[styles.card, selected && styles.cardSelected]}
            onPress={() => setSelectedDeviceId(item.deviceId)}
                >
                <Text style={styles.deviceName}>{item.deviceName || 'Unknown device'}</Text>
            <Text style={styles.deviceId}>{item.deviceId}</Text>
            <Text style={styles.deviceRssi}>RSSI: {item.rssi ?? '--'}</Text>
        {isConnected ? <Text style={styles.connectedTag}>Status: Connected</Text> : null}
        </TouchableOpacity>
    );
})
 )}
 </ScrollView>
     </SafeAreaView>
 );
 }

 const styles = StyleSheet.create({
    container: {
        flex: 1,
        backgroundColor: '#f2f5f7',
    },
    content: {
        padding: 16,
        paddingBottom: 32,
    },
    title: {
        fontSize: 20,
        fontWeight: '700',
        color: '#1a1a1a',
        marginBottom: 8,
    },
    subtitle: {
        marginTop: 16,
        marginBottom: 8,
        fontSize: 16,
        fontWeight: '600',
        color: '#1a1a1a',
    },
    status: {
        fontSize: 14,
        color: '#333333',
        marginTop: 4,
    },
    row: {
        marginTop: 10,
    },
    empty: {
        marginTop: 8,
        color: '#666666',
    },
    card: {
        backgroundColor: '#ffffff',
        borderRadius: 8,
        padding: 12,
        marginTop: 10,
        borderWidth: 1,
        borderColor: '#d9d9d9',
    },
    cardSelected: {
        borderColor: '#2f80ed',
        backgroundColor: '#edf4ff',
    },
    deviceName: {
        fontSize: 15,
        fontWeight: '600',
        color: '#111111',
    },
    deviceId: {
        fontSize: 12,
        color: '#666666',
        marginTop: 4,
    },
    deviceRssi: {
        fontSize: 12,
        color: '#666666',
        marginTop: 4,
    },
    connectedTag: {
        marginTop: 6,
        color: '#0b8f3a',
        fontSize: 12,
        fontWeight: '600',
    },
});

 export const examples = [
    {
        title: 'react-native-bluetooth-printer',
        render: function (): any {
        return <App />;
    },
 },
 ];

 const styles = StyleSheet.create({
    buttonContainer: {
        width: 80,
        height: 80,
    },
    buttonsContainer: {
        flexDirection: 'row',
        justifyContent: 'space-between',
        alignItems: 'center',
        marginBottom: 20,
    },
    text: {
        height: 20,
        width: 200,
        fontSize: 14,
    },
});

```
### API

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **Yes**, it means that the OpenHarmony platform supports this property; **No** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.


|          Name                   | Type     | Parameter Type             | Return Value | Required  |  Platform   | OpenHarmony Platform Support  |                  Description                   |
|-----------|:--------:|--------------------------------------------------|--------------|-----|------|-----------------|-----------------------|
| connect   |function | mac: string, cb: Callback                        | void         | No  | Android | Yes              | Initialize the Bluetooth service and connect to the Bluetooth printer.       |
| check     |function | cb: Callback                                     | void           | No  | Android | Yes             | Check the availability of the Bluetooth printer connection          |
| print     |function | imgurl: string, pixelWidth: number, cb: Callback | void           | No  | Android  | Yes             | Print the image located at the specified local path (imgurl)   |
| print_p   |function | imgurl: string, pixelWidth: number               | void          | No  | Android  | Yes             | Asynchronously print the image located at the specified local path (imgurl) |
| check_p   |function | /                                                | void           | No  | Android  | Yes             | Asynchronous check for the availability of the Bluetooth printer connection        |
| list_p    |function | /                                                | void           | No  | Android  | Yes             | Asynchronously obtain the list of paired Bluetooth devices        |
| connect_p |function | mac: string                                      | void           | No  | Android | Yes             | Asynchronous connection of Bluetooth printer             |

## Known issues

None

## Other
None

## Directory layout
```
/react-native-bluetooth-printer  # Project root directory
├── harmony              # OpenHarmony adaptation code
│    └─ bluetooth_print.har          # har package
│    └─ bluetooth_print                  # OpenHarmony adaptation core code
│          └─ Index.ets    # OpenHarmony adaptation code entry point    
│          └─ src/main/ets  
│              └─ BluetoothPrintPackage.ts  # bluetooth-printer package encapsulation    
├── src                  # React Native code
│    └─ index.ts  # Entry file
├── README.md           # readme                   
```

## How to Contribute

If you find any problem when using the project, submit
an [issue](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-bluetooth-printer/issues) or
a [PR](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-bluetooth-printer/pulls).

## License

This project is licensed under [The MIT License (MIT)](https://github.com/tonyzhcom/react-native-blue-printer/blob/master/LICENSE).