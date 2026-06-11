> 模板版本：v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-dialog</code> </h1>
</p>

本项目基于 [react-native-dialog](https://github.com/mmazzarolo/react-native-dialog) 开发。

该第三方库的仓库已迁移至 Gitcode，且支持直接从 npm 下载，新的包名为：`@react-native-ohos/react-native-dialog`，版本所属关系如下：

| 三方库名称    | 三方库版本    | 发布信息     | 支持RN版本    | Autolink     | 编译API版本     | 社区基线版本    | npm地址                |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-dialog | ~ 9.3.1    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-dialog/releases) |  0.72.*/ 0.77.*/ 0.82.* | 是 | API17+ | 9.3.0 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-dialog) |
## 1. 安装与使用

进入到工程目录并输入以下命令：

<!-- tabs:start -->

#### **npm**

```bash
npm install @react-native-ohos/react-native-dialog
```

#### **yarn**

```bash
yarn add @react-native-ohos/react-native-dialog
```

<!-- tabs:end -->

下面的代码展示了这个库的基本使用场景：


```js
import React, { useState } from "react";
import { Button, StyleSheet, View } from "react-native";
import Dialog from "react-native-dialog";

export default function App() {
  const [visible, setVisible] = useState(false);

  const showDialog = () => {
    setVisible(true);
  };

  const handleCancel = () => {
    setVisible(false);
  };

  const handleDelete = () => {
    // 用户点击了"删除"按钮，可以在此处执行自定义逻辑
    // ...你的逻辑
    setVisible(false);
  };

  return (
    <View style={styles.container}>
      <Button title="显示对话框" onPress={showDialog} />
      <Dialog.Container visible={visible}>
        <Dialog.Title>删除账户</Dialog.Title>
        <Dialog.Description>
          确定要删除此账户吗？此操作不可撤销。
        </Dialog.Description>
        <Dialog.Button label="取消" onPress={handleCancel} />
        <Dialog.Button label="删除" onPress={handleDelete} />
      </Dialog.Container>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: "#fff",
    alignItems: "center",
    justifyContent: "center",
  },
});
```

## 2. 约束与限制

### 兼容性

要使用此库，需要使用正确的 React-Native 和 RNOH 版本。另外，还需要使用配套的 DevEco Studio 和 手机 ROM。

在以下版本验证通过：

1. RNOH: 0.72.38; SDK: HarmonyOS-5.0.0(API12); DevEco Studio  6.0.0.868; ROM: 5.0.0.107;
2. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio  6.0.0.868; ROM: 6.0.0.112;
3. RNOH: 0.82.1; SDK: HarmonyOS 6.0.1 Release SDK; IDE: DevEco Studio 6.0.1 Release; ROM:6.0.0.120 SP7;

## 3. API


>[!TIP] "Platform"列表示该属性在原三方库上支持的平台。

