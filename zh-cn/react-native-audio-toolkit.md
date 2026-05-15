> 模板版本：v0.4.0

<p align="center">
  <h1 align="center"> <code>@react-native-community/audio-toolkit</code> </h1>
</p>

本项目基于 [@react-native-community/audio-toolkit](https://github.com/react-native-audio-toolkit/react-native-audio-toolkit) 开发。

该第三方库的仓库已迁移至 Gitcode，且支持直接从 npm 下载，新的包名为：@react-native-ohos/audio-toolkit。 版本所属关系如下：

| 三方库名称    | 三方库版本    | 发布信息     | 支持RN版本    | Autolink     | 编译API版本     | 社区基线版本    | npm地址                |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/audio-toolkit | ~ 2.2.0    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-audio-toolkit/releases) | 0.82.* | 是 | API12+ | 2.0.3 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/audio-toolkit) | 
| @react-native-ohos/audio-toolkit | ~ 2.1.0    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-audio-toolkit/releases) | 0.77.* | 否 | API12+ | 2.0.3 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/audio-toolkit) | 
| @react-native-ohos/audio-toolkit | ~ 2.0.4    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-audio-toolkit/releases) | 0.72.* | 是 | API12+ | 2.0.3 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/audio-toolkit) | 
| @react-native-oh-tpl/audio-toolkit | <= 2.0.3-0.0.5@deprecated | [Github Releases(deprecated)](https://github.com/react-native-oh-library/react-native-audio-toolkit/releases) | 0.72.* | 否 | API12+ | 2.0.3 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/audio-toolkit) | 

## 1. 安装与使用

进入到工程目录并输入以下命令：

<!-- tabs:start -->

#### npm

```bash
npm install @react-native-ohos/audio-toolkit
```

#### yarn

```bash
yarn add @react-native-ohos/audio-toolkit
```

<!-- tabs:end -->

下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名不变。

> [!TIP] # demo使用了三方库[@react-native-oh-tpl/react-native-slider](https://gitcode.com/OpenHarmony-RN/usage-docs/blob/master/zh-cn/react-native-slider.md)

> [!TIP] # demo使用了权限三方库[@react-native-oh-tpl/react-native-permissions](https://gitcode.com/OpenHarmony-RN/usage-docs/blob/master/zh-cn/react-native-permissions.md)

```tsx
import React, { Component } from 'react';
import { Button, PermissionsAndroid, Platform, StyleSheet, Switch, Text, View, ScrollView } from 'react-native';
import Slider from '@react-native-oh-tpl/react-native-slider';
import { Player, Recorder, MediaStates } from '@react-native-community/audio-toolkit';
import RTNPermissions, {RESULTS} from "@react-native-oh-tpl/react-native-permissions";

const filename = 'test.mp4';


type Props = {};

type State = {
  playPauseButton: string,
  recordButton: string,

  stopButtonDisabled: boolean,
  playButtonDisabled: boolean | undefined,
  recordButtonDisabled: boolean,

  recordPauseButtonDisabled: boolean,

  loopButtonStatus: boolean,
  progress: number,

  error: string | null
};

export default class App extends Component<Props, State> {
  player: Player | null = null;
  recorder: Recorder | null = null;
  lastSeek: number = 0;
  _progressInterval: NodeJS.Timeout | null = null;

  constructor(props: Props) {
    super(props);

    this.state = {
      playPauseButton: 'Preparing...',
      recordButton: 'Preparing...',

      stopButtonDisabled: true,
      playButtonDisabled: true,
      recordButtonDisabled: true,
      recordPauseButtonDisabled:true,

      loopButtonStatus: false,
      progress: 0,

      error: null
    };
  }

  componentWillMount() {
    this.player = null;
    this.recorder = null;
    this.lastSeek = 0;
    this._reloadPlayer();
    this._reloadRecorder();

    this._progressInterval = setInterval(() => {
      if (this.player && this._shouldUpdateProgressBar()) {
        let currentProgress = Math.max(0, this.player.currentTime) / this.player.duration;
        if (isNaN(currentProgress)) {
          currentProgress = 0;
        }
        this.setState({ progress: currentProgress });
      }
    }, 100);
  }

  componentWillUnmount() {
    if (this._progressInterval) {
      clearInterval(this._progressInterval);
    }
  }

  _shouldUpdateProgressBar() {
    // Debounce progress bar update by 200 ms
    return Date.now() - this.lastSeek > 200;
  }

  _updateState() {

    this.setState({
      playPauseButton: this.player && this.player.isPlaying ? 'Pause' : 'Play',
      recordButton: this.recorder && this.recorder.isRecording ? 'Stop' : 'Record',

      recordPauseButtonDisabled: !this.recorder || !this.recorder.isRecording,

      stopButtonDisabled: !this.player || !this.player.canStop,
      playButtonDisabled: !this.player || !this.player.canPlay || this.recorder?.isRecording,
      recordButtonDisabled: (!this.recorder || (this.player && !this.player.isStopped)) ?? true,
    });
  }

  _playPause() {
    this.player?.playPause((err, paused) => {
      if (err) {
        this.setState({
          error: err.message
        });
      }
      this._updateState();
    });
  }

  _stop() {
    this.player?.stop(() => {
      this._updateState();
    });
  }

  _seek(percentage: number) {
    if (!this.player) {
      return;
    }

    this.lastSeek = Date.now();
    let position = percentage * this.player.duration;

    this.player.seek(position, () => { });
  }

  _getPlayPath() {
    if (this.recorder) {
      return this.recorder.fsPath;
    }
    return filename;
  }

  _reloadPlayer() {
    if (this.player) {
      this.player.destroy();
    }
    this.player = new Player(this._getPlayPath(), {
      autoDestroy: false
    }).prepare((err) => {
      if (err) {
        console.log('error at _reloadPlayer():');
        console.log(err);
      } else {
        if (this.player) {
          this.player.looping = this.state.loopButtonStatus;
        }
      }

      this._updateState();
    });

    this._updateState();

    this.player.on('ended', () => {
      this._updateState();
    });
    this.player.on('pause', () => {
      this._updateState();
    });
  }

  _reloadRecorder() {
    if (this.recorder) {
      this.recorder.destroy();
    }

    this.recorder = new Recorder(filename, {
      bitrate: 256000,
      channels: 2,
      sampleRate: 44100,
      quality: 'max'
    });

    this._updateState();
  }

  _toggleRecord() {
    if(this.recorder && this.recorder.state === MediaStates.PAUSED){
      this.recorder?.record((err) => {
        this._updateState();
      })
      return
    }
    if (this.player) {
      this.player.destroy();
    }

    let recordAudioRequest;
    if (Platform.OS == 'android') {
      recordAudioRequest = this._requestRecordAudioPermission();
    } else if (Platform.OS === 'harmony') {
      recordAudioRequest = this._requestRecordAudioPermissionHs();
    } else {
      recordAudioRequest = new Promise(function (resolve, reject) { resolve(true); });
    }

    recordAudioRequest.then((hasPermission) => {
      if (!hasPermission) {
        this.setState({
          error: 'Record Audio Permission was denied'
        });
        return;
      }
     
      this.recorder?.toggleRecord((err, stopped) => {
        if (err) {
          this.setState({
            error: err.message
          });
        }
        if (stopped) {
          this._reloadPlayer();
          this._reloadRecorder();
        }
        this._updateState();
      });
    });
  }

  
  async _requestRecordAudioPermissionHs() {
    try {
      let check = await RTNPermissions.request('ohos.permission.MICROPHONE');
      console.info("RTNPermissions===== request", check);
      if (check === RESULTS.GRANTED) {
        return true;
      } else {
        return false;
      }
    } catch (err) {
      console.error(err);
      return false;
    }
  }

  async _requestRecordAudioPermission() {
    try {
      const granted = await PermissionsAndroid.request(
        PermissionsAndroid.PERMISSIONS.RECORD_AUDIO,
        {
          title: 'Microphone Permission',
          message: 'ExampleApp needs access to your microphone to test react-native-audio-toolkit.',
          buttonNeutral: 'Ask Me Later',
          buttonNegative: 'Cancel',
          buttonPositive: 'OK',
        },
      );
      if (granted === PermissionsAndroid.RESULTS.GRANTED) {
        return true;
      } else {
        return false;
      }
    } catch (err) {
      console.error(err);
      return false;
    }
  }

  _toggleLooping(value: boolean) {
    this.setState({
      loopButtonStatus: value
    });
    if (this.player) {
      this.player.looping = value;
    }
  }

  render() {
    return (
      <ScrollView>
        <View>
          <Text style={styles.title}>
            Playback
          </Text>
        </View>
        <View >
          <Button title={this.state.playPauseButton} disabled={this.state.playButtonDisabled} onPress={() => this._playPause()} />
          <Button title={'Stop'} disabled={this.state.stopButtonDisabled} onPress={() => this._stop()} />
        </View>
        <View style={styles.settingsContainer}>
          <Switch
            onValueChange={(value) => this._toggleLooping(value)}
            value={this.state.loopButtonStatus} />
          <Text>Toggle Looping</Text>
        </View>
        <View style={styles.slider}>
          <Slider step={0.0001} disabled={this.state.playButtonDisabled} onValueChange={(percentage) => this._seek(percentage)} value={this.state.progress} />
        </View>
        <View>
          <Text style={styles.title}>
            Recording
          </Text>
        </View>
        <View>
          <Button title={this.state.recordButton} disabled={this.state.recordButtonDisabled} onPress={() => this._toggleRecord()} />
        </View>
        
        <View style={styles.recordPause}>
          <Button title={'Pause recording'} disabled={this.state.recordPauseButtonDisabled} onPress={() => {
            this.recorder?.pause((err) => {
              this._updateState();
            })
          }} />
        </View>
        <View>
          <Text style={styles.errorMessage}>{this.state.error}</Text>
        </View>
      </ScrollView>
    );
  }
}

const styles = StyleSheet.create({
  slider: {
    height: 10,
    margin: 10,
    marginBottom: 30,
  },
  settingsContainer: {
    alignItems: 'center',
  },
  container: {
    borderRadius: 4,
    borderWidth: 0.5,
    borderColor: '#d6d7da',
  },
  title: {
    fontSize: 19,
    fontWeight: 'bold',
    textAlign: 'center',
    padding: 20,
  },
  errorMessage: {
    fontSize: 15,
    textAlign: 'center',
    padding: 10,
    color: 'red'
  },
  recordPause:{
    marginTop:15
  }
});
```

## 2. Link

|                                      | 是否支持autolink | RN框架版本 |
|--------------------------------------|-----------------|------------|
| ~2.2.0                               |  Yes             |  0.82     |
| ~2.1.0                               |  No              |  0.77     |
| ~2.0.4                              |  Yes             |  0.72     |
| <= 2.0.3-0.0.5@deprecated            |  No              |  0.72     |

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
    "@react-native-ohos/audio-toolkit": "file:../../node_modules/@react-native-ohos/audio-toolkit/harmony/audio_toolkit.har"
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

### 2.3. 配置 CMakeLists 和引入 AudioToolkitPackage

打开 `entry/src/main/cpp/CMakeLists.txt`，添加：

```diff
+ set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")

# RNOH_BEGIN: manual_package_linking_1
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/audio-toolkit/src/main/cpp" ./audio-toolkit)
# RNOH_END: manual_package_linking_1

# RNOH_BEGIN: manual_package_linking_2
+ target_link_libraries(rnoh_app PUBLIC rnoh_audio_toolkit)
# RNOH_END: manual_package_linking_2
```

打开 `entry/src/main/cpp/PackageProvider.cpp`，添加：

```diff
#include "RNOH/PackageProvider.h"
#include "generated/RNOHGeneratedPackage.h"
+ #include "AudioToolkitPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
        std::make_shared<RNOHGeneratedPackage>(ctx),
+       std::make_shared<AudioToolkitPackage>(ctx),
    };
}
```

### 2.4. 在 ArkTs 侧引入 AudioModulesPackage

打开 `entry/src/main/ets/RNPackagesFactory.ts`，添加：

```diff
  ...
+ import { AudioModulesPackage } from '@react-native-ohos/audio-toolkit/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
+   new AudioModulesPackage(ctx)
  ];
}
```

</details>

## 2.5. 运行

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

- 如果 source 使用网络 url 应用需要申请网络权限

  在`entry/src/main/module.json5`中添加

```json
requestPermissions: [
  {
    name: "ohos.permission.INTERNET",
  },
],
```

- 如果使用录音功能，需要申请录音权限

  在`entry/src/main/module.json5`中添加

```json
requestPermissions: [
  {
      "name": "ohos.permission.MICROPHONE",
      "reason": "$string:EntryAbility_desc",
        "usedScene": {
          "abilities": [
            "MainAbility"
          ],
         "when": "inuse"
       }
    },
],
```
## 4. 属性

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

**Player**

| Name                        | Description                                                  | Type               | Required | Platform | HarmonyOS Support |
| --------------------------- | ------------------------------------------------------------ | ------------------ | -------- | -------- | ----------------- |
| autoDestroy                 | 播放结束是否自毁，如果没有设置需要调用player.destroy()销毁对象 | boolean            | no       | All      | yes               |
| continuesToPlayInBackground | 是否在后台继续播放 | boolean            | no       | Android  | yes               |
| category                    | 定义音频会话类别，详细请参考<br />https://developer.apple.com/documentation/avfoundation/avaudiosession/category | PlaybackCategories | no       | IOS      | no                |
| mixWithOthers               | 是否混合播放其他音频源，如果未设置，播放音频将停止其他来源的音频 | boolean            | no       | Android/IOS   | no                |
| looping                     | 是否循环播放，若为true，播放完成后会自动从开头开始播放 | boolean            | no       | All      | yes               |
| volume                      | 播放音量，该值从0.0 (静音) 到 1.0 (全音量). | Number             | no       | All      | yes               |
| speed                       | 播放速度 | Number             | no       | All      | yes               |

**Recorder**

| Name             | Description                                                  | Type   | Required | Platform | HarmonyOS Support |
| ---------------- | ------------------------------------------------------------ | ------ | -------- | -------- | ----------------- |
| bitrate          | 设置记录器的比特率，单位为比特每秒             | Number | no       | All      | yes               |
| channels         | 设置通道数量                                       | Number | no       | All      | yes               |
| sampleRate       | 设置每秒采样数                              | Number | no       | All      | yes               |
| format           | 格式，跨平台: 'mp4', <br>Android: 'ogg', 'webm', 'amr'<br>HarmonyOS: 'm4a' | String | no       | All      | yes               |
| encoder          | 编码器. 可能值:<br />'aac', 'mp4', 'webm', 'ogg', 'amr'<br />HarmonyOS 支持: 'aac'| String | no       | Android      | partially ('aac')               |
| quality          | 录音质量，可能值: 'min', 'low', 'medium', 'high', 'max' | String | no       | IOS       | no               |

### 状态 state - Number (read only)

```json
var MediaStates = {
  DESTROYED: -2,
  ERROR: -1,
  IDLE: 0,
  PREPARING: 1,
  PREPARED: 2,
  SEEKING: 3,
  PLAYING: 4,   // only for Player
  RECORDING: 4, // only for Recorder
  PAUSED: 5
};
```

## 5. 静态方法

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

**Player**

| Name      | Description                                                  | Type     | Required | Platform | HarmonyOS Support |
| --------- | ------------------------------------------------------------ | -------- | -------- | -------- | ----------------- |
| prepare   | 准备播放初始化时提供的文件。此方法是可选调用的，但预加载文件可能很有用，这样调用 play() 时文件可以立即开始播放。否则，文件会在调用 play() 时准备，这可能会导致轻微延迟。<br />当文件准备好通过 `play()` 播放时，回调函数的第一个参数为空。如果发生错误，回调函数的第一个参数为错误对象。有关更多信息，请参阅回调函数部分。 | function | no       | All      | yes               |
| play      | 开始播放。<br />如果提供了回调函数，则在播放开始时调用。 | function | no       | All      | yes               |
| pause     | 暂停播放。通过调用不带参数的 `play()` 可以恢复播放。<br />操作完成后调用回调函数。 | function | no       | All      | yes               |
| playPause | 用于切换暂停状态的辅助方法。<br />操作完成后调用回调函数。回调函数接收 `Object error` 作为第一个参数，`Boolean paused` 作为第二个参数，指示播放器最终是播放状态（false）还是暂停状态（true）。 | function | no       | All      | yes               |
| stop      | 停止播放。<br />如果初始化时设置了 `autoDestroy` 选项，则会从内存中清除所有媒体资源。在这种情况下，播放器不应再使用。 | function | no       | All      | yes               |
| destroy   | 停止播放并销毁播放器。播放器不应再使用。<br />操作完成后调用回调函数。 | function | no       | All      | yes               |
| seek      | 在当前播放的媒体中进行搜索。`position` 是距开始位置的偏移量。<br />如果提供了回调函数，则在搜索操作完成时调用。如果在前一个搜索操作完成之前执行另一个搜索操作，前一个操作的回调函数会收到一个错误，`err` 字段设置为 `oldcallback`。在这种情况下，前一个操作可能不应该执行任何操作。 | function | no       | All      | yes               |

**Recorder**

| Name    | Description                                                  | Type     | Required | Platform | HarmonyOS Support |
| ------- | ------------------------------------------------------------ | -------- | -------- | -------- | ----------------- |
| prepare | 准备录制到初始化时提供的文件。此方法是可选调用的，但调用它可能有助于确保调用 record() 后立即开始录制。否则，录制会在调用 record() 时准备，这可能会导致轻微延迟。注意：假设这会立即擦除目标文件。 | function | no       | All      | yes               |
| record  | 开始录制到 `path` 中的文件。录制开始后调用回调函数，如果发生错误则传入错误对象。 | function | no       | All      | yes               |
| stop    | 停止录制并保存文件。录制停止后调用回调函数，如果发生错误则传入错误对象。调用 stop 后，录制器会被销毁，不应再使用。 | function | no       | All      | yes               |
| destroy | 销毁录制器。仅应在已构造录制器但由于某种原因不再需要时使用。<br />操作完成后调用回调函数。 | function | no       | All      | yes               |

## 6. 遗留问题

- [ ] Recorder的encoder属性问题：目前仅支持aac,待后续底层能力开放增加其他格式: [issue#15](https://github.com/react-native-oh-library/react-native-audio-toolkit/issues/15)

## 7. 其他

- Player的category、mixWithOthers属性 HarmonyOS不支持

- Recorder的quality属性 HarmonyOS不支持

## 8. 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/react-native-audio-toolkit/react-native-audio-toolkit/tree/master?tab=MIT-1-ov-file#readme) ，请自由地享受和参与开源。

