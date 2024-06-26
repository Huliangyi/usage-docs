
模板版本：v0.2.2

<p align="center">
  <h1 align="center"> <code>react-native-date-picker</code> </h1>
</p>

<p align="center">
    <a href="https://github.com/henninghall/react-native-date-picker">
        <img src="https://img.shields.io/badge/platforms-android%20|%20ios%2|%20harmony%20-lightgrey.svg" alt="Supported platforms" />
    </a>
    <a href="https://github.com/hossein-zare/react-native-dropdown-picker/blob/dev-5.x/LICENSE">
        <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License" />
    </a>
</p>


> [!TIP] [Github 地址](https://github.com/react-native-oh-library/react-native-date-picker)


## 安装与使用

正在 npm 发布中，当前请先从仓库Release中获取库 tgz，通过使用本地依赖来安装本库。

请到三方库的 Releases 发布地址查看配套的版本信息：[@react-native-oh-tpl/react-native-date-picker Releases](https://github.com/react-native-oh-library/react-native-date-picker/releases)，并下载适用版本的 tgz 包。

进入到工程目录并输入以下命令：



> [!TIP] # 处替换为 tgz 包的路径

<!-- tabs:start -->

#### **npm**

```bash
npm install @react-native-oh-tpl/react-native-date-picker@file:#
```

#### **yarn**

```bash
yarn add @react-native-oh-tpl/react-native-date-picker@file:#
```

<!-- tabs:end -->

下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名不变。

```js
import React, { useState } from 'react'
import { Button } from 'react-native'
import DatePicker from 'react-native-date-picker'

export default () => {
  const [date, setDate] = useState(new Date())
  const [open, setOpen] = useState(false)

  return (
    <>
      <Button title="Open" onPress={() => setOpen(true)} />
      <DatePicker
        modal
        open={open}
        date={date}
        onConfirm={(date) => {
          setOpen(false)
          setDate(date)
        }}
        onCancel={() => {
          setOpen(false)
        }}
      />
    </>
  )
}


```

### 兼容性

要使用此库，需要使用正确的 React-Native 和 RNOH 版本。另外，还需要使用配套的 DevEco Studio 和 手机 ROM。


请到三方库相应的 Releases 发布地址查看 Release 配套的版本信息：[@react-native-oh-tpl/react-native-date-picker Releases](https://github.com/react-native-oh-library/react-native-date-picker/releases)



## 属性

> [!tip] "Platform"列表示该属性在原三方库上支持的平台。

> [!tip] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

| props  | Description | Type | Required | Platform | HarmonyOS Support  |
| ----  | ----------- | ---- | -------- | ---- | ------------ |
| date | 当前选择的日期   | Array  | yes |     all  |       yes|
| onDateChange | 日期更改处理程序（仅限内联）   | Array  | yes |     all  |       yes|
| maximumDate | 最大可选日期   | Array  | yes |     all  |       yes|
| minimumDate | 最小可选日期。   | Array  | yes |     all  |       yes|
| mode | 日期选择器模式。“datetime”、“date”、“time”   | Array  | yes |     all  |       yes|
| onConfirm | 用户按下确认按钮时的日期回调   | Array  | yes |     all  |       yes|
| onCancel | 当用户按下取消按钮或通过在其外部按下关闭模态时回调。   | Array  | yes |     all  |       yes|
| is24hourSource | 更改24h模式（am/pm）   | Array  | yes |     all  |       yes|
| modal | 是否应使用模态的布尔值   | Array  | yes |     all  |       yes|
| open | 布尔值指示是否应打开模态。   | Array  | yes |     all  |       yes|
| minuteInterval | 可以选择分钟的间隔。   | Array  | yes |     all  |       yes|
| confirmText | 确认按钮文本。   | Array  | yes |     all  |       yes|
| cancelText | 取消按钮文本。   | Array  | yes |     all  |       yes|
| theme | 模态的主题   | Array  | yes |     all  |       yes|
| buttonColor | 确认和取消按钮的颜色   | Array  | yes |     all  |       yes|
| dividerColor | 分隔线/分隔符的颜色。   | Array  | yes |     all  |       yes|
| onStateChange | 微调器状态更改处理程序   | Array  | yes |     all  |       yes|
| locale | 日期选择器的区域设置。   | Array  | yes |     all  |       yes|
| timeZoneOffsetInMinutes | 是否应该使用模态的布尔值。   | Array  | yes |     all  |       yes|




## 遗留问题
confirmText，cancelText，theme，buttonColor，dividerColor，onStateChange，locale，timeZoneOff，setInMinutes这些属性不支持。
is24hourSource属性仅支持date属性为time。
modal属性为false属性不支持date属性为datetime。
onDateChange属性不支持modal属性为false时date属性为datetime。
maximumDate属性仅支持date为datetime。
minimumDate属性仅支持date为datetime。

## 其他

## 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/react-native-oh-library/react-native-date-picker/releases) ，请自由地享受和参与开源。
