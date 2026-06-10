> 文档模板：v0.4.1

# <center>@react-native-community/datetimepicker</center>

本项目基于 [@react-native-community/datetimepicker](https://github.com/react-native-datetimepicker/datetimepicker) 开发。

| 三方库名称    | 三方库版本    | 发布信息     | 支持RN版本    | Autolink     | 编译API版本     | 社区基线版本    | npm地址                |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/datetimepicker |  ~8.3.0-0.61.1    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_datetimepicker/releases) | 0.61.* | 否 | API12+ | 8.3.0 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/datetimepicker) |

## 简介

datetimepicker 用于日期的选择。

## 下载安装

使用RNOH0.61框架的工程需要根据该文档配置，RNOH0.61框架指导文档：https://gitcode.com/CPF-RN/usage-docs/blob/br_rnoh0.61/zh-cn/rnoh0.61_usage.md

进入到工程目录并输入以下命令：

**npm**

```bash
npm install @react-native-ohos/datetimepicker
```

**yarn**

```bash
yarn add @react-native-ohos/datetimepicker
```


## Link

|   版本                        | 是否支持autolink | RN框架版本 |
|-------------------------------|-----------------|------------|
| ~8.3.0-0.61.1                  |  否              |  0.61     |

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
    "@react-native-ohos/datetimepicker": "file:../../node_modules/@react-native-ohos/datetimepicker/harmony/datetimepicker.har"
  }
```

点击右上角的 `sync` 按钮

或者在命令行终端执行：

```bash
cd entry
ohpm install
```

方法二：直接链接源码

> [!TIP] 如需使用直接链接源码，请参考[直接链接源码说明](https://gitcode.com/OpenHarmony-RN/usage-docs/blob/master/zh-cn/link-source-code.md)

### 3. 配置 CMakeLists 和引入 DateTimePickerPackage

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
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/datetimepicker/src/main/cpp" ./datetimepicker)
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
+ target_link_libraries(rnoh_app PUBLIC rnoh_datetime_picker)
# RNOH_END: manual_package_linking_2
```

打开 `entry/src/main/cpp/PackageProvider.cpp`，添加：

```diff
#include "RNOH/PackageProvider.h"
#include "SamplePackage.h"
+ #include "DateTimePickerPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
      std::make_shared<SamplePackage>(ctx),
+     std::make_shared<DateTimePickerPackage>(ctx),
    };
}
```
### 4.在 ArkTs 侧引入 DateTimePicker 组件

找到 **function buildCustomComponent()**，一般位于 `entry/src/main/ets/pages/index.ets` 或 `entry/src/main/ets/rn/LoadBundle.ets`，添加：

```diff
  ...
+ import { RNDateTimePicker, DATETIME_PICKER_VIEW_TYPE } from "@react-native-ohos/datetimepicker"

@Builder
export function buildCustomRNComponent(ctx: ComponentBuilderContext) {
  ...
+ if (ctx.componentName === DATETIME_PICKER_VIEW_TYPE) {
+   RNDateTimePicker({
+     ctx: ctx.rnComponentContext,
+     tag: ctx.tag,
+   })
+ }
 ...
}
...
```

> [!TIP] 本库使用了混合方案，需要添加组件名。（如使用混合方案）

在`entry/src/main/ets/pages/index.ets` 或 `entry/src/main/ets/rn/LoadBundle.ets` 找到常量 `arkTsComponentNames` 在其数组里添加组件名

