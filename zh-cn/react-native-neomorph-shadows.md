> 模板版本：v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-neomorph-shadows</code> </h1>
</p>

本项目基于 [@react-native-ohos/react-native-neomorph-shadows](https://gitcode.com/openharmony-sig/rntpc_react-native-neomorph-shadows) 开发。

该第三方库的仓库已迁移至 Gitcode，且支持直接从 npm 下载，新的包名为：@react-native-ohos/react-native-neomorph-shadows 版本所属关系如下：

| 三方库名称    | 三方库版本    | 发布信息     | 支持RN版本    | Autolink     | 编译API版本     | 社区基线版本    | npm地址                |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-neomorph-shadows | ~1.2.0    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-neomorph-shadows/releases) | 0.77/0.82 | 否 | API12+ | 1.1.2 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-neomorph-shadows) |
| @react-native-oh-tpl/react-native-neomorph-shadows | ~1.1.2    | [Github Releases](https://github.com/react-native-oh-library/react-native-neomorph-shadows/releases) | 0.72 | 否 | API12+ | 1.1.2 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-neomorph-shadows) |

## 1. 安装与使用

进入到工程目录并输入以下命令：

<!-- tabs:start -->

#### **npm**

```bash
# 0.72
npm install @react-native-oh-tpl/react-native-neomorph-shadows

# 0.77/0.82
npm install @react-native-ohos/react-native-neomorph-shadows
```

#### **yarn**

```bash
# 0.72
yarn add @react-native-oh-tpl/react-native-neomorph-shadows

# 0.77/0.82
yarn add @react-native-ohos/react-native-neomorph-shadows
```

<!-- tabs:end -->

下面的代码展示了这个库的基本使用场景：

```tsx
import React from 'react';
import { View, StyleSheet, Text } from 'react-native';
import { Shadow } from 'react-native-neomorph-shadows';

export default function () {
    return (
        <View style={styles.container}>
            <Shadow
                style={{
                    // shadowOffset: { width: 0, height: 5 },
                    fillOpacity: 0.6,
                    // borderRadius: 25,
                    stopColor:"#f0f0f0",//渐变结束的颜色
                    startColor:"#FF3A3A",//渐变开始的颜色
                    width: 110,
                    height: 110,
                    alignItems: "center",
                    justifyContent: "center"
                }}>
                <View
                    style={{
                        borderRadius: 25,
                        backgroundColor: "#FF3A3A",
                        width: 110,
                        height: 44,
                        alignItems: "center",
                        justifyContent: "center",
                        // shadowColor: "#FFC0C0",
                        // shadowOffset: {
                        //     width: 0,
                        //     height: 20
                        // },
                        // shadowOpacity: 1,
                        // shadowRadius: 3.84,
                        // elevation: 5 // 添加阴影效果
                    }}>
                    <Text
                        style={{
                            color: "#ffffff",
                            fontWeight: "bold",
                            textAlign: "center",
                            fontSize: 16
                        }}>
                        登录/注册
                    </Text>
                </View>
            </Shadow>
        </View>
    );
};

const styles = StyleSheet.create({
    container: {
        flex: 1,
        justifyContent: 'center',
        alignItems: 'center',
        backgroundColor: '#f0f0f0',
    },
});


```
## 2. Link

本库 HarmonyOS 侧实现依赖@react-native-oh-tpl/react-native-svg 的原生端代码，如已在 HarmonyOS 工程中引入过该库，则无需再次引入，可跳过本章节步骤，直接使用。

如未引入请参照[@react-native-oh-tpl/react-native-svg 文档](/react-native-svg-capi.md)进行引入

## 3. 约束与限制

### 3.1 兼容性

要使用此库，需要使用正确的 React-Native 和 RNOH 版本。另外，还需要使用配套的 DevEco Studio 和 手机 ROM。

请到三方库相应的 Releases 发布地址查看 Release 配套的版本信息：

本文档内容基于以下版本验证通过：

1. RNOH: 0.72.33; SDK: OpenHarmony 5.0.0.71(API Version 12 Release); IDE: DevEco Studio 5.0.3.900; ROM: NEXT.0.0.71;
2. RNOH: 0.77.18; SDK: HarmonyOS 5.1.1 Release; IDE: DevEco Studio 5.1.1.830; ROM: NEXT 5.1.0.150;
3. RNOH: 0.82.7; SDK: HarmonyOS 6.0.1 Release SDK; IDE: DevEco Studio 6.0.1 Release; ROM:6.0.0.328 SP26;

## 4. API

>[!TIP] "Platform"列表示该属性在原三方库上支持的平台。

>[!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

### Shadow

|          Name           |                    Description                    |                           Type                           | Required |  Platform   | HarmonyOS Support |
|:-----------------------:| :-----------------------------------------------: | :------------------------------------------------------: | :------: | :---------: | :---------------: |
|     style      |       样式对象       |                         Object                           |    No    | iOS/Android |        Yes        |
|        fillOpacity        |                   阴影透明度                   |                         String                           |    YES   | iOS/Android |        Yes        |
|     stopColor      |                  阴影渐变结束颜色              |                         String                           |    No    | iOS/Android |        Yes        |
| startColor  |       阴影渐变起始颜色       |                         String                           |    No    | iOS/Android |        Yes        |


## 5. 遗留问题

目前仅设计Shadow组件阴影效果。Neomorph组件暂未涉及。[issue#5](https://github.com/react-native-oh-library/react-native-neomorph-shadows/issues/5)

## 6. 其他

## 7. 开源协议

本项目基于 [MIT License](https://github.com/tokkozhin/react-native-neomorph-shadows/blob/master/LICENSE) ，请自由地享受和参与开源。 