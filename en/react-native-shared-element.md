> Template version: v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-shared-element</code> </h1>
</p>

This project is based on [react-native-shared-element](https://github.com/IjzerenHein/react-native-shared-element)。

This third-party library supports direct installation from npm, the new package name is: `@react-native-ohos/react-native-shared-element`, The version correspondence details are as follows:

| Name | Version | Release Information | Supported RN Version | Supported Autolink | Compile API Version | Community Baseline Version | npm Address |
| - | - | - | - | - | - | - | - |
| @react-native-ohos/react-native-shared-element | ~ 0.10.0    | [Github Releases](https://github.com/react-native-oh-library/react-native-shared-element/releases) | 0.82.* | Yes | API12+ | 0.9.0-rc0 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-shared-element) | 
| @react-native-ohos/react-native-shared-element | ~ 0.9.1   | [Github Releases](https://github.com/react-native-oh-library/react-native-shared-element/releases) | 0.77.* | No | API12+ | 0.9.0-rc0 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-shared-element) | 
| @react-native-ohos/react-native-shared-element | ~ 0.8.10    | [Github Releases](https://github.com/react-native-oh-library/react-native-shared-element/releases) | 0.72.* | Yes | API12+ | 0.8.9 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-shared-element) | 
| @react-native-oh-tpl/react-native-shared-element | <= 0.8.9-0.0.6@deprecated | [Github Releases(deprecated)](https://github.com/react-native-oh-library/react-native-shared-element/releases) | 0.72.* | No | API12+ | 0.8.9 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-shared-element) |

## 1. Installation and Usage

Run the following command in your project directory:

<!-- tabs:start -->

#### **npm**

```bash

npm install @react-native-ohos/react-native-shared-element
```

#### **yarn**

```bash

yarn add @react-native-ohos/react-native-shared-element
```

<!-- tabs:end -->

The following code shows the basic use scenario of the repository:

> [!WARNING] The name of the imported repository remains unchanged.

```js
import * as React from 'react';
import {
  View,
  StyleSheet,
  Animated,
  Dimensions,
  TouchableOpacity,
  Image,
} from 'react-native';
import {
  SharedElement,
  SharedElementTransition,
  nodeFromRef,
} from 'react-native-shared-element';

export default class App extends React.Component {
  state = {
    progress: new Animated.Value(0),
    isScene2Visible: false,
    isInProgress: false,
    scene1Ancestor: null,
    scene1Node: null,
    scene2Ancestor: null,
    scene2Node: null,
  };

  onPressNavigate = () => {
    this.setState({isScene2Visible: true, isInProgress: true});
    Animated.timing(this.state.progress, {
      toValue: 1,
      duration: 1000,
      useNativeDriver: true,
    }).start(() => this.setState({isInProgress: false}));
  };

  onPressBack = () => {
    this.setState({isInProgress: true});
    Animated.timing(this.state.progress, {
      toValue: 0,
      duration: 1000,
      useNativeDriver: true,
    }).start(() =>
      this.setState({isScene2Visible: false, isInProgress: false}),
    );
  };

  onSetScene1Ref = (ref: View | null) => {
    this.setState({scene1Ancestor: nodeFromRef(ref)});
  };

  onSetScene2Ref = (ref: View | null) => {
    this.setState({scene2Ancestor: nodeFromRef(ref)});
  };

  render() {
    const {state} = this;
    const {width} = Dimensions.get('window');
    return (
      <>
        <TouchableOpacity
          style={styles.container}
          activeOpacity={0.5}
          onPress={
            state.isScene2Visible ? this.onPressBack : this.onPressNavigate
          }>
          {/* Scene 1 */}
          <Animated.View
            style={{
              ...StyleSheet.absoluteFillObject,
              transform: [
                {translateX: Animated.multiply(-200, state.progress)},
              ],
            }}>
            <View style={styles.scene} ref={this.onSetScene1Ref}>
              <SharedElement onNode={node => this.setState({scene1Node: node})}>
                <Image
                  style={styles.image1}
                  source={require('local picture')}
                />
              </SharedElement>
            </View>
          </Animated.View>

          {/* Scene 2 */}
          {state.isScene2Visible ? (
            <Animated.View
              style={{
                ...StyleSheet.absoluteFillObject,
                transform: [
                  {
                    translateX: Animated.multiply(
                      -width,
                      Animated.add(state.progress, -1),
                    ),
                  },
                ],
              }}>
              <View style={styles.scene2} ref={this.onSetScene2Ref}>
                <SharedElement
                  onNode={node => this.setState({scene2Node: node})}>
                  <Image
                    style={styles.image2}
                    source={require('local picture')}
                  />
                </SharedElement>
              </View>
            </Animated.View>
          ) : undefined}
        </TouchableOpacity>

        {/* Transition overlay */}
        {state.isInProgress ? (
          <View style={styles.sharedElementOverlay}>
            <SharedElementTransition
              start={{
                node: state.scene1Node,
                ancestor: state.scene1Ancestor,
              }}
              end={{
                node: state.scene2Node,
                ancestor: state.scene2Ancestor,
              }}
              position={state.progress}
              animation="move"
              resize="auto"
              align="auto"
            />
          </View>
        ) : undefined}
      </>
    );
  }
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#ecf0f1',
  },
  scene: {
    ...StyleSheet.absoluteFillObject,
    backgroundColor: 'white',
    justifyContent: 'center',
    alignItems: 'center',
  },
  scene2: {
    ...StyleSheet.absoluteFillObject,
    backgroundColor: '#00d8ff',
    justifyContent: 'center',
    alignItems: 'center',
  },
  image1: {
    width: 160,
    height: 160,
  },
  image2: {
    width: 300,
    height: 300,
  },
  sharedElementOverlay: {
    ...StyleSheet.absoluteFillObject,
  },
});
```

## Use Codegen

This library has been adapted for `Codegen`. Before using it, you need to proactively generate the bridge code for the third-party library. For details, please refer to the [Codegen Usage Documentation](/codegen.md).

## 2. Link

|                                      | Is supported autolink  | Supported RN Version |
|--------------------------------------|-----------------------|----------------------|
| ~0.10.0                               |  Yes                   |  0.82                |
| ~0.9.1                               |  No                   |  0.77                |
| ~0.8.10                              |  Yes                  |  0.72                |
| <= 0.8.9-0.0.6@deprecated             |  No                   |  0.72                |

Using AutoLink need to be configured according to this document, Autolink Framework Guide Documentation: https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

If the version you use supports Autolink and the project has been connected to Autolink, skip the ManualLink configuration.
<details>
  <summary>ManualLink: this step is a guide to manually configure native dependencies.</summary>

First, use DevEco Studio to open the HarmonyOS project `harmony` in the project directory.

### 2.1. Adding the overrides Field to oh-package.json5 File in the Root Directory of the Project

```json
{
  ...
  "overrides": {
    "@rnoh/react-native-openharmony" : "./react_native_openharmony"
  }
}
```

### 2.2. Introducing Native Code

Currently, two methods are available:


Method 1 (recommended): Use the HAR file.

> [!TIP] The HAR file is stored in the `harmony` directory in the installation path of the third-party library.

Open `entry/oh-package.json5` file and add the following dependencies:

```json
"dependencies": {
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony",
    "@react-native-ohos/react-native-shared-element": "file:../../node_modules/@react-native-ohos/react-native-shared-element/harmony/shared_element.har"
}
```

Click the `sync` button in the upper right corner.

Alternatively, run the following instruction on the terminal:

```bash
cd entry
ohpm install
```

Method 2: Directly link to the source code.

> [!TIP] For details, see [Directly Linking Source Code](/link-source-code.md).

### 2.3. Configuring CMakeLists and Introducing SharedElementPackage

> If you are using version <= 0.8.9-0.0.6, please skip this chapter.

Open `entry/src/main/cpp/CMakeLists.txt` and add the following code:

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

+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-shared-element/src/main/cpp" ./shared-element)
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
+ target_link_libraries(rnoh_app PUBLIC rnoh_shared_element)
# RNOH_END: manual_package_linking_2
```

Open `entry/src/main/cpp/PackageProvider.cpp` and add the following code:

```diff
#include "RNOH/PackageProvider.h"
#include "generated/RNOHGeneratedPackage.h"
#include "SamplePackage.h"
+ #include "SharedElementPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
        std::make_shared<RNOHGeneratedPackage>(ctx),
        std::make_shared<SamplePackage>(ctx),
+       std::make_shared<SharedElementPackage>(ctx),
    };
}
```

### 2.4. Introducing SharedElementPackage to ArkTS

Open the `entry/src/main/ets/RNPackagesFactory.ts` file and add the following code:

```diff
  ...
+ import { SharedElementPackage } from '@react-native-ohos/react-native-shared-element/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
    new SamplePackage(ctx),
+   new SharedElementPackage(ctx),
  ];
}
```
</details>

### 2.5. Running

Click the `sync` button in the upper right corner.

Alternatively, run the following instruction on the terminal:

```bash
cd entry
ohpm install
```

Then build and run the code.

## 3. Constraints

### 3.1. Compatibility

Verified in the following versions:

1. RNOH: 0.72.96; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
2. RNOH: 0.72.33; SDK: HarmonyOS NEXT B1; IDE: DevEco Studio: 5.0.3.900; ROM: Next.0.0.71;
3. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
4. RNOH: 0.82.22; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.878; ROM: 6.0.0.130;

## 4. Properties

> [!tip] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!tip] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

### SharedElement

| Name          | Description                                                  | Type     | Required | Platform | HarmonyOS Support |
| ------------- | ------------------------------------------------------------ | -------- | -------- | -------- | ----------------- |
| children      | A single child component, which must map to a real view in the native view hierarchy | element  | yes      | ALL      | yes               |
| onNode        | Event handler that sets or unsets the node-handle            | function | yes      | ALL      | yes               |
| nodeFromRef        | Retrieve the shared element node from a ref            | function | yes      | ALL      | yes               |
| View props... | Other props supported by View                                | NA       | yes      | ALL      | yes               |

### SharedElementTransition


| Name      | Description                                                  | Type                                                         | Required | Platform | HarmonyOS Support |
| --------- | ------------------------------------------------------------ | ------------------------------------------------------------ | -------- | -------- | ----------------- |
| start     | Start node- and ancestor                                     | { node: SharedElementNode, ancestor: SharedElementNode }     | yes      | ALL      | yes               |
| end       | End node- and ancestor                                       | { node: SharedElementNode, ancestor: SharedElementNode }     | yes      | ALL      | yes               |
| position  | Interpolated position (0..1), between the start- and end nodes | number\|Animated.Value\|Reanimated.Value                     | yes      | ALL      | yes               |
| animation | Type of animation, e.g move start element or cross-fade between start- and end elements (default = move) | [SharedElementAnimation](https://github.com/IjzerenHein/react-native-shared-element#SharedElementAnimation) | yes      | ALL      | yes               |
| resize    | Resize behavior (default = auto)                             | [SharedElementResize](https://github.com/IjzerenHein/react-native-shared-element#SharedElementResize) | yes      | ALL      | yes               |
| align     | Alignment behavior (default = auto)                          | [SharedElementAlign](https://github.com/IjzerenHein/react-native-shared-element#SharedElementAlign) | yes      | iOS      | yes               |
| debug     | Renders debug overlays for diagnosing measuring and animations | boolean                                                      | no       | ALL      | yes               |
| onMeasure | Event handler that is called when nodes have been measured and snapshotted | function                                                     | no       | ALL      | yes               |

#### SharedElementAnimation

| Name | Description                                                  | Type   | Required | Platform | HarmonyOS Support |
| --------- | ------------------------------------------------------------ | ------ | -------- | -------- | ----------------- |
| move      | Moves the start- element to the end position                 | string | no       | ALL      | yes               |
| fade      | Cross-fades between the start- and end elements              | string | no       | ALL      | yes               |
| fade-in   | Fade-in the end element coming from the start position (start-element is not visible) | string | no       | ALL      | yes               |
| fade-out  | Fade-out the start element to the end position (end-element is not visible) | string | no       | ALL      | yes               |

#### SharedElementResize

| Name | Description                                                  | Type   | Required | Platform | HarmonyOS Support |
| --------- | ------------------------------------------------------------ | ------ | -------- | -------- | ----------------- |
| auto      | Automatically selects the default resize behavior. For images this will perform the best possible transition based on the of the image. For other kinds of views, this will default to .`resizeMode` `stretch` | string | no       | ALL      | yes               |
| stretch   | Stretches the element to the same shape and size of the other element. If the aspect-ratio of the content differs, you may see stretching. In that case consider the or resize options.`clip` `none` | string | no       | ALL      | yes               |
| clip      | Do not resize, but clip the content to the size of the other content. This option is for instance useful in combination with components, where you want to reveal more text.`<Text>` | string | no       | ALL      | yes               |
| none      | Do not resize the content. When combined with , this creates a plain cross-fade effect without any resizing or clipping`fade` | string | no       | ALL      | yes               |

#### SharedElementAlign

| Name          | Description                                                      | Type   | Required | Platform | HarmonyOS Support |
|---------------|------------------------------------------------------------------|--------|----------|----------|-------------------|
| auto          |  the default alignment strategy is used, which is center-center  | string | no       | ALL      | yes               |
| left-center   | Aligns the shared element to the left-center position            | string | no       | ALL      | yes               |
| left-top      | Aligns the shared element to the left-top position               | string | no       | ALL      | yes               |
| left-bottom    | Aligns the shared element to the left-bottom position             | string | no       | ALL      | yes               |
| right-center  | Aligns the shared element to the right-center position          | string | no       | ALL      | yes               |
| right-top     | Aligns the shared element to the right-top position              | string | no       | ALL      | yes               |
| right-bottom  | Aligns the shared element to the right-bottom position           | string | no       | ALL      | yes               |
| center-top    | Aligns the shared element to the center-top position             | string | no       | ALL      | yes               |
| center-center | Aligns the shared element to the center-center position         | string | no       | ALL      | yes               |
| center-bottom | Aligns the shared element to the center-bottom position         | string | no       | ALL      | yes               |

## 5. Known Issues

- [ ]The "align" attribute in SharedElementTransition has been implemented in the HarmonyOS counterpart to match iOS, but the effect cannot be observed. issue: [issue#3](https://github.com/react-native-oh-library/react-native-shared-element/issues/3)

## 6. Others

## 7. License

This project is licensed under [The MIT License (MIT)](https://github.com/IjzerenHein/react-native-shared-element/blob/main/LICENSE.txt).