> Template version: v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-qrcode</code> </h1>
</p>

This project is based on [react-native-qrcode](https://github.com/cssivision/react-native-qrcode).

> [!TIP] [GitHub address](https://github.com/react-native-oh-library/react-native-qrcode)

Please refer to the Release page of the corresponding third-party library for version information:

| Third-party Library Name | Third-party Library Version | Release Information | Supported RN Version | Autolink | API Version | Community Baseline Version | npm Address              |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-qrcode | ~ 0.3.0    | [Gitcode](https://gitcode.com/openharmony-sig/rntpc_react-native-qrcode/releases) | 0.77/0.82 | No | API12+ | 0.0.25 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-qrcode) | 
| @react-native-ohos/react-native-qrcode | ~ 0.2.7    | [Gitcode](https://gitcode.com/openharmony-sig/rntpc_react-native-qrcode/releases) | 0.72 | No | API12+ | 0.2.7 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-qrcode) |
| @react-native-oh-tpl/react-native-qrcode | <= 0.2.7-0.0.3@deprecated    | [Github Releases(deprecated)](https://github.com/react-native-oh-library/react-native-qrcode/releases) | 0.72 | No | API12+ |0.2.7 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-qrcode) | 

## 1. Installation and Usage

Go to the project directory and execute the following instruction:

<!-- tabs:start -->

#### **npm**

```bash
npm install @react-native-ohos/react-native-qrcode
```

#### **yarn**

```bash
yarn add @react-native-ohos/react-native-qrcode
```

<!-- tabs:end -->

The following code shows the basic use scenario of the repository:

> [!WARNING] The name of the imported repository remains unchanged.

```js
import React, { useState } from "react";
import QRCode from "react-native-qrcode";
import { StyleSheet, View, TextInput, Button } from "react-native";
export const QrCodeExample = () => {
  const [text, setText] = useState("");
  const [QRCodeValue, setQRCodeValue] = useState<any>(null);
  const showQRCode = () => {
    setQRCodeValue(text);
  };
  const reset = () => {
    setQRCodeValue(null);
    setText("");
  };
  return (
    <View style={styles.container}>
      <TextInput
        placeholder="Please enter the text to generate the QR code."
        style={styles.input}
        onChangeText={(text) => setText(text)}
        value={text}
      />
      <View style={{ flexDirection: "row" }}>
        <Button title="Click to generate a QR code" onPress={showQRCode} />
        <Button title="reset" onPress={reset} />
      </View>

      {QRCodeValue && (
        <QRCode
          value={QRCodeValue}
          size={200}
          bgColor="black"
          fgColor="white"
        />
      )}
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    backgroundColor: "white",
    alignItems: "center",
  },

  input: {
    width: 300,
    height: 40,
    borderColor: "gray",
    borderWidth: 1,
    margin: 10,
    borderRadius: 5,
    padding: 5,
  },
});
```

## 2. Link

The HarmonyOS implementation of this library depends on the native code from react-native-webview. If this library is included into your HarmonyOS application, there is no need to include it again; you can skip the steps in this section and use it directly.

If it is not included, follow the guide provided in [react-native-webview](/react-native-webview.md) to add it to your project.

## 3. Constraints

### 3.1 Compatibility

To use this repository, you need to use the correct React-Native and RNOH versions. In addition, you need to use DevEco Studio and the ROM on your phone.

The content of this document has been verified based on the following versions:

1. RNOH: 0.72.98; SDK: HarmonyOS-5.0.0(API12); IDE: DevEco Studio 5.0.3.906; ROM: NEXT.0.0.71;
2. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0.47 (API Version 20); IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.107;
3. RNOH: 0.82.22; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.878; ROM: 6.0.0.130;

## 4. Properties

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

This library is a UI component library that implements corresponding functions by configuring attribute tags.

| Name    | Type   | Description                 | Required | Platform    | HarmonyOS Support |
| ------- | ------ | --------------------------- | -------- | ----------- | ----------------- |
| value   | string | What the qrcode stands for. | no       | iOS/Android | yes               |
| size    | number | qrcode size                 | no       | iOS/Android | yes               |
| bgColor | string | backgroundColor             | no       | iOS/Android | yes               |
| fgColor | string | fgColor                     | no       | iOS/Android | yes               |
| onLoad  | function | onLoad callback | no       | iOS/Android | yes               |
| onLoadEnd  | function  | onLoadEnd callback | no       | iOS/Android | yes               |

## Known Issues

## Others

## License

This project is licensed under [The MIT License (MIT)](https://github.com/cssivision/react-native-qrcode/blob/master/LICENSE).
