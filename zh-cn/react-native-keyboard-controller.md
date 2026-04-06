> 模板版本：v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-keyboard-controller</code> </h1>
</p>

本项目基于 [react-native-keyboard-controller](https://github.com/kirillzyusko/react-native-keyboard-controller) 开发。

> [!TIP] [Github 地址](https://github.com/react-native-oh-library/react-native-keyboard-controller)




该第三方库支持直接从 npm 下载，新的包名为：`@react-native-ohos/react-native-keyboard-controller` 版本所属关系如下：

| 三方库名称    | 三方库版本    | 发布信息     | 支持RN版本    | Autolink     | 编译API版本     | 社区基线版本    | npm地址                |
 | ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
 | @react-native-ohos/react-native-keyboard-controller | ~1.17.0   | [Github Releases](https://github.com/react-native-oh-library/react-native-keyboard-controller/releases) | 0.82 | no | API12+ | 1.16.5 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-keyboard-controller) |
 | @react-native-ohos/react-native-keyboard-controller | ~1.16.6   | [Github Releases](https://github.com/react-native-oh-library/react-native-keyboard-controller/releases) | 0.77 | no | API12+ | 1.16.5 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-keyboard-controller) |
 | @react-native-ohos/react-native-keyboard-controller | ~1.12.8   | [Github Releases](https://github.com/react-native-oh-library/react-native-keyboard-controller/releases) | 0.72 | yes | API12+ | 1.12.7 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-keyboard-controller) |
 | @react-native-oh-tpl/react-native-keyboard-controller | <= 1.12.7-0.0.5@deprecated    | [Github Releases(deprecated)](https://github.com/react-native-oh-library/react-native-keyboard-controller/releases) | 0.72 | no | API12+ | 1.12.7 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-keyboard-controller) |

 ## 1. 安装与使用

对于未发布到npm的旧版本，请参考[安装指南](/tgz-usage.md)安装tgz包。

进入到工程目录并输入以下命令：

<!-- tabs:start -->

#### **npm**

```bash
npm install @react-native-ohos/react-native-keyboard-controller
```

#### **yarn**

```bash
yarn add @react-native-ohos/react-native-keyboard-controller
```
<!-- tabs:end -->

另外本库依赖三方库[react-native-reanimated](https://github.com/react-native-oh-library/react-native-harmony-reanimated)，请按照[react-native-reanimated指导文档](https://gitcode.com/OpenHarmony-RN/usage-docs/blob/master/zh-cn/react-native-reanimated.md)引入此依赖库。

下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名不变。

```js
import React from 'react';
import { Text, View, TextInput, TouchableOpacity } from 'react-native';
import { KeyboardAvoidingView, KeyboardProvider } from "react-native-keyboard-controller";

function App() {
    return (
        <KeyboardProvider>
            <KeyboardAvoidingView style={{
                padding: 22,
                flex: 1,
                justifyContent: "space-between",
            }}>
                <Text style={{
                    color: "black",
                    fontSize: 25,
                    marginTop: 100,
                    fontWeight: "500"
                }}>react-native-keyboard-controller</Text>
                <View>
                    <TextInput
                        placeholder="Username"
                        placeholderTextColor="#7C7C7C"
                        style={{
                            height: 45,
                            borderColor: "#000000",
                            borderWidth: 1,
                            borderRadius: 10,
                            marginBottom: 36,
                            paddingLeft: 10,
                        }}
                    />
                    <TextInput
                        placeholder="Password"
                        placeholderTextColor="#7C7C7C"
                        style={{
                            height: 45,
                            borderColor: "#000000",
                            borderWidth: 1,
                            borderRadius: 10,
                            marginBottom: 36,
                            paddingLeft: 10,
                        }}
                    />
                    <TouchableOpacity style={{
                        marginTop: 40,
                        height: 45,
                        borderRadius: 10,
                        backgroundColor: "rgb(40, 64, 147)",
                        justifyContent: "center",
                        alignItems: "center",
                    }}>
                        <Text style={{
                            fontWeight: "500",
                            fontSize: 16,
                            color: "white",
                        }}>Submit</Text>
                    </TouchableOpacity>
                </View>
            </KeyboardAvoidingView>
        </KeyboardProvider>
    );
}
export default App;

```

## 2. Link

|                               | 是否支持autolink  | RN框架版本 |
|-------------------------------|------------------|-----------|
| ~1.17.0                       |  No              |  0.82     |
| ~1.16.6                       |  No              |  0.77     |
| ~1.12.8                       |  Yes             |  0.72     |
| <= 1.12.7-0.0.5@deprecated    |  No              |  0.72     |

使用AutoLink的工程需要根据该文档配置，Autolink框架指导文档：https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

如您使用的版本支持 Autolink，并且工程已接入 Autolink，可跳过ManualLink配置。
<details>
  <summary>ManualLink: 此步骤为手动配置原生依赖项的指导</summary>

首先需要使用 DevEco Studio 打开项目里的 HarmonyOS 工程 `harmony`。

### 2.1. Overrides RN SDK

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

### 2.2. 引入原生端代码

目前有两种方法：

1. 通过 har 包引入（在 IDE 完善相关功能后该方法会被遗弃，目前首选此方法）；

2. 直接链接源码。

方法一：通过 har 包引入（推荐）

> [!TIP] har 包位于三方库安装路径的 `harmony` 文件夹下。

打开 `entry/oh-package.json5`，添加以下依赖

```json

"dependencies": {
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony",
    "@react-native-ohos/react-native-keyboard-controller": "file:../../node_modules/@react-native-ohos/react-native-keyboard-controller/harmony/keyboard_controller.har"
}

```

点击右上角的 `sync` 按钮

或者在终端执行：

```bash
cd entry
ohpm install
```

方法二：直接链接源码

> [!TIP] 如需使用直接链接源码，请参考[直接链接源码说明](/link-source-code.md)

### 2.3 配置 CMakeLists 和引入 RNKeyboardControllerPackage

> 若使用的是 <= 1.12.7-0.0.5 版本，请跳过本章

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

+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-keyboard-controller/src/main/cpp" ./keyboard-controller)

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
+ target_link_libraries(rnoh_app PUBLIC rnoh_keyboard_controller)
# RNOH_END: manual_package_linking_2
```

打开 `entry/src/main/cpp/PackageProvider.cpp`，添加：

```diff
#include "RNOH/PackageProvider.h"
#include "generated/RNOHGeneratedPackage.h"
#include "SamplePackage.h"
+ #include "keyboardControllerPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
        std::make_shared<RNOHGeneratedPackage>(ctx),
        std::make_shared<SamplePackage>(ctx),
+       std::make_shared<KeyboardControllerPackage>(ctx),
    };
}
```

### 2.4 在 ArkTs 侧引入 RNKeyboardControllerPackage，RNStatusBarManagerCompatPackage

打开 `entry/src/main/ets/RNPackagesFactory.ts`，添加：
> [!TIP] 接入autolink后，RNKeyboardControllerPackage,RNStatusBarManagerCompatPackage合为RNKeyboardControllerPackage类导出，用户侧无需改动。

```diff
+ import {RNKeyboardControllerPackage,RNStatusBarManagerCompatPackage} from  "@react-native-ohos/react-native-keyboard-controller/ts";

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
    new SamplePackage(ctx),
+   new RNKeyboardControllerPackage(ctx),
+   new RNStatusBarManagerCompatPackage(ctx)
  ];
}
```
</details>


## 2.5 运行

点击右上角的 `sync` 按钮

或者在终端执行：

```bash
cd entry
ohpm install
```

然后编译、运行即可。

## 3. 约束与限制

### 3.1 兼容性

要使用此库，需要使用正确的 React-Native 和 RNOH 版本。另外，还需要使用配套的 DevEco Studio 和 手机 ROM。

在以下版本验证通过：

1. RNOH: 0.72.96; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
2. RNOH: 0.72.33; SDK: HarmonyOS NEXT B1; IDE: DevEco Studio: 5.0.3.900; ROM: Next.0.0.71;
3. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
4. RNOH: 0.82.1; SDK: HarmonyOS 6.0.1 Release SDK; IDE: DevEco Studio 6.0.1 Release; ROM: 6.0.0.120 SP7;

### 3.2 编译运行API要求

> [!TIP] 当前三方库所有版本均已实现版本隔离，支持在 `API12+` 工程编译，及 `API12+` ROM运行。

> [!TIP] 以下功能依赖特定版本的API，使用 `低于指定API版本的工程编译` 或 `低于指定API版本的ROM运行` 均可能导致部分功能受限。
1. 版本 >=1.12.8 for 0.72引入[OH_ArkUI_FocusRequest](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-native-interface-focus-h#oh_arkui_focusrequest),实现了onNextCallback?: () => void和onPrevCallback?: () => void功能，此API需要在支持`API15+`的工程编译，并在支持`API15+`的ROM上运行，方可生效。
2. 版本 >=1.16.7 for 0.77引入[OH_ArkUI_FocusRequest](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-native-interface-focus-h#oh_arkui_focusrequest),实现了onNextCallback?: () => void和onPrevCallback?: () => void功能，此API需要在支持`API15+`的工程编译，并在支持`API15+`的ROM上运行，方可生效。
3. 版本 >=1.17.0 for 0.82引入[OH_ArkUI_FocusRequest](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-native-interface-focus-h#oh_arkui_focusrequest),实现了onNextCallback?: () => void和onPrevCallback?: () => void功能，此API需要在支持`API15+`的工程编译，并在支持`API15+`的ROM上运行，方可生效。


## 4. API

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

**Hooks**:键盘控制器相关的钩子函数
| Name | Description | Type | Required | Platform | HarmonyOS Support  |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
|  useKeyboardAnimation  |  获取键盘动画值的钩子函数   | function   | no | iOS,Android      | yes |
|  useReanimatedKeyboardAnimation  |  获取键盘动画值的钩子函数   | function   | no | iOS,Android      | yes |
|  useKeyboardHandler  |  设置键盘回调事件的钩子函数   | function   | no | iOS,Android      | yes |
|  useKeyboardController  |  设置是否启动键盘监听事件的钩子函数   |function   | no | iOS,Android      | yes |
|  useFocusedInputHandler  | 设置监听输入框回调事件的钩子函数(HarmonyOS暂支持文本变化的监听)   | function   | no | iOS,Android      |partially |
|  useReanimatedFocusedInput  | 当前聚焦的输入控件文本变化事件回调的钩子函数  | function  | no | iOS,Android      |no |

**KeyboardController**：键盘控制器

| Name | Description | Type | Required | Platform | HarmonyOS Support  |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
|  setInputMode(mode: number): void  | 设置键盘显示默认模式   | function   | no | Android      | no |
|  setDefaultMode(): void  | 设置键盘显示默认模式   | function   | no | Android      | no |
| dismiss | 设置键盘隐藏<br />> 1.12.7: dismiss(): void<br />1.16.6: dismiss(options?: DismissOptions): Promise<void> 新增参数options用于设置隐藏键盘时是否聚焦输入框，而harmonyOS缺少聚焦输入框的相关能力。 | function   | no | iOS,Android      | partially |
| setFocusTo(direction: string): void | 设置聚焦的方式   | function   | no | iOS,Android      | no |
| addListener: (eventName: string) => void  | 添加键盘的监听事件   |  function  | no | iOS,Android      | yes |
|   removeListeners: (count: number) => void | 删除键盘的监听事件   |  function  | no | iOS,Android      | yes |
| isVisible(): boolean<sup>1.16.6+</sup> | 返回键盘是否可见   |  function  | no | iOS,Android      | yes |
| state(): KeyboardEventData<sup>1.16.6+</sup> | 返回键盘最后的状态，如果键盘还没有显示过返回null | function | no       | iOS,Android | yes               |

**StatusBarManagerCompat**：状态栏控制器

| Name | Description | Type | Required | Platform | HarmonyOS Support  |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
|   setHidden(hidden: boolean): void | 设置状态栏隐藏不可见   | function   | no | Android      | yes |
|  setColor(color: number, animated: boolean): void  | 设置状态栏背景颜色   | function   | no | Android      | no |
|   setTranslucent(translucent: boolean): void | 设置状态栏是否透明   | function   | no | Android      | no |
| setStyle(style: string): void | 设置状态栏的内容颜色  | function   | no | Android      | yes |

 **KeyboardEvents**:监听键盘事件   

| Name | Description | Type | Required | Platform | HarmonyOS Support  |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
|  keyboardWillShow  | 键盘将要显示事件    | string   | no | iOS,Android      | no |
|  keyboardDidShow  | 键盘已经显示事件    | string   | no | iOS,Android      | yes |
|  keyboardWillHide  | 键盘将要隐藏事件    | string   | no | iOS,Android      | no |
|  keyboardDidHide  | 键盘已经隐藏事件    | string   | no | iOS,Android      | yes |

 **FocusedInputEvents**:监听聚焦输入框事件

| Name | Description | Type | Required | Platform | HarmonyOS Support  |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
|  focusDidSet  | 聚焦输入框事件类型    | string   | no | iOS,Android      | no |

 **WindowDimensionsEvents**:监听窗口布局变化事件

| Name | Description | Type | Required | Platform | HarmonyOS Support  |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
|  windowDidResize  | 监听窗口事件    | string   | no | Android      | no |




## 5. 组件

**KeyboardControllerView**：键盘控制器

| Name | Description | Type | Required | Platform | HarmonyOS Support  |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
|  enabled  | 是否开启键盘监听事件    | boolean   | no | iOS,Android      | yes |
|  statusBarTranslucent  | 状态栏是否透明    | boolean   | no | Android      | no |
|  navigationBarTranslucent  | 导航栏是否透明    | boolean   | no | Android      | no |
|  preserveEdgeToEdge<sup>1.16.6+</sup>  | 是否edge-to-edge模式    | boolean   | no | Android      | yes |
|  onKeyboardMoveStart?: DirectEventHandler < KeyboardMoveEvent >  | 键盘开始移动的监听事件   | function   | no | iOS,Android       | no |
|  onKeyboardMove?: DirectEventHandler< KeyboardMoveEvent >  | 键盘移动中的监听事件   | function   | no | iOS,Android      | no |
|   onKeyboardMoveEnd?: DirectEventHandler< KeyboardMoveEvent > | 键盘移动结束的监听事件   | function   | no | iOS,Android      | yes |
| onKeyboardMoveInteractive?: DirectEventHandler< KeyboardMoveEvent > | 键盘移动交互的监听事件  | function   | no | iOS,Android      | no |
| onFocusedInputLayoutChanged?: DirectEventHandler < FocusedInputLayoutChangedEvent >  | 聚焦输入框位置坐标变化的监听事件   |  function  | no | iOS,Android      | no |
|   onFocusedInputTextChanged?: DirectEventHandler< FocusedInputTextChangedEvent> | 聚焦输入框文本变化的监听事件   |  function  | no | iOS,Android      | yes |
|   onFocusedInputSelectionChanged?: DirectEventHandler< FocusedInputSelectionChangedEvent> | 聚焦输入框文本选择的监听事件   |  function  | no | iOS,Android      | no |
|  style  | `KeyboardControllerView`的CSS属性    | [ ViewStyle ](https://reactnative.dev/docs/view#props)   | no | iOS,Android      | yes |
|  children  |  JSX element 子组件   | JSX.Element   | no | iOS,Android      | yes |

**KeyboardGestureArea**：手势控制键盘组件

| Name | Description | Type | Required | Platform | HarmonyOS Support  |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
|  showOnSwipeUp  | 键盘随手势向上滑动显示    | boolean   | no | Android      | no |
|  enableSwipeToDismiss  | 键盘随手势向下滑动隐藏   | boolean   | no | Android      | no |
|  interpolator  | 设置键盘随手势滑动的动画模式    | linear / ios/ linear | no | Android      | no |
|  offset<sup>1.16.6+</sup>  | 到键盘的额外距离    | number | no | iOS、Android      | no |
|  textInputNativeID<sup>1.16.6+</sup>  | TextInput对应的nativeID    | string | no | iOS      | no |

**KeyboardAvoidingView**：键盘控制器的容器组件

| Name | Description | Type | Required | Platform | HarmonyOS Support  |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
|  behavior  | 键盘弹起时视图样式变化的模式(HarmonyOS暂支持position)   | > 1.12.7:"height" / "position" / "padding"<br />1.16.6:"height" / "position" / "padding"/"translate-with-padding"<sup>1.16.6+</sup> | no | iOS,Android      | partially |
|  contentContainerStyle  | 当`behavior`为position时，内容容器的样式   | [ ViewStyle ](https://reactnative.dev/docs/view#props)   | no | iOS,Android       | yes |
|  enabled  | 控制这个`KeyboardAvodingView`实例是否应该生效,默认为true  | boolean   | no | iOS,Android       | yes |
|  keyboardVerticalOffset  | 键盘与React Native视图之间的距离,默认为`0`   | number  | no | iOS,Android      | yes |
|  onLayout  |  在安装和布局更改时的回调函数(event: LayoutChangeEvent) => void   | function/undefined   | no | iOS,Android      | yes |
|  style  | `KeyboardAvodingView`的CSS属性    | [ ViewStyle ](https://reactnative.dev/docs/view#props)   | no | iOS,Android      | yes |
|  children  |  JSX element 子组件   | JSX.Element   | no | iOS,Android      | yes |

**KeyboardAwareScrollView**：滚动键盘控制器的容器组件

| Name | Description | Type | Required | Platform | HarmonyOS Support  |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
|  bottomOffset  | 显示键盘时，键盘与焦点`TextInput`之间的距离。默认值为“0”   | number   | no | iOS,Android      | no |
|  enabled  | 控制此`KeyboardAwareScrollView`实例是否应生效。默认值为`true`  | boolean   | no | iOS,Android       | no |
|  disableScrollOnKeyboardHide  |防止键盘隐藏时`ScrollView`自动滚动，保持当前屏幕位置。默认值为`false`。  | boolean   | no | iOS,Android       | no |
|  extraKeyboardSpace  | KeyboardAwareScrollView的底部间距,默认为0   | number  | no | iOS,Android      | no |
|  onLayout  |  在安装和布局更改时的回调函数(event: LayoutChangeEvent) => void   | function/undefined   | no | iOS,Android      | yes |
|  style  | `KeyboardAwareScrollView`的CSS属性    | [ ViewStyle ](https://reactnative.dev/docs/view#props)   | no | iOS,Android      | yes |
|  children  |  JSX element 子组件   | JSX.Element  | no | iOS,Android      | yes |
|  ScrollViewComponent<sup>1.16.6+</sup>  |  ScrollView的自定义组件   | React.ComponentType<ScrollViewProps>  | no | iOS,Android      | yes |

**KeyboardStickyView**：滚动键盘控制器的容器组件

| Name | Description | Type | Required | Platform | HarmonyOS Support  |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
|  enabled<sup>1.16.6+</sup>  | 是否激活组件   | boolean   | no | iOS,Android      | yes |
|  offset  | 为给定的键盘状态指定视图的附加偏移   | {closed?: number;opened?: number;}   | no | iOS,Android      | yes |
|  style  | `KeyboardStickyView`的CSS属性    | [ ViewStyle ](https://reactnative.dev/docs/view#props)   | no | iOS,Android      | yes |
|  children  |  JSX element 子组件   | JSX.Element   | no | iOS,Android      | yes |

**KeyboardToolbar**：是显示在键盘上方的组件，带有`Prev`/`Next`和
*“完成”按钮。

| Name | Description | Type | Required | Platform | HarmonyOS Support  |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
|  enabled<sup>1.16.6+</sup>  | 是否激活组件   | boolean   | no | iOS,Android      | yes |
|  offset<sup>1.16.6+</sup>  | 为给定的键盘状态指定视图的附加偏移   | {closed?: number;opened?: number;}   | no | iOS,Android      | yes |
|  theme  | 工具栏组件使用的一组深色/浅色主题   | {light: Theme; dark: Theme;}   | no | iOS,Android      | yes |
|  content  |显示在工具栏中间的元素  | JSX.Element   | no | iOS,Android      | yes |
|  doneText  |  完成按钮的自定义文本   | React.ReactNode   | no | iOS,Android      | yes |
|  button  |  工具栏的自定义可触摸组件（用于prev/next/done按钮）   | React.ReactNode   | no | iOS,Android      | yes |
|  icon  |  用于显示next/prev按钮的自定义图标组件   | React.ReactNode   | no | iOS,Android      | yes |
|  showArrows  |  是否显示下一个和上一个按钮  | boolean   | no | iOS,Android      | yes |
|  blur  |  工具栏聚焦时标题组件   | JSX.Element    | no | iOS,Android      | yes |
|  opacity  |  十六进制格式的容器不透明度值（例如`ff`）。默认值为`ff`   | HEX   | no | iOS,Android      | yes |
| onNextCallback?: () => void | 当用户按下“下一步”按钮时调用的回调以及默认操作。  | function   | no | iOS,Android      | yes |
|  onPrevCallback?: () => void | 用户按下“上一步”按钮时调用的回调以及默认操作。  | function   | no | iOS,Android      | yes |
| onDoneCallback?: () => void | 当用户按下“完成”按钮时调用的回调以及默认操作。  | function   | no | iOS,Android      | yes |

**OverKeyboardView**<sup>1.16.6+</sup>：覆盖在键盘上的容器组件

| Name | Description | Type | Required | Platform | HarmonyOS Support  |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
|  visible  | 是否显示组件   | boolean   | no | iOS,Android      | No |

## 6. 遗留问题

- [ ] 暂不支持KeyboardControllerView中onKeyboardMoveStart，onKeyboardMove，onKeyboardMoveInteractive和KeyboardEvents中keyboardWillShow、keyboardWillHide键盘事件的回调：[ issue#1 ](https://github.com/react-native-oh-library/react-native-keyboard-controller/issues/1)
- [ ] 暂不支持KeyboardGestureArea组件：[issue#2 ](https://github.com/react-native-oh-library/react-native-keyboard-controller/issues/2)
- [ ] 暂不支持hook方法useReanimatedFocusedInput，KeyboardController中setFocusTo，KeyboardControllerView中onFocusedInputLayoutChanged、onFocusedInputSelectionChanged，FocusedInputEvents中focusDidSet，KeyboardToolbar中onNextCallback、onPrevCallback关于输入框聚焦的监听方法回调：[issue#3 ](https://github.com/react-native-oh-library/react-native-keyboard-controller/issues/3)
- [ ] 暂不支持KeyboardAwareScrollView组件属性bottomOffset、enabled、disableScrollOnKeyboardHide、extraKeyboardSpace的设置[#issue#16](https://github.com/react-native-oh-library/react-native-keyboard-controller/issues/16)
- [ ] KeyboardAvoidingView属性behavior支持position， 不支持高度height、padding的样式[#issue#13](https://github.com/react-native-oh-library/react-native-harmony-reanimated/issues/13)
- [ ] 暂不支持OverKeyboardView接口：[issue#27](https://github.com/react-native-oh-library/react-native-keyboard-controller/issues/27)
## 7. 其他


## 8. 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/kirillzyusko/react-native-keyboard-controller/blob/main/LICENSE) ，请自由地享受和参与开源。

