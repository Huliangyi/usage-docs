> 文档模板：v0.4.1

# <center>react-native-pdf</center>

This project is based on [react-native-pdf](https://github.com/wonday/react-native-pdf) develop。

| Name | Version | Release Information | Supported RN Version | Supported Autolink | Compile API Version | Community Baseline Version | npm Address     |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-pdf | ~6.7.0 | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-pdf/releases) | 0.61.* | No | API12+ | 6.7.6  | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-pdf) |

## Introduction

react-native-pdf is used to open the pdf file to read.

## Installation and Usage

Go to the project directory and execute the following instruction:

**npm**

```bash
npm install @react-native-ohos/react-native-pdf
```

**yarn**

```bash
yarn add @react-native-ohos/react-native-pdf
```

## Link

|   Version                      | Supported Autolink	 | Supported RN Version |
|--------------------------------------|-----------------|------------|
| ~6.7.0                              |  No              |  0.61     |

Projects using AutoLink need to be configured according to this document, AutoLink framework guide:https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

If the version you are using supports Autolink and the project has integrated Autolink, you can skip the ManualLink configuration.

<details>
  <summary>ManualLink: This step provides guidance for manually configuring native dependencies. </summary>

Open the `harmony` directory of the HarmonyOS project in DevEco Studio.

### 1. Overrides RN SDK

To ensure the project relies on the same version of the RN SDK, you need to add an `overrides` field in the project's root `oh-package.json5` file, specifying the RN SDK version to be used. The replacement version can be a specific version number, a semver range, or a locally available HAR package or source directory.

