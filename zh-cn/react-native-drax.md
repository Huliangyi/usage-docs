> 模板版本：v0.2.2

<p align="center">
  <h1 align="center"> <code>react-native-drax</code> </h1>
</p>
<p align="center">
    <a href="https://github.com/nuclearpasta/react-native-drax">
        <img src="https://img.shields.io/badge/platforms-android%20|%20ios%20|%20harmony%20-lightgrey.svg" alt="Supported platforms" />
    </a>
    <a href="https://github.com/nuclearpasta/react-native-drax/blob/main/LICENSE.md">
        <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License" />
    </a>
</p>



> [!TIP] [Github 地址](https://github.com/react-native-oh-library/react-native-drax)

## 安装与使用

请到三方库的 Releases 发布地址查看配套的版本信息：

| 三方库版本 | 发布信息                                                     | 支持RN版本 |
| ---------- | ------------------------------------------------------------ | ---------- |
| 0.10.3     | [@react-native-oh-tpl/react-native-drax Releases](https://github.com/react-native-oh-library/react-native-drax/releases) | 0.72       |
| 0.11.1     | [@react-native-ohos/react-native-drax Releases]()            | 0.77       |

对于未发布到npm的旧版本，请参考[安装指南](/zh-cn/tgz-usage.md)安装tgz包。

进入到工程目录并输入以下命令：

<!-- tabs:start -->

#### **npm**

```bash
# V0.10.3
npm install @react-native-oh-tpl/react-native-drax

# V0.11.1
npm install @react-native-ohos/react-native-drax
```

#### **yarn**

```bash
# V0.10.3
yarn add @react-native-oh-tpl/react-native-drax

# V0.11.1
yarn add @react-native-ohos/react-native-drax
```

<!-- tabs:end -->

下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名不变。

```js
import React, { useState } from 'react';
import { View, StyleSheet } from 'react-native';
import { GestureHandlerRootView } from 'react-native-gesture-handler';
import { DraxProvider, DraxView } from 'react-native-drax';


export const GestureHandleExample = () => {
  const viewPropsExtractor = (data: any) => {
    return {
      style: {
        backgroundColor: data.isDragging ? 'lightblue' : 'white',
      },
    };
  };
  return (
    <DraxProvider>
      <GestureHandlerRootView>
        <View style={styles.container}>
          <DraxView
            style={styles.draggable}
            onDragStart={() => {
              console.log('start drag');
            }}
            payload="world"
          />
          <DraxView
            style={styles.receiver}
            onReceiveDragEnter={({ dragged: { payload } }) => {
              console.log(`hello ${payload}`);
            }}
            onReceiveDragExit={({ dragged: { payload } }) => {
              console.log(`goodbye ${payload}`);
            }}
            onReceiveDragDrop={({ dragged: { payload } }) => {
              console.log(`received ${payload}`);
            }}
          />
        </View>
      </GestureHandlerRootView>
    </DraxProvider>
  );
};

const styles = StyleSheet.create({
  box: {
    width: 100,
    height: 100,
    backgroundColor: 'blue',
    marginTop: 100,
    marginLeft: 100
  },
  container: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
    width: '100%',
    height: 800,
    paddingTop: 500
  },
  draggable: {
    width: 100,
    height: 100,
    backgroundColor: 'blue',
  },
  receiver: {
    width: 100,
    height: 100,
    backgroundColor: 'green',
  },
});
```

## Link

本库鸿蒙侧实现依赖@react-native-oh-tpl/react-native-gesture-handler 的原生端代码，如已在鸿蒙工程中引入过这个库，则无需再次引入，可跳过本章节步骤，直接使用。

如未引入请参照[@react-native-oh-tpl/react-native-gesture-handler 文档](https://gitee.com/react-native-oh-library/usage-docs/blob/master/zh-cn/react-native-gesture-handler.md)  进行引入

## 约束与限制

### 兼容性

要使用此库，需要使用正确的 React-Native 和 RNOH 版本。另外，还需要使用配套的 DevEco Studio 和 手机 ROM。

请到三方库相应的 Releases 发布地址查看 Release 配套的版本信息：

| 三方库版本 | 发布信息                                                     | 支持RN版本 |
| ---------- | ------------------------------------------------------------ | ---------- |
| 0.10.3     | [@react-native-oh-tpl/react-native-drax Releases](https://github.com/react-native-oh-library/react-native-drax/releases) | 0.72       |
| 0.11.1     | [@react-native-ohos/react-native-drax Releases]()            | 0.77       |

## 属性

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 Yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

### DraxView

|               Name                |                         Description                          |     Type      | Required |  Platform   | HarmonyOS Support |
| :-------------------------------: | :----------------------------------------------------------: | :-----------: | :------: | :---------: | :---------------: |
|            onDragStart            |          Callback function at the start of dragging          |   function    |    no    | iOS/Android |        Yes        |
|              onDrag               |              Callback function during dragging               |   function    |    no    | iOS/Android |        Yes        |
|            onDragEnter            |           Callback function when a drag is entered           |   function    |    no    | iOS/Android |        Yes        |
|            onDragOver             |       Callback function when dragging the floating top       |   function    |    no    | iOS/Android |        Yes        |
|            onDragExit             |            Callback function when the drag exits             |   function    |    no    | iOS/Android |        Yes        |
|             onDragEnd             |           Callback function at the end of dragging           |   function    |    no    | iOS/Android |        Yes        |
|            onDragDrop             |        Callback function when dragging and releasing         |   function    |    no    | iOS/Android |        Yes        |
|           onSnapbackEnd           |    Callback function at the end of the rebound animation     |   function    |    no    | iOS/Android |        Yes        |
|        onReceiveDragEnter         |           Callback function when a drag is entered           |   function    |    no    | iOS/Android |        Yes        |
|         onReceiveDragOver         |         Callback function when dragging and hovering         |   function    |    no    | iOS/Android |        Yes        |
|         onReceiveDragExit         |            Callback function when the drag exits             |   function    |    no    | iOS/Android |        Yes        |
|         onReceiveDragDrop         |        Callback function when dragging and releasing         |   function    |    no    | iOS/Android |        Yes        |
|        onMonitorDragStart         |    Callback function when the start of a drag is detected    |   function    |    no    | iOS/Android |        Yes        |
|        onMonitorDragEnter         |       Callback function when a drag entry is detected        |   function    |    no    | iOS/Android |        Yes        |
|         onMonitorDragOver         |         Callback function when dragging is detected          |   function    |    no    | iOS/Android |        Yes        |
|         onMonitorDragExit         |        Callback function when a drag exit is detected        |   function    |    no    | iOS/Android |        Yes        |
|         onMonitorDragEnd          |    Callback function when the end of dragging is detected    |   function    |    no    | iOS/Android |        Yes        |
|         onMonitorDragDrop         |      Callback function after a drag release is detected      |   function    |    no    | iOS/Android |        Yes        |
|          animateSnapback          | Whether to animate hovering view snapshots after drag release |    boolean    |    no    | iOS/Android |        Yes        |
|              payload              |                  Data passed when dragging                   |      any      |    no    | iOS/Android |        Yes        |
|            dragPayload            |              Data transferred by the drag party              |      any      |    no    | iOS/Android |        Yes        |
|          receiverPayload          |               Data transferred by the receiver               |      any      |    no    | iOS/Android |        Yes        |
|         dragInactiveStyle         |            Style of the drag side before the drag            |    object     |    no    | iOS/Android |        Yes        |
|           draggingStyle           |      The style applied to the drag side during the drag      |    object     |    no    | iOS/Android |        Yes        |
|     draggingWithReceiverStyle     | The style applied to the drag side when the drag side is directly above the recipient |    object     |    no    | iOS/Android |        Yes        |
|   draggingWithoutReceiverStyle    | The style applied to the drag side when the drag side is not directly above the recipient |    object     |    no    | iOS/Android |        Yes        |
|         dragReleasedStyle         | The style applied to the drag side when the drag side is released |    object     |    no    | iOS/Android |        Yes        |
|            hoverStyle             | Drag sideDrag sideThe style applied to the drag side snapshot when the snapshot is hovered |    object     |    no    | iOS/Android |        Yes        |
|        hoverDraggingStyle         | Drag side The style applied to the drag side snapshot when dragging |    object     |    no    | iOS/Android |        Yes        |
|  hoverDraggingWithReceiverStyle   | The style applied to the snapshot of the drager when the drager is directly above the recipient |    object     |    no    | iOS/Android |        Yes        |
| hoverDraggingWithoutReceiverStyle | The style applied to the drag side snapshot when the drag side is not directly above the recipient |    object     |    no    | iOS/Android |        Yes        |
|      hoverDragReleasedStyle       | Drag side The style applied to the drag side snapshot when the drag stops |    object     |    no    | iOS/Android |        Yes        |
|       receiverInactiveStyle       |  The style applied to the recipient before the drag starts   |    object     |    no    | iOS/Android |        Yes        |
|          receivingStyle           | The style applied to the recipient when the drag is directly above the recipient |    object     |    no    | iOS/Android |        Yes        |
|        otherDraggingStyle         |      Styles applied to the drag side during other drags      |    object     |    no    | iOS/Android |        Yes        |
|  otherDraggingWithReceiverStyle   | The style applied to the drag side when the other drag side is directly above the recipient |    object     |    no    | iOS/Android |        Yes        |
| otherDraggingWithoutReceiverStyle | The style applied to the drag party when the other drag party is not directly above the recipient |    object     |    no    | iOS/Android |        Yes        |
|           renderContent           | Renders the content of the internal subnodes of the drag-and-drop component |   function    |    no    | iOS/Android |        Yes        |
|        renderHoverContent         | Used to render the content of the internal subnodes of the drag-and-drop copy component |   function    |    no    | iOS/Android |        Yes        |
|           registration            | Callback function, which can receive data transferred within the component |   function    |    no    | iOS/Android |        Yes        |
|             onMeasure             | Callback function, which can receive data transferred within the component |   function    |    no    | iOS/Android |        Yes        |
|         lockDragXPosition         | Indicates whether to lock the drag in the horizontal direction (x axis) |    boolean    |    no    | iOS/Android |        Yes        |
|         lockDragYPosition         | Indicates whether to lock the drag in the vertical direction (y axis) |    boolean    |    no    | iOS/Android |        Yes        |
|             children              | Renders the content of the internal subnodes of the drag-and-drop component. This parameter is valid only when the renderContent rendering method does not exist | React Element |    no    | iOS/Android |        Yes        |
|              noHover              |   Sets whether to disable the drag-and-drop copy function    |    boolean    |    no    | iOS/Android |        Yes        |
|          longPressDelay           | Sets the minimum time (in milliseconds) for the view to recognize touch and hold gestures |    number     |    no    | iOS/Android |        Yes        |
|             draggable             | Indicates whether dragging is allowed. The default value is true |    boolean    |    no    | iOS/Android |        Yes        |

###  DraxScrollView

|   Name   |          Description          |     Type      | Required |  Platform   | HarmonyOS Support |
| :------: | :---------------------------: | :-----------: | :------: | :---------: | :---------------: |
| children | Component React Node subnode  | React Element |    no    | iOS/Android |        Yes        |
| onScroll | Sliding event callback method |   function    |    no    | iOS/Android |        Yes        |

### DraxList

|                      Name                      |                         Description                          |   Type   | Required |  Platform   | HarmonyOS Support |
| :--------------------------------------------: | :----------------------------------------------------------: | :------: | :------: | :---------: | :---------------: |
|                      data                      |            Data source of the DraxList component             |  array   |   yes    | iOS/Android |        Yes        |
|          flatListStyle<sup>废弃</sup>          |      Sets the style of the internal FlatList component       |  object  |    no    | iOS/Android |        Yes        |
|           itemStyles<sup>废弃</sup>            | Sets the style of an item in the internal FlatList component |  object  |    no    | iOS/Android |        Yes        |
|        renderItemContent<sup>废弃</sup>        |  Method for Rendering Item Items in the DraxList Component   | function |    no    | iOS/Android |        Yes        |
|     renderItemHoverContent<sup>废弃</sup>      | Method of Rendering Item Snapshots in the DraxList Component | function |    no    | iOS/Android |        Yes        |
|       viewPropsExtractor<sup>废弃</sup>        |     Props can be returned based on the data of each item     | function |    no    | iOS/Android |        Yes        |
|            onScroll<sup>废弃</sup>             |                Sliding event callback method                 | function |    no    | iOS/Android |        Yes        |
|         itemsDraggable<sup>废弃</sup>          | Indicates whether items in the FlatList component can be dragged | boolean  |    no    | iOS/Android |        Yes        |
| monitoringExternalDragStyle <sup>0.11.1+</sup> | Style props to apply to the parent DraxView when monitoring an External item drag |  object  |    no    | iOS/Android |        Yes        |
|                onItemDragStart                 | Callback handler for when a list item reorder drag action begins | function |    no    | iOS/Android |        Yes        |
|            onItemDragPositionChange            | Callback handler for when a list item position (index) changes during a reorder drag | function |    no    | iOS/Android |        Yes        |
|                 onItemDragEnd                  | Callback handler for when a list item reorder drag action ends | function |    no    | iOS/Android |        Yes        |
|                 onItemReorder                  | Callback handler for when a list item is moved within the list, reordering the list | function |    no    | iOS/Android |        Yes        |
|                  reorderable                   | Can the list be reordered by dragging items? Defaults to true if onItemReorder is set | boolean  |    no    | iOS/Android |        Yes        |
|            lockItemDragsToMainAxis             |       If true, lock item drags to the list's main axis       | boolean  |    no    | iOS/Android |        Yes        |
|                 longPressDelay                 | Time in milliseconds view needs to be pressed before drag starts |  number  |    no    | iOS/Android |        Yes        |
|          renderItem<sup>0.11.1+</sup>          | A function that renders each item in the DraxList. This extends React Native's standard `FlatList` renderItem with additional Drax-specific capabilities by providing drag-and-drop related props to each list item. | function |   yes    | iOS/Android |        Yes        |
|     parentDraxViewProps<sup>0.11.1+</sup>      | Props to apply to the parent DraxView that's wrapping the FlatList |  object  |    no    | iOS/Android |        Yes        |
|         centerShift<sup>0.11.1+</sup>          | When true, items will shift based on their centers instead of edges | boolean  |    no    | iOS/Android |        Yes        |

### DraxListItem<sup>0.11.1+</sup>

|          Name           | Description                                                  |   Type   | Required |  Platform   | HarmonyOS Support |
| :---------------------: | ------------------------------------------------------------ | :------: | :------: | :---------: | :---------------: |
|          index          | Current render index of the item in the list                 |  number  |   yes    | iOS/Android |        Yes        |
|          item           | The data item being rendered                                 |    T     |   yes    | iOS/Android |        Yes        |
|      originalIndex      | The original index of the item before any reordering occurred |  number  |   yes    | iOS/Android |        Yes        |
|       horizontal        | Whether the list is laid out horizontally                    | boolean  |   yes    | iOS/Android |        Yes        |
| lockItemDragsToMainAxis | Whether drag movements are constrained to the main axis of the list | boolean  |   yes    | iOS/Android |        Yes        |
|       draggedItem       | Reanimated shared value tracking the currently dragged item index |  object  |   yes    | iOS/Android |        Yes        |
|        shiftsRef        | Shared value tracking position shifts during drag operations |  object  |   yes    | iOS/Android |        Yes        |
|   itemMeasurementsRef   | Mutable ref storing measurements of all list items           |  object  |   yes    | iOS/Android |        Yes        |
| prevItemMeasurementsRef | Mutable ref storing previous measurements of list items      |  object  |   yes    | iOS/Android |        Yes        |
|    resetDraggedItem     | Function to reset the dragged item state                     | function |   yes    | iOS/Android |        Yes        |
|      keyExtractor       | Optional function to extract unique keys from items          | function |   yes    | iOS/Android |        Yes        |
|    previousShiftsRef    | Shared value tracking previous position shifts               |  object  |   yes    | iOS/Android |        Yes        |
|    registrationsRef     | Mutable ref storing view registration data                   |  object  |   yes    | iOS/Android |        Yes        |
|          data           | The complete data array used by the DraxList                 |  array   |   yes    | iOS/Android |        Yes        |

## 遗留问题

- [ ] DraxList和DraxScrollView组件存在拖拽不流畅的情况，[issue#1](https://github.com/react-native-oh-library/react-native-drax/issues/1)

## 其他

## 开源协议

本项目基于 [The MIT License(MIT)](https://github.com/nuclearpasta/react-native-drax/blob/main/LICENSE.md)，请自由地享受和参与开源。