>[!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

### Dialog.Container props

| Name | Description | Type | Required | Platform | HarmonyOS Support |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| visible | 是否显示对话框 | boolean | 是 | iOS/Android | yes |
| children | 对话框子内容 | ReactNode | 是 | iOS/Android | yes |
| blurComponentIOS | iOS 平台的自定义模糊背景组件 | ReactNode | 否 | iOS | no |
| contentStyle | 对话框内容区域的自定义样式 | StyleProp\<ViewStyle\> | 否 | iOS/Android | yes |
| headerStyle | 对话框头部（标题+描述区域）的自定义样式 | StyleProp\<ViewStyle\> | 否 | iOS/Android | yes |
| footerStyle | 对话框底部（按钮区域）的自定义样式 | StyleProp\<ViewStyle\> | 否 | iOS/Android | yes |
| buttonSeparatorStyle | 按钮分隔线的自定义样式 | StyleProp\<ViewStyle\> | 否 | iOS/Android | yes |
| blurStyle | iOS 默认模糊背景的自定义样式 | StyleProp\<ViewStyle\> | 否 | iOS | yes |
| verticalButtons | 是否垂直排列按钮 | boolean | 否 | iOS/Android | yes |
| onBackdropPress | 点击背景遮罩的回调 | () => void | 否 | iOS/Android | yes |
| onRequestClose | Android 硬件返回键或 Apple TV 菜单键按下时的回调 | () => void | 否 | Android/iOS | yes |
| keyboardVerticalOffset | iOS 键盘避让偏移量 | number | 否 | iOS | no |
| useNativeDriver | 是否使用原生动画驱动 | boolean | 否 | iOS/Android | yes |

 ### Dialog.Title props

| Name | Description | Type | Required | Platform | HarmonyOS Support |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| children | 标题文本 | string | 是 | iOS/Android | yes |
| ...TextProps | 继承 React Native TextProps 的所有属性 | - | - | iOS/Android | yes |


### Dialog.Description props

| Name | Description | Type | Required | Platform | HarmonyOS Support |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| children | 描述文本 | string | 是 | iOS/Android | yes |
| ...TextProps | 继承 React Native TextProps 的所有属性 | - | - | iOS/Android | yes |


### Dialog.Button props

| Name | Description | Type | Required | Platform | HarmonyOS Support |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| label | 按钮标签文本 | ReactNode | 是 | iOS/Android | yes |
| color | 标签颜色，iOS 默认 `#007ff9`，Android 默认 `#169689` | ColorValue | 否 | iOS/Android | yes |
| bold | 是否以粗体显示标签 | boolean | 否 | iOS/Android | yes |
| disabled | 是否禁用按钮 | boolean | 否 | iOS/Android | yes |
| onPress | 按钮点击回调 | () => void | 是 | iOS/Android | yes |
| ...TextProps | 继承 React Native TextProps 的所有属性 | - | - | iOS/Android | yes |


###  Dialog.Input props

| Name | Description | Type | Required | Platform | HarmonyOS Support |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| label | 输入框的浮动标签文本 | ReactNode | 否 | iOS/Android | yes |
| wrapperStyle | 输入框外层容器的自定义样式 | StyleProp\<ViewStyle\> | 否 | iOS/Android | yes |
| textInputRef | 输入框的 ref 引用 | LegacyRef\<TextInput\> | 否 | iOS/Android | yes |
| unstableLabelStyle | 标签的自定义样式（可能在未来版本中移除） | StyleProp\<TextStyle\> | 否 | iOS/Android | yes |
| ...TextInputProps | 继承 React Native TextInputProps 的所有属性 | - | - | iOS/Android | yes |

### Dialog.CodeInput props

| Name | Description | Type | Required | Platform | HarmonyOS Support |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| style | 整体容器的自定义样式 | StyleProp\<ViewStyle\> | 否 | iOS/Android | yes |
| wrapperStyle | 外层容器的自定义样式 | StyleProp\<ViewStyle\> | 否 | iOS/Android | yes |
| digitContainerStyle | 单个数字容器的自定义样式 | StyleProp\<ViewStyle\> | 否 | iOS/Android | yes |
| digitContainerFocusedStyle | 聚焦时数字容器的自定义样式 | StyleProp\<ViewStyle\> | 否 | iOS/Android | yes |
| digitStyle | 数字文本的自定义样式 | StyleProp\<TextStyle\> | 否 | iOS/Android | yes |
| codeLength | 验证码总位数 | number | 否 | iOS/Android | yes |
| onCodeChange | 验证码输入变化时的回调 | (code: string) => void | 否 | iOS/Android | yes |
| ...TextInputProps | 继承 React Native TextInputProps 的所有属性 | - | - | iOS/Android | yes |


### Dialog.Switch props

| Name | Description | Type | Required | Platform | HarmonyOS Support |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| label | 开关旁边的描述文本 | ReactNode | 否 | iOS/Android | yes |
| unstableLabelStyle | 标签的自定义样式（可能在未来版本中移除） | StyleProp\<TextStyle\> | 否 | iOS/Android | yes |
| ...SwitchProps | 继承 React Native SwitchProps 的所有属性 | - | - | iOS/Android | yes |


## 4. 遗留问题

## 5. 其他

## 6. 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/mmazzarolo/react-native-dialog/blob/master/LICENSE.md) ，请自由地享受和参与开源。
