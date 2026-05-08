> Template version: v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-image-picker</code> </h1>
</p>

This project is based on [react-native-image-picker](https://github.com/react-native-image-picker/react-native-image-picker).

This third-party library has been migrated to Gitcode and is now available for direct download from npm, the new package name is: `@react-native-ohos/react-native-image-picker`, The version correspondence details are as follows:

| Name                                           | Version                   | Release Information                                                                                          | Supported RN Version | Supported Autolink | Compile API Version | Community Baseline Version | npm Address                                                                                 |
| ---------------------------------------------- | ------------------------- | ------------------------------------------------------------------------------------------------------------ | -------------------- | ------------------ | ------------------- | -------------------------- | ------------------------------------------------------------------------------------------- |
| @react-native-ohos/react-native-image-picker   | ~ 8.3.0                  | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-image-picker/releases)             | 0.82.*               | 是                  | API12+              | 8.2.1                      | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-image-picker)   |
| @react-native-ohos/react-native-image-picker   | ~ 8.2.2                  | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-image-picker/releases)             | 0.77.*               | No                 | API12+              | 8.2.1                      | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-image-picker)   |
| @react-native-ohos/react-native-image-picker   | ~ 7.0.4                  | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-image-picker/releases)             | 0.72.*               | Yes                | API12+              | 7.0.3                      | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-image-picker)   |
| @react-native-oh-tpl-native-image-picker | <=7.0.3-0.1.8@deprecated | [Github Releases(deprecated)](https://github.com/react-native-oh-library/react-native-image-picker/releases) | 0.72.*               | No                 | API12+              | 7.0.0                      | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-image-picker) |

## 1. Installation and Usage

Go to the project directory and execute the following instruction:

<!-- tabs:start -->

#### **npm**

```bash
npm install @react-native-ohos/react-native-image-picker
```

#### **yarn**

```bash
yarn add @react-native-ohos/react-native-image-picker
```

<!-- tabs:end -->

The following code shows the basic use scenario of the repository:

> \[!WARNING] The name of the imported repository remains unchanged.

```js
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
        <Text style={{ width: '100%', height: '100%', fontWeight: 'bold', textAlign: 'center' }}>选择</Text>
      </View>
      <Text>{urlInfo}</Text>
    </View>
  );
};

export default App;
```

## 2. Manual Link

| <br />                     | Supported Autolink | Supported RN Version |
| -------------------------- | ------------------ | -------------------- |
| ~8.3.0                    | Yes                | 0.82                 |
| ~8.2.2                    | No                 | 0.77                 |
| ~7.0.4                    | Yes                | 0.72                 |
| <=7.0.3-0.1.8 (@deprecated) | No                 | 0.72                 |

Projects using AutoLink need to be configured according to this document, AutoLink framework guide: <https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md>

If the version you are using supports Autolink and the project has integrated Autolink, you can skip the ManualLink configuration.

<details>
  <summary>ManualLink: This step provides guidance for manually configuring native dependencies.</summary>

Open the HarmonyOS project directory (`harmony`) in DevEco Studio.

### 2.1 Overrides React Native SDK

To ensure the project relies on the same version of the React Native SDK, you need to add an `overrides` field in the project's root `oh-package.json5` file, specifying the React Native SDK version to be used. The replacement version can be a specific version number, a semver range, or a locally available HAR package or source directory.

For more information about the purpose of this field, please refer to the [official documentation](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides-V5/ide-oh-package-json5-V5#zh-cn_topic_0000001792256137_overrides).

```json
{
  "overrides": {
    "@rnoh/react-native-openharmony": "^0.72.38" // ohpm version
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony.har" // a locally available HAR package
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony" // source code directory
  }
}
```

### 2.2 Introducing Native Code

Currently, two methods are available:

- Use the HAR file.
- Directly link to the source code。

Method 1 (recommended): Use the HAR file.

> \[!TIP] The HAR file is stored in the `harmony` directory of the third-party library installation path.

Open `entry/oh-package.json5` file and add the following dependencies:

```json
"dependencies": {
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony",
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

> \[!TIP] For details, see [Directly Linking Source Code](/link-source-code.md).

### 2.3 Configuring CMakeLists and Introducing ImagePickerViewPackage

Open `entry/src/main/cpp/CMakeLists.txt` and add the following code:

```diff
+ set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")

# RNOH_BEGIN: manual_package_linking_1
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-image-picker/src/main/cpp" ./image_picker)
# RNOH_END: manual_package_linking_1

# RNOH_BEGIN: manual_package_linking_2
+ target_link_libraries(rnoh_app PUBLIC rnoh_image_picker)
# RNOH_END: manual_package_linking_2
```

Open `entry/src/main/cpp/PackageProvider.cpp` and add the following code:

```diff
#include "RNOH/PackageProvider.h"
#include "generated/RNOHGeneratedPackage.h"
+ #include "RNImagePickerPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
        std::make_shared<RNOHGeneratedPackage>(ctx),
+       std::make_shared<RNImagePickerPackage>(ctx),
    };
}
```

### 2.4 Introducing ImagePickerViewPackage to ArkTS

Open the `entry/src/main/ets/RNPackagesFactory.ts` file and add the following code:

```diff
  ...
