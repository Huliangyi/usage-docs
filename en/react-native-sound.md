# <center>react-native-sound</center>

This project is based on [react-native-sound](https://github.com/zmxv/react-native-sound) development.

| Third-party Library Name | Third-party Library Version | Release Information | Supported RN Versions | Autolink | Compile API Version | Community Baseline Version | npm Address |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-sound |  ~ 0.11.2-0.61.1    | [Github Releases](https://gitcode.com/du-wenboboo/usage-docs/releases?presetConfig={%22tags%22:0,%22release%22:0}) | 0.61.* | No | API12+ | 0.11.2 | [Npm Address](https://www.npmjs.com/package/react-native-sound) |

## Introduction

react-native-sound is a lightweight library preferred for short audio playback, stable, easy to use, cross-platform, suitable for most sound effects and voice scenarios; not suitable for long audio streaming media or complex music playback needs.<br/>

## Download and Installation

Projects using the RNOH0.61 framework need to be configured according to this document. RNOH0.61 Framework Guidance Document: https://gitcode.com/CPF-RN/usage-docs/blob/br_rnoh0.61/en/rnoh0.61_usage.md

Enter the project directory and enter the following command:

**npm**

```bash
npm install @react-native-ohos/react-native-sound
```

**yarn**

```bash
yarn add @react-native-ohos/react-native-sound
```
## Link

|                                      | Whether to support autolink | RN framework version |
|--------------------------------------|-----------------|------------|
| ~ 0.11.2-0.61.1                           |  No              |  0.61    |


Projects using AutoLink need to configure according to this document. Autolink framework guide: https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

First, use DevEco Studio to open the HarmonyOS project `harmony` in the project.

### 1. Add overrides field in the `oh-package.json5` file in the project root directory

```json
{
  ...
  "overrides": {
    "@rnoh/react-native-openharmony" : "./react_native_openharmony"
  }
}
```

### 2. Introduce native code

Currently there are two methods:

1. Introduce through har package (in IDE after improving related functions, this method will be abandoned, currently preferred);
2. Directly link source code.

Method one: Introduce through har package (recommended)

> [!TIP] The har package is located in the `harmony` folder under the third-party library installation path.

Open `entry/oh-package.json5`, add the following dependencies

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

Click the `sync` button in the upper right corner

Or execute in the terminal:

```bash
cd entry
ohpm install
```

Method two: Directly link source code

If you need to use direct source code linking, please refer to [Direct Source Code Linking Explanation](/link-source-code.md)

### 3. Configure CMakeLists and introduce SoundPackge

Open `entry/src/main/cpp/CMakeLists.txt`, add:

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

Open `entry/src/main/cpp/PackageProvider.cpp`, add:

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

### 4. Introduce SoundPackage on ArkTs side

Open `entry/src/main/ets/RNPackagesFactory.ts`, add:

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

### Running

Click the `sync` button in the upper right corner

Or execute in the terminal:

```bash
cd entry
ohpm install
```

Then compile and run.


## Constraints and Limitations

### Compatibility

The content of this document is based on the following versions verified:

1. RNOH: 0.61; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

## Usage Example

The following code demonstrates the basic usage scenario of this library:

> [!WARNING] When using, the imported library name remains unchanged.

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

## Usage Instructions

### Common usage methods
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
      <Button title={"Set volume to 1"} onPress={addCustomMenuItem} />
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
      <Button title={"Set volume to 0.5"} onPress={addCustomMenuItem} />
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
      <Button title={"Set volume to 0.2"} onPress={addCustomMenuItem} />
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
      <Button title={"Get volume"} onPress={addCustomMenuItem} />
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
      <Button title={"Get duration"} onPress={addCustomMenuItem} />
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
      <Button title={"Get file name"} onPress={addCustomMenuItem} />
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
      <Button title="Reset" onPress={addCustomMenuItem} />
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
      <Button title={"Stop"} onPress={addCustomMenuItem} />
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
      <Button title={"Pause"} onPress={addCustomMenuItem} />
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


## Interface Description

> [!TIP] The "Platform" column indicates the platforms supported by this property in the original third-party library.

> [!TIP] The "HarmonyOS Support" column: yes indicates that the HarmonyOS platform supports this property; no indicates that it is not supported; partially indicates partial support. The usage method is consistent across platforms, and the effect corresponds to iOS or Android.

| Name                     | Parameter Type          | Required          | Platform   | HarmonyOS Platform Support    | Description |
| ------------------------ | ------ | -------- | ----------- | ----------------- | -------------------------- |
| setActive | function | No | iOS | no | Set device active status |
| setCategory | function | No | iOS、Android| no | Set device active status |
| enable | function | No | iOS | no | Enable / disable audio playback |
| enableInSilenceMode | function | No | iOS | no | Whether audio playback is allowed in silent mode |
| setMode | function | No | iOS | no | Set session mode |
| setSpeakerphoneOn | function | No | Android | no | Enable speakerphone |

## API

> [!TIP] The "Platform" column indicates the platforms supported by this property in the original third-party library.

> [!TIP] The "HarmonyOS Support" column: yes indicates that the HarmonyOS platform supports this property; no indicates that it is not supported; partially indicates partial support. The usage method is consistent across platforms, and the effect corresponds to iOS or Android.

| Name                     | Parameter Type          | Required          | Platform   | HarmonyOS Platform Support    | Description |
| ------------------------ | ------ | -------- | ------------- | --------- | ------------------------ |
| play | function | No | iOS、Android | yes | Start playing audio |
| pause | function | No | iOS、Android | yes | Pause audio playback |
| stop | function | No | iOS、Android | yes | Stop audio playback |
| reset | function | No | Android | yes | Reset audio state |
| release | function | No | iOS、Android | yes | Release audio resources |
| getVolume | function | No | iOS、Android | yes | Get audio volume |
| setVolume | function | No | iOS、Android | yes | Set relative audio volume |
| getCurrentTime | function | No | iOS、Android | yes | Get current playback progress |
| setCurrentTime | function | No | iOS、Android | yes | Set playback progress |
| getSpeed | function | No | iOS、Android | yes | Get playback speed |
| setSpeed | function | No | iOS、Android | yes | Set playback speed |
| getFilename | function | No | iOS、Android | yes | Get audio filename |
| getDuration | function | No | iOS、Android | yes | Get audio duration |
| getNumberOfLoops | function | No | iOS、Android | yes | Get audio loop status |
| setNumberOfLoops | function | No | iOS、Android | yes | Set audio loop status |
| isPlaying | function | No | iOS、Android | yes | Determine if audio is currently playing |
| isLoaded | function | No | iOS、Android | yes | Determine if loading is complete |
| getPitch | function | No | Android | no | Get pitch |
| setPitch | function | No | Android | no | Set pitch |
| getPan | function | No | iOS、Android | no | Get left/right channel balance |
| setPan | function | No | iOS、Android | no | Set left/right channel balance |
| getSystemVolume | function | No | iOS、Android | no | Get system volume |
| setSystemVolume | function | No | iOS、Android | no | Set system volume |
| getNumberOfChannels | function | No | iOS、Android | no | Get number of channels |

## Remaining Issues
- [ ] Methods getNumberOfChannels, setSystemVolume, getSystemVolume, setPan, getPan, setPitch, getPitch, setSpeakerphoneOn, setMode, enableInSilenceMode, enable, setCategory, setActive have no corresponding API in HarmonyOS: [issue#1](https://github.com/react-native-oh-library/react-native-sound/issues/21)

## Other

## Directory Structure
````
/react-native-sound  # Project root directory
├── harmony              # HarmonyOS adaptation code
│    └─ sound.har          # har package
│    └─ sound                  # HarmonyOS adaptation core code
│          └─ index.ets    # HarmonyOS adaptation code entry point    
│          └─ src/main/ets  
│              └─ SoundTurboModule  # sound component
├── src                  # RN code
│    └─ src/NativeSound.ts  # Entry file 
│    └─ codegenUtils.ts # Type file          
├── README.md           # English installation and usage method    
├── README_zh.md   # Chinese installation and usage method                  
````

## Code Contribution

If you encounter any problems during use, you can submit an [Issue](https://gitcode.com/openharmony-sig/rntpc_react-native-sound/issues/issues). Of course, we also welcome you to submit a [PR](https://gitcode.com/openharmony-sig/rntpc_react-native-sound/issues/pulls).

## Open Source License

This project is based on the [MIT License](https://github.com/zmxv/react-native-sound/blob/master/LICENSE). Please feel free to enjoy and participate in open source.