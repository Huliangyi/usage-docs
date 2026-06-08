> Document template: v0.4.1

# <center>react-native-progress</center>

This project is based on [react-native-progress](https://github.com/lottie-react-native/lottie-react-native) development.

| Third-party Library Name | Third-party Library Version | Release Information | Supported RN Versions | Autolink | Compile API Version | Community Baseline Version | npm Address |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-progress | ~ 5.1.0   | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-progress/releases) | 0.61.* | No | API12+ | v5.0.1 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-progress) |


## Introduction

react-native-progress is a React Native component library that provides multiple progress indicators and loading animations (such as progress bars, circular progress, pie charts, etc.).

## Download and Installation

Projects using the RNOH0.61 framework need to be configured according to this document. RNOH0.61 Framework Guidance Document: https://gitcode.com/CPF-RN/usage-docs/blob/br_rnoh0.61/en/rnoh0.61_usage.md

Enter the project directory and enter the following command:

**npm**

```bash
npm install @react-native-ohos/react-native-progress
```

**yarn**

```bash
yarn add @react-native-ohos/react-native-progress
```

## Link

|                                      | Whether to support autolink | RN framework version |
|--------------------------------------|-----------------|------------|
| ~ 5.1.0                              |  No              |  0.61     |

The HarmonyOS side implementation of this library depends on the native code of react-native-svg. If this library has been introduced in the HarmonyOS project, there is no need to introduce it again, and you can skip the steps of this chapter and use it directly.
If not introduced, please refer to [react-native-svg-capi](/react-native-svg-capi.md) for introduction.

## Constraints and Limitations

### Compatibility

The content of this document has been verified based on the following versions:

1. RNOH: 0.61; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

## Usage Example

The following code demonstrates the basic usage scenario of this library:

> [!WARNING] When using import, the library name remains unchanged.
```javascript
import React, { useEffect } from "react";
import { StyleSheet, View, Text } from "react-native";
import * as Progress from "react-native-progress";

const ProgressExample = () => {
  const [progress, setProgress] = React.useState(0);
  const [indeterminate, setIndeterminate] = React.useState(true);

  useEffect(() => {
    let interval: ReturnType<typeof setInterval>;
    const timer = setTimeout(() => {
      setIndeterminate(false);
      interval = setInterval(() => {
        setProgress((prevProgress) => {
          if (prevProgress >= 1) {
            return 0;
          }
          return Math.min(1, prevProgress + Math.random() / 5);
        });
      }, 500);
    }, 1500);
    return () => {
      clearTimeout(timer);
      clearInterval(interval);
    };
  }, []);

  return (
    <View>
      <Text style={styles.welcome}>Progress Example</Text>
      <Progress.Bar
        style={styles.progress}
        progress={progress}
        indeterminate={indeterminate}
      />
      <View style={styles.circles}>
        <Progress.Circle
          style={styles.progress}
          progress={progress}
          indeterminate={indeterminate}
        />
        <Progress.Pie
          style={styles.progress}
          progress={progress}
          indeterminate={indeterminate}
        />
        <Progress.Circle
          style={styles.progress}
          progress={progress}
          indeterminate={indeterminate}
          direction="counter-clockwise"
        />
      </View>
      <View style={styles.circles}>
        <Progress.CircleSnail style={styles.progress} />
        <Progress.CircleSnail
          style={styles.progress}
          color={["#F44336", "#2196F3", "#009688"]}
        />
      </View>
    </View>
  );
};
export default ProgressExample;

const styles = StyleSheet.create({
  welcome: {
    fontSize: 20,
    textAlign: "center",
    margin: 10,
  },
  bar: {
    flexDirection: "row",
    justifyContent: "center",
  },
  circles: {
    flexDirection: "row",
    justifyContent: "center",
  },
  progress: {
    margin: 10,
  },
});
```

## Interface Description

> [!TIP] The "Platform" column indicates the platforms supported by the property in the original third-party library.
> [!TIP] The "HarmonyOS Support" column is "yes" to indicate that the HarmonyOS platform supports the property; "no" indicates that it is not supported; "partially" indicates partial support. The usage method is consistent across platforms, and the effect is consistent with the iOS or Android effect.

### 1. Properties applicable to Bar, Circle, and Pie progress components:

| Name     | Type   |  Required | Platform | HarmonyOS Platform Support | Description  |
|--------|---------|-------|--------|-----|-----------------|
| animated                       |  boolean | No       | All      | Yes               | Whether to add animation to "progress".                            |
| indeterminate                  |  boolean | No       | All      | Yes               | If set to true, the indicator will rotate and "progress" will be ignored. |
| indeterminateAnimationDuration |  number  | No       | All      | Yes               | When indeterminate is set, set the animation duration in milliseconds.          |
| progress                       |  number  | No       | All      | Yes               | The progress displayed by the indicator. A number between 0 and 1.  |
| color                          |  string  | No       | All      | Yes               | The fill color of the indicator.                                                |
| unfilledColor                  |  string  | No       | All      | Yes               | The color of the remaining progress.                                            |
| borderWidth                    |  number  | No       | All      | Yes               | The width of the outer border, set to "0" to remove.                                |
| borderColor                    |  string  | No       | All      | Yes               | The color of the outer border.                                                     |

### 2. `Progress.Bar`:

