# `react-native-vconsole`

[![Supported platforms](https://img.shields.io/badge/platforms-android%20%7C%20ios%20%20harmony%20-lightgrey.svg) ](https://github.com/kafudev/react-native-vconsole)[![License](https://img.shields.io/badge/license-MIT-green.svg)](https://github.com/<原库源码仓LICENSE的路径（如有）>)

Tip

[Github 地址](https://github.com/kafudev/react-native-vconsole)

## [安装与使用](https://react-native-oh-library.gitee.io/usage-docs/#/zh-cn/model?id=安装与使用)

yarn 与 npm 的安装命令

```bash
yarn add @kafudev/react-native-vconsole
// or
npm i @kafudev/react-native-vconsole

Copy to clipboardErrorCopied
```

下面的代码展示了这个库的基本使用场景：

```js
import VConsole from '@kafudev/react-native-vconsole'
/* INFO is optional */

// in render function
render() {
  return (
    <View>
        <VConsole
            // 使用 'react-native-config-reader' 库获获取额外信息
            appInfo={{
                原生构建类型: ConfigReader.BUILD_TYPE,
                原生版本号: ConfigReader.VERSION_NAME || ConfigReader.CFBundleShortVersionString,
                原生构建时间: ConfigReader.BUILD_TIME,
                热更新版本号: codePushStore.info.label,
                热更新详情: codePushStore.info.desc,
            }}
            // 另外的的面板
            panels={panels}
            // console.time 可辨别是否开启 debug 网页
            console={__DEV__ ? !console.time : true}
        />
    </View>
  )
}
Copy to clipboardErrorCopied
```

## [约束与限制](https://react-native-oh-library.gitee.io/usage-docs/#/zh-cn/model?id=约束与限制)

### [兼容性](https://react-native-oh-library.gitee.io/usage-docs/#/zh-cn/model?id=兼容性)

本文档内容基于以下版本验证：

1. RNOH: 0.72.20; SDK：HarmonyOS NEXT Developer Preview2; IDE：DevEco Studio 5.0.3.200; ROM：3.0.0.18;

## [遗留问题](https://react-native-oh-library.gitee.io/usage-docs/#/zh-cn/model?id=遗留问题)

- cppcrash 问题：在鸿蒙测试时，当 network 里有数据时，tab 页从 network 切换到 info 时，会出现 cppcrash 问题，提示/system/lib64/module/application/libapplicationcontext.z.so 包不存在。

## [其他](https://react-native-oh-library.gitee.io/usage-docs/#/zh-cn/model?id=其他)

## [开源协议](https://react-native-oh-library.gitee.io/usage-docs/#/zh-cn/model?id=开源协议)

本项目基于 [The MIT License (MIT)](https://github.com/callstack/react-native-slider/blob/main/LICENSE.md) ，请自由地享受和参与开源。
