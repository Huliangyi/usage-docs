> Template version: v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-material-textfield</code> </h1>
</p>

This project is based on [react-native-material-textfield](https://github.com/n4kz/react-native-material-textfield)。

This third-party library supports direct installation from npm, the new package name is: `@react-native-ohos/react-native-material-textfield`, The version correspondence details are as follows:

| Third-party Library Name | Third-party Library Version | Release Information | Supported RN Version | Autolink | API Version | Community Baseline Version | npm Address              |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-material-textfield | ~ 0.17.0    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-material-textfield/releases) | 0.77.\*/0.82.\* | No | API12+ | 0.16.1 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-material-textfield) | 
| @react-native-ohos/react-native-material-textfield | ~ 0.16.1    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-material-textfield/releases) | 0.72.* | No | API12+ | 0.16.1 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-material-textfield) |
| @react-native-oh-tpl/react-native-material-textfield | <=0.16.1-0.0.3@deprecated    | [Github Releases(deprecated)](https://github.com/react-native-oh-library/react-native-material-textfield/releases) | 0.72.* | No | API12+ | 0.16.1 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-material-textfield) | 

## 1. Installation and Usage

Go to the project directory and execute the following instruction:

<!-- tabs:start -->

#### **npm**

```bash
npm install @react-native-ohos/react-native-material-textfield
npm install deprecated-react-native-prop-types
```

#### **yarn**

```bash
yarn add @react-native-ohos/react-native-material-textfield
yarn add deprecated-react-native-prop-types
```

<!-- tabs:end -->

The following code shows the basic use scenario of the repository:

```tsx

import React, {useState} from 'react';
import {  StyleSheet,SafeAreaView,Platform,ScrollView,View,Button} from 'react-native';
import {
  TextField,
} from 'react-native-material-textfield';


let defaults = {
  firstname: 'Eddard',
  lastname: 'Stark'
};


export default function TextfieldDemo() {
  const [errors, setErrors] = useState({});  
  const [combinedState, setCombinedState] = useState({  
    ...defaults,  
    secureTextEntry:true, 
  }); 
  const firstnameRef  = React.createRef();;
  const lastnameRef  = React.createRef();
  const aboutRef  = React.createRef();
  const emailRef = React.createRef();
  const passwordRef = React.createRef();

  const onSubmit = () => {
    let errors = {};
    ['firstname', 'lastname', 'email', 'password']
    .forEach((name) => {
        const ref = name === 'firstname' ? firstnameRef :  
                    name === 'lastname' ? lastnameRef :
                    name === 'email' ? emailRef : 
                    passwordRef;       
        let value = ref.current ? ref.current.value() : ''; 
        if(!value) {
          errors[name] = 'Should not be empty';
        } else {
          if('password' === name && value.length < 6) {
            errors[name] = 'Too short';
          }
        }
    });
    setErrors(errors)
  }

  const onChangeText= () => {
    ['firstname', 'lastname', 'email', 'password']
    .forEach((name) => {
      const ref = name === 'firstname' ? firstnameRef :  
      name === 'lastname' ? lastnameRef :
      name === 'email' ? emailRef : 
      passwordRef;      
      let value = ref.current ? ref.current.value() : ''; 
      setCombinedState({  
        ...combinedState,  
        [name]: value
      });  
    })
  }
 
  return (
    <SafeAreaView style={styles.safeContainer}>
        <ScrollView
            style={styles.scroll}
            contentContainerStyle={styles.contentContainer}
            keyboardShouldPersistTaps='handled'
          >
          <View style={styles.container}>
              <TextField
                ref={firstnameRef}
                value={defaults.firstname}
                autoCorrect={false}
                enablesReturnKeyAutomatically={true}
                returnKeyType='next'
                label='First Name'
                onChangeText={onChangeText}
                error={errors.firstname}
              />

             <TextField
                ref={lastnameRef}
                value={defaults.lastname}
                autoCorrect={false}
                enablesReturnKeyAutomatically={true}      
                returnKeyType='next'
                label='Last Name'
                onChangeText={onChangeText}
                error={errors.lastname}
              />  

              <TextField
                ref={emailRef}
                keyboardType='email-address'
                autoCapitalize='none'
                autoCorrect={false}
                enablesReturnKeyAutomatically={true}
                returnKeyType='next'
                label='Email Address'
                onChangeText={onChangeText}
                error={errors.email}
              />

              <TextField 
                ref={passwordRef}
                autoCapitalize='none'
                autoCorrect={false}
                enablesReturnKeyAutomatically={true}
                returnKeyType='done'
                label='Password'
                title='Choose wisely'
                maxLength={30}
                onChangeText={onChangeText}
                characterRestriction={20}
                error={errors.password}
              />

             <Button title='running' color='#841584' onPress={onSubmit}></Button>
              
          </View>
        </ScrollView>

    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  safeContainer: {
    flex: 1,
    backgroundColor: '#FFFFFF',
  },
  scroll: {
    backgroundColor: 'transparent',
  },

  container: {
    margin: 8,
    marginTop: Platform.select({ harmony:8,ios: 8,android: 32 }),
    flex: 1,
  },

  contentContainer: {
    padding: 8,
  },

  buttonContainer: {
    paddingTop: 8,
    margin: 8,
  }
});

```

## 2. Constraints

## 2.1. Compatibility

This document is verified based on the following versions:

1. RNOH: 0.72.20; SDK: HarmonyOS NEXT Developer Beta1; IDE: DevEco Studio 5.0.3.200; ROM: 3.0.0.18;
2. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.868; ROM: 6.0.0.112;
3. RNOH: 0.82.22; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.878; ROM: 6.0.0.130;

## 3. Properties

>[!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

>[!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

|          Name           |                    Description                    |                           Type                           | Required |  Platform   | HarmonyOS Support |
|:-----------------------:| :-----------------------------------------------: | :------------------------------------------------------: | :------: | :---------: | :---------------: |
| **textColor**      |       Text input color         |                         String                           |    No    | iOS/Android |        Yes        |
| **fontSize**        |                   Text input font size                    |                         Number                           |    YES   | iOS/Android |        Yes        |
| **labelFontSize**      |                  Text field label font size               |                         Number                           |    No    | iOS/Android |        Yes        |
| **lineWidth**  |       Text field underline width      |                         Number                           |    No    | iOS/Android |        Yes        |
| **activeLineWidth**  |       Text field active underline width     |                         Number                           |    No    | iOS/Android |        Yes        |
| **disabledLineWidth**  |       Text field disabled underline width     |                         Number                           |    No    | iOS/Android |        Yes        |
| **tintColor**  |       Text field accent color     |                         String                           |    No    | iOS/Android |        Yes        |
| **baseColor**  |      Text field base color     |                         String                           |    No    | iOS/Android |        Yes        |
| **label**  |      Text field label text     |                         String                           |    No    | iOS/Android |        Yes        |
| **title**  |      Text field helper text     |                         String                           |    No    | iOS/Android |        Yes        |
| **prefix**  |     Text field prefix text     |                         String                           |    No    | iOS/Android |        Yes        |
| **suffix**  |     Text field suffix text     |                         String                           |    No    | iOS/Android |        Yes        |
| **error**  |     Text field error text     |                         String                           |    No    | iOS/Android |        Yes        |
| **errorColor**  |     Text field color for errored state     |                         String                           |    No    | iOS/Android |        Yes        |
| **lineType**  |     Text field line type     |                         String                           |    No    | iOS/Android |        Yes        |
| **disabledLineType**  |     Text field line type in disabled state     |                         String                           |    No    | iOS/Android |        Yes        |
| **animationDuration**  |     Text field animation duration in ms     |                         Number                           |    No    | iOS/Android |        Yes        |
| **characterRestriction**  |     Text field soft limit for character counter     |                         Number                           |    No    | iOS/Android |        Yes        |
| **disabled**  |    Text field availability     |                         Boolean                           |    No    | iOS/Android |        Yes        |
| **editable**  |    Text field text can be edited     |                         Boolean                           |    No    | iOS/Android |        Yes        |
| **multiline**  |    Text filed multiline input     |                         Boolean                           |    No    | iOS/Android |        Yes        |
| **contentInset**  |    TLayout configuration object     |                         Object                           |    No    | iOS/Android |        Yes        |
| **labelOffset**  |    Label position adjustment     |                         Object                           |    No    | iOS/Android |        Yes        |
| **inputContainerStyle**  |    Style for input container view     |                         Object                           |    No    | iOS/Android |        Yes        |
| **containerStyle**  |    Style for container view     |                         Object                           |    No    | iOS/Android |        Yes        |
| **labelTextStyle**  |    Style for label inner Text component     |                         Object                           |    No    | iOS/Android |        Yes        |
| **titleTextStyle**  |    Style for title inner Text component     |                         Object                           |    No    | iOS/Android |        Yes        |
| **affixTextStyle**  |    Style for affix inner Text component     |                         Object                           |    No    | iOS/Android |        Yes        |
| **formatText**  |    Input mask callback    |                         Function                           |    No    | iOS/Android |        Yes        |
| **renderLeftAccessory**  |   Render left input accessory view    |                         Function                           |    No    | iOS/Android |        Yes        |
| **renderRightAccessory**  |   Render right input accessory view    |                         Function                           |    No    | iOS/Android |        Yes        |
| **onChangeText**  |   Change text callback    |                         Function                           |    No    | iOS/Android |        Yes        |
| **onFocus**  |   Focus callback    |                         Function                           |    No    | iOS/Android |        Yes        |
| **onBlur**  |  Blur callback    |                         Function                           |    No    | iOS/Android |        Yes        |

## 4. API（TextField）

>[!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

>[!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

|          Name           |                    Description                    |                           Type                           | Required |  Platform   | HarmonyOS Support |
|:-----------------------:| :-----------------------------------------------: | :------------------------------------------------------: | :------: | :---------: | :---------------: |
|   **focus()**    |           Acquire focus            |                                                    |    No    | iOS/Android |        Yes        |
|   **blur()**    |   Release focus   |                                                    |    No    | iOS/Android |        Yes        |
|   **clear()**    |   Clear text field   |                                                    |    No    | iOS/Android |        Yes        |
|   **value()**    |   Get current value  |                         String                           |    No    | iOS/Android |        Yes        |
|   **isFocused()**    |   Get current focus state   |                         Boolean                           |    No    | iOS/Android |        Yes        |
|   **isErrored()**    |  Get current error state  |                         Boolean                           |    No    | iOS/Android |        Yes        |
|   **isRestricted()**    |   Get current restriction state	   |                         Boolean                           |    No    | iOS/Android |        Yes        |
|   **isDefaultVisible()**    |   Get default value visibility   |                         Boolean                           |    No    | iOS/Android |        Yes        |
|   **isPlaceholderVisible()**    |   Get placeholder visibility   |                         Boolean                           |    No    | iOS/Android |        Yes        |
|   **setValue()**    |   Set current value   |                                                    |    No    | iOS/Android |        Yes        |

## 5. Known Issues

## 6. Others

## 7. License

This project is licensed under [BSD License](https://github.com/n4kz/react-native-material-textfield/blob/master/license.txt).