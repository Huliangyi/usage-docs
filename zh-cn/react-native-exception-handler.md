> 模板版本：v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-exception-handler</code> </h1>
</p>
<p align="center">
    <a href="https://github.com/a7ul/react-native-exception-handler">
        <img src="https://img.shields.io/badge/platforms-android%20|%20ios%20|%20harmony%20-lightgrey.svg" alt="Supported platforms" />
    </a>
    <a href="https://github.com/a7ul/react-native-exception-handler/blob/master/LICENSE">
        <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License" />
    </a>
</p>

本项目基于 [原库react-native-exception-handler](https://github.com/a7ul/react-native-exception-handler) 开发。

该第三方库的仓库已迁移至 Gitcode，且支持直接从 npm 下载，新的包名为：@react-native-ohos/react-native-exception-handler  版本所属关系如下：


|三方库名称| 三方库版本 | 发布信息 | 支持RN版本 |Autolink|编译API版本|社区基线版本|npm地址|
|-------|-------|-----| ---------- |---------- |---------- |---------- |---------- |
|@react-native-ohos/react-native-exception-handler| ~2.12.0 | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-exception-handler/releases) | 0.82       |是|API12+|2.10.10 |[Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-exception-handler)|
|@react-native-ohos/react-native-exception-handler| ~2.11.0 | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-exception-handler/releases) | 0.77       |否|API12+|2.10.10 |[Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-exception-handler)|
|@react-native-ohos/react-native-exception-handler| ~2.10.11 | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-exception-handler/releases) | 0.72       |是|API12+|2.10.10 |[Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-exception-handler)|
|@react-native-oh-tpl/react-native-exception-handler| <=2.10.10-0.1.7@deprecated | [ Github Releases(deprecated)](https://github.com/react-native-oh-library/react-native-exception-handler/releases) | 0.72       | 否|API12+| 2.10.10 |[Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-exception-handler)|

## 1. 安装与使用

进入到工程目录并输入以下命令：

#### **npm**

```bash
npm install @react-native-ohos/react-native-exception-handler
```

#### **yarn**

```bash
yarn add @react-native-ohos/react-native-exception-handler
```

下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名不变。

To catch <b>JS_Exceptions</b>

```typescript
import { View, Button } from "react-native";
import { setJSExceptionHandler, getJSExceptionHandler } from "react-native-exception-handler";

export const ReactNativeExceptionHandler = () => {

    const exceptionhandler = (error, isFatal) => {
        // your error handler function
    };

    const setJSExceptionHandlerClick = () => {
        setJSExceptionHandler(exceptionhandler, true);
    }

    const getJSExceptionHandlerClick = () => {
        // getJSExceptionHandler gives the currently set JS exception handler
        const currentHandler = getJSExceptionHandler();
    }

    return (
        <View style={{ flexDirection: "column", justifyContent: "space-between" }}>
            <Button
                title="setJSExceptionHandler"
                onPress={setJSExceptionHandlerClick}
            />
            <Button
                title="getJSExceptionHandler"
                onPress={getJSExceptionHandlerClick}
            />
        </View>
    );
};
```

To catch <b>Native_Exceptions</b>

```typescript
import { View, Button } from "react-native";
import { setNativeExceptionHandler } from "react-native-exception-handler";

export const ReactNativeExceptionHandler = () => {

    const exceptionhandler = (exceptionString) => {
        // your exception handler code here
    };

    const setNativeExceptionHandlerClick = () => {
        setNativeExceptionHandler(
            exceptionhandler,
            forceAppQuit,
            executeDefaultHandler
        );
        // - exceptionhandler is the exception handler function
        // - forceAppQuit is an optional ANDROID specific parameter that defines
        //    if the app should be force quit on error.  default value is true.
        //    To see usecase check the common issues section.
        // - executeDefaultHandler is an optional boolean (both IOS, ANDROID)
        //    It executes previous exception handlers if set by some other module.
        //    It will come handy when you use any other crash analytics module along with this one
        //    Default value is set to false. Set to true if you are using other analytics modules.
    }

    return (
        <View style={{ flexDirection: "column", justifyContent: "space-between" }}>
            <Button
                title="setNativeExceptionHandler"
                onPress={setNativeExceptionHandlerClick}
            />
        </View>
    );
};
```

## 2. Link

|                                      | 是否支持autolink | RN框架版本 |
|--------------------------------------|------------------|-----------|
| ~2.12.0                        |  Yes           |  0.82   |
| ~2.11.0                              |  No              |  0.77     |
| ~2.10.11                             |  Yes             |  0.72     |
| <=2.10.10-0.1.7@deprecated           |  No              |  0.72     |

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

    "@react-native-ohos/react-native-exception-handler": "file:../../node_modules/@react-native-ohos/react-native-exception-handler/harmony/exception_handler.har",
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

### 2.3. 配置 CMakeLists 和引入 ExceptionHandlerPackage

> 若使用的是 <=2.10.10-0.1.7 版本，请跳过本章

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
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-exception-handler/src/main/cpp" ./exception-handler)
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
+ target_link_libraries(rnoh_app PUBLIC rnoh_exception_handler)
# RNOH_END: manual_package_linking_2
```

打开 `entry/src/main/cpp/PackageProvider.cpp`，添加：

```diff
#include "RNOH/PackageProvider.h"
#include "SamplePackage.h"
+ #include "ExceptionHandlerPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
      std::make_shared<SamplePackage>(ctx),
+     std::make_shared<ExceptionHandlerPackage>(ctx)
    };
}
```

### 2.4. 在 ArkTs 侧引入 ExceptionHandlerPackage

打开 `entry/src/main/ets/RNPackagesFactory.ts`，添加：

```diff
    ...
+   import {ExceptionHandlerPackage} from '@react-native-ohos/react-native-exception-handler/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
    new SamplePackage(ctx),
+   new ExceptionHandlerPackage(ctx)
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
4. RNOH: 0.82.7; SDK: HarmonyOS 6.0.1 Release SDK; IDE: DevEco Studio 6.0.1.260; ROM: 6.0.0.130 SP15;

## 4. 静态方法

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

| Name                    | Description          | Type     | Required | Platform | HarmonyOS Support |
| ----------------------- | -------------------- | -------- | -------- | -------- | ----------------- |
| `setJSExceptionHandler` | 设置 JS 异常处理方法 | function | no       | Android, iOS      | yes               |
| `getJSExceptionHandler` | 获取 JS 异常处理方法 | function | no       | Android, iOS      | yes               |

## 5. API

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

| Name                        | Description              | Type     | Required | Platform | HarmonyOS Support |
| --------------------------- | ------------------------ | -------- | -------- | -------- | ----------------- |
| `setNativeExceptionHandler` | 设置 native 异常处理方法 | function | no       | Android, iOS      | yes               |

## 6. 遗留问题

## 7. 其他

## 8. 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/a7ul/react-native-exception-handler/blob/master/LICENSE) ，请自由地享受和参与开源。
