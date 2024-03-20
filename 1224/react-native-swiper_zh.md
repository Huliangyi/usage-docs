> 模板版本：v1.6.0

<p align="center">
  <h1 align="center"> <code>react-native-swiper</code> </h1>
</p>
<p align="center">
    <a href="https://github.com/facebook/prop-types/blob/v15.8.1/LICENSE">
        <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License" />
    </a>
</p>


> [!tip] [Github 地址](https://github.com/leecade/react-native-swiper)

## 安装与使用

#### **npm**

```bash
npm i react-native-swiper --save
```

#### **yarn**

```bash
yarn add react-native-swiper
```

<!-- tabs:end -->

下面的代码展示了这个库的基本使用场景：

```js
import React, { Component } from 'react'
import { AppRegistry, StyleSheet, Text, View } from 'react-native'

import Swiper from 'react-native-swiper'

const styles = StyleSheet.create({
  wrapper: {},
  slide1: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
    backgroundColor: '#9DD6EB'
  },
  slide2: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
    backgroundColor: '#97CAE5'
  },
  slide3: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
    backgroundColor: '#92BBD9'
  },
  text: {
    color: '#fff',
    fontSize: 30,
    fontWeight: 'bold'
  }
})

export default class SwiperComponent extends Component {
  render() {
    return (
      <Swiper style={styles.wrapper} showsButtons={true}>
        <View style={styles.slide1}>
          <Text style={styles.text}>Hello Swiper</Text>
        </View>
        <View style={styles.slide2}>
          <Text style={styles.text}>Beautiful</Text>
        </View>
        <View style={styles.slide3}>
          <Text style={styles.text}>And simple</Text>
        </View>
      </Swiper>
    )
  }
}

AppRegistry.registerComponent('myproject', () => SwiperComponent)
```

### 兼容性

在下述版本验证通过:

1. RNOH：0.72.11; SDK：OpenHarmony(api11) 4.1.0.53; IDE：DevEco Studio 4.1.3.412; ROM：2.0.0.52;
2. RNOH：0.72.13; SDK：HarmonyOS NEXT Developer Preview1; IDE：DevEco Studio 4.1.3.500; ROM：2.0.0.58;

#### 属性

##### 基础

| 名称           | 说明                    | 类型     | 默认值          | 鸿蒙支持 |
| -------------- | ----------------------- | -------- | --------------- | -------- |
| horizontal     | 轮播组件横向滚动        | boolean  | true            | yes      |
| loop           | 设置为false禁止循环滚动 | boolean  | true            | yes      |
| index          | 轮播组件初始索引位置    | number   | 0               | yes      |
| showsButtons   | 设置为true显示控制按钮  | boolean  | false           | yes      |
| autoplay       | 设置为true会自动播放    | boolean  | false           | yes      |
| onIndexChanged | 滑动索引变化时调用      | function | (index) => null | yes      |

##### 自定义属性

| 名称              | 说明                                    | 类型    | 默认值                | 鸿蒙支持 |
| ----------------- | --------------------------------------- | ------- | --------------------- | -------- |
| width             | 如果没有指定默认是全屏                  | number  | -                     | yes      |
| height            | 如果没有指定默认是全屏                  | number  | -                     | yes      |
| style             | 添加自定义样式                          | object  | {...}                 | yes      |
| containerStyle    | 添加自定义样式                          | object  | {...}                 | yes      |
| loadMinimal       | 是否只加载当前索引位置的轮播子组件      | boolean | false                 | yes      |
| loadMinimalSize   | 配合loadMinimal使用，可加载的子组件数量 | number  | 1                     | yes      |
| loadMinimalLoader | 当轮播子组件不加载时候的默认显示组件    | element | <ActivityIndicator /> | yes      |

##### 分页

| 名称             | 说明                         | 类型     | 默认值                                                       | 鸿蒙支持 |
| ---------------- | ---------------------------- | -------- | ------------------------------------------------------------ | -------- |
| showsPagination  | 设置为true显示分页标记       | boolean  | true                                                         | yes      |
| paginationStyle  | 自定义分页样式去覆盖默认样式 | style    | {...}                                                        | yes      |
| renderPagination | 自定义如果显示分页样式       | function | -                                                            | yes      |
| dot              | 允许自定义dot组件            | element  | <View style={{backgroundColor:'rgba(0,0,0,.2)',  <br />width: 8, height: 8,borderRadius: 4, <br />marginLeft: 3, marginRight: 3, <br />marginTop: 3, marginBottom: 3,}} /> | yes      |
| activeDot        | 允许自定义active-dot组件     | element  | <View style={{backgroundColor: '#007aff', <br />width: 8, height: 8, borderRadius: 4, <br />marginLeft: 3, marginRight: 3, <br />marginTop: 3, marginBottom: 3,}} /> | yes      |
| dotStyle         | 允许自定义dotstyle           | object   | -                                                            | yes      |
| dotColor         | 允许自定义dotstyle           | string   | -                                                            | yes      |
| activeDotColor   | 允许自定义activeDot          | string   | -                                                            | yes      |
| activeDotStyle   | 允许自定义activeDot          | object   | -                                                            | yes      |

##### 自动播放

| 名称              | 说明                          | 类型    | 默认值 | 鸿蒙支持 |
| ----------------- | ----------------------------- | ------- | ------ | -------- |
| autoplay          | 默认自动播放                  | boolean | true   | yes      |
| autoplayTimeout   | 自动播放延迟时间（默认2.5秒） | number  | 2.5    | yes      |
| autoplayDirection | 循环自动播放                  | boolean | true   | yes      |

##### 控制按钮

| 名称               | 说明                     | 类型    | 默认值                                                       | 鸿蒙支持 |
| ------------------ | ------------------------ | ------- | ------------------------------------------------------------ | -------- |
| showsButtons       | 设置为true，显示控制按钮 | boolean | true                                                         | yes      |
| buttonWrapperStyle | 自定义buttonWrapper样式  | style   | {backgroundColor: 'transparent', flexDirection: 'row', <br />position: 'absolute', top: 0, left: 0, flex: 1, <br />paddingHorizontal: 10, paddingVertical: 10, <br />justifyContent: 'space-between', alignItems: 'center'} | yes      |
|                    |                          |         |                                                              |          |
|                    |                          |         |                                                              |          |



## 遗留问题

## 其他

## 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/facebook/prop-types/blob/v15.8.1/LICENSE) ，请自由地享受和参与开源。
