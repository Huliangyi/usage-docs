# <center>@react-native-masked-view/masked-view</center>

This project is based on [@react-native-masked-view/masked-view](https://github.com/callstack/masked-view) development.

| Third-party Library Name | Third-party Library Version | Release Information | Supported RN Versions | Autolink | Compile API Version | Community Baseline Version | npm Address |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/masked-view | ~ 0.3.2-0.61.1 | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_masked-view/releases) | 0.61.* | No | API12+ | 0.3.2 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/masked-view) |

## Introduction

@react-native-masked-view/masked-view is a commonly used mask (overlay) view component library in the React Native ecosystem.<br/>

## Download and Installation

Projects using the RNOH0.61 framework need to be configured according to this document. RNOH0.61 Framework Guidance Document: https://gitcode.com/CPF-RN/usage-docs/blob/br_rnoh0.61/en/rnoh0.61_usage.md

Enter the project directory and enter the following command:

**npm**

```bash
npm install @react-native-ohos/masked-view
```

**yarn**

```bash
yarn add @react-native-ohos/masked-view
```
## Link

|                                      | Whether to support autolink | RN framework version |
|--------------------------------------|-----------------|------------|
| ~ 0.3.2-0.61.1                       |  No              |  0.61    |

Projects using AutoLink need to configure according to this document. Autolink framework guide: https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

First, use DevEco Studio to open the HarmonyOS project `harmony` in the project.

### 1. Overrides RN SDK

To make the project depend on the same version of RN SDK, add the overrides field in the `oh-package.json5` file in the project root directory, pointing to the RN SDK version the project needs to use. The replaced version can be a specific version number, a fuzzy version, or a local HAR package or source code directory.

For the function of this field, please read [official description](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides-V5/ide-oh-package-json5-V5#zh-cn_topic_0000001792256137_overrides)

```json
{
  "overrides": {
    "@rnoh/react-native-openharmony" : "./react_native_openharmony"
  }
}
```

### 2. Introduce native code

Currently there are two methods:

- Introduce through har package;
- Directly link source code.

Method one: Introduce through har package (recommended)

> [!TIP] The har package is located in the `harmony` folder under the third-party library installation path.

Open `entry/oh-package.json5`, add the following dependencies


```json
"dependencies": {
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony",

    "@react-native-ohos/masked-view": "file:../../node_modules/@react-native-ohos/masked-view/harmony/masked_view.har"
  }
```

Click the `sync` button in the upper right corner

Or execute in the command line terminal:

```bash
cd entry
ohpm install
```

Method two: Directly link source code

> [!TIP] If you need to use direct source code linking, please refer to [Direct Source Code Linking Explanation](/link-source-code.md)

### 3. Configure CMakeLists and introduce MaskedPackage

> If using <= 0.2.9-0.2.2 version, please skip this chapter.

Open `entry/src/main/cpp/CMakeLists.txt`, add:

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

Open `entry/src/main/cpp/PackageProvider.cpp`, add:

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

### Running

Click the `sync` button in the upper right corner

Or execute in the command line terminal:

```bash
cd entry
ohpm install
```

Then compile and run.

## Constraints and Limitations

### Compatibility

The content of this document is based on the following versions verified:

1. RNOH: 0.61; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

## Usage Example

The following code demonstrates the basic usage scenario of this library:

> [!WARNING] When using, the imported library name is `@react-native-masked-view/masked-view`.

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

## Usage Instructions

### masked view usage instructions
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


## Interface Description

> [!TIP] The "Platform" column indicates the platforms supported by this property in the original third-party library.

> [!TIP] The "HarmonyOS Support" column: yes indicates that the HarmonyOS platform supports this property; no indicates that it is not supported; partially indicates partial support. The usage method is consistent across platforms, and the effect corresponds to iOS or Android.

| Name | Type | Required | Platform | HarmonyOS Platform Support | Description |
|------------|------------|----------------------|------|-----|----------------|
| maskElement | element | yes | All | yes | Mask element |
| androidRenderingMode | software, hardware | no | android | no | Android rendering mode |


## Remaining Issues

## Other

## Directory Structure
````
/masked_view  # Project root directory
├── example  # Example project
├── harmony              # HarmonyOS adaptation code
│    └─ masked-view.har          # har package
│    └─ masked-view                  # HarmonyOS adaptation core code
│          └─ index.ets    # HarmonyOS adaptation code entry point    
│          └─ src/main/cpp  
│              └─ MaskedViewStackNode  # masked_view component   
├── js              # HarmonyOS entry code
│   └─ index.ets    # HarmonyOS adaptation code entry point  
├── README.md  # Installation and usage method              
````

## Code Contribution

If you encounter any problems during use, you can submit an [Issue](https://gitcode.com/openharmony-sig/rntpc_masked-view/issues). Of course, we also welcome you to submit a [PR](https://gitcode.com/openharmony-sig/rntpc_masked-view/pulls).

## Open Source License

This project is based on the [MIT License](https://github.com/callstack/masked-view/blob/master/LICENSE). Please feel free to enjoy and participate in open source.