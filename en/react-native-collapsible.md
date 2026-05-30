> Template version: v0.4.1

# <center>react-native-collapsible</center>

This project is based on [react-native-collapsible](https://github.com/oblador/react-native-collapsible) develop。

## Introduction

react-native-collapsible is used to expands or collapses the child with an animation effect.

## Installation and Usage

Projects using the RNOH0.61 framework need to be configured according to this document. RNOH0.61 Framework Guidance Document: https://gitcode.com/CPF-RN/usage-docs/blob/br_rnoh0.61/en/rnoh0.61_usage.md

Go to the project directory and execute the following instruction:

**npm**

```bash
npm install react-native-collapsible@1.6.2
```

**yarn**

```bash
yarn add react-native-collapsible@1.6.2
```

## Constraints

### Compatibility

Verified in the following versions: 

1. RNOH: 0.61; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

## Usage example

The following code shows the basic use scenario of the repository:

> [!WARNING] The name of the imported repository remains unchanged.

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
        onAnimationEnd = { ()=>{ console.log("log:animation ended") } }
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

## Instructions for Use
**Expands or collapses the child**
```javascript
  <Collapsible 
    collapsed={isCollapsed}
    onAnimationEnd = { ()=>{ console.log("log:animation ended") } }
    duration = { 100 }
    collapsedHeight = { 0 } >
    <Button title = "aaaaa" />
    <Button title = "bbbbb" />
  </Collapsible>
```
## Properties

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

#### Collapsible
| Name | Type | Required | Platform | HarmonyOS Support | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`align`** | enum | no | All | yes | Alignment of the content when transitioning, can be `top`, `center` or `bottom` |
| **`collapsed`** | boolean | no | All | yes | Whether to show the child components or not |
| **`collapsedHeight`** | number | no | All | yes | Which height should the component collapse to |
| **`enablePointerEvents`** | boolean | no | All | yes | Enable pointer events on collapsed view |
| **`duration`** | number | no | All | yes | Duration of transition in milliseconds |
| **`easing`** | string \| function | no | All | yes | Function or function name from [`Easing`](https://github.com/facebook/react-native/blob/master/Libraries/Animated/src/Easing.js) (or [`tween-functions`](https://github.com/chenglou/tween-functions) if < RN 0.8). Collapsible will try to combine `Easing` functions for you if you name them like `tween-functions`. |
| **`renderChildrenCollapsed`** | boolean | no | All | yes | Render children in collapsible even if not visible. |
| **`style`** | object | no | All | yes | Optional styling for the container |
| **`onAnimationEnd`** | function | no | All | yes | Callback when the toggle animation is done. Useful to avoid heavy layouting work during the animation |

#### Accordion
| Name | Type | Required | Platform | HarmonyOS Support | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`sections`** | array | no | All | yes | An array of sections passed to the render methods |
| **`renderHeader(content, index, isActive, sections)`** | function | no | All | yes | A function that should return a renderable representing the header |
| **`renderContent(content, index, isActive, sections)`** | function | no | All | yes | A function that should return a renderable representing the content |
| **`renderFooter(content, index, isActive, sections)`** | function | no | All | yes | A function that should return a renderable representing the footer |
| **`renderSectionTitle(content, index, isActive)`** | function | no | All | yes | A function that should return a renderable representing the title of the section outside the touchable element |
| **`onChange(indexes)`** | function | no | All | yes | A function that is called when the currently active section(s) are updated. |
| **`keyExtractor(item, index)`** | function | no | All | yes | Used to extract a unique key for a given item at the specified index. |
| **`activeSections`** | array | no | All | yes | Control which indices in the `sections` array are currently open. If empty, closes all sections. |
| **`underlayColor`** | string | no | All | yes | The color of the underlay that will show through when tapping on headers. Defaults to black. |
| **`touchableComponent`** | object | no | All | yes | The touchable component used in the Accordion. Defaults to `TouchableHighlight` |
| **`touchableProps`** | object | no | All | yes | Properties for the `touchableComponent` |
| **`disabled`** | boolean | no | All | yes | Set whether the user can interact with the Accordion |
| **`align`** | enum | no | All | yes | See `Collapsible` |
| **`duration`** | number | no | All | yes | See `Collapsible` |
| **`easing`** | string \| function | no | All | yes | See `Collapsible` |
| **`onAnimationEnd(key, index)`** | function | no | All | yes | See `Collapsible`. |
| **`expandFromBottom`** | boolean | no | All | yes | Expand content from the bottom instead of the top |
| **`expandMultiple`** | boolean | no | All | yes | Allow more than one section to be expanded. Defaults to false. |
| **`sectionContainerStyle`** | object | no | All | yes | Optional styling for the section container. |
| **`containerStyle`** | object | no | All | yes | Optional styling for the Accordion container. |
| **`renderAsFlatList`** | boolean | no | All | yes | Optional rendering as FlatList (defaults to false). |

## Known Issues

## Other
  
## Directory Structure

## Contribution code

Any issues found during use can be submitted as an [Issue](https://github.com/oblador/react-native-collapsible/issues), and of course, [PR](https://github.com/oblador/react-native-collapsible/pulls) submissions are also welcome.
  
## License

This project is licensed under [The MIT License (MIT)](https://github.com/oblador/react-native-collapsible/blob/master/LICENSE) ，Please enjoy and participate freely in open source.
