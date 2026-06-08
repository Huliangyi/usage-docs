> 文档模板：v0.4.1

# <center>react-native-progress</center>

本项目基于 [react-native-progress](https://github.com/lottie-react-native/lottie-react-native) 开发。

| 三方库名称    | 三方库版本    | 发布信息     | 支持RN版本    | Autolink     | 编译API版本     | 社区基线版本    | npm地址                |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-progress | ~ 5.1.0   | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-progress/releases) | 0.61.* | 否 | API12+ | v5.0.1 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-progress) |


## 简介

react-native-progress 是一个提供了多种进度指示器和加载动画（例如进度条、圆形进度、饼图等）的 React Native 组件库。

## 下载安装

使用RNOH0.61框架的工程需要根据该文档配置，RNOH0.61框架指导文档：https://gitcode.com/CPF-RN/usage-docs/blob/br_rnoh0.61/zh-cn/rnoh0.61_usage.md

进入到工程目录并输入以下命令：

**npm**

```bash
npm install @react-native-ohos/react-native-progress
```

**yarn**

```bash
yarn add @react-native-ohos/react-native-progress
```

## Link

|                                      | 是否支持autolink | RN框架版本 |
|--------------------------------------|-----------------|------------|
| ~ 5.1.0                              |  No              |  0.61     |

本库 HarmonyOS 侧实现依赖react-native-svg 的原生端代码，如已在 HarmonyOS 工程中引入过该库，则无需再次引入，可跳过本章节步骤，直接使用。

如未引入请参照[react-native-svg-capi](/react-native-svg-capi.md) 进行引入。

## 约束与限制

### 兼容性

本文档内容基于以下版本验证通过：

1. RNOH: 0.61; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

## 使用示例
下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名不变。

```javascript
import React, { useEffect } from "react";
import { StyleSheet, View, Text } from "react-native";
import * as Progress from "react-native-progress";

const ProgressExample = () => {
  const [progress, setProgress] = React.useState(0);
  const [indeterminate, setIndeterminate] = React.useState(true);

  useEffect(() => {
    let interval: ReturnType<typeof setInterval>;
    const timer = setTimeout(() => {
      setIndeterminate(false);
      interval = setInterval(() => {
        setProgress((prevProgress) => {
          if (prevProgress >= 1) {
            return 0;
          }
          return Math.min(1, prevProgress + Math.random() / 5);
        });
      }, 500);
    }, 1500);
    return () => {
      clearTimeout(timer);
      clearInterval(interval);
    };
  }, []);

  return (
    <View>
      <Text style={styles.welcome}>Progress Example</Text>
      <Progress.Bar
        style={styles.progress}
        progress={progress}
        indeterminate={indeterminate}
      />
      <View style={styles.circles}>
        <Progress.Circle
          style={styles.progress}
          progress={progress}
          indeterminate={indeterminate}
        />
        <Progress.Pie
          style={styles.progress}
          progress={progress}
          indeterminate={indeterminate}
        />
        <Progress.Circle
          style={styles.progress}
          progress={progress}
          indeterminate={indeterminate}
          direction="counter-clockwise"
        />
      </View>
      <View style={styles.circles}>
        <Progress.CircleSnail style={styles.progress} />
        <Progress.CircleSnail
          style={styles.progress}
          color={["#F44336", "#2196F3", "#009688"]}
        />
      </View>
    </View>
  );
};
export default ProgressExample;

const styles = StyleSheet.create({
  welcome: {
    fontSize: 20,
    textAlign: "center",
    margin: 10,
  },
  bar: {
    flexDirection: "row",
    justifyContent: "center",
  },
  circles: {
    flexDirection: "row",
    justifyContent: "center",
  },
  progress: {
    margin: 10,
  },
});
```

## 接口说明

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS平台支持 该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

### 1. 属性，适用Bar、Circle、Pie于进度组件:

| 名称     | 类型   |  必填    | 平台 | HarmonyOS平台支持 | 描述  |
|--------|---------|-------|--------|-----|-----------------|
| animated                       |  boolean | No       | All      | Yes               | 是否为“进度”添加动画。                            |
| indeterminate                  |  boolean | No       | All      | Yes               | 如果设置为true，则指示器将旋转并且“progress”将被忽略。 |
| indeterminateAnimationDuration |  number  | No       | All      | Yes               | 当设置indeterminate时，以毫秒为单位设置动画持续时间。          |
| progress                       |  number  | No       | All      | Yes               | 指标所显示的进度。0和1之间的数字。  |
| color                          |  string  | No       | All      | Yes               | 指示灯的填充颜色。                                                |
| unfilledColor                  |  string  | No       | All      | Yes               | 剩余进度的颜色。                                            |
| borderWidth                    |  number  | No       | All      | Yes               | 外边框的宽度，设置为“0”以移除。                                |
| borderColor                    |  string  | No       | All      | Yes               | 外边框的颜色。                                                     |

### 2. `Progress.Bar`:

| 名称     | 类型   |  必填    | 平台 | HarmonyOS平台支持 | 描述  |
|--------|---------|-------|--------|-----|-----------------|
| width           |  number \| null                  | No       | All      | Yes               | 进度条的全宽度，设置为‘ null ’以使用自动伸缩大小。 |
| height          |  number                          | No       | All      | Yes               | 进度条的高度。                                                 |
| borderRadius    |  number                          | No       | All      | Yes               | 圆角，设置为‘ 0 ’禁用。                                   |
| useNativeDriver |  boolean                         | No       | All      | Yes               | 动画使用原生驱动。                                       |
| animationConfig |  function                        | No       | All      | Yes               | 传入‘ Animated ’函数的配置。                            |
| animationType   |  'decay' \| 'timing' \| 'spring' | No       | All      | Yes               | 动画类型：`decay`， `timing`, `spring`。   |

