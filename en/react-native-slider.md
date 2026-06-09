> Template version: v0.4.1

# <center>react-native-slider</center>

This project is based on [react-native-slider](https://github.com/jeanregisser/react-native-slider) development.

The repository of this third-party library has been migrated to Gitcode, and it supports direct download from npm, with the new package name being: `@react-native-ohos/lottie-react-native` The version affiliation is as follows:
| Third-party library name | Third-party library version | Release information | Supported RN version | Autolink | Compile API version | Community baseline version | npm address |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-slider  | ~ 0.12.0      | [Gitcode Releases](https://gitcode.com/OpenHarmony-RN/jeanregisser-react-native-slider/releases) | 0.61.* | No | API12+ | 0.11.0 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-slider) |

## Introduction

react-native-slider is a pure JavaScript implementation of a React Native slider component.

## Installation and Usage

Projects using the RNOH0.61 framework need to be configured according to this document. RNOH0.61 Framework Guidance Document: https://gitcode.com/CPF-RN/usage-docs/blob/br_rnoh0.61/en/rnoh0.61_usage.md

Enter the project directory and enter the following command:

**npm**

```bash
npm install @react-native-ohos/react-native-slider
```

**yarn**

```bash
yarn add @react-native-ohos/react-native-slider
```

## Constraints and Limitations

### Compatibility

The content of this document is based on the following versions verified:

1. RNOH: 0.61; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

## Usage Example

The following code demonstrates the basic usage scenarios of this library:

> [!WARNING] When using, the imported library name remains unchanged.

```javascript
import React, { useState} from 'react';
import {Button, View, StyleSheet, Text } from 'react-native';
import Slider from 'react-native-slider';


export function SliderExample() {
    const [isCheckerboardVisible, setIsCheckerboardVisible] = useState(false);
    const [value, setValue] = useState(0.200);
    return (
        <View style={styles.sectionContainer}>
        <Text>default style</Text>
        <Slider value={0.2}/>

        <Text>with min,max and custom tints</Text>
        <Slider
         value={0.2}
         minimumTrackTintColor = '#1A9274'
         maximumTrackTintColor = '#D3D3D3'
         thumbTintColor = '#1A9274'
         />

        <Text>with style,thumbStyle,thumbStyle</Text>
        <Slider
         value={0.2}
         minimumTrackTintColor = '#1073FF'
         thumbTintColor = '#FFFFFF'
         style = {styles.style}
         trackStyle = {styles.trackStyle}
         thumbStyle = {styles.thumbStyle}
         />

        <Text>with thumbTouchSize,event</Text>
        <Slider
            value={0.2}
            thumbTintColor = '#1A9FF4'
            thumbTouchSize = {{width: 40, height: 40}}
            onValueChange={(val: number) => {
                console.log('===Slider onValueChange: ' + value);
            }}

            onSlidingStart={() => {
                console.log('===Slider onSlidingStart');
            }}

            onSlidingComplete={() => {
                console.log('===Slider onSlidingComplete');
            }}
        />

        <Text>with thumbImage</Text>
        <Slider
            value={0.2}
            thumbTouchSize = {{width: 40, height: 40}}
            thumbStyle = {styles.thumbStyle}
            thumbImage = {require('./resources/slider.png')}
        />

        <Text>with animateTransitions</Text>
        <Slider
            value={value}
            thumbTouchSize = {{width: 40, height: 40}}
            trackStyle = {styles.trackStyle}
            thumbStyle = {styles.thumbStyle}
          // thumbImage = {{uri: 'https://developer.harmonyos.com/assets/image/diqiu.png'}}
            animateTransitions = {true}
            animationType = 'timing'
            animationConfig = {{
              toValue: 1,
              duration: 1500,
              useNativeDriver: false,
            }}
        />

        <Button onPress={()=>{
            setValue(0.9);
        }}
        title="Animation Test"
        color="#841584"
        />
        </View>
    );
}

const styles = StyleSheet.create({
    sectionContainer: {
        marginTop: 32,
        paddingHorizontal: 24,
    },
    style: {
        backgroundColor: '#EECBA8',
    },
    trackStyle: {
        backgroundColor: '#D2D2D2',
        height:3
    },
    thumbStyle: {
        backgroundColor: '#F3F3F3',
        width: 30,
        height: 30,
        borderRadius: 15,
    }
});
```

## API Description

> [!TIP] The "Platform" column indicates the platforms supported by the third-party library.

> [!TIP] The "HarmonyOS Support" column: "yes" indicates HarmonyOS platform support for the property; "no" indicates no support; "partially" indicates partial support. Usage is consistent across platforms, with effects corresponding to iOS or Android.

### Component

| Name | Parameter Type | Required | Platform | HarmonyOS Support | Description |
| ---- | -------------- | -------- | -------- | ----------------- | ----------- |
| value | number| No | iOS Android | yes | Initial value of the slider. |
| disabled              | boolean                                                        | No       | iOS Android | yes               | If true, the user will be unable to move the slider.                            |
| minimumValue          | number                                                       | No       | iOS Android | yes               | Initial minimum value of the slider.| 
| maximumValue          | number                                                       | No       | iOS Android | yes               | Initial maximum value of the slider.                                           |
| step                | number                                                       | No       | iOS Android | yes               | Step value of the slider. This value should be between 0 and (maximumValue - minimumValue). | 
| minimumTrackTintColor | string                                                       | No       | iOS Android | yes               | Color of the track (to the left of the button).                                     |
| maximumTrackTintColor | string                                                       | No       | iOS Android | yes               | Color of the track (to the right of the button).|
| thumbTintColor        | string                                                       | No       | iOS Android | yes               | Color of the foreground switch grip.|
| thumbTouchSize        | object                                                       | No       | iOS Android | yes               | Defines the touch area that allows moving the thumb. The touch area has the same center as the visible thumb. This allows to have a visually small thumb while still allowing the user to move it easily. |
| onValueChange         | function                                                     | No       | iOS Android | yes               | Callback continuously called when the user is dragging the slider.                         |
| onSlidingStart        | function                                                     | No       | iOS Android | yes               | Called when the user starts to change the value (e.g., when the slider is pressed).   |
| onSlidingComplete     | function                                                     | No       | iOS Android | yes               | Called when the user finishes changing the value (e.g., when the slider is released).   |
| style                 | [style](http://facebook.github.io/react-native/docs/view.html#style) | No       | iOS Android | yes               | Style applied to the slider container.                                       |
| trackStyle            | [style](http://facebook.github.io/react-native/docs/view.html#style) | No       | iOS Android | yes               | Style applied to the track.                                           |
| thumbStyle            | [style](http://facebook.github.io/react-native/docs/view.html#style) | No       | iOS Android | yes               | Style applied to the slider thumb.                                       |
| thumbImage            | [source](http://facebook.github.io/react-native/docs/image.html#source) | No       | iOS Android | yes               | Sets an image for the slider thumb.                                     | 
| debugTouchArea        | boolean                                                         | No       | iOS Android | yes               | Setting to true allows visually seeing the green thumb touch rectangle.     | 
| animateTransitions    | boolean                                                         | No       | iOS Android | yes               | Set to true to use the default 'spring' animation.             |
| animationType         | string                                                       | No       | iOS Android | yes               | Set to 'spring' or 'timing' to use one of these animation types, and use the default [animation properties](https://facebook.github.io/react-native/docs/animations.html). | 
| animationConfig       | object                                                       | No       | iOS Android | yes               | Used to configure animation parameters. These parameters are the same as those in the [Animated library](https://facebook.github.io/react-native/docs/animations.html). | 

## Known Issues

## Other

## Directory Structure

````
/jeanregisser-react-native-slider # Project root directory 
├── src                  # RN code
│    └─ Slider.js  # Slider component
├── index.d.ts #  Type declaration
├── README.md           #  Chinese installation and usage method
├── README_en.md   #  English installation and usage method                    
````

## Contributing Code

During use, if you encounter any problems, you can submit an [Issue](https://gitcode.com/OpenHarmony-RN/jeanregisser-react-native-slider/issues), and we also welcome you to submit a [PR](https://gitcode.com/OpenHarmony-RN/jeanregisser-react-native-slider/pulls).

## Open Source License

This project is based on the [The MIT License (MIT)](https://github.com/jeanregisser/react-native-slider/blob/master/LICENSE), please feel free to enjoy and participate in open source.