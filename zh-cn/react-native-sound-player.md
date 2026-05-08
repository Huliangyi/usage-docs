> 模板版本：v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-sound-player</code> </h1>
</p>


本项目基于 [react-native-sound-player@0.14.5](https://github.com/johnsonsu/react-native-sound-player/tree/0.14.5) 开发。

请到三方库的 Releases 发布地址查看配套的版本信息：[@react-native-oh-tpl/react-native-sound-player Releases](https://github.com/react-native-oh-library/react-native-sound-player/releases)。对于未发布到npm的旧版本，请参考[安装指南](/tgz-usage.md)安装tgz包。

| 三方库名称    | 三方库版本    | 发布信息     | 支持RN版本    | Autolink     | 编译API版本     | 社区基线版本    | npm地址                |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-sound-player | ~ 0.15.0    | [Github Releases](https://github.com/react-native-oh-library/react-native-sound-player/releases) | 0.82.* | 是 | API12+ | 0.14.5 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-sound-player) | 
| @react-native-oh-tpl/react-native-sound-player | ~ 0.14.6 | [Github Releases](https://github.com/react-native-oh-library/react-native-sound-player/releases) | 0.72.*/0.77.* | 否 | API12+ | 0.14.5 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-sound-player) | 

## 1. 安装与使用

进入到工程目录并输入以下命令：

#### **npm**

```bash
#0.72/0.77
npm install @react-native-oh-tpl/react-native-sound-player

#0.82
npm install @react-native-ohos/react-native-sound-player
```

#### **yarn**

```bash
#0.72/0.77
yarn add @react-native-oh-tpl/react-native-sound-player

#0.82
yarn add @react-native-ohos/react-native-sound-player
```

下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名不变。

```js
import React from 'react';
import { Button, View, ScrollView } from 'react-native';
import SoundPlayer from 'react-native-sound-player';
import { EmitterSubscription } from "react-native";

const SoundPlayerDemo = () => {
    return (
        <>
            <ScrollView>
                <View style={{ marginTop: 10, display: 'flex', flexDirection: 'column', alignItems: 'center' }}>
                    <View style={{ width: 180 }}>
                        <Button
                            title="playSoundFileAsync"
                            onPress={async () => {
                                await SoundPlayer.playSoundFileAsync("tone", "mp3");
                            }}
                        />
                        <View style={{ marginTop: 10 }} ></View>
                        <Button
                            title="loadSoundFileAsync"
                            onPress={async () => {
                                await SoundPlayer.loadSoundFileAsync("tone", "mp3");
                            }}
                        />    
						<View style={{ marginTop: 10 }} ></View>
                        <Button
                            title="playAssetAsync"
                            onPress={async () => {
                                await SoundPlayer.playAssetAsync(require('./assets/tone.mp3'));
                            }}
                        />
                        <View style={{ marginTop: 10 }} ></View>
                        <Button
                            title="loadAssetAsync"
                            onPress={async () => {
                                await SoundPlayer.loadAssetAsync(require('./assets/tone.mp3'));
                            }}
                        />
                        <View style={{ marginTop: 10 }} ></View>
						<Button
                            title="playAsync"
                            onPress={async () => {
                                await SoundPlayer.playAsync();
                            }}
                        />
                        <View style={{ marginTop: 10 }} ></View>
                        <Button
                            title="pauseAsync"
                            onPress={async () => {
                                await SoundPlayer.pauseAsync();
                            }}
                        />
                        <View style={{ marginTop: 10 }} ></View>
                        <Button
                            title="resumeAsync"
                            onPress={async () => {
                                await SoundPlayer.resumeAsync();
                            }}
                        />
                        <View style={{ marginTop: 10 }} ></View>
                        <Button
                            title="stopAsync"
                            onPress={async () => {
                                await SoundPlayer.stopAsync();
                            }}
                        />
                        <View style={{ marginTop: 10 }} ></View>
                        <Button
                            title="seek"
                            onPress={() => {
                                SoundPlayer.seek(10);
                            }}
                        />
                        <View style={{ marginTop: 10 }} ></View>
                        <Button
                            title="setVolume"
                            onPress={() => {
                                SoundPlayer.setVolume(1);
                            }}
                        />
                        <View style={{ marginTop: 10 }} ></View>
                    </View>
                </View>
            </ScrollView>
        </>
    )
}

export default SoundPlayerDemo;
```

## 使用 Codegen

本库已经适配了 `Codegen` ，在使用前需要主动执行生成三方库桥接代码，详细请参考[ Codegen 使用文档](/codegen.md)。

## 2. Link

|                     | 是否支持autolink | RN框架版本 |
|---------------------|-----------------|------------|
| ~0.15.0              |  Yes             |  0.82     |
| ~0.14.6              |  No              |  0.77     |
| ~0.14.6              |  No              |  0.72     |

使用AutoLink的工程需要根据该文档配置，Autolink框架指导文档：https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

如您使用的版本支持 Autolink，并且工程已接入 Autolink，可跳过ManualLink配置。
<details>
  <summary>ManualLink: 此步骤为手动配置原生依赖项的指导</summary>

首先需要使用 DevEco Studio 打开项目里的 HarmonyOS 工程 `harmony`。

### 2.1. 在工程根目录的 `oh-package.json5` 添加 overrides 字段

```json
{
  ...
  "overrides": {
    "@rnoh/react-native-openharmony" : "file:./react_native_openharmony"
  }
}
```

### 2.2. 引入原生端代码

目前有两种方法：

- 通过 har 包引入；
- 直接链接源码。

方法一：通过 har 包引入（推荐）

> [!TIP] har 包位于三方库安装路径的 `harmony` 文件夹下。

打开`entry/oh-package.json5`，添加以下依赖：

```json
"dependencies": {
    "@react-native-oh-tpl/react-native-sound-player": "file:../../node_modules/@react-native-oh-tpl/react-native-sound-player/harmony/rn_sound_player.har"
  }
```

点击右上角的 `sync` 按钮，

或者在命令行终端执行：

```bash
cd entry
ohpm install
```

方法二：直接链接源码

> [!TIP] 如需使用直接链接源码，请参考[直接链接源码说明](/link-source-code.md)。

### 2.3. 配置 CMakeLists 和引入 RNSoundPlayerPackage

打开 `entry/src/main/cpp/CMakeLists.txt`，添加：

```diff
+ set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")

# RNOH_BEGIN: manual_package_linking_1
+ add_subdirectory("${OH_MODULES}/@react-native-oh-tpl/react-native-sound-player/src/main/cpp" ./sound-player)
# RNOH_END: manual_package_linking_1

# RNOH_BEGIN: manual_package_linking_2
+ target_link_libraries(rnoh_app PUBLIC rnoh_sound_player)
# RNOH_END: manual_package_linking_2
```

打开 `entry/src/main/cpp/PackageProvider.cpp`，添加：

```diff
#include "RNOH/PackageProvider.h"
#include "generated/RNOHGeneratedPackage.h"
+ #include "RNSoundPlayerPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
      std::make_shared<RNOHGeneratedPackage>(ctx),
+      std::make_shared<RNSoundPlayerPackage>(ctx)
    };
}
```

###  2.4. 在 ArkTs 侧引入 RNSoundPlayerPackage

打开 `entry/src/main/ets/RNPackagesFactory.ts`，添加：

```diff
  ...
+ import {RNSoundPlayerPackage} from '@react-native-oh-tpl/react-native-sound-player/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
+   new RNSoundPlayerPackage(ctx)
  ];
}
```
</details>

### 2.5. 运行

点击右上角的 `sync` 按钮，

或者在命令行终端执行：

```bash
cd entry
ohpm install
```

然后编译、运行即可。

## 3. 约束与限制

### 3.1. 兼容性

请到三方库相应的 Releases 发布地址查看 Release 配套的版本信息：[@react-native-oh-tpl/react-native-sound-player Releases](https://github.com/react-native-oh-library/react-native-sound-player/releases)。

## 4. 属性

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

| Name        | Description                                       | Type   | Required | Platform    | HarmonyOS Support |
| ----------- | ------------------------------------------------- | ------ | -------- |-------------| ----------------- |
| playSoundFileAsync | 异步播放名为 `fileName`、类型为 `fileType` 的音频文件。 | function | no      | /           | yes          |
| loadSoundFileAsync | 异步加载名为 `fileName`、类型为 `fileType` 的音频文件，但不播放。 | function | no     | /           | yes        |
| playUrlAsync | 异步播放来自 URL 的音频。 | function | no     | /           | yes        |
| loadUrlAsync | 异步加载来自指定 `url` 的音频，但不播放。 | function | no     | /           | yes        |
| playAssetAsync | 异步播放来自资源文件的音频，资源编号可通过 `require('./assets/tone.mp3')` 获取。 | function | no     | /           | yes        |
| loadAssetAsync | 异步加载来自资源文件的音频，但不播放。 | function | no     | /           | yes        |
| playAsync | 异步播放已加载的音频文件。该方法与 `resumeAsync` 相同。 | function | no     | /           | yes        |
| pauseAsync | 异步暂停当前正在播放的文件。 | function | no     | /           | yes        |
| resumeAsync | 异步从暂停状态恢复，并继续播放同一个文件。该方法与 `playAsync` 相同。 | function | no     | /           | yes        |
| stopAsync | 异步停止播放。 | function | no     | /           | yes        |
| playSoundFile | 播放名为 `fileName`、类型为 `fileType` 的音频文件。 | function | no      | Android/iOS | no             |
| loadSoundFile | 加载名为 `fileName`、类型为 `fileType` 的音频文件，但不播放。 | function | no     | Android/iOS | no           |
| playUrl | 播放来自 URL 的音频。 | function | no     | Android/iOS | no           |
| loadUrl | 加载来自指定 `url` 的音频，但不播放。 | function | no     | Android/iOS | no           |
| playAsset | 播放来自资源文件的音频，资源编号可通过 `require('./assets/tone.mp3')` 获取。 | function | no     | Android/iOS | no           |
| loadAsset | 加载来自资源文件的音频，但不播放。 | function | no     | Android/iOS | no           |
| onFinishedPlaying | 订阅“播放完成”事件。文件播放结束时会调用 `callback` 函数。***\*该方法即将废弃，请改用** **`addEventListener`** \**。 | function | no     | All         | yes               |
| onFinishedLoading | 订阅“加载完成”事件。文件加载完成后会调用 `callback` 函数，也就是文件已可用于 `play()`、`resume()`、`getInfo()` 等操作。***\*该方法即将废弃，请改用** **`addEventListener`** \**。 | function | no     | All         | yes               |
| addEventListener | 订阅任意事件。返回一个订阅对象。通过此方法创建的订阅不能通过调用 unmount() 移除。你需要在不再需要该事件监听时，或者组件卸载时，调用 `yourSubscriptionObject.remove()`。 | function | no     | All         | yes               |
| play | 播放已加载的音频文件。该方法与 `resume` 相同。 | function | no     | Android/iOS | no           |
| pause | 暂停当前正在播放的文件。 | function | no     | Android/iOS | no           |
| resume | 从暂停状态恢复，并继续播放同一个文件。该方法与 `play` 相同。 | function | no     | Android/iOS | no           |
| stop | 停止播放。 | function | no     | Android/iOS | no           |
| seek | 跳转到当前播放文件的指定秒数位置。 | function | no     | All         | yes               |
| setVolume | 设置当前播放器的音量，不会修改设备音量。 | function | no     | All         | yes               |
| setNumberOfLoops | 0 表示仅播放一次，其他数字表示无限循环。 | function | no     | All         | yes               |
| getInfo | 获取当前挂载音频媒体的 currentTime 和 duration。该方法返回一个 promise，解析为包含 currentTime 和 duration 属性的对象。 | function | no     | All         | yes               |
| unmount | 取消订阅“播放完成”和“加载完成”事件。***\*该方法即将废弃，请改用** **`addEventListener`** **，并在不再需要监听时通过调用** **`yourSubscriptionObject.remove()`*****\* 进行移除。 | function | no     | All         | yes               |
| playSoundFileWithDelay | 仅 iOS 可用。将在当前设备时间的 `delay` 秒后播放名为 `fileName`、类型为 `fileType` 的音频文件。 | function | no     | iOS         | no           |
| setSpeaker | 将默认音频输出切换为扬声器。 | function | no     | iOS         | no           |
| setMixAudio | 如果设置此选项，你的音频将与后台应用中播放的音频混合，例如音乐应用。 | function | no     | iOS         | no           |
| setMixAudioAsync | 异步方法。如果设置此选项，你的音频将与后台应用中播放的音频混合，例如音乐应用。 | function | no     | /           | yes        |
| setSpeakerAsync | 异步方法。将默认音频输出切换为扬声器。                                    | function | no     | /           | yes        |

## 5. 遗留问题
- [ ] 因系统侧暂未提供AVPlayer播放器生成和控制的同步方法，库依赖AVPlayer实现的同步功能暂未实现。需系统侧提供后补充。 问题：[issue#6](https://github.com/react-native-oh-library/react-native-sound-player/issues/6)。
- [ ] 系统媒体播放器AVPlayer在使用playUrlAsync和loadUrlAsync接口方法播放m4a、aac、wav、flac、amr和ape等网络音频格式时异常。 问题：[issue#12](https://github.com/react-native-oh-library/react-native-sound-player/issues/12)。
- [ ] rn的js侧不支持ogg、flac、amr、ape格式，导致无法通过import或require方式导入文件，因而无法通过playAssetAsync、loadAssetAsync方式进行播放。 问题：[issue#11](https://github.com/react-native-oh-library/react-native-sound-player/issues/11)。

## 6. 其他
由于系统avplayer未提供同步方法，导致库的同步接口能力无法实现。因此被替换为同名追加Async的异步方法，具体方法如下：
- playSoundFile
- loadSoundFile
- playUrl
- loadUrl
- playAsset
- loadAsset
- play
- pause
- resume
- stop
- setSpeaker
- setMixAudio

以下接口系统没有对应能力，不支持：
- playSoundFileWithDelay

目前，系统全量支持以下音频格式的播放和控制：mp3

## 7. 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/johnsonsu/react-native-sound-player/blob/master/LICENSE)，请自由地享受和参与开源。