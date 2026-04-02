> Template version: v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-progress</code> </h1>
</p>
<p align="center">
    <a href="https://github.com/oblador/react-native-progress">
        <img src="https://img.shields.io/badge/platforms-android%20|%20ios%20|%20harmony%20-lightgrey.svg" alt="Supported platforms" />
    </a>
    <a href="https://github.com/react-native-oh-library/react-native-progress/blob/sig/LICENSE">
        <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License" />
    </a>
</p>

This project is based on [react-native-progress](https://github.com/oblador/react-native-progress).

This third-party library has been migrated to Gitcode and is now available for direct download from npm, the new package name is: `@react-native-ohos/react-native-progress`, The version correspondence details are as follows:

|Name| Version | Release Information | Supported RN Version |Supported Autolink|Compile API Version|Community Baseline Version|npm Address|
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-progress | ~5.1.0 | [@react-native-ohos/react-native-progress Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-progress/releases) | 0.77/0.82 | No | API12+ | v5.0.1 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-progress) |
| @react-native-oh-tpl/react-native-progress | ~5.0.1 | [@react-native-oh-tpl/react-native-progress Releases](https://github.com/react-native-oh-library/react-native-progress/releases) | 0.72 | No | API12+ | v5.0.1 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-progress) |


## 1. Installation and Usage

Please go to the Releases release address of the third-party library to view the supporting version information: [@react-native-ohos/react-native-progress Releases](https://github.com/react-native-oh-library/react-native-progress/releases). 


Go to the project directory and execute the following instruction:



<!-- tabs:start -->

#### **npm**

```bash
# V0.72
npm install @react-native-oh-tpl/react-native-progress

# V0.77/0.82
npm install @react-native-ohos/react-native-progress
```

#### **yarn**

```bash
# V0.72
yarn install @react-native-oh-tpl/react-native-progress

# V0.77/0.82
yarn install @react-native-ohos/react-native-progress
```

<!-- tabs:end -->

The following code shows the basic use scenario of the repository:

> [!WARNING] The name of the imported repository remains unchanged.

```tsx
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

## 2. Link

The HarmonyOS implementation of this library depends on the native code from @react-native-oh-tpl/react-native-svg. If this library is included into your HarmonyOS application, there is no need to include it again; you can skip the steps in this section and use it directly. If it is not included, follow the guide provided in @react-native-oh-tpl/react-native-svg to add it to your project.

[react-native-svg-capi](/react-native-svg-capi.md)

## 3. Constraints

### 3.1 Compatibility

To use this repository, you need to use the correct React-Native and RNOH versions. In addition, you need to use DevEco Studio and the ROM on your phone.

Please go to the Releases release address of the third-party library to view the supporting version information: [@react-native-ohos/react-native-progress Releases](https://github.com/react-native-oh-library/react-native-progress/releases). 

1. RNOH: 0.72.27; SDK: HarmonyOS-Next-DB1 5.0.0.29(SP1); IDE: DevEco Studio 5.0.3.403; ROM: 3.0.0.25;
2. RNOH: 0.77.1;SDK:HarmonyOS  5.1.1.208 (API Version 19 Release) ;IDE:DevEco Studio:5.1.1.830; ROM: HarmonyOS 6.0.0.112 SP12;
3. RNOH: 0.82.7 ; SDK: HarmonyOS 6.0.2 Release SDK; IDE: DevEco Studio 6.0.2.642; ROM: 6.0.0.328;

## 4. Properties

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

详情见[react-native-progress](https://github.com/oblador/react-native-progress?tab=readme-ov-file#properties-for-all-progress-components)

### 4.1 Properties for all progress components:

| Name                           | Description                                                                  | Type    | Required | Platform | HarmonyOS Support |
| ------------------------------ | ---------------------------------------------------------------------------- | ------- | -------- | -------- | ----------------- |
| animated                       | Whether or not to animate changes to `progress`.                             | boolean | No       | All      | Yes               |
| indeterminate                  | If set to true, the indicator will spin and `progress` prop will be ignored. | boolean | No       | All      | Yes               |
| indeterminateAnimationDuration | Sets animation duration in milliseconds when indeterminate is set.           | number  | No       | All      | Yes               |
| progress                       | Progress of whatever the indicator is indicating. A number between 0 and 1.  | number  | No       | All      | Yes               |
| color                          | Fill color of the indicator.                                                 | string  | No       | All      | Yes               |
| unfilledColor                  | Color of the remaining progress.                                             | string  | No       | All      | Yes               |
| borderWidth                    | Width of outer border, set to `0` to remove.                                 | number  | No       | All      | Yes               |
| borderColor                    | Color of outer border.                                                       | string  | No       | All      | Yes               |

### 4.2 `Progress.Bar`:

All of the props under _Properties_ in addition to the following:

| Name            | Description                                                                    | Type                            | Required | Platform | HarmonyOS Support |
| --------------- | ------------------------------------------------------------------------------ | ------------------------------- | -------- | -------- | ----------------- |
| width           | Full width of the progress bar, set to `null` to use automatic flexbox sizing. | number \| null                  | No       | All      | Yes               |
| height          | Height of the progress bar.                                                    | number                          | No       | All      | Yes               |
| borderRadius    | Rounding of corners, set to `0` to disable.                                    | number                          | No       | All      | Yes               |
| useNativeDriver | Use native driver for the animations.                                          | boolean                         | No       | All      | Yes               |
| animationConfig | Config that is passed into the `Animated` function.                            | function                        | No       | All      | Yes               |
| animationType   | Animation type to animate the progress, one of: `decay`, `timing`, `spring`.   | 'decay' \| 'timing' \| 'spring' | No       | All      | Yes               |

### 4.3 `Progress.Circle`:

All of the props under _Properties_ in addition to the following:

| Name             | Description                                                                                                                  | Type                               | Required | Platform | HarmonyOS Support |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------------- | ---------------------------------- | -------- | -------- | ----------------- |
| size             | Diameter of the circle.                                                                                                      | number                             | No       | All      | Yes               |
| endAngle         | Determines the endAngle of the circle. A number between `0` and `1`. The final endAngle would be the number multiplied by 2π | number                             | No       | All      | Yes               |
| thickness        | Thickness of the inner circle.                                                                                               | number                             | No       | All      | Yes               |
| showsText        | Whether or not to show a text representation of current progress.                                                            | boolean                            | No       | All      | Yes               |
| formatText       | A function returning a string to be displayed for the textual representation.                                                | function                           | No       | All      | Yes               |
| textStyle        | Styles for progress text, defaults to a same `color` as circle and `fontSize` proportional to `size` prop.                   | TextStyle                          | No       | All      | Yes               |
| allowFontScaling | Whether or not to respect device font scale setting.                                                                         | boolean                            | No       | All      | Yes               |
| direction        | Direction of the circle `clockwise` or `counter-clockwise`.                                                                  | 'clockwise' \| 'counter-clockwise' | No       | All      | Yes               |
| strokeCap        | Stroke Cap style for the circle `butt`, `square` or `round`.                                                                 | 'butt' \| 'square' \| 'round'      | No       | All      | Yes               |
| fill             | Fill color of the inner circle.                                                                                              | string                             | No       | All      | Yes               |

### 4.4 `Progress.Pie`:

All of the props under _Properties_ in addition to the following:

| Name | Description          | Type   | Required | Platform | HarmonyOS Support |
| ---- | -------------------- | ------ | -------- | -------- | ----------------- |
| size | Diameter of the pie. | number | No       | All      | Yes               |

### 4.5 `Progress.CircleSnail`:

| Name             | Description                                                                               | Type                               | Required | Platform | HarmonyOS Support |
| ---------------- | ----------------------------------------------------------------------------------------- | ---------------------------------- | -------- | -------- | ----------------- |
| animating        | If the circle should animate.                                                             | boolean                            | No       | All      | Yes               |
| hidesWhenStopped | If the circle should be removed when not animating.                                       | boolean                            | No       | All      | Yes               |
| size             | Diameter of the circle.                                                                   | number                             | No       | All      | Yes               |
| color            | Color of the circle, use an array of colors for rainbow effect.                           | string \| string[]                 | No       | All      | Yes               |
| thickness        | Thickness of the circle.                                                                  | number                             | No       | All      | Yes               |
| duration         | Duration of animation.                                                                    | number                             | No       | All      | Yes               |
| spinDuration     | Duration of spin (orbit) animation.                                                       | number                             | No       | All      | Yes               |
| strokeCap        | Stroke Cap style for the circle `butt`, `square` or `round`.                              | 'butt' \| 'square' \| 'round'      | No       | All      | Yes               |
| direction        | Direction in which the circle spins, either "clockwise" or "counter-clockwise" (default). | 'clockwise' \| 'counter-clockwise' | No       | All      | Yes               |

## 5. Known Issues

- [x] Resolved: 1. The property **fill** in **Progress.Circle** is displayed in black by default on HarmonyOS, which is different from the default colorless mode. The cause is that the property configuration of the SVG is incorrect. Currently, the default **fill** property in **Circle.js** is modified to avoid this issue. After this issue, i.e., [issue#6](https://github.com/react-native-oh-library/react-native-svg/issues/6), is resolved in the SVG, the modified code will be removed.

- [x] Resolved: 2. The color of the circle in property **color**, **unfilledColor**, **borderWith**, and **borderColor** of **Progress.Circle** is displayed properly during static configuration. When the **Button** control is used to dynamically change the color, the color of the circle in the middle is displayed in black, which is different from the default color. The cause is that the SVG property configuration is incorrect. Currently, the default **fill** property in **Circle.js** is modified to avoid this issue. After this issue, i.e., [issue#7](https://github.com/react-native-oh-library/react-native-svg/issues/7), is resolved in the SVG, the modified code will be removed.

- [x] Resolved: 3. The color of the inner circle in property **color**, **borderWith**, and **borderColor** of **Progress.pie** is displayed properly during static configuration. When the **Button** control is used to dynamically change the color, the color of the inner circle in the middle is displayed in black, which is different from the default color. The cause is that the SVG property is incorrect. The value transferred by **pie** to the SVG is normal. However, the SVG processing logic is incorrect. The SVG is modified to rectify the issue, i.e., [issue#8](https://github.com/react-native-oh-library/react-native-svg/issues/8).

## 6. Others

## 7. License

This project is licensed under [MIT License](https://github.com/oblador/react-native-progress/blob/master/LICENSE).

