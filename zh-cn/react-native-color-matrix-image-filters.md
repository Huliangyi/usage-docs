> 模板版本：v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-color-matrix-image-filters</code> </h1>
</p>

本项目基于 [react-native-color-matrix-image-filters](https://github.com/iyegoroff/react-native-color-matrix-image-filters) 开发。

该第三方库的仓库已迁移至 Gitcode，且支持直接从 npm 下载，新的包名为：`@react-native-ohos/react-native-color-matrix-image-filters` 版本所属关系如下：
| 三方库名称    | 三方库版本    | 发布信息     | 支持RN版本    | Autolink     | 编译API版本     | 社区基线版本    | npm地址                |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-color-matrix-image-filters | ~ 7.1.0    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-color-matrix-image-filters/releases) | 0.82.* | 否 | API12+ | 7.0.2 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-color-matrix-image-filters) | 
| @react-native-ohos/react-native-color-matrix-image-filters | ~ 7.0.3    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-color-matrix-image-filters/releases) | 0.77.* | 否 | API12+ | 7.0.2 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-color-matrix-image-filters) |
| @react-native-ohos/react-native-color-matrix-image-filters | ~ 6.0.6    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-color-matrix-image-filters/releases) | 0.72.* | 否 | API12+ | 6.0.5 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-color-matrix-image-filters) |
| @react-native-oh-tpl/react-native-color-matrix-image-filters | <= 6.0.5-0.0.4@deprecated    | [Github Releases](https://github.com/react-native-oh-library/react-native-color-matrix-image-filters/releases) | 0.72.* | 否 | API12+ | 6.0.5 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-color-matrix-image-filters) |



## 安装与使用

进入到工程目录并输入以下命令：

<!-- tabs:start -->

#### **npm**

```bash
npm install @react-native-ohos/react-native-color-matrix-image-filters
```

#### **yarn**

```bash
yarn add @react-native-ohos/react-native-color-matrix-image-filters
```

<!-- tabs:end -->

下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名不变。

```js
import {
    Achromatomaly,
    Achromatopsia,
    Brightness
} from 'react-native-color-matrix-image-filters';
import React from 'react';
import { View, StyleSheet, Image } from 'react-native';

export const ColorMatrixImageFiltersTest = () => {

    return (<View>
        <Achromatomaly>
            <Image style={styles.image} source={require('./mini-parrot.jpg')} resizeMode={'stretch'} />
        </Achromatomaly>
        <Achromatopsia>
            <Image style={styles.image} source={require('./mini-parrot.jpg')} resizeMode={'stretch'} />
        </Achromatopsia>
        <Brightness>
            <Image style={styles.image} source={require('./mini-parrot.jpg')} resizeMode={'stretch'} />
        </Brightness>
    </View>)
}

const styles = StyleSheet.create({
    image: {
        width: 150,
        height: 100,
        justifyContent: 'center',
        alignItems: 'center'
    }
})
```

## Link

|                                      | 是否支持autolink | RN框架版本 |
|--------------------------------------|-----------------|------------|
| ~7.1.0                               |  Yes              |  0.82     |
| ~7.0.3                               |  No              |  0.77     |
| ~6.0.6                               |  Yes             |  0.72     |
| <= 6.0.5-0.0.4@deprecated            |  No              |  0.72     |

使用AutoLink的工程需要根据该文档配置，Autolink框架指导文档：https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

如您使用的版本支持 Autolink，并且工程已接入 Autolink，可跳过ManualLink配置。
<details>
  <summary>ManualLink: 此步骤为手动配置原生依赖项的指导</summary>

首先需要使用 DevEco Studio 打开项目里的 HarmonyOS 工程 `harmony`

### 1.在工程根目录的 `oh-package.json5` 添加 overrides字段

```json
{
  ...
  "overrides": {
    "@rnoh/react-native-openharmony" : "./react_native_openharmony"
  }
}
```

### 2.引入原生端代码

目前有两种方法：

1. 通过 har 包引入（在 IDE 完善相关功能后该方法会被遗弃，目前首选此方法）；
2. 直接链接源码。

方法一：通过 har 包引入

> [!TIP] har 包位于三方库安装路径的 `harmony` 文件夹下。

打开 `entry/oh-package.json5`，添加以下依赖

```json
"dependencies": {
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony",
    "@react-native-ohos/react-native-color-matrix-image-filters": "file:../../node_modules/@react-native-ohos/react-native-color-matrix-image-filters/harmony/color_matrix_image_filters.har"
  }
```

点击右上角的 `sync` 按钮

或者在终端执行：

```bash
cd entry
ohpm install
```

方法二：直接链接源码

> [!TIP] 源码位于三方库安装路径的 `harmony` 文件夹下。

打开 `entry/oh-package.json5`，添加以下依赖

```json
"dependencies": {
"@rnoh/react-native-openharmony": "file:../react_native_openharmony",
"@react-native-ohos/react-native-color-matrix-image-filters": "file:../../node_modules/@react-native-ohos/react-native-color-matrix-image-filters/harmony/color_matrix_image_filters"
  }
```

打开终端，执行：

```bash
cd entry
ohpm install --no-link
```

### 3.配置 CMakeLists 和引入 ColorMatrixImageFiltersPackage

> 若使用的是 <= 6.0.5-0.0.4 版本，请跳过本章。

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
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-color-matrix-image-filters/src/main/cpp" ./color_matrix_image_filters)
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
+ target_link_libraries(rnoh_app PUBLIC rnoh_color_matrix_image_filters )
# RNOH_END: manual_package_linking_2
```

打开 `entry/src/main/cpp/PackageProvider.cpp`，添加：

```diff
#include "RNOH/PackageProvider.h"
#include "generated/RNOHGeneratedPackage.h"
#include "SamplePackage.h"
+ #include "ColorMatrixImageFiltersPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
        std::make_shared<RNOHGeneratedPackage>(ctx),
        std::make_shared<SamplePackage>(ctx),
+     std::make_shared<ColorMatrixImageFiltersPackage>(ctx)
    };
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
4. RNOH: 0.82.1; SDK: HarmonyOS 6.0.1 Release SDK; IDE: DevEco Studio 6.0.1 Release; ROM:6.0.0.120 SP7;

