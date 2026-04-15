> 模板版本：v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-email-link</code> </h1>
</p>

本项目基于 [react-native-email-link](https://github.com/react-native-oh-library/react-native-email-link) 开发。


该第三方库的仓库已迁移至 Gitcode，且支持直接从 npm 下载，新的包名为：`@react-native-ohos/react-native-email-link` 版本所属关系如下：

| 三方库名称                                          | 三方库版本                     | 发布信息                                                                                                       | 支持RN版本 | Autolink | 编译API版本 | 社区基线版本 | npm地址                                                                                       |
| ---------------------------------------------- |---------------------------|------------------------------------------------------------------------------------------------------------| ------ | -------- | ------- | ------ | ------------------------------------------------------------------------------------------- |
| @react-native-ohos/react-native-email-link   | ~ 1.17.0                  | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-email-link/releases)             | 0.82.* | 是        | API12+  | 1.16.1  | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-email-link)   |
| @react-native-ohos/react-native-email-link   | ~ 1.16.2                  | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-email-link/releases)             | 0.77.* | 否        | API12+  | 1.16.1  | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-email-link)   |
| @react-native-ohos/react-native-email-link   | ~ 1.15.1                  | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-email-link/releases)             | 0.72.* | 是        | API12+  | 1.15.0  | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-email-link)   |
| @react-native-oh-tpl-native-email-link | <=1.15.0-0.0.2@deprecated | [Github Releases（deprecated）](https://github.com/react-native-oh-library/react-native-email-link/releases) | 0.72.* | 否        | API12+  | 1.15.0 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-email-link) |

## 1. 安装与使用

进入到工程目录并输入以下命令：

<!-- tabs:start -->

#### **npm**

```bash
npm install @react-native-ohos/react-native-email-link
```

#### **yarn**

```bash
yarn add @react-native-ohos/react-native-email-link
```

<!-- tabs:end -->

下面的代码展示了这个库的基本使用场景：

> \[!WARNING] 使用时 import 的库名不变。

```tsx
import React, { useState } from "react";
import {
  SafeAreaView,
  View,
  StyleSheet,
  Text,
  StatusBar,
  Button,
} from "react-native";
import {
  getEmailClients,
  openInbox,
  openComposer,
} from "react-native-email-link";

export function EmailLinkExample() {
  const [emailClients, setEmailClients] = useState(
    "点击getEmailClients按钮获取邮箱信息"
  );
  return (
    <SafeAreaView style={styles.container}>
      <View style={styles.wrapper}>
        <Text style={styles.text}>{emailClients}</Text>
        <Button
          title="getEmailClients"
          onPress={async () => {
            let clients = await getEmailClients();
            setEmailClients(JSON.stringify(clients));
          }}
        />

        <Button
          title="openInbox-without-app"
          onPress={() => {
            openInbox();
          }}
        />

        <Button
          title="openInbox-with-app"
          onPress={() => {
            openInbox({
              app: "mail",
            });
          }}
        />

        <Button
          title="openComposer-without-app"
          onPress={() => {
            openComposer({
              to: "support@example.com",
              cc: "cc@example.com",
              bcc: "bcc@example.com",
              subject: "I have a question",
              body: "Hi, can you help me with...",
            });
          }}
        />

        <Button
          title="openComposer-with-app"
          onPress={() => {
            openComposer({
              app: "mail",
              to: "support@example.com",
              cc: "cc@example.com",
              bcc: "bcc@example.com",
              subject: "I have a question",
              body: "Hi, can you help me with...",
            });
          }}
        />
      </View>
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    marginTop: StatusBar.currentHeight,
  },
  item: {
    backgroundColor: "#f9c2ff",
    justifyContent: "center",
    marginVertical: 8,
    marginHorizontal: 16,
    padding: 20,
  },
  title: {
    fontSize: 24,
  },
  wrapper: {
    height: 200,
  },
  text: {
    marginBottom: 20,
    color: "white",
    textAlign: "center",
  },
});
```

## 2. Link

|                           | 是否支持autolink | RN框架版本 |
|---------------------------| --------  | ------ |
| ~ 1.17.0                  | Yes      | 0.82   |
| ~ 1.16.2                  | No       | 0.77   |
| ~ 1.15.1                  | Yes      | 0.72   |
| <=1.15.0-0.0.2@deprecated | No       | 0.72   |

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
    "@react-native-ohos/react-native-email-link": "file:../../node_modules/@react-native-ohos/react-native-email-link/harmony/email_link.har"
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

> 若使用的是 <= 1.15.0-0.0.2 版本，请跳过本章。

### 2.3. 配置 CMakeLists 和引入 RNOHGeneratedPackage

打开 `entry/src/main/cpp/CMakeLists.txt`，添加：

```diff
+ set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")

# RNOH_BEGIN: manual_package_linking_1
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-email-link/src/main/cpp" ./email_link)
# RNOH_END: manual_package_linking_1

# RNOH_BEGIN: manual_package_linking_2
+ target_link_libraries(rnoh_app PUBLIC rnoh_email_link)
# RNOH_END: manual_package_linking_2
```

打开 `entry/src/main/cpp/PackageProvider.cpp`，添加：

```diff
#include "RNOH/PackageProvider.h"
#include "SamplePackage.h"
>若使用RN框架版本是0.77,头文件路径如下：
+#include "generated/EmailLinkGeneratedPackage.h"
>若使用RN框架版本是0.72,头文件路径如下：
+ #include "EmailLinkGeneratedPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
        std::make_shared<RNOHGeneratedPackage>(ctx),
+       std::make_shared<EmailLinkRNOHGeneratedPackage>(ctx)
    };
}
```

### 2.4. 在 ArkTs 侧引入 RNEmailLinkPackage

打开 `entry/src/main/ets/RNPackagesFactory.ts`，添加：

```diff
  ...
+ import {RNEmailLinkPackage} from '@react-native-ohos/react-native-email-link/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
+    new RNEmailLinkPackage(ctx)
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

## 4. 静态方法

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，与iOS或Android效果一致。

| Name              | Description                                                                                            | Type     | Required | Platform | HarmonyOS Support |
| ----------------- | ------------------------------------------------------------------------------------------------------ | -------- | -------- | -------- | ----------------- |
| `openInbox`       | 直接打开设备上默认邮件客户端的收件箱                                     | function | No       | All      | yes               |
| `openComposer`    | 用于打开一个新的电子邮件创作界面，允许用户直接从应用程序创建电子邮件 | function | No       | All      | yes               |
| `getEmailClients` | 获取设备上安装的所有受支持的邮件客户端应用程序的列表。                          | function | No       | All      | yes               |

**openInbox 方法参数**
| Name | Description | Type | Required | Platform | HarmonyOS Support |
| ------------------------------ | ----------------------------------------------------------------------------------------- | ---------------- | -------- | -------- | ----------------- |
| `title` | 操作表或意图顶部的文本 | string | no | All | no |
| `message` | 行动表标题下的子文本 | string | no | iOS | no |
| `cancelLabel` | 操作表最后一个按钮的文本| string | no | iOS | no |
| `removeText` | 如果为真，则不会在操作表或意图上方显示文本。默认值为false | boolean | no | All | no |
| `defaultEmailLabel` | 操作表第一个按钮的文本 | function | no | iOS | no |
| `newTask` | 如果为真，电子邮件Intent将在新的Android任务中启动。否则，Intent将在当前任务中启动 | boolean | no | Android | no |

**openComposer 方法参数**
| Name | Description | Type | Required | Platform | HarmonyOS Support |
| ------------------------------ | ----------------------------------------------------------------------------------------- | ---------------- | -------- | -------- | ----------------- |
| `app` | 打开的应用程序| string | no | All | yes |
| `title` | 操作表或意图顶部的文本 | string | no | All | no |
| `message` | 行动表标题下的子文本 | string | no | iOS | no |
| `cancelLabel` | 操作表最后一个按钮的文本 | string | no | iOS | no |
| `removeText` | 如果为真，则不会在操作表或意图上方显示文本。默认值为false | boolean | no | All | no |
| `defaultEmailLabel` | 操作表第一个按钮的文本 | function | no | iOS | no |
| `to` | 收件人的电子邮件地址 | string | no | All | yes |
| `cc` | 电子邮件抄送 | string | no | All | yes |
| `bcc` | 电子邮件密送 | string | no | All | yes |
| `subject` | 电子邮件主题| string | no | All | yes |
| `body` | 电子邮件正文 | string | no | All | yes |
| `encodeBody` | 将encodeURIComponent应用于电子邮件正文 | boolean | no | All | yes |


## 5. 遗留问题

- [ ] 目前只支持 harmonyOS 系统自带邮箱，本库支持邮箱均未适配harmonyOS Next。[issues#5](https://github.com/react-native-oh-library/react-native-email-link/issues/5)

## 6. 其他

## 7. 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/tschoffelen/react-native-email-link/blob/master/LICENSE) ，请自由地享受和参与开源。