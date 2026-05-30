> 文档模板：v0.4.1

# <center>react-native-pdf</center>

本项目基于 [react-native-pdf](https://github.com/wonday/react-native-pdf) 开发。

| 三方库名称    | 三方库版本    | 发布信息     | 支持RN版本    | Autolink     | 编译API版本     | 社区基线版本    | npm地址                |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-pdf | ~6.7.0 | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-pdf/releases) | 0.61.* | 否 | API12+ | 6.7.6  | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-pdf) |

## 简介

react-native-pdf 用于打开pdf格式文件阅读。

## 下载安装

进入到工程目录并输入以下命令：

**npm**

```bash
npm install @react-native-ohos/react-native-pdf
```

**yarn**

```bash
yarn add @react-native-ohos/react-native-pdf
```


## Link

|  版本                         | 是否支持autolink | RN框架版本 |
|--------------------------------------|-----------------|------------|
| ~6.7.0                              |  No              |  0.61     |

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
    "@react-native-ohos/react-native-pdf": "file:../../node_modules/@react-native-ohos/react-native-pdf/harmony/pdfview.har"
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

### 3. 配置 CMakeLists 和引入 PdfViewPackage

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
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-pdf/src/main/cpp" ./pdfview)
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
+ target_link_libraries(rnoh_app PUBLIC rnoh_pdf_view)
# RNOH_END: manual_package_linking_2
```

打开 `entry/src/main/cpp/PackageProvider.cpp`，添加：

```diff
#include "RNOH/PackageProvider.h"
#include "SamplePackage.h"
+ #include "PdfViewPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
      std::make_shared<SamplePackage>(ctx),
+     std::make_shared<PdfViewPackage>(ctx)
    };
}
```
### 4. 在 ArkTs 侧引入 RTNPdfView

找到 **function buildCustomRNComponent()**，一般位于 `entry/src/main/ets/pages/index.ets` 或 `entry/src/main/ets/rn/LoadBundle.ets`，添加：

```diff
  ...
+ import { RTNPdfView, PDF_VIEW_TYPE } from '@react-native-ohos/react-native-pdf';

  @Builder
export function buildCustomRNComponent(ctx: ComponentBuilderContext) {
  ...
+  if (ctx.componentName === PDF_VIEW_TYPE) {
+     RTNPdfView({
+       ctx: ctx.rnComponentContext,
+       tag: ctx.tag,
+     })
+   }
    ...
  }
  ...

```

> [!TIP] 本库使用了混合方案，需要添加组件名。

在`entry/src/main/ets/pages/index.ets` 或 `entry/src/main/ets/rn/LoadBundle.ets` 找到常量 `arkTsComponentNames` 在其数组里添加组件名

```diff
const arkTsComponentNames: Array<string> = [
  SampleView.NAME,
  GeneratedSampleView.NAME,
  PropsDisplayer.NAME,
+ PDF_VIEW_TYPE
  ];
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

 ## 使用示例
下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名不变。

```javascript
import React from "react";
import { View, Dimensions, StyleSheet } from "react-native";
import Pdf from "react-native-pdf";

export function PdfExample() {
  // const source = { uri: 'https://www-file.huawei.com/minisite/media/annual_report/annual_report_2022_cn.pdf', cache: true };
  const source = require("../assets/test.pdf");

  return (
    <View style={styles.sectionContainer}>
      <Pdf
        source={source}
        onLoadComplete={(numberOfPages, filePath) => {
          console.log(`Number of pages: ${numberOfPages}`);
        }}
        onPageChanged={(page, numberOfPages) => {
          console.log(`Current page: ${page}`);
        }}
        onError={(error) => {
          console.log(error);
        }}
        onPressLink={(uri) => {
          console.log(`Link pressed: ${uri}`);
        }}
        style={styles.pdf}
      />
    </View>
  );
}

const styles = StyleSheet.create({
  sectionContainer: {
    flex: 1,
    justifyContent: "flex-start",
    alignItems: "center",
  },
  pdf: {
    flex: 1,
    width: Dimensions.get("window").width,
    height: Dimensions.get("window").height,
  },
});
```

