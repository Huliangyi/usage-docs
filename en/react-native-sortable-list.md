> Template v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-sortable-list</code> </h1>
</p>
This project is based on [react-native-sortable-list](https://github.com/gitim/react-native-sortable-list).

> [!TIP] [GitHub address](https://github.com/react-native-oh-library/react-native-sortable-list)

Check the release notes of the third-party library to pick the matching version:

| Third-party Library Name | Third-party Library Version | Release Information | Supported RN Version | Autolink | API Version | Community Baseline Version | npm Address              |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-sortable-list | ~ 0.1.0    | [Gitcode](https://gitcode.com/openharmony-sig/rntpc_react-native-sortable-list/releases) | 0.77/0.82 | No | API12+ | 0.0.25 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-sortable-list) | 
| @react-native-ohos/react-native-sortable-list | ~ 0.0.26    | [Gitcode](https://gitcode.com/openharmony-sig/rntpc_react-native-sortable-list/releases) | 0.72 | No | API12+ | 0.0.25 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-sortable-list) |
| @react-native-oh-tpl/react-native-sortable-list | ~ 0.0.25-0.0.1    | [Github Releases(deprecated)](https://github.com/react-native-oh-library/react-native-sortable-list/releases) | 0.72 | No | API12+ |0.0.25 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-sortable-list) | 

## 1. Installation and Usage

Go to the project directory and run:

<!-- tabs:start -->

#### **npm**

```bash
#v0.72
npm install @react-native-ohos/react-native-sortable-list
#v0.77
npm install @react-native-ohos/react-native-sortable-list
```

#### **yarn**

```bash
#v0.72
yarn add @react-native-ohos/react-native-sortable-list
#v0.77
yarn add @react-native-ohos/react-native-sortable-list
```

<!-- tabs:end -->

The following code shows the basic use scenario of the repository:

> [!WARNING] The name of the imported repository remains unchanged.

```jsx
/**
 * Sample React Native App
 * https://github.com/facebook/react-native
 *
 * @format
 */

import React, {
  useCallback,
  useEffect,
  useMemo,
  useRef,
  useState,
} from "react";
import {
  Animated,
  Easing,
  StyleSheet,
  Text,
  Image,
  View,
  Dimensions,
  Platform,
  ScrollView,
  TextInput,
  Button,
} from "react-native";
import SortableList from "react-native-sortable-list";

const window = Dimensions.get("window");

const data = {
  0: {
    text: "Chloe （0）",
  },
  1: {
    text: "Jasper （1）",
  },
  2: {
    text: "Pepper （2）",
  },
  3: {
    text: "Oscar （3）",
  },
};

export default function SortDemo() {
  const renderRow = useCallback(({ data, active }) => {
    return <Row data={data} active={active} />;
  }, []);
  return (
    <View style={{ height: 600 }}>
      <SortableList style={styles.list} data={data} renderRow={renderRow} />
    </View>
  );
}

function Row(props) {
  const { active, data } = props;

  const activeAnim = useRef(new Animated.Value(0));
  const style = useMemo(
    () => ({
      ...Platform.select({
        ios: {
          transform: [
            {
              scale: activeAnim.current.interpolate({
                inputRange: [0, 1],
                outputRange: [1, 1.07],
              }),
            },
          ],
          shadowRadius: activeAnim.current.interpolate({
            inputRange: [0, 1],
            outputRange: [2, 10],
          }),
        },

        android: {
          transform: [
            {
              scale: activeAnim.current.interpolate({
                inputRange: [0, 1],
                outputRange: [1, 1.07],
              }),
            },
          ],
          elevation: activeAnim.current.interpolate({
            inputRange: [0, 1],
            outputRange: [2, 6],
          }),
        },
        harmony: {
          transform: [
            {
              scale: activeAnim.current.interpolate({
                inputRange: [0, 1],
                outputRange: [1, 1.07],
              }),
            },
          ],
          elevation: activeAnim.current.interpolate({
            inputRange: [0, 1],
            outputRange: [2, 6],
          }),
        },
      }),
    }),
    []
  );
  useEffect(() => {
    Animated.timing(activeAnim.current, {
      duration: 300,
      easing: Easing.bounce,
      toValue: Number(active),
      useNativeDriver: true,
    }).start();
  }, [active]);

  return (
    <Animated.View style={[styles.row, style]}>
      <Text style={styles.text}>{data.text}</Text>
    </Animated.View>
  );
}

const styles = StyleSheet.create({
  list: {
    flex: 1,
    backgroundColor: "#AAE",
  },
  contentContainer: {
    width: window.width - 100,
    ...Platform.select({
      ios: {
        paddingHorizontal: 30,
      },
      android: {
        paddingHorizontal: 0,
      },
      harmony: {
        paddingHorizontal: 0,
      },
    }),
  },
  row: {
    flexDirection: "row",
    alignItems: "center",
    backgroundColor: "#fff",
    padding: 16,
    height: 80,
    flex: 1,
    marginTop: 10,
    ...Platform.select({
      ios: {
        width: window.width - 60 * 2,
        shadowColor: "rgba(0,0,0,0.2)",
        shadowOpacity: 1,
        shadowOffset: { height: 2, width: 2 },
        shadowRadius: 2,
      },
      android: {
        width: window.width - 60 * 2,
        elevation: 0,
        marginHorizontal: 30,
      },
      harmony: {
        width: window.width - 60 * 2,
        elevation: 0,
        marginHorizontal: 30,
        shadowColor: "rgba(0,0,0,0.2)",
        shadowOpacity: 1,
        shadowOffset: { height: 2, width: 2 },
        shadowRadius: 2,
      },
    }),
  },
  text: {
    fontSize: 18,
    color: "#222222",
  },
});
```

## 2. Constraints

### 2.1 Compatibility

To use this repository, you need to use the correct React-Native and RNOH versions. In addition, you need to use DevEco Studio and the ROM on your phone.

This repository has been verified with the following configurations:

1. RNOH: 0.72.38; SDK: HarmonyOS-5.0.0(API12); DevEco Studio  6.0.0.868; ROM: 5.0.0.107;
2. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio  6.0.0.868; ROM: 6.0.0.112;
3. RNOH: 0.82.22; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.878; ROM: 6.0.0.130;

## 3. Properties

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

| Name                           | Description                                                                                                                                                                    | **Type**      | Required | Platform | HarmonyOS Support |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------- | -------- | -------- | ----------------- |
| data                           | data source                                                                                                                                                                    | Object        | yes      | All      | Yes               |
| order                          | an array of keys from data, the order of keys from the array will be used to initial rows order                                                                                | Array         | no       | All      | Yes               |
| style                          | View style                                                                                                                                                                     | Object, Array | no       | All      | Yes               |
| contentContainerStyle          | these styles will be applied to the inner scroll view content container                                                                                                        | Object, Array | no       | All      | Yes               |
| innerContainerStyle            | these styles will be applied to the inner scroll view content container, excluding the header and footer                                                                       | Object, Array | no       | All      | Yes               |
| horizontal                     | when true, the SortableList's children are arranged horizontally in a row instead of vertically in a column. The default value is false.                                       | boolean       | no       | All      | Yes               |
| showsVerticalScrollIndicator   | when false, the vertical scroll indicator will not be visible. The default value is true.                                                                                      | boolean       | no       | All      | Yes               |
| showsHorizontalScrollIndicator | when false, the horizontal scroll indicator will not be visible. The default value is true.                                                                                    | boolean       | no       | All      | Yes               |
| sortingEnabled                 | when false, rows are not sortable. The default value is true.                                                                                                                  | boolean       | no       | All      | Yes               |
| scrollEnabled                  | when false, the content does not scrollable. The default value is true.                                                                                                        | boolean       | no       | All      | Yes               |
| keyboardShouldPersistTaps      | Determines when the keyboard should stay visible after a tap. Default 'never'.                                                                                                 | string        | no       | All      | Yes               |
| manuallyActivateRows           | whether you intend to use the toggleRowActive method to activate a row or use the out of box solution.                                                                         | bool          | no       | All      | Yes               |
| autoscrollAreaSize             | determines the height for vertical list and the width for horizontal list of the area at the begining and the end of the list that will trigger autoscrolling. Defaults to 60. | number        | no       | All      | Yes               |
| rowActivationTime              | determines time delay in ms before pressed row becomes active. Defaults to 200 ms.                                                                                             | number        | no       | All      | Yes               |
| refreshControl                 | A RefreshControl that works the same way as a ScrollView's refreshControl.                                                                                                     | element       | no       | All      | Yes               |
| renderRow                      | Takes a row key, row index, data entry from the data source and its statuses disabled, active and should return a renderable component to be rendered as the row.              | function      | yes      | All      | Yes               |
| renderHeader                   | Renders returned component at the top of the list.                                                                                                                             | function      | no       | All      | Yes               |
| renderFooter                   | Renders returned component at the bottom of the list.                                                                                                                          | function      | no       | All      | Yes               |
| onChangeOrder                  | Called when rows were reordered, takes an array of rows keys of the next rows order.                                                                                           | bool          | no       | All      | Yes               |
| onActivateRow                  | Called when a row was activated (user long tapped).                                                                                                                            | function      | no       | All      | Yes               |
| onReleaseRow                   | Called when the active row was released. Returns the key and the new list order.                                                                                               | function      | no       | All      | Yes               |
| onPressRow                     | Called when a row was pressed.                                                                                                                                                 | function      | no       | All      | Yes               |

## 4. Static Methods

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

| Name           | Description                                                                 | **Type**       | Required | Platform | HarmonyOS Support |
| -------------- | --------------------------------------------------------------------------- | -------------- | -------- | -------- | ----------------- |
| scrollBy       | scrolls by a given y offset, either immediately or with a smooth animation. | dy?, animated? | no       | All      | Yes               |
| scrollTo       | scrolls to a given y offset, either immediately or with a smooth animation. | y?, animated?  | no       | All      | Yes               |
| scrollToRowKey | scrolls to a given row key, either immediately or with a smooth animation.  | key, animated? | no       | All      | Yes               |

## 5. Known Issues

## 6. Others

## 7. License

This project is licensed under [MIT License](https://github.com/react-native-oh-library/react-native-sortable-list/blob/sig/LICENSE).
