> Template version: v0.4.0

<p align="center">
  <h1 align="center"> <code>@react-native-community/audio-toolkit</code> </h1>
</p>

This project is based on [@react-native-community/audio-toolkit](https://github.com/react-native-audio-toolkit/react-native-audio-toolkit).

This third-party library has been migrated to Gitcode and is now available for direct download from npm, the new package name is:`@react-native-ohos/audio-toolkit`.The version correspondence details are as follows:

| Name | Version | Release Information | Supported RN Version | Supported Autolink | Compile API Version | Community Baseline Version | npm Address     |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/audio-toolkit | ~ 2.2.0    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-audio-toolkit/releases) | 0.82.* | Yes | API12+ | 2.0.3 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/audio-toolkit) | 
| @react-native-ohos/audio-toolkit | ~ 2.1.0    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-audio-toolkit/releases) | 0.77.* | No | API12+ | 2.0.3 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/audio-toolkit) | 
| @react-native-ohos/audio-toolkit | ~ 2.0.4    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-audio-toolkit/releases) | 0.72.* | Yes | API12+ | 2.0.3 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/audio-toolkit) | 
| @react-native-oh-tpl/audio-toolkit | <= 2.0.3-0.0.5@deprecated | [Github Releases(deprecated)](https://github.com/react-native-oh-library/react-native-audio-toolkit/releases) | 0.72.* | No | API12+ | 2.0.3 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/audio-toolkit) | 

## 1. Installation and Usage

Go to the project directory and execute the following instruction:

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

The following code shows the basic use scenario of the repository:

> [!WARNING] The name of the imported repository remains unchanged.

> [!TIP] # The demo uses third-party libraries: [@react-native-oh-tpl/react-native-slider](https://gitcode.com/OpenHarmony-RN/usage-docs/blob/master/en/react-native-slider.md)

> [!TIP] # The demo uses third-party library permissions: [@react-native-oh-tpl/react-native-permissions](https://gitcode.com/OpenHarmony-RN/usage-docs/blob/master/en/react-native-permissions.md)

```tsx
import React, { Component } from "react";
import {
  Button,
  PermissionsAndroid,
  Platform,
  StyleSheet,
  Switch,
  Text,
  View,
  ScrollView,
} from "react-native";
import Slider from "@react-native-oh-tpl/react-native-slider";
import {
  Player,
  Recorder,
  MediaStates,
} from "@react-native-community/audio-toolkit";
import RTNPermissions, {
  RESULTS,
} from "@react-native-oh-tpl/react-native-permissions";

const filename = "test.mp4";

type Props = {};

type State = {
  playPauseButton: string;
  recordButton: string;

  stopButtonDisabled: boolean;
  playButtonDisabled: boolean | undefined;
  recordButtonDisabled: boolean;

  recordPauseButtonDisabled: boolean;

  loopButtonStatus: boolean;
  progress: number;

  error: string | null;
};

export default class App extends Component<Props, State> {
  player: Player | null = null;
  recorder: Recorder | null = null;
  lastSeek: number = 0;
  _progressInterval: NodeJS.Timeout | null = null;

  constructor(props: Props) {
    super(props);

    this.state = {
      playPauseButton: "Preparing...",
      recordButton: "Preparing...",

      stopButtonDisabled: true,
      playButtonDisabled: true,
      recordButtonDisabled: true,
      recordPauseButtonDisabled: true,

      loopButtonStatus: false,
      progress: 0,

      error: null,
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
        let currentProgress =
          Math.max(0, this.player.currentTime) / this.player.duration;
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
      playPauseButton: this.player && this.player.isPlaying ? "Pause" : "Play",
      recordButton:
        this.recorder && this.recorder.isRecording ? "Stop" : "Record",

      recordPauseButtonDisabled: !this.recorder || !this.recorder.isRecording,

      stopButtonDisabled: !this.player || !this.player.canStop,
      playButtonDisabled:
        !this.player || !this.player.canPlay || this.recorder?.isRecording,
      recordButtonDisabled:
        (!this.recorder || (this.player && !this.player.isStopped)) ?? true,
    });
  }

  _playPause() {
    this.player?.playPause((err, paused) => {
      if (err) {
        this.setState({
          error: err.message,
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

    this.player.seek(position, () => {});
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
      autoDestroy: false,
    }).prepare((err) => {
      if (err) {
        console.log("error at _reloadPlayer():");
        console.log(err);
      } else {
        if (this.player) {
          this.player.looping = this.state.loopButtonStatus;
        }
      }

      this._updateState();
    });

    this._updateState();

    this.player.on("ended", () => {
      this._updateState();
    });
    this.player.on("pause", () => {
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
      quality: "max",
    });

    this._updateState();
  }

  _toggleRecord() {
    if (this.recorder && this.recorder.state === MediaStates.PAUSED) {
      this.recorder?.record((err) => {
        this._updateState();
      });
      return;
    }
    if (this.player) {
      this.player.destroy();
    }

    let recordAudioRequest;
    if (Platform.OS == "android") {
      recordAudioRequest = this._requestRecordAudioPermission();
    } else if (Platform.OS === "harmony") {
      recordAudioRequest = this._requestRecordAudioPermissionHs();
    } else {
      recordAudioRequest = new Promise(function (resolve, reject) {
        resolve(true);
      });
    }

    recordAudioRequest.then((hasPermission) => {
      if (!hasPermission) {
        this.setState({
          error: "Record Audio Permission was denied",
        });
        return;
      }

      this.recorder?.toggleRecord((err, stopped) => {
        if (err) {
          this.setState({
            error: err.message,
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
      let check = await RTNPermissions.request("ohos.permission.MICROPHONE");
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
          title: "Microphone Permission",
          message:
            "ExampleApp needs access to your microphone to test react-native-audio-toolkit.",
          buttonNeutral: "Ask Me Later",
          buttonNegative: "Cancel",
          buttonPositive: "OK",
        }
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
      loopButtonStatus: value,
    });
    if (this.player) {
      this.player.looping = value;
    }
  }

  render() {
    return (
      <ScrollView>
        <View>
          <Text style={styles.title}>Playback</Text>
        </View>
        <View>
          <Button
            title={this.state.playPauseButton}
            disabled={this.state.playButtonDisabled}
            onPress={() => this._playPause()}
          />
          <Button
            title={"Stop"}
            disabled={this.state.stopButtonDisabled}
            onPress={() => this._stop()}
          />
        </View>
        <View style={styles.settingsContainer}>
          <Switch
            onValueChange={(value) => this._toggleLooping(value)}
            value={this.state.loopButtonStatus}
          />
          <Text>Toggle Looping</Text>
        </View>
        <View style={styles.slider}>
          <Slider
            step={0.0001}
            disabled={this.state.playButtonDisabled}
            onValueChange={(percentage) => this._seek(percentage)}
            value={this.state.progress}
          />
        </View>
        <View>
          <Text style={styles.title}>Recording</Text>
        </View>
        <View>
          <Button
            title={this.state.recordButton}
            disabled={this.state.recordButtonDisabled}
            onPress={() => this._toggleRecord()}
          />
        </View>

        <View style={styles.recordPause}>
          <Button
            title={"Pause recording"}
            disabled={this.state.recordPauseButtonDisabled}
            onPress={() => {
              this.recorder?.pause((err) => {
                this._updateState();
              });
            }}
          />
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
    alignItems: "center",
  },
  container: {
    borderRadius: 4,
    borderWidth: 0.5,
    borderColor: "#d6d7da",
  },
  title: {
    fontSize: 19,
    fontWeight: "bold",
    textAlign: "center",
    padding: 20,
  },
  errorMessage: {
    fontSize: 15,
    textAlign: "center",
    padding: 10,
    color: "red",
  },
  recordPause: {
    marginTop: 15,
  },
});
```

## 2. Link

|                                      | Is supported autolink  | Supported RN Version |
|--------------------------------------|-----------------------|----------------------|
| ~2.2.0                               |  Yes                  |  0.82                |
| ~2.1.0                               |  No                   |  0.77                |
| ~2.0.4                               |  Yes                  |  0.72                |
| <= 2.0.3-0.0.5@deprecated            |  No                   |  0.72                |

Projects using AutoLink need to be configured according to this document, AutoLink framework guide.: https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

If the version you are using supports Autolink and the project has integrated Autolink, you can skip the ManualLink configuration.

<details>
  <summary>ManualLink: This step provides guidance for manually configuring native dependencies.</summary>

Open the `harmony` directory of the HarmonyOS project in DevEco Studio.

### 2.1. Overrides RN SDK

To ensure the project relies on the same version of the RN SDK, you need to add an `overrides` field in the project's root `oh-package.json5` file, specifying the RN SDK version to be used. The replacement version can be a specific version number, a semver range, or a locally available HAR package or source directory.

For more information about the purpose of this field, please refer to the [official documentation](https://developer.huawei.com/consumer/en/doc/harmonyos-guides-V5/ide-oh-package-json5-V5#en-us_topic_0000001792256137_overrides).

```json
{
  ...
  "overrides": {
    "@rnoh/react-native-openharmony" : "./react_native_openharmony"
  }
}
```

### 2.2. Introducing Native Code

Currently, two methods are available:

- Use the HAR file.
- Directly link to the source code.

Method 1 (recommended): Use the HAR file.

> [!TIP] The HAR file is stored in the `harmony` directory in the installation path of the third-party library.

Open `entry/oh-package.json5` file and add the following dependencies:

```json
"dependencies": {
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony",
    "@react-native-ohos/audio-toolkit": "file:../../node_modules/@react-native-ohos/audio-toolkit/harmony/audio_toolkit.har"
  }
```

Click the `sync` button in the upper right corner.

Alternatively, run the following instruction on the terminal:

```bash
cd entry
ohpm install
```

Method 2: Directly link to the source code.

> [!TIP] For details, see [Directly Linking Source Code](/link-source-code.md).

### 2.3. Configuring CMakeLists and Introducing  AudioToolkitPackage

Open `entry/src/main/cpp/CMakeLists.txt` and add the following code:

```diff
+ set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")

# RNOH_BEGIN: manual_package_linking_1
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/audio-toolkit/src/main/cpp" ./audio-toolkit)
# RNOH_END: manual_package_linking_1

# RNOH_BEGIN: manual_package_linking_2
+ target_link_libraries(rnoh_app PUBLIC rnoh_audio_toolkit)
# RNOH_END: manual_package_linking_2
```

Open `entry/src/main/cpp/PackageProvider.cpp` and add the following code:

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
### 2.4. Introducing AudioModulesPackage to ArkTS

Open the `entry/src/main/ets/RNPackagesFactory.ts` file and add the following code:

```diff
  ...
+ import { AudioModulesPackage } from "@react-native-ohos/audio-toolkit/ts";

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
+   new AudioModulesPackage(ctx)
  ];
}
```

</details>

## 2.5. Running

Click the `sync` button in the upper right corner.

Alternatively, run the following instruction on the terminal:

```bash
cd entry
ohpm install
```

Then build and run the code.

## 3. Constraints

### 3.1. Compatibility

This document is verified based on the following versions:

1. RNOH: 0.72.96; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
2. RNOH: 0.72.33; SDK: HarmonyOS NEXT B1; IDE: DevEco Studio: 5.0.3.900; ROM: Next.0.0.71;
3. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
4. RNOH: 0.82.1; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

### 3.2. Permission Requirements

- If the source uses the network URL, the application needs to apply for the network permission.

  Open the `entry/src/main/module.json5` file and add the following code:

```json
requestPermissions: [
  {
    name: "ohos.permission.INTERNET",
  },
],
```

- To use the recording function, you need to apply for the recording permission.

  Open the `entry/src/main/module.json5` file and add the following code:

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
## 4. Properties

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

**Player**

| Name                        | Description                                                  | Type               | Required | Platform         | HarmonyOS Support |
| --------------------------- | ------------------------------------------------------------ | ------------------ | -------- | ---------------- | ----------------- |
| autoDestroy                 | Boolean to indicate whether the player should self-destruct after playback is finished. If this is not set, you are responsible for destroying the object by calling player.destroy(). | boolean            | no       | All              | yes               |
| continuesToPlayInBackground | Should playback continue if app is sent to background? | boolean            | no       | Android          | yes               |
| category                    | Define the audio session category. Please refer to https://developer.apple.com/documentation/avfoundation/avaudiosession/category for details. | PlaybackCategories | no       | iOS             | no                |
| mixWithOthers               | Boolean to determine whether other audio sources on the device will mix<br>with sounds being played back by this module. If this is not set, playback<br>of audio will stop other sources | boolean            | no       | Android<br>iOS| no                |
| looping                     | Get/set looping status of the current file. If true, file will loop when playback reaches end of file. | boolean            | no       | All              | yes               |
| volume                      | Get/set playback volume. The scale is from 0.0 (silence) to 1.0 (full volume). | Number             | no       | All              | yes               |
| speed                       | Get/set the playback speed for audio. | Number             | no       | All              | yes               |

**Recorder**

| Name       | Description                                                  | Type   | Required | Platform | HarmonyOS Support |
| ---------- | ------------------------------------------------------------ | ------ | -------- | -------- | ----------------- |
| bitrate    | Set bitrate for the recorder, in bits per second             | Number | no       | All      | yes               |
| channels   | Set number of channels                                       | Number | no       | All      | yes               |
| sampleRate | Set how many samples per second                              | Number | no       | All      | yes               |
| format     | Override format. Possible values:<br> Cross-platform: 'mp4'<br>Android only: 'ogg', 'webm', 'amr'<br>HarmonyOS only: 'm4a' | String | no       | All      | yes               |
| encoder    | Override encoder. <br>Possible values:<br>'aac', 'mp4', 'webm', 'ogg', 'amr'<br>HarmonyOS only: 'aac' | String | no       | Android  | partially('aac')         |
| quality    | Quality of the recording.<br>Possible values: 'min', 'low', 'medium', 'high', 'max' | String | no       | iOS     | no                |

### State - Number (read only)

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

## 5. Static Methods

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

**Player**

| Name      | Description                                                  | Type     | Required | Platform | HarmonyOS Support |
| --------- | ------------------------------------------------------------ | -------- | -------- | -------- | ----------------- |
| prepare   | Prepare playback of the file provided during initialization. This method is optional to call but might be useful to preload the file so that the file starts playing immediately when calling play(). Otherwise the file is prepared when calling play() which may result in a small delay.<br>Callback is called with empty first parameter when file is ready for playback with `play()`. If there was an error, the callback is called with an error object as first parameter. See Callbacks for more information. | function | No       | All      | yes               |
| play      | Start playback.<br>If callback is given, it is called when playback has started. | function | No       | All      | yes               |
| pause     | Pauses playback. Playback can be resumed by calling `play()` with no parameters.<br>Callback is called after the operation has finished. | function | No       | All      | yes               |
| playPause | Helper method for toggling pause.<br>Callback is called after the operation has finished. Callback receives `Object error` as first argument, `Boolean paused` as second argument indicating if the player ended up playing (false) or paused (true). | function | No       | All      | yes               |
| stop      | Stop playback.<br> If `autoDestroy` option was set during initialization, clears all media resources from memory. In this case the player should no longer be used. | function | No       | All      | yes               |
| destroy   | Stops playback and destroys the player. The player should no longer be used.<br>Callback is called after the operation has finished. | function | No       | All      | yes               |
| seek      | Seek in currently playing media. `position` is the offset from the start.<br>If callback is given, it is called when the seek operation completes. If another seek operation is performed before the previous has finished, the previous operation gets an error in its callback with the `err` field set to `oldcallback`. The previous operation should likely do nothing in this case. | function | No       | All      | yes               |

**Recorder**

| Name    | Description                                                  | Type     | Required | Platform | HarmonyOS Support |
| ------- | ------------------------------------------------------------ | -------- | -------- | -------- | ----------------- |
| prepare | Prepare recording to the file provided during initialization. This method is optional to call but it may be beneficial to call to make sure that recording begins immediately after calling record(). Otherwise the recording is prepared when calling record() which may result in a small delay. NOTE: Assume that this wipes the destination file immediately. | function | No       | All      | yes               |
| record  | Start recording to file in `path`. Callback is called after recording has started or with error object if an error occurred. | function | No       | All      | yes               |
| stop    | Stop recording and save the file. Callback is called after recording has stopped or with error object. The recorder is destroyed after calling stop and should no longer be used. | function | No       | All      | yes               |
| destroy | Destroy the recorder. Should only be used if a recorder was constructed, and for some reason is now unwanted.<br>Callback is called after the operation has finished. | function | No       | All      | yes               |

## 6. Known Issues

- [ ] The encoder property of the recorder now only supports the AAC format. Other formats will be supported after the underlying capability opens: [issue#15](https://github.com/react-native-oh-library/react-native-audio-toolkit/issues/15)

## 7. Others

- HarmonyOS does not support the **category** and **mixWithOthers** properties of the player.

- HarmonyOS does not support the **quality** property of the recorder.

## 8. License

This project is licensed under [The MIT License (MIT)](https://github.com/react-native-audio-toolkit/react-native-audio-toolkit/tree/master?tab=MIT-1-ov-file#readme).
