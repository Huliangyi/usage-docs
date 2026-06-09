> 文档模板：v0.4.1

# <center>@react-native-community/slider</center>

本项目基于 [react-native-slider](https://github.com/callstack/react-native-slider) 开发。

| 三方库名称    | 三方库版本    | 发布信息     | 支持RN版本    | Autolink     | 编译API版本     | 社区基线版本    | npm地址                |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/slider | ~ 5.0.1     | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-slider/releases) | 0.61.* | 否 | API12+ | 5.0.0 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/slider ) |


## 简介

react-native-slider 是一个滑块组件，能让用户通过拖拽在一个数值范围内进行选择。

## 下载安装

使用RNOH0.61框架的工程需要根据该文档配置，RNOH0.61框架指导文档：https://gitcode.com/CPF-RN/usage-docs/blob/br_rnoh0.61/zh-cn/rnoh0.61_usage.md

进入到工程目录并输入以下命令：

**npm**

```bash
npm install @react-native-ohos/slider
```

**yarn**

```bash

yarn add @react-native-ohos/slider
```

## Link

|                                      | 是否支持autolink | RN框架版本 |
|--------------------------------------|-----------------|------------|
| ~ 5.0.1                              |  No             |  0.61     |

使用AutoLink的工程需要根据该文档配置，Autolink框架指导文档：https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

首先需要使用 DevEco Studio 打开项目里的 HarmonyOS 工程 `harmony`。

### 1. Overrides RN SDK

为了让工程依赖同一个版本的 RN SDK，需要在工程根目录的 `oh-package.json5` 添加 overrides 字段，指向工程需要使用的 RN SDK 版本。替换的版本既可以是一个具体的版本号，也可以是一个模糊版本，还可以是本地存在的 HAR 包或源码目录。

