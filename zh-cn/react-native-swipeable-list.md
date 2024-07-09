> 模板版本：v0.2.2

<p align="center">
  <h1 align="center"> <code>react-native-swipeable-list</code> </h1>
</p>
<p align="center">
    <a href="https://github.com/esthor/react-native-swipeable-list">
        <img src="https://img.shields.io/badge/platforms-android%20|%20ios%20|%20harmony%20-lightgrey.svg" alt="Supported platforms" />
    </a>
    <a href="https://github.com/esthor/react-native-swipeable-list/blob/main/LICENSE">
        <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License" />
        <!-- <img src="https://img.shields.io/badge/license-Apache-blue.svg" alt="License" /> -->
    </a>
</p>

> [!TIP] [Github 地址](https://github.com/esthor/react-native-swipeable-list)


## 安装与使用

<!-- tabs:start -->

#### **npm**

```bash
npm install react-native-swipeable-list@0.1.2
```

#### **yarn**

```bash
yarn add react-native-swipeable-list@0.1.2
```

<!-- tabs:end -->

下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名不变。

```js
import {Tester, Filter} from '@rnoh/testerino';
import React from 'react';
import {
  SafeAreaView,
  ScrollView,
  StatusBar,
  StyleSheet,
  Text,
  useColorScheme,
  View,
  Button,
  Alert,
  Linking
} from 'react-native';
import ParsedText from 'react-native-swipeable-list';

export function TestNativeParsedText({ filter }: { filter: Filter }){
  
  const handleUrlPress=(url, matchIndex /*: number*/)=>{
    Linking.openURL(url);
  }

  const handlePhonePress=(phone, matchIndex /*: number*/)=> {
    Alert.alert(`${phone} has been pressed!`);
  }

  const handleNamePress=(name, matchIndex /*: number*/)=> {
    Alert.alert(`Hello ${name}`);
  }

  const handleEmailPress=(email, matchIndex /*: number*/)=> {
    Alert.alert(`send email to ${email}`);
  }
  const handleIDPress=(name, matchIndex /*: number*/)=> {
    Alert.alert(`Hello ${name}`);
  }
  const renderText=(matchingString, matches)=> {
    let pattern = /\[(@[^:]+):([^\]]+)\]/i;
    let match = matchingString.match(pattern);
    return `^^${match[0]}^^`;
  }

    return (
      <View style={{width: '100%', height: '100%'}}>
        <Tester style={{flex: 1}} filter={filter}>
          <View style={styles.container}>
            <ParsedText
              style={styles.text}
              parse={
                [
                  {type: 'url',                       style: styles.url, onPress: handleUrlPress},
                  {type: 'phone',                     style: styles.phone, onPress: handlePhonePress},
                  {type: 'email',                     style: styles.email, onPress: handleEmailPress},
                  {pattern: /Bob|David/,              style: styles.name, onPress: handleNamePress},
                  {pattern: /\[(@[^:]+):([^\]]+)\]/i, style: styles.username, onPress: handleNamePress, renderText: renderText},
                  {pattern: /42/,                     style: styles.magicNumber},
                  {pattern: /#(\w+)/,                 style: styles.hashTag},
                ]
              }
              childrenProps={{allowFontScaling: false}}
            >
                Hello this is an example of the ParsedText, links like http://www.google.com or http://www.facebook.com are clickable and phone number 444-555-6666 can call too.
          But you can also do more with this package, for example Bob will change style and David too. username like [@^^:^^] has been replaced.
          And the magic number is 42!
          #react #react-native
            </ParsedText>
          </View>
        </Tester>
      </View>
    );
  
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
    backgroundColor: '#F5FCFF',
  },
  idnumber:{
    color: 'yellow'
  },

  url: {
    color: 'red',
    textDecorationLine: 'underline',
  },

  email: {
    textDecorationLine: 'underline',
  },

  text: {
    color: 'black',
    fontSize: 15,
  },

  phone: {
    color: 'blue',
    textDecorationLine: 'underline',
  },

  name: {
    color: 'red',
  },

  username: {
    color: 'green',
    fontWeight: 'bold'
  },

  magicNumber: {
    fontSize: 42,
    color: 'pink',
  },

  hashTag: {
    fontStyle: 'italic',
    color:'green',
    fontSize:42
  },

});
```

## 约束与限制

### 兼容性

在下述版本验证通过:

1. RNOH：0.72.27; SDK：HarmonyOS NEXT Developer Beta1 5.0.0.25; IDE：DevEco Studio 5.0.3.400SP7; ROM：3.0.0.25;

## 属性

SwipeableFlatList组件接收所有[React Native FlatList](https://facebook.github.io/react-native/docs/flatlist)组件的Props.

> [!tip] "Platform"列表示该属性在原三方库上支持的平台。

> [!tip] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

| Name | Description | Type | Required | Platform | HarmonyOS Support  |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| data  | An array (or array-like list) of items to render.     | ArrayLike  | yes | IOS/Android   | yes |
| renderItem  | Takes an item from data and renders it into the list.     | function  | yes | IOS/Android   | yes |

It can be passed additional props:

- `shouldBounceOnMount` (default = `true`) - To alert the user that swiping is possible, the first row can bounce on component mount. Type `boolean`.HarmonyOS Support `yes`.

- `maxSwipeDistance` - Maximum distance to open to after a swipe. Type `number || (Object => number)`.HarmonyOS Support `yes`.

- `renderQuickActions` - Callback method to render the view that will be unveiled on swipe. Type `renderItemType` (which provides `index` and  `item`, which will be very useful for performing actions on your items).HarmonyOS Support `yes`.


## 遗留问题

## 其他

## 开源协议

本项目基于 [TTHE MIT License (MIT)](https://github.com/esthor/react-native-swipeable-list/blob/main/LICENSE) ，请自由地享受和参与开源。
