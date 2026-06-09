> Template version: v0.4.1

# <center>react-native-safe-area-view</center>

## Introduction

react-native-safe-area-view is a lightweight React Native component library whose core function is to automatically add padding to interface elements (child components) to ensure that content is not obscured by modern phone screen areas such as notches, status bars, and bottom home indicators.

## Installation and Usage

Projects using the RNOH0.61 framework need to be configured according to this document. RNOH0.61 Framework Guidance Document: https://gitcode.com/CPF-RN/usage-docs/blob/br_rnoh0.61/en/rnoh0.61_usage.md

Enter the project directory and run the following command:

**npm**

```bash
npm install react-native-safe-area-view
```

**yarn**

```bash
yarn add react-native-safe-area-view
```

## Constraints and Limitations

### Compatibility

The documentation content has been verified based on the following versions:

1. RNOH: 0.61; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

## Usage Example

The following code demonstrates the basic usage scenario of this library:

```javascript
import React from "react";
import { View, Text } from "react-native";
import SafeAreaView from "react-native-safe-area-view";

const App = () => {
  return (
    <SafeAreaView style={{ flex: 1, backgroundColor: '#fff' }}>
      <View>
        <Text>Look, I'm safe!</Text>
      </View>
    </SafeAreaView>
  );
};

export default App;
```

## Usage Instructions

### SafeAreaView Component

```jsx
<SafeAreaView>
  <View>
    <Text>Safe Area View</Text>
  </View>
</SafeAreaView>
```

### Get Specific Edge Safe Area Height

```javascript
const { width, height } = Dimensions.get('window');
import { getInset } from 'react-native-safe-area-view';

const landScape = width > height;
const bottomPadding = getInset('bottom', landScape);
```

### Use with HOC

```js
withSafeArea()(Component);
withSafeArea({ top: 'always' })(Component);
```

## Interface Description

> [!TIP] The "Platform" column indicates the platforms supported by the original third-party library.
>
> [!TIP] The "HarmonyOS Support" column: "yes" indicates HarmonyOS platform support for the property; "no" indicates no support; "partially" indicates partial support. Usage methods are consistent across platforms, with effects corresponding to iOS or Android.

### Component

| Name       | Parameter Type     | Required | Platform | HarmonyOS Support | Description |
|------------|--------------------|----------|----------|-------------------|-------------|
| SafeAreaView | SafeAreaViewProps | Yes      | All      | Yes               | SafeAreaView component. |

### SafeAreaViewProps

| Name       | Parameter Type     | Required | Platform | HarmonyOS Support | Description |
|------------|--------------------|----------|----------|-------------------|-------------|
| forceInset | { <br>&nbsp; top?: SafeAreaViewForceInsetValue;<br>&nbsp; bottom?: SafeAreaViewForceInsetValue;<br>&nbsp; left?: SafeAreaViewForceInsetValue<br>&nbsp; right?: SafeAreaViewForceInsetValue;<br>&nbsp; horizontal?: SafeAreaViewForceInsetValue;<br>&nbsp; vertical?: SafeAreaViewForceInsetValue;<br>} | No | All | Yes | Allows overriding safe area insets for specific directions. |

### SafeAreaViewForceInsetValue

| Name       | Parameter Type     | Required | Platform | HarmonyOS Support | Description |
|------------|--------------------|----------|----------|-------------------|-------------|
| SafeAreaViewForceInsetValue |'always' \| 'never' | No | All | Yes | Controls whether safe area insets are forced to take effect. |

### API

| Name       | Type       | Parameter Type | Return Value | Required | Platform | HarmonyOS Support | Description |
|------------|------------|----------------|--------------|----------|----------|-------------------|-------------|
| getInset   | function   | 'top' \| 'bottom' \| 'left' \| 'right', isLandscape?: boolean  | number       | No       | All      | Yes               | Get the safe area inset value for the specified direction. |
| getStatusBarHeight | function | isLandscape?: boolean | number | No | All | Yes | Get the height of the status bar. |
| withSafeArea | function   | SafeAreaViewProps | React.ComponentType | No     | All      | Yes               | Higher-order component that accepts `forceInset` (same as `SafeAreaView` configuration) and returns a new component that automatically wraps `SafeAreaView`. |

## Remaining Issues

## Other

## Directory Structure
````
react-native-safe-area-view
├── index.js          # Entry file
├── index.web.js      # Web platform entry
├── index.d.ts        # TypeScript type definitions
├── index.js.flow     # Flow type definitions
├── LICENSE
├── README.md         # Usage documentation
└── package.json      # Package configuration
````

## Open Source License

This project is based on the [The MIT License (MIT)](https://github.com/react-community/react-native-safe-area-view/blob/master/LICENSE). Please feel free to enjoy and participate in open source.