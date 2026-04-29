
# <center>react-native-bluetooth-escpos-printer</center>

本项目基于 [bluetooth-escpos-printer](https://github.com/januslo/react-native-bluetooth-escpos-printer) 开发。

该第三方库的仓库已迁移至 Gitcode，且支持直接从 npm 下载，新的包名为：`@react-native-ohos/react-native-bluetooth-print` 版本所属关系如下：
| 三方库名称    | 三方库版本    | 发布信息     | 支持RN版本    | Autolink     | 编译API版本     | 社区基线版本    | npm地址                |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-bluetooth-print |  ~ 7.3.0    | [Gitcode Releases](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-bluetooth-printer) | 0.82.* | 否 | API12+ | 7.3.4 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/lottie-react-native) |
| @react-native-ohos/react-native-bluetooth-print  | ~ 7.2.3     | [Gitcode Releases](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-bluetooth-printer) | 0.77.* | 否 | API12+ | 7.2.2 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/lottie-react-native) |
| @react-native-ohos/react-native-bluetooth-print  | ~ 6.4.2    | [Gitcode Releases](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-bluetooth-printer) | 0.72.* | 是 | API12+ | 6.4.1 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/lottie-react-native) |
| @react-native-ohos/react-native-bluetooth-print  | <= 6.4.1-0.1.17@deprecated | [Github Releases(deprecated)](https://github.com/januslo/react-native-bluetooth-escpos-printer) | 0.72.* | 否 | API12+ | 6.4.1 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/lottie-react-native) |

## 简介

bluetooth-printer 是一款 React Native 蓝牙打印解决方案。<br/>
它提供简洁的 API，支持手机与蓝牙打印设备的快速连接与数据通信，能够高效、稳定地完成打印任务，帮助开发者降低蓝牙集成的复杂度。<br/>

## 下载安装

进入到工程目录并输入以下命令：

**npm**

```bash
npm install @react-native-ohos/react-native-bluetooth-print
```

**yarn**

```bash
arn add @react-native-ohos/react-native-bluetooth-print
```


## Link

|                                      | 是否支持autolink | RN框架版本 |
|--------------------------------------|-----------------|------------|
| ~ 7.3.0                               |  No              |  0.82     |
| ~ 7.2.3                               |  No              |  0.77     |
| ~ 6.4.2                               |  Yes             |  0.72     |
| <= 6.4.1-0.1.17@deprecated            |  No              |  0.72     |

使用AutoLink的工程需要根据该文档配置，Autolink框架指导文档：https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

如您使用的版本支持 Autolink，并且工程已接入 Autolink，可跳过ManualLink配置。
<details>
  <summary>ManualLink: 此步骤为手动配置原生依赖项的指导</summary>

首先需要使用 DevEco Studio 打开项目里的 HarmonyOS 工程 `harmony`。

### 2.1. Overrides RN SDK

为了让工程依赖同一个版本的 RN SDK，需要在工程根目录的 `oh-package.json5` 添加 overrides 字段，指向工程需要使用的 RN SDK 版本。替换的版本既可以是一个具体的版本号，也可以是一个模糊版本，还可以是本地存在的 HAR 包或源码目录。

关于该字段的作用请阅读[官方说明](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides-V5/ide-oh-package-json5-V5#zh-cn_topic_0000001792256137_overrides)

```json
{
  "overrides": {
    "@rnoh/react-native-openharmony": "^0.72.38" // ohpm 在线版本
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony.har" // 指向本地 har 包的路径
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony" // 指向源码路径
  }
}
```

### 2.2. 引入原生端代码

目前有两种方法：

- 通过 har 包引入；
- 直接链接源码。

方法一：通过 har 包引入（推荐）

> [!TIP] har 包位于三方库安装路径的 `harmony` 文件夹下。

打开 `entry/oh-package.json5`，添加以下依赖

```json
"dependencies": {
    "@react-native-ohos/react-native-bluetooth-print": "file:../../node_modules/@react-native-ohos/react-native-bluetooth-print.har"
  }
```

点击右上角的 `sync` 按钮

或者在命令行终端执行：

```bash
cd entry
ohpm install
```

方法二：直接链接源码

> [!TIP] 如需使用直接链接源码，请参考[直接链接源码说明](/zh-cn/link-source-code.md)

### 2.3. 配置 CMakeLists 和引入 bluetooth_print

打开 `entry/src/main/cpp/CMakeLists.txt`，添加：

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

打开 `entry/src/main/cpp/PackageProvider.cpp`，添加：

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

1. RNOH: 0.72.96; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
2. RNOH: 0.72.33; SDK: HarmonyOS NEXT B1; IDE: DevEco Studio: 5.0.3.900; ROM: Next.0.0.71;
3. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
4. RNOH: 0.82.1; SDK: HarmonyOS 6.0.1 Release SDK; IDE: DevEco Studio 6.0.1 Release; ROM:6.0.0.120 SP7;

## 使用示例
下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名不变。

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
## 接口说明

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "OpenHarmony Support"列为 yes 表示 OpenHarmony平台支持 该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

### 属性
LottieViewProps

| 名称          | 参数类型                      | 默认值       | 必填  | 平台   | OpenHarmony平台支持 | 描述 |
|-----------------------------|--------------------|------------|-----|------|-----------------|---------------|
| connect      | mac: string, cb: Callback     | 无 | Yes | Android | Yes              | 初始化蓝牙服务，连接蓝牙打印机（支持RN版本72、77）|
| check        | cb: Callback                 | 无          | Yes  | iOS, Android | Yes             |检查蓝牙打印机连接可用性（支持RN版本72、77）|
| print        | imgurl: string, pixelWidth: number, cb: Callback             | 无         | No  | All  | Yes             | 打印指定本地路径（imgurl）的功能（支持RN版本72、77）                        |
| print_p      | imgurl: string, pixelWidth: number             | 无  | Yes  | iOS, Android,  | Yes             | 异步打印指定本地路径（imgurl）的功能（支持RN版本72、77）|
| check_p      | 无            | 无       | No  | All  | Yes             | 异步检查蓝牙打印机连接可用性（支持RN版本72、77）                               |
| list_p       | 无            | 无      | No   | All  | Yes             | 异步获取已配对的蓝牙设备列表（支持RN版本72、77）     |
| connect_p    | mac: string | contain | Yes   | iOS, Android, Windows | Yes             | 异步连接蓝牙打印机（支持RN版本72、77）
|

## 遗留问题

无

## 其他
无

## 目录结构
````
/react-native-bluetooth-escpos-printer  # 项目根目录

└─src
    └─main
        │  module.json5
        │
        ├─cpp
        │      BluetoothPrintPackage.h          #NAPI 包入口，负责注册 TurboModule 到 RN 框架
        │      BluetoothPrintTurboModule.cpp    #核心桥接层，将 JS/TS 调用转发到鸿蒙原生蓝牙 API
        │      BluetoothPrintTurboModule.h      #核心桥接层，将 JS/TS 调用转发到鸿蒙原生蓝牙 API
        │      CMakeLists.txt                   #CMake 构建配置，编译 C++ 代码为 native 库
        ├─ets
        │  │  BluetoothPrintPackage.ts          #RN 包注册类，将 TurboModule 暴露给 RN 侧
        │  │  BluetoothPrintTurboModule.ts      #TS 侧模块定义，声明 RN 可调用的方法接口
        │  └─bluetooth
        │      ├─constants                      #常量定义
        │      │      BleConstants.ts           #BLE 蓝牙相关常量（UUID、服务、特征值等）
        │      │      CommonConstants.ts        #通用常量（错误码、状态值等）
        │      ├─Model                          #数据模型层
        │      │      BleModel.ts               #BLE 蓝牙操作模型（扫描、连接、读写）
        │      │      BluetoothModel.ts         #经典蓝牙操作模型
        │      │      FileModel.ts              #文件处理模型（读取、转换打印数据）
        │      ├─services                       #业务服务层
        │      │      BluetoothService.ts       #蓝牙核心服务（权限、开关、扫描、连接、打印）
        │      └─utils                          #工具类
        │              BleUtils.ts              #	BLE 工具函数（数据解析、格式转换）
        │              SelectMessageUtil.ts     #选择消息工具（打印内容格式化）
├── README.md                                   # 英文安装使用方法    
├── README_zh.md                                # 中文安装使用方法  
      
````

## 贡献代码

使用过程中发现任何问题都可以提交 [Issue](https://gitcode.com/openharmony-sig/rntpc_lottie-react-native/issues)，当然，也非常欢迎提交 [PR](https://gitcode.com/openharmony-sig/rntpc_lottie-react-native/pulls) 。

## 开源协议

本项目基于 [Apache License 2.0](https://github.com/lottie-react-native/lottie-react-native/blob/master/LICENSE) ，请自由地享受和参与开源。