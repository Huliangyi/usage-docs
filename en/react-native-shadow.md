> Template version: v0.4.1

# <center>react-native-shadow</center>

This project is based on [react-native-shadow](https://github.com/879479119/react-native-shadow) development.

| Third-party Library Name | Third-party Library Version | Release Information | Supported RN Version | Autolink | Compile API Version | Community Baseline Version | NPM Address |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-shadow |  ~ 1.2.2-0.61.1    | [Gitcode Releases](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-shadow/releases?presetConfig={%22tags%22:3,%22release%22:0}) | 0.61.* | No | API12+ | 1.2.2 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-shadow) |

## Introduction

React native shadow allows a View (or other component) to cast blurry shadows on the background, creating a "floating" or "stereoscopic" visual effect.

## Installation and Usage

Projects using the RNOH0.61 framework need to be configured according to this document. RNOH0.61 Framework Guidance Document: https://gitcode.com/CPF-RN/usage-docs/blob/br_rnoh0.61/en/rnoh0.61_usage.md

Enter the project directory and enter the following command:

**npm**

```bash
npm install @react-native-ohos/react-native-shadow
```

**yarn**

```bash
yarn add @react-native-ohos/react-native-shadow
```

## Link

|                                      | Whether to support autolink | RN framework version |
|--------------------------------------|-----------------|------------|
| ~ 1.2.2-0.61.1                       |  No             |  0.61      |

This library's HarmonyOS side implementation depends on the native code of react-native-svg. If this library has already been introduced in the HarmonyOS project, there is no need to introduce it again, and you can skip the steps in this section and use it directly.

