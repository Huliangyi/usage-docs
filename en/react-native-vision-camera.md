> 文档模板：v0.4.1

# <center>react-native-vision-camera</center>

This project is based on [react-native-vision-camera](https://github.com/mrousavy/react-native-vision-camera) develop。

| Name | Version | Release Information | Supported RN Version | Supported Autolink | Compile API Version | Community Baseline Version | npm Address     |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-vision-camera | 4.6.1 | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-vision-camera/releases)   | 0.61.*       | No | API12+ | 4.7.0  | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-vision-camera) |

## Introduction

react-native-vision-camera is used to open the camera and take photos/record videos.

## Installation and Usage

Go to the project directory and execute the following instruction:

**npm**

```bash
npm install @react-native-ohos/react-native-vision-camera
```

**yarn**

```bash
yarn add @react-native-ohos/react-native-vision-camera
```

## Link

|   Version                      | Supported Autolink	 | Supported RN Version |
|--------------------------------------|-----------------|------------|
| ~ 4.6.1                              |  No              |  0.61     |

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
    "@react-native-ohos/react-native-vision-camera": "file:../../node_modules/@react-native-ohos/react-native-vision-camera/harmony/vision_camera.har",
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

### 3. Configuring CMakeLists and Introducing VisionCameraPackage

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
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-vision-camera/src/main/cpp" ./vision-camera)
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
+ target_link_libraries(rnoh_app PUBLIC rnoh_vision_camera)
# RNOH_END: manual_package_linking_2
```

Open `entry/src/main/cpp/PackageProvider.cpp` and add the following code:

```diff
#include "RNOH/PackageProvider.h"
#include "SamplePackage.h"
+ #include "VisionCameraPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
      std::make_shared<SamplePackage>(ctx),
+     std::make_shared<VisionCameraPackage>(ctx),
    };
}
```
### 4. Introduce VisionCameraView on the ArkTs side

Open the `entry/src/main/ets/RNPackagesFactory.ts` file and add the following code:

```diff
  ...
+ import { VisionCameraModulePackage } from "@react-native-ohos/react-native-vision-camera/ts";

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
+    new VisionCameraModulePackage(ctx),
  ];
}
```

### 5. Introducing VisionCameraView Component to ArkTS

Find `function buildCustomRNComponent()`, which is usually located in `entry/src/main/ets/pages/index.ets` or `entry/src/main/ets/rn/LoadBundle.ets`, and add the following code:

```diff
  ...
+ import { VisionCameraView } from "@react-native-ohos/react-native-vision-camera";


@Builder
export function buildCustomRNComponent(ctx: ComponentBuilderContext) {
  ...
+ if (ctx.componentName === VisionCameraView.NAME) {
+   VisionCameraView({
+     ctx: ctx.rnComponentContext,
+     tag: ctx.tag,
+   })
+ }
...
}
...
```
In `entry/src/main/ets/pages/index. ets`, if there is an `arkTsWidgetNames` array in the current file (which will be added in later versions), it is necessary to append `VisionCameraView` to it NAME`;

```ts
  ...
 const arkTsComponentNames: Array<string> = [..., VisionCameraView.NAME]; 
  ...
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

Among the following permissions, there is the system_basic permission, while the default application permission is normal. Only normal level permissions can be used, so you may encounter an error 9568289 when installing the hap package. Please refer to the [document](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides-V5/bm-tool-V5#ZH-CN_TOPIC_0000001884757326__%E5%AE%89%E8%A3%85hap%E6%97%B6%E6%8F%90%E7%A4%BAcode9568289-error-install-failed-due-to-grant-request-permissions-failed) to modify the application level to system_basic.

####  Include applicable permissions in the module.json5 file within the entry directory.

Open `entry/src/main/module.json5` and add the following code:

```diff
...
"requestPermissions": [
+  {
+    "name": "ohos.permission.CAMERA",
+    "reason": "$string:camera_reason",
+    "usedScene": {
+      "abilities": [
+        "EntryAbility"
+      ],
+      "when":"inuse"
+    }
+  },
+  {
+    "name": "ohos.permission.MICROPHONE",
+    "reason": "$string:microphone_reason",
+    "usedScene": {
+      "abilities": [
+        "EntryAbility"
+      ],
+      "when":"inuse"
+    }
+  },
+  {
+    "name": "ohos.permission.APPROXIMATELY_LOCATION",
+    "reason": "$string:location_reason",
+    "usedScene": {
+      "abilities": [
+        "EntryAbility"
+      ],
+      "when":"inuse"
+    }
+  },
+  {
+     "name" : "ohos.permission.ACCELEROMETER",
+  },
+  {
+     "name" : "ohos.permission.GYROSCOPE",
+     "reason": "$string:sensor_reason",
+     "usedScene": {
+     "abilities": [
+         "EntryAbility"
+       ],
+       "when":"inuse"
+     }
+ }
]
```

#### Apply the reasons for applicable permission in the entry directory.

Open `entry/src/main/resources/base/element/string.json` and add the following code:

```diff
...
{
  "string": [
+    {
+      "name": "camera_reason",
+      "value": "use camera"
+    },
+    {
+      "name": "location_reason",
+      "value": "Get current location"
+    },
+    {
+      "name": "microphone_reason",
+      "value": "Use microphone"
+    },
+    {
+      "name": "sensor_reason",
+      "value": "Use sensor"
+    },
  ]
}
```

## Usage example

The following code shows the basic use scenario of the repository:

> [!WARNING] The name of the imported repository remains unchanged.

```javascript
import { Button, Text, View } from 'react-native';
import React, { useRef } from 'react';
import { Camera, useCameraDevice, useCameraFormat, useCameraPermission } from 'react-native-vision-camera';

