> 模板版本：v0.2.2

<p align="center">
  <h1 align="center"> <code>react-native-system-setting</code> </h1>
</p>
<p align="center">
    <a href="https://github.com/c19354837/react-native-system-setting/tree/master">
        <img src="https://img.shields.io/badge/platforms-android%20|%20ios%20|%20harmony%20-lightgrey.svg" alt="Supported platforms" />
    </a>
    <a href="https://github.com/c19354837/react-native-system-setting/blob/master/LICENSE.md">
        <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License" />
        <!-- <img src="https://img.shields.io/badge/license-Apache-blue.svg" alt="License" /> -->
    </a>
</p>




> [!TIP] [Github 地址](https://github.com/react-native-oh-library/react-native-system-setting)

## 安装与使用

请到三方库的 Releases 发布地址查看配套的版本信息：

| 三方库版本 | 发布信息                                                                                                                                         | 支持RN版本 |
| ---------- |----------------------------------------------------------------------------------------------------------------------------------------------| ---------- |
| 1.7.6      | [@react-native-oh-tpl/react-native-system-setting Releases](https://github.com/react-native-oh-library/react-native-system-setting/releases) | 0.72       |
| 1.7.6      | [@react-native-ohos/react-native-system-setting Releases]()                                                                                  | 0.77       |

对于未发布到npm的旧版本，请参考[安装指南](/zh-cn/tgz-usage.md)安装tgz包。

进入到工程目录并输入以下命令：


<!-- tabs:start -->

####  npm

```bash
# V1.7.6 for RN0.72
npm install @react-native-oh-tpl/react-native-system-setting

# V1.7.6 for RN0.77
npm install @react-native-ohos/react-native-system-setting
```

#### yarn

```bash
# V1.7.6 for RN0.72
yarn add @react-native-oh-tpl/react-native-system-setting

# V1.7.6 for RN0.77
yarn add @react-native-ohos/react-native-system-setting
```

<!-- tabs:end -->

下面的代码展示了这个库的基本使用场景：

>[!WARNING] 使用时 import 的库名不变。

```tsx
import React, { useEffect, useState } from 'react';
import SystemSetting, {
  EmitterSubscription,
} from 'react-native-system-setting';
import { ScrollView, Text, View, StyleSheet, TouchableOpacity } from 'react-native';

const SystemSettingDemo: React.FC = (): JSX.Element => {
    const [bluetoothEnabled, setBluetoothEnabled] = useState<boolean>()
    const isBluetoothEnabled = async () => {
        const enabled = await SystemSetting.isBluetoothEnabled()
        setBluetoothEnabled(enabled)
    }
    let bluetoothEvent: Function = () => {};
    return (
        <>
            <ScrollView>
                <View style={styles.module}>
                    <Text
                        style={styles.moduleName}>
                        Bluetooth(蓝牙模块)
                    </Text>
                    <Text
                        style={styles.moduleContent}>
                        蓝牙状态:{bluetoothEnabled === true ? '开启' : '关闭'}
                    </Text>
                    <TouchableOpacity
                        onPress={() => {
                            isBluetoothEnabled()
                        }}
                        style={styles.moduleButton}
                    >
                        <Text style={styles.buttonText}>获取蓝牙状态</Text>
                    </TouchableOpacity>
                    <TouchableOpacity
                        onPress={() => {
                            SystemSetting.switchBluetooth(() => {
                                console.log('跳转完成')
                            })

                        }}
                        style={styles.moduleButton}
                    >
                        <Text style={styles.buttonText}>切换蓝牙状态(跳转设置)</Text>
                    </TouchableOpacity>
                    <TouchableOpacity
                        onPress={() => {
                            SystemSetting.switchBluetoothSilence(() => {
                                console.log('切换完成')
                            })
                        }}
                        style={styles.moduleButton}
                    >
                        <Text style={styles.buttonText}>切换蓝牙状态</Text>
                    </TouchableOpacity>
                    <TouchableOpacity
                        onPress={async () => {
                            bluetoothEvent = await SystemSetting.addBluetoothListener(e => {
                                console.log(JSON.stringify(e))
                                setBluetoothEnabled(e)
                            })
                        }}
                        style={styles.moduleButton}
                    >
                        <Text style={styles.buttonText}>开启蓝牙状态监听器</Text>
                    </TouchableOpacity>
                    <TouchableOpacity
                        onPress={() => {
                            SystemSetting.removeListener(bluetoothEvent)
                        }}
                        style={styles.moduleButton}
                    >
                        <Text style={styles.buttonText}>关闭蓝牙状态监听器</Text>
                    </TouchableOpacity>
                </View>
            </ScrollView>
        </>
    )
}
const styles = StyleSheet.create({
    module: {
        margin: 15,
    },
    moduleName: {
        fontSize: 25,
        fontWeight: '700',
        marginBottom: 4
    },
    moduleContent: {
        fontSize: 16,
        fontWeight: '500',
        marginBottom: 4
    },
    moduleButton: {
        marginBottom: 4,
        backgroundColor: 'deepskyblue',
        height: 34,
        borderRadius: 10
    },
    buttonText: {
        fontSize: 18,
        fontWeight: '400',
        color: 'white',
        textAlign: 'center',
        lineHeight: 32,
        verticalAlign: 'middle'
    }
})

export default SystemSettingDemo
```

## 使用 Codegen

> [!TIP] V1.7.6 for RN0.77 不需要执行 Codegen。

本库已经适配了 Codegen ，在使用前需要主动执行生成三方库桥接代码，详细请参考 [Codegen 文档](/zh-cn/codegen.md)。

## Link

目前 HarmonyOS 暂不支持 AutoLink，所以 Link 步骤需要手动配置。

首先需要使用 DevEco Studio 打开项目里的 HarmonyOS 工程 `harmony`

### 1.在工程根目录的 `oh-package.json5` 添加 overrides 字段

```json
{
  ...
  "overrides": {
    "@rnoh/react-native-openharmony" : "./react_native_openharmony"
  }
}
```

### 2.引入原生端代码

目前有两种方法：

1. 通过 har 包引入（在 IDE 完善相关功能后该方法会被遗弃，目前首选此方法）；
2. 直接链接源码。

方法一：通过 har 包引入（推荐）

> [!TIP] har 包位于三方库安装路径的 `harmony` 文件夹下。

打开 `entry/oh-package.json5`，添加以下依赖

- V1.7.6 for RN0.72

```json
"dependencies": {
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony",
    "@react-native-oh-tpl/react-native-system-setting": "../../node_modules/@react-native-oh-tpl/react-native-system-setting/harmony/react_native_system_setting.har"
  }
```

- V1.7.6 for RN0.77

```json
"dependencies": {
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony",
    "@react-native-ohos/react-native-system-setting": "../../node_modules/@react-native-ohos/react-native-system-setting/harmony/react_native_system_setting.har"
  }
```

点击右上角的 `sync` 按钮

或者在终端执行：

```bash
cd entry
ohpm install
```

方法二：直接链接源码

> [!TIP] 如需使用直接链接源码，请参考[直接链接源码说明](/zh-cn/link-source-code.md)

### 3.配置CMakeLists和引入RNSystemSettingPackage

>注：仅V1.7.6 for RN0.77需要配置CMakeLists和引入RNSystemSettingPackage

```diff
project(rnapp)
cmake_minimum_required(VERSION 3.4.1)
set(CMAKE_SKIP_BUILD_RPATH TRUE)
set(RNOH_APP_DIR "${CMAKE_CURRENT_SOURCE_DIR}")
set(NODE_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../../../node_modules")
set(OH_MODULE_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")
set(RNOH_CPP_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules/@rnoh/react-native-openharmony/src/main/cpp")
set(RNOH_GENERATED_DIR "${CMAKE_CURRENT_SOURCE_DIR}/generated")
set(LOG_VERBOSITY_LEVEL 1)
set(CMAKE_ASM_FLAGS "-Wno-error=unused-command-line-argument -Qunused-arguments")
set(CMAKE_CXX_FLAGS "-fstack-protector-strong -Wl,-z,relro,-z,now,-z,noexecstack -s -fPIE -pie")
set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")

set(WITH_HITRACE_SYSTRACE 1) # for other CMakeLists.txt files to use
add_compile_definitions(WITH_HITRACE_SYSTRACE)

# (VM) Define a variable and assign it to the current module's cpp directory
set(NATIVERENDER_ROOT_PATH ${CMAKE_CURRENT_SOURCE_DIR})

# Add the Header File directory, including cpp, cpp/include, and tell cmake to find the Header Files introduced by the code here
include_directories(${NATIVERENDER_ROOT_PATH}
                    ${NATIVERENDER_ROOT_PATH}/include)

add_subdirectory("${RNOH_CPP_DIR}" ./rn)
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-system-setting/src/main/cpp" ./system-setting)

file(GLOB GENERATED_CPP_FILES "${CMAKE_CURRENT_SOURCE_DIR}/generated/*.cpp") # this line is needed by codegen v1

add_library(rnoh_app SHARED
    ${GENERATED_CPP_FILES}
    "./PackageProvider.cpp"
    "${RNOH_CPP_DIR}/RNOHAppNapiBridge.cpp"
)
target_link_libraries(rnoh_app PUBLIC rnoh)
+ target_link_libraries(rnoh_app PUBLIC rnoh_system_setting)
```

打开`entry/src/main/cpp/PackageProvider.cpp`，添加：

```diff
#include "RNOH/PackageProvider.h"
+ #include "RNSystemSettingPackage.h"
using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx)
{
    return {
+        std::make_shared<RNSystemSettingPackage>(ctx)
    };
}
```

### 4.在 ArkTs 侧引入 RNSystemSettingPackage

打开 `entry/src/main/ets/RNPackagesFactory.ts`，添加：

```diff
  ...
// V1.7.6 for RN0.72
+ import { RNSystemSettingPackage } from '@react-native-oh-tpl/react-native-system-setting/ts';

// V1.7.6 for RN0.77
+ import { RNSystemSettingPackage } from '@react-native-ohos/react-native-system-setting/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
    new SamplePackage(ctx),
+   new RNSystemSettingPackage(ctx)
  ];
}
```

### 5.运行

点击右上角的 `sync` 按钮

或者在终端执行：

```bash
cd entry
ohpm install
```

然后编译、运行即可。

## 约束与限制

### 兼容性

要使用此库，需要使用正确的 React-Native 和 RNOH 版本。另外，还需要使用配套的 DevEco Studio 和 手机 ROM。

请到三方库相应的 Releases 发布地址查看 Release 配套的版本信息：

| 三方库版本 | 发布信息                                                     | 支持RN版本 |
| ---------- | ------------------------------------------------------------ | ---------- |
| 1.7.6      | [@react-native-oh-library/react-native-system-setting Releases](https://github.com/react-native-oh-library/react-native-system-setting/releases) | 0.72       |
| 1.7.6      | [@react-native-oh-library/react-native-system-setting Releases]() | 0.77       |

### 权限要求

由于此库涉及蓝牙、亮度等系统控制功能，使用对应接口时则需要配置对应的权限，权限需配置在entry/src/main目录下module.json5文件中。其中部分权限需弹窗向用户申请授权。具体权限配置见文档：[程序访问控制](https://gitee.com/openharmony/docs/blob/master/zh-cn/application-dev/security/AccessToken/Readme-CN.md#/openharmony/docs/blob/master/zh-cn/application-dev/security/AccessToken/app-permission-mgmt-overview.md)。

此库部分功能与接口需要normal权限：ohos.permission.ACCESS_BLUETOOTH、ohos.permission.GET_WIFI_INFO。

此库部分功能与接口需要full sdk与system_basic权限：ohos.permission.MANAGE_SECURE_SETTINGS、ohos.permission.MANAGE_WIFI_CONNECTION等，[full sdk获取地址](https://eco-betaclub.rnd.huawei.com/#/download/DevEco%20Studio/newest)，[system_basic权限获取方式](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides-V5/determine-application-mode-0000001774120042-V5)。

## API

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

详情请见[react-native-system-setting](https://github.com/c19354837/react-native-system-setting/tree/master)

| Name                        | Description                                                                                                 | Type                     | Required | Platform    | HarmonyOS Support |
| --------------------------- |-------------------------------------------------------------------------------------------------------------| ------------------------ | -------- | ----------- | ----------------- |
| getVolume                   | 获取系统音量 。                                                                                                    | (type:string) => Promise | No       | iOS/Android | yes               |
| setVolume                   | 按指定值设置系统卷，从0到1。0表示静音，1表示最大音量 。                                                                              | (val:float, config:object) => void | No       | iOS/Android | no                |
| addVolumeListener           | 监听音量变化，它会返回给监听者 。                                                                                           | callback                 | No       | iOS/Android | yes               |
| removeVolumeListener        | 不再需要时移除监听器 。                                                                                                | listener                 | No       | iOS/Android | no                |
| getBrightness               | 获取系统亮度 。                                                                                                    | () => Promise            | No       | iOS/Android | no                |
| setBrightness               | 按指定值设置系统亮度，从0到1。0表示无光，1表示最大值 。                                                                              | (val:float) => Promise   | No       | iOS/Android | no                |
| setBrightnessForce          | 在安卓系统中，若屏幕模式处于自动状态，SystemSetting.setBrightness() 将不会生效。你可以先调用此方法将屏幕模式切换为手动模式 。                              | (val:float) => Promise   | No       | Android     | no                |
| setAppBrightness            | 对于安卓和鸿蒙系统，`setBrightness()` 或 `setBrightnessForce()` 会改变系统亮度，而这里的方法仅改变应用亮度，且无需权限申请 。                        | (val:float) => boolean   | No       | Android     | yes               |
| getAppBrightness            | 获取应用亮度，若未调用过 `setAppBrightness(val)` 则返回系统亮度（iOS始终返回系统亮度 。                                                  | () => Promise            | No       | Android     | yes               |
| getScreenMode               | 仅限安卓，iOS和鸿蒙返回-1）获取屏幕模式，0代表手动模式，1代表自动模式 。                                                                    | () => Promise            | No       | Android     | no                |
| setScreenMode               | （仅限安卓，iOS和鸿蒙无法修改）切换屏幕模式，0代表手动模式，1代表自动模式 。                                                                   | (mode:int) => Promise    | No       | Android     | no                |
| grantWriteSettingPermission | 打开应用设置页面。当需要某些权限时，这个操作很人性化。通常当 `setScreenMode()`, `setBrightness()` 或 `setBrightnessForce()` 返回false时可以调用 。 | callback                 | No       | iOS/Android | no                |
| saveBrightness              | 保存当前亮度和屏幕模式 。                                                                                               | callback                 | No       | iOS/Android | yes               |
| restoreBrightness           | 将亮度和屏幕模式恢复至 saveBrightness() 保存的状态。iOS仅恢复亮度，安卓两者都恢复，鸿蒙恢复应用亮度 。                                              | () => Promise            | No       | iOS/Android | yes               |
| isWifiEnabled               | 获取WiFi状态，开启返回true 。                                                                                         | () => Promise            | No       | iOS/Android | yes               |
| switchWifi                  | 打开WiFi设置页面，用户可自行修改。返回应用时会调用 `complete` 回调 。                                                                 | (complete) => void       | No       | iOS/Android | yes               |
| switchWifiSilence           | 切换WiFi状态（开启时关闭，关闭时开启）。操作完成后会调用 `complete` 回调 。                                                              | (complete) => void       | No       | Android     | no                |
| addWifiListener             | 监听WiFi状态变化，返回监听器（仅安卓）。                                                                                      | (callback) => Promise    | No       | Android     | no                |
| isLocationEnabled           | 获取定位服务状态，开启返回true 。                                                                                         | () => Promise            | No       | iOS/Android | yes               |
| switchLocation              | 打开系统定位设置页面，用户可自行修改。返回应用时会调用 `complete` 回调 。                                                                 | (complete) => void       | No       | iOS/Android | yes               |
| addLocationListener         | 监听定位状态变化，返回监听器（仅安卓）。                                                                                        | (callback) => Promise    | No       | Android     | no                |
| getLocationMode             | 获取当前定位模式代码：`0`-关闭 `1`-GPS `2`-网络 `3`-GPS和网络（仅安卓）。                                                           | () => Promise            | No       | Android     | no                |
| addLocationModeListener     | 监听定位模式变化，返回监听器（仅安卓）。                                                                                        | (callback) => Promise    | No       | Android     | no                |
| isBluetoothEnabled          | 获取蓝牙状态，开启返回true 。                                                                                           | () => Promise            | No       | iOS/Android | yes               |
| switchBluetooth             | 打开系统蓝牙设置页面，用户可自行修改。返回应用时会调用 `complete` 回调 。                                                                 | (complete) => void       | No       | iOS/Android | yes               |
| switchBluetoothSilence      | I切换蓝牙状态（开启时关闭，关闭时开启）。操作完成后会调用 `complete` 回调。在安卓中，此操作通过编程方式完成 。                                              | (complete) => void       | No       | Android     | yes               |
| addBluetoothListener        | 监听蓝牙状态变化，返回监听器 。                                                                                            | (callback) => Promise    | No       | iOS/Android | yes               |
| isAirplaneEnabled           | 获取飞行模式状态，开启返回true 。                                                                                         | () => Promise            | No       | iOS/Android | no                |
| switchAirplane              | 打开系统设置页面，用户可自行修改 。                                                                                          | (complete) => void       | No       | iOS/Android | yes               |
| addAirplaneListener         | 监听飞行模式状态变化，返回监听器（仅安卓）。                                                                                      | (callback) => Promise    | No       | Android     | no                |
| setAppStore                 | `true` 表示应用将提交到App Store，`false` 表示应用不会上架，可以随意使用任何API 。                                                     | (isAppStore:bool) => void| No       | iOS         | no                |
| removeListener              | 可使用此方法移除由 `add*Listener(callback)` 返回的监听器 。                                                                 | (listener) => void       | No       | iOS/Android | yes               |
| openAppSystemSettings       | 打开应用设置页面 。                                                                                                  | callback                 | No       | iOS/Android | yes               |

## 其他

由于仅支持Android/iOS特有功能，HarmonyOS暂无法实现的接口：[issue#11](https://github.com/react-native-oh-library/react-native-system-setting/issues/11)

## 遗留问题

- [ ] 由于系统音量权限问题，HarmonyOS暂无法实现的接口：[issue#3](https://github.com/react-native-oh-library/react-native-system-setting/issues/3)
- [ ] 由于系统亮度与亮度模式权限问题，HarmonyOS暂无法实现的接口：[issue#4](https://github.com/react-native-oh-library/react-native-system-setting/issues/4)
- [ ] 由于系统WiFi权限问题，HarmonyOS暂无法实现的接口：[issue#5](https://github.com/react-native-oh-library/react-native-system-setting/issues/5)
- [ ] 由于系统未支持删除音量监听器，HarmonyOS暂无法实现的接口：[issue#6](https://github.com/react-native-oh-library/react-native-system-setting/issues/6)
- [ ] 由于系统未支持位置服务模式监听器相关接口，HarmonyOS暂无法实现的接口：[issue#7](https://github.com/react-native-oh-library/react-native-system-setting/issues/7)
- [ ] 由于系统未支持位置服务模式获取相关接口，HarmonyOS暂无法实现的接口：[issue#8](https://github.com/react-native-oh-library/react-native-system-setting/issues/8)
- [ ] 由于系统未支持获取飞行模式状态相关接口，HarmonyOS暂无法实现的接口：[issue#9](https://github.com/react-native-oh-library/react-native-system-setting/issues/9)
- [ ] 由于系统未支持飞行模式开关监听器相关接口，HarmonyOS暂无法实现的接口：[issue#10](https://github.com/react-native-oh-library/react-native-system-setting/issues/10)

## 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/c19354837/react-native-system-setting/blob/master/LICENSE.md) ，请自由地享受和参与开源。