### 3. `Progress.Circle`:

| 名称     | 类型   |  必填    | 平台 | HarmonyOS平台支持 | 描述  |
|--------|---------|-------|--------|-----|-----------------|
| size             |  number                             | No       | All      | Yes               | 圆的直径。|
| endAngle         |  number                             | No       | All      | Yes               | 确定圆的endAngle。一个介于0和1之间的数字。最终的角度将是数字乘以2π|
| thickness        |  number                             | No       | All      | Yes               | 内圆的厚度。|
| showsText        |  boolean                            | No       | All      | Yes               | 是否显示当前进度的文本表示。           |
| formatText       |  function                           | No       | All      | Yes               | 返回要显示文本表示的字符串的一个函数。     |
| textStyle        |  TextStyle                          | No       | All      | Yes               | 进度文本的样式，默认与circle相同的`color`， `fontSize`与`size` prop成比例。|
| allowFontScaling |  boolean                            | No       | All      | Yes               | 是否遵守设备字体比例设置。 |
| direction        |  'clockwise' \| 'counter-clockwise' | No       | All      | Yes               | 圆的方向顺时针或逆时针。                 |
| strokeCap        |  'butt' \| 'square' \| 'round'      | No       | All      | Yes               | 圆形的笔画样式为‘ butt ’， ‘ square ’或‘ round ’。|
| fill             |  string                             | No       | All      | Yes               | 填充内圆的颜色。|

### 4. `Progress.Pie`:

| 名称     | 类型   |  必填    | 平台 | HarmonyOS平台支持 | 描述  |
|--------|---------|-------|--------|-----|-----------------|
| size | number | No       | All      | Yes               | 饼图的直径。 |

### 5. `Progress.CircleSnail`:

| 名称     | 类型   |  必填    | 平台 | HarmonyOS平台支持 | 描述  |
|--------|---------|-------|--------|-----|-----------------|
| animating        | boolean                            | No       | All      | Yes               | 是否有圆形动画                                                           |
| hidesWhenStopped | boolean                            | No       | All      | Yes               | 是否需要在动画结束时移除圆。                                     |
| size             | number                             | No       | All      | Yes               | 圆的直径。                                                                 |
| color            | string \| string[]                 | No       | All      | Yes               | 圆圈的颜色,使用一组颜色的彩虹效果。                           |
| thickness        | number                             | No       | All      | Yes               | 圆的厚度。                                                                 |
| duration         | number                             | No       | All      | Yes               | 动画持续时间。                                                                   |
| spinDuration     | number                             | No       | All      | Yes               | 自旋(轨道)动画的持续时间。                                                    |
| strokeCap        | 'butt' \| 'square' \| 'round'      | No       | All      | Yes               | 圆形的笔画样式为‘ butt ’， ‘ square ’或‘ round ’。                            |
| direction        | 'clockwise' \| 'counter-clockwise' | No       | All      | Yes               | 圆旋转的方向，“顺时针”或“逆时针”（默认）。 |


## 遗留问题

- [x] 已解决：1、Progress.Circle 中的属性 fill 在 HarmonyOS 上默认显示黑色和默认无色不一致，定位是 svg 的属性配置有问题，当前通过修改 Circle.js 中默认 fill 的属性进行规避，后续 svg 修复该问题[issue#6](https://github.com/react-native-oh-library/react-native-svg/issues/6)后，修改的代码会移除。

- [x] 已解决：2、Progress.Circle中的属性color, unfilledColor,borderWith,borderColor中圆的颜色，在进行静态配置的时候颜色显示正常，在使用Button进行动态改变的时候，中间的圆会显示黑色和默认的颜色不一致，定位是svg的属性配置有问题，当前通过修改Circle.js中默认fill的属性进行规避，后续 svg 修复该问题[issue#7](https://github.com/react-native-oh-library/react-native-svg/issues/7)后，修改的代码会移除。

- [x] 已解决：3、Progress.pie中的属性color,borderWith,borderColor中内圆的颜色，在进行静态配置的时候颜色显示正常，在使用Button进行动态改变的时候，中间的圆会显示黑色和默认的颜色不一致，定位是svg的属性有问题，pie传入给svg的值是正常的，svg处理逻辑有问题，修改svg修复该问题[issue#8](https://github.com/react-native-oh-library/react-native-svg/issues/8)

## 其他
  
## 目录结构
````
/rntpc_react-native-progress  # 项目根目录
├── example  # 示例代码目录 
├── Shapes  # 组件功能实现代码
│    └─ Arc.js  
│    └─ Circle.js  
│    └─ Sector.js  
├── index.js  # 入口文件
├── Bar.js  # 条形进度条组件
├── Circle.js  # 圆形进度条组件
├── CircleSnail.js  # 蜗牛形进度条组件
├── Pie.js  # 饼图进度条组件
├── README.md  # 中文安装使用方法
├── README_en.md  # 英文安装使用方法
├── package.json  # 包配置             
````
  
## 贡献代码

使用过程中发现任何问题都可以提交 [Issue](https://gitcode.com/openharmony-sig/rntpc_react-native-progress/issues)，当然，也非常欢迎提交 [PR](https://gitcode.com/openharmony-sig/rntpc_react-native-progress/pulls) 。
  
## 开源协议

本项目基于 [The MIT License(MIT)](https://github.com/oblador/react-native-progress/blob/master/LICENSE) ，请自由地享受和参与开源。
