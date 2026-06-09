> Template version: v0.4.1

# <center>react-native-webview</center>

This project is based on [react-native-webview](https://github.com/react-native-webview/react-native-webview) develop.

| Name | Version | Release Information | Supported RN Version | Supported Autolink | Compile API Version | Community Baseline Version | npm Address     |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-webview  | ~13.15.1    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-webview/releases) | 0.61.* | No  | API12+ | 13.15.0 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-webview) |


## Introduction

react-native-webview is a modern, cross-platform React Native component for embedding web content in an application, serving as a replacement for the official built-in WebView component.

## Installation and Usage

Projects using the RNOH0.61 framework need to be configured according to this document. RNOH0.61 Framework Guidance Document: https://gitcode.com/CPF-RN/usage-docs/blob/br_rnoh0.61/en/rnoh0.61_usage.md

Go to the project directory and execute the following instruction:

**npm**

```bash
npm install @react-native-ohos/react-native-webview
```

**yarn**

```bash
yarn add @react-native-ohos/react-native-webview
```

## Link

|                                      | Supported Autolink	 | Supported RN Version |
|--------------------------------------|-----------------|------------|
| ~ 13.15.1                            |  No             |  0.61      |

Projects using AutoLink need to be configured according to this document, AutoLink framework guide:https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

If the version you are using supports Autolink and the project has integrated Autolink, you can skip the ManualLink configuration.

Open the `harmony` directory of the HarmonyOS project in DevEco Studio.

### 1. Overrides RN SDK

To ensure the project relies on the same version of the RN SDK, you need to add an `overrides` field in the project's root `oh-package.json5` file, specifying the RN SDK version to be used. The replacement version can be a specific version number, a semver range, or a locally available HAR package or source directory.

