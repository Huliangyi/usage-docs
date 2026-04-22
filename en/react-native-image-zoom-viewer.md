> Template version: v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-image-zoom-viewer</code> </h1>
</p>

This project is based on [react-native-image-zoom-viewer](https://github.com/ascoders/react-native-image-viewer).

This third-party library has been migrated to Gitcode and is now available for direct download from npm, the new package name is: `@react-native-ohos/react-native-image-zoom-viewer`, The version correspondence details are as follows:

| Name                                                | Version | Release Information                                          | Supported RN Version | Supported Autolink | Compile API Version | Community Baseline Version | npm Address                                                  |
| --------------------------------------------------- | ------- | ------------------------------------------------------------ | -------------------- | ------------------ | ------------------- | -------------------------- | ------------------------------------------------------------ |
| @react-native-ohos/react-native-image-zoom-viewer   | ~ 3.0.3 | [Github Releases](https://github.com/react-native-oh-library/react-native-image-viewer/release/releases) | 0.82.*               | No                 | API12+              | 3.0.1                      | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-image-zoom-viewer) |
| @react-native-ohos/react-native-image-zoom-viewer   | ~ 3.0.2 | [Github Releases](https://github.com/react-native-oh-library/react-native-image-viewer/release/releases) | 0.77.*               | No                 | API12+              | 3.0.1                      | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-image-zoom-viewer) |
| @react-native-oh-tpl/react-native-image-zoom-viewer | ~ 3.0.1 | [Github Releases](https://github.com/react-native-oh-library/react-native-image-viewer/release/releases) | 0.72.*               | No                 | API12+              | 3.0.1                      | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-image-zoom-viewer) |

## 1. Installation and Usage

Go to the project directory and execute the following instruction:

<!-- tabs:start -->

#### **npm**

```bash
npm install @react-native-ohos/react-native-image-zoom-viewer
```

#### yarn

```bash
yarn add @react-native-ohos/react-native-image-zoom-viewer
```

<<!-- tabs:end -->

The following code shows the basic use scenario of the repository:

> [!WARNING] The name of the imported repository remains unchanged.

```tsx
import React, { useState } from "react";
import {
  Text,
  View,
  Button,
  Image,
  ScrollView,
  StyleSheet,
} from "react-native";
import ImageViewer from "react-native-image-zoom-viewer";

const ReactImageZoom = () => {
  const [flipThreshold, setFlipThreshold] = useState(0);
  const [footerContainerStyle, setFlexooterContainerStyle] = useState(100);
  const [pageAnimateTimeA, setPageAnimateTime] = useState(0);

  const [changeStatus, setChangeStatus] = useState("");
  const renderHeaderFun = () => {
    return (
      <View style={{ backgroundColor: "red" }}>
        <Text style={{ backgroundColor: "red", color: "#fff", fontSize: 20 }}>
          Customize the header or footer
        </Text>
      </View>
    );
  };

  const renderArrowLeftFun = () => {
    return (
      <View style={{ width: 20, height: 20 }}>
        <Image
          source={{
            uri: "https://bpic.51yuansu.com/pic2/cover/00/52/03/5816a254309d2_610.jpg",
          }}
          style={{ width: "100%", height: "100%" }}
        ></Image>
      </View>
    );
  };
  const renrenderArrowRightFun = () => {
    return (
      <View style={{ width: 20, height: 20 }}>
        <Image
          source={{
            uri: "https://pic.616pic.com/ys_img/00/13/60/slee3clqRZ.jpg",
          }}
          style={{ width: "100%", height: "100%" }}
        ></Image>
      </View>
    );
  };

  const renderIndicatorFn = (currentIndex?: number, allSize?: number) => {
    return (
      <View
        style={{
          position: "absolute",
          left: 0,
          right: 0,
          top: 38,
          zIndex: 99,
          backgroundColor: "red",
        }}
      >
        <Text style={{ color: "#fff" }}> {`${currentIndex}/${allSize}`}</Text>
      </View>
    );
  };

  const images = [
    {
      url: "",
      props: {
        // headers: ...
        source: require("./assets/1.png"),
      },
    },
    {
      url: "https://octodex.github.com/images/godotocat.png",
      props: {
        // headers: ...
      },
    },
    {
      url: "",
      props: {},
    },
  ];

  const clearBtn = () => {
    setChangeStatus("");
    setFlexooterContainerStyle(100);
    setPageAnimateTime(0);
  };
  return (
    <View style={{ width: "100%", height: "100%" }}>
      <ScrollView>
        <View>
          <Text>
            imageUrls enableImageZoom;index;saveToLocalByLongPress;
            backgroundColor,onChange;
            flipThreshold;renderIndicator;renderArrowRight
            renderArrowLeft;pageAnimateTime;renderHeader;renderFooter;
            onClick;footerContainerStyle;failImageSource
          </Text>
          <Text>Callbacks saved to the camera: onSaveToCamera</Text>
          <Text>View the status of the change{changeStatus}</Text>
        </View>
        <View style={{ width: "100%", height: 500 }}>
          <ImageViewer
            imageUrls={images}
            index={1}
            enableImageZoom={true}
            backgroundColor={"pink"}
            saveToLocalByLongPress={false}
            onSave={null}
            onSaveToCamera={() => {
              setChangeStatus("onSaveToCamera");
            }}
            onChange={() => {
              setChangeStatus("onChange");
            }}
            onClick={() => {
              setChangeStatus("onClick");
            }}
            flipThreshold={flipThreshold}
            renderArrowLeft={renderArrowLeftFun}
            renderArrowRight={renrenderArrowRightFun}
            pageAnimateTime={pageAnimateTimeA}
            renderHeader={renderHeaderFun}
            renderFooter={renderHeaderFun}
            renderIndicator={renderIndicatorFn}
            footerContainerStyle={{
              bottom: footerContainerStyle,
              position: "absolute",
              zIndex: 9999,
            }}
            failImageSource={{
              width: 300,
              height: 300,
              url: "https://octodex.github.com/images/Robotocat.png",
            }}
          />
        </View>
        <View style={styles.container}>
          <Button title="NextSliding thresholds 0" onPress={() => setFlipThreshold(0)} />
          <Button
            title="NextSliding thresholds 1000"
            onPress={() => setFlipThreshold(1000)}
          />
          <Button
            title="Footer position"
            onPress={() => setFlexooterContainerStyle(200)}
          />
          <Button title="Clear" onPress={clearBtn} />
        </View>
        <Text></Text>
        <Button
          title="Flip animation"
          onPress={() => setPageAnimateTime(500)}
        ></Button>
      </ScrollView>
    </View>
  );
};
const styles = StyleSheet.create({
  container: {
    flexDirection: "row",
    justifyContent: "space-around",
  },
});

export default ReactImageZoom;
```

## 2. Link

|        | Supported Autolink | Supported RN Version |
| ------ | ------------------ | -------------------- |
| ~3.0.3 | No                 | 0.82                 |
| ~3.0.2 | No                 | 0.77                 |
| ~3.0.1 | No                 | 0.72                 |

The HarmonyOS implementation of this library relies on the native code of **@react-native-ohos/react-native-image-pan-zoom** and **@react-native-ohos/camera-roll**.

If these libraries have already been imported into your HarmonyOS project, you may skip this section and use them directly.

If not yet imported, please refer to the **Link section** in the [@react-native-ohos/camera-roll documentation](https://gitcode.com/OpenHarmony-RN/usage-docs/blob/master/zh-cn/react-native-cameraroll.md) for import instructions, and configure dependencies by following the [@react-native-ohos/react-native-image-pan-zoom documentation](https://gitcode.com/OpenHarmony-RN/usage-docs/blob/master/zh-cn/react-native-image-pan-zoom.md).

## 3. Constraints

### 3.1 Compatibility

This document is verified based on the following versions:

1. RNOH: 0.82.1; SDK: HarmonyOS 6.0.1 Release SDK; IDE: DevEco Studio 6.0.1 Release; ROM: 6.0.0.120 SP7;

## 4. Properties 

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

| Name                   | Description                                                  | Type                                                         | Required | Platform    | HarmonyOS Support | Remark                                                       |
| ---------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ | -------- | ----------- | ----------------- | ------------------------------------------------------------ |
| imageUrls              | Image Source                                                 | array                                                        | yes      | Android iOS | yes               |                                                              |
| enableImageZoom        | Enable image zoom                                            | boolean                                                      | no       | Android iOS | yes               |                                                              |
| onShowModal            | The callback for show modal                                  | function <br />(content?: JSX.Element) => void               | no       | NO          | no                | This attribute does not take effect on HarmonyOS, Android, or iOS |
| onCancel               | The callback for cancel modal                                | function <br />() => void                                    | no       | Android iOS | yes               |                                                              |
| flipThreshold          | Swipe threshold of the next page                             | number                                                       | no       | Android iOS | yes               |                                                              |
| maxOverflow            | The X position maximum, that current page can slide to the next page | number                                                       | no       | Android iOS | yes               |                                                              |
| index                  | Init index of images                                         | number                                                       | no       | Android iOS | yes               |                                                              |
| failImageSource        | placeholder for fail                                         | IImageInfo                                                   | no       | Android iOS | yes               |                                                              |
| loadingRender          | placeholder for loading                                      | function<br />() => React.ReactElement<any>                  | no       | Android iOS | yes               |                                                              |
| onSaveToCamera         | The callback for save to camera                              | function<br />(index?: number => void                        | no       | Android iOS | yes               |                                                              |
| onChange               | When the image changed                                       | function<br />(index?: number => void                        | no       | Android iOS | yes               |                                                              |
| onMove                 | ()=> {}                                                      | ( position: [onMove](https://github.com/ascoders/react-native-image-zoom/blob/master/src/image-zoom/image-zoom.type.ts) )=>void | no       | Android iOS | yes               |                                                              |
| saveToLocalByLongPress | Enable save to camera when long press                        | boolean                                                      | no       | Android iOS | yes               |                                                              |
| onClick                | Onclick                                                      | function<br />(onCancel?: function) => void                  | no       | Android iOS | yes               |                                                              |
| onDoubleClick          | OnDoubleClick                                                | function<br />(onCancel?: function) => void                  | no       | Android iOS | yes               |                                                              |
| onSave                 | The picture is saved to the local method, if you write this method will not call the system default method for Android does not support saveToCameraRoll remote picture, you can call this callback in Android call native interface | function<br />(url: string) => void                          | no       | Android iOS | yes               |                                                              |
| renderHeader           | Custom header                                                | function<br />(currentIndex?: number) => React.ReactElement<any> | no       | Android iOS | yes               |                                                              |
| renderFooter           | Custom footer                                                | function<br />(currentIndex?: number) => React.ReactElement<any> | no       | Android iOS | yes               |                                                              |
| renderIndicator        | Custom indicator                                             | function<br />`(currentIndex?: number, allSize?) => React.ReactElement<any>`: number | no       | Android iOS | yes               |                                                              |
| renderImage            | Custom image component                                       | function<br />(props: any) => React.ReactElement<any>        | no       | Android iOS | yes               |                                                              |
| renderArrowLeft        | Custom left arrow                                            | function<br />() => React.ReactElement<any>                  | no       | Android iOS | yes               |                                                              |
| renderArrowRight       | Custom right arrow                                           | function<br />() => React.ReactElement<any>                  | no       | Android iOS | yes               |                                                              |
| onSwipeDown            | Callback for swipe down                                      | function<br />() => void                                     | no       | Android iOS | yes               |                                                              |
| footerContainerStyle   | custom style props for container that will be holding your footer that you pass | object<br />{someStyle: someValue}                           | no       | Android iOS | yes               |                                                              |
| backgroundColor        | Component background color                                   | string<br />black                                            | no       | Android iOS | yes               |                                                              |
| enableSwipeDown        | Enable swipe down to close image viewer. When swipe down, will trigger onCancel. | boolean                                                      | no       | Android iOS | yes               |                                                              |
| swipeDownThreshold     | Threshold for firing swipe down function                     | number                                                       | no       | Android iOS | yes               |                                                              |
| doubleClickInterval    | Double click interval.                                       | number                                                       | no       | Android iOS | yes               |                                                              |
| pageAnimateTime        | Set the animation time for page flipping.                    | number                                                       | no       | Android iOS | yes               |                                                              |
| enablePreload          | Preload the next image                                       | boolean                                                      | no       | Android iOS | yes               |                                                              |
| useNativeDriver        | Whether to animate using [`useNativeDriver`](https://reactnative.dev/docs/animations#using-the-native-driver) | boolean                                                      | no       | Android iOS | yes               |                                                              |
| menus                  | Custom menus, with 2 methods:`cancel` to hide menus and `saveToLocal` to save image to camera | function<br />({cancel,saveToLocal}) => React.ReactElement<any> | no       | Android iOS | yes               |                                                              |
| menuContext            | Custom menu context.                                         | object<br />{someKey: someValue}                             | no       | Android iOS | yes               |                                                              |

## 5. Static Methods

## 6. APIs 

## 7. Known Issues

- [x] CameraRoll.saveToCameraRoll is not yet fully HarmonyOS and does not support recalling albums (Resolved)[issues#1](https://github.com/react-native-oh-library/react-native-image-viewer/issues/1)
- [x] This library relies on react-native-image-pan-zoom, and the enableImageZoom property is not yet fully HarmonyOS(Resolved)[issues#2](https://github.com/react-native-oh-library/react-native-image-viewer/issues/2)
- [x] This library relies on react-native-image-pan-zoom, and a long press triggers the frame image to be dragged and dropped, and the application crashes(Resolved)[issues#3](https://github.com/react-native-oh-library/react-native-image-viewer/issues/3)

## 8. Others

## 9. License

This project is licensed under [The MIT License (MIT)](https://github.com/ascoders/react-native-image-viewer/blob/master/LICENSE).
