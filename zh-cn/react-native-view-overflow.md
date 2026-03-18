> 模板版本：v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-view-overflow</code> </h1>
</p>

本项目基于 [react-native-view-overflow](https://github.com/entria/react-native-view-overflow) 开发。

该第三方库的仓库已迁移至 Gitcode，且支持直接从 npm 下载，新的包名为：`@react-native-ohos/react-native-view-overflow`

 版本所属关系如下：

| 三方库名称    | 三方库版本    | 发布信息     | 支持RN版本    | Autolink     | 编译API版本     | 社区基线版本    | npm地址                |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-view-overflow | 0.1.0 | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-view-overflow/releases) | 0.77/0.82 | 否 | API12+ | 0.0.5| [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-view-overflow) |
| @react-native-oh-tpl/react-native-view-overflow | 0.0.5 | [Github Releases(deprecated)](https://github.com/react-native-oh-library/react-native-view-overflow/releases) | 0.72 | 否 | API12+ | 0.0.5 | [Npm Address](hhttps://www.npmjs.com/package/@react-native-oh-tpl/react-native-view-overflow) |

## 1. 安装与使用

进入到工程目录并输入以下命令：

<!-- tabs:start -->

#### **npm**

```bash
# 0.72
npm install @react-native-oh-tpl/react-native-view-overflow

# 0.77/0.82
npm install @react-native-ohos/react-native-view-overflow
```

#### **yarn**

```bash
# 0.72
yarn add @react-native-oh-tpl/react-native-view-overflow

# 0.77/0.82
yarn add @react-native-ohos/react-native-view-overflow
```

<!-- tabs:end -->

下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名不变。

```js
import React from 'react';
import {View} from 'react-native';

import ViewOverflow from 'react-native-view-overflow';

export function ViewOverflowDemo() {
  return (
  <View style={{height: '100%', backgroundColor: 'white', padding: 10}}>

    <View style={{width: 200, height: 100, backgroundColor: 'red'}}>
      <ViewOverflow style={{width: 100, height: 50, backgroundColor: 'blue'}}>
          <ViewOverflow style={{width: 50, height: 25, backgroundColor: 'skyblue', left: 60, top: 30}}>
            <View style={{backgroundColor: 'yellow', height: '100%', left: 20, top: 10}} />
          </ViewOverflow>
      </ViewOverflow>
    </View>

  </View>
  );
}
```

## 2. 约束与限制

### 2.1 兼容性

本文档内容基于以下版本验证通过：

1. RNOH: 0.72.20; SDK: HarmonyOS NEXT Developer Beta1; IDE: DevEco Studio 5.0.3.200; ROM: 3.0.0.18;
2. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.868; ROM: 6.0.0.112;
3. RNOH: 0.82.1; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

## 3. 属性
[!TIP] 该库作为容器组件使用同View组件，可以让子控件溢出到父布局之外展示的效果；使用公共属性即可，不涉及私有属性及api方法。

## 4. 遗留问题

## 5. 其他

## 6. 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/entria/react-native-view-overflow/blob/master/LICENSE) ，请自由地享受和参与开源。
