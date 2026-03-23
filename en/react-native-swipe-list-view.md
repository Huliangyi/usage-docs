> Template version: v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-swipe-list-view</code> </h1>
</p>

This project is based on [react-native-swipe-list-view](https://github.com/jemise111/react-native-swipe-list-view).

The version correspondence details are as follows：

| Name | Version       | Release Information | Supported RN Version | Supported Autolink | Compile API Version | Community Baseline Version | npm Address     |
| ------------ |---------------| ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-swipe-list-view | ~ 3.3.0       | [Github Releases](https://github.com/react-native-oh-library/react-native-swipe-list-view/releases) | 0.77/0.82 | No | API12+ | 3.2.9 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-swipe-list-view) | 
| @react-native-oh-tpl/react-native-swipe-list-view | ~ 3.2.9-0.0.2 | [Github Releases](https://github.com/react-native-oh-library/react-native-swipe-list-view/releases) | 0.72 | No | API12+ | 3.2.9 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-swipe-list-view) | 

## 1. Installation and Usage

Go to the project directory and execute the following instruction:



<!-- tabs:start -->

#### npm

```bash
# 0.72
npm install @react-native-oh-tpl/react-native-swipe-list-view

# 0.77/0.82
npm install @react-native-ohos/react-native-swipe-list-view
```

#### yarn

```bash
# 0.72
yarn add @react-native-oh-tpl/react-native-swipe-list-view

# 0.77/0.82 
yarn add @react-native-ohos/react-native-swipe-list-view
```

<!-- tabs:end -->

The following code shows the basic use scenario of the repository:

> [!WARNING] The name of the imported repository remains unchanged.

```tsx

import { SwipeListView } from 'react-native-swipe-list-view';

//... note: your data array objects MUST contain a key property
//          or you must pass a keyExtractor to the SwipeListView to ensure proper functionality
//          see: https://reactnative.dev/docs/flatlist#keyextractor

  this.state.listViewData = Array(20)
    .fill("")
    .map((_, i) => ({ key: `${i}`, text: `item #${i}` }));

//...
render() {
    return (
        <SwipeListView
            data={this.state.listViewData}
            renderItem={ (data, rowMap) => (
                <View style={styles.rowFront}>
                    <Text>I am {data.item.text} in a SwipeListView</Text>
                </View>
            )}
            renderHiddenItem={ (data, rowMap) => (
                <View style={styles.rowBack}>
                    <Text>Left</Text>
                    <Text>Right</Text>
                </View>
            )}
            leftOpenValue={75}
            rightOpenValue={-75}
        />
    )
}
```

Complete usage example:

```jsx
import React, { useState } from "react";
import {
  StyleSheet,
  Text,
  TouchableOpacity,
  TouchableHighlight,
  View,
} from "react-native";

import { SwipeListView } from "react-native-swipe-list-view";

export default function Basic() {
  const [listData, setListData] = useState(
    Array(20)
      .fill("")
      .map((_, i) => ({ key: `${i}`, text: `item #${i}` })),
  );

  const closeRow = (rowMap, rowKey) => {
    if (rowMap[rowKey]) {
      rowMap[rowKey].closeRow();
    }
  };

  const deleteRow = (rowMap, rowKey) => {
    closeRow(rowMap, rowKey);
    const newData = [...listData];
    const prevIndex = listData.findIndex((item) => item.key === rowKey);
    newData.splice(prevIndex, 1);
    setListData(newData);
  };

  const onRowDidOpen = (rowKey) => {
    console.log("This row opened", rowKey);
  };

  const renderItem = (data) => (
    <TouchableHighlight
      onPress={() => console.log("You touched me")}
      style={styles.rowFront}
      underlayColor={"#AAA"}
    >
      <View>
        <Text>I am {data.item.text} in a SwipeListView</Text>
      </View>
    </TouchableHighlight>
  );

  const renderHiddenItem = (data, rowMap) => (
    <View style={styles.rowBack}>
      <Text>Left</Text>
      <TouchableOpacity
        style={[styles.backRightBtn, styles.backRightBtnLeft]}
        onPress={() => closeRow(rowMap, data.item.key)}
      >
        <Text style={styles.backTextWhite}>Close</Text>
      </TouchableOpacity>
      <TouchableOpacity
        style={[styles.backRightBtn, styles.backRightBtnRight]}
        onPress={() => deleteRow(rowMap, data.item.key)}
      >
        <Text style={styles.backTextWhite}>Delete</Text>
      </TouchableOpacity>
    </View>
  );

  return (
    <View style={styles.container}>
      <SwipeListView
        data={listData}
        renderItem={renderItem}
        renderHiddenItem={renderHiddenItem}
        leftOpenValue={75}
        rightOpenValue={-150}
        previewRowKey={"0"}
        previewOpenValue={-40}
        previewOpenDelay={3000}
        onRowDidOpen={onRowDidOpen}
      />
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    backgroundColor: "white",
    flex: 1,
  },
  backTextWhite: {
    color: "#FFF",
  },
  rowFront: {
    alignItems: "center",
    backgroundColor: "#CCC",
    borderBottomColor: "black",
    borderBottomWidth: 1,
    justifyContent: "center",
    height: 50,
  },
  rowBack: {
    alignItems: "center",
    backgroundColor: "#DDD",
    flex: 1,
    flexDirection: "row",
    justifyContent: "space-between",
    paddingLeft: 15,
  },
  backRightBtn: {
    alignItems: "center",
    bottom: 0,
    justifyContent: "center",
    position: "absolute",
    top: 0,
    width: 75,
  },
  backRightBtnLeft: {
    backgroundColor: "blue",
    right: 75,
  },
  backRightBtnRight: {
    backgroundColor: "red",
    right: 0,
  },
});
```

## 2. Constraints

### 2.1. Compatibility

This document is verified based on the following versions:

1. RnoH: 0.72.96; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
2. RnoH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
3. RnoH: 0.82.1; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

## 3. Properties

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

**SwipeListView**

| Name                                 | Description                                                                                                                                                                                                                                                                                                                                                                                      | Type     | Required | Platform      | HarmonyOS Support |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------- | -------- | ------------- | ----------------- |
| data                                 | List of objects to be passed into the `renderItem` and `renderHiddenItem` functions. Each item must include a unique `key` property or `keyExtractor` must be implemented to ensure full functionality.                                                                                                                                                                                          | array    | yes      | Android iOS | yes               |
| useSectionList                       | Render list using React Native's `SectionList`                                                                                                                                                                                                                                                                                                                                                   | bool     | no       | Android iOS | yes               |
| renderItem                           | How to render a row in a FlatList. Should return a valid React Element.                                                                                                                                                                                                                                                                                                                          | func     | yes      | Android iOS | yes               |
| renderHiddenItem                     | How to render a hidden row in a FlatList (renders behind the row). Should return a valid React Element. This is required unless `renderItem` returns a `<SwipeRow>` (see [Per Row Behavior](https://github.com/jemise111/react-native-swipe-list-view/blob/master/docs/per-row-behavior.md)).                                                                                                    | func     | yes      | Android iOS | yes               |
| leftOpenValue                        | TranslateX value for opening the row to the left (positive number)                                                                                                                                                                                                                                                                                                                               | number   | no       | Android iOS | yes               |
| rightOpenValue                     | TranslateX value for opening the row to the right (negative number)                                                                                                                                                                                                                                                                                                                              | number | no       | Android iOS | yes               |
| leftActivationValue                | TranslateX value for firing onLeftActionStatusChange (positive number)                                                                                                                                                                                                                                                                                                                           | number | no       | Android iOS  | no                |
| rightActivationValue               | TranslateX value for firing onRightActionStatusChange (negative number)                                                                                                                                                                                                                                                                                                                          | number | no       | Android iOS | yes               |
| rightActionValue                   | TranslateX value for right action to which the row will be shifted after gesture release                                                                                                                                                                                                                                                                                                         | number | no       | Android iOS | yes               |
| initialLeftActionState             | Initial value for left action state (default is false)                                                                                                                                                                                                                                                                                                                                           | bool   | no       | Android iOS | yes               |
| initialRightActionState            | Initial value for right action state (default is false)                                                                                                                                                                                                                                                                                                                                          | bool   | no       | Android iOS | yes               |
| closeOnRowPress                    | Should open rows be closed when a row is pressed                                                                                                                                                                                                                                                                                                                                                 | bool   | no       | Android iOS | yes               |
| closeOnRowOpen                     | Should open rows be closed when another row is opened                                                                                                                                                                                                                                                                                                                                            | bool   | no       | Android iOS | yes               |
| closeOnRowBeginSwipe               | Should open rows be closed when a row begins to swipe open                                                                                                                                                                                                                                                                                                                                       | bool   | no       | Android iOS | yes               |
| closeOnScroll                      | Should open rows be closed when the listView begins scrolling                                                                                                                                                                                                                                                                                                                                    | bool   | no       | Android iOS | yes               |
| disableLeftSwipe                   | Disable ability to swipe the row left                                                                                                                                                                                                                                                                                                                                                            | bool   | no       | Android iOS | yes               |
| disableRightSwipe                  | Disable ability to swipe the row right                                                                                                                                                                                                                                                                                                                                                           | bool   | no       | Android iOS | yes               |
| stopLeftSwipe                      | TranslateX value for stop the row to the left (positive number). This number is the stop value corresponding to the leftOpenValue (while the row is swiping in the right direction)                                                                                                                                                                                                            | number | no       | Android iOS | yes               |
| stopRightSwipe                     | TranslateX value for stop the row to the right (negative number). This number is the stop value corresponding to the rightOpenValue (while the row is swiping in the left direction)                                                                                                                                                                                                           | number | no       | Android iOS | yes               |
| directionalDistanceChangeThreshold | Change the sensitivity of the row                                                                                                                                                                                                                                                                                                                                                                | number | no       | Android iOS | yes               |
| swipeToOpenPercent                 | What % of the left/right openValue does the user need to swipe past to trigger the row opening.                                                                                                                                                                                                                                                                                                  | number | no       | Android iOS | yes               |
| swipeToClosePercent                | What % of the left/right openValue does the user need to swipe past to trigger the row closing.                                                                                                                                                                                                                                                                                                  | number | no       | Android iOS | yes               |
| swipeToOpenVelocityContribution    | Describes how much the ending velocity of the gesture affects whether the swipe will result in the item being closed or open. A velocity factor of 0 (the default) means that the velocity will have no bearing on whether the swipe settles on a closed or open position and it'll just take into consideration the swipeToOpenPercent. Ideal values for this prop tend to be between 5 and 15. | number | no       | Android iOS | yes               |
| recalculateHiddenLayout            | Enable hidden row onLayout calculations to run always. By default, hidden row size calculations are only done on the first onLayout event for performance reasons. Passing true here will cause calculations to run on every onLayout event. You may want to do this if your rows' sizes can change. One case is a SwipeListView with rows of different heights and an options to delete rows.   | bool   | no       | Android iOS | yes               |
| swipeGestureBegan                  | Called when a swipe row is animating swipe                                                                                                                                                                                                                                                                                                                                                       | func   | no       | Android iOS | yes               |
| swipeGestureEnded                  | Called when user has ended their swipe gesture                                                                                                                                                                                                                                                                                                                                                   | func   | no       | Android iOS | yes               |
| onRowOpen                          | Called when a swipe row is animating open. This has a param of toValue which is the new X value the row (after it has opened). This can be used to calculate which direction the row has been swiped open.                                                                                                                                                                                       | func   | no       | Android iOS | yes               |
| onRowDidOpen                       | Called when a swipe row has animated open                                                                                                                                                                                                                                                                                                                                                        | func   | no       | Android iOS | yes               |
| onRowClose                         | Called when a swipe row is animating closed                                                                                                                                                                                                                                                                                                                                                      | func   | no       | Android iOS | yes               |
| onRowDidClose                      | Called when a swipe row has animated closed                                                                                                                                                                                                                                                                                                                                                      | func   | no       | Android iOS | yes               |
| onLeftActionStatusChange           | Called once when swipe value crosses the leftActivationValue                                                                                                                                                                                                                                                                                                                                     | func   | no       | Android iOS | yes               |
| onRightActionStatusChange          | Called once when swipe value crosses the rightActivationValue                                                                                                                                                                                                                                                                                                                                    | func   | no       | Android iOS | yes               |
| onLeftAction                       | Called when row shifted to leftActivationValue                                                                                                                                                                                                                                                                                                                                                   | func   | no       | Android iOS | yes               |
| onRightAction                      | Called when row shifted to rightActivationValue                                                                                                                                                                                                                                                                                                                                                  | func   | no       | Android iOS | yes               |
| onScrollEnabled                    | Called when scrolling has been enabled/disabled                                                                                                                                                                                                                                                                                                                                                  | func   | no       | Android iOS | yes               |
| swipeRowStyle                      | Styles for the parent wrapper View of the SwipeRow                                                                                                                                                                                                                                                                                                                                               | object | no       | Android iOS | yes               |
| listViewRef                        | Called when the ListView ref is set and passes a ref to the ListView. e.g. listViewRef={ ref => this._swipeListViewRef = ref }                                                                                                                                                                                                                                                                   | func   | no       | Android iOS | yes               |
| previewRowKey                      | Should the row with this key do a slide out preview to show that the list is swipeable                                                                                                                                                                                                                                                                                                           | string | no       | Android iOS | yes               |
| previewDuration                    | Duration of the slide out preview animation                                                                                                                                                                                                                                                                                                                                                      | number | no       | Android iOS | yes               |
| previewRepeat                      | Should the animation repeat                                                                                                                                                                                                                                                                                                                                                                      | bool   | no       | Android iOS | yes               |
| previewRepeatDelay                 | Delay between each preview repeat in milliseconds                                                                                                                                                                                                                                                                                                                                                | number | no       | Android iOS | yes               |
| previewOpenValue                   | TranslateX value for the slide out preview animation.                                                                                                                                                                                                                                                                                                                                            | number | no       | Android iOS | yes               |
| previewOpenDelay                   | Add some delay before opening the preview row. Can be useful when you have enter animation.                                                                                                                                                                                                                                                                                                      | number | no       | Android iOS | yes               |
| friction                           | Friction for the open / close animation. Controls "bounciness"/overshoot.                                                                                                                                                                                                                                                                                                                        | number | no       | Android iOS | yes               |
| tension                            | Tension for the open / close animation. Controls speed                                                                                                                                                                                                                                                                                                                                           | number | no       | Android iOS | yes               |
| restSpeedThreshold                 | RestSpeedThreshold for the open / close animation. Controls speed.                                                                                                                                                                                                                                                                                                                               | number | no       | Android iOS | yes               |
| restDisplacementThreshold          | RestDisplacementThreshold for the open / close animation. Controls speed.                                                                                                                                                                                                                                                                                                                        | number | no       | Android iOS | yes               |
| onSwipeValueChange                 | Callback invoked any time the translateX value of a row changes                                                                                                                                                                                                                                                                                                                                  | func   | no       | Android iOS | yes               |
| renderListView                     | To render a custom ListView component, if you don't want to use ReactNative one. Note: This will call renderRow, not renderItem                                                                                                                                                                                                                                                                  | func   | no       | Android iOS | yes               |
| shouldItemUpdate                   | Callback to determine whether component should update                                                                                                                                                                                                                                                                                                                                            | func   | no       | Android iOS | yes               |
| useNativeDriver                    | useNativeDriver: true for all animations                                                                                                                                                                                                                                                                                                                                                         | bool   | no       | Android iOS | yes               |
| onPreviewEnd                       | Callback that runs after row swipe preview is finished                                                                                                                                                                                                                                                                                                                                           | func   | no       | Android iOS | yes               |

**SwipeRow**

| Name                                 | Description                                                                                                                                                                                                                                                                                                                                                                                      | Type     | Required | Platform      | HarmonyOS Support |
|:------------------------------------:|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|:--------:|:--------:|:-------------:| ----------------- |
| closeOnRowPress                    | Should the row be closed when it is tapped                                                                                                                                                                                                                                                                                                                                                       | bool   | no       | Android iOS | yes               |
| directionalDistanceChangeThreshold | Change the sensitivity of the row                                                                                                                                                                                                                                                                                                                                                                | number | no       | Android iOS | yes               |
| friction                           | Friction for the open / close animation. Controls "bounciness"/overshoot. https://facebook.github.io/react-native/docs/animated#spring                                                                                                                                                                                                                                                           | number | no       | Android iOS | yes               |
| tension                            | Tension for the open / close animation. Controls speed. https://facebook.github.io/react-native/docs/animated#spring                                                                                                                                                                                                                                                                             | number | no       | Android iOS | yes               |
| restSpeedThreshold                 | RestSpeedThreshold for the open / close animation. Controls speed. https://facebook.github.io/react-native/docs/animated#spring                                                                                                                                                                                                                                                                  | number | no       | Android iOS | yes               |
| restDisplacementThreshold          | RestDisplacementThreshold for the open / close animation. Controls speed. https://facebook.github.io/react-native/docs/animated#spring                                                                                                                                                                                                                                                           | number | no       | Android iOS | yes               |
| leftOpenValue                      | TranslateX value for opening the row to the left (positive number)                                                                                                                                                                                                                                                                                                                               | number | yes      | Android iOS | yes               |
| rightOpenValue                     | TranslateX value for opening the row to the right (negative number)                                                                                                                                                                                                                                                                                                                              | number | yes      | Android iOS | yes               |
| leftActivationValue                | TranslateX value for firing onLeftActionStatusChange (positive number)                                                                                                                                                                                                                                                                                                                           | number | no       | Android iOS | yes               |
| rightActivationValue               | TranslateX value for firing onRightActionStatusChange (negative number)                                                                                                                                                                                                                                                                                                                          | number | no       | Android iOS | yes               |
| initialLeftActionState             | Initial value for left action state (default is false)                                                                                                                                                                                                                                                                                                                                           | bool   | no       | Android iOS | yes               |
| initialRightActionState`           | Initial value for right action state (default is false)                                                                                                                                                                                                                                                                                                                                          | bool   | no       | Android iOS | yes               |
| leftActionValue                    | TranslateX value for left action to which the row will be shifted after gesture release                                                                                                                                                                                                                                                                                                          | number | no       | Android iOS | yes               |
| rightActionValue                   | TranslateX value for right action to which the row will be shifted after gesture release                                                                                                                                                                                                                                                                                                         | number | no       | Android iOS | yes               |
| stopLeftSwipe                      | TranslateX value for stop the row to the left (positive number). This number is the stop value corresponding to the leftOpenValue (while the row is swiping in the right direction)                                                                                                                                                                                                            | number | no       | Android iOS | yes               |
| stopRightSwipe                     | TranslateX value for stop the row to the right (negative number). This number is the stop value corresponding to the rightOpenValue (while the row is swiping in the left direction)                                                                                                                                                                                                           | number | no       | Android iOS | yes               |
| onRowPress                         | Called when row is pressed.                                                                                                                                                                                                                                                                                                                                                                      | func   | no       | Android iOS | yes               |
| onRowOpen                          | Called when row is animating open. Used by the SwipeListView to keep references to open rows.                                                                                                                                                                                                                                                                                                    | func   | no       | Android iOS | yes               |
| onRowDidOpen                       | Called when row has animated open                                                                                                                                                                                                                                                                                                                                                                | func   | no       | Android iOS | yes               |
| onRowClose                         | Called when row is animating closed                                                                                                                                                                                                                                                                                                                                                              | func   | no       | Android iOS | yes               |
| onRowDidClose                      | Called when a swipe row has animated closed                                                                                                                                                                                                                                                                                                                                                      | func   | no       | Android iOS | yes               |
| onLeftActionStatusChange           | Called once when swipe value crosses the leftActivationValue                                                                                                                                                                                                                                                                                                                                     | func   | no       | Android iOS | yes               |
| onRightActionStatusChange          | Called once when swipe value crosses the rightActivationValue                                                                                                                                                                                                                                                                                                                                    | func   | no       | Android iOS | yes               |
| onLeftAction                       | Called when row shifted to leftActivationValue                                                                                                                                                                                                                                                                                                                                                   | func   | no       | Android iOS | yes               |
| onRightAction                      | Called when row shifted to rightActivationValue                                                                                                                                                                                                                                                                                                                                                  | func   | no       | Android iOS | yes               |
| swipeToOpenPercent                 | What % of the left/right openValue does the user need to swipe past to trigger the row opening.                                                                                                                                                                                                                                                                                                  | number | no       | Android iOS | yes               |
| swipeToClosePercent                | What % of the left/right openValue does the user need to swipe past to trigger the row closing.                                                                                                                                                                                                                                                                                                  | number | no       | Android iOS | yes               |
| setScrollEnabled                   | Used by the SwipeListView to close rows on scroll events. You shouldn't need to use this prop explicitly.                                                                                                                                                                                                                                                                                        | func   | no       | Android iOS | yes               |
| disableLeftSwipe                   | Disable ability to swipe the row left                                                                                                                                                                                                                                                                                                                                                            | bool   | no       | Android iOS | yes               |
| disableRightSwipe                  | Disable ability to swipe the row right                                                                                                                                                                                                                                                                                                                                                           | bool   | no       | Android iOS | yes               |
| recalculateHiddenLayout            | Enable hidden row onLayout calculations to run always                                                                                                                                                                                                                                                                                                                                            | bool   | no       | Android iOS | yes               |
| style                              | Styles for the parent wrapper View of the SwipeRow                                                                                                                                                                                                                                                                                                                                               | object | yes      | Android iOS | yes               |
| preview                            | Should the row do a slide out preview to show that it is swipeable                                                                                                                                                                                                                                                                                                                               | bool   | no       | Android iOS | yes               |
| previewDuration                    | Duration of the slide out preview animation                                                                                                                                                                                                                                                                                                                                                      | number | no       | Android iOS | yes               |
| previewRepeat                      | Should the animation repeat                                                                                                                                                                                                                                                                                                                                                                      | bool   | no       | Android iOS | yes               |
| previewRepeatDelay                 | Delay between each preview repeat in milliseconds                                                                                                                                                                                                                                                                                                                                                | number | no       | Android iOS | yes               |
| previewOpenValue                   | TranslateX value for the slide out preview animation                                                                                                                                                                                                                                                                                                                                             | number | no       | Android iOS | yes               |
| onSwipeValueChange                 | Callback invoked any time the translateX value of the row changes                                                                                                                                                                                                                                                                                                                                | func   | no       | Android iOS | yes               |
| swipeGestureBegan                  | Called when the row is animating swipe                                                                                                                                                                                                                                                                                                                                                           | func   | no       | Android iOS | yes               |
| swipeGestureEnded                  | Called when user has ended their swipe gesture                                                                                                                                                                                                                                                                                                                                                   | func   | no       | Android iOS | yes               |
| swipeToOpenVelocityContribution    | Describes how much the ending velocity of the gesture affects whether the swipe will result in the item being closed or open. A velocity factor of 0 (the default) means that the velocity will have no bearing on whether the swipe settles on a closed or open position and it'll just take into consideration the swipeToOpenPercent. Ideal values for this prop tend to be between 5 and 15. | number | no       | Android iOS | yes               |
| shouldItemUpdate                   | Callback to determine whether component should update                                                                                                                                                                                                                                                                                                                                            | func   | no       | Android iOS | yes               |
| forceCloseToLeftThreshold          | TranslateX amount(not value!) threshold that triggers force-closing the row to the Left End (positive number)                                                                                                                                                                                                                                                                                    | number | no       | Android iOS | yes               |
| forceCloseToRightThreshold         | TranslateX amount(not value!) threshold that triggers force-closing the row to the Right End (positive number)                                                                                                                                                                                                                                                                                   | number | no       | Android iOS | yes               |
| onForceCloseToLeft                 | Callback invoked when row is force closing to the Left End                                                                                                                                                                                                                                                                                                                                       | func   | no       | Android iOS | yes               |
| onForceCloseToRight                | Callback invoked when row is force closing to the Right End                                                                                                                                                                                                                                                                                                                                      | func   | no       | Android iOS | yes               |
| onForceCloseToLeftEnd              | Callback invoked when row has finished force closing to the Left End                                                                                                                                                                                                                                                                                                                             | func   | no       | Android iOS | yes               |
| onForceCloseToRightEnd             | Callback invoked when row has finished force closing to the Right End                                                                                                                                                                                                                                                                                                                            | func   | no       | Android iOS | yes               |
| useNativeDriver                    | useNativeDriver: true for all animations                                                                                                                                                                                                                                                                                                                                                       | bool   | no       | Android iOS | yes               |
| swipeKey                           | Optional key to identify a standalone row, used in the onSwipeValueChange callback                                                                                                                                                                                                                                                                                                             | string | no       | Android iOS | yes               |
| onPreviewEnd                       | Callback that runs after row swipe preview is finished                                                                                                                                                                                                                                                                                                                                           | func   | no       | Android iOS | yes               |

## 4. Known Issues

- [ ] The leftActivationValue property is not adapted in HarmonyOS for the time being: [issue#4](https://github.com/react-native-oh-library/react-native-swipe-list-view/issues/4) 

## 5. Others

## 6. License

This project is licensed under [The MIT License (MIT)](https://github.com/jemise111/react-native-swipe-list-view/blob/master/LICENSE).
