> 文档模板：v0.4.1

# <center>@react-native-community/blur</center>

本项目基于 [@react-native-community/blur](https://github.com/react-native-community/react-native-blur) 开发。

| 三方库名称    | 三方库版本    | 发布信息     | 支持RN版本    | Autolink     | 编译API版本     | 社区基线版本    | npm地址                |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/blur | ~4.4.0    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-blur/releases) | 0.61.* | No | API12+ | 4.4.1 | [Npm Address](https://www.npmjs.com/package/@react-native-community/blur) | 

## 简介

@react-native-community/blur 用于显示不同蒙版效果。

## 下载安装

进入到工程目录并输入以下命令：

**npm**

```bash
npm install @react-native-ohos/blur
```

**yarn**

```bash
yarn add @react-native-ohos/blur
```


## Link

|   版本                        | 是否支持autolink | RN框架版本 |
|--------------------------------------|-----------------|------------|
| ~4.4.0                               |  否              |  0.77     |

使用AutoLink的工程需要根据该文档配置，Autolink框架指导文档：https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

如您使用的版本支持 Autolink，并且工程已接入 Autolink，可跳过ManualLink配置。
<details>
  <summary>ManualLink: 此步骤为手动配置原生依赖项的指导</summary>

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
    "@react-native-ohos/blur": "file:../../node_modules/@react-native-ohos/blur/harmony/blur.har"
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

### 3. 配置 CMakeLists 和引入 BlurPackage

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
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/blur/src/main/cpp" ./blur)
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
+ target_link_libraries(rnoh_app PUBLIC rnoh_blur)
# RNOH_END: manual_package_linking_2
```

打开 `entry/src/main/cpp/PackageProvider.cpp`，添加：

```diff
#include "RNOH/PackageProvider.h"
#include "SamplePackage.h"
+ #include "BlurPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
      std::make_shared<SamplePackage>(ctx),
+     std::make_shared<BlurPackage>(ctx)
    };
}
```

</details>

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
import React, { useState} from 'react';
import {
  Image,
  StyleSheet,
  Platform,
  Switch,
  Text,
  View,
  SafeAreaView,
  Dimensions,
} from 'react-native';

import {
  BlurView,
  BlurViewProps,
} from '@react-native-community/blur';

export const Blurs = () => {
  const [blurBlurType, setBlurBlurType] = useState<BlurViewProps['blurType']>('dark');
  const [blurAmount, setBlurAmount] = useState<number>(100);
  useState<BlurViewProps['blurType']>('dark');
  const tintColor = blurBlurType === 'dark' ? 'white' : 'black';

  return (
    <View style={styles.container}>
      <View style={styles.blurContainer}>
        <BlurView
          blurType={blurBlurType}
          blurAmount={blurAmount}
          reducedTransparencyFallbackColor='red'
          style={[styles.blurView]}
        />
        <Text style={[styles.text, { color: tintColor }]}>
          Blur component ({Platform.OS})
        </Text>

        <View style={styles.row}>
          <Text onPress={() => {
            setBlurBlurType('light')
          }}>light</Text>

          <Text onPress={() => {
            setBlurBlurType('dark')
          }}>dark</Text>

          <Text onPress={() => {
            setBlurBlurType('chromeMaterialLight')
          }}>chromeMaterialLight click will crash</Text>
        </View>
        <View style={styles.row}>
          <Text onPress={() => {
            setBlurAmount(20)
          }}>20</Text>

          <Text onPress={() => {
            setBlurAmount(40)
          }}>40</Text>

          <Text onPress={() => {
            setBlurAmount(60)
          }}>60</Text>
          <Text onPress={() => {
            setBlurAmount(80)
          }}>80</Text>

          <Text onPress={() => {
            setBlurAmount(100)
          }}>100</Text>
        </View>
      </View>
    </View>
  );
};

export const BlurDemo = () => {
  const [showBlurs, setShowBlurs] = React.useState(false);
   //'../assets/bgimage.jpeg' 此路径的图片为本地图片，在使用demo时将此图片的路径换为自己本地图片路径
  return (
    <View style={styles.container}>
      <Image
      
        source={require('../assets/bgimage.jpeg')}
        resizeMode="cover"
        style={styles.img}
      />
      {showBlurs ? <Blurs /> : null}

      <SafeAreaView style={styles.blurToggle}>
        <Switch
          onValueChange={(value) => setShowBlurs(value)}
          value={showBlurs}
        />
      </SafeAreaView>
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: 'transparent',
  },
  blurContainer: {
    flex: 1,
    backgroundColor: 'transparent',
    justifyContent: 'center',
    alignItems: 'stretch',
  },
  row: {
    marginTop: 50,
    flex: 1,
    width: '100%',
    flexDirection: 'row',
    justifyContent: 'space-between',
    alignItems: 'stretch',
  },
  blurView: {
    position: 'absolute',
    left: 0,
    right: 0,
    top: 0,
    bottom: 0,
    width: Dimensions.get('window').width,
  },

  blurView2: {
    position: 'absolute',
    left: 0,
    right: 0,
    top: 0,
    bottom: 0,
  },
  img: {
    position: 'absolute',
    left: 0,
    right: 0,
    top: 0,
    bottom: 0,
    height: Dimensions.get('window').height,
    width: Dimensions.get('window').width,
  },
  text: {
    fontSize: 20,
    fontWeight: 'bold',
    textAlign: 'center',
    margin: 10,
    color: 'white',
  },
  blurToggle: {
    position: 'absolute',
    top: 30,
    right: 10,
    alignItems: 'flex-end',
  },
});
```

