> 模板版本：v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-image-gallery</code> </h1>
</p>

本项目基于 [react-native-image-gallery](https://github.com/meliorence/react-native-image-gallery) 开发。

> [!TIP] [GitHub](https://github.com/react-native-oh-library/react-native-image-gallery/tree/sig)

请到三方库的 Releases 发布地址查看配套的版本信息：

| 三方库名称    | 三方库版本    | 发布信息     | 支持RN版本    | Autolink     | 编译API版本     | 社区基线版本    | npm地址                |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-image-gallery | ~ 2.2.0    | [Gitcode](https://gitcode.com/openharmony-sig/rntpc_react-native-image-gallery/releases) | 0.77/0.82 | 否 | API12+ | 2.1.5 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-image-gallery) | 
| @react-native-ohos/react-native-image-gallery | ~ 2.1.6    | [Gitcode](https://gitcode.com/openharmony-sig/rntpc_react-native-image-gallery/releases) | 0.72 | 否 | API12+ | 2.1.5 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-image-gallery) |
| @react-native-oh-tpl/react-native-image-gallery | <= 2.1.5-0.0.1@deprecated    | [Github Releases(deprecated)](https://github.com/react-native-oh-library/react-native-image-gallery/releases) | 0.72 | 否 | API12+ |2.1.5 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-image-gallery) | 

## 1. 安装与使用

进入到工程目录并输入以下命令：

<!-- tabs:start -->

#### **npm**

```bash
npm install @react-native-ohos/react-native-image-gallery
```

#### **yarn**

```bash
yarn add @react-native-ohos/react-native-image-gallery
```

<!-- tabs:end -->

下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名不变。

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

### 2. 兼容性

要使用此库，需要使用正确的 React-Native 和 RNOH 版本。另外，还需要使用配套的 DevEco Studio 和 手机 ROM。

在以下版本验证通过：

1. RNOH: 0.82.22; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.878; ROM: 6.0.0.130;

### 3. 属性

| 名称 | 描述 | 类型 | 默认设置 | 平台 | HarmonyOS 支持  |
| --------------------- | --------------------- | -------- | -------- |----------|-------------------|
`images` | 图片数组 | `array` | Required | 所有平台      | 是               |
`initialPage` | 初始显示的图片索引 | `number` | `0`|    所有平台      | 是               |
`imageComponent` | 自定义渲染图片的函数，第一个参数为图片属性，第二个为图片尺寸 | `function` | `<Image>` component|    所有平台      | 是               |
`errorComponent` | 自定义渲染加载失败图片页面的函数 | `function` | A `<View>` with a stylized error|    所有平台      | 是               |
`flatListProps` | 传递给底层 FlatList 的属性 | `object` | `{windowSize: 3}`|     所有平台     | 是               |
`pageMargin` | 图片之间的空白间距 | `number` | `0`|     所有平台     | 是               |
`onPageSelected` | 当页面被选中时触发，回调参数为选中页面的索引 | `function`|          |    所有平台      | 是               |
`onPageScrollStateChanged` | 页面滚动状态变化时调用，详见滚动状态与事件 | `function`|     |  所有平台        | 是               |
`onPageScroll` | 滚动事件，详见滚动状态与事件 | `function`|      |    所有平台      | 是               |
`scrollViewStyle` | 	自定义 FlatList 组件的样式 | `object` | `{}`|     所有平台     | 是               |
`onSingleTapConfirmed` | 单击确认后触发 | `function`|   |      所有平台    | 是               |
`onLongPress` | 长按后触发 | `function`|     |      所有平台    | 是               |

## 4. 遗留问题

## 5. 其他

## 6. 开源协议

本项目基于 [The ISC License (ISC)](https://choosealicense.com/licenses/isc) ，请自由地享受和参与开源。
