> 文档模板：v0.4.1

# <center>react-native-image-picker</center>

本项目基于 [react-native-image-picker](https://github.com/react-native-image-picker/react-native-image-picker) 开发。

| 三方库名称    | 三方库版本    | 发布信息     | 支持RN版本    | Autolink     | 编译API版本     | 社区基线版本    | npm地址                |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-image-picker   | ~ 8.1.2           | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-image-picker/releases)      | 0.61.* | 否        | API12+  | 8.2.1  | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-image-picker)   |

## 简介

react-native-image-picker 用于从设备库或相机中选择照片/视频。

## 下载安装

进入到工程目录并输入以下命令：

**npm**

```bash
npm install @react-native-ohos/react-native-image-picker
```

**yarn**

```bash
yarn add @react-native-ohos/react-native-image-picker
```


## Link

|  版本                         | 是否支持autolink | RN框架版本 |
|--------------------------------------|-----------------|------------|
| ~ 8.1.2                              |  No              |  0.61     |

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
    "@rnoh/react-native-openharmony": "^0.77.64" // ohpm 在线版本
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

> [!TIP] 如需使用直接链接源码，请参考[直接链接源码说明](https://gitcode.com/OpenHarmony-RN/usage-docs/blob/master/zh-cn/link-source-code.md)

### 3. 配置 CMakeLists 和引入 ImagePickerViewPackage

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
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-image-picker/src/main/cpp" ./image_picker)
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
+ target_link_libraries(rnoh_app PUBLIC rnoh_image_picker)
# RNOH_END: manual_package_linking_2
```

打开 `entry/src/main/cpp/PackageProvider.cpp`，添加：

```diff
#include "RNOH/PackageProvider.h"
#include "SamplePackage.h"
+ #include "RNImagePickerPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
      std::make_shared<SamplePackage>(ctx),
+     std::make_shared<RNImagePickerPackage>(ctx),
    };
}
```
### 4. 在 ArkTs 侧引入 ImagePickerViewPackage

打开 `entry/src/main/ets/RNPackagesFactory.ts`，添加：

```diff
  ...
+ import { ImagePickerViewPackage } from '@react-native-ohos/react-native-image-picker/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
+    new ImagePickerViewPackage(ctx)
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

1. RNOH: 0.61; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

### 权限要求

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

 ## 使用示例
下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名不变。

```javascript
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

## 使用说明
**选择图片**
```javascript
  launchImageLibrary({ mediaType: 'photo', selectionLimit: 1 }, (data) => {
    if (data.assets?.length) {
      setUrlInfo(JSON.stringify(data.assets))
    }
  })
