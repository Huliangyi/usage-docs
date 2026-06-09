> Template version: v0.4.1

# <center>react-native-indicators</center>

## Introduction

react-native-indicators is a loading indicator component library designed for applications, providing multiple styles of activity indicators.

## Installation and Usage

Projects using the RNOH0.61 framework need to be configured according to this document. RNOH0.61 Framework Guidance Document: https://gitcode.com/CPF-RN/usage-docs/blob/br_rnoh0.61/en/rnoh0.61_usage.md

Enter the project directory and enter the following command:

**npm**

```bash
npm install react-native-indicators@0.17.0
```

**yarn**

```bash
yarn add react-native-indicators@0.17.0
```

## Constraints and Limitations

### Compatibility

The content of this document is based on the following versions verified:

1. RNOH: 0.61; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

## Usage Example

The following code demonstrates the basic usage scenarios of this library:

> [!WARNING] When using, the imported library name remains unchanged.

```javascript
import React, { Component } from 'react';
import { AppRegistry, StatusBar, View, Platform, Dimensions } from 'react-native';
import {
  BallIndicator,
  BarIndicator,
  DotIndicator,
  MaterialIndicator,
  PacmanIndicator,
  PulseIndicator,
  SkypeIndicator,
  UIActivityIndicator,
  WaveIndicator,
} from 'react-native-indicators';
const { width, height } = Dimensions.get('window');


 export class IndicatorsTestExample extends Component {
     render() {
       return (
         <View style={styles.container}>
           <View style={styles.row}>
             <View style={styles.flex}>
               <BallIndicator color='white' animationDuration={800} />
             </View>

             <View style={styles.flex}>
               <PulseIndicator color='white' />
             </View>

             <View style={styles.flex}>
               <SkypeIndicator color='white' />
             </View>
           </View>

           <View style={styles.row}>
             <View style={styles.flex}>
               <WaveIndicator color='white' />
             </View>

             <View style={styles.flex}>
               <WaveIndicator color='white' waveMode='outline' />
             </View>

             <View style={styles.flex}>
               <WaveIndicator color='white' count={2} waveFactor={0.1} />
             </View>
           </View>

           <View style={styles.row}>
             <View style={styles.flex}>
               <UIActivityIndicator color='white' />
             </View>

             <View style={styles.flex}>
               <MaterialIndicator color='white' />
             </View>

             <View style={styles.flex}>
               <PacmanIndicator color='white' />
             </View>
           </View>

           <View style={styles.row}>
             <View style={styles.flex}>
               <BarIndicator color='white' count={5} />
             </View>
           </View>

           <View style={styles.row}>
             <View style={styles.flex}>
               <DotIndicator
                 count={3}
                 color='white'
                 animationDuration={800}
               />
             </View>

             <View style={styles.flex}>
               <DotIndicator
                 style={styles.reverse}
                 count={3}
                 color='white'
                 animationDuration={800}
               />
             </View>
           </View>
         </View>
       );
     }
   }

 const styles = {
   container: {
   height: height-100,
     backgroundColor: '#01579B',
     padding: 20,
   },

   row: {
     flex: 1,
     flexDirection: 'row',
   },

   reverse: {
     transform: [{
       rotate: '180deg',
     }],
   },

   flex: {
     flex: 1,
   },
 };
```

## API Description

> [!TIP] The "Platform" column indicates the platforms supported by the third-party library.

> [!TIP] The "HarmonyOS Support" column: "yes" indicates HarmonyOS platform support for the property; "no" indicates no support; "partially" indicates partial support. Usage is consistent across platforms, with effects corresponding to iOS or Android.

### Common properties

| Name | Parameter Type | Required | Platform | HarmonyOS Support | Description |
| ---- | -------------- | -------- | -------- | ----------------- | ----------- |
| animationEasing | Function | No | All | Yes | Animation easing function |
| animationDuration | Number | No | All | Yes | Animation duration (milliseconds) |
| animating | Boolean | No | All | Yes | Animation switch |
| interaction | Boolean | No | All | Yes | Whether the animation is interactive |
| hidesWhenStopped | Boolean | No | All | Yes | Hide when not animating |

### BallIndicator

| Name | Parameter Type | Required | Platform | HarmonyOS Support | Description |
| ---- | -------------- | -------- | -------- | ----------------- | ----------- |
| color | String | No | All | Yes | Component color |
| count | Number | No | All | Yes | Component count |
| size | Number | No | All | Yes | Base component size |

### BarIndicator

| Name | Parameter Type | Required | Platform | HarmonyOS Support | Description |
| ---- | -------------- | -------- | -------- | ----------------- | ----------- |
| color | String | No | All | Yes | Component color |
| count | Number | No | All | Yes | Component count |
| size | Number | No | All | Yes | Base component size |

### DotIndicator

| Name | Parameter Type | Required | Platform | HarmonyOS Support | Description |
| ---- | -------------- | -------- | -------- | ----------------- | ----------- |
| color | String | No | All | Yes | Component color |
| count | Number | No | All | Yes | Component count |
| size | Number | No | All | Yes | Base component size |

### MaterialIndicator

| Name | Parameter Type | Required | Platform | HarmonyOS Support | Description |
| ---- | -------------- | -------- | -------- | ----------------- | ----------- |
| color | String | No | All | Yes | Component color |
| trackWidth | Number | No | All | Yes | Indicator track width |
| size | Number | No | All | Yes | Base component size |

### PacmanIndicator

| Name | Parameter Type | Required | Platform | HarmonyOS Support | Description |
| ---- | -------------- | -------- | -------- | ----------------- | ----------- |
| color | String | No | All | Yes | Component color |
| size | Number | No | All | Yes | Base component size |

### PulseIndicator

| Name | Parameter Type | Required | Platform | HarmonyOS Support | Description |
| ---- | -------------- | -------- | -------- | ----------------- | ----------- |
| color | String | No | All | Yes | Component color |
| size | Number | No | All | Yes | Base component size |

### SkypeIndicator

| Name | Parameter Type | Required | Platform | HarmonyOS Support | Description |
| ---- | -------------- | -------- | -------- | ----------------- | ----------- |
| color | String | No | All | Yes | Component color |
| count | Number | No | All | Yes | Component count |
| size | Number | No | All | Yes | Base component size |
| minScale | Number | No | All | Yes | Minimum component scale ratio |
| maxScale | Number | No | All | Yes | Maximum component scale ratio |

### UIActivityIndicator

| Name | Parameter Type | Required | Platform | HarmonyOS Support | Description |
| ---- | -------------- | -------- | -------- | ----------------- | ----------- |
| color | String | No | All | Yes | Component color |
| count | Number | No | All | Yes | Component count |
| size | Number | No | All | Yes | Base component size |

### WaveIndicator

| Name | Parameter Type | Required | Platform | HarmonyOS Support | Description |
| ---- | -------------- | -------- | -------- | ----------------- | ----------- |
| color | String | No | All | Yes | Component color |
| count | Number | No | All | Yes | Component count |
| size | Number | No | All | Yes | Base component size |
| waveFactor | Number | No | All | Yes | Wave base number |
| waveMode | String | No | All | Yes | Wave appearance |

## Known Issues

## Other

## Directory Structure
````
/react-native-indicators  # Project root directory
├── example              # Example project
├── src                 
│    └─ components # Functional components
├── src  # Entry file
├── README.md           # Chinese installation and usage guide
├── README_en.md        # English installation and usage guide
````

## Contributing Code

## Open Source License

This project is based on the [The BSD License (BSD)](https://github.com/n4kz/react-native-indicators/blob/master/license.txt), please feel free to enjoy and participate in open source.