| Name     | Type   |  Required | Platform | HarmonyOS Platform Support | Description  |
|--------|---------|-------|--------|-----|-----------------|
| width           |  number \| null                  | No       | All      | Yes               | The full width of the progress bar, set to 'null' to use automatic stretching size. |
| height          |  number                          | No       | All      | Yes               | The height of the progress bar.                                                 |
| borderRadius    |  number                          | No       | All      | Yes               | Border radius, set to '0' to disable.                                   |
| useNativeDriver |  boolean                         | No       | All      | Yes               | Animation uses native driver.                                       |
| animationConfig |  function                        | No       | All      | Yes               | Configuration passed to the 'Animated' function.                            |
| animationType   |  'decay' \| 'timing' \| 'spring' | No       | All      | Yes               | Animation type: `decay`, `timing`, `spring`.   |

### 3. `Progress.Circle`:

| Name     | Type   |  Required | Platform | HarmonyOS Platform Support | Description  |
|--------|---------|-------|--------|-----|-----------------|
| size             |  number                             | No       | All      | Yes               | Diameter of the circle.|
| endAngle         |  number                             | No       | All      | Yes               | Determines the endAngle of the circle. A number between 0 and 1. The final angle will be the number multiplied by 2π|
| thickness        |  number                             | No       | All      | Yes               | Thickness of the inner circle.|
| showsText        |  boolean                            | No       | All      | Yes               | Whether to display the text representation of the current progress.           |
| formatText       |  function                           | No       | All      | Yes               | A function that returns a string representing the text to be displayed.     |
| textStyle        |  TextStyle                          | No       | All      | Yes               | The style of the progress text, defaulting to the same `color`, `fontSize` as the circle, with `size` prop proportional.|
| allowFontScaling |  boolean                            | No       | All      | Yes               | Whether to follow the device font scale setting. |
| direction        |  'clockwise' \| 'counter-clockwise' | No       | All      | Yes               | The direction of the circle, clockwise or counter-clockwise.                 |
| strokeCap        |  'butt' \| 'square' \| 'round'      | No       | All      | Yes               | The stroke style of the circle as 'butt', 'square' or 'round'.|
| fill             |  string                             | No       | All      | Yes               | Fill color of the inner circle.|

### 4. `Progress.Pie`:

| Name     | Type   |  Required | Platform | HarmonyOS Platform Support | Description  |
|--------|---------|-------|--------|-----|-----------------|
| size | number | No       | All      | Yes               | Diameter of the pie chart. |

### 5. `Progress.CircleSnail`:

| Name     | Type   |  Required | Platform | HarmonyOS Platform Support | Description  |
|--------|---------|-------|--------|-----|-----------------|
| animating        | boolean                            | No       | All      | Yes               | Whether there is a circular animation                                                           |
| hidesWhenStopped | boolean                            | No       | All      | Yes               | Whether to remove the circle when the animation ends.                                     |
| size             | number                             | No       | All      | Yes               | Diameter of the circle.                                                                 |
| color            | string \| string[]                 | No       | All      | Yes               | Color of the circle, using a set of colors for a rainbow effect.                           |
| thickness        | number                             | No       | All      | Yes               | Thickness of the circle.                                                                 |
| duration         | number                             | No       | All      | Yes               | Animation duration.                                                                   |
| spinDuration     | number                             | No       | All      | Yes               | Duration of the spin (track) animation.                                                    |
| strokeCap        | 'butt' \| 'square' \| 'round'      | No       | All      | Yes               | The stroke style of the circle as 'butt', 'square' or 'round'.                            |
| direction        | 'clockwise' \| 'counter-clockwise' | No       | All      | Yes               | The direction of circle rotation, "clockwise" or "counter-clockwise" (default). |

## Known Issues

- [x] Resolved: 1. In Progress.Circle, the fill property shows black by default on HarmonyOS, which is inconsistent with the default no-color display. The issue was located in the SVG attribute configuration. Currently, the default fill attribute in Circle.js is modified to work around this issue. After the SVG fix [issue#6](https://github.com/react-native-oh-library/react-native-svg/issues/6), the modified code will be removed.
- [x] Resolved: 2. In Progress.Circle, the properties color, unfilledColor, borderWidth, and borderColor show normal color display in static configuration, but when dynamically changed using Button, the inner circle shows black and inconsistent with the default color. The issue was located in the SVG attribute configuration. Currently, the default fill attribute in Circle.js is modified to work around this issue. After the SVG fix [issue#7](https://github.com/react-native-oh-library/react-native-svg/issues/7), the modified code will be removed.
- [x] Resolved: 3. In Progress.Pie, the properties color, borderWidth, and borderColor show normal color display in static configuration, but when dynamically changed using Button, the inner circle shows black and inconsistent with the default color. The issue was located in the SVG attribute. The value passed to SVG by pie is normal, but the SVG processing logic has issues. Modify SVG to fix this issue [issue#8](https://github.com/react-native-oh-library/react-native-svg/issues/8).

## Other
  
## Directory Structure
````
/rntpc_react-native-progress  # Project root directory
├── example  # Example code directory 
├── Shapes  # Component functional implementation code
│    └─ Arc.js  
│    └─ Circle.js  
│    └─ Sector.js  
├── index.js  # Entry file
├── Bar.js  # Bar progress component
├── Circle.js  # Circle progress component
├── CircleSnail.js  # Circle snail progress component
├── Pie.js  # Pie progress component
├── README.md  # Chinese installation and usage method
├── README_en.md  # English installation and usage method
├── package.json  # Package configuration             
````
  
## Contributing Code

If you encounter any problems during use, you can submit an [Issue](https://gitcode.com/openharmony-sig/rntpc_react-native-progress/issues), and we also welcome you to submit a [PR](https://gitcode.com/openharmony-sig/rntpc_react-native-progress/pulls) .
  
## Open Source License

This project is based on [The MIT License (MIT)](https://github.com/oblador/react-native-progress/blob/master/LICENSE), please feel free to enjoy and participate in open source.