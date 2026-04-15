> Template version: v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-mail</code> </h1>
</p>

This project is based on [react-native-mail](https://github.com/chirag04/react-native-mail).

The version correspondence details are as follows:

| Name                                           | Version                   | Release Information                                                                                          | Supported RN Version | Supported Autolink | Compile API Version | Community Baseline Version | npm Address                                                                                 |
| ---------------------------------------------- | ------------------------- | ------------------------------------------------------------------------------------------------------------ | -------------------- |--------------------| ------------------- | -------------------------- | ------------------------------------------------------------------------------------------- |
| @react-native-ohos/react-native-mail   | ~ 6.3.0                   | [Gitcode Releases](https://github.com/react-native-oh-library/react-native-mail/releases)             | 0.82.* | Yes                | API12+  | 6.1.1-0.0.1  | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-mail)   |
| @react-native-ohos/react-native-mail   | ~ 6.2.0                   | [Gitcode Releases](https://github.com/react-native-oh-library/react-native-mail/releases)             | 0.77.* | No                 | API12+  | 6.1.1-0.0.1  | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-mail)   |
| @react-native-ohos/react-native-mail   | ~ 6.1.2                   | [Github Releases](https://github.com/react-native-oh-library/react-native-mail/releases)              | 0.72.* | Yes                | API12+  | 6.1.1-0.0.1  | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-mail)   |
| @react-native-oh-tpl-native-mail | <= 6.1.1-0.0.1@deprecated | [Github Releases（deprecated）](https://github.com/react-native-oh-library/react-native-mail/releases) | 0.72.* | No                  | API12+  | 6.1.1-0.0.1 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-mail) |

## 1. Installation and Usage

Go to the project directory and execute the following instruction:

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

The following code shows the basic use scenario of the repository:

> \[!WARNING] The name of the imported repository remains unchanged.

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

## 2.Link

| <br />                     | Supported Autolink | Supported RN Version |
| -------------------------- | ------------------ | -------------------- |
| ~ 6.3.0                  | Yes      | 0.82   |
| ~ 6.2.0                  | No       | 0.77   |
| ~ 6.1.2                  | Yes      | 0.72   |
| <=6.1.1-0.0.1@deprecated | No       | 0.72   |

Projects using AutoLink need to be configured according to this document, AutoLink framework guide: <https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md>

If the version you are using supports Autolink and the project has integrated Autolink, you can skip the ManualLink configuration.

<details>
  <summary>ManualLink: This step provides guidance for manually configuring native dependencies.</summary>

Open the HarmonyOS project directory (`harmony`) in DevEco Studio.

### 2.1 Overrides React Native SDK

To ensure the project relies on the same version of the React Native SDK, you need to add an `overrides` field in the project's root `oh-package.json5` file, specifying the React Native SDK version to be used. The replacement version can be a specific version number, a semver range, or a locally available HAR package or source directory.

For more information about the purpose of this field, please refer to the [official documentation](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides-V5/ide-oh-package-json5-V5#zh-cn_topic_0000001792256137_overrides).

```json
{
  "overrides": {
    "@rnoh/react-native-openharmony": "^0.72.38" // ohpm version
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony.har" // a locally available HAR package
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony" // source code directory
  }
}
```

### 2.2 Introducing Native Code

Currently, two methods are available:

- Use the HAR file.
- Directly link to the source code。

Method 1 (recommended): Use the HAR file.

> \[!TIP] The HAR file is stored in the `harmony` directory of the third-party library installation path.

Open `entry/oh-package.json5` file and add the following dependencies:

```json
"dependencies": {
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony",
    "@react-native-ohos/react-native-mail": "file:../../node_modules/@react-native-ohos/react-native-mail/harmony/mail.har"
  }
```

Click the `sync` button in the upper right corner.

Alternatively, run the following instruction on the terminal:

```bash
cd entry
ohpm install
```

Method 2: Directly link to the source code.

> \[!TIP] For details, see [Directly Linking Source Code](/link-source-code.md).

### 2.3 Configuring CMakeLists and Introducing RNMailPackage

Open `entry/src/main/cpp/CMakeLists.txt` and add the following code:

```diff
+ set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")

# RNOH_BEGIN: manual_package_linking_1
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-mail/src/main/cpp" ./mail)
# RNOH_END: manual_package_linking_1

# RNOH_BEGIN: manual_package_linking_2
+ target_link_libraries(rnoh_app PUBLIC rnoh_mail)
# RNOH_END: manual_package_linking_2
```

Open `entry/src/main/cpp/PackageProvider.cpp` and add the following code:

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

### 2.4 Introducing RNMailPackage to ArkTS

Open the `entry/src/main/ets/RNPackagesFactory.ts` file and add the following code:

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

### 2.5 Running

Click the `sync` button in the upper right corner.

Alternatively, run the following instruction on the terminal:

```bash
cd entry
ohpm install
```

Then build and run the code.

## 3. Constraints

### 3.1 Compatibility

To use this repository, you need to use the correct React-Native and RNOH versions. In addition, you need to use DevEco Studio and the ROM on your phone.

Verified in the following versions.

1. RNOH: 0.72.96; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
2. RNOH: 0.72.33; SDK: HarmonyOS NEXT B1; IDE: DevEco Studio: 5.0.3.900; ROM: Next.0.0.71;
3. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
4. RNOH: 0.82.7;  SDK: HarmonyOS 6.0.1 Release SDK; IDE: DevEco Studio 6.0.1.260; ROM: 6.0.0.130 SP15;

## 4. API

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

**options**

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

## 5. Static Methods

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **not supported** means the opposite; **partial support** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

| Name | Description                                                                        | Type                       | Required | Platform | HarmonyOS Support |
| ---- | ---------------------------------------------------------------------------------- | -------------------------- | -------- | -------- | ----------------- |
| mail | 拉起邮箱并向邮箱传递收件人、发件人、抄送人等信息，通过 callback 函数返回错误信息。 | Function(options,callback) | yes      | all      | yes               |

## 5. Known Issues

- [ ] 不支持 attachments 附件传递: [issue#1](https://github.com/react-native-oh-library/react-native-mail/issues/1)
- [ ] 不支持 customChooserTitle: [issue#4](https://github.com/react-native-oh-library/react-native-mail/issues/4)
- [x] 邮箱应用上 body 显示异常: [issue#2](https://github.com/react-native-oh-library/react-native-mail/issues/2)
- [ ] 不支持 isHTML: [issue#7](https://github.com/react-native-oh-library/react-native-mail/issues/7)

## 6. Others

## 7. License

This project is licensed under [The MIT License (MIT)](https://github.com/chirag04/react-native-mail/blob/master/LICENSE).