> 模板版本：v0.1.3

<p align="center">
  <h1 align="center"> <code>react-native-ez-swiper</code> </h1>
</p>
<p align="center">
    <a href="https://npmjs.org/package/react-native-ezswiper">
        <img src="https://camo.githubusercontent.com/b4b64b0c25a2058c3bc3e6de2d990229638484bccccea867cdde2fcfdf98806c/68747470733a2f2f696d672e736869656c64732e696f2f6e706d2f762f72656163742d6e61746976652d657a7377697065722e7376673f7374796c653d666c61742d737175617265" alt="Supported platforms" />
    </a>
    <a href="https://github.com/easyui/react-native-ezswiper/releases">
        <img src="https://camo.githubusercontent.com/8f644313b2ec3e28368179a1f34fe850f5fef70e8b2649884a5757b31e7e1c4d/68747470733a2f2f696d672e736869656c64732e696f2f6769746875622f72656c656173652f6561737975692f72656163742d6e61746976652d657a7377697065722e7376673f7374796c653d666c61742d737175617265" alt="License" />
    </a>
    <a href="https://raw.githubusercontent.com/joeferraro/react-native-ezswiper/master/LICENSE.md">
        <img src="https://camo.githubusercontent.com/2bb6ac78e5a9f4f688a6a066cc71b62012101802fcdb478e6e4c6b6ec75dc694/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f6c6963656e73652d4d49542d626c75652e737667" alt="License" />
    </a>
</p>

