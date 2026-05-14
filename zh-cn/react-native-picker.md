> 模板版本：v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-picker</code> </h1>
</p>

本项目基于 [react-native-picker](https://github.com/beefe/react-native-picker) 开发。

该第三方库的仓库已迁移至 Gitcode，且支持直接从 npm 下载，新的包名为：`@react-native-ohos/react-native-picker` 版本所属关系如下：

| 三方库名称                               | 三方库版本                | 发布信息                                                     | 支持RN版本 | Autolink | 编译API版本 | 社区基线版本 | npm地址                                                      |
| ---------------------------------------- | ------------------------- | ------------------------------------------------------------ | ---------- | -------- | ----------- | ------------ | ------------------------------------------------------------ |
| @react-native-ohos/react-native-picker   | ~ 4.5.0                   | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-picker/releases) | 0.82.*     | 是       | API12+      | 4.3.7        | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-picker) |
| @react-native-ohos/react-native-picker   | ~ 4.4.0                   | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-picker/releases) | 0.77.*     | 否       | API12+      | 4.3.7        | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-picker) |
| @react-native-ohos/react-native-picker   | ~ 4.3.10                  | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-picker/releases) | 0.72.*     | 是       | API12+      | 4.0.3        | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-picker) |
| @react-native-oh-tpl/react-native-picker | <= 4.3.9-0.0.8@deprecated | [Github Releases(deprecated)](https://github.com/react-native-oh-library/react-native-picker/releases) | 0.72.*     | 否       | API12+      | 4.0.3        | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-picker) |

## 1. 安装与使用

进入到工程目录并输入以下命令：

<!-- tabs:start -->

#### **npm**

```bash
npm install @react-native-ohos/react-native-picker
```

#### **yarn**

```bash
yarn add @react-native-ohos/react-native-picker
```

<!-- tabs:end -->

下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名不变。

```js
import React from 'react';
import { View, Button } from 'react-native';
import Picker from 'react-native-picker';

const MyPicker = () => {
  let data = {
    pickerData:
      [{
        a: [
          {
            a1: [1, 2, 3, 4]
          },
          {
            a2: [5, 6, 7, 8]
          },
          {
            a3: [9, 10, 11, 12]
          }
        ]
      },
      {
        b: [
          {
            b1: [11, 22, 33, 44]
          },
          {
            b2: [55, 66, 77, 88]
          },
          {
            b3: [99, 1010, 1111, 1212]
          }
        ]
      },
      {
        c: [
          {
            c1: ['a', 'b', 'c']
          },
          {
            c2: ['aa', 'bb', 'cc']
          },
          {
            c3: ['aaa', 'bbb', 'ccc']
          }
        ]
      },],
    isLoop: false,
    selectedValue: ['b', 'b1', 22],
    onPickerConfirm: data => {
      console.log('onPickerConfirm:', data)
    },
    onPickerCancel: data => {
      console.log('onPickerCancel:', data);
    },
    onPickerSelect: data => {
      console.log('onPickerSelect:', data);
    }
  }
  return (
    <View>
      <Button title='initPicker' onPress={() => Picker.init(data)} />
      <Button title='showPicker' onPress={() => Picker.show()} />
    </View>
  );
};

export default MyPicker;
```
## 2. Link

|                                      | 是否支持autolink | RN框架版本 |
|--------------------------------------|-----------------|------------|
| ~4.5.0 | Yes | 0.82 |
| ~4.4.0                               |  No              |  0.77     |
| ~4.3.10                              |  Yes             |  0.72     |
| <= 4.3.9-0.0.8@deprecated            |  No              |  0.72     |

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
  "overrides": {
    "@rnoh/react-native-openharmony": "^0.72.38" // ohpm 在线版本
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony.har" // 指向本地 har 包的路径
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony" // 指向源码路径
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
    "@react-native-ohos/react-native-picker": "file:../../node_modules/@react-native-ohos/react-native-picker/harmony/picker.har"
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

### 2.3. 配置 CMakeLists 和引入 PickerPackage

> 若使用的是 <= 4.3.9-0.0.8 版本，请跳过本章。

打开 `entry/src/main/cpp/CMakeLists.txt`，添加：

```diff
+ set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")

# RNOH_BEGIN: manual_package_linking_1
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-picker/src/main/cpp" ./picker)
# RNOH_END: manual_package_linking_1

# RNOH_BEGIN: manual_package_linking_2
+ target_link_libraries(rnoh_app PUBLIC rnoh_picker)
# RNOH_END: manual_package_linking_2
```

打开 `entry/src/main/cpp/PackageProvider.cpp`，添加：

```diff
#include "RNOH/PackageProvider.h"
#include "generated/RNOHGeneratedPackage.h"
+ #include "PickerPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
        std::make_shared<RNOHGeneratedPackage>(ctx),
+       std::make_shared<PickerPackage>(ctx),
    };
}
```

### 2.4. 在 ArkTs 侧引入 PickerViewPackage

打开 `entry/src/main/ets/RNPackagesFactory.ts`，添加：
```diff
  ...
+ import { PickerViewPackage } from "@react-native-ohos/react-native-picker/ts"

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
+  new PickerViewPackage(ctx),
  ];
}
```

</details>

### 2.5. 运行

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
4. RNOH: 0.82.1; SDK: HarmonyOS 6.0.1 Release SDK; IDE: DevEco Studio 6.0.1 Release; ROM: 6.0.0.120 SP7;

## 4. 属性

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

| Name | Description | Type | Required | Platform | HarmonyOS Support |
| --- |----------|---------| ------ | ----------- |-------------------|
|isLoop                | 列的内容是否可以循环 | boolean      | yes   |    Android   | yes               |
|pickerTextEllipsisLen | 文本的起始省略长度 | number       | yes   |    Android   | yes<sup>changed in 4.5.0</sup> |
|pickerConfirmBtnText  | 确认按钮的文本内容 | string       | yes   |iOS/Android  | yes               |
|pickerCancelBtnText   | 取消按钮的文本内容 | string       | yes   |iOS/Android  | yes               |
|pickerTitleText       | 顶部标题的文本内容 | string       | yes   |iOS/Android  | yes               |
|pickerConfirmBtnColor | 确认按钮的字体颜色 | array        | yes   |iOS/Android  | yes               |
|pickerCancelBtnColor  | 取消按钮的字体颜色 | array        | yes   |iOS/Android  | yes               |
|pickerTitleColor      | 顶部标题的字体颜色 | array        | yes   |iOS/Android  | yes               |
|pickerToolBarBg       | 顶部ToolBar的背景色 | array        | yes   |iOS/Android  | yes               |
|pickerBg              | picker的背景色 | array        | yes   |iOS/Android  | yes               |
|pickerToolBarFontSize | 顶部ToolBar文本的字体大小 | number       | yes   |iOS/Android  | yes               |
|wheelFlex             | picker每一列所占的比例 | array        | yes   |iOS/Android  | no                |
|pickerFontSize        | picker选择器字体内容的大小 | number       | yes   |iOS/Android  | yes               |
|pickerFontColor       | picker选择器的字体颜色 | array        | yes   |iOS/Android  | yes               |
|pickerFontFamily      | picker选择器的字体样式 | string       | no    |iOS/Android  | yes<sup>changed in 4.5.0</sup> |
|pickerRowHeight       | picker选择器的行高 | number       | yes   |iOS           | yes               |
|pickerData            | picker选择器所填充的数据 | array        |  no   |iOS/Android  | yes               |
|selectedValue         | picker选择器所选的默认值 | array        |  no   |iOS/Android  | yes               |
|onPickerConfirm       | 点击确认按钮触发的回调函数 | function     |  no   |iOS/Android  | yes               |
|onPickerCancel        | 点击取消按钮触发的回调函数 | function     | no    |iOS/Android  | yes               |
|onPickerSelect        | 当picker的选择内容发生改变时触发的回调函数 | function     | no    |iOS/Android   | yes               |

## 5. 静态方法

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

| Name | Description | Type | Required | Platform | HarmonyOS Support |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `init` | 初始化并向选择器传递参数 | function | no | iOS/Android | yes |
| `toggle` | 显示或隐藏选择器 | function | no | iOS/Android | yes |
| `show` | 显示选择器 | function | no | iOS/Android | yes |
| `hide` | 隐藏选择器 | function | no | iOS/Android | yes |
| `select` | 选择某一行 | function | no | iOS/Android | yes |
| `isPickerShow` | 获取选择器状态，返回布尔值 | function | no | iOS/Android | yes |

## 6. API

## 7. 遗留问题

- [ ] 当前picker是使用的TextPicker实现，TextPicker并未提供每列设置宽度的方法，因此暂不能支持wheelFlex。[issue#6](https://github.com/react-native-oh-library/react-native-picker/issues/6)

## 8. 其他

1. pickerTextEllipsisLen 参照android效果实现，该属性ios不支持。
2. 上游社区库中`select`及`isPickerShow`函数，android及ios实现不同，鸿蒙实现对标ios。

## 9. 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/react-native-oh-library/react-native-picker/blob/sig/LICENSE) ，请自由地享受和参与开源。