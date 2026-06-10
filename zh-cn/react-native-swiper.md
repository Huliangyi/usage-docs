> 文档模板：v0.4.1

# <center>@react-native-oh-tpl/react-native-swiper</center>

本项目基于 [react-native-swiper](https://github.com/leecade/react-native-swiper) 开发。

| 三方库名称    | 三方库版本    | 发布信息     | 支持RN版本    | Autolink     | 编译API版本     | 社区基线版本    | npm地址                |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-swiper | ~ 1.6.0-0.61.1    | [Github Releases](https://github.com/react-native-oh-library/react-native-swiper/releases}) | 0.61.* | 否 | API12+ | 1.6.0 | [Npm Address](https://www.npmjs.com/package/react-native-swiper) |

## 简介

react-native-swiper是React Native中流行的轮播组件，用于创建可滑动的页面视图。它支持水平/垂直滑动、循环播放、自定义动画等功能，常用于图片展示、引导页和内容切换场景。提供简单API实现触摸滑动效果。<br/>

## 下载安装

使用RNOH0.61框架的工程需要根据该文档配置，RNOH0.61框架指导文档：https://gitcode.com/CPF-RN/usage-docs/blob/br_rnoh0.61/zh-cn/rnoh0.61_usage.md

进入到工程目录并输入以下命令：

**npm**

```bash
npm i @react-native-ohos/react-native-swiper --save
```

**yarn**

```bash
yarn add @react-native-ohos/react-native-swiper
```

## 约束与限制

### 兼容性

本文档内容基于以下版本验证通过：

1. RNOH: 0.61; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

## 使用示例

下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名为 `react-native-swiper`。

```javascript
import React, { Component } from "react";
import { AppRegistry, StyleSheet, Text, View } from "react-native";

import Swiper from "react-native-swiper";

const styles = StyleSheet.create({
  wrapper: {},
  slide1: {
    flex: 1,
    justifyContent: "center",
    alignItems: "center",
    backgroundColor: "#9DD6EB",
  },
  slide2: {
    flex: 1,
    justifyContent: "center",
    alignItems: "center",
    backgroundColor: "#97CAE5",
  },
  slide3: {
    flex: 1,
    justifyContent: "center",
    alignItems: "center",
    backgroundColor: "#92BBD9",
  },
  text: {
    color: "#fff",
    fontSize: 30,
    fontWeight: "bold",
  },
});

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
    );
  }
}

AppRegistry.registerComponent("myproject", () => SwiperComponent);
```

## 使用说明

### 支持的滚动事件使用
```javascript
import Swiper from 'react-native-swiper'

    <Swiper
      ref={swiper}
      containerStyle={styles.wrapper}
      index={0}
      showsButtons
      onTouchStart={e => {
        setEnable(222)

      }}
      onTouchEnd={e => {
        setEnable(333)
   
      }}
      onScrollBeginDrag={
        e => {
          setEnable(9999)
       
        }
      }
      onTouchStartCapture={e => {
        setIndex(444)
      
      }}
      onMomentumScrollEnd={e => {
        setEnable(5555)
       
      }}
    >
```


## 接口说明

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

#### 基础属性

| 名称                           | 参数类型          | 必填          | 平台   | HarmonyOS平台支持    | 描述 |
| :------------- | ------------------------------------------------------------ | :------: | :-------------: | -------- | ----------------- |
| horizontal | bool | true | All | YES | 如果为 true，滚动视图的子元素将横向排成一行，而非纵向排成一列 |
| loop | bool | true | All | YES | 设置为 false 可禁用无限循环模式 |
| index | number | 0 | All | YES | 初始轮播项的索引值 |
| showsButtons | bool | false | All | YES | 设置为 true 显示控制按钮 |
| autoplay | bool | false | All | YES | 设置为 true 开启自动播放模式 |
| onIndexChanged | func | (index) => null | All | YES | 用户滑动时触发，会返回新的索引值 |

#### 自定义基础样式与内容

| 名称                           | 参数类型          | 必填          | 平台   | HarmonyOS平台支持    | 描述 |
| :---------------- | :----------------------------------------------------------- | :-------: | :---------------------: | -------- | ----------------- |
| width | number | - | All | YES | 未指定时默认通过 flex: 1 开启全屏模式 |
| height | number | - | All | YES | 未指定时默认通过 flex: 1 开启全屏模式 |
| style | style | {...} | All | YES | 查看源码中的默认样式 |
| containerStyle | style | {...} | All | YES | 查看源码中的默认容器样式 |
| loadMinimal | bool | false | All | YES | 仅加载当前索引对应的轮播项，以及前后各 loadMinimalSize 个轮播项 |
| loadMinimalSize | number | 1 | All | YES | 参考 loadMinimal 属性说明 |
| loadMinimalLoader | element | <ActivityIndicator /> | All | YES | 自定义轮播项未加载时显示的加载组件 |

#### 分页指示器

| 名称                           | 参数类型          | 必填          | 平台   | HarmonyOS平台支持    | 描述 |
| :--------------- | :----------------------------------------------------- | :--------: | :---------------------------: | -------- | ----------------- |
| showsPagination  |   `bool`   |                             true                             | All      | YES               | 设置为 `true` 显示分页指示器 |
| paginationStyle  |  `style`   |                            {...}                             | All      | YES               | 自定义样式将与默认样式合并 |
| renderPagination | `function` |                              -                               | All      | YES               | 完全控制分页指示器的渲染方式，接收三个参数（index、total、context），示例：用数字代替圆点 |
| dot              | `element`  | `<View style={{backgroundColor:'rgba(0,0,0,.2)', width: 8, height: 8,borderRadius: 4, marginLeft: 3, marginRight: 3, marginTop: 3, marginBottom: 3,}} />` | All      | YES               | 允许自定义分页点元素 |
| activeDot        | `element`  | `<View style={{backgroundColor: '#007aff', width: 8, height: 8, borderRadius: 4, marginLeft: 3, marginRight: 3, marginTop: 3, marginBottom: 3,}} />` | All      | YES               | 允许自定义激活状态分页点元素 |
| dotStyle         |  `object`  |                              -                               | All      | YES               | 允许自定义分页点元素样式 |
| dotColor         |  `string`  |                              -                               | All      | YES               | 允许自定义分页点元素颜色 |
| activeDotColor   |  `string`  |                              -                               | All      | YES               | 允许自定义激活状态分页点元素颜色 |
| activeDotStyle   |  `object`  |                              -                               | All      | YES               | 允许自定义激活状态分页点元素样式 |

#### 自动播放

| 名称                           | 参数类型          | 必填          | 平台   | HarmonyOS平台支持    | 描述 |
| :---------------- | :----------------------------------------------- | :------: | :-----: | -------- | ----------------- |
| autoplay | bool | true | All | YES | 设置为 true 开启自动播放模式 |
| autoplayTimeout | number | 2.5 | All | YES | 自动播放切换间隔时间（单位：秒） |
| autoplayDirection | bool | true | All | YES | 自动循环方向控制 |

#### 控制按钮

| 名称                           | 参数类型          | 必填          | 平台   | HarmonyOS平台支持    | 描述 | 备注 |
| :----------------- | :--------------------------: | :-------: | :---------------------------- | -------- | ----------------- | ------ |
| showsButtons       |                                                                                                    true                                                                                                     |  `bool`   | All      | YES               | 设置为 `true` 显示控制按钮 | --     |
| buttonWrapperStyle | `{backgroundColor: 'transparent', flexDirection: 'row', position: 'absolute', top: 0, left: 0, flex: 1, paddingHorizontal: 10, paddingVertical: 10, justifyContent: 'space-between', alignItems: 'center'}` |  `style`  | All      | YES               | 自定义样式 | --     |
| nextButton         |                                                                                 `<Text style={styles.buttonText}>›</Text>`                                                                                  | `element` | All      | YES               | 允许自定义下一页按钮 | --     |
| prevButton         |                                                                                 `<Text style={styles.buttonText}>‹</Text>`                                                                                  | `element` | All      | YES               | 允许自定义上一页按钮 | --     |

#### 子组件属性

| 名称                     | 参数类型          | 必填          | 平台   | HarmonyOS平台支持    | 描述 |
| :---- | :------------- | :-------: | :----------------------------------: | -------- | ----------------- |
| style | style | {...} | All | YES | 自定义样式将与默认样式合并 |
| title | element | {<Text numberOfLines={1}>...</Text>} | All | YES | 未传入该参数时将不渲染标题 |

####  `<ScrollView />`的基础属性

| 名称                           | 参数类型          | 必填          | 平台   | HarmonyOS平台支持    | 描述 | 备注 |
| :---------------------------- | :----------------------------------------- | :----: | :-----: | -------- | ----------------- | --------------------------------- |
| horizontal                       | `bool` |  true   | All      | YES               | 若为 `true`，滚动视图的子元素将横向排列，而非纵向排列 | --                                                           |
| pagingEnabled                    | `bool` |  true   | All      | YES               | 若为 `true`，滚动时会按滚动视图尺寸整页停靠，可用于水平分页 | --                                                           |
| showsHorizontalScrollIndicator   | `bool` |  false  | All      | YES               | 设置为 `true` 显示水平滚动条 | --                                                           |
| showsVerticalScrollIndicator     | `bool` |  false  | All      | YES               | 设置为 `true` 显示垂直滚动条 | --                                                           |
| bounces                          | `bool` |  false  | All      | YES               | 若为 `true`，内容超出滚动视图时滚动到边缘会有弹性效果；为 `false` 则禁用所有弹性效果 | --                                                           |
| scrollsToTop                     | `bool` |  false  | All      | NO                | 若为 `true`，点击状态栏时滚动视图自动滚动到顶部 | 组件属性继承RNOH scrollview,当前RNOH中的scrollsToTop暂时不支持 |
| removeClippedSubviews            | `bool` |  true   | All      | NO                | 若为 `true`，会移除屏幕外的子视图，可提升长列表滚动性能 | 组件属性继承RNOH scrollview,当前RNOH中的removeClippedSubviews暂时不支持 |
| automaticallyAdjustContentInsets | `bool` |  false  | All      | NO                | 设置为 `true` 自动调整内容内边距 | 组件属性继承RNOH scrollview,当前RNOH中的automaticallyAdjustContentInsets暂时不支持 |
| scrollEnabled                    | `bool` |  true   | All      | YES               | 启用/禁用滑动操作 | --                                                           |

> @see: http://facebook.github.io/react-native/docs/scrollview.html

#### 支持的滚动事件

| 名称                           | 参数类型          | 必填          | 平台   | HarmonyOS平台支持    | 描述 |
| :------------------ | :---------------------------------------------------------- | :--------: | :-----------------------: | -------- | ----------------- |
| onScrollBeginDrag   | `function` | `e` / `state` / `context` | All      | YES               | 开始拖拽滚动时触发 |
| onMomentumScrollEnd | `function` | `e` / `state` / `context` | All      | YES               | 滚动惯性动画结束时触发 |
| onTouchStartCapture | `function` | `e` / `state` / `context` | All      | YES               | 触摸开始捕获阶段触发 |
| onTouchStart        | `function` | `e` / `state` / `context` | All      | YES               | 触摸开始冒泡阶段触发 |
| onTouchEnd          | `function` | `e` / `state` / `context` | All      | YES               | 触摸结束时触发 |
| onResponderRelease  | `function` | `e` / `state` / `context` | All      | YES               | 触摸响应释放时触发 |

> 注意：每个ScrollResponder都注入了两个参数：state和context，你可以从params中获取state和context（引用swiper的this），例如：

```jsx
var swiper = React.createClass({
  _onMomentumScrollEnd: function (e, state, context) {
    console.log(state, context.state)
  },
  render: function() {
    return (
      <Swiper style={styles.wrapper}
      onMomentumScrollEnd ={this._onMomentumScrollEnd}
     ...
      </Swiper>
    )
  }
})
```

### 方法

#### 滚动到(index, animated)

| 名称                           | 参数类型          | 必填          | 平台   | HarmonyOS平台支持    | 描述 |
| :------- | :----------- | :------: | :---------: | -------- | ----------------- |
| index    | `number` | `undefined` | All      | YES               | 偏移索引 |
| animated |  `bool`  |   `true`    | All      | YES               | 偏移索引（是否开启动画） |

### 遗留问题

- [ ] 组件属性继承RNOH scrollview,当前RNOH中的scrollsToTop暂时不支持
- [ ] 组件属性继承RNOH scrollview,当前RNOH中的removeClippedSubviews暂时不支持
- [ ] 组件属性继承RNOH scrollview,当前RNOH中的automaticallyAdjustContentInsets暂时不支持
- [ ] 组件轮播图RNOH版本为0.72.13暂时有不居中问题，在RNOH版本为0.72.19上解决

## 其他

## 目录结构
````
/react-native-swiper  # 项目根目录
├── example  # 示例工程
├── harmony              # 鸿蒙适配代码
│    └─ .gitkeep         # 主程序   
├── index.js  # 入口文件 
├── README.md  # 安装使用方法
                 
````

## 贡献代码

使用过程中发现任何问题都可以提交 [Issue](https://github.com/react-native-oh-library/react-native-swiper/issues)，当然，也非常欢迎提交 [PR](https://github.com/react-native-oh-library/react-native-swiper/pulls) 。

## 开源协议

本项目基于 [MIT License](https://github.com/leecade/react-native-swiper/blob/master/LICENSE) ，请自由地享受和参与开源。