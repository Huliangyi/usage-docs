> 模板版本：v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-image-zoom-viewer</code> </h1>
</p>

本项目基于 [react-native-image-zoom-viewer](https://github.com/ascoders/react-native-image-viewer) 开发。

该第三方库的仓库已迁移至 Gitcode，且支持直接从 npm 下载，新的包名为：`@react-native-ohos/react-native-image-zoom-viewer` 版本所属关系如下：

| 三方库名称                                          | 三方库版本 | 发布信息                                                     | 支持RN版本 | Autolink | 编译API版本 | 社区基线版本 | npm地址                                                      |
| --------------------------------------------------- | ---------- | ------------------------------------------------------------ | ---------- | -------- | ----------- | ------------ | ------------------------------------------------------------ |
| @react-native-ohos/react-native-image-zoom-viewer   | ~ 3.0.3    | [Github Releases](https://github.com/react-native-oh-library/react-native-image-viewer/release/releases) | 0.82.*     | 否       | API12+      | 3.0.1        | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-image-zoom-viewer) |
| @react-native-ohos/react-native-image-zoom-viewer   | ~ 3.0.2    | [Github Releases](https://github.com/react-native-oh-library/react-native-image-viewer/release/releases) | 0.77.*     | 否       | API12+      | 3.0.1        | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-image-zoom-viewer) |
| @react-native-oh-tpl/react-native-image-zoom-viewer | ~ 3.0.1    | [Github Releases](https://github.com/react-native-oh-library/react-native-image-viewer/release/releases) | 0.72.*     | 否       | API12+      | 3.0.1        | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-image-zoom-viewer) |

## 1. 安装与使用

进入到工程目录并输入以下命令：

<!-- tabs:start -->

#### **npm**

```bash
npm install @react-native-ohos/react-native-image-zoom-viewer
```

#### **yarn**

```bash
yarn add @react-native-ohos/react-native-image-zoom-viewer
```

<!-- tabs:end -->

下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名不变。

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
  // 向下滑动的阈值
  const [flipThreshold, setFlipThreshold] = useState(0);
  // 页脚位置
  const [footerContainerStyle, setFlexooterContainerStyle] = useState(100);
  // 翻页动画时间
  const [pageAnimateTimeA, setPageAnimateTime] = useState(0);

  const [changeStatus, setChangeStatus] = useState("");
  const renderHeaderFun = () => {
    return (
      <View style={{ backgroundColor: "red" }}>
        <Text style={{ backgroundColor: "red", color: "#fff", fontSize: 20 }}>
          自定义页头或页脚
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
          <Text>保存到相机的回调onSaveToCamera</Text>
          <Text>查看更改的状态{changeStatus}</Text>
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
          <Button title="下一页滑动0" onPress={() => setFlipThreshold(0)} />
          <Button
            title="下一页滑动阈值1000"
            onPress={() => setFlipThreshold(1000)}
          />
          <Button
            title="页脚位置"
            onPress={() => setFlexooterContainerStyle(200)}
          />
          <Button title="清空" onPress={clearBtn} />
        </View>
        <Text></Text>
        <Button
          title="翻页动画"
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

|        | 是否支持autolink | RN框架版本 |
| ------ | ---------------- | ---------- |
| ~3.0.3 | No               | 0.82       |
| ~3.0.2 | No               | 0.77       |
| ~3.0.1 | No               | 0.72       |

本库 HarmonyOS 侧实现依赖@react-native-ohos/react-native-image-pan-zoom 及 @react-native-ohos/camera-roll 的原生端代码，如已在 HarmonyOS 工程中引入过该库，则无需再次引入，可跳过本章节步骤，直接使用。

如未引入请参照 [@react-native-ohos/camera-roll 文档的 Link 章节](https://gitcode.com/OpenHarmony-RN/usage-docs/blob/master/zh-cn/react-native-cameraroll.md) 进行引入，同时参照[@react-native-ohos/react-native-image-pan-zoom 文档](https://gitcode.com/OpenHarmony-RN/usage-docs/blob/master/zh-cn/react-native-image-pan-zoom.md) 进行依赖配置。

## 3. 约束与限制

### 3.1. 兼容性

本文档内容基于以下版本验证通过：

1. RNOH: 0.82.1; SDK: HarmonyOS 6.0.1 Release SDK; IDE: DevEco Studio 6.0.1 Release; ROM: 6.0.0.120 SP7;

## 4. 属性

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

| Name                   | Description                                                  | Type                                                         | Required | Platform    | HarmonyOS Support | Remark                                   |
| ---------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ | -------- | ----------- | ----------------- | ---------------------------------------- |
| imageUrls              | 图片数据源                                                   | array                                                        | yes      | Android iOS | yes               |                                          |
| enableImageZoom        | 是否启用图片缩放                                             | boolean                                                      | no       | Android iOS | yes               |                                          |
| onShowModal            | 显示模态框的回调函数                                         | function <br />(content?: JSX.Element) => void               | no       | NO          | no                | 此属性在HarmonyOS，Android ，iOS均不生效 |
| onCancel               | 关闭模态框的回调函数                                         | function <br />() => void                                    | no       | Android iOS | yes               |                                          |
| flipThreshold          | 翻页滑动阈值                                                 | number                                                       | no       | Android iOS | yes               |                                          |
| maxOverflow            | 当前页面可滑动到下一页的 X 轴最大位置                        | number                                                       | no       | Android iOS | yes               |                                          |
| index                  | 图片初始显示索引                                             | number                                                       | no       | Android iOS | yes               |                                          |
| failImageSource        | 加载失败占位图                                               | IImageInfo                                                   | no       | Android iOS | yes               |                                          |
| loadingRender          | 加载中占位图                                                 | function<br />() => React.ReactElement<any>                  | no       | Android iOS | yes               |                                          |
| onSaveToCamera         | 保存到相册的回调函数                                         | function<br />(index?: number) => void                       | no       | Android iOS | yes               |                                          |
| onChange               | 图片切换时的回调函数                                         | function<br />(index?: number) => void                       | no       | Android iOS | yes               |                                          |
| onMove                 | 移动回调                                                     | ( position: [onMove](https://github.com/ascoders/react-native-image-zoom/blob/master/src/image-zoom/image-zoom.type.ts) )=>void | no       | Android iOS | yes               |                                          |
| saveToLocalByLongPress | 是否启用长按保存到相册                                       | boolean                                                      | no       | Android iOS | yes               |                                          |
| onClick                | 单击事件回调                                                 | function<br />(onCancel?: function) => void                  | no       | Android iOS | yes               |                                          |
| onDoubleClick          | 双击事件回调                                                 | function<br />(onCancel?: function) => void                  | no       | Android iOS | yes               |                                          |
| onSave                 | 图片保存到本地的方法。若自定义此方法，则不会调用系统默认方法。Android 不支持保存远程图片，可在此回调中调用原生接口 | function<br />(url: string) => void                          | no       | Android iOS | yes               |                                          |
| renderHeader           | 自定义头部布局                                               | function<br />(currentIndex?: number) => React.ReactElement<any> | no       | Android iOS | yes               |                                          |
| renderFooter           | 自定义底部布局                                               | function<br />(currentIndex?: number) => React.ReactElement<any> | no       | Android iOS | yes               |                                          |
| renderIndicator        | 自定义指示器                                                 | function<br />`(currentIndex?: number, allSize?) => React.ReactElement<any>`: number | no       | Android iOS | yes               |                                          |
| renderImage            | 自定义图片组件渲染                                           | function<br />(props: any) => React.ReactElement<any>        | no       | Android iOS | yes               |                                          |
| renderArrowLeft        | 自定义左箭头                                                 | function<br />() => React.ReactElement<any>                  | no       | Android iOS | yes               |                                          |
| renderArrowRight       | 自定义右箭头                                                 | function<br />() => React.ReactElement<any>                  | no       | Android iOS | yes               |                                          |
| onSwipeDown            | 下滑关闭回调函数                                             | function<br />() => void                                     | no       | Android iOS | yes               |                                          |
| footerContainerStyle   | 底部容器自定义样式                                           | object<br />{someStyle: someValue}                           | no       | Android iOS | yes               |                                          |
| backgroundColor        | 组件背景色                                                   | string<br />black                                            | no       | Android iOS | yes               |                                          |
| enableSwipeDown        | 是否启用下滑关闭图片预览。下滑时会触发 onCancel              | boolean                                                      | no       | Android iOS | yes               |                                          |
| swipeDownThreshold     | 触发下滑关闭的阈值                                           | number                                                       | no       | Android iOS | yes               |                                          |
| doubleClickInterval    | 双击间隔时间                                                 | number                                                       | no       | Android iOS | yes               |                                          |
| pageAnimateTime        | 设置页面切换动画时长                                         | number                                                       | no       | Android iOS | yes               |                                          |
| enablePreload          | 是否预加载下一张图片                                         | boolean                                                      | no       | Android iOS | yes               |                                          |
| useNativeDriver        | 动画是否使用[`useNativeDriver`](https://reactnative.dev/docs/animations#using-the-native-driver) | boolean                                                      | no       | Android iOS | yes               |                                          |
| menus                  | 自定义菜单，包含两个方法：`cancel` 隐藏菜单、`saveToLocal` 保存图片到相册 | function<br />({cancel,saveToLocal}) => React.ReactElement<any> | no       | Android iOS | yes               |                                          |
| menuContext            | 自定义菜单上下文数据                                         | object<br />{someKey: someValue}                             | no       | Android iOS | yes               |                                          |

## 5. 静态方法

## 6. API

## 7. 遗留问题

- [x] 本库 CameraRoll.saveToCameraRoll 还未完全 HarmonyOS 化，暂不支持调起相册 （已解决）[issues#1](https://github.com/react-native-oh-library/react-native-image-viewer/issues/1)
- [x] 本库依赖 react-native-image-pan-zoom ,enableImageZoom属性还未完全 HarmonyOS 化（已解决）[issues#2](https://github.com/react-native-oh-library/react-native-image-viewer/issues/2)
- [x] 本库依赖 react-native-image-pan-zoom ,长按触发框架图片拖拽，应用崩溃（已解决）[issues#3](https://github.com/react-native-oh-library/react-native-image-viewer/issues/3)

## 8. 其他

## 9. 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/ascoders/react-native-image-viewer/blob/master/LICENSE) ，请自由地享受和参与开源。


