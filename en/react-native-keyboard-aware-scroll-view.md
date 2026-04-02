> Template version: v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-keyboard-aware-scroll-view</code> </h1>
</p>

> This project is developed based on [react-native-keyboard-aware-scroll-view](https://github.com/APSL/react-native-keyboard-aware-scroll-view).

The repository of this third-party library has been migrated to Gitcode, and it supports direct download from npm. The new package name is: @react-native-ohos/react-native-keyboard-aware-scroll-view. The version relationship is as follows:

| Third-party Library Name | Third-party Library Version | Release Information | Supported RN Version | Autolink | Compile API Version | Community Baseline Version | npm Address |
|--|--|--|--|--|--|--|--|
| @react-native-ohos/react-native-keyboard-aware-scroll-view | ~ 0.10.1 | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-keyboard-aware-scroll-view/tree/br_rnoh0.77) | 0.82.* | Yes | API12+ | 0.9.5 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-keyboard-aware-scroll-view) |
| @react-native-ohos/react-native-keyboard-aware-scroll-view | ~ 0.10.0 | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-keyboard-aware-scroll-view/tree/br_rnoh0.77) | 0.77.* | No | API12+ | 0.9.5 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-keyboard-aware-scroll-view) |
| @react-native-ohos/react-native-keyboard-aware-scroll-view | ~ 0.9.5 | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-keyboard-aware-scroll-view/tree/br_rnoh0.72) | 0.72.* | Yes | API12+ | 0.9.5 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-keyboard-aware-scroll-view) |
| @react-native-oh-tpl/react-native-keyboard-aware-scroll-view | <= 0.9.5-0.0.4@deprecated | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-keyboard-aware-scroll-view/tree/br_rnoh0.72) | 0.72.* | No | API12+ | 0.9.5 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-keyboard-aware-scroll-view) |

## 1. Installation and Usage

Go to the project directory and execute the following instruction:



<!-- tabs:start -->

#### **npm**

```sh
npm install @react-native-ohos/react-native-keyboard-aware-scroll-view
```

#### **yarn**

```sh
yarn add @react-native-ohos/react-native-keyboard-aware-scroll-view
```

<!-- tabs:end -->

The following code shows the basic use scenario of this library:

> [!WARNING] The name of the imported library remains unchanged.

```tsx
import React, { useState, useRef } from "react";
import ReactNative, { TextInput, StyleSheet, Button, View, Text } from "react-native";
import { KeyboardAwareScrollView } from "react-native-keyboard-aware-scroll-view";

const Labels = ['Username', 'Password', 'Firstname', 'Lastname', 'Address', 'Phone', 'Email', 'QQ', 'WeChat', 'Weibo'];

export const ReactNativeKeyboardAwareScrollView: React.FC = (): JSX.Element => {

    const [resetScrollToCoords, setResetScrollToCoords] = useState({ x: 20, y: 20 });
    const [enableAutomaticScroll, setEnableAutomaticScroll] = useState(true);
    const [extraHeight, setExtraHeight] = useState(50);
    const [extraScrollHeight, setExtraScrollHeight] = useState(60);
    const [enableResetScrollToCoords, setEnableResetScrollToCoords] = useState(true);

    return <KeyboardAwareScrollView
        style={styles.scroll}
        resetScrollToCoords={resetScrollToCoords}
        enableAutomaticScroll={enableAutomaticScroll}
        extraHeight={extraHeight}
        extraScrollHeight={extraScrollHeight}
        enableResetScrollToCoords={enableResetScrollToCoords}
    >
        {
            Labels.map(item => {
                return <View key={item}>
                    <Text>{item}:</Text>
                    <TextInput style={styles.input} placeholder="Please enter" />
                </View>;
            })
        }
    </KeyboardAwareScrollView>;
};

const styles = StyleSheet.create({
    scroll: {
        backgroundColor: '#f0f0f0'
    },
    input: {
        width: 300,
        marginLeft: 20,
        borderWidth: 2,
        borderColor: "black",
        height: 40,
        borderRadius: 10,
        fontSize: 26,
        paddingLeft: 6,
        marginTop: 10,
        marginBottom: 10,
    },
});
```

