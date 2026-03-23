> 模板版本：v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-swipe-list-view</code> </h1>
</p>

本项目基于 [react-native-swipe-list-view](https://github.com/jemise111/react-native-swipe-list-view) 开发。

版本所属关系如下：

| 三方库名称    | 三方库版本         | 发布信息     | 支持RN版本    | Autolink     | 编译API版本     | 社区基线版本    | npm地址                |
| ------------ |---------------| ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-swipe-list-view | ~ 3.3.0       | [Github Releases](https://github.com/react-native-oh-library/react-native-swipe-list-view/releases) | 0.77/0.82 | 否 | API12+ | 3.2.9 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-swipe-list-view) | 
| @react-native-oh-tpl/react-native-swipe-list-view | ~ 3.2.9-0.0.2 | [Github Releases](https://github.com/react-native-oh-library/react-native-swipe-list-view/releases) | 0.72 | 否 | API12+ | 3.2.9 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-swipe-list-view) | 

## 1. 安装与使用

进入到工程目录并输入以下命令：

<!-- tabs:start -->

#### npm

```bash
# 0.72
npm install @react-native-oh-tpl/react-native-swipe-list-view

# 0.77/0.82
npm install @react-native-ohos/react-native-swipe-list-view
```

#### yarn

```bash
# 0.72
yarn add @react-native-oh-tpl/react-native-swipe-list-view

# 0.77/0.82 
yarn add @react-native-ohos/react-native-swipe-list-view
```

<!-- tabs:end -->

下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名不变。

```tsx
import { SwipeListView } from 'react-native-swipe-list-view';

//... note: your data array objects MUST contain a key property
//          or you must pass a keyExtractor to the SwipeListView to ensure proper functionality
//          see: https://reactnative.dev/docs/flatlist#keyextractor

  this.state.listViewData = Array(20)
    .fill("")
    .map((_, i) => ({ key: `${i}`, text: `item #${i}` }));

//...
render() {
    return (
        <SwipeListView
            data={this.state.listViewData}
            renderItem={ (data, rowMap) => (
                <View style={styles.rowFront}>
                    <Text>I am {data.item.text} in a SwipeListView</Text>
                </View>
            )}
            renderHiddenItem={ (data, rowMap) => (
                <View style={styles.rowBack}>
                    <Text>Left</Text>
                    <Text>Right</Text>
                </View>
            )}
            leftOpenValue={75}
            rightOpenValue={-75}
        />
    )
}
```

完整使用案例如下：

```jsx
import React, { useState } from "react";
import {
  StyleSheet,
  Text,
  TouchableOpacity,
  TouchableHighlight,
  View,
} from "react-native";

import { SwipeListView } from "react-native-swipe-list-view";

export default function Basic() {
  const [listData, setListData] = useState(
    Array(20)
      .fill("")
      .map((_, i) => ({ key: `${i}`, text: `item #${i}` })),
  );

  const closeRow = (rowMap, rowKey) => {
    if (rowMap[rowKey]) {
      rowMap[rowKey].closeRow();
    }
  };

  const deleteRow = (rowMap, rowKey) => {
    closeRow(rowMap, rowKey);
    const newData = [...listData];
    const prevIndex = listData.findIndex((item) => item.key === rowKey);
    newData.splice(prevIndex, 1);
    setListData(newData);
  };

  const onRowDidOpen = (rowKey) => {
    console.log("This row opened", rowKey);
  };

  const renderItem = (data) => (
    <TouchableHighlight
      onPress={() => console.log("You touched me")}
      style={styles.rowFront}
      underlayColor={"#AAA"}
    >
      <View>
        <Text>I am {data.item.text} in a SwipeListView</Text>
      </View>
    </TouchableHighlight>
  );

  const renderHiddenItem = (data, rowMap) => (
    <View style={styles.rowBack}>
      <Text>Left</Text>
      <TouchableOpacity
        style={[styles.backRightBtn, styles.backRightBtnLeft]}
        onPress={() => closeRow(rowMap, data.item.key)}
      >
        <Text style={styles.backTextWhite}>Close</Text>
      </TouchableOpacity>
      <TouchableOpacity
        style={[styles.backRightBtn, styles.backRightBtnRight]}
        onPress={() => deleteRow(rowMap, data.item.key)}
      >
        <Text style={styles.backTextWhite}>Delete</Text>
      </TouchableOpacity>
    </View>
  );

  return (
    <View style={styles.container}>
      <SwipeListView
        data={listData}
        renderItem={renderItem}
        renderHiddenItem={renderHiddenItem}
        leftOpenValue={75}
        rightOpenValue={-150}
        previewRowKey={"0"}
        previewOpenValue={-40}
        previewOpenDelay={3000}
        onRowDidOpen={onRowDidOpen}
      />
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    backgroundColor: "white",
    flex: 1,
  },
  backTextWhite: {
    color: "#FFF",
  },
  rowFront: {
    alignItems: "center",
    backgroundColor: "#CCC",
    borderBottomColor: "black",
    borderBottomWidth: 1,
    justifyContent: "center",
    height: 50,
  },
  rowBack: {
    alignItems: "center",
    backgroundColor: "#DDD",
    flex: 1,
    flexDirection: "row",
    justifyContent: "space-between",
    paddingLeft: 15,
  },
  backRightBtn: {
    alignItems: "center",
    bottom: 0,
    justifyContent: "center",
    position: "absolute",
    top: 0,
    width: 75,
  },
  backRightBtnLeft: {
    backgroundColor: "blue",
    right: 75,
  },
  backRightBtnRight: {
    backgroundColor: "red",
    right: 0,
  },
});
```

## 2. 约束与限制

### 2.1. 兼容性

本文档内容基于以下版本验证通过：

1. RnoH: 0.72.96; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
2. RnoH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
3. RnoH: 0.82.1; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

## 3. 属性

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

**SwipeListView**

| Name                                 | Description                                                                                                                                                                                                                                                                                                                                                                                      | Type     | Required | Platform      | HarmonyOS Support |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------- | -------- | ------------- | ----------------- |
| data                                 | 传递给 `renderItem` 和 `renderHiddenItem` 函数的对象列表。每个项目必须包含唯一的 `key` 属性，或者必须实现 `keyExtractor` 以确保完整功能。                                                                                                                                                                                              | array    | yes      | Android iOS | yes               |
| useSectionList                       | 使用 React Native 的 `SectionList` 渲染列表                                                                                                                                                                                                                                                                                                                                                     | bool     | no       | Android iOS | yes               |
| renderItem                           | 如何在 FlatList 中渲染一行。应返回有效的 React 元素。                                                                                                                                                                                                                                                                                                                                           | func     | yes      | Android iOS | yes               |
| renderHiddenItem                     | 如何在 FlatList 中渲染隐藏行（渲染在行后面）。应返回有效的 React 元素。除非 `renderItem` 返回 `<SwipeRow>`，否则这是必需的（请参阅 [Per Row Behavior](https://github.com/jemise111/react-native-swipe-list-view/blob/master/docs/per-row-behavior.md)）。                                                                                                         | func     | yes      | Android iOS | yes               |
| leftOpenValue                        | 向左打开行的 TranslateX 值（正数）                                                                                                                                                                                                                                                                                                                                                               | number   | no       | Android iOS | yes               |
| rightOpenValue                     | 向右打开行的 TranslateX 值（负数）                                                                                                                                                                                                                                                                                                                                                              | number | no       | Android iOS | yes               |
| leftActivationValue                | 触发 onLeftActionStatusChange 的 TranslateX 值（正数）                                                                                                                                                                                                                                                                                                                                           | number | no       | Android iOS  | no                |
| rightActivationValue               | 触发 onRightActionStatusChange 的 TranslateX 值（负数）                                                                                                                                                                                                                                                                                                                                          | number | no       | Android iOS | yes               |
| rightActionValue                   | 手势释放后行将移动到的右操作的 TranslateX 值                                                                                                                                                                                                                                                                                                                                                     | number | no       | Android iOS | yes               |
| initialLeftActionState             | 左操作状态的初始值（默认为 false）                                                                                                                                                                                                                                                                                                                                                              | bool   | no       | Android iOS | yes               |
| initialRightActionState            | 右操作状态的初始值（默认为 false）                                                                                                                                                                                                                                                                                                                                                              | bool   | no       | Android iOS | yes               |
| closeOnRowPress                    | 当按下行时是否关闭打开的行                                                                                                                                                                                                                                                                                                                                                                      | bool   | no       | Android iOS | yes               |
| closeOnRowOpen                     | 当打开另一行时是否关闭打开的行                                                                                                                                                                                                                                                                                                                                                                  | bool   | no       | Android iOS | yes               |
| closeOnRowBeginSwipe               | 当行开始滑动打开时是否关闭打开的行                                                                                                                                                                                                                                                                                                                                                              | bool   | no       | Android iOS | yes               |
| closeOnScroll                      | 当 listView 开始滚动时是否关闭打开的行                                                                                                                                                                                                                                                                                                                                                           | bool   | no       | Android iOS | yes               |
| disableLeftSwipe                   | 禁用向左滑动行的能力                                                                                                                                                                                                                                                                                                                                                                            | bool   | no       | Android iOS | yes               |
| disableRightSwipe                  | 禁用向右滑动行的能力                                                                                                                                                                                                                                                                                                                                                                            | bool   | no       | Android iOS | yes               |
| stopLeftSwipe                      | 向左停止行的 TranslateX 值（正数）。此数字是对应于 leftOpenValue 的停止值（当行向右滑动时）                                                                                                                                                                                                                                      | number | no       | Android iOS | yes               |
| stopRightSwipe                     | 向右停止行的 TranslateX 值（负数）。此数字是对应于 rightOpenValue 的停止值（当行向左滑动时）                                                                                                                                                                                                                                     | number | no       | Android iOS | yes               |
| directionalDistanceChangeThreshold | 更改行的灵敏度                                                                                                                                                                                                                                                                                                                                                                                  | number | no       | Android iOS | yes               |
| swipeToOpenPercent                 | 用户需要滑动超过左/右 openValue 的百分之多少才能触发行打开。                                                                                                                                                                                                                                                                                                                                     | number | no       | Android iOS | yes               |
| swipeToClosePercent                | 用户需要滑动超过左/右 openValue 的百分之多少才能触发行关闭。                                                                                                                                                                                                                                                                                                                                     | number | no       | Android iOS | yes               |
| swipeToOpenVelocityContribution    | 描述手势的结束速度对滑动是否导致项目关闭或打开的影响程度。速度因子为 0（默认值）意味着速度对滑动是否停留在关闭或打开位置没有影响，只会考虑 swipeToOpenPercent。此属性的理想值通常在 5 到 15 之间。                                                                                                                                                                                 | number | no       | Android iOS | yes               |
| recalculateHiddenLayout            | 启用隐藏行的 onLayout 计算始终运行。默认情况下，为了性能原因，隐藏行大小计算仅在第一个 onLayout 事件上完成。在此处传递 true 将导致在每个 onLayout 事件上运行计算。如果行的大小可能更改，您可能需要这样做。一种情况是具有不同高度行的 SwipeListView 和删除行的选项。                                                                                                                               | bool   | no       | Android iOS | yes               |
| swipeGestureBegan                  | 当滑动行正在动画滑动时调用                                                                                                                                                                                                                                                                                                                                                                       | func   | no       | Android iOS | yes               |
| swipeGestureEnded                  | 当用户结束滑动手势时调用                                                                                                                                                                                                                                                                                                                                                                         | func   | no       | Android iOS | yes               |
| onRowOpen                          | 当滑动行正在动画打开时调用。这有一个 toValue 参数，它是行的新 X 值（在打开后）。这可用于计算行被向哪个方向滑动打开。                                                                                                                                                                                                             | func   | no       | Android iOS | yes               |
| onRowDidOpen                       | 当滑动行动画打开完成时调用                                                                                                                                                                                                                                                                                                                                                                       | func   | no       | Android iOS | yes               |
| onRowClose                         | 当滑动行正在动画关闭时调用                                                                                                                                                                                                                                                                                                                                                                       | func   | no       | Android iOS | yes               |
| onRowDidClose                      | 当滑动行动画关闭完成时调用                                                                                                                                                                                                                                                                                                                                                                       | func   | no       | Android iOS | yes               |
| onLeftActionStatusChange           | 当滑动值超过 leftActivationValue 时调用一次                                                                                                                                                                                                                                                                                                                                                     | func   | no       | Android iOS | yes               |
| onRightActionStatusChange          | 当滑动值超过 rightActivationValue 时调用一次                                                                                                                                                                                                                                                                                                                                                    | func   | no       | Android iOS | yes               |
| onLeftAction                       | 当行移动到 leftActivationValue 时调用                                                                                                                                                                                                                                                                                                                                                            | func   | no       | Android iOS | yes               |
| onRightAction                      | 当行移动到 rightActivationValue 时调用                                                                                                                                                                                                                                                                                                                                                           | func   | no       | Android iOS | yes               |
| onScrollEnabled                    | 当滚动已启用/禁用时调用                                                                                                                                                                                                                                                                                                                                                                          | func   | no       | Android iOS | yes               |
| swipeRowStyle                      | SwipeRow 的父包装 View 的样式                                                                                                                                                                                                                                                                                                                                                                   | object | no       | Android iOS | yes               |
| listViewRef                        | 当设置 ListView ref 并传递 ListView 的 ref 时调用。例如：listViewRef={ ref => this._swipeListViewRef = ref }                                                                                                                                                                                                                                                                                    | func   | no       | Android iOS | yes               |
| previewRowKey                      | 具有此键的行是否应该进行滑出预览以显示列表可滑动                                                                                                                                                                                                                                                                                                                                                 | string | no       | Android iOS | yes               |
| previewDuration                    | 滑出预览动画的持续时间                                                                                                                                                                                                                                                                                                                                                                           | number | no       | Android iOS | yes               |
| previewRepeat                      | 动画是否应该重复                                                                                                                                                                                                                                                                                                                                                                                | bool   | no       | Android iOS | yes               |
| previewRepeatDelay                 | 每次预览重复之间的延迟（以毫秒为单位）                                                                                                                                                                                                                                                                                                                                                          | number | no       | Android iOS | yes               |
| previewOpenValue                   | 滑出预览动画的 TranslateX 值。                                                                                                                                                                                                                                                                                                                                                                  | number | no       | Android iOS | yes               |
| previewOpenDelay                   | 在打开预览行之前添加一些延迟。当您有进入动画时可能有用。                                                                                                                                                                                                                                                                                                                                         | number | no       | Android iOS | yes               |
| friction                           | 打开/关闭动画的摩擦。控制"弹性"/过冲。                                                                                                                                                                                                                                                                                                                                                           | number | no       | Android iOS | yes               |
| tension                            | 打开/关闭动画的张力。控制速度                                                                                                                                                                                                                                                                                                                                                                   | number | no       | Android iOS | yes               |
| restSpeedThreshold                 | 打开/关闭动画的 RestSpeedThreshold。控制速度。                                                                                                                                                                                                                                                                                                                                                   | number | no       | Android iOS | yes               |
| restDisplacementThreshold          | 打开/关闭动画的 RestDisplacementThreshold。控制速度。                                                                                                                                                                                                                                                                                                                                            | number | no       | Android iOS | yes               |
| onSwipeValueChange                 | 每当行的 translateX 值更改时调用的回调                                                                                                                                                                                                                                                                                                                                                           | func   | no       | Android iOS | yes               |
| renderListView                     | 要渲染自定义 ListView 组件，如果您不想使用 ReactNative 的组件。注意：这将调用 renderRow，而不是 renderItem                                                                                                                                                                                                                                                                                     | func   | no       | Android iOS | yes               |
| shouldItemUpdate                   | 确定组件是否应该更新的回调                                                                                                                                                                                                                                                                                                                                                                      | func   | no       | Android iOS | yes               |
| useNativeDriver                    | useNativeDriver: true 用于所有动画                                                                                                                                                                                                                                                                                                                                                               | bool   | no       | Android iOS | yes               |
| onPreviewEnd                       | 行滑动预览完成后运行的回调                                                                                                                                                                                                                                                                                                                                                                       | func   | no       | Android iOS | yes               |


**SwipeRow**

| Name                                 | Description                                                                                                                                                                                                                                                                                                                                                                                      | Type     | Required | Platform      | HarmonyOS Support |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------- | -------- | ------------- | ----------------- |
| closeOnRowPress                    | 当点击行时是否应该关闭该行                                                                                                                                                                                                                                                                                                                                                                       | bool   | no       | Android iOS | yes               |
| directionalDistanceChangeThreshold | 更改行的灵敏度                                                                                                                                                                                                                                                                                                                                                                                  | number | no       | Android iOS | yes               |
| friction                           | 打开/关闭动画的摩擦。控制"弹性"/过冲。 https://facebook.github.io/react-native/docs/animated#spring                                                                                                                                                                                                                              | number | no       | Android iOS | yes               |
| tension                            | 打开/关闭动画的张力。控制速度。 https://facebook.github.io/react-native/docs/animated#spring                                                                                                                                                                                                                                      | number | no       | Android iOS | yes               |
| restSpeedThreshold                 | 打开/关闭动画的 RestSpeedThreshold。控制速度。 https://facebook.github.io/react-native/docs/animated#spring                                                                                                                                                                                                                       | number | no       | Android iOS | yes               |
| restDisplacementThreshold          | 打开/关闭动画的 RestDisplacementThreshold。控制速度。 https://facebook.github.io/react-native/docs/animated#spring                                                                                                                                                                                                                | number | no       | Android iOS | yes               |
| leftOpenValue                      | 向左打开行的 TranslateX 值（正数）                                                                                                                                                                                                                                                                                                                                                               | number | yes      | Android iOS | yes               |
| rightOpenValue                     | 向右打开行的 TranslateX 值（负数）                                                                                                                                                                                                                                                                                                                                                              | number | yes      | Android iOS | yes               |
| leftActivationValue                | 触发 onLeftActionStatusChange 的 TranslateX 值（正数）                                                                                                                                                                                                                                                                                                                                           | number | no       | Android iOS | yes               |
| rightActivationValue               | 触发 onRightActionStatusChange 的 TranslateX 值（负数）                                                                                                                                                                                                                                                                                                                                          | number | no       | Android iOS | yes               |
| initialLeftActionState             | 左操作状态的初始值（默认为 false）                                                                                                                                                                                                                                                                                                                                                              | bool   | no       | Android iOS | yes               |
| initialRightActionState            | 右操作状态的初始值（默认为 false）                                                                                                                                                                                                                                                                                                                                                              | bool   | no       | Android iOS | yes               |
| leftActionValue                    | 手势释放后行将移动到的左操作的 TranslateX 值                                                                                                                                                                                                                                                                                                                                                     | number | no       | Android iOS | yes               |
| rightActionValue                   | 手势释放后行将移动到的右操作的 TranslateX 值                                                                                                                                                                                                                                                                                                                                                     | number | no       | Android iOS | yes               |
| stopLeftSwipe                      | 向左停止行的 TranslateX 值（正数）。此数字是对应于 leftOpenValue 的停止值（当行向右滑动时）                                                                                                                                                                                                                                      | number | no       | Android iOS | yes               |
| stopRightSwipe                     | 向右停止行的 TranslateX 值（负数）。此数字是对应于 rightOpenValue 的停止值（当行向左滑动时）                                                                                                                                                                                                                                     | number | no       | Android iOS | yes               |
| onRowPress                         | 当行被按下时调用。                                                                                                                                                                                                                                                                                                                                                                              | func   | no       | Android iOS | yes               |
| onRowOpen                          | 当行正在动画打开时调用。SwipeListView 使用它来保持对打开行的引用。                                                                                                                                                                                                                                                                                                                              | func   | no       | Android iOS | yes               |
| onRowDidOpen                       | 当行动画打开完成时调用                                                                                                                                                                                                                                                                                                                                                                          | func   | no       | Android iOS | yes               |
| onRowClose                         | 当行正在动画关闭时调用                                                                                                                                                                                                                                                                                                                                                                          | func   | no       | Android iOS | yes               |
| onRowDidClose                      | 当滑动行动画关闭完成时调用                                                                                                                                                                                                                                                                                                                                                                       | func   | no       | Android iOS | yes               |
| onLeftActionStatusChange           | 当滑动值超过 leftActivationValue 时调用一次                                                                                                                                                                                                                                                                                                                                                     | func   | no       | Android iOS | yes               |
| onRightActionStatusChange          | 当滑动值超过 rightActivationValue 时调用一次                                                                                                                                                                                                                                                                                                                                                    | func   | no       | Android iOS | yes               |
| onLeftAction                       | 当行移动到 leftActivationValue 时调用                                                                                                                                                                                                                                                                                                                                                            | func   | no       | Android iOS | yes               |
| onRightAction                      | 当行移动到 rightActivationValue 时调用                                                                                                                                                                                                                                                                                                                                                           | func   | no       | Android iOS | yes               |
| swipeToOpenPercent                 | 用户需要滑动超过左/右 openValue 的百分之多少才能触发行打开。                                                                                                                                                                                                                                                                                                                                     | number | no       | Android iOS | yes               |
| swipeToClosePercent                | 用户需要滑动超过左/右 openValue 的百分之多少才能触发行关闭。                                                                                                                                                                                                                                                                                                                                     | number | no       | Android iOS | yes               |
| setScrollEnabled                   | SwipeListView 用于在滚动事件时关闭行。您不需要显式使用此属性。                                                                                                                                                                                                                                                                                                                                 | func   | no       | Android iOS | yes               |
| disableLeftSwipe                   | 禁用向左滑动行的能力                                                                                                                                                                                                                                                                                                                                                                            | bool   | no       | Android iOS | yes               |
| disableRightSwipe                  | 禁用向右滑动行的能力                                                                                                                                                                                                                                                                                                                                                                            | bool   | no       | Android iOS | yes               |
| recalculateHiddenLayout            | 启用隐藏行的 onLayout 计算始终运行                                                                                                                                                                                                                                                                                                                                                              | bool   | no       | Android iOS | yes               |
| style                              | SwipeRow 的父包装 View 的样式                                                                                                                                                                                                                                                                                                                                                                   | object | yes      | Android iOS | yes               |
| preview                            | 行是否应该进行滑出预览以显示它可滑动                                                                                                                                                                                                                                                                                                                                                           | bool   | no       | Android iOS | yes               |
| previewDuration                    | 滑出预览动画的持续时间                                                                                                                                                                                                                                                                                                                                                                           | number | no       | Android iOS | yes               |
| previewRepeat                      | 动画是否应该重复                                                                                                                                                                                                                                                                                                                                                                                | bool   | no       | Android iOS | yes               |
| previewRepeatDelay                 | 每次预览重复之间的延迟（以毫秒为单位）                                                                                                                                                                                                                                                                                                                                                          | number | no       | Android iOS | yes               |
| previewOpenValue                   | 滑出预览动画的 TranslateX 值                                                                                                                                                                                                                                                                                                                                                                     | number | no       | Android iOS | yes               |
| onSwipeValueChange                 | 每当行的 translateX 值更改时调用的回调                                                                                                                                                                                                                                                                                                                                                           | func   | no       | Android iOS | yes               |
| swipeGestureBegan                  | 当行正在动画滑动时调用                                                                                                                                                                                                                                                                                                                                                                           | func   | no       | Android iOS | yes               |
| swipeGestureEnded                  | 当用户结束滑动手势时调用                                                                                                                                                                                                                                                                                                                                                                         | func   | no       | Android iOS | yes               |
| swipeToOpenVelocityContribution    | 描述手势的结束速度对滑动是否导致项目关闭或打开的影响程度。速度因子为 0（默认值）意味着速度对滑动是否停留在关闭或打开位置没有影响，只会考虑 swipeToOpenPercent。此属性的理想值通常在 5 到 15 之间。                                                                                                                                                                                 | number | no       | Android iOS | yes               |
| shouldItemUpdate                   | 确定组件是否应该更新的回调                                                                                                                                                                                                                                                                                                                                                                      | func   | no       | Android iOS | yes               |
| forceCloseToLeftThreshold          | 触发强制关闭行到左端的 TranslateX 量（非值！）阈值（正数）                                                                                                                                                                                                                                                                                                                                       | number | no       | Android iOS | yes               |
| forceCloseToRightThreshold         | 触发强制关闭行到右端的 TranslateX 量（非值！）阈值（正数）                                                                                                                                                                                                                                                                                                                                       | number | no       | Android iOS | yes               |
| onForceCloseToLeft                 | 当行正在强制关闭到左端时调用的回调                                                                                                                                                                                                                                                                                                                                                               | func   | no       | Android iOS | yes               |
| onForceCloseToRight                | 当行正在强制关闭到右端时调用的回调                                                                                                                                                                                                                                                                                                                                                               | func   | no       | Android iOS | yes               |
| onForceCloseToLeftEnd              | 当行已完成强制关闭到左端时调用的回调                                                                                                                                                                                                                                                                                                                                                             | func   | no       | Android iOS | yes               |
| onForceCloseToRightEnd             | 当行已完成强制关闭到右端时调用的回调                                                                                                                                                                                                                                                                                                                                                             | func   | no       | Android iOS | yes               |
| useNativeDriver                    | useNativeDriver: true 用于所有动画                                                                                                                                                                                                                                                                                                                                                               | bool   | no       | Android iOS | yes               |
| swipeKey                           | 用于识别独立行的可选键，用于 onSwipeValueChange 回调                                                                                                                                                                                                                                                                                                                                            | string | no       | Android iOS | yes               |
| onPreviewEnd                       | 行滑动预览完成后运行的回调                                                                                                                                                                                                                                                                                                                                                                       | func   | no       | Android iOS | yes               |

## 4. 遗留问题

- [ ] 属性leftActivationValue在鸿蒙暂时未适配：[issue#4](https://github.com/react-native-oh-library/react-native-swipe-list-view/issues/4) 

## 5. 其他

## 6. 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/jemise111/react-native-swipe-list-view/blob/master/LICENSE) ，请自由地享受和参与开源。


