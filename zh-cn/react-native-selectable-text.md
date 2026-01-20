> 模板版本：v0.3.0

<p align="center">
  <h1 align="center"> <code>react-native-selectable-text</code> </h1>
</p>

> [!TIP] [Github 地址](https://github.com/Astrocoders/react-native-selectable-text)

## 1. 安装与使用

请到三方库的 Releases 发布地址查看配套的版本信息：

| 三方库版本 | 发布信息                                                     | 支持RN版本 |
| ---------- | ------------------------------------------------------------ | ---------- |
| 1.5.2      | [@react-native-ohos/react-native-selectable-text Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-checkbox/releases)     | 0.72/0.77/0.82       |

对于未发布到npm的旧版本，请参考[安装指南](/zh-cn/tgz-usage.md)安装tgz包。

进入到工程目录并输入以下命令：

<!-- tabs:start -->

#### **npm**

```bash
npm install @react-native-ohos/react-native-selectable-text
```

#### **yarn**

```bash
yarn add @react-native-ohos/react-native-selectable-text
```

<!-- tabs:end -->

下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名不变。

```js
import React from "react";
import { View, Alert } from "react-native";
import { SelectableText } from "react-native-selectable-text";

const App = () => {
  return (
    <View style={{ flex: 1, padding: 20 }}>
      <SelectableText
        value="这是一段可选择的文本，长按选择后会弹出自定义菜单。"
        menuItems={["复制", "翻译", "搜索"]}
        onSelection={({ eventType, content, selectionStart, selectionEnd }) => {
          Alert.alert(
            eventType,
            `选中: "${content}"\n范围: [${selectionStart}, ${selectionEnd}]`
          );
        }}
        style={{ fontSize: 16, color: "#333" }}
      />
    </View>
  );
};

export default App;
```
## 2. Link

|                                      | 是否支持autolink | RN框架版本 |
|--------------------------------------|-----------------|------------|
| 1.5.2                              |  No              |  0.72/0.77/0.82     |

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
    "@rnoh/react-native-openharmony": "^0.72.38"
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
    "@react-native-ohos/react-native-selectable-text": "file:../../node_modules/@react-native-ohos/react-native-selectable-text/harmony/selectable_text.har"
  }
```

点击右上角的 `sync` 按钮

或者在命令行终端执行：

```bash
cd entry
ohpm install
```

方法二：直接链接源码

> [!TIP] 如需使用直接链接源码，请参考[直接链接源码说明](/zh-cn/link-source-code.md)

### 2.3. 配置 CMakeLists 和引入 SelectableTextPackage

打开 `entry/src/main/cpp/CMakeLists.txt`，添加：

```diff
+ set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")

# RNOH_BEGIN: manual_package_linking_1
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-selectable-text/src/main/cpp" ./selectable-text)
# RNOH_END: manual_package_linking_1

# RNOH_BEGIN: manual_package_linking_2
+ target_link_libraries(rnoh_app PUBLIC rnoh_selectable_text)
# RNOH_END: manual_package_linking_2
```

打开 `entry/src/main/cpp/PackageProvider.cpp`，添加：

```diff
#include "RNOH/PackageProvider.h"
#include "generated/RNOHGeneratedPackage.h"
+ #include "SelectableTextViewPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
        std::make_shared<RNOHGeneratedPackage>(ctx),
+       std::make_shared<SelectableTextViewPackage>(ctx),
    };
}
```

### 2.4. 运行

点击右上角的 `sync` 按钮

或者在命令行终端执行：

```bash
cd entry
ohpm install
```

然后编译、运行即可。

## 3. 约束与限制

### 3.1. 兼容性

请到三方库相应的 Releases 发布地址查看 Release 配套的版本信息：[@react-native-ohos/react-native-selectable-text Releases](https://gitee.com/openharmony-sig/rntpc_react-native-selectable-text/releases)

本文档内容基于以下版本验证通过：

1. RNOH: 0.72.38; SDK: HarmonyOS-5.0.0(API12); IDE: DevEco Studio 5.0.3.906; ROM: NEXT.0.0.71;

## 4. 属性

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

| Name               | Description                                                                 | Type                                                                                      | Required | Platform    | HarmonyOS Support |
|--------------------|-----------------------------------------------------------------------------|-------------------------------------------------------------------------------------------|----------|-------------|-------------------|
| value              | 文本内容                                                                    | string                                                                                    | yes      | iOS/Android | yes               |
| onSelection        | 用户点击选择菜单项时的回调                                                  | ({ eventType: string, content: string, selectionStart: int, selectionEnd: int }) => void | no       | iOS/Android | yes               |
| menuItems          | 自定义菜单项数组                                                            | array(string)                                                                             | no       | iOS/Android | yes               |
| style              | 应用于文本的额外样式                                                        | Object                                                                                    | no       | iOS/Android | yes               |
| highlights         | 需要高亮的文本范围数组，可包含 id                                           | array({ id: string, start: int, end: int })                                               | no       | iOS/Android | yes               |
| highlightColor     | 高亮背景颜色                                                                | string                                                                                    | no       | iOS/Android | yes               |
| onHighlightPress   | 用户点击高亮区域时的回调                                                    | (id: string) => void                                                                      | no       | iOS/Android | yes               |
| appendToChildren   | 追加到文本末尾的元素                                                        | ReactNode                                                                                 | no       | iOS/Android | yes               |
| TextComponent      | 用于渲染文本的自定义组件                                                    | ReactNode                                                                                 | no       | iOS/Android | yes               |
| textValueProp      | 传递给 TextComponent 的文本属性名，配合 TextComponent 使用，默认为 'children' | string                                                                                    | no       | iOS/Android | yes               |
| textComponentProps | 传递给 TextComponent 的额外属性                                             | object                                                                                    | no       | iOS/Android | yes               |

## 5. 遗留问题

暂无

## 6. 其他

暂无

## 7. 开源协议

本项目基于 [The MIT License (MIT)](https://gitee.com/openharmony-sig/rntpc_react-native-selectable-text/blob/master/LICENSE) ，请自由地享受和参与开源。
