> Template version: v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-blob-util</code> </h1>
</p>

This project is based on [react-native-blob-util](https://github.com/react-native-oh-library/react-native-blob-util) 。

This third-party library has been migrated to Gitcode and is now available for direct download from npm, the new package name is：`@react-native-ohos/react-native-orientation-locker` The version correspondence details are as follows：
| Name | Version | Release Information | Supported RN Version | Supported Autolink | Compile API Version | Community Baseline Version | npm Address     |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-blob-util |  0.23.2   | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-orientation-locker/releases) | 0.82 | No | API12+ | 0.22.2 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-blob-util) |
| @react-native-ohos/react-native-blob-util |  0.22.2   | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-orientation-locker/releases) | 0.77 | No | API12+ | 0.22.1 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-blob-util) |
| @react-native-ohos/react-native-blob-util | 0.19.8   | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-blob-util/releases) | 0.72 | Yes | API12+ | 0.19.6-0.0.14 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-blob-util) |
| @react-native-oh-tpl/react-native-blob-util | <= 0.19.7@deprecated   | [Github Releases](https://github.com/react-native-oh-library/react-native-blob-util/releases) | 0.72 | No | API12+ | 0.19.6-0.0.14 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-blob-util) |


## 1. Installation and Usage

Go to the project directory and execute the following instruction:

<!-- tabs:start -->

#### npm

```bash
npm install @react-native-ohos/react-native-blob-util
```

#### yarn

```bash
yarn add @react-native-ohos/react-native-blob-util
```

<!-- tabs:end -->

The following code shows the basic use scenario of the repository:

> [!WARNING] The name of the imported repository remains unchanged.

```tsx

import React, { useState } from "react";
import {
  ScrollView,
  StyleSheet,
  Button,
  View,
  Text,
  NativeEventEmitter,
} from "react-native";
import ReactNativeBlobUtil from "react-native-blob-util";

export default function BlobUtilDemo() {
  const [result, setResult] = useState < string | null > (null);
  const [mkdirParam, setMkdirParam] = useState("");

  const createFile = async () => {
    await ReactNativeBlobUtil.fs.createFile(
      result + "/text.txt",
      "123456",
      "utf8"
    );
  };

  const ls = async () => {
    await ReactNativeBlobUtil.fs.ls(ReactNativeBlobUtil.fs.dirs.CacheDir);
  };

  const unlink = () => {
    ReactNativeBlobUtil.fs.unlink(result + "/text.txt");
  };

  const getConstants = () => {
    let obj = ReactNativeBlobUtil.fs.dirs.CacheDir;
    setResult(obj);
  };

  const writeFile = () => {
    ReactNativeBlobUtil.fs.writeFile(
      result + "/text.txt",
      "Try to write str",
      "utf8"
    );
  };

  const writeStream = () => {
    ReactNativeBlobUtil.fs.writeStream(result + "/text.txt", "utf8", false);
  };

  const writeArrayChunk = () => {
    ReactNativeBlobUtil.fs
      .writeStream(result + "/text.txt", "ascii", false)
      .then((reactNativeBlobUtilWriteStream:any) => {
        reactNativeBlobUtilWriteStream.write([101, 32, 97]);
        reactNativeBlobUtilWriteStream.close();
      });
  };

  const writeChunk = () => {
    ReactNativeBlobUtil.fs
      .writeStream(result + "/text.txt", "utf8", false)
      .then((reactNativeBlobUtilWriteStream:any) => {
        reactNativeBlobUtilWriteStream.write("Zm9vIChXcml0ZSBCYXNlNjQpMQ==");
        reactNativeBlobUtilWriteStream.close();
      });
  };

  const closeStream = () => {
    ReactNativeBlobUtil.fs
      .writeStream(result + "/text.txt", "utf8", false)
      .then((reactNativeBlobUtilWriteStream:any) => {
        setTimeout(() => {
          reactNativeBlobUtilWriteStream.close();
        }, 1000);
      });
  };
  const readStream = () => {
    ReactNativeBlobUtil.fs.readStream(result + "/text.txt", "utf8", 4000, 200);
  };

  const mkdir = () => {
    ReactNativeBlobUtil.fs.mkdir(
      ReactNativeBlobUtil.fs.dirs.DocumentDir + "/" + mkdirParam
    );
  };

  const stat = () => {
    ReactNativeBlobUtil.fs.stat(result + "/text.txt");
  };

  const copyFileToCache = () => {
    ReactNativeBlobUtil.fs.cp(result + "/text.txt", result + "/text1.txt");
  };

  const writeFileArray = () => {
    ReactNativeBlobUtil.fs.writeFile(
      result + "/text.txt",
      [102, 111, 111],
      "ascii"
    );
  };

  const exists = () => {
    ReactNativeBlobUtil.fs.exists(result + "/text.txt");
  };

  const lstat = () => {
    ReactNativeBlobUtil.fs.lstat(result + "/text.txt");
  };

  const mv = () => {
    ReactNativeBlobUtil.fs.mv(result + "/text.txt", result + "/text1.txt");
  };

  const hash = () => {
    ReactNativeBlobUtil.fs.hash(result + "/text.txt", "md5");
  };

  const readFile = () => {
    ReactNativeBlobUtil.fs.readFile(result + "/text.txt", "utf8", 4000);
  };

  const slice = () => {
    ReactNativeBlobUtil.fs.slice(
      result + "/text.txt",
      result + "/text1.txt",
      2,
      5
    );
  };

  const df = () => {
    ReactNativeBlobUtil.fs.df();
  };

  const addListener = () => {
    let obj = "addListener is an empty implementation.";
    setResult(obj);
  };

  const removeListeners = () => {
    let obj = "removeListeners an empty implementation.";
    setResult(obj);
  };

  const emitExpiredEvent = () => {
    let obj = "emitExpiredEvent is an empty implementation and is not invoked by a third-party library.";
    setResult(obj);
  };

  return (
    <View style={styles.container}>
      <View style={styles.titleArea}>
        <Text style={styles.title}>BlobUtil</Text>
      </View>
      <View style={styles.inputArea}>
        <Text style={styles.baseText} ellipsizeMode="tail" numberOfLines={2}>{result}</Text>
      </View>
      <ScrollView style={styles.scrollView}>
        <View style={{ flexDirection: "column" }}>
          <View style={styles.baseArea}>
            <Text style={{ flex: 1 }}>BlobUtilTurboModule.getConstants()</Text>
            <Button
              title="Run"
              color="#841584"
              onPress={getConstants}
            ></Button>
          </View>
          <View style={styles.baseArea}>
            <Text style={{ flex: 1 }}>BlobUtilTurboModule.createFile()</Text>
            <Button title="Run" color="#841584" onPress={createFile}></Button>
          </View>
          <View style={styles.baseArea}>
            <Text style={{ flex: 1 }}>BlobUtilTurboModule.unlink()</Text>
            <Button title="Run" color="#841584" onPress={unlink}></Button>
          </View>
          <View style={styles.baseArea}>
            <Text style={{ flex: 1 }}>
              BlobUtilTurboModule.copyFileToCache()
            </Text>
            <Button
              title="Run"
              color="#841584"
              onPress={copyFileToCache}
            ></Button>
          </View>
          <View style={styles.baseArea}>
            <Text style={{ flex: 1 }}>BlobUtilTurboModule.writeFile()</Text>
            <Button title="Run" color="#841584" onPress={writeFile}></Button>
          </View>
          <View style={styles.baseArea}>
            <Text style={{ flex: 1 }}>BlobUtilTurboModule.stat()</Text>
            <Button title="Run" color="#841584" onPress={stat}></Button>
          </View>
          <View style={styles.baseArea}>
            <Text style={{ flex: 1 }}>BlobUtilTurboModule.mkdir()</Text>
            <Button title="Run" color="#841584" onPress={mkdir}></Button>
          </View>
          <View style={styles.baseArea}>
            <Text style={{ flex: 1 }}>BlobUtilTurboModule.writeStream()</Text>
            <Button title="Run" color="#841584" onPress={writeStream}></Button>
          </View>
          <View style={styles.baseArea}>
            <Text style={{ flex: 1 }}>BlobUtilTurboModule.ls()</Text>
            <Button title="Run" color="#841584" onPress={ls}></Button>
          </View>
          <View style={styles.baseArea}>
            <Text style={{ flex: 1 }}>
              BlobUtilTurboModule.writeFileArray()
            </Text>
            <Button
              title="Run"
              color="#841584"
              onPress={writeFileArray}
            ></Button>
          </View>
          <View style={styles.baseArea}>
            <Text style={{ flex: 1 }}>BlobUtilTurboModule.exists()</Text>
            <Button title="Run" color="#841584" onPress={exists}></Button>
          </View>
          <View style={styles.baseArea}>
            <Text style={{ flex: 1 }}>BlobUtilTurboModule.lstat()</Text>
            <Button title="Run" color="#841584" onPress={lstat}></Button>
          </View>
          <View style={styles.baseArea}>
            <Text style={{ flex: 1 }}>BlobUtilTurboModule.hash()</Text>
            <Button title="Run" color="#841584" onPress={hash}></Button>
          </View>
          <View style={styles.baseArea}>
            <Text style={{ flex: 1 }}>BlobUtilTurboModule.readFile()</Text>
            <Button title="Run" color="#841584" onPress={readFile}></Button>
          </View>
          <View style={styles.baseArea}>
            <Text style={{ flex: 1 }}>BlobUtilTurboModule.slice()</Text>
            <Button title="Run" color="#841584" onPress={slice}></Button>
          </View>
          <View style={styles.baseArea}>
            <Text style={{ flex: 1 }}>BlobUtilTurboModule.df()</Text>
            <Button title="Run" color="#841584" onPress={df}></Button>
          </View>
          <View style={styles.baseArea}>
            <Text style={{ flex: 1 }}>BlobUtilTurboModule.closeStream()</Text>
            <Button title="Run" color="#841584" onPress={closeStream}></Button>
          </View>
          <View style={styles.baseArea}>
            <Text style={{ flex: 1 }}>
              BlobUtilTurboModule.writeArrayChunk()
            </Text>
            <Button
              title="Run"
              color="#841584"
              onPress={writeArrayChunk}
            ></Button>
          </View>
          <View style={styles.baseArea}>
            <Text style={{ flex: 1 }}>BlobUtilTurboModule.writeChunk()</Text>
            <Button title="Run" color="#841584" onPress={writeChunk}></Button>
          </View>
          <View style={styles.baseArea}>
            <Text style={{ flex: 1 }}>BlobUtilTurboModule.readStream()</Text>
            <Button title="Run" color="#841584" onPress={readStream}></Button>
          </View>
          <View style={styles.baseArea}>
            <Text style={{ flex: 1 }}>BlobUtilTurboModule.mv()</Text>
            <Button title="Run" color="#841584" onPress={mv}></Button>
          </View>
          <View style={styles.baseArea}>
            <Text style={{ flex: 1 }}>addListener()</Text>
            <Button title="Run" color="#841584" onPress={addListener}></Button>
          </View>
          <View style={styles.baseArea}>
            <Text style={{ flex: 1 }}>removeListeners()</Text>
            <Button
              title="Run"
              color="#841584"
              onPress={removeListeners}
            ></Button>
          </View>
          <View style={styles.baseArea}>
            <Text style={{ flex: 1 }}>emitExpiredEvent()</Text>
            <Button
              title="Run"
              color="#841584"
              onPress={emitExpiredEvent}
            ></Button>
          </View>
        </View>
      </ScrollView>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    width: "100%",
    height: "100%",
    flexDirection: "column",
    alignItems: "center",
    backgroundColor: "#F1F3F5",
  },
  baseText: {
    width: "100%",
    height: "100%",
    fontWeight: "bold",
    textAlign: "center",
    fontSize: 16,
  },
  titleArea: {
    width: "90%",
    height: "8%",
    alignItems: "center",
    flexDirection: "row",
  },
  title: {
    width: "90%",
    color: "#000000",
    textAlign: "left",
    fontSize: 30,
  },
  scrollView: {
    width: "90%",
    marginHorizontal: 10,
  },

  inputArea: {
    width: "90%",
    height: "10%",
    borderWidth: 2,
    borderColor: "#000000",
    marginTop: 8,
    justifyContent: "center",
    alignItems: "center",
  },
  baseArea: {
    width: "100%",
    height: 60,
    borderRadius: 4,
    borderColor: "#000000",
    marginTop: 6,
    backgroundColor: "#FFFFFF",
    flexDirection: "row",
    alignItems: "center",
    paddingLeft: 8,
    paddingRight: 8,
  },
});
```

## 2. Manual Link

|                                      | Supported Autolink | Supported RN Version |
|--------------------------------------|--------------|--------|
| ~0.23.2               | No           | 0.82   |
| ~0.22.1               | No           | 0.77   |
| ~0.19.8               | Yes          | 0.72   |
| <= 0.19.7@deprecated  | No           | 0.72   |

Projects using AutoLink need to be configured according to this document, AutoLink framework guide.：https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

If the version you are using supports Autolink and the project has integrated Autolink, you can skip the ManualLink configuration.

<details>
  <summary>ManualLink: This step provides guidance for manually configuring native dependencies.</summary>

Open the `harmony` directory of the HarmonyOS project in DevEco Studio.

### 2.1. Overrides RN SDK

To ensure the project relies on the same version of the RN SDK, you need to add an `overrides` field in the project's root `oh-package.json5` file, specifying the RN SDK version to be used. The replacement version can be a specific version number, a semver range, or a locally available HAR package or source directory.

For more information about the purpose of this field, please refer to the [official documentation](https://developer.huawei.com/consumer/en/doc/harmonyos-guides-V5/ide-oh-package-json5-V5#en-us_topic_0000001792256137_overrides).
```json
{
  "overrides": {
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony"
  }
}
```

### 2.2. Introducing Native Code

Currently, two methods are available:

- Use the HAR file.
- Directly link to the source code。

Method 1 (recommended): Use the HAR file.

> [!TIP] The HAR file is stored in the `harmony` directory in the installation path of the third-party library.

Open `entry/oh-package.json5` file and add the following dependencies:

```json
"dependencies": {
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony",
    "@react-native-ohos/react-native-blob-util": "file:../../node_modules/@react-native-ohos/react-native-blob-util/harmony/blobUtil.har"
}
```

Click the `sync` button in the upper right corner.

Alternatively, run the following instruction on the terminal:

```bash
cd entry
ohpm install
```

Method 2: Directly link to the source code.

> [!TIP] For details, see [Directly Linking Source Code](/en/link-source-code.md).

### 2.3. Configuring CMakeLists and Introducing BlobUtilPackage

> If you are using version <= 0.19.7, please skip this chapter.

Open `entry/src/main/cpp/CMakeLists.txt` and add the following code:

```diff
+ set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")

# RNOH_BEGIN: manual_package_linking_1
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-blob-util/src/main/cpp" ./blob-util)
# RNOH_END: manual_package_linking_1

# RNOH_BEGIN: manual_package_linking_2
+ target_link_libraries(rnoh_app PUBLIC rnoh_blob_util)
# RNOH_END: manual_package_linking_2
```

Open `entry/src/main/cpp/PackageProvider.cpp` and add the following code:

```diff
#include "RNOH/PackageProvider.h"
#include "generated/RNOHGeneratedPackage.h"
+ #include "BlobUtilPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
        std::make_shared<RNOHGeneratedPackage>(ctx),
+       std::make_shared<RNBlobUtilPackage>(ctx),
    };
}
```

### 2.4. Introducing BlobUtilPackage to ArkTS

Open the `entry/src/main/ets/RNPackagesFactory.ts` file and add the following code:

```diff
  ...
+ import {BlobUtilPackage} from '@react-native-ohos/react-native-blob-util/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
+   new BlobUtilPackage(ctx)
  ];
}
```
</details>

### 2.5. Running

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

## 4. API

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

#### Fetch API

##### ReactNativeBlobUtil.fetch

| Name    | Description|Type | Required | Platform    | HarmonyOS Support |
| ------- | --------|--- | -------- | ----------- | ----------------- |
| progress | Progress.    | Function    | No       | iOS/Android | yes                |
| uploadProgress | Upload progress.  | Function        | No       | iOS/Android | yes                |
| cancel | Cancellation   | Function       | No       | iOS/Android | yes                |

#### Android API

##### ReactNativeBlobUtil.android

|        Name         | Description| Type   | Required | Platform | HarmonyOS Support |
| :-----------------: | :------|----: | :------: | :------: | :---------------: |
|  actionViewIntent   | Action view intent.| Function  |    No    | Android  |        No         |
|  getContentIntent   | Obtains the content intent.| Function  |    No    | Android  |        No         |
| addCompleteDownload | Adds a complete download.| Function  |    No    | Android  |        No         |

#### File System Access API

##### ReactNativeBlobUtil.fs

|    Name     |            Description  | Type             | Required |  Platform   | HarmonyOS Support |
| :---------: | :---------------------| -----------: | :------: | :---------: | :---------------: |
|    dirs     |                Directory structure.  | Function               |    NO    | iOS/Android |        yes        |
| createFile  |              Creates a file. | Function             |    NO    | iOS/Android |        yes        |
|  writeFile  |               Writes a file.   | Function            |    NO    | iOS/Android |        yes        |
| writeStream |                Writes a stream.    | Function            |    NO    | iOS/Android |        yes        |
| appendFile  |              Appends a file.   | Function           |    NO    | iOS/Android |        yes        |
|  readFile   |              Reads a file.  | Function            |    NO    | iOS/Android |        yes        |
|    hash     |                Hash.   | Function             |    NO    | iOS/Android |        yes        |
| readStream  |                Reads a stream.    | Function            |    NO    | iOS/Android |        yes        |
|    mkdir    |              Creates a directory.    | Function           |    NO    | iOS/Android |        yes        |
|     ls      |        Views the current files and directory. | Function        |    NO    | iOS/Android |        yes        |
|     mv      |            Moves a file.  | Function          |    NO    | iOS/Android |        yes        |
|     cp      |              Copies a file.    | Function           |    NO    | iOS/Android |        yes        |
|   exists    |          Checks whether a file exists.  | Function         |    NO    | iOS/Android |        yes        |
|    isDir    |             Checks whether a node is a directory.  | Function           |    NO    | iOS/Android |        yes        |
|   unlink    |              Removes a file.   | Function           |    NO    | iOS/Android |        yes        |
|    lstat    |      Obtains statistics of files in a directory.  | Function     |    NO    | iOS/Android |        yes        |
|    stat     |   Obtains data or directory statistics similarly.| Function   |    NO    | iOS/Android |        yes        |
|  scanFile   |              Scans a file.    | Function          |    NO    |   Android   |        no         |
|    asset    |                Assets.       | Function          |    NO    | iOS/Android |        yes        |
|     df      | Obtains the available disk space and total disk space of a device.| Function |    NO    | iOS/Android |        yes        |

#### iOS API

#### ReactNativeBlobUtil.ios

| Name            | Description      | Type                      | Required | Platform | HarmonyOS Support |
| --------------- | ----------------------| ---------------- | -------- | -------- | ----------------- |
| previewDocument | Views documents, requiring system permissions.   | Function             | No       | iOS      | yes                |
| openDocument    | Display the option menu for interacting with files, which requires system permissions (only for iOS). In HarmonyOS, the file will be directly opened based on the specified default application.| Function | No       | iOS      | yes                |

#### Network Utils

##### ReactNativeBlobUtil.net

| Name          | Description| Type | Required | Platform    | HarmonyOS Support |
| ------------- | ----------- | ---| ----- | ----------- | ----------------- |
| getCookies    | Obtains cookie| Function | No       | iOS/Android | no                |
| removeCookies | Removes cookie| Function | No       | iOS/Android | no               |

#### Session API

##### ReactNativeBlobUtil.session

| Name    | Description| Type | Required | Platform    | HarmonyOS Support |
| ------- | ----------- | --| ------ | ----------- | ----------------- |
| add | Adds a file path to the current session.   | Function     | No       | iOS/Android | yes                |
| remove | Removes session entries from the current session without deleting files.  | Function      | No       | iOS/Android | yes                |
| list | Returns an array containing the file paths in the current session.    | Function     | No       | iOS/Android | yes                |
| dispose | Disposes all files in a session.    | Function      | No       | iOS/Android | yes                |

#### MediaStore(Android Media Storage)

##### ReactNativeBlobUtil.MediaCollection

| Name             | Description | Type   | Required | Platform | HarmonyOS Support |
| ---------------- | --------| ------ | -------- | -------- | ----------------- |
| CopyToMediaStore | Copies to media storage.| Function | No       | Android  | no                |
| createMediaFile  | Creates a media file. | Function   | No       | Android  | no                |
| writeMediaFile   | Writes a media file. | Function    | No       | Android  | no                |
| copyToInternal   | Copies to internal. | Function    | No       | Android  | no                |

#### Utils API

| Name   | Description| Type | Required | Platform    | HarmonyOS Support |
| ------ | ----------- | ---| ----- | ----------- | ----------------- |
| wrap   |  Wraps a file path to make it recognizable.| Function           | No       | iOS/Android | yes                |
| base64 |   Enables Base64 encoding and decoding.| Function          | No       | iOS/Android | yes                |
| session |  Manages cache files.  | Function          | No       | iOS/Android | yes                |


## 5. Known Issues

- [ ] An error occurs when **blob-util** uses **getCookies** and **removeCookies** on Android, iOS, and HarmonyOS: [issue#381](https://github.com/RonRadtke/react-native-blob-util/issues/381).

## 6. Others

## 7. License

This project is licensed under [The MIT License (MIT)](https://github.com/RonRadtke/react-native-blob-util/blob/master/LICENSE).
