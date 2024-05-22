> 模板版本：v0.2.0

<p align="center">
  <h1 align="center"> <code>react-native-zip-archive</code> </h1>
</p>
<p align="center">
    <a href="https://github.com/mockingbot/react-native-zip-archive/blob/master/LICENSE">
        <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License" />
    </a>
</p>


> [!tip] [Github 地址](https://github.com/react-native-oh-library/react-native-zip-archive)

## 安装与使用

请到三方库的 Releases 发布地址查看配套的版本信息：[@react-native-oh-tpl/react-native-zip-archive Releases](https://github.com/react-native-oh-library/react-native-zip-archive/releases)，并下载适用版本的 tgz 包

进入到工程目录并输入以下命令：

<!-- tabs:start -->

> [!TIP] # 处替换为 tgz 包的路径

#### **npm**

```bash
npm i @react-native-oh-tpl/react-native-zip-archive@file:#
```

#### **yarn**

```bash
yarn add @react-native-oh-tpl/react-native-zip-archive@file:#
```

<!-- tabs:end -->

## Link

目前鸿蒙暂不支持 AutoLink，所以 Link 步骤需要手动配置。

首先需要使用 DevEco Studio 打开项目里的鸿蒙工程 `harmony`

###  在工程根目录的 `oh-package.json` 添加 overrides字段

```
{
  "overrides": {
   "@rnoh/react-native-openharmony" : "./react_native_openharmony"
  }
}
```



### 引入原生端代码

目前有两种方法：

1. 通过 har 包引入（在 IDE 完善相关功能后该方法会被遗弃，目前首选此方法）；
2. 直接链接源码。

第一步：通过 har 包引入

> [!TIP] har 包位于三方库安装路径的 `harmony` 文件夹下。

打开 `entry/oh-package.json5`，添加以下依赖

```diff
"dependencies": {
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony",
+   "@react-native-oh-tpl/react-native-zip-archive": "file:../../node_modules/@react-native-oh-tpl/react-native-zip-archive/harmony/zipArchive_package.har"
  }
```

点击右上角的 `sync` 按钮。

或者在终端执行：

```shell
cd entry
ohpm install
```

方法二：直接链接源码

> [!TIP] 源码位于三方库安装路径的 `harmony` 文件夹下。

打开 `entry/oh-package.json5`，添加以下依赖

```diff
"dependencies": {
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony",
+   "@react-native-oh-tpl/react-native-zip-archive": "file:../../node_modules/@react-native-oh-tpl/react-native-zip-archive/harmony/zipArchive_package"
  }
```

打开终端，执行：

```shell
cd entry
ohpm install --no-link
```

### 配置 CMakeLists 和引入zipArchive

打开 `entry/src/main/cpp/CMakeLists.txt`，添加：

```diff
# RNOH_BEGIN: add_package_subdirectories
add_subdirectory("../../../../sample_package/src/main/cpp" ./sample-package)
+ add_subdirectory("${OH_MODULES}/@react-native-oh-tpl/react-native-zip-archive/src/main/cpp" ./zipArchive-package)
# RNOH_END: add_package_subdirectories
```

### 在 ArkTs 侧引入 ZipArchivePackage

打开 `entry/src/main/ets/RNPackagesFactory.ts`，添加：

```diff
...
+ import {ZipArchivePackage} from '@react-native-oh-tpl/react-native-zip-archive/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
    new SamplePackage(ctx),
+   new ZipArchivePackage(ctx)
  ];
}
```

### 运行

点击右上角的 `sync` 按钮

或者在终端执行：

```shell
cd entry
ohpm install
```

然后编译、运行即可。

快速使用：

>[!WARNING] 使用时 import 的库名不变。

```tsx
import React, { useState, useEffect } from 'react';
import { View, Button, StyleSheet, TextInput, Alert } from 'react-native';
import { pathParameters, zip, unzip, zipWithPassword, unzipWithPassword } from 'react-native-zip-archive';

export function ZipArchiveDemo() {
    const [newZipPath, setNewZipPath]: any = useState();
    const [newSourcePath, setNewSourcePath]: any = useState();
    const [newFolder, setNewFolder]: any = useState();
    const [password, setPassword] = useState('');
    const correctPassword = '123456'

    useEffect(() => {
        let filesDir = pathParameters(); // 获取鸿蒙应用文件路径
        let newZipPath: any = filesDir + '.zip'; //压缩时zip包路径
        let newSourcePath: any = filesDir; //压缩前文件路径
        let newFolder: any = filesDir + 'Out';//解压时新建的文件夹

        setNewZipPath(newZipPath);//存储压缩包
        setNewSourcePath(newSourcePath);//原文件路径
        setNewFolder(newFolder);//解压时新建的文件夹
    }, []);


    const handleZipWithPassword = () => {
        if (newZipPath && newSourcePath) {
            if (password === correctPassword) {
                zipWithPassword(newSourcePath, newZipPath, password);
                Alert.alert('加密压缩成功');
                setPassword('');
            } else {
                Alert.alert('错误', '密码不正确，请重新输入!');
            }
        }
    }

    const handleUnzipWithPassword = () => {
        if (newZipPath && newSourcePath) {
            if (password === correctPassword) {
                unzipWithPassword(newFolder, newZipPath, password);
                Alert.alert('加密解压成功');
                setPassword('');
            } else {
                Alert.alert('错误', '密码不正确，请重新输入!');
            }
        }
    }

    return (
        <View style={styles.content}>
            <View style={styles.buttonSix}>
                <Button title='压缩' onPress={() => {
                    zip(newSourcePath, newZipPath);
                }} />
            </View>

            <View style={styles.buttonSix}>
                <Button title='解压' onPress={() => {
                    unzip(newFolder, newZipPath, 'UTF-8');
                }} />
            </View>

            <TextInput
                placeholder='请输入密码'
                onChangeText={(text) => setPassword(text)}
                value={password}
                style={styles.inputStyle}
            />
            <View style={styles.buttonSix}>
                <Button title='加密压缩' onPress={handleZipWithPassword} />
            </View>

            <View style={styles.buttonSix}>
                <Button title='加密解压' onPress={handleUnzipWithPassword} />
            </View>
        </View>
    )
}

const styles = StyleSheet.create({
    content: {
        display: 'flex',
        justifyContent: 'center',
        alignItems: 'center',
        marginTop: 100
    },
    buttonSix: {
        width: '65%',
        marginBottom: 30
    },
    inputStyle: {
        height: 40,
        borderColor: 'gray',
        borderWidth: 1,
        width: '65%',
        marginVertical: 20,
        paddingHorizontal: 10
    }
})
```

## 约束与限制

### 兼容性
本文档内容基于以下版本验证通过：

1. RNOH：0.72.20; SDK：HarmonyOS NEXT Developer Beta1; IDE：DevEco Studio  5.0.3.29; ROM：3.0.0.21;

请到三方库相应的 Releases 发布地址查看 Release 配套的版本信息：[@react-native-oh-library/react-native-zip-archive Releases](https://github.com/react-native-oh-library/react-native-zip-archive/releases)

##  属性

[!tip] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

### API

| Name              | DescriptionPlatform                       | Platform | HarmonyOS Support |
| ----------------- | ----------------------------------------- | -------- | ----------------- |
| zip               | File or folder compression                | All      | Yes               |
| unzip             | Decompression of files or folders         | All      | Yes               |
| zipWithPassword   | Compress files or folders with a password | All      | Yes               |
| unzipWithPassword | Extract files or folders with a password  | All      | Yes               |

Not supported

| 名称                | 类型    | 说明                                                         | 是否必填 | 原库平台 | 鸿蒙支持 |
| ------------------- | ------- | ------------------------------------------------------------ | -------- | -------- | -------- |
| isPasswordProtected | boolean | Determine whether password protection is required during compression and decompression | No       | ios      | No       |
| unzipAssets         | string  | Decompression of assets                                      | No       | ios      | No       |
| getUncompressedSize | number  | Get uncompressed size                                        | No       | ios      | No       |

## 遗留问题

- [ ] 源库接口暂为实现[#I9P73](https://gitee.com/ning-pengfei/usage-docs/issues/I9P73J)

## 其他

## 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/mockingbot/react-native-zip-archive/blob/master/LICENSE) ，请自由地享受和参与开源。
