> Template version: v0.4.1

# <center>react-native-drawer-layout-polyfill</center>

## Introduction

react-native-drawer-layout-polyfill provides sliding drawer menu functionality, helping developers implement cross-platform navigation experiences.

## Installation and Usage

Projects using the RNOH0.61 framework need to be configured according to this document. RNOH0.61 Framework Guidance Document: https://gitcode.com/CPF-RN/usage-docs/blob/br_rnoh0.61/en/rnoh0.61_usage.md

Navigate to your project directory and run the following command:

**npm**

```bash
npm install react-native-drawer-layout-polyfill@2.0.0
```

**yarn**

```bash
yarn add react-native-drawer-layout-polyfill@2.0.0
```

## Constraints and Limitations

### Compatibility

The documentation content has been verified based on the following versions:

1. RNOH: 0.61; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

## Usage Example

The following code demonstrates the basic usage scenario of this library:

> [!WARNING] When using, the imported library name remains unchanged.

```javascript
import React, { useState, useRef } from "react";
import { Button, Text, StyleSheet, View, TextInput } from "react-native";
import DrawerLayout from "react-native-drawer-layout-polyfill";

const App = () => {
  const drawerLayoutRef = useRef<{ openDrawer: () => void, closeDrawer: () => void }>(null);
  const [drawerPosition, setDrawerPosition] = useState("left");
  const [keyboardDismissMode, setKeyboardDismissMode] = useState("none");
  const [drawerLockMode, setDrawerLockMode] = useState("unlocked ");
  const [isOpen, setIsOpen] = useState("close");
  const [drawerSlideOutput, setDrawerSlideOutput] = useState("");
  const [drawerStateChangedOutput, setDrawerStateChangedOutput] = useState("");
  const [drawerWidth, setDrawerWidth] = useState(300);
  const [value, onChangeText] = useState("");

  const open = () => {
    drawerLayoutRef.current?.openDrawer();
  };

  const close = () => {
    drawerLayoutRef.current?.closeDrawer();
  };

  const changeDrawerPosition = () => {
    console.log("DrawerPosition - Modify the position of the popup box", drawerPosition);
    if (drawerPosition === "left") {
      setDrawerPosition("right");
    } else {
      setDrawerPosition("left");
    }
  };

  const changeDrawerHideKeyboard = () => {
    console.log("KeyboardDismissMode - Hide Soft Keyboard or Not", keyboardDismissMode);
    if (keyboardDismissMode === "none") {
      setKeyboardDismissMode("on-drag");
    } else {
      setKeyboardDismissMode("none");
    }
  };

  const changeDrawerWidth = () => {
    console.log("DrawerWidth - Modify the width of the popup", drawerWidth);
    if (value && Number(value) >= 100) {
      setDrawerWidth(Number(value));
    }
  };

  const changeDrawerLockMode = (type: string) => {
    console.log("DrawerLockMode - Modify the pop-up lock mode", type);
    setDrawerLockMode(type);
  };

  const handleDrawerOpen = (e: any) => {
    console.log("OnDrawerOpen - Open the callback of the pop-up box");
    setIsOpen("open");
  };

  const handleDrawerClose = (e: any) => {
    console.log("onDrawerClose - Callback for closing the drawer");
    setIsOpen("close");
  };

  const handleDrawerSlide = (e: any) => {
    console.log("onDrawerSlide - Callback function triggered when the navigation drawer is interacted with");
    setDrawerSlideOutput(JSON.stringify(e.nativeEvent));
  };

  const handleDrawerStateChanged = (e: any) => {
    console.log("onDrawerStateChanged - Callback function when the state of the navigation view changes");
    setDrawerStateChangedOutput(JSON.stringify(e));
  };

  const navigationView = (
    <View style={styles.navigationContainer}>
      <Text style={styles.textCommon}>I'm in the Drawer!</Text>
      <Text style={styles.textCommon}>Drawer status:{isOpen}</Text>
      <Text style={styles.textCommon}>
        Triggered during drawer open/close process:{drawerSlideOutput}
      </Text>
      <Text style={styles.textCommon}>
        Triggered during drawer state change:{drawerStateChangedOutput}
      </Text>
      <Button
        style={styles.buttonMargin}
        title="Close Drawer"
        onPress={() => close()}
      />
    </View>
  );

  return (
    <DrawerLayout
      ref={drawerLayoutRef}
      drawerWidth={drawerWidth}
      drawerPosition={drawerPosition}
      renderNavigationView={() => navigationView}
      keyboardDismissMode={keyboardDismissMode}
      drawerLockMode={drawerLockMode}
      drawerBackgroundColor="red"
      statusBarBackgroundColor="blue"
      onDrawerOpen={handleDrawerOpen}
      onDrawerClose={handleDrawerClose}
      onDrawerSlide={handleDrawerSlide}
      onDrawerStateChanged={handleDrawerStateChanged}
    >
      <View style={styles.container}>
        <Text style={styles.textCommon}>
          Set navigation view lock mode:{drawerLockMode}
        </Text>
        <Text style={styles.textCommon}>
          Whether to hide soft keyboard:{keyboardDismissMode}
        </Text>
        <Text style={styles.textCommon}>Drawer status:{isOpen}</Text>
        <Text style={styles.textCommon}>
          Triggered during drawer open/close process:{drawerSlideOutput}
        </Text>
        <Text style={styles.textCommon}>
          Triggered during drawer state change:{drawerStateChangedOutput}
        </Text>
        <Button title="Open Drawer" onPress={() => open()} />
        <View style={styles.buttonMargin}></View>
        <Button title="Change Drawer Position" onPress={() => changeDrawerPosition()} />
        <View style={styles.buttonMargin}></View>
        <Button
          title="Hide Keyboard During Drawer Animation"
          onPress={() => changeDrawerHideKeyboard()}
        />
        <View style={styles.buttonMargin}></View>
        <Button
          title="Set Navigation View Lock Mode- unlocked "
          onPress={() => changeDrawerLockMode("unlocked")}
        />
        <View style={styles.buttonMargin}></View>
        <Button
          title="Set Navigation View Lock Mode- locked-closed"
          onPress={() => changeDrawerLockMode("locked-closed")}
        />
        <View style={styles.buttonMargin}></View>
        <Button
          title="Set Navigation View Lock Mode- locked-open"
          onPress={() => changeDrawerLockMode("locked-open")}
        />
        <View style={styles.buttonMargin}></View>
        <TextInput
          style={{
            height: 40,
            borderColor: "gray",
            borderWidth: 1,
            width: 300,
          }}
          onChangeText={(text) => onChangeText(text)}
          value={value}
        />
        <View style={styles.buttonMargin}></View>
        <Button title="Change Drawer Width" onPress={() => changeDrawerWidth()} />
      </View>
    </DrawerLayout>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    alignItems: "center",
    justifyContent: "center",
    paddingTop: 50,
    padding: 8,
  },
  navigationContainer: {
    flex: 1,
    paddingTop: 50,
    padding: 8,
  },
  textCommon: {
    marginBottom: 10,
    fontSize: 15,
  },
  buttonMargin: {
    marginBottom: 5,
  },
});

export default App;
```

