> 模板版本：v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-douyin</code> </h1>
</p>

本项目基于 [react-native-douyin](https://github.com/wiseqingyang/react-native-douyin) 开发。

该第三方库的仓库已迁移至 Gitcode，且支持直接从 npm 下载，新的包名为：`@react-native-ohos/react-native-douyin-lib` 版本所属关系如下：

| 三方库名称                                          | 三方库版本                    | 发布信息                                                                                                  | 支持RN版本 | Autolink | 编译API版本 | 社区基线版本 | npm地址                                                                                       |
| ---------------------------------------------- |--------------------------| ----------------------------------------------------------------------------------------------------- | ------ | -------- | ------- |--------| ------------------------------------------------------------------------------------------- |
| @react-native-ohos/react-native-douyin-lib   | ~ 1.2.0                  | [Github Releases](https://github.com/react-native-oh-library/react-native-douyin/releases)      | 0.82.* | 是        | API12+  | 1.1.4  | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-douyin-lib)   |
| @react-native-ohos/react-native-douyin-lib   | ~ 1.2.0                 | [Github Releases](https://github.com/react-native-oh-library/react-native-douyin/releases)      | 0.77.* | 否        | API12+  | 1.1.4  | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-douyin-lib)   |
| @react-native-ohos/react-native-douyin-lib   | ~ 1.2.0                 | [Github Releases](https://github.com/react-native-oh-library/react-native-douyin/releases)     | 0.72.* | 是        | API12+  | 1.1.4  | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-douyin-lib)   |

## 1. 安装与使用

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

进入到工程目录并输入以下命令：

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

下面的代码展示了这个库的基本使用场景：

> \[!WARNING] react-native-image-picker库的使用配置请参考 (https://gitcode.com/OpenHarmony-RN/usage-docs/blob/master/zh-cn/react-native-image-picker.md) 。

> \[!WARNING] 使用时 import 的库名不变。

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

## 2. Link

|                          | 是否支持autolink | RN框架版本 |
|--------------------------| --------  | ------ |
| ~ 1.2.0                  | Yes      | 0.82   |
| ~ 1.2.0                  | No       | 0.77   |
| ~ 1.2.0                  | Yes      | 0.72   |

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
    "@react-native-ohos/react-native-douyin-lib": "file:../../node_modules/@react-native-ohos/react-native-douyin-lib/harmony/douyin.har"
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

### 2.3. 配置 CMakeLists 和引入 DouYinPackage

打开 `entry/src/main/cpp/CMakeLists.txt`，添加：

```diff
+ set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")

# RNOH_BEGIN: manual_package_linking_1
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-douyin-lib/src/main/cpp" ./douyin)
# RNOH_END: manual_package_linking_1

# RNOH_BEGIN: manual_package_linking_2
+ target_link_libraries(rnoh_app PUBLIC rnoh_douyin)
# RNOH_END: manual_package_linking_2
```

打开 `entry/src/main/cpp/PackageProvider.cpp`，添加：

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

### 2.4. 在 ArkTs 侧引入 RNDouYinPackage

打开 `entry/src/main/ets/RNPackagesFactory.ts`，添加：

```diff
  ...
+ import {RNDouYinPackage} from '@react-native-ohos/react-native-douyin-lib/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
+    new RNDouYinPackage(ctx)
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
2. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
3. RNOH: 0.82.7;  SDK: HarmonyOS 6.0.1 Release SDK; IDE: DevEco Studio 6.0.1.260; ROM: 6.0.0.130 SP15;

## 4. 静态方法

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，与iOS或Android效果一致。

| Name                                   | Description | Type     | Required | Platform | HarmonyOS Support |
| -------------------------------------- |-------------| -------- | -------- |----------| ----------------- |
| init                              | 初始化sdk      | Function | no       | All      | yes               |
| auth                               | 获取抖音授权      | Function | no       | All  | yes               |
| shareVideo                                | 分享视频到抖音     | Function | no       | All  | yes               |
| isAppInstalled                          | 判断抖音是否安装    | Function | no       | All  | yes               |

## 5. 遗留问题

## 6. 其他

> [!注意事项] 当前只支持分享视频，不支持分享图文。

> [!注意事项] shareVideo接口的isPublish当前不支持。

## 7. 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/wiseqingyang/react-native-douyin/blob/main/package.json) ，请自由地享受和参与开源。