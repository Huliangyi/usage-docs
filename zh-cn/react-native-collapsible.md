> 文档模板：v0.4.1

# <center>react-native-collapsible</center>

本项目基于 [react-native-collapsible](https://github.com/oblador/react-native-collapsible) 开发。

## 简介

react-native-collapsible 以动画效果展开或收起子项。

## 下载安装

进入到工程目录并输入以下命令：

**npm**

```bash
npm install react-native-collapsible@1.6.2
```

**yarn**

```bash
yarn add react-native-collapsible@1.6.2
```


## Link

|  版本                         | 是否支持autolink | RN框架版本 |
|-------------------------------|-----------------|------------|
|  1.5.2                        |  No              |  0.61     |

## 约束与限制

### 兼容性

本文档内容基于以下版本验证通过：

1. RNOH: 0.61; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

 ## 使用示例
下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名不变。

```javascript
import React, { useState } from 'react';
import { ScrollView, StyleSheet, Text, View, TouchableOpacity,Button } from 'react-native';
import Collapsible from 'react-native-collapsible';
import Accordion from 'react-native-collapsible/Accordion';
export function CollapsibleExample() {
  const [activeSections, setActiveSections] = useState([0]);
  const [isCollapsed, setIsCollapsed] = useState(true);
  function renderHeader(section: any, _: any, isActive: any) {
    return (<Text>{section.title}</Text>);
  };
  function renderContent(section: any, _: any, isActive: any) {
    return (<Text>{section.content}</Text> );
  }
  return(
    <ScrollView>
      <Accordion
        activeSections={activeSections}
        sections={CONTENT}
        touchableComponent={TouchableOpacity}
        renderHeader={renderHeader}
        renderContent={renderContent}
        duration={400}
        onChange={setActiveSections}
        renderAsFlatList={false}
    />
    <Button title = "open" onPress = {() =>{ setIsCollapsed(!isCollapsed) } } />
      <Collapsible 
        collapsed={isCollapsed}
        onAnimationEnd = { ()=>{ console.log("log:动画结束") } }
        duration = { 100 }
        collapsedHeight = { 0 } >
        <Button title = "aaaaa" />
        <Button title = "bbbbb" />
      </Collapsible>
    </ScrollView>
  );
}
const CONTENT = [
    { title: 'First', feet: '1', content: "a", },
    { title: 'Second', feet: '2', content: "b", },
    { title: 'Third', feet: '3', content: "c", },
];
```

## 使用说明
**展开/收起子项**
```javascript
  <Collapsible 
    collapsed={isCollapsed}
    onAnimationEnd = { ()=>{ console.log("log:动画结束") } }
    duration = { 100 }
    collapsedHeight = { 0 } >
    <Button title = "aaaaa" />
    <Button title = "bbbbb" />
  </Collapsible>
```

## 属性

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。
#### Collapsible

| 名称 | 类型 | 必填 | 平台 | HarmonyOS平台支持 | 描述 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`align`** | enum | no | All | yes | 过渡时内容的对齐方式，可以是 `top`、`center` 或 `bottom`。 |
| **`collapsed`** | boolean | no | All | yes | 是否显示子组件。 |
| **`collapsedHeight`** | number | no | All | yes | 组件折叠后的高度。 |
| **`enablePointerEvents`** | boolean | no | All | yes | 在折叠视图上启用指针事件。 |
| **`duration`** | number | no | All | yes | 过渡持续时间（以毫秒为单位）。 |
| **`easing`** | string \| function | no | All | yes | 来自 [`Easing`](https://github.com/facebook/react-native/blob/master/Libraries/Animated/src/Easing.js) 的函数或函数名（如果 RN < 0.8，则是 [`tween-functions`](https://github.com/chenglou/tween-functions)）。如果你使用类似 `tween-functions` 的命名方式，Collapsible 会尝试为你组合 `Easing` 函数。 |
| **`renderChildrenCollapsed`** | boolean | no | All | yes | 即使不可见，也在折叠组件中渲染子元素。 |
| **`style`** | object | no | All | yes | 容器的可选样式。 |
| **`onAnimationEnd`** | function | no | All | yes | 切换动画结束时的回调。用于避免在动画期间进行繁重的布局工作。 |

#### Accordion

| 名称 | 类型 | 必填 | 平台 | HarmonyOS平台支持 | 描述 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`sections`** | array | no | All | yes | 传递给渲染方法的 sections 数组。 |
| **`renderHeader(content, index, isActive, sections)`** | function | no | All | yes | 一个函数，应返回表示标题的可渲染内容。 |
| **`renderContent(content, index, isActive, sections)`** | function | no | All | yes | 一个函数，应返回表示内容的可渲染内容。 |
| **`renderFooter(content, index, isActive, sections)`** | function | no | All | yes | 一个函数，应返回表示页脚的可渲染内容。 |
| **`renderSectionTitle(content, index, isActive)`** | function | no | All | yes | 一个函数，应返回表示可触摸元素外部 section 标题的可渲染内容。 |
| **`onChange(indexes)`** | function | no | All | yes | 当当前激活的 section 更新时调用的函数。 |
| **`keyExtractor(item, index)`** | function | no | All | yes | 用于提取指定索引处给定项的唯一键。 |
| **`activeSections`** | array | no | All | yes | 控制 `sections` 数组中哪些索引当前处于展开状态。如果为空，则关闭所有 section。 |
| **`underlayColor`** | string | no | All | yes | 点击标题时显示的底层颜色。默认为黑色。 |
| **`touchableComponent`** | object | no | All | yes | Accordion 中使用的可触摸组件。默认为 `TouchableHighlight`。 |
| **`touchableProps`** | object | no | All | yes | `touchableComponent` 的属性。 |
| **`disabled`** | boolean | no | All | yes | 设置用户是否可以与 Accordion 交互。 |
| **`align`** | enum | no | All | yes | 见 `Collapsible`。 |
| **`duration`** | number | no | All | yes | 见 `Collapsible`。 |
| **`easing`** | string \| function | no | All | yes | 见 `Collapsible`。 |
| **`onAnimationEnd(key, index)`** | function | no | All | yes | 见 `Collapsible`。 |
| **`expandFromBottom`** | boolean | no | All | yes | 从底部而不是顶部展开内容。 |
| **`expandMultiple`** | boolean | no | All | yes | 允许展开多个 section。默认为 false。 |
| **`sectionContainerStyle`** | object | no | All | yes | section 容器的可选样式。 |
| **`containerStyle`** | object | no | All | yes | Accordion 容器的可选样式。 |
| **`renderAsFlatList`** | boolean | no | All | yes | 可选作为 FlatList 渲染（默认为 false）。 |

## 遗留问题

## 其他
  
## 目录结构

## 贡献代码

使用过程中发现任何问题都可以提交 [Issue](https://github.com/oblador/react-native-collapsible/issues)，当然，也非常欢迎提交 [PR](https://github.com/oblador/react-native-collapsible/pulls) 。
  
## 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/oblador/react-native-collapsible/blob/master/LICENSE) ，请自由地享受和参与开源。
