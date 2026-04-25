> Template version: v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-material-buttons</code> </h1>
</p>

This project is based on [react-native-material-buttons](https://github.com/n4kz/react-native-material-buttons).

The repository of this third-party library has been migrated to Gitcode, and it supports direct download from npm. The new package name is: @react-native-ohos/react-native-material-buttons. The version mapping is as follows:

| Third-party Library Name | Third-party Library Version | Release Information     | Supported RN Version | Autolink | Compile API Version     | Community Baseline Version    | npm Address                |
| ------------ | ------------ | ------------------------------ | ------------- |----------|------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-material-buttons | ~ 0.7.0                   | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-material-buttons/releases) | 0.82.* | NO       | API12+ | 0.6.0  | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-material-buttons) | 
| @react-native-ohos/react-native-material-buttons | ~ 0.7.0                   | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-material-buttons/releases) | 0.77.* | NO       | API12+ | 0.6.0  | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-material-buttons) | 
| @react-native-ohos/react-native-material-buttons | ~ 0.6.0                   | [Gitcode Releases](https://github.com/react-native-oh-library/react-native-material-buttons/releases) | 0.72.* | NO       | API12+ | 0.6.0  | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-material-buttons) |


## 1. Installation and Usage

Go to the project directory and run:

### Package Managers


<!-- tabs:start -->

#### **npm**

```bash
# V0.72
npm install @react-native-oh-tpl/react-native-material-buttons
npm install deprecated-react-native-prop-types

# V0.77
npm install @react-native-ohos/react-native-material-buttons
npm install deprecated-react-native-prop-types
```

#### **yarn**

```bash
# V0.72
yarn add @react-native-oh-tpl/react-native-material-buttons
yarn add deprecated-react-native-prop-types

# V0.77 / V0.82
yarn add @react-native-ohos/react-native-material-buttons
yarn add deprecated-react-native-prop-types
```

<!-- tabs:end -->

The following code shows the basic use scenario of the repository:

```tsx
import React, { Component } from 'react';
import { AppRegistry, Text, ScrollView, View, SafeAreaView } from 'react-native';
import { TextButton, RaisedTextButton } from 'react-native-material-buttons';

interface Styles {
  scroll: object;
  container: object;
  safeContainer: object;
  column: object;
  row: object;
  card: object;
  button: object;
  display: object;
  text: object;
  content: object;
  bold: object;
}

let styles: Styles = {
  scroll: {
    padding: 4,
    paddingTop: 24,
    backgroundColor: '#E8EAF6',
  },
  container: {
    flexDirection: 'row',
    justifyContent: 'space-around',
    marginBottom: 8,
    backgroundColor: 'rgba(0,0,0,.05)',
  },
  safeContainer: {
    flex: 1,
    backgroundColor: '#E8EAF6',
  },
  column: {
    justifyContent: 'center',
    marginBottom: 8,
    backgroundColor: 'rgba(0,0,0,.05)',
  },
  row: {
    marginBottom: 8,
  },
  card: {
    borderRadius: 2,
    padding: 8,
    margin: 4,
    backgroundColor: 'rgba(255, 255, 255, 1)',
    minHeight: 76,
    justifyContent: 'space-between',
    shadowOpacity: 0.54,
    shadowRadius: 1,
    shadowOffset: { width: 0, height: 1 },
    elevation: 1,
  },
  button: {
    margin: 4,
  },
  display: {
    paddingHorizontal: 8,
    fontSize: 17,
    fontWeight: '500',
    color: 'rgba(0, 0, 0, .87)',
  },
  text: {
    padding: 8,
    fontSize: 15,
    color: 'rgba(0, 0, 0, .54)',
  },
  content: {
    flex: 1,
    paddingVertical: 16,
  },
  bold: {
    fontWeight: 'bold',
  },
};

/* eslint-disable react/prop-types */
let Strong: React.FC<{ children: React.ReactNode }> = ({ children, ...props }) => (
  <Text style={styles.bold} {...props}>
    {children}
  </Text>
);
/* eslint-enable */

const  MaterialButtons = () => {
      return (
        <SafeAreaView style={styles.safeContainer}>
          <ScrollView style={styles.scroll}>
            <View style={styles.card}>
              <View style={styles.content}>
                <Text style={styles.display}>default</Text>
                <Text style={styles.text}>
                  Buttons with default props, raised or flat, enabled or <Strong>disabled</Strong>
                </Text>
              </View>
              <RaisedTextButton style={{ marginVertical: 4 }} title="default button" />
              <RaisedTextButton style={{ marginVertical: 4 }} titleStyle={{ fontWeight: 'bold' }} title="disabled button" disabled />
              <TextButton style={{ marginVertical: 4 }} title="default flat button" />
              <TextButton style={{ marginVertical: 4 }}  disabledTitleColor="red" title="disabled flat button" disabled />
            </View>

            <View style={styles.card}>
              <View style={styles.content}>
                <Text style={styles.display}>raised</Text>
                <Text style={styles.text}>
                  Buttons with custom <Strong>color</Strong>, <Strong>titleColor</Strong>, increased{' '}
                  <Strong>rippleDuration</Strong> and <Strong>rippleOpacity</Strong>
                </Text>
              </View>
              <View style={{ flexDirection: 'row', justifyContent: 'flex-end' }}>
                <RaisedTextButton
                  style={styles.button}
                  rippleDuration={600}
                  rippleOpacity={0.54}
                  title="flat"
                  color="#039BE5"
                  titleColor="white"
                />
                <RaisedTextButton
                  style={styles.button}
                  rippleDuration={1000}
                  rippleOpacity={0.64}
                  title="is"
                  color="#0288D1"
                  titleColor="white"
                />
                <RaisedTextButton
                  style={styles.button}
                  titleStyle={{ fontWeight: 'bold' }}
                  rippleDuration={1500}
                  rippleOpacity={0.74}
                  title="boring"
                  color="#0277BD"
                  titleColor="white"
                />
              </View>
            </View>

            <View style={styles.card}>
              <View style={styles.content}>
                <Text style={styles.display}>flat</Text>
                <Text style={styles.text}>Buttons with custom <Strong>titleColor</Strong> and <Strong>color</Strong></Text>
              </View>
              <View style={{ flexDirection: 'row', justifyContent: 'flex-start' }}>
                <TextButton style={{ margin: 4, marginLeft: 0 }} titleColor="black" title="decline" />
                <TextButton titleStyle={{ fontWeight: 'bold' }} titleColor="pink" title="accept" />
              </View>
            </View>
          </ScrollView>
        </SafeAreaView>
      );
}

export default MaterialButtons;


```

## 2. Constraints

### Compatibility

To use this repository, you need to use the correct React-Native and RNOH versions. In addition, you need to use DevEco Studio and the ROM on your phone.

This library has been validated with the following configurations:

1. RNOH: 0.72.38; SDK: HarmonyOS-5.0.0 (API12); DevEco Studio  6.0.0.868; ROM: 5.0.0.107
2. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.868; ROM: 6.0.0.112
3. RNOH: 0.82.1; SDK: HarmonyOS 6.0.1 Release SDK; IDE: DevEco Studio 6.0.1 Release; ROM:6.0.0.120 SP7;

## 3. Properties

### This component has the following properties:
## **API（TextButton ）**
>[!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

>[!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

|          Name           |                    Description                    |                           Type                           | Required |  Platform   | HarmonyOS Support |
|:-----------------------:| :-----------------------------------------------: | :------------------------------------------------------: | :------: | :---------: | :---------------: |
|     **titleStyle**      |       Style object for the button's title         |                         Object                           |    No    | iOS/Android |        Yes        |
|        **title**        |                   Button title                    |                         String                           |    YES   | iOS/Android |        Yes        |
|     **titleColor**      |                  Button title color               |                         String                           |    No    | iOS/Android |        Yes        |
| **disabledTitleColor**  |       Button title color for disabled state       |                         String                           |    No    | iOS/Android |        Yes        |

## **API（RaisedTextButton）**
>[!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

>[!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

|          Name           |                    Description                    |                           Type                           | Required |  Platform   | HarmonyOS Support |
|:-----------------------:| :-----------------------------------------------: | :------------------------------------------------------: | :------: | :---------: | :---------------: |
|    **rippleOpacity**    |           Opacity of the ripple effect            |                         Number                           |    No    | iOS/Android |        Yes        |
|   **rippleDuration**    |   Duration of the ripple effect in milliseconds   |                         Number                           |    No    | iOS/Android |        Yes        |

## **API（Common）**
>[!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

>[!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

|          Name           |                    Description                    |                           Type                           | Required |  Platform   | HarmonyOS Support |
|:-----------------------:| :-----------------------------------------------: | :------------------------------------------------------: | :------: | :---------: | :---------------: |
|    **color**    |           Button color            |                         String                           |    No    | iOS/Android |        Yes        |
|   **disabledColor**    |   Button color for disabled state   |                         String                           |    No    | iOS/Android |        Yes        |
|   **shadeColor**    |   Button shade color for focused state   |                         String                           |    No    | iOS/Android |        Yes        |
|   **shadeOpacity**    |   Button shade opacity for focused state   |                         Number                           |    No    | iOS/Android |        Yes        |
|   **shadeBorderRadius**    |   Button shade border radius   |                         Number                           |    No    | iOS/Android |        Yes        |
|   **focusAnimation**    |   Focus animation state   |                         Animated.Value                           |    No    | iOS/Android |        Yes        |
|   **disableAnimation**    |   Disable animation state   |                         Animated.Value                           |    No    | iOS/Android |        Yes        |
|   **focusAnimationDuration**    |   Focus animation duration in ms   |                         Number                           |    No    | iOS/Android |        Yes        |
|   **disableAnimationDuration**    |   Disable animation duration in ms   |                         Number                           |    No    | iOS/Android |        Yes        |
|   **disabled**    |   	Button availability   |                         Boolean                           |    No    | iOS/Android |        Yes        |
|   **onPress**    |   Touch up callback   |                         Function                           |    No    | iOS/Android |        Yes        |
|   **payload**    |   Payload object for onPress callback   |                         Any                           |    No    | iOS/Android |        Yes        |

## 4. Known Issues

## 5. Others

## 6. License

This project is licensed under [MIT License](https://github.com/n4kz/react-native-material-buttons/blob/master/license.txt). 