> 文档模板：v0.4.1

# <center>react-native-image-picker</center>

This project is based on [react-native-image-picker](https://github.com/react-native-image-picker/react-native-image-picker) develop。

| Name | Version | Release Information | Supported RN Version | Supported Autolink | Compile API Version | Community Baseline Version | npm Address     |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-image-picker   | ~ 8.1.2           | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-image-picker/releases)      | 0.61.* | No | API12+  | 8.2.1  | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-image-picker)   |

## Introduction

react-native-image-picker is used to select a photo/video from the device library or camera.

## Installation and Usage

Go to the project directory and execute the following instruction:

**npm**

```bash
npm install @react-native-ohos/react-native-image-picker
```

**yarn**

```bash
yarn add @react-native-ohos/react-native-image-picker
```

## Link

|   Version                      | Supported Autolink	 | Supported RN Version |
|--------------------------------------|-----------------|------------|
| ~ 8.1.2                              |  No              |  0.61     |

Projects using AutoLink need to be configured according to this document, AutoLink framework guide:https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

If the version you are using supports Autolink and the project has integrated Autolink, you can skip the ManualLink configuration.

<details>
  <summary>ManualLink: This step provides guidance for manually configuring native dependencies. </summary>

Open the `harmony` directory of the HarmonyOS project in DevEco Studio.

### 1. Overrides RN SDK

To ensure the project relies on the same version of the RN SDK, you need to add an `overrides` field in the project's root `oh-package.json5` file, specifying the RN SDK version to be used. The replacement version can be a specific version number, a semver range, or a locally available HAR package or source directory.

For more information about the purpose of this field, please refer to the [official documentation](https://developer.huawei.com/consumer/en/doc/harmonyos-guides-V5/ide-oh-package-json5-V5#en-us_topic_0000001792256137_overrides).

```json
{
  "overrides": {
    "@rnoh/react-native-openharmony": "^0.77.64" // ohpm version
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony.har" // a locally available
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony" // source code directory
  }
}
```

### 2. Introducing Native Code

Currently, two methods are available:

- Use the HAR file.
- Directly link to the source code.

Method 1 (recommended): Use the HAR file.

> [!TIP] The HAR file is stored in the `harmony` directory in the installation path of the third-party library.

Open `entry/oh-package.json5` file and add the following dependencies:

```json
"dependencies": {
    "@react-native-ohos/react-native-image-picker": "file:../../node_modules/@react-native-ohos/react-native-image-picker/harmony/image_picker.har"
  }
```

Click the `sync` button in the upper right corner.

Alternatively, run the following instruction on the terminal:

```bash
cd entry
ohpm install
```

Method 2: Directly link to the source code.

> [!TIP] For details, see [Directly Linking Source Code]([/link-source-code.md](https://gitcode.com/OpenHarmony-RN/usage-docs/blob/master/zh-cn/link-source-code.md)).

### 3. Configuring CMakeLists and Introducing ImagePickerViewPackage

Open `entry/src/main/cpp/CMakeLists.txt` and add the following code:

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
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-image-picker/src/main/cpp" ./image_picker)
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
+ target_link_libraries(rnoh_app PUBLIC rnoh_image_picker)
# RNOH_END: manual_package_linking_2
```

Open `entry/src/main/cpp/PackageProvider.cpp` and add the following code:

```diff
#include "RNOH/PackageProvider.h"
#include "SamplePackage.h"
+ #include "RNImagePickerPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
      std::make_shared<SamplePackage>(ctx),
+     std::make_shared<RNImagePickerPackage>(ctx),
    };
}
```
### 4. Introduce ImagePickerViewPackage on the ArkTs side

Open the `entry/src/main/ets/RNPackagesFactory.ts` file and add the following code:

```diff
  ...
+ import { ImagePickerViewPackage } from '@react-native-ohos/react-native-image-picker/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
+    new ImagePickerViewPackage(ctx)
  ];
}
```
</details>

###  Running

Click the `sync` button in the upper right corner.

Alternatively, run the following instruction on the terminal:

```bash
cd entry
ohpm install
```

Then build and run the code.


## Constraints

### Compatibility

Verified in the following versions: 

1. RNOH: 0.61; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

### Permission Requirements

Add permissions in the `module.json5` file located in the `entry` directory.

```
"requestPermissions": [
+  {
+    "name": "ohos.permission.CAMERA",  // 相机权限名称
+    "reason": "$string:camera_reason",
+    "usedScene": {
+      "abilities": [
+        "EntryAbility"
+      ],
+      "when":"inuse"
+    }
+  },
+  {
+    "name": "ohos.permission.MICROPHONE", // 麦克风权限名称
+    "reason": "$string:mic_reason",
+    "usedScene": {
+      "abilities": [
+        "EntryAbility"
+      ],
+      "when":"inuse"
+    }
+  },
]

