> 模板版本：v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-mlkit-ocr</code> </h1>
</p>

本项目基于 [react-native-mlkit-ocr](https://github.com/agoldis/react-native-mlkit-ocr) 开发。

该第三方库的仓库已迁移至 Gitcode，且支持直接从 npm 下载，新的包名为：@react-native-ohos/react-native-mlkit-ocr。 版本所属关系如下：

| 三方库名称    | 三方库版本    | 发布信息     | 支持RN版本    | Autolink     | 编译API版本     | 社区基线版本    | npm地址                |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-mlkit-ocr | ~ 0.5.0    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-mlkit-ocr/releases) | 0.82.* | 是 | API12+ | 0.3.0 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-mlkit-ocr) | 
| @react-native-ohos/react-native-mlkit-ocr | ~ 0.4.0    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-mlkit-ocr/releases) | 0.77.* | 否 | API12+ | 0.3.0 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-mlkit-ocr) | 
| @react-native-ohos/react-native-mlkit-ocr | ~ 0.3.1    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-mlkit-ocr/releases) | 0.72.* | 是 | API12+ | 0.3.0 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-mlkit-ocr) | 
| @react-native-oh-tpl/react-native-mlkit-ocr | <= 0.3.0-0.0.1@deprecated | [Github Releases(deprecated)](https://github.com/react-native-oh-library/react-native-mlkit-ocr/releases) | 0.72.* | 否 | API12+ | 0.3.0 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-mlkit-ocr) | 

## 1. 安装与使用

进入到工程目录并输入以下命令：

<!-- tabs:start -->

#### npm

```bash
npm install @react-native-ohos/react-native-mlkit-ocr
```

#### yarn

```bash
yarn add @react-native-ohos/react-native-mlkit-ocr
```

<!-- tabs:end -->

下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名不变。

```js
import * as React from 'react';
import {
    StyleSheet,
    View,
    Button,
    SafeAreaView,
    ScrollView,
    Text,
    Dimensions,
    ActivityIndicator,
} from 'react-native';
import MlkitOcr, { MlkitOcrResult } from 'react-native-mlkit-ocr';
const styles = StyleSheet.create({
    container: {
        flex: 1,
        justifyContent: 'center',
    },
    scroll: {
        flex: 1,
        width: '100%',
        borderColor: '#ccc',
        borderWidth: 2,
    },
});
export const OcrTest = () => {
    const [loading, setLoading] = React.useState<boolean>(false);
    const [result, setResult] = React.useState<MlkitOcrResult | undefined>();

    if (loading) {
        return (
            <SafeAreaView style={styles.container}>
                <ActivityIndicator />
            </SafeAreaView>
        );
    }
    return (
        <SafeAreaView style={styles.container}>
            {Array.isArray(result) && result?.length && (
                <ScrollView
                    contentContainerStyle={{
                        alignItems: 'stretch',
                        padding: 20,
                        height: Dimensions.get('window').height,
                    }}
                    showsVerticalScrollIndicator
                    style={styles.scroll}
                >
                    {result?.map((block) => {
                        return block.lines.map((line) => {
                            return (
                                <View
                                    key={line.text}
                                    style={{
                                        backgroundColor: '#ccccccaf',
                                    }}
                                >
                                    <Text style={{ fontSize: 10 }}>{line.text}</Text>
                                </View>
                            );
                        });
                    })}
                </ScrollView>
            )}

            <Button
                title="识别网络照片"
                onPress={() => {
                    MlkitOcr.detectFromUri('https://res.vmallres.com//uomcdn/CN/pms/202407/E3B48F7290631FAF341FDB09CF907F03.jpg').then(res => {
                        setTimeout(() => {
                            setResult(res)
                            console.log("================uri=res", JSON.stringify(res))
                        }, 1000)
                    }).catch(err => {
                        console.log("=========err", err);
                    })
                }}
            />
            <Button
                title="识别本地照片"
                onPress={() => {
                    MlkitOcr.detectFromFile('file://docs/storage/Users/currentUser/test/1.jpg').then(res => {
                        setTimeout(() => {
                            setResult(res)
                            console.log("================file=res", JSON.stringify(res))
                        }, 1000)
                    }).catch(err => {
                        console.log("=========err", err);
                    })
                }}
            />
        </SafeAreaView>
    );
}
```

## 2. Link

|                                      | 是否支持autolink | RN框架版本 |
|--------------------------------------|-----------------|------------|
| ~0.5.0                               |  Yes             |  0.82     |
| ~0.4.0                               |  No              |  0.77     |
| ~0.3.1                               |  Yes             |  0.72     |
| <= 0.3.0-0.0.1@deprecated            |  No              |  0.72     |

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
  ...
  "overrides": {
    "@rnoh/react-native-openharmony" : "./react_native_openharmony"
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
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony",

    "@react-native-ohos/react-native-mlkit-ocr": "file:../../node_modules/@react-native-ohos/react-native-mlkit-ocr/harmony/rn_mlkit_ocr.har"
  }
```

点击右上角的 `sync` 按钮

或者在命令行终端执行：

```bash
cd entry
ohpm install
```

方法二：直接链接源码

> [!TIP] 如需使用直接链接源码，请参考[直接链接源码说明](/link-source-code.md)

### 2.3. 配置 CMakeLists 和引入 RNMlkitOcrPackage

> 若使用的是 <= 0.3.0-0.0.1 版本，请跳过本章。

打开 `entry/src/main/cpp/CMakeLists.txt`，添加：

```diff
+ set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")

# RNOH_BEGIN: manual_package_linking_1
+ add_subdirectory("${OH_MODULE_DIR}/@react-native-ohos/react-native-mlkit-ocr/src/main/cpp" ./rn_mlkit_ocr)
# RNOH_END: manual_package_linking_1

# RNOH_BEGIN: manual_package_linking_2
+ target_link_libraries(rnoh_app PUBLIC rnoh_mlkit_ocr)
# RNOH_END: manual_package_linking_2
```

打开 `entry/src/main/cpp/PackageProvider.cpp`，添加：

```diff
#include "RNOH/PackageProvider.h"
#include "generated/RNOHGeneratedPackage.h"
+ #include "RNMlkitOcrPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
      std::make_shared<RNOHGeneratedPackage>(ctx),
+     std::make_shared<RNMlkitOcrPackage>(ctx)
    };
}
```

### 2.4. 在 ArkTs 侧引入 RNMlkitOcrPackage

打开 `entry/src/main/ets/RNPackagesFactory.ts`，添加：

```diff
  ...
