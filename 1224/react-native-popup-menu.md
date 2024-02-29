> 模板版本：v0.16.0

<p align="center">
  <h1 align="center"> <code>react-native-popup-menu</code> </h1>
</p>
<p align="center">
    <a href="https://github.com/instea/react-native-popup-menu/blob/master/LICENSE">
        <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License" />
    </a>
</p>

> [!TIP] [Github 地址](https://github.com/instea/react-native-popup-menu)

## 安装与使用

进入到工程目录并输入以下命令：

<!-- tabs:start -->

#### **npm**

```bash
npm install react-native-popup-menu --save
```

#### **yarn**

```bash
yarn add react-native-popup-menu
```

<!-- tabs:end -->

下面的代码展示了这个库的基本使用场景：

```js
// your entry point
import { MenuProvider } from 'react-native-popup-menu';

export const App = () => (
  <MenuProvider>
    <YourApp />
  </MenuProvider>
);

// somewhere in your app
import {
  Menu,
  MenuOptions,
  MenuOption,
  MenuTrigger,
} from 'react-native-popup-menu';

export const YourComponent = () => (
  <View>
    <Text>Hello world!</Text>
    <Menu>
      <MenuTrigger text='Select action' />
      <MenuOptions>
        <MenuOption onSelect={() => alert(`Save`)} text='Save' />
        <MenuOption onSelect={() => alert(`Delete`)} >
          <Text style={{color: 'red'}}>Delete</Text>
        </MenuOption>
        <MenuOption onSelect={() => alert(`Not called`)} disabled={true} text='Disabled' />
      </MenuOptions>
    </Menu>
  </View>
);

```

## 兼容性

在以下版本验证通过

- RNOH：0.72.13; SDK：HarmonyOS NEXT Developer Preview1; IDE：DevEco Studio 4.1.3.500; ROM：204.1.0.59;

## 属性

详情见[react-native-popup-menu](https://github.com/instea/react-native-popup-menu/blob/master/doc/api.md)


## 组件
#### MenuProvider
| 名称 | 类型 | 是否必填 | 原库平台 | 鸿蒙支持 | 说明 |
| ---- | ---- | ---- | -------- | -------- | -------- |
| style             | Style              | No | / | Yes | Style of wrapping View component.                     |
| customStyles      | Object             | No | / | Yes | Object defining wrapper, touchable and text styles    |
| backHandler       | boolean/Function   | No | / | Yes | Whether to close the menu when the back button is pressed or custom back button handler if a function is passed (RN >= 0.44 is required) |
| skipInstanceCheck | boolean            | No | / | Yes | Normally your application should have only one menu provider (with exception as discussed above). If you really need more instances, set skipInstanceCheck to true to disable the check (and following warning message) |

#### Menu
| 名称 | 类型 | 是否必填 | 原库平台 | 鸿蒙支持 | 说明 |
| ---- | ---- | -------- | -------- | -------- | ---- |
| name | String | No | / | Yes | Unique name of menu |
| opened | Boolean | No | / | Yes | Declaratively states if menu is opened. When this prop is provided, menu is controlled and imperative API won't work. |
| renderer | Function | No | / | Yes | Defines position, animation and basic menu styles. See renderers section for more details |
| rendererProps | Object | No | / | Yes | Additional props which will be passed to the renderer |
| onSelect | Function | No | / | Yes | Triggered when menu option is selected. When event handler returns false, the popup menu remains open |
| onOpen | Function | No | / | Yes | Triggered when menu is opened |
| onClose | Function | No | / | Yes | Triggered when menu is closed |
| onBackdropPress | Function | No | / | Yes | Triggered when user press backdrop (outside of the opened menu) |


#### MenuTrigger
| 名称 | 类型 | 是否必填 | 原库平台 | 鸿蒙支持 | 说明 |
| ---- | ---- | -------- | -------- | -------- | ---- |
| disabled | Boolean | No | / | Yes | Indicates if trigger can be pressed |
| children | Elements | No | / | Yes | React elements to render as menu trigger. Exclusive with text property |
| text | String | No | / | Yes | Text to be rendered. When this prop is provided, trigger's children won't be rendered |
| customStyles | Object | No | / | Yes | Object defining wrapper, touchable and text styles |
| triggerOnLongPress | Boolean | No | / | Yes | If true, menu will trigger onLongPress instead of onPress |
| testID | String | No | / | Yes | Used for e2e testing to get Touchable element |
| onPress | Function | No | / | Yes | Triggered when trigger is pressed (or longpressed depending on triggerOnLongPress) |
| onAlternativeAction | Function | No | / | Yes | Triggered when trigger is longpressed (or pressed depending on triggerOnLongPress) |

#### MenuOptions
| 名称 | 类型 | 是否必填 | 原库平台 | 鸿蒙支持 | 说明 |
| ---- | ---- | -------- | -------- | -------- | ---- |
| optionsContainerStyle | Style | No | / | Yes | Custom styles for options container. Note: this option is deprecated, use customStyles option instead |
| renderOptionsContainer | Function | No | / | Yes | Custom render function for <MenuOptions />. It takes options component as argument and returns component. E.g.: options => <SomeCustomContainer>{options}</SomeCustomContainer> (Deprecated) |
| customStyles | Object | No | / | Yes | Object defining wrapper, touchable and text styles |


#### MenuOption
| 名称 | 类型 | 是否必填 | 原库平台 | 鸿蒙支持 | 说明 |
| ---- | ---- | -------- | -------- | -------- | ---- |
| value | Any | No | / | Yes | 	Value of option |
| children | Elements | No | / | Yes | React elements to render as menu option. Exclusive with text property |
| text | String | No | / | Yes | Text to be rendered. When this prop is provided, option's children won't be rendered |
| disabled | Boolean | No | / | Yes | Indicates if option can be pressed |
| disableTouchable | Boolean | No | / | Yes | Disables Touchable wrapper (no on press effect and no onSelect execution) Note: Alternatively you don't have to use MenuOption at all if you want render something "non-selectable" in the menu (e.g. divider) |
| customStyles | Object | No | / | Yes | Object defining wrapper, touchable and text styles |
| testID | String | No | / | Yes | Used for e2e testing to get Touchable element. If disableTouchable=true, it is not available |
| onSelect | Function | No | / | Yes | Triggered when option is selected. When event handler returns false, the popup menu remains open. Note: If this event handler is defined, it suppress onSelect handler of <Menu /> |



## 遗留问题

## 其他

## 开源协议

本项目基于 [MIT License](https://github.com/instea/react-native-popup-menu/blob/master/LICENSE) ，请自由地享受和参与开源。