For more information about the purpose of this field, please refer to the [official documentation](https://developer.huawei.com/consumer/en/doc/harmonyos-guides-V5/ide-oh-package-json5-V5#en-us_topic_0000001792256137_overrides).

```json
{
  "overrides": {
    "@rnoh/react-native-openharmony": "^0.77.64" // ohpm version
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony.har" // a locally available HAR package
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
    "@react-native-ohos/react-native-webview": "file:../../node_modules/@react-native-ohos/react-native-webview/harmony/rn_webview.har"  
  }
```
Click the `sync` button in the upper right corner.

Alternatively, run the following instruction on the terminal:

```bash
cd entry
ohpm install
```

Method 2: Directly link to the source code.

> [!TIP] For details, see [Directly Linking Source Code](/link-source-code.md).

### 3. Configuring CMakeLists and Introducing WebViewPackage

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
Open `entry/src/main/cpp/PackageProvider.cpp` and add the following code:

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

### 4. Introduce webview component on ArkTs side

Find **function buildCustoms Component ()**, usually located in ` entry/src/main/ets/pages/index. ets ` or ` entry/src/main/ets/rn/LoadBundle. ets `, and add:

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

> [!TIP] This library uses a mixed scheme and requires adding component names.

Find the constant `arkTsWidgetNames` in` entry/src/main/ets/pages/index. ets` or `entry/src/main/ets/rn/LoadBundle. ets` and add the component name to its array

```diff
const arkTsComponentNames: Array<string> = [
  SampleView.NAME,
  GeneratedSampleView.NAME,
  PropsDisplayer.NAME,
+ WEB_VIEW
  ];
```

### 5. Introduce WebViewPackage on the ArkTs side

Open the `entry/src/main/ets/RNPackagesFactory.ts` file and add the following code:

```diff
  ...
+ import { WebViewPackage } from '@react-native-ohos/react-native-webview/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
+   new WebViewPackage(ctx)
  ];
}
```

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

The content of this document has been validated based on the following versions:

1. RNOH: 0.61; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

## Usage example
The following code shows the basic use scenario of the repository:

> [!WARNING] The name of the imported repository remains unchanged.

```javascript
import { WebView } from "react-native-webview";

export default function WebViewDemo() {
  return (
      <WebView source={{ uri: "https://reactnative.dev/" }} />
  );
}
```
## Interface Description

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

### Attribute
| Name       | Type     | Required  | Platform  | HarmonyOS Support | Description |
|------------|------------|----------------------|------|-----|----------------|
| `source`                                                 | object   | yes  | All  | partially (Only of:  **Load uri :** uri  headers  **Static HTML :** html  baseUrl) |  Loads static HTML or a URI (with optional headers) in the WebView |
| `ref`                                                    |  object   | yes      | All                 | yes  | Used to get a reference to a component instance |
| `injectedJavaScript?`                                    |  string   | No       | All                 | yes  | Set this to provide JavaScript that will be injected into the web page after the document finishes loading |
| `originWhitelist?`                                       |  string[] | No       | iOS,Android,macOS   | No   | List of origin strings to allow being navigated to.          |
| `scalesPageToFit?`                                       |  boolean  | No       | Android             | yes  | Boolean that controls whether the web content is scaled to fit the view and enables the user to change the scale. |
| `startInLoadingState?`                                   |  boolean  | No       | iOS,Android,macOS   | No   | Boolean value that forces the WebView to show the loading view on the first load. |
| `style?`                                                 |  Style    | No       | ALL                 | yes  | A style object that allow you to customize the WebView style. |
| `domStorageEnabled?`                                     |  boolean  | No       | Android   | yes   | Boolean value to control whether DOM Storage is enabled. Used only in Android and Harmony. Due to security and privacy reasons, the default value in Harmony is   `false`  |
| `javaScriptEnabled?`                                     |  boolean  | No       | All                 | yes | Boolean value to enable JavaScript in the WebView. |
| `showsHorizontalScrollIndicator?`                        |  boolean  | No       | iOS,Android,macOS   | yes | Boolean value that determines whether a horizontal scroll indicator is shown in the WebView. |
| `showsVerticalScrollIndicator`                           |  boolean  | No       | iOS,Android,macOS   | yes | Boolean value that determines whether a vertical scroll indicator is shown in the WebView. |
| `ignoreSilentHardwareSwitch`                             |  boolean  | No       | iOS                 | yes | Boolean value that When set to true the hardware silent switch is ignored. |
| `cacheEnabled?`                                          |  boolean  | No       | iOS,Android,macOS   | yes | Sets whether WebView should use browser caching. |
| `cacheMode?`                                             |  string   | No       | Android             | yes | Overrides the way the cache is used.  |
| `textZoom?`                                              |  number   | No       | Android             | yes | If the user has set a custom font size in the Android and harmony system, an undesirable scale of the site interface in WebView occurs. |
| `incognito?`                                             |  boolean  | No       | All                 | yes | Does not store any data within the lifetime of the WebView.  |
| `mediaPlaybackRequiresUserAction?`                       |  boolean | No       | iOS,Android,macOS    | yes | Boolean that determines whether HTML5 audio and video requires the user to tap them before they start playing. The default value is `true`. (Android API minimum version 17). |
| `geolocationEnabled?`                                    |  boolean | No       | Android             | yes | Set whether Geolocation is enabled in the `WebView`. The default value is `false`. Used only in Android. |
| `fraudulentWebsiteWarningEnabled?`                       |  boolean | No       | iOS                 | yes (This interface is not effective, and calling it will not produce any actual effect. Illegal and fraudulent websites are forcibly enabled, which is currently implemented by HarmonyOS.) | A Boolean value that indicates whether the web view shows warnings for suspected fraudulent content, such as malware or phishing attempts. The default value is `true`. (iOS 13+) |
| `userAgent?`                                             |  string | No       | iOS,Android,macOS   | yes | Sets the user-agent for the `WebView`. |
| `minimumFontSize?`                                       |  number | No       | Android             | yes | Android enforces a minimum font size based on this value. A non-negative integer between 1 and 72. Any number outside the specified range will be pinned. Default value is 8. If you are using smaller font sizes and are having trouble fitting the whole window onto one screen, try setting this to a smaller value. |
| `forceDarkOn?`                                           |  boolean | No       | Android             | yes | Configuring Dark Theme |
| `injectedJavaScriptBeforeContentLoaded?`                 |  string | No       | iOS,Android,macOS   | yes | Set this to provide JavaScript that will be injected into the web page after the document element is created, but before other subresources finish loading. |
| `automaticallyAdjustContentInsets?`                      | boolean | No       | iOS                 | No |  Controls whether to adjust the content inset for web views that are placed behind a navigation bar, tab bar, or toolbar. The default value is `true` |
| `automaticallyAdjustsScrollIndicatorInsets?`             |  boolean | No       | iOS                 | No | Controls whether to adjust the scroll indicator inset for web views that are placed behind a navigation bar, tab bar, or toolbar. The default value `false`. (iOS 13+) |
| `injectedJavaScriptBeforeContentLoadedForMainFrameOnly?` |  boolean | No       | iOS                 | No | If `true` (default; mandatory for Android), loads the `injectedJavaScriptBeforeContentLoaded` only into the main frame. |
| `nativeConfig?`                                          |  object | No       | iOS, Android, macOS | No | Override the native component used to render the WebView. Enables a custom native WebView which uses the same JavaScript as the original WebView. |
| `decelerationRate?`                                      |  number | No       | iOS                 | No | A floating-point number that determines how quickly the scroll view decelerates after the user lifts their finger. You may also use the string shortcuts `"normal"` and `"fast"` which match the underlying iOS |
| `javaScriptCanOpenWindowsAutomatically?`                 |  boolean | No       | iOS, Android, macOS | No | A Boolean value indicating whether JavaScript can open windows without user interaction. The default value is `false`. |
| `AndroidLayerType?`                                      |  string | No       | Android             | No | Specifies the layer type. |
| `mixedContentMode?`                                      | string | No       | Android             | No | Specifies the mixed content mode. i.e WebView will allow a secure origin to load content from any other origin.  |
| `allowsFullscreenVideo?`                                 |  boolean | No | Android          | No | Boolean that determines whether videos are allowed to be played in fullscreen. The default value is false. |
| `allowsInlineMediaPlayback?`                             |  boolean | No | iOS | No | Boolean that determines whether HTML5 videos play inline or use the native full-screen controller. The default value is `false`. |
| `allowsAirPlayForMediaPlayback?`                         |  boolean | No | iOS and macOS | No | A Boolean value indicating whether AirPlay is allowed. The default value is `false`. |
| `contentInset?`                                          |  object | No | iOS | No | The amount by which the web view content is inset from the edges of the scroll view. Defaults to {top: 0, left: 0, bottom: 0, right: 0}. |
| `contentInsetAdjustmentBehavior?`                        |  string | No | iOS | No | This property specifies how the safe area insets are used to modify the content area of the scroll view. The default value of this property is "never". Available on iOS 11 and later. Defaults to `never`. |
| `contentMode?`                                           |  string | No | iOS | No | Controls the type of content to load. Available on iOS 13 and later. Defaults to `recommended`, which loads mobile content on iPhone & iPad Mini but desktop content on larger iPads. |
| `dataDetectorTypes?`                                     |  string, or array | No | ios | No | Determines the types of data converted to clickable URLs in the web view's content. By default only phone numbers are detected. |
| `setBuiltInZoomControls?`                                |  boolean | No | Android | No | Sets whether the WebView should use its built-in zoom mechanisms. The default value is `true`. Setting this to `false` will prevent the use of a pinch gesture to control zooming. |
| `setDisplayZoomControls?`                                | boolean | No | Android | No | Sets whether the WebView should display on-screen zoom controls when using the built-in zoom mechanisms (see `setBuiltInZoomControls`). The default value is `false`. |
| `directionalLockEnabled?`                                | boolean | No | iOS | No |  A Boolean value that determines whether scrolling is disabled in a particular direction. The default value is `true`. |
| `allowFileAccessFromFileURLs?`                           |  boolean | No | iOS, Android, macOS | No | Boolean that sets whether JavaScript running in the context of a file scheme URL should be allowed to access content from other file scheme URLs. The default value is `false`. |
| `allowUniversalAccessFromFileURLs?`                      | boolean | No | iOS, Android, macOS | No | Boolean that sets whether JavaScript running in the context of a file scheme URL should be allowed to access content from any origin. Including accessing content from other file scheme URLs. The default value is false.|
| `allowingReadAccessToURL`                                | string | No | iOS and macOS | No | A String value that indicates which URLs the WebView's file can then reference in scripts, AJAX requests, and CSS imports. This is only used in for WebViews that are loaded with a `source.uri` set to a `'file://'` URL. If not provided, the default is to only allow read access to the URL provided in `source.uri` itself. |
| `keyboardDisplayRequiresUserAction?`                     | boolean | No | iOS and macOS | No | If `false`, web content can programmatically display the keyboard. The default value is `true`. |
| `hideKeyboardAccessoryView?`                             |  boolean | No | iOS | No | If `true`, this will hide the keyboard accessory view (< > and Done). |
| `allowsBackForwardNavigationGestures?`                   |  boolean | No | iOS | No | If `true`, this will be able horizontal swipe gestures. The default value is `false`. |
| `allowFileAccess?`                                       |  boolean | No | Android | No | If `true`, this will allow access to the file system via `file://` URI's. The default value is `false`. |
| `saveFormDataDisabled?`                                  |  boolean | No | Android | No | Sets whether the WebView should disable saving form data. The default value is `false`. This function does not have any effect from Android API level 26 onwards as there is an Autofill feature which stores form data. |
| `pagingEnabled?`                                         |  boolean | No | iOS | No | If the value of this property is `true`, the scroll view stops on multiples of the scroll view’s bounds when the user scrolls. The default value is `false`. |
| `allowsLinkPreview?`                                     |  boolean | No | iOS and macOS | No | A Boolean value that determines whether pressing on a link displays a preview of the destination for the link. In iOS this property is available on devices that support 3D Touch. In iOS 10 and later, the default value is `true`; before that, the default value is `false` |
| `sharedCookiesEnabled?`                                  |  boolean | No | iOS and macOS | No | Set `true` if shared cookies from `[NSHTTPCookieStorage sharedHTTPCookieStorage]` should be used for every load request in the WebView. The default value is `false`. For more on cookies, read the [Guide](https://github.com/react-native-webview/react-native-webview/blob/master/docs/Guide.md#Managing-Cookies) |
| `limitsNavigationsToAppBoundDomains?`                    | boolean | No | iOS | No | If `true` indicates to WebKit that a WKWebView will only navigate to app-bound domains. Only applicable for iOS 14 or greater. |
| `textInteractionEnabled?`                                | boolean | No | iOS | No | If false indicates to WebKit that a WKWebView will not interact with text, thus not showing a text selection loop. Only applicable for iOS 14.5 or greater. |
| `suppressMenuItems?`                                     | array of strings | No | iOS | No | Allows to suppress menu item from the default context menu. |
| `mediaCapturePermissionGrantType?`                       | string | No | iOS | yes | This property specifies how to handle media capture permission requests. Defaults to `prompt`, resulting in the user being prompted repeatedly. Available on iOS 15 and later. |
| `autoManageStatusBarEnabled?`                            | boolean | No | iOS | No | If set to `true`, the status bar will be automatically hidden/shown by WebView, specifically when full screen video is being watched. If `false`, WebView will not manage the status bar at all. The default value is `true`. |
| `basicAuthCredential`?                                   | object | No | iOS, Android | No | object that specifies the credentials of a user to be used for basic authentication. |
| `useWebView2?`                                           | boolean | No | Windows | No | Use WinUI WebView2 control instead of WebView control as the native webview. The WebView2 control is a WinUI control that renders web content using the Microsoft Edge (Chromium) rendering engine. Option can be toggled at runtime and supports Fast Refresh. |
| `applicationNameForUserAgent?`                           | string | No | All | yes | Append to the existing user-agent. Setting `userAgent` will override this. |
| `thirdPartyCookiesEnabled?`                              | boolean | No | All | yes | Boolean value to enable third party cookies in the `WebView`. Used on Android Lollipop and above only as third party cookies are enabled by default on Android Kitkat and below and on iOS. The default value is `true`. |
| `menuItems?`                                             | array of objects | No | iOS,Android | yes | An array of custom menu item objects that will be shown when selecting text. An empty array will suppress the menu |
| `paymentRequestEnabled<sup>13.15.1+</sup>`               | boolean | No | Android | No | Whether or not the webview has the Payment Request API enabled.The default value is `false`. |
| `allowsPictureInPictureMediaPlayback<sup>13.15.1+</sup>` | boolean | No | Android | No | Boolean value that indicates whether HTML5 videos can play Picture in Picture.The default value is `false`. |
| `refreshControlLightMode<sup>13.15.1+</sup>`             | boolean | No | iOS | No | (ios only) Boolean value that determines whether the refresh control color is white or not.The default value is `false`. |
| `indicatorStyle <sup>13.15.1+</sup>`                     | string | No | iOS, Android | No | The colorstyle of the scroll indicator. |     

### Event callback

| Name       | Type     | Required  | Platform  | HarmonyOS Support | Description |
|------------|------------|----------------------|------|-----|----------------|
| `onScroll?: (event) => void`                                  |  function | No       | iOS and macOS           | yes               | Function that is invoked when the scroll event is fired in the `WebView`. |
| `onHttpError?: (event) => void`                               |  function | No       | yes                     | yes               | Function that is invoked when the `WebView` receives an http error. |
| `onLoadStart?: (event) => void`                               |  function | No       | All                     | yes               | Function that is invoked when the `WebView` starts loading.  |
| `onLoad?: (event) => void`                                    |  function | No       | All                     | yes               | Function that is invoked when the `WebView` has finished loading. |
| `onOpenWindow?`                                               |  function | No       | iOS, Android, macOS     | No                | Function that is invoked when the `WebView` should open a new window. |
| `onLoadEnd?: (event) => void`                                 |  function | No       | All                     | yes               | Function that is invoked when the WebView load succeeds or fails used. |
| `onLoadProgress?: (event) => void`                            |  function | No       | All                     | yes               | Function that is invoked when the WebView is loading.        |
| `onMessage?: (event) => void`                                 |  function | No       | iOS,Android,macOS       | yes               | Function that is invoked when the webview calls window.ReactNativeWebView.postMessage. |
| `onShouldStartLoadWithRequest?: (event) => void` | function | No       | iOS,Android,macOS       | yes               | Function that allows custom handling of any web view requests. This feature needs to be used in conjunction with worker threads, and the relevant configuration can be set according to step three of [the worker threads](https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/TurboModule.md#%E8%AE%BE%E7%BD%AE%E8%87%AA%E5%AE%9A%E4%B9%89turbomodule%E8%BF%90%E8%A1%8C%E5%9C%A8worker%E7%BA%BF%E7%A8%8B).|
| `onContentProcessDidTerminate: (event) => void`               |  function | No       | iOS and macOS WKWebView | No                | Function that is invoked when the `WebView` content process is terminated. |
| `renderLoading?`                                              |  function | No       | iOS, Android, macOS     | No                | Function that returns a loading indicator. The `startInLoadingState` prop must be set to `true` in order to use this prop. |
| `onCustomMenuSelection?`                                      |  function | NO       | iOS, Android            | yes               | Function called when a custom menu item is selected. It receives a Native event, which includes three custom keys: `label`, `key` and `selectedText`. |
| `onNavigationStateChange?: (event) => void`                   |  function | NO       | iOS, Android            | yes               | Function that is invoked when the WebView loading starts or ends. |
| `onError: (event) => void`      |  function | NO       | iOS,Android            | yes               | Callback function for handling load errors. |
| `onLoadSubResourceError: (event) => void <sup>13.16.1+</sup>` |  function | NO       | Android            | yes               | Function that is sub resource SSL error handling. |

### Static method

| Name       | Type     | Required  | Platform  | HarmonyOS Support | Description |
|------------|------------|----------------------|------|-----|----------------|
| `goForward()`                      |  function | No       | All      | yes               | Go forward one page in the web view's history.               |
| `goBack()`                         |  function | No       | All      | yes               | Go back one page in the web view's history.                  |
| `reload()`                         |  function | No       | All      | yes               | Reloads the current page.                                    |
| `stopLoading()`                    |  function | No       | All      | yes               | Stop loading the current page.                               |
| `injectJavaScript(script: string)` |  function | No       | All      | yes               | This function corresponds to the completion handler in Apple's recovery user interface ForPictureInPictureStop. IMPORTANT: This function must be called after calling onRestoreUserInterfaceForPictureInPictureStop. |
| `requestFocus()`                   |  function | No       | All      | yes               | Request the webView to ask for focus. |
| `postMessage(data:string)`         |  function | No       | All      | yes               |  Post a message to WebView, handled by `onMessage`.           |
| `clearFormData()`                  |  function | No       | Android  | No                | Removes the autocomplete popup from the currently focused form field, if present. |
| `clearCache(status:boolean)`       |  function | No       | All      | yes               | Clears the resource cache. Note that the cache is per-application, so this will clear the cache for all WebViews used. |
| `clearHistory()`                   |  function | No       | Android  | yes               | Tells this WebView to clear its internal back/forward list.  |

## Known Issues

- [ ]  webview 部分属性未实现 HarmonyOS 化[issue#17](https://gitcode.com/openharmony-sig/rntpc_react-native-webview/issues/17)
- [ ]  webview 部分属性未实现 HarmonyOS 化[issue#200](https://github.com/react-native-oh-library/react-native-webview/issues/200)
- [ ]  V13.15.1 新增属性未实现 HarmonyOS 化[issue#2](https://gitcode.com/openharmony-sig/rntpc_react-native-webview/issues/2)
- [X]  中文乱码[issue#18](https://github.com/react-native-oh-library/react-native-webview/issues/18)

## Other
  
## Directory Structure
````
/rntpc_react-native-webview     # Project root directory
├── example/                    # Example Project
├── harmony/                    # HarmonyOS Adaptation Code
│   └── rn_webview.har          # Har package
│   └── rn_webview/
│       ├── src/main/ets/       # Function Implementation Code
│       └── Index.ets           # Entry file
├── src/                        
│   ├── index.ts                # Main entrance file
│   ├── NativeRNCWebViewModule.ts  # Module Extension
│   ├── RNCWebViewNativeComponent.ts  # Define native view components
│   ├── WebView.harmony.tsx     # Platform specific entrance
│   ├── NativeRNCWebView.ts     # Declaration Interface
│   └── WebView.tsx          
├── index.d.ts                  # Type file
├── README.md                   # User Manual
└── package.json                # Package Configuration
````
  
## Contribution code

Any issues found during use can be submitted as an [Issue](https://gitcode.com/CPF-RN/rntpc_react-native-webview/issues), and of course, [PR](https://gitcode.com/CPF-RN/rntpc_react-native-webview/pulls) submissions are also welcome.
  
## License

This project is based on [The MIT License (MIT)](https://github.com/react-native-webview/react-native-webview/blob/master/LICENSE)，Please enjoy and participate freely in open source.