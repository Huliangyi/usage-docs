> Template Version: v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-dialog</code> </h1>
</p>

This project is based on [react-native-dialog](https://github.com/mmazzarolo/react-native-dialog).

The repository of this third-party library has been migrated to Gitcode and supports direct installation from npm. The new package name is `@react-native-ohos/react-native-dialog`. The version relationship is as follows:

| Library Name    | Library Version    | Release Info     | Supported RN Versions    | Autolink     | Compile API Version     | Community Baseline Version    | npm Address                |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-dialog | ~ 9.3.1    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-dialog/releases) |  0.72.*/ 0.77.*/ 0.82.* | Yes | API17+ | 9.3.0 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-dialog) |

## 1. Installation and Usage

Navigate to the project directory and run the following command:

<!-- tabs:start -->

#### **npm**

```bash
npm install @react-native-ohos/react-native-dialog
```

#### **yarn**

```bash
yarn add @react-native-ohos/react-native-dialog
```

<!-- tabs:end -->

The following code demonstrates the basic usage of this library:

```js
import React, { useState } from "react";
import { Button, StyleSheet, View } from "react-native";
import Dialog from "react-native-dialog";

export default function App() {
  const [visible, setVisible] = useState(false);

  const showDialog = () => {
    setVisible(true);
  };

  const handleCancel = () => {
    setVisible(false);
  };

  const handleDelete = () => {
    // The user has pressed the "Delete" button, so here you can do your own logic.
    // ...Your logic
    setVisible(false);
  };

  return (
    <View style={styles.container}>
      <Button title="Show dialog" onPress={showDialog} />
      <Dialog.Container visible={visible}>
        <Dialog.Title>Account delete</Dialog.Title>
        <Dialog.Description>
          Do you want to delete this account? You cannot undo this action.
        </Dialog.Description>
        <Dialog.Button label="Cancel" onPress={handleCancel} />
        <Dialog.Button label="Delete" onPress={handleDelete} />
      </Dialog.Container>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: "#fff",
    alignItems: "center",
    justifyContent: "center",
  },
});
```

## 2. Constraints and Limitations

### Compatibility

To use this library, you need to use the correct React-Native and RNOH versions. Additionally, you need to use the matching DevEco Studio and device ROM.

Verified on the following versions:

1. RNOH: 0.72.38; SDK: HarmonyOS-5.0.0(API12); DevEco Studio 6.0.0.868; ROM: 5.0.0.107;
2. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.868; ROM: 6.0.0.112;
3. RNOH: 0.82.1; SDK: HarmonyOS 6.0.1 Release SDK; IDE: DevEco Studio 6.0.1 Release; ROM: 6.0.0.120 SP7;

## 3. API

>[!TIP] The "Platform" column indicates the platforms supported by the original third-party library.

>[!TIP] In the "HarmonyOS Support" column, "yes" means the HarmonyOS platform supports this property; "no" means it is not supported; "partially" means partial support. The usage is consistent across platforms, with effects matching those of iOS or Android.

### Dialog.Container

| Name | Description | Type | Required | Platform | HarmonyOS Support |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| visible | Whether to show the dialog | boolean | Yes | iOS/Android | yes |
| children | Dialog child content | ReactNode | Yes | iOS/Android | yes |
| blurComponentIOS | Custom blur background component for iOS | ReactNode | No | iOS | no |
| contentStyle | Custom style for the dialog content area | StyleProp\<ViewStyle\> | No | iOS/Android | yes |
| headerStyle | Custom style for the dialog header (title + description area) | StyleProp\<ViewStyle\> | No | iOS/Android | yes |
| footerStyle | Custom style for the dialog footer (button area) | StyleProp\<ViewStyle\> | No | iOS/Android | yes |
| buttonSeparatorStyle | Custom style for the button separator | StyleProp\<ViewStyle\> | No | iOS/Android | yes |
| blurStyle | Custom style for the iOS default blur background | StyleProp\<ViewStyle\> | No | iOS | yes |
| verticalButtons | Whether to arrange buttons vertically | boolean | No | iOS/Android | yes |
| onBackdropPress | Callback when the backdrop is pressed | () => void | No | iOS/Android | yes |
| onRequestClose | Callback when the hardware back button on Android or the menu button on Apple TV is pressed | () => void | No | Android/iOS | yes |
| keyboardVerticalOffset | Keyboard vertical offset for iOS | number | No | iOS | no |
| useNativeDriver | Whether to use native animation driver | boolean | No | iOS/Android | yes |

