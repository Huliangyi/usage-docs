> 模板版本：v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-compass-heading</code> </h1>
</p>

本项目基于 [react-native-compass-heading](https://github.com/firofame/react-native-compass-heading) 开发。

该第三方库的仓库已迁移至 Gitcode，且支持直接从 npm 下载，新的包名为：@react-native-ohos/react-native-compass-heading。 版本所属关系如下：

| 三方库名称    | 三方库版本    | 发布信息     | 支持RN版本    | Autolink     | 编译API版本     | 社区基线版本    | npm地址                |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-compass-heading | ~ 2.1.0    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-compass-heading/releases) | 0.82.* | 是 | API12+ | 2.0.2 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-compass-heading) | 
| @react-native-ohos/react-native-compass-heading | ~ 2.0.3    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-compass-heading/releases) | 0.77.* | 否 | API12+ | 2.0.2 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-compass-heading) | 
| @react-native-ohos/react-native-compass-heading | ~ 1.5.1    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-compass-heading/releases) | 0.72.* | 是 | API12+ | 1.5.0 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-compass-heading) | 
| @react-native-oh-tpl/react-native-compass-heading | <= 1.5.0-0.0.2@deprecated | [Github Releases(deprecated)](https://github.com/react-native-oh-library/react-native-compass-heading/releases) | 0.72.* | 否 | API12+ | 1.5.0 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-compass-heading) | 

## 1. 安装与使用

进入到工程目录并输入以下命令：

<!-- tabs:start -->

#### npm

```bash
npm install @react-native-ohos/react-native-compass-heading
```

#### yarn

```bash
yarn add @react-native-ohos/react-native-compass-heading
```

<!-- tabs:end -->

下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名不变。

```js
import * as React from "react";
import { useState, useEffect } from "react";
import { StyleSheet, View, Text, Button, ScrollView } from "react-native";
import CompassHeading from "react-native-compass-heading";

export function RNCompassHeading() {
  const [heading, setHeading] = useState(0);
  const [accuracy, setAccuracy] = useState(0);

  interface Data {
    heading: number;
    accuracy: number;
  }

  useEffect(() => {
    const degree_update_rate = 3;
    CompassHeading.start(degree_update_rate, (data: Data) => {
      setHeading(data.heading);
      setAccuracy(data.accuracy);
    });
    return () => {
      CompassHeading.stop();
    };
  }, []);

  return (
    <ScrollView>
      <View
        style={{
          width: "100%",
          height: "100%",
          backgroundColor: "white",
          flex: 1,
        }}
      >
        <View style={styles.container}>
          <Text>{"heading: " + heading}</Text>
          <Text>{"headings: " + accuracy}</Text>
        </View>
      </View>
    </ScrollView>
  );
}

const styles = StyleSheet.create({
  container: {
    backgroundColor: "#fff",
    alignItems: "center",
    justifyContent: "center",
    height: 400,
  },
});
```

## 2. Link

|                                      | 是否支持autolink | RN框架版本 |
|--------------------------------------|-----------------|------------|
| ~2.1.0                              |  Yes              |  0.82     |
| ~2.0.3                              |  No              |  0.77     |
| ~1.5.1                              |  Yes             |  0.72     |
| <= 1.5.0-0.0.2@deprecated            |  No              |  0.72     |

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
    "@react-native-ohos/react-native-compass-heading": "file:../../node_modules/@react-native-ohos/react-native-compass-heading/harmony/compass_heading.har"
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

### 2.3. 配置 CMakeLists 和引入 RNCompassHeadingPackage

> 若使用的是 <= 1.5.0-0.0.2 版本，请跳过本章。

打开 `entry/src/main/cpp/CMakeLists.txt`，添加：

```diff
+ set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")

# RNOH_BEGIN: manual_package_linking_1
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-compass-heading/src/main/cpp" ./compass_heading)
# RNOH_END: manual_package_linking_1

# RNOH_BEGIN: manual_package_linking_2
+ target_link_libraries(rnoh_app PUBLIC rnoh_compass_heading)
# RNOH_END: manual_package_linking_2
```

打开 `entry/src/main/cpp/PackageProvider.cpp`，添加：

```diff
#include "RNOH/PackageProvider.h"
#include "generated/RNOHGeneratedPackage.h"
+ #include "RNCompassHeadingPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
      std::make_shared<RNOHGeneratedPackage>(ctx),
+     std::make_shared<RNCompassHeadingPackage>(ctx)
    };
}
```

### 2.4. 在 ArkTs 侧引入 RNCompassHeadingPackage

打开 `entry/src/main/ets/RNPackagesFactory.ts`，添加：

```diff
  ...
+ import {RNCompassHeadingPackage} from '@react-native-ohos/react-native-compass-heading/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
+   new RNCompassHeadingPackage(ctx)
  ];
}
```
</details>

## 2.5. 运行

点击右上角的 `sync` 按钮

或者在命令行终端执行：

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
4. RNOH: 0.82.1; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

## 4. 静态方法

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

| Name    | Description   | Type                                                  | Required | Platform    | HarmonyOS Support |
| ------- | ------------- | ----------------------------------------------------- | -------- | ----------- | ----------------- |
| start | 启动指南针 | (filter: number, callback: CompassCallback) | yes      | Android/iOS | yes               |
| stop  | 停止指南针 | void                                                  | no       | Android/iOS | yes               |

**start(filter, callback)**

| Name                 | Description               | Type                                          | Required | Platform    | HarmonyOS Support |
| -------------------- | ------------------------- | --------------------------------------------- | -------- | ----------- | ----------------- |
| filter | 刷新阈值 | number                                        | yes      | Android/iOS | yes               |
| callback           | 回调函数          | ({heading: number;accuracy: number;}) => void | yes      | Android/iOS | yes               |

## 5. 遗留问题

## 6. 其他

## 7. 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/firofame/react-native-compass-heading/blob/master/LICENSE) ，请自由地享受和参与开源。
