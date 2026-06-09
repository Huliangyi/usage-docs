> 文档模板：v0.4.1

# <center>react-native-webview</center>

本项目基于 [react-native-webview](https://github.com/react-native-webview/react-native-webview) 开发。

| 三方库名称    | 三方库版本    | 发布信息     | 支持RN版本    | Autolink     | 编译API版本     | 社区基线版本    | npm地址                |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-webview  | ~ 13.15.1    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-webview/releases) | 0.61.* | 否 | API12+ | 13.15.0 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-webview) |


## 简介

react-native-webview 是一个现代的、跨平台的 React Native 组件，用于在应用中嵌入网页内容，并作为官方内置 WebView 组件的替代品。

## 下载安装

使用RNOH0.61框架的工程需要根据该文档配置，RNOH0.61框架指导文档：https://gitcode.com/CPF-RN/usage-docs/blob/br_rnoh0.61/zh-cn/rnoh0.61_usage.md

进入到工程目录并输入以下命令：

**npm**

```bash
npm install @react-native-ohos/react-native-webview
```

**yarn**

```bash
yarn add @react-native-ohos/react-native-webview
```

## Link

|                                      | 是否支持autolink | RN框架版本 |
|--------------------------------------|-----------------|------------|
| ~ 13.15.1                            |  No             |  0.61      |

使用AutoLink的工程需要根据该文档配置，Autolink框架指导文档：https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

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
    "@react-native-ohos/react-native-webview": "file:../../node_modules/@react-native-ohos/react-native-webview/harmony/rn_webview.har"  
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

### 3. 配置 CMakeLists 和引入 WebViewPackage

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
+ add_subdirectory("${OH_MODULE_DIR}/@react-native-ohos/react-native-webview/src/main/cpp" ./webview)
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
+ target_link_libraries(rnoh_app PUBLIC rnoh_webview)
# RNOH_END: manual_package_linking_2
```

打开 `entry/src/main/cpp/PackageProvider.cpp`，添加：

```diff
#include "RNOH/PackageProvider.h"
#include "SamplePackage.h"
+ #include "WebViewPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
      std::make_shared<SamplePackage>(ctx),
+     std::make_shared<WebViewPackage>(ctx)
    };
}
```

### 4. 在 ArkTs 侧引入 webview 组件

找到 **function buildCustomComponent()**，一般位于 `entry/src/main/ets/pages/index.ets` 或 `entry/src/main/ets/rn/LoadBundle.ets`，添加：

```diff
  ...
+ import { WebView, WEB_VIEW } from "@react-native-ohos/react-native-webview"

@Builder
export function buildCustomRNComponent(ctx: ComponentBuilderContext) {
  ...
+ if (ctx.componentName === WEB_VIEW) {
+   WebView({
+     ctx: ctx.rnComponentContext,
+     tag: ctx.tag
+   })
+ }
 ...
}
```

> [!TIP] 本库使用了混合方案，需要添加组件名。

在`entry/src/main/ets/pages/index.ets` 或 `entry/src/main/ets/rn/LoadBundle.ets` 找到常量 `arkTsComponentNames` 在其数组里添加组件名

```diff
const arkTsComponentNames: Array<string> = [
  SampleView.NAME,
  GeneratedSampleView.NAME,
  PropsDisplayer.NAME,
+ WEB_VIEW
  ];
```

### 5. 在 ArkTs 侧引入 WebViewPackage

打开 `entry/src/main/ets/RNPackagesFactory.ts`，添加：

> [!TIP] 版本 6.4.1-0.1.13 及以上需要

```diff
  ...
+ import { WebViewPackage } from '@react-native-ohos/react-native-webview/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
+   new WebViewPackage(ctx)
  ];
}
```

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
import { WebView } from "react-native-webview";

export default function WebViewDemo() {
  return (
      <WebView source={{ uri: "https://reactnative.dev/" }} />
  );
}
```
## 接口说明

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS平台支持 该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

