> 模板版本：v0.0.1

<p align="center">
  <h1 align="center"> <code>react-native-country-picker-modal</code> </h1>
</p>
<p align="center">
    <a href="https://github.com/xcarpentier/react-native-country-picker-modal">
        <img src="https://img.shields.io/badge/platforms-android%20|%20ios%20|%20harmony%20-lightgrey.svg" alt="Supported platforms" />
    </a>
    <a href="https://github.com/xcarpentier/react-native-country-picker-modal">
        <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License" />
        <!-- <img src="https://img.shields.io/badge/license-Apache-blue.svg" alt="License" /> -->
    </a>
</p>

> [!TIP] [Github 地址](https://github.com/xcarpentier/react-native-country-picker-modal)

## 安装与使用

进入到工程目录并输入以下命令：

<!-- tabs:start -->

#### **npm**

```bash
npm install react-native-country-picker-modal
```

#### **yarn**

```bash
yarn add react-native-country-picker-modal
```

<!-- tabs:end -->

下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名不变。

```js
import React, { useState } from 'react'
import { View, Text, StyleSheet, PixelRatio, Switch } from 'react-native'
import CountryPicker from 'react-native-country-picker-modal'
import { CountryCode, Country } from './src/types'

const styles = StyleSheet.create({
  // ...
})

export default function App() {
  const [countryCode, setCountryCode] = useState<CountryCode>('FR')
  const [country, setCountry] = useState<Country>(null)
  const [withCountryNameButton, setWithCountryNameButton] = useState<boolean>(
    false,
  )
  const [withFlag, setWithFlag] = useState<boolean>(true)
  const [withEmoji, setWithEmoji] = useState<boolean>(true)
  const [withFilter, setWithFilter] = useState<boolean>(true)
  const [withAlphaFilter, setWithAlphaFilter] = useState<boolean>(false)
  const [withCallingCode, setWithCallingCode] = useState<boolean>(false)
  const onSelect = (country: Country) => {
    setCountryCode(country.cca2)
    setCountry(country)
  }
  return (
    <View style={styles.container}>
      <Text style={styles.welcome}>Welcome to Country Picker !</Text>
      <Option
        title='With country name on button'
        value={withCountryNameButton}
        onValueChange={setWithCountryNameButton}
      />
      <Option title='With flag' value={withFlag} onValueChange={setWithFlag} />
      <Option
        title='With emoji'
        value={withEmoji}
        onValueChange={setWithEmoji}
      />
      <Option
        title='With filter'
        value={withFilter}
        onValueChange={setWithFilter}
      />
      <Option
        title='With calling code'
        value={withCallingCode}
        onValueChange={setWithCallingCode}
      />
      <Option
        title='With alpha filter code'
        value={withAlphaFilter}
        onValueChange={setWithAlphaFilter}
      />
      <CountryPicker
        {...{
          countryCode,
          withFilter,
          withFlag,
          withCountryNameButton,
          withAlphaFilter,
          withCallingCode,
          withEmoji,
          onSelect,
        }}
        visible
      />
      <Text style={styles.instructions}>Press on the flag to open modal</Text>
      {country !== null && (
        <Text style={styles.data}>{JSON.stringify(country, null, 2)}</Text>
      )}
    </View>
  )
}
```

## 约束与限制

### 兼容性

要使用此库，需要使用正确的 React-Native 和 RNOH 版本。另外，还需要使用配套的 DevEco Studio 和 手机 ROM。


## 属性
详细请查看 [react-native-country-picker-modal的文档介绍](https://github.com/xcarpentier/react-native-country-picker-modal)

> [!tip] "Platform"列表示该属性在原三方库上支持的平台。

> [!tip] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

| Props              | Params                                          | isRequire | Description                                                         | Platform                                | HarmonyOS Support                                        |
| ------------------ | ----------------------------------------------- | --------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| countryCode    | [CountryCode](https://github.com/xcarpentier/react-native-country-picker-modal/blob/master/src/types.ts#L252)       | Yes     | countryCode | All | Yes |
| region         | [Region](https://github.com/xcarpentier/react-native-country-picker-modal/blob/master/src/types.ts#L272)                                           | No       | region | All                                         | Yes                                            |
| subregion         | [Subregion](https://github.com/xcarpentier/react-native-country-picker-modal/blob/master/src/types.ts#L282) | No     | subregion | All                          | Yes                             |
| countryCodes         | [CountryCode](https://github.com/xcarpentier/react-native-country-picker-modal/blob/master/src/types.ts#L252) | No     | countryCodes | All | Yes |
| theme        | [Theme](https://github.com/xcarpentier/react-native-country-picker-modal/blob/7611d34fa35744dbec3fbcdd9b4401494b1ba8c4/src/CountryTheme.ts#L5) | No       | theme | All | Yes |
| translation           | [TranslationLanguageCode](https://github.com/xcarpentier/react-native-country-picker-modal/blob/master/src/types.ts#L309) | No     | translation | All | Yes |
| modalProps       | [ModalProps](https://facebook.github.io/react-native/docs/modal#props) | No       | modalProps | All | Yes |
| filterProps              | [CountryFilterProps](https://facebook.github.io/react-native/docs/textinput#props) | No        | extends TextInputProps | All | Yes |
| flatListProps        | [FlatListProps<Country>](https://facebook.github.io/react-native/docs/flatlist#props) | No        | extends flatListProps | All | Yes |
| withAlphaFilter   | boolean                                       | No        | Use AlphaFilter | All | Yes |
| withCallingCode  | boolean                                       | No        | Using the CallingCode | All | Yes |
| withCurrency  | boolean                                                      | No        | Use Currency | All | Yes |
| withEmoji              | boolean                                | No        | Use Emoji | All | Yes |
| withCountryNameButton     | boolean                                                      | No        | Use the button with the country name | All | Yes |
| withCurrencyButton          | boolean                                   | No        | Using the With Currency Button | All | Yes |
| withCallingCodeButton          | boolean                                   | No        | Using the With Call Code Button | All | Yes |
| withFlagButton         | boolean                                   | No        | Using Flagged Buttons | All | Yes |
| withCloseButton          | boolean                               | No        | Using the Close Button | All | Yes |
| withFilter          | boolean                                   | No        | withFilter | All | Yes |
| withFilter | TextStyle                                       | No        | withFilter | All | Yes |
| withModal      | TextStyle                                       | No        | withModal | All | Yes |
| visible        | boolean                                                      | No        | visible | All | Yes |
| containerButtonStyle             | StyleProp<ViewStyle>                     | No        | containerButtonStyle | All | Yes |
| renderFlagButton        | (props: (FlagButton['props'])): ReactNode ([FlagButton props](https://github.com/xcarpentier/react-native-country-picker-modal/blob/master/src/FlagButton.tsx#L73)) | No        | renderFlagButton | All | Yes |
| renderCountryFilter   | (props: CountryFilter['props']): ReactNode ([CountryFilter props is TextInputProps](https://facebook.github.io/react-native/docs/textinput#props)) | No        | renderCountryFilter | All | Yes |
| onSelect  | (country: Country): void ([Country](https://github.com/xcarpentier/react-native-country-picker-modal/blob/master/src/types.ts#L263)) | Yes     | onSelect | All | Yes |
| onOpen  | (): void | Yes  | onOpen | All | Yes |
| onClose            | (): void                                 | Yes     | onClose | All | Yes |
| closeButtonImage   | [ImageSourcePropType](https://facebook.github.io/react-native/docs/image#props) | No        | closeButtonImage | All | Yes |
| closeButtonStyle         | StyleProp<ViewStyle>                    | No        | closeButtonStyle | All | Yes |
| closeButtonImageStyle | StyleProp<ViewStyle>          | No        | closeButtonImageStyle | All | Yes |
| disableNativeModal     | boolean (you have to wrap your all app with CountryModalProvider) | No        | disableNativeModal | All | Yes |
| preferredCountries    | [CountryCode](https://github.com/xcarpentier/react-native-country-picker-modal/blob/master/src/types.ts#L254) preferred countries they appear first (`withAlphaFilter` must be false) | No        | preferredCountries | All | Yes |


## 遗留问题

## 其他

## 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/entria/react-native-view-overflow/blob/master/LICENSE) ，请自由地享受和参与开源。