+ import { ImagePickerViewPackage } from '@react-native-ohos/react-native-image-picker/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
+   new ImagePickerViewPackage(ctx)
  ];
}
```

</details>

### 2.5 Running

Click the `sync` button in the upper right corner.

Alternatively, run the following instruction on the terminal:

```bash
cd entry
ohpm install
```

Then build and run the code.

## 3. Constraints

### 3.1 Compatibility

To use this repository, you need to use the correct React-Native and RNOH versions. In addition, you need to use DevEco Studio and the ROM on your phone.

Verified in the following versions.

1. RNOH: 0.72.96; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
2. RNOH: 0.72.33; SDK: HarmonyOS NEXT B1; IDE: DevEco Studio: 5.0.3.900; ROM: Next.0.0.71;
3. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
4. RNOH: 0.82.7;  SDK: HarmonyOS 6.0.1 Release SDK; IDE: DevEco Studio 6.0.1.260; ROM: 6.0.0.130 SP15;

### 3.2 Permission Requirements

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

## 4. Properties

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support is **yes**, it means that the HarmonyOS platform supports this property; **not supported** indicates no support; **partial support** means the platform supports certain features of this property.

### Options

| Name                               | Description                                                                                                                                                                      | Type      | Required | Platform        | HarmonyOS Support |
| ---------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------- | -------- | --------------- | ----------------- |
| mediaType                          | photo or video or mixed(launchCamera on Android does not support 'mixed'). Web only supports 'photo' for now.                                                                    | string    | yes      | iOS Android Web | yes               |
| restrictMimeTypes<sup>8.2.2+</sup> | Array containing the mime-types allowed to be picked. Default is empty (everything).                                                                                             | string\[] | no       | Android         | yes               |
| maxWidth                           | To resize the image.                                                                                                                                                             | number    | no       | iOS Android     | no                |
| maxHeight                          | To resize the image.                                                                                                                                                             | number    | no       | iOS Android     | no                |
| videoQuality                       | low, medium, or high on iOS, low or high on Android.                                                                                                                             | string    | no       | iOS Android     | no                |
| durationLimit                      | Video max duration (in seconds).                                                                                                                                                 | number    | no       | iOS Android     | no                |
| quality                            | 0 to 1, photos.                                                                                                                                                                  | number    | no       | iOS Android     | yes                |
| cameraType                         | 'back' or 'front' (May not be supported in few android devices).                                                                                                                 | string    | no       | iOS Android     | yes               |
| includeBase64                      | If true, creates base64 string of the image (Avoid using on large image files due to performance).                                                                               | boolean   | no       | iOS Android Web | yes               |
| includeExtra                       | If true, will include extra data which requires library permissions to be requested (i.e. exif data).                                                                            | boolean   | no       | iOS Android     | no                |
| saveToPhotos                       | (Boolean) Only for launchCamera, saves the image/video file captured to public photo.                                                                                            | boolean   | no       | iOS Android     | no                |
| selectionLimit                     | Supports providing any integer value. Use 0 to allow any number of files on iOS version >= 14 & Android version >= 13, Use 0 to allow up to 50 files on HarmonyOS. Default is 1. | number    | no       | iOS Android Web | yes               |
| presentationStyle                  | Controls how the picker is presented. currentContext, pageSheet, fullScreen, formSheet, popover, overFullScreen, overCurrentContext. Default is currentContext.                  | string    | no       | iOS             | no                |
| formatAsMp4                        | Converts the selected video to MP4 (iOS Only).                                                                                                                                   | boolean   | no       | iOS             | no                |
| assetRepresentationMode            | A mode that determines which representation to use if an asset contains more than one. Possible values: 'auto', 'current', 'compatible'. Default is 'auto'.                      | string    | no       | iOS             | no                |

### The Response Object

| Name         | Description                                             | Type    | Required | Platform        | HarmonyOS Support |
| ------------ | ------------------------------------------------------- | ------- | -------- | --------------- | ----------------- |
| didCancel    | true if the user cancelled the process                  | boolean | no       | iOS Android Web | yes               |
| errorCode    | Check ErrorCode for all error codes                     | string  | no       | iOS Android Web | no                |
| errorMessage | Description of the error, use it for debug purpose only | string  | no       | iOS Android Web | no                |
| assets       | Array of the selected media, refer to Asset Object      | Asset   | no       | iOS Android Web | yes               |

### Asset Object

| Name         | Description                                                                                                                                                                                                                                                                | Type   | Required | Platform        | HarmonyOS Support |
| ------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------ | -------- | --------------- | ----------------- |
| base64       | The base64 string of the image (photos only)                                                                                                                                                                                                                               | string | no       | iOS Android Web | yes               |
| uri          | The file uri in app specific cache storage. Except when picking video from Android gallery where you will get read only content uri, to get file uri in this case copy the file to app specific storage using any react-native library. For web it uses the base64 as uri. | string | yes      | iOS Android Web | yes               |
| originalPath | The original file path.                                                                                                                                                                                                                                                    | string | yes      | iOS Android Web | yes               |
| width        | Asset dimensions                                                                                                                                                                                                                                                           | number | yes      | iOS Android Web | yes               |
| height       | Asset dimensions                                                                                                                                                                                                                                                           | number | yes      | iOS Android Web | yes               |
| fileSize     | The file size                                                                                                                                                                                                                                                              | number | yes      | iOS Android     | yes               |
| type         | The file type                                                                                                                                                                                                                                                              | string | yes      | iOS Android     | yes               |
| fileName     | The file name                                                                                                                                                                                                                                                              | string | yes      | iOS Android     | yes               |
| duration     | The selected video duration in seconds                                                                                                                                                                                                                                     | number | no       | iOS Android     | no                |
| bitrate      | The average bitrate (in bits/sec) of the selected video, if available. (Android only)                                                                                                                                                                                      | number | no       | Android         | no                |
| timestamp    | Timestamp of the asset. Only included if 'includeExtra' is true                                                                                                                                                                                                            | string | no       | iOS Android     | no                |
| id           |  local identifier of the photo or video. On Android & HarmonyOS, this corresponds to the system-assigned media ID.                                                                                                                                                         | string | no       | iOS Android     | yes               |

## 5. Static Methods

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **not supported** means the opposite; **partial support** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

| Name               | Description                            | Type     | Required | Platform        | HarmonyOS Support |
| ------------------ | -------------------------------------- | -------- | -------- | --------------- | ----------------- |
| launchCamera       | Launch camera to take photo or video.  | function | yes      | iOS Android Web | yes               |
| launchImageLibrary | Launch gallery to pick image or video. | function | yes      | iOS Android Web | yes               |

## 6. Known Issues

- [ ] image-picker部分属性未实现 HarmonyOS 化: [issue#14](https://github.com/react-native-oh-library/react-native-image-picker/issues/14)
- [x] 只实现了选择图库的接口属性，相机功能暂未适配: [issue#13](https://github.com/react-native-oh-library/react-native-image-picker/issues/13)

## 7. Others

> [!Note] It is normal for the compressed image size to be larger than the original image when the quality attribute is less than 1. The quality is affected by multiple factors, including the high compression of the original image, the complexity of the image content, metadata, and encoder differences.

> [!Note] When the "quality" attribute is not passed or passed as 1, no compression processing is performed by default. Instead, a copy of the image from the gallery is directly copied to the sandbox path and returned. Currently, for images in the heic and heif formats, after selecting an image in the gallery, the gallery will transcode these two formats of images and save them to a redirected URI before returning them to the user. The current media library's processing strategy maintains a whitelist. Formats not on the whitelist will be transcoded into jpg. Due to the high compression ratio of heic and heif, the transcoded images will be larger than the original images, so the images returned to the user will also be larger than the original images, which is a normal phenomenon.
 
> [!Note] The quality attribute currently only supports the five formats: jpg, jpeg, webp, heic, and heif.

## 8. License

This project is licensed under [The MIT License (MIT)](https://github.com/react-native-image-picker/react-native-image-picker/blob/main/LICENSE.md).
