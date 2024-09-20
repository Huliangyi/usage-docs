> 模板版本：v0.2.2

<p align="center">
  <h1 align="center"> <code>react-native-vconsole</code> </h1>
</p>
<p align="center">
    <a href="https://github.com/react-navigation/react-navigation/tree/6.x/packages/bottom-tabs">
        <img src="https://img.shields.io/badge/platforms-android%20|%20ios%20|%20harmony%20-lightgrey.svg" alt="Supported platforms" />
    </a>
    <a href="https://github.com/kafudev/react-native-vconsole/blob/main/LICENSE">
        <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License" />
    </a>
</p>


> [!TIP]
>
>  [Github 地址](https://github.com/kafudev/react-native-vconsole)

## 安装与使用


#### **npm**

```bash
npm i @kafudev/react-native-vconsole@0.1.11
```

#### **yarn**

```bash
yarn add @kafudev/react-native-vconsole@0.1.11
```


下面的代码展示了这个库的基本使用场景：

```js
import React, { useState } from 'react';
import { StyleSheet, View, Text, Button } from 'react-native';
import Vconsole from '@kafudev/react-native-vconsole';

const SEVERITIES = ['Log', 'Info', 'Warn', 'Error', 'All'] as const;

export const ConsoleTest = () => {
  return (
    <View style={styles.container}>
      <PropsType />
      <Log />
    </View>
  );
};


const styles = StyleSheet.create({
  container: {
    position: 'absolute', // 绝对定位
    bottom: 210, // 底部边界与父容器底部对齐
    width: '100%',
    height: 200,
    borderWidth: 1,
    borderColor: 'red',
    button: 0
  },
  container1: {
    width: '100%',
    height: 200,
    borderWidth: 1,
    borderColor: 'Black',
    paddingVertical: 20,
    button: 0
  },
  box: {
    width: 60,
    height: 60,
  },
});

function Log() {
  return (
    <View style={styles.container1}>
      <Button title="addLog" onPress={addLog} />
      <Button title="addInfoLog" onPress={addInfoLog} />
      <Button title="addWarnLog" onPress={addWarnLog} />
      <Button title="addErrorLog" onPress={addErrorLog} />
    </View>
  );
}

function addLog() {
  console.log('this is a manual log message.');
}
function addInfoLog() {
  console.info('this is a manual info log message.');
}
function addWarnLog() {
  console.warn('this is a manual info warn message.');
}
function addErrorLog() {
  console.error('this is a manual info error message.');
}

function PropsType() {
  const appInfo = {
    原生构建类型: "1",
    原生版本号: "ConfigReader.VERSION_NAME",
    原生构建时间: "ConfigReader.BUILD_TIME",
    热更新版本号: "codePushStore.info.label",
    热更新详情: "codePushStore.info.desc"
  }
  const [Btn, setBtn] = useState(true)
  const [Btn2, setBtn2] = useState(false);
  return (
    <View style={styles.container1}>

      <Vconsole appInfo={appInfo} console={false} showBtn={Btn} />
      {/* <Text>Result: 'testVConsole'</Text> */}
      <Vconsole appInfo={appInfo} console={true} showBtn={Btn2} />
      <View style={{ marginTop: 5, width: 100 }}><Button title='showBtn' onPress={() => {
        setBtn(!Btn),setBtn2(false)
      }} />
      </View>
      <View style={{ marginTop: 5, width: 100 }}><Button title='showBtn2' onPress={() => {
        setBtn2(!Btn2),setBtn(false)
      }} />
      </View>
    </View>

  );

}

export default ConsoleTest;
```

## 约束与限制

### 兼容性

本文档内容基于以下版本验证：

1. RNOH: 0.72.20; SDK：HarmonyOS NEXT Developer Preview2; IDE：DevEco Studio 5.0.3.200; ROM：3.0.0.18;

## 属性

> [!tip] 
>
> "Platform"列表示该属性在原三方库上支持的平台。

> [!tip]
>
>  "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

| Name    | Description                              | Type    | Required | Platform | HarmonyOS Support |
| ------- | ---------------------------------------- | ------- | -------- | -------- | ----------------- |
| appInfo | Customized Version Info you want to show | json    | no       | All      | yes               |
| panels  | Custom panels                            | json    | no       | All      | yes               |
| console | Whether to show console                  | boolean | no       | All      | yes               |
| showBtn | Whether to show buttons                  | boolean | no       | All      | yes               |

## 遗留问题

- [ ] 无法使用Clipboard相关功能，其已从rn框架中移除
- [ ] 无法启用DevMenu菜单，在新版本rn框架中已经将其从NativeModules移除

## 其他

## 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/callstack/react-native-slider/blob/main/LICENSE.md) ，请自由地享受和参与开源。
