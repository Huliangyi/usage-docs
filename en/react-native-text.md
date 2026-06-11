> Template version: v0.4.1

# <center>react-native-text</center>
  
## Introduction

react-native-text adjusts the font size according to the device width.

## Installation and Usage

Projects using the RNOH0.61 framework need to be configured according to this document. RNOH0.61 Framework Guidance Document: https://gitcode.com/CPF-RN/usage-docs/blob/br_rnoh0.61/en/rnoh0.61_usage.md

Go to the project directory and execute the following instruction:

**npm**

```bash
npm install react-native-text@1.2.2
```

**yarn**

```bash
yarn add react-native-text@1.2.2
```
## Constraints

### Compatibility

This document is verified based on the following versions:

1. RNOH: 0.61; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

### Permission Requirements

## Example

The following code shows the basic use scenario of the repository:

> [!WARNING] The name of the imported repository remains unchanged.

```javascript
import React from 'react';
import { StyleSheet } from 'react-native';
import ScalableText from 'react-native-text';

const WelcomeText = ({ text }) => <ScalableText style={styles.text}>{text}</ScalableText>;

const styles = StyleSheet.create({
  text: {
    color: 'tomato',
    fontSize: 28,
  },
});

export default WelcomeText;
```

## How to Use


## Available APIs

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Platform Support** is **yes**, it means that the OpenHarmony platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

### Components

| Name | Parameter | Required | Platform | HarmonyOS Support | Description |
|------|---------|------|------|------------------|------|
| ScalableText | ScalableTextProps | Yes | All | Yes | Text component for automatically scaling font size |

**ScalableTextProps**
| Name | Type | Required | Platform | HarmonyOS Support | Description |
|-----|---------|------|------|------------------|--------|
| deviceBaseWidth | number | No | All | Yes | Reference device width (logical pixels), used to calculate scaling ratio |
| style | TextStyle | No | All | Yes | Text Style |

### Function

| Name | Type | Parameter  | Return | Required | Platform | HarmonyOS Support | Description |
|-----|------|---------|-------|------|------|-----------------|------|
| scaleText | function | ScaleTextParams | { fontSize: number; lineHeight: number } | No | All | Yes | Calculate the scaled font size and line height based on the device width |
| useScaleText | function (Hook) | ScaleTextParams | { fontSize: number; lineHeight: number } | No | All | Yes | React Hook version, returns the cached scaling calculation result |

**ScaleTextParams**

| Name | Type | Required | Description |
|-----|------|------|------|
| deviceBaseWidth | number | No | Reference screen width |
| fontSize | number | No | Reference font size |
| lineHeight | number | No | Benchmark height |




## Known Issues

## Other

## Directory Structure

````
/react-native-text  # Project root directory
├── src                  # TS code
│    └─ index.tsx  # Component Export      
├── README.md           # Installation and Usage Guide
````

## License

The repository is based on [The MIT License (MIT)](https://github.com/knowbody/react-native-text/blob/master/LICENSE).