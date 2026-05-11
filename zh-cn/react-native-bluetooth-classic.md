> 模板版本：v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-bluetooth-classic</code> </h1>
</p>

本项目基于 [@react-native-ohos/react-native-bluetooth-classic](https://github.com/react-native-oh-library/react-native-bluetooth-classic) 开发。

支持直接从 npm 下载，新的包名为：@react-native-ohos/react-native-bluetooth-classic 版本所属关系如下：

| 三方库名称    | 三方库版本    | 发布信息     | 支持RN版本    | Autolink     | 编译API版本     | 社区基线版本    | npm地址                |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-bluetooth-classic | ~1.74.0    | [@react-native-ohos/react-native-bluetooth-classic Releases](https://github.com/react-native-oh-library/react-native-bluetooth-classic/releases) | 0.82.* | 是 | API12+ | 1.73.0 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-bluetooth-classic?activeTab=versions) |
| @react-native-ohos/react-native-bluetooth-classic | ~1.74.0     | [@react-native-ohos/react-native-bluetooth-classic Releases](https://github.com/react-native-oh-library/react-native-bluetooth-classic/releases) | 0.77.* | 否 | API12+ | 1.73.0 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-bluetooth-classic?activeTab=versions) |
| @react-native-ohos/react-native-bluetooth-classic | ~1.74.0     | [@react-native-ohos/react-native-bluetooth-classic Releases](https://github.com/react-native-oh-library/react-native-bluetooth-classic/releases) | 0.72.* | 是 | API12+ | 1.73.0 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-bluetooth-classic?activeTab=versions) |

## 1. 安装与使用

进入到工程目录并输入以下命令：

<!-- tabs:start -->

#### **npm**

```bash
npm install @react-native-ohos/react-native-bluetooth-classic
```

#### **yarn**

```bash
yarn add @react-native-ohos/react-native-bluetooth-classic
```


<!-- tabs:end -->

下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名不变。

```js
import React, { useState } from 'react';
import { View, Text, TouchableOpacity, StyleSheet, ScrollView } from 'react-native';
import RNBluetoothClassic from 'react-native-bluetooth-classic';

const BluetoothDemo = () => {
  const [result, setResult] = useState('');
  const [isLoading, setIsLoading] = useState(false);
  const runQuickCheck = async () => {
    setIsLoading(true);
    try {
      let testResult = '';
      const available = await RNBluetoothClassic.isBluetoothAvailable();
      const enabled = await RNBluetoothClassic.isBluetoothEnabled();
      testResult += `Bluetooth available: ${available}\n`;
      testResult += `Bluetooth enabled: ${enabled}\n\n`;
      const bonded = await RNBluetoothClassic.getBondedDevices();
      testResult += `Bonded devices:  ${bonded.length}\n`;
      if (bonded.length > 0) {
        testResult += `Example: ${bonded[0].name || '(no name)'} / ${bonded[0].address}\n`;
      }
      setResult(testResult);
    } catch (error) {
      setResult(`failed: ${error.message}`);
    } finally {
      setIsLoading(false);
    }
  };
  return (
    <ScrollView style={styles.container}>
      <Text style={styles.title}>react-native-bluetooth-classic</Text>
      <TouchableOpacity 
        style={[styles.button, isLoading && styles.buttonDisabled]} 
        onPress={runQuickCheck}
        disabled={isLoading}
      >
        <Text style={styles.buttonText}>
          {isLoading ? 'loading...' : 'Click to test'}
        </Text>
      </TouchableOpacity>
      <Text style={styles.resultTitle}>result:</Text>
      <View style={styles.resultBox}>
        <Text style={styles.resultText}>{result || 'Click the button to start testing'}</Text>
      </View>
    </ScrollView>
  );
};
const styles = StyleSheet.create({
  container: {
    flex: 1,
    padding: 20,
    backgroundColor: '#f5f5f5',
  },
  title: {
    fontSize: 20,
    fontWeight: 'bold',
    marginBottom: 20,
    textAlign: 'center',
    color: '#333',
  },
  button: {
    backgroundColor: '#2196F3',
    padding: 16,
    borderRadius: 8,
    alignItems: 'center',
    marginBottom: 16,
  },
  buttonDisabled: {
    backgroundColor: '#999',
    opacity: 0.6,
  },
  buttonText: {
    color: 'white',
    fontSize: 16,
    fontWeight: '600',
  },
  resultTitle: {
    fontSize: 16,
    fontWeight: 'bold',
    marginBottom: 10,
    color: '#555',
  },
  resultBox: {
    backgroundColor: 'white',
    borderWidth: 1,
    borderColor: '#ddd',
    borderRadius: 8,
    padding: 15,
    minHeight: 300,
  },
  resultText: {
    fontSize: 14,
    lineHeight: 22,
    color: '#333',
  },
});

export default BluetoothDemo;

```

## 2. Link

|                     | 是否支持autolink | RN框架版本 |
|--------------------------------------|-----------------|------------|
| ~1.74.0               |  Yes                   |  0.82                |
| ~1.73.0               |  No                   |  0.77                |
| ~1.73.0               |  Yes                   |  0.72                |


使用AutoLink的工程需要根据该文档配置，Autolink框架指导文档：https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

如您使用的版本支持 Autolink，并且工程已接入 Autolink，可跳过ManualLink配置。
<details>
  <summary>ManualLink: 此步骤为手动配置原生依赖项的指导</summary>

首先需要使用 DevEco Studio 打开项目里的 HarmonyOS 工程 `harmony`。

### 2.1 在工程根目录的 `oh-package.json5` 添加 overrides 字段

```json
{
  ...
  "overrides": {
    "@rnoh/react-native-openharmony" : "./react_native_openharmony"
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
    "@react-native-ohos/react-native-bluetooth-classic": "file:../../node_modules/@react-native-ohos/react-native-bluetooth-classic/harmony/rn_bluetooth_classic.har"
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

### 2.3 配置 CMakeLists 和引入 BluetoothClassicPackage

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
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-bluetooth-classic/src/main/cpp" ./rn_bluetooth_classic)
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
+ target_link_libraries(rnoh_app PUBLIC rn_bluetooth_classic)
# RNOH_END: manual_package_linking_2
```

打开 `entry/src/main/cpp/PackageProvider.cpp`，添加：

```diff
#include "RNOH/PackageProvider.h"
#include "generated/RNOHGeneratedPackage.h"
#include "SamplePackage.h"
+ #include "BluetoothClassicPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
        std::make_shared<RNOHGeneratedPackage>(ctx),
        std::make_shared<SamplePackage>(ctx),
+       std::make_shared<BluetoothClassicPackage>(ctx),
    };
}
```

### 2.4 在 ArkTs 侧引入 BluetoothClassic Package

打开 `entry/src/main/ets/RNPackagesFactory.ts`，添加：

```diff
...
+ import { BluetoothClassicPackage } from '@react-native-ohos/react-native-bluetooth-classic/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
    new SamplePackage(ctx),
+   new BluetoothClassicPackage(ctx)
  ];
}

```
</details>

### 2.5 运行

点击右上角的 `sync` 按钮

或者在终端执行：

```bash
cd entry
ohpm install
```

然后编译、运行即可。

## 3. 约束与限制

### 3.1 兼容性

在以下版本验证通过：

1. RNOH: 0.72.33; SDK：OpenHarmony 5.0.0.71(API Version 12 Release); IDE：DevEco Studio 5.0.3.900; ROM：NEXT.0.0.71;
2. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
3. RNOH: 0.82.7; SDK: HarmonyOS 6.0.1 Release SDK; IDE: DevEco Studio 6.0.1 Release; ROM:6.0.0.328 SP26;

### 3.2. 权限要求

#### 在 entry 目录下添加申请权限的原因

打开 `entry/src/main/module.json5`，在 `requestPermissions` 数组中追加：

```diff
...
"requestPermissions": [
+  {
+    "name": "ohos.permission.ACCESS_BLUETOOTH",
+    "reason": "$string:Access_Bluetooth",
+    "usedScene": { "abilities": ["EntryAbility"], "when": "inuse" }
+  },
+  {
+    "name": "ohos.permission.DISCOVER_BLUETOOTH",
+    "reason": "$string:Access_Bluetooth",
+    "usedScene": { "abilities": ["EntryAbility"], "when": "inuse" }
+  },
+  {
+    "name": "ohos.permission.USE_BLUETOOTH",
+    "reason": "$string:Access_Bluetooth",
+    "usedScene": { "abilities": ["EntryAbility"], "when": "inuse" }
+  },
+  {
+    "name": "ohos.permission.APPROXIMATELY_LOCATION",
+    "reason": "$string:locationReason",
+    "usedScene": { "abilities": ["EntryAbility"], "when": "inuse" }
+  },
 ]
```

#### 在 entry 目录下添加申请权限的原因

打开 `entry/src/main/resources/base/element/string.json`，在 `string` 数组中追加：

```diff
...
{
  "string": [
+    {
+      "name": "Access_Bluetooth",
+      "value": "access Bluetooth"
+    },
+    {
+      "name": "locationReason",
+      "value": "location reason"
+    }
  ]
}
```
#### 在 EntryAbility 中配置

打开 `entry/src/main/ets/entryability/EntryAbility.ets`，添加：

```diff
import { RNAbility } from '@rnoh/react-native-openharmony';
+ import Want from '@ohos.app.ability.Want';
+ import abilityAccessCtrl, { Permissions, PermissionRequestResult } from '@ohos.abilityAccessCtrl';

export default class EntryAbility extends RNAbility {
+   private done = false;
+   onCreate(want: Want): void {
+     super.onCreate(want);
+   }
+   onForeground(): void {
+     super.onForeground();
+     if (this.done) return;
+     this.done = true;
+     const perms: Permissions[] = [
+       'ohos.permission.ACCESS_BLUETOOTH',
+       'ohos.permission.DISCOVER_BLUETOOTH',
+       'ohos.permission.USE_BLUETOOTH',
+       'ohos.permission.APPROXIMATELY_LOCATION',
+     ];
+     abilityAccessCtrl.createAtManager().requestPermissionsFromUser(this.context, perms)
+       .then((r: PermissionRequestResult) => console.info('[EntryAbility]', JSON.stringify(r)))
+       .catch((e: Error) => console.error('[EntryAbility]', String(e)));
+   }
  getPagePath(): string {
    return 'pages/Index';
  }
}
```

## 4. API

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

**RNBluetoothClassic**

 | Name | Description | Required | Platform | HarmonyOS Support  |
| ---- | ----------- | -------- | -------- | ------------------ |
| isBluetoothAvailable  | 查询设备是否具备蓝牙能力     | no | All      | yes |
| isBluetoothEnabled  | 蓝牙是否已开启     | no | All      | yes |
| requestBluetoothEnabled  | 请求用户打开蓝牙     | no | Android      | yes |
| openBluetoothSettings  | 打开系统蓝牙设置页     | no | Android      | yes |
| getBondedDevices  | 获取已配对设备列表     | no | All      | yes |
| getConnectedDevices  | 获取已连接设备列表     | no | All      | yes |
| connectToDevice  | 连接指定地址设备     | no | All      | yes |
| getConnectedDevice  | 获取指定地址的已连接设备信息     | no | All      | yes |
| disconnectFromDevice  | 断开指定地址连接     | no | All      | yes |
| isDeviceConnected  | 查询设备连接状态     | no | All      | yes |
| availableFromDevice  | 查询可读数据量     | no | All      | yes |
| readFromDevice  | 从设备读取数据     | no | All      | yes |
| clearFromDevice  | 清空设备读缓冲     | no | All      | yes |
| writeToDevice  | 向设备写入数据     | no | All      | yes |
| startDiscovery  | 开始发现周边设备     | no | Android      | yes |
| cancelDiscovery  | 取消发现设备     | no | Android      | yes |
| pairDevice  | 发起与指定设备的配对     | no | Android      | yes |
| unpairDevice  | 解除与指定设备的配对     | no | Android      | yes |
| accept  | 作为服务端接受连接     | no | Android      | yes |
| cancelAccept  | 取消接受连接     | no | Android      | yes |
| setBluetoothAdapterName  | 设置本机蓝牙适配器名称     | no | Android      | no |
| addListener  | 增加原生事件计数     | no | All      | yes |
| removeListener  | 减少原生事件计数     | no | All      | yes |
| removeAllListeners  | 清空某类事件计数     | no | All      | yes |

## 5. 遗留问题

- [ ] setBluetoothAdapterName功能不可用: [issue#3](https://github.com/react-native-oh-library/react-native-bluetooth-classic/issues/3)
- [ ] unpairDevice 接口存在功能限制: [issue#4](https://github.com/react-native-oh-library/react-native-bluetooth-classic/issues/4)

## 6. 其他

## 7. 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/kenjdavidson/react-native-bluetooth-classic/blob/master/LICENSE) ，请自由地享受和参与开源。
