> Template version: v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-touch-id</code> </h1>
</p>

本项目基于 [react-native-touch-id](https://github.com/naoufal/react-native-touch-id) 开发。

该第三方库的仓库已迁移至 Gitcode，且支持直接从 npm 下载，新的包名为：`@react-native-ohos/react-native-touch-id` 版本所属关系如下：
| 三方库名称    | 三方库版本    | 发布信息     | 支持RN版本    | Autolink     | 编译API版本     | 社区基线版本    | npm地址                |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-touch-id |   ~ 4.6.0     | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-touch-id/releases) | 0.82.* | 是 | API12+ | 4.4.1 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-touch-id) |
| @react-native-ohos/react-native-touch-id |   ~ 4.5.0     | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-touch-id/releases) | 0.77.* | 否 | API12+ | 4.4.1 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-touch-id) |
| @react-native-ohos/react-native-touch-id |   ~ 4.4.2     | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-touch-id/releases) | 0.72.* | 是 | API12+ | 4.4.1 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-touch-id) |
| @react-native-oh-tpl/react-native-touch-id | <= 4.4.1-0.0.3@deprecated     | [Github Releases(deprecated)](https://github.com/react-native-oh-library/react-native-touch-id/releases) | 0.72.* | 否 | API12+ | 4.4.1 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-touch-id) |


## 1. 安装与使用

进入到工程目录并输入以下命令：

<!-- tabs:start -->

#### **npm**

```bash
npm install @react-native-ohos/react-native-touch-id
```

如果在编译时报错为需引入源库，可以运行如下指令

```bash
npm install --force
```
#### **yarn**

```bash
yarn add @react-native-ohos/react-native-touch-id
```

<!-- tabs:end -->

下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名不变。

```js
import React, { Component, useState } from 'react';
import { Alert, View, Button, Text } from 'react-native';
import TouchID from 'react-native-touch-id';

const App = () => {
  const [result, setResult] = useState<string>('')
  return (
     <View>
      <Text style={{ height: 40, backgroundColor: 'white', textAlign: 'center' }}>{result}</Text>
      <Button title='验证是否有指纹权限'
        onPress={() => {
          TouchID.isSupported({ unifiedErrors: false }).then((res: any) => {
            setResult(res)
          }).catch((err: any) => {
            setResult(err.message)
          })
        }}
      ></Button>
      <Button title='校验指纹'
        onPress={() => {
          TouchID.authenticate().then((res: boolean) => {
            setResult('认证成功')
          }).catch((err: any) => {
            setResult(err.message)
          })
        }}
      ></Button>
      <Button title='验证是否有人脸权限'
        onPress={() => {
          TouchID.isSupported({ unifiedErrors: false, useFaceID: true }).then((res: any) => {
            setResult(res);
          }).catch((err: any) => {
            setResult(err.message);
          });
        }}
      ></Button>
      <Button title='校验人脸'
        onPress={() => {
          TouchID.authenticate(undefined, { useFaceID: true }).then(() => {
            setResult('认证成功');
          }).catch((err: any) => {
            setResult(err.message);
          });
        }}
      ></Button>
    </View>
  )
};

export default App;

```
## 2. Link

|                           | 是否支持autolink | RN框架版本 |
|---------------------------|-----------------|--------|
| ~4.6.0                    |  Yes              | 0.82   |
| ~4.5.0                    |  No              | 0.77   |
| ~4.4.2                    |  Yes             | 0.72   |
| <= 4.4.1-0.0.3@deprecated |  No              | 0.72   |

使用AutoLink的工程需要根据该文档配置，Autolink框架指导文档：https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

如您使用的版本支持 Autolink，并且工程已接入 Autolink，可跳过ManualLink配置。
<details>
  <summary>ManualLink: 此步骤为手动配置原生依赖项的指导</summary>

首先需要使用 DevEco Studio 打开项目里的 HarmonyOS 工程 `harmony`。

### 2.1.在工程根目录的 `oh-package.json5` 添加 overrides字段

```json
{
  ...
  "overrides": {
    "@rnoh/react-native-openharmony" : "./react_native_openharmony"
  }
}
```

### 2.2.引入原生端代码

目前有两种方法：

1. 通过 har 包引入（在 IDE 完善相关功能后该方法会被遗弃，目前首选此方法）；
2. 直接链接源码。

方法一：通过 har 包引入（推荐）

> [!TIP] har 包位于三方库安装路径的 `harmony` 文件夹下。

打开 `entry/oh-package.json5`，添加以下依赖

```json
"dependencies": {
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony",
    "@react-native-ohos/react-native-touch-id": "file:../../node_modules/@react-native-ohos/react-native-touch-id/harmony/touch_id.har"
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


### 2.3.配置 CMakeLists 和引入 TouchIdPackage

> 若使用的是 <= 4.4.1-0.0.3 版本，请跳过本章。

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
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-touch-id/src/main/cpp" ./touch_id)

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
+ target_link_libraries(rnoh_app PUBLIC rnoh_touch_id)
# RNOH_END: manual_package_linking_2
```

打开 `entry/src/main/cpp/PackageProvider.cpp`，添加：

```diff
#include "RNOH/PackageProvider.h"
#include "generated/RNOHGeneratedPackage.h"
#include "SamplePackage.h"
+ #include "TouchIdPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
      std::make_shared<RNOHGeneratedPackage>(ctx),
      std::make_shared<SamplePackage>(ctx),
+     std::make_shared<TouchIdPackage>(ctx)
    };
}
```

### 2.4.在 ArkTs 侧引入 TouchIdPackage

打开 `entry/src/main/ets/RNPackagesFactory.ts`，添加：

```diff
  ...
+ import { TouchIdPackage } from "@react-native-ohos/react-native-touch-id/ts";

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
    new SamplePackage(ctx),
+   new TouchIdPackage(ctx)
  ];
}
```
</details>

###  2.5. 运行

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
4. RNOH: 0.82.1; SDK: HarmonyOS 6.0.1 Release SDK; IDE: DevEco Studio 6.0.1 Release; ROM:6.0.0.120;

### 3.2. 编译运行API要求
> [!TIP] 当前三方库所有版本均已实现版本隔离，支持在 `API12+` 工程编译，及 `API12+` ROM运行。

> [!TIP] 以下功能依赖特定版本的API，使用 `低于指定API版本的工程编译` 或 `低于指定API版本的ROM运行` 均可能导致部分功能受限。
1. v4.5.0(0.77)， v4.6.2(0.82) 版本开始使用 [UserAuthInstance.on('authTip')](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-useriam-userauth#onauthtip20)接口来返回认证中间结果。例如：
   tipCode = 1表示Authentication failed对应12500001，tipCode = 7表示 authenticator locked对应 12500009
   此API需要在支持`API12+`的工程编译，并在支持`API20+`的ROM上运行，方可生效。

### 3.3. 权限要求

（填入相关权限配置）

Add the following permissions to their respective files:

In your `module.json5`

```
 "requestPermissions": [
      {
        "name": "ohos.permission.ACCESS_BIOMETRIC"
      }
    ]
```

## 4. API

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

| Name | Description | Type | Required | Platform | HarmonyOS Support  |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| isSupported  | 是否支持 Touch ID | function  | yes | ios/andriod      | yes |
| authenticate  | 验证 Touch ID | function  | yes | ios/andriod      | yes |

## API 参数介绍
### authenticate(reason?: string, config?: AuthenticateConfig);
* **reason**: 提供请求身份验证的明确原因的字符串
* **config**: 用于更详细对话框设置的配置对象
  * **AuthenticateConfig**:
	| Name | Description | Type | Required | Platform | HarmonyOS Support  |
	| ---- | ----------- | ---- | -------- | -------- | ------------------ |
	| title  | **仅Android** - 确认对话框的标题 | string  | no | ios/andriod      | yes |
	| imageColor  | **仅Android** - 指纹图像的颜色 | string  | no | ios/andriod      | no |
	| imageErrorColor  | **仅Android** - 尝试失败后指纹图像的颜色 | string  | no | ios/andriod      | no |
	| sensorDescription  | **仅Android** - 指纹图像旁边显示的文字 | string  | no | ios/andriod      | no |
	| sensorErrorDescription  | **仅Android** - 尝试失败后指纹图像旁边显示的文字 | string  | no | ios/andriod      | no |
	| cancelText  | **仅Android** - 取消按钮文字 | string  | no | ios/andriod      | yes |
	| fallbackLabel  | **仅iOS** - 默认显示"显示密码"标签。如果设置为空字符串，标签将不可见 | string  | no | ios/andriod      | no |
	| passcodeFallback  | **仅iOS** - 默认设置为false。如果设置为true，将允许使用键盘密码 | boolean  | no | ios/andriod      | no |
    | unifiedErrors  | 返回统一的错误信息 | boolean  | no | ios/andriod      | no |
    | useFaceID | 是否使用人脸识别。默认设置为false，表示使用指纹识别，如果设置为true，表示使用人脸识别。 |boolean| no | no      | yes |
### isSupported(config?: IsSupportedConfig): `Promise<BiometryType>`;
* **config** - 返回一个`Promise`，如果TouchID不支持则会拒绝。在iOS上会解析为一个`biometryType`字符串，值为`FaceID`或`TouchID`
 * **IsSupportedConfig**:
 	| Name | Description | Type | Required | Platform | HarmonyOS Support  |
	| ---- | ----------- | ---- | -------- | -------- | ------------------ |
    | unifiedErrors| 返回统一的错误信息 |boolean| no | ios/andriod      | yes |
    | useFaceID | 是否使用人脸识别。默认设置为false，表示使用指纹识别，如果设置为true，表示使用人脸识别。 |boolean| no | no      | yes |
## 5. 属性

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

### Errors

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
| 12500013  | Indicates that current authentication failed because of PIN expired   | string | no | harmonry  | no |

## 6. 遗留问题

- [ ] config参数部分支持.[issue#13](https://github.com/react-native-oh-library/react-native-touch-id/issues/13)
- [ ] error部分触发。[issue#12](https://gitcode.com/openharmony-sig/rntpc_react-native-touch-id/issues/12)

## 7. 其他

- ios/android不支持`useFaceID`参数，该参数仅用于鸿蒙平台，用于控制是否使用人脸识别功能。

## 8. 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/naoufal/react-native-touch-id?tab=readme-ov-file#license) ，请自由地享受和参与开源。
