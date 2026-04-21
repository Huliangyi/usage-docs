> 模板版本：v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-snackbar</code> </h1>
</p>
<p align="center">
    <a href="https://github.com/cooperka/react-native-snackbar">
        <img src="https://img.shields.io/badge/platforms-android%20|%20ios%20|%20harmony%20-lightgrey.svg" alt="Supported platforms" />
    </a>
    <a href="https://github.com/cooperka/react-native-snackbar/blob/main/LICENSE">
        <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License" />
    </a>
</p>

本项目基于 [react-native-snackbar](https://github.com/cooperka/react-native-snackbar) 开发。

该第三方库的仓库已迁移至 Gitcode，且支持直接从 npm 下载，新的包名为：`@react-native-ohos/react-native-snackbar` 版本所属关系如下：

| 三方库名称 | 三方库版本 | 发布信息 | 支持RN版本 | Autolink | 编译API版本 | 社区基线版本 | npm地址 |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-snackbar | ~2.10.0 | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-snackbar/releases) | 0.82.* | 是 | API12+ | 2.9.0 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-snackbar) |
| @react-native-ohos/react-native-snackbar | ~2.9.1 | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-snackbar/releases) | 0.77.* | 否 | API12+ | 2.9.0 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-snackbar) |
| @react-native-ohos/react-native-snackbar | ~2.7.2 | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-snackbar/releases) | 0.72.* | 是 | API12+ | 2.7.1 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-snackbar) |
| @react-native-oh-tpl/react-native-snackbar | <= 2.7.1-0.0.2@deprecated | [Github Releases(deprecated)](https://github.com/react-native-oh-library/react-native-snackbar/releases) | 0.72.* | 否 | API12+ | 2.7.1 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-snackbar) |

## 1. 安装与使用

进入到工程目录并输入以下命令：

<!-- tabs:start -->

#### npm

```bash
npm install @react-native-ohos/react-native-snackbar
```

#### yarn

```bash
yarn add @react-native-ohos/react-native-snackbar
```

<!-- tabs:end -->

下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名不变。

```tsx
import React from "react";
import { View, StyleSheet, Button, ScrollView } from "react-native";
import Snackbar from "react-native-snackbar";

export const SnackbarTest = () => {
  return (
    <View
      style={{
        width: "100%",
        height: "100%",
        backgroundColor: "white",
        flex: 1,
      }}
    >
      <ScrollView style={styles.container}>
        <View style={styles.buttonContainer}>
          <Button
            title="点击显示组件"
            onPress={() => {
              Snackbar.show({
                text: "Hello harmony",
                marginBottom: 300,
              });
            }}
          />
        </View>
      </ScrollView>
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    width: "100%",
    backgroundColor: "#333",
    flex: 1,
  },
  Snackbar: {
    width: "100%",
    backgroundColor: "white",
  },
  buttonContainer: {
    margin: 20,
    padding: 20,
    backgroundColor: "#f5f5f5",
    borderRadius: 8,
  },
});
```

## 2. Link

|                                      | 是否支持autolink | RN框架版本 |
|--------------------------------------|-----------------|------------|
| ~2.10.0                              |  Yes             |  0.82     |
| ~2.9.1                               |  No              |  0.77     |
| ~2.7.2                               |  Yes             |  0.72     |
| <= 2.7.1-0.0.2@deprecated            |  No              |  0.72     |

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
  ...
  "overrides": {
    "@rnoh/react-native-openharmony" : "./react_native_openharmony"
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
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony",
    "@react-native-ohos/react-native-snackbar": "file:../../node_modules/@react-native-ohos/react-native-snackbar/harmony/snackbar.har"
  }
```

点击右上角的 `sync` 按钮

或者在命令行终端执行：

```bash
cd entry
ohpm install
```

方法二：直接链接源码

> [!TIP] 如需使用直接链接源码，请参考[直接链接源码说明](/link-source-code.md)

### 2.3. 在 ArkTs 侧引入 RNSnackbarPackage

打开 `entry/src/main/ets/RNPackagesFactory.ts`，添加：

```diff
...
+ import {RNSnackbarPackage} from '@react-native-ohos/react-native-snackbar/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
    new SamplePackage(ctx),
+   new RNSnackbarPackage(ctx)
  ];
}
```

### 2.4. 配置 CMakeLists 和引入 SnackbarPackage

> 若使用的是 <= 2.7.1-0.0.2 版本，请跳过本章

打开 `entry/src/main/cpp/CMakeLists.txt` ，添加：

```diff
project(rnapp)
cmake_minimum_required(VERSION 3.4.1)
set(RNOH_APP_DIR "${CMAKE_CURRENT_SOURCE_DIR}")
+set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")
set(RNOH_CPP_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../../../../../../react-native-harmony/harmony/cpp")

add_subdirectory("${RNOH_CPP_DIR}" ./rn)

# RNOH_BEGIN: add_package_subdirectories
add_subdirectory("../../../../sample_package/src/main/cpp" ./sample-package)

+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-snackbar/src/main/cpp" ./react-native-snackbar)
# RNOH_END: add_package_subdirectories

add_library(rnoh_app SHARED
    "./PackageProvider.cpp"
    "${RNOH_CPP_DIR}/RNOHAppNapiBridge.cpp"
)

target_link_libraries(rnoh_app PUBLIC rnoh)

# RNOH_BEGIN: link_packages
target_link_libraries(rnoh_app PUBLIC rnoh_sample_package)
+ target_link_libraries(rnoh_app PUBLIC rnoh_snackbar)
# RNOH_END: link_packages
```

打开 `entry/src/main/cpp/PackageProvider.cpp`，添加：

```diff
#include "RNOH/PackageProvider.h"
#include "SamplePackage.h"
+ #include "SnackbarPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
      std::make_shared<SamplePackage>(ctx),
+     std::make_shared<SnackbarPackage>(ctx)
    };
}
```

## 2.5. 运行

点击右上角的 `sync` 按钮

或者在命令行终端执行：

```bash
cd entry
ohpm install
```

然后编译、运行即可。
</details>

## 3. 约束与限制

### 3.1. 兼容性

要使用此库，需要使用正确的 React-Native 和 RNOH 版本。另外，还需要使用配套的 DevEco Studio 和 手机 ROM。

本文档内容基于以下版本验证通过：

1. RNOH: 0.72.96; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
2. RNOH: 0.72.33; SDK: HarmonyOS NEXT B1; IDE: DevEco Studio: 5.0.3.900; ROM: Next.0.0.71;
3. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
4. RNOH: 0.82.25; SDK: HarmonyOS 6.0.2 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.328;

## 4. 属性

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

### Snackbar.show(options)

| Name                               | Description                                                  | Type                       | Required | Platform    | HarmonyOS Support |
| ---------------------------------- | ------------------------------------------------------------ | -------------------------- | -------- | ----------- | ----------------- |
| `text`                             | 要显示的文本信息。                                           | `string`                   | yes      | Android iOS | yes               |
| `textAlignCenter`<sup>2.9.0+</sup> | 如果为 true，文本居中对齐。                                  | `boolean`                  | no       | Android iOS | yes               |
| `duration`                         | Snackbar 显示持续的时间。                                    | See below                  | no       | Android iOS | no                |
| `numberOfLines`                    | 在出现省略号之前允许的最大文本行数。                         | `number`                   | no       | Android iOS | no                |
| `marginBottom`                     | 距离底部的边距。                                             | `number`                   | no       | Android iOS | yes               |
| `textColor`                        | 消息文本的颜色。                                             | `string` or `style`        | no       | Android iOS | no                |
| `backgroundColor`                  | 整个 Snackbar 的背景颜色。                                   | `string` or `style`        | no       | Android iOS | no                |
| `fontFamily`                       | [仅限 Android] 来自 assets/fonts/ 的 .ttf 字体文件的基本名称。 | `string`                   | no       | Android     | no                |
| `rtl`                              | [仅限 Android, API 17+] Snackbar 是否应该从右向左渲染（需要 android:supportsRtl="true"）。 | `boolean`                  | no       | Android     | no                |
| `action`                           | 动作按钮的可选配置（如下所述）。                             | `object` (described below) | no       | Android iOS | no                |

`duration` 可以是以下值之一（时间可能因设备而异）：

- `Snackbar.LENGTH_SHORT` (一秒多一点)
- `Snackbar.LENGTH_LONG` (约三秒)
- `Snackbar.LENGTH_INDEFINITE` (停留在屏幕上，直到被手动关闭、被替换或点击动作按钮)

可选的 `action` 对象可以包含以下选项：

| Key         | Type                      | Description                                   | Platform    | HarmonyOS Support |
| ----------- | ------------------------- | --------------------------------------------- | ----------- | ----------------- |
| `text`      | `string`                  | 按钮文本。                                    | Android iOS | no                |
| `textColor` | `string` or `style`       | 按钮文本的颜色。                              | Android iOS | no                |
| `onPress`   | `function`                | 当用户点击按钮时的回调函数。                  | Android iOS | no                |

### Snackbar events

您可以获取有关 Snackbar 可见性的状态信息。

```js
  componentDidMount() {
    const SnackbarEventEmitter = new NativeEventEmitter(
      NativeModules.RNSnackbar,
    );
    this.eventListener = SnackbarEventEmitter.addListener('onSnackbarVisibility', (event) => {
      console.log(event.event);
    });
  }

  componentWillUnmount() {
    this.eventListener.remove();
  }
