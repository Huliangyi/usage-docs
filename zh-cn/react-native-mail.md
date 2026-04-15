> 模板版本：v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-mail</code> </h1>
</p>

本项目基于 [react-native-mail](https://github.com/chirag04/react-native-mail) 开发。

版本所属关系如下：

| 三方库名称                                          | 三方库版本                     | 发布信息                                                                                                 | 支持RN版本 | Autolink | 编译API版本 | 社区基线版本 | npm地址                                                                                       |
| ---------------------------------------------- |---------------------------|------------------------------------------------------------------------------------------------------| ------ | -------- | ------- | ------ | ------------------------------------------------------------------------------------------- |
| @react-native-ohos/react-native-mail   | ~ 6.3.0                   | [Gitcode Releases](https://github.com/react-native-oh-library/react-native-mail/releases)             | 0.82.* | 是        | API12+  | 6.1.1-0.0.1  | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-mail)   |
| @react-native-ohos/react-native-mail   | ~ 6.2.0                   | [Gitcode Releases](https://github.com/react-native-oh-library/react-native-mail/releases)             | 0.77.* | 否        | API12+  | 6.1.1-0.0.1  | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-mail)   |
| @react-native-ohos/react-native-mail   | ~ 6.1.2                   | [Github Releases](https://github.com/react-native-oh-library/react-native-mail/releases)              | 0.72.* | 是        | API12+  | 6.1.1-0.0.1  | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-mail)   |
| @react-native-oh-tpl-native-mail | <= 6.1.1-0.0.1@deprecated | [Github Releases（deprecated）](https://github.com/react-native-oh-library/react-native-mail/releases) | 0.72.* | 否        | API12+  | 6.1.1-0.0.1 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-mail) |

## 1. 安装与使用

进入到工程目录并输入以下命令：

<!-- tabs:start -->

#### **npm**

```bash
npm install @react-native-ohos/react-native-mail
```

#### **yarn**

```bash
yarn add @react-native-ohos/react-native-mail
```

<!-- tabs:end -->

下面的代码展示了这个库的基本使用场景：

> \[!WARNING] 使用时 import 的库名不变。

```tsx
import React, { Component } from "react";
import { View, Alert, Button } from "react-native";
import Mailer from "react-native-mail";

export default class App extends Component {
  handleEmail = () => {
    Mailer.mail(
      {
        subject: "need help",
        recipients: ["support@example.com"],
        ccRecipients: ["supportCC@example.com"],
        bccRecipients: ["supportBCC@example.com"],
        body: "<b>A Bold Body</b>",
        customChooserTitle: "This is my new title", // Android only (defaults to "Send Mail")
        isHTML: true,
        attachments: [
          {
            // Specify either `path` or `uri` to indicate where to find the file data.
            path: "", // /data/storage/el2/base/haps/entry/files/11.png
            uri: "", // file://<packageName>/data/storage/el2/base/haps/entry/files/11.png
            // Specify either `type` or `mimeType` to indicate the type of data.
            type: "", // Mime Type: jpg, png, doc, ppt, html, pdf, csv
            mimeType: "", // - use only if you want to use custom type
            name: "", // Optional: Custom filename for attachment
          },
        ],
      },
      (error, event) => {
        Alert.alert(
          error,
          event,
          [
            {
              text: "Ok",
              onPress: () => console.log("OK: Email Error Response"),
            },
            {
              text: "Cancel",
              onPress: () => console.log("CANCEL: Email Error Response"),
            },
          ],
          { cancelable: true }
        );
      }
    );
  };

  render() {
    return (
      <View>
        <Button
          onPress={this.handleEmail}
          title="Email Me"
          color="#841584"
          accessabilityLabel="Purple Email Me Button"
        />
      </View>
    );
  }
}
```

## 2. Link

|                          | 是否支持autolink | RN框架版本 |
|--------------------------| --------  | ------ |
| ~ 6.3.0                  | Yes      | 0.82   |
| ~ 6.2.0                  | No       | 0.77   |
| ~ 6.1.2                  | Yes      | 0.72   |
| <=6.1.1-0.0.1@deprecated | No       | 0.72   |

使用AutoLink的工程需要根据该文档配置，Autolink框架指导文档：<https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md>

如您使用的版本支持 Autolink，并且工程已接入 Autolink，可跳过ManualLink配置。

<details>
  <summary>ManualLink: 此步骤为手动配置原生依赖项的指导</summary>

首先需要使用 DevEco Studio 打开项目里的 HarmonyOS 平台工程目录 (`harmony`)。

### 2.1. Overrides React Native SDK

为了让工程依赖同一个版本的 React Native SDK，需要在工程根目录的 `oh-package.json5` 添加 overrides 字段，指向工程需要使用的 React Native SDK 版本。替换的版本既可以是一个具体的版本号，也可以是一个模糊版本，还可以是本地存在的 HAR 包或源码目录。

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

> \[!TIP] har 包位于三方库安装路径的 `harmony` 目录下。

打开 `entry/oh-package.json5`，添加以下依赖

```json
"dependencies": {
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony",
    "@react-native-ohos/react-native-mail": "file:../../node_modules/@react-native-ohos/react-native-mail/harmony/mail.har"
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

### 2.3. 配置 CMakeLists 和引入 RNMailPackage

打开 `entry/src/main/cpp/CMakeLists.txt`，添加：

```diff
+ set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")

# RNOH_BEGIN: manual_package_linking_1
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-mail/src/main/cpp" ./mail)
# RNOH_END: manual_package_linking_1

# RNOH_BEGIN: manual_package_linking_2
+ target_link_libraries(rnoh_app PUBLIC rnoh_mail)
# RNOH_END: manual_package_linking_2
```

打开 `entry/src/main/cpp/PackageProvider.cpp`，添加：

```diff
#include "RNOH/PackageProvider.h"
#include "generated/RNOHGeneratedPackage.h"
+ #include "MailPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
        std::make_shared<RNOHGeneratedPackage>(ctx),
+       std::make_shared<MailPackage>(ctx)
    };
}
```

### 2.4. 在 ArkTs 侧引入 RNMailPackage

打开 `entry/src/main/ets/RNMailPackage.ts`，添加：

```diff
  ...
+ import {RNMailPackage} from '@react-native-ohos/react-native-mail/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
+    new RNMailPackage(ctx)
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

## 4. 属性

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果

### Options

| Name               | Description         | Type     | Required | Platform | HarmonyOS Support |
| ------------------ | ------------------- | -------- | -------- | -------- | ----------------- |
| subject            | 邮件主题            | string   | no       | all      | yes               |
| recipients         | 收件人              | string[] | no       | all      | yes               |
| ccRecipients       | 抄送收件人          | string[] | no       | all      | yes               |
| bccRecipients      | 密件抄送收件人      | string[] | no       | all      | yes               |
| body               | 邮件内容            | string   | no       | all      | yes               |
| customChooserTitle | 自定义选择器标题    | string   | no       | android  | no                |
| isHTML             | 邮件内容是否为 html | boolean  | no       | all      | no               |
| attachments        | 附件信息            | object[] | no       | all      | no                |

## 5. 静态方法

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，与iOS或Android效果一致。

| Name | Description                                                                        | Type                       | Required | Platform | HarmonyOS Support |
| ---- | ---------------------------------------------------------------------------------- | -------------------------- | -------- | -------- | ----------------- |
| mail | 拉起邮箱并向邮箱传递收件人、发件人、抄送人等信息，通过 callback 函数返回错误信息。 | Function(options,callback) | yes      | all      | yes               |

## 6. 遗留问题
- [ ] 不支持 attachments 附件传递: [issue#1](https://github.com/react-native-oh-library/react-native-mail/issues/1)
- [ ] 不支持 customChooserTitle: [issue#4](https://github.com/react-native-oh-library/react-native-mail/issues/4)
- [x] 邮箱应用上 body 显示异常: [issue#2](https://github.com/react-native-oh-library/react-native-mail/issues/2)
- [ ] 不支持 isHTML: [issue#7](https://github.com/react-native-oh-library/react-native-mail/issues/7)

## 7. 其他

## 8. 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/chirag04/react-native-mail/blob/master/LICENSE) ，请自由地享受和参与开源。