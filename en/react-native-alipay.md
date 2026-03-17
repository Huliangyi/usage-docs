> Template version: v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-alipay</code> </h1>
</p>
This project is developed based on [react-native-alipay](https://github.com/uiwjs/react-native-alipay).

The repository for this third-party library has been migrated to Gitcode and supports direct download from npm. The new package name is: @react-native-ohos/react-native-alipay. The version relationships are as follows:
| Library Name    | Version    | Post Information     | Supports RN version    | Autolink     | Compile API Version     | Community Baseline Version    | npm Address                |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-alipay | ~ 5.1.0    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-alipay/releases) | 0.77.* | 否 | API12+ | 5.0.2 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-alipay) | 
| @react-native-ohos/react-native-alipay | ~ 5.0.3    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-alipay/releases) | 0.72.* | 是 | API12+ | 5.0.2 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-alipay) | 
| @react-native-oh-tpl/react-native-alipay | <= 5.0.2-0.0.2@deprecated | [Github Releases(deprecated)](https://github.com/react-native-oh-library/react-native-alipay/releases) | 0.72.* | 否 | API12+ | 5.0.2 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-alipay) | 

## 1. Installation and Usage

Go to the project directory and execute the following instruction:



#### **npm**

```bash
npm install @react-native-ohos/react-native-alipay
```

#### **yarn**

```bash
yarn add @react-native-ohos/react-native-alipay
```

The following code shows the basic use scenario of the repository:

>[!WARNING] The name of the imported repository remains unchanged.

```js

import React from 'react';
import { StyleSheet, Text, View, Button, } from 'react-native';
import Alipay from "react-native-alipay";
import { AFAuthServiceResponse, } from '@alipay/afservicesdk';

function App(): React.JSX.Element {
    const urlStr: string = 'https://authweb.alipay.com/auth?auth_type=PURE_OAUTH_SDK&app_id=2016051801417322&scope=auth_user&state=init';
    const bundleName: string = "com.example.harmony"; // Bundle name
    const moduleName: string = "entry";
    const abilityName: string = "EntryAbility";
    
    return (
        <View style={styles.container}>
            <Text style={styles.welcome}>
                ☆Alipay Example☆
            </Text>

            <Button
                title="Alipay"
                color="#841584"
                accessibilityLabel="Learn more about this purple button"
                onPress={ 
                    async () => {
                        let orderInfo: string = 'app_id=2014100900013222&biz_content=%7B%22timeout_express%22%3A%2230m%22%2C%22product_code%22%3A%22QUICK_MSECURITY_PAY%22%2C%22total_amount%22%3A%220.01%22%2C%22subject%22%3A%221%22%2C%22body%22%3A%22xxx%22%2C%22out_trade_no%22%3A%22723175011179269%22%7D&charset=utf-8&method=alipay.trade.app.pay&sign_type=RSA2&timestamp=2016-07-29%2016%3A55%3A53&version=1.0&sign=ClyziyfaiJtGd01HE1XmLbr%2BGy1JzBiH7QF69Qb66GvB%2BH6ULI5BeqEHeJIxVtKKgM%2F0ILEz7XjH2bvP1Fj52VUg5Gc5sg2reVHr8EhHqY7IiSAkEt3lNckWhfeVvdhjbQEKKZWMPgVC%2FVmMvMkkFzsP5S5Zz3aZKZWRp7xLApWtBZTeJj2Hd%2FDNhbEzvpTiQF9UDs1hPMmXmKLrNUmi0k4MQaeBCxXxmY9ITTmHofsju30rxo3q%2FYMYWD79ayxFmSO6adAXP9nLY%2B16VyeBCb53zxb%2BPWjV4CCVmit8YBOIOssAN4B0yLlmBOYWJS76MM46ADu%2FmiCwkdOnJduC6Q%3D%3D';
                        Alipay.alipay(orderInfo).then((result: any) => {
                            console.info('App alipay result: ' + result);
                        });
                    }
                }
            />

            <Button
                title="Login verification"
                color="#841584"
                accessibilityLabel="Learn more about this purple button"
                onPress={async () => {
                    Alipay.setAlipayScheme('scheme:demo');
                    await Alipay.authInfo(urlStr, true, bundleName, moduleName, abilityName, (response: AFAuthServiceResponse) => {
                        // Return value of the authorization request
                        console.info('========= response=' + JSON.stringify(response));
                    });
                }}
            />
        </View>
    );
};

const styles = StyleSheet.create({
    container: {
      flex: 1,
      justifyContent: 'center',
      alignItems: 'center',
      backgroundColor: '#F5FCFF',
    },
    welcome: {
      fontSize: 20,
      textAlign: 'center',
      margin: 10,
    },
  });

export default App;

```

## 2. Use Codegen

> [!TIP] V5.1.0 for RN0.77 does not require Codegen execution。

If this repository has been adapted to Codegen, generate the bridge code of the third-party library by using the Codegen. For details, see[ Codegen Usage Guide](/codegen.md).

## 3. Link

|                                      | Is supported autolink | Supported RN Version |
|--------------------------------------|-----------------------|----------------------|
| ~5.1.0                               |  No                   |  0.77                |
| ~5.0.3                               |  Yes                  |  0.72                |
| <= 5.0.2-0.0.2@deprecated                  |  No                   |  0.72                |

Using AutoLink need to be configured according to this document, Autolink Framework Guide Documentation: https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

If the version you use supports Autolink and the project has been connected to Autolink, skip the ManualLink configuration.
<details>
  <summary>ManualLink: this step is a guide to manually configure native dependencies.</summary>

Open the harmony directory of the HarmonyOS project in DevEco Studio.

### 3.1. Adding the overrides Field to oh-package.json5 File in the Root Directory of the Project

```json
{
  ...
  "overrides": {
    "@rnoh/react-native-openharmony" : "./react_native_openharmony"
  }
}
```

### 3.2 Add the products field to `build-profile.json5` in the project root directory

```json
{
  ...
  products: [
      {
        ...
        buildOption: {
          strictMode: {
            useNormalizedOHMUrl: true,
          },
        },
      },
  ]
}
```

### 3.3. Introducing Native Code

Currently, two methods are available:

1. Use the HAR file.
2. Directly link to the source code.

Method 1 (recommended): Use the HAR file.

> [!TIP] The HAR file is stored in the harmony directory in the installation path of the third-party library.

Open entry/oh-package.json5 file and add the following dependencies:

```json
"dependencies": {
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony",
    "@react-native-ohos/react-native-alipay": "file:../../node_modules/@react-native-ohos/react-native-alipay/harmony/alipay.har"
  }
```

Click the sync button in the upper right corner.

Alternatively, run the following instruction on the terminal:

```bash
cd entry
ohpm install
```

Method 2: Directly link to the source code.

> [!TIP] For details, see[Directly Linking Source Code](/link-source-code.md)

### 3.4  Configuring CMakeLists and Introducing AlipayPackage

> If you are using version <= 5.0.2-0.0.2, please skip this chapter.

Open `entry/src/main/cpp/CMakeLists.txt`，add：

```diff
project(rnapp)
cmake_minimum_required(VERSION 3.4.1)
set(CMAKE_SKIP_BUILD_RPATH TRUE)
set(RNOH_APP_DIR "${CMAKE_CURRENT_SOURCE_DIR}")
set(NODE_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../../../node_modules")
+ set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")
set(RNOH_CPP_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../../../../../../react-native-harmony/harmony/cpp")
set(RNOH_GENERATED_DIR "${CMAKE_CURRENT_SOURCE_DIR}/generated")
set(LOG_VERBOSITY_LEVEL 1)
set(CMAKE_ASM_FLAGS "-Wno-error=unused-command-line-argument -Qunused-arguments")
set(CMAKE_CXX_FLAGS "-fstack-protector-strong -Wl,-z,relro,-z,now,-z,noexecstack -s -fPIE -pie")
set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")

set(WITH_HITRACE_SYSTRACE 1) # for other CMakeLists.txt files to use
add_compile_definitions(WITH_HITRACE_SYSTRACE)

# (VM) Define a variable and assign it to the current module's cpp directory
set(NATIVERENDER_ROOT_PATH ${CMAKE_CURRENT_SOURCE_DIR})

# Add the Header File directory, including cpp, cpp/include, and tell cmake to find the Header Files introduced by the code here
include_directories(${NATIVERENDER_ROOT_PATH}
                    ${NATIVERENDER_ROOT_PATH}/include)

add_subdirectory("${RNOH_CPP_DIR}" ./rn)

# RNOH_BEGIN: manual_package_linking_1
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-alipay/src/main/cpp" ./alipay)
# RNOH_END: manual_package_linking_1

file(GLOB GENERATED_CPP_FILES "${CMAKE_CURRENT_SOURCE_DIR}/generated/*.cpp") # this line is needed by codegen v1

add_library(rnoh_app SHARED
    ${GENERATED_CPP_FILES}
    "./PackageProvider.cpp"
    "${RNOH_CPP_DIR}/RNOHAppNapiBridge.cpp"
)
target_link_libraries(rnoh_app PUBLIC rnoh)
+ target_link_libraries(rnoh_app PUBLIC rnoh_alipay)

# RNOH_BEGIN: manual_package_linking_2

# RNOH_END: manual_package_linking_2
```

打开 `entry/src/main/cpp/PackageProvider.cpp`，添加：

```diff
#include "RNOH/PackageProvider.h"
#include "generated/RNOHGeneratedPackage.h"
+ #include "AlipayPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
        std::make_shared<RNOHGeneratedPackage>(ctx),
+       std::make_shared<AlipayGeneratedPackage>(ctx),
    };
}
```

### 3.5. Introducing RNAlipayPackage Package to ArkTS

Open the entry/src/main/ets/RNPackagesFactory.ets file and add the following code:

```diff
  ...
+ import {RNAlipayPackage} from '@react-native-ohos/react-native-alipay/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
    new SamplePackage(ctx),
+   new RNAlipayPackage(ctx),
  ];
}
```

### 3.6. Alipay login others config

Open entry/oh-package.json5 file and add the following dependencies:

```json
"dependencies": {
    "@alipay/afservicesdk": "file:../../node_modules/@react-native-ohos/react-native-alipay/harmony/alipay/libs/AFServiceSDK.har",
  }
```

Open the `entry/src/main/module.json5` file and add **querySchemes**.

```
{
  "module": {
    "querySchemes": [
      "apmqpdispatch"
    ],
  }
}
```

Open the `entry\src\main\ets\entryability\EntryAbility.ets` file and add **onNewWant** callback result handling:

```diff
+ import { AbilityConstant, Want } from '@kit.AbilityKit';
+ import { AFServiceCenter } from '@alipay/afservicesdk/Index'

  onNewWant(want: Want, launchParam: AbilityConstant.LaunchParam): void {
+    let r = AFServiceCenter.handleResponse(want);
  }
```
</details>

### 3.7. Running

Click the sync button in the upper right corner.

Alternatively, run the following instruction on the terminal:

```bash
cd entry
ohpm install
```

Then build and run the code.

## 4. Constraints

### 4.1 Compatibility

To use this repository, you need to use the correct React-Native and RNOH versions. In addition, you need to use DevEco Studio and the ROM on your phone.

Verified in the following versions.

1. RNOH: 0.72.96; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
2. RNOH: 0.72.33; SDK: HarmonyOS NEXT B1; IDE: DevEco Studio: 5.0.3.900; ROM: Next.0.0.71;
3. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

## 5. Static Methods

> [!tip] The Platform column indicates the platform where the properties are supported in the original third-party library.

> [!tip] If the value of HarmonyOS Support is yes, it means that the HarmonyOS platform supports this property; no means the opposite; partially means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

| Name            | Description     | Type     | Required | Platform    | HarmonyOS Support |
| --------------- | --------------- | -------- | -------- | ----------- | ----------------- |
| alipay          | alipay          | function | no       | Android/IOS | yes               |
| authInfo        | login verify    | function | no       | Android/IOS | yes               |
| setAlipayScheme | scheme          | function | no       | IOS         | yes               |
| getVersion      | get sdk version | function | no       | Android/IOS | no                |

## 6. Known Issues
- [ ] Alipay SDK for HarmonyOS currently does not support obtaining the SDK version number: [issue#3](https://github.com/react-native-oh-library/react-native-alipay/issues/3)

## 7. Others

## 8. License

This project is licensed under [The MIT License (MIT)](https://github.com/uiwjs/react-native-alipay/blob/master/LICENSE).