```

Add the reasons for requesting the above permissions under the "entry" directory.
Open `entry/src/main/resources/base/element/string.json`, and add:

```
{
  "string": [
+    {
+      "name": "microphone_reason",
+      "value": "Use the microphone"
+    },
+    {
+      "name": "camera_reason",
+      "value": "Use the camera"
+    },
  ]
}
```

## Usage example

The following code shows the basic use scenario of the repository:

> [!WARNING] The name of the imported repository remains unchanged.

```javascript
import React from 'react';
import { View, Text } from 'react-native';
import { launchImageLibrary } from 'react-native-image-picker';

const App = () => {
  const [urlInfo, setUrlInfo] = React.useState<string>();
  return (
    <View style={{ flex: 1, marginTop: 100 }}>
      <View style={{
        width: 160,
        height: 36,
        backgroundColor: 'hsl(190,50%,70%)',
        paddingHorizontal: 16,
        paddingVertical: 8,
        borderRadius: 8
      }} onTouchEnd={() => {
        launchImageLibrary({ mediaType: 'photo', selectionLimit: 1 }, (data) => {
          if (data.assets?.length) {
            setUrlInfo(JSON.stringify(data.assets))
          }
        })
      }}>
        <Text style={{ width: '100%', height: '100%', fontWeight: 'bold', textAlign: 'center' }}>Select</Text>
      </View>
      <Text>{urlInfo}</Text>
    </View>
  );
};

export default App;
```

## Instructions for Use
**pick a photo**
```javascript
  launchImageLibrary({ mediaType: 'photo', selectionLimit: 1 }, (data) => {
    if (data.assets?.length) {
      setUrlInfo(JSON.stringify(data.assets))
    }
  })
