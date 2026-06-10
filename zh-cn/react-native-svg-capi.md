> 文档模板：v0.4.1

# <center>react-native-svg(CAPI)</center>

本项目基于 [react-native-svg](https://github.com/software-mansion/react-native-svg) 开发。

| 三方库名称    | 三方库版本    | 发布信息     | 支持RN版本    | Autolink     | 编译API版本     | 社区基线版本    | npm地址                |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-svg | ~ 15.12.0-0.61.1 | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-svg/releases) | 0.61.* | 否 | API15+ | 15.12.0 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-svg) |

## 简介

react-native-svg 是 React Native 生态中标准、跨平台、原生渲染的 SVG（可缩放矢量图形）库，用于在 App 里直接绘制矢量图形、图标、图表与动画，缩放不失真、体积小、可动态改色。。<br/>

## 下载安装

使用RNOH0.61框架的工程需要根据该文档配置，RNOH0.61框架指导文档：https://gitcode.com/CPF-RN/usage-docs/blob/br_rnoh0.61/zh-cn/rnoh0.61_usage.md

进入到工程目录并输入以下命令：

**npm**

```bash
npm install react-native-svg@15.12.0
npm install @react-native-ohos/react-native-svg
```

**yarn**

```bash
yarn add react-native-svg@15.12.0
yarn add @react-native-ohos/react-native-svg
```
## Link

|                                      | 是否支持autolink | RN框架版本 |
|----------------------------|-----------------|------------|
| ~ 15.12.0-0.61.1            |  No              |  0.61     |

使用AutoLink的工程需要根据该文档配置，Autolink框架指导文档：https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

首先需要使用 DevEco Studio 打开项目里的 HarmonyOS 工程 `harmony`。

### 1. Overrides RN SDK

为了让工程依赖同一个版本的 RN SDK，需要在工程根目录的 `oh-package.json5` 添加 overrides 字段，指向工程需要使用的 RN SDK 版本。替换的版本既可以是一个具体的版本号，也可以是一个模糊版本，还可以是本地存在的 HAR 包或源码目录。