## 使用说明
**打开/浏览pdf文件**
```javascript
  <Pdf
    source={source}
    onLoadComplete={(numberOfPages, filePath) => {
      console.log(`Number of pages: ${numberOfPages}`);
    }}
    onPageChanged={(page, numberOfPages) => {
      console.log(`Current page: ${page}`);
    }}
    onError={(error) => {
      console.log(error);
    }}
    onPressLink={(uri) => {
      console.log(`Link pressed: ${uri}`);
    }}
    style={styles.pdf}
  />
```

## 接口说明

> [!TIP] "平台"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS平台支持"列为 yes 表示 HarmonyOS平台支持 该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

### API
| 名称     | 参数 | 返回值 | 必填 | 平台 | HarmonyOS平台支持 | 描述  |
|--------|-----|-------|-------|--------|-----|-----------------|
| setPage | pageNumber | void | NO | iOS / Android | yes |设置 PDF 组件当前页。pageNumber 为正整数，若大于总页数则保持原页码不变。 |

## 属性

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

| 名称     | 类型 | 必填 | 平台 | HarmonyOS平台支持 | 描述  |
| ----------- | ----------------------------- | -------- | ------------- | ----------------- | ---------------------------- |
| source | object | YES | iOS / Android | yes | PDF 数据源配置，如 {uri:xxx, cache:false}，详情见下文说明 |
| page | number | NO | iOS / Android | yes | 初始页码索引 |
| scale | number | NO | iOS / Android | yes | 显示缩放比例，需满足 minScale<=scale<=maxScale |
| minScale | number | NO | iOS / Android | yes | 最小缩放值 |
| maxScale | number | NO | iOS / Android | yes | 最大缩放值 |
| horizontal | bool | NO | iOS / Android | no | 页面横向滚动，若需监听方向变化可配合 [react-native-orientation-locker](https://github.com/react-native-oh-library/react-native-orientation-locker) |
| showsHorizontalScrollIndicator | bool | NO | iOS | no | 控制 iOS 上横向滚动条指示器的显示与隐藏 |
| showsVerticalScrollIndicator | bool | NO | iOS | no | 控制 iOS 上纵向滚动条指示器的显示与隐藏 |
| fitWidth | bool | NO | iOS / Android | yes | 为 true 时内容自适应宽度，且不可与 scale 同时使用 |
| fitPolicy | number | NO | iOS / Android | yes | 0 表示按宽度适配，1 表示按高度，2 表示同时适配（默认） |
| spacing | number | NO | iOS / Android | yes | 各页之间的间距 |
| password | string | NO | iOS / Android | yes | PDF 密码，错误时会触发 onError 并提示 “Password required or incorrect password.” |
| style | object | NO | iOS / Android | yes | 常规 View 样式，可用于设置边框、间距颜色等 |
| renderActivityIndicator | (progress) => Component | NO | iOS / Android | yes | 加载过程中显示的自定义指示器组件 |
| enableAntialiasing | bool | NO | iOS / Android | no | 在低分辨率屏幕上提升渲染质量（Android 4.4 可能出现问题） |
| enablePaging | bool | NO | iOS / Android | no | 仅在屏幕上显示一页 |
| enableRTL | bool | NO | iOS / Android | no | 以 “page3, page2, page1” 方式反向滚动 |
| enableAnnotationRendering | bool | NO | iOS | no | 启用批注渲染，注意 iOS 仅支持初始设置，不支持实时切换 |
| enableDoubleTapZoom | bool | NO | iOS / Android | no | 启用双击缩放手势 |
| trustAllCerts | bool | NO | iOS / Android | no | 允许连接使用自签名证书的服务器 |
| singlePage | bool | NO | iOS / Android | no | 仅展示第一页，适用于缩略图场景 |
| onLoadProgress | function(percent) | NO | iOS / Android | yes | 加载进度回调，返回 0-1 的进度值 |
| onLoadComplete | function(numberOfPages, path, {width, height}, tableContents) | NO | iOS / Android | partially | PDF 加载完成回调，返回总页数、本地/缓存路径、尺寸以及目录 |
| onPageChanged | function(page,numberOfPages) | NO | iOS / Android | yes | 翻页回调，返回当前页及总页数 |
| onError | function(error) | NO | iOS / Android | yes | 发生错误时的回调 |
| onPageSingleTap | function(page) | NO | iOS / Android | no | 页面被单击时的回调 |
| onScaleChanged | function(scale) | NO | iOS / Android | yes | 缩放变化时的回调 |
| onPressLink | function(uri) | NO | iOS / Android | yes | 点击 PDF 内链接时的回调 |
| scrollEnabled<sup>6.7.7+</sup> | bool | NO | iOS | yes | 启用或禁用滚动 |
| progressContainerStyle<sup>6.7.7+</sup> | object | NO | iOS / Android | no | 进度容器的样式，可设置边框或间距颜色 |

#### Source

| 名称     | 类型 | 必填 | 平台 | HarmonyOS平台支持 | 描述  |
| ------------- | ------ | -------- | ------------- | ---------- | ------------------------ |
| uri | object | YES | iOS / Android | yes | 详细说明见下文 |
| cache | bool | NO | iOS / Android | yes | 是否使用缓存 |
| cacheFileName | string | NO | iOS / Android | yes | 缓存 PDF 使用的文件名 |
| expiration | number | NO | iOS / Android | yes | 缓存文件过期秒数（0 表示不过期） |
| method | string | NO | iOS / Android | no | 当 uri 为 URL 时的请求方法 |
| headers | object | NO | iOS / Android | no | 当 uri 为 URL 时的请求头 |

#### Uri

| 名称     | 类型 | 必填 | 平台 | HarmonyOS平台支持 | 描述  |
| ---------- | ------------- | -------- | ------------- | ----------- | -------------- |
| {uri:"http://xxx/xxx.pdf"} | object | NO | iOS / Android | yes | 从 URL 加载 PDF |
| {require("./test.pdf")} | require(path) | NO | iOS | yes | 加载与 JS 文件关联的本地资源（无需在 Xcode 中额外添加） |
| {uri:"bundle-assets://path/to/xxx.pdf"} | object | NO | iOS | no | 从 Android 项目 assets 目录加载 PDF |
| {uri:"data:application/pdf;base64,JVBERi0xLjcKJc..."} | object | NO | iOS / Android | yes | 通过 Base64 字符串加载 PDF |
| {uri:"file:///absolute/path/to/xxx.pdf"} | object | NO | iOS / Android | yes | 从本地文件系统加载 PDF |
| {uri:"ms-appx:///xxx.pdf"} | object | NO | Windows | no | 从 UWP 应用内置资源加载 PDF |
| {uri:"content://com.example.blobs/xxxxxxxx-...?offset=0&size=xxx"} | object | NO | iOS | no | 通过 content URI 加载 PDF |
| {uri:"blob:xxxxxxxx-...?offset=0&size=xxx"} | object | NO | Android | no | 从 blob URL 加载 PDF |

## 遗留问题

- [ ] onLoadComplete 回调函数参数返回目前仅支持 numberOfPages, path参数：[issue#47](https://github.com/react-native-oh-library/react-native-pdf/issues/47)
- [ ] 原库部分接口在 HarmonyOS 中没有对应属性及接口处理相关逻辑: [issue#48](https://github.com/react-native-oh-library/react-native-pdf/issues/48)
- [ ] 部分属性未实现 HarmonyOS 化:  [issue#1](https://gitcode.com/openharmony-sig/rntpc_react-native-pdf/issues/1)

## 其他
  
## 目录结构
````
/rntpc_react-native-pdf  # 项目根目录
├── harmony              # 鸿蒙适配代码
│    └─ pdfview.har          # har包
│    └─ pdfview              # 鸿蒙适配核心代码
│          └─ index.ets      # 鸿蒙适配代码入口    
│          └─ src/main/ets/components/mainpage
│              └─ RTNPdfView.ets  # 主要功能实现   
├── fabric
│    └─ RNPDFPdfNativeComponent.js  # 入口文件 
├── README.md      # 中文安装使用方法
├── README_en.md   # 英文安装使用方法                     
````
  
## 贡献代码

使用过程中发现任何问题都可以提交 [Issue](https://gitcode.com/openharmony-sig/rntpc_react-native-pdf/issues)，当然，也非常欢迎提交 [PR](https://gitcode.com/openharmony-sig/rntpc_react-native-pdf/pulls) 。
  
## 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/wonday/react-native-pdf/blob/master/LICENSE) ，请自由地享受和参与开源。
