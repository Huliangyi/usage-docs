> 模板版本：v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-sensitive-info</code> </h1>
</p>

本项目基于 [react-native-sensitive-info](https://github.com/mCodex/react-native-sensitive-info) 开发。

该第三方库的仓库已迁移至 Gitcode，且支持直接从 npm 下载，新的包名为：`@react-native-ohos/react-native-sensitive-info` 版本所属关系如下：
| 三方库名称    | 三方库版本    | 发布信息     | 支持RN版本    | Autolink     | 编译API版本     | 社区基线版本    | npm地址                |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-sensitive-info |  ~6.2.0   | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-sensitive-info/releases) | 0.82 | 是 | API12+ | 6.0.0-alpha.9 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-sensitive-info) |
| @react-native-ohos/react-native-sensitive-info |  ~6.1.0   | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-sensitive-info/releases) | 0.77 | 否 | API12+ | 6.0.0-alpha.9 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-sensitive-info) |
| @react-native-ohos/react-native-sensitive-info | ~6.0.1   | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-sensitive-info/releases) | 0.72 | 是 | API12+ | 6.0.0-alpha.9 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-sensitive-info) | 
| @react-native-oh-tpl/react-native-sensitive-info | <= 6.0.0-alpha.9-0.0.3@deprecated      | [Github Releases(deprecated)](https://github.com/react-native-oh-library/react-native-sensitive-info/releases) | 0.72 | 否 | API12+ | 6.0.0-alpha.9 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-sensitive-info) | 


## 1. 安装与使用

进入到工程目录并输入以下命令：

<!-- tabs:start -->

#### **npm**

```bash
npm install @react-native-ohos/react-native-sensitive-info
```

#### **yarn**

```bash
yarn add @react-native-ohos/react-native-sensitive-info
```

<!-- tabs:end -->

下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名不变。

```js
import React, { useCallback, useState } from 'react';
import { Alert, Button, SafeAreaView, Text } from 'react-native';
import SInfo from 'react-native-sensitive-info';

const SensitiveInfoDemo = () => {
  const handleAddUsingSetItemOnPress = useCallback(() => {
    SInfo.setItem('key1', 'value1', {
      sharedPreferencesName: 'exampleApp',
      keychainService: 'exampleApp',
    }).catch((err) => {
      Alert.alert('Error', err);
    });
  }, []);

  const handleReadingDataWithoutFingerprint = useCallback(async () => {
    try {
      const data = await SInfo.getItem('key1', {
        sharedPreferencesName: 'exampleApp',
        keychainService: 'exampleApp',
      });
      Alert.alert('Data stored:', data);
    } catch (err) {
      Alert.alert('Error', String(err));
    }
  }, []);


  const [logText, setLogText] = useState('');
  async function runTest() {
    const options = {
      sharedPreferencesName: 'exampleAppTest',
      keychainService: 'exampleAppTest',
    };
    let dbgText = '';
    dbgText += `setItem(key1, value1): ${await SInfo.setItem(
      'key1',
      'value1',
      options,
    )}\n`;
    dbgText += `setItem(key2, value2): ${await SInfo.setItem(
      'key2',
      'value2',
      options,
    )}\n`;
    dbgText += `setItem(key3, value3): ${await SInfo.setItem(
      'key3',
      'value3',
      options,
    )}\n`;
    dbgText += `getItem(key2): ${await SInfo.getItem('key2', options)}\n`;
    dbgText += `delItem(key2): ${await SInfo.deleteItem('key2', options)}\n`;
    dbgText += `getAllItems():\n`;
    const allItems = await SInfo.getAllItems(options);
    for (const key in allItems) {
      dbgText += ` - ${key} : ${allItems[key]}\n`;
    }
    setLogText(dbgText);
  }
  runTest();

  return (
    <SafeAreaView style={{ margin: 10 }}>
      <Button
        title="Add item using setItem"
        onPress={handleAddUsingSetItemOnPress}
      />
      <Button
        title="Read data without fingerprint"
        onPress={handleReadingDataWithoutFingerprint}
      />
      <Text>{logText}</Text>
    </SafeAreaView>
  );
};
export default SensitiveInfoDemo;

```

## 2. Link

|                                      | 是否支持autolink | RN框架版本 |
|--------------------------------------|-----------------|------------|
| ~6.2.0                               |  Ye              |  0.82     |
| ~6.1.0                               |  No              |  0.77     |
| ~6.0.1                               |  Yes             |  0.72     |
| <= 6.0.0-alpha.9-0.0.3@deprecated            |  No              |  0.72     |

使用AutoLink的工程需要根据该文档配置，Autolink框架指导文档：https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

如您使用的版本支持 Autolink，并且工程已接入 Autolink，可跳过ManualLink配置。
<details>
  <summary>ManualLink: 此步骤为手动配置原生依赖项的指导</summary>

首先需要使用 DevEco Studio 打开项目里的 HarmonyOS 工程 `harmony`。

### 2.1. 在工程根目录的 `oh-package.json5` 添加 overrides 字段

```json
{
  ...
  "overrides": {
    "@rnoh/react-native-openharmony" : "./react_native_openharmony"
  }
}
```

### 2.2. 引入原生端代码

目前有两种方法：

1. 通过 har 包引入（在 IDE 完善相关功能后该方法会被遗弃，目前首选此方法）；
2. 直接链接源码。

方法一：通过 har 包引入（推荐）

> [!TIP] har 包位于三方库安装路径的 `harmony` 文件夹下。

打开 `entry/oh-package.json5`，添加以下依赖

```json
"dependencies": {
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony",
    "@react-native-ohos/react-native-sensitive-info": "file:../../node_modules/@react-native-ohos/react-native-sensitive-info/harmony/react_native_sensitive_info.har"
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

### 2.3. 配置 CMakeLists 和引入 RNSensitiveInfoPackage

> 若使用的是 <= 6.0.0-alpha.9-0.0.3 版本，请跳过本章。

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
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-sensitive-info/src/main/cpp" ./react_native_sensitive_info)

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
+ target_link_libraries(rnoh_app PUBLIC rnoh_sensitive_info)
# RNOH_END: manual_package_linking_2
```

打开 `entry/src/main/cpp/PackageProvider.cpp`，添加：

```diff
#include "RNOH/PackageProvider.h"
#include "generated/RNOHGeneratedPackage.h"
#include "SamplePackage.h"
+ #include "SensitiveInfoPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
      std::make_shared<RNOHGeneratedPackage>(ctx),
      std::make_shared<SamplePackage>(ctx),
+     std::make_shared<SensitiveInfoPackage>(ctx)
    };
}
```

### 2.4. 在 ArkTs 侧引入 RNSensitiveInfoPackage

打开 entry/src/main/ets/组件RNPackagesFactory.ts，添加：

```diff
...
 
+ import { RNSensitiveInfoPackage } from '@react-native-ohos/react-native-sensitive-info/ts';

@Builder
export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
    new SamplePackage(ctx),
+   new RNSensitiveInfoPackage(ctx)
  ];
}
```
</details>

## 2.5. 运行

点击右上角的 `sync` 按钮

或者在终端执行：

```bash
cd entry
ohpm install
```

然后编译、运行即可。



## 3. 约束与限制

### 3.1. 兼容性

本文档内容基于以下版本验证通过：

1. RNOH: 0.72.96; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
2. RNOH: 0.72.33; SDK: HarmonyOS NEXT B1; IDE: DevEco Studio: 5.0.3.900; ROM: Next.0.0.71;
3. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
4. RNOH: 0.82.1; SDK: HarmonyOS 6.0.1 Release SDK; IDE: DevEco Studio 6.0.1 Release; ROM:6.0.0.328 SP52;

### 3.2. 权限要求
在  YourProject/entry/src/main/module.json5补上配置
```js
"requestPermissions": [ { "name": "ohos.permission.ACCESS_BIOMETRIC" }, ]
```

## 4. API
> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

| Name        |    Description              | Type     | Required | Platform     | HarmonyOS Support |
| ---------------- | ------------------------------------------------------------ | -------- | -------- | ------------ | ----------------- |
| isSensorAvailable()    |  表示指纹传感器整体是否可用，返回 true 或 false   |  function | no      | Android、iOS | yes               |
| cancelFingerprintAuth ()                   | 取消指纹认证  | function | no      | Android、iOS | yes               |
| hasEnrolledFingerprints ()         | 检测到已录入指纹时返回 true，否则返回 false  | function | no      | Android、iOS | yes               |
| setItem() | 向存储中写入新数据。 |  function | yes      | Android、iOS | yes               |
| getItem() | 从存储中获取单个数据项 |  function | yes      | Android、iOS | yes               |
| getAllItems() | 获取存储中的全部数据项。 |  function | yes      | Android、iOS | yes               |
| deleteItem() | 从存储中删除指定数据项 |  function | yes      | Android、iOS | yes               |
| setInvalidatedByBiometricEnrollment() | 设置生物识别录入变更后使数据失效 |  function | yes      | Android | yes               |


#### 4.1. Options
> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

| Name        |    Description              | Type     | Required | Platform     | HarmonyOS Support |
| ---------------- | ------------------------------------------------------------ | -------- | -------- | ------------ | ----------------- |
| kSecAccessControl | 用于存储密码、密钥等敏感信息的安全存储区域 |  object    | no      | iOS | no               |
| kSecAttrAccessible | 用于增强数据安全性 |  object    | no      | iOS | no               |
| kSecAttrSynchronizable | 在新增或查询 Keychain 数据项时设置 |  boolean | no      |    iOS | no               |
| keychainService | 用于安全存储敏感信息的服务标识 |  string | no      | iOS | no               |
| sharedPreferencesName | 用于指定文件名的名称参数 |  string | no      | Android | yes               |
| touchID | 用于解锁设备、身份验证和安全支付 |  boolean | no      | Android、iOS | no               |
| showModal | 显示对话框 |  boolean | no      | iOS | no               |
| kSecUseOperationPrompt | 使用与身份验证相关的常量 |  string | no      | iOS | no               |
| kLocalizedFallbackTitle | 处理 Touch ID、Face ID 等生物识别认证属性 |  string | no      | iOS | no               |
| strings | Android 端用于存储提示信息 |  object            | no      | Android | no               |


## 5. 遗留问题


## 6. 其他
由于iOS用的Keychain系统，kSecAccessControl、 kSecAttrAccessible、 kSecAttrSynchronizable、keychainService、showModal、kSecUseOperationPrompt、kLocalizedFallbackTitle 这些属性是该系统独有，strings里面的header、description、hint、success、notRecognized、cancel、cancelled、这些是Android的Keystore系统所需要的，所以这里的属性HarmonyOS不能统一支持

## 7. 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/mCodex/react-native-sensitive-info) ，请自由地享受和参与开源。

