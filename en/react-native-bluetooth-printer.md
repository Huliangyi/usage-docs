
# <center>react-native-bluetooth-escpos-printer</center>

This project is developed based on [bluetooth-escpos-printer](https://github.com/januslo/react-native-bluetooth-escpos-printer).

The third-party repository has been moved to Gitcode and the package can be installed from npm. The new package name is: `@react-native-ohos/react-native-bluetooth-print`. Version mapping is as follows:
| Third-party library name    | Third-party version    | Release info     | Supported RN version    | Autolink     | Compile API version     | Community baseline version    | npm URL                |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-bluetooth-print |  ~ 7.3.0    | [Gitcode Releases](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-bluetooth-printer) | 0.82.* | No | API12+ | 7.3.4 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/lottie-react-native) |
| @react-native-ohos/react-native-bluetooth-print  | ~ 7.2.3     | [Gitcode Releases](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-bluetooth-printer) | 0.77.* | No | API12+ | 7.2.2 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/lottie-react-native) |
| @react-native-ohos/react-native-bluetooth-print  | ~ 6.4.2    | [Gitcode Releases](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-bluetooth-printer) | 0.72.* | Yes | API12+ | 6.4.1 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/lottie-react-native) |
| @react-native-ohos/react-native-bluetooth-print  | <= 6.4.1-0.1.17@deprecated | [Github Releases(deprecated)](https://github.com/januslo/react-native-bluetooth-escpos-printer) | 0.72.* | No | API12+ | 6.4.1 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/lottie-react-native) |

## Introduction

bluetooth-printer is a React Native Bluetooth printing solution.<br/>
It provides a simple API for fast connection and data communication between the phone and Bluetooth printers, completes print jobs efficiently and stably, and helps reduce the complexity of Bluetooth integration.<br/>

## Download and install

Change to your project directory and run:

**npm**

```bash
npm install @react-native-ohos/react-native-bluetooth-print
```

**yarn**

```bash
arn add @react-native-ohos/react-native-bluetooth-print
```


## Link

|                                      | Autolink supported | RN framework version |
|--------------------------------------|-----------------|------------|
| ~ 7.3.0                               |  No              |  0.82     |
| ~ 7.2.3                               |  No              |  0.77     |
| ~ 6.4.2                               |  Yes             |  0.72     |
| <= 6.4.1-0.1.17@deprecated            |  No              |  0.72     |

Projects using AutoLink must be configured according to this document. Autolink guide: https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

If your version supports Autolink and the project already uses Autolink, you can skip the ManualLink configuration.
<details>
  <summary>ManualLink: manual steps to configure native dependencies</summary>

First open the HarmonyOS project `harmony` in your repo with DevEco Studio.

### 2.1. Overrides RN SDK

To depend on a single RN SDK version across the project, add an `overrides` field in `oh-package.json5` at the project root, pointing to the RN SDK version you need. The value can be an exact version, a range, or a local HAR path or source directory.

See the [official documentation](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides-V5/ide-oh-package-json5-V5#zh-cn_topic_0000001792256137_overrides) for how this field works.

```json
{
  "overrides": {
    "@rnoh/react-native-openharmony": "^0.72.38" // ohpm online version
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony.har" // path to local HAR
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony" // path to source
  }
}
```

### 2.2. Add native code

There are two approaches:

- Via a HAR package;
- Link source directly.

Method 1: HAR package (recommended)

> [!TIP] The HAR is under the `harmony` folder in the installed package path.

Open `entry/oh-package.json5` and add:

```json
"dependencies": {
    "@react-native-ohos/react-native-bluetooth-print": "file:../../node_modules/@react-native-ohos/react-native-bluetooth-print.har"
  }
```

Click `sync` in the upper right corner

or run in the terminal:

```bash
cd entry
ohpm install
```

Method 2: Link source directly

> [!TIP] For source linking, see [Direct source linking](/zh-cn/link-source-code.md).

### 2.3. Configure CMakeLists and bluetooth_print

Open `entry/src/main/cpp/CMakeLists.txt` and add:

```diff
project(rnapp)
cmake_minimum_required(VERSION 3.4.1)
set(OH_MODULES_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")
set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")
set(RNOH_APP_DIR "${CMAKE_CURRENT_SOURCE_DIR}")
set(RNOH_CPP_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../../../../oh_modules/@rnoh/react-native-openharmony/src/main/cpp")
set(WITH_HITRACE_SYSTRACE 1)
add_compile_definitions(WITH_HITRACE_SYSTRACE)

add_subdirectory("${RNOH_CPP_DIR}" ./rn)


# RNOH_BEGIN: manual_package_linking_1
add_subdirectory("${OH_MODULES_DIR}/@react-native-ohos/react-native-bluetooth-print/src/main/cpp" ./bluetooth_print)

file(GLOB GENERATED_CPP_FILES "./generated/*.cpp")

add_library(rnoh_app SHARED
    ${GENERATED_CPP_FILES}
    "./PackageProvider.cpp"
    "${RNOH_CPP_DIR}/RNOHAppNapiBridge.cpp"
)


target_link_libraries(rnoh_app PUBLIC rnoh)
target_link_libraries(rnoh_app PUBLIC rnoh_bluetooth_print)
# RNOH_END: link_packages

```

Open `entry/src/main/cpp/PackageProvider.cpp` and add:

```diff
#include "RNOH/PackageProvider.h"
#include "BluetoothPrintPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
  return {
         std::make_shared<BluetoothPrintPackage>(ctx),
  };
} 
```


### Run

Click `sync` in the upper right corner

or run in the terminal:

```bash
cd entry
ohpm install
```

Then build and run.



## Constraints and limitations

### Compatibility

This document has been verified with:

1. RNOH: 0.72.96; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
2. RNOH: 0.72.33; SDK: HarmonyOS NEXT B1; IDE: DevEco Studio: 5.0.3.900; ROM: Next.0.0.71;
3. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
4. RNOH: 0.82.1; SDK: HarmonyOS 6.0.1 Release SDK; IDE: DevEco Studio 6.0.1 Release; ROM:6.0.0.120 SP7;

## Usage example
The following shows basic usage:

> [!WARNING] Keep the same import package name when using the library.

```javascript
import { UITurboModule, AnyThreadTurboModule } from '@rnoh/react-native-openharmony/ts';
import { ble, connection } from '@kit.ConnectivityKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { Context } from '@ohos.abilityAccessCtrl';
import { promptAction } from '@kit.ArkUI';
import { BluetoothService } from './bluetooth/services/BluetoothService';
import { BluetoothDeviceType, IBluetoothDevice } from './bluetooth/Model/BluetoothModel';
import { SelectMessageUtil } from './bluetooth/utils/SelectMessageUtil';

const TAG = 'BluetoothPrintTurboModule'

export class BluetoothPrintTurboModule extends UITurboModule {
    private bluetoothService = new BluetoothService()
    private context = this.ctx.uiAbilityContext as Context
    private rnInstance = this.ctx.rnInstance
    private connectRequestMap: Map<string, Promise<{ deviceId: string, deviceName: string, socketId: number }>> = new Map()
private lastConnectedDeviceId: string = ''
private lastConnectedSocketId: number = -1

isOpenBluetooth(): boolean {
    return this.bluetoothService.isOpenBluetooth()
};

connect(deviceId: string): void {
    if (!deviceId) {
    promptAction.showToast({ message: 'deviceId为空，无法连接' })
return
}
promptAction.showToast({ message: 'connect已调用' })
void this.connectWithDedup(deviceId).catch(() => {
    promptAction.showToast({ message: '连接失败' })
})
}

check(): boolean {
    promptAction.showToast({ message: 'check已调用' })
    return this.bluetoothService.isOpenBluetooth()
}

print(imgurl: string): void {
    promptAction.showToast({ message: 'print已调用' })
void this.print_p(imgurl)
}

async print_p(imgurl: string, targetWidth?: number, targetHeight?: number): Promise<boolean> {
    promptAction.showToast({ message: 'print_p已调用' })
if (!imgurl) {
    promptAction.showToast({ message: '图片路径为空' })
    return false
}
if (!this.lastConnectedDeviceId || this.lastConnectedSocketId === -1) {
    promptAction.showToast({ message: '请先连接打印设备' })
    return false
}
try {
    const isSuccess = await this.bluetoothService.sendImagePathMessage(this.lastConnectedSocketId, imgurl, targetWidth, targetHeight)
    if (isSuccess) {
        promptAction.showToast({ message: '打印成功' })
    } else {
        promptAction.showToast({ message: '打印失败' })
    }
    return isSuccess
} catch (e) {
    promptAction.showToast({ message: '打印失败' })
    const err = e as BusinessError
    console.error(TAG + ' print_p errCode:' + err.code + '. errMessage:' + err.message)
    return false
}
}

async connect_p(deviceId: string): Promise<boolean> {
    promptAction.showToast({ message: 'connect_p已调用' })
if (!deviceId) {
    promptAction.showToast({ message: 'deviceId为空，无法连接' })
    return false
}
try {
    const result = await this.connectWithDedup(deviceId)
    return result.socketId !== -1
} catch (e) {
    return false
}
}

ensureConnect(): void {
    promptAction.showToast({ message: 'ensureConnect已调用' })
if (!this.bluetoothService.isOpenBluetooth()) {
    promptAction.showToast({ message: '蓝牙未开启，无法确保连接' })
    return
}
void this.ensureConnectInternal()
}

async check_p(): Promise<boolean> {
    promptAction.showToast({ message: 'check_p已调用' })
return this.bluetoothService.isOpenBluetooth()
}

async list_p(): Promise<Array<{ name: string, mac: string }>> {
    promptAction.showToast({ message: 'list_p已调用' })
const pairedDeviceIds = this.bluetoothService.getPairDevice()
return pairedDeviceIds.map((deviceId: string) => {
    return {
        name: this.bluetoothService.getDeviceName(deviceId),
        mac: deviceId
    }
})
}

isScanBluetooth(): boolean {
    return this.bluetoothService.isScanBluetooth()
}

requestBluetoothPermission(): void {
    this.bluetoothService.requestBluetoothPermission(this.context)
};

stopScanBluetoothDevices(): void {
    this.bluetoothService.stopScanBluetoothDevices()
}

startScanBluetoothDevices(): void {
    //   权限判断
    this.bluetoothService.requestBluetoothPermission(this.context)
    //   蓝牙是否打开
    let isBTOpen = this.bluetoothService.isOpenBluetooth()
    //   开始扫描
    if (isBTOpen) {
        this.getScanBluetoothDeviceResult()
        this.bluetoothService.startScanBluetoothDevices()
    }
};

// 获取扫描结果
getScanBluetoothDeviceResult() {
    this.bluetoothService.scanBluetoothDevicesCallback((data: Array<connection.DiscoveryResult>) => {
        this.rnInstance.emitDeviceEvent('bluetoothDevices', JSON.stringify(data))
    })
}

connectDevice(deviceId: string, callback: (socketId: number) => void): void {
    this.bluetoothService.connectSPPDevice(deviceId, (socketId: number) => {
    if (socketId !== -1) {
    callback(socketId)
    promptAction.showToast({ message: '连接成功' })
} else {
    promptAction.showToast({ message: '设备不支持蓝牙打印' })
}
})
}

pairDevice(deviceId: string): void {
    this.bluetoothService.pairBluetoothDevice(deviceId)
}

getPairDeviceResult(targetDeviceId: string, callback: (socketId: number) => void) {
    const onBondStateChange = (message: connection.BondStateParam) => {
        if (message.deviceId !== targetDeviceId) {
            return;
        }
        switch (message.state) {
            case connection.BondState.BOND_STATE_INVALID:
                promptAction.showToast({ message: '配对失败' })
                this.bluetoothService.pairBluetoothDeviceOff(onBondStateChange)
                callback(-1)
                break;
            case connection.BondState.BOND_STATE_BONDING:
                promptAction.showToast({ message: '配对中...' })
                break;
            case connection.BondState.BOND_STATE_BONDED:
                promptAction.showToast({ message: '配对成功' })
                this.bluetoothService.pairBluetoothDeviceOff(onBondStateChange)
                this.connectDevice(targetDeviceId, (socketId: number) => {
        callback(socketId)
        })
        break;
    }
}
this.bluetoothService.pairBluetoothDeviceCallback(onBondStateChange)
}

private getDeviceInfo(deviceId: string, socketId: number): { deviceId: string, deviceName: string, socketId: number } {
    return {
        deviceId: deviceId,
        deviceName: this.bluetoothService.getDeviceName(deviceId),
        socketId: socketId
    }
}

private connectWithDedup(deviceId: string): Promise<{ deviceId: string, deviceName: string, socketId: number }> {
    const cachedRequest = this.connectRequestMap.get(deviceId)
    if (cachedRequest) {
        return cachedRequest
    }

    const request = new Promise<{ deviceId: string, deviceName: string, socketId: number }>((resolve, reject) => {
        const pairedDeviceIds = this.bluetoothService.getPairDevice()
        const onConnectResult = (socketId: number) => {
            if (socketId === -1) {
                reject(new Error('connect failed'))
                return
            }
            resolve(this.getDeviceInfo(deviceId, socketId))
        }

        if (pairedDeviceIds.includes(deviceId)) {
            this.connectDevice(deviceId, onConnectResult)
            return
        }

        this.getPairDeviceResult(deviceId, onConnectResult)
        this.pairDevice(deviceId)
    })

    const wrappedRequest = request.then((result) => {
        this.connectRequestMap.delete(deviceId)
        this.lastConnectedDeviceId = result.deviceId
        this.lastConnectedSocketId = result.socketId
        return result
    }).catch((err) => {
        this.connectRequestMap.delete(deviceId)
        throw err
    })

    this.connectRequestMap.set(deviceId, wrappedRequest)
    return wrappedRequest
}

private async ensureConnectInternal(): Promise<void> {
    const pairedDeviceIds = this.bluetoothService.getPairDevice()
    let targetDeviceId = this.lastConnectedDeviceId
    if (!targetDeviceId || !pairedDeviceIds.includes(targetDeviceId)) {
    targetDeviceId = pairedDeviceIds[0] ?? ''
}
if (!targetDeviceId) {
    promptAction.showToast({ message: '暂无已配对设备，请先配对后重试' })
    return
}

try {
    const result = await this.connectWithDedup(targetDeviceId)
    if (result.socketId !== -1) {
        promptAction.showToast({ message: `连接已就绪: ${result.deviceName || targetDeviceId}` })
        return
    }
    promptAction.showToast({ message: '连接未就绪' })
} catch (e) {
    promptAction.showToast({ message: '连接保障失败，请手动重连' })
}
}

async connectBluetoothDevice(deviceId: string, callback: (deviceObj: string) => void): Promise<void> {
    if (!deviceId) {
    callback(JSON.stringify({
    deviceId: '',
    deviceName: '',
    socketId: -1
}))
return
}

try {
    const deviceInfo = await this.connectWithDedup(deviceId)
    callback(JSON.stringify(deviceInfo))
} catch (e) {
    callback(JSON.stringify(this.getDeviceInfo(deviceId, -1)))
}
};

async pickImage_p(): Promise<string> {
    return SelectMessageUtil.selectImageUriAction()
}

async sendFileToPrintBLE(deviceId: string) {
    try {
        let gattClient: ble.GattClientDevice = ble.createGattClientDevice(deviceId)
        gattClient.connect()
        let service = await gattClient.getServices()
        console.log(TAG + ' sendFileToPrintBLE service is:' + JSON.stringify(service))
        this.bluetoothService.writeCharacteristicValue(gattClient, service, this.context)
    } catch (e) {
        let err = e as BusinessError
        console.error(TAG + ' sendFileToPrintBLE errCode is:' + err.code + ' error message is:' + err.message)
    }
}

async sendFileToPrintTradition(clientNumber: number) {
    try {
        let isSuccess = await this.bluetoothService.sendFilesMessage(clientNumber, this.context)
        if (isSuccess) {
            promptAction.showToast({ message: '打印成功' })
        } else {
            promptAction.showToast({ message: '打印失败' })
        }
    } catch (e) {
        promptAction.showToast({ message: '打印失败' })
        let err = e as BusinessError
        console.error(TAG + 'sendFileToPrint errCode:' + err.code + '. errMessage:' + err.message)
    }
}

async sendFileToPrint(clientNumber: number, deviceId: string): Promise<void> {
    console.log(TAG + ` sendFileToPrint clientNumber is ${clientNumber} , deviceId is ${deviceId}`)
if (clientNumber == -1) {
    promptAction.showToast({ message: '请连接打印设备' })
    return
}
let deviceClass: IBluetoothDevice = this.bluetoothService.getRemoteDeviceClass(deviceId)
console.log(TAG + ' deviceClass is:' + JSON.stringify(deviceClass))
this.sendFileToPrintTradition(clientNumber)
};

async sendImageToPrintTradition(clientNumber: number) {
    try {
        let isSuccess = await this.bluetoothService.sendImageMessage(clientNumber, this.context)
        if (isSuccess) {
            promptAction.showToast({ message: '打印成功' })
        } else {
            promptAction.showToast({ message: '打印失败' })
        }
    } catch (e) {
        promptAction.showToast({ message: '打印失败' })
        let err = e as BusinessError
        console.error(TAG + ' sendFileToPrint errCode:' + err.code + '. errMessage:' + err.message)
    }
}

async sendImagePathToPrint(clientNumber: number, deviceId: string, imagePath: string): Promise<void> {
    console.log(TAG + `sendImagePathToPrint clientNumber is ${clientNumber} , deviceId is ${deviceId}`)
if (clientNumber == -1) {
    promptAction.showToast({ message: '请连接打印设备' })
    return
}
if (!imagePath) {
    promptAction.showToast({ message: '图片路径为空' })
    return
}
try {
    let isSuccess = await this.bluetoothService.sendImagePathMessage(clientNumber, imagePath)
    if (isSuccess) {
        promptAction.showToast({ message: '打印成功' })
    } else {
        promptAction.showToast({ message: '打印失败' })
    }
} catch (e) {
    promptAction.showToast({ message: '打印失败' })
    let err = e as BusinessError
    console.error(TAG + ' sendImagePathToPrint errCode:' + err.code + '. errMessage:' + err.message)
}
}

async sendImageToPrint(clientNumber: number, deviceId: string): Promise<void> {
    console.log(TAG + `sendImageToPrint clientNumber is ${clientNumber} , deviceId is ${deviceId}`)
if (clientNumber == -1) {
    promptAction.showToast({ message: '请连接打印设备' })
    return
}
let deviceClass: IBluetoothDevice = this.bluetoothService.getRemoteDeviceClass(deviceId)
console.log(TAG + ' deviceClass is:' + JSON.stringify(deviceClass))
this.sendImageToPrintTradition(clientNumber)
};
}

```
## API reference

> [!TIP] The "Platform" column indicates platforms supported by the original third-party library.

> [!TIP] In "OpenHarmony Support", yes means the property is supported on OpenHarmony; no means not supported; partially means partial support. Usage is cross-platform consistent; behavior aligns with iOS or Android.

### Properties
LottieViewProps

| Name          | Parameter type                      | Default       | Required  | Platform   | OpenHarmony support | Description |
|-----------------------------|--------------------|------------|-----|------|-----------------|---------------|
| connect      | mac: string, cb: Callback     | None | Yes | Android | Yes              | Initialize Bluetooth service and connect to the printer (RN 72, 77)|
| check        | cb: Callback                 | None          | Yes  | iOS, Android | Yes             | Check printer connection availability (RN 72, 77)|
| print        | imgurl: string, pixelWidth: number, cb: Callback             | None         | No  | All  | Yes             | Print from local path (imgurl) (RN 72, 77)                        |
| print_p      | imgurl: string, pixelWidth: number             | None  | Yes  | iOS, Android,  | Yes             | Async print from local path (imgurl) (RN 72, 77)|
| check_p      | None            | None       | No  | All  | Yes             | Async check printer connection availability (RN 72, 77)                               |
| list_p       | None            | None      | No   | All  | Yes             | Async list of paired Bluetooth devices (RN 72, 77)     |
| connect_p    | mac: string | contain | Yes   | iOS, Android, Windows | Yes             | Async connect to printer (RN 72, 77) |

## Known issues

None

## Other
None

## Directory layout
````
/react-native-bluetooth-escpos-printer  # project root

└─src
    └─main
        │  module.json5
        │
        ├─cpp
        │      BluetoothPrintPackage.h          # NAPI package entry; registers TurboModule with RN
        │      BluetoothPrintTurboModule.cpp    # Core bridge: forwards JS/TS calls to HarmonyOS Bluetooth APIs
        │      BluetoothPrintTurboModule.h      # Core bridge: forwards JS/TS calls to HarmonyOS Bluetooth APIs
        │      CMakeLists.txt                   # CMake build config; compiles C++ into native libs
        ├─ets
        │  │  BluetoothPrintPackage.ts          # RN package registration; exposes TurboModule to RN
        │  │  BluetoothPrintTurboModule.ts      # TS module definition; method surface for RN
        │  └─bluetooth
        │      ├─constants                      # constants
        │      │      BleConstants.ts           # BLE constants (UUIDs, services, characteristics, etc.)
        │      │      CommonConstants.ts        # general constants (error codes, states, etc.)
        │      ├─Model                          # data model layer
        │      │      BleModel.ts               # BLE model (scan, connect, read/write)
        │      │      BluetoothModel.ts         # classic Bluetooth model
        │      │      FileModel.ts              # file handling (read, convert print data)
        │      ├─services                       # services
        │      │      BluetoothService.ts       # core Bluetooth (permissions, on/off, scan, connect, print)
        │      └─utils                          # utilities
        │              BleUtils.ts              #	BLE helpers (parse, format)
        │              SelectMessageUtil.ts     # select/format print content
├── README.md                                   # English install & usage    
├── README_zh.md                                # Chinese install & usage  
      
````

## Contributing

Please open an [Issue](https://gitcode.com/openharmony-sig/rntpc_lottie-react-native/issues) for any problem you find. [PRs](https://gitcode.com/openharmony-sig/rntpc_lottie-react-native/pulls) are welcome.

## License

This project is under [Apache License 2.0](https://github.com/lottie-react-native/lottie-react-native/blob/master/LICENSE). Enjoy and contribute to open source freely.