For more information about the purpose of this field, please refer to the [official documentation](https://developer.huawei.com/consumer/en/doc/harmonyos-guides-V5/ide-oh-package-json5-V5#en-us_topic_0000001792256137_overrides).

```json
{
  "overrides": {
    "@rnoh/react-native-openharmony": "^0.77.64" // ohpm version
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony.har" // a locally available
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony" // source code directory
  }
}
```

### 2. Introducing Native Code

Currently, two methods are available:

- Use the HAR file.
- Directly link to the source code.

Method 1 (recommended): Use the HAR file.

> [!TIP] The HAR file is stored in the `harmony` directory in the installation path of the third-party library.

Open `entry/oh-package.json5` file and add the following dependencies:

```json
"dependencies": {
    "@react-native-ohos/react-native-pdf": "file:../../node_modules/@react-native-ohos/react-native-pdf/harmony/pdfview.har"
  }
```

Click the `sync` button in the upper right corner.

Alternatively, run the following instruction on the terminal:

```bash
cd entry
ohpm install
```

Method 2: Directly link to the source code.

> [!TIP] For details, see [Directly Linking Source Code]([/link-source-code.md](https://gitcode.com/OpenHarmony-RN/usage-docs/blob/master/zh-cn/link-source-code.md)).

### 3. Configuring CMakeLists and Introducing PdfViewPackage

Open `entry/src/main/cpp/CMakeLists.txt` and add the following code:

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

Open `entry/src/main/cpp/PackageProvider.cpp` and add the following code:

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
### 4. Introduce RTNPdfView on the ArkTs side

Find `function buildCustomRNComponent()`, which is usually located in `entry/src/main/ets/pages/index.ets` or `entry/src/main/ets/rn/LoadBundle.ets`, and add the following code:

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

> [!TIP] If the repository uses a mixed solution, the component name needs to be added.

Find the constant `arkTsComponentNames` in `entry/src/main/ets/pages/index.ets` or `entry/src/main/ets/rn/LoadBundle.ets` and add the component name to the array.

```diff
const arkTsComponentNames: Array<string> = [
  SampleView.NAME,
  GeneratedSampleView.NAME,
  PropsDisplayer.NAME,
+ PDF_VIEW_TYPE
  ];
```
</details>

###  Running

Click the `sync` button in the upper right corner.

Alternatively, run the following instruction on the terminal:

```bash
cd entry
ohpm install
```

Then build and run the code.


## Constraints

### Compatibility

Verified in the following versions: 

1. RNOH: 0.61; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

## Usage example

The following code shows the basic use scenario of the repository:

> [!WARNING] The name of the imported repository remains unchanged.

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

## Instructions for Use
**Open the pdf file to read**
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

## Interface Description

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

### API
| Name | Params | Return | Required | Platform | HarmonyOS Support | Description  |
|--------|-----|-------|-------|--------|-----|-----------------|
| setPage | pageNumber | void | NO | iOS / Android | yes | Set the current page of the PDF component. pageNumber is a positive integer. If pageNumber > numberOfPages, current page is not changed. |

## Properties

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

| Name | Type | Required | Platform | HarmonyOS Support | Description |
| ---- | --------- | -------- | ------------- | ----------------- | -------- |
| source | object | YES | iOS / Android | yes | PDF source like {uri:xxx, cache:false}. see the following for detail. |
| page | number | NO | iOS / Android | yes | initial page index |
| scale | number | NO | iOS / Android | yes | should minScale<=scale<=maxScale |
| minScale | number | NO | iOS / Android | yes | min scale |
| maxScale | number | NO | iOS / Android | yes | max scale |
| horizontal | bool | NO | iOS / Android | no | draw page direction, if you want to listen the orientation change, you can use [react-native-orientation-locker](https://github.com/react-native-oh-library/react-native-orientation-locker) |
| showsHorizontalScrollIndicator | bool | NO | iOS | no | shows or hides the horizontal scroll bar indicator on iOS |
| showsVerticalScrollIndicator | bool | NO | iOS | no | shows or hides the vertical scroll bar indicator on iOS |
| fitWidth | bool | NO | iOS / Android | yes | if true fit the width of view, can not use fitWidth=true together with scale |
| fitPolicy | number | NO | iOS / Android | yes | 0:fit width, 1:fit height, 2:fit both(default) |
| spacing | number | NO | iOS / Android | yes | the breaker size between pages |
| password | string | NO | iOS / Android | yes | pdf password, if password error, will call OnError() with message "Password required or incorrect password." |
| style | object | NO | iOS / Android | yes | support normal view style, you can use this to set border/spacing color... |
| renderActivityIndicator | (progress) => Component | NO | iOS / Android | yes | when loading show it as an indicator, you can use your component |
| enableAntialiasing | bool | NO | iOS / Android | no | improve rendering a little bit on low-res screens, but maybe course some problem on Android 4.4, so add a switch |
| enablePaging | bool | NO | iOS / Android | no | only show one page in screen |
| enableRTL | bool | NO | iOS / Android | no | scroll page as "page3, page2, page1" |
| enableAnnotationRendering | bool | NO | iOS | no | enable rendering annotation, notice:iOS only support initial setting,not support realtime changing |
| enableDoubleTapZoom | bool | NO | iOS / Android | no | Enable double tap to zoom gesture |
| trustAllCerts | bool | NO | iOS / Android | no | Allow connections to servers with self-signed certification |
| singlePage | bool | NO | iOS / Android | no | Only show first page, useful for thumbnail views |
| onLoadProgress | function(percent) | NO | iOS / Android | yes | callback when loading, return loading progress (0-1) |
| onLoadComplete | function(numberOfPages, path, {width, height}, tableContents) | NO | iOS / Android | partially | callback when pdf load completed, return total page count, pdf local/cache path, {width,height} and table of contents |
| onPageChanged | function(page,numberOfPages) | NO | iOS / Android | yes | callback when page changed ,return current page and total page count |
| onError | function(error) | NO | iOS / Android | yes | callback when error happened |
| onPageSingleTap | function(page) | NO | iOS / Android | no | callback when page was single tapped |
| onScaleChanged | function(scale) | NO | iOS / Android | yes | callback when scale page |
| onPressLink | function(uri) | NO | iOS / Android | yes | callback when link tapped |
| scrollEnabled (6.7.7+) | bool | NO | iOS | yes | enable or disable scrolling |
| progressContainerStyle (6.7.7+) | object | NO | iOS / Android | no | support normal view style, you can use this to set border/spacing color |

#### Source

| Name | Type | Required | Platform | HarmonyOS Support | Description |
| ------------- | ------ | -------- | ------------- | ----------------- | --------------- |
| uri | object | YES | iOS / Android | yes | see the following for detail. |
| cache | bool | NO | iOS / Android | yes | use cache or not |
| cacheFileName | string | NO | iOS / Android | yes | specific file name for cached pdf file |
| expiration | number | NO | iOS / Android | yes | cache file expired seconds (0 is not expired) |
| method | string | NO | iOS / Android | no | request method when uri is a url |
| headers | object | NO | iOS / Android | no | request headers when uri is a url |

#### Uri

| Name | Type | Required | Platform | HarmonyOS Support | Description |
| ---- | ------------- | -------- | ------------- | ----------------- | ----------- |
| {uri:"http://xxx/xxx.pdf"} | object | NO | iOS / Android | yes | load pdf from a url |
| {require("./test.pdf")} | require(path) | NO | iOS | yes | load pdf relate to js file (do not need add by xcode) |
| {uri:"bundle-assets://path/to/xxx.pdf"} | object | NO | iOS | no | load pdf from assets, the file should be at Android/app/src/main/assets/path/to/xxx.pdf |
| {uri:"data:application/pdf;base64,JVBERi0xLjcKJc..."} | object | NO | iOS / Android | yes | load pdf from base64 string |
| {uri:"file:///absolute/path/to/xxx.pdf"} | object | NO | iOS / Android | yes | load pdf from local file system |
| {uri:"ms-appx:///xxx.pdf"} | object | NO | Windows | no | load pdf bundled with UWP app |
| {uri:"content://com.example.blobs/xxxxxxxx-...?offset=0&size=xxx"} | object | NO | iOS | no | load pdf from content URI |
| {uri:"blob:xxxxxxxx-...?offset=0&size=xxx"} | object | NO | Android | no | load pdf from blob URL |

## Known Issues

- [ ] The onLoadComplete callback function parameters currently only support `numberOfPages` and `path`: [issue#47](https://github.com/react-native-oh-library/react-native-pdf/issues/47)
- [ ] Some interfaces of the original library do not have corresponding attributes or interface processing logic in HarmonyOS: [issue#48](https://github.com/react-native-oh-library/react-native-pdf/issues/48)
- [ ] Some properties in V0.77 have not yet been implemented for HarmonyOS: [issue#1](https://gitcode.com/openharmony-sig/rntpc_react-native-pdf/issues/1)

## Other
  
## Directory Structure
````
/rntpc_react-native-pdf  # Project root directory
├── harmony              # HarmonyOS adaptation code
│    └─ pdfview.har          # Har
│    └─ pdfview              # HarmonyOS Adaptation Core Code
│          └─ index.ets      # entry file   
│          └─ src/main/ets/components/mainpage
│              └─ RTNPdfView.ets  # Main Function Implementation   
├── fabric                  
│    └─ RNPDFPdfNativeComponent.js  # entry file       
├── README.md      # Chinese installation and usage instructions
├── README_en.md   # English installation and usage instructions                    
````
  
## Contribution code

Any issues found during use can be submitted as an [Issue](https://gitcode.com/openharmony-sig/rntpc_react-native-pdf/issues), and of course, [PR](https://gitcode.com/openharmony-sig/rntpc_react-native-pdf/pulls) submissions are also welcome.
  
## License

This project is licensed under [The MIT License (MIT)](https://github.com/wonday/react-native-pdf/blob/master/LICENSE) ，Please enjoy and participate freely in open source.
