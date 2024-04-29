> 模板版本：v0.1.3

<p align="center">
  <h1 align="center"> <code>react-native-multi-slider</code> </h1>
</p>
<p align="center">
    <a href="https://github.com/react-native-oh-library/react-native-multi-slider">
        <img src="https://img.shields.io/badge/platforms-ios%20|%20android%20|%20web%20|%20harmony%20-lightgrey.svg" alt="Supported platforms" />
    </a>
    <a href="https://github.com/react-native-oh-library/react-native-multi-slider/blob/sig/LICENSE">
        <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License" />
    </a>
</p>

> [!tip] [Github 地址](https://github.com/react-native-oh-library/react-native-multi-slider)

## 安装与使用

请到三方库的 Releases 发布地址查看配套的版本信息：[@react-native-oh-tpl/react-native-multi-slider Releases](https://github.com/react-native-oh-library/react-native-multi-slider/releases)，并下载适用版本的 tgz 包

进入到工程目录并输入以下命令：

<!-- tabs:start -->

> [!tip] # 处替换为 tgz 包的路径

#### **npm**

```bash
npm install @react-native-oh-tpl/react-native-multi-slider@file:#
```

#### **yarn**

```bash
yarn add @react-native-oh-tpl/react-native-multi-slider@file:#
```

<!-- tabs:end -->

下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名不变。

```tsx
import React from 'react';

import { StyleSheet, View, Text, ScrollView, Alert, Animated, Image } from 'react-native';
import MultiSlider from 'react-native-multi-slider';

const AnimatedView = Animated.createAnimatedComponent(View);

CustomLabel.defaultProps = {
  leftDiff: 0,
};

const width = 50;
const pointerWidth = width * 0.47;

function LabelBase(props:any) {
  const { position, value, leftDiff, pressed } = props;
  const scaleValue = React.useRef(new Animated.Value(0.1)); // Behaves oddly if set to 0
  const cachedPressed = React.useRef(pressed);

  React.useEffect(() => {
    Animated.timing(scaleValue.current, {
      toValue: pressed ? 1 : 0.1,
      duration: 200,
      delay: pressed ? 0 : 2000,
      useNativeDriver: false,
    }).start();
    cachedPressed.current = pressed;
  }, [pressed]);

  return (
    Number.isFinite(position) &&
    Number.isFinite(value) && (
      <AnimatedView
        style={[
          labelStyles.sliderLabel,
          {
            left: position - width / 2,
            transform: [
              { translateY: width },
              { scale: scaleValue.current },
              { translateY: -width },
            ],
          },
        ]}
      >
        <View style={labelStyles.pointer} />
        <Text style={labelStyles.sliderLabelText}>{value}</Text>
      </AnimatedView>
    )
  );
}

function CustomLabel(props:any) {
  const {
    leftDiff,
    oneMarkerValue,
    twoMarkerValue,
    oneMarkerLeftPosition,
    twoMarkerLeftPosition,
    oneMarkerPressed,
    twoMarkerPressed,
  } = props;

  return (
    <View style={labelStyles.parentView}>
      <LabelBase
        position={oneMarkerLeftPosition}
        value={oneMarkerValue}
        leftDiff={leftDiff}
        pressed={oneMarkerPressed}
      />
      <LabelBase
        position={twoMarkerLeftPosition}
        value={twoMarkerValue}
        leftDiff={leftDiff}
        pressed={twoMarkerPressed}
      />
    </View>
  );
}

class CustomMarker extends React.Component<any> {
  render() {
    return (
      <View>
        <Text style={markerStyles.text}>{this.props.valuePrefix}{this.props.currentValue}</Text>
        <Image
          style={markerStyles.image}
          source={
            this.props.pressed ? require('./ruby.png') : require('./diamond.png')
          }
          resizeMode="contain"
        />
        <Text style={markerStyles.text}>{this.props.valueSuffix}{this.props.currentValue}</Text>
      </View>
    );
  }
}

function MultiSliderProps(){

    // 滑动指标配置
    const touchDimensionsConfig = {height: 60,width: 60,borderRadius: 10,slipDisplacement: 200}

    // 当值开始变化时回调
    const onValuesChangeStart = () => Alert.alert('Success', '值开始变化时回调')

    // 值改变时回调
    const onValuesChange = () => Alert.alert('Success', '值改变时回调')

    // 当值停止变化时回调
    const onValuesChangeFinish = () => Alert.alert('Success', '值停止变化时回调')
    
    // 第一个光标切换时回调
    const onToggleOne = () =>  Alert.alert('Success', '第一个光标切换回调')

    // 第二个光标切换时回调
    const onToggleTwo = () =>  Alert.alert('Success', '第二个光标切换回调')    


    return (
                <ScrollView>
            <View style={styles.container}>
                <Text style={styles.title}>MultiSlider功能验证</Text>
                <View style={styles.sliders}>
                    <Text style={styles.text}>values（设置values）</Text>
                    <MultiSlider values={[1, 6]} />

                    <Text style={styles.text}>onValuesChangeStart（值开始变化触发回调）</Text>
                    <MultiSlider  onValuesChangeStart={onValuesChangeStart} />

                    <Text style={styles.text}>onValuesChange（值改变时回调触发回调）</Text>
                    <MultiSlider  onValuesChange={onValuesChange} />

                    <Text style={styles.text}>onValuesChangeFinish（当值停止变化时回调）</Text>
                    <MultiSlider  onValuesChangeFinish={onValuesChangeFinish} />

                    <Text style={styles.text}>sliderLength（滑块长度{100}）</Text>
                    <MultiSlider  sliderLength={100} />

                    <Text style={styles.text}>touchDimensions（滑动指标borderRadius 50）</Text>
                    <MultiSlider  touchDimensions={touchDimensionsConfig} />

                    <Text style={styles.text}>enableLabel（开启自定义标签）</Text>
                    <MultiSlider  enableLabel customLabel={CustomLabel} /> 

                    <Text style={styles.text}>customMarker（自定义光标）</Text>
                    <MultiSlider  customMarker={CustomMarker} /> 

                    <Text style={styles.text}>customMarkerLeft/Right（自定义左右光标）</Text>
                    <MultiSlider 
                    values={[1, 1]} 
                    customMarkerLeft={() => <CustomMarker/>} 
                    customMarkerRight={() => <CustomMarker pressed />} 
                    />

                    <Text style={styles.text}>isMarkersSeparated（禁止两个光标重叠）</Text>
                    <MultiSlider values={[1, 10]} isMarkersSeparated={true}  />

                    <Text style={styles.text}>min（滑块可用最小值3）</Text>
                    <MultiSlider  enableLabel min={3} />

                    <Text style={styles.text}>max（滑块可用最大值8）</Text>
                    <MultiSlider  enableLabel max={8} /> 

                    <Text style={styles.text}>step（滑块步长5）</Text>
                    <MultiSlider  enableLabel step={5} />

                    <Text style={styles.text}>optionsArray（节点标记）</Text>
                    <MultiSlider  enableLabel optionsArray={[2, 6, 9]} />                    

                    <Text style={styles.text}>style（滑块样式）</Text>
                    <MultiSlider
                        
                        containerStyle={{ backgroundColor: 'lightblue', padding: 10 }}
                        trackStyle={{ backgroundColor: 'gray', height: 5 }}
                        selectedStyle={{ backgroundColor: 'blue' }}
                        unselectedStyle={{ backgroundColor: 'lightgray' }}
                        markerContainerStyle={{ backgroundColor: 'transparent', borderColor: 'blue', borderWidth: 2 }}
                        markerStyle={{ backgroundColor: 'blue', width: 20, height: 20, borderRadius: 10 }}
                        pressedMarkerStyle={{ backgroundColor: 'darkblue' }}
                    />

                    <Text style={styles.text}>valuePrefix（值的前缀 b）</Text>
                    <MultiSlider values={[1, 10]} customMarker={CustomMarker} valuePrefix='b' />

                    <Text style={{...styles.text, marginTop: 20}}>valueSuffix（值的后缀 a）</Text>
                    <MultiSlider values={[1, 10]} customMarker={CustomMarker} valueSuffix='a' />

                    <Text style={styles.text}>enabledOne（启用第一个光标）</Text>
                    <MultiSlider values={[1, 10]} enabledOne={false} />

                    <Text style={styles.text}>enabledTwo（启用第二个光标）</Text>
                    <MultiSlider values={[1, 10]} enabledTwo={false} />

                    <Text style={styles.text}>onToggleOne</Text>
                    <MultiSlider values={[1, 10]} onToggleOne={onToggleOne} />

                    <Text style={styles.text}>onToggleTwo</Text>
                    <MultiSlider values={[1, 10]} onToggleTwo={onToggleTwo} />

                    <Text style={styles.text}>allowOverlap（允许光标重叠）</Text>
                    <MultiSlider values={[1, 10]} enableLabel allowOverlap={false} />

                    <Text style={styles.text}>snapped（步进式移动光标）</Text>
                    <MultiSlider
                      sliderLength={300}
                      step={3}
                      snapped={true}
                    /> 

                    <Text style={styles.text}>vertical（垂直方向）</Text>
                    <MultiSlider  vertical={true} />

                    <Text style={styles.text}>markerOffsetX（横向偏移）</Text>
                    <MultiSlider  markerOffsetX={10} />

                    <Text style={styles.text}>markerOffsetY（纵向偏移）</Text>
                    <MultiSlider  markerOffsetY={10} />

                    <Text style={styles.text}>minMarkerOverlapDistance（避免大光标重叠）</Text>
                    <MultiSlider values={[1, 10]} minMarkerOverlapDistance={100} />

                    <Text style={styles.text}>imageBackgroundSource（背景图片）</Text>
                    <MultiSlider  imageBackgroundSource={require('./logo-og.png')} />
                </View>
            </View>
        </ScrollView>
    )
}

const labelStyles = StyleSheet.create({
  parentView: {
    position: 'relative',
  },
  sliderLabel: {
    position: 'absolute',
    justifyContent: 'center',
    bottom: '100%',
    width: width,
    height: width,
  },
  sliderLabelText: {
    textAlign: 'center',
    lineHeight: width,
    borderRadius: width / 2,
    borderWidth: 2,
    borderColor: '#999',
    backgroundColor: '#fff',
    flex: 1,
    fontSize: 18,
    color: '#aaa',
  },
  pointer: {
    position: 'absolute',
    bottom: -pointerWidth / 4,
    left: (width - pointerWidth) / 2,
    transform: [{ rotate: '45deg' }],
    width: pointerWidth,
    height: pointerWidth,
    backgroundColor: '#999',
  },
});

const markerStyles = StyleSheet.create({
  image: {
    height: 40,
    width: 40,
  },
  text: {
    alignSelf: 'center',
    paddingVertical: 20,
  },
  title: {
    fontSize: 30,
  },  
});

const styles = StyleSheet.create({
    container: {
      flex: 1,
      flexDirection: 'column',
      justifyContent: 'center',
      alignItems: 'center',
    },
    sliders: {
      margin: 20,
      width: 280,
    },
    text: {
      alignSelf: 'center',
      paddingVertical: 20,
    },
    title: {
      fontSize: 30,
    },
    sliderOne: {
      flexDirection: 'row',
      justifyContent: 'space-around',
    },
  });

export default MultiSliderProps;
```

## 约束与限制

### 兼容性

要使用此库，需要使用正确的 React-Native 和 RNOH 版本。另外，还需要使用配套的 DevEco Studio 和 手机 ROM。

请到三方库相应的 Releases 发布地址查看 Release 配套的版本信息：[@react-native-oh-tpl/react-native-multi-slider Releases](https://github.com/react-native-oh-library/react-native-multi-slider/releases)

本文档内容基于以下版本验证通过：

1. RNOH：0.72.20; SDK：HarmonyOS NEXT Developer Beta1; IDE：DevEco Studio 5.0.3.200; ROM：3.0.0.18;

## 属性

> [!tip] "Platform"列表示该属性在原三方库上支持的平台。

> [!tip] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

以下属性已验证，详情见 [react-native-multi-slider 源库地址](https://github.com/ptomasroos/react-native-multi-slider)

**组件 MultiSlider**

| Name                                                                              | Description                                                                                                                                                                                                                                                                                                    | Type              | Required | Platform | HarmonyOS Support |
| --------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------- | -------- | -------- | ----------------- |
| values                                                                            | Prefixed values of the slider.                                                                                                                                                                                                                                                                                 | array of numbers  | NO       | All      | YES               |
| onValuesChangeStart                                                               | Callback when the value starts changing                                                                                                                                                                                                                                                                        | function          | NO       | All      | YES               |
| onValuesChange                                                                    | Callback when the value changes                                                                                                                                                                                                                                                                                | function          | NO       | All      | YES               |
| onValuesChangeFinish                                                              | Callback when the value stops changing                                                                                                                                                                                                                                                                         | function          | NO       | All      | YES               |
| sliderLength                                                                      | Length of the slider                                                                                                                                                                                                                                                                                           | number            | NO       | All      | YES               |
| touchDimensions                                                                   | Defines the size of the touch area of the slider                                                                                                                                                                                                                                                               | object            | NO       | All      | YES               |
| enableLabel                                                                       | Enable the label rendering                                                                                                                                                                                                                                                                                     | function          | NO       | All      | YES               |
| customLabel                                                                       | Component used for rendering a label above the cursors.                                                                                                                                                                                                                                                        | function          | NO       | All      | YES               |
| customMarker                                                                      | Component used for the cursor.                                                                                                                                                                                                                                                                                 | function          | NO       | All      | YES               |
| customMarkerLeft                                                                  | Component used for the left cursor.                                                                                                                                                                                                                                                                            | function          | NO       | All      | YES               |
| customMarkerRight                                                                 | Component used for the right cursor.                                                                                                                                                                                                                                                                           | function          | NO       | All      | YES               |
| isMarkersSeparated                                                                | Enable custom left and right cursors                                                                                                                                                                                                                                                                           | boolean           | NO       | All      | YES               |
| min                                                                               | Minimum value available in the slider.                                                                                                                                                                                                                                                                         | number            | NO       | All      | YES               |
| max                                                                               | Maximum value available in the slider.                                                                                                                                                                                                                                                                         | number            | NO       | All      | YES               |
| step                                                                              | Step value of the slider.                                                                                                                                                                                                                                                                                      | number            | NO       | All      | YES               |
| optionsArray                                                                      | Possible values of the slider. Ignores min and max.                                                                                                                                                                                                                                                            | array of numbers  | NO       | All      | YES               |
| {container/track/selected/unselected/ markerContainer/marker/pressedMarker} Style | Styles for the slider                                                                                                                                                                                                                                                                                          | style object      | NO       | All      | YES               |
| valuePrefix                                                                       | Prefix added to the value.                                                                                                                                                                                                                                                                                     | string            | NO       | All      | YES               |
| valueSuffix                                                                       | Suffix added to the value.                                                                                                                                                                                                                                                                                     | string            | NO       | All      | YES               |
| enabledOne                                                                        | Enables the first cursor                                                                                                                                                                                                                                                                                       | boolean           | NO       | All      | YES               |
| enabledTwo                                                                        | Enables the second cursor                                                                                                                                                                                                                                                                                      | boolean           | NO       | All      | YES               |
| onToggleOne                                                                       | Listener when first cursor toggles.                                                                                                                                                                                                                                                                            | function callback | NO       | All      | YES               |
| onToggleTwo                                                                       | Listener when second cursor toggles.                                                                                                                                                                                                                                                                           | function callback | NO       | All      | YES               |
| allowOverlap                                                                      | Allow the overlap within the cursors.                                                                                                                                                                                                                                                                          | boolean           | NO       | All      | YES               |
| snapped                                                                           | Use this when you want a fixed position for your markers, this will split the slider in N specific positions                                                                                                                                                                                                   | boolean           | NO       | All      | YES               |
| vertical                                                                          | Use vertical orientation instead of horizontal.                                                                                                                                                                                                                                                                | boolean           | NO       | All      | YES               |
| markerOffsetX                                                                     | Offset first cursor.                                                                                                                                                                                                                                                                                           | number            | NO       | All      | YES               |
| markerOffsetY                                                                     | Offset second cursor.                                                                                                                                                                                                                                                                                          | number            | NO       | All      | YES               |
| minMarkerOverlapDistance                                                          | if this is > 0 and allowOverlap is false, this value will determine the closest two markers can come to each other. This can be used for cases where you have two markers large cursors and you don't want them to overlap. Note that markers will still overlap at the start if starting values are too near. | number            | NO       | All      | YES               |
| imageBackgroundSource                                                             | Specifies the source required for the ImageBackground                                                                                                                                                                                                                                                          | string            | NO       | All      | YES               |

## 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/APSL/react-native-multi-slider/blob/master/LICENSE) ，请自由地享受和参与开源。
