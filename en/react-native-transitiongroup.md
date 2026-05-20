> Template version: v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-transitiongroup</code> </h1>
</p>

This project is based on [react-native-transitiongroup@1.2.0](https://github.com/madsleejensen/react-native-transitiongroup).

This third-party library has been migrated to Gitcode and is now available for direct download from npm, the new package name is: `@react-native-ohos/react-native-transitiongroup`, The version correspondence details are as follows:

| Name | Version | Release Information | Supported RN Version | Supported Autolink | Compile API Version | Community Baseline Version | npm Address     |
| --------------| -------------- | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-transitiongroup | ~ 1.3.0    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-transitiongroup/releases) | `0.77.*/0.82.*` | No | API12+ | 1.2.0 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-transitiongroup) |  
| @react-native-oh-tpl/react-native-transitiongroup | ~ 1.2.0-0.0.1    | [GitHub Releases](https://github.com/react-native-oh-library/react-native-transitiongroup/releases) | 0.72.* | No | API12+ | 1.2.0 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-transitiongroup) | 

## 1. Installation and Usage

Go to the project directory and execute the following instruction:

<!-- tabs:start -->

#### **npm**

```bash
# 0.72
npm install @react-native-oh-tpl/react-native-transitiongroup

# 0.77/0.82
npm install @react-native-ohos/react-native-transitiongroup
```

#### **yarn**

```bash
# 0.72
yarn add @react-native-oh-tpl/react-native-transitiongroup

# 0.77/0.82
yarn add @react-native-ohos/react-native-transitiongroup
```

<!-- tabs:end -->

The following code shows the basic use scenario of the repository:

> [!WARNING] The name of the imported repository remains unchanged.

```js
import React, { useState } from "react";
import { StyleSheet, Text, View, TouchableOpacity, Easing } from "react-native";
import TransitionGroup, {
  FadeInOutTransition,
} from "react-native-transitiongroup";

export function TransitiongroupExample() {
  const [showText, setShowText] = useState(false);

  const handleToggle = () => {
    setShowText(!showText);
  };

  return (
    <View style={styles.container}>
      <View style={styles.relativeContainer}>
        <TouchableOpacity onPress={handleToggle} style={styles.button}>
          <Text style={styles.buttonText}>{showText ? "Hide" : "Show"}</Text>
        </TouchableOpacity>

        <TransitionGroup style={styles.absoluteContainer}>
          {showText && (
            <FadeInOutTransition>
              <Text style={styles.text}>Hello, Transition Group!!</Text>
            </FadeInOutTransition>
          )}
        </TransitionGroup>

        <TransitionGroup style={styles.absoluteContainerTwo}>
          {showText && (
            <FadeInOutTransition inDuration={3000}>
              <Text style={styles.text}>I'm Later</Text>
            </FadeInOutTransition>
          )}
        </TransitionGroup>

        <TransitionGroup style={styles.absoluteContainerThree}>
          {showText && (
            <FadeInOutTransition
              inDuration={1000}
              outDuration={500}
              easing={Easing.ease} 
              inDelay={200}
              outDelay={0}
              pointerEvents="box-only"
              style={{ backgroundColor: "pink" }}
            >
              <Text style={styles.text}>I'm Pink</Text>
            </FadeInOutTransition>
          )}
        </TransitionGroup>
      </View>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: "center",
    alignItems: "center",
  },
  relativeContainer: {
    position: "relative",
  },
  button: {
    backgroundColor: "#3f51b5",
    padding: 10,
    borderRadius: 5,
    marginBottom: 20,
  },
  buttonText: {
    color: "#fff",
    fontWeight: "bold",
    fontSize: 16,
  },
  absoluteContainer: {
    position: "absolute",
    bottom: -50,
    left: -100,
  },
  absoluteContainerTwo: {
    position: "absolute",
    bottom: -150,
    left: -100,
  },
  absoluteContainerThree: {
    position: "absolute",
    bottom: -250,
    left: -100,
  },
  text: {
    fontSize: 24,
    fontWeight: "bold",
  },
});
```

## 2. Constraints

### 2.1 Compatibility

This document is verified based on the following versions:

1. RNOH：0.72.33; SDK：OpenHarmony 5.0.0.71(API Version 12 Release); IDE：DevEco Studio 5.0.3.900; ROM：NEXT.0.0.71;
2. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio  6.0.0.868; ROM: 6.0.0.112;
3. RNOH: 0.82.7; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio  6.0.0.868; ROM: 6.0.0.112;

## 3. Properties

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

| Name          | Description                                                                         | Type     | Required | Platform | HarmonyOS Support |
| ------------- | ----------------------------------------------------------------------------------- | -------- | -------- | -------- | ----------------- |
| easing        | Easing function for animations.                                                     | function | no       | All      | yes               |
| inDelay       | Delay before starting the animation when the component loads (milliseconds).        | number   | no       | All      | yes               |
| inDuration    | Duration of the animation when the component loads (milliseconds).                  | number   | no       | All      | yes               |
| outDelay      | Delay before starting the animation when the component is destroyed (milliseconds). | number   | no       | All      | yes               |
| outDuration   | Duration of the animation when the component is destroyed (milliseconds).	          | number   | no       | All      | yes               |
| pointerEvents | Controls whether the view can be the target of touch events.                        | string   | no       | All      | yes               |
| style         | Styles for the component.                                                           | style    | no       | All      | yes               |

## 4. Known Issues

- [ ] The **refs** method used in the original library is replaced by the **react.createRef**  method: [issue#1](https://github.com/react-native-oh-library/react-native-transitiongroup/issues/1)
- [ ] The **ViewPropTypes** method used in the original library is replaced by the **PropTypes**  method: [issue#2](https://github.com/react-native-oh-library/react-native-transitiongroup/issues/2)

## 5. Others

## 6. License

This project is licensed under [MIT License](https://github.com/react-native-oh-library/react-native-transitiongroup/blob/sig/LICENSE).