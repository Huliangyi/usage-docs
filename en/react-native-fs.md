> Template Version: v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-fs</code> </h1>
</p>

This project is based on [react-native-fs](https://github.com/itinance/react-native-fs).

The repository of this third-party library has been migrated to Gitcode and supports direct download from npm. The new package name is: `@react-native-ohos/react-native-fs`. The version mapping relationship is as follows:

| Library Name                         | Library Version              | Release Information                                                                                | Supported RN Version | Autolink | Compile API Version | Community Baseline Version | Npm Address                                                                       |
| ------------------------------------ | ---------------------------- | -------------------------------------------------------------------------------------------------- | -------------------- | -------- | ------------------- | -------------------------- | --------------------------------------------------------------------------------- |
| @react-native-ohos/react-native-fs   | ~2.22.0                    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-fs/releases)             | 0.82.*              | No       | API12+              | 2.20.0                     | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-fs)   |
| @react-native-ohos/react-native-fs   | ~2.21.0                    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-fs/releases)             | 0.77.*              | No       | API12+              | 2.20.0                     | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-fs)   |
| @react-native-ohos/react-native-fs   | ~2.20.1                    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-fs/releases)             | 0.72.*              | Yes       | API12+              | 2.20.0                     | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-fs)   |
| @react-native-oh-tpl/react-native-fs | <= 2.20.0-0.1.14\@deprecated | [Github Releases(deprecated)](https://github.com/react-native-oh-library/react-native-fs/releases) | 0.72.*              | Yes       | API12+              | 2.20.0                     | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-fs) |

## 1. Install & Usage

Go to your project's root directory and execute the following command:

<!-- tabs:start -->

#### **npm**

```bash
npm install @react-native-ohos/react-native-fs
```

#### **yarn**

```bash
yarn add @react-native-ohos/react-native-fs
```

<!-- tabs:end -->

The following code shows the basic usage scenarios of this library:

> \[!WARNING] The imported library name remains unchanged during use.

```tsx
import React, { useState } from "react";
import { SafeAreaView, StyleSheet, ScrollView, View, Text, StatusBar, TextInput, Button } from "react-native";
import FS from "react-native-fs";
import { Colors } from "react-native/Libraries/NewAppScreen";

function App(): React.JSX.Element {
  const [mkdirParam, setMkdirParam] = useState("");
  const mkdirExample = () => {
    FS.mkdir(FS.DocumentDirectoryPath + "/" + mkdirParam).then(
      (result) => {
        console.log("file mkdirParam： " + mkdirParam);
        console.log("file Successfully created directory.");
      },
      (err) => {
        console.error("file mkdir: " + err.message);
      }
    );
  };

  return (
    <>
      <StatusBar barStyle="dark-content" />
      <SafeAreaView>
        <ScrollView contentInsetAdjustmentBehavior="automatic" style={styles.scrollView}>
          <Text style={styles.sectionTitle}>{"React Native File Harmony Demo App"}</Text>
          <View style={styles.body}>
            <View style={styles.sectionContainer}>
              <Text style={styles.sectionTitle}>{"mkdir"}</Text>
              <View style={styles.sectionDescription}>
                <TextInput
                  style={styles.input}
                  placeholder="Folder Path"
                  onChangeText={(mkdirParam) => setMkdirParam(mkdirParam)}
                  placeholderTextColor="#9a73ef"
                  autoCapitalize="none"
                />
              </View>
              <Button title="Create Directory" color="#9a73ef" onPress={mkdirExample} />
            </View>
          </View>
        </ScrollView>
      </SafeAreaView>
    </>
  );
}

const styles = StyleSheet.create({
  scrollView: {
    backgroundColor: Colors.black,
  },
  engine: {
    position: "absolute",
    right: 0,
  },
  body: {
    backgroundColor: Colors.dark,
  },
  sectionContainer: {
    marginTop: 32,
    paddingHorizontal: 24,
  },
  sectionTitle: {
    fontSize: 24,
    fontWeight: "600",
    color: Colors.white,
  },
  sectionDescription: {
    marginTop: 8,
    fontSize: 18,
    fontWeight: "400",
    color: Colors.dark,
  },
  input: {
    marginTop: 12,
  },
});

export default App;
```

## 2. Link

| <br />                       | Autolink Supported | RN Framework Version |
| ---------------------------- | ------------------ | -------------------- |
| ~2.22.0                     | No                 | 0.82                 |
| ~2.21.0                     | No                 | 0.77                 |
| ~2.20.1                     | Yes                 | 0.72                 |
| <= 2.20.0-0.1.14\@deprecated | Yes                 | 0.72                 |

Projects using AutoLink need to configure according to this document. Autolink framework guide: <https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/en/Autolinking.md>

If the version you are using supports Autolink and your project has Autolink integrated, you can skip the ManualLink configuration.

<details>
  <summary>ManualLink: This step provides guidance for manually configuring native dependencies</summary>

First, use DevEco Studio to open the HarmonyOS project `harmony` in your project.

### 2.1. Overrides RN SDK

To ensure the project depends on the same RN SDK version, add the overrides field in the `oh-package.json5` at the project root directory, pointing to the RN SDK version the project needs to use. The replaced version can be a specific version number, a fuzzy version, or a local HAR package or source code directory.

Please read the [official documentation](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides-V5/ide-oh-package-json5-V5#zh-cn_topic_0000001792256137_overrides) for the role of this field

```json
{
  "overrides": {
    "@rnoh/react-native-openharmony": "^0.72.38" // ohpm online version
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony.har" // path pointing to local har package
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony" // pointing to source code path
  }
}
```

### 2.2. Introduce native code

Currently there are two methods:

- Introduce through har package;
- Directly link source code.

Method 1: Introduce through har package (recommended)

> \[!TIP] The har package is located under the `harmony` folder in the third-party library installation path.

Open `entry/oh-package.json5` and add the following dependencies

```json
"dependencies": {
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony",
    "@react-native-ohos/react-native-fs": "file:../../node_modules/@react-native-ohos/react-native-fs/harmony/fs.har"
  }
```

Click the `sync` button in the top right corner

Or execute in the terminal:

```bash
cd entry
ohpm install
```

Method 2: Directly link source code

> \[!TIP] If you need to use directly linked source code, please refer to [Direct Link Source Code Instructions](/link-source-code.md)

### 2.3. Configure CMakeLists and introduce RNFSPackage

> \[!TIP] Required for version v2.20.1 and above

Open `entry/src/main/cpp/CMakeLists.txt` and add:

```diff
project(rnapp)
cmake_minimum_required(VERSION 3.4.1)
set(RNOH_APP_DIR "${CMAKE_CURRENT_SOURCE_DIR}")
+ set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")
set(RNOH_CPP_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../../../../../../react-native-harmony/harmony/cpp")

add_subdirectory("${RNOH_CPP_DIR}" ./rn)

# RNOH_BEGIN: manual_package_linking_1
add_subdirectory("../../../../sample_package/src/main/cpp" ./sample-package)
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-fs/src/main/cpp" ./fs)
# RNOH_END: manual_package_linking_1

add_library(rnoh_app SHARED
    ${GENERATED_CPP_FILES}
    "./PackageProvider.cpp"
    "${RNOH_CPP_DIR}/RNOHAppNapiBridge.cpp"
)

target_link_libraries(rnoh_app PUBLIC rnoh)

# RNOH_BEGIN: manual_package_linking_2
target_link_libraries(rnoh_app PUBLIC rnoh_sample_package)
+ target_link_libraries(rnoh_app PUBLIC rnoh_fs)
# RNOH_END: manual_package_linking_2
```

Open `entry/src/main/cpp/PackageProvider.cpp` and add:

```diff
#include "RNOH/PackageProvider.h"
#include "SamplePackage.h"
+ #include "RNFSPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
      std::make_shared<SamplePackage>(ctx),
+     std::make_shared<RNFSPackage>(ctx)
    };
}
```

### 2.4. Introduce FsPackage on ArkTs side

Open `entry/src/main/ets/RNPackagesFactory.ts` and add:

```diff
import type { RNPackageContext, RNPackage } from 'rnoh/ts';
  ...
+ import { FsPackage } from '@react-native-ohos/react-native-fs/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
    new SamplePackage(ctx),
+   new FsPackage(ctx)
  ];
}
```

### 2.5. Run

Click the `sync` button in the top right corner

Or execute in the terminal:

```bash
cd entry
ohpm install
```

Then compile and run.

</details>

## 3. Constraints & Limitations

### 3.1. Compatibility

Please go to the corresponding Releases address of the third-party library to check the version information supported by the Release: [@react-native-ohos/react-native-fs Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-fs/releases)

The content of this document is verified based on the following versions:

1. RNOH: 0.72.20; SDK: HarmonyOS NEXT Developer Beta1; IDE: DevEco Studio 5.0.3.200; ROM: 3.0.0.18;
2. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.868; ROM: 6.0.0.112;
3. RNOH: 0.82.7; SDK: HarmonyOS 6.0.1 Release SDK; IDE: DevEco Studio 6.0.1.260; ROM: 6.0.0.130 SP15.

### 3.2. Permission Requirements

Need to configure the following permissions in `module.json5`:

```json
"requestPermissions": [
  {
    "name": "ohos.permission.READ_MEDIA",
    "reason": "$string:read_media_permission",
    "usedScene": {
      "abilities": [".MainAbility"],
      "when": "inuse"
    }
  },
  {
    "name": "ohos.permission.WRITE_MEDIA",
    "reason": "$string:write_media_permission",
    "usedScene": {
      "abilities": [".MainAbility"],
      "when": "inuse"
    }
  }
]
```

### 3.3. Compile and Run API Requirements

> \[!TIP] All versions of the current third-party library have implemented version isolation and support compilation in `API12+` projects and running on `API12+` ROM.

## 4. Static Methods

> \[!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> \[!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

| Name                         | Description                                       | Type   | Required | Platform        | HarmonyOS Support | Remark                   |
| ---------------------------- | ------------------------------------------------- | ------ | -------- | --------------- | ----------------- | ------------------------ |
| DocumentDirectoryPath        | Document directory                                | string | No       | iOS/Android     | yes               | <br />                   |
| CachesDirectoryPath          | Cache directory                                   | string | No       | iOS/Android     | yes               | <br />                   |
| MainBundlePath               | Main bundle directory                             | string | No       | iOS             | yes               | <br />                   |
| ExternalCachesDirectoryPath  | External cache directory                          | string | No       | Android         | No                | Android only             |
| DownloadDirectoryPath        | Download directory                                | string | No       | Android/Windows | No                | not available on Harmony |
| TemporaryDirectoryPath       | Temporary directory                               | string | No       | iOS/Android     | yes               | <br />                   |
| LibraryDirectoryPath         | Library directory                                 | string | No       | iOS             | yes               | <br />                   |
| ExternalDirectoryPath        | Application private directory in external storage | string | No       | Android         | No                | Android only             |
| ExternalStorageDirectoryPath | External storage root directory                   | string | No       | Android         | No                | Android only             |
| PicturesDirectoryPath        | Pictures directory                                | string | No       | Windows         | No                | Windows only             |
| RoamingDirectoryPath         | Roaming directory                                 | string | No       | Windows         | No                | Windows only             |

**DocumentDirectoryPath** static value:

/data/storage/el2/base/haps/entry/files

**CachesDirectoryPath** static value:

/data/storage/el2/base/haps/entry/cache

**TemporaryDirectoryPath** static value:

/data/storage/el2/base/temp

**LibraryDirectoryPath** static value:

/data/storage/el2/base/preferences

## 5. APIs

> \[!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> \[!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

| Name                    | Description                                                                                                                                                                   | Type     | Platform    | Required | HarmonyOS Support          | Remark            |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- | ----------- | -------- | -------------------------- | ----------------- |
| mkdir                   | Create a directory at `filepath`.                                                                                                                                             | function | Android     | No       | yes                        | <br />            |
| exists                  | Check if the item exists at `filepath`.                                                                                                                                       | function | iOS/Android | No       | yes                        | <br />            |
| readFile                | Reads the file at `path` and return contents.                                                                                                                                 | function | iOS/Android | No       | yes                        | <br />            |
| readFileAssets          | Reads the file at `path` in the harmony app's assets folder and return contents.                                                                                              | function | Android     | No       | yes                        | <br />            |
| writeFile               | Write the `contents` to `filepath`.                                                                                                                                           | function | iOS/Android | No       | yes                        | <br />            |
| appendFile              | Append the `contents` to `filepath`.                                                                                                                                          | function | iOS/Android | No       | yes                        | <br />            |
| copyFile                | Copies the file located at `filepath` to `destPath`.                                                                                                                          | function | iOS         | No       | yes                        | <br />            |
| unlink                  | Unlinks the item at `filepath`.                                                                                                                                               | function | iOS/Android | No       | yes                        | <br />            |
| hash                    | Reads the file at `path` and returns its checksum as determined by `algorithm`, which can be one of `md5`, `sha1`, `sha256`.                                                  | function | iOS/Android | No       | partially(md5,sha1,sha256) | <br />            |
| moveFile                | Moves the file located at `filepath` to `destPath`.                                                                                                                           | function | iOS/Android | No       | yes                        | <br />            |
| read                    | Reads `length` bytes from the given `position` of the file at `path` and returns contents.                                                                                    | function | iOS/Android | No       | yes                        | <br />            |
| write                   | Write the `contents` to `filepath` at the given random access position.                                                                                                       | function | iOS/Android | No       | yes                        | <br />            |
| touch                   | Sets the modification timestamp `mtime`of the file at `filepath`.                                                                                                             | function | iOS/Android | No       | yes                        | <br />            |
| stat                    | Stats an item at `filepath`.                                                                                                                                                  | function | iOS/Android | No       | yes                        | <br />            |
| readDir                 | Reads the contents of `path`.                                                                                                                                                 | function | iOS/Android | No       | yes                        | <br />            |
| readDirAssets           | Reads the contents of `dirpath `  in the Android app's assets folder.                                                                                                         | function | Android     | No       | No                         | Android only      |
| readdir                 | Node.js style version of `readDir` that returns only the names.                                                                                                               | function | iOS/Android | No       | No                         | No API on Harmony |
| readFileRes             | Reads the file named `filename` in the Android app's `res` folder and return contents.                                                                                        | function | Android     | No       | No                         | Android only      |
| copyFolder              | Copies the contents located at `srcFolderPath` to `destFolderPath`.                                                                                                           | function | Windows     | No       | No                         | Windows only      |
| copyFileAssets          | Copies the file at `filepath` in the Android app's assets folder and copies it to the given `destPath `  path.                                                                | function | Android     | No       | No                         | Android only      |
| copyFileRes             | Copies the file named `filename` in the Android app's res folder and copies it to the given `destPath `  path.                                                                | function | Android     | No       | No                         | Android only      |
| copyAssetsFileIOS       | Reads an image file from Camera Roll and writes to `destPath`.                                                                                                                | function | iOS         | No       | No                         | iOS only          |
| copyAssetsVideoIOS      | Copies a video from assets-library, that is prefixed with 'assets-library://asset/asset.MOV?...' to a specific destination.                                                   | function | iOS         | No       | No                         | iOS only          |
| existsAssets            | Check in the Android assets folder if the item exists.                                                                                                                        | function | Android     | No       | yes                        | <br />            |
| existsRes               | Check in the Android res folder if the item named `filename` exists.                                                                                                          | function | Android     | No       | No                         | Android only      |
| downloadFile            | Abort the current download job with this ID.                                                                                                                                  | function | iOS/Android | No       | yes                        | <br />            |
| stopDownload            | Abort the current download job with this ID.                                                                                                                                  | function | iOS/Android | No       | No                         | No API on Harmony |
| resumeDownload          | Resume the current download job with this ID.                                                                                                                                 | function | iOS         | No       | No                         | iOS only          |
| isResumable             | Check if the the download job with this ID is resumable with `resumeDownload()`.                                                                                              | function | iOS         | No       | No                         | iOS only          |
| completeHandlerIOS      | For use when using background downloads, tell iOS you are done handling a completed download.                                                                                 | function | iOS         | No       | No                         | iOS only          |
| uploadFiles             | Percentage can be computed easily by dividing `totalBytesSent` by `totalBytesExpectedToSend`.                                                                                 | function | iOS/Android | No       | Yes                        | <br />            |
| stopUpload              | Abort the current upload job with this ID.                                                                                                                                    | function | iOS         | No       | No                         | iOS only          |
| getFSInfo               | Returns an object with the following properties.                                                                                                                              | function | iOS/Android | No       | No                         | No API on Harmony |
| scanFile                | Scan the file using [Media Scanner](https://developer.android.com/reference/android/media/MediaScannerConnection).                                                            | function | Android     | No       | No                         | Android only      |
| getAllExternalFilesDirs | Returns an array with the absolute paths to application-specific directories on all shared/external storage devices where the application can place persistent files it owns. | function | Android     | No       | No                         | Android only      |
| pathForGroup            | Returns the absolute path to the directory shared for all applications with the same security group identifier.                                                               | function | iOS         | No       | No                         | iOS only          |

**mkdir method parameters**

| Name     | Description                                 | Type         | Required | Platform    | HarmonyOS Support |
| -------- | ------------------------------------------- | ------------ | -------- | ----------- | ----------------- |
| filepath | Folder creation path                        | string       | yes      | iOS/Android | yes               |
| options  | Configuration options when creating folders | MkdirOptions | no       | IOS         | no                |

**exists method parameters**

| Name     | Description | Type   | Required | Platform    | HarmonyOS Support |
| -------- | ----------- | ------ | -------- | ----------- | ----------------- |
| filepath | File Path   | string | yes      | iOS/Android | yes               |

**readFile method parameters**

| Name              | Description      | Type   | Required | Platform    | HarmonyOS Support |
| ----------------- | ---------------- | ------ | -------- | ----------- | ----------------- |
| filepath          | File Path        | string | yes      | iOS/Android | yes               |
| encodingOrOptions | Encoding Options | any    | no       | iOS/Android | yes               |

**readFileAssets method parameters**

| Name              | Description      | Type   | Required | Platform    | HarmonyOS Support |
| ----------------- | ---------------- | ------ | -------- | ----------- | ----------------- |
| filepath          | File Path        | string | yes      | iOS/Android | yes               |
| encodingOrOptions | Encoding Options | any    | no       | iOS/Android | yes               |

**Writefile method parameters**

| Name              | Description               | Type   | Required | Platform    | HarmonyOS Support |
| ----------------- | ------------------------- | ------ | -------- | ----------- | ----------------- |
| filepath          | File Path                 | string | yes      | iOS/Android | yes               |
| contents          | The content to be written | string | yes      | iOS/Android | yes               |
| encodingOrOptions | Encoding Options          | any    | no       | iOS/Android | yes               |

**appendFile method parameters**

| Name              | Description         | Type   | Required | Platform    | HarmonyOS Support |
| ----------------- | ------------------- | ------ | -------- | ----------- | ----------------- |
| filepath          | File Path           | string | yes      | iOS/Android | yes               |
| contents          | Content to be added | string | yes      | iOS/Android | yes               |
| encodingOrOptions | Encoding Options    | any    | no       | iOS/Android | yes               |

**copyFile method parameters**

| Name     | Description                       | Type        | Required | Platform    | HarmonyOS Support |
| -------- | --------------------------------- | ----------- | -------- | ----------- | ----------------- |
| filepath | Path to the source file           | string      | yes      | iOS/Android | yes               |
| destPath | Destination Path                  | string      | yes      | iOS/Android | yes               |
| options  | iOS File Protection Level Options | FileOptions | no       | iOS         | no                |

**unlink method parameters**

| Name     | Description             | Type   | Required | Platform    | HarmonyOS Support |
| -------- | ----------------------- | ------ | -------- | ----------- | ----------------- |
| filepath | Path to the source file | string | yes      | iOS/Android | yes               |

**hash method parameters**

| Name      | Description             | Type   | Required | Platform    | HarmonyOS Support |
| --------- | ----------------------- | ------ | -------- | ----------- | ----------------- |
| filepath  | Path to the source file | string | yes      | iOS/Android | yes               |
| algorithm | Verification Algorithm  | string | yes      | iOS/Android | yes               |

**moveFile method parameters**

| Name     | Description                       | Type        | Required | Platform    | HarmonyOS Support |
| -------- | --------------------------------- | ----------- | -------- | ----------- | ----------------- |
| filepath | Path to the source file           | string      | yes      | iOS/Android | yes               |
| destPath | Destination Path                  | string      | yes      | iOS/Android | yes               |
| options  | iOS File Protection Level Options | FileOptions | no       | iOS         | no                |

**read method parameters**

| Name              | Description                | Type   | Required | Platform    | HarmonyOS Support |
| ----------------- | -------------------------- | ------ | -------- | ----------- | ----------------- |
| filepath          | File location              | string | yes      | iOS/Android | yes               |
| length            | Number of bytes read       | number | no       | iOS/Android | yes               |
| positon           | Start position for reading | number | no       | iOS/Android | yes               |
| encodingOrOptions | Encoding Options           | any    | no       | iOS/Android | yes               |

**write method parameters**

| Name              | Description                | Type   | Required | Platform    | HarmonyOS Support |
| ----------------- | -------------------------- | ------ | -------- | ----------- | ----------------- |
| filepath          | File path                  | string | yes      | iOS/Android | yes               |
| contents          | Content to be written      | string | yes      | iOS/Android | yes               |
| positon           | Start position for writing | number | no       | iOS/Android | yes               |
| encodingOrOptions | Encoding Options           | any    | no       | iOS/Android | yes               |

**touch method parameters**

| Name     | Description        | Type   | Required | Platform    | HarmonyOS Support |
| -------- | ------------------ | ------ | -------- | ----------- | ----------------- |
| filepath | File Path          | string | yes      | iOS/Android | yes               |
| mtime    | Modification Time  | Date   | no       | iOS/Android | yes               |
| ctime    | Status Change Time | Date   | no       | iOS/Android | yes               |

**stat method parameters**

| Name     | Description | Type   | Required | Platform    | HarmonyOS Support |
| -------- | ----------- | ------ | -------- | ----------- | ----------------- |
| filepath | File Path   | string | yes      | iOS/Android | yes               |

**readDir  method parameters**

| Name    | Description | Type   | Required | Platform    | HarmonyOS Support |
| ------- | ----------- | ------ | -------- | ----------- | ----------------- |
| dirpath | Folder path | string | yes      | iOS/Android | yes               |

## 6. Known Issues

- [ ] The algorithm parameter algorithm in the hash API of HarmonyOS currently only supports "md5", "sha1", and "sha256". Other related algorithm parameters are currently not supported. Problem: [issue#1](https://github.com/react-native-oh-library/react-native-fs/issues/1)
- [ ] Some interfaces in the original library do not have corresponding file path constants and interface processing related logic in HarmonyOS. Problem:[issue#2](https://github.com/react-native-oh-library/react-native-fs/issues/2)

## 7. Others

## 8. License

This project is licensed under [The MIT License (MIT)](https://gitcode.com/openharmony-sig/rntpc_react-native-fs/blob/master/LICENSE). Feel free to enjoy and participate in open source.