+ import { RNMlkitOcrPackage } from '@react-native-ohos/react-native-mlkit-ocr/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
+   new RNMlkitOcrPackage(ctx),
  ];
}
```

</details>

## 2.5 运行

点击右上角的 `sync` 按钮

或者在命令行终端执行：

```bash
cd entry
ohpm install
```

然后编译、运行即可。

## 3. 约束与限制

### 3.1. 兼容性

本文档内容基于以下版本验证通过：

1. RNOH: 0.72.96; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
2. RNOH: 0.72.33; SDK: HarmonyOS NEXT B1; IDE: DevEco Studio: 5.0.3.900; ROM: Next.0.0.71;
3. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
4. RNOH: 0.82.1; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

### 3.2. 权限要求

> [!TIP] "ohos.permission.INTERNET"权限等级为<B>normal</B>，授权方式为<B>system_grant</B>，[使用 ACL 签名的配置指导](https://developer.harmonyos.com/cn/docs/documentation/doc-guides-V3/signing-0000001587684945-V3#section157591551175916)

在 entry 目录下的 module.json5 中添加网络权限

打开entry/src/main/module.json5，添加：

```diff
{
  "module": {
    "name": "entry",
    "type": "entry",

  ···

    "requestPermissions": [
+    {
+        "name": "ohos.permission.INTERNET",
+     },
    ]
  }
}
```

## 4. API

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

| Name | Description | Type | Required | Platform | HarmonyOS Support  |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| detectFromUri(uri)| 传入网络图片地址 | Function  |yes| All      | yes      |
| detectFromFile(path) | 传入本地图片地址 | Function |yes| All      | yes      |


## 5. 遗留问题

## 6. 其他

## 7. 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/agoldis/react-native-mlkit-ocr/blob/main/LICENSE) ，请自由地享受和参与开源。
