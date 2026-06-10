> 文档模板：v0.4.1

# <center>react-native-sound</center>

本项目基于 [react-native-sound](https://github.com/zmxv/react-native-sound) 开发。

| 三方库名称    | 三方库版本    | 发布信息     | 支持RN版本    | Autolink     | 编译API版本     | 社区基线版本    | npm地址                |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-sound |  ~ 0.11.2-0.61.1    | [Github Releases](https://gitcode.com/du-wenboboo/usage-docs/releases?presetConfig={%22tags%22:0,%22release%22:0}) | 0.61.* | 否 | API12+ | 0.11.2 | [Npm Address](https://www.npmjs.com/package/react-native-sound) |

## 简介

react-native-sound 是短音频播放的首选轻量库，稳定、易用、跨平台，适合绝大多数音效与语音场景；不适合长音频流媒体或复杂音乐播放需求。<br/>

## 下载安装

使用RNOH0.61框架的工程需要根据该文档配置，RNOH0.61框架指导文档：https://gitcode.com/CPF-RN/usage-docs/blob/br_rnoh0.61/zh-cn/rnoh0.61_usage.md

进入到工程目录并输入以下命令：

**npm**

```bash
npm install @react-native-ohos/react-native-sound
```

**yarn**

```bash
yarn add @react-native-ohos/react-native-sound
```
## Link

|                                      | 是否支持autolink | RN框架版本 |
|-------------------------------------|-----------------|------------|
| ~ 0.11.2-0.61.1                     |  No              |  0.61    |


使用AutoLink的工程需要根据该文档配置，Autolink框架指导文档：https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

首先需要使用 DevEco Studio 打开项目里的 HarmonyOS 工程 `harmony`。

### 1.在工程根目录的 `oh-package.json5` 添加 overrides 字段

```json
{
  ...
  "overrides": {
    "@rnoh/react-native-openharmony" : "./react_native_openharmony"
  }
}
```

### 2.引入原生端代码

目前有两种方法：

1. 通过 har 包引入（在 IDE 完善相关功能后该方法会被遗弃，目前首选此方法）；
2. 直接链接源码。

方法一：通过 har 包引入（推荐）

> [!TIP] har 包位于三方库安装路径的 `harmony` 文件夹下。

打开 `entry/oh-package.json5`，添加以下依赖

RN 72
```json
"dependencies": {
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony",
    "@react-native-oh-tpl/react-native-sound": "file:../../node_modules/@react-native-oh-tpl/react-native-sound/harmony/sound.har"
  }
```
RN 77
```json
"dependencies": {
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony",
    "@react-native-ohos/react-native-sound": "file:../../node_modules/@react-native-ohos/react-native-sound/harmony/sound.har"
  }
```

点击右上角的 `sync` 按钮

或者在终端执行：

```bash
cd entry
ohpm install
```

方法二：直接链接源码

如需使用直接链接源码，请参考[直接链接源码说明](/link-source-code.md)

### 3.配置 CMakeLists 和引入 SoundPackge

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


+ # 0.61
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-sound/src/main/cpp" ./sound)
# RNOH_BEGIN: manual_package_linking_1

add_library(rnoh_app SHARED
    "./PackageProvider.cpp"
    "${RNOH_CPP_DIR}/RNOHAppNapiBridge.cpp"
)

target_link_libraries(rnoh_app PUBLIC rnoh)

# RNOH_BEGIN: manual_package_linking_2
target_link_libraries(rnoh_app PUBLIC rnoh_sample_package)
+ target_link_libraries(rnoh_app PUBLIC rnoh_sound)
# RNOH_BEGIN: manual_package_linking_2
```

打开 `entry/src/main/cpp/PackageProvider.cpp`，添加：

```diff
#include "RNOH/PackageProvider.h"
#include "SamplePackage.h"
+ #include "SoundPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
      std::make_shared<SamplePackage>(ctx),
+     std::make_shared<SoundPackage>(ctx),
    };
}
```

### 4.在 ArkTs 侧引入 SoundPackage

打开 `entry/src/main/ets/RNPackagesFactory.ts`，添加：

```diff
  ...
+ import { SoundPackage } from '@react-native-ohos/react-native-sound/ts';
export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
    new SamplePackage(ctx),
+   new SoundPackage(ctx)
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

本文档内容基于以下版本验证通过：

1. RNOH: 0.61; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

## 使用示例

下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名不变。