> [!tip]
>
>  [Github 地址](https://github.com/react-native-oh-library/react-native-ezswiper/tree/sig)

## 安装与使用

请到三方库的 Releases 发布地址查看配套的版本信息：@react-native-oh-tpl/react-native-ezswiper Releases，并下载适用版本的 tgz 包。

进入到工程目录并输入以下命令：

> [!TIP] 
>
> # 处替换为 tgz 包的路径

#### **npm**

```bash
npm install @react-native-oh-tpl/react-native-ezswiper@file:#
```

#### **yarn**

```bash
yarn add @react-native-oh-tpl/react-native-ezswiper@file:#
```



下面的代码展示了这个库的基本使用场景：

> [!WARNING] 
>
> 使用时 import 的库名不变。

```js
/**
 * Sample React Native App
 * https://github.com/facebook/react-native
 * @flow
 */

import React, { Component } from 'react';
import {
    StyleSheet,
    Text,
    Button,
    View,
    Dimensions,
    ScrollView,
    Image
} from 'react-native';

const { width } = Dimensions.get('window');
import EZSwiper from 'react-native-ezswiper';

export default class App extends Component<{}> {
    constructor(props) {
        super(props)
        this.state = {
            currentPage: 0,
        };
    }

    renderTitle(title) {
        return <Text style={{ backgroundColor: 'green' }}>{title}</Text>
    }

    renderRow(obj, index) {
        return (
            <View style={[styles.cell, { backgroundColor: index % 2 === 0 ? 'red' : 'yellow' }]}>
                <Text>{obj}</Text>
            </View>
        )
    }

    renderImageRow(obj, index) {
        return (
            <View style={[styles.cell, { backgroundColor: 'gray', overflow: 'hidden' }]}>
                <Image
                    style={{ position: 'absolute', top: 0, right: 0, bottom: 0, left: 0, width: undefined, height: undefined }}
                    resizeMode={'contain'}
                    source={obj} />
                <Text style={{ backgroundColor: 'transparent', color: 'white' }}>{'Victoria\'s Secre ' + index}</Text>

            </View>
        )
    }


    onPressRow(obj, index) {
        console.log('onPressRow=>obj:' + obj + ' ,index:' + index);
        alert('onPressRow=>obj:' + obj + ' ,index:' + index);
    }

    onWillChange(obj, index) {
        console.log('onWillChange=>obj:' + obj + ' ,index:' + index);
    }

    onDidChange(obj, index, setDidChangeObj, setIndex) {
        setDidChangeObj(obj);
        setIndex(index)
    }

    render() {

        return (
            <ScrollView>
                <EZSwiper style={[styles.swiper, { width: width, height: 150 }]}
                    dataSource={['0', '1', '2', '3']}
                    width={width}
                    height={150}
                    autoplayDirection={false}
                    renderRow={this.renderRow}
                    onPress={this.onPressRow}
                    onWillChange={this.onWillChange}
                    ratio={0.6}
                    index={2}
                    horizontal={true}
                    loop={true}
                    autoplayTimeout={2}
                />

                <EZSwiper style={[styles.swiper, { width: width, height: 150 }]}
                    dataSource={['0', '1', '2', '3']}
                    width={width}
                    height={150}
                    renderRow={this.renderRow}
                    onPress={this.onPressRow}
                    onWillChange={this.onWillChange}
                    index={2}
                    horizontal={true}
                    loop={true}
                    autoplayTimeout={2}
                    cardParams={{ cardSide: width * 0.6, cardSmallSide: 150 * 0.6, cardSpace: width * (1 - 0.6) / 2 * 0.4 }}
                    offset={-width * 0.2 + 20}
                />
                <EZSwiper style={[styles.swiper, { width: width, height: 150 }]}
                    dataSource={['0', '1', '2', '3']}
                    width={width}
                    height={150}
                    renderRow={this.renderRow}
                    onPress={this.onPressRow}
                    onWillChange={this.onWillChange}
                    ratio={0.6}
                    index={2}
                    horizontal={true}
                    loop={true}
                    autoplayTimeout={2}
                    offset={60}
                />
                <EZSwiper style={[styles.swiper, { width: width, height: 150 }]}
                    dataSource={['0', '1', '2', '3']}
                    width={width}
                    height={150}
                    renderRow={this.renderRow}
                    onPress={this.onPressRow} />
                <EZSwiper style={[styles.swiper, { width: width - 100, height: 150, marginHorizontal: 50 }]}
                    dataSource={['0', '1', '2', '3', '4']}
                    width={width - 100}
                    height={150}
                    renderRow={this.renderRow}
                    onPress={this.onPressRow}
                    ratio={0.867}
                    loop={false}
                    index={2}
                />
                <EZSwiper style={[styles.swiper, { width: width, height: 150 }]}
                    dataSource={['0', '1', '2', '3']}
                    width={width}
                    height={150}
                    renderRow={this.renderRow}
                    onPress={this.onPressRow}
                    cardParams={{ cardSide: width * 0.867, cardSmallSide: 150 * 0.867, cardSpace: width * (1 - 0.867) / 2 * 0.2 }}
                />
                <EZSwiper style={[styles.swiper, { width: width, height: 200 }]}
                    dataSource={['0', '1', '2', '3']}
                    width={width}
                    height={200}
                    renderRow={this.renderRow}
                    onPress={this.onPressRow}
                    ratio={0.867}
                    horizontal={false}
                />
                <DidChangeDom renderRow={this.renderRow} />
                <WillChangeDom renderRow={this.renderRow} />
                <ScrollToDom renderRow={this.renderRow} />
            </ScrollView>
        );
    }
}


const DidChangeDom = (props) => {
    const [didChangeObj, setDidChangeObj] = React.useState(0);
    const [index, setIndex] = React.useState(0);

    return (
        <View>
            <View>
                <Text>obj:{didChangeObj}</Text>
                <Text>index:{index}</Text>
            </View>
            <EZSwiper style={[styles.swiper, { width: width, height: 150 }]}
                dataSource={['0', '1', '2', '3']}
                width={width}
                height={150}
                renderRow={props.renderRow}
                onDidChange={(obj, index) => {
                    setDidChangeObj(obj)
                    setIndex(index)
                }} />
        </View>)
}

const WillChangeDom = (props) => {
    const [didChangeObj, setDidChangeObj] = React.useState(0);
    const [index, setIndex] = React.useState(0);

    return (
        <View>
            <View>
                <Text>obj:{didChangeObj}</Text>
                <Text>index:{index}</Text>
            </View>
            <EZSwiper style={[styles.swiper, { width: width, height: 150 }]}
                dataSource={['0', '1', '2', '3']}
                width={width}
                height={150}
                renderRow={props.renderRow}
                onWillChange={(obj, index) => {
                    setDidChangeObj(obj)
                    setIndex(index)
                }} />
        </View>)
}

function ScrollToDom(props) {
    this.refDom = null;
    const refDomFn = (view) => {
        this.refDom = view
    }
    const scrollTo = (index) => {
        if (this.refDom) {
            this.refDom.scrollTo(index + 1, true)
        }
    }
    return (
        <View>
            <View style={{ display: 'flex' }}>
                <Button onPress={() => scrollTo(0)} style={styles.button} title="Press 0" />
                <Button onPress={() => scrollTo(1)} style={styles.button} title="Press 1" />
                <Button onPress={() => scrollTo(2)} style={styles.button} title="Press 2" />
                <Button onPress={() => scrollTo(3)} style={styles.button} title="Press 3" />
                <Button onPress={() => scrollTo(4)} style={styles.button} title="Press 4" />
            </View>
            <EZSwiper style={[styles.swiper, { width: width, height: 150 }]}
                dataSource={['0', '1', '2', '3', '4']}
                width={width}
                ref={refDomFn}
                height={150}
                renderRow={props.renderRow}
            />
        </View>)
}


const styles = StyleSheet.create({
    container: {
        flex: 1,
        backgroundColor: 'white',
    },
    swiper: {
        backgroundColor: 'white',
    },
    button: {
        width: 50,
        height: 30,
    },
    cell: {
        backgroundColor: 'red',
        flex: 1,
        alignItems: 'center',
        justifyContent: 'center',
    },
    pageControl: {
        position: 'absolute',
        bottom: 4,
        right: 10,
    },
});
```



## 兼容性

要使用此库，需要使用正确的 React-Native 和 RNOH 版本。另外，还需要使用配套的 DevEco Studio 和 手机 ROM。

请到三方库相应的 Releases 发布地址查看 Release 配套的版本信息：
@react-native-oh-tpl/react-native-ezswiper Releases](https://github.com/react-native-oh-library/react-native-ezswiper/releases/)

## 属性

> [!tip] 
>
> "Platform"列表示该属性在原三方库上支持的平台。

> [!tip] 
>
> "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

如下是 tabview 已经鸿蒙化的属性：

> [!tip] 
>
> "鸿蒙支持"列为 yes 的属性表示支持鸿蒙平台，并且效果对标"原库平台"列中的 ios 或 android 的效果。

| Name                  | Description                                                                                            | Type     | default | Required | Platform | HarmonyOS Support |
| --------------------- | ------------------------------------------------------------------------------------------------------ | -------- | -------- | -------- | ----------------- | ----------------- |
| `width`       | swiper width                 | number |  | Yes       | All      | yes               |
| `height`         | swiper height                             | number |  | Yes       | All      | yes               |
| `index`        | initial index bar.                                   | number | 0 | No       | All      | yes               |
| `offset`      | initial left and right or up and down offsets view.                                                               | number | 0 | No       | All      | yes               |
| `horizontal` | swiper derection is horizontal                   | boolean | true | No       | All      | yes               |
| `loop`        | swiper is loop | boolean  | true | No       | All      | yes               |
| `autoplayTimeout`               | auto play mode (in second)                       | number | 5 | No       | All      | yes               |
| `autoplayDirection`            | cycle direction control                                            | boolean  | true | No       | All      | yes               |
| `ratio`      | scaling ratio                                                         | number | 1 | No       | All      | yes               |
| `cardParams`          | swiper card advanced object                                                      | object | {} | No       | All      | yes               |
| `renderRow`               | render card view                                    | function |   | Yes    | All      | yes               |
| `onPress`         | card is clicked action                                   | function |    | No       | All      | yes               |
| `onWillChange`       | next card will show                              | function |    | No       | All      | yes               |
| `onDidChange`       | next card showed                               | function  |   | No       | All      | yes               |

cardParams is object：{cardSide,cardSmallSide,cardSpace}
<img src="../img/cardParams.png" />

## 静态方法

> [!tip] "Platform"列表示该属性在原三方库上支持的平台。

> [!tip] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

如下是 tabview 已经鸿蒙化的属性：

> [!tip] "鸿蒙支持"列为 yes 的属性表示支持鸿蒙平台，并且效果对标"原库平台"列中的 ios 或 android 的效果。

| Name                  | Description                                                                                            | Type     | Required | Platform | HarmonyOS Support |
| --------------------- | ------------------------------------------------------------------------------------------------------ | -------- | -------- | -------- | ----------------- |
| `scrollTo(index, animated = true)`       | scroll to position                | function | No       | All      | yes               |

## 其他

## 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/easyui/react-native-ezswiper) ，请自由地享受和参与开源。
