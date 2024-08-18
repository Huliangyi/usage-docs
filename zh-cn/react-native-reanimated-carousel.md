> 模板版本：v0.2.2

<p align="center">
  <h1 align="center"> <code>react-native-reanimated-carousel</code> </h1>
</p>
<p align="center">
     <a href="https://github.com/dohooo/react-native-reanimated-carousel/blob/main/README.md">
        <img src="https://img.shields.io/badge/platforms-android%20%7C%20ios%20%7C%20harmony%20-lightgrey.svg" alt="Supported platforms" />
    </a>
    <a href="https://github.com/dohooo/react-native-reanimated-carousel/blob/main/LICENSE>">
        <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License" />
    </a>
</p>

> [!TIP] [Github 地址](https://github.com/dohooo/react-native-reanimated-carousel)

## 安装与使用

进入到工程目录并输入以下命令：

<!-- tabs:start -->

#### **yarn**

```bash
yarn add react-native-reanimated-carousel@^3.5.1
```

#### **npm**

```bash
npm install react-native-reanimated-carousel@^3.5.1
```

<!-- tabs:end -->

下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名不变。

```js
import * as React from "react";
import type { ICarouselInstance } from "react-native-reanimated-carousel";
import Carousel from "react-native-reanimated-carousel";
import { View, Text, Button } from "react-native";
import { useSharedValue } from "react-native-reanimated";


export function ReanimaDemo() {
  const scrollOffsetValue = useSharedValue<number>(1);
  const [data, setData] = React.useState([...new Array(4).keys()]);
  const [value, setValue] = React.useState(0);
  const ref = React.useRef<ICarouselInstance>(null);

  return (
    <View>
      <Carousel
        vertical={false}
        width={300}
        height={300 / 2}
        loop
        enabled // Default is true, just for demo
        ref={ref}
        defaultScrollOffsetValue={scrollOffsetValue}
        testID={"xxx"}
        style={{ width: "100%" }}
        data={data}
        onSnapToItem={index => setValue(index)}
        renderItem={({ index }) => {
          return <View
            key={index}
            style={{
              width: 300,
              height: 300 / 2,
              backgroundColor: "skyblue",
              justifyContent: "center",
              alignItems: "center",
            }}
          >
            <Text style={{ fontSize: 20, color: "white" }}>
              {`slide${value + 1}`}
            </Text>
          </View>
        }}
      />
      <View
        style={{
          marginTop: 20,
          backgroundColor: "#26292E",
          borderRadius: 50,
          paddingLeft: 20,
          paddingRight: 20,
          padding: 10,
        }}>
        <Button
          title="Change the data length to 5"
          onPress={() => {
            setData([...new Array(5).keys()]);
          }}
        />
      </View>

      <View
        style={{
          marginTop: 20,
          backgroundColor: "#26292E",
          borderRadius: 50,
          paddingLeft: 20,
          paddingRight: 20,
          padding: 10,
        }}>
        <Button
          title="prev"
          onPress={() => {
            ref.current?.scrollTo({ count: -1, animated: true });
          }}
        />
      </View>
      <View
        style={{
          marginTop: 20,
          backgroundColor: "#26292E",
          borderRadius: 50,
          paddingLeft: 20,
          paddingRight: 20,
          padding: 10,
        }}>
        <Button
          title="next"
          onPress={() => {
            ref.current?.scrollTo({ count: 1, animated: true });
          }}
        />
      </View>
    </View>
  );
}

```

## Link

本库 HarmonyOS 侧实现依赖@react-native-oh-tpl/react-native-reanimated 的原生端代码，如已在 HarmonyOS 工程中引入过该库，则无需再次引入，可跳过本章节步骤，直接使用。

如未引入请参照[@react-native-oh-tpl/react-native-reanimated 文档](/zh-cn/react-native-reanimated.md#link)进行引入

本库 HarmonyOS 侧实现依赖@react-native-oh-tpl/react-native-gesture-handler 的原生端代码，如已在 HarmonyOS 工程中引入过该库，则无需再次引入，可跳过本章节步骤，直接使用。

如未引入请参照[@react-native-oh-tpl/react-native-gesture-handler 文档](/zh-cn/react-native-gesture-handler.md#link)进行引入

## 约束与限制

## 兼容性

在下述版本验证通过:

1. RNOH：0.72.28; SDK：HarmonyOS-NEXT-DB2; IDE：DevEco Studio 5.0.3.500; ROM：205.0.0.35;

## API

> [!tip] "Platform"列表示该属性在原三方库上支持的平台。

> [!tip] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

| Name                     | Description                                                           | Type | Required | Platform | HarmonyOS Support |
| ------------------------ | -------------------------------------------------------------- | -------- | -------- | -------- | ----------------- |
| data                     | 要显示的数据数组                                               | array    | yes      | Android/iOS      | yes               |
| renderItem               | 渲染每个项目的函数。接收一个参数 index，表示当前项的索引       | function     | yes      | Android/iOS      | yes               |
| loop                     | 是否循环播放                                                   | boolean  | yes      | Android/iOS      | yes               |
| enabled                  | 是否启用轮播图功能                                             | boolean  | yes      | Android/iOS      | yes               |
| autoPlay                 | 是否自动播放                                                   | boolean  | yes      | Android/iOS      | yes               |
| autoPlayInterval         | 自动播放的时间间隔（以毫秒为单位）                             | number   | yes      | Android/iOS      | yes               |
| defaultScrollOffsetValue | 初始滚动偏移值                                                 | number   | yes      | Android/iOS      | yes               |
| onScrollStart            | 滚动开始时的回调函数                                           | function     | yes      | Android/iOS      | yes               |
| onScrollEnd              | 滚动结束时的回调函数                                           | function     | yes      | Android/iOS      | yes               |
| onSnapToItem             | 切换到新项目时的回调函数。接收一个参数 index，表示新项目的索引 | function     | yes      | Android/iOS      | yes               |
| pagingEnabled            | 是否启用分页滚动                                               | boolean  | yes      | Android/iOS      | yes               |
| scrollTo                 | 滚动到指定项的方法                                             | function     | yes      | Android/iOS      | yes               |

## 遗留问题

## 其他

## 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/dohooo/react-native-reanimated-carousel/blob/main/LICENSE) ，请自由地享受和参与开源。