```diff
const arkTsComponentNames: Array<string> = [
  SampleView.NAME,
  GeneratedSampleView.NAME,
  PropsDisplayer.NAME,
+ DATETIME_PICKER_VIEW_TYPE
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
import React, { useState } from 'react'
import DateTimePicker from '@react-native-community/datetimepicker';
import { SafeAreaView, Button, Text } from 'react-native'

export const MDatetimepicker = () => {
  const [date, setDate] = useState(new Date(new Date()));
  const [mode, setMode] = useState('date');
  const [show, setShow] = useState(false);

  const onChange = (event: any, selectedDate: any) => {
    const currentDate = selectedDate;
    setShow(false);
    setDate(currentDate);
  };

  const showMode = (currentMode: React.SetStateAction<string>) => {
    setShow(true);
    setMode(currentMode);
  };

  const showDatepicker = () => {
    showMode('date');
  };

  const showTimepicker = () => {
    showMode('time');
  };

  return (
    <SafeAreaView>
      <Button onPress={showDatepicker} title="Show date picker!" />
      <Button onPress={showTimepicker} title="Show time picker!" />
      <Text>selected: {date.toLocaleString()}</Text>
      {show && (
        <DateTimePicker
          mode={mode}//partially (仅支持 date/time 模式)
          style={{ width: 180, height: 80, backgroundColor: '#FFFFDD' }}
          display='default' //partially (支持"default", "spinner", "compact", "inline")
          onChange={onChange}//partially (仅支持 type 为 set 类型)
          value={date}
          is24Hour={true} 
          disabled={false} 
          textColor={'#FFFFFF'}
        />
      )}
    </SafeAreaView>
  );
};
```

## 使用说明
**调用日期选择**
```javascript
  <DateTimePicker
    mode={mode}//partially (仅支持 date/time 模式)
    style={{ width: 180, height: 80, backgroundColor: '#FFFFDD' }}
    display='default' //partially (支持"default", "spinner", "compact", "inline")
    onChange={onChange}//partially (仅支持 type 为 set 类型)
    value={date}
    is24Hour={true} 
    disabled={false} 
    textColor={'#FFFFFF'}
  />
```

## 属性

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