```

## Interface Description

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

### API
| Name | Params | Return | Required | Platform | HarmonyOS Support | Description  |
|--------|-----|-------|-------|--------|-----|-----------------|
| launchCamera       | CameraOptions, callback| void | yes | iOS Android Web | yes | Launch camera to take photo or video. |
| launchImageLibrary | ImageLibraryOptions, callback | void | yes | iOS Android Web | yes | Launch gallery to pick image or video. |


## Properties

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support is **yes**, it means that the HarmonyOS platform supports this property; **not supported** indicates no support; **partial support** means the platform supports certain features of this property.

### Options

| Name | Type | Required | Platform | HarmonyOS Support | Description |
| ---- | ---- | -------- | -------- | ----------------- | ----------- |
| mediaType | string | yes | iOS Android Web | yes | photo or video or mixed(launchCamera on Android does not support 'mixed'). Web only supports 'photo' for now. |
| restrictMimeTypes<sup>8.2.2+</sup> | string\[] | no | Android | yes | Array containing the mime-types allowed to be picked. Default is empty (everything). |
| maxWidth | number | no | iOS Android | no | To resize the image. |
| maxHeight | number | no | iOS Android | no | To resize the image. |
| videoQuality | string | no | iOS Android | no | low, medium, or high on iOS, low or high on Android. |
| durationLimit | number | no | iOS Android | no | Video max duration (in seconds). |
| quality | number | no | iOS Android | yes | 0 to 1, photos. |
| cameraType | string | no | iOS Android | yes | 'back' or 'front' (May not be supported in few android devices). |
| includeBase64 | boolean | no | iOS Android Web | yes | If true, creates base64 string of the image (Avoid using on large image files due to performance). |
| includeExtra | boolean | no | iOS Android | no | If true, will include extra data which requires library permissions to be requested (i.e. exif data). |
| saveToPhotos | boolean | no | iOS Android | no | (Boolean) Only for launchCamera, saves the image/video file captured to public photo. |
| selectionLimit | number | no | iOS Android Web | yes | Supports providing any integer value. Use 0 to allow any number of files on iOS version >= 14 & Android version >= 13, Use 0 to allow up to 50 files on HarmonyOS. Default is 1. |
| presentationStyle | string | no | iOS | no | Controls how the picker is presented. currentContext, pageSheet, fullScreen, formSheet, popover, overFullScreen, overCurrentContext. Default is currentContext. |
| formatAsMp4 | boolean | no | iOS | no | Converts the selected video to MP4 (iOS Only). |
| assetRepresentationMode | string | no | iOS | no | A mode that determines which representation to use if an asset contains more than one. Possible values: 'auto', 'current', 'compatible'. Default is 'auto'. |

### The Response Object

| Name | Type | Required | Platform | HarmonyOS Support | Description |
| ---- | ---- | -------- | -------- | ----------------- | ----------- |
| didCancel | boolean | no | iOS Android Web | yes | true if the user cancelled the process |
| errorCode | string | no | iOS Android Web | no | Check ErrorCode for all error codes |
| errorMessage | string | no | iOS Android Web | no | Description of the error, use it for debug purpose only |
| assets | Asset | no | iOS Android Web | yes | Array of the selected media, refer to Asset Object |

### Asset Object

| Name | Type | Required | Platform | HarmonyOS Support | Description |
| ---- | ---- | -------- | -------- | ----------------- | ----------- |
| base64 | string | no | iOS Android Web | yes | The base64 string of the image (photos only) |
| uri | string | yes | iOS Android Web | yes | The file uri in app specific cache storage. Except when picking video from Android gallery where you will get read only content uri, to get file uri in this case copy the file to app specific storage using any react-native library. For web it uses the base64 as uri. |
| originalPath | string | yes | iOS Android Web | yes | The original file path. |
| width | number | yes | iOS Android Web | yes | Asset dimensions |
| height | number | yes | iOS Android Web | yes | Asset dimensions |
| fileSize | number | yes | iOS Android | yes | The file size |
| type | string | yes | iOS Android | yes | The file type |
| fileName | string | yes | iOS Android | yes | The file name |
| duration | number | no | iOS Android | no | The selected video duration in seconds |
| bitrate | number | no | Android | no | The average bitrate (in bits/sec) of the selected video, if available. (Android only) |
| timestamp | string | no | iOS Android | no | Timestamp of the asset. Only included if 'includeExtra' is true |
| id | string | no | iOS Android | yes | local identifier of the photo or video. On Android & HarmonyOS, this corresponds to the system-assigned media ID. |

## Known Issues

- [ ] some properties of image-picker are not supported on HarmonyOS: [issue#14](https://github.com/react-native-oh-library/react-native-image-picker/issues/14)

## Other

> [!Note] It is normal for the compressed image size to be larger than the original image when the quality attribute is less than 1. The quality is affected by multiple factors, including the high compression of the original image, the complexity of the image content, metadata, and encoder differences.

> [!Note] When the "quality" attribute is not passed or passed as 1, no compression processing is performed by default. Instead, a copy of the image from the gallery is directly copied to the sandbox path and returned. Currently, for images in the heic and heif formats, after selecting an image in the gallery, the gallery will transcode these two formats of images and save them to a redirected URI before returning them to the user. The current media library's processing strategy maintains a whitelist. Formats not on the whitelist will be transcoded into jpg. Due to the high compression ratio of heic and heif, the transcoded images will be larger than the original images, so the images returned to the user will also be larger than the original images, which is a normal phenomenon.
 
> [!Note] The quality attribute currently only supports the five formats: jpg, jpeg, webp, heic, and heif.

## Directory Structure
````
/rntpc_react-native-image-picker  # Project root directory
├── harmony                   # HarmonyOS adaptation code
│    └─ image_picker.har          # Har
│    └─ image_picker              # HarmonyOS Adaptation Core Code
│          └─ index.ets           # entry file   
│          └─ src/main/ets  
│              └─ ImagePickerTurboModule.ts  # Main Function Implementation   
├── src                  
│    └─ index.ts  # entry file       
├── README.md      # Chinese installation and usage instructions
├── README_en.md   # English installation and usage instructions                    
````

## Contribution code

Any issues found during use can be submitted as an [Issue](https://gitcode.com/openharmony-sig/rntpc_react-native-image-picker/issues), and of course, [PR](https://gitcode.com/openharmony-sig/rntpc_react-native-image-picker/pulls) submissions are also welcome.
  
## License

This project is licensed under [The MIT License (MIT)](https://github.com/react-native-image-picker/react-native-image-picker/blob/main/LICENSE.md) ，Please enjoy and participate freely in open source.