export default function VisionCameraDemo() {
  const device = useCameraDevice('back');
  const format = useCameraFormat(device, [
    { videoResolution: { width: 3048, height: 2160 } },
    { fps: 60 },
  ]);
  const { hasPermission, requestPermission } = useCameraPermission();
  const camera = useRef<Camera>(null);

  if (!device) {
    return <Text>No Devices</Text>;
  }

  if (!hasPermission) {
    requestPermission();
  }

  const onTakePhoto = async () => {
    const photoFile = await camera.current?.takePhoto();
    console.log("takePhoto photoFile:" + photoFile);
  };

  return (
    <View style={{ flex: 1 }}>
      <Camera
        style={{ flex: 1 }}
        ref={camera}
        device={device}
        format={format}
        isActive={true}
        preview={true}
        photo={true}
      />
      <View style={{ width: '100%', position: 'absolute', bottom: 0, left: 0, zIndex: 999 }}>
        <Button title="拍照" onPress={onTakePhoto}></Button>
      </View>
    </View>
  );
}
```

## Instructions for Use
**Open the camera and take photos**
```javascript
  <Camera
    style={{ flex: 1 }}
    ref={camera}
    device={device}
    format={format}
    isActive={true}
    preview={true}
    photo={true}
  />
```

## Interface Description

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

### static API
| Name | Params | Return | Required | Platform | HarmonyOS Support | Description  |
|--------|-----|-------|-------|--------|-----|-----------------|
| takePhoto |viewRef,optionsJson| PhotoFile | no | All | yes | Take a single photo and write it's content to a temporary file. |
| focus |viewRef, pointJson| void | no | All | yes | Focus the camera to a specific point in the coordinate system. |
| startRecording |viewRef,optionsJson| void | no | All | yes | Start a new video recording. |
| stopRecording |viewRef| void | no | All | yes | Stop the current video recording. |
| pauseRecording |viewRef| void | no | All | yes | Pauses the current video recording. |
| resumeRecording |viewRef| void | no | All | yes | Resumes a currently paused video recording. |
| getAvailableCameraDevices |viewRef| any | no | All | yes | Get a list of all available camera devices on the current phone. |
| getCameraPermissionStatus |viewRef| any | no | All | yes | Gets the current Camera Permission Status. |
| requestCameraPermission |viewRef| any | no | All | yes | Shows a "request permission" alert to the user, and resolves with the new camera permission status. |
| getMicrophonePermissionStatus |viewRef| any | no | All | yes | Gets the current Microphone-Recording Permission Status. |
| requestMicrophonePermission |viewRef| any | no | All | yes | Shows a "request permission" alert to the user, and resolves with the new microphone permission status. |
| getLocationPermissionStatus |viewRef| any | no | All | yes | Gets the current Location Permission Status. |
| requestLocationPermission |viewRef| any | no | All | yes | Shows a "request permission" alert to the user, and resolves with the new location permission status. |
| takeSnapshot |viewRef| any | no | Android/iOS | no | Captures a snapshot of the Camera view and write it's content to a temporary file. |
| cancelRecording |viewRef| void | no | Android/iOS | no | Cancel the current video recording. The temporary video file will be deleted, |
| addCameraDevicesChangedListener |viewRef| any | no | Android/iOS | no | Adds a listener that gets called everytime the Camera Devices change |

## API

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

| Name | Type | Required | Platform | HarmonyOS Support | Description |
| ----------------------- | ---- | -------- | -------- | ----------------- | ------------------------------------------------------------ |
| useCameraDevice | hook | no | All | yes | Get the best matching Camera device that best satisfies your requirements using a sorting filter. |
| useCameraDevices | hook | no | All | yes | Get all available Camera Devices this phone has. |
| useCameraFormat | hook | no | All | yes | Get the best matching Camera format for the given device that satisfies your requirements using a sorting filter. By default, formats are sorted by highest to lowest resolution. |
| useCameraPermission | hook | no | All | yes | Returns whether the user has granted permission to use the Camera, or not. |
| useMicrophonePermission | hook | no | All | yes | Returns whether the user has granted permission to use the Microphone, or not. |
| useLocationPermission | hook | no | All | yes | Returns whether the user has granted permission to use the Location, or not. |
| useCodeScanner | hook | no | All | yes | create a `CodeScanner` instance and pass it to the `<Camera>` |
| useFrameProcessor | hook | no | All | no | Returns a memoized Frame Processor function wich you can pass to the `<Camera>`. |

## Properties

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

| Name | Type | Required | Platform | HarmonyOS Support | Description |
| ---------------------------------- | -------- | -------- | ----------------- | ------ | ---------- |
| isActive | boolean | yes | All | yes | Whether the Camera should actively stream video frames, or not |
| device | object | yes | All | yes | The Camera Device to use |
| preview | boolean | no | All | yes | Enables **preview** streaming |
| photo | boolean | no | All | yes | Enables **photo capture** with the `takePhoto` function |
| video | boolean | no | All | yes | Enables **video capture** with the `startRecording` function |
| audio | boolean | no | All | yes | Enables **audio capture** for video recordings |
| enableLocation | boolean | no | All | yes | Enables location streaming to add GPS EXIF tags to captured photos and videos |
| torch | string | no | All | yes | Set the current torch mode |
| zoom | number | no | All | yes | Specifies the zoom factor of the current camera, in "factor"/scale |
| enableZoomGesture | boolean | no | All | yes | Enables or disables the native pinch to zoom gesture |
| exposure | number | no | All | yes | Specifies the Exposure bias of the current camera. A lower value means darker images, a higher value means brighter images |
| format | object | no | All | yes | Selects a given format. By default, the best matching format is chosen |
| resizeMode | string | no | All | yes | Specifies the Preview's resize mode |
| androidPreviewViewType | string | no | Android | no | Specifies the implementation mode for the Preview View on Android |
| fps | number | no | All | yes | Specify the frames per second this camera should stream frames at. |
| videoHdr | boolean | no | All | yes | Enables or disables HDR Video Streaming for Preview, Video and Frame Processor via a 10-bit wide-color pixel format |
| photoHdr | boolean | no | Android/iOS | no | Enables or disables HDR Photo Capture via a double capture routine that combines low- and high exposure photos |
| photoQualityBalance | string | no | All | yes | Configures the photo pipeline for a specific quality balance prioritization. |
| enableBufferCompression | boolean | no | Android/iOS | no | Enables or disables lossy buffer compression for the video stream |
| lowLightBoost | boolean | no | Android/iOS | no | Enables or disables low-light boost on this camera device. |
| videoStabilizationMode | string | no | All | yes | Specifies the video stabilization mode to use. |
| enableDepthData | boolean | no | Android/iOS | no | Enables or disables depth data delivery for photo capture. |
| enablePortraitEffectsMatteDelivery | boolean | no | Android/iOS | no | A boolean specifying whether the photo render pipeline is prepared for portrait effects matte delivery. |
| enableFpsGraph | boolean | no | Android/iOS | no | If `true`, show a debug view to display the FPS of the Video Pipeline |
| onError | function | no | All | yes | Called when any kind of runtime error occured. |
| onInitialized | function | no | All | yes | Called when the camera session was successfully initialized. This will get called everytime a new device is set. |
| onStarted | function | no | All | yes | Called when the camera started the session (`isActive={true}`) |
| onStopped | function | no | All | yes | Called when the camera stopped the session (`isActive={false}`) |
| onShutter | function | no | All | yes | Called just before a photo or snapshot is captured. |
| codeScanner | object | no | All | yes | A CodeScanner that can detect QR-Codes or Barcodes using platform-native APIs |
| videoAspectRatio | number | no | no | yes | Set the aspect ratio of recorded videos to adapt to various device scenarios(16/9、1:1) |
| photoAspectRatio | number | no | no | yes | Set aspect ratio for taking photos to adapt to various device scenarios(4/3、1:1) |
| isMirrored | boolean | no | Android/iOS | yes | Set camera mirroring |

## Known Issues

- [ ] HDR photography not supported [issue#1](https://github.com/react-native-oh-library/react-native-vision-camera/issues/1) 
- [ ] Lossy buffer compression not supported [issue#2](https://github.com/react-native-oh-library/react-native-vision-camera/issues/2) 
- [ ] Night mode not available [issue#3](https://github.com/react-native-oh-library/react-native-vision-camera/issues/3) 
- [ ] Depth data capabilities not implemented [issue#4](https://github.com/react-native-oh-library/react-native-vision-camera/issues/4) 
- [ ] Third-party library skia is not HarmonyOS-compatible [issue#5](https://github.com/react-native-oh-library/react-native-vision-camera/issues/5) 
- [ ] Content distortion correction not supported [issue#6](https://github.com/react-native-oh-library/react-native-vision-camera/issues/6) 
- [ ] Red-eye removal not supported [issue#7](https://github.com/react-native-oh-library/react-native-vision-camera/issues/7) 
- [ ] Shutter sound cannot be independently controlled [issue#8](https://github.com/react-native-oh-library/react-native-vision-camera/issues/8) 
- [ ] Querying sensor rotation angle not supported [issue#9](https://github.com/react-native-oh-library/react-native-vision-camera/issues/9) 
- [ ] Querying hardware level not supported [issue#10](https://github.com/react-native-oh-library/react-native-vision-camera/issues/10) 
- [ ] Querying the minimum distance for proper device focusing not supported [issue#11](https://github.com/react-native-oh-library/react-native-vision-camera/issues/11) 
- [ ] Querying device name not supported [issue#12](https://github.com/react-native-oh-library/react-native-vision-camera/issues/12) 
- [ ] Queried CameraType always shows as unspecified camera type [issue#13](https://github.com/react-native-oh-library/react-native-vision-camera/issues/13) 
- [ ] Querying sensor rotation angle not supported (Duplicate) [issue#14](https://github.com/react-native-oh-library/react-native-vision-camera/issues/14) 
- [ ] Querying support for low-light enhancement not supported [issue#15](https://github.com/react-native-oh-library/react-native-vision-camera/issues/15) 
- [ ] Camera on HarmonyOS side cannot obtain video field of view [issue#16](https://github.com/react-native-oh-library/react-native-vision-camera/issues/16) 
- [ ] Querying maxISO and minISO not supported [issue#17](https://github.com/react-native-oh-library/react-native-vision-camera/issues/17) 
- [ ] Saving snapshots not supported [issue#18](https://github.com/react-native-oh-library/react-native-vision-camera/issues/18) 
- [ ] Temporary files cannot be deleted when video recording is canceled [issue#19](https://github.com/react-native-oh-library/react-native-vision-camera/issues/19) 
- [ ] Camera device changes cannot be monitored [issue#20](https://github.com/react-native-oh-library/react-native-vision-camera/issues/20) 

## Other
  
## Directory Structure
````
/rntpc_react-native-vision-camera  # Project root directory
├── harmony                   # HarmonyOS adaptation code
│    └─ vision_camera.har          # Har
│    └─ vision_camera              # HarmonyOS Adaptation Core Code
│          └─ index.ets            # entry file   
│          └─ src/main/ets/turbomodule
│              └─ VisionCameraModule.ts  # Main Function Implementation   
├── src                  
│    └─ NativeVisionCameraModule.ts  # entry file       
│    └─ NativeVisionCameraView.ts    # entry file       
├── README.md      # Chinese installation and usage instructions
├── README_en.md   # English installation and usage instructions                    
````
  
## Contribution code

Any issues found during use can be submitted as an [Issue](https://gitcode.com/openharmony-sig/rntpc_react-native-vision-camera/issues), and of course, [PR](https://gitcode.com/openharmony-sig/rntpc_react-native-vision-camera/pulls) submissions are also welcome.
  
## License

This project is licensed under [The MIT License (MIT)](https://github.com/mrousavy/react-native-vision-camera/blob/main/LICENSE) ，Please enjoy and participate freely in open source.
