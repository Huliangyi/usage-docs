> 文档模板：v0.4.1

# <center>@react-native-masked-view/masked-view</center>

本项目基于 [@react-native-masked-view/masked-view](https://github.com/callstack/masked-view) 开发。

| 三方库名称    | 三方库版本    | 发布信息     | 支持RN版本    | Autolink     | 编译API版本     | 社区基线版本    | npm地址                |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/masked-view | ~ 0.3.2-0.61.1 | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_masked-view/releases) | 0.61.* | 否 | API12+ | 0.3.2 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/masked-view) |

## 简介

@react-native-masked-view/masked-view 是一个是 React Native 生态中最常用的遮罩（蒙版）视图组件库。<br/>

## 下载安装

 使用RNOH0.61框架的工程需要根据该文档配置，RNOH0.61框架指导文档：https://gitcode.com/CPF-RN/usage-docs/blob/br_rnoh0.61/zh-cn/rnoh0.61_usage.md

进入到工程目录并输入以下命令：

**npm**

```bash
npm install @react-native-ohos/masked-view
```

**yarn**

```bash
yarn add @react-native-ohos/masked-view
```
## Link

|                                      | 是否支持autolink | RN框架版本 |
|--------------------------------------|-----------------|------------|
| ~ 0.3.2-0.61.1                              |  No              |  0.61    |

使用AutoLink的工程需要根据该文档配置，Autolink框架指导文档：https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

首先需要使用 DevEco Studio 打开项目里的 HarmonyOS 工程 `harmony`。

### 1. Overrides RN SDK

为了让工程依赖同一个版本的 RN SDK，需要在工程根目录的 `oh-package.json5` 添加 overrides 字段，指向工程需要使用的 RN SDK 版本。替换的版本既可以是一个具体的版本号，也可以是一个模糊版本，还可以是本地存在的 HAR 包或源码目录。

