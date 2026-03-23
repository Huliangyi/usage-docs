> 模板版本：v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-sensors</code> </h1>
</p>
<p align="center">
    <a href="https://github.com/react-native-sensors/react-native-sensors">
        <img src="https://img.shields.io/badge/platforms-android%20%7C%20ios%20%7C%20harmony%20-lightgrey.svg" alt="Supported platforms" />
    </a>
    <a href="https://github.com/react-native-sensors/react-native-sensors/blob/master/LICENSE">
        <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License" />
    </a>
</p>

本项目基于[react-native-sensors](https://github.com/react-native-sensors/react-native-sensors) 开发

该第三方库的仓库已迁移至 Gitcode，且支持直接从 npm 下载，新的包名为：@react-native-ohos/react-native-sensors 版本所属关系如下

| 三方库名称 | 三方库版本 | 发布信息 | 支持RN版本 | Autolink | 编译API版本 | 社区基线版本 | npm地址 |
| - | - | - | - | - | - | - | - |
| @react-native-ohos/react-native-sensors | ~7.4.0 | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-sensors/releases/) | 0.82.* | 是 | API12+ | 7.2.1 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-sensors) |
| @react-native-ohos/react-native-sensors | ~7.3.7 | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-sensors/releases/) | 0.77.* | 否 | API12+ | 7.2.1 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-sensors) |
| @react-native-ohos/react-native-sensors | ~7.2.3 | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-sensors/releases/) | 0.72.* | 是 | API12+ | 7.2.1 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-sensors) |
| @react-native-ohos/react-native-sensors | <= 7.2.1@deprecated | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-sensors/releases/) | 0.72.* | 否 | API12+ | 7.2.1 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-sensors) |


## 1. 安装与使用

进入到工程目录并输入以下命令：

<!-- tabs:start -->

#### **npm**

```bash
npm install @react-native-ohos/react-native-sensors
```

#### **yarn**

```bash
yarn add @react-native-ohos/react-native-sensors
```

<!-- tabs:end -->

下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名不变。