```

## 接口说明

> [!TIP] "平台"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS平台支持"列为 yes 表示 HarmonyOS平台支持 该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

### API
| 名称     | 参数 | 返回值 | 必填 | 平台 | HarmonyOS平台支持 | 描述  |
|--------|-----|-------|-------|--------|-----|-----------------|
| launchCamera       | CameraOptions, callback| void | yes | iOS Android Web | yes | 启动相机以拍摄照片或视频。  |
| launchImageLibrary | ImageLibraryOptions, callback | void | yes | iOS Android Web | yes | 启动图库以选取图像或视频。 |

## 4. 属性

> [!TIP] "平台"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS平台支持"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果

### Options

| 名称     | 类型 |必填 | 平台 | HarmonyOS平台支持 | 描述  |
| ---- | ---- | -------- | -------- | ----------------- | ---- |
| mediaType | string | yes | iOS Android Web | yes | 照片或视频，或混合类型（Android上的launchCamera不支持'mixed'）。Web目前仅支持'photo'。 |
| restrictMimeTypes<sup>8.2.2+</sup> | string\[] | no | Android | yes | 允许选择的MIME类型数组。默认为空（允许所有类型）。 |
| maxWidth | number | no | iOS Android | no | 调整图像宽度。 |
| maxHeight | number | no | iOS Android | no | 调整图像高度。 |
| videoQuality | string | no | iOS Android | no | iOS上可选低、中、高；Android上可选低、高。 |
| durationLimit | number | no | iOS Android | no | 视频最大时长（秒）。 |
| quality | number | no | iOS Android | yes | 照片质量，范围0到1。 |
| cameraType | string | no | iOS Android | yes | 'back'（后置）或'front'（前置），部分Android设备可能不支持。 |
| includeBase64 | boolean | no | iOS Android Web | yes | 若为true，会生成图片的base64字符串（避免在大图片上使用，以防性能问题）。 |
| includeExtra | boolean | no | iOS Android | no | 若为true，会包含需要请求库权限的额外数据（如exif数据）。 |
| saveToPhotos | boolean | no | iOS Android | no | 仅用于launchCamera，若为true，将拍摄的图片/视频保存到公共相册。 |
| selectionLimit | number | no | iOS Android Web | yes | 支持任意整数值。iOS 14+和Android 13+上使用0表示允许任意数量文件。在鸿蒙系统上，0表示最多允许50个文件。默认为1。 |
| presentationStyle | string | no | iOS | no | 控制选择器的展示样式。可选值：currentContext, pageSheet, fullScreen, formSheet, popover, overFullScreen, overCurrentContext。默认为currentContext。 |
| formatAsMp4 | boolean | no | iOS | no | 将选中的视频转换为MP4格式（仅限iOS）。 |
| assetRepresentationMode | string | no | iOS | no | 当资源包含多个表示时，决定使用哪个表示的模式。可选值：'auto', 'current', 'compatible'。默认为'auto'。 |

### The Response Object

| 名称     | 类型 |必填 | 平台 | HarmonyOS平台支持 | 描述  |
| ---- | ---- | -------- | -------- | ----------------- | ---- |
| didCancel | boolean | no | iOS Android Web | yes | 若用户取消了操作则为true。 |
| errorCode | string | no | iOS Android Web | no | 错误码，请参阅ErrorCode获取所有错误码。 |
| errorMessage | string | no | iOS Android Web | no | 错误描述，仅用于调试目的。 |
| assets | Asset | no | iOS Android Web | yes | 选中的媒体数组，请参阅Asset对象。 |

### Asset Object

| 名称     | 类型 |必填 | 平台 | HarmonyOS平台支持 | 描述  |
| ---- | ---- | -------- | -------- | ----------------- | ---- |
| base64 | string | no | iOS Android Web | yes | 图片的base64字符串（仅限照片）。 |
| uri | string | yes | iOS Android Web | yes | 应用特定缓存存储中的文件uri。但从Android相册选取视频时会获得只读的content uri，此时需要使用React Native库将文件复制到应用特定存储才能获取文件uri。Web端使用base64作为uri。 |
| originalPath | string | yes | iOS Android Web | yes | 原始文件路径。 |
| width | number | yes | iOS Android Web | yes | 资源宽度。 |
| height | number | yes | iOS Android Web | yes | 资源高度。 |
| fileSize | number | yes | iOS Android | yes | 文件大小。 |
| type | string | yes | iOS Android | yes | 文件类型。 |
| fileName | string | yes | iOS Android | yes | 文件名。 |
| duration | number | no | iOS Android | no | 选中的视频时长（秒）。 |
| bitrate | number | no | Android | no | 选中视频的平均比特率（比特/秒），如果可用（仅限Android）。 |
| timestamp | string | no | iOS Android | no | 资源的时间戳。仅在'includeExtra'为true时包含。 |
| id | string | no | iOS Android | yes | 照片或视频的本地标识符。在Android和鸿蒙系统上，此值与相应平台的标识符相同。 |

## 遗留问题

- [ ] image-picker部分属性未实现 HarmonyOS 化: [issue#14](https://github.com/react-native-oh-library/react-native-image-picker/issues/14)

## 其他

> [!注意事项] quality 属性在小于1的时候压缩后的图片大小会大于原图，属于正常现象，quality 受原图已高度压缩、图片内容复杂度、元数据影响、编码器差异多重因素影响。

> [!注意事项] quality 属性不传递或者传递1的时候，默认不做压缩处理，直接将图库的图片copy一份到沙箱路径然后返回，目前heic、heif 格式的图片，当在图库中选中图片后图库会对这两个格式的图片进行转码保存到一个重定向的uri返回给用户，当前媒体库的处理策略是维护了一个白名单，白名单之外的格式会进行转码成jpg,由于heic、heif的压缩率比较高，所以会导致转码后的图片比原图大，所以返回给用户的图片也会比原图大，属于正常现象。

> [!注意事项] quality 属性目前只支持jpg、jpeg、webp、heic、heif 这五个格式。

## 目录结构
````
/rntpc_react-native-image-picker  # 项目根目录
├── harmony              # 鸿蒙适配代码
│    └─ image_picker.har          # har包
│    └─ image_picker              # 鸿蒙适配核心代码
│          └─ index.ets           # 鸿蒙适配代码入口
│          └─ src/main/ets  
│              └─ ImagePickerTurboModule.ts  # 主要功能实现   
├── src
│    └─ index.ts   # 入口文件       
├── README.md      # 中文安装使用方法
├── README_en.md   # 英文安装使用方法                     
````
  
## 贡献代码

使用过程中发现任何问题都可以提交 [Issue](https://gitcode.com/openharmony-sig/rntpc_react-native-image-picker/issues)，当然，也非常欢迎提交 [PR](https://gitcode.com/openharmony-sig/rntpc_react-native-image-picker/pulls) 。
  
## 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/react-native-image-picker/react-native-image-picker/blob/main/LICENSE.md) ，请自由地享受和参与开源。
