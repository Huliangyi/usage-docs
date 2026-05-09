<p align="center">
  <h1 align="center"> <code>@babylonjs/react-native</code> </h1>
  <h1 align="center"> <code>@babylonjs/react-native-iosandroid</code> </h1>
</p>

本项目基于 [@babylonjs/react-native和@babylonjs/react-native-iosandroid](https://github.com/BabylonJS/BabylonReactNative) 开发。

该第三方库的仓库Github上，且支持直接从 npm 下载，新的包名为：`@react-native-ohos/babylonjs-react-native和@react-native-ohos/babylonjs-react-native-harmony` 版本所属关系如下：
| 三方库名称    | 三方库版本    | 发布信息     | 支持RN版本    | Autolink     | 编译API版本     | 社区基线版本    | npm地址                |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/babylonjs-react-native和@react-native-ohos/babylonjs-react-native-harmony | ~ 1.9.7    | [Github Releases](https://github.com/react-native-oh-library/BabylonReactNative/releases) | 0.82.* | 是 | API12+ | 1.8.6 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/babylonjs-react-native和https://www.npmjs.com/package/@react-native-ohos/babylonjs-react-native-harmony) |
| @react-native-oh-tpl/babylonjs-react-native和@react-native-oh-tpl/babylonjs-react-native-harmony | ~ 1.8.7    | [Github Releases](https://github.com/react-native-oh-library/BabylonReactNative/releases) | 0.72.* | 否 | API12+ | 1.8.6 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/babylonjs-react-native和https://www.npmjs.com/package/@react-native-oh-tpl/babylonjs-react-native-harmony) |

## 1. 安装与使用

进入到工程目录并输入以下命令：

<!-- tabs:start -->

#### **npm**

```bash
npm install @react-native-ohos/babylonjs-react-native
npm install @react-native-ohos/babylonjs-react-native-harmony
```

#### **yarn**

```bash
yarn add @react-native-ohos/babylonjs-react-native
yarn add @react-native-ohos/babylonjs-react-native-harmony
```

#### **如果在DevEco Studio里使用BabylonReactNative**

```bash
在DevEco Studio的终端里执行: git --version，如果查不到git的版本号，依次执行以下步骤:
1.安装git（git已安装，跳过该步骤）
2.在系统环境变量Path里加入git可执行文件路径（Path里已存在git可执行文件路径，跳过该步骤）
3.复位电脑，让环境变量在DevEco Studio里生效
```

<!-- tabs:end -->

下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名不变。

```js
import React, { useState, FunctionComponent, useEffect, useCallback } from 'react';
import { StatusBar, Button, View, Text, ViewProps, Image } from 'react-native';
import { SafeAreaView } from '@react-native-ohos/react-native-safe-area-context';

import { EngineView, useEngine, EngineViewCallbacks } from '@babylonjs/react-native';
 import { Scene, Vector3, ArcRotateCamera, Camera, WebXRSessionManager, SceneLoader, TransformNode, DeviceSourceManager, DeviceType, PointerInput, WebXRTrackingState, IMouseEvent } from '@babylonjs/core';
import '@babylonjs/loaders';
import Slider from '@react-native-community/slider';

const EngineScreen: FunctionComponent<ViewProps> = (props: ViewProps) => {
  const defaultScale = 1;
  const enableSnapshots = false;
  // const enableSnapshots = true;

  const engine = useEngine();
  const [toggleView, setToggleView] = useState(false);
  const [camera, setCamera] = useState<Camera>();
  const [rootNode, setRootNode] = useState<TransformNode>();
  const [scene, setScene] = useState<Scene>();
  const [xrSession, setXrSession] = useState<WebXRSessionManager>();
  const [scale, setScale] = useState<number>(defaultScale);
  const [snapshotData, setSnapshotData] = useState<string>();
  const [engineViewCallbacks, setEngineViewCallbacks] = useState<EngineViewCallbacks>();
  const [trackingState, setTrackingState] = useState<WebXRTrackingState>();

  useEffect(() => {
    if (engine) {
      const scene = new Scene(engine);
      setScene(scene);
      scene.createDefaultCamera(true);
      (scene.activeCamera as ArcRotateCamera).beta -= Math.PI / 8;
      setCamera(scene.activeCamera!);
      scene.createDefaultLight(true);
      const rootNode = new TransformNode('Root Container', scene);
      setRootNode(rootNode);

      const deviceSourceManager = new DeviceSourceManager(engine);
       const handlePointerInput = (event: IMouseEvent) => {
         if (event.inputIndex === PointerInput.Move && event.movementX) {
           rootNode.rotate(Vector3.Down(), event.movementX * 0.005);
        };
      };

      deviceSourceManager.onDeviceConnectedObservable.add(device => {
        if (device.deviceType === DeviceType.Touch) {
           const touch = deviceSourceManager.getDeviceSource(device.deviceType, device.deviceSlot)!;
          touch.onInputChangedObservable.add(touchEvent => {
             handlePointerInput(touchEvent);
          });
        } else if (device.deviceType === DeviceType.Mouse) {
           const mouse = deviceSourceManager.getDeviceSource(device.deviceType, device.deviceSlot)!;
          mouse.onInputChangedObservable.add(mouseEvent => {
            if (mouse.getInput(PointerInput.LeftClick)) {
               handlePointerInput(mouseEvent);
            }
          });
        }
      });

      const transformContainer = new TransformNode('Transform Container', scene);
      transformContainer.parent = rootNode;
      transformContainer.scaling.scaleInPlace(0.2);
      transformContainer.position.y -= .2;

      scene.beforeRender = function () {
        transformContainer.rotate(Vector3.Up(), 0.005 * scene.getAnimationRatio());
      };

      SceneLoader.ImportMeshAsync('', 'https://raw.githubusercontent.com/KhronosGroup/glTF-Sample-Models/master/2.0/BoxAnimated/glTF-Binary/BoxAnimated.glb').then(result => {
        const mesh = result.meshes[0];
        mesh.parent = transformContainer;
      });
    }
  }, [engine]);

  useEffect(() => {
    if (rootNode) {
      rootNode.scaling = new Vector3(scale, scale, scale);
    }
  }, [rootNode, scale]);

  const trackingStateToString = (trackingState: WebXRTrackingState | undefined) : string => {
    return trackingState === undefined ? '' : WebXRTrackingState[trackingState];
  };

  const onToggleXr = useCallback(() => {
    (async () => {
      if (xrSession) {
        await xrSession.exitXRAsync();
      } else {
        if (rootNode !== undefined && scene !== undefined) {
          const xr = await scene.createDefaultXRExperienceAsync({ disableDefaultUI: true, disableTeleportation: true })
          const session = await xr.baseExperience.enterXRAsync('immersive-ar', 'unbounded', xr.renderTarget);
          setXrSession(session);
          session.onXRSessionEnded.add(() => {
            setXrSession(undefined);
            setTrackingState(undefined);
          })

          setTrackingState(xr.baseExperience.camera.trackingState);
          xr.baseExperience.camera.onTrackingStateChanged.add((newTrackingState) => {
            setTrackingState(newTrackingState);
          });

          // TODO: Figure out why getFrontPosition stopped working
          //box.position = (scene.activeCamera as TargetCamera).getFrontPosition(2);
          const cameraRay = scene.activeCamera!.getForwardRay(1);
          rootNode.position = cameraRay.origin.add(cameraRay.direction.scale(cameraRay.length));
          rootNode.rotate(Vector3.Up(), 3.14159);
        }
      }
    })();
  }, [rootNode, scene, xrSession]);

  const onInitialized = useCallback(async(engineViewCallbacks: EngineViewCallbacks) => {
    setEngineViewCallbacks(engineViewCallbacks);
  }, [engine]);

  const onSnapshot = useCallback(async () => {
    if (engineViewCallbacks) {
      setSnapshotData('data:image/jpeg;base64,' + await engineViewCallbacks.takeSnapshot());
    }
  }, [engineViewCallbacks]);

  return (
    <>
      <View style={props.style}>
        <Button title="Toggle EngineView" onPress={() => { setToggleView(!toggleView) }} />
        <Button title={ xrSession ? 'Stop XR' : 'Start XR'} onPress={onToggleXr} />
        { !toggleView &&
          <View style={{flex: 1}}>
            { enableSnapshots && 
              <View style ={{flex: 1}}>
                <Button title={'Take Snapshot'} onPress={onSnapshot}/>
                <Image style={{flex: 1}} source={{uri: snapshotData }} />
              </View>
            }
            <EngineView camera={camera} onInitialized={onInitialized} displayFrameRate={true} antiAliasing={2}/>
            <Slider style={{position: 'absolute', minHeight: 50, margin: 10, left: 0, right: 0, bottom: 0}} minimumValue={0.2} maximumValue={2} step={0.01} value={defaultScale} onValueChange={setScale} />
            <Text style={{color: 'yellow',  position: 'absolute', margin: 3}}>{trackingStateToString(trackingState)}</Text>
          </View>
        }
        { toggleView &&
          <View style={{flex: 1, justifyContent: 'center', alignItems: 'center'}}>
            <Text style={{fontSize: 24}}>EngineView has been removed.</Text>
            <Text style={{fontSize: 12}}>Render loop stopped, but engine is still alive.</Text>
          </View>
        }
      </View>
    </>
  );
};

const App = () => {
  const [toggleScreen, setToggleScreen] = useState(false);

  return (
    <>
      <StatusBar barStyle="dark-content" />
      <SafeAreaView style={{flex: 1, backgroundColor: 'white'}}>
        { !toggleScreen &&
          <EngineScreen style={{flex: 1}} />
        }
        { toggleScreen &&
          <View style={{flex: 1, justifyContent: 'center', alignItems: 'center'}}>
            <Text style={{fontSize: 24}}>EngineScreen has been removed.</Text>
            <Text style={{fontSize: 12}}>Engine has been disposed, and will be recreated.</Text>
          </View>
        }
        <Button title="Toggle EngineScreen" onPress={() => { setToggleScreen(!toggleScreen); }} />
      </SafeAreaView>
    </>
  );
};

export default App;
```

## 2. Link

|                                      | 是否支持autolink | RN框架版本 |
|--------------------------------------|------------------|-----------|
| ~1.9.7                               |  Yes             |  0.82     |
| ~1.8.7                               |  No              |  0.72     |

使用AutoLink的工程需要根据该文档配置，Autolink框架指导文档：https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

如您使用的版本支持 Autolink，并且工程已接入 Autolink，可跳过ManualLink配置。
<details>
  <summary>ManualLink: 此步骤为手动配置原生依赖项的指导</summary>

首先需要使用 DevEco Studio 打开项目里的 HarmonyOS 工程 `harmony`。

此步骤为手动配置原生依赖项的指导。

首先需要使用 DevEco Studio 打开项目里的 HarmonyOS 工程 `harmony`。

### 2.1. Overrides RN SDK

为了让工程依赖同一个版本的 RN SDK，需要在工程根目录的 `oh-package.json5` 添加 overrides 字段，指向工程需要使用的 RN SDK 版本。替换的版本既可以是一个具体的版本号，也可以是一个模糊版本，还可以是本地存在的 HAR 包或源码目录。

关于该字段的作用请阅读[官方说明](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides-V5/ide-oh-package-json5-V5#zh-cn_topic_0000001792256137_overrides)

```json
{
  "overrides": {
    "@rnoh/react-native-openharmony": "^0.72.38" // ohpm 在线版本
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony.har" // 指向本地 har 包的路径
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony" // 指向源码路径
  }
}
```

### 2.2. 引入原生端代码

目前有两种方法：

- 通过 har 包引入；
- 直接链接源码。

方法一：通过 har 包引入（推荐）

> [!TIP] har 包位于三方库安装路径的 `harmony` 文件夹下。

打开 `entry/oh-package.json5`，添加以下依赖

```json
"dependencies": {
    "@react-native-ohos/babylonjs-react-native-harmony": "file:../node_modules/@react-native-ohos/babylonjs-react-native-harmony/harmony/babylonjs.har"
  }
```

点击右上角的 `sync` 按钮

或者在命令行终端执行：

```bash
cd entry
ohpm install
```

方法二：直接链接源码

> [!TIP] 如需使用直接链接源码，请参考[直接链接源码说明](/link-source-code.md)

### 2.3. 配置 CMakeLists 和引入 BabylonPackage

> [!TIP] 若使用的是~1.8.7版本，请跳过本章。

打开 `entry/src/main/cpp/CMakeLists.txt`，添加：

```diff
+ set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")

# RNOH_BEGIN: manual_package_linking_1
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/babylonjs-react-native-harmony/src/main/cpp" ./babylonjs)
# RNOH_END: manual_package_linking_1

# RNOH_BEGIN: manual_package_linking_2
+ target_link_libraries(rnoh_app PUBLIC rnoh_babylon)
# RNOH_END: manual_package_linking_2
```

打开 `entry/src/main/cpp/PackageProvider.cpp`，添加：

```diff
#include "RNOH/PackageProvider.h"
#include "generated/RNOHGeneratedPackage.h"
+ #include "BabylonPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
        std::make_shared<RNOHGeneratedPackage>(ctx),
+       std::make_shared<BabylonPackage>(ctx),
    };
}
```

### 2.4. 在 ArkTs 侧引入 BabylonPackage

打开 `entry/src/main/ets/RNPackagesFactory.ts`，添加：

```diff
  ...
+ import {BabylonPackage} from '@react-native-ohos/babylonjs-react-native-harmony/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
+   new BabylonPackage(ctx)
  ];
}
```
</details>

### 2.5. 运行

点击右上角的 `sync` 按钮

或者在命令行终端执行：

```bash
cd entry
ohpm install
```

然后编译、运行即可。

## 3. 约束与限制

### 3.1. 兼容性

请到三方库相应的 Releases 发布地址查看 Release 配套的版本信息：[@react-native-ohos/babylonjs-react-native和@react-native-ohos/babylonjs-react-native-harmony Releases](https://github.com/react-native-oh-library/BabylonReactNative/releases)

### 3.2. 权限要求

#### 在 entry 目录下的module.json5中添加权限
打开 entry/src/main/module.json5，添加：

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
+    "name": "ohos.permission.ACCELEROMETER"
+  },
+  {
+    "name": "ohos.permission.GYROSCOPE",
+    "reason": "$string:gyroscope_reason",
+    "usedScene": {
+        "abilities": [
+          "EntryAbility"
+        ],
+        "when": "always"
+    }
+  }
]
```

#### 在 entry 目录下添加申请以上权限的原因
打开 entry/src/main/resources/base/element/string.json，添加：

```diff
...
{
  "string": [
+    {
+      "name": "camera_reason",
+      "value": "使用相机"
+    },
+    {
+      "name": "gyroscope_reason",
+      "value": "读取陀螺仪传感器的数据"
+    }
  ]
}
```

### 3.3. 编译运行API要求

> [!TIP] 当前三方库所有版本均已实现版本隔离，支持在 `API12+` 工程编译，及 `API12+` ROM运行。

> [!TIP] 以下功能依赖特定版本的API，使用 `低于指定API版本的工程编译` 或 `低于指定API版本的ROM运行` 均可能导致部分功能受限。
1. 1.8.7版本引入[HMS_AREngine_ARAugmentedImageDatabase_Create, HMS_AREngine_ARAugmentedImageDatabase_Destroy, HMS_AREngine_ARAugmentedImageDatabase_AddImage, HMS_AREngine_ARAugmentedImage_GetIndex, HMS_AREngine_ARAugmentedImage_GetExtendX, HMS_AREngine_ARAugmentedImage_GetCenterPose](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arengine-capi-arengine)，实现了跟踪图像数据库功能，这些API需要在支持`API18+`的工程编译，并在支持`API18+`的ROM上运行，方可生效。

## 4. 属性

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

**组件 EngineView**

`EngineView` 是一个 React Native 组件，用来渲染 Babylon.js 的 3D 场景。

| Name               | Description                                                                                                                                                                 | Type     | Required | Platform     | HarmonyOS Support |
| ------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- | -------- | ------------ | ----------------- |
| `camera`           | 初始化时默认绑定的摄像机对象                                                                                                                                                   | Camera   | Yes       | iOS Android  | Yes               |
| `displayFrameRate` | 是否显示 FPS 计数器                                                                                                                                                           | boolean  | No       | iOS Android  | Yes               |
| `isTransparent`    | 是否启用透明背景                                                                                                                                                              | boolean  | No       | iOS Android  | Yes               |
| `androidView`      | 用于 native 渲染绑定的SurfaceView ID                                                                                                                                          | string   | No       | iOS Android  | Yes               |
| `antiAliasing`     | 抗锯齿等级，可选值:0、1、2、4、8、16，值越大理论上消除锯齿越明显，但性能代价越高，0和1表示关闭抗锯齿。如果设置的抗锯齿等级超过设备支持的最大抗锯齿等级，以设备实际支持的最大抗锯齿等级生效。 | number   | No       | iOS Android  | Yes               |
| `onInitialized`    | 在原生引擎初始化完成后的回调                                                                                                                                                    | function | No       | iOS Android  | Yes               |

`NativeEngineView` 是 React Native 原生桥接的 Native UI 组件。

| Name                     | Description                                                                                                                                                                  | Type     | Required | Platform     | HarmonyOS Support |
| ------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------  | -------- | -------- | ------------ | ----------------- |
| `isTransparent`          | 控制原生渲染背景是否透明                                                                                                                                                       | boolean  | No       | iOS Android  | Yes               |
| `antiAliasing`           | 抗锯齿等级，可选值:0、1、2、4、8、16，值越大理论上消除锯齿越明显，但性能代价越高，0和1表示关闭抗锯齿。如果设置的抗锯齿等级超过设备支持的最大抗锯齿等级，以设备实际支持的最大抗锯齿等级生效。 | number   | No       | iOS Android  | Yes               |
| `androidView`            | 用于 native 渲染绑定的SurfaceView ID                                                                                                                                          | string   | No       | iOS Android  | Yes               |
| `onSnapshotDataReturned` | 原生返回截图数据的回调                                                                                                                                                         | function | No       | iOS Android  | Yes               |

## 5. API

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

| Name         | Description               | Type     | Required | Platform    | HarmonyOS Support |
| ------------ | ------------------------- | -------- | -------- | ----------- | ----------------- |
| `useEngine`  | 用于在组件中获取当前引擎实例 | function | No       | iOS Android | Yes               |
| `initialize` | 初始化 BabylonNative 引擎  | function | No       | iOS Android | Yes               |
| `resetView`  | 重置当前引擎视图            | function | No       | iOS Android | Yes               |

## 6. 遗留问题

## 7. 其他

## 8. 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/BabylonJS/BabylonReactNative/blob/master/LICENSE) ，请自由地享受和参与开源。