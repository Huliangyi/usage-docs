> 文档模板：v0.4.1

<p align="center">
  <h1 align="center"> <code>react-native-extra-dimensions</code> </h1>
</p>
<p align="center">
    <a href="https://github.com/Sunhat/react-native-extra-dimensions-android">
        <img src="https://img.shields.io/badge/platforms-android%20%7C%20harmony%20-lightgrey.svg" alt="Supported platforms" />
    </a>
    <a href="https://github.com/Sunhat/react-native-extra-dimensions-android/blob/master/LICENSE.md">
        <img src="https://img.shields.io/badge/license-ISC-green.svg" alt="License" />
    </a>
</p>

本项目基于 [react-native-extra-dimensions-android@1.2.5](https://github.com/Sunhat/react-native-extra-dimensions-android) 开发。

请到三方库的 Releases 发布地址查看配套的版本信息：

| 三方库名称    | 三方库版本 | 发布信息     | 支持RN版本    | Autolink     | 编译API版本     | 社区基线版本 | npm地址                |
| ------------ |-------| ------------------------------ |-----------| ------------- |------------------------ |--------| ------------- |
| @react-native-ohos/react-native-extra-dimensions | 1.2.6 | [Gitcode Releases](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-extra-dimensions/releases) | 0.72，0.77 | 否 | API12+ | 1.2.5  | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-extra-dimensions) |

## 简介

react-native-extra-dimensions 工具库用于 React Native。<br/>
react-native-extra-dimensions，用于在设备上获取更多显示指标：状态栏高度、软导航栏高度、实际屏幕尺寸、判断软导航栏是否启用、获取智能栏高度。

## 下载安装

进入到工程目录并输入以下命令：

**npm**

```bash
npm install @react-native-ohos/react-native-extra-dimensions
```

**yarn**

```bash
yarn add @react-native-ohos/react-native-extra-dimensions
```

## Link

|                                      | 是否支持autolink | RN框架版本 |
|--------------------------------------|-----------------|------------|
| 1.2.6                              |  否              |  0.72/0.77     |

使用AutoLink的工程需要根据该文档配置，Autolink框架指导文档：https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

如您使用的版本支持 Autolink，并且工程已接入 Autolink，可跳过ManualLink配置。
<details>
  <summary>ManualLink: 此步骤为手动配置原生依赖项的指导</summary>

首先需要使用 DevEco Studio 打开项目里的 HarmonyOS 工程 `harmony`。

### 1. Overrides RN SDK

为了让工程依赖同一个版本的 RN SDK，需要在工程根目录的 `oh-package.json5` 添加 overrides 字段，指向工程需要使用的 RN SDK 版本。替换的版本既可以是一个具体的版本号，也可以是一个模糊版本，还可以是本地存在的 HAR 包或源码目录。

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

### 2. 引入原生端代码

目前有两种方法：

- 通过 har 包引入；
- 直接链接源码。

方法一：通过 har 包引入（推荐）

> [!TIP] har 包位于三方库安装路径的 `harmony` 文件夹下。

打开 `entry/oh-package.json5`，添加以下依赖

```json
"dependencies": {
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony",
    "@react-native-ohos/react-native-extra-dimensions": "file:../../node_modules/@react-native-ohos/react-native-extra-dimensions/harmony/extra_dimensions.har"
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

### 3. 配置 CMakeLists 和引入 ExtraDimensionsPackage

打开 `entry/src/main/cpp/CMakeLists.txt`，添加：

```diff
project(rnapp)
cmake_minimum_required(VERSION 3.4.1)
set(RNOH_APP_DIR "${CMAKE_CURRENT_SOURCE_DIR}")
+ set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")
set(RNOH_CPP_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../../../../../../react-native-harmony/harmony/cpp")

# RNOH_BEGIN: manual_package_linking_1
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-extra-dimensions/src/main/ets/cpp" ./extra_dimensions)
# RNOH_END: manual_package_linking_1

# RNOH_BEGIN: manual_package_linking_2
+ target_link_libraries(rnoh_app PUBLIC rnoh_extra_dimensions)
# RNOH_END: manual_package_linking_2
```

打开 `entry/src/main/cpp/PackageProvider.cpp`，添加：

```diff
#include "RNOH/PackageProvider.h"
#include "generated/RNOHGeneratedPackage.h"
+ #include "RNOHExtraDimensionsPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
        std::make_shared<RNOHGeneratedPackage>(ctx),
+       std::make_shared<RNOHExtraDimensionsPackage>(ctx),
    };
}
```

### 4. 在 ArkTs 侧引入 ExtraDimensionsPackage

打开 `entry/src/main/ets/RNPackagesFactory.ts`，添加：

```diff
import type {RNPackageContext, RNPackage} from '@rnoh/react-native-openharmony/ts';
+ import { ExtraDimensionsPackage } from '@react-native-ohos/react-native-extra-dimensions/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
+   new ExtraDimensionsPackage(ctx)
  ];
}
```
</details>

### 运行

点击右上角的 `sync` 按钮

或者在命令行终端执行：

```bash
cd entry
ohpm install
```

然后编译、运行即可。

## 约束与限制

### 兼容性

本文档内容基于以下版本验证通过：

1. RNOH: 0.72.96; SDK: HarmonyOS-6.0.0.47 (API Version 22); IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
2. RNOH: 0.72.28; SDK: HarmonyOS-6.0.0.47 (API Version 22); IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
3. RNOH: 0.77.18; SDK: HarmonyOS-6.0.0.47 (API Version 22); IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

## 使用示例
下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名不变。

```
import React from 'react';
import { StyleSheet, Text, View, ScrollView, SafeAreaView } from 'react-native';
import ExtraDimensions from '@react-native-ohos/react-native-extra-dimensions';