If not introduced, please refer to [react-native-svg documentation](https://gitcode.com/CPF-RN/usage-docs/blob/br_rnoh0.61/en/react-native-svg-capi.md#2-link) for introduction

## Constraints and Limitations

### Compatibility

The content of this document has been verified based on the following versions:

1. RNOH: 0.61; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

## Usage Example
The following code demonstrates the basic usage scenario of this library:

> [!WARNING] When using, the imported library name is `react-native-shadow`.

```javascript
import React, { Component } from 'react'
import {
  View,
  Text,
  ScrollView,
  StyleSheet,
} from 'react-native';
import { BoxShadow, BorderShadow } from 'react-native-shadow';

const ItemCard = ({ title, width, height, shadowColor, x, y, opacity, border, radius, color }) => (
  <BoxShadow
    setting={{
      width,
      height,
      color: shadowColor || "#000",
      border: border || 3,
      radius: radius || 8,
      opacity: opacity || 0.2,
      x: x || 0,
      y: y || 2
    }}>
    <View style={[styles.itemCard, { width, height, borderRadius: 8 }]}>
      <Text style={styles.itemTitle}>{title}</Text>
      <Text style={styles.itemSubtitle}>x: {x}</Text>
      <Text style={styles.itemSubtitle}>y: {y}</Text>
      <Text style={styles.itemSubtitle}>width: {width}</Text>
      <Text style={styles.itemSubtitle}>height: {height}</Text>
      <Text style={styles.itemSubtitle}>radius: {radius}</Text>
      <Text style={styles.itemSubtitle}>color: {shadowColor}</Text>
      <Text style={styles.itemSubtitle}>opacity: {opacity}</Text>
      <Text style={styles.itemSubtitle}>border: {border}</Text>
    </View>
  </BoxShadow>
)
export default class ShadowDemoPage extends Component {
  render() {
    return (
      <ScrollView contentContainerStyle={styles.scrollContent}>
        {/* BoxShadow */}
        <View style={styles.section}>
          <Text style={styles.sectionTitle}>BoxShadow</Text>
          <View style={styles.row}>
            <ItemCard
              title="Green Shadow"
              x={10}
              y={10}
              width={120}
              height={180}
              opacity={0.5}
              radius={20}
              border={10}
              shadowColor="#06d6a0"
            />
            <ItemCard
              title="Yellow Shadow"
              x={20}
              y={20}
              width={120}
              height={180}
              opacity={1}
              radius={40}
              border={20}
              shadowColor="#ffd166"
            />
          </View>
        </View>

        {/* BorderShadow */}
        <View style={styles.section}>
          <Text style={styles.sectionTitle}>BoxShadow</Text>
          <View style={styles.card}>
            <BorderShadow
              setting={{
                width: 150,
                color: "#ffd166",
                border: 10,
                opacity: 1,
                side: "bottom",
                inset: true,
                style: { marginBottom: 15 }
              }}
            >
              <View style={styles.cardContent} backgroundColor="#F5F5F5">
                <Text style={styles.cardText}>
                  Bottom Shadow
                </Text>
                <Text style={styles.borderSubtitle} marginTop={5}>
                  {`width: 150\ncolor: "#ffd166"\nborder: 10\nopacity: 1\nside: "bottom"\ninset: true`}
                </Text>
              </View>
            </BorderShadow>
          </View>
        </View>
      </ScrollView>
    )
  }
}

const styles = StyleSheet.create({
  scrollContent: {
    padding: 16
  },
  section: {
    marginBottom: 24,
  },
  sectionTitle: {
    fontSize: 16,
    color: '#666',
    marginBottom: 12
  },
  row: {
    marginBottom: 24,
    flexDirection: 'row',
    justifyContent: 'space-between'
  },
  itemCard: {
    backgroundColor: '#FFF',
    padding: 12,
    justifyContent: 'center'
  },
  itemTitle: {
    fontSize: 16,
    fontWeight: '600',
    marginBottom: 4
  },
  itemSubtitle: {
    fontSize: 12,
    color: '#999'
  },

  borderSubtitle: {
    fontSize: 12,
    color: '#000'
  },
  cardText: {
    fontSize: 16,
    fontWeight: '600',
    marginBottom: 4
  },
  card: {
    width: 300,
    backgroundColor: '#FFF',
    marginBottom: 16,
    borderRadius: 8,
    overflow: 'hidden'
  },
  cardContent: {
    width: 300,
    height: 145,
    borderRadius: 8,
    padding: 16
  },
})
```

## Usage Instructions

### BoxShadow Usage
```javascript
import { BoxShadow } from 'react-native-shadow'

const shadowOpt = {
  width:100,
  height:100,          
  color:"#000",
  border:2,
  radius:3,
  opacity:0.2,
  x:0,
  y:3,
  style:{ marginVertical:5 }
}

<BoxShadow setting={ shadowOpt }>
  <View style={{ width:100, height:100 }}/>
</BoxShadow>
```

### BorderShadow Usage
```javascript
import {BorderShadow} from 'react-native-shadow'

const shadowOpt = {
  width:100,
  color:"#000",
  border:2,
  opacity:0.2,
  style:{ marginVertical:5 },
  inset:false
}

<BorderShadow setting={ shadowOpt }>
  <View style={{ width:100, height:100 }}/>
</BorderShadow>
```

## Interface Description

> [!TIP] The "Platform" column indicates the platforms supported by the original third-party library for this attribute.

> [!TIP] The "HarmonyOS Platform Support" column indicates whether the HarmonyOS platform supports this attribute: yes means supported, no means not supported, and partially means partially supported. The usage method is consistent across platforms, and the effect is consistent with iOS or Android effects.

### Components
| Name | Parameter Type | Required | Platform | HarmonyOS Platform Support | Description |
|------------|------------|----------------------|------|-----|----------------|
| BoxShadow| BoxShadowProps | Yes | Android/IOS | Yes | BoxShadow component |
| BorderShadow | BorderShadowProps | Yes | Android/IOS | Yes | BorderShadow component |

### Properties
#### BoxShadowProps

| Name                           | Parameter Type          | Required          | Platform   | HarmonyOS Platform Support    | Description |
|------------------------------|--------------------|---------------|------|------------------|---------------|
| width                        | number             | No            | Android/IOS | Yes              | Width of sub components inside the shadow|
| height                       | number             | No            | Android/IOS | Yes              | Height of sub components inside the shadow |
| color                        | string             | No            | Android/IOS | Yes              | Shadow color|
| border                       | number             | No            | Android/IOS | Yes              | Shadow width|
| radius                       | number             | No            | Android/IOS | Yes              | Shadow Corner radius |
| opacity                      | number             | No            | Android/IOS | Yes              | Shadow transparency |
| x                            | number             | No            | Android/IOS | Yes              | X-axis offset |
| y                            | number             | No            | Android/IOS | Yes              | Y-axis offset |
| style                        | StyleProp<ViewStyle> | No          | Android/IOS | Yes              | Wrapper box style |

#### BorderShadowProps

| Name                           | Parameter Type          |         Required            | Platform   | OpenHarmony Platform Support    | Description |
|------------------------------|--------------------|---------------|----|------------------|---------------|
| width                        | number             | No           | Android/IOS | Yes              | Shadow width |
| color                        | string             | No           | Android/IOS | Yes              | Shadow color |
| border                       | number             | No           | Android/IOS | Yes              | Shadow width |
| opacity                      | number             | No           | Android/IOS | Yes              | Shadow transparency |
| style                        | StyleProp<ViewStyle> | No         | Android/IOS | Yes              | Wrapper box style |
| side                         | "top"/"bottom"     | Yes          | Android/IOS | Yes              | Shadow display position |
| inset                        | boolean            | No           | Android/IOS | Yes              | Whether it is an inset shadow |

## Known Issues

## Other

## Directory Structure
````
/react-native-shadow  # Project root directory
├── example  # Example project
├── lib
│    └─ BoxShadow.js  # BoxShadow component functional implementation
│    └─ BorderShadow.js # BorderShadow component functional implementation
├── index.js  # Entry file 
├── README.md  # Chinese installation and usage instructions
├── README_en.md  # English installation and usage instructions                  
````

## Contributing Code

If you encounter any problems during use, you can submit an [Issue](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-shadow/issues). Of course, we also welcome you to submit a [PR](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-shadow/pulls).

## Open Source License

This project is based on the [The MIT License (MIT)](https://github.com/879479119/react-native-shadow/blob/master/LICENSE). Please feel free to enjoy and participate in open source.