> 文档模板：v0.4.1

# <center>react-native-indicators</center>

## 简介

react-native-indicators是一个为应用设计的加载指示器组件库，提供了多种风格的活动指示器。

## 下载安装

使用RNOH0.61框架的工程需要根据该文档配置，RNOH0.61框架指导文档：https://gitcode.com/CPF-RN/usage-docs/blob/br_rnoh0.61/zh-cn/rnoh0.61_usage.md

进入到工程目录并输入以下命令：

**npm**

```bash
npm install react-native-indicators@0.17.0
```

**yarn**

```bash
yarn add react-native-indicators@0.17.0
```

## 约束与限制

### 兼容性

本文档内容基于以下版本验证通过：

1. RNOH: 0.61; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

## 使用示例
下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名不变。

```javascript
import React, { Component } from 'react';
import { AppRegistry, StatusBar, View, Platform, Dimensions } from 'react-native';
import {
  BallIndicator,
  BarIndicator,
  DotIndicator,
  MaterialIndicator,
  PacmanIndicator,
  PulseIndicator,
  SkypeIndicator,
  UIActivityIndicator,
  WaveIndicator,
} from 'react-native-indicators';
const { width, height } = Dimensions.get('window');


 export class IndicatorsTestExample extends Component {
    render() {
      return (
        <View style={styles.container}>
          <View style={styles.row}>
            <View style={styles.flex}>
              <BallIndicator color='white' animationDuration={800} />
            </View>

            <View style={styles.flex}>
              <PulseIndicator color='white' />
            </View>

            <View style={styles.flex}>
              <SkypeIndicator color='white' />
            </View>
          </View>

          <View style={styles.row}>
            <View style={styles.flex}>
              <WaveIndicator color='white' />
            </View>

            <View style={styles.flex}>
              <WaveIndicator color='white' waveMode='outline' />
            </View>

            <View style={styles.flex}>
              <WaveIndicator color='white' count={2} waveFactor={0.1} />
            </View>
          </View>

          <View style={styles.row}>
            <View style={styles.flex}>
              <UIActivityIndicator color='white' />
            </View>

            <View style={styles.flex}>
              <MaterialIndicator color='white' />
            </View>

            <View style={styles.flex}>
              <PacmanIndicator color='white' />
            </View>
          </View>

          <View style={styles.row}>
            <View style={styles.flex}>
              <BarIndicator color='white' count={5} />
            </View>
          </View>

          <View style={styles.row}>
            <View style={styles.flex}>
              <DotIndicator
                count={3}
                color='white'
                animationDuration={800}
              />
            </View>

            <View style={styles.flex}>
              <DotIndicator
                style={styles.reverse}
                count={3}
                color='white'
                animationDuration={800}
              />
            </View>
          </View>
        </View>
      );
    }
  }

const styles = {
  container: {
  height: height-100,
    backgroundColor: '#01579B',
    padding: 20,
  },

  row: {
    flex: 1,
    flexDirection: 'row',
  },

  reverse: {
    transform: [{
      rotate: '180deg',
    }],
  },

  flex: {
    flex: 1,
  },
};
```

## 接口说明

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS平台支持 该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

### Common properties


| 名称 |  参数类型 | 必填 | 平台 | HarmonyOS平台支持  | 描述 |
| ---- |  ---- | -------- | -------- | ------------------ |----------- |
| animationEasing | Function  | No | All | Yes |动画缓动函数	|
| animationDuration | Number | No | All | Yes |	动画持续时间（毫秒） | 
| animating | Boolean | No | All  | Yes |	动画开关 |
| interaction | Boolean | No | All | Yes |动画是否为交互式 | 
| hidesWhenStopped |Boolean | No | All | Yes | 未动画时隐藏 |

### BallIndicator

| 名称 |  参数类型 | 必填 | 平台 | HarmonyOS平台支持  |描述 |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| color |  String  | No | All      | Yes |组件颜色    |
| count |  Number  | No | All      | Yes |组件数量    |
| size  |  Number  | No | All      | Yes |基础组件尺寸    |


### BarIndicator 

| 名称 |  参数类型 | 必填 | 平台 | HarmonyOS平台支持  |描述 |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| color | String  | No | All      | Yes | 组件颜色    |
| count | Number  | No | All      | Yes | 组件数量     |
| size  | Number  | No | All      | Yes | 基础组件尺寸    | 

### DotIndicator  

| 名称 |  参数类型 | 必填 | 平台 | HarmonyOS平台支持  |描述 |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| color | String  | No | All      | Yes | 组件颜色    |
| count | Number  | No | All      | Yes | 组件数量    | 
| size  | Number  | No | All      | Yes | 基础组件尺寸    | 

### MaterialIndicator   

| 名称 |  参数类型 | 必填 | 平台 | HarmonyOS平台支持  |描述 |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| color  |  String  | No | All | Yes | 组件颜色 |
| trackWidth  | Number  | No | All | Yes | 指示器轨道宽度 |
| size  | Number  | No | All | Yes |  基础组件尺寸 |

### PacmanIndicator    

| 名称 |  参数类型 | 必填 | 平台 | HarmonyOS平台支持  |描述 |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| color | String  | No | All      | Yes | 组件颜色    | 
| size  | Number  | No | All      | Yes | 基础组件尺寸    |

### PulseIndicator     

| 名称 |  参数类型 | 必填 | 平台 | HarmonyOS平台支持  |描述 |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| color |  String  | No | All      | Yes | 组件颜色    |
| size  |  Number  | No | All      | Yes | 基础组件尺寸    |

### SkypeIndicator    

| 名称 |  参数类型 | 必填 | 平台 | HarmonyOS平台支持  |描述 |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| color | String  | No | All      | Yes | 组件颜色    |
| count | Number  | No | All      | Yes | 组件数量    |
| size  | Number  | No | All      | Yes | 基础组件尺寸    |
| minScale | Number  | No | All      | Yes | 最小组件缩放比例    |
| maxScale | Number  | No | All      | Yes | 最大组件缩放比例    |

### UIActivityIndicator    

| 名称 |  参数类型 | 必填 | 平台 | HarmonyOS平台支持  |描述 |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| color | String  | No | All | Yes | 组件颜色 |
| count | Number  | No | All | Yes | 组件数量  |
| size  | Number  | No | All | Yes | 基础组件尺寸 |

### WaveIndicator     

| 名称 |  参数类型 | 必填 | 平台 | HarmonyOS平台支持  |描述 |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| color | String | No | ALL | Yes | 组件颜色 |
| count | Number | No | ALL | Yes | 组件数量 |
| size  | Number | No | ALL | Yes | 基础组件尺寸 |
| waveFactor| Number | No | ALL | Yes |  波浪基数 | 
| waveMode  | String | No | ALL | Yes | 波浪外观 |

## 遗留问题

## 其他
  
## 目录结构
````
/react-native-indicators  # 项目根目录
├── example              # 示例工程
├── src                 
│    └─ components # 功能组件  
├── src  # 入口文件       
├── README.md           # 中文安装使用方法 
├── README_en.md   # 英文安装使用方法                  
````
  
## 贡献代码

## 开源协议

本项目基于 [The BSD License (BSD)](https://github.com/n4kz/react-native-indicators/blob/master/license.txt) ，请自由地享受和参与开源。