```js
import React from "react";
import { Alert } from "react-native";
import { Subscription } from "rxjs";
import { Button, View, Text, TextInput, StyleSheet } from 'react-native';
import { accelerometer, gyroscope, magnetometer, barometer, orientation, gravity, setUpdateIntervalForType, setLogLevelForType } from 'react-native-sensors';
export const App = () => {
    const [value, setValue] = React.useState('15');
    const [sensors, setSensorsValue] = React.useState('');
    const [IsProintLog, setIsProintLog] = React.useState(true);
    const setInterVal = () => {
        if(!sensors) return
        if (IsProintLog) {
            setUpdateIntervalForType(sensors, value);
            setIsProintLog(false)
            let sensorsSubscription: Subscription;
            switch (sensors) {
                case 'accelerometer':
                    sensorsSubscription = accelerometer.subscribe((data: any) => {
                        console.log(`accelerometer data: ${JSON.stringify(data)}`);
                    });
                    break;
                case 'gyroscope':
                    sensorsSubscription = gyroscope.subscribe((data: any) => {
                        console.log(`gyroscope data: ${JSON.stringify(data)}`);
                    });
                    break;
                case 'magnetometer':
                    sensorsSubscription = magnetometer.subscribe((data: any) => {
                        console.log(`magnetometer data: ${JSON.stringify(data)}`);
                    });
                    break;
                case 'barometer':
                    sensorsSubscription = barometer.subscribe((data: any) => {
                        console.log(`barometer data: ${JSON.stringify(data)}`);
                    });
                    break;
                case 'orientation':
                    sensorsSubscription = orientation.subscribe((data: any) => {
                        console.log(`orientation data: ${JSON.stringify(data)}`);
                    });
                    break;
                case 'gravity':
                    sensorsSubscription = gravity.subscribe((data: any) => {
                        console.log(`gravity data: ${JSON.stringify(data)}`);
                    });
                    break;
                default:
            }
            const timer = setTimeout(() => {
                sensorsSubscription.unsubscribe();
                clearTimeout(timer)
                setIsProintLog(true)
            }, 5000);
        }
    }
    const setLogLevel0 = () => {
        setLogLevelForType(sensors, 0)
    }
    const setLogLevel1 = () => {
        setLogLevelForType(sensors, 1)
    }
    const setLogLevel2 = () => {
        setLogLevelForType(sensors, 2)
    }
    const handleChangeText = (text:string) => {
        if (!text) {
            Alert.alert('请输入间隔时间，且不能为空！');
            return
        }
        const numericValue = text.replace(/[^0-9]/g, "");
        setValue(numericValue);
    }
    const styles = StyleSheet.create({
        divider: {
            height: 1,
            backgroundColor: '#CCCCCC',
            marginVertical: 5,
        }
    })
    return (
        <View>
            <Text>操作流程：1、输入间隔时间。2、选择传感器类型。3、选择输出日志级别。4、点击日志打印按钮。请保证设备支持</Text>
            <View style={styles.divider}></View>
            <Text>setUpdateIntervalForType设置数据采集频率</Text>
            <TextInput style={{ height: 40, borderColor: 'gray', borderWidth: 1 }} keyboardType="numeric" onChangeText={handleChangeText} value={value} placeholder="单位为ms"></TextInput>
            <Button onPress={() => { setSensorsValue('accelerometer') }} title="accelerometer"></Button>
            <View style={styles.divider}></View>
            <Button onPress={() => { setSensorsValue('gyroscope') }} title="gyroscope"></Button>
            <View style={styles.divider}></View>
            <Button onPress={() => { setSensorsValue('magnetometer') }} title="magnetometer"></Button>
            <View style={styles.divider}></View>
            <Button onPress={() => { setSensorsValue('barometer') }} title="barometer"></Button>
            <View style={styles.divider}></View>
            <Button onPress={() => { setSensorsValue('orientation') }} title="orientation"></Button>
            <View style={styles.divider}></View>
            <Button onPress={() => { setSensorsValue('gravity') }} title="gravity"></Button>
            <View style={styles.divider}></View>
            <View style={{ display: 'flex', justifyContent: 'space-around', flexDirection: 'row' }}>
                <View style={{ width: '25%', flex: 1 }}><Button onPress={setLogLevel0} title="设置LogLevel等级为0"></Button></View>
                <View style={{ width: '25%', flex: 1 }}><Button onPress={setLogLevel1} title="设置LogLevel等级为1"></Button></View>
                <View style={{ width: '25%', flex: 1 }}><Button onPress={setLogLevel2} title="设置LogLevel等级为2"></Button></View>
            </View>
            <Button disabled={!IsProintLog} onPress={setInterVal} title="setUpdateIntervalForType 日志打印"></Button>
        </View>
    )
}
export default App;
```

## 2. Link

| | 是否支持autolink | RN框架版本 |
| - | - | - |
| ~7.4.0 | Yes | 0.82 |
| ~7.3.7 | No | 0.77 |
| ~7.2.3 | Yes | 0.72 |
| <= 7.2.1@deprecated | No | 0.72 |

使用AutoLink的工程需要根据该文档配置，Autolink框架指导文档：https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

如您使用的版本支持 Autolink，并且工程已接入 Autolink，可跳过ManualLink配置。
<details>
  <summary>ManualLink: 此步骤为手动配置原生依赖项的指导</summary>

首先需要使用 DevEco Studio 打开项目里的 HarmonyOS 工程 `harmony`。

### 2.1 Overrides RN SDK

为了让工程依赖同一个版本的 RN SDK，需要在工程根目录的 `harmony/oh-package.json5` 添加 overrides 字段，指向工程需要使用的 RN SDK 版本。替换的版本既可以是一个具体的版本号，也可以是一个模糊版本，还可以是本地存在的 HAR 包或源码目录。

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

