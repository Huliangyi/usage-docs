> 模板版本：v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-haptic-feedback</code> </h1>
</p>

本项目基于 [react-native-haptic-feedback](https://github.com/mkuczera/react-native-haptic-feedback) 开发。

该第三方库的仓库已迁移至 Gitcode，且支持直接从 npm 下载，新的包名为：@react-native-ohos/react-native-haptic-feedback。 版本所属关系如下：

| 三方库名称    | 三方库版本    | 发布信息     | 支持RN版本    | Autolink     | 编译API版本     | 社区基线版本    | npm地址                |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-haptic-feedback | ~ 2.4.0    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-haptic-feedback/releases) | 0.82.* | 是 | API12+ | 2.3.3 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-haptic-feedback) | 
| @react-native-ohos/react-native-haptic-feedback | ~ 2.3.4    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-haptic-feedback/releases) | 0.77.* | 否 | API12+ | 2.3.3 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-haptic-feedback) | 
| @react-native-ohos/react-native-haptic-feedback | ~ 2.2.2    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-haptic-feedback/releases) | 0.72.* | 是 | API12+ | 2.2.0 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-haptic-feedback) | 
| @react-native-oh-tpl/react-native-haptic-feedback | <=2.2.1@deprecated | [Github Releases(deprecated)](https://github.com/react-native-oh-library/react-native-haptic-feedback/releases) | 0.72.* | 否 | API12+ | 2.2.0 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-haptic-feedback) | 

## 1. 安装与使用

进入到工程目录并输入以下命令：

#### **npm**

```bash
npm install @react-native-ohos/react-native-haptic-feedback
```

#### **yarn**

```bash
yarn add @react-native-ohos/react-native-haptic-feedback
```

下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名不变。

```js
import React from "react"
import { SafeAreaView, ScrollView, Button } from "react-native"
import ReactNativeHapticFeedback from "react-native-haptic-feedback"
const options = {
  enableVibrateFallback: false,
  ignoreAndroidSystemSettings: false,
}

const methods: Array<
  | "impactLight"
  | "impactMedium"
  | "impactHeavy"
  | "notificationSuccess"
  | "notificationWarning"
  | "notificationError"
  | "rigid"
  | "soft"
  | "selection"
  | "clockTick"
  | "contextClick"
  | "keyboardPress"
  | "keyboardRelease"
  | "keyboardTap"
  | "longPress"
  | "textHandleMove"
  | "virtualKey"
  | "virtualKeyRelease"
  | "effectClick"
  | "effectDoubleClick"
  | "effectHeavyClick"
  | "effectTick"
> = [
  "impactLight",
  "impactMedium",
  "impactHeavy",
  "notificationSuccess",
  "notificationWarning",
  "notificationError",
  "rigid",
  "soft",
  "selection",
  "clockTick",
  "contextClick",
  "keyboardPress",
  "keyboardRelease",
  "keyboardTap",
  "longPress",
  "textHandleMove",
  "virtualKey",
  "virtualKeyRelease",
  "effectClick",
  "effectDoubleClick",
  "effectHeavyClick",
  "effectTick",
]

export const HapticFeedbackExample = () => {
  return (
    <SafeAreaView>
      <ScrollView>
        {methods.map((item) => {
          return (
            <Button
              title={item}
              onPress={() => ReactNativeHapticFeedback.trigger(item, options)}
              key={item}
            ></Button>
          )
        })}
      </ScrollView>
    </SafeAreaView>
  )
}

export default HapticFeedbackExample;
```

## 使用 Codegen

本库已经适配了 `Codegen` ，在使用前需要主动执行生成三方库桥接代码，详细请参考[ Codegen 使用文档](/codegen.md)。

## 2. Link

|                     | 是否支持autolink | RN框架版本 |
|---------------------|-----------------|------------|
| ~2.4.0              |  Yes             |  0.82     |
| ~2.3.4              |  No              |  0.77     |
| ~2.2.2              |  Yes             |  0.72     |
| <= 2.2.1@deprecated |  No              |  0.72     |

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
    "@rnoh/react-native-openharmony" : "file:./react_native_openharmony"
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
    "@react-native-ohos/react-native-haptic-feedback": "file:../../node_modules/@react-native-ohos/react-native-haptic-feedback/harmony/haptic_feedback.har"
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

### 2.3. 配置 CMakeLists 和引入 RNHapticFeedbackPackage

> 若使用的是 <= 2.2.1 版本，请跳过本章。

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
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-haptic-feedback/src/main/cpp" ./haptic-feedback)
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
+ target_link_libraries(rnoh_app PUBLIC rnoh_haptic_feedback)
# RNOH_END: manual_package_linking_2
```

打开 `entry/src/main/cpp/PackageProvider.cpp`，添加：

```diff
#include "RNOH/PackageProvider.h"
#include "generated/RNOHGeneratedPackage.h"
#include "SamplePackage.h"
+ #include "RNHapticFeedbackPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
        std::make_shared<RNOHGeneratedPackage>(ctx),
        std::make_shared<SamplePackage>(ctx),
+       std::make_shared<RNHapticFeedbackPackage>(ctx),
    };
}
```

### 2.4. 在 ArkTs 侧引入 RNHapticFeedbackPackage

打开 `entry/src/main/ets/RNPackagesFactory.ts`，添加：

```diff
...
+  import { RNHapticFeedbackPackage } from '@react-native-ohos/react-native-haptic-feedback/ts'

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
    new SamplePackage(ctx),
