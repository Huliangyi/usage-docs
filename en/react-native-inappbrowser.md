> Template version: v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-inappbrowser-reborn</code> </h1>
</p>

This project is based on [react-native-inappbrowser-reborn](https://github.com/proyecto26/react-native-inappbrowser).

This third-party library has been migrated to Gitcode and is now available for direct download from npm, the new package name is:`@react-native-ohos/react-native-inappbrowser-reborn`.The version correspondence details are as follows:

| Name | Version | Release Information | Supported RN Version | Supported Autolink | Compile API Version | Community Baseline Version | npm Address     |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-inappbrowser-reborn | ~ 3.9.0    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-inappbrowser/releases) | 0.82.* | Yes | API12+ | 3.7.0 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-inappbrowser-reborn) | 
| @react-native-ohos/react-native-inappbrowser-reborn | ~ 3.8.0    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-inappbrowser/releases) | 0.77.* | No | API12+ | 3.7.0 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-inappbrowser-reborn) | 
| @react-native-ohos/react-native-inappbrowser-reborn | ~ 3.7.1    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-inappbrowser/releases) | 0.72.* | Yes | API12+ | 3.7.0 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-inappbrowser-reborn) | 
| @react-native-oh-tpl/react-native-inappbrowser-reborn | <=3.7.0-0.0.4@deprecated | [Github Releases(deprecated)](https://github.com/react-native-oh-library/react-native-inappbrowser/releases) | 0.72.* | No | API12+ | 3.7.0 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-inappbrowser-reborn) | 

## 1. Installation and Usage

Go to the project directory and execute the following instruction:

<!-- tabs:start -->

#### npm

```bash
npm install @react-native-ohos/react-native-inappbrowser-reborn
```

#### yarn

```bash
yarn add @react-native-ohos/react-native-inappbrowser-reborn
```

<!-- tabs:end -->

The following code shows the basic use scenario of the repository:

> [!WARNING] The name of the imported repository remains unchanged.

```js
import React, { useState } from "react";
import {
  StyleSheet,
  Text,
  Button,
  ScrollView,
  View,
  StatusBarStyle,
} from "react-native";
import { InAppBrowser } from "react-native-inappbrowser-reborn";
import { tryDeepLinking, openLink } from "./utils";

export default function BrowserDemo() {
  const [text, setText] = useState("");
  const [url, setUrl] = useState("https://reactnative.dev");

  const onOpenLink = async () => {
    let resut = await openLink(url, {});
    setText(JSON.stringify(resut));
  };

  const onTryDeepLinking = async () => {
    let result = await tryDeepLinking();
    setText(JSON.stringify(result));
    return result;
  };

  const onIsAvailable = async () => {
    let isAvailable = await InAppBrowser.isAvailable();
    return isAvailable;
  };

  const close = () => {
    openLink(url, {});
    setTimeout(function () {
      console.info("-----------------");
      InAppBrowser.close();
    }, 10000);
  };

  const closeAuth = () => {
    tryDeepLinking();
    setTimeout(function () {
      console.info("-----------------");
      InAppBrowser.closeAuth();
    }, 10000);
  };

  const warmup = () => {
    InAppBrowser.warmup();
  };

  const mayLaunchUrl = () => {
    InAppBrowser.mayLaunchUrl(url, []);
  };

  return (
    <View style={styles.container}>
      <View style={styles.titleArea}>
        <Text style={styles.title}>BrowserDemo</Text>
      </View>
      <View style={styles.inputArea}>
        <Text style={styles.baseText}>{text}</Text>
      </View>
      <ScrollView style={styles.scrollView}>
        <View style={{ flexDirection: "column" }}>
          <View style={styles.baseArea}>
            <Text style={{ flex: 1 }}>onOpenLink</Text>
            <Button
              title="runing"
              color="#841584"
              onPress={onOpenLink}
            ></Button>
          </View>

          <View style={styles.baseArea}>
            <Text style={{ flex: 1 }}>onTryDeepLinking</Text>
            <Button
              title="runing"
              color="#841584"
              onPress={onTryDeepLinking}
            ></Button>
          </View>

          <View style={styles.baseArea}>
            <Text style={{ flex: 1 }}>onIsAvailable</Text>
            <Button
              title="runing"
              color="#841584"
              onPress={onIsAvailable}
            ></Button>
          </View>

          <View style={styles.baseArea}>
            <Text style={{ flex: 1 }}>close</Text>
            <Button title="runing" color="#841584" onPress={close}></Button>
          </View>

          <View style={styles.baseArea}>
            <Text style={{ flex: 1 }}>tryDeepLinking</Text>
            <Button
              title="runing"
              color="#841584"
              onPress={tryDeepLinking}
            ></Button>
          </View>

          <View style={styles.baseArea}>
            <Text style={{ flex: 1 }}>closeAuth</Text>
            <Button title="runing" color="#841584" onPress={closeAuth}></Button>
          </View>

          <View style={styles.baseArea}>
            <Text style={{ flex: 1 }}>warmup</Text>
            <Button title="runing" color="#841584" onPress={warmup}></Button>
          </View>

          <View style={styles.baseArea}>
            <Text style={{ flex: 1 }}>mayLaunchUrl</Text>
            <Button
              title="runing"
              color="#841584"
              onPress={mayLaunchUrl}
            ></Button>
          </View>
        </View>
      </ScrollView>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    width: "100%",
    height: "100%",
    flexDirection: "column",
    alignItems: "center",
    backgroundColor: "#F1F3F5",
  },
  baseText: {
    fontWeight: "bold",
    textAlign: "center",
    fontSize: 16,
  },

  titleArea: {
    width: "90%",
    height: "8%",
    alignItems: "center",
    flexDirection: "row",
  },

  title: {
    width: "90%",
    color: "#000000",
    textAlign: "left",
    fontSize: 30,
  },

  scrollView: {
    width: "90%",
    marginHorizontal: 20,
  },

  inputArea: {
    width: "90%",
    height: "10%",
    borderWidth: 2,
    borderColor: "#000000",
    marginTop: 8,
    justifyContent: "center",
    alignItems: "center",
  },
  baseArea: {
    width: "100%",
    height: 60,
    borderRadius: 4,
    borderColor: "#000000",
    marginTop: 8,
    backgroundColor: "#FFFFFF",
    flexDirection: "row",
    alignItems: "center",
    paddingLeft: 8,
    paddingRight: 8,
  },
});
```

Create a new utils.ts file:

```ts
import { Alert, Platform } from "react-native";
import { InAppBrowser } from "react-native-inappbrowser-reborn";

export interface options {
  dismissButtonStyle?: "done" | "close" | "cancel";
  preferredBarTintColor?: string;
  preferredControlTintColor?: string;
}

export const openLink = async (
  url: string,
  statusBarStyle: options,
  animated = true
) => {
  let result = await InAppBrowser.open(url, {
    dismissButtonStyle: statusBarStyle.dismissButtonStyle,
    preferredBarTintColor: statusBarStyle.preferredBarTintColor,
    preferredControlTintColor: statusBarStyle.preferredControlTintColor,
  });
  Alert.alert("Response", JSON.stringify(result));
  return result;
};

export const getDeepLink = (path = "") => {
  const scheme = "my-demo";
  const prefix =
    Platform.OS === "android" ? `${scheme}://demo/` : `${scheme}://`;
  return prefix + path;
};