### 2.2 引入原生端代码

目前有两种方法：

1. 通过 har 包引入（在 IDE 完善相关功能后该方法会被遗弃，目前首选此方法）；
2. 直接链接源码。

方法一：通过 har 包引入（推荐）

> [!TIP] har 包位于三方库安装路径的 `harmony` 文件夹下。

打开 `entry/oh-package.json5`，添加以下依赖

```json
"dependencies": {
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony",
    "@react-native-ohos/react-native-sensors": "file:../../node_modules/@react-native-ohos/react-native-sensors/harmony/sensors.har"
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

### 2.3 配置 CMakeLists 和引入 SensorsPackage

> 若使用的是 <= 7.2.1 版本，请跳过本章。

打开 `entry/src/main/cpp/CMakeLists.txt`，添加：

```diff
+ set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")

# RNOH_BEGIN: manual_package_linking_1
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-sensors/src/main/cpp" ./sensors)
# RNOH_END: manual_package_linking_1

# RNOH_BEGIN: manual_package_linking_2
+ target_link_libraries(rnoh_app PUBLIC rnoh_sensors)
# RNOH_END: manual_package_linking_2
```

打开 `entry/src/main/cpp/PackageProvider.cpp`，添加：

```diff
#include "RNOH/PackageProvider.h"
#include "generated/RNOHGeneratedPackage.h"
+ #include "SensorsPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
      std::make_shared<RNOHGeneratedPackage>(ctx),
+     std::make_shared<SensorsPackage>(ctx)
    };
}
```

### 2.4 在 ArkTs 侧引入 SensorsPackage

打开 `entry/src/main/ets/RNPackagesFactory.ts`，添加：

```diff
  ...
+ import {SensorsPackage} from '@react-native-ohos/react-native-sensors/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
    new SamplePackage(ctx),
+   new SensorsPackage(ctx)
  ];
}
```
</details>

### 2.5. 运行

点击右上角的 `sync` 按钮

或者在终端执行：

```bash
cd entry
ohpm install
```

然后编译、运行即可。

## 3. 约束与限制

### 3.1 兼容性

本文档内容基于以下版本验证通过：

1. RNOH: 0.82.1; SDK: HarmonyOS API Version 21 Release SDK; IDE: DevEco Studio 6.0.1.260; ROM: 6.0.0.130;
2. RNOH: 0.72.96; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
3. RNOH: 0.72.33; SDK: HarmonyOS NEXT B1; IDE: DevEco Studio: 5.0.3.900; ROM: Next.0.0.71;
4. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

### 3.2 权限要求

在 module.json5 中配置所需要的权限

accelerometer 需要的权限：ohos.permission.ACCELEROMETER

gyroscope 需要的权限：ohos.permission.GYROSCOPE

## 4. 属性

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

| Name | Description | Type | Required | Platform | HarmonyOS Support |
| - | - | - | - | - | - |
| accelerometer            | 加速度传感器     | Observable | no       | ios/Android | yes               |
| gyroscope                | 陀螺仪传感器       | Observable | no       | ios/Android | yes               |
| magnetometer             | 地磁传感器       | Observable | no       | ios/Android | yes               |
| barometer                | 气压计传感器       | Observable | no       | ios/Android | yes               |
| orientation              | 方向传感器         | Observable | no       | ios/Android | yes               |
| gravity                  | 重力传感器         | Observable | no       | ios/Android | yes               |
| setUpdateIntervalForType | 设置数据更新间隔（单位毫秒） | function   | no       | ios/Android | yes               |
| setLogLevelForType       | 设置日志等级 | function   | no       | ios/Android | yes               |

## 5. 遗留问题

## 6. 其他

## 7. 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/react-native-sensors/react-native-sensors/blob/master/LICENSE) ，请自由地享受和参与开源。