关于该字段的作用请阅读[官方说明](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides-V5/ide-oh-package-json5-V5#zh-cn_topic_0000001792256137_overrides)

```json
{
  "overrides": {
    "@rnoh/react-native-openharmony": "^0.77.64" // ohpm 在线版本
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
    "@react-native-ohos/slider": "file:../../node_modules/@react-native-ohos/slider/harmony/slider.har"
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

### 3. 配置 CMakeLists 和引入 SliderPackge

打开 `entry/src/main/cpp/CMakeLists.txt`，添加：

```diff
project(rnapp)
cmake_minimum_required(VERSION 3.4.1)
set(CMAKE_SKIP_BUILD_RPATH TRUE)
set(RNOH_APP_DIR "${CMAKE_CURRENT_SOURCE_DIR}")
set(NODE_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../../../node_modules")
+ set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")
set(RNOH_CPP_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../../../../../../react-native-harmony/harmony/cpp")
set(LOG_VERBOSITY_LEVEL 1)
set(CMAKE_ASM_FLAGS "-Wno-error=unused-command-line-argument -Qunused-arguments")
set(CMAKE_CXX_FLAGS "-fstack-protector-strong -Wl,-z,relro,-z,now,-z,noexecstack -s -fPIE -pie")
set(WITH_HITRACE_SYSTRACE 1) # for other CMakeLists.txt files to use
add_compile_definitions(WITH_HITRACE_SYSTRACE)

add_subdirectory("${RNOH_CPP_DIR}" ./rn)

# RNOH_BEGIN: manual_package_linking_1
add_subdirectory("../../../../sample_package/src/main/cpp" ./sample-package)
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/slider/src/main/cpp" ./slider)
# RNOH_END: manual_package_linking_1

file(GLOB GENERATED_CPP_FILES "./generated/*.cpp")

add_library(rnoh_app SHARED
    ${GENERATED_CPP_FILES}
    "./PackageProvider.cpp"
    "${RNOH_CPP_DIR}/RNOHAppNapiBridge.cpp"
)
target_link_libraries(rnoh_app PUBLIC rnoh)

# RNOH_BEGIN: manual_package_linking_2  
target_link_libraries(rnoh_app PUBLIC rnoh_sample_package)
+ target_link_libraries(rnoh_app PUBLIC rnoh_slider)
# RNOH_END: manual_package_linking_2
```

打开 `entry/src/main/cpp/PackageProvider.cpp`，添加：

```diff
#include "RNOH/PackageProvider.h"
#include "SamplePackage.h"
+ #include "SliderPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
      std::make_shared<SamplePackage>(ctx),
+     std::make_shared<SliderPackage>(ctx)
    };
}
```

### 4. 在 ArkTs 侧引入 slider 组件

找到 **function buildCustomComponent()**，一般位于 `entry/src/main/ets/pages/index.ets` 或 `entry/src/main/ets/rn/LoadBundle.ets`，添加：

```diff
  ...
+ import { RNCSlider, SLIDER_TYPE } from "@react-native-ohos/slider"

@Builder
export function buildCustomRNComponent(ctx: ComponentBuilderContext) {
  ...
+ if (ctx.componentName === SLIDER_TYPE) {
+   RNCSlider({
+     ctx: ctx.rnComponentContext,
+     tag: ctx.tag,
+   })
+ }
 ...
}
```

> [!TIP] 本库使用了混合方案，需要添加组件名。

在`entry/src/main/ets/pages/index.ets` 或 `entry/src/main/ets/rn/LoadBundle.ets` 找到常量 `arkTsComponentNames` 在其数组里添加组件名

```diff
const arkTsComponentNames: Array<string> = [
  SampleView.NAME,
  GeneratedSampleView.NAME,
  PropsDisplayer.NAME,
+ SLIDER_TYPE
  ];
```

### 运行

点击右上角的 `sync` 按钮

或者在命令行终端执行：

```bash
cd entry
ohpm install
```

然后编译、运行即可。

## 约束与限制

### 兼容性

本文档内容基于以下版本验证通过：

1. RNOH: 0.61; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
  
## 使用示例
下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名不变。

```javascript
import Slider from "@react-native-community/slider"
import { View } from 'react-native'

export default function SliderExample() {
    return (
        <View style={{ backgroundColor: 'red', width: 200, height: 100 }}>
            <Slider
                style={{ width: 200, height: 40 }}
                minimumValue={0}
                maximumValue={1}
                minimumTrackTintColor="#FFFFFF"
                maximumTrackTintColor="#000000"
            />
        </View>
    );
};

```

### Slider组件属性

| 名称 |  参数类型 | 必填 | 平台 | HarmonyOS平台支持 |描述 |
| ----------------------- | ------------------------ | -------------------------------------------- | ---- | ------------ | ----------------- |
| `style`         |  View.style  | 否   | 所有平台 | 是       |用于设置 `Slider` 的样式和布局。详见 `StyleSheet.js` 和 `ViewStylePropTypes.js`。    |
| `disabled`      |  bool    | 否   | 所有平台 | 是     |如果为 true，用户将无法移动滑块。<br/>默认值为 false。 |
| `maximumValue`      |  number      | 否   | 所有平台 | 是       |滑块的初始最大值。<br/>默认值为 1。                      |
| `minimumTrackTintColor` |  [color](https://reactnative.dev/docs/colors) | 否   | 所有平台 | 是       |滑块按钮左侧轨道的颜色。<br/>在 iOS 上覆盖默认的蓝色渐变图像。  |
| `minimumValue`      |  number      | 否   | 所有平台 | 是       |滑块的初始最小值。<br/>默认值为 0。       |
| `lowerLimit`        |  number      | 否   | Android, iOS | 是      |滑动下限。用户将无法滑到该限制以下。              |
| `upperLimit`        |  number      | 否   | Android, iOS | 是        |滑动上限。用户将无法滑到该限制以上。              |
| `onSlidingStart`    |  function    | 否   | 所有平台 | 是       |用户开始拖动滑块时调用的回调函数。<br/>初始值作为参数传递给回调处理函数。       |
| `onSlidingComplete`     |  function    | 否   | 所有平台 | 是       |用户释放滑块时调用的回调函数，无论值是否已更改。<br/>当前值作为参数传递给回调处理函数。    |
| `onValueChange`     | function    | 否   | 所有平台 | 是       |用户拖动滑块时持续调用的回调函数。| 
| `step`          |  number      | 否   | 所有平台 | 是       |滑块的步长值。该值应在 0 到 (maximumValue - minimumValue) 之间。默认值为 0。<br/>在 Windows 操作系统上，默认值为滑块范围（从 `minimumValue` 到 `maximumValue`）的 1%。       |
| `maximumTrackTintColor` |  [color](https://reactnative.dev/docs/colors) | 否   | 所有平台 | 是       |滑块按钮右侧轨道的颜色。<br/>在 iOS 上覆盖默认的灰色渐变图像。        |
| `value`         | number      | 否   | 所有平台 | 是       |表示滑块值的只写属性。可用于以编程方式控制滑块拇指的位置。在开始时输入一次仍作为初始值。以编程方式更改值不会触发任何事件。<br/>该值应在 minimumValue 和 maximumValue 之间，默认值分别为 0 和 1。默认值为 0。<br/>_这不是受控组件_，不需要在拖动过程中更新值。 | 
| `tapToSeek`         |  bool    | 否   | iOS      | 否        |允许点击滑块轨道来设置拇指位置。<br/>在 iOS 上默认为 false。在 Android 或 Windows 上无效。       |
| `inverted`      | bool    | 否   | 所有平台 | 是       |反转滑块的方向。<br/>默认值为 false。  | 
| `vertical`      | bool    | 否   | Windows      | 是       |如果设置为 `true`，则将滑块方向更改为垂直。<br/>默认值为 false。   | 
| `thumbTintColor`    | [color](https://reactnative.dev/docs/colors) | 否   | Android      | 是       |前景滑块手柄的颜色。<br/>**注意：** 此属性将覆盖设置的 `thumbImage` 属性，这意味着如果同时设置了 `thumbImage` 和 `thumbTintColor`，用于拇指的图像可能无法正确显示！|
| `maximumTrackImage`     |  Image<br/>.propTypes<br/>.source         | 否   | iOS      | 否        |分配最大轨道图像。仅支持静态图像。图像的最左侧像素将被拉伸以填充轨道。              |
| `minimumTrackImage`     |  Image<br/>.propTypes<br/>.source         | 否   | iOS      | 否        |分配最小轨道图像。仅支持静态图像。图像的最右侧像素将被拉伸以填充轨道。             |
| `thumbImage`        | Image<br/>.propTypes<br/>.source         | 否   | 所有平台 | 是       |为拇指设置图像。仅支持静态图像。需要是本地或网络图像的 URI；不支持 base64 编码的 SVG。     | 
| `trackImage`        |  Image<br/>.propTypes<br/>.source         | 否   | iOS      | 否        |为轨道分配单个图像。仅支持静态图像。图像的中心像素将被拉伸以填充轨道。         |
| `ref`           |  MutableRefObject                     | 否   | web      | 否        |引用对象。 |
| `View`          |          |      |      |  |[继承的 `View` 属性...](https://github.com/facebook/react-native-website/blob/master/docs/view.md#props)      |
| `StepMarker` |  FC\<MarkerProps\> | 否 | iOS, Android, Windows | 是 |用于在滑轨上渲染每个刻度的组件，可根据滑块位置动态改变该刻度的样式。 |
| `renderStepNumber` | bool | 否 | iOS, Android, Windows | 是 | 启用步骤编号显示功能。步骤编号将显示在滑轨下方。 |

### StepMarker参数

自定义组件会渲染到滑块的每一步上，包括滑块的拖动块以及沿滑块全长的其余步骤。该StepMarker属性接受自定义组件，并为其提供以下参数：

| 名称                         | 参数类型            | 必填          |平台  | OpenHarmony平台支持| 描述 |
|----------------------------- |--------------------|--------------|------|------------------|---------------|
| stepMarked   |  boolean | 否  |	iOS, Android, Windows|是|标识当前刻度是否为滑块所在位置。若用户拖动或点击该刻度，滑块将移至此处且stepMarked参数将变为true。可用于区分渲染自定义滑块组件或自定义刻度标记。|
| currentValue | number  | 否       | iOS, Android, Windows | 是 |包含Slider当前滑块位置的数值。可用于在刻度标记上显示Slider数值，或根据滑块位置渲染不同变体的刻度标记。|
| index        | number  | 否       | iOS, Android, Windows | 是               | 当前自定义刻度标记实例的渲染索引号。可用于在刻度标记内显示步骤序号，或根据刻度在滑轨上的位置渲染多种变体。 |
| min          | number  | 否       | iOS, Android, Windows | 是               | Slider的最小值，与minimumValue属性相同，未设置时采用相同默认值。 |
| max          |  number  | 否       | iOS, Android, Windows | 是               |Slider的最大值，与maximumValue属性相同，未设置时采用相同默认值。 |

## 遗留问题

- [ ] 不支持滑轨设置图片: [issue#3](https://github.com/react-native-oh-library/react-native-slider/issues/3)
- [ ] 未适配无障碍: [issue#9](https://github.com/react-native-oh-library/react-native-slider/issues/9)
- [ ] 不支持点击滑块轨道来设置拇指位置，不支持指定最大轨迹图像，不支持分配最小轨道图像: [issue#10](https://github.com/react-native-oh-library/react-native-slider/issues/10)

## 其他
  
## 目录结构
````
/rntpc_react-native-slider  # 项目根目录
├── example              # 示例工程
├── harmony              # 鸿蒙适配代码
│    └─ slider.har          # har包
│    └─ slider                  # 鸿蒙适配核心代码
│          └─ index.ets    # 鸿蒙适配代码入口    
│          └─ src/main/ets  
│              └─ Slider.ets  # 功能实现代码   
│              └─ SliderDescriptorWrapper.ets # 功能实现代码
├── src                  # RN代码
│    └─ index.ts  # 入口文件 
│    └─ RNCSliderNativeComponent.ts 类型文件
│    └─ Slider.tsx # 主滑块组件          
├── README.md           #  中文安装使用方法
├── README_en.md   #  英文安装使用方法                   
````
  
## 贡献代码

使用过程中发现任何问题都可以提交 [Issue](https://gitcode.com/openharmony-sig/rntpc_react-native-slider/issues)，当然，也非常欢迎提交 [PR](https://gitcode.com/openharmony-sig/rntpc_react-native-slider/pulls) 。
  
## 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/callstack/react-native-slider/blob/main/LICENSE.md) ，请自由地享受和参与开源。