> Template version: v0.2.0

<p align="center">
  <h1 align="center"> <code>react-native-image-gallery</code> </h1>
</p>

This project is based on [react-native-image-gallery](https://github.com/meliorence/react-native-image-gallery).

> [!TIP] [GitHub](https://github.com/react-native-oh-library/react-native-image-gallery/tree/sig)

Please refer to the Release page of the corresponding third-party library for version information:

| Third-party Library Name | Third-party Library Version | Release Information | Supported RN Version | Autolink | API Version | Community Baseline Version | npm Address              |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-image-gallery | ~ 2.2.0    | [Gitcode](https://gitcode.com/openharmony-sig/rntpc_react-native-image-gallery/releases) | 0.77/0.82 | No | API12+ | 2.1.5 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-image-gallery) | 
| @react-native-ohos/react-native-image-gallery | ~ 2.1.5    | [Gitcode](https://gitcode.com/openharmony-sig/rntpc_react-native-image-gallery/releases) | 0.72 | No | API12+ | 2.0.0 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-image-gallery) |
| @react-native-oh-tpl/react-native-image-gallery | <= 2.1.5-0.0.1@deprecated    | [Github Releases(deprecated)](https://github.com/react-native-oh-library/react-native-image-gallery/releases) | 0.72 | No | API12+ |2.0.0 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-image-gallery) | 

## 1. Installation and Usage

Go to the project directory and execute the following instruction:

<!-- tabs:start -->

>  [!TIP] Replace the content with the path of the .tgz package at the comment sign (#).

#### **npm**

```bash
npm install @react-native-ohos/react-native-image-gallery
```

#### **yarn**

```bash
yarn add @react-native-ohos/react-native-image-gallery
```

<!-- tabs:end -->

The following code shows the basic use scenario of the repository:

> [!WARNING] The name of the imported repository remains unchanged.

```js
import Gallery from 'react-native-image-gallery';

  render() {
    return (
      <Gallery
        style={{ flex: 1, backgroundColor: 'black' }}
        images={[
          { source: require('yourApp/image.png'), dimensions: { width: 150, height: 150 } },
          { source: { uri: 'http://i.imgur.com/XP2BE7q.jpg' } },
          { source: { uri: 'http://i.imgur.com/5nltiUd.jpg' } },
          { source: { uri: 'http://i.imgur.com/6vOahbP.jpg' } },
          { source: { uri: 'http://i.imgur.com/kj5VXtG.jpg' } }
        ]}
      />
    );
  }
```

### 2. Compatibility

To use this repository, you need to use the correct React-Native and RNOH versions. In addition, you need to use DevEco Studio and the ROM on your phone.

The content of this document has been verified based on the following versions:

1. RNOH: 0.82.22; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.878; ROM: 6.0.0.130;

### 3. Properties

| Prop   | Description | Type  | Default | Platform | HarmonyOS Support |
| --------------------- | --------------------- | -------- | -------- |----------|-------------------|
`images` | Your array of images | `array` | Required | all      | yes               |
`initialPage` | Image displayed first | `number` | `0`|    all      | yes               |
`imageComponent` | Custom function to render your images, 1st param is the image props, 2nd is its dimensions | `function` | `<Image>` component|    all      | yes               |
`errorComponent` | Custom function to render the page of an image that couldn't be displayed | `function` | A `<View>` with a stylized error|    all      | yes               |
`flatListProps` | Props to be passed to the underlying `FlatList` | `object` | `{windowSize: 3}`|     all     | yes               |
`pageMargin` | Blank space to show between images | `number` | `0`|     all     | yes               |
`onPageSelected` | Fired with the index of page that has been selected | `function`|          |    all      | yes               |
`onPageScrollStateChanged` | Called when page scrolling state has changed, see [scroll state and events](#scroll-state-and-events) | `function`|     |  all        | yes               |
`onPageScroll` | Scroll event, see [scroll state and events](#scroll-state-and-events) | `function`|      |    all      | yes               |
`scrollViewStyle` | Custom style for the `FlatList` component | `object` | `{}`|     all     | yes               |
`onSingleTapConfirmed` | Fired after a single tap | `function`|   |      all    | yes               |
`onLongPress` | Fired after a long press | `function`|     |      all    | yes               |

## 4. Known Issues

## 5. Others

## 6. License

This project is licensed under [The ISC License (ISC)](https://choosealicense.com/licenses/isc).