```tsx
import React, { useState } from "react";
import type { PropsWithChildren } from "react";
import {
  SafeAreaView,
  ScrollView,
  StatusBar,
  StyleSheet,
  Text,
  useColorScheme,
  View,
  Button,
} from "react-native";

import {
  Colors,
  DebugInstructions,
  Header,
  LearnMoreLinks,
  ReloadInstructions,
} from "react-native/Libraries/NewAppScreen";

import Sound from "react-native-sound";

type SectionProps = PropsWithChildren<{
  title: string;
  func: () => void;
}>;

type SliderSectionProps = PropsWithChildren<{
  duration: number;
  value: number;
  func: () => void;
}>;

function Section({ title, func }: SectionProps): JSX.Element {
  const isDarkMode = useColorScheme() === "dark";
  return (
    <View style={styles.sectionContainer}>
      <Button
        onPress={func}
        title={title}
        color="#2196f3"
        accessibilityLabel="Learn more about this purple button"
      />
    </View>
  );
}

function SoundDemo(): JSX.Element {
  const isDarkMode = useColorScheme() === "dark";
  const backgroundStyle = {
    backgroundColor: isDarkMode ? Colors.darker : Colors.lighter,
  };

  const navigationOptions = (props: {
    navigation: { state: { params: { title: any } } };
  }) => ({
    title: props.navigation.state.params.title,
  });

  let sound = new Sound("whoosh.mp3");

  const onPlay = () => {
    sound.play();
  };

  return (
    <SafeAreaView style={backgroundStyle}>
      <StatusBar
        barStyle={isDarkMode ? "light-content" : "dark-content"}
        backgroundColor={backgroundStyle.backgroundColor}
      />
      <ScrollView
        contentInsetAdjustmentBehavior="automatic"
        style={backgroundStyle}
      >
        <Header />

        <View
          style={{
            backgroundColor: isDarkMode ? Colors.black : Colors.white,
          }}
        >
          <Section title="play" func={onPlay}></Section>
        </View>
      </ScrollView>
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  sectionContainer: {
    marginTop: 12,
    paddingHorizontal: 24,
  },
  sectionTitle: {
    fontSize: 24,
    fontWeight: "600",
  },
  sectionDescription: {
    marginTop: 8,
    fontSize: 18,
    fontWeight: "400",
  },
  highlight: {
    fontWeight: "700",
  },
});

export default SoundDemo;
```

## 使用说明

### 常用的使用方法
```javascript
const AddMenuSetVolume10Test= (props: {
  setState: React.Dispatch<React.SetStateAction<boolean>>;
}) => {
  const addCustomMenuItem = () => {
    sound?.setVolume(1)
    props.setState(true);
  };

  return (
    <View style={styles.container}>
      <Button title={"设置音量为1"} onPress={addCustomMenuItem} />
    </View>
  );
};

const AddMenuSetVolume05Test= (props: {
  setState: React.Dispatch<React.SetStateAction<boolean>>;
}) => {
  const addCustomMenuItem = () => {
    sound?.setVolume(0.5)
    props.setState(true);
  };

  return (
    <View style={styles.container}>
      <Button title={"设置音量为0.5"} onPress={addCustomMenuItem} />
    </View>
  );
};

const AddMenuSetVolumeTest = (props: {
  setState: React.Dispatch<React.SetStateAction<boolean>>;
}) => {
  const addCustomMenuItem = () => {
    sound?.setVolume(0.2)
    props.setState(true);
  };

  return (
    <View style={styles.container}>
      <Button title={"设置音量为0.2"} onPress={addCustomMenuItem} />
    </View>
  );
};

const AddMenuVolumeTest = (props: {
  setState: React.Dispatch<React.SetStateAction<boolean>>;
}) => {
  const [volume, setVolume] = useState("")

  const addCustomMenuItem = () => {
    const volume = sound?.getVolume()
    setVolume(volume)
    props.setState(true);
  };

  return (
    <View style={styles.container}>
      <Text style={{ fontSize: 20 }}>{volume}</Text>
      <Button title={"获取音量"} onPress={addCustomMenuItem} />
    </View>
  );
};

const AddMenuDurationTest = (props: {
  setState: React.Dispatch<React.SetStateAction<boolean>>;
}) => {
  const [duration, setDuration] = useState("")

  const addCustomMenuItem = () => {
    const duration = sound?.getDuration()
    setDuration(duration)
    props.setState(true);
  };

  return (
    <View style={styles.container}>
      <Text style={{ fontSize: 20 }}>{duration}</Text>
      <Button title={"获取时长"} onPress={addCustomMenuItem} />
    </View>
  );
};

const AddMenuFileNameTest = (props: {
  setState: React.Dispatch<React.SetStateAction<boolean>>;
}) => {
  const [fileName, setFileName] = useState("")

  const addCustomMenuItem = () => {
    const fileName = sound?.getFilename()
    setFileName(fileName)
    props.setState(true);
  };

  return (
    <View style={{height:150}}>
      <Text style={{ fontSize: 20,height:110 }}>{fileName}</Text>
      <Button title={"获取文件名称"} onPress={addCustomMenuItem} />
    </View>
  );
};

const AddMenuResetTest = (props: {
  setState: React.Dispatch<React.SetStateAction<boolean>>;
}) => {
  const addCustomMenuItem = () => {
    sound?.reset();
    state = "reset"
    props.setState(true);
  };
  return (
    <View style={styles.container}>
      <Button title="重置" onPress={addCustomMenuItem} />
    </View>
  );
};

const AddMenuStopTest = (props: {
  setState: React.Dispatch<React.SetStateAction<boolean>>;
}) => {

  const addCustomMenuItem = () => {
    sound?.stop(() => {
      state = "stop"
    });
    props.setState(true);
  };
  return (
    <View style={styles.container}>
      <Button title={"停止"} onPress={addCustomMenuItem} />
    </View>
  );
};

const AddMenuPauseTest = (props: {
  setState: React.Dispatch<React.SetStateAction<boolean>>;
}) => {

  const addCustomMenuItem = () => {
    sound?.pause(() => {
      state = "pause"
    });
    props.setState(true);
  };
  return (
    <View style={styles.container}>
      <Button title={"暂停"} onPress={addCustomMenuItem} />
    </View>
  );
};

const AddMenuPlayTest = (props: {
  setState: React.Dispatch<React.SetStateAction<boolean>>;
}) => {
  const [playResult, setPlayResult] = useState("")

  const handlePlayComplete = (success: boolean) => {
    setPlayResult(success ? "success" : "failed")
    state = ""
  };

```