type CaseBlockProps = {
  title: string;
  children: React.ReactNode;
};

function CaseBlock({ title, children }: CaseBlockProps): JSX.Element {
  return (
    <View style={styles.caseBlock}>
      <Text style={styles.caseTitle}>{title}</Text>
      {children}
    </View>
  );
}

function ExtraDimensionsExample(): JSX.Element {
  return (
    <SafeAreaView style={styles.container}>
      <ScrollView contentContainerStyle={styles.content}>
        <Text style={styles.suiteTitle}>ExtraDimensions API 测试</Text>

        <CaseBlock title="获取真实窗口高度 getRealWindowHeight - 返回设备屏幕的实际高度，包括状态栏和导航栏">
          <View style={styles.testCase}>
            <Text style={styles.label}>真实窗口高度:</Text>
            <Text style={styles.value}>{ExtraDimensions.getRealWindowHeight().toFixed(2)} vp</Text>
          </View>
        </CaseBlock>

        <CaseBlock title="获取真实窗口宽度 getRealWindowWidth - 返回设备屏幕的实际宽度">
          <View style={styles.testCase}>
            <Text style={styles.label}>真实窗口宽度:</Text>
            <Text style={styles.value}>{ExtraDimensions.getRealWindowWidth().toFixed(2)} vp</Text>
          </View>
        </CaseBlock>

        <CaseBlock title="获取状态栏高度 getStatusBarHeight - 返回设备顶部状态栏的高度">
          <View style={styles.testCase}>
            <Text style={styles.label}>状态栏高度:</Text>
            <Text style={styles.value}>{ExtraDimensions.getStatusBarHeight().toFixed(2)} vp</Text>
          </View>
        </CaseBlock>

        <CaseBlock title="获取软菜单栏高度 getSoftMenuBarHeight - 返回设备底部导航栏的高度">
          <View style={styles.testCase}>
            <Text style={styles.label}>软菜单栏高度:</Text>
            <Text style={styles.value}>{ExtraDimensions.getSoftMenuBarHeight().toFixed(2)} vp</Text>
          </View>
        </CaseBlock>

        <CaseBlock title="获取智能栏高度 getSmartBarHeight - 返回设备智能栏的高度（如有）">
          <View style={styles.testCase}>
            <Text style={styles.label}>智能栏高度:</Text>
            <Text style={styles.value}>{ExtraDimensions.getSmartBarHeight().toFixed(2)} vp</Text>
          </View>
        </CaseBlock>

        <CaseBlock title="检查软菜单栏是否启用 isSoftMenuBarEnabled - 返回软菜单栏是否启用的布尔值">
          <View style={styles.testCase}>
            <Text style={styles.label}>软菜单栏启用:</Text>
            <Text style={styles.value}>{ExtraDimensions.isSoftMenuBarEnabled() ? '是' : '否'}</Text>
          </View>
        </CaseBlock>

        <CaseBlock title="使用get方法获取尺寸 get - 通过字符串键获取各种尺寸值">
          <View style={styles.testCase}>
            <Text style={styles.label}>get('REAL_WINDOW_HEIGHT'):</Text>
            <Text style={styles.value}>{ExtraDimensions.get('REAL_WINDOW_HEIGHT').toFixed(2)} vp</Text>
          </View>
          <View style={styles.testCase}>
            <Text style={styles.label}>get('REAL_WINDOW_WIDTH'):</Text>
            <Text style={styles.value}>{ExtraDimensions.get('REAL_WINDOW_WIDTH').toFixed(2)} vp</Text>
          </View>
          <View style={styles.testCase}>
            <Text style={styles.label}>get('STATUS_BAR_HEIGHT'):</Text>
            <Text style={styles.value}>{ExtraDimensions.get('STATUS_BAR_HEIGHT').toFixed(2)} vp</Text>
          </View>
          <View style={styles.testCase}>
            <Text style={styles.label}>get('SOFT_MENU_BAR_HEIGHT'):</Text>
            <Text style={styles.value}>{ExtraDimensions.get('SOFT_MENU_BAR_HEIGHT').toFixed(2)} vp</Text>
          </View>
          <View style={styles.testCase}>
            <Text style={styles.label}>get('SMART_BAR_HEIGHT'):</Text>
            <Text style={styles.value}>{ExtraDimensions.get('SMART_BAR_HEIGHT').toFixed(2)} vp</Text>
          </View>
        </CaseBlock>
      </ScrollView>
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: 'black',
  },
  content: {
    paddingHorizontal: 12,
    paddingVertical: 16,
  },
  suiteTitle: {
    fontSize: 20,
    fontWeight: '700',
    color: '#ffffff',
    marginBottom: 12,
  },
  caseBlock: {
    backgroundColor: '#1f1f1f',
    borderRadius: 12,
    paddingVertical: 10,
    marginBottom: 10,
  },
  caseTitle: {
    fontSize: 13,
    color: '#d1d1d1',
    paddingHorizontal: 12,
    marginBottom: 6,
    lineHeight: 19,
  },
  testCase: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    alignItems: 'center',
    paddingVertical: 8,
    paddingHorizontal: 16,
    backgroundColor: '#f9f9f9',
    marginVertical: 4,
    borderRadius: 8,
  },
  label: {
    fontSize: 14,
    color: '#333',
    flex: 1,
  },
  value: {
    fontSize: 16,
    fontWeight: 'bold',
    color: '#007AFF',
  },
});