### Dialog.Title

| Name | Description | Type | Required | Platform | HarmonyOS Support |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| children | Title text | string | Yes | iOS/Android | yes |
| ...TextProps | Inherits all React Native TextProps properties | - | - | iOS/Android | yes |

### Dialog.Description

| Name | Description | Type | Required | Platform | HarmonyOS Support |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| children | Description text | string | Yes | iOS/Android | yes |
| ...TextProps | Inherits all React Native TextProps properties | - | - | iOS/Android | yes |

### Dialog.Button

| Name | Description | Type | Required | Platform | HarmonyOS Support |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| label | Button label text | ReactNode | Yes | iOS/Android | yes |
| color | Label color, iOS default `#007ff9`, Android default `#169689` | ColorValue | No | iOS/Android | yes |
| bold | Whether to display the label in bold | boolean | No | iOS/Android | yes |
| disabled | Whether to disable the button | boolean | No | iOS/Android | yes |
| onPress | Button press callback | () => void | Yes | iOS/Android | yes |
| ...TextProps | Inherits all React Native TextProps properties | - | - | iOS/Android | yes |

### Dialog.Input

| Name | Description | Type | Required | Platform | HarmonyOS Support |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| label | Floating label text for the input | ReactNode | No | iOS/Android | yes |
| wrapperStyle | Custom style for the input wrapper container | StyleProp\<ViewStyle\> | No | iOS/Android | yes |
| textInputRef | Ref to the input | LegacyRef\<TextInput\> | No | iOS/Android | yes |
| unstableLabelStyle | Custom style for the label (may be removed in a future version) | StyleProp\<TextStyle\> | No | iOS/Android | yes |
| ...TextInputProps | Inherits all React Native TextInputProps properties | - | - | iOS/Android | yes |

### Dialog.CodeInput

| Name | Description | Type | Required | Platform | HarmonyOS Support |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| autoFocus | Whether to auto focus | boolean | No | iOS/Android | yes |
| style | Custom style for the overall container | StyleProp\<ViewStyle\> | No | iOS/Android | yes |
| wrapperStyle | Custom style for the outer wrapper container | StyleProp\<ViewStyle\> | No | iOS/Android | yes |
| digitContainerStyle | Custom style for individual digit containers | StyleProp\<ViewStyle\> | No | iOS/Android | yes |
| digitContainerFocusedStyle | Custom style for digit containers when focused | StyleProp\<ViewStyle\> | No | iOS/Android | yes |
| digitStyle | Custom style for digit text | StyleProp\<TextStyle\> | No | iOS/Android | yes |
| codeLength | Total number of code digits | number | No | iOS/Android | yes |
| onCodeChange | Callback when the code input changes | (code: string) => void | No | iOS/Android | yes |
| ...TextInputProps | Inherits all React Native TextInputProps properties | - | - | iOS/Android | yes |

### Dialog.Switch

| Name | Description | Type | Required | Platform | HarmonyOS Support |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| label | Description text beside the switch | ReactNode | No | iOS/Android | yes |
| unstableLabelStyle | Custom style for the label (may be removed in a future version) | StyleProp\<TextStyle\> | No | iOS/Android | yes |
| ...SwitchProps | Inherits all React Native SwitchProps properties | - | - | iOS/Android | yes |

## 4. Known Issues

## 5. Others

## 6. License

This project is based on [The MIT License (MIT)](https://github.com/mmazzarolo/react-native-dialog/blob/master/LICENSE.md). Feel free to enjoy and participate in open source.