### 属性
| 名称       | 参数类型     | 必填  | 平台  | HarmonyOS平台支持 | 描述 |
|------------|------------|----------------------|------|-----|----------------|
| `source`                                                 | object   | yes  | All  | 部分支持（仅限：**Load uri :** uri  headers  **Static HTML :** html  baseUrl |  加载静态 HTML 或 URI（可带可选头部）到 WebView。 |
| `ref`                                                    |  object   | yes      | All                 | yes | 用于获取组件实例的引用。 |
| `injectedJavaScript?`                                    |  string   | No       | All                 | yes | 设置此属性以提供在文档完成加载后将被注入到网页中的 JavaScript。 |
| `originWhitelist?`                                       |  string[] | No       | iOS,Android,macOS   | No  | 允许导航到的来源字符串列表。          |
| `scalesPageToFit?`                                       |  boolean  | No       | Android             | yes | 控制 web 内容是否缩放以适应视图并允许用户更改比例的布尔值。 |
| `startInLoadingState?`                                   |  boolean  | No       | iOS,Android,macOS   | No  | 布尔值，强制 WebView 在首次加载时显示加载视图。 |
| `style?`                                                 |  Style    | No       | ALL                 | yes | 允许您自定义 WebView 样式的样式对象。 |
| `domStorageEnabled?`                                     |  boolean  | No       | Android             | yes | 控制是否启用 DOM Storage 的布尔值。仅在 Android 和 Harmony 中使用。由于安全和隐私原因，Harmony 中的默认值为   `false`   |
| `javaScriptEnabled?`                                     |  boolean  | No       | All                 | yes | 启用 WebView 中 JavaScript 的布尔值。 |
| `showsHorizontalScrollIndicator?`                        |  boolean  | No       | iOS,Android,macOS   | yes | 布尔值，决定是否在 WebView 中显示水平滚动指示器。 |
| `showsVerticalScrollIndicator`                           |  boolean  | No       | iOS,Android,macOS   | yes | 布尔值，决定是否在 WebView 中显示垂直滚动指示器。 |
| `ignoreSilentHardwareSwitch`                             |  boolean  | No       | iOS                 | yes | 当设置为 true 时，硬件静音开关将被忽略的布尔值。 |
| `cacheEnabled?`                                          |  boolean  | No       | iOS,Android,macOS   | yes | 设置 WebView 是否应使用浏览器缓存。 |
| `cacheMode?`                                             |  string   | No       | Android             | yes | 覆盖缓存的使用方式。  |
| `textZoom?`                                              |  number   | No       | Android             | yes | 如果用户在 Android 和 harmony 系统中设置了自定义字体大小，则 WebView 中的站点界面可能会出现不恰当的缩放。 |
| `incognito?`                                             |  boolean  | NO       | All                 | yes | 在 WebView 生命周期内不存储任何数据。  |
| `mediaPlaybackRequiresUserAction?`                       |  boolean | NO       | iOS,Android,macOS    | yes | 布尔值，用于确定 HTML5 音频和视频是否需要用户点击后才能开始播放。默认值为 `true`。(Android API 最低版本 17) |
| `geolocationEnabled?`                                    |  boolean | NO       | Android             | yes | 设置是否在 `WebView` 中启用地理位置。默认值为 `false`。仅在 Android 中使用。 |
| `fraudulentWebsiteWarningEnabled?`                       |  boolean | NO       | iOS                 | yes (该接口不生效，调用不会产生任何实际效果,非法和欺诈网站是强制启用的，鸿蒙OS当前实现如此。) | 指示 web 视图是否显示可疑欺诈内容（例如恶意软件或网络钓鱼尝试）的警告的布尔值。默认值为 `true`。 (iOS 13+) |
| `userAgent?`                                             |  string | NO       | iOS,Android,macOS   | yes | 为 `WebView` 设置用户代理。 |
| `minimumFontSize?`                                       |  number | No       | Android             | yes | Android 根据此值强制执行最小字体大小。介于 1 和 72 之间的非负整数。超出指定范围的任何数字将被限制。默认值为 8。如果您使用较小的字体大小且难以将整个窗口放在一屏上，请尝试将此值设置为较小的值。 |
| `forceDarkOn?`                                           |  boolean | No       | Android             | yes | 配置深色主题 |
| `injectedJavaScriptBeforeContentLoaded?`                 |  string | No       | iOS,Android,macOS   | yes | 设置此属性以提供在文档元素创建后但其他子资源完成加载之前注入到网页中的 JavaScript。 |
| `automaticallyAdjustContentInsets?`                      | boolean | No       | iOS                 | No |  控制是否调整放置在导航栏、选项卡栏或工具栏后的 web 视图的内容 inset。默认值为 `true` |
| `automaticallyAdjustsScrollIndicatorInsets?`             |  boolean | No       | iOS                 | No | 控制是否调整放置在导航栏、选项卡栏或工具栏后的 web 视图的滚动指示器 inset。默认值为 `false`。(iOS 13+) |
| `injectedJavaScriptBeforeContentLoadedForMainFrameOnly?` |  boolean | No       | iOS                 | No | 如果为 `true`（默认值；Android 为必填），则仅将 `injectedJavaScriptBeforeContentLoaded` 加载到主框架中。 |
| `nativeConfig?`                                          |  object | No       | iOS, Android, macOS | No | 覆盖用于渲染 WebView 的本机组件。启用使用与原始 WebView 相同的 JavaScript 的自定义原生 WebView。 |
| `decelerationRate?`                                      |  number | No       | iOS                 | No | 确定滚动视图在用户抬起手指后减速速度的浮点数。您也可以使用字符串快捷方式 `"normal"` 和 `"fast"`，它们与底层 iOS 匹配。 |
| `javaScriptCanOpenWindowsAutomatically?`                 |  boolean | No       | iOS, Android, macOS | No | 指示 JavaScript 是否可以在没有用户交互的情况下打开窗口的布尔值。默认值为 `false`。 |
| `AndroidLayerType?`                                      |  string | No       | Android             | No | 指定层类型。 |
| `mixedContentMode?`                                      | string | No       | Android             | No | 指定混合内容模式。即 WebView 将允许安全来源加载来自任何其他来源的内容。  |
| `allowsFullscreenVideo?`                                 |  boolean | No | Android          | No | 布尔值，用于确定是否允许在全屏幕中播放视频。默认值为 `false`。 |
| `allowsInlineMediaPlayback?`                             |  boolean | No | iOS | No | 布尔值，用于确定 HTML5 视频是内联播放还是使用本机全屏控制器。默认值为 `false`。 |
| `allowsAirPlayForMediaPlayback?`                         |  boolean | No | iOS and macOS | No | 指定是否允许 AirPlay 的布尔值。默认值为 `false`。 |
| `contentInset?`                                          |  object | No | iOS | No | Web 视图内容相对于滚动视图边缘的 inset 值。默认为 {top: 0, left: 0, bottom: 0, right: 0}。 |
| `contentInsetAdjustmentBehavior?`                        |  string | No | iOS | No | T此属性指定安全区域 inset 如何用于修改滚动视图的内容区域。此属性的默认值为 "never"。可在 iOS 11 及更高版本中使用。默认为 `never`。 |
| `contentMode?`                                           |  string | No | iOS | No | 控制要加载的内容类型。可在 iOS 13 及更高版本中使用。默认为 `recommended`，在 iPhone & iPad Mini 上加载移动内容，在较大的 iPad 上加载桌面内容。 |
| `dataDetectorTypes?`                                     |  string, or array | No | ios | No | 确定在 web 视图的内容中转换为可点击 URL 的数据类型。默认情况下仅检测电话号码。 |
| `setBuiltInZoomControls?`                                |  boolean | No | Android | No | 设置 WebView 是否应使用其内置缩放机制。默认值为 `true`。将此设置为 `false` 将阻止使用捏合手势控制缩放。 |
| `setDisplayZoomControls?`                                | boolean | No | Android | No | 设置 WebView 在使用内置缩放机制（请参阅 `setBuiltInZoomControls`）时是否应显示屏幕上的缩放控件。默认值为 `false`。 |
| `directionalLockEnabled?`                                | boolean | No | iOS | No |  布尔值，用于确定是否在特定方向上禁用滚动。默认值为 `true`。 |
| `allowFileAccessFromFileURLs?`                           |  boolean | No | iOS, Android, macOS | No | 布尔值，用于设置在文件方案 URL 的上下文中运行的 JavaScript 是否应被允许访问其他文件方案 URL 的内容。默认值为 `false`。 |
| `allowUniversalAccessFromFileURLs?`                      | boolean | No | iOS, Android, macOS | No | 布尔值，用于设置是否允许在文件方案URL上下文中运行的JavaScript访问任何来源的内容。包括从其他文件方案URL访问内容。默认值为false。|
| `allowingReadAccessToURL`                                | string | No | iOS and macOS | No | 一个字符串值，表示 WebView 的文件可以在脚本、AJAX 请求和 CSS 导入中引用哪些 URL。仅在使用 `source.uri` 设置为 `'file://'` URL 加载的 WebViews 中使用。如果未提供，则默认只允许对 `source.uri` 本身提供的 URL 进行读取访问。 |
| `keyboardDisplayRequiresUserAction?`                     | boolean | No | iOS and macOS | No | 如果为 `false`，则网页内容可以以编程方式显示键盘。默认值为 `true`。 |
| `hideKeyboardAccessoryView?`                             |  boolean | No | iOS | No | 如果为 `true`，则此操作将隐藏键盘附件视图（< > 和完成）。 |
| `allowsBackForwardNavigationGestures?`                   |  boolean | No | iOS | No | 如果为 `true`，则此操作将能够进行横向滑动手势。默认值为 `false`。 |
| `allowFileAccess?`                                       |  boolean | No | Android | No | 如果为 `true`，则此操作将允许通过 `file://` URI 访问文件系统。默认值为 `false`。 |
| `saveFormDataDisabled?`                                  |  boolean | No | Android | No | 设置 WebView 是否应禁用保存表单数据。默认值为 `false`。此函数自 Android API 级别 26 起没有任何效果，因为此时有一个自动填充功能用于存储表单数据。 |
| `pagingEnabled?`                                         |  boolean | No | iOS | No | 如果此属性的值为 `true`，则当用户滚动时，滚动视图将在滚动视图边界的倍数处停止。默认值为 `false`。 |
| `allowsLinkPreview?`                                     |  boolean | No | iOS and macOS | No | 布尔值，用于确定按下链接时是否显示链接目标的预览。在 iOS 中，此属性仅在支持 3D Touch 的设备上可用。在 iOS 10 及更高版本中，默认值为 `true`；在此之前，默认值为 `false` |
| `sharedCookiesEnabled?`                                  |  boolean | No | iOS and macOS | No | 如果应在 WebView 的每个加载请求中使用来自 `[NSHTTPCookieStorage sharedHTTPCookieStorage]` 的共享 cookie，则设置为 `true`。默认值为 `false`。有关 cookie 的更多信息，请阅读 [指南](https://github.com/react-native-webview/react-native-webview/blob/master/docs/Guide.md#Managing-Cookies) |
| `limitsNavigationsToAppBoundDomains?`                    | boolean | No | iOS | No | 如果为 `true`，则表示向 WebKit 指示 WKWebView 仅导航到绑定到应用的域。仅适用于 iOS 14 或更高版本。 |
| `textInteractionEnabled?`                                | boolean | No | iOS | No | 如果为 `false`，则表示向 WebKit 指示 WKWebView 不会与文本交互，因此不会显示文本选择循环。仅适用于 iOS 14.5 或更高版本。 |
| `suppressMenuItems?`                                     | array of strings | No | iOS | No | 允许从默认上下文菜单中抑制菜单项。 |
| `mediaCapturePermissionGrantType?`                       | string | No | iOS | yes | 此属性指定如何处理媒体捕获权限请求。默认为 `prompt`，导致用户反复被提示。可在 iOS 15 及更高版本中使用。 |
| `autoManageStatusBarEnabled?`                            | boolean | No | iOS | No | 如果设置为 `true`，则状态栏将由 WebView 自动隐藏/显示，具体是在观看全屏视频时。如果为 `false`，则 WebView 不会管理状态栏。默认值为 `true`。 |
| `basicAuthCredential`?                                   | object | No | iOS, Android | No | 指定用于基本身份验证的用户凭据的对象。 |
| `useWebView2?`                                           | boolean | No | Windows | No | 使用 WinUI WebView2 控件代替 WebView 控件作为本机 webview。WebView2 控件是一个使用 Microsoft Edge (Chromium) 渲染引擎渲染 web 内容的 WinUI 控件。该选项可以在运行时切换，并支持快速刷新。 |
| `applicationNameForUserAgent?`                           | string | No | All | yes | 附加到现有 user-agent。设置 `userAgent` 将覆盖此项。 |
| `thirdPartyCookiesEnabled?`                              | boolean | No | All | yes | 用于在 `WebView` 中启用第三方 cookie 的布尔值。仅在 Android Lollipop 及以上版本中使用，因为在 Android Kitkat 及以下版本和 iOS 上，第三方 cookie 默认情况下是启用的。默认值为 `true`。 |
| `menuItems?`                                             | array of objects | No | iOS,Android | yes | 将在选择文本时显示的自定义菜单项对象数组。空数组将抑制菜单 |
| `paymentRequestEnabled<sup>13.15.1+</sup>`               | boolean | No | Android | No | 是否启用了 Payment Request API 的 webview。默认值为 `false`。 |
| `allowsPictureInPictureMediaPlayback<sup>13.15.1+</sup>` | boolean | No | Android | No | 指示 HTML5 视频是否可以画中画播放的布尔值。默认值为 `false`。 |
| `refreshControlLightMode<sup>13.15.1+</sup>`             | boolean | No | iOS | No | (仅限 iOS) 布尔值，用于确定刷新控件颜色是否为白色。默认值为 `false`。 |
| `indicatorStyle <sup>13.15.1+</sup>`                     | string | No | iOS, Android | No | 滚动指示器的颜色样式。 |

### 事件回调
| 名称       | 类型     | 必填  | 平台  | HarmonyOS平台支持 | 描述 |
|------------|------------|----------------------|------|-----|----------------|
| `onScroll?: (event) => void`                                  |  function | No       | iOS and macOS           | yes               | 当在 `WebView` 中触发滚动事件时调用的函数。 |
| `onHttpError?: (event) => void`                               |  function | No       | yes                     | yes               | 当 `WebView` 收到 HTTP 错误时调用的函数。 |
| `onLoadStart?: (event) => void`                               |  function | No       | All                     | yes               | 当 `WebView` 开始加载时调用的函数。  |
| `onLoad?: (event) => void`                                    |  function | No       | All                     | yes               | 当 `WebView` 完成加载时调用的函数。 |
| `onOpenWindow?`                                               |  function | No       | iOS, Android, macOS     | No                | 当 `WebView` 应该打开新窗口时调用的函数。 |
| `onLoadEnd?: (event) => void`                                 |  function | No       | All                     | yes               | 当 WebView 加载成功或失败时调用的函数。 |
| `onLoadProgress?: (event) => void`                            |  function | No       | All                     | yes               | 当 `WebView` 正在加载时调用的函数。       |
| `onMessage?: (event) => void`                                 |  function | No       | iOS,Android,macOS       | yes               | 当网页通过 window.ReactNativeWebView.postMessage 调用时触发的函数。 |
| `onShouldStartLoadWithRequest?: (event) => void` | function | No       | iOS,Android,macOS       | yes               | 允许自定义处理任何 WebView 请求的函数。此功能需要与工作线程结合使用，相关配置可根据[工作线程](https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/TurboModule.md#%E8%AE%BE%E7%BD%AE%E8%87%AA%E5%AE%9A%E4%B9%89turbomodule%E8%BF%90%E8%A1%8C%E5%9C%A8worker%E7%BA%BF%E7%A8%8B)的第三步进行设置。|
| `onContentProcessDidTerminate: (event) => void`               |  function | No       | iOS and macOS WKWebView | No                | 当 `WebView` 内容进程被终止时调用的函数。 |
| `renderLoading?`                                              |  function | No       | iOS, Android, macOS     | No                | 返回加载指示器的函数。只有将 `startInLoadingState` 属性设置为 `true` 时才能使用此属性。|
| `onCustomMenuSelection?`                                      |  function | No       | iOS, Android            | yes               | 当自定义菜单项被选中时调用的函数。它会收到一个包含三个自定义键 (`label`、`key` 和 `selectedText`) 的原生事件。 |
| `onNavigationStateChange?: (event) => void`                   |  function | No       | iOS, Android            | yes               | 当 `WebView` 加载开始或结束时调用的函数。 |
| `onError: (event) => void`      |  function | NO       | iOS,Android            | yes               | 用于处理加载错误的回调函数。 |
| `onLoadSubResourceError: (event) => void <sup>13.16.1+</sup>` |  function | No       | Android            | yes               | 用于处理子资源 SSL 错误的函数。 |

### 静态方法
| 名称       | 类型     | 必填  | 平台  | HarmonyOS平台支持 | 描述 |
|------------|------------|----------------------|------|-----|----------------|
| `goForward()`                      |  function | No       | All      | yes               | 前进 WebView 历史中的一页。               |
| `goBack()`                         |  function | No       | All      | yes               | 后退 WebView 历史中的一页。                  |
| `reload()`                         |  function | No       | All      | yes               | 重新加载当前页面。                                       |
| `stopLoading()`                    |  function | No       | All      | yes               | 停止加载当前页面。                               |
| `injectJavaScript(script: string)` |  function | No       | All      | yes               | 此函数对应于 Apple 的恢复用户界面 ForPictureInPictureStop 的完成处理程序。重要：此函数必须在调用 onRestoreUserInterfaceForPictureInPictureStop 之后调用。 |
| `requestFocus()`                   |  function | No       | All      | yes               | 请求 webView 获取焦点。|
| `postMessage(data:string)`         |  function | No       | All      | yes               | 向 WebView 发送消息，由 `onMessage` 处理。          |
| `clearFormData()`                  |  function | No       | Android  | No                | 如果存在，则移除当前聚焦表单字段的自动完成弹出框。 |
| `clearCache(status:boolean)`       |  function | No       | All      | yes               | 清除资源缓存。注意，缓存是按应用程序的，因此这将清除所有使用的 WebView 的缓存。 |
| `clearHistory()`                   |  function | No       | Android  | yes               | 告诉此 WebView 清除其内部的前进/后退列表。  |

## 遗留问题

- [ ]  webview 部分属性未实现 HarmonyOS 化[issue#17](https://gitcode.com/openharmony-sig/rntpc_react-native-webview/issues/17)
- [ ]  webview 部分属性未实现 HarmonyOS 化[issue#200](https://github.com/react-native-oh-library/react-native-webview/issues/200)
- [ ]  V13.15.1 新增属性未实现 HarmonyOS 化[issue#2](https://gitcode.com/openharmony-sig/rntpc_react-native-webview/issues/2)
- [X]  中文乱码[issue#18](https://github.com/react-native-oh-library/react-native-webview/issues/18)

## 其他
  
## 目录结构
````
/rntpc_react-native-webview     # 项目根目录
├── example/                    # 示例工程
├── harmony/                    # 鸿蒙适配代码
│   └── rn_webview.har          # Har包
│   └── rn_webview/
│       ├── src/main/ets/       # 功能实现代码
│       └── Index.ets           # 入口文件
├── src/                        
│   ├── index.ts                # 主入口文件
│   ├── NativeRNCWebViewModule.ts  # 模块扩展
│   ├── RNCWebViewNativeComponent.ts  # 定义原生视图组件
│   ├── WebView.harmony.tsx     # 平台特定入口
│   ├── NativeRNCWebView.ts     # 声明接口
│   └── WebView.tsx          
├── index.d.ts                  # 类型文件
├── README.md                   # 使用文档
└── package.json                # 包配置
````
  
## 贡献代码

使用过程中发现任何问题都可以提交 [Issue](https://gitcode.com/CPF-RN/rntpc_react-native-webview/issues)，当然，也非常欢迎提交 [PR](https://gitcode.com/CPF-RN/rntpc_react-native-webview/pulls) 。
  
## 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/react-native-webview/react-native-webview/blob/master/LICENSE) ，请自由地享受和参与开源。
