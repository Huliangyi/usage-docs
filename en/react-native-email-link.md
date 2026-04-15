> Template version: v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-email-link</code> </h1>
</p>

This project is based on [react-native-email-link](https://github.com/react-native-oh-library/react-native-email-link).

The version correspondence details are as follows:

| Name                                           | Version                   | Release Information                                                                                          | Supported RN Version | Supported Autolink | Compile API Version | Community Baseline Version | npm Address                                                                                 |
| ---------------------------------------------- | ------------------------- | ------------------------------------------------------------------------------------------------------------ | -------------------- |--------------------| ------------------- | -------------------------- | ------------------------------------------------------------------------------------------- |
| @react-native-ohos/react-native-email-link   | ~ 1.17.0                  | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-email-link/releases)             | 0.82.* | Yes                | API12+  | 1.16.1  | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-email-link)   |
| @react-native-ohos/react-native-email-link   | ~ 1.16.2                  | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-email-link/releases)             | 0.77.* | No                 | API12+  | 1.16.1  | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-email-link)   |
| @react-native-ohos/react-native-email-link   | ~ 1.15.1                  | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-email-link/releases)             | 0.72.* | Yes                | API12+  | 1.15.0  | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-email-link)   |
| @react-native-oh-tpl-native-email-link | <=1.15.0-0.0.2@deprecated | [Github Releases（deprecated）](https://github.com/react-native-oh-library/react-native-email-link/releases) | 0.72.* | No                 | API12+  | 1.15.0 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-email-link) |

## 1. Installation and Usage

Go to the project directory and execute the following instruction:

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

The following code shows the basic use scenario of the repository:

> \[!WARNING] The name of the imported repository remains unchanged.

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
    "getEmailClients"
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

## 2.Link

| <br />                     | Supported Autolink | Supported RN Version |
| -------------------------- | ------------------ | -------------------- |
| ~ 1.17.0                  | Yes      | 0.82   |
| ~ 1.16.2                  | No       | 0.77   |
| ~ 1.15.1                  | Yes      | 0.72   |
| <=1.15.0-0.0.2@deprecated | No       | 0.72   |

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
"@react-native-ohos/react-native-email-link": "file:../../node_modules/@react-native-ohos/react-native-email-link/harmony/email_link.har"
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

> If you are using version <= 1.15.0-0.0.2, please skip this chapter.

### 2.3 Configuring CMakeLists and Introducing RNEmailLinkPackage

Open `entry/src/main/cpp/CMakeLists.txt` and add the following code:

```diff
+ set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")

# RNOH_BEGIN: manual_package_linking_1
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-email-link/src/main/cpp" ./email_link)
# RNOH_END: manual_package_linking_1

# RNOH_BEGIN: manual_package_linking_2
+ target_link_libraries(rnoh_app PUBLIC rnoh_email_link)
# RNOH_END: manual_package_linking_2
```

Open `entry/src/main/cpp/PackageProvider.cpp` and add the following code:

```diff
#include "RNOH/PackageProvider.h"
#include "SamplePackage.h"
>If the RN framework version is 0.77, the header file path as follows:
+#include "generated/EmailLinkGeneratedPackage.h"
>If the RN framework version is 0.72, the header file path is as follows:
+ #include "EmailLinkGeneratedPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
        std::make_shared<RNOHGeneratedPackage>(ctx),
+       std::make_shared<EmailLinkRNOHGeneratedPackage>(ctx)
    };
}
```

### 2.4 Introducing RNEmailLinkPackage to ArkTS

Open the `entry/src/main/ets/RNPackagesFactory.ts` file and add the following code:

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

## 4. Static Methods

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **not supported** means the opposite; **partial support** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

| Name              | Description                                                                                            | Type     | Required | Platform | HarmonyOS Support |
| ----------------- | ------------------------------------------------------------------------------------------------------ | -------- | -------- | -------- | ----------------- |
| `openInbox`       | Directly open the inbox of the default mail client on your device.                                     | function | No       | All      | yes               |
| `openComposer`    | Used to open a new email authoring interface that allows users to create emails directly from the app. | function | No       | All      | yes               |
| `getEmailClients` | Get a list of all supported mail client applications installed on the device.                          | function | No       | All      | yes               |

**openInbox method parameters**
| Name | Description | Type | Required | Platform | HarmonyOS Support |
| ------------------------------ | ----------------------------------------------------------------------------------------- | ---------------- | -------- | -------- | ----------------- |
| `title` | Text for the top of the ActionSheet or Intent | string | no | All | no |
| `message` | Subtext under the title on the ActionSheet | string | no | iOS | no |
| `cancelLabel` | Text for last button of the ActionSheet | string | no | iOS | no |
| `removeText` | If true, not text will be show above the ActionSheet or Intent. Default value is false | boolean | no | All | no |
| `defaultEmailLabel` | Text for first button of the ActionSheet | function | no | iOS | no |
| `newTask` | If true, the email Intent will be started in a new Android task. Else, the Intent will be launched in the current task | boolean | no | Android | no |

**openComposer method parameters**
| Name | Description | Type | Required | Platform | HarmonyOS Support |
| ------------------------------ | ----------------------------------------------------------------------------------------- | ---------------- | -------- | -------- | ----------------- |
| `app` | App to open the composer with| string | no | All | yes |
| `title` | Text for the top of the ActionSheet or Intent | string | no | All | no |
| `message` | Subtext under the title on the ActionSheet | string | no | iOS | no |
| `cancelLabel` | Text for last button of the ActionSheet | string | no | iOS | no |
| `removeText` | If true, not text will be show above the ActionSheet or Intent. Default value is false | boolean | no | All | no |
| `defaultEmailLabel` | Text for first button of the ActionSheet | function | no | iOS | no |
| `to` | Recipient's email address | string | no | All | yes |
| `cc` | Email's cc | string | no | All | yes |
| `bcc` | Email's bcc | string | no | All | yes |
| `subject` | Email's subject | string | no | All | yes |
| `body` | Email's body | string | no | All | yes |
| `encodeBody` | Apply encodeURIComponent to the email's body | boolean | no | All | yes |

## 5. Known Issues

- [ ] 目前只支持 harmonyOS 系统自带邮箱，本库支持邮箱均未适配 harmonyOS Next。[issues#5](https://github.com/react-native-oh-library/react-native-email-link/issues/5)
- 
## 6. Others

- title、message、cancelLabel、 removeText、defaultEmailLabel、newTaskProperties 暂不支持，与 iOS 表现一致。[issue#141](https://github.com/tschoffelen/react-native-email-link/issues/141)。

## 7. License

This project is licensed under [The MIT License (MIT)](https://github.com/tschoffelen/react-native-email-link/blob/master/LICENSE).