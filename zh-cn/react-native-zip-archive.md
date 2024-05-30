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
import { View, Button, StyleSheet, TextInput, Alert, Text, ActivityIndicator } from 'react-native';
import { pathParameters, zip, unzip, zipWithPassword, unzipWithPassword, subscribe, creteFile, isPasswordProtected, unzipAssets, getUncompressedSize } from 'react-native-zip-archive';
import { ProgressBar } from 'react-native-paper';

export function ZipArchiveDemo() {
    const [fileName, setFileName] = useState('');//创建文件
    const [fileContent, setFileContent] = useState('');//内容
    const [createdFilePath, setCreatedFilePath] = useState('');
    const [compressedFilePath, setCompressedFilePath] = useState('');

    const [newZipPath, setNewZipPath]: any = useState();
    const [newSourcePath, setNewSourcePath]: any = useState();
    const [newFolder, setNewFolder]: any = useState();
    const [password, setPassword] = useState('');
    const [showInput, setShowInput] = useState(false);
    const [zipPassword, setZipPassword] = useState('');
    const [progress, setProgress] = useState(0);
    const [isProgressPing, setIsProgressPing] = useState<boolean>(false);
    const [loading, setLoading] = useState(false);
    const [unzipStatus, setUnzipStatus] = useState('');
    const [uncompressSize, setUncompressSize] = useState('');
    let unzipPassword: string = '';
    let needPassword: boolean = false;

    // 存储设置的密码
    const setUnzipPassword = (value: string) => {
        console.log(`setUnzipPassword: ${value}`);
        unzipPassword = value;
    }

    useEffect(() => {
        let filesDir = pathParameters(); // 获取鸿蒙应用文件路径
        let newZipPath: any = filesDir + '.zip';
        let newSourcePath: any = filesDir;
        let newFolder: any = filesDir + 'Out';//解压时新建个文件夹

        setNewZipPath(newZipPath);//存储压缩包
        setNewSourcePath(newSourcePath);//原文件路径
        setNewFolder(newFolder);//解压时新建个文件夹

        if (!showInput) {
            setPassword(''); // 隐藏输入框时清空密码
        }
    }, [showInput]);

    // 创建文件
    const createFile = () => {
        if (!fileName || !fileContent) {
            Alert.alert('文件名和内容不能为空');
            return;
        }
        const filePath = `${newSourcePath}/${fileName}.txt`;

        if (fileName && fileContent) {
            creteFile(filePath, fileContent)
                .then(() => {
                    setCreatedFilePath(filePath);
                    Alert.alert('文件创建成功')
                    setTimeout(() => {
                        setFileName('');
                        setFileContent('');
                    }, 100);
                })
                .catch((error) => {
                    console.log('文件创建失败:', error);
                });
        } else {
            Alert.alert('请输入文件名和内容');
        }
    };

    // 密码压缩
    const handleZipPress = () => {
        if (password === '') {
            Alert.alert('错误', '请输入密码');
            return;
        }
        handleProgress();//进度条
        zipWithPassword(newSourcePath, newZipPath, password)
            .then(() => {
                console.log(`password--11:${password}`)
                setZipPassword(password);
                setCompressedFilePath(newZipPath)
                Alert.alert('成功', '已使用密码创建压缩');
            })
            .catch(error => {
                Alert.alert('错误', `创建压缩文件失败: ${error}`);
            });
    };

    // 解压时是否需要密码
    const isUnzipWithPassword = () => {
        console.log(`isPasswordProtected--- ${needPassword}`)
        if (unzipPassword) {
            if (zipPassword === '') {
                Alert.alert('错误', '请先进行压缩并设置密码');
                return;
            }

            // if (unzipPassword === '') {
            //     setUnzipPassword(zipPassword); // 默认使用压缩密码作为解压密码
            //     return;
            // }

            if (unzipPassword === zipPassword) {
                handleGetUncompressedSize();
                handleProgress();//进度条
                unzipWithPassword(newFolder, newZipPath, unzipPassword)
                    .then(() => {
                        setShowInput(false);
                        console.log(`password--12:${zipPassword}`)
                        Alert.alert('成功', '已使用密码解压文件');
                    })
                    .catch(error => {
                        Alert.alert('错误', `解压文件失败: ${error}`);
                    });

            } else {
                Alert.alert('密码输入错误');
            }
        } else {
            Alert.alert('错误', '请先输入密码');
        }
    }

    // 密码解压&解压
    const handleUnzipPress = () => {
        if (needPassword) {
            if (showInput) {
                isUnzipWithPassword();
                setShowInput(true);
                return;
            }
        }
        isPasswordProtected(newZipPath)
            .then((res) => {
                if (res) {
                    console.log(`isPasswordProtected---1 ${JSON.stringify(res)}`)
                    needPassword = true;
                    // setUnzipPassword('')
                    setShowInput(true);
                } else {
                    console.log(`isPasswordProtected---0 ${JSON.stringify(res)}`)
                    if (compressedFilePath) {
                        if (needPassword === false) {
                            setShowInput(false);
                            handleGetUncompressedSize();
                            handleProgress();//进度条
                            unzip(newFolder, newZipPath, 'UTF-8')
                                .then(() => {
                                    console.log(`unzip success`)
                                    Alert.alert('成功', '已解压');
                                })
                                .catch(error => {
                                    Alert.alert('错误', '解压失败');
                                    console.log(`unzip error: ${error}`);
                                })
                        }
                    } else {
                        Alert.alert('无压缩文件可供解压');
                    }
                }
            })
            .catch(error => {
                console.error(`isPasswordProtected error: ${error}`)
            })
    }

    // 进度条
    const handleProgress = () => {
        setIsProgressPing(true);
        setProgress(0); //重置进度条
        interface data {
            progress: number,
            filePath: string
        }
        let currentProgress = 0;

        const interval = setInterval(() => {
            if (currentProgress < 100) {
                currentProgress += 20;
                setProgress(currentProgress);
                console.log(`current progress: ${currentProgress}%`);
            } else {
                // setProgress(null);
                clearInterval(interval); // 达到最大值后清除 interval
                setIsProgressPing(false);
            }
        }, 1000);

        subscribe((data: data) => {
            try {
                if (data.progress != null) {
                    currentProgress = data.progress;
                    setProgress(data.progress);
                    console.log(`subscribe success: ${data.progress}`);
                    setIsProgressPing(false);

                    if (data.progress === 100) {
                        // setProgress(null);
                        clearInterval(interval);
                    }
                }
            } catch (error) {
                console.log(`subscribe error: ${error}`);
                clearInterval(interval);
                // setProgress(null);
            }
        })
    }

    // unzipAssets
    const handleUnzipAssets = async () => {
        setLoading(true);
        let filesDir = pathParameters();
        //解压files.zip文件到系统中的 destinationFolder 目录中
        let assetPath = filesDir + '.zip';
        let targetPath = filesDir + 'destinationFolder';
        if (compressedFilePath) {
            try {
                await unzipAssets(assetPath, targetPath);
                setUnzipStatus('解压完成');
                console.log(`unzipAssets success`);
            } catch (err) {
                setUnzipStatus(`解压失败：${err}`);
                console.log(`unzipAssets err: ${err}`);
            } finally {
                setLoading(false);
            }
        } else {
            Alert.alert('无压缩文件可供解压');
        }
    }

    // getUncompressedSize
    const handleGetUncompressedSize = () => {
        getUncompressedSize(newZipPath)
            .then((uncompressSize) => {
                setUncompressSize(uncompressSize);
                console.log(`uncompressSize----111:${uncompressSize}`)
            })
            .catch((err) => {
                console.log(`getUncompressedSize:${err}`)
            })
    }

    return (
        <View style={styles.content}>
            <View style={styles.buttonSix}>
                {/* {isProgressPing && */}
                <View>
                    <Text>解压缩后的大小:{uncompressSize ? uncompressSize : '0'}字节</Text>
                    <View style={styles.progressBar}>
                        <View style={{ width: `${progress}%`, backgroundColor: '#00AEEF', height: '100%' }}></View>
                    </View>
                    <Text style={styles.percentageText}>{progress}%</Text>
                </View>
                {/* } */}
            </View>

            <View >
                <View >
                    <TextInput
                        placeholder="请输入文件名"
                        value={fileName}
                        onChangeText={setFileName}
                        style={{ borderWidth: 1, padding: 10, width: '70%' }}
                    />
                    <TextInput
                        style={{ 
                            height: 100, 
                            borderColor: 'gray', 
                            borderWidth: 1, 
                            width: 200, 
                            padding: 10, 
                            marginBottom: 10, 
                            marginTop: 10 
                        }}
                        onChangeText={text => setFileContent(text)}
                        value={fileContent}
                        placeholder="文件内容"
                        multiline={true}
                    />
                    <Button title="创建文件" onPress={createFile} />
                </View>

                {createdFilePath ? (
                    <View>
                        <Text>新建的文件路径：</Text>
                        <Text>{createdFilePath}</Text>
                    </View>
                ) : null}
            </View>

            <View style={styles.buttonSix}>
                <Button title='压缩' onPress={() => {
                    if (createdFilePath) {
                        handleProgress();//进度条
                        zip(newSourcePath, newZipPath)
                            .then(() => {
                                setCompressedFilePath(newZipPath)
                                Alert.alert('成功', '已压缩');
                            })
                            .catch(error => {
                                Alert.alert('错误', `压缩失败: ${error}`);
                            })
                    } else {
                        Alert.alert('无文件可供压缩');
                    }
                }} />

                {compressedFilePath ? (
                    <View>
                        <Text>压缩后的文件路径：</Text>
                        <Text>{compressedFilePath}</Text>
                    </View>
                ) : null}
            </View>


            <View>
                <TextInput
                    style={styles.input}
                    placeholder="设置压缩密码"
                    onChangeText={text => setPassword(text)}
                    value={password}
                />
            </View>
            <View style={styles.buttonSix}>
                <Button title='密码压缩' onPress={handleZipPress} />
            </View>

            {showInput && (
                <View>
                    <TextInput
                        style={styles.input}
                        placeholder="输入解压密码"
                        onChangeText={text => setUnzipPassword(text)}
                    />
                </View>
            )}

            <View style={styles.buttonSix}>
                <Button title="解压" onPress={handleUnzipPress} />
            </View>

            <View>
                <Button title='unzipAssets解压' onPress={handleUnzipAssets} />
                {loading ? (
                    <View>
                        <ActivityIndicator size="large" color='#0000ff' />
                        <Text>正在解压文件...</Text>
                    </View>
                ) : (
                    <Text>{unzipStatus}</Text>
                )}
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
        marginBottom: 30,
        marginTop: 20
    },
    input: {
        borderWidth: 1,
        padding: 10,
        width: 300
    },
    container: {
        flex: 1,
        justifyContent: 'center',
        alignItems: 'center',
    },
    progressBar: {
        width: 250,
        height: 20,
        backgroundColor: '#E0E0E0',
        borderRadius: 10,
        overflow: 'hidden',
        marginTop: 10
    },
    percentageText: {
        marginTop: 5,
        fontSize: 16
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

| Name                | DescriptionPlatform                                          | Platform | HarmonyOS Support |
| ------------------- | ------------------------------------------------------------ | -------- | ----------------- |
| zip                 | File or folder compression                                   | All      | Yes               |
| unzip               | Decompression of files or folders                            | All      | Yes               |
| zipWithPassword     | Compress files or folders with a password                    | All      | Yes               |
| unzipWithPassword   | Extract files or folders with a password                     | All      | Yes               |
| isPasswordProtected | Check if the password exists during password decompression   | All      | Yes               |
| unzipAssets         | Pass in the specified directory during decompression         | All      | Yes               |
| getUncompressedSize | Check the size of the compressed file during decompression   | All      | Yes               |
| subscribe           | Display progress bar during compression and password decompression | All      | Yes               |

New Api

| 名称           | 类型   | 说明                                                  | 是否必填 | 原库平台  | 鸿蒙支持 |
| -------------- | ------ | ----------------------------------------------------- | -------- | --------- | -------- |
| creteFile      | string | Creating a file can pass in the file name and content | No       | HarmonyOS | Yes      |
| pathParameters | string | Sandbox path                                          | No       | HarmonyOS | Yes      |

## 遗留问题

## 其他

## 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/mockingbot/react-native-zip-archive/blob/master/LICENSE) ，请自由地享受和参与开源。
