> 模板版本：v0.2.2

<p align="center">
  <h1 align="center"> <code>react-native-audio-recorder-player</code> </h1>
</p>
<p align="center">
    <a href="https://github.com/hyochan/react-native-audio-recorder-player">
        <img src="https://img.shields.io/badge/platforms-android%20|%20ios%20|%20harmony%20-lightgrey.svg" alt="Supported platforms" />
    </a>
    <a href="https://github.com/hyochan/react-native-audio-recorder-player/blob/main/LICENSE">
        <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License" />
    </a>
</p>

> [!TIP] [Github 地址](https://github.com/react-native-oh-library/react-native-audio-recorder-player)

## 安装与使用

请到三方库的 Releases 发布地址查看配套的版本信息：[@react-native-oh-tpl/react-native-audio-recorder-player Releases](https://github.com/react-native-oh-library/react-native-audio-recorder-player/releases)，并下载适用版本的 tgz 包。

进入到工程目录并输入以下命令：

> [!TIP] # 处替换为 tgz 包的路径

#### **npm**

```bash
npm install @react-native-oh-tpl/react-native-audio-recorder-player@file:#
```

#### **yarn**

```bash
yarn add @react-native-oh-tpl/react-native-audio-recorder-player@file:#
```

下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名不变。

```js
import AudioRecorderPlayer from "react-native-audio-recorder-player";

const audioRecorderPlayer = new AudioRecorderPlayer();

onStartRecord = async () => {
  const result = await this.audioRecorderPlayer.startRecorder();
  this.audioRecorderPlayer.addRecordBackListener((e) => {
    this.setState({
      recordSecs: e.currentPosition,
      recordTime: this.audioRecorderPlayer.mmssss(
        Math.floor(e.currentPosition)
      ),
    });
    return;
  });
  console.log(result);
};

onStopRecord = async () => {
  const result = await this.audioRecorderPlayer.stopRecorder();
  this.audioRecorderPlayer.removeRecordBackListener();
  this.setState({
    recordSecs: 0,
  });
  console.log(result);
};

onStartPlay = async () => {
  console.log("onStartPlay");
  const msg = await this.audioRecorderPlayer.startPlayer();
  console.log(msg);
  this.audioRecorderPlayer.addPlayBackListener((e) => {
    this.setState({
      currentPositionSec: e.currentPosition,
      currentDurationSec: e.duration,
      playTime: this.audioRecorderPlayer.mmssss(Math.floor(e.currentPosition)),
      duration: this.audioRecorderPlayer.mmssss(Math.floor(e.duration)),
    });
    return;
  });
};

onPausePlay = async () => {
  await this.audioRecorderPlayer.pausePlayer();
};

onStopPlay = async () => {
  console.log("onStopPlay");
  this.audioRecorderPlayer.stopPlayer();
  this.audioRecorderPlayer.removePlayBackListener();
};
```
完整实例参考：[Example](https://github.com/react-native-oh-library/react-native-audio-recorder-player/blob/sig/Example/App.tsx)

## Link

目前 HarmonyOS 暂不支持 AutoLink，所以 Link 步骤需要手动配置。

首先需要使用 DevEco Studio 打开项目里的 HarmonyOS 工程 `harmony`

### 在工程根目录的 `oh-package.json5` 添加 overrides 字段

```json
{
  ...
  "overrides": {
    "@rnoh/react-native-openharmony" : "./react_native_openharmony"
  }
}
```

### 引入原生端代码

目前有两种方法：

1. 通过 har 包引入（在 IDE 完善相关功能后该方法会被遗弃，目前首选此方法）；
2. 直接链接源码。

方法一：通过 har 包引入（推荐）

> [!TIP] har 包位于三方库安装路径的 `harmony` 文件夹下。

打开 `entry/oh-package.json5`，添加以下依赖

```json
"dependencies": {
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony",

    "@react-native-oh-tpl/react-native-audio-recorder-player": "file:../../node_modules/@react-native-oh-tpl/react-native-audio-recorder-player/harmony/audio_recorder_player.har"
  }
```

点击右上角的 `sync` 按钮

或者在终端执行：

```bash
cd entry
ohpm install
```

方法二：直接链接源码

> [!TIP] 如需使用直接链接源码，请参考[直接链接源码说明](/zh-cn/link-source-code.md)

### 配置 CMakeLists 和引入 RNAudioRecorderPlayerPackage

打开 `entry/src/main/cpp/CMakeLists.txt`，添加：

```diff
project(rnapp)
cmake_minimum_required(VERSION 3.4.1)
set(CMAKE_SKIP_BUILD_RPATH TRUE)
set(RNOH_APP_DIR "${CMAKE_CURRENT_SOURCE_DIR}")
set(NODE_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../../../node_modules")
+ set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")
set(RNOH_CPP_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../../../../../../react-native-harmony/harmony/cpp")
set(LOG_VERBOSITY_LEVEL 1)
set(CMAKE_ASM_FLAGS "-Wno-error=unused-command-line-argument -Qunused-arguments")
set(CMAKE_CXX_FLAGS "-fstack-protector-strong -Wl,-z,relro,-z,now,-z,noexecstack -s -fPIE -pie")
set(WITH_HITRACE_SYSTRACE 1) # for other CMakeLists.txt files to use
add_compile_definitions(WITH_HITRACE_SYSTRACE)

add_subdirectory("${RNOH_CPP_DIR}" ./rn)

# RNOH_BEGIN: manual_package_linking_1
add_subdirectory("../../../../sample_package/src/main/cpp" ./sample-package)
+ add_subdirectory("${OH_MODULES}/@react-native-oh-tpl/react-native-audio-recorder-player/src/main/cpp" ./audio_recorder_player)
# RNOH_END: manual_package_linking_1

file(GLOB GENERATED_CPP_FILES "./generated/*.cpp")

add_library(rnoh_app SHARED
    ${GENERATED_CPP_FILES}
    "./PackageProvider.cpp"
    "${RNOH_CPP_DIR}/RNOHAppNapiBridge.cpp"
)
target_link_libraries(rnoh_app PUBLIC rnoh)

# RNOH_BEGIN: manual_package_linking_2
target_link_libraries(rnoh_app PUBLIC rnoh_sample_package)
+ target_link_libraries(rnoh_app PUBLIC rnoh_audio_recorder_player)
# RNOH_END: manual_package_linking_2
```

打开 `entry/src/main/cpp/PackageProvider.cpp`，添加：

```diff
#include "RNOH/PackageProvider.h"
#include "SamplePackage.h"
+ #include "RNAudioRecorderPlayerPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
      std::make_shared<SamplePackage>(ctx),
+     std::make_shared<RNAudioRecorderPlayerPackage>(ctx)
    };
}
```

### 在 ArkTs 侧引入 AsynStorage Package

打开 `entry/src/main/ets/RNPackagesFactory.ts`，添加：

```diff
...
+   import {RNAudioRecorderPlayerPackage} from '@react-native-oh-tpl/react-native-audio-recorder-player/ts';
```
```diff
export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
    new SamplePackage(ctx),
+   new RNAudioRecorderPlayerPackage(ctx)
  ];
}

```

### 运行

点击右上角的 `sync` 按钮

或者在终端执行：

```bash
cd entry
ohpm install
```

然后编译、运行即可。

## 约束与限制

### 兼容性

要使用此库，需要使用正确的 React-Native 和 RNOH 版本。另外，还需要使用配套的 DevEco Studio 和 手机 ROM。

请到三方库相应的 Releases 发布地址查看 Release 配套的版本信息：[@react-native-oh-library/react-native-audio-recorder-player Releases](https://github.com/react-native-oh-library/react-native-audio-recorder-player/releases)

本文档内容基于以下版本验证通过：

1. RNOH: 0.72.28; SDK: HarmonyOS NEXT Developer Beta5 SDK; IDE:DevEco Studio NEXT Developer Beta5; ROM: 3.0.0.60;

### 权限要求

打开 entry/src/main/module.json5,添加

```
{
  "module": {
    "requestPermissions": [
     {"name": "ohos.permission.INTERNET"},//网络播放音频需添加
     {
        "name": "ohos.permission.MICROPHONE",
        "reason": "xxx",//自行配置
        "usedScene": {
          "abilities": [
            "EntryAbility"
          ],
          "when": "always"
        }
      },
      {
        "name": "ohos.permission.READ_MEDIA",
        "reason": "xxx",//自行配置
        "usedScene": {
          "abilities": [
            "EntryAbility"
          ],
          "when": "always"
        }
      },
      {
        "name": "ohos.permission.WRITE_MEDIA",
        "reason": "xxx",//自行配置
        "usedScene": {
          "abilities": [
            "EntryAbility"
          ],
          "when": "always"
        }
      },
    ]
  }
}
```

## API

> [!tip] "Platform"列表示该属性在原三方库上支持的平台。

> [!tip] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

| Name              | Description                                                                                                                                              | Type                                                                                                                | Required | Platform | HarmonyOS Support |
| ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- | -------- | -------- | ----------------- |
| `mmss`         | Convert milliseconds to minute:second string                             | function(milliseconds:number): string                                 | No       |  Android，iOS      | yes               |
| `mmssss`         | Convert milliseconds to minute:second:milliseconds string          | function(milliseconds:number): string                                | No       |  Android，iOS       | yes               |
| `setSubscriptionDuration`       | Set default callback time when starting recorder or player. Default to 0.5 which is 500ms| function(seconds:float):void     | No       |  Android，iOS       | yes               |
| `addRecordBackListener`      |Get callback from native module. Will receive currentPosition, currentMetering (if configured in startRecorder).                                                                                      | function(callBack:(value:RecordBackType)=>void): void                                               | No       |  Android，iOS      | Only currentMetering is not supported.               |
| `removeRecordBackListener`      |Removes recordBack listener.            | function(): void                                     | No       |  Android，iOS       | yes               |
| `addPlayBackListener`        | Get callback from native module. Will receive duration, currentPosition.                  | function(callBack:(value: PlayBackType)=>void): void  | No       |  Android，iOS       | yes               |
| `removePlayBackListener`        | Removes playback listener.                                                     | function(): void               | No       |  Android，iOS       | yes               |
| `startRecorder`      |Start recording. Not passing uri will save audio in default location. | function(uri?:string,audioSets?: AudioSet,meteringEnabled?: boolean): Promise< string >               | No       | Android，iOS      | uri support fd://file.fd,audioSets support Bitrate, Channels, SampleRate,  meteringEnabled is not supported.          |
| `pauseRecorder`     | Pause recording.                           | function() : Promise< string >                                        | No       | Android，iOS       | yes               |
| `resumeRecorder`           | Resume recording.     | function() : Promise< string >                                                                  | No       |  Android，iOS      | yes               |
| `stopRecorder` | Stop recording.                                        | function() : Promise< string >                                                                                                             | No       |  Android，iOS      | yes               |
| `startPlayer` | Start playing. Not passing the param will play audio in default location.                                        | function(uri?:string,httpHeaders?:Record<string,string>) : Promise< string >                                                                                                             | No       |  Android，iOS      | uri support starts with fd://file.fd,http,https, httpHeaders is not supported.            |
| `stopPlayer` | Stop playing.                                      | function() : Promise< string >                                                                                                             | No       |  Android，iOS      | yes               |
| `pausePlayer` | Pause playing.                                      | function() : Promise< string >                                                                                                             | No       |  Android，iOS     | yes               |
| `resumePlayer` | Resume playing.                                       | function() : Promise< string >                                                                                                             | No       |  Android，iOS      | yes               |
| `seekToPlayer` | Seek audio.                                   | function(milliseconds:number) : Promise< string >                                                                                                             | No       |  Android，iOS      | yes               |
| `setVolume` | Set volume of audio player (default 1.0, range: 0.0 ~ 1.0).                                      | function(volume:float) : Promise< string >                                                                                                             | No       |  Android，iOS     | yes               |

## 遗留问题

- [ ] 部分方法参数或回调不完全支持: [issue#2](https://github.com/react-native-oh-library/react-native-audio-recorder-player/issues/2)

## 其他

## 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/hyochan/react-native-audio-recorder-player/blob/main/LICENSE) ，请自由地享受和参与开源。
