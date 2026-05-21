> Template version: v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-douyin</code> </h1>
</p>

This project is based on [react-native-douyin](https://github.com/wiseqingyang/react-native-douyin).

This third-party library has been migrated to Gitcode and is now available for direct download from npm, the new package name is: `@react-native-ohos/react-native-douyin-lib`, The version correspondence details are as follows:

| Name                                           | Version                   | Release Information                                                                         | Supported RN Version | Supported Autolink | Compile API Version | Community Baseline Version | npm Address                                                                                 |
| ---------------------------------------------- | ------------------------- |---------------------------------------------------------------------------------------------| -------------------- |--------------------| ------------------- | -------------------------- | ------------------------------------------------------------------------------------------- |
| @react-native-ohos/react-native-douyin-lib   | ~ 1.2.0                  | [Github Releases](https://github.com/react-native-oh-library/react-native-douyin/releases)   | 0.82.* | Yes                | API12+  | 1.1.4  | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-douyin-lib)   |
| @react-native-ohos/react-native-douyin-lib   | ~ 1.2.0                 | [Github Releases](https://github.com/react-native-oh-library/react-native-douyin/releases) | 0.77.* | No                 | API12+  | 1.1.4  | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-douyin-lib)   |
| @react-native-ohos/react-native-douyin-lib   | ~ 1.2.0                 | [Github Releases](https://github.com/react-native-oh-library/react-native-douyin/releases) | 0.72.* | Yes                | API12+  | 1.1.4  | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-douyin-lib)   |

## 1. Installation and Usage

在harmony/entry/src/main/module.json5 中配置Schemes
```
"querySchemes": [
  "snssdk1128",
  "douyinopensdk"
]
```

在harmony/entry/src/main/module.json5 中配置关联的网址域名
```
{
  "module": {
    "abilities": [
      {
        "name": "EntryAbility",
        "srcEntry": "./ets/entryability/EntryAbility.ets",
        "icon": "$media:icon",
        "label": "$string:EntryAbility_label",
        // 请将exported配置为true；如果exported为false，仅具有权限的系统应用能够拉起该应用，否则无法拉起应用
        "exported": true,
        "startWindowIcon": "$media:icon",
        "startWindowBackground": "$color:start_window_background",
        "skills": [
          {
            "entities": [
              "entity.system.home"
            ],
            "actions": [
              // 从5.1.1(19)开始，须配置为"ohos.want.action.home"。对于5.1.0(18)及之前版本，请配置为"action.system.home"。
              "ohos.want.action.home"
            ]
          },
          {
            "entities": [
              // entities必须包含"entity.system.browsable"
              "entity.system.browsable"
            ],
            "actions": [
              // actions必须包含"ohos.want.action.viewData"
              "ohos.want.action.viewData"
            ],
            "uris": [
              {
                // scheme须配置为https
                "scheme": "https",
                // host须配置为关联的网址域名
                "host": "www.example.com",
                // path可选，表示域名服务器上的目录或文件路径，例如www.example.com/path1中的path1
                // 如果应用只能处理部分特定的path，则此处应该配置应用所支持的path，避免出现应用不能处理的path链接也被引流到应用中的问题
                "path": "path1"
              }
            ],
            // domainVerify须设置为true
           "domainVerify": true
          }
        ]
      }
    ]
  }
}
```

网址域名申请请参考: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-linking-startupapp

在harmony目录下的 .ohpmrc 文件（如果没有请新建）中的 registry 字段增加 [http://artifact.bytedance.com/repository/byted-ohpm/]

```json
registry=https://ohpm.byted.org/repos/ohpm/,http://artifact.bytedance.com/repository/byted-ohpm/
```

在harmony/entry/oh-package.json5 中添加如下依赖。

```json
"dependencies": {
    "@react-native-ohos/react-native-douyin-lib": "file:../../node_modules/@react-native-ohos/react-native-douyin-lib/harmony/douyin.har"
  }
```

在harmony/entry/src/main/ets/entryability/EntryAbility.ets 设置接受回调的 UIAbility 的 onCreate 和 onNewWant 方法中，调用 doResult 方法处理回调数据。

```
import { doResult } from '@react-native-ohos/react-native-douyin-lib';
export default class EntryAbility extends RNAbility {
  onCreate(want: Want) {
    super.onCreate(want)
    //调用doResult方法
    doResult(this.context, want)
  }

  onNewWant(want: Want, _launchParam: AbilityConstant.LaunchParam): void {
   //调用doResult方法
    doResult(this.context, want)
  }
}
```

Go to the project directory and execute the following instruction:

<!-- tabs:start -->

#### **npm**

```bash
npm install @react-native-ohos/react-native-douyin-lib
```

#### **yarn**

```bash
yarn add @react-native-ohos/react-native-douyin-lib
```

<!-- tabs:end -->

The following code shows the basic use scenario of the repository:

> \[!WARNING] react-native-image-picker库的使用配置请参考 (https://gitcode.com/OpenHarmony-RN/usage-docs/blob/master/en/react-native-image-picker.md) 。

> \[!WARNING] The name of the imported repository remains unchanged.

```tsx
import React, { useState } from 'react';
import {
  View,
  Text,
  TouchableOpacity,
  SafeAreaView,
  Alert,
  TextInput,
} from 'react-native';
import Douyin from 'react-native-douyin-lib';

import { launchImageLibrary } from 'react-native-image-picker';

const DouyinDemo = () => {
  const [appKey, setAppKey] = useState('');

  const handleInit = () => {
    if (!appKey.trim()) {
      Alert.alert('提示', '请输入 AppKey');
      return;
    }
    try {
      Douyin.init(appKey);
      Alert.alert('成功', '抖音 SDK 初始化完成');
    } catch (error: unknown) {
      const message = error instanceof Error ? error.message : String(error);
      Alert.alert('错误', '初始化失败');
    }
  };

  const handleAuth = async () => {
    try {
      const result = await Douyin.auth('user_info', 'random_state_123', 'https://open-client.douyin.com/open_source_demo/test');
      Alert.alert('授权成功', JSON.stringify(result));
    } catch (error: unknown) {
      Alert.alert('授权失败', JSON.stringify(error));
    }
  };

  const handleShareVideo = async () => {
    launchImageLibrary({ mediaType: 'video', selectionLimit: 5 }, async (data) => {
      if (data.errorCode) {
        return;
      }
      if (data.assets?.length) {
        try {
          const originalPaths = data.assets
            .map(asset => asset.uri?.replace(/^file:\/\/\//, ''))
            .filter((path): path is string => path !== undefined);
          const result = await Douyin.shareVideo({
            videos: originalPaths,
            isPublish: true,
            title: 'this is title',
            shortTitle: 'this is shortTitle',
          });
          Alert.alert('分享成功', result);
        } catch (error: unknown) {
          Alert.alert('分享失败', JSON.stringify(error));
        }
      }
    });
  };

  return (
    <SafeAreaView style={{ flex: 1 }}>
      <View style={{ padding: 20 }}>
        <TextInput
          style={{ borderWidth: 1, height: 40, paddingHorizontal: 8, marginBottom: 12 }}
          value={appKey}
          onChangeText={setAppKey}
          placeholder="请输入 AppKey"
        />

        <TouchableOpacity
          style={{ backgroundColor: '#007AFF', padding: 14, borderRadius: 8, marginBottom: 8 }}
          onPress={handleInit}
        >
          <Text style={{ color: '#FFF', textAlign: 'center', fontSize: 16 }}>1. 初始化 (init)</Text>
        </TouchableOpacity>

        <TouchableOpacity
          style={{ backgroundColor: '#FE2C55', padding: 14, borderRadius: 8, marginBottom: 8 }}
          onPress={handleAuth}
        >
          <Text style={{ color: '#FFF', textAlign: 'center', fontSize: 16 }}>2. 授权登录 (auth)</Text>
        </TouchableOpacity>

        <TouchableOpacity
          style={{ backgroundColor: '#25D366', padding: 14, borderRadius: 8 }}
          onPress={handleShareVideo}
        >
          <Text style={{ color: '#FFF', textAlign: 'center', fontSize: 16 }}>3. 分享视频 (shareVideo)</Text>
        </TouchableOpacity>
      </View>
    </SafeAreaView>
  );
};

export const displayName = "DouyinDemo";
export const framework = "React";
export const category = "UI";
export const title = "react-native-douyin";
export const description = "React Native douyin";

export const examples = [
  {
    title: "react-native-douyin",
    render: function (): JSX.Element {
      return <DouyinDemo/>;
    },
  },
];

export default DouyinDemo;
```

## 2.Link

| <br />                     | Supported Autolink | Supported RN Version |
| -------------------------- | ------------------ | -------------------- |
| ~ 1.2.0                  | Yes      | 0.82   |
| ~ 1.2.0                  | No       | 0.77   |
| ~ 1.2.0                  | Yes      | 0.72   |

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
    "@react-native-ohos/react-native-douyin-lib": "file:../../node_modules/@react-native-ohos/react-native-douyin-lib/harmony/douyin.har"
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

### 2.3 Configuring CMakeLists and Introducing DouYinPackage

Open `entry/src/main/cpp/CMakeLists.txt` and add the following code:

```diff
+ set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")

# RNOH_BEGIN: manual_package_linking_1
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-douyin-lib/src/main/cpp" ./douyin)
# RNOH_END: manual_package_linking_1

# RNOH_BEGIN: manual_package_linking_2
+ target_link_libraries(rnoh_app PUBLIC rnoh_douyin)
# RNOH_END: manual_package_linking_2
```

Open `entry/src/main/cpp/PackageProvider.cpp` and add the following code:

```diff
#include "RNOH/PackageProvider.h"
#include "generated/RNOHGeneratedPackage.h"
+ #include "DouYinPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
        std::make_shared<RNOHGeneratedPackage>(ctx),
+       std::make_shared<DouYinPackage>(ctx),
    };
}
```

### 2.4 Introducing RNDouYinPackage to ArkTS

Open the `entry/src/main/ets/RNPackagesFactory.ts` file and add the following code:

```diff
  ...
+ import { RNDouYinPackage } from '@react-native-ohos/react-native-douyin-lib/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
+    new RNDouYinPackage(ctx)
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

> [!Note] The parameters of the sendMail interface require the "mailto" protocol header to be passed. Versions after 1.5.0 have undergone compatibility modifications, allowing the "mailto" protocol header to be omitted while still supporting the previous usage.

## 4. Static Methods

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **not supported** means the opposite; **partial support** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

| Name                                   | Description                                            | Type     | Required | Platform | HarmonyOS Support |
| -------------------------------------- | ------------------------------------------------------ | -------- | -------- | -------- | ----------------- |
| init                              | 初始化sdk      | Function | no       | All      | yes               |
| auth                               | 获取抖音授权      | Function | no       | All  | yes               |
| shareVideo                                | 分享视频到抖音     | Function | no       | All  | yes               |
| isAppInstalled                          | 判断抖音是否安装    | Function | no       | All  | yes               |

## 5. Known Issues

## 6. Others

> [!注意事项] 当前只支持分享视频，不支持分享图文。

> [!注意事项] shareVideo接口的isPublish当前不支持。

## 7. License

This project is licensed under [The MIT License (MIT)](https://github.com/wiseqingyang/react-native-douyin/blob/master/LICENSE).