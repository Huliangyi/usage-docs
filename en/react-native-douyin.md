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

configure Schemes in harmony/entry/src/main/module.json5
```
"querySchemes": [
  "snssdk1128",
  "douyinopensdk"
]
```

configure the associated website domain in harmony/entry/src/main/module.json5
```
{
  "module": {
    "abilities": [
      {
        "name": "EntryAbility",
        "srcEntry": "./ets/entryability/EntryAbility.ets",
        "icon": "$media:icon",
        "label": "$string:EntryAbility_label",
        // set "exported" to true; if "exported" is false, only system apps with permissions can launch the app, otherwise the app cannot be launched
        "exported": true,
        "startWindowIcon": "$media:icon",
        "startWindowBackground": "$color:start_window_background",
        "skills": [
          {
            "entities": [
              "entity.system.home"
            ],
            "actions": [
              // starting from 5.1.1 (19), it must be configured as "ohos. watt. action. home". For versions 5.1.0 (18) and earlier, please configure it as "action. system. home".
              "ohos.want.action.home"
            ]
          },
          {
            "entities": [
              // entities must contain 'entity. system. browseable'
              "entity.system.browsable"
            ],
            "actions": [
              // actions must include 'ohos. watt. action. viewData'
              "ohos.want.action.viewData"
            ],
            "uris": [
              {
                // scheme must be configured as https
                "scheme": "https",
                // host must be configured as an associated URL domain name
                "host": "www.example.com",
                // path is optional, indicating the directory or file path on the domain name server, such as path1 in www.example. com/path1
                // If the application can only handle some specific paths, the paths supported by the application should be configured here to avoid the problem of path links that the application cannot handle being diverted to the application
                "path": "path1"
              }
            ],
            // domainVerify must be set to true
           "domainVerify": true
          }
        ]
      }
    ]
  }
}
```

website domain name application please refer to: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-linking-startupapp

add the registry field to the. ohpmrc file in the Harmony directory (if not available, please create a new one)[ http://artifact.bytedance.com/repository/byted-ohpm/ ]

```json
registry=https://ohpm.byted.org/repos/ohpm/,http://artifact.bytedance.com/repository/byted-ohpm/
```

add the following dependencies in Harry/entry/oh-package.json5.

```json
"dependencies": {
    "@react-native-ohos/react-native-douyin-lib": "file:../../node_modules/@react-native-ohos/react-native-douyin-lib/harmony/douyin.har"
  }
```

In the onCreate and onNewWant methods of Harmony/entry/src/main/ets/entryability/EntryAbility.ets, which set the UIAbility to accept callbacks, call the doResult method to process the callback data.
```
import { doResult } from '@react-native-ohos/react-native-douyin-lib';
export default class EntryAbility extends RNAbility {
  onCreate(want: Want) {
    super.onCreate(want)
    doResult(this.context, want)
  }

  onNewWant(want: Want, _launchParam: AbilityConstant.LaunchParam): void {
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

> \[!WARNING] please refer to the configuration for using the react native image picker library（ https://gitcode.com/OpenHarmony-RN/usage-docs/blob/master/en/react-native-image-picker.md ）.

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
      Alert.alert('warning', 'please input AppKey');
      return;
    }
    try {
      Douyin.init(appKey);
      Alert.alert('success', 'douyin SDK initialization completed');
    } catch (error: unknown) {
      const message = error instanceof Error ? error.message : String(error);
      Alert.alert('error', 'initialization failed');
    }
  };

  const handleAuth = async () => {
    try {
      const result = await Douyin.auth('user_info', 'random_state_123', 'https://open-client.douyin.com/open_source_demo/test');
      Alert.alert('auth success', JSON.stringify(result));
    } catch (error: unknown) {
      Alert.alert('auth failed', JSON.stringify(error));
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
          Alert.alert('share successs', result);
        } catch (error: unknown) {
          Alert.alert('share failed', JSON.stringify(error));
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
          placeholder="please input AppKey"
        />

        <TouchableOpacity
          style={{ backgroundColor: '#007AFF', padding: 14, borderRadius: 8, marginBottom: 8 }}
          onPress={handleInit}
        >
          <Text style={{ color: '#FFF', textAlign: 'center', fontSize: 16 }}>1. initialization  (init)</Text>
        </TouchableOpacity>

        <TouchableOpacity
          style={{ backgroundColor: '#FE2C55', padding: 14, borderRadius: 8, marginBottom: 8 }}
          onPress={handleAuth}
        >
          <Text style={{ color: '#FFF', textAlign: 'center', fontSize: 16 }}>2. Authorized login (auth)</Text>
        </TouchableOpacity>

        <TouchableOpacity
          style={{ backgroundColor: '#25D366', padding: 14, borderRadius: 8 }}
          onPress={handleShareVideo}
        >
          <Text style={{ color: '#FFF', textAlign: 'center', fontSize: 16 }}>3. ShareVideo (shareVideo)</Text>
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

| Name                                   | Description                       | Type     | Required | Platform | HarmonyOS Support |
| -------------------------------------- |-----------------------------------| -------- | -------- | -------- | ----------------- |
| init                              | initialize the SDK                | Function | no       | All      | yes               |
| auth                               | get douyin authorization          | Function | no       | All  | yes               |
| shareVideo                                | share video to Tiktok             | Function | no       | All  | yes               |
| isAppInstalled                          | judge whether Tiktok is installed | Function | no       | All  | yes               |

## 5. Known Issues

## 6. Others

> [!Notes] currently only supports sharing videos, not images and text。

> [!Notes] the isPublish property of the shareVideo interface is currently not supported。

## 7. License

This project is licensed under [The MIT License (MIT)](https://github.com/wiseqingyang/react-native-douyin/blob/main/package.json).