关于该字段的作用请阅读[官方说明](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides-V5/ide-oh-package-json5-V5#zh-cn_topic_0000001792256137_overrides)

```json
{
  "overrides": {
    "@rnoh/react-native-openharmony": "^0.72.38" // ohpm 在线版本
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony.har" // 指向本地 har 包的路径
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony" // 指向源码路径
  }
}
```

### 2. 引入原生端代码

目前有两种方法：

- 通过 har 包引入；
- 直接链接源码。

方法一：通过 har 包引入（推荐）

> [!TIP] har 包位于三方库安装路径的 `harmony` 文件夹下。

打开 `entry/oh-package.json5`，添加以下依赖

```json
"dependencies": {
    "@react-native-ohos/react-native-svg": "file:../../node_modules/@react-native-ohos/react-native-svg/harmony/svg.har"
  }
```

点击右上角的 `sync` 按钮

或者在命令行终端执行：

```bash
cd entry
ohpm install
```

方法二：直接链接源码

> [!TIP] 如需使用直接链接源码，请参考[直接链接源码说明](/link-source-code.md)

### 3. 配置 CMakeLists 和引入 SVGPackage

>  [!TIP] 版本 v15.0.2 及以上需要

打开 `entry/src/main/cpp/CMakeLists.txt`，添加：

```diff
+ set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")

# RNOH_BEGIN: manual_package_linking_1
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-svg/src/main/cpp" ./svg)
# RNOH_END: manual_package_linking_1

# RNOH_BEGIN: manual_package_linking_2
+ target_link_libraries(rnoh_app PUBLIC rnoh_svg)
# RNOH_END: manual_package_linking_2
```

打开 `entry/src/main/cpp/PackageProvider.cpp`，添加：

```diff
#include "RNOH/PackageProvider.h"
#include "generated/RNOHGeneratedPackage.h"
+ #include "SVGPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
        std::make_shared<RNOHGeneratedPackage>(ctx),
+       std::make_shared<SVGPackage>(ctx),
    };
}
```

### 4. 在 ArkTs 侧引入 SvgPackage

打开 `entry/src/main/ets/RNPackagesFactory.ts`，添加：

```diff
  ...
+ import { SvgPackage } from '@react-native-ohos/react-native-svg/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
+   new SvgPackage(ctx),
  ];
}
```

### 运行

点击右上角的 `sync` 按钮

或者在命令行终端执行：

```bash
cd entry
ohpm install
```

然后编译、运行即可。

### 在 ArkTs 侧引入和注册字体文件(非必选配置项，该模块始终需要手动配置)

> [!TIP] 本项非必配项，当使用 Text 组件的 fontFamily 属性指定字体时才需配置

步骤一：
    复制字体文件到  `entry/src/main/resources/rawfile/assets/fonts` 目录下(如使用了外部字体文件，需要将*.ttf文件复制过来)

步骤二：
    打开 `entry/src/main/ets/pages/Index.ets`，添加以下代码


    const fonts: Record<string, Resource> = {
        "Noto Sans Pau Cin Hau": $rawfile("assets/fonts/Noto Sans Pau Cin Hau.ttf") ,
        "NotoSansVai-Regular": $rawfile("assets/fonts/NotoSansVai-Regular.ttf") ,
        "HarmonyOS_Sans_Condensed_Regular_Italic": $rawfile("assets/fonts/HarmonyOS_Sans_Condensed_Regular_Italic.ttf")
        "HarmonyOS_Sans_Digit_Medium": $rawfile("assets/fonts/HarmonyOS_Sans_Digit_Medium.ttf")
    }
    
    @Entry
    @Component
    struct Index {
        //...
        build() {
            Column(){
                //...
    
                //注册字体文件
                RNApp({
                rnInstanceConfig: {
                    //...
                    fontResourceByFontFamily: fonts
                },
                //...
            }
            
        }
        //...
    }

## 约束与限制

### 兼容性

本文档内容基于以下版本验证通过：

1. RNOH: 0.61; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

## 使用示例

下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名为 'react-native-svg'。

```javascript
import React from 'react';
import { StyleSheet,SafeAreaView } from 'react-native';
import { Svg,Path } from 'react-native-svg';

export default function App() {
  return (
    <SafeAreaView style={styles.container}>
      <Svg width="100" height="100">
        <Path d="M90 0 L0 180 L180 180 Z" fill="red" />
      </Svg>
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  container: {
    flex:1,
    backgroundColor: 'grey',
  },
});
```

## 使用说明

### Pattern，Rect 使用
```javascript
import {Pattern, Rect} from 'react-native-svg';

const MyPattern = () => {
  return (
    <Pattern id="myPattern" patternUnits="userSpaceOnUse" width="30" height="6">
      <Rect x={0} y={0} height={4} width={30} rx={2} ry={2} fill={'#D38600'} />
    </Pattern>
  );
};
```

### G, Circle 使用
```javascript
import {G, Circle, Pattern, Rect} from 'react-native-svg';

const SvgCompont = () => {
  return (
    <G id="shape">
      <Circle cx="100" cy="100" r="50" stroke="black" />
    </G>
  );
};
```

### Pattern，Rect 使用
```javascript
import {Pattern, Rect} from 'react-native-svg';
import {useState} from 'react';

const MyPattern = () => {
  return (
    <Pattern id="myPattern" patternUnits="userSpaceOnUse" width="30" height="6">
      <Rect x={0} y={0} height={4} width={30} rx={2} ry={2} fill={'#D38600'} />
    </Pattern>
  );
};
```

### Stop, LinearGradient 使用
```javascript
import {Stop, LinearGradient} from 'react-native-svg';
areaGradientComponent: () => (
	<LinearGradient id="ggrd" x1="0" y1="0" x2={'0'} y2={'1'}>
		<Stop offset="0" stopColor={'blue'} />
		<Stop offset="1" stopColor={'yellow'} />
	</LinearGradient>
),
```

### Svg，Circle 使用
```javascript
import Svg, {Circle, Text as SvgText} from 'react-native-svg';
<Svg
  key={index}
  width={innerComponentWidth}
  height={innerComponentHeight}>
  <Circle
	cx={innerComponentWidth / 2}
	cy={innerComponentHeight / 2}
	r={
	  (Math.min(innerComponentWidth, innerComponentHeight) /
		2) *
	  0.8
	}
	fill="rgba(255,255,255,0.7)"
	stroke="gray"
	strokeWidth={1}
  />
</Svg>

...

externalLabelComponent={item => (
  <SvgText>{item?.label}</SvgText>
)}
				
externalLabelComponent2={
  isExternalLabelComponent
	? item => <SvgText>{item?.icon}</SvgText>
	: undefined
}

```

### Path 使用
```javascript
import {Svg,Path,Circle} from 'react-native-svg';
pieInnerComponent: () => {
  return (
	<Path
	  strokeLinecap="round"
	  stroke="red"
	  strokeWidth="8"
	  d="M5 8 l40 0"
	/>
  );
},
```

## 接口说明

详细请查看 [react-native-svg 的文档介绍](https://github.com/software-mansion/react-native-svg/blob/main/USAGE.md)

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

**Svg**：绘制组件的父组件

| 名称                           | 参数类型          | 必填          | 平台   | HarmonyOS平台支持    | 描述 |
| :-----------------: | :------------------: | :-------------: | :------: | :------: | :---------------: |
| width | number| string | Yes | All | Yes | 组件宽度 |
| height | number| string | Yes | All | Yes | 组件高度 |
| viewBox | string | No | All | Yes | 组件视区 |
| color | string | No | All | Yes | 颜色 |
| title | string | No | All | Yes | 组件标题名 |
| preserveAspectRatio | string | No | All | Yes | 是否强制进行统一缩放 |
| style | object | No | All | Yes | 用于控制组件的视觉外观和布局 |

**G**：该元素是用于对其他 SVG 元素进行分组的容器

| 名称                           | 参数类型          | 必填          | 平台   | HarmonyOS平台支持    | 描述 |
| :-----: | :---------: | :-------------: | -------- | -------- | ----------------- |
| opacity | number| string | No | All | Yes | 透明度 |

**Path**： 路径绘制组件，根据绘制路径生成封闭的自定义形状

| 名称                           | 参数类型          | 必填          | 平台   | HarmonyOS平台支持    | 描述 |
| :-----: | :------------------: | :----: | -------- | -------- | ----------------- |
| d | string | Yes | All | Yes | 路径绘制的命令字符串 |
| opacity | number | No | All | Yes | 透明度 |

**Rect**： 矩形绘制组件，根据角位置和宽高生成矩形形状

| 名称                           | 参数类型          | 必填          | 平台   | HarmonyOS平台支持    | 描述 |
| :-----: | :---------------: | :-------------: | -------- | -------- | ----------------- |
| x | number| string | No | All | Yes | 在 x 轴上平移距离 |
| y | number| string | No | All | Yes | 在 y 轴上平移距离 |
| width | number| string | Yes | All | Yes | 元素宽度 |
| height | number| string | Yes | All | Yes | 元素高度 |
| rx | number| string | No | All | Yes | 定义 x 轴上的半径 |
| ry | number| string | No | All | Yes | 定义 y 轴上的半径 |
| opacity | number| string | No | All | Yes | 透明度 |

**Image**： 图像元素，支持 JPEG、PNG 格式

> [!WARNING]
>
> 注： Image 依赖 Canary3 Sp2 以上版本的 SDK 和 ROM。

| 名称       | 参数类型          | 必填          | 平台   | HarmonyOS平台支持    | 描述 |
| :--------: | :-------------: | :-------------: | -------- | -------- | -------------- |
| x | number| string | No | All | Yes | 在 x 轴上平移距离 |
| y | number| string | No | All | Yes | 在 y 轴上平移距离 |
| width | number| string | Yes | All | Yes | 元素宽度 |
| height | number| string | Yes | All | Yes | 元素高度 |
| href | source| string | Yes | All | Yes | 图像资源引用 |
| xlinkHref | RNImageProps ['source'] | string | No | All | Yes | 用于指定要嵌入的图像的 URL |
| preserveAspectRatio | string | No | All | Yes | 控制在给定的容器尺寸内如何保持图像的宽高比 |
| opacity | source| string | No | All | Yes | 透明度 |

**Circle**： 圆绘制组件，基于圆心和半径生成圆形形状

| 名称       | 参数类型          | 必填          | 平台   | HarmonyOS平台支持    | 描述 |
| :-----: | :-------------------: | :-------------: | -------- | -------- | ----------------- |
| r | number| string | Yes | All | Yes | 圆半径 |
| cx | number| string | No | All | Yes | 圆心在 x 轴上平移距离 |
| cy | number| string | No | All | Yes | 圆心在 y 轴上平移距离 |
| opacity | number | No | All | Yes | 透明度 |

**Polygon**： 多边形绘制组件，用于创建至少包含三条边的图形

| 名称       | 参数类型          | 必填          | 平台   | HarmonyOS平台支持    | 描述 |
| :-----: | :----------------------------: | :------------: | -------- | -------- | ----------------- |
| points | string| array | Yes | All | Yes | 定义多边形每个角的 x 和 y 坐标 |
| opacity | number | No | All | Yes | 透明度 |

**Polyline**： 多段线组件，用于创建一条线段构成的轨迹

| 名称       | 参数类型          | 必填          | 平台   | HarmonyOS平台支持    | 描述 |
| :-----: | :------------------------------: | :------------: | -------- | -------- | ----------------- |
| points | string| array | Yes | All | Yes | 定义多段线每个端点的 x 和 y 坐标 |
| opacity | number | No | All | Yes | 透明度 |

**Defs**：该元素是用于对其他 SVG 元素进行分组的容器

> 注： 该组件无属性

| 名称       | 参数类型          | 必填          | 平台   | HarmonyOS平台支持    | 描述 |
| :--: | :---------: | :--: | -------- | -------- | ----------------- |
|  /   |      Yes      |  /   | /        | All      | /                |

**LinearGradient**：用于定义线性渐变

| 名称       | 参数类型          | 必填          | 平台   | HarmonyOS平台支持    | 描述 |
| :---------------: | :------------------------------------: | :-------------------------------------: | -------- | -------- | ----------------- |
| x1 | number| string | No | All | Yes | 在 x 轴上平移距离 |
| y1 | number| string | No | All | Yes | 在 y 轴上平移距离 |
| x2 | number| string | No | All | Yes | 在 x 轴上平移距离 |
| y2 | number| string | No | All | Yes | 在 y 轴上平移距离 |
| gradientUnits | 'userSpaceOnUse' | 'objectBoundingBox' | No | All | Yes | 指定元素属性使用的坐标系 |
| gradientTransform | ColumnMajorTransformMatrix | string | No | All | Yes | 指定从元素当前坐标系到目标坐标系的转换 |

**RadialGradient**：用于定义线性渐变

> [!WARNING]
>
> 注： RadialGradient 依赖 Canary3 Sp2 以上版本的 SDK 和 ROM。

| 名称       | 参数类型          | 必填          | 平台   | HarmonyOS平台支持    | 描述 |
| :---------------: | :------------------------------------: | :-------------------------------------: | -------- | -------- | ----------------- |
| fx | number| string | No | All | Yes | 起始圆的 x 轴坐标 |
| fy | number| string | No | All | Yes | 起始圆的 y 轴坐标 |
| rx | number| string | No | All | Yes | 终止椭圆的 x 轴半径 |
| ry | number| string | No | All | Yes | 终止椭圆的 y 轴半径 |
| cx | number| string | No | All | Yes | 终止圆的 x 轴坐标 |
| cy | number| string | No | All | Yes | 终止圆的 y 轴坐标 |
| r | number| string | No | All | Yes | 终止圆的半径 |
| gradientUnits | 'userSpaceOnUse' | 'objectBoundingBox' | No | All | Yes | 指定元素属性使用的坐标系 |
| gradientTransform | ColumnMajorTransformMatrix | string | No | All | Yes | 指定从元素当前坐标系到目标坐标系的转换 |

**Stop**：定义渐变上的颜色坡度

| 名称       | 参数类型          | 必填          | 平台   | HarmonyOS平台支持    | 描述 |
| :---------: | :------------: | :----: | -------- | -------- | ----------------- |
| stopColor | string | No | All | Yes | 渐变色 |
| stopOpacity | string | No | All | Yes | 渐变色透明度 |
| offset | string | No | All | Yes | 渐变色相对位置 |

**Mask**：定义 alpha 蒙版，用于将当前对象合成到背景中

| 名称       | 参数类型          | 必填          | 平台   | HarmonyOS平台支持    | 描述 |
| :--------------: | ------------------------- | ---------- | -------- | -------- | :---------------: |
| id | string | No | All | Yes | 唯一标识 |
| x | NumberProp | No | All | Yes | 左侧顶角横坐标 |
| y | NumberProp | No | All | Yes | 左侧顶角纵坐标 |
| width | NumberProp | No | All | Yes | 元素宽度 |
| height | NumberProp | No | All | Yes | 元素高度 |
| maskUnits | TMaskUnits | No | All | Yes | 定义 x,y,width,height 使用的坐标系，默认值为 objectBoundingBox，可以使用 objectBoundingBox|userSpaceOnUse |
| maskContentUnits | TMaskUnits | No | All | Yes | 定义内容使用的坐标系，默认值为 userSpaceOnUse，可以使用 objectBoundingBox|userSpaceOnUse |

**Use**：该元素可以重复使用 SVG 元素

| 名称       | 参数类型          | 必填          | 平台   | HarmonyOS平台支持    | 描述 |
| :-------: | :-------------------: | :-------------: | -------- | -------- | ----------------- |
| x | number| string | No | All | Yes | 在 x 轴上平移距离 |
| y | number| string | No | All | Yes | 在 y 轴上平移距离 |
| width | number| string | No | All | Yes | 元素宽度 |
| height | number| string | No | All | Yes | 元素高度 |
| href | source| string | Yes | All | Yes | 图像资源引用 |
| xlinkHref | string | No | All | Yes | 指定了一个 URI，该 URI 指向了 SVG 文档中定义的一个元素 |
| opacity | number| string | No | All | Yes | 透明度 |

**Ellipse**： 椭圆绘制组件，基于一个中心坐标以及它们的 x 半径和 y 半径

| 名称       | 参数类型          | 必填          | 平台   | HarmonyOS平台支持    | 描述 |
| :-----: | :-------------------: | :-------------: | -------- | -------- | ----------------- |
| cx | number| string | No | All | Yes | 圆心在 x 轴上平移距离 |
| cy | number| string | No | All | Yes | 圆心在 y 轴上平移距离 |
| rx | number| string | No | All | Yes | 定义 x 轴上的半径 |
| ry | number| string | No | All | Yes | 定义 y 轴上的半径 |
| opacity | number| string | No | All | Yes | 透明度 |

**ClipPath**：该元素定义一条剪切路径，可作为其他元素的 clipPath 属性的值

| 名称       | 参数类型          | 必填          | 平台   | HarmonyOS平台支持    | 描述 |
| :--: | :---------: | :--: | -------- | -------- | ----------------- |
| id | string | No | All | Yes | 元素的唯一标识符。 |

**Marker**：用于在绘制类组件上添加标记

| 名称       | 参数类型          | 必填          | 平台   | HarmonyOS平台支持    | 描述 |
| :-----------------: | :----------------------------------------------------: | :-------------: | -------- | -------- | ----------------- |
| id | string | Yes | All | Yes | 为元素分配唯一的名称 |
| viewBox | string | No | All | Yes | 视窗在用户空间中的位置和尺寸 |
| refX | number| string | No | All | Yes | 标记参考点的 x 坐标 |
| refY | number| string | No | All | Yes | 标记参考点的 y 坐标 |
| markerUnits | string | No | All | Yes | markerWidth 和 markerHeight 属性的坐标系以及标记的内容 |
| orient | string | No | All | Yes | 将标记放置在形状上的相应位置时如何旋转 |
| markerWidth | number| string | No | All | Yes | 表示标记进入的视窗的宽度 |
| markerHeight | number| string | No | All | Yes | 表示标记进入的视窗的高度 |

**Pattern**：用于定义一个图形对象，可以被引用以平铺重绘该图形对象以覆盖某个区域。

| 名称       | 参数类型          | 必填          | 平台   | HarmonyOS平台支持    | 描述 |
| :-----------------: | :-----------------------------------------------------------------------: | :-------------: | -------- | -------- | ----------------- |
| id | string | No | All | Yes | 为元素分配唯一的名称 |
| x | number| string | No | All | Yes | 标记参考点的 x 坐标 |
| y | number| string | No | All | Yes | 标记参考点的 y 坐标 |
| width | number| string | No | All | Yes | 表示标记进入的视窗的宽度 |
| height | number| string | No | All | Yes | 表示标记进入的视窗的高度 |
| patternUnits | string | No | All | Yes | 属性指示 pattern 元素的几何属性使用哪个坐标系。 |
| patternContentUnit | string | No | All | Yes | 属性指示 pattern 元素的几何属性使用哪个坐标系。 |
| patternTransform | string | No | All | Yes | 定义了应用于图案图块的变换定义的列表 |
| viewBox | string | No | All | Yes | 定义视窗在用户空间中的位置和尺寸 |
| preserveAspectRatio | string | No | All | Yes | 指示具有提供给定宽高比的 viewBox 的元素必须如何适应具有不同宽高比的视口。 |

**Symbol**：该元素用来定义一个图形模板对象，它可以用一个<use>元素实例化

| 名称       | 参数类型          | 必填          | 平台   | HarmonyOS平台支持    | 描述 |
| :-----------------: | :--------------------------: | :-------------: | -------- | -------- | ----------------- |
| id | string | Yes | All | Yes | 为元素分配唯一的名称 |
| viewBox | string | No | All | Yes | 定义视窗在用户空间中的位置和尺寸 |
| preserveAspectRatio | string | No | All | Yes | 指示具有提供给定宽高比的 viewBox 的元素必须如何适应具有不同宽高比的视口。 |

**Line**：SVG 基本形状，用于创建连接两点的线。

| 名称       | 参数类型          | 必填          | 平台   | HarmonyOS平台支持    | 描述 |
| :-----: | :--------------: | :-------------: | -------- | -------- | ----------------- |
| x1 | number| string | No | All | Yes | x 轴上线条的起点 |
| y1 | number| string | No | All | Yes | y 轴上的线的起点 |
| x2 | number| string | No | All | Yes | x 轴上的线的末端 |
| y2 | number| string | No | All | Yes | y 轴上的线的末端 |
| opacity | number| string | No | All | Yes | 透明度 |

**Text**：绘制由文本组成的图形元素

| 名称       | 参数类型          | 必填          | 平台   | HarmonyOS平台支持    | 描述 |
| :--------: | :------------------------------: | :-------------: | -------- | -------- | ----------------- |
| x | number|string | No | All | Yes | 文本基线起点的 x 坐标 |
| y | number|string | No | All | Yes | 文本基线起点的 y 坐标 |
| dx | number|string | No | All | Yes | 从前一个文本元素水平移动文本位置 |
| dy | number| string | No | All | Yes | 从前一个文本元素垂直移动文本位置 |
| rotate | array | No | All | Yes | 旋转每个单独字形的方向 |
| opacity | number | No | All | Yes | 透明度 |
| inlineSize | number | No | All | No | 水平或垂直尺寸 |
| alignmentBaseline| string | NO | ALL | Yes | 指定文本的对齐基线 |
| baselineShift | number| string | No | All | Yes | 设置垂直位置调整 |
| lengthAdjust | string | No | All | Yes | 调整文本以适应特定的布局约束 |
| textLength | number | No | All | Yes | 指定文本应该被渲染的长度 |

**TSpan**：绘制文本或 Text 内的子文本

| 名称       | 参数类型          | 必填          | 平台   | HarmonyOS平台支持    | 描述 |
| :--------: | :------------------------------: | :-------------: | -------- | -------- | ----------------- |
| x | number|string | No | All | Yes | 文本基线起点的 x 坐标 |
| y | number|string | No | All | Yes | 文本基线起点的 y 坐标 |
| dx | number|string | No | All | Yes | 从前一个文本元素水平移动文本位置 |
| dy | number| string | No | All | Yes | 从前一个文本元素垂直移动文本位置 |
| rotate | array | No | All | Yes | 旋转每个单独字形的方向 |
| opacity | number | No | All | Yes | 透明度 |
| inlineSize | number | No | All | Yes | 水平或垂直尺寸 |

**TextPath**：若要沿路径形状呈现文本，将文本括在具有 href 属性的 TextPath 元素中，并引用 Path 元素。

| 名称       | 参数类型          | 必填          | 平台   | HarmonyOS平台支持    | 描述 |
| :---------: | :--------------------------------: | :-------------: | -------- | -------- | ----------------- |
| href | string | No | All | No | 用于呈现文本的路径或基本形状的 URL |
| xlinkHref | string | No | All | No | 用于呈现文本的路径或基本形状的 URL |
| method | string | No | All | No | 沿路径渲染各个字形的方法 |
| spacing | string | No | All | No | 绘制字符之间的间距 |
| side | string | No | All | No | 文本应呈现在路径的哪一侧 |
| midLine | string | No | All | No | 中线 |
| startOffset | number| string | No | All | No | 文本开始被沿着路径绘制时的偏移量 |

**SvgAst**：该组件通过传入 ast 来渲染出 svg

| 名称       | 参数类型          | 必填          | 平台   | HarmonyOS平台支持    | 描述 |
| :------: | :--------------------------: | :------: | :------: | :------: | :---------------: |
| ast | JsxAST | Yes | All | Yes | 解析 svg 字符串得到的 ast 树 |
| override | object | No | All | Yes | 覆盖 svg 样式，如宽高 |

**SvgFromUri**：该组件通过传入 uri 地址来渲染出 svg

| 名称       | 参数类型          | 必填          | 平台   | HarmonyOS平台支持    | 描述 |
| :------: | :-------------------: | :------: | :------: | :------: | :---------------: |
| uri | string | Yes | All | Yes | svg 资源地址 |
| override | object | No | All | Yes | 覆盖 svg 样式，如宽高 |

**SvgFromXml**：该组件通过传入字符串来渲染出 svg

| 名称       | 参数类型          | 必填          | 平台   | HarmonyOS平台支持    | 描述 |
| :------: | :-------------------: | :------: | :------: | :------: | :---------------: |
| xml | string | Yes | All | Yes | svg 代码的字符串 |
| override | object | No | All | Yes | 覆盖 svg 样式，如宽高 |

**SvgXml**：该组件通过传入字符串来渲染出 svg

| 名称       | 参数类型          | 必填          | 平台   | HarmonyOS平台支持    | 描述 |
| :------: | :-------------------: | :------: | :------: | :------: | :---------------: |
| xml | string | Yes | All | Yes | svg 代码的字符串 |
| override | object | No | All | Yes | 覆盖 svg 样式，如宽高 |

**SvgUri**：该组件通过传入 uri 地址来渲染出 svg

| 名称       | 参数类型          | 必填          | 平台   | HarmonyOS平台支持    | 描述 |
| :------: | :-------------------: | :------: | :------: | :------: | :---------------: |
| uri | string | Yes | All | Yes | svg 资源地址 |
| override | object | No | All | Yes | 覆盖 svg 样式，如宽高 |
| onError | function | No | All | Yes | 错误时触发 |
| onLoad | function | No | All | Yes | 加载成功后触发 |
| fallback | function | No | All | Yes | 加载中元素 |

**ForeignObject**：该元素可以嵌套非SVG内容到SVG中

| 名称       | 参数类型          | 必填          | 平台   | HarmonyOS平台支持    | 描述 |
| :----: | :---------------: | :-------------: | -------- | -------- | ----------------- |
| x | number| string | No | All | Yes | 在 x 轴上平移距离 |
| y | number| string | No | All | Yes | 在 y 轴上平移距离 |
| width | number| string | No | All | Yes | 元素宽度 |
| height | number| string | No | All | Yes | 元素高度 |
| SvgNodeCommonProps.opacity | number | No | All | Yes | 设置透明度 |
| SvgNodeCommonProps.matrix | Array<number> | No | All | Yes | 设置 transform 动画 |
| SvgNodeCommonProps.mask | string | No | All | Yes | 指定使用 Mask 元素实现遮罩效果 |
| SvgNodeCommonProps.clipPath| string | No | All | Yes | 指定、关联一条裁剪路径 |
| SvgNodeCommonProps.clipRule| string | No | All | Yes | 设置裁剪规则 |
| SvgRenderableCommonProps | object | No | All | No | Object |
| SvgGroupCommonProps | object | No | All | No | Object |

**公共属性**：

Common props 组件属性 HarmonyOS 侧支持情况

| 名称       | 参数类型   | 默认值      | 必填          | 平台   | HarmonyOS平台支持    | 标签支持描述 | 描述 |
| :--------------: | :-----------------------------------------: | :---------: | :-------: | :------: | :------: | :------:  | :------:  |
| fill                  | string             | #000     | No       | All      | Yes  | Circle、Ellipse、G、Path、Polygon、Polyline、Rect、Svg、TSpan、Text | 设置填充区域颜色                                               |
| fillOpacity           | number             | 1        | No       | All      | Yes  | Circle、Ellipse、G、Path、Polygon、Polyline、Rect、Svg、TSpan、Text | 设置填充区域透明度                                             |
| fillRule              | number             | 1        | No       | All      | Yes  | Path、Polygon、Polyline                                      | 设置填充规则                                                   |
| clipRule              | string             | evenodd  | No       | All      | Yes  | Path                                                         | 设置裁剪规则                                                   |
| clipPath              | string             | none     | No       | All      | Yes  | Rect                                                         | 指定、关联一条裁剪路径                                         |
| stroke                | string             | none     | No       | All      | Yes  | Circle、Ellipse、G、Line、Path、Polygon、Polyline、Rect、TSpan、Text | 设置边框颜色，不设置时，默认没有边框                           |
| strokeWidth           | number             | 1        | No       | All      | Yes  | Circle、Ellipse、G、Line、Path、Polygon、Polyline、Rect、TSpan、Text | 设置边框宽度                                                   |
| strokeOpacity         | number             | 1        | No       | All      | Yes  | Circle、Ellipse、G、Line、Path、Polygon、Polyline、Rect、TSpan、Text | 边框透明度                                                     |
| strokeDasharray       | number             | none     | No       | All      | Yes  | Circle、Ellipse、G、Line、Path、Polygon、Polyline、Rect、TSpan、Text | 用来描边的点划线的图案范式                                     |
| strokeDashoffset      | number             | 1        | No       | All      | Yes  | Circle、Ellipse、G、Line、Path、Polygon、Polyline、Rect、TSpan、Text | 指定了 dash 模式到路径开始的距离                              |
| strokeLinecap         | string             | butt     | No       | All      | Yes  | Line                                                         | 设置路径两端的形状                                             |
| strokeLinejoin        | string             | miter    | No       | All      | Yes  | Path、TSpan、Text                                            | 指明路径的转角处使用的形状                                     |
| strokeMiterlimit      | number             | 4        | No       | All      | No   |                                                              | 对斜接长度和 stroke-width 的比率设置极限值                    |
| vectorEffect          | string             | none     | No       | All      | Yes  | Circle、Ellipse、Path、Rect                                  | 指明绘制对象时要使用的矢量效果                                 |
| translate             | numberArray        | 0,0      | No       | All      | Yes  | Circle、Ellipse、G、Image、Line、Path、Polygon、Polyline、Rect、TSpan、Text | 设置位移                                                       |
| translateX            | number             | 0        | No       | All      | Yes  | Circle、Ellipse、G、Image、Line、Path、Polygon、Polyline、Rect、TSpan、Text | 设置 x 轴位移                                                  |
| translateY            | number             | 0        | No       | All      | Yes  | Circle、Ellipse、G、Image、Line、Path、Polygon、Polyline、Rect、TSpan、Text | 设置 y 轴位移                                                  |
| origin                | numberArray        | 0,0      | No       | All      | Yes  | Circle、Ellipse、G、Image、Line、Path、Polygon、Polyline、Rect、TSpan、Text | 更改一个元素变形的原点                                         |
| originX               | number             | 0        | No       | All      | Yes  | Circle、Ellipse、G、Image、Line、Path、Polygon、Polyline、Rect、TSpan、Text | 更改一个元素变形的原点 x 坐标（单独使用无效，需配合其他属性如 rotation 使用） |
| originY               | number             | 0        | No       | All      | Yes  | Circle、Ellipse、G、Image、Line、Path、Polygon、Polyline、Rect、TSpan、Text | 更改一个元素变形的原点 y 坐标（单独使用无效，需配合其他属性如 rotation 使用） |
| scale                 | numberArray        | 1，1     | No       | All      | Yes  | Circle、Ellipse、G、Image、Line、Path、Polygon、Polyline、Rect、TSpan、Text | 定义缩放大小                                                   |
| scaleX                | number             | 1        | No       | All      | Yes  | Circle、Ellipse、G、Image、Line、Path、Polygon、Polyline、Rect、TSpan、Text | 定义 x 轴缩放大小                                              |
| scaleY                | number             | 1        | No       | All      | Yes  | Circle、Ellipse、G、Image、Line、Path、Polygon、Polyline、Rect、TSpan、Text | 定义 y 轴缩放大小                                              |
| rotation              | number             | 0，0     | No       | All      | Yes  | Circle、Ellipse、G、Image、Line、Path、Polygon、Polyline、Rect、TSpan、Text | 设置旋转角度                                                   |
| x                     | number             | 0        | No       | All      | Yes  | Circle、Ellipse、G、Image、Line、Path、Polygon、Polyline、Rect、TSpan、Text | 标识一个 x 轴坐标                                              |
| y                     | number             | 0        | No       | All      | Yes  | Circle、Ellipse、G、Image、Line、Path、Polygon、Polyline、Rect、TSpan、Text | 标识一个 y 轴坐标                                              |
| transform<sup>changed in 15.13.0</sup> | string\|TransformArray | - | No | All | Yes | Circle、Ellipse、G、Image、Line、Path、Polygon、Polyline、Rect、TSpan、Text | 定义应用于元素及其子元素的变换规则列表, 小于15.13.0 版本，transform 属性类型仅支持string类型, 15.13.0 版本及以后版本，transform 属性同时支持string类型及Transform Object 数组 |
| marker                | string             | -        | No       | All      | Yes  | Line                                                         | 指定路径所有顶点的路标样式                                     |
| markerStart           | string             | -        | No       | All      | Yes  | Circle、Ellipse、Path、Rect                                  | 指定路径起点所采用的路标样式                                   |
| markerMid             | string             | -        | No       | All      | Yes  | Circle、Ellipse、Rect                                        | 指定路径中间顶点所采用的路标样式                               |
| markerEnd             | string             | -        | No       | All      | Yes  | Circle、Ellipse、Line、Path、Rect                            | 指定路径终点所采用的路标样式                                   |
| mask                  | string             | -        | No       | All      | Yes  | Circle、Rect                                                 | 给元素指定使用 Mask 元素实现遮罩效果                           |
| id                    | string             | -        | No       | All      | Yes  | ClipPath、Circle、Ellipse、G、LinearGradient、Mask、Marker、Rect、Pattern、Symbol、Path | 设置节点 id                                                    |
| opacity               | number             | 1        | No       | All      | Yes  | Circle、Ellipse、G、Image、Line、Path、Polygon、Polyline、Rect、TSpan、Text | 设置透明度                                                     |
| display               | string             | inline   | No       | All      | Yes  | Circle、Ellipse、Path、Polygon、Polyline、Rect                | 控制元素展示的方式                                             |
| pointerEvents         | string             |          | No       | All      | Yes  | Svg                                                          | 设置元素如何响应点击事件                                       |

FontProps 组件属性 HarmonyOS 侧支持情况

| 名称       | 参数类型   | 默认值         | 必填          | 平台   | HarmonyOS平台支持    | 标签支持描述 | 描述 |
| :-------------------: | :----------------------------------------------------------: | :----------------: | :-----: | :------: | :------: | ----------------- | ------------ |
| font                  | FontObject（对象） | none   | No       | All      | Partially | Text、TSpan | 设置一个用于文字布局的字体                                   |
| fontSize              | string        | medium | No       | All      | Yes       | Text、TSpan | 在多行布局环境中将多行文本设置为实线时，从基线到基线的字体大小 |
| fontWeight            | string        | normal | No       | All      | Yes       | Text、TSpan | 用于呈现文本的字形相对于同一字体族中的其他字体的粗度或亮度   |
| fontStyle             | string        | normal | No       | All      | Yes       | Text、TSpan | 指定文本渲染样式                                             |
| fontVariant           |               |        | No       | All      | No        |           | 设置文本字体变体                                             |
| fontStretch           | string        | normal | No       | All      | No        |           | 控制字体拉伸程度                                             |
| fontFamily            | string        | normal | No       | All      | Partially | Text、TSpan | 指定文本字体                                                 |
| textAnchor            | string        | start  | No       | All      | Yes       | Text、TSpan | 用于指定文本相对于其锚点的对齐方式                           |
| textDecoration        | string        | -      | No       | All      | No        |           | 设置文本装饰效果                                             |
| letterSpacing         | number        | 1      | No       | All      | Yes       | Text、TSpan | 设置字符间距或字母间距                                       |
| wordSpacing           | number        | 1      | No       | All      | Yes       | Text、TSpan | 设置英文单词之间的距离                                       |
| kerning               | number        | 0      | No       | All      | No        |           | 设置字符之间的间距                                           |
| fontFeatureSettings   | string        | normal | No       | All      | No        |           | 字体特性控制                                                 |
| fontVariantLigatures  | string        | normal | No       | All      | No        |           | 控制文本中连字                                               |
| fontVariationSettings | string        | normal | No       | All      | No        |           | 设置字体的宽度、高度、倾斜度等                               |

## 5. 静态方法

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

| 名称       | 参数类型          | 必填          | 平台   | HarmonyOS平台支持    | 描述 |
| :------------------: | :------------------------: | :------: | :------: | :------: | :---------------: |
| parse | function | No | All | Yes | 将 svg 字符串解析成 JsxAST |
| err<sup>15.0.x</sup> | function | No | All | Yes | 打印日志 |
| camelCase | function | No | All | Yes | 字符串首字母转成大写 |
| fetchText | function | No | All | Yes | 将 svg 字符串解析成 JsxAST |
## 遗留问题

- [ ] isPointInFill 判断点位坐标是否在fill上 未实现
- [ ] isPointInStroke 判断点位坐标是否在stroke上 未实现
- [ ] getTotalLength 获取总path的长度 未实现
- [ ] getPointAtLength 获取点位坐标在path上的信息 未实现
- [ ] getBBox 获取组件的边界信息 未实现
- [ ] getCTM 获取相对于父组件的matrix矩阵信息 未实现
- [ ] getScreenCTM 获取组件的matrix矩阵信息 未实现
- [ ] getRawResource 获取android中的资源文件 未实现
- [X] foreignObject 该组件允许 svg 使用外部组件 已实现
- [ ] filter 该组件可以为 SVG 图形添加各种视觉效果 未实现
- [ ] TextPath 功能href,xlinkHref,startOffset,method,spacing,midLine,side未实现
- [ ] Text,TSpan组件的rotate,fontFamily,wordSpacing属性 未实现 
- [ ] Xml 组件中引入 'react-native-svg/src/ReactNativeSVG' 社区库的 err 属性, 社区库此属性对外暴露 未实现 [#2845](https://github.com/software-mansion/react-native-svg/pull/2845)  


## 其他

## 目录结构
````
/react-native-svg  # 项目根目录
├── example  # 示例工程
├── harmony              # 鸿蒙适配代码
│    └─ svg.har          # har包
│    └─ svg/src/main/cpp                  # 鸿蒙适配核心代码
├── src              
│    └─ css      
│        └─ index.ets    # 鸿蒙适配代码入口     
├── README.md  # 安装使用方法
           
````

## 贡献代码

使用过程中发现任何问题都可以提交 [Issue](https://gitcode.com/CPF-RN/rntpc_react-native-svg/issues)，当然，也非常欢迎提交 [PR](https://gitcode.com/CPF-RN/rntpc_react-native-svg/pulls) 。

## 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/react-native-oh-library/react-native-svg/blob/harmony/LICENSE) ，请自由地享受和参与开源。