## Interface Description

> [!TIP] The "Platform" column indicates which platforms the property supports in the original third-party library.

> [!TIP] The "HarmonyOS Support" column with "yes" indicates HarmonyOS platform supports this property; "no" indicates no support; "partially" indicates partial support. Usage method is consistent across platforms, with effects corresponding to iOS or Android effects.

### Properties
| Name       | Parameter Type     | Required  | Platform  | HarmonyOS Platform Support | Description |
|------------|------------|----------------------|------|-----|----------------|
| renderNavigationView     | function | YES | Android IOS | YES | A method to render a slide-out navigation view on the screen edge.|
| drawerPosition           | string   | NO  | Android IOS | YES | Specifies the side from which the drawer slides in. Default is left. Enum type: ('left', 'right'). |
| drawerWidth              | number | NO | Android IOS | YES | Specifies the width of the drawer, more precisely, the width of the view sliding in from the window edge.|
| keyboardDismissMode      | string | NO | Android IOS | YES | Determines whether dragging will dismiss the soft keyboard. Value none (default) means dragging will not dismiss the soft keyboard; value on-drag means the soft keyboard will be dismissed during dragging.|
| drawerLockMode           | string | NO | Android IOS | YES| Specifies the lock mode of the drawer. The drawer can be locked into three states: unlocked (default): drawer responds to touch gestures and supports open/close operations; locked-closed: drawer remains closed and cannot be opened with gestures; locked-open: drawer remains open and cannot be closed with gestures. |
| drawerBackgroundColor    | string | NO | Android IOS | YES | Specifies the background color of the drawer, default is white. To set drawer opacity, use rgba color values.|
| statusBarBackgroundColor | string | NO | Android | NO | Makes the drawer occupy the full screen and draw the status bar background to allow expansion over the status bar. This feature is effective only on API level 21 and above, not supported on iOS and HarmonyOS systems.|
| onDrawerOpen             | function | NO | Android IOS | YES | Callback function after the navigation view is opened.|
| onDrawerClose            | function | NO | Android IOS | YES | Callback function after the navigation view is closed.|
| onDrawerSlide            | function | NO | Android IOS | YES | Callback function when navigation view interaction occurs.|
| onDrawerStateChanged     | function | NO | Android IOS | YES | Callback function when navigation view state changes. Three states: idle - no interaction occurring; dragging - interaction in progress; settling - interaction occurring and navigation view is completing its close/open animation.|            

### Methods
| Name       |  Required  | Platform  | HarmonyOS Platform Support | Description |
|-----------|--------|------|-----|----------------|
| openDrawer  | NO | Android IOS | YES | Open the drawer.|
| closeDrawer | NO | Android IOS | YES | Close the drawer.|

## Known Issues

- [ ] Property statusBarBackgroundColor not supported on HarmonyOS, this native library only supports Android. [issue#10](https://github.com/rnc-archive/react-native-drawer-layout-polyfill/issues/10)

## Other
   
## Directory Structure
````
/react-native-drawer-layout-polyfill
├── README.md                # Project description file
├── package.json             # npm package configuration file
└── src/                     # Source code directory
    └── index.js             # Entry file         
````

## Open Source License

This project is based on [The MIT License (MIT)](https://www.mit-license.org/), please feel free to enjoy and participate in open source.