# <center>@react-native-oh-tpl/react-native-swiper</center>

This project is based on [react-native-swiper](https://github.com/leecade/react-native-swiper) development.

| Third-party Library Name | Third-party Library Version | Release Information | Supported RN Versions | Autolink | Compile API Version | Community Baseline Version | npm Address |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-swiper |  ~ 1.6.0-0.61.1   | [Github Releases](https://github.com/react-native-oh-library/react-native-swiper/releases}) | 0.61.* | No | API12+ | 1.6.0 | [Npm Address](https://www.npmjs.com/package/react-native-swiper) |

## Introduction

react-native-swiper is a popular carousel component in React Native, used to create swipeable page views. It supports horizontal/vertical scrolling, looping playback, custom animations, etc., commonly used for image display, guide pages, and content switching scenarios. Provides simple API to implement touch swipe effects.<br/>

## Download and Installation

Projects using the RNOH0.61 framework need to be configured according to this document. RNOH0.61 Framework Guidance Document: https://gitcode.com/CPF-RN/usage-docs/blob/br_rnoh0.61/en/rnoh0.61_usage.md

Enter the project directory and enter the following command:

**npm**

```bash
npm i @react-native-ohos/react-native-swiper --save
```

**yarn**

```bash
yarn add @react-native-ohos/react-native-swiper
```

## Constraints and Limitations

### Compatibility

The content of this document is based on the following versions verified:

1. RNOH: 0.61; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

## Usage Example

The following code demonstrates the basic usage scenario of this library:

> [!WARNING] When using, the imported library name is `react-native-swiper`.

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

## Usage Instructions

### Supported scroll event usage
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

## Interface Description

> [!TIP] The "Platform" column indicates the platforms supported by this property in the original third-party library.

> [!TIP] The "HarmonyOS Support" column: yes indicates that the HarmonyOS platform supports this property; no indicates that it is not supported; partially indicates partial support. The usage method is consistent across platforms, and the effect corresponds to iOS or Android.

#### Basic Properties

| Name                           | Parameter Type          | Required          | Platform   | HarmonyOS Platform Support    | Description |
| :------------- | ------------------------------------------------------------ | :------: | :-------------: | -------- | ----------------- |
| horizontal | bool | true | All | YES | If true, the scroll view's children are arranged horizontally in a row, rather than vertically in a column |
| loop | bool | true | All | YES | Set to false to disable infinite loop mode |
| index | number | 0 | All | YES | Initial carousel item index value |
| showsButtons | bool | false | All | YES | Set to true to display control buttons |
| autoplay | bool | false | All | YES | Set to true to enable auto-play mode |
| onIndexChanged | func | (index) => null | All | YES | Triggered when user swipes, returns the new index value |

#### Custom Basic Style and Content

| Name                           | Parameter Type          | Required          | Platform   | HarmonyOS Platform Support    | Description |
| :---------------- | :----------------------------------------------------------- | :-------: | :---------------------: | -------- | ----------------- |
| width | number | - | All | YES | Unspecified defaults to flex: 1 for full-screen mode |
| height | number | - | All | YES | Unspecified defaults to flex: 1 for full-screen mode |
| style | style | {...} | All | YES | See default style in source code |
| containerStyle | style | {...} | All | YES | See default container style in source code |
| loadMinimal | bool | false | All | YES | Only load the carousel item corresponding to the current index, as well as loadMinimalSize items before and after |
| loadMinimalSize | number | 1 | All | YES | Refer to loadMinimal property description |
| loadMinimalLoader | element | <ActivityIndicator /> | All | YES | Custom loader component displayed when carousel item is not loaded |

#### Pagination Indicator

| Name                           | Parameter Type          | Required          | Platform   | HarmonyOS Platform Support    | Description |
| :--------------- | :----------------------------------------------------- | :--------: | :---------------------------: | -------- | ----------------- |
| showsPagination  |   `bool`   |                             true                             | All      | YES               | Set to `true` to display pagination indicator |
| paginationStyle  =  `style`   |                            {...}                             | All      | YES               | Custom style will be merged with default style |
| renderPagination | `function` |                              -                               | All      | YES               | Fully control pagination indicator rendering, receives three parameters (index, total, context), example: use numbers instead of dots |
| dot              | `element`  | `<View style={{backgroundColor:'rgba(0,0,0,.2)', width: 8, height: 8,borderRadius: 4, marginLeft: 3, marginRight: 3, marginTop: 3, marginBottom: 3,}} />` | All      | YES               | Allows custom pagination dot element |
| activeDot        =  `element`  | `<View style={{backgroundColor: '#007aff', width: 8, height: 8, borderRadius: 4, marginLeft: 3, marginRight: 3, marginTop: 3, marginBottom: 3,}} />` | All      | YES               | Allows custom active state pagination dot element |
| dotStyle         =  `object`  |                              -                               | All      | YES               | Allows custom pagination dot element style |
| dotColor         =  `string`  |                              -                               | All      | YES               | Allows custom pagination dot element color |
| activeDotColor   =  `string`  |                              -                               | All      | YES               | Allows custom active state pagination dot element color |
| activeDotStyle   =  `object`  |                              -                               | All      | YES               | Allows custom active state pagination dot element style |

#### Auto-play

| Name                           | Parameter Type          | Required          | Platform   | HarmonyOS Platform Support    | Description |
| :---------------- | :----------------------------------------------- | :------: | :-----: | -------- | ----------------- |
| autoplay | bool | true | All | YES | Set to true to enable auto-play mode |
| autoplayTimeout | number | 2.5 | All | YES | Auto-play switch interval (unit: seconds) |
| autoplayDirection | bool | true | All | YES | Auto-play direction control |

#### Control Buttons

| Name                           | Parameter Type          | Required          | Platform   | HarmonyOS Platform Support    | Description | Remark |
| :----------------- | :--------------------------: | :-------: | :---------------------------- | -------- | ----------------- | ------ |
| showsButtons       =                                                                                                    true                                                                                                     |  `bool`   | All      | YES               | Set to `true` to display control buttons | --     |
| buttonWrapperStyle | `{backgroundColor: 'transparent', flexDirection: 'row', position: 'absolute', top: 0, left: 0, flex: 1, paddingHorizontal: 10, paddingVertical: 10, justifyContent: 'space-between', alignItems: 'center'}` |  `style`  | All      | YES               | Custom style | --     |
| nextButton         =                                                                                 `<Text style={styles.buttonText}>›</Text>`                                                                                  | `element` | All      | YES               | Allows custom next page button | --     |
| prevButton         =                                                                                 `<Text style={styles.buttonText}>‹</Text>`                                                                                  | `element` | All      | YES               | Allows custom previous page button | --     |

#### Sub-component Properties

| Name                     | Parameter Type          | Required          | Platform   | HarmonyOS Platform Support    | Description |
| :---- | :------------- | :-------: | :----------------------------------: | -------- | ----------------- |
| style | style | {...} | All | YES | Custom style will be merged with default style |
| title | element | {<Text numberOfLines={1}>...</Text>} | All | YES | If this parameter is not passed, the title will not be rendered |

#### `<ScrollView />` Basic Properties

| Name                           | Parameter Type          | Required          | Platform   | HarmonyOS Platform Support    | Description | Remark |
| :---------------------------- | :----------------------------------------- | :----: | :-----: | -------- | ----------------- | --------------------------------- |
| horizontal                       =  `bool` |  true   | All      | YES               | If `true`, the scroll view's children will be arranged horizontally, not vertically | --                                                           |
| pagingEnabled                    =  `bool` |  true   | All      | YES               | If `true`, scrolling will stop when the view's size is reached, usable for horizontal paging | --                                                           |
| showsHorizontalScrollIndicator   =  `bool` |  false  | All      | YES               | Set to `true` to show horizontal scroll indicator | --                                                           |
| showsVerticalScrollIndicator     =  `bool` |  false  | All      | YES               | Set to `true` to show vertical scroll indicator | --                                                           |
| bounces                          =  `bool` |  false  | All      | YES               | If `true`, when content exceeds the scroll view, scrolling to the edge will bounce; if `false`, all bouncing effects are disabled | --                                                           |
| scrollsToTop                     =  `bool` |  false  | All      | NO                | If `true`, tapping the status bar will scroll the scroll view to the top | Component property inherits RNOH scrollview, current RNOH scrollsToTop not supported |
| removeClippedSubviews            =  `bool` |  true   | All      | NO                | If `true`, off-screen subviews will be removed to improve long list scrolling performance | Component property inherits RNOH scrollview, current RNOH removeClippedSubviews not supported |
| automaticallyAdjustContentInsets =  `bool` |  false  | All      | NO                | Set to `true` to automatically adjust content insets | Component property inherits RNOH scrollview, current RNOH automaticallyAdjustContentInsets not supported |
| scrollEnabled                    =  `bool` |  true   | All      | YES               | Enable/disable swipe operation | --                                                           |

> @see: http://facebook.github.io/react-native/docs/scrollview.html

#### Supported Scroll Events

| Name                           | Parameter Type          | Required          | Platform   | HarmonyOS Platform Support    | Description |
| :------------------ | :---------------------------------------------------------- | :--------: | :-----------------------: | -------- | ----------------- |
| onScrollBeginDrag   =  `function` | `e` / `state` / `context` | All      | YES               | Triggered when beginning to drag scroll |
| onMomentumScrollEnd =  `function` | `e` / `state` / `context` | All      | YES               | Triggered when momentum scroll animation ends |
| onTouchStartCapture =  `function` | `e` / `state` / `context` | All      | YES               | Triggered in touch start capture phase |
| onTouchStart        =  `function` | `e` / `state` / `context` | All      | YES               | Triggered in touch start bubble phase |
| onTouchEnd          =  `function` | `e` / `state` / `context` | All      | YES               | Triggered when touch ends |
| onResponderRelease  =  `function` | `e` / `state` / `context` | All      | YES               | Triggered when touch responder is released |

> Note: Each ScrollResponder receives two parameters: state and context. You can get state and context from params (referencing swiper's this), for example:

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

### Methods

#### Scroll to (index, animated)

| Name                           | Parameter Type          | Required          | Platform   | HarmonyOS Platform Support    | Description |
| :------- | :----------- | :------: | :---------: | -------- | ----------------- |
| index    =  `number` | `undefined` | All      | YES               | Offset index |
| animated =  `bool`  |   `true`    | All      | YES               | Offset index (whether to enable animation) |

### Remaining Issues

- [ ] Component property inherits RNOH scrollview, current RNOH scrollsToTop not supported
- [ ] Component property inherits RNOH scrollview, current RNOH removeClippedSubviews not supported
- [ ] Component property inherits RNOH scrollview, current RNOH automaticallyAdjustContentInsets not supported
- [ ] Component carousel RNOH version 0.72.13 has centering issues, resolved in RNOH version 0.72.19

## Other

## Directory Structure
````
/react-native-swiper  # Project root directory
├── example  # Example project
├── harmony              # HarmonyOS adaptation code
│    └─ .gitkeep         # Main program   
├── index.js  # Entry file 
├── README.md  # Installation and usage method
                 
````

## Code Contribution

If you encounter any problems during use, you can submit an [Issue](https://github.com/react-native-oh-library/react-native-swiper/issues). Of course, we also welcome you to submit a [PR](https://github.com/react-native-oh-library/react-native-swiper/pulls).

## Open Source License

This project is based on the [MIT License](https://github.com/leecade/react-native-swiper/blob/master/LICENSE). Please feel free to enjoy and participate in open source.