+   new RNHapticFeedbackPackage(ctx)
  ]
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

### 3.1. 兼容性

要使用此库，需要使用正确的 React-Native 和 RNOH 版本。另外，还需要使用配套的 DevEco Studio 和 手机 ROM。

在以下版本验证通过：

1. RNOH: 0.72.96; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
2. RNOH: 0.72.33; SDK: HarmonyOS NEXT B1; IDE: DevEco Studio: 5.0.3.900; ROM: Next.0.0.71;
3. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
4. RNOH: 0.82.22; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.878; ROM: 6.0.0.130;

### 权限要求

#### 在 entry 目录下的module.json5中添加权限

在 entry/src/main/module.json5补上配置
```js
"requestPermissions": [ { "name": "ohos.permission.VIBRATE" }, ]
```

## 4. 静态方法

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该方法；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

### 4.1. 可用方法

`trigger(method, options)`
Use this method to trigger haptic feedback

| Name                                  | Description                                                  | Type                             | Required | Platform    | HarmonyOS Support |
| ------------------------------------- | ------------------------------------------------------------ | -------------------------------- | -------- | ----------- | ----------------- |
| `method`                              | 指定触觉反馈的类型。请查看下方提供的可用方法列表。. | keyof typeof HapticFeedbackTypes | yes      | iOS/Android | yes               |
| `options.enableVibrateFallback`       | 仅适用于 iOS 系统。如果触觉反馈不可用（iOS 版本小于 10 或设备型号小于 iPhone 6s），则采用默认振动方式（持续 1 秒力度较大）（默认值：false）. | boolean                          | no       | iOS         | no                |
| `options.ignoreAndroidSystemSettings` | 忽略电话静音模式设置并触发触觉反馈。（默认值：false）. | boolean                          | no       | Android     | yes               |

### 4.2. 方法概述

以下是可用方法及其兼容性的概述
| Name | Description | Type |Required|Platform|HarmonyOS Support|
| ---- | :-----: | :----: |:---: |:----: |:------: |
| `impactLight` | 轻触反馈 | string |no|iOS/Android|yes|
| `impactMedium` | 中压反馈 | string |no|iOS/Android|yes|
| `impactHeavy` | 重压反馈 | string |no|iOS/Android|yes|
| `rigid` | 刚性反馈 | string |no|iOS/Android|yes|
| `soft` | 柔软反馈 | string |no|iOS/Android|yes|
| `notificationSuccess` | 成功通知反馈 | string |no|iOS/Android|yes|
| `notificationWarning` | 警告通知反馈 | string |no|iOS/Android|yes|
| `notificationError` | 错误通知反馈 | string |no|iOS/Android|yes|
| `selection` | 选择变更反馈 | string |no|iOS|yes|
| `clockTick` | 时钟滴答反馈 | string |no|Android|yes|
| `contextClick` | 上下文点击反馈 | string |no|Android|yes|
| `keyboardPress` | 按键按下反馈 | string |no|Android|yes|
| `keyboardRelease` | 按键抬起反馈 | string |no|Android|yes|
| `keyboardTap` | 按键轻点反馈 | string |no|Android|yes|
| `longPress` | 长按反馈 | string |no|Android|yes|
| `textHandleMove` | 文本光标/选择柄移动反馈 | string |no|Android|yes|
| `virtualKey` | 虚拟键按压反馈 | string |no|Android|yes|
| `virtualKeyRelease` | 虚拟键释放反馈 | string |no|Android|yes|
| `effectClick` | 单击效果反馈 | string |no|Android|yes|
| `effectDoubleClick` | 双击效果反馈 | string |no|Android|yes|
| `effectHeavyClick` | 重击效果反馈 | string |no|Android|yes|
| `effectTick` | 刻度/滴答效果反馈 | string |no|Android|yes|

## 5. 遗留问题

- [ ] 自定义振动文件配置问题: [issue#6](https://github.com/react-native-oh-library/react-native-haptic-feedback/issues/6)

## 6. 其他

## 7. 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/mkuczera/react-native-haptic-feedback/blob/master/LICENSE) ，请自由地享受和参与开源。