详情请查看[datetimepicker 官方文档](https://github.com/react-native-datetimepicker/datetimepicker)

| 名称 | 参数类型 | 必填 | 平台 | HarmonyOS平台支持 |  描述 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `mode` | string | 否 | All | partially (仅支持 date/time 模式) | 定义选择器的类型 |
| `style` | object | 否 | IOS only | yes | 直接设置选择器组件的样式。 |
| `display` | string | 否 | All | partially (支持"default"，<br/>"spinner"，"compact"，"inline") | 定义选择器的视觉显示方式。默认值为 "default"。 |
| `design` | string | 否 | Android only | No | 定义选择器是否应使用 Material 3 组件或默认选择器。默认值为 "default"。 |
| `initialInputMode` | string | 否 | Android only | No | 仅当 design 为 "material" 时生效。允许设置选择器的初始输入模式。 |
| `title` | string | 否 | Android only | No | 仅当 design 为 "material" 时生效。允许设置选择器对话框的标题。 |
| `fullscreen` | boolean | 否 | Android only | No | 仅当 design 为 "material" 时生效。允许设置日期选择器对话框全屏显示。 |
| `onChange` | function | 否 | All | partially (仅支持 type 为 set 类型) | 日期变更处理程序。 |
| `value` | Date | 是 | All | partially (仅 mode=date 且 <br/>display=spinner 时支持动态设置) | 定义组件中使用的日期或时间值。 |
| `is24Hour` | boolean | 否 | Windows and Android only | yes | 允许将时间选择器更改为 24 小时制格式。 |
| `maximumDate` | Date | 否 | All | partially (仅支持在 mode=date 且 <br/>display=spinner 时设置) | 定义可选择的最大日期。 |
| `minimumDate` | Date | 否 | All | partially (仅支持在 mode=date 且 <br/>display=spinner 时设置) | 定义可选择的最小日期。 |
| `disabled` | boolean | 否 | IOS only | yes | 如果为 true，用户将无法与该视图交互。 |
| `textColor` | string | 否 | IOS only | partially (仅支持在 mode=date 且 <br/>display=compact 时设置) | 允许更改日期选择器的文本颜色。 |
| `timeZoneName` | string | 否 | iOS and Android only | yes | 允许更改日期选择器的时区。默认情况下，使用设备的时区。<br/>使用来自 https://en.wikipedia.org/wiki/List_of_tz_database_time_zones 的 IANA (TZDB) 数据库名称中的时区名称。 |
| `timeZoneOffsetInMinutes` | number | 否 | iOS and Android only | No | 允许更改日期选择器的时区。<br/>默认情况下，使用设备的时区。<br/>我们强烈建议改用 timeZoneName 属性；<br/>此属性在 Android 实现中存在已知问题（例如 #528）。 |
| `timeZoneOffsetInSeconds` | number | 否 | Windows only | No | 允许更改日期选择器的时区。<br/>默认情况下，使用设备的时区。 |
| `dayOfWeekFormat` | string | 否 | Windows only | No | 设置星期标题的显示格式。<br/>参考：https://docs.microsoft.com/en-us/uwp/api/windows.<br/>ui.xaml.controls.calendarview.dayofweekformat?view=winrt-18362#remarks |
| `dateFormat` | string | 否 | Windows only | No | 设置选择器文本框中日期值的显示格式。<br/>参考：https://docs.microsoft.com/en-us/uwp/api/windows.globalization.datetimeformatting.datetimeformatter?view=winrt-18362#examples |
| `firstDayOfWeek` | number | 否 | Android and Windows only | No | 指定哪一天显示为一周的第一天。 |
| `accentColor` | string | 否 | iOS only | No | 允许更改日期选择器的强调色（tintColor）。<br/>当 display 为 "spinner" 时无效。 |
| `themeVariant` | string | 否 | iOS only | No | 允许覆盖日期选择器使用的系统主题变体（深色或浅色模式）。<br/>但是，我们建议您使用 react-native-theme-control 来控制整个应用程序的主题。 |
| `locale` | string | 否 | iOS only | No | 允许更改组件的区域设置（locale）。<br/>这会影响显示的文本和日期/时间格式。<br/>默认情况下，使用设备的区域设置。<br/>请注意，不建议使用此属性，因为它在所有选择器模式下工作均不可靠。建议按照“本地化说明”中的记录进行本地化。 |
| `positiveButton` | Object | 否 | Android only | No | 设置确认按钮（positive button）的标签和文本颜色。 |
| `neutralButton` | Object | 否 | Android only | No | 允许在选择器对话框上显示中性按钮。<br/>按下按钮可以在 onChange 处理程序中通过 event.type === 'neutralButtonPressed' 观察到。 |
| `negativeButton` | Object | 否 | Android only | No | 设置取消按钮（negative button）的标签和文本颜色。 |
| `minuteInterval` | number | 否 | All | No | 可选分钟的时间间隔。<br/>可能的值为：1, 2, 3, 4, 5, 6, 10, 12, 15, 20, 30。<br/>在 Windows 上，这可以是 0-59 之间的任意数字。 |
| `testID` | string | 否 | All | Yes | 通常由应用自动化框架使用。<br/>在 iOS 上完全支持。<br/>在 Android 上，仅在 mode="date" 时支持。 |
| `ViewProps` | Object | 否 | iOS only | No | 在 iOS 上，您可以将任何 View 属性传递给组件。<br/>鉴于底层组件是原生视图，<br/>不能保证支持所有属性，<br/>但 testID 和 onLayout 是有效的。 |
| `onError` | function | 否 | Android only | No | 当日期选择器原生代码内部发生错误（如 activity 为空）时调用的回调。 |
| `startOnYearSelection`<sup>8.6.1+</sup> | boolean | 否 | Android only | partially (仅支持在 mode=date 且display=compact 时设置) | 如果为 true，日期选择器将优先打开年份选择器。 |

## 遗留问题
- [ ] 部分接口，未适配: [issue#20](https://github.com/react-native-oh-library/datetimepicker/issues/20#issue-2390348970)

## 其他
  
## 目录结构
````
/rntpc_datetimepicker    # 项目根目录
├── harmony              # 鸿蒙适配代码
│    └─ datetimepicker.har              # har包
│    └─ datetimepicker                  # 鸿蒙适配核心代码
│          └─ index.ets                 # 鸿蒙适配代码入口    
│          └─ src/main/ets  
│              └─ RNDateTimePicker.ets  # 主要功能实现   
├── src
│    └─ specs 
|         └─ NativeComponentDateTimePicker.js  # 入口文件       
├── README.md      # 中文安装使用方法
├── README_en.md   # 英文安装使用方法                     
````
  
## 贡献代码

使用过程中发现任何问题都可以提交 [Issue](https://gitcode.com/openharmony-sig/rntpc_datetimepicker/issues)，当然，也非常欢迎提交 [PR](https://gitcode.com/openharmony-sig/rntpc_datetimepicker/pulls) 。
  
## 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/react-native-datetimepicker/datetimepicker/blob/master/LICENSE.md) ，请自由地享受和参与开源。
