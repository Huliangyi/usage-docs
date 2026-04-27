> 模板版本：v0.4.0 (Template version: v0.4.0)

<p align="center">
  <h1 align="center"> <code>react-native-keyboard-accessory</code> </h1>
</p>
<p align="center">
    <a href="https://github.com/ardaogulcan/react-native-keyboard-accessory/tree/master">
        <img src="https://img.shields.io/badge/platforms-android%20|%20ios%20|%20harmony%20-lightgrey.svg" alt="Supported platforms" />
    </a>
    <a href="https://github.com/ardaogulcan/react-native-keyboard-accessory/blob/master/LICENSE">
        <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License" />
    </a>
</p>

This project is based on [react-native-keyboard-accessory](https://github.com/ardaogulcan/react-native-keyboard-accessory).

This third-party library can be installed directly from npm. The version mapping is as follows:

| Third-party Library Name | Third-party Library Version | Release Information | Supported RN Version | Autolink | Compile API Version | Community Baseline Version | npm Address |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| @react-native-ohos/react-native-keyboard-accessory | ~0.1.17 | [Github Releases](https://github.com/react-native-oh-library/react-native-keyboard-accessory/releases) | `0.77.*/0.82.*` | No | API12+ | 0.1.16 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-keyboard-accessory) |
| @react-native-oh-tpl/react-native-keyboard-accessory | 0.1.16-0.0.2 | [Github Releases](https://github.com/react-native-oh-library/react-native-keyboard-accessory/releases) | `0.72.*` | No | API12+ | 0.1.16 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-keyboard-accessory) |

## 1. Installation and Usage

Go to the project directory and run the following commands:

<!-- tabs:start -->

#### **npm**

```bash
# 0.72
npm install @react-native-oh-tpl/react-native-keyboard-accessory

# 0.77/0.82
npm install @react-native-ohos/react-native-keyboard-accessory
```

#### **yarn**

```bash
# 0.72
yarn add @react-native-oh-tpl/react-native-keyboard-accessory

# 0.77/0.82
yarn add @react-native-ohos/react-native-keyboard-accessory
```

<!-- tabs:end -->

The following code shows the basic usage scenario of this library:

> [!WARNING]
> The imported library name remains unchanged.

```tsx
import React, { Component } from "react";
import { StyleSheet, View, TextInput, Button, ScrollView } from "react-native";
import { KeyboardAccessoryView } from "react-native-keyboard-accessory";

class ViewExample extends Component {
  state = {
    text: "",
  };
  render() {
    const { text } = this.state;
    return (
      <View style={styles.container}>
        <ScrollView>
          <TextInput
            placeholder="Write your message"
            underlineColorAndroid="transparent"
            style={styles.input}
          />
        </ScrollView>
        <KeyboardAccessoryView alwaysVisible={true} androidAdjustResize>
          {({ isKeyboardVisible }) => (
            <View style={styles.textInputView}>
              <TextInput
                placeholder="Write your message"
                underlineColorAndroid="transparent"
                style={styles.textInput}
                value={text}
                onChangeText={(text) => this.setState({ text })}
                multiline={true}
              />
              {isKeyboardVisible && (
                <Button
                  style={styles.textInputButton}
                  title="Send"
                  onPress={() => {}}
                />
              )}
            </View>
          )}
        </KeyboardAccessoryView>
      </View>
    );
  }
}

ViewExample.navigationOptions = {
  title: "View Example",
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
  },
  textInputView: {
    padding: 8,
    flexDirection: "row",
    justifyContent: "space-between",
    alignItems: "center",
  },
  textInput: {
    flexGrow: 1,
    borderWidth: 1,
    borderRadius: 10,
    borderColor: "#CCC",
    padding: 10,
    fontSize: 16,
    marginRight: 10,
    textAlignVertical: "top",
  },
  input: {
    margin: 20,
    paddingVertical: 10,
    paddingHorizontal: 20,
    borderColor: "gray",
    borderWidth: 1,
    backgroundColor: "#FFF",
  },
  textInputButton: {
    flexShrink: 1,
  },
});

export default ViewExample;
```

## 2. Constraints

### 2.1. Compatibility

This document is verified based on the following versions:

1. RNOH: 0.72.29; SDK: HarmonyOS NEXT Developer Beta6 SDK; IDE: DevEco Studio 5.0.3.706; ROM: 3.0.0.65;
2. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
3. RNOH: 0.82.1; SDK: HarmonyOS 6.0.1 Release SDK; IDE: DevEco Studio 6.0.1 Release; ROM: 6.0.0.120 SP7;

## 3. Properties

> [!TIP]
> The "Platform" column indicates the platforms supported by the original third-party library.

> [!TIP]
> The "HarmonyOS Support" column uses `yes` for supported, `no` for unsupported, and `partially` for partially supported. The usage is consistent across platforms, and the behavior matches the iOS or Android implementation.

### 3.1. KeyboardAccessoryView Properties

Used to display a custom toolbar or accessory content above the keyboard so users can interact with buttons or other controls while typing.

| Name                  | **Description**                                                                                                                                                                                                                                                                         | **Type**               | Required | **Default** | Platform    | HarmonyOS Support |
| --------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------- | -------- | ----------- | ----------- | ----------------- |
| `style`               | Style `object` or `StyleSheet` reference which will be applied to Accessory `View`                                                                                                                                                                                                      | `object`               | no       | `null`      | iOS/Android | yes               |
| `animateOn`           | Enables show/hide animation on given platform. Values: `['ios', 'android', 'all', 'none','harmony']`.                                                                                                                                                                                   | `enum:string`          | no       | `ios`       | iOS/Android | yes               |
| `animationConfig`     | For passing custom animations to show/hide. If given prop is function, `duration` and `easing` parameters from `Keyboard` event will be passed to the function, function should return `LayoutAnimation` compatible animation config. Or you can directly pass animation config object. | `function` or `object` | no       | `null`      | iOS/Android | yes               |
| `alwaysVisible`       | When set to `true` Accessory View will be always visible at the bottom of the screen. Good for sticky `TextInput`'s                                                                                                                                                                     | `boolean`              | no       | `false`     | iOS/Android | yes               |
| `bumperHeight`        | Bumper height to prevent visual glitches if animation couldn't keep up with the keyboard animation.                                                                                                                                                                                     | `number`               | no       | 15          | iOS/Android | yes               |
| `visibleOpacity`      | Opacity of the Accessory when it is visible. _Note:_ Opacity is used for hiding the accessory to prevent render delays.                                                                                                                                                                 | `number`               | no       | 1           | iOS/Android | yes               |
| `heightProperty`      | Control how the component manages its height. The component listens for children changes and automatically adjusts its height, so `height` is usually sufficient. For use with a multiline, autogrowing `TextInput`, `minHeight` is recommended. Values: `['height', 'minHeight']`      | `enum:string`          | no       | `height`    | iOS/Android | no                |
| `hiddenOpacity`       | Opacity of the Accessory when it is hidden.                                                                                                                                                                                                                                             | `number`               | no       | 0           | iOS/Android | no                |
| `hideBorder`          | Set true if you want to hide top border of the Accessory                                                                                                                                                                                                                                | `boolean`              | no       | false       | iOS/Android | yes               |
| `inSafeAreaView`      | Set true if you want to adapt SafeAreaView on iPhone X                                                                                                                                                                                                                                  | `boolean`              | no       | false       | iOS         | no                |
| `androidAdjustResize` | Set true in ejected apps to adjust resize                                                                                                                                                                                                                                               | `boolean`              | no       | false       | Android     | no                |
| `avoidKeyboard`       | Set true if you want accessory to maintain KeyboardAvoidingView behavior. You shouldn't use any other Keyboard Avoiding library when you set this to `true`                                                                                                                             | `boolean`              | no       | false       | iOS/Android | yes               |


### 3.2. KeyboardAccessoryNavigation Properties

Used to handle keyboard navigation.

| Name                      | **Description**                                                                            | **Type**      | Required | **Default**                              | Platform    | HarmonyOS Support |
| ------------------------- | ------------------------------------------------------------------------------------------ | ------------- | -------- | ---------------------------------------- | ----------- | ----------------- |
| `doneButtonTitle`         | Title text to show on the right Button of Navigation View                                  | `string`      | no       | `'Done'`                                 | iOS/Android | yes               |
| `tintColor`               | Tint color for the arrows and done button                                                  | `string`      | no       | `'#007AFF'`                              | iOS/Android | yes               |
| `doneButton`              | Replace default Done Button. Non-Touchable node should be provided.                        | `node`        | no       | `null`                                   | iOS/Android | yes               |
| `nextButton`              | Replace default Next Button. Non-Touchable node should be provided.                        | `node`        | no       | `null`                                   | iOS/Android | yes               |
| `previousButton`          | Replace default Previous Button. Non-Touchable node should be provided.                    | `node`        | no       | `null`                                   | iOS/Android | yes               |
| `doneDisabled`            | Disables Done Button                                                                       | `boolean`     | no       | false                                    | no          | no                |
| `nextDisabled`            | Disables Next Button                                                                       | `boolean`     | no       | false                                    | iOS/Android | yes               |
| `previousDisabled`        | Disables Previous Button                                                                   | `boolean`     | no       | false                                    | iOS/Android | yes               |
| `doneHidden`              | Hides Done Button                                                                          | `boolean`     | no       | false                                    | no          | no                |
| `nextHidden`              | Hides Next Button                                                                          | `boolean`     | no       | false                                    | iOS/Android | yes               |
| `previousHidden`          | Hides Previous Button                                                                      | `boolean`     | no       | false                                    | iOS/Android | yes               |
| `accessoryStyle`          | Style object or StyleSheet reference which will be applied to Navigation Accessory `View`. | `object`      | no       | null                                     | iOS/Android | yes               |
| `doneButtonStyle`         | Style object or StyleSheet reference which will be applied to Done Button `View`           | `object`      | no       | null                                     | iOS/Android | yes               |
| `doneButtonTitleStyle`    | Style object or StyleSheet reference which will be applied to Done Button `Text`           | `object`      | no       | null                                     | iOS/Android | yes               |
| `doneButtonHitslop`       | This defines how far your touch can start away from the doneButton                         | `Insets`      | no       | { left: 0, top: 0, right: 0, bottom: 0 } | iOS/Android | yes               |
| `previousButtonStyle`     | Style object or StyleSheet reference which will be applied to Previous Button `View`       | `object`      | no       | 0                                        | iOS/Android | yes               |
| `nextButtonStyle`         | Style object or StyleSheet reference which will be applied to Next Button `View`           | `object`      | no       | 0                                        | iOS/Android | yes               |
| `nextButtonDirection`     | Arrow direction for the Next Button. Values: `['down', 'up', 'right', 'left']`.            | `enum:string` | no       | `'down'`                                 | iOS/Android | yes               |
| `nextButtonHitslop`       | This defines how far your touch can start away from the nextButton                         | `Insets`      | no       | { left: 0, top: 0, right: 0, bottom: 0 } | iOS/Android | yes               |
| `previousButtonDirection` | Arrow direction for the Previous Button. Values: `['down', 'up', 'right', 'left']`.        | `enum:string` | no       | `'up'`                                   | iOS/Android | yes               |
| `previousButtonHitslop`   | This defines how far your touch can start away from the previousButton                     | `Insets`      | no       | { left: 0, top: 0, right: 0, bottom: 0 } | iOS/Android | yes               |
| `onDone`                  | Triggered on Done Button `press`                                                           | `function`    | no       | null                                     | iOS/Android | yes               |
| `onNext`                  | Triggered on Next Button `press`                                                           | `function`    | no       | null                                     | iOS/Android | yes               |
| `onPrevious`              | Triggered on Previous Button `press`                                                       | `function`    | no       | null                                     | iOS/Android | yes               |

### 3.3. KeyboardAwareTabBarComponent Properties

Used to render a TabBar component that cooperates with keyboard behavior.

| Name              | **Description**                                                    | **Type**           | Required | **Default** | Platform    | HarmonyOS Support |
| ----------------- | ------------------------------------------------------------------ | ------------------ | -------- | ----------- | ----------- | ----------------- |
| `TabBarComponent` | Provide TabBarComponent to render. Usually from `react-navigation` | `node`, `function` | no       |             | iOS/Android | yes               |

## 4. Known Issues

## 5. Others

- `inSafeAreaView` is designed for iOS notch and bottom safe area layouts. HarmonyOS does not have this issue, so only the default value `false` is supported.
- `androidAdjustResize` is used for Android window layout changes when the keyboard appears. HarmonyOS does not require this property for keyboard popup behavior.
- `doneDisabled` and `doneHidden` do not work on iOS or Android either, and HarmonyOS matches that behavior: [issue#99](https://github.com/ardaogulcan/react-native-keyboard-accessory/issues/99)
- `heightProperty` does not work on iOS or Android either, and HarmonyOS matches that behavior: [issue#100](https://github.com/ardaogulcan/react-native-keyboard-accessory/issues/100)
- `hiddenOpacity` does not work on iOS or Android either, and HarmonyOS matches that behavior: [issue#101](https://github.com/ardaogulcan/react-native-keyboard-accessory/issues/101)

## 6. License

This project is licensed under [The MIT License (MIT)](https://github.com/ardaogulcan/react-native-keyboard-accessory/blob/master/LICENSE). Feel free to enjoy and contribute to the open-source community.