```

或者，使用函数式组件：

```js
useEffect(() => {
  const subscription = new NativeEventEmitter(
    NativeModules.RNSnackbar
  ).addListener("onSnackbarVisibility", (event) => {
    console.log(event.event);
  });
  return () => {
    subscription.remove();
  };
}, []);
```

其中 `event` 是以下选项之一：

| Key                                  | Type     | Value | Description                                                                | Platform    | HarmonyOS Support |
| ------------------------------------ | -------- | ----- | -------------------------------------------------------------------------- | ----------- | ----------------- |
| `Snackbar.DISMISS_EVENT_SWIPE`       | `number` | 0     | 表示 Snackbar 是通过滑动消除的。                                           | Android iOS | no                |
| `Snackbar.DISMISS_EVENT_ACTION`      | `number` | 1     | 表示 Snackbar 是通过点击动作按钮消除的。                                   | Android iOS | no                |
| `Snackbar.DISMISS_EVENT_TIMEOUT`     | `number` | 2     | 表示 Snackbar 是因超时而自动消除的。                                       | Android iOS | no                |
| `Snackbar.DISMISS_EVENT_MANUAL`      | `number` | 3     | 表示 Snackbar 是通过调用 Snackbar.dismiss() 消除的。                       | Android iOS | no                |
| `Snackbar.DISMISS_EVENT_CONSECUTIVE` | `number` | 4     | 表示 Snackbar 是因显示新的 Snackbar 而消除的。                             | Android iOS | no                |
| `Snackbar.SHOW_EVENT`                | `number` | 5     | 表示 Snackbar 已出现。                                                     | Android iOS | no                |

## 5. 静态方法

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

| Name    | Description                       | Type     | Required | Platform    | HarmonyOS Support |
| ------- | --------------------------------- | -------- | -------- | ----------- | ----------------- |
| show    | 显示一个 Snackbar                 | function | yes      | Android iOS | yes               |
| dismiss | 消除任何现有的 Snackbar。         | function | yes      | Android iOS | no                |

### show()

| Name    | Description | Type   | Required | Platform    | HarmonyOS Support |
| ------- | ----------- | ------ | -------- | ----------- | ----------------- |
| options | 选项     | object | yes      | Android iOS | partially         |

## 6. 遗留问题

- [ ] 不支持 duration、numberOfLines、textColor、backgroundColor、fontFamily、rtl、action 等参数以及 dismiss()接口: [issue#1](https://github.com/react-native-oh-library/react-native-snackbar/issues/1)
- [ ] 与 Android 和 iOS 的样式有一定的差异: [issue#2](https://github.com/react-native-oh-library/react-native-snackbar/issues/2)
- [ ] 无法实现 Snackbar events：[issue#3](https://github.com/react-native-oh-library/react-native-snackbar/issues/3)

## 7. 其他

## 8. 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/cooperka/react-native-snackbar/blob/main/LICENSE) ，请自由地享受和参与开源。