## 使用说明
**展示蒙版效果**
```javascript
  <BlurView
    blurType={blurBlurType}
    blurAmount={blurAmount}
    reducedTransparencyFallbackColor='red'
    style={[styles.blurView]}
  />
  const [blurBlurType, setBlurBlurType] = useState<BlurViewProps['blurType']>('dark');
```

## API

> [!TIP] "平台"列表示该组件在原三方库上支持的平台。

> [!TIP] "HarmonyOS平台支持"列为 yes 表示 HarmonyOS 平台支持该组件；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。
| 名称 | 类型 | 必填 | 平台 | HarmonyOS平台支持 | 描述 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `BlurView` | component | no | iOS,Android | yes | 预加载图像以便稍后显示。 |
| `VibrancyView` | component | no | iOS | no | Vibrancy 效果让模糊视图下方的内容更加生动地透显出来 |

## 属性

> [!TIP] "平台"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS平台支持"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

| 名称 | 类型 | 必填 | 平台 | HarmonyOS平台支持 | 描述 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `blurType` | enum | yes | iOS,Android | yes | 模糊类型 |
| `blurAmount?` | number | no | iOS,Android | yes | 0 - 100（Android 上的最大 blurAmount 为 32，因此更高的值将被限制为 32） |
| `reducedTransparencyFallbackColor?` | Any color | no | iOS | no | 降低透明度时的回退颜色 |
| `blurRadius?` | number | no | Android | no | 匹配 iOS 的 blurAmount |
| `downsampleFactor?` | number | no | Android | no | 匹配 iOS 的 blurAmount |
| `overlayColor?` | Any color | no | Android | no | 基于 iOS blurType 的默认颜色 |

#### blurType

> [!TIP] 如果要使用自适应模糊效果需要配置深色模式[配置文档](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-dark-light-color-adaptation)如果不配置深色模式则自适应模糊效果将没有深色模式，只有浅色模式。

| 名称 | 平台 | HarmonyOS平台支持 | 描述 |
| :--- | :--- | :--- | :--- |
| `xlight` | iOS,Android | yes | 超亮模糊类型 |
| `light` | iOS,Android | yes | 亮色模糊类型 |
| `dark` | iOS,Android | yes | 暗色模糊类型 |
| `extraDark` | iOS | yes | 超暗模糊类型（仅限 tvOS） |
| `regular` | iOS | yes | 常规模糊类型（仅限 iOS 10+ 和 tvOS） |
| `prominent` | iOS | yes | 显著模糊类型（仅限 iOS 10+ 和 tvOS） |
| `chromeMaterial` | iOS 13 only | yes | 一种自适应模糊效果，营造出正常厚度材质的外观 |
| `material` | iOS 13 only | yes | 一种自适应模糊效果，营造出正常厚度材质的外观 |
| `thickMaterial` | iOS 13 only | yes | 一种自适应模糊效果，营造出比正常材质更厚的材质外观 |
| `thinMaterial` | iOS 13 only | yes | 一种自适应模糊效果，营造出超薄材质的外观 |
| `ultraThinMaterial` | iOS 13 only | yes | 一种自适应模糊效果，营造出超薄材质的外观 |
| `chromeMaterialDark` | iOS 13 only | yes | 一种模糊效果，营造出超薄材质的外观，且始终为暗色 |
| `materialDark` | iOS 13 only | yes | 一种模糊效果，营造出薄材质的外观，且始终为暗色 |
| `thickMaterialDark` | iOS 13 only | yes | 一种模糊效果，营造出正常厚度材质的外观，且始终为暗色 |
| `thinMaterialDark` | iOS 13 only | yes | 一种模糊效果，营造出比正常材质更厚的材质外观，且始终为暗色 |
| `ultraThinMaterialDark` | iOS 13 only | yes | 一种模糊效果，营造出系统镶边（System Chrome）的外观，且始终为暗色 |
| `chromeMaterialLight` | iOS 13 only | yes | 一种自适应模糊效果，营造出系统镶边（System Chrome）的外观 |
| `materialLight` | iOS 13 only | yes | 一种自适应模糊效果，营造出正常厚度材质的外观 |
| `thickMaterialLight` | iOS 13 only | yes | 一种自适应模糊效果，营造出薄材质的外观 |
| `thinMaterialLight` | iOS 13 only | yes | 一种自适应模糊效果，营造出薄材质的外观 |
| `ultraThinMaterialLight` | iOS 13 only | yes | 一种自适应模糊效果，营造出超薄材质的外观 |

## 遗留问题

## 其他
  
## 目录结构
````
/rntpc_react-native-blur  # 项目根目录
├── harmony                         # 鸿蒙适配代码
│    └─ blur.har                    # har包
│    └─ blur                        # 鸿蒙适配核心代码
│          └─ index.ets             # 鸿蒙适配代码入口    
│          └─ src/main/cpp  
│              └─ BlurViewNode.cpp  # 主要功能实现   
├── src/fabric
│    └─ BlurViewNativeComponentHarmony.ts  # 入口文件       
├── README.md      # 中文安装使用方法
├── README_en.md   # 英文安装使用方法                     
````
  
## 贡献代码

使用过程中发现任何问题都可以提交 [Issue](https://gitcode.com/openharmony-sig/rntpc_react-native-blur/issues)，当然，也非常欢迎提交 [PR](https://gitcode.com/openharmony-sig/rntpc_react-native-blur/pulls) 。
  
## 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/Kureev/react-native-blur/blob/master/LICENSE) ，请自由地享受和参与开源。
