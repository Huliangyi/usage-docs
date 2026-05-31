> Template version: v0.4.0

<p align="center">
  <h1 align="center"> <code>@babylonjs/react-native</code> </h1>
</p>

This project is based on [@babylonjs/react-native@1.8.6](https://github.com/BabylonJS/BabylonReactNative/tree/1.8.6/Modules/%40babylonjs/react-native).

The repository for this third-party library is hosted on GitHub and supports direct installation from npm, the new package name is: `@react-native-ohos/babylonjs-react-native`, the version correspondence details are as follows:

| Name | Version | Release Information | Supported RN Version | Supported Autolink | Compile API Version | Community Baseline Version | npm Address |
| ---- | ------- | ------------------- | -------------------- | ------------------ | ------------------- | -------------------------- | ----------- |
| @react-native-ohos/babylonjs-react-native | ~ 1.9.7 | [Github Releases](https://github.com/react-native-oh-library/BabylonReactNative/releases) | `0.77.*/0.82.*` | No | API18+ | 1.8.6 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/babylonjs-react-native) |
| @react-native-ohos/babylonjs-react-native | ~ 1.8.8 | [Github Releases](https://github.com/react-native-oh-library/BabylonReactNative/releases) | 0.72.* | No | API18+ | 1.8.6 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/babylonjs-react-native) |
| @react-native-oh-tpl/babylonjs-react-native | <= 1.8.7 | [Github Releases](https://github.com/react-native-oh-library/BabylonReactNative/releases) | 0.72.* | No | API18+ | 1.8.6 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/babylonjs-react-native) |

## 1. Installation and Usage

Go to the project directory and execute the following instruction:

<!-- tabs:start -->

#### **npm**

```bash
# 0.72(<= 1.8.7)
npm install @react-native-oh-tpl/babylonjs-react-native
# 0.72(>= 1.8.8)/0.77/0.82
npm install @react-native-ohos/babylonjs-react-native
```

#### **yarn**

```bash
# 0.72(<= 1.8.7)
yarn add @react-native-oh-tpl/babylonjs-react-native
# 0.72(>= 1.8.8)/0.77/0.82
yarn add @react-native-ohos/babylonjs-react-native
```

<!-- tabs:end -->

The following code shows the basic use scenario of the repository:

> [!WARNING] The name of the imported repository remains unchanged.

```js
import React, { useState, FunctionComponent, useEffect, useCallback } from 'react';
import { StatusBar, Button, View, Text, ViewProps, Image } from 'react-native';
import { SafeAreaView } from 'react-native-safe-area-context';

import { EngineView, useEngine, EngineViewCallbacks } from '@babylonjs/react-native';
import { Scene, Vector3, ArcRotateCamera, Camera, WebXRSessionManager, SceneLoader, TransformNode, DeviceSourceManager, DeviceType, PointerInput, WebXRTrackingState, IMouseEvent } from '@babylonjs/core';
import '@babylonjs/loaders';
import Slider from '@react-native-community/slider';

const EngineScreen: FunctionComponent<ViewProps> = (props: ViewProps) => {
  const defaultScale = 1;
  const enableSnapshots = false;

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

## 2. Constraints

### 2.1 Compatibility

To use this repository, you need to use the correct React-Native and RNOH versions. In addition, you need to use DevEco Studio and the ROM on your phone.

Verified in the following versions.

1. RNOH: 0.72.96; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
2. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
3. RNOH:0.82.1; SDK: HarmonyOS 6.0.1 Release SDK; IDE: DevEco Studio 6.0.1 Release; ROM:6.0.0.120 SP7;

## 3. Properties

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

**EngineView**

`EngineView` is a React Native component that renders the Babylon.js 3D scene.

| Name | Description | Type | Required | Platform | HarmonyOS Support |
| ---- | ----------- | ---- | -------- | -------- | ----------------- |
| `camera` | The camera object bound as the default render camera upon initialization | Camera | Yes | iOS Android | Yes |
| `displayFrameRate` | Whether to display the FPS counter | boolean | No | iOS Android | Yes |
| `isTransparent` | Whether to enable transparent background rendering | boolean | No | iOS Android | Yes |
| `androidView` | The SurfaceView identifier used for native rendering binding on Android | string | No | iOS Android | Yes |
| `antiAliasing` | Anti-aliasing level. Available values: 0, 1, 2, 4, 8, 16. Higher values generally provide better anti-aliasing quality at the cost of performance. 0 and 1 indicate that anti-aliasing is disabled. If the specified anti-aliasing level exceeds the maximum level supported by the device, it will automatically apply the highest supported level instead. | number | No | iOS Android | Yes |
| `onInitialized` | Callback invoked after the native engine has completed initialization | function | No | iOS Android | Yes |

## 4. APIs

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

| Name         | Description                                                     | Type     | Required | Platform    | HarmonyOS Support |
| ------------ | --------------------------------------------------------------- | -------- | -------- | ----------- | ----------------- |
| `useEngine`  | Used to obtain the current engine instance within the component | function | No       | iOS Android | Yes               |
| `initialize` | Initialize the Babylon Native engine                            | function | No       | iOS Android | Yes               |
| `resetView`  | Reset the current engine view                                   | function | No       | iOS Android | Yes               |

## 5. Known Issues

## 6. Others

## 7. License

This project is licensed under [MIT License](https://github.com/BabylonJS/BabylonReactNative/blob/master/LICENSE).