> Template version: v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-neomorph-shadows</code> </h1>
</p>

This project is based on [@react-native-ohos/react-native-neomorph-shadows](https://gitcode.com/openharmony-sig/rntpc_react-native-neomorph-shadows).

This third-party library has been migrated to Gitcode and is now available for direct download from npm, the new package name is: `@react-native-ohos/react-native-neomorph-shadows`, The version correspondence details are as follows:

| Name | Version | Release Information | Supported RN Version | Supported Autolink | Compile API Version | Community Baseline Version | Npm Address     |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-neomorph-shadows | ~1.2.0    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-neomorph-shadows/releases) | 0.77/0.82 | No | API12+ | 1.1.2 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-neomorph-shadows) |
| @react-native-oh-tpl/react-native-neomorph-shadows | ~1.1.2    | [Github Releases](https://github.com/react-native-oh-library/react-native-neomorph-shadows/releases) | 0.72 | No | API12+ | 1.1.2 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-neomorph-shadows) |

## 1. Installation and Usage

Go to the project directory and execute the following instruction:

<!-- tabs:start -->

#### **npm**

```bash
# 0.72
npm install @react-native-oh-tpl/react-native-neomorph-shadows

# 0.77/0.82
npm install @react-native-ohos/react-native-neomorph-shadows
```

#### **yarn**

```bash
# 0.72
yarn add @react-native-oh-tpl/react-native-neomorph-shadows

# 0.77/0.82
yarn add @react-native-ohos/react-native-neomorph-shadows
```

<!-- tabs:end -->

The following code shows the basic use scenario of the repository:

```tsx
import React from 'react';
import { View, StyleSheet, Text } from 'react-native';
import { Shadow } from 'react-native-neomorph-shadows';

export default function () {
    return (
        <View style={styles.container}>
            <Shadow
                style={{
                    // shadowOffset: { width: 0, height: 5 },
                    fillOpacity: 0.6,
                    // borderRadius: 25,
                    stopColor:"#f0f0f0",
                    startColor:"#FF3A3A",
                    width: 110,
                    height: 110,
                    alignItems: "center",
                    justifyContent: "center"
                }}>
                <View
                    style={{
                        borderRadius: 25,
                        backgroundColor: "#FF3A3A",
                        width: 110,
                        height: 44,
                        alignItems: "center",
                        justifyContent: "center",
                        // shadowColor: "#FFC0C0",
                        // shadowOffset: {
                        //     width: 0,
                        //     height: 20
                        // },
                        // shadowOpacity: 1,
                        // shadowRadius: 3.84,
                        // elevation: 5 
                    }}>
                    <Text
                        style={{
                            color: "#ffffff",
                            fontWeight: "bold",
                            textAlign: "center",
                            fontSize: 16
                        }}>
                        Login/Register
                    </Text>
                </View>
            </Shadow>
        </View>
    );
};

const styles = StyleSheet.create({
    container: {
        flex: 1,
        justifyContent: 'center',
        alignItems: 'center',
        backgroundColor: '#f0f0f0',
    },
});


```
## 2. Link

The HarmonyOS implementation of this library depends on the native code from @react-native-oh-tpl/react-native-svg. If this library is included into your HarmonyOS application, there is no need to include it again; you can skip the steps in this section and use it directly. 

If it is not included, follow the guide provided in @react-native-oh-tpl/react-native-svg to add it to your project.

## 3. Constraints

### 3.1 Compatibility

To use this repository, you need to use the correct React-Native and RNOH versions. In addition, you need to use DevEco Studio and the ROM on your phone.

This document is verified based on the following versions:

1. RNOH：0.72.33; SDK：OpenHarmony 5.0.0.71(API Version 12 Release); IDE：DevEco Studio 5.0.3.900; ROM：NEXT.0.0.71;
2. RNOH：0.77.18; SDK：HarmonyOS 5.1.1 Release; IDE: DevEco Studio 5.1.1.830; ROM：NEXT 5.1.0.150;
3. RNOH: 0.82.7; SDK: HarmonyOS 6.0.1 Release SDK; IDE: DevEco Studio 6.0.1 Release; ROM:6.0.0.328 SP26;

## 4. API

> [!TIP] The "Platform" column indicates the platforms supported by the original third-party library for that property.

> [!TIP] The "HarmonyOS Support" column: 'Yes' means the property is supported on the HarmonyOS platform; 'No' means it is not supported; 'partially' means partial support. The usage method is consistent across platforms, with effects benchmarked against iOS or Android.

### Shadow

|          Name           |                    Description                    |                           Type                           | Required |  Platform   | HarmonyOS Support |
|:-----------------------:| :-----------------------------------------------: | :------------------------------------------------------: | :------: | :---------: | :---------------: |
|     style      |       Style object        |                         Object                           |    No    | iOS/Android |        Yes        |
|        fillOpacity        |                   shadow transparency                    |                         String                           |    YES   | iOS/Android |        Yes        |
|     stopColor      |                  Shadow Gradient End Color              |                         String                           |    No    | iOS/Android |        Yes        |
| startColor  |       Shadow Gradient Start Color       |                         String                           |    No    | iOS/Android |        Yes        |


## 5. Known Issues

Currently, only the shadow effect for the Shadow component is designed. The Neomorph component is not yet involved.[issue#5](https://github.com/react-native-oh-library/react-native-neomorph-shadows/issues/5)

## 6. Others

## 7. License

This project is licensed under [MIT License](https://github.com/tokkozhin/react-native-neomorph-shadows/blob/master/LICENSE). 