## 2. Constraints

### Compatibility

This document is verified based on the following versions:

1. RNOH: 0.72.29; SDK: HarmonyOS NEXT Developer Beta6 SDK; IDE: DevEco Studio 5.0.3.706; ROM: 3.0.0.65;
2. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
3. RNOH: 0.82.1; SDK: HarmonyOS 6.0.1 Release SDK; IDE: DevEco Studio 6.0.1 Release; ROM: 6.0.0.120 SP7;

## 3. Properties

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] The **HarmonyOS Support** column: **yes** means HarmonyOS platform supports this property; **no** means not supported; **partially** means partially supported. The usage is consistent across platforms, and the effect benchmarks iOS or Android.

For details, see [react-native-keyboard-aware-scroll-view source repository](https://github.com/APSL/react-native-keyboard-aware-scroll-view)

| Name | Description | Type | Required | Platform | HarmonyOS Support |
|--|--|--|--|--|--|
| viewIsInsideTabBar | Adds an extra offset that represents the `TabBarIOS` height | boolean | NO | iOS | YES |
| resetScrollToCoords | Coordinates that will be used to reset the scroll when the keyboard hides | Object: {x: number, y: number} | NO | All | YES |
| enableAutomaticScroll | When focus in `TextInput` will scroll the position, default is enabled | boolean | NO | All | YES |
| extraHeight | Adds an extra offset when focusing the input box | number | NO | All | YES |
| extraScrollHeight | Offset between input box and keyboard | number | NO | All | YES |
| enableResetScrollToCoords | Lets the user enable or disable automatic resetScrollToCoords | boolean | NO | All | YES |
| keyboardOpeningTime | Sets the delay time before scrolling to new position, default is 250 | number | NO | iOS | YES |
| onKeyboardWillShow | What to do when the keyboard is about to appear | (event?) => void | NO | iOS | NO |
| onKeyboardDidShow | What to do when the keyboard appears | (event?) => void | NO | All | YES |
| onKeyboardWillHide | What to do when the keyboard is about to be hidden | (event?) => void | NO | iOS | NO |
| onKeyboardDidHide | What to do when hiding the keyboard | (event?) => void | NO | All | YES |
| onKeyboardWillChangeFrame | When the keyboard status is about to change | (event?) => void | NO | iOS | NO |
| onKeyboardDidChangeFrame | When the keyboard status changes | (event?) => void | NO | iOS | NO |
| scrollToPosition | Scroll to specific position with or without animation | (x: number, y: number, animated: bool = true) => void | NO | All | YES |
| scrollToEnd | Scroll to end with or without animation | (animated?: bool = true) => void | NO | All | YES |
| scrollIntoView | Scrolls an element inside a KeyboardAwareScrollView into view | (element: React.Element<*>, options: { getScrollPosition: ?(parentLayout, childLayout, contentOffset) => { x: number, y: number, animated: boolean } }) => void | NO | All | YES |

## 4. Known Issues

- [ ] RN0.72.28 new architecture does not currently support the UIManager.viewIsDescendantOf() API, which is used to determine the nested relationship between component nodes and return boolean type parameters in the callback: [issue#12](https://github.com/react-native-oh-library/react-native-keyboard-aware-scroll-view/issues/12)
- [ ] The lifecycle of the keyboard raise part is not adapted to HarmonyOS, but this does not affect functionality. Issue: [issue#17](https://github.com/react-native-oh-library/react-native-keyboard-aware-scroll-view/issues/17)

## 5. Others

## 6. License

This project is licensed under [The MIT License (MIT)](https://github.com/APSL/react-native-keyboard-aware-scroll-view/blob/master/LICENSE). Feel free to enjoy and participate in open source.
