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

该第三方库的仓库已迁移至 Gitcode，且支持直接从 npm 下载，新的包名为：`@react-native-ohos/drawer`，具体版本所属关系如下：

| 三方库名称    | 三方库版本    | 发布信息     | 支持RN版本    | Autolink     | 编译API版本     | 社区基线版本    | npm地址                |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/drawer | ~7.3.10     | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-navigation/releases) | 0.82 | 否 | API12+ | 7.3.9 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/drawer) | 
| @react-native-ohos/drawer | ~7.3.10    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-navigation/releases) | 0.77 | 否 | API12+ | 7.3.9 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/drawer) | 
| @react-native-oh-tpl/drawer |  6.7.1-0.0.2   | [Github Releases](https://github.com/react-native-oh-library/react-navigation/releases) | 0.72 | 否 | API12+ | 6.7.1 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/drawer) |

对于未发布到npm的旧版本，请参考[安装指南](/zh-cn/tgz-usage.md)安装tgz包。

## 安装与使用

进入到工程目录并输入以下命令：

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

下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名不变。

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
本库依赖以下三方库，请查看对应文档：
+ [@react-navigation/native](/zh-cn/react-navigation-native.md)
+ [@react-native-ohos/react-native-gesture-handler](/zh-cn/react-native-gesture-handler.md)
+ [@react-native-ohos/react-native-reanimated](/zh-cn/react-native-reanimated.md)
+ [@react-native-oh-library/react-native-safe-area-context](/zh-cn/react-native-safe-area-context.md)

本库 HarmonyOS 侧实现依赖@react-native-ohos/react-native-gesture-handler、@react-native-ohos/react-native-reanimated、@react-native-oh-library/react-native-safe-area-context 的原生端代码，如已在 HarmonyOS 工程中引入过该库，则无需再次引入，可跳过本章节步骤，直接使用。

如未引入请参照[@react-native-ohos/react-native-gesture-handler 文档的 Link 章节](/zh-cn/react-native-gesture-handler.md#link)、[@react-native-ohos/react-native-reanimated 文档的 Link 章节](/zh-cn/react-native-reanimated.md#link)、[@react-native-oh-library/react-native-safe-area-context 文档的 Link 章节](/zh-cn/react-native-safe-area-context.md#link)进行引入

## 约束与限制

### 兼容性

要使用此库，需要使用正确的 React-Native 和 RNOH 版本。另外，还需要使用配套的 DevEco Studio 和 手机 ROM。

在下述版本验证通过：

1. RNOH：0.72.20; SDK：HarmonyOS NEXT Developer Beta1; IDE：DevEco Studio 5.0.3.200; ROM：3.0.0.18;
2. RNOH：0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio  6.0.0.868; ROM: 6.0.0.112;
3. RNOH：0.82.1; SDK: HarmonyOS 6.0.1 Release SDK; IDE: DevEco Studio 6.0.1 Release; ROM:6.0.0.120 SP7;
  
## 属性

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

以下属性已验证，更多使用详情请查看 [@react-navigation/drawer 的文档介绍](https://reactnavigation.org/docs/drawer-navigator)

**Props**

| Name                    | Description                                                                                                                                                                                                           | Type                                                                    | Required | Platform    | HarmonyOS Support |
|-------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------|----------|-------------|-------------------|
| id                      | 为导航器设置一个可选的唯一标识符。该 ID 可用于在子导航器中通过 navigation.getParent 方法引用此导航器 navigator                                                                                     | string                                                                  | no       | all         | yes               |
| initialRouteName        | 指定导航器首次加载时要渲染的初始路由名称 navigator.                                                                                                                                                   | string                                                                  | no       | all         | yes               |
| screenOptions           | 为此导航器中所有屏幕配置默认的选项对象，用于统一设置屏幕的呈现方式navigator.                                                                                                                                                              | object                                                                  | no       | all         | yes               |
| backBehavior            | 此设置控制在导航器中调用 goBack 时发生的行为，包括按下设备的返回按钮或在 Android 设备上执行返回手势                                                                        | 'firstRoute'&#124;'initialRoute'&#124;'order'&#124;'history'&#124;'none' | no       | all         | yes               |
| defaultStatus           | 抽屉的默认状态                                                                                                                                                                                      | 'open'&#124;'close'                                                      | no       | all         | yes               |
| detachInactiveScreens   | 用于指示是否应将非活动屏幕从视图层次结构中分离以节省内存。此功能支持与 react-native-screens 的集成。默认值为 true                                    | boolean                                                                 | no       | Android，iOS | no                |
| useLegacyImplementation<sup>deprecated from 7.3.10 </sup> | 使用基于Reanimated 1的旧版实现。基于Reanimated 2的新实现性能更优，但需要额外配置，且需配合Hermes与Flipper进行调试 | boolean                                                                 | no       | all         | no                |
| drawerContent           | 返回用于渲染抽屉内容的 React 元素的函数，例如导航项 | function   | no       | all         | yes   |
| screenListeners  | 你可以向导航器组件传递一个名为 screenListeners 的属性，在此处可以为此导航器中所有屏幕的事件指定监听器 | object   | no       | all         | yes   |
| layout<sup>7.3.10+</sup>           | 布局是一个包裹导航器的包装器。它可以通过包装器为导航器增强额外的用户界面。与手动在导航器外部添加包装器不同，布局回调中的代码可以访问导航器的状态、配置选项等信息 | object   | no       | all         | yes   |
| screenLayout<sup>7.3.10+</sup>         | 屏幕布局是导航器中每个屏幕的包装器。它可以更便捷地为导航器中的所有屏幕提供错误边界和 Suspense 回退内容，或者为每个屏幕包裹额外的用户界面 | object   | no       | all         | yes   |

**Options & screenOptions**
| Name                          | Description                                                                                                                                                                                               | Type                                             | Required | Platform    | HarmonyOS Support |
|-------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------|----------|-------------|-------------------|
| title                         | 一个通用标题，可作为headerTitle和drawerLabel的备用选项                                                                                                                           | string                                           | no       | all         | yes               |
| lazy                          | 此屏幕是否应在首次访问时才进行渲染。默认值为 true。如果你希望在初次渲染时就加载该屏幕，请将其设置为 false                                                     | boolean                                          | no       | all         | yes               |
| drawerLabel                   | 字符串或函数，接受 { focused: 布尔值, color: 字符串 } 参数，返回 React.Node 对象用于在抽屉侧边栏显示。若未定义，则使用场景标题                                              | string&#124;function                             | no       | all         | yes               |
| drawerIcon                    | 用于在抽屉式侧边栏中显示                                                                                                                                                                  | function                                         | no       | all         | yes               |
| drawerActiveTintColor         | 抽屉中活动项的图标和标签颜色                                                                                                                                            | string                                           | no       | all         | yes               |
| drawerActiveBackgroundColor   | 抽屉中活动项的背景颜色                                                                                                                                                       | string                                           | no       | all         | yes               |
| drawerInactiveTintColor       | 抽屉中非活动项目图标和标签的颜色                                                                                                                                         | string                                           | no       | all         | yes               |
| drawerInactiveBackgroundColor | 抽屉中非活动项的背景颜色                                                                                                                                                    | string                                           | no       | all         | yes               |
| drawerItemStyle               | 用于单个项目的样式对象，其中可以包含图标和/或标签                                                                                                                               | object                                           | no       | all         | yes               |
| drawerLabelStyle              | 用于内容区域内文本样式的样式对象，该区域渲染标签                                                                                                                     | object                                           | no       | all         | yes               |
| drawerContentContainerStyle   | 用于ScrollView内部内容区域的样式对象                                                                                                                                               | object                                           | no       | all         | yes               |
| drawerContentStyle            | 包装视图的样式对象                                                                                                                                                                        | object                                           | no       | all         | yes               |
| drawerStyle                   | 抽屉组件的样式对象，可在此处为抽屉指定自定义背景色或自定义宽度                                                                                        | object                                           | no       | all         | yes               |
| drawerPosition                | 选项为左或右，默认值为左（适用于从左到右的语言）和右（适用于从右到左的语言）                                                                                                                | 'left'&#124;'right'                               | no       | all         | yes               |
| drawerType                    | 抽屉类型，决定了抽屉的外观和动画效果                                                                                                                                      | 'front'&#124;'back'&#124;'slide'&#124;'permanent' | no       | all         | yes               |
| drawerHideStatusBarOnOpen     | 当设置为true时，抽屉菜单将在被拉出或处于"打开"状态时隐藏操作系统状态栏                                                                                       | boolean                                          | no       | all         | yes               |
| drawerStatusBarAnimation      | 隐藏状态栏时的动画效果。需与hideStatusBar方法配合使用                                                                                                                         | 'slide'&#124;'fade'&#124;'none'                  | no       | iOS         | no                |
| overlayColor                  | 抽屉菜单展开时，将在内容视图上方显示的颜色叠加层。当抽屉菜单展开时，其透明度将从0动画过渡至1                                                                | string                                           | no       | all         | yes               |
| sceneContainerStyle<sup>deprecated from 7.3.10 </sup>           | 用于包裹屏幕内容的组件样式对象                                                                                                                                               | string                                           | no       | all         | yes               |
| gestureHandlerProps<sup>deprecated from 7.3.10 </sup>           | 传递给底层平移手势处理器的参数                                                                                                                                                      | object                                           | no       | Android，iOS | no               |
| swipeEnabled                  | 是否允许使用滑动手势打开或关闭抽屉。默认值为 true                                                                                                                         | boolean                                          | no       | Android，iOS | no               |
| swipeEdgeWidth                | 允许定义从内容视图边缘开始，滑动手势应在多远距离外触发                                                                                                          | number                                           | no       | Android，iOS | no               |
| swipeMinDistance              | 触发抽屉开启的最小滑动距离阈值                                                                                                                                 | number                                           | no       | Android，iOS | no               |
| keyboardDismissMode           |是否在开始滑动手势时隐藏键盘。默认值为'on-drag'。设置为'none'可禁用键盘处理功能                                                                | 'on-drag'&#124;'none'                             | no       | all         | no               |
| unmountOnBlur<sup>deprecated from 7.3.10 </sup>                 | 是否在离开当前屏幕时卸载该屏幕。卸载屏幕将重置屏幕中的任何本地状态以及屏幕中嵌套导航器的状态。默认值为 false    |                boolean                                  | no       | all         | yes               |
| freezeOnBlur                  | 用于指示是否阻止非活动屏幕重新渲染。默认值为 false。当在应用程序顶层运行 react-native-screens 包中的 enableFreeze() 时，默认值为 true | boolean                                          | no       | Android，iOS | no                |
| sceneStyle<sup>7.3.10+</sup>           | 用于包裹屏幕内容的组件样式对象 | object                                          | no       | all | yes                |
| popToTopOnBlur<sup>7.3.10+</sup>           | 离开标签页时是否应将所有嵌套堆栈弹出至顶层，默认值为false | boolean                                          | no       | all | yes                |
| configureGestureHandler<sup>7.3.10+</sup>           | 通过RNGH属性API修改平移手势处理程序的功能 | function                                          | no       | all | yes                |
| header          | 用于显示为标题的 React 元素的函数 | function                                          | no       | all | yes                |
| headerShown           | 是否显示页眉。设置为 `false` 将隐藏页眉，默认值为 `true` | boolean                                          | no       | all | yes                |



**Events**
| Name            | Description                                                                         | Type     | Required | Platform | HarmonyOS Support |
|-----------------|-------------------------------------------------------------------------------------|----------|----------|----------|-------------------|
| drawerItemPress | 当用户点击抽屉中的屏幕按钮时，此事件会被触发  | function | no       | all      | yes               |


**Hooks**
| Name            | Description                                                                         | Type     | Required | Platform | HarmonyOS Support |
|-----------------|-------------------------------------------------------------------------------------|----------|----------|----------|-------------------|
| useDrawerStatus | 用于检测父导航器中抽屉状态的钩子。若抽屉处于打开状态，返回'open'；若处于关闭状态，返回'closed'  | function | no       | all      | yes               |
| useDrawerProgress | 用于获取抽屉开合动画进度的钩子。抽屉关闭时进度接近 0，完全打开时进度接近 1，可用于驱动联动动画效果  | function | no       | all      | yes               |


## 遗留问题

 - [ ] swipeEnabled等手势相关属性不生效，因为依赖的手势库有问题，待修复：[issue #12](https://github.com/react-native-oh-library/react-native-harmony-gesture-handler/issues/12)
  
## 其他

## 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/react-navigation/react-navigation/blob/6.x/packages/drawer/LICENSE) ，请自由地享受和参与开源。