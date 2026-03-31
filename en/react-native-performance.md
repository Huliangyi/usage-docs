> Template version: v0.2.2

<p align="center">
  <h1 align="center"> <code>react-native-performance</code> </h1>
</p>

This project is based on [react-native-performance](https://github.com/react-native-oh-library/react-native-performance).

The repository of this third-party library has been migrated to Gitcode, and it supports direct download from npm. The new package name is: @react-native-ohos/react-native-performance. The version mapping is as follows:

| Third-party Library Name | Third-party Library Version | Release Information | Supported RN Version | Autolink | API Version | Community Baseline Version | npm Address |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-performance | ~ 5.3.0    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-performance/releases) | 0.82.* | 是 | API12+ | 5.1.2 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-performance) | 
| @react-native-ohos/react-native-performance | ~ 5.2.0    | [Gitcode](https://gitcode.com/openharmony-sig/rntpc_react-native-performance/releases) | 0.77.* | 否 | API12+ | 5.1.2 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-performance) | 
| @react-native-ohos/react-native-performance | ~ 5.1.3    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-performance/releases) | 0.72.* | 是 | API12+ | 5.1.2 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-performance) | 
| @react-native-oh-tpl/react-native-performance | <=5.1.2-0.0.3@deprecated | [Github Releases(deprecated)](https://github.com/react-native-oh-library/react-native-performance/releases) | 0.72.* | 否 | API12+ | 5.1.2 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-performance) | 

## Installation and Usage

Go to the project directory and execute the following instruction:

<!-- tabs:start -->

#### **npm**

```bash
npm install @react-native-ohos/react-native-performance
```

#### **yarn**

```bash
yarn add @react-native-ohos/react-native-performance
```

<!-- tabs:end -->

The following code shows the basic use scenario of the repository:

> [!WARNING] The name of the imported repository remains unchanged.

```js
import React, { useState, useEffect } from "react";
import {
  ScrollView,
  StyleSheet,
  View,
  Text,
  Button,
  Alert,
  FlatList,
  SafeAreaView,
  StatusBar,
  TouchableOpacity,
} from "react-native";
import performance, {
  PerformanceObserver,
  setResourceLoggingEnabled,
} from "react-native-performance";
export function TestNativePerformance() {
  const [result1, setResult1] = React.useState(0);
  const [result2, setResult2] = React.useState("");
  const [result3, setResult3] = React.useState("");
  const [result4, setResult4] = React.useState("");
  const [result5, setResult5] = React.useState("");
  const [result6, setResult6] = React.useState("");
  const [result7, setResult7] = React.useState("");
  const handleTimeStampClick1 = () => {
    performance.mark("entry");
    let entry = performance.getEntriesByName("entry")[0];
    const timestamp = Date.now() - performance.timeOrigin + entry.startTime;
    setResult1(timestamp);
  };
  const handleTimeStampClick2 = () => {
    performance.mark("myMark");
    performance.measure("myMeasure2", "myMark");
    let ms = performance.getEntriesByName("myMeasure2");
    setResult2(JSON.stringify(ms));
  };
  const handleTimeStampClick3 = () => {
    performance.mark("myMark", {
      detail: {
        screen: "settings",
      },
    });
    performance.measure("myMeasure3", {
      start: "myMark",
      detail: {
        category: "render",
      },
    });
    let ms = performance.getEntriesByName("myMeasure3");
    setResult3(JSON.stringify(ms));
  };
  const handleTimeStampClick4 = () => {
    performance.mark("newTimeMark");
    performance.measure("newTime", "newTimeMark");
    const measureObserver = new PerformanceObserver((list, observer) => {
      let res = [];
      list.getEntries().forEach((entry) => {
        res.push(JSON.stringify(entry));
      });
      setResult4(res.join(","));
    });
    measureObserver.observe({ type: "measure", buffered: true });
  };
  const handleTimeStampClick5 = async () => {
    setResourceLoggingEnabled(true);
    await fetch("https://www.baidu.com");
    let res = performance.getEntriesByType("resource");
    setResult5(JSON.stringify(res));
  };
  const handleTimeStampClick6 = () => {
    performance.metric("myMetric", 123);
    let res = performance.getEntriesByType("metric");
    setResult6(JSON.stringify(res));
  };
  const handleTimeStampClick7 = () => {
    let res = performance.getEntriesByType("react-native-mark");
    setResult7(JSON.stringify(res));
  };

  return (
    <View style={styles.container}>
      <ScrollView style={{ flex: 1 }}>
        <View style={styles.rowStyle}>
          <Button
            onPress={handleTimeStampClick1}
            title="Convert a performance timestamp"
          />
          <Text style={styles.fontstyle}>
            {"Exhibition result1: " + result1}
          </Text>
        </View>
        <View style={styles.rowStyle}>
          <Button
            onPress={handleTimeStampClick2}
            title="Basic measure example"
          />
          <Text style={styles.fontstyle}>
            {"Exhibition result2: " + result2}
          </Text>
        </View>
        <View style={styles.rowStyle}>
          <Button onPress={handleTimeStampClick3} title="Meta data" />
          <Text style={styles.fontstyle}>
            {"Exhibition result3: " + result3}
          </Text>
        </View>
        <View style={styles.rowStyle}>
          <Button
            onPress={handleTimeStampClick4}
            title="Subscribing to entries"
          />
          <Text style={styles.fontstyle}>
            {"Exhibition result4: " + result4}
          </Text>
        </View>
        <View style={styles.rowStyle}>
          <Button onPress={handleTimeStampClick5} title="Network resources" />
          <Text style={styles.fontstyle}>
            {"Exhibition result5: " + result5}
          </Text>
        </View>
        <View style={styles.rowStyle}>
          <Button onPress={handleTimeStampClick6} title="Custom metrics" />
          <Text style={styles.fontstyle}>
            {"Exhibition result6: " + result6}
          </Text>
        </View>
        <View style={styles.rowStyle}>
          <Button onPress={handleTimeStampClick7} title="React Native Marks" />
          <Text style={styles.fontstyle}>
            {"Exhibition result7: " + result7}
          </Text>
        </View>
      </ScrollView>
    </View>
  );
}

const styles = StyleSheet.create({
  rowStyle: {
    marginBottom: 20,
  },
  fontstyle: {
    fontSize: 32,
    fontWeight: 600,
  },
  container: {
    width: "100%",
    height: "100%",
    backgroundColor: "#fffafa",
  },
});
```

## 2. Link

|                                  | Is supported autolink | Supported RN Version |
|--------------------------------------|-----------------|-----------|
| ~5.3.0                               |  Yes             |  0.82     |
| ~5.2.0                               |  No             |  0.77     |
| ~5.1.3                               |  Yes            |  0.72     |
| <= 5.1.2-0.0.3@deprecated            |  No             |  0.72     |

Using AutoLink need to be configured according to this document, Autolink Framework Guide Documentation: https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

If the version you use supports Autolink and the project has been connected to Autolink, skip the ManualLink configuration.
<details>
  <summary>ManualLink: this step is a guide to manually configure native dependencies.</summary>

First, use DevEco Studio to open the HarmonyOS project `harmony` in the project directory.

### 2.1. Overrides RN SDK

To ensure the project relies on the same version of the RN SDK, you need to add an `overrides` field in the project's root `oh-package.json5` file, specifying the RN SDK version to be used. The replacement version can be a specific version number, a semver range, or a locally available HAR package or source directory.
 	 
For more information about the purpose of this field, please refer to the [official documentation](https://developer.huawei.com/consumer/en/doc/harmonyos-guides-V5/ide-oh-package-json5-V5#en-us_topic_0000001792256137_overrides).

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
    "@react-native-ohos/react-native-performance": "file:../../node_modules/@react-native-ohos/react-native-performance/harmony/react_native_performance.har"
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

### 2.3. Configure CMakeLists and import PerformancePackage

> If using version <=5.1.2-0.0.3, please skip this chapter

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
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-performance/src/main/cpp" ./performance)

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
+ target_link_libraries(rnoh_app PUBLIC rnoh_performance)
# RNOH_END: manual_package_linking_2
```

Open `entry/src/main/cpp/PackageProvider.cpp` and add the following code:

```diff
#include "RNOH/PackageProvider.h"
#include "generated/RNOHGeneratedPackage.h"
#include "SamplePackage.h"
+ #include "PerformancePackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
        std::make_shared<RNOHGeneratedPackage>(ctx),
        std::make_shared<SamplePackage>(ctx),
+       std::make_shared<PerformancePackage>(ctx),
    };
}
```

### 2.4. Introducing RNPerformancePackage to ArkTS

Open the `entry/src/main/ets/RNPackagesFactory.ts` file and add the following code:

```diff
  ...
