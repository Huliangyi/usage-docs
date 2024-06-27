
模板版本：v0.2.2

<p align="center">
  <h1 align="center"> <code>react-native-date-picker</code> </h1>
</p>

<p align="center">
    <a href="https://github.com/henninghall/react-native-date-picker">
        <img src="https://img.shields.io/badge/platforms-android%20|%20ios%2|%20harmony%20-lightgrey.svg" alt="Supported platforms" />
    </a>
    <a href="https://github.com/henninghall/react-native-date-picker/tree/master?tab=MIT-1-ov-file">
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
| date | The currently selected date.   | Array  | yes |     all  |       yes|
| onDateChange | Date change handler ( Inline only )   | Array  | yes |     all  |       yes|
| maximumDate | Maximum selectable date.
Example: new Date("2021-12-31")   | Array  | yes |     all  |       partially|
| minimumDate | Minimum selectable date.
Example: new Date("2021-01-01")   | Array  | yes |     all  |       partially|
| mode | The date picker mode. "datetime", "date", "time"   | Array  | yes |     all  |       yes|
| onConfirm | Modal only: Date callback when user presses confirm button   | Array  | yes |     all  |       yes|
| onCancel | odal only: Callback for when user presses cancel button or closing the modal by pressing outside it.   | Array  | yes |     all  |       yes|
| is24hourSource | Change how the 24h mode (am/pm) should be determined, by device settings or by locale. {'locale', 'device'} (android only, default: 'device')   | Array  | yes |     all  |       yes|
| modal | Boolean indicating if modal should be used. Default: "false". When enabled, the other modal props needs to be used.   | Array  | yes |     all  |       no|
| open | Modal only: Boolean indicating if modal should be open.   | Array  | yes |     all  |       yes|
| minuteInterval | The interval at which minutes can be selected.   | Array  | yes |     all  |       no|
| confirmText | Modal only: Confirm button text   | Array  | yes |     all  |       no|
| cancelText | Modal only: Cancel button text.   | Array  | yes |     all  |       no|
| theme | Modal only: The theme of the modal. "light", "dark", "auto". Defaults to "auto".   | Array  | yes |     all  |       no|
| buttonColor | Color of the confirm and cancel buttons. (android modal only)   | Array  | yes |     all  |       no|
| dividerColor | Color of the divider / separator. (android only)   | Array  | yes |     all  |       no|
| onStateChange | Spinner state change handler. Triggered on changes between "idle" and "spinning" state (Android inline only)   | Array  | yes |     all  |       no|
| locale | The locale for the date picker. Changes language, date order and am/pm preferences. Value needs to be a Locale ID.   | Array  | yes |     all  |       no|
| timeZoneOffsetInMinutes | imezone offset in minutes (default: device's timezone)   | Array  | yes |     all  |       no|




## 遗留问题
不支持属性confirmText
## 遗留问题
不支持属性cancelText
## 遗留问题
不支持属性theme
## 遗留问题
不支持属性buttonColor
## 遗留问题
不支持属性dividerColor
## 遗留问题
不支持属性onStateChange
## 遗留问题
不支持属性locale
## 遗留问题
不支持属性timeZoneOff
## 遗留问题
不支持属性setInMinutes
## 遗留问题
不支持属性confirmText
## 遗留问题
当属性modal属性为false时，不支持datetime属性。
## 遗留问题
当属性modal属性为datetime时，不支持maximumDate属性。
## 遗留问题
当属性modal属性为datetime时，不支持minimumDate属性。

## 其他

## 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/henninghall/react-native-date-picker) ，请自由地享受和参与开源。
