> 模板版本：v0.2.2

<p align="center">
  <h1 align="center"> <code>react-native-context-menu-view</code> </h1>
</p>
<p align="center">
    <a href="https://github.com/mpiannucci/react-native-context-menu-view">
        <img src="https://img.shields.io/badge/platforms-android%20|%20ios%20|%20harmony%20-lightgrey.svg" alt="Supported platforms" />
    </a>
    <a href="https://github.com/mpiannucci/react-native-context-menu-view/blob/main/LICENSE">
        <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License" />
    </a>
</p>

本项目基于 [原库react-native-context-menu-view](https://github.com/react-native-oh-library/react-native-context-menu-view) 开发。

该第三方库的仓库支持直接从 npm 下载，新的包名为：@react-native-ohos/react-native-context-menu-view  版本所属关系如下：
| 三方库名称    | 三方库版本    | 发布信息     | 支持RN版本    | Autolink     | 编译API版本     | 社区基线版本    | npm地址                |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-context-menu-view | ~1.20.0    | [Github Releases](https://github.com/react-native-oh-library/react-native-context-menu-view/releases) | 0.82.* | 是 | API12+ | 1.21.0 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-context-menu-view?activeTab=versions) |
| @react-native-ohos/react-native-context-menu-view | ~1.19.1    | [Github Releases](https://github.com/react-native-oh-library/react-native-context-menu-view/releases) | 0.77.* | 否 | API12+ | 1.19.0 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-context-menu-view?activeTab=versions) |
| @react-native-ohos/react-native-context-menu-view | ~1.16.1    | [Github Releases](https://github.com/react-native-oh-library/react-native-context-menu-view/releases) | 0.72.* | 是 | API12+ | 1.16.0 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-context-menu-view?activeTab=versions) |
| @react-native-oh-tpl/react-native-context-menu-view | <= 1.16.0-0.0.6@deprecated  | [Github Releases(deprecated)](https://github.com/react-native-oh-library/react-native-context-menu-view/releases) | 0.72.*      | 否 | API12+ | 1.16.0 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-context-menu-view) |

## 1. 安装与使用

进入到工程目录并输入以下命令：

<!-- tabs:start -->

#### **npm**

```bash
npm install @react-native-ohos/react-native-context-menu-view
```

#### **yarn**

```bash
yarn add @react-native-ohos/react-native-context-menu-view
```

<!-- tabs:end -->

下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名不变。

```js
import ContextMenu from "react-native-context-menu-view";

const Example = () => {
  return (
    <ContextMenu
      actions={[{ title: "Title 1" }, { title: "Title 2" }]}
      onPress={(e) => {
        console.warn(
          `Pressed ${e.nativeEvent.name} at index ${e.nativeEvent.index}`
        );
      }}
    >
      <View style={styles.yourOwnStyles} />
    </ContextMenu>
  );
};
```

## 2. Link
|                                      | 是否支持autolink | RN框架版本 |
|--------------------------------------|------------------|-----------|
| ~1.20.0                              |  Yes              |  0.82     |
| ~1.19.1                              |  No              |  0.77     |
| ~1.16.1                              |  Yes             |  0.72     |
| <= 1.16.0-0.0.6@deprecated           |  No              |  0.72     |

使用AutoLink的工程需要根据该文档配置，Autolink框架指导文档：https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

如您使用的版本支持 Autolink，并且工程已接入 Autolink，可跳过ManualLink配置。
<details>
  <summary>ManualLink: 此步骤为手动配置原生依赖项的指导</summary>

首先需要使用 DevEco Studio 打开项目里的 HarmonyOS 工程 `harmony`。

### 2.1 在工程根目录的 `oh-package.json5` 添加 overrides 字段

```json
{
  ...
  "overrides": {
    "@rnoh/react-native-openharmony" : "./react_native_openharmony"
  }
}
```

### 2.2 引入原生端代码

目前有两种方法：

1. 通过 har 包引入（在 IDE 完善相关功能后该方法会被遗弃，目前首选此方法）；
2. 直接链接源码。

方法一：通过 har 包引入（推荐）

> [!TIP] har 包位于三方库安装路径的 `harmony` 文件夹下。

打开 `entry/oh-package.json5`，添加以下依赖

```json
"dependencies": {
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony",
    "@react-native-ohos/react-native-context-menu-view": "file:../../node_modules/@react-native-ohos/react-native-context-menu-view/harmony/context_menu.har"
  }
```

点击右上角的 `sync` 按钮

或者在终端执行：

```bash
cd entry
ohpm install
```

方法二：直接链接源码

> [!TIP] 如需使用直接链接源码，请参考[直接链接源码说明](/link-source-code.md)

### 2.3 配置 CMakeLists 和引入 ContextMenuPackage

> 若使用的是 <= 1.16.0-0.0.6 版本，请跳过本章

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

+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-context-menu-view/src/main/cpp" ./context_menu)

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
+ target_link_libraries(rnoh_app PUBLIC rnoh_context_menu)
# RNOH_END: manual_package_linking_2
```

打开 `entry/src/main/cpp/PackageProvider.cpp`，添加：

```diff
#include "RNOH/PackageProvider.h"
#include "generated/RNOHGeneratedPackage.h"
#include "SamplePackage.h"
+ #include "ContextMenuPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
        std::make_shared<RNOHGeneratedPackage>(ctx),
        std::make_shared<SamplePackage>(ctx),
+       std::make_shared<ContextMenuPackage>(ctx),
    };
}
```

### 2.4 在 ArkTs 侧引入 ContextMenuPackage

打开 `entry/src/main/ets/RNPackagesFactory.ets`，添加：

```diff
  ...
+ import {ContextMenuPackage} from '@react-native-ohos/react-native-context-menu-view/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
    new SamplePackage(ctx),
+   new ContextMenuPackage(ctx)
  ];
}
```
</details>

## 2.5 运行

点击右上角的 `sync` 按钮

或者在终端执行：

```bash
cd entry
ohpm install
```

然后编译、运行即可。

## 3. 约束与限制

### 3.1 兼容性

要使用此库，需要使用正确的 React-Native 和 RNOH 版本。另外，还需要使用配套的 DevEco Studio 和 手机 ROM。

在以下版本验证通过：

1. RNOH: 0.72.96; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
2. RNOH: 0.72.33; SDK: HarmonyOS NEXT B1; IDE: DevEco Studio: 5.0.3.900; ROM: Next.0.0.71;
3. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
4. RNOH: 0.82.7; SDK: HarmonyOS 6.0.1 Release SDK; IDE: DevEco Studio 6.0.1 Release; ROM:6.0.0.328 SP26;

## 4. 属性

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

| Name                                      | Description                                                  | Type     | Required | Platform               | HarmonyOS Support |
| ----------------------------------------- | ------------------------------------------------------------ | -------- | -------- | ---------------------- | ----------------- |
| title                                     | The title above the popup menu.                              | string   | no       | Android/iOS            | yes               |
| actions                                   | Menu props.                                                  | array    | no       | Android(partially)/iOS | partially         |
| previewBackgroundColor                    | The background color of the preview.                         | string   | no       | NA                     | no                |
| dropdownMenuMode                          | When set to true, the context menu is triggered with a single tap instead of a long press. | boolean  | no       | Android/iOS            | yes               |
| disabled                                  | Disable menu interaction.                                    | boolean  | no       | Android/iOS            | yes               |
| onPress                                   | When the popup is opened and the user picks an option.       | callback | no       | Android/iOS            | yes               |
| onPreviewPress                            | When the context menu preview is tapped.                     | callback | no       | iOS                    | no                |
| onCancel                                  | When the popup is opened and the user cancels.               | callback | no       | Android/iOS            | yes               |
| fontName<sup>1.19.1+</sup>                | Custom font name to use for menu items.  The font must be available in your app's font resources. | string   | no       | Android                | yes               |
| borderRadius<sup>1.19.1+</sup>            | Sets the border radius for all corners of  the preview. Can be overridden by individual corner settings. | number   | no       | iOS                    | no                |
| borderTopLeftRadius<sup>1.19.1+</sup>     | Sets the border radius specifically for  the top left corner of the preview. | number   | no       | iOS                    | no                |
| borderTopRightRadius<sup>1.19.1+</sup>    | Sets the border radius specifically for  the top right corner of the preview. | number   | no       | iOS                    | no                |
| borderBottomRightRadius<sup>1.19.1+</sup> | Sets the border radius specifically for  the bottom right corner of the preview. | number   | no       | iOS                    | no                |
| borderBottomLeftRadius<sup>1.19.1+</sup>  | Sets the border radius specifically for  the bottom left corner of the preview. | number   | no       | iOS                    | no                |
| disableShadow<sup>1.19.1+</sup>           | When set to true, removes the shadow from  the preview. Default is false. | boolean  | no       | iOS                    | no                |

## actions

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

| Name                         | Description                                                  | Type    | Required | Platform    | HarmonyOS Support |
| ---------------------------- | ------------------------------------------------------------ | ------- | -------- | ----------- | ----------------- |
| title                        | the title of the action                                      | string  | no       | Android/iOS | yes               |
| titleColor<sup>1.19.1+</sup> | Color of the title.                                          | string  | no       | All         | yes               |
| subtitle                     | the subtitle of the action                                   | string  | no       | iOS 15+     | yes               |
| systemIcon                   | refers to an icon name within [SF Symbols](https://developer.apple.com/design/human-interface-guidelines/sf-symbols/overview/) | string  | no       | iOS         | yes               |
| icon                         | Custom Icons.                                                | string  | no       | Android/iOS | yes               |
| iconColor                    | will change the color of the icon provided to the `icon` prop and has no effect on `systemIcon` (default: black) | string  | no       | Android/iOS | yes               |
| destructive                  | items are rendered in red                                    | boolean | no       | iOS         | yes               |
| selected                     | items have a checkmark next to them                          | boolean | no       | iOS         | yes               |
| disabled                     | marks whether the action is disabled or not                  | boolean | no       | Android/iOS | yes               |
| inlineChildren               | marks whether its children (if any) should be rendered inline instead of in their own child menu | boolean | no       | iOS         | partially         |
| actions                      | will provide a one level deep nested menu                    | array   | no       | Android/iOS | partially         |

## 5. 遗留问题

- [ ] 部分接口在 HarmonyOS 不支持: [issue#27](https://github.com/react-native-oh-library/react-native-context-menu-view/issues/27)

## 6. 其他

1.previewBackgroundColor属性，经过验证在iOS和Android均无效果。

2.actions属性是个结构体函数，所以包含其他上文列举属性，例如previewBackgroundColor等。所以，属于部分支持

3.该库的具体逻辑实现，在不同平台，均为调用平台对应的底层Menu接口进行相关操作。所以，不同平台上，动效展示等会有所不同。

4.onPress方法的callback参考：{ nativeEvent: { index, indexPath, name } }. 

5.当systemIcon和icon同时配置的时候，在Harmony Next平台上，systemIcon的优先级高于icon

## 7. 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/mpiannucci/react-native-context-menu-view/blob/main/LICENSE) ，请自由地享受和参与开源。