## 组件
### ColorMatrix
#### 属性
> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

| Name | Description | Type | Required | Platform | HarmonyOS Support  |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| matrix  | 图像滤镜设置的矩阵参数      | number[]  | yes | iOS/Android      | yes |

### RGBA
#### 属性
> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

| Name | Description | Type | Required | Platform | HarmonyOS Support |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| red | 红色通道值 | number | no | iOS/Android | yes |
| green | 绿色通道值 | number | no | iOS/Android | yes |
| blue | 蓝色通道值 | number | no | iOS/Android | yes |
| alpha | 透明度值 | number | no | iOS/Android | yes |

### Saturate
#### 属性
> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

| Name | Description | Type | Required | Platform | HarmonyOS Support |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| amount | 饱和度值 | number | no | iOS/Android | yes |

### HueRotate
#### 属性
> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

| Name | Description | Type | Required | Platform | HarmonyOS Support |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| amount | 色相旋转角度 | number | no | iOS/Android | yes |

### Grayscale
#### 属性
> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

| Name | Description | Type | Required | Platform | HarmonyOS Support |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| amount | 灰度值 | number | no | iOS/Android | yes |

### Sepia
#### 属性
> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

| Name | Description | Type | Required | Platform | HarmonyOS Support |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| amount |  sepia 值 | number | no | iOS/Android | yes |

### Brightness
#### 属性
> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

| Name | Description | Type | Required | Platform | HarmonyOS Support |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| amount | 亮度值 | number | no | iOS/Android | yes |