export default ExtraDimensionsExample;
```

## 接口说明

### API

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "OpenHarmony Support"列为 yes 表示 OpenHarmony平台支持 该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

|          名称          |    类型    |  参数类型  |   返回值   | 必填 |   平台    | OpenHarmony平台支持 |        描述         |
|:--------------------:|:--------:|:------:|:-------:|:--:|:-------:| :---------------: |:-----------------:|
|         get          | function | string | number  | No | Android |        Yes        |  根据维度名称获取系统尺寸信息   |
| getRealWindowHeight  | function |   /    | number  | No | Android |        Yes        |     获取实际窗口高度      |
|  getRealWindowWidth  | function |   /    | number  | No | Android |        Yes        |     获取实际窗口宽度      |
|  getStatusBarHeight  | function |   /    | number  | No | Android |        Yes        |      获取状态栏高度      |
| getSoftMenuBarHeight | function |   /    | number  | No | Android |        Yes        |     获取软导航栏高度      |
| isSoftMenuBarEnabled | function |   /    | number  | No | Android |        Yes        |    判断软导航栏是否启用     |
|  getSmartBarHeight   | function |   /    | number  | No | Android |        Yes        | 获取智能栏高度（非魅族设备返回0） |

## 遗留问题

无

## 其他

无

## 目录结构

```
/react-native-extra-dimensions  # 项目根目录
├── harmony              # 鸿蒙适配代码
│    └─ extra_dimensions.har          # har包
│    └─ extra_dimensions                  # 鸿蒙适配核心代码
│          └─ Index.ets    # 鸿蒙适配代码入口    
│          └─ src/main/ets  
│              └─ turbomodule/ExtraDimensionsTurboPackage.ets  # extra-dimensions包封装   
├── src                  # RN代码
│    └─ index.ts  # 入口文件 
├── README.md           # 英文安装使用方法    
├── README_zh.md   # 中文安装使用方法                    
```
 	 
## 贡献代码
 	 
使用过程中发现任何问题都可以提交 [Issue](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-extra-dimensions/issues)，当然，也非常欢迎提交 [PR](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-extra-dimensions/pulls)。
 	 
## 开源协议
 	 
本项目基于 [The ISC License (ISC)](https://github.com/Sunhat/react-native-extra-dimensions-android/blob/master/LICENSE.md) ，请自由地享受和参与开源。