> Documentation template: v0.4.1

# <center>react-native-tab-navigator</center>

This project is based on [react-native-tab-navigator](https://github.com/ptomasroos/react-native-tab-navigator).

| Third-party library name | Third-party library version | Release information | Supported RN version | Autolink | Compiled API version | Community baseline version | npm address |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-tab-navigator  | ~ 0.4.0     | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-tab-navigator/releases) | 0.61.* | No | API12+ | 0.3.4 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-tab-navigator) |

## Introduction

react-native-tab-navigator can be used to implement tab bar switching scenarios in applications.

## Download and Installation

Projects using the RNOH0.61 framework need to be configured according to this document. RNOH0.61 Framework Guidance Document: https://gitcode.com/CPF-RN/usage-docs/blob/br_rnoh0.61/en/rnoh0.61_usage.md

Enter the project directory and enter the following command:

**npm**

```bash
npm install @react-native-ohos/react-native-tab-navigator
```

**yarn**

```bash
yarn add @react-native-ohos/react-native-tab-navigator
```

## Constraints and Limitations

### Compatibility

The content of this document is based on the following versions verified:

1. RNOH: 0.61; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

## Usage Example

The following code demonstrates the basic usage scenario of this library:

> [!WARNING] When using, the imported library name remains unchanged.

```javascript
import React, { useState } from "react";
import { View, StyleSheet, Text, Image } from "react-native";
import TabNavigator from "react-native-tab-navigator";

const HOME_IMAGE = [
  require("../assets/tab-navigator/home_unselected.svg"),
  require("../assets/tab-navigator/home_selected.svg"),
];
const PROFILE_IMAGE = [
  require("../assets/tab-navigator/profile_unselected.svg"),
  require("../assets/tab-navigator/profile_selected.svg"),
];

const App = () => {
  const [selectedTab, setSelectedTab] = useState("home");
  return (
    <View style={styles.container}>
      <TabNavigator style={styles.tabContainer}>
        <TabNavigator.Item
          selected={selectedTab === "home"}
          title="Home"
          selectedTitleStyle={{ color: "#3496f0" }}
          renderIcon={() => (
            <Image source={HOME_IMAGE[0]} style={styles.iconSize} />
          )}
          renderSelectedIcon={() => (
            <Image source={HOME_IMAGE[1]} style={styles.iconSize} />
          )}
          onPress={() => setSelectedTab("home")}
        >
          <Home />
        </TabNavigator.Item>
        <TabNavigator.Item
          selected={selectedTab === "profile"}
          title="Profile"
          selectedTitleStyle={{ color: "#3496f0" }}
          renderIcon={() => (
            <Image source={PROFILE_IMAGE[0]} style={styles.iconSize} />
          )}
          renderSelectedIcon={() => (
            <Image source={PROFILE_IMAGE[1]} style={styles.iconSize} />
          )}
          onPress={() => setSelectedTab("profile")}
        >
          <Profile />
        </TabNavigator.Item>
      </TabNavigator>
    </View>
  );
};

function Home() {
  return (
    <View style={styles.tabContainer}>
      <Text style={styles.welcome}>Home</Text>
    </View>
  );
}

function Profile() {
  return (
    <View style={styles.tabContainer}>
      <Text style={styles.welcome}>Profile</Text>
    </View>
  );
}

export default App;
```

## Properties

> [!TIP] The "Platform" column indicates the platforms supported by the original third-party library for this attribute.

> [!TIP] The "HarmonyOS Support" column indicates whether the HarmonyOS platform supports this attribute: "yes" means supported, "no" means not supported, and "partially" means partially supported. The usage method is consistent across platforms, and the effect is consistent with iOS or Android.

### TabNavigator props
| Name       | Parameter Type     | Required | Platform  | HarmonyOS Support | Description |
|------------|--------------------|----------|-----------|-------------------|-------------|
| sceneStyle        |  object (style) | No       | iOS/Android | Yes               | Defines the style of the rendered scene |
| tabBarStyle       |  object (style) | No       | iOS/Android | Yes               | Defines the TabBar style |
| tabBarShadowStyle |  object (style) | No       | iOS/Android | Yes               | Defines the tabBar shadow style |
| hidesTabTouch     |  boolean        | No       | iOS/Android | Yes               | Disables the Tab onPress opacity |

### TabNavigator.Item props

| Name       | Parameter Type     | Required | Platform  | HarmonyOS Support | Description |
|------------|--------------------|----------|-----------|-------------------|-------------|
| renderIcon         |  function         | No       | iOS/Android | Yes               | Returns the Item icon |
| renderSelectedIcon |  function         | No       | iOS/Android | Yes               | Returns the selected Item icon |
| badgeText          |  string or number | No       | iOS/Android | Yes               | Item badge text |
| renderBadge        |  function         | No       | iOS/Android | Yes               | Returns the Item badge |
| title              |  string           | No       | iOS/Android | Yes               | Item title |
| titleStyle         |  style            | No       | iOS/Android | Yes               | Item title style |
| selectedTitleStyle |  style            | No       | iOS/Android | Yes               | Selected Item title style |
| tabStyle           |  style            | No       | iOS/Android | Yes               | Tab style |
| selected           |  boolean          | No       | iOS/Android | Yes               | Returns whether the item is selected |
| onPress            |  function         | No       | iOS/Android | Yes               | Item onPress method |
| allowFontScaling   |  boolean          | No       | iOS/Android | Yes               | Allows title font scaling |
| accessible         |  boolean          | No       | iOS/Android | Yes               | Indicates whether this item is an accessibility element |
| accessibilityLabel |  string           | No       | iOS/Android | Yes               | Overrides the screen reader's text |
| testID             |  string           | No       | iOS/Android | Yes               | Used to locate this item in end-to-end tests |

## Remaining Issues

## Other

## Directory Structure
````
rntpc_react-native-tab-navigator
├── example/ # Example project
├── TabNavigator.harmony.js  # Functional implementation
├── TabNavigator.js  # Component entry
├── TabNavigatorItem.js
├── StaticContainer.js
├── Tab.js  # Tab
├── TabBar.js  # TabBar
├── package.json  # npm package configuration         
├── LICENSE  # MIT license
├── README.md  # Project documentation  
````

## Contributing Code

During use, if you encounter any problems, you can submit an [Issue](https://gitcode.com/openharmony-sig/rntpc_react-native-tab-navigator/issues), and we also welcome you to submit a [PR](https://gitcode.com/openharmony-sig/rntpc_react-native-tab-navigator/pulls).

## Open Source License

This project is based on [The MIT License (MIT)](https://github.com/ptomasroos/react-native-tab-navigator/blob/master/LICENSE), please feel free to enjoy and participate in open source.