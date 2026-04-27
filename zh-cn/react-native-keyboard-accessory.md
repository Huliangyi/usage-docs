> 模板版本：v0.4.0 (Template version: v0.4.0)

<p align="center">
  <h1 align="center"> <code>react-native-keyboard-accessory</code> </h1>
</p>
<p align="center">
    <a href="https://github.com/ardaogulcan/react-native-keyboard-accessory/tree/master">
        <img src="https://img.shields.io/badge/platforms-android%20|%20ios%20|%20harmony%20-lightgrey.svg" alt="Supported platforms" />
    </a>
    <a href="https://github.com/ardaogulcan/react-native-keyboard-accessory/blob/master/LICENSE">
        <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License" />
    </a>
</p>

本项目基于 [react-native-keyboard-accessory](https://github.com/ardaogulcan/react-native-keyboard-accessory) 开发。

该三方库当前支持直接从 npm 下载，版本对应关系如下：

| 三方库名称 | 三方库版本 | 发布信息 | 支持RN版本 | Autolink | 编译API版本 | 社区基线版本 | npm地址 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| @react-native-ohos/react-native-keyboard-accessory | ~0.1.17 | [Github Releases](https://github.com/react-native-oh-library/react-native-keyboard-accessory/releases) | `0.77.*/0.82.*` | 否 | API12+ | 0.1.16 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-keyboard-accessory) |
| @react-native-oh-tpl/react-native-keyboard-accessory | 0.1.16-0.0.2 | [Github Releases](https://github.com/react-native-oh-library/react-native-keyboard-accessory/releases) | `0.72.*` | 否 | API12+ | 0.1.16 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-keyboard-accessory) |

## 1. 安装与使用

进入到工程目录并输入以下命令：

<!-- tabs:start -->

#### **npm**

```bash
# 0.72
npm install @react-native-oh-tpl/react-native-keyboard-accessory

# 0.77/0.82
npm install @react-native-ohos/react-native-keyboard-accessory
```

#### **yarn**

```bash
# 0.72
yarn add @react-native-oh-tpl/react-native-keyboard-accessory

# 0.77/0.82
yarn add @react-native-ohos/react-native-keyboard-accessory
```

<!-- tabs:end -->

下面的代码展示了这个库的基本使用场景：

> [!WARNING]
> 使用时 import 的库名不变。

```tsx
import React, { Component } from "react";
import { StyleSheet, View, TextInput, Button, ScrollView } from "react-native";
import { KeyboardAccessoryView } from "react-native-keyboard-accessory";

class ViewExample extends Component {
  state = {
    text: '',
  };
  render() {
	const { text } = this.state;
    return (
      <View style={styles.container}>
        <ScrollView>
        	<TextInput
                placeholder="Write your message"
                underlineColorAndroid="transparent"
                style={styles.input}/>
        </ScrollView>
        <KeyboardAccessoryView alwaysVisible={true} androidAdjustResize>
          {({ isKeyboardVisible }) => (
            <View style={styles.textInputView}>
              <TextInput
                placeholder="Write your message"
                underlineColorAndroid="transparent"
                style={styles.textInput}
				value={text}
				onChangeText={text => this.setState({ text })}
                multiline={true}
              />
              {isKeyboardVisible && (
                <Button
                  style={styles.textInputButton}
                  title="Send"
                  onPress={() => {}}
                />
              )}
            </View>
          )}
        </KeyboardAccessoryView>
      </View>
    );
  }
}

ViewExample.navigationOptions = {
  title: "View Example",
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
  },
  textInputView: {
    padding: 8,
    flexDirection: "row",
    justifyContent: "space-between",
    alignItems: "center",
  },
  textInput: {
    flexGrow: 1,
    borderWidth: 1,
    borderRadius: 10,
    borderColor: "#CCC",
    padding: 10,
    fontSize: 16,
    marginRight: 10,
    textAlignVertical: "top",
  },
  input: {
    margin: 20,
    paddingVertical: 10,
    paddingHorizontal: 20,
    borderColor: 'gray',
    borderWidth: 1,
    backgroundColor: '#FFF',
  },
  textInputButton: {
    flexShrink: 1,
  },
});

export default ViewExample;
```

## 2. 约束与限制

### 2.1. 兼容性

本文档内容基于以下版本验证通过：

1. RNOH: 0.72.29; SDK: HarmonyOS NEXT Developer Beta6 SDK; IDE: DevEco Studio 5.0.3.706; ROM: 3.0.0.65;
2. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
3. RNOH: 0.82.1; SDK: HarmonyOS 6.0.1 Release SDK; IDE: DevEco Studio 6.0.1 Release; ROM: 6.0.0.120 SP7;

## 3. 属性

> [!TIP]
> "Platform" 列表示该属性在原三方库上支持的平台。

> [!TIP]
> "HarmonyOS Support" 列为 `yes` 表示 HarmonyOS 平台支持该属性；`no` 表示不支持；`partially` 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

### 3.1. KeyboardAccessoryView 属性

用于在键盘上方显示自定义工具栏或附加内容，便于用户在输入时操作按钮或其他控件。

| Name                  | **Description**                                              | **Type**               | Required | **Default** | Platform    | HarmonyOS Support |
| --------------------- | ------------------------------------------------------------ | ---------------------- | -------- | ----------- | ----------- | ----------------- |
| `style`               | 应用于 Accessory `View` 的样式 `object` 或 `StyleSheet` 引用。 | `object`               | no       | `null`      | iOS/Android | yes               |
| `animateOn`           | 在指定平台上启用显示/隐藏动画。可选值：`['ios', 'android', 'all', 'none','harmony']`。 | `enum:string`          | no       | `ios`       | iOS/Android | yes               |
| `animationConfig`     | 用于传递自定义显示/隐藏动画。如果该属性为函数，来自 `Keyboard` 事件的 `duration` 和 `easing` 参数将传递给该函数，函数应返回与 `LayoutAnimation` 兼容的动画配置；或者你也可以直接传递动画配置对象。 | `function` or `object` | no       | `null`      | iOS/Android | yes               |
| `alwaysVisible`       | 当设置为 `true` 时，Accessory View 将始终显示在屏幕底部。适用于吸底（sticky）的 `TextInput`。 | `boolean`              | no       | `false`     | iOS/Android | yes               |
| `bumperHeight`        | 缓冲高度，用于在动画无法跟上键盘动画时防止出现视觉闪烁。      | `number`               | no       | 15          | iOS/Android | yes               |
| `visibleOpacity`      | Accessory 可见时的透明度。*注意：* 透明度被用于隐藏 accessory 以防止渲染延迟。 | `number`               | no       | 1           | iOS/Android | yes               |
| `heightProperty`      | 控制组件管理其高度的方式。组件会监听子元素的变化并自动调整高度，因此通常使用 `height` 即可。对于多行、自动增长的 `TextInput`，建议使用 `minHeight`。可选值：`['height', 'minHeight']` | `enum:string`          | no       | `height`    | iOS/Android | no                |
| `hiddenOpacity`       | Accessory 隐藏时的透明度。                                   | `number`               | no       | 0           | iOS/Android | no                |
| `hideBorder`          | 如果你想隐藏 Accessory 的顶部边框，请设置为 true。           | `boolean`              | no       | false       | iOS/Android | yes               |
| `inSafeAreaView`      | 如果你想在 iPhone X 上适配 SafeAreaView，请设置为 true。     | `boolean`              | no       | false       | iOS         | no                |
| `androidAdjustResize` | 在原生项目（ejected apps）中设置为 true 以调整 resize 模式。 | `boolean`              | no       | false       | Android     | no                |
| `avoidKeyboard`       | 如果你想让 accessory 保持 KeyboardAvoidingView 的行为，请设置为 true。当此项设为 `true` 时，不应再使用任何其他键盘避让库。 | `boolean`              | no       | false       | iOS/Android | yes               |

### 3.2. KeyboardAccessoryNavigation 属性

用于处理键盘导航的组件。

| Name                      | **Description**                                              | **Type**      | Required | **Default**                              | Platform    | HarmonyOS Support |
| ------------------------- | ------------------------------------------------------------ | ------------- | -------- | ---------------------------------------- | ----------- | ----------------- |
| `doneButtonTitle`         | 导航视图右侧按钮上显示的标题文本。                           | `string`      | no       | `'Done'`                                 | iOS/Android | yes               |
| `tintColor`               | 箭头和“完成”按钮的着色（Tint color）。                       | `string`      | no       | `'#007AFF'`                              | iOS/Android | yes               |
| `doneButton`              | 替换默认的“完成”按钮。应提供非点击（Non-Touchable）节点。     | `node`        | no       | `null`                                   | iOS/Android | yes               |
| `nextButton`              | 替换默认的“下一步”按钮。应提供非点击（Non-Touchable）节点。   | `node`        | no       | `null`                                   | iOS/Android | yes               |
| `previousButton`          | 替换默认的“上一步”按钮。应提供非点击（Non-Touchable）节点。   | `node`        | no       | `null`                                   | iOS/Android | yes               |
| `doneDisabled`            | 禁用“完成”按钮。                                             | `boolean`     | no       | false                                    | no          | no                |
| `nextDisabled`            | 禁用“下一步”按钮。                                           | `boolean`     | no       | false                                    | iOS/Android | yes               |
| `previousDisabled`        | 禁用“上一步”按钮。                                           | `boolean`     | no       | false                                    | iOS/Android | yes               |
| `doneHidden`              | 隐藏“完成”按钮。                                             | `boolean`     | no       | false                                    | no          | no                |
| `nextHidden`              | 隐藏“下一步”按钮。                                           | `boolean`     | no       | false                                    | iOS/Android | yes               |
| `previousHidden`          | 隐藏“上一步”按钮。                                           | `boolean`     | no       | false                                    | iOS/Android | yes               |
| `accessoryStyle`          | 应用于导航 Accessory `View` 的样式对象或 StyleSheet 引用。   | `object`      | no       | null                                     | iOS/Android | yes               |
| `doneButtonStyle`         | 应用于“完成”按钮 `View` 的样式对象或 StyleSheet 引用。        | `object`      | no       | null                                     | iOS/Android | yes               |
| `doneButtonTitleStyle`    | 应用于“完成”按钮 `Text` 的样式对象或 StyleSheet 引用。        | `object`      | no       | null                                     | iOS/Android | yes               |
| `doneButtonHitslop`       | 定义触摸距离 `doneButton` 多远时仍可触发点击（点击热区）。   | `Insets`      | no       | { left: 0, top: 0, right: 0, bottom: 0 } | iOS/Android | yes               |
| `previousButtonStyle`     | 应用于“上一步”按钮 `View` 的样式对象或 StyleSheet 引用。      | `object`      | no       | 0                                        | iOS/Android | yes               |
| `nextButtonStyle`         | 应用于“下一步”按钮 `View` 的样式对象或 StyleSheet 引用。      | `object`      | no       | 0                                        | iOS/Android | yes               |
| `nextButtonDirection`     | “下一步”按钮的箭头方向。可选值：`['down', 'up', 'right', 'left']`。 | `enum:string` | no       | `'down'`                                 | iOS/Android | yes               |
| `nextButtonHitslop`       | 定义触摸距离 `nextButton` 多远时仍可触发点击（点击热区）。   | `Insets`      | no       | { left: 0, top: 0, right: 0, bottom: 0 } | iOS/Android | yes               |
| `previousButtonDirection` | “上一步”按钮的箭头方向。可选值：`['down', 'up', 'right', 'left']`。 | `enum:string` | no       | `'up'`                                   | iOS/Android | yes               |
| `previousButtonHitslop`   | 定义触摸距离 `previousButton` 多远时仍可触发点击（点击热区）。 | `Insets`      | no       | { left: 0, top: 0, right: 0, bottom: 0 } | iOS/Android | yes               |
| `onDone`                  | 点击“完成”按钮时触发。                                       | `function`    | no       | null                                     | iOS/Android | yes               |
| `onNext`                  | 点击“下一步”按钮时触发。                                     | `function`    | no       | null                                     | iOS/Android | yes               |
| `onPrevious`              | 点击“上一步”按钮时触发。                                     | `function`    | no       | null                                     | iOS/Android | yes               |

### 3.3. KeyboardAwareTabBarComponent 属性

用于渲染与键盘联动的 TabBar 组件。

| Name              | **Description**                                              | **Type**           | Required | **Default** | Platform    | HarmonyOS Support |
| ----------------- | ------------------------------------------------------------ | ------------------ | -------- | ----------- | ----------- | ----------------- |
| `TabBarComponent` | 提供用于渲染的 TabBarComponent。通常来自 `react-navigation`。 | `node`, `function` | no       |             | iOS/Android | yes               |

## 4. 遗留问题

## 5. 其他

- `inSafeAreaView` 专为适配 iOS 刘海屏和底部横条布局设计，HarmonyOS 不存在该问题，仅支持默认值 `false`。
- `androidAdjustResize` 用于适配 Android 键盘弹出时的窗口布局，HarmonyOS 键盘弹出时不存在该问题，无需设置该属性。
- `doneDisabled` 和 `doneHidden` 属性在 iOS 和 Android 上本身不生效，HarmonyOS 与其表现一致：[issue#99](https://github.com/ardaogulcan/react-native-keyboard-accessory/issues/99)
- `heightProperty` 属性在 iOS 和 Android 上本身不生效，HarmonyOS 与其表现一致：[issue#100](https://github.com/ardaogulcan/react-native-keyboard-accessory/issues/100)
- `hiddenOpacity` 属性在 iOS 和 Android 上本身不生效，HarmonyOS 与其表现一致：[issue#101](https://github.com/ardaogulcan/react-native-keyboard-accessory/issues/101)

## 6. 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/ardaogulcan/react-native-keyboard-accessory/blob/master/LICENSE) ，请自由地享受和参与开源。