> Template version: v0.2.2

<p align="center">
  <h1 align="center"> <code>react-native-camera-kit</code> </h1>
</p>
<p align="center">
    <a href="https://github.com/teslamotors/react-native-camera-kit">
        <img src="https://img.shields.io/badge/platforms-android%20|%20ios%20|%20harmony%20-lightgrey.svg" alt="Supported platforms" />
    </a>
    <a href="https://github.com/teslamotors/react-native-camera-kit/blob/master/LICENSE">
        <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License" />
    </a>
</p>


> [!TIP] [GitHub Repository](https://github.com/react-native-oh-library/react-native-camera-kit)

## Installation and Usage

Please check the Releases page of the third-party library for compatible version information:

| Third-party Library Version | Release Information                                                     | Supported RN Version |
| ---------- | ------------------------------------------------------------ | ---------- |
| 14.0.1     | [@react-native-oh-tpl/react-native-camera-kit Releases](https://github.com/react-native-oh-library/react-native-camera-kit/releases) | 0.72       |
| 15.1.1     | [@react-native-ohos/react-native-camera-kit Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-camera-kit/releases)      | 0.77       |

For older versions not published to npm, please refer to the [Installation Guide](/en/tgz-usage.md) for installing tgz packages.

Navigate to your project directory and enter the following commands:

<!-- tabs:start -->

####  npm

```bash
# 0.72
npm install @react-native-oh-tpl/react-native-camera-kit

# 0.77
npm install @react-native-ohos/react-native-camera-kit
```

#### yarn

```bash
# 0.72
yarn add @react-native-oh-tpl/react-native-camera-kit

# 0.77
yarn add @react-native-ohos/react-native-camera-kit
```

<!-- tabs:end -->

The following code demonstrates basic usage scenarios of this library:

> [!WARNING] The import library name remains unchanged when using.
### camera example
``` js
import React, {useRef, useState} from 'react';
import {Text, StyleSheet, View, Button} from 'react-native';
import {CameraApi, CameraType,Camera} from 'react-native-camera-kit';

export const CameraDemo: React.FC = (): JSX.Element => {
  const nativeRef = useRef<CameraApi>(null);
  const [zoom, setZoom] = useState<number>(0);
  const [errorStr, setErrorStr] = useState<string>('');
  const [photo, setPhoto] = useState<string>('');

  const onError = (e: any) => {
    setErrorStr(e.nativeEvent.errorMessage);
  };

  const onZoom = (e: any) => {
    setZoom(e.nativeEvent.zoom);
  };

  const onPhoto = async () => {
    const result = await nativeRef.current?.capture();
    result && setPhoto(JSON.stringify(result));
  };

  return (
    <>
      <View>
        <Camera
          style={{width: '100%', height: 500}}
          ref={nativeRef}
          maxZoom={10}
          cameraType={CameraType.Back}
          flashMode={0}
          onError={onError}
          onZoom={onZoom}
        />
      </View>
      <View>
        <Button title="Take Photo" onPress={onPhoto} />
        <Text style={styles.text}>zoom:{zoom}</Text>
        <Text style={styles.text}>error:{errorStr}</Text>
        <Text style={styles.text}>photo:{photo}</Text>
      </View>
    </>
  );
};

const styles = StyleSheet.create({
  text: {
    fontSize: 20,
    textAlign: 'center',
    color: '#000',
    marginTop: 10,
  },
});

```
### scanCode example
``` js
import React, {useRef, useState} from 'react';
import {Text, StyleSheet, View} from 'react-native';
import {CameraApi, CameraType,Camera} from 'react-native-camera-kit';

export const ScanCodeDemo: React.FC = (): JSX.Element => {
  const nativeRef = useRef<CameraApi>(null);
  const [zoomStr, setZoomStr] = useState<number>(0);
  const [errorStr, setErrorStr] = useState<string>('');
  const [codeResult, setCodeResult] = useState<string>('');

  const onError = (e: any) => {
    setErrorStr(e.nativeEvent.errorMessage);
  };

  const onZoom = (e: any) => {
    setZoomStr(e.nativeEvent.zoom);
  };

  const onReadCode = (e: any) => {
    setCodeResult(JSON.stringify(e));
  };

  return (
    <>
      <View>
        <Camera
          style={{width: 300, height: 400}}
          ref={nativeRef}
          maxZoom={50}
          cameraType={CameraType.Back}
          onError={onError}
          onZoom={onZoom}
          scanBarcode
          onReadCode={onReadCode}
          ratioOverlay="4:3"
        />
      </View>
      <View>
        <Text style={styles.text}>zoom:{zoomStr}</Text>
        <Text style={styles.text}>code:{codeResult}</Text>
        <Text style={styles.text}>error:{errorStr}</Text>
      </View>
    </>
  );
};

const styles = StyleSheet.create({
  text: {
    fontSize: 20,
    textAlign: 'center',
    color: '#000',
    marginTop: 10,
  },
});

```

## Using Codegen

> [!TIP] 0.77 does not require Codegen

This library has been adapted for `Codegen`. Before using it, you need to proactively generate the bridge code for the third-party library. For details, please refer to the [Codegen Usage Documentation](/en/codegen.md).


## Link

Currently, HarmonyOS does not support AutoLink, so the Link step needs to be configured manually.

First, open the HarmonyOS project `harmony` in your project using DevEco Studio

### 1. Add overrides field to `oh-package.json` in the project root directory

```json
{
  ...
  "overrides": {
    "@rnoh/react-native-openharmony" : "./react_native_openharmony"
  }
}
```

### 2. Import native code

There are currently two methods:

1. Import through har package (this method will be deprecated after IDE improves related functions, currently preferred);
2. Directly link to the source code.

Method 1: Import through har package (recommended)

> [!TIP] The har package is located in the `harmony` folder of the third-party library installation path.

Open `entry/oh-package.json5` and add the following dependencies

- 0.72

```json
"dependencies": {
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony",
    "@react-native-oh-tpl/react-native-camera-kit": "file:../../node_modules/@react-native-oh-tpl/react-native-camera-kit/harmony/camera_kit.har"
  }
```

- 0.77

```json
"dependencies": {
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony",
    "@react-native-ohos/react-native-camera-kit": "file:../../node_modules/@react-native-ohos/react-native-camera-kit/harmony/camera_kit.har"
  }
```

Click the `sync` button in the upper right corner

Or execute in the terminal:

```bash
cd entry
ohpm install
```

Method 2: Directly link to source code

> [!TIP] For directly linking to source code, please refer to [Direct Link Source Code Instructions](/en/link-source-code.md)


### 3. Configure CMakeLists and introduce CameraKitPackage

> [!TIP] If using version 14.0.1, please skip this chapter

Open `entry/src/main/cpp/CMakeLists.txt` and add:

```cmake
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
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-camera-kit/src/main/cpp" ./camera-kit)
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
+ target_link_libraries(rnoh_app PUBLIC rnoh_camera_kit)
# RNOH_END: manual_package_linking_2
```

Open `entry/src/main/cpp/PackageProvider.cpp` and add:

```c++
#include "RNOH/PackageProvider.h"
#include "generated/RNOHGeneratedPackage.h"
#include "SamplePackage.h"
+ #include "CameraKitPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
        std::make_shared<RNOHGeneratedPackage>(ctx),
        std::make_shared<SamplePackage>(ctx),
+       std::make_shared<CameraKitPackage>(ctx)
    };
}
```


### 4. Introduce RTNCameraKitView component on the ArkTs side

Find `function buildCustomRNComponent()`, usually located in `entry/src/main/ets/pages/index.ets` or `entry/src/main/ets/rn/LoadBundle.ets`, add:

```diff
  ...
// 0.72
+ import { RTNCameraKitView } from "@react-native-oh-tpl/react-native-camera-kit";

// 0.77
+ import { RTNCameraKitView } from "@react-native-ohos/react-native-camera-kit";

@Builder
export function buildCustomRNComponent(ctx: ComponentBuilderContext) {
  ...
+ if (ctx.componentName === RTNCameraKitView.NAME) {
+   RTNCameraKitView({
+     ctx: ctx.rnComponentContext,
+     tag: ctx.tag,
+   })
+ }
...
}
...
```
In `entry/src/main/ets/pages/index.ets`, if there is an `arkTsComponentNames` array (new content in later versions) in the current file, you need to append: `RTNCameraKitView.NAME`;

```ts
  ...
 const arkTsComponentNames: Array<string> = [..., RTNCameraKitView.NAME]; 
  ...
```

### 5. Introduce RTNCameraKitPackage on the ArkTs side

Open `entry/src/main/ets/RNPackagesFactory.ts` and add:

```diff
  ...
// 0.72
+ import { RTNCameraKitPackage } from "@react-native-oh-tpl/react-native-camera-kit/ts";

// 0.77
+ import { RTNCameraKitPackage } from "@react-native-ohos/react-native-camera-kit/ts";

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
    new SamplePackage(ctx),
+   new RTNCameraKitPackage(ctx),
  ];
}
```

### 5. Run

Click the `sync` button in the upper right corner

Or execute in the terminal:

```bash
cd entry
ohpm install
```

Then compile and run.

## Constraints and Limitations

### Compatibility

To use this library, you need to use the correct React-Native and RNOH versions. Additionally, you need to use compatible DevEco Studio and phone ROM versions.

Please check the corresponding Releases page of the third-party library for Release compatibility information:

| Third-party Library Version | Release Information                                                     | Supported RN Version |
| ---------- | ------------------------------------------------------------ | ---------- |
| 14.0.1     | [@react-native-oh-tpl/react-native-camera-kit Releases](https://github.com/react-native-oh-library/react-native-camera-kit/releases) | 0.72       |
| 15.1.1     | [@react-native-ohos/react-native-camera-kit Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-camera-kit/releases)      | 0.77       |

### Permission Requirements

The following permissions include `system_basic` permission, while the default application permission is `normal`, which can only use `normal` level permissions. Therefore, you may encounter error **9568289** when installing the hap package. Please refer to the [documentation](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides-V5/bm-tool-V5#ZH-CN_TOPIC_0000001884757326__%E5%AE%89%E8%A3%85hap%E6%97%B6%E6%8F%90%E7%A4%BAcode9568289-error-install-failed-due-to-grant-request-permissions-failed) to modify the application level to `system_basic`

#### Add permissions to module.json5 in the entry directory

Open `entry/src/main/module.json5` and add:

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
+  }
]
```

#### Add reasons for requesting the above permissions in the entry directory

Open `entry/src/main/resources/base/element/string.json` and add:

```diff
...
{
  "string": [
+    {
+      "name": "camera_reason",
+      "value": "Using camera"
+    },
+    {
+      "name": "location_reason",
+      "value": "Getting current location"
+    },
+    {
+      "name": "microphone_reason",
+      "value": "Using microphone"
+    },
  ]
}
```

## Props

> [!TIP] The 'Platform' list shows the platforms supported by this attribute on the original third-party library.

> [!TIP] The column 'HarmonyOS Support' marked as' yes' indicates that the HarmonyOS platform supports this attribute; No means not supported; Partially indicates partial support. The usage method is consistent across platforms, and the effect is comparable to that of iOS or Android.

**Camera Props**: Camera components

| Name                         | Description                                                  | Type                  | Required | Platform | HarmonyOS Support |
| ---------------------------- | ------------------------------------------------------------ | --------------------- | -------- | -------- | ----------------- |
| ref                          | Reference on the camera view                                 | Ref                   | no       | All      | yes               |
| style                        | Style to apply on the camera view                            | StyleProp\<ViewStyle> | no       | All      | yes               |
| flashMode                    | Camera flash mode. Default: FlashMode.FLASH_MODE_CLOSE                           | FlashMode.FLASH_MODE_CLOSE / FlashMode.FLASH_MODE_OPEN / FlashMode.FLASH_MODE_AUTO / FlashMode.FLASH_MODE_ALWAYS_OPEN  | no       | All      | yes               |
| focusMode                    | Camera focus mode. Default: FOCUS_MODE_AUT                               | FOCUS_MODE_CONTINUOUS_AUTO / FOCUS_MODE_AUTO / FOCUS_MODE_LOCKED / FocusMode.FOCUS_MODE_MANUAL     | no       | All      | yes               |
| zoomMode                     | Enable the pinch to zoom gesture. Default: on                | 'on' / 'off'          | no       | All      | yes               |
| zoom                         | Control the zoom. Default: 1.0                               | Number                | no       | All      | yes               |
| maxZoom                      | Maximum zoom allowed (but not beyond what camera allows). Default: undefined (camera default max) | Number                | no       | All      | yes               |
| onZoom                       | Callback when user makes a pinch gesture, regardless of what the zoom prop was set to. Returned event contains zoom. Ex: onZoom={(e) => console.log(e.nativeEvent.zoom)}. | Function              | no       | All      | yes               |
| torchMode                    | Toggle flash light when camera is active. Default: off       | 'on'`/`'off'          | no       | All      | yes               |
| cameraType                   | Choose what camera to use. Default: `CameraType.             | 'front'/'back'        | no       | All      | yes               |
| onOrientationChange          | Callback when physical device orientation changes. Returned event contains orientation. Ex: onOrientationChange={(event) => console.log(event.nativeEvent.orientation)}. Use import { Orientation } from 'react-native-camera-kit'; if (event.nativeEvent.orientation === Orientation.PORTRAIT) { ... } to understand the new value | Function              | no       | iOS      | yes               |
| onError                      | Android only. Callback when camera fails to initialize. Ex: onError={(e) => console.log(e.nativeEvent.errorMessage)}. | Function              | no       | Android  | yes               |
| shutterPhotoSound            | Android only. Enable or disable the shutter sound when capturing a photo. Default: `true` | Boolean               | no       | Android  | yes               |
| ratioOverlay                 | Show a guiding overlay in the camera preview for the selected ratio. Does not crop image as of v9.0. Example: '16:9' | String                | no       | iOS      | yes               |
| ratioOverlayColor            | Any color with alpha. Default: '#ffffff77'                   | String                | no       | All      | yes               |
| resetFocusTimeout            | Dismiss tap to focus after this many milliseconds. Default 0 (disabled). Example: 5000 is 5 seconds. | Number                | no       | All      | yes               |
| resetFocusWhenMotionDetected | Dismiss tap to focus when focus area content changes. Native iOS feature, see documentation: https://developer.apple.com/documentation/avfoundation/avcapturedevice/1624644-subjectareachangemonitoringenabl?language=objc). Default true. | Boolean               | no       | iOS      | no                |
| resizeMode                   | Determines the scaling and cropping behavior of content within the view. cover (resizeAspectFill on iOS) scales the content to fill the view completely, potentially cropping content if its aspect ratio differs from the view. contain (resizeAspect on iOS) scales the content to fit within the view's bounds without cropping, ensuring all content is visible but may introduce letterboxing. Default behavior depends on the specific use case. | 'cover' / 'contain'   | no       | iOS      | no                |
| onCaptureButtonPressIn       | Callback when iPhone capture button is pressed in. Ex: onCaptureButtonPressIn={() => console.log("volume button pressed in")} | Function              | no       | iOS      | yes               |
| onCaptureButtonPressOut      | Callback when iPhone capture button is released. Ex: onCaptureButtonPressOut={() => console.log("volume button released")} | Function              | no       | iOS      | no                |

**ScanCode**：Scan code component
 
| Name                | Description                                                  | Type                  | Required | Platform | HarmonyOS Support |
| ------------------- | ------------------------------------------------------------ | --------------------- | -------- | -------- | ----------------- |
| ref                 | Reference on the camera view                                 | Ref                   | no       | All      | yes               |
| style               | Style to apply on the camera view                            | StyleProp\<ViewStyle> | no       | All      | yes               |
| flashMode           | Get secret value                                             | FlashMode.FLASH_MODE_CLOSE / FlashMode.FLASH_MODE_ALWAYS_OPEN | no       | All      | yes               |
| zoomMode            | Enable the pinch to zoom gesture. Default: on                | 'on'`/`'off'          | no       | All      | yes               |
| zoom                | Control the zoom. Default: 1.0                               | Number                | no       | All      | yes               |
| maxZoom             | Maximum zoom allowed (but not beyond what camera allows). Default: undefined (camera default max) | Number                | no       | All      | yes               |
| onZoom              | Callback when user makes a pinch gesture, regardless of what the zoom prop was set to. Returned event contains zoom. Ex: onZoom={(e) => console.log(e.nativeEvent.zoom)}. | Function              | no       | All      | yes               |
| torchMode           | Toggle flash light when camera is active. Default: off       | 'on'`/`'off'          | no       | All      | yes               |
| cameraType          | Choose what camera to use. Default: `CameraType.             | 'front'/'back'        | no       | All      | no                |
| onOrientationChange | Callback when physical device orientation changes. Returned event contains orientation. Ex: onOrientationChange={(event) => console.log(event.nativeEvent.orientation)}. Use import { Orientation } from 'react-native-camera-kit'; if (event.nativeEvent.orientation === Orientation.PORTRAIT) { ... } to understand the new value | Function              | no       | iOS      | no                |
| onError             | Android only. Callback when camera fails to initialize. Ex: onError={(e) => console.log(e.nativeEvent.errorMessage)}. | Function              | no       | Android  | yes               |
| resetFocusTimeout   | Dismiss tap to focus after this many milliseconds. Default 0 (disabled). Example: 5000 is 5 seconds. | Number                | no       | All      | yes               |
| scanThrottleDelay   | Duration between scan detection in milliseconds. Default 2000 (2s) | Number                | no       | All      | yes               |
| scanBarcode         | Enable barcode scanner. Default: `false`                     | boolean               | no       | All      | yes               |
| showFrame           | Show frame in barcode scanner. Default: `false`              | boolean               | no       | All      | yes               |
| laserColor          | Color of barcode scanner laser visualization. Default: `red` | string                | no       | All      | yes               |
| frameColor          | Color of barcode scanner frame visualization. Default: `yellow` | string                | no       | All      | yes               |
| onReadCode          | Callback when scanner successfully reads barcode. Returned event contains `codeStringValue`. Default: `null`. Ex: `onReadCode={(event) => console.log(event.nativeEvent.codeStringValue)} | Function              | no       | All      | yes               |
| barcodeFrameSize<sup>15.1.1+</sup>    | Frame size of barcode scanner. Default: `{ width: 300, height: 150 }` | object                | no       | All      | yes               |

## Static Methods
| Name                                 | Description                                                  | Type                 | Required | Platform | HarmonyOS Support |
| ------------------------------------ | ------------------------------------------------------------ | -------------------- | -------- | -------- | ----------------- |
| capture                              | Capture image as JPEG.                                       | Promise<CaptureData> | No       | All      | Yes               |
| requestDeviceCameraAuthorization     | `AVAuthorizationStatusAuthorized` returns `true` otherwise, returns `false` | Promise<boolean>     | No       | All      | Yes               |
| checkDeviceCameraAuthorizationStatus | `AVAuthorizationStatusAuthorized` returns `true` otherwise, returns `false` | Promise<boolean>     | All      | Yes      | Yes               |

## outstanding issues

- [ ] Not supporting querying sensor rotation angle [issue#1](https://github.com/react-native-oh-library/react-native-camera-kit/issues/1) 
- [ ] Does not support scanning with a front camera [issue#2](https://github.com/react-native-oh-library/react-native-camera-kit/issues/2) 
- [ ] Cannot set both flashMode and torchMode properties simultaneously [issue#3](https://github.com/react-native-oh-library/react-native-camera-kit/issues/3)
- [ ] The onCaptureButtons PressOut property is currently not supported [issue#4](https://github.com/react-native-oh-library/react-native-camera-kit/issues/4)
- [ ] The resetFocusWhenMotionDetected property is currently not supported [issue#5](https://github.com/react-native-oh-library/react-native-camera-kit/issues/5)
- [ ] The resizeMode property is currently not supported [issue#6](https://github.com/react-native-oh-library/react-native-camera-kit/issues/6)

## Other

## Open Source Protocol

This project is based on [The MIT License (MIT)]（ https://github.com/teslamotors/react-native-camera-kit/blob/master/LICENSE ）Please enjoy and participate freely in open source.
