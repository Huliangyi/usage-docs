<br/>

> Template version: v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-country-picker-modal</code> </h1>
</p>

This project is based on [react-native-country-picker-modal](https://github.com/xcarpentier/react-native-country-picker-modal).

|Third-party library name|Third-party library version|Release information|Supported RN version|Autolink|Compile API version|Community baseline version|npm address|
|--|--|--|--|--|--|--|--|
|@react-native-ohos/react-native-country-picker-modal|~2.1.0|[GitCode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-country-picker-modal)|`0.77.*/0.82.*`|No|API12+|2.0.0|[Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-country-picker-modal)|
|@react-native-oh-tpl/react-native-country-picker-modal|<= 2.0.0-0.0.1|[Github Releases](https://github.com/xcarpentier/react-native-country-picker-modal/releases)|`0.72.*`|No|API12+|2.0.0|[Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-country-picker-modal)|

## 1. Installation and Usage

Go to the project directory and run the following command:

<!-- tabs:start -->

#### **npm**

```bash
# 0.72
npm install @react-native-oh-tpl/react-native-country-picker-modal

# 0.77
npm install @react-native-ohos/react-native-country-picker-modal
```

#### **yarn**

```bash
# 0.72
yarn add @react-native-oh-tpl/react-native-country-picker-modal

# 0.77
yarn add @react-native-ohos/react-native-country-picker-modal
```

<!-- tabs:end -->

The following code shows the basic usage scenario of this library:

> [!WARNING] Keep the imported package name unchanged.

```jsx
import React, {useState} from 'react';
import {
  Text,
  StyleSheet,
  PixelRatio,
  Switch,
  Button,
  ScrollView,
  View,
  ViewProps,
} from 'react-native';
import CountryPicker, {
  CountryModalProvider,
  CountryCode,
  Country,
  DARK_THEME,
} from 'react-native-country-picker-modal';

const styles = StyleSheet.create({
  container: {
    paddingVertical: 10,
    justifyContent: 'center',
    alignItems: 'center',
  },
  welcome: {
    fontSize: 17,
    textAlign: 'center',
    margin: 5,
  },
  instructions: {
    fontSize: 10,
    textAlign: 'center',
    color: '#888',
    marginBottom: 0,
  },
  data: {
    maxWidth: 250,
    padding: 10,
    marginTop: 7,
    backgroundColor: '#ddd',
    borderColor: '#888',
    borderWidth: 1 / PixelRatio.get(),
    color: '#777',
  },
  row: {
    flexDirection: 'row',
    alignItems: 'center',
  },
});

const Row = (
  props: ViewProps & {children?: React.ReactNode; fullWidth?: boolean},
) => (
  <View
    {...props}
    style={[
      styles.row,
      props.style,
      props.fullWidth && {
        width: '100%',
        justifyContent: 'space-between',
        padding: 10,
        paddingHorizontal: 50,
      },
    ]}
  />
);
interface OptionProps {
  title: string;
  value: boolean;
  onValueChange(value: boolean): void;
}
const Option = ({value, onValueChange, title}: OptionProps) => (
  <Row fullWidth>
    <Text style={styles.instructions}>{title}</Text>
    <Switch {...{value, onValueChange}} />
  </Row>
);

export function CountryPickerTest() {
  const [countryCode, setCountryCode] = useState<CountryCode>('AF');
  const [country, setCountry] = useState<Country>();
  const [withCountryNameButton, setWithCountryNameButton] =
    useState<boolean>(false);
  const [withCurrencyButton, setWithCurrencyButton] = useState<boolean>(false);
  const [withFlagButton, setWithFlagButton] = useState<boolean>(true);
  const [withCallingCodeButton, setWithCallingCodeButton] =
    useState<boolean>(false);
  const [withFlag, setWithFlag] = useState<boolean>(true);
  const [withEmoji, setWithEmoji] = useState<boolean>(true);
  const [withFilter, setWithFilter] = useState<boolean>(true);
  const [withAlphaFilter, setWithAlphaFilter] = useState<boolean>(false);
  const [withCallingCode, setWithCallingCode] = useState<boolean>(false);
  const [withCurrency, setWithCurrency] = useState<boolean>(false);
  const [withModal, setWithModal] = useState<boolean>(true);
  const [visible, setVisible] = useState<boolean>(false);
  const [dark, setDark] = useState<boolean>(false);
  const [disableNativeModal, setDisableNativeModal] = useState<boolean>(false);
  const onSelect = (country: Country) => {
    setCountryCode(country.cca2);
    setCountry(country);
  };
  const switchVisible = () => setVisible(!visible);
  return (
    <CountryModalProvider>
      <ScrollView contentContainerStyle={styles.container}>
        <Text style={styles.welcome}>Welcome to Country Picker !</Text>
        <Option
          title="With country name on button"
          value={withCountryNameButton}
          onValueChange={setWithCountryNameButton}
        />
        <Option
          title="With currency on button"
          value={withCurrencyButton}
          onValueChange={setWithCurrencyButton}
        />
        <Option
          title="With calling code on button"
          value={withCallingCodeButton}
          onValueChange={setWithCallingCodeButton}
        />
        <Option
          title="With flag"
          value={withFlag}
          onValueChange={setWithFlag}
        />
        <Option
          title="With emoji"
          value={withEmoji}
          onValueChange={setWithEmoji}
        />
        <Option
          title="With filter"
          value={withFilter}
          onValueChange={setWithFilter}
        />
        <Option
          title="With calling code"
          value={withCallingCode}
          onValueChange={setWithCallingCode}
        />
        <Option
          title="With currency"
          value={withCurrency}
          onValueChange={setWithCurrency}
        />
        <Option
          title="With alpha filter code"
          value={withAlphaFilter}
          onValueChange={setWithAlphaFilter}
        />
        <Option
          title="Without native modal"
          value={disableNativeModal}
          onValueChange={setDisableNativeModal}
        />
        <Option
          title="With modal"
          value={withModal}
          onValueChange={setWithModal}
        />
        <Option title="With dark theme" value={dark} onValueChange={setDark} />
        <Option
          title="With flag button"
          value={withFlagButton}
          onValueChange={setWithFlagButton}
        />
        <CountryPicker
          theme={dark ? DARK_THEME : {}}
          {...{
            countryCode,
            withFilter,
            excludeCountries: ['FR'],
            withFlag,
            withCurrencyButton,
            withCallingCodeButton,
            withCountryNameButton,
            withAlphaFilter,
            withCallingCode,
            withCurrency,
            withEmoji,
            withModal,
            withFlagButton,
            onSelect,
            disableNativeModal,
            preferredCountries: ['US', 'GB'],
            modalProps: {
              visible,
            },
            onClose: () => setVisible(false),
            onOpen: () => setVisible(true),
          }}
        />
        <Text style={styles.instructions}>Press on the flag to open modal</Text>
        <Button
          title={'Open modal from outside using visible props'}
          onPress={switchVisible}
        />
        {country !== null && (
          <Text style={styles.data}>{JSON.stringify(country, null, 0)}</Text>
        )}
      </ScrollView>
    </CountryModalProvider>
  );
}


```

## 2. Constraints and Limitations

### Compatibility

This document is verified based on the following versions:

1. RNOH: 0.72.27; SDK: HarmonyOS-Next-DB1 5.0.0.29(SP1); IDE: DevEco Studio 5.0.3.403; ROM: 3.0.0.25;
2. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio  6.0.0.868; ROM: 6.0.0.112;
3. RNOH: 0.82.1; SDK: HarmonyOS 6.0.1 Release SDK; IDE: DevEco Studio 6.0.1 Release; ROM: 6.0.0.120 SP7;

## 3. Properties

For details, see [react-native-country-picker-modal documentation](https://github.com/xcarpentier/react-native-country-picker-modal)

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

|Name|Description|Type|Required|Platform|HarmonyOS Support|
|--|--|--|--|--|--|
|countryCode|Country or region code|[CountryCode](https://github.com/xcarpentier/react-native-country-picker-modal/blob/master/src/types.ts#L252)|Yes|All|Yes|
|region|Region code|[Region](https://github.com/xcarpentier/react-native-country-picker-modal/blob/master/src/types.ts#L272)|No|All|Yes|
|subregion|Subregion code|[Subregion](https://github.com/xcarpentier/react-native-country-picker-modal/blob/master/src/types.ts#L282)|No|All|Yes|
|countryCodes|Country codes|[CountryCode](https://github.com/xcarpentier/react-native-country-picker-modal/blob/master/src/types.ts#L252)|No|All|Yes|
|theme|Theme|[Theme](https://github.com/xcarpentier/react-native-country-picker-modal/blob/7611d34fa35744dbec3fbcdd9b4401494b1ba8c4/src/CountryTheme.ts#L5)|No|All|Yes|
|translation|Language code|[TranslationLanguageCode](https://github.com/xcarpentier/react-native-country-picker-modal/blob/master/src/types.ts#L309)|No|All|Yes|
|modalProps|Modal props|[ModalProps](https://facebook.github.io/react-native/docs/modal#props)|No|All|Yes|
|filterProps|Country filter props|[CountryFilterProps](https://facebook.github.io/react-native/docs/textinput#props)|No|All|Yes|
|flatListProps|Inherited FlatList props|[FlatListProps<Country>](https://facebook.github.io/react-native/docs/flatlist#props)|No|All|Yes|
|withAlphaFilter|Enable alphabetic index filter|boolean|No|All|Yes|
|withCallingCode|Show calling code|boolean|No|All|Yes|
|withCurrency|Show currency info|boolean|No|All|Yes|
|withEmoji|Show flag|boolean|No|All|Yes|
|withCountryNameButton|Use button with country name|boolean|No|All|Yes|
|withCurrencyButton|Use button with currency info|boolean|No|All|Yes|
|withCallingCodeButton|Use button with calling code|boolean|No|All|Yes|
|withFlagButton|Use button with flag|boolean|No|All|Yes|
|withCloseButton|Show close button|boolean|No|All|Yes|
|withFilter|Enable filtering|boolean|No|All|Yes|
|withFlag|Show flag|boolean|No|All|Yes|
|withModal|Use modal mode|boolean|No|All|Yes|
|visible|Component visible/hidden|boolean|No|All|Yes|
|containerButtonStyle|Button container style|StyleProp<ViewStyle>|No|All|Yes|
|renderFlagButton|Custom render for flag button|(props: (FlagButton['props'])): ReactNode ([FlagButton props](https://github.com/xcarpentier/react-native-country-picker-modal/blob/master/src/FlagButton.tsx#L73))|No|All|Yes|
|renderCountryFilter|Custom render for country filter|(props: CountryFilter['props']): ReactNode ([CountryFilter props is TextInputProps](https://facebook.github.io/react-native/docs/textinput#props))|No|All|Yes|
|onSelect|Callback after selecting a country|(country: Country): void ([Country](https://github.com/xcarpentier/react-native-country-picker-modal/blob/master/src/types.ts#L263))|Yes|All|Yes|
|onOpen|Callback when component opens|(): void|Yes|All|Yes|
|onClose|Callback when component closes|(): void|Yes|All|Yes|
|closeButtonImage|Image source for close button|[ImageSourcePropType](https://facebook.github.io/react-native/docs/image#props)|No|All|Yes|
|closeButtonStyle|Close button container style|StyleProp<ViewStyle>|No|All|Yes|
|closeButtonImageStyle|Close button image style|StyleProp<ViewStyle>|No|All|Yes|
|disableNativeModal|Requires wrapping the whole app with CountryModalProvider|boolean|No|All|Yes|
|preferredCountries|Preferred country list|[CountryCode](https://github.com/xcarpentier/react-native-country-picker-modal/blob/master/src/types.ts#L254) preferred countries they appear first (`withAlphaFilter` must be false)|No|All|Yes|


## 4. Known Issues

- [ ] The search criteria were not filtered according to the translation attribute [issue#534](https://github.com/xcarpentier/react-native-country-picker-modal/issues/534) 

## 5. Others

## 6. Open Source License

This project is based on [The MIT License (MIT)](https://github.com/xcarpentier/react-native-country-picker-modal/blob/master/LICENSE.md). Feel free to use and contribute.
