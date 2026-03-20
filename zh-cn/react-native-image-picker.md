# react-native-image-picker

> 模板版本：v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-image-picker</code> </h1>
</p>
<p align="center">
    <a href="https://github.com/react-native-image-picker/react-native-image-picker">
        <img src="https://img.shields.io/badge/platforms-android%20|%20ios%20|%20web%20|%20harmony%20-lightgrey.svg" alt="Supported platforms" />
    </a>
    <a href="https://github.com/react-native-image-picker/react-native-image-picker/blob/main/LICENSE.md">
        <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License" />
    </a>
</p>

本项目基于 [react-native-image-picker](https://github.com/react-native-image-picker/react-native-image-picker) 开发。

该第三方库的仓库已迁移至 Gitcode，且支持直接从 npm 下载，新的包名为：`@react-native-ohos/react-native-image-picker` 版本所属关系如下：

| 三方库名称                                          | 三方库版本                      | 发布信息                                                                                                         | 支持RN版本  | Autolink | 编译API版本 | 社区基线版本 | npm地址                                                                                       |
| ---------------------------------------------- | -------------------------- | ------------------------------------------------------------------------------------------------------------ | ------- | -------- | ------- | ------ | ------------------------------------------------------------------------------------------- |
| @react-native-ohos/react-native-image-picker   | \~ 8.3.0                   | <br />                                                                                                       | 0.82.\* | 是        | API12+  | 8.2.1  | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-image-picker)   |
| @react-native-ohos/react-native-image-picker   | \~ 8.2.2                   | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-image-picker/releases)             | 0.77.\* | 否        | API20+  | 8.2.1  | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-image-picker)   |
| @react-native-ohos/react-native-image-picker   | \~ 7.0.4                   | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-image-picker/releases)             | 0.72.\* | 是        | API12+  | 7.0.3  | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-image-picker)   |
| @react-native-oh-tpl/react-native-image-picker | <= 7.0.3-0.1.8\@deprecated | [Github Releases(deprecated)](https://github.com/react-native-oh-library/react-native-image-picker/releases) | 0.72.\* | 否        | API12+  | 7.0.0  | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-image-picker) |

## 1. 安装与使用

进入到工程目录并输入以下命令：

<!-- tabs:start -->

#### **npm**

```bash
npm install @react-native-ohos/react-native-image-picker
```

#### **yarn**

```bash
yarn add @react-native-ohos/react-native-image-picker
```

<!-- tabs:end -->

下面的代码展示了这个库的基本使用场景：

> \[!WARNING] 使用时 import 的库名不变。

```js
import React from 'react';
import { View, Text } from 'react-native';
import { launchImageLibrary } from 'react-native-image-picker';

const App = () => {
  const [urlInfo, setUrlInfo] = React.useState<string>();
  return (
    <View style={{ flex: 1, marginTop: 100 }}>
      <View style={{
        width: 160,
        height: 36,
        backgroundColor: 'hsl(190,50%,70%)',
        paddingHorizontal: 16,
        paddingVertical: 8,
        borderRadius: 8
      }} onTouchEnd={() => {
        launchImageLibrary({ mediaType: 'photo', selectionLimit: 1 }, (data) => {
          if (data.assets?.length) {
            setUrlInfo(JSON.stringify(data.assets))
          }
        })
      }}>
        <Text style={{ width: '100%', height: '100%', fontWeight: 'bold', textAlign: 'center' }}>选择</Text>
      </View>
      <Text>{urlInfo}</Text>
    </View>
  );
};

export default App;
```

## 2. Link

| <br />                     | 是否支持autolink | RN框架版本 |
| -------------------------- | ------------ | ------ |
| \~8.3.0                    | Yes          | 0.82   |
| \~8.2.2                    | No           | 0.77   |
| \~7.0.4                    | Yes          | 0.72   |
| <= 7.0.3-0.1.8\@deprecated | No           | 0.72   |

使用AutoLink的工程需要根据该文档配置，Autolink框架指导文档：<https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md>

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

> \[!TIP] har 包位于三方库安装路径的 `harmony` 文件夹下。

打开 `entry/oh-package.json5`，添加以下依赖

```json
"dependencies": {
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony",
    "@react-native-ohos/react-native-image-picker": "file:../../node_modules/@react-native-ohos/react-native-image-picker/harmony/image_picker.har"
  }
```

点击右上角的 `sync` 按钮

或者在命令行终端执行：

```bash
cd entry
ohpm install
```

方法二：直接链接源码

> \[!TIP] 如需使用直接链接源码，请参考[直接链接源码说明](/link-source-code.md)

### 2.3. 配置 CMakeLists 和引入 ImagePickerViewPackage

打开 `entry/src/main/cpp/CMakeLists.txt`，添加：

```diff
+ set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")

# RNOH_BEGIN: manual_package_linking_1
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-image-picker/src/main/cpp" ./image_picker)
# RNOH_END: manual_package_linking_1

# RNOH_BEGIN: manual_package_linking_2
+ target_link_libraries(rnoh_app PUBLIC rnoh_image_picker)
# RNOH_END: manual_package_linking_2
```

打开 `entry/src/main/cpp/PackageProvider.cpp`，添加：

```diff
#include "RNOH/PackageProvider.h"
#include "generated/RNOHGeneratedPackage.h"
+ #include "RNImagePickerPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
        std::make_shared<RNOHGeneratedPackage>(ctx),
+       std::make_shared<RNImagePickerPackage>(ctx),
    };
}
```

### 2.4. 在 ArkTs 侧引入 ImagePickerViewPackage

打开 `entry/src/main/ets/RNPackagesFactory.ts`，添加：

```diff
  ...
+ import { ImagePickerViewPackage } from '@react-native-ohos/react-native-image-picker/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
+   new ImagePickerViewPackage(ctx)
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

要使用此库，需要使用正确的 React-Native 和 RNOH 版本。另外，还需要使用配套的 DevEco Studio 和 手机 ROM。

在以下版本验证通过：

1. RNOH: 0.72.96; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
2. RNOH: 0.72.33; SDK: HarmonyOS NEXT B1; IDE: DevEco Studio: 5.0.3.900; ROM: Next.0.0.71;
3. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
4. RNOH: 0.82.7;  SDK: HarmonyOS 6.0.1 Release SDK; IDE: DevEco Studio 6.0.1.260; ROM: 6.0.0.130 SP15;

### 3.2. 权限要求

在 `entry` 目录下的 `module.json5` 中添加权限

```
"requestPermissions": [
+  {
+    "name": "ohos.permission.CAMERA",  // 相机权限名称
+    "reason": "$string:camera_reason",
+    "usedScene": {
+      "abilities": [
+        "EntryAbility"
+      ],
+      "when":"inuse"
+    }
+  },
+  {
+    "name": "ohos.permission.MICROPHONE", // 麦克风权限名称
+    "reason": "$string:mic_reason",
+    "usedScene": {
+      "abilities": [
+        "EntryAbility"
+      ],
+      "when":"inuse"
+    }
+  },
]

```

在 entry 目录下添加申请以上权限的原因
打开 `entry/src/main/resources/base/element/string.json`，添加：

```
{
  "string": [
+    {
+      "name": "microphone_reason",
+      "value": "使用麦克风"
+    },
+    {
+      "name": "camera_reason",
+      "value": "使用相机"
+    },
  ]
}
```

### 3.3. 编译运行API要求

> \[!TIP] 当前三方库所有版本均已实现版本隔离，支持在 `API12+` 工程编译，及 `API12+` ROM运行。

> \[!TIP] 以下功能依赖特定版本的API，使用 `低于指定API版本的工程编译` 或 `低于指定API版本的ROM运行` 均可能导致部分功能受限。

## 4. 属性

> \[!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> \[!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

### Options

| Name                               | Description                                                                                                                                                                      | Type      | Required | Platform        | HarmonyOS Support |
| ---------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------- | -------- | --------------- | ----------------- |
| mediaType                          | photo or video or mixed(launchCamera on Android does not support 'mixed'). Web only supports 'photo' for now.                                                                    | string    | yes      | iOS Android Web | yes               |
| restrictMimeTypes<sup>7.0.4+</sup> | Array containing the mime-types allowed to be picked. Default is empty (everything).                                                                                             | string\[] | no       | Android         | yes               |
| maxWidth                           | To resize the image.                                                                                                                                                             | number    | no       | iOS Android     | no                |
| maxHeight                          | To resize the image.                                                                                                                                                             | number    | no       | iOS Android     | no                |
| videoQuality                       | low, medium, or high on iOS, low or high on Android.                                                                                                                             | string    | no       | iOS Android     | no                |
| durationLimit                      | Video max duration (in seconds).                                                                                                                                                 | number    | no       | iOS Android     | no                |
| quality                            | 0 to 1, photos.                                                                                                                                                                  | number    | no       | iOS Android     | no                |
| cameraType                         | 'back' or 'front' (May not be supported in few android devices).                                                                                                                 | string    | no       | iOS Android     | yes               |
| includeBase64                      | If true, creates base64 string of the image (Avoid using on large image files due to performance).                                                                               | boolean   | no       | iOS Android Web | yes               |
| includeExtra                       | If true, will include extra data which requires library permissions to be requested (i.e. exif data).                                                                            | boolean   | no       | iOS Android     | no                |
| saveToPhotos                       | (Boolean) Only for launchCamera, saves the image/video file captured to public photo.                                                                                            | boolean   | no       | iOS Android     | no                |
| selectionLimit                     | Supports providing any integer value. Use 0 to allow any number of files on iOS version >= 14 & Android version >= 13, Use 0 to allow up to 50 files on HarmonyOS. Default is 1. | number    | no       | iOS Android Web | yes               |
| presentationStyle                  | Controls how the picker is presented. currentContext, pageSheet, fullScreen, formSheet, popover, overFullScreen, overCurrentContext. Default is currentContext.                  | string    | no       | iOS             | no                |
| formatAsMp4                        | Converts the selected video to MP4 (iOS Only).                                                                                                                                   | boolean   | no       | iOS             | no                |
| assetRepresentationMode            | A mode that determines which representation to use if an asset contains more than one. Possible values: 'auto', 'current', 'compatible'. Default is 'auto'.                      | string    | no       | iOS             | no                |

### The Response Object

| Name         | Description                                             | Type    | Required | Platform        | HarmonyOS Support |
| ------------ | ------------------------------------------------------- | ------- | -------- | --------------- | ----------------- |
| didCancel    | true if the user cancelled the process                  | boolean | no       | iOS Android Web | yes               |
| errorCode    | Check ErrorCode for all error codes                     | string  | no       | iOS Android Web | no                |
| errorMessage | Description of the error, use it for debug purpose only | string  | no       | iOS Android Web | no                |
| assets       | Array of the selected media, refer to Asset Object      | Asset   | no       | iOS Android Web | yes               |

### Asset Object

| Name         | Description                                                                                                                                                                                                                                                                | Type   | Required | Platform        | HarmonyOS Support |
| ------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------ | -------- | --------------- | ----------------- |
| base64       | The base64 string of the image (photos only)                                                                                                                                                                                                                               | string | no       | iOS Android Web | yes               |
| uri          | The file uri in app specific cache storage. Except when picking video from Android gallery where you will get read only content uri, to get file uri in this case copy the file to app specific storage using any react-native library. For web it uses the base64 as uri. | string | yes      | iOS Android Web | yes               |
| originalPath | The original file path.                                                                                                                                                                                                                                                    | string | yes      | iOS Android Web | yes               |
| width        | Asset dimensions                                                                                                                                                                                                                                                           | number | yes      | iOS Android Web | yes               |
| height       | Asset dimensions                                                                                                                                                                                                                                                           | number | yes      | iOS Android Web | yes               |
| fileSize     | The file size                                                                                                                                                                                                                                                              | number | yes      | iOS Android     | yes               |
| type         | The file type                                                                                                                                                                                                                                                              | string | yes      | iOS Android     | yes               |
| fileName     | The file name                                                                                                                                                                                                                                                              | string | yes      | iOS Android     | yes               |
| duration     | The selected video duration in seconds                                                                                                                                                                                                                                     | number | no       | iOS Android     | no                |
| bitrate      | The average bitrate (in bits/sec) of the selected video, if available. (Android only)                                                                                                                                                                                      | number | no       | Android         | no                |
| timestamp    | Timestamp of the asset. Only included if 'includeExtra' is true                                                                                                                                                                                                            | string | no       | iOS Android     | no                |
| id           | local identifier of the photo or video. On Android & HarmonyOS, this is the same as                                                                                                                                                                                        | string | no       | iOS Android     | yes               |

## 5. 静态方法

> \[!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> \[!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

| Name               | Description                            | Type     | Required | Platform        | HarmonyOS Support |
| ------------------ | -------------------------------------- | -------- | -------- | --------------- | ----------------- |
| launchCamera       | Launch camera to take photo or video.  | function | yes      | iOS Android Web | yes               |
| launchImageLibrary | Launch gallery to pick image or video. | function | yes      | iOS Android Web | yes               |

## 6. 遗留问题

- [ ] image-picker部分属性未实现 HarmonyOS 化: [issue#14](https://github.com/react-native-oh-library/react-native-image-picker/issues/14)
- [x] 只实现了选择图库的接口属性，相机功能暂未适配: [issue#13](https://github.com/react-native-oh-library/react-native-image-picker/issues/13)

## 7. 其他

## 8. 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/react-native-image-picker/react-native-image-picker/blob/main/LICENSE.md) ，请自由地享受和参与开源。
