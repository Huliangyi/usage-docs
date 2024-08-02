# RN 三方库补丁化

### 简介

需要项目本身是已经支持多平台，目前需要使项目再支持上 `HarmonyOS` 平台，所以 RN 三方库还需保证不影响其他平台上的使用，因此`HarmonyOS` `RN` 三方库使用补丁化实现，在原库的基础上打上适配 `HarmonyOS` 的补丁，其他平台仍走原逻辑不受影响，`HarmnyOS` 则使用补丁内代码来实现。

### 如何配置

需要在 `package.json` 添加如下配置，那么在 `metro` 打包时根据平台和别名配置来进行相应的打包。

```
"harmony": {
    "alias": "react-native-svg"
}
```

### 影响

对于三方库使用者来说，只需要根据使用文档进行相关配置即可，无其他使用影响，以 [react-native-svg](./react-native-svg-capi.md/) 为例：

1. 安装 `@react-native-oh-tpl/react-native-svg`;
2. 配置相关 Link 操作；

由于该库内部已配置了别名 `react-native-svg`，因此项目中仍然可以正确识别该库，使用方式也不需要进行特殊修改。
