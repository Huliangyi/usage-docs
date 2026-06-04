>  Template version：v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-camera-roll</code> </h1>
</p>

This project is based on [react-native-camera-roll](https://github.com/react-native-cameraroll/react-native-cameraroll).

The repository of this third-party library has been migrated to Gitcode, and it supports direct download from npm. The new package name is: @react-native-ohos/react-native-camera-roll. The version mapping is as follows:

| Third-party Library Name | Third-party Library Version | Release Information     | Supported RN Version | Autolink | Compile API Version     | Community Baseline Version    | npm Address                |
| ------------ | ------------ | ------------------------------ | ------------- |----------|------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-camera-roll | ~ 7.11.0                  | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-cameraroll/releases) | 0.82.* | Yes      | API12+ | 7.10.2  | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/camera-roll) | 
| @react-native-ohos/react-native-camera-roll | ~ 7.10.2                  | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-cameraroll/releases) | 0.77.* | No       | API12+ | 7.10.0 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/camera-roll) | 
| @react-native-ohos/react-native-camera-roll | ~ 7.8.4                   | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-cameraroll/releases) | 0.72.* | Yes      | API12+ | 7.8.3  | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/camera-roll) | 
| @react-native-oh-tpl/react-native-camera-roll | <= 7.8.3-0.1.5@deprecated | [Github Releases(deprecated)](https://github.com/react-native-oh-library/react-native-camera-roll/releases) | 0.72.* | 否        | API12+ | 7.8.3  | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/camera-roll) | 

## 1. Installation and Usage

Go to the project directory and execute the following instruction:

<!-- tabs:start -->

#### **npm**

```bash
npm install @react-native-ohos/camera-roll
```

#### **yarn**

```bash
yarn add @react-native-ohos/camera-roll
```

<!-- tabs:end -->

The following code shows the basic use scenario of the repository:

> [!WARNING] The name of the imported repository remains unchanged.

```js
import { View, Button } from "react-native";
import {
  CameraRoll
} from "@react-native-camera-roll/camera-roll";

export default function App() {
  return (
    <View>
      <Button
        title="savePhotos"
        onPress={() => {
          CameraRoll.saveAsset("https://res.vmallres.com/uomcdn/CN/cms/202408/5442d69d916d4bcf9ee740d595a164fb.jpg").then((res) => {
            console.log('res-----',res);
          });
        }}
      />
    </View>
  );
}
```

## 2. Link
|                         | Is supported autolink | Supported RN Version |
|-------------------------|--------------|------------|
| ~ 7.11.0                  | Yes          |  0.82     |
| ~ 7.10.2                  | No           |  0.77     |
| ~7.8.4                   | Yes          |  0.72     |
| ~7.8.3-0.1.5@deprecated  | No           |  0.72     |

Version >= @react-native-ohos/camera-roll@7.8.4 now supports Autolink without requiring manual configuration, currently only supports 72 frameworks.
Autolink Framework Guide Documentation: https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md
<details>
  <summary>ManualLink: this step is a guide to manually configure native dependencies.</summary>
Open the `harmony` directory of the HarmonyOS project in DevEco Studio.

### 2.1. Adding the overrides Field to oh-package.json5 File in the Root Directory of the Project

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

Method 1 (recommended): Use the HAR file.

> [!TIP] The HAR file is stored in the `harmony` directory in the installation path of the third-party library.

Open `entry/oh-package.json5` file and add the following dependencies:

```json
"dependencies": {
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony",
    "@react-native-ohos/camera-roll": "file:../../node_modules/@react-native-ohos/camera-roll/harmony/camera_roll.har"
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

### 2.3.Configure CMakeLists and import CameraRollPackage

> [!TIP] Only version 0.77 requires configuring CMakeLists and importing CameraRollPackage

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

+ add_subdirectory("${OH_MODULES}/@react-native-ohos/camera-roll/src/main/cpp" ./camera-roll)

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
+ target_link_libraries(rnoh_app PUBLIC rnoh_camera_roll)
# RNOH_END: manual_package_linking_2
```

Open `entry/src/main/cpp/PackageProvider.cpp` and add the following code:

```diff
#include "RNOH/PackageProvider.h"
#include "SamplePackage.h"
+ #include "CameraRollPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
      std::make_shared<SamplePackage>(ctx),
+     std::make_shared<CameraRollPackage>(ctx)
    };
}
```

### 2.4.Introducing CameraRollPackage to ArkTS

Open the `entry/src/main/ets/RNPackagesFactory.ts` file and add the following code:

```diff
  ...
+ import { CameraRollPackage } from '@react-native-ohos/camera-roll/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
    new SamplePackage(ctx),
+   new CameraRollPackage(ctx),
  ];
}
```
</details>

### 2.5.Running

Click the `sync` button in the upper right corner.

Alternatively, run the following instruction on the terminal:

```bash
cd entry
ohpm install
```

Then build and run the code.

## 3. Constraints

### 3.2. Compatibility

Verified in the following version:
1. RNOH：0.72.20; SDK：HarmonyOS NEXT Developer Beta1; IDE：DevEco Studio 5.0.3.200; ROM：3.0.0.18;
2. RNOH：0.77.18; SDK：HarmonyOS 6.0.0 Release SDK；IDE：DevEco Studio  6.0.0.868; ROM：6.0.0.112;
3. RNOH: 0.82.1; SDK: HarmonyOS 6.0.1 Release SDK; IDE: DevEco Studio 6.0.1 Release; ROM:6.0.0.120 SP7;

### 3.2. API requirements

> [!TIP] All versions of the current third-party libraries have implemented version isolation, supporting compilation in `API12+` projects and execution on `API12+` ROMs.

> [!TIP] The following features depend on specific API versions. Compiling the project with an API version lower than specified or running the ROM with an API version lower than specified may result in limited functionality.

1. RNOH versions 0.72/7.8.5, 0.77/7.10.2,  0.82/7.11.0 use  `[showSingleAssetCreationDialogEx](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-photoaccesshelper-photoaccesshelper#showsingleassetcreationdialogex23)` previews images, resolving the issue of incomplete image display when using `showAssetsCreationDialog`.
   This API requires compilation in a project that supports `API12+` and must run on a ROM that supports `API23+` to take effect.

## 4. Static Methods

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

> [!TIP] HarmonyOS Official explanation of restricted permission：https://developer.huawei.com/consumer/cn/doc/harmonyos-guides-V5/restricted-permissions-V5#section397164718158 

**CameraRoll**

| Name | Description         | Type | Required | Platform | HarmonyOS Support | Remarks |
| ---- |---------------------| ---- | -------- | -------- | ------------------ | ---- |
| save | save image/video    | function | no | iOS/Android | partially | This method has been deprecated due to an upgrade of the original library version; the 'saveAsset' interface can be used instead.<br />Image support format: png/jpg/jpeg/heif/bmp/gif/webp/svg/heic<br />Video support formats：mp4/mov |
| saveAsset | image/video         | function | no | iOS/Android | partially | Image support format: png/jpg/jpeg/heif/bmp/gif/webp/svg/heic<br />Video support formats：mp4/mov |
| saveToCameraRoll | image/video         | function | no | iOS/Android | partially | This method is deprecated due to an upgrade to the original library version; calling it will display a warning. The 'saveAsset' interface can be used instead.。<br />Image support format: png/jpg/jpeg/heif/bmp/gif/webp/svg/heic<br />Video support formats：mp4/mov |
| getPhotos | look image/video    | function | no | iOS/Android | no | Due to HarmonyOS security policy requirements, this interface requires the ohos.permission.READ_IMAGEVIDEO and ohos.permission.WRITE_IMAGEVIDEO permissions. Applications must apply for these permissions before they can be used normally.|
| getAlbums | look gallery        | function | no | iOS/Android | no | Due to HarmonyOS security policy requirements, this interface requires the ohos.permission.READ_IMAGEVIDEO and ohos.permission.WRITE_IMAGEVIDEO permissions. Applications must apply for these permissions before they can be used normally.|
| deletePhotos | delete image/video/ | function | no | iOS/Android | no | Due to HarmonyOS security policy requirements, this interface requires the ohos.permission.READ_IMAGEVIDEO and ohos.permission.WRITE_IMAGEVIDEO permissions. Applications must apply for these permissions before they can be used normally.|
| iosGetImageDataById | get image data      | function | no | iOS | no | Due to HarmonyOS security policy requirements, this interface requires the ohos.permission.READ_IMAGEVIDEO and ohos.permission.WRITE_IMAGEVIDEO permissions. Applications must apply for these permissions before they can be used normally.|
| getPhotoThumbnail | get thumb           | function | no | iOS | no | Due to HarmonyOS security policy requirements, this interface requires the ohos.permission.READ_IMAGEVIDEO and ohos.permission.WRITE_IMAGEVIDEO permissions. Applications must apply for these permissions before they can be used normally.|

## 5. APIs

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

| Name                                       | Description                                      | Type     | Required | Platform | HarmonyOS Support | Remarks                                                      |
| :----------------------------------------- |:-------------------------------------------------| -------- | -------- | -------- | ----------------- | ------------------------------------------------------------ |
| `iosReadGalleryPermission`                 | verify permission                                | function | no       | iOS      | no                |                                                              |
| `iosRequestReadWriteGalleryPermission`     | read and write permission request                | function | no       | iOS      | no                |                                                              |
| `iosRequestAddOnlyGalleryPermission`       | add permission request                           | function | no       | iOS      | no                |                                                              |
| `iosRefreshGallerySelection`               | refresh image list                               | function | no       | iOS      | no                |                                                              |
| `harmonyReadGalleryPermission`             | verify permission                                | function | no       | harmony  | no                | Due to HarmonyOS security policy requirements, this interface requires the ohos.permission.READ_IMAGEVIDEO and ohos.permission.WRITE_IMAGEVIDEO permissions. Applications must apply for these permissions before they can be used normally.|
| `harmonyRequestReadWriteGalleryPermission` | read and write permission request                | function | no       | harmony  | no                | Due to HarmonyOS security policy requirements, this interface requires the ohos.permission.READ_IMAGEVIDEO and ohos.permission.WRITE_IMAGEVIDEO permissions. Applications must apply for these permissions before they can be used normally.|
| `harmonyRequestAddOnlyGalleryPermission`   | add permission request                           | function | no       | harmony  | no                | Due to HarmonyOS security policy requirements, this interface requires the ohos.permission.READ_IMAGEVIDEO and ohos.permission.WRITE_IMAGEVIDEO permissions. Applications must apply for these permissions before they can be used normally.|
| `harmonyRefreshGallerySelection`           | refresh image list                               | function | no       | harmony  | no                |                                                              |

## 6. Known Issues

- [ ] deletePhotos NO  HarmonyOS  : [issue#5](https://github.com/react-native-oh-library/react-native-cameraroll/issues/5)
- [ ] harmonyRefreshGallerySelection，HarmonyOS has no interface :[issue#8](https://github.com/react-native-oh-library/react-native-cameraroll/issues/8)
- [ ] some interface Harmony OS Security policy adjustments cannot be used.: [issue#25](https://github.com/react-native-oh-library/react-native-cameraroll/issues/25)
- [ ] saveAsset The interface is not fully supported.: [issue#26](https://github.com/react-native-oh-library/react-native-cameraroll/issues/26)

## 7. Others

- cameraRoll previewing images use the `showAssetsCreationDialog` API , sometimes fail to display fully when the image aspect ratio was too large. This issue has been fixed in API versions 23 and above, which now use `showSingleAssetCreationDialogEx` for image previewing.[issue19](https://gitcode.com/openharmony-sig/rntpc_react-native-cameraroll/issues/19)  [API](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-photoaccesshelper-photoaccesshelper#showsingleassetcreationdialogex23)

## 8. License

This project is licensed under [The MIT License (MIT)](https://github.com/react-native-cameraroll/react-native-cameraroll/blob/master/LICENCE).