export const tryDeepLinking = async () => {
  const loginUrl = "https://proyecto26.github.io/react-native-inappbrowser/";
  const redirectUrl = getDeepLink();
  const url = `${loginUrl}?redirect_url=${encodeURIComponent(redirectUrl)}`;
  try {
    if (await InAppBrowser.isAvailable()) {
      const result = await InAppBrowser.openAuth(url, redirectUrl, {
        // iOS Properties
        ephemeralWebSession: false,
      });
      //await sleep(800);
      return result;
    } else {
      return "InAppBrowser is not supported :/";
    }
  } catch (error) {
    console.error(error);
  }
  return "Something's wrong with the app";
};
```

## 2. Link

|                           | Is supported autolink | Supported RN Version |
|---------------------------|-----------------------|----------------------|
| ~3.9.0                    | Yes             |  0.82     |
| ~3.8.0                    | No                    |  0.77                |
| ~3.7.1                    | Yes                   |  0.72                |
| <= 3.7.0-0.0.4@deprecated | No                    |  0.72                |

Projects using AutoLink need to be configured according to this document, AutoLink framework guide.: https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

If the version you are using supports Autolink and the project has integrated Autolink, you can skip the ManualLink configuration.

<details>
  <summary>ManualLink: This step provides guidance for manually configuring native dependencies.</summary>

Open the `harmony` directory of the HarmonyOS project in DevEco Studio.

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

- Use the HAR file.
- Directly link to the source code.

Method 1 (recommended): Use the HAR file.

> [!TIP] The HAR file is stored in the `harmony` directory in the installation path of the third-party library.

Open `entry/oh-package.json5` file and add the following dependencies:

```json
"dependencies": {
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony",
    "@react-native-ohos/react-native-inappbrowser-reborn": "file:../../node_modules/@react-native-ohos/react-native-inappbrowser-reborn/harmony/inappbrowser.har"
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

### 2.3. Configuring CMakeLists and Introducing InappbrowserRebornPackage

Open `entry/src/main/cpp/CMakeLists.txt` and add the following code:

```diff
+ set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")

# RNOH_BEGIN: manual_package_linking_1
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-inappbrowser-reborn/src/main/cpp" ./inappbrowser-reborn)
# RNOH_END: manual_package_linking_1

# RNOH_BEGIN: manual_package_linking_2
+ target_link_libraries(rnoh_app PUBLIC rnoh_inappbrowser_reborn)
# RNOH_END: manual_package_linking_2
```

Open `entry/src/main/cpp/PackageProvider.cpp` and add the following code:

```diff
#include "RNOH/PackageProvider.h"
#include "generated/RNOHGeneratedPackage.h"
+ #include "InappbrowserRebornPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
        std::make_shared<RNOHGeneratedPackage>(ctx),
+       std::make_shared<InappbrowserRebornPackage>(ctx)
    };
}
```

### 2.4. Introducing RNInAppBrowserPackage to ArkTS

Open the `entry/src/main/ets/RNPackagesFactory.ts` file and add the following code:

```diff
  ...
+ import { RNInAppBrowserPackage } from '@react-native-ohos/react-native-inappbrowser-reborn/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
+   new RNInAppBrowserPackage(ctx),
  ];
}
```

</details>

## 2.5. Necessary configuration items

> [!TIP] The content of this module cannot be automatically generated by autolink and must always be manually configured.

### 2.5.1. Configuring Entry(This module always requires manual configuration)

1. Create **BrowserManagerAbility.ets** in **entry/src/main/ets/entryability**.

```
import { AbilityConstant, UIAbility, Want } from '@kit.AbilityKit';
import { hilog } from '@kit.PerformanceAnalysisKit';
import { window } from '@kit.ArkUI';

export default class BrowserManagerAbility extends UIAbility {

  onCreate(want: Want, launchParam: AbilityConstant.LaunchParam): void {
    hilog.info(0x0000, 'testTag', '%{public}s', 'Ability onCreate');
  }

  onDestroy(): void {
    hilog.info(0x0000, 'testTag', '%{public}s', 'Ability onDestroy');
  }

  onWindowStageCreate(windowStage: window.WindowStage): void {
    // Main window is created, set main page for this ability
    hilog.info(0x0000, 'testTag', '%{public}s', 'Ability onWindowStageCreate');

    windowStage.loadContent('pages/BrowserManagerPage', (err) => {
      if (err.code) {
        hilog.error(0x0000, 'testTag', 'Failed to load the content. Cause: %{public}s', JSON.stringify(err) ?? '');
        return;
      }
      hilog.info(0x0000, 'testTag', 'Succeeded in loading the content.');
    });
  }

  onWindowStageDestroy(): void {
    // Main window is destroyed, release UI related resources
    hilog.info(0x0000, 'testTag', '%{public}s', 'Ability onWindowStageDestroy');
  }

  onForeground(): void {
    // Ability has brought to foreground
    hilog.info(0x0000, 'testTag', '%{public}s', 'Ability onForeground');
  }

  onBackground(): void {
    // Ability has back to background
    hilog.info(0x0000, 'testTag', '%{public}s', 'Ability onBackground');
  }
}

```

2. Register **BrowserManagerAbility** in **entry/src/main/module.json5**.

```
"abilities":[{
    "name": "BrowserManagerAbility",
    "srcEntry": "./ets/entryability/BrowserManagerAbility.ets",
    "description": "$string:EntryAbility_desc",
    "icon": "$media:icon",
    "startWindowIcon": "$media:startIcon",
    "startWindowBackground": "$color:start_window_background",
    "visible": true,
  }
...
]
```

3. Create **BrowserManagerPage.ets** in **entry/src/main/ets/pages**.

```
import { BrowserPage } from '@react-native-ohos/react-native-inappbrowser-reborn/Index'

@Entry
@Component
struct ChromeTabsManagerPage {
  build() {
    Row(){
      Column(){
        BrowserPage();
      }
      .width('100%')
    }
    .height('100%')
  }

}
```

4. Add the following configuration to **entry/src/main/resources/base/profile/main_pages.json**:

```
{
 "src": [
  "pages/Index",
  "pages/BrowserManagerPage"
 ]
}
```

5. If you want to warm up the browser client in your application to accelerate its startup, add the following content to **BrowserManagerAbility**:

```
import { RNInAppBrowserModule } from '@react-native-ohos/react-native-inappbrowser-reborn/ts';

export default class BrowserManagerAbility extends UIAbility {

  onCreate(want: Want, launchParam: AbilityConstant.LaunchParam): void {
    hilog.info(0x0000, 'testTag', '%{public}s', 'Ability onCreate');
    RNInAppBrowserModule.start();
  }
}
```

## 2.6. Running

Click the `sync` button in the upper right corner.

Alternatively, run the following instruction on the terminal:

```bash
cd entry
ohpm install
```

Then build and run the code.

## 3. Constraints

### 3.1. Compatibility

This document is verified based on the following versions:

1. RNOH: 0.72.96; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
2. RNOH: 0.72.33; SDK: HarmonyOS NEXT B1; IDE: DevEco Studio: 5.0.3.900; ROM: Next.0.0.71;
3. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
4. RNOH: 0.82.1; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

## 4. Properties

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

**iOS Options**
| Name                          | Description                                                  | Type    | Required | Platform | HarmonyOS Support |
| ----------------------------- | ------------------------------------------------------------ | ------- | -------- | -------- | ----------------- |
| dismissButtonStyle            | The style of the dismiss button. [done/close/cancel]         | String  | no       | iOS      | yes               |
| preferredBarTintColor         | The color to tint the background of the navigation bar and the toolbar. [white/#FFFFFF] | String  | no       | iOS      | yes               |
| preferredControlTintColor     | The color to tint the control buttons on the navigation bar and the toolbar. [gray/#808080] | String  | no       | iOS      | yes               |
| readerMode                    | A value that specifies whether Safari should enter Reader mode, if it is available. [true/false] | Boolean | no       | iOS      | no                |
| animated                      | Animate the presentation. [true/false]                       | Boolean | no       | iOS      | no                |
| modalPresentationStyle        | The presentation style for modally presented view controllers. [automatic/none/fullScreen/pageSheet/formSheet/currentContext/custom/overFullScreen/overCurrentContext/popover] | String  | no       | iOS      | no                |
| modalTransitionStyle          | The transition style to use when presenting the view controller. [coverVertical/flipHorizontal/crossDissolve/partialCurl] | String  | no       | IOS      | no                |
| modalEnabled                  | Present the SafariViewController modally or as push instead. [true/false] | Boolean | no       | iOS      | no                |
| enableBarCollapsing           | Determines whether the browser's tool bars will collapse or not. [true/false] | Boolean | no       | iOS      | no                |
| ephemeralWebSession           | Prevent re-use cookies of previous session (openAuth only) [true/false] | Boolean | no       | iOS      | no                |
| formSheetPreferredContentSize | Custom size for iPad formSheet modals [{width: 400, height: 500}] | Boolean | no       | iOS      | no                |

**Android Options**
| Name                      | Description                                                  | Type    | Required | Platform | HarmonyOS Support |
| ------------------------- | ------------------------------------------------------------ | ------- | -------- | -------- | ----------------- |
| showTitle                 | Sets whether the title should be shown in the custom tab. [true/false] | Boolean | no       | Android  | no                |
| toolbarColor              | Sets the toolbar color. [gray/#808080]                       | String  | no       | Android  | no                |
| secondaryToolbarColor     | Sets the color of the secondary toolbar. [white/#FFFFFF]     | String  | no       | Android  | no                |
| navigationBarColor        | Sets the navigation bar color. [gray/#808080]                | String  | no       | Android  | no                |
| navigationBarDividerColor | Sets the navigation bar divider color. [white/#FFFFFF]       | String  | no       | Android  | no                |
| enableUrlBarHiding        | Enables the url bar to hide as the user scrolls down on the page. [true/false] | String  | no       | Android  | no                |
| enableDefaultShare        | Adds a default share item to the menu. [true/false]          | String  | no       | Android  | no                |
| animations                | Sets the start and exit animations. [{ startEnter, startExit, endEnter, endExit }] | Object  | no       | Android  | no                |
| headers                   | The data are key/value pairs, they will be sent in the HTTP request headers for the provided url. [{ 'Authorization': 'Bearer ...' }] | Object  | no       | Android  | no                |
| forceCloseOnRedirection   | Open Custom Tab in a new task to avoid issues redirecting back to app scheme. [true/false] | Boolean | no       | Android  | no                |
| hasBackButton             | Sets a back arrow instead of the default X icon to close the custom tab. [true/false] | Boolean | no       | Android  | no                |
| browserPackage            | Package name of a browser to be used to handle Custom Tabs.  | Boolean | no       | Android  | no                |
| showInRecents             | Determining whether browsed website should be shown as separate entry in Android recents/multitasking view. [true/false] | Boolean | no       | Android  | no                |
| includeReferrer           | Determining whether to include your package name as referrer for the website to track. [true/false] | Boolean | no       | Android  | no                |

## 5. API

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

| Name         | Description                                                  | Type     | Required | Platform    | HarmonyOS Support |
| ------------ | ------------------------------------------------------------ | -------- | -------- | ----------- | ----------------- |
| open         | Opens the in-app browser.                                    | function | no       | iOS/Android | yes               |
| close        | Closes the currently presented browser.                      | function | no       | iOS/Android | yes               |
| openAuth     | Opens the authentication session.                             | function | no       | iOS/Android | yes               |
| closeAuth    | Closes the current authentication session.                    | function | no       | iOS/Android | yes               |
| isAvailable  | Detects if the device supports this feature.                  | function | no       | iOS/Android | yes               |
| onStart      | Used to warm up the browser to speed up navigation and indicates that a given URL may be loaded in the future. In HarmonyOS, it is named start with the same functionality. | function | no       | Android     | yes               |
| warmup       | Warms up the browser process.                                 | function | no       | Android     | yes               |
| mayLaunchUrl | Pre-loads the URL that may be navigated to.                  | function | no       | Android     | yes               |

## 6. Known Issues

- [ ] Failed to enable/disable the reading mode for the browser: [issue#1](https://github.com/react-native-oh-library/react-native-inappbrowser/issues/1)
- [ ] Failed to make the browser window open with an animation: [issue#2](https://github.com/react-native-oh-library/react-native-inappbrowser/issues/2)
- [ ] Failed to set the style of the web view controller for the browser: [issue#3](https://github.com/react-native-oh-library/react-native-inappbrowser/issues/3)
- [ ] Failed to set the browser's transition style: [issue#4](https://github.com/react-native-oh-library/react-native-inappbrowser/issues/4)
- [ ] Failed to set the browser's push mode: [issue#5](https://github.com/react-native-oh-library/react-native-inappbrowser/issues/5)
- [ ] Failed to collapse the toolbar for the browser: [issue#6](https://github.com/react-native-oh-library/react-native-inappbrowser/issues/6)
- [ ] Failed to specify whether to reuse the cookie of the previous session for the browser: [issue#7](https://github.com/react-native-oh-library/react-native-inappbrowser/issues/7)
- [ ] Failed to customize the size of the modal box for the browser: [issue#8](https://github.com/react-native-oh-library/react-native-inappbrowser/issues/8)

## 7. Others

## 8. License

This project is licensed under [The MIT License (MIT)](https://github.com/proyecto26/react-native-inappbrowser/blob/develop/LICENSE).
