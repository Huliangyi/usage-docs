> Template version: v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-config</code> </h1>
</p>

This project is based on [react-native-config](https://github.com/react-native-config/react-native-config).

This third-party library has been migrated to Gitcode and is now available for direct download from npm, the new package name is:`@react-native-ohos/react-native-config` , The version correspondence details are as follows:
| Name | Version | Release Information | Supported RN Version | Supported Autolink | Compile API Version | Community Baseline Version | npm Address     |
| --------------| -------------- | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-config | ~ 1.6.0   | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-config/releases) | 0.77.* | No | API12+ | 1.5.5 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-config) | 
| @react-native-oh-tpl/react-native-config | ~ 1.5.3-0.0.3    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-config/releases) | 0.72.* | No | API12+ | 1.5.3 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-config) | 

## 1. Installation and Usage

Create an `.env` file in the root directory of the React Native application.

```bash
API_URL=https://myapi.com
GOOGLE_MAPS_API_KEY=abcdefgh
```

Access the variables defined in the file from your application.

```bash
import Config from "react-native-config";

Config.API_URL; // 'https://myapi.com'
Config.GOOGLE_MAPS_API_KEY; // 'abcdefgh'
```

Note that this module does not obfuscate or encrypt secrets for packaging, so do not store sensitive keys in the `.env` file because it is basically impossible to [prevent users from reverse engineering of mobile application secrets](https://rammic.github.io/2015/07/28/hiding-secrets-in-android-apps/). Keep this in mind when designing applications (and APIs).

Find the matching version information in the release address of a third-party library: [@react-native-oh-library/react-native-config Releases](https://github.com/react-native-oh-library/react-native-config/releases). For older versions that are not published to npm, please refer to the [installation guide](/tgz-usage-en.md) to install the tgz package.

Go to the project directory and execute the following instruction:



#### npm

```bash
npm install @react-native-oh-tpl/react-native-config
```

#### yarn

```bash
yarn add @react-native-oh-tpl/react-native-config
```

The following code shows the basic use scenario of the repository:

> [!WARNING] The name of the imported repository remains unchanged.

```
import React, {Component} from 'react';
import {StyleSheet, Text, View} from 'react-native';

import Config from 'react-native-config';

export default class App extends Component {
  render() {
    return (
      <View style={styles.container}>
        <Text style={styles.text}>API_URL={Config.API_URL}</Text>
      </View>
    );
  }
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
    backgroundColor: '#F5FCFF',
  },
  text: {
    fontSize: 20,
    textAlign: 'center',
    margin: 10,
  },
});
```

## 2. Link
|                                      | Supported Autolink | Supported RN Version |
|--------------------------------------|------------------|-----------|
| ~ 1.6.0                              |  No              |  0.77     |
| ~ 1.5.3                              |  No              |  0.72     |

Open the `harmony` directory of the HarmonyOS project in DevEco Studio.

### 2.1 Overrides RN SDK

To ensure the project relies on the same version of the RN SDK, you need to add an `overrides` field in the project's root `oh-package.json5` file, specifying the RN SDK version to be used. The replacement version can be a specific version number, a semver range, or a locally available HAR package or source directory.

For more information about the purpose of this field, please refer to the [official documentation](https://developer.huawei.com/consumer/en/doc/harmonyos-guides-V5/ide-oh-package-json5-V5#en-us_topic_0000001792256137_overrides).

```json
{
  "overrides": {
    "@rnoh/react-native-openharmony": "^0.72.38" // ohpm version
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony.har" // a locally available HAR package
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony" // source code directory
  }
}
```

### 2.2. Introducing Native Code

This library can be imported only in the form of source code.

#### Description of Direct Linking to Source Code

Currently, DevEco Studio does not support the introduction of external modules through source code. Perform the following steps to change the source code to an internal module of the **harmony** project.

> [!TIP] The source code is stored in the **harmony** directory in the installation path of the third-party library.

Copy the source code `<config>` in the `<RN project>/node_modules/@react-native-oh-tpl/react-native-config/harmony/` directory to the root directory of the `harmony` project.

In the root directory of the `harmony` project, add the following modules to `build-profile.template.json5` (if any) and `build-profile.json5`:

```json
modules:[
  ...
  {
    name: 'config',
    srcPath: './config',
  }
]
```

Open `entry/oh-package.json5` file and add the following dependencies:

```json
"dependencies": {
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony",
    "@react-native-oh-tpl/react-native-config": "file:../config"
  }
```

Click the `sync` button in the upper right corner.

Alternatively, run the following instruction on the terminal:

```bash
cd entry
ohpm install
```

### 2.3. Introducing RNConfigPackage to ArkTS

Open the `entry/src/main/ets/RNPackagesFactory.ts` file and add the following code:

```diff
import type { RNPackageContext, RNPackage } from 'rnoh/ts';
  ...
+ import { RNConfigPackage } from '@react-native-oh-tpl/react-native-config/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
    new SamplePackage(ctx),
+   new RNConfigPackage(ctx)
  ];
}
```

### 2.4. Running

Click the `sync` button in the upper right corner.

Alternatively, run the following instruction on the terminal:

```bash
cd entry
ohpm install
```

Then build and run the code.

### 2.5. Multi-environment Configuration

Save the configurations of different environments in different files, such as `.env.staging` and `.env.production`.
By default, `react-native-config` is read from the `.env` file. The simplest way is to use an environment variable to specify the file to be read. It is not recommended to use `hvigor.js` in DevEco Studio to obtain the file.

Example:

Run the `cd harmony` command in the `CMD` window to enter the **harmony** directory from the the RN project root directory.

Stop all daemons.

```bash
"D:\DevEcoStudio\tools\node\node.exe" "D:\DevEcoStudio\tools\hvigor\bin\hvigorw.js" --stop-daemon-all
```

\*Note that the paths of `node.exe` and `hvigor.js` in the command are in the `tools` directory under the DevEco Studio installation directory. You can change them as required.

Set the environment variable `ENVFILE` to the name of the configuration file to be specified (do not add spaces after the file name), and use `hvigor.js` to build a project. For example:

```bash
set ENVFILE=.env.staging&&"D:\DevEcoStudio\tools\node\node.exe" "D:\DevEcoStudio\tools\hvigor\bin\hvigorw.js"  --mode module -p module=entry@default -p product=default -p requiredDeviceType=phone assembleHap --analyze=normal --parallel --increm
```

Then, open `DevEco Studio` to build and run the project. To ensure that the configured environment variables and the project are built in the same process, do not run the **hvigor** command in `DevEco Studio` to build the project.

#### Creating a Mapping

Alternatively, you can add the **buildProfileFields** field in `harmony` > `build-profile.json5` > `products` > `buildOption` > `arkOptions` to define a mapping to associate the build with the environment file. The field is configured in key-value pairs, where **key** indicates the project build type in lowercase and **value** indicates the name of the file to be read under the build type.

```json
"products": [
      {
        "name": "default",
        "signingConfig": "default",
        "compatibleSdkVersion": "5.0.0(12)",
        "runtimeOS": "HarmonyOS",
        "buildOption": {
          "arkOptions": {
            "buildProfileFields": {
              "debug": ".env.development",
              "release": ".env.production"
            }
          }
        }
      }
    ]
```

## 3. Constraints

### 3.1. Compatibility

This document is verified based on the following versions:

1. RNOH: 0.72.20; SDK: HarmonyOS NEXT Developer Beta1; IDE: DevEco Studio 5.0.3.200; ROM: 3.0.0.18;
2. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.868; ROM: 6.0.0.112;

## 4. Properties

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

| Name   | Description                                   | Type   | Required | Platform    | HarmonyOS Support |
| ------ | --------------------------------------------- | ------ | -------- | ----------- | ----------------- |
| Config | The property name and value in the class correspond to the key-value pair defined in the **.env** file.| Object | no       | Android/iOS | yes               |

## 5. Known Issues

## 6. Others

## 7. License

This project is licensed under [The MIT License (MIT)](https://github.com/lugg/react-native-config/blob/master/LICENSE).
