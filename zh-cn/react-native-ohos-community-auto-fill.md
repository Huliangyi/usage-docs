> 模板版本：v0.4.0
<p align="center">
  <h1 align="center"> <code>@react-native-ohos/auto-fill</code> </h1>
</p>
<p align="center">
    <img src="https://img.shields.io/badge/platforms-%20harmony%20-lightgrey.svg" alt="Supported platforms" />
    <a href="https://github.com/react-native-oh-library/auto-fill/blob/sig/LICENSE">
        <img src="https://img.shields.io/badge/license-Apache%202.0-green.svg" alt="License" />
    </a>
</p>

auto-fill 基于 HarmonyOS [autoFillManager](https://developer.huawei.com/consumer/cn/doc/harmonyos-references-V5/js-apis-app-ability-autofillmanager-V5) 模块，提供将表单输入数据保存到历史表单输入中，以供下次自动填充的功能，仅支持 ohos 平台。

> [!TIP] [Github 地址](https://github.com/react-native-oh-library/auto-fill)

该第三方库的仓库已迁移至 Gitcode，且支持直接从 npm 下载，新的包名为：`@react-native-ohos/auto-fill` 版本所属关系如下：

| 三方库名称 | 三方库版本 | 发布信息 | 支持RN版本 | Autolink | 编译API版本 | 社区基线版本 | npm地址 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| @react-native-ohos/auto-fill | ~1.2.0 | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_auto-fill/releases) | 0.82.* | 是 | API12+ | 无 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/auto-fill) |
| @react-native-ohos/auto-fill | ~1.1.0 | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_auto-fill/releases) | 0.77.* | 否 | API12+ | 无 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/auto-fill) |
| @react-native-ohos/auto-fill | ~1.0.2 | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_auto-fill/releases) | 0.72.* | 是 | API12+ | 无 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/auto-fill) |
| @react-native-ohos-community/auto-fill | <=1.0.1@deprecated | [Github Releases(deprecated)](https://github.com/react-native-oh-library/auto-fill/releases) | 0.72.* | 否 | API12+ | 无 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos-community/auto-fill) |

## 1. 安装与使用

### 1.1 前提条件

1. **申请接入智能填充服务** 。当前智能填充处于 Beta 阶段，您可通过发送邮件的方式进行申请接入。邮件模板可参考 [智能填充概述-申请接入智能填充服务](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides-V5/scenario-fusion-introduction-to-smart-fill-V5#section1167564853816)
2. 设备智能填充开关必须处于打开状态，请前往“设置 > 隐私和安全 > 智能填充”打开。  
3. 设备已连接互联网。
4. 设备需要登录华为账号。
5. 业务侧需要给 `TextInput` 组件传入 [`textContentType`](https://reactnative.cn/docs/textinput#textcontenttype) 属性。

对于未发布到npm的旧版本，请参考[安装指南](/tgz-usage.md)安装tgz包。

进入到工程目录并输入以下命令：

<!-- tabs:start -->

#### **npm**

```bash
npm install @react-native-ohos/auto-fill
```

#### **yarn**

```bash
yarn add @react-native-ohos/auto-fill
```

<!-- tabs:end -->

### 1.2 使用说明

#### 基本用法

```tsx
import React, { useState } from 'react';
import { View, TextInput, Button, StyleSheet } from 'react-native';
import AutoFill from '@react-native-ohos/auto-fill';

const MyFormComponent = () => {
  const [fullName, setFullName] = useState('');
  const [phoneNumber, setPhoneNumber] = useState('');

  const handleSubmit = () => {
    AutoFill.autoSave(
      () => {
        console.log('AutoFillTurboModule success in js is been called');
      },
      () => {
        console.log('AutoFillTurboModule failed in js is been called');
      }
    );
  };

  return (
    <View style={styles.container}>
      <TextInput
        style={styles.input}
        placeholder="Full Name"
        value={fullName}
        onChangeText={setFullName}
        autoCapitalize="words"
        textContentType="name"
      />
      <TextInput
        style={styles.input}
        placeholder="Phone Number"
        value={phoneNumber}
        onChangeText={setPhoneNumber}
        keyboardType="phone-pad"
        textContentType="telephoneNumber"
      />

      <Button title="Submit" onPress={handleSubmit} />
    </View>
  );
};

export default MyFormComponent;
```

初次调用 `AutoFill.autoSave` 将弹出“保存至历史表单输入”半模态窗。

- 点击 “保存信息” 按钮之后，智能填充开关会打开并将表单输入数据保存到历史表单输入中。
- 点击 “忽略” 按钮后，该设备 24 小时之内不会再次询问。该设备累计忽略 5 次后，半模态中将显示“忽略后不再询问”勾选框，勾选之后点击“忽略”按钮，后续将不再询问。

#### 常见使用场景

- 联系人信息填充: 适用于如购票信息、收货信息等联系人数据相关表单
- 账号密码填充：适用于如登录界面相关表单
- 页面跳转时表单自动填充
- 示例代码可查看 [ContactsComponent.tsx](https://gitcode.com/openharmony-sig/rntpc_auto-fill/blob/br_rnoh0.72/tester/App.tsx)

> 具体密码保存与填充规则请参考：[密码自动填充服务](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides-V5/passwordvault-V5)

#### ContentType 对应关系

React-Native 侧 TextInput 组件接收的 [textContentType](https://reactnative.cn/docs/textinput#textcontenttype) 类型与 HarmonyOS 中 [ContentType](https://developer.huawei.com/consumer/cn/doc/harmonyos-references-V5/ts-basic-components-textinput-V5#contenttype12%E6%9E%9A%E4%B8%BE%E8%AF%B4%E6%98%8E) 类型映射关系如下，可供参考。

```js
// key 值为 RN 侧 textContentType 值,
// value 值为 HarmonyOS 侧 ContentType 值

//说明:
// 1、textContentType配置项name和（familyName，givenName）不能同时在同一个表单中使用（在护照信息场景中可以同时使用）。
// 2、nickName、organization（API 18+）、taxId（API 18+）不能保存，可以智能填充，前提是登陆的华为账号需要实名制，并且设置昵称、公司名称、公司税号
// 3、licensePlate使用的前提是登陆的华为账号需要实名制，并且要先在智能填充的历史表单中添加一条华为账号本人的数据（姓名+邮箱，姓名为实名制中的真实姓名）
// 4、以下字段从 API 18 开始支持，低于 API 18 的设备上保存或填充可能无效：passportNumber（护照号）、validity（护照有效期）、issueAt（签发地）、organization（公司名称）、taxId（公司税号）、licensePlate（车牌号）。
{
    "countryName": COUNTRY_ADDRESS, // 国家
    "fullStreetAddress": FULL_STREET_ADDRESS, // 详细地址
    "telephoneNumber": PHONE_NUMBER, // 手机号码
    "username": USER_NAME, // 用户名
    "password": PASSWORD, // 密码
    "emailAddress": EMAIL_ADDRESS, // 邮箱地址
    "name": PERSON_FULL_NAME, // 姓名
    "idCardNumber":ID_CARD_NUMBER,//身份证号
    "familyName":PERSON_LAST_NAME,//姓氏
    "givenName":PERSON_FIRST_NAME,//名字
    "passportNumber":PASSPORT_NUMBER,//护照号，API 18+
    "validity":VALIDITY,//有效期至，API 18+
    "issueAt":ISSUE_AT,//签发地，API 18+
    "nickName":NICKNAME,//昵称
    "formatAddress":FORMAT_ADDRESS,//全量地址
    "detailInfoWithoutStreet":DETAIL_INFO_WITHOUT_STREET,//详细地址
    "licensePlate":LICENSE_PLATE,//车牌号，API 18+
    "organization":ORGANIZATION,//公司名称，API 18+
    "taxId":TAX_ID,//公司税号，API 18+
}
```

## 2. Link

|                                      | 是否支持autolink | RN框架版本 |
|--------------------------------------|-----------------|------------|
| ~1.2.0                               |  Yes             |  0.82     |
| ~1.1.0                               |  No              |  0.77     |
| ~1.0.2                               |  Yes             |  0.72     |
| <=1.0.1@deprecated                   |  No              |  0.72     |

使用AutoLink的工程需要根据该文档配置，Autolink框架指导文档：https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

如您使用的版本支持 Autolink，并且工程已接入 Autolink，可跳过ManualLink配置。

<details>
  <summary>ManualLink: 此步骤为手动配置原生依赖项的指导</summary>

首先需要使用 DevEco Studio 打开项目里的 HarmonyOS 工程 `harmony`。

### 2.1. Overrides RN SDK

在 harmony 工程根目录的 `oh-package.json5` 添加 overrides 字段。

```json
{
  "overrides": {
    "@rnoh/react-native-openharmony": "./react_native_openharmony"
  }
}
```

### 2.2. 引入原生端代码

目前有两种方法：

（1）通过 har 包引入（在 IDE 完善相关功能后该方法会被遗弃，目前首选此方法）；

（2）直接链接源码。

方法 一：通过 har 包引入（推荐）

> [!TIP] har 包位于三方库安装路径的 `harmony` 文件夹下。

打开 `entry/oh-package.json5`，添加以下依赖
```json
"dependencies": {
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony",
    "@react-native-ohos/auto-fill": "file:../../node_modules/@react-native-ohos/auto-fill/harmony/auto_fill.har"
  }
```

点击右上角的 `sync` 按钮

或者在终端执行：

```bash
cd entry
ohpm install
```

方法 二：直接链接源码

如需使用直接链接源码，请参考[直接链接源码](https://gitcode.com/OpenHarmony-RN/usage-docs/blob/master/zh-cn/link-source-code.md)说明

### 2.3. 配置 CMakeLists 和引入 AutoFillPackage

> 若使用的是 <=1.0.1 版本，请跳过本章。

打开 `entry/src/main/cpp/CMakeLists.txt`，添加：

```diff
project(rnapp)
cmake_minimum_required(VERSION 3.4.1)
set(CMAKE_SKIP_BUILD_RPATH TRUE)
...
+ set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")
set(RNOH_CPP_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../../../../../../react-native-harmony/harmony/cpp")
set(LOG_VERBOSITY_LEVEL 1)

# RNOH_BEGIN: manual_package_linking_1
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/auto-fill/src/main/cpp" ./auto_fill)
# RNOH_END: manual_package_linking_1

add_library(rnoh_app SHARED
    ${GENERATED_CPP_FILES}
    "./PackageProvider.cpp"
    "${RNOH_CPP_DIR}/RNOHAppNapiBridge.cpp"
)

# RNOH_BEGIN: manual_package_linking_2
+ target_link_libraries(rnoh_app PUBLIC auto_fill)
# RNOH_END: manual_package_linking_2
```

打开 `entry/src/main/cpp/PackageProvider.cpp`，添加：

```diff
#include "RNOH/PackageProvider.h"
+ #include "AutoFillPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(
    Package::Context ctx) {
  return {
+       std::make_shared<AutoFillPackage>(ctx),
  };
}
```

### 2.4. 在 ArkTS 侧引入 AutoFillPackage

打开 `entry/src/main/ets/RNPackagesFactory.ts`，添加：

```diff
  ...
+ import { AutoFillPackage } from '@react-native-ohos/auto-fill/ts'

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
+   new AutoFillPackage(ctx),
  ];
}
```

### 2.5. 运行

点击右上角的 `sync` 按钮

或者在终端执行：

```bash
cd entry
ohpm install
```

然后编译、运行即可。

</details>

## 3. 约束与限制

### 3.1. 兼容性

要使用此库，需要使用正确的 React-Native 和 RNOH 版本。另外，还需要使用配套的 DevEco Studio 和 手机 ROM。

在以下版本验证通过：

1. RNOH: 0.72.96; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
2. RNOH: 0.72.33; SDK: HarmonyOS NEXT B1; IDE: DevEco Studio: 5.0.3.900; ROM: Next.0.0.71;
3. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
4. RNOH: 0.82.7; SDK: HarmonyOS-6.0.2.130 (API Version 22 Release); IDE: DevEco Studio 6.0.2.642; ROM: 6.0.0.328;


## 4. API

auto-fill 仅暴露一个 autoSave 接口，用于保存当前表单信息

| API                              | 说明             |                       入参                       | 返回值 |
| :------------------------------- | ---------------- | :----------------------------------------------: | :----: |
| autoSave(onSuccess?, onFailure?) | 保存当前表单信息 | (onSuccess?: () => void, onFailure?: () => void) |  void  |

> autoSave 方法在 native 侧限制 2s 内只能调用一次，多次调用将触发 onFailure 回调，并输出 `autoSave called too frequently, please wait for 2 seconds.`


## 5. 遗留问题

暂无

## 6. 其他

暂无

## 7. 开源协议

本项目基于 [Apache License 2.0](https://github.com/react-native-oh-library/auto-fill/blob/sig/LICENSE) ，请自由地享受和参与开源。
