模板版本：v0.1.3

<p align="center">
  <h1 align="center"> <code>react-native-fit-image</code> </h1>
</p>
<p align="center">
    <a href="https://github.com/huiseoul/react-native-fit-image">
        <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License" />
    </a>
</p>




> [!TIP] [Github 地址](https://github.com/huiseoul/react-native-fit-image)

## 安装与使用

进入到工程目录并输入以下命令：

<!-- tabs:start -->

#### **npm**

```bash
npm install react-native-fit-image@1.5.5
```

#### **yarn**

```bash
yarn add react-native-fit-image@1.5.5
```

<!-- tabs:end -->

下面的代码展示了这个库的基本使用场景：

```tsx
import React,{useState} from 'react'
import {View,StyleSheet,Text,ScrollView,SafeAreaView,Image,Button} from "react-native"
import FitImage from "react-native-fit-image"
var styles = StyleSheet.create({
    fitImage:{
        borderRadius:20,
        borderColor:'red',
        borderWidth:1
    },
    fitImageWithSize:{
        height:200,
        width:'100%'
    }
});
const FitImageDemo=()=>{
    // 测试onLoad
    const [onLoadDatea,setOnLoad] = useState('初始onLoad值111')
    // 获取图片尺寸
    const [imgSizeNum,getImageSizeNum] = useState(0)
    const img1 = require('./assets/expo.png')
    const getImageSize = ()=>{
        let res = Image.resolveAssetSource(img1)
        getImageSizeNum(res.width)
    }
    return (
        <SafeAreaView>
            <ScrollView>
                <View>
                    <Text>验证网略图片</Text>
                    <FitImage  style={styles.fitImageWithSize} 
                        source={{uri:"https://octodex.github.com/images/stormtroopocat.jpg"}}>
                    </FitImage>
                </View>
                <View>
                    <Text>获取图片宽度</Text>
                    <FitImage  style={styles.fitImageWithSize} source={require('./assets/expo.png')}>
                    </FitImage>
                    <Text>宽度：{imgSizeNum}</Text>
                    <Button onPress={()=>{getImageSize()}} title='调用image图片宽高'></Button>
                </View>
                <View>
                    <Text>验证图片圆角</Text>
                    <FitImage  style={{...styles.fitImageWithSize,...styles.fitImage}} 
                        source={require('./assets/expo.png')}>
                    </FitImage>
                    <Text>宽度：{imgSizeNum}</Text>
                    <Button onPress={()=>{getImageSize()}} title='调用image图片宽高'></Button>
                </View>
                <View style={{width:'100%',height:100}}>
                    <Text>测试resizeMode(cover contain stretch repeat center)，值为cover</Text>
                    <FitImage resizeMode='cover' style={{...styles.fitImageWithSize}} source={require('./assets/expo.png')}>
                    </FitImage>
                </View>
                <View style={{width:'100%',height:100}}>
                    <Text>测试resizeMode(cover contain stretch repeat center)，值为contain</Text>
                    <FitImage resizeMode='contain' style={{...styles.fitImageWithSize}} source={require('./assets/expo.png')}>
                    </FitImage>
                </View>
                <View style={{width:'100%',height:100}}>
                    <Text>测试resizeMode(cover contain stretch repeat center)，值为stretch</Text>
                    <FitImage resizeMode='stretch' style={{...styles.fitImageWithSize}} source={require('./assets/expo.png')}>
                    </FitImage>
                </View>
                <View style={{width:'100%',height:100}}>
                    <Text>测试resizeMode(cover contain stretch repeat center)，值为repeat</Text>
                    <FitImage resizeMode='repeat' style={{...styles.fitImageWithSize}} source={require('./assets/expo.png')}>
                    </FitImage>
                </View>
                <View style={{width:'100%',height:100}}>
                    <Text>测试resizeMode(cover contain stretch repeat center)，值为center</Text>
                    <FitImage resizeMode='center' style={{...styles.fitImageWithSize}} source={require('./assets/expo.png')}>
                    </FitImage>
                </View>
                <View>
                    <Text>第一个测试onLoad</Text>
                    <Text>{onLoadDatea}</Text>
                    <FitImage onLoad={()=>{setTimeout(()=>{setOnLoad('改变后onLoad值222')},2000)}}
                        style={styles.fitImageWithSize} 							
                        source={require('./assets/expo.png')}>
                    </FitImage>
                </View>
                <View>
                    <Text>第五个测试属性indicator(加载器  true/false)，indicatorColor(加载器颜色)，indicatorSize(加载器大小(small | 						large)) =====》indicator值为true，indicatorSize值为large  网络图片</Text>
                    <FitImage
                        indicator={true} // disable loading indicator
                        indicatorColor="red" // react native colors or color codes like #919191
                        indicatorSize="large" // (small | large) or integer
                        source={{ uri: 'https://facebook.github.io/react-native/docs/assets/favicon.png' }}
                        style={{...styles.fitImage,...styles.fitImageWithSize}}
                        />
                </View>
                <View>
                    <Text>第六个测试属性indicator(加载器  true/false)，indicatorColor(加载器颜色)，indicatorSize(加载器大小(small | large 					| number)) =====》indicator值为true，indicatorSize值为small</Text>
                    <FitImage
                        indicator={true} // disable loading indicator
                        indicatorColor="red" // react native colors or color codes like #919191
                        indicatorSize="small" // (small | large) or integer
                        source={require('./assets/expo.png')}
                        style={{...styles.fitImage,...styles.fitImageWithSize}}
                        />
                </View>
                <View>
                    <Text>第七个测试属性indicator(加载器  true/false)，indicatorColor(加载器颜色)，indicatorSize(加载器大小(small | large 					| number)) =====》indicator值为true，indicatorSize值为number</Text>
                    <FitImage
                        indicator={true} // disable loading indicator
                        indicatorColor="red" // react native colors or color codes like #919191
                        indicatorSize={20} // (small | large) or integer
                        source={require('./assets/expo.png')}
                        style={{...styles.fitImage,...styles.fitImageWithSize}}
                        />
                </View>
                <View>
                    <Text>第八个测试属性indicator(加载器  true/false)，indicatorColor(加载器颜色)，indicatorSize(加载器大小(small | large 					| number)) =====》indicator值为false，indicatorSize值为number</Text>
                    <Text>为false预加载器不显示</Text>
                    <FitImage
                        indicator={false} // disable loading indicator
                        indicatorColor="red" // react native colors or color codes like #919191
                        indicatorSize={20} // (small | large) or integer
                        source={require('./assets/expo.png')}
                        style={{...styles.fitImage,...styles.fitImageWithSize}}
                        />
                </View>
                <View>
                    <Text>不加宽高，看图片是否能出来</Text>
                    <FitImage
                        source={require('./assets/expo.png')}
                        />
                </View>
                <View>
                    <Text>测试blurRadius(模糊滤镜，值越大越模糊)</Text>
                    <FitImage
                        source={require('./assets/expo.png')}
                        style={{...styles.fitImage,...styles.fitImageWithSize}}
                        />
                </View>
            </ScrollView>
        </SafeAreaView>
    )
}
export default FitImageDemo;
```

## 兼容性

在以下版本验证通过

1. RNOH：0.72.13; SDK：HarmonyOS NEXT Developer Preview1; IDE：DevEco Studio 4.1.3.500; ROM：204.1.0.59;

## 属性

| Name               | Description                                                  | Type          | Required | Platform    | HarmonyOS Support |
| ------------------ | ------------------------------------------------------------ | ------------- | -------- | ----------- | ----------------- |
| `style`            | 图片宽(width)高(height)，边框等样式                          | object        | yes      | Android IOS | YES               |
| `source`           | 图片文件源：                                                                                               本地图片 source={require('./assets/expo.png')}；<br />网略图片 source={{uri:"https://octodex.github.com/images/stormtroopocat.jpg"}} | string        | yes      | Android IOS | YES               |
| `width`            | 图片style中属性                                              | number        | yes      | Android IOS | YES               |
| `height`           | 图片style中属性                                              | number        | yes      | Android IOS | YES               |
| `borderRadius`     | 图片样式（圆角）                                             | number        | No       | Android IOS |                   |
| `indicator`        | 加载器值为true/false (默认true)                              | boolean       | No       | Android IOS | YES               |
| `onProgress`       | 加载器颜色                                                   | string        | No       | Android IOS | YES               |
| `indicatorSize`    | 加载器大小  值：`large`  `small` number(例: indicatorSize={20} ) | string/number | No       | Android IOS | YES               |
| resizeMode         | 图片布局  值(cover contain stretch repeat center)                           `cover`: 在保持图片宽高比的前提下缩放图片，直到宽度和高度都大于等于容器视图的尺寸（如果容器有 padding 内衬的话，则相应减去）。**译注**：这样图片完全覆盖甚至超出容器，容器中不留任何空白。 `contain`: 在保持图片宽高比的前提下缩放图片，直到宽度和高度都小于等于容器视图的尺寸（如果容器有 padding 内衬的话，则相应减去）。**译注**：这样图片完全被包裹在容器中，容器中可能留有空白。 `stretch`: 拉伸图片且不维持宽高比，直到宽高都刚好填满容器。 `repeat`: 重复平铺图片直到填满容器。图片会维持原始尺寸，但是当尺寸超过容器时会在保持宽高比的前提下缩放到能被容器包裹。 `center`: 居中不拉伸。 | string        | No       | Android IOS | YES               |
| blurRadius         | 图片模糊滤镜（值越大越模糊）                                 | number        | No       | Android IOS | YES               |
| onLoad             | 图片加载成功回调                                             | Function      | No       | Android IOS | YES               |
| resolveAssetSource | 获取本地图片宽高                                                                                 用法：const img1 = require('./assets/expo.png')                                                    let  res = Image.resolveAssetSource(img1) | Function      | No       | Android IOS | YES               |



## 原库已知问题

1. 其中在React Native官网文档中，找不到`orginalWidth`与`orginalHeight`这两个属性，由于它们已被废弃，这些属性最初是用于`Image`组件中制定图像的原始高度与宽度，由于react-native-fit-image三方库依赖react native中Image组件，在Image组件中找不到`orginalWidth`与`orginalHeight`，但在React Native 0.50版本以后，这些属性不建议使用，取而代之的是，您可以使用`style`属性里面设置宽高 https://www.reactnative.cn/docs/next/image#testid；
2. 在react-native-fit-image三方库中`onError`.`onLoadEnd`.`onLoadStart`.`onLayout`回调方法，在原库文档（react-native-fit-image）作者已说明并没有适配，有待开发[issues#76](https://github.com/huiseoul/react-native-fit-image/issues/76)



## 其他