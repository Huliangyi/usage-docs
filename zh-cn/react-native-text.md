> 模板版本：v0.4.1

# <center>react-native-text</center>

## 简介

react-native-text 根据设备宽度调整字体大小。

## 下载安装

使用RNOH0.61框架的工程需要根据该文档配置，RNOH0.61框架指导文档：https://gitcode.com/CPF-RN/usage-docs/blob/br_rnoh0.61/zh-cn/rnoh0.61_usage.md

进入到工程目录并输入以下命令：

**npm**

```bash
npm install react-native-text@1.2.2
```

**yarn**

```bash
yarn add react-native-text@1.2.2
```
## 约束与限制

### 兼容性

本文档内容基于以下版本验证通过：

1. RNOH: 0.61; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

### 权限要求

## 使用示例

下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名不变。

```javascript
import React, { PropTypes } from 'react';
import { StyleSheet } from 'react-native';
import ScalableText from 'react-native-text';

const WelcomeText = ({ text }) => <ScalableText style={styles.text}>{text}</ScalableText>;

const styles = StyleSheet.create({
  text: {
    color: 'tomato',
    fontSize: 28,
  },
});

export default WelcomeText;
```

## 使用说明


## 接口说明

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS平台支持"列为 yes 表示 HarmonyOS平台支持 该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

### 组件

| 名称       | 参数类型                            | 必填 | 平台 | HarmonyOS平台支持 | 描述           |
| ---------- | ----------------------------------- | ---- | ---- | ------------------- | -------------- |
| scaleText|object| yes  | all  | yes                 | 调节字体大小适应设备 |
| useScaleText |object | yes  | all  | yes                 | 自动监听屏幕变化，调节字体大小适应设备 |


## 遗留问题


## 其他

无

## 目录结构

````
/react-native-text  # 项目根目录
├── src                  # TS代码
│    └─ index.tsx  # 组件导出  
├── README.md           # 安装使用方法  
````

## 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/knowbody/react-native-text/blob/master/LICENSE) ，请自由地享受和参与开源。