### Contrast
#### 属性
> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

| Name | Description | Type | Required | Platform | HarmonyOS Support |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| amount | 对比度值 | number | no | iOS/Android | yes |

### Temperature
#### 属性
> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

| Name | Description | Type | Required | Platform | HarmonyOS Support |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| amount | 色温值 | number | no | iOS/Android | yes |

### Tint
#### 属性
> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

| Name | Description | Type | Required | Platform | HarmonyOS Support |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| amount | 色调值 | number | no | iOS/Android | yes |

### Threshold
#### 属性
> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

| Name | Description | Type | Required | Platform | HarmonyOS Support |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| amount | 阈值 | number | no | iOS/Android | yes |

### Night
#### 属性
> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

| Name | Description | Type | Required | Platform | HarmonyOS Support |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| amount | 夜晚效果强度 | number | no | iOS/Android | yes |

### Predator
#### 属性
> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

| Name | Description | Type | Required | Platform | HarmonyOS Support |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| amount | 捕食者效果强度 | number | no | iOS/Android | yes |

### ColorTone
#### 属性
> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

| Name | Description | Type | Required | Platform | HarmonyOS Support |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| desaturation | 去饱和度值 | number | no | iOS/Android | yes |
| toned | 色调强度 | number | no | iOS/Android | yes |
| lightColor | 亮色 | string | no | iOS/Android | yes |
| darkColor | 暗色 | string | no | iOS/Android | yes |

### DuoTone
#### 属性
> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

| Name | Description | Type | Required | Platform | HarmonyOS Support |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| firstColor | 第一种颜色 | string | no | iOS/Android | yes |
| secondColor | 第二种颜色 | string | no | iOS/Android | yes |

### 公共组件
#### 属性
> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

| Name | Description | Type | Required | Platform | HarmonyOS Support |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| Normal | 正常效果，无滤镜 | Component | NO | iOS/Android | yes |
| LuminanceToAlpha | 将亮度转换为透明度 | Component | NO | iOS/Android | yes |
| Invert | 反色效果 | Component | NO | iOS/Android | yes |
| Nightvision | 夜视效果 | Component | NO | iOS/Android | yes |
| Warm | 暖色调效果 | Component | NO | iOS/Android | yes |
| Cool | 冷色调效果 | Component | NO | iOS/Android | yes |
| Technicolor | 特艺彩色效果 | Component | NO | iOS/Android | yes |
| Polaroid | 宝丽来相机效果 | Component | NO | iOS/Android | yes |
| ToBGR | 将 RGB 转换为 BGR | Component | NO | iOS/Android | yes |
| Kodachrome | 柯达彩色胶片效果 | Component | NO | iOS/Android | yes |
| Browni | 棕色效果 | Component | NO | iOS/Android | yes |
| Vintage | 复古效果 | Component | NO | iOS/Android | yes |
| Lsd | LSD 迷幻效果 | Component | NO | iOS/Android | yes |
| Protanomaly | 红色盲模拟效果 | Component | NO | iOS/Android | yes |
| Deuteranomaly | 绿色盲模拟效果 | Component | NO | iOS/Android | yes |
| Tritanomaly | 蓝色盲模拟效果 | Component | NO | iOS/Android | yes |
| Protanopia | 红色盲效果 | Component | NO | iOS/Android | yes |
| Deuteranopia | 绿色盲效果 | Component | NO | iOS/Android | yes |
| Tritanopia | 蓝色盲效果 | Component | NO | iOS/Android | yes |
| Achromatopsia | 全色盲效果 | Component | NO | iOS/Android | yes |
| Achromatomaly | 全色盲模拟效果 | Component | NO | iOS/Android | yes |
                    
## 遗留问题

## 其他

## 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/iyegoroff/react-native-color-matrix-image-filters/blob/master/LICENSE) ，请自由地享受和参与开源。