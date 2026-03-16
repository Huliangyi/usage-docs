> 模板版本：v0.2.2

<p align="center">
  <h1 align="center"> <code>@react-navigation/drawer</code> </h1>
</p>
<p align="center">
    <a href="https://github.com/react-navigation/react-navigation/tree/6.x/packages/drawer">
        <img src="https://img.shields.io/badge/platforms-android%20|%20ios%20|%20web%20|%20harmony%20-lightgrey.svg" alt="Supported platforms" />
    </a>
    <a href="https://github.com/react-navigation/react-navigation/blob/6.x/packages/drawer/LICENSE">
        <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License" />
    </a>
</p>

> [!TIP] [Github 地址](https://github.com/react-native-oh-library/react-navigation/tree/sig/packages/drawer)

The repository for this third-party library has been migrated to Gitcode, and it now supports direct download from npm. The new package name is: `@react-native-ohos/drawer`. The specific version relationships are as follows:

| Name | Version | Release Information | Supported RN Version | Supported Autolink | Compile API Version | Community Baseline Version | npm Address     |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/drawer | ~7.3.10     | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-navigation/releases) | 0.82 | 否 | API12+ | 7.3.9 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/drawer) | 
| @react-native-ohos/drawer | ~7.3.10    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-navigation/releases) | 0.77 | 否 | API12+ | 7.3.9 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/drawer) | 
| @react-native-oh-tpl/drawer |  6.7.1-0.0.2   | [Github Releases](https://github.com/react-native-oh-library/react-navigation/releases) | 0.72 | 否 | API12+ | 6.7.1 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/drawer) |

For older versions that have not been released to npm, please refer to the [Installation Guide](/zh-cn/tgz-usage.md) to install the tgz package

## Installation and Usage

Go to the project directory and execute the following instruction:


<!-- tabs:start -->

#### **npm**

```bash
# for RN0.72
npm install @react-native-oh-tpl/drawer

# for RN0.77/82
npm install @react-native-ohos/drawer
```

#### **yarn**

```bash
# for RN0.72
yarn install @react-native-oh-tpl/drawer

# for RN0.77/82
yarn install @react-native-ohos/drawer
```

<!-- tabs:end -->

The following code demonstrates the basic usage scenarios of this library:

```js
import * as React from 'react';
import { View, Text, Button } from 'react-native';
import { NavigationContainer } from '@react-navigation/native';
import {
    createDrawerNavigator,
    DrawerContentScrollView,
    DrawerItemList,
    DrawerItem,
} from '@react-navigation/drawer';

function Feed({ navigation }) {
    return (
        <View style={{ flex: 1, justifyContent: 'center', alignItems: 'center' }}>
            <Text>Feed Screen</Text>
            <Button title="Open drawer" onPress={() => navigation.openDrawer()} />
            <Button title="Toggle drawer" onPress={() => navigation.toggleDrawer()} />
        </View>
    );
}

function Notifications() {
    return (
        <View style={{ flex: 1, justifyContent: 'center', alignItems: 'center' }}>
            <Text>Notifications Screen</Text>
        </View>
    );
}

function CustomDrawerContent(props) {
    return (
        <DrawerContentScrollView {...props}>
            <DrawerItemList {...props} />
            <DrawerItem
                label="Close drawer"
                onPress={() => props.navigation.closeDrawer()}
            />
            <DrawerItem
                label="Toggle drawer"
                onPress={() => props.navigation.toggleDrawer()}
            />
        </DrawerContentScrollView>
    );
}

const Drawer = createDrawerNavigator();

function MyDrawer() {
    return (
        <Drawer.Navigator
            drawerContent={(props) => <CustomDrawerContent {...props} />}
            initialRouteName='Feed'
        >
            <Drawer.Screen name="Feed" component={Feed} />
            <Drawer.Screen name="Notifications" component={Notifications} />
        </Drawer.Navigator>
    );
}

export default function NavigationDrawer() {
    return (
        <NavigationContainer>
            <MyDrawer />
        </NavigationContainer>
    );
}

export { NavigationDrawer }
```

## Link
This library relies on the following third-party libraries, please refer to the corresponding documentation:
+ [@react-navigation/native](/zh-cn/react-navigation-native.md)
+ [@react-native-ohos/react-native-gesture-handler](/zh-cn/react-native-gesture-handler.md)
+ [@react-native-ohos/react-native-reanimated](/zh-cn/react-native-reanimated.md)
+ [@react-native-oh-library/react-native-safe-area-context](/zh-cn/react-native-safe-area-context.md)

The HarmonyOS implementation of this library relies on the native code of @react-native-ohos/react-native-gesture-handler、@react-native-ohos/react-native-reanimated、@react-native-oh-library/react-native-safe-area-context. If the library has already been introduced in the HarmonyOS project, there is no need to introduce it again. You can skip the steps in this chapter and use it directly.

If not introduced, please refer to [Link chapter of document @react-native-ohos/react-native-gesture-handler](/zh-cn/react-native-gesture-handler.md#link)、[Link chapter of document @react-native-ohos/react-native-reanimated](/zh-cn/react-native-reanimated.md#link)、[Link chapter of document @react-native-oh-library/react-native-safe-area-context](/zh-cn/react-native-safe-area-context.md#link)for introduction

## Constraints

### Compatibility

To use this repository, you need to use the correct React-Native and RNOH versions. In addition, you need to use DevEco Studio and the ROM on your phone.

Verified in the following version:

1. RNOH：0.72.20; SDK：HarmonyOS NEXT Developer Beta1; IDE：DevEco Studio 5.0.3.200; ROM：3.0.0.18;
2. RNOH：0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio  6.0.0.868; ROM: 6.0.0.112;
3. RNOH：0.82.1; SDK: HarmonyOS 6.0.1 Release SDK; IDE: DevEco Studio 6.0.1 Release; ROM:6.0.0.120 SP7;
  
## Properties

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

The following attributes have been verified. For more details on the attributes, please refer to [document  react-navigation/drawer](https://reactnavigation.org/docs/drawer-navigator/)

**Props**
| Name                    | Description                                                                                                                                                                                                           | Type                                                                    | Required | Platform    | HarmonyOS Support |
|-------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------|----------|-------------|-------------------|
| id                      | Optional unique ID for the navigator. This can be used with navigation.getParent to refer to this navigator in a child navigator.                                                                                     | string                                                                  | no       | all         | yes               |
| initialRouteName        | The name of the route to render on the first load of the navigator.                                                                                                                                                   | string                                                                  | no       | all         | yes               |
| screenOptions           | Default options to use for the screens in the navigator.                                                                                                                                                              | object                                                                  | no       | all         | yes               |
| backBehavior            | This controls what happens when goBack is called in the navigator. This includes pressing the device's back button or back gesture on Android.                                                                        | 'firstRoute'&#124;'initialRoute'&#124;'order'&#124;'history'&#124;'none' | no       | all         | yes               |
| defaultStatus           | The default status of the drawer                                                                                                                                                                                      | 'open'&#124;'close'                                                      | no       | all         | yes               |
| detachInactiveScreens   | Boolean used to indicate whether inactive screens should be detached from the view hierarchy to save memory. This enables integration with react-native-screens. Defaults to true.                                    | boolean                                                                 | no       | Android，iOS | no                |
| useLegacyImplementation<sup>deprecated from 7.3.10 </sup> | Whether to use the legacy implementation based on Reanimated 1. The new implementation based on Reanimated 2 will perform better, but you need additional configuration and need to use Hermes with Flipper to debug. | boolean                                                                 | no       | all         | no                |
| drawerContent           | Function that returns React element to render as the content of the drawer, for example, navigation items                                                                                                             | function                                                                | no       | all         | yes               |
| screenListeners  | A  screen layout is a wrapper around each screen in the navigator. It makes it  easier to provide things such as an error boundary and suspense fallback for  all screens in the navigator, or wrap each screen with additional UI. | object   | no       | all         | yes   |
| layout<sup>7.3.10+</sup>           | A  layout is a wrapper around the navigator. It can be useful for augmenting the  navigators with additional UI with a wrapper.The difference from adding a  wrapper around the navigator manually is that the code in a layout callback  has access to the navigator's state, options etc. | object   | no       | all         | yes   |
| screenLayout<sup>7.3.10+</sup>         | You can pass a prop named `screenListeners` to the navigator component, where you can specify listeners for events from all screens for this navigator. | object   | no       | all         | yes   |

**Options & screenOptions**
| Name                          | Description                                                                                                                                                                                               | Type                                             | Required | Platform    | HarmonyOS Support |
|-------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------|----------|-------------|-------------------|
| title                         | A generic title that can be used as a fallback for headerTitle and drawerLabel.                                                                                                                           | string                                           | no       | all         | yes               |
| lazy                          | Whether this screen should render the first time it's accessed. Defaults to true. Set it to false if you want to render the screen on initial render.                                                     | boolean                                          | no       | all         | yes               |
| drawerLabel                   | String or a function that given { focused: boolean, color: string } returns a React.Node, to display in drawer sidebar. When undefined, scene title is used.                                              | string&#124;function                             | no       | all         | yes               |
| drawerIcon                    | React.Node to display in drawer sidebar.                                                                                                                                                                  | function                                         | no       | all         | yes               |
| drawerActiveTintColor         | Color for the icon and label in the active item in the drawer.                                                                                                                                            | string                                           | no       | all         | yes               |
| drawerActiveBackgroundColor   | Background color for the active item in the drawer.                                                                                                                                                       | string                                           | no       | all         | yes               |
| drawerInactiveTintColor       | Color for the icon and label in the inactive items in the drawer.                                                                                                                                         | string                                           | no       | all         | yes               |
| drawerInactiveBackgroundColor | Background color for the inactive items in the drawer.                                                                                                                                                    | string                                           | no       | all         | yes               |
| drawerItemStyle               | Style object for the single item, which can contain an icon and/or a label.                                                                                                                               | object                                           | no       | all         | yes               |
| drawerLabelStyle              | Style object to apply to the Text style inside content section which renders a label.                                                                                                                     | object                                           | no       | all         | yes               |
| drawerContentContainerStyle   | Style object for the content section inside the ScrollView.                                                                                                                                               | object                                           | no       | all         | yes               |
| drawerContentStyle            | Style object for the wrapper view.                                                                                                                                                                        | object                                           | no       | all         | yes               |
| drawerStyle                   | Style object for the drawer component. You can pass a custom background color for a drawer or a custom width here.                                                                                        | object                                           | no       | all         | yes               |
| drawerPosition                | Options are left or right. Defaults to left for LTR languages and right for RTL languages.                                                                                                                | 'left'&#124;'right'                               | no       | all         | yes               |
| drawerType                    | Type of the drawer. It determines how the drawer looks and animates.                                                                                                                                      | 'front'&#124;'back'&#124;'slide'&#124;'permanent' | no       | all         | yes               |
| drawerHideStatusBarOnOpen     | When set to true, Drawer will hide the OS status bar whenever the drawer is pulled or when it's in an "open" state.                                                                                       | boolean                                          | no       | all         | yes               |
| drawerStatusBarAnimation      | Animation of the statusbar when hiding it. use in combination with hideStatusBar.                                                                                                                         | 'slide'&#124;'fade'&#124;'none'                  | no       | iOS         | no                |
| overlayColor                  | Color overlay to be displayed on top of the content view when drawer gets open. The opacity is animated from 0 to 1 when the drawer opens.                                                                | string                                           | no       | all         | yes               |
| sceneContainerStyle<sup>deprecated from 7.3.10 </sup>           | Style object for the component wrapping the screen content.                                                                                                                                               | string                                           | no       | all         | yes               |
| gestureHandlerProps<sup>deprecated from 7.3.10 </sup>           | Props to pass to the underlying pan gesture handler.                                                                                                                                                      | object                                           | no       | Android，iOS | no               |
| swipeEnabled                  | Whether you can use swipe gestures to open or close the drawer. Defaults to true.                                                                                                                         | boolean                                          | no       | Android，iOS | no               |
| swipeEdgeWidth                | Allows for defining how far from the edge of the content view the swipe gesture should activate.                                                                                                          | number                                           | no       | Android，iOS | no               |
| swipeMinDistance              | Minimum swipe distance threshold that should activate opening the drawer.                                                                                                                                 | number                                           | no       | Android，iOS | no               |
| keyboardDismissMode           | Whether the keyboard should be dismissed when the swipe gesture begins. Defaults to 'on-drag'. Set to 'none' to disable keyboard handling.                                                                | 'on-drag'&#124;'none'                             | no       | all         | no               |
| unmountOnBlur<sup>deprecated from 7.3.10 </sup>                 | Whether this screen should be unmounted when navigating away from it. Unmounting a screen resets any local state in the screen as well as state of nested navigators in the screen. Defaults to false.    |                boolean                                  | no       | all         | yes               |
| freezeOnBlur                  | Boolean indicating whether to prevent inactive screens from re-rendering. Defaults to false. Defaults to true when enableFreeze() from react-native-screens package is run at the top of the application. | boolean                                          | no       | Android，iOS | no                |
| sceneStyle<sup>7.3.10+</sup>           | Component style object for wrapping screen content | object                                          | no       | all | yes                |
| popToTopOnBlur<sup>7.3.10+</sup>           | Should all nested stacks be popped to the top level when leaving the tab? Default value is false. | boolean                                          | no       | all | yes                |
| configureGestureHandler<sup>7.3.10+</sup>           | Functionality to modify the pan gesture handler via the RNGH property API | function                                          | no       | all | yes                |
| header          | A function for displaying React elements as headings | function                                          | no       | all | yes                |
| headerShown           | Whether to display the header. Setting to `false` will hide the header; the default value is `true`.` | boolean                                          | no       | all | yes                |

**Events**
| Name            | Description                                                                         | Type     | Required | Platform | HarmonyOS Support |
|-----------------|-------------------------------------------------------------------------------------|----------|----------|----------|-------------------|
| drawerItemPress | This event is fired when the user presses the button for the screen in the drawer.  | function | no       | all      | yes               |

**Hooks**
| Name            | Description                                                                         | Type     | Required | Platform | HarmonyOS Support |
|-----------------|-------------------------------------------------------------------------------------|----------|----------|----------|-------------------|
| useDrawerStatus | A hook for detecting the drawer state within the parent navigator. If the drawer is open, return 'open'; if closed, return 'closed'.  | function | no       | all      | yes               |
| useDrawerProgress | A hook for obtaining the progress of drawer opening and closing animations. When the drawer closes, the progress approaches 0; when fully opened, it approaches 1. This can be utilised to drive linked animation effects.  | function | no       | all      | yes               |


## 遗留问题

 - [ ] swipeEnabled等手势相关属性不生效，因为依赖的手势库有问题，待修复：[issue #12](https://github.com/react-native-oh-library/react-native-harmony-gesture-handler/issues/12)
  
## 其他

## 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/react-navigation/react-navigation/blob/6.x/packages/drawer/LICENSE) ，请自由地享受和参与开源。