## 接口说明

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

| 名称                     | 参数类型          | 必填          | 平台   | HarmonyOS平台支持    | 描述 |
| ------------------------ | ------ | -------- | ----------- | ----------------- | -------------------------- |
| setActive | function | No | iOS | no | 设置设备激活状态 |
| setCategory | function | No | iOS、Android| no | 设置设备激活状态 |
| enable | function | No | iOS | no | 开启 / 关闭音频播放 |
| enableInSilenceMode | function | No | iOS | no | 静音模式下是否允许播放 |
| setMode | function | No | iOS | no | 设置会话模式 |
| setSpeakerphoneOn | function | No | Android | no | 开启扬声器 |

## API

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

| 名称                     | 参数类型          | 必填          | 平台   | HarmonyOS平台支持    | 描述 |
| ------------------------ | ------ | -------- | ------------- | --------- | ------------------------ |
| play | function | No | iOS、Android | yes | 开始播放音频 |
| pause | function | No | iOS、Android | yes | 暂停音频播放 |
| stop | function | No | iOS、Android | yes | 停止播放音频 |
| reset | function | No | Android | yes | 重置音频状态 |
| release | function | No | iOS、Android | yes | 释放音频资源 |
| getVolume | function | No | iOS、Android | yes | 获取音频音量 |
| setVolume | function | No | iOS、Android | yes | 设置相对音频音量 |
| getCurrentTime | function | No | iOS、Android | yes | 获取当前播放进度 |
| setCurrentTime | function | No | iOS、Android | yes | 设置播放进度 |
| getSpeed | function | No | iOS、Android | yes | 获取播放速度 |
| setSpeed | function | No | iOS、Android | yes | 设置播放速度 |
| getFilename | function | No | iOS、Android | yes | 获取音频文件名 |
| getDuration | function | No | iOS、Android | yes | 获取音频时长 |
| getNumberOfLoops | function | No | iOS、Android | yes | 获取音频循环状态 |
| setNumberOfLoops | function | No | iOS、Android | yes | 设置音频循环状态 |
| isPlaying | function | No | iOS、Android | yes | 判断音频是否正在播放 |
| isLoaded | function | No | iOS、Android | yes | 判断是否加载完成 |
| getPitch | function | No | Android | no | 获取音调 |
| setPitch | function | No | Android | no | 设置音调 |
| getPan | function | No | iOS、Android | no | 获取左右声道平衡 |
| setPan | function | No | iOS、Android | no | 设置左右声道平衡 |
| getSystemVolume | function | No | iOS、Android | no | 获取系统音量 |
| setSystemVolume | function | No | iOS、Android | no | 设置系统音量 |
| getNumberOfChannels | function | No | iOS、Android | no | 获取声道数量 |

## 遗留问题
- [ ] 方法getNumberOfChannels,setSystemVolume,getSystemVolume,setPan，getPan，setPitch，getPitch，setSpeakerphoneOn，setMode，enableInSilenceMode，enable，setCategory， setActive 在Harmony没有对应的api 问题: [issue#1](https://github.com/react-native-oh-library/react-native-sound/issues/21)

## 其他

## 目录结构
````
/react-native-sound  # 项目根目录
├── harmony              # 鸿蒙适配代码
│    └─ sound.har          # har包
│    └─ sound                  # 鸿蒙适配核心代码
│          └─ index.ets    # 鸿蒙适配代码入口    
│          └─ src/main/ets  
│              └─ SoundTurboModule  # sound组件
├── src                  # RN代码
│    └─ src/NativeSound.ts  # 入口文件 
│    └─ codegenUtils.ts # 类型文件          
├── README.md           # 英文安装使用方法    
├── README_zh.md   # 中文安装使用方法                  
````

## 贡献代码

使用过程中发现任何问题都可以提交 [Issue](https://gitcode.com/openharmony-sig/rntpc_react-native-sound/issues/issues)，当然，也非常欢迎提交 [PR](https://gitcode.com/openharmony-sig/rntpc_react-native-sound/issues/pulls) 。

## 开源协议

本项目基于 [MIT License]https://github.com/zmxv/react-native-sound/blob/master/LICENSE) ，请自由地享受和参与开源。