关于该字段的作用请阅读[官方说明](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides-V5/ide-oh-package-json5-V5#zh-cn_topic_0000001792256137_overrides)

```json
{
  "overrides": {
    "@rnoh/react-native-openharmony" : "./react_native_openharmony"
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
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony",

    "@react-native-ohos/masked-view": "file:../../node_modules/@react-native-ohos/masked-view/harmony/masked_view.har"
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

### 3. 配置 CMakeLists 和引入 MaskedPackage

> 若使用的是 <= 0.2.9-0.2.2 版本，请跳过本章。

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

+ add_subdirectory("${OH_MODULES}/@react-native-ohos/masked-view/src/main/cpp" ./masked-view)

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
+ target_link_libraries(rnoh_app PUBLIC rnoh_masked_view)
# RNOH_END: manual_package_linking_2
```

打开 `entry/src/main/cpp/PackageProvider.cpp`，添加：

```diff
#include "RNOH/PackageProvider.h"
#include "generated/RNOHGeneratedPackage.h"
#include "SamplePackage.h"
+ #include "MaskedPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
        std::make_shared<RNOHGeneratedPackage>(ctx),
        std::make_shared<SamplePackage>(ctx),
+       std::make_shared<MaskedPackage>(ctx),
    };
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

## 约束与限制

### 兼容性

本文档内容基于以下版本验证通过：

1. RNOH: 0.61; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

## 使用示例

下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名为 `@react-native-masked-view/masked-view`。

```javascript
import { StyleSheet, Text, View } from 'react-native';
import MaskedView from '@react-native-masked-view/masked-view';

const MaskedDemo = () => {
    return (
        <MaskedView
            style={styles.maskedView}
            maskElement={
                <View style={styles.maskElementView}>
                    <Text style={styles.maskElementText}>Basic Mask</Text>
                </View>
            }
        > 
        <View style={{ width:'100%', height: 40, backgroundColor: '#fe4b83' }} />
        <View style={{ width:'100%', height: 40, backgroundColor: '#F5DD90' }} />
        </MaskedView>
    )
}

const styles = StyleSheet.create({
    maskedView: {
        width:'100%',
        height:'40%'
    },
    maskElementView: {
        backgroundColor: 'transparent',
        alignItems: 'center',
        width:'100%',
        height:'100%',
        justifyContent: 'center',
    },
    maskElementText: {
        color: "#00ccffff",
        width:'100%',
        height:60,
        fontSize: 50,
        fontWeight: 'bold',
    },
    textView: {
        fontSize: 20,
        alignItems: 'center',
        width:'100%',
        height:40,
        flexDirection: 'row',
        justifyContent: 'center',
    },
    text: {
        color: "#ffee00ff",
        fontSize: 8,
        width:'100%',
        height:40,
        fontVariant: ['small-caps'],
        fontWeight: 'bold',
    },
});

export default MaskedDemo
```

## 使用说明

### masked view 使用说明
```javascript
import { StyleSheet, Text, View } from 'react-native';
import MaskedView from '@react-native-masked-view/masked-view';

 return (
    <Tester>
      <TestSuite name="MaskedView">
        <TestCase
          tags={['C_API']}
          itShould="MaskedView for view">
          <MaskedView
            style={styles.maskedView}
            maskElement={
              <View style={styles.maskElementView}>
                <Text style={styles.maskElementText}>Basic Mask</Text>
              </View>
            }
          >
            <View style={{ flex: 1, flexDirection: 'row' }}>
              <View style={{ width: '25%', height: '100%', backgroundColor: Colors.americanBlue }} />
              <View style={{ width: '25%', height: '100%', backgroundColor: Colors.khaki }} />
              <View style={{ width: '25%', height: '100%', backgroundColor: Colors.bittersweet }} />
              <View style={{ width: '25%', height: '100%', backgroundColor: Colors.chineseWhite }} />
            </View>
          </MaskedView>
        </TestCase>
        <TestCase
          tags={['C_API']}
          itShould="MaskedView for image">
          <MaskedView
            style={styles.maskedView}
            maskElement={
              <View style={styles.maskElementView}>
                <Text style={styles.maskElementText}>Basic Mask</Text>
              </View>
            }
          >
            <Image
              resizeMode="cover"
              source={{ uri: 'https://gimg2.baidu.com/image_search/src=http%3A%2F%2Fsafe-img.xhscdn.com%2Fbw1%2F6651224a-b18d-4456-97b8-14c6daad236d%3FimageView2%2F2%2Fw%2F1080%2Fformat%2Fjpg&refer=http%3A%2F%2Fsafe-img.xhscdn.com&app=2002&size=f9999,10000&q=a80&n=0&g=0n&fmt=auto?sec=1694154457&t=37e024c7f8fb33d10e154f32353baf4a' }}
              style={styles.image}
            />
          </MaskedView>
        </TestCase>
        <TestCase
          tags={['C_API']}
          itShould="MaskedView for test">
          <MaskedView
            style={styles.maskedView}
            maskElement={
              <View style={styles.maskElementView}>
                <Text style={styles.maskElementText}>Basic Mask</Text>
              </View>
            }
          >
            <View style={styles.textView}>
              <Text style={styles.text}>
                Dear Doctor Brown, on the night that I go back in time, you will be shot
                by terrorists. Please take whatever precautions are necessary to prevent
                this terrible disaster. Your friend, Marty. Over there, on my hope
                chest. I've never seen purple underwear before, Calvin. They're late. My
                experiment worked. They're all exactly twenty-five minutes slow. Yeah,
                gimme a Tab. Remember, fellas, the future is in your hands. If you
                believe in progress, re-elect Mayor Red Thomas, progress is his middle
                name. Mayor Red Thomas's progress platform means more jobs, better
                education, bigger civic improvements, and lower taxes. On election day,
                cast your vote for a proven leader, re-elect Mayor Red Thomas...
              </Text>
            </View>
          </MaskedView>
        </TestCase>
        <TestCase
          tags={['C_API']}
          itShould="MaskedView for animated">
          {!animDone ? <View style={[StyleSheet.absoluteFill, styles.backgroundFillBlue]}></View> : null}
          <MaskedView
            style={styles.maskedViewAnim}
            maskElement={
              <View style={styles.maskWrapper}>
                <Animated.Image source={heartImage}
                  style={[styles.mask]} />
              </View>
            }>
            {!animDone ? <View style={[StyleSheet.absoluteFill, styles.backgroundFillWhite]}></View> : null}
            <Animated.View style={[styles.loginBox, appScale, appOpacity]}>
              <TextInput
                value=""
                placeholder="Username"
                placeholderTextColor="#666"
                style={styles.input}
              />
              <TextInput
                value=""
                placeholder="Password"
                placeholderTextColor="#666"
                secureTextEntry={true}
                style={styles.input}
              />
              <View style={styles.separator} />
              <Button title="Login" />
            </Animated.View>
          </MaskedView>
        </TestCase>
      </TestSuite>
    </Tester>
  );
```


## 接口说明

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

| 名称 | 类型 | 必填 | 平台 | HarmonyOS平台支持 | 描述 |
|------------|------------|----------------------|------|-----|----------------|
| maskElement | element | yes | All | yes | 遮罩元素 |
| androidRenderingMode | software, hardware | no | android | no | 安卓渲染模式 |


## 遗留问题

## 其他

## 目录结构
````
/masked_view  # 项目根目录
├── example  # 示例工程
├── harmony              # 鸿蒙适配代码
│    └─ masked-view.har          # har包
│    └─ masked-view                  # 鸿蒙适配核心代码
│          └─ index.ets    # 鸿蒙适配代码入口    
│          └─ src/main/cpp  
│              └─ MaskedViewStackNode  # masked_view组件   
├── js              # 鸿蒙入口代码
│   └─ index.ets    # 鸿蒙适配代码入口  
├── README.md  # 安装使用方法              
````

## 贡献代码

使用过程中发现任何问题都可以提交 [Issue](https://gitcode.com/openharmony-sig/rntpc_masked-view/issues)，当然，也非常欢迎提交 [PR](https://gitcode.com/openharmony-sig/rntpc_masked-view/pulls) 。

## 开源协议

本项目基于 [MIT License](https://github.com/callstack/masked-view/blob/master/LICENSE) ，请自由地享受和参与开源。