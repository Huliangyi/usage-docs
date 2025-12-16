> Template version: v0.2.2

<p align="center">
  <h1 align="center"> <code>react-native-inappbrowser-reborn</code> </h1>
</p>
<p align="center">
    <a href="https://github.com/proyecto26/react-native-inappbrowser">
        <img src="https://img.shields.io/badge/platforms-android%20|%20ios%20|%20harmony%20-lightgrey.svg" alt="Supported platforms" />
    </a>
        <a href="https://github.com/proyecto26/react-native-inappbrowser/blob/develop/LICENSE">
        <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License" />
    </a>
</p>

> [!TIP] [GitHub address](https://github.com/react-native-oh-library/react-native-inappbrowser)

## Installation and Usage

Please refer to the Releases page of the third-party library for the corresponding version information

| Third-party Library Version | Release Information                                                     | Supported RN Version |
|-------| ------------------------------------------------------------ | ---------- |
| <= 3.7.0-0.0.4@deprecated | [@react-native-oh-tpl/react-native-inappbrowser-reborn Releases(deprecated)](https://github.com/react-native-oh-library/react-native-inappbrowser/releases) | 0.72       |
| 3.7.1 | [@react-native-ohos/react-native-inappbrowser-reborn Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-inappbrowser/releases)                        | 0.72       |
| 3.8.0 | [@react-native-ohos/react-native-inappbrowser-reborn Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-inappbrowser/releases)                        | 0.77       |

For older versions not published on npm, please refer to the [Installation Guide](/en/tgz-usage-en.md) to install the tgz package.

Go to the project directory and execute the following instruction:

<!-- tabs:start -->

#### **npm**

```
npm install @react-native-ohos/react-native-inappbrowser-reborn
```

#### **yarn**

```
yarn add @react-native-ohos/react-native-inappbrowser-reborn
```

The following code shows the basic use scenario of the repository:

> [!TIP] The name of the imported repository remains unchanged.

```tsx
// create txs file,For example (BrowserDemo.tsx):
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

```tsx
// create utils.tsx in the same directory as the BrowserDemo.tsx file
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

## Use Codegen

This library has been adapted for `Codegen`. Before using it, you need to proactively generate the bridge code for the third-party library. For details, please refer to the [Codegen Usage Documentation](/en/codegen.md).

## Link

|                           | Is supported autolink | Supported RN Version |
|---------------------------|-----------------------|----------------------|
| ~3.8.0                    | No                    |  0.77                |
| ~3.7.1                    | Yes                   |  0.72                |
| <= 3.7.0-0.0.4@deprecated | No                    |  0.72                |

Using AutoLink need to be configured according to this document, Autolink Framework Guide Documentation: https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

If the version you use supports Autolink and the project has been connected to Autolink, skip the ManualLink configuration.
<details>
  <summary>ManualLink: this step is a guide to manually configure native dependencies.</summary>

First, use DevEco Studio to open the HarmonyOS project `harmony` in the project directory.

### 1. Adding the overrides Field to oh-package.json5 File in the Root Directory of the Project

```json
{
  ...
  "overrides": {
    "@rnoh/react-native-openharmony" : "./react_native_openharmony"
  }
}
```

### 2. Introducing Native Code

Currently, two methods are available:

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

```
cd entry
ohpm install
```

Method 2: Directly link to the source code.

> [!TIP] For details, see [Directly Linking Source Code](https://gitee.com/react-native-oh-library/usage-docs/blob/master/en/link-source-code.md).

### 3.Configuring CMakeLists and Introducing InappbrowserRebornPackage

> If you are using version <= 3.7.0-0.0.4, please skip this chapter.

open `entry/src/main/cpp/CMakeLists.txt` and add:

```cmake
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
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-inappbrowser-reborn/src/main/cpp" ./inappbrowser-reborn)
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
+ target_link_libraries(rnoh_app PUBLIC rnoh_inappbrowser_reborn)
# RNOH_END: manual_package_linking_2
```

open `entry/src/main/cpp/PackageProvider.cpp` and add:

```c++
#include "RNOH/PackageProvider.h"
#include "generated/RNOHGeneratedPackage.h"
#include "SamplePackage.h"
+ #include "InappbrowserRebornPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
        std::make_shared<RNOHGeneratedPackage>(ctx),
        std::make_shared<SamplePackage>(ctx),
+       std::make_shared<InappbrowserRebornPackage>(ctx)
    };
}
```

### 4. Introducing RNInAppBrowserPackage to ArkTS

Open the `entry/src/main/ets/RNPackagesFactory.ts` file and add the following code:

```diff
  ...
+ import { RNInAppBrowserPackage } from '@react-native-ohos/react-native-inappbrowser-reborn/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
    new SamplePackage(ctx),
+   new RNInAppBrowserPackage(ctx),
  ];
}
```

</details>

## Necessary configuration items

> [!TIP] The content of this module cannot be automatically generated by autolink and must always be manually configured.

### Configuring Entry(This module always requires manual configuration)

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

## Running

Click the `sync` button in the upper right corner.

Alternatively, run the following instruction on the terminal:

```
cd entry
ohpm install
```

Then build and run the code.

## Constraints

### Compatibility

To use this repository, you need to use the correct React-Native and RNOH versions. In addition, you need to use DevEco Studio and the ROM on your phone.

Verified in the following versions.

1. RNOH: 0.72.96; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
2. RNOH: 0.72.33; SDK: HarmonyOS NEXT B1; IDE: DevEco Studio: 5.0.3.900; ROM: Next.0.0.71;
3. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

## API

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

| Name         | Description                                                  | Type     | Required | Platform    | HarmonyOS Support |
| ------------ | ------------------------------------------------------------ | -------- | -------- | ----------- | ----------------- |
| open         | Opens the url with Safari in a modal on iOS using SFSafariViewController, and Chrome in a new custom tab on Android. On iOS, the modal Safari will not share cookies with the system Safari. | function | no       | iOS/Android | yes               |
| close        | Dismisses the system's presented web browser.                | function | no       | iOS/Android | yes               |
| openAuth     | Opens the url with Safari in a modal on iOS using SFAuthenticationSession/ASWebAuthenticationSession, and Chrome in a new custom tab on Android. On iOS, the user will be asked whether to allow the app to authenticate using the given url (OAuth flow with deep linking redirection). | function | no       | iOS/Android | yes               |
| closeAuth    | Dismisses the current authentication session.                | function | no       | iOS/Android | yes               |
| isAvailable  | Detect if the device supports this plugin.                   | function | no       | iOS/Android | yes               |
| onStart      | Initialize a bound background service so the application can communicate its intention to the browser. After the service is connected, the client can be used to Warms up the browser to make navigation faster and indicates that a given URL may be loaded in the future. - Android Only. | function | no       | Android     | yes               |
| warmup       | Warm up the browser process - Android Only.                  | function | no       | Android     | yes               |
| mayLaunchUrl | Tells the browser of a likely future navigation to a URL. The most likely URL has to be specified first. Optionally, a list of other likely URLs can be provided. They are treated as less likely than the first one, and have to be sorted in decreasing priority order. These additional URLs may be ignored. All previous calls to this method will be deprioritized - Android Only. | function | no       | Android     | yes               |

## Properties

**iOS Options**
| Name                          | Description                                                  | Type    | Required | Platform | HarmonyOS Support |
| ----------------------------- | ------------------------------------------------------------ | ------- | -------- | -------- | ----------------- |
| dismissButtonStyle            | The style of the dismiss button. [done/close/cancel]         | String  | NO       | iOS      | yes               |
| preferredBarTintColor         | The color to tint the background of the navigation bar and the toolbar. [white/#FFFFFF] | String  | NO       | iOS      | yes               |
| preferredControlTintColor     | The color to tint the control buttons on the navigation bar and the toolbar. [gray/#808080] | String  | NO       | iOS      | yes               |
| readerMode                    | A value that specifies whether Safari should enter Reader mode, if it is available. [true/false] | Boolean | NO       | iOS      | NO                |
| animated                      | Animate the presentation. [true/false]                       | Boolean | NO       | iOS      | NO                |
| modalPresentationStyle        | The presentation style for modally presented view controllers. [automatic/none/fullScreen/pageSheet/formSheet/currentContext/custom/overFullScreen/overCurrentContext/popover] | String  | NO       | iOS      | NO                |
| modalTransitionStyle          | The transition style to use when presenting the view controller. [coverVertical/flipHorizontal/crossDissolve/partialCurl] | String  | NO       | IOS      | NO                |
| modalEnabled                  | Present the SafariViewController modally or as push instead. [true/false] | Boolean | NO       | iOS      | NO                |
| enableBarCollapsing           | Determines whether the browser's tool bars will collapse or not. [true/false] | Boolean | NO       | iOS      | NO                |
| ephemeralWebSession           | Prevent re-use cookies of previous session (openAuth only) [true/false] | Boolean | NO       | iOS      | NO                |
| formSheetPreferredContentSize | Custom size for iPad formSheet modals [{width: 400, height: 500}] | Boolean | NO       | iOS      | NO                |

**Android Options**
| Name                      | Description                                                  | Type    | Required | Platform | HarmonyOS Support |
| ------------------------- | ------------------------------------------------------------ | ------- | -------- | -------- | ----------------- |
| showTitle                 | Sets whether the title should be shown in the custom tab. [true/false] | Boolean | NO       | Android  | NO                |
| toolbarColor              | Sets the toolbar color. [gray/#808080]                       | String  | NO       | Android  | NO                |
| secondaryToolbarColor     | Sets the color of the secondary toolbar. [white/#FFFFFF]     | String  | NO       | Android  | NO                |
| navigationBarColor        | Sets the navigation bar color. [gray/#808080]                | String  | NO       | Android  | NO                |
| navigationBarDividerColor | Sets the navigation bar divider color. [white/#FFFFFF]       | String  | NO       | Android  | NO                |
| enableUrlBarHiding        | Enables the url bar to hide as the user scrolls down on the page. [true/false] | String  | NO       | Android  | NO                |
| enableDefaultShare        | Adds a default share item to the menu. [true/false]          | String  | NO       | Android  | NO                |
| animations                | Sets the start and exit animations. [{ startEnter, startExit, endEnter, endExit }] | Object  | NO       | Android  | NO                |
| headers                   | The data are key/value pairs, they will be sent in the HTTP request headers for the provided url. [{ 'Authorization': 'Bearer ...' }] | Object  | NO       | Android  | NO                |
| forceCloseOnRedirection   | Open Custom Tab in a new task to avoid issues redirecting back to app scheme. [true/false] | Boolean | NO       | Android  | NO                |
| hasBackButton             | Sets a back arrow instead of the default X icon to close the custom tab. [true/false] | Boolean | NO       | Android  | NO                |
| browserPackage            | Package name of a browser to be used to handle Custom Tabs.  | Boolean | NO       | Android  | NO                |
| showInRecents             | Determining whether browsed website should be shown as separate entry in Android recents/multitasking view. [true/false] | Boolean | NO       | Android  | NO                |
| includeReferrer           | Determining whether to include your package name as referrer for the website to track. [true/false] | Boolean | NO       | Android  | NO                |

## Known Issues

- [ ] Failed to enable/disable the reading mode for the browser: [#1](https://github.com/react-native-oh-library/react-native-inappbrowser/issues/1)
- [ ] Failed to make the browser window open with an animation: [#2](https://github.com/react-native-oh-library/react-native-inappbrowser/issues/2)
- [ ] Failed to set the style of the web view controller for the browser: [#3](https://github.com/react-native-oh-library/react-native-inappbrowser/issues/3)
- [ ] Failed to set the browser's transition style: [#4](https://github.com/react-native-oh-library/react-native-inappbrowser/issues/4)
- [ ] Failed to set the browser's push mode: [#5](https://github.com/react-native-oh-library/react-native-inappbrowser/issues/5)
- [ ] Failed to collapse the toolbar for the browser: [#6](https://github.com/react-native-oh-library/react-native-inappbrowser/issues/6)
- [ ] Failed to specify whether to reuse the cookie of the previous session for the browser: [#7](https://github.com/react-native-oh-library/react-native-inappbrowser/issues/7)
- [ ] Failed to customize the size of the modal box for the browser: [#8](https://github.com/react-native-oh-library/react-native-inappbrowser/issues/8)

## Others

## License

This project is licensed under [The MIT License (MIT)](https://github.com/proyecto26/react-native-inappbrowser/blob/develop/LICENSE).
