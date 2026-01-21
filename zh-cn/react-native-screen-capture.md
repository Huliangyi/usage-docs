> 模板版本：v0.2.2

<p align="center">
  <h1 align="center"> <code>react-native-screen-capture</code> </h1>
</p>
<p align="center">
    <a href="https://github.com/recepkocur/react-native-screen-capture">
        <img src="https://img.shields.io/badge/platforms-android%20|%20ios%20|%20harmony%20-lightgrey.svg" alt="Supported platforms" />
    </a>
    <a href="https://github.com/recepkocur/react-native-screen-capture?tab=readme-ov-file#license">
        <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License" />
    </a>
</p>

> [!TIP] [Github 地址](https://github.com/recepkocur/react-native-screen-capture)

## 安装与使用

请到三方库的 Releases 发布地址查看配套的版本信息：

| 三方库版本                     | 发布信息                                     |Supported RN Version  |
|---------------------------|--------------------------------------------| -------------------- |
| <= 4.4.1-0.0.3@deprecated | [@react-native-oh-tpl/react-native-screen-capture Releases(deprecated)](https://github.com/react-native-oh-library/react-native-screen-capture/releases) | 0.72                 |
| 4.4.2                     | [@react-native-ohos/react-native-screen-capture Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-screen-capture/releases)               | 0.72       |
| 4.5.0                     | [@react-native-ohos/react-native-screen-capture Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-screen-capture/releases)               | 0.77       |

对于未发布到npm的旧版本，请参考[安装指南](/zh-cn/tgz-usage.md)安装tgz包。

进入到工程目录并输入以下命令：

<!-- tabs:start -->

#### **npm**

```bash
npm install @react-native-ohos/react-native-screen-capture
```

#### **yarn**

```bash
yarn add @react-native-ohos/react-native-screen-capture
```

<!-- tabs:end -->

下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名不变。

```js
import React, { Component, useState } from 'react';
import { Alert, View, Button, Text } from 'react-native';
import {disallowScreenshot,keepAwake} from 'react-native-screen-capture';

class AppDemo extends React.Component {
  state = {
    isVisible: true,
    screenOn: false, // false 表示允许截屏，true 表示禁止截屏
  };

  handleDisallowScreenshot = () => {
    // 切换状态：如果当前是 false（允许截屏），点击后变为 true（禁止截屏）
    const newState = !this.state.screenOn;
    this.setState({ screenOn: newState });
    disallowScreenshot(newState);
    console.log('Disallow Screenshot state:', newState);
  };

  handleKeepAwake = () => {
    const newState = !this.state.isVisible;
    this.setState({ isVisible: newState });
    keepAwake(newState);
    console.log('Keep Awake state:', newState);
  };

  render() {
    return (
      <View style={styles.container}>
        <Text style={styles.status}>
          防截屏状态: {this.state.screenOn ? '已禁止' : '已允许'}
        </Text>
        <Button
          title={this.state.screenOn ? "允许截屏" : "禁止截屏"}
          onPress={this.handleDisallowScreenshot}
        />
        <Text style={styles.status}>
          屏幕常亮状态: {this.state.isVisible ? '已开启' : '已关闭'}
        </Text>
        <Button
          title={this.state.isVisible ? "关闭屏幕常亮" : "开启屏幕常亮"}
          onPress={this.handleKeepAwake}
        />
        <Text style={styles.label}>岁月静好</Text>
      </View>
    )
  };
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    flexDirection: 'column',
    alignItems: 'center'
  },
  label: {
    fontSize: 30
  },
  status: {
    fontSize: 18,
    marginVertical: 10,
    color: '#333'
  }
})

export default AppDemo;

```
## 使用 Codegen

本库已经适配了 `Codegen` ，在使用前需要主动执行生成三方库桥接代码，详细请参考[ Codegen 使用文档](/zh-cn/codegen.md)。

## Link

|                                       | 是否支持autolink | RN框架版本 |
|---------------------------------------|-----------------|------------|
| ~4.5.0                                |  No              |  0.77     |
| ~4.4.2                                |  Yes             |  0.72     |
| <= 4.4.1-0.0.3@deprecated             |  No              |  0.72     |

使用AutoLink的工程需要根据该文档配置，Autolink框架指导文档：https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

如您使用的版本支持 Autolink，并且工程已接入 Autolink，可跳过ManualLink配置。
<details>
  <summary>ManualLink: 此步骤为手动配置原生依赖项的指导</summary>

首先需要使用 DevEco Studio 打开项目里的 HarmonyOS 工程 `harmony`。

### 1.在工程根目录的 `oh-package.json5` 添加 overrides字段

```json
{
  ...
  "overrides": {
    "@rnoh/react-native-openharmony": "file:react-native-openharmony-0.72.90.har"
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

```json
"dependencies": {
    "@rnoh/react-native-openharmony": "file:../react-native-openharmony-0.72.90.har",
    "@react-native-oh-tpl/react-native-safe-area-context": "file:../../node_modules/@react-native-oh-tpl/react-native-safe-area-context/harmony/safe_area.har",
    "react-native-screen-capture": "file:../screen_capture"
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


### 3.配置 CMakeLists 和引入 TouchIdPackage

> 若使用的是 <= 4.4.1-0.0.3 版本，请跳过本章。

打开 `entry/src/main/cpp/CMakeLists.txt`，添加：

```diff
project(rnapp)
cmake_minimum_required(VERSION 3.4.1)
set(CMAKE_SKIP_BUILD_RPATH TRUE)
set(RNOH_APP_DIR "${CMAKE_CURRENT_SOURCE_DIR}")
+ set(NODE_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../../../node_modules")
+ file(REAL_PATH "${NODE_MODULES}" NODE_MODULES)
set(OH_MODULE_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")
set(RNOH_CPP_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules/@rnoh/react-native-openharmony/src/main/cpp")
set(RNOH_GENERATED_DIR "${CMAKE_CURRENT_SOURCE_DIR}/generated")
file(REAL_PATH "${RNOH_CPP_DIR}" RNOH_CPP_DIR)
set(LOG_VERBOSITY_LEVEL 1)
set(CMAKE_ASM_FLAGS "-Wno-error=unused-command-line-argument -Qunused-arguments")
set(CMAKE_CXX_FLAGS "-fstack-protector-strong -Wl,-z,relro,-z,now,-z,noexecstack -s -fPIE -pie")
set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")

set(WITH_HITRACE_SYSTRACE 1) # for other CMakeLists.txt files to use
add_compile_definitions(WITH_HITRACE_SYSTRACE)

# Add include directory for screen_capture generated headers
include_directories("${CMAKE_CURRENT_SOURCE_DIR}/../../../../screen_capture/src/main/cpp/generated")

add_subdirectory("${RNOH_CPP_DIR}" ./rn)

# RNOH_BEGIN: manual_package_linking_1
add_subdirectory("${OH_MODULES}/@react-native-oh-tpl/react-native-safe-area-context/src/main/cpp" ./safe-area)
# add_subdirectory("${CMAKE_CURRENT_SOURCE_DIR}/../../../../screen_capture/src/main/cpp" ./screen-capture)
# RNOH_END: manual_package_linking_1

# Add screen_capture generated cpp files directly
set(SCREEN_CAPTURE_GENERATED_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../../../../screen_capture/src/main/cpp/generated")
file(GLOB SCREEN_CAPTURE_GENERATED_CPP "${SCREEN_CAPTURE_GENERATED_DIR}/RNOH/generated/turbo_modules/*.cpp")
message(STATUS "ScreenCapture generated cpp files: ${SCREEN_CAPTURE_GENERATED_CPP}")

file(GLOB GENERATED_CPP_FILES "${CMAKE_CURRENT_SOURCE_DIR}/generated/*.cpp") # this line is needed by codegen v1

add_library(rnoh_app SHARED
    ${GENERATED_CPP_FILES}
    ${SCREEN_CAPTURE_GENERATED_CPP}
    "./PackageProvider.cpp"
    "${RNOH_CPP_DIR}/RNOHAppNapiBridge.cpp"
)
target_link_libraries(rnoh_app PUBLIC rnoh)

# RNOH_BEGIN: manual_package_linking_2
+ target_link_libraries(rnoh_app PUBLIC rnoh_safe_area)
+ target_link_libraries(rnoh_app PUBLIC screen_capture)
# RNOH_END: manual_package_linking_2

```

### 4.在 ArkTs 侧引入 TouchIdPackage

打开 `entry/src/main/ets/RNPackagesFactory.ts`，添加：

```diff
  ...
+ import type {RNPackageContext, RNPackage} from '@rnoh/react-native-openharmony/ts';
+ import {SafeAreaViewPackage} from '@react-native-oh-tpl/react-native-safe-area-context/ts'
+ import {ScreenCapturePackage} from '../../../../screen_capture/src/main/ets/ScreenCapturePackage'

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
    + new SafeAreaViewPackage(ctx),
    + new ScreenCapturePackage(ctx),
  ];
}
```
</details>

## 运行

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

在以下版本验证通过：

1. RNOH: 0.72.96; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
2. RNOH: 0.72.33; SDK: HarmonyOS NEXT B1; IDE: DevEco Studio: 5.0.3.900; ROM: Next.0.0.71;
3. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

### 权限要求

（填入相关权限配置）

Add the following permissions to their respective files:

In your `module.json5`

```
 "requestPermissions": [
      {
        "name": "ohos.permission.PRIVACY_WINDOW"
      }
    ]
```

## API

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

| Name | Description | Type | Required | Platform | HarmonyOS Support  |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| disallowScreenshot  | 是否可以截屏 | function  | yes | ios/andriod      | yes |
| keepAwake  | 是否保持屏幕唤醒 | function  | yes | ios/andriod      | yes |

## API 参数介绍

### disallowScreenshot(newState: boolean);
* **newState**: boolean类型，切换状态的参数

### keepAwake(newState: boolean);
* **newState**: boolean类型，切换状态的参数
## 属性

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

<!-- ### Errors

| Name | Description | Type | Required | Platform | HarmonyOS Support  |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| 201  | Permission verification failed | string  | no | harmonry      | yes |
| 401  | Incorrect parameters | string  | no | harmonry      | no |
| 12500001  | Authentication failed  | string  | no | harmonry  | yes |
| 12500002  | General operation error   | string  | no | harmonry  | no |
| 12500003  | The operation is canceled   | string  | no | harmonry  | yes |
| 12500004  | The operation is time-out | string  | no | harmonry  | no |
| 12500005  | The authentication type is not supported   | string | no | harmonry  | no |
| 12500006  | The authentication trust level is not supported | string  | no | harmonry      | no |
| 12500007  | The authentication task is busy | string  | no | harmonry      | no |
| 12500009  | The authenticator is locked  | string  | no | harmonry  | yes |
| 12500010  | The type of credential has not been enrolled   | string | no | harmonry  | yes |
| 12500011  | The authentication is canceled from widget's navigation button   | string | no | harmonry  | yes |
| 12500013  | Indicates that current authentication failed because of PIN expired   | string | no | harmonry  | no | -->

<!-- ## 遗留问题

- [ ] config参数部分支持.[issue#13](https://github.com/react-native-oh-library/react-native-screen-capture/issues/13)
- [ ] error部分触发。[issue#12](https://gitcode.com/openharmony-sig/rntpc_react-native-screen-capture/issues/12) -->

<!-- ## 其他

- ios/android不支持`useFaceID`参数，该参数仅用于鸿蒙平台，用于控制是否使用人脸识别功能。 -->



## 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/recepkocur/react-native-screen-capture?tab=readme-ov-file#license) ，请自由地享受和参与开源。
