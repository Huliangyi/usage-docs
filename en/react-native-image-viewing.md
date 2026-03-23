> Template version: v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-image-viewing</code> </h1>
</p>

This project is based on [react-native-image-viewing](https://github.com/jobtoday/react-native-image-viewing).

This third-party library has been migrated to Gitcode and is now available for direct download from npm, the new package name is:`@react-native-ohos/react-native-image-viewing` The version correspondence details are as follows：
| Name | Version | Release Information | Supported RN Version | Supported Autolink | Compile API Version | Community Baseline Version | npm Address     |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-image-viewing | ~0.3.0     | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-image-viewing/releases) | 0.82.* | No | API12+ | 0.2.2 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-image-viewing ) |
| @react-native-ohos/react-native-image-viewing | ~0.3.0     | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-image-viewing/releases) | 0.77.* | No | API12+ | 0.2.2 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-image-viewing ) |
| @react-native-oh-tpl/react-native-image-viewing | ~0.2.3  | [Github Releases](https://github.com/react-native-oh-library/react-native-image-viewing/releases) | 0.72.* | No | API12+ | 0.2.2 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-image-viewing ) |


## 1. Installation and Usage

Go to the project directory and execute the following instruction:

<!-- tabs:start -->

#### npm

0.72
```bash
npm install @react-native-oh-tpl/react-native-image-viewing
```

0.77/0.82
```bash
npm install @react-native-ohos/react-native-image-viewing
```

#### yarn

0.72
```bash
yarn add @react-native-oh-tpl/react-native-image-viewing
```

0.77/0.82
```bash
yarn add @react-native-ohos/react-native-image-viewing
```

<!-- tabs:end -->

The following code shows the basic use scenario of the repository:

> [!WARNING] The name of the imported repository remains unchanged.

```tsx
import React, { useState } from "react";
import {
  Alert,
  Platform,
  SafeAreaView,
  StatusBar,
  StyleSheet,
  Text,
  View,
  Image, ScrollView, TouchableOpacity
} from "react-native";
import memoize from "lodash/memoize";
import get from "lodash/get";
import ImageViewing from "react-native-image-viewing";
import {ImageSource} from "react-native-image-viewing/dist/@types"

type Props = {
  images: string[];
  onPress: (index: number) => void;
  shift?: number;
};

const IMAGE_WIDTH = 120;
const IMAGE_HEIGH = 120;

const architecture = [
  {
    thumbnail: "https://img.zcool.cn/community/01d191576ccecb0000018c1b64e382.jpg@1280w_1l_2o_100sh.jpg",
    original: "https://img.zcool.cn/community/01d191576ccecb0000018c1b64e382.jpg@1280w_1l_2o_100sh.jpg",
  },
  {
    thumbnail: "https://p0.ssl.qhimgs1.com/sdr/400__/t0461b1cfd7e4ef2b66.jpg",
    original: "https://p0.ssl.qhimgs1.com/sdr/400__/t0461b1cfd7e4ef2b66.jpg",
  },
  {
    thumbnail: "https://p0.ssl.qhimgs1.com/sdr/400__/t017c44dc545b663cce.jpg",
    original: "https://p0.ssl.qhimgs1.com/sdr/400__/t017c44dc545b663cce.jpg",
  }
];


const ImageList = ({ images, shift = 0, onPress }: Props) => (
  <ScrollView
    horizontal
    style={styles1.root}
    contentOffset={{ x: shift * IMAGE_WIDTH, y: 0 }}
    contentContainerStyle={styles1.container}
  >
    {images.map((imageUrl, index) => (
      <TouchableOpacity
        style={styles1.button}
        key={`${imageUrl}_${index}`}
        activeOpacity={0.8}
        onPress={() => onPress(index)}
      >
        {
          typeof imageUrl === 'string' ? <Image source={{ uri: imageUrl }} key={`${index}`} style={styles1.image} /> : <Image source={ imageUrl } key={`${index}`} doubleTapToZoomEnabled={true} style={styles1.image} />
        }
      </TouchableOpacity>
    ))}
  </ScrollView>
);

const styles1 = StyleSheet.create({
  root: { flexGrow: 0 },
  container: {
    flex: 0,
    paddingLeft: 10,
    marginBottom: 10
  },
  button: {
    marginRight: 10
  },
  image: {
    width: IMAGE_WIDTH,
    height: IMAGE_HEIGH,
    borderRadius: 10
  }
});

function App() {
  const [currentImageIndex, setImageIndex] = useState(0);
  const [images, setImages] = useState(architecture);
  const [isVisible, setIsVisible] = useState(false);

  const onSelect = (images, index) => {
    setImageIndex(index);
    setImages(images);
    setIsVisible(true);
  };

  const onRequestClose = () => setIsVisible(false);


  const getImageSource = memoize((images): ImageSource[] =>
    images.map((image) =>
      typeof image.original === "number"
        ? image.original
        : { uri: image.original as string }
    )
  );

  return (
    <SafeAreaView style={styles.root}>
      <ImageList
        images={architecture.map((image) => image.thumbnail)}
        onPress={(index) => onSelect(architecture, index)}
        shift={0.75}
      />
      <ImageViewing
        images={getImageSource(images)}
        imageIndex={currentImageIndex}
        visible={isVisible}
        onRequestClose={onRequestClose}
      />
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  root: {
    flex: 1,
    backgroundColor: "#000",
    ...Platform.select({
      android: { paddingTop: StatusBar.currentHeight },
      default: null,
    }),
  },
  about: {
    flex: 1,
    marginTop: -12,
    alignItems: "center",
    justifyContent: "center",
  },
  name: {
    textAlign: "center",
    fontSize: 24,
    fontWeight: "200",
    color: "#FFFFFFEE",
  },
});

```

## 2. Manual Link

|                            | Supported Autolink | Supported RN Version |
|----------------------------|--------------------|--------|
| ~0.3.0 | No                 | 0.82.*   |
| ~0.3.0 | No                  | 0.77.*   |
| ~0.2.3 | No                  | 0.72.*   |


### 2.1. Overrides RN SDK

To ensure the project relies on the same version of the RN SDK, you need to add an `overrides` field in the project's root `oh-package.json5` file, specifying the RN SDK version to be used. The replacement version can be a specific version number, a semver range, or a locally available HAR package or source directory.

For more information about the purpose of this field, please refer to the [official documentation](https://developer.huawei.com/consumer/en/doc/harmonyos-guides-V5/ide-oh-package-json5-V5#en-us_topic_0000001792256137_overrides).
```json
{
  "overrides": {
    "@rnoh/react-native-openharmony": "0.82.7"
  }
}
```

### 2.2. Running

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
4. RNOH: 0.82.7; SDK: HarmonyOS 6.0.2.130 SDK; IDE: DevEco Studio 6.0.2 Release; ROM: 6.0.0.328;

## 4. Properties

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

| Name                   | Description                                                                                 | Type                                                        | Platform | Required | HarmonyOS Support |
| ---------------------- | ------------------------------------------------------------------------------------------- | ----------------------------------------------------------- | -------- | -------- | ----------------- |
| images                 | Array of images to display                                                                  | ImageSource[]                                               | All      | Yes      | Yes               |
| keyExtractor           | Uniqely identifying each image                                                              | (imageSrc: ImageSource, index: number) => string            | All      | No       | Yes               |
| imageIndex             | Current index of image to display                                                           | number                                                      | All      | Yes      | Yes               |
| visible                | Is modal shown or not                                                                       | boolean                                                     | All      | No       | Yes               |
| onRequestClose         | Function called to close the modal                                                          | function                                                    | All      | Yes      | Yes               |
| onImageIndexChange     | Function called when image index has been changed                                           | function                                                    | All      | No       | Yes               |
| onLongPress            | Function called when image long pressed                                                     | function (event: GestureResponderEvent, image: ImageSource) | All      | No       | Yes               |
| delayLongPress         | Delay in ms, before onLongPress is called: default                                          | number                                                      | All      | No       | Yes               |
| animationType          | Animation modal presented with: default                                                     | none, fade, slide                                           | All      | No       | Yes               |
| presentationStyle      | Modal presentation style: default: fullScreen Android: Use overFullScreen to hide StatusBar | fullScreen, pageSheet, formSheet, overFullScreen            | All      | No       | Partially (Support "fullScreen", "overFullScreen")               |
| backgroundColor        | Background color of the modal in HEX                                                        | string                                                      | All      | No       | Yes               |
| swipeToCloseEnabled    | Close modal with swipe up or down: default                                                  | boolean                                                     | All      | No       | Yes               |
| doubleTapToZoomEnabled | Zoom image by double tap on it: default                                                     | boolean                                                     | All      | No       | Yes               |
| HeaderComponent        | Header component, gets current imageIndex as a prop                                         | component, function                                         | All      | No       | Yes               |
| FooterComponent        | Footer component, gets current imageIndex as a prop                                         | component, function                                         | All      | No       | Yes               |

## 5. Known Issues

## 6. Others

## 7. License

This project is licensed under [The MIT License (MIT)](https://github.com/jobtoday/react-native-image-viewing/blob/master/LICENSE).