+ import {RNPerformancePackage} from '@react-native-ohos/react-native-performance/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
    new SamplePackage(ctx),
+   new RNPerformancePackage(ctx)
  ];
}
```
</details>

## 2.5. Running

Click the `sync` button in the upper right corner.

Alternatively, run the following instruction on the terminal:

```bash
cd entry
ohpm install
```

Then build and run the code.

## 3. Constraints

### 3.1. Compatibility
To use this repository, you need to use the correct React-Native and RNOH versions. In addition, you need to use DevEco Studio and the ROM on your phone.

Verified in the following versions.

1. RNOH: 0.72.96; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
2. RNOH: 0.72.33; SDK: HarmonyOS NEXT B1; IDE: DevEco Studio: 5.0.3.900; ROM: Next.0.0.71;
3. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
4. RNOH: 0.82.1; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

## 4. Performance

Exports the **Performance** object by default.

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

#### 4.1. Performance property

| Name       | Description                                             | Type   | Required | Platform    | HarmonyOS Support |
| ---------- | ------------------------------------------------------- | ------ | -------- | ----------- | ----------------- |
| timeOrigin | Returns the high-resolution timestamp used by **Performance** as the performance-related baseline timestamp.| number | no      | IOS/Android | yes               |

#### 4.2. Performance method

| Name             | Description                                                                                                                                                                                                                                                                                                                        | Type     | Required | Platform    | HarmonyOS Support |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- | -------- | ----------- | ----------------- |
| now              | Returns a high-resolution timestamp, in milliseconds.                                                                                                                                                                                                                                                                                            | function | no      | IOS/Android | yes               |
| mark             | Creates a timestamp in the performance input buffer based on the given **markName** value.                                                                                                                                                                                                                                                                | function | no      | IOS/Android | yes               |
| measure          | Creates a measure record in the performance record cache. If only the measure name is specified, the start timestamp is set to zero, and the end timestamp (used to calculate the duration) is the value returned by **Performance.now()**. You can use a string to set the **PerformanceMark** object to a start tag and an end tag. If only the **endMark** is provided, you need to set an empty measure option object: **performance.Measure("myMeasure", {}, "myEndMarker")**.| function | no      | IOS/Android | yes               |
| metric           | Generates entries of the **metric** type if you want to collect custom metrics that are not time-based. This function is an extension of the Performance API.                                                                                                                                                                                                        | function | no      | IOS/Android | yes               |
| getEntries       | Returns a **PerformanceEntry** object array if a **filter** is specified; returns all entries if no parameter is specified.                                                                                                                                                                                                                                       | function | no      | IOS/Android | yes               |
| getEntriesByName | Returns an array of **PerformanceEntry** objects with the given **name** and **type**.                                                                                                                                                                                                                                                                  | function | no      | IOS/Android | yes               |
| getEntriesByType | Returns a **PerformanceEntry** object array with the given **type**.                                                                                                                                                                                                                                                                                | function | no      | IOS/Android | yes               |
| clearMarks       | Removes the declared marks from the cache. If no parameter is passed, all performance entries with the **entry type** mark are removed from the performance entry cache.                                                                                                                                                                              | function | no      | IOS/Android | yes               |
| clearMeasures    | Removes the declared measure records from the cache. If no parameter is passed, all performance entities whose **entry type** is **measure** are removed from the performance entry cache.                                                                                                                                                                                        | function | no      | IOS/Android | yes               |

## 4.3. PerformanceObserver

Generates a **PerformanceObserver** object based on the specified observer callback, which is called when the performance entry event of the **entry type** registered through **observe()** is recorded.

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

#### 4.3.1. PerformanceObserver method

| Name    | Description                                                                                                                           | Type     | Required | Platform    | HarmonyOS Support |
| ------- | ------------------------------------------------------------------------------------------------------------------------------------- | -------- | -------- | ----------- | ----------------- |
| observe | Specifies the performance entry type for the **PerformanceObserver** object. When a performance entry of a specified type is recorded, the callback of the performance observer object is called.| function | no      | IOS/Android | yes               |

## 4.4. API

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

| Name                      | Description                                                                         | Type     | Required | Platform    | HarmonyOS Support |
| ------------------------- | ----------------------------------------------------------------------------------- | -------- | -------- | ----------- | ----------------- |
| setResourceLoggingEnabled | Enables resource logging, which is disabled by default and is used only by **fetch** and **XMLHttpRequest**.| function | no      | IOS/Android | yes               |

## 5. Known Issues

## 6. Others

## 7. License

This project is licensed under [MIT License](https://github.com/oblador/react-native-performance/blob/master/LICENSE).
