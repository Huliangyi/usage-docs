> Documentation template: v0.4.1

# <center>react-native-secharts</center>

## Introduction

react-native-secharts is a React Native chart component that encapsulates ECharts 4 based on WebView, used to achieve rich data visualization effects in mobile applications.

## Download and Installation

Projects using the RNOH0.61 framework need to be configured according to this document. RNOH0.61 Framework Guidance Document: https://gitcode.com/CPF-RN/usage-docs/blob/br_rnoh0.61/en/rnoh0.61_usage.md

Enter the project directory and enter the following command:

**npm**

```bash
npm install react-native-secharts@1.7.0
```

**yarn**

```bash
yarn add react-native-secharts@1.7.0
```

## Link

The HarmonyOS side implementation of this library depends on the native code of react-native-webview. If you have already introduced this library in your HarmonyOS project, you do not need to introduce it again. You can skip this section and use it directly.

If not introduced, please refer to [react-native-webview documentation](/react-native-webview.md) for introduction.

## Constraints and Limitations

### Compatibility

The content of this document is based on the following versions verified:

1. RNOH: 0.61; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

> [!WARNING] The online echart file link relied on by this library has failed and needs to be replaced with a new domain name link to be used normally.

```js

// node_modules\react-native-secharts\main\dist\tmp\templates.js

//  <script type="text/javascript" src="https://cdn.bootcss.com/echarts/4.2.1/echarts.min.js"></script> // This link certificate expired on Monday, March 10, 2025 09:02:41
+   <script type="text/javascript" src="https://cdnjs.cloudflare.com/ajax/libs/echarts/4.2.1/echarts.min.js"></script>
```

## Usage Example
The following code demonstrates the basic usage scenario of this library:

> [!WARNING] When using, the imported library name remains unchanged.

```javascript
import React, { Component } from "react";
import { View, StyleSheet, Text } from "react-native";
import { Echarts, echarts } from "react-native-secharts";

export default class SechartsBar extends Component {
  constructor(props) {
    super(props);
    this.state = {
      image: "",
      value: null,
      option1:
        (option = option =
          {
            xAxis: {
              type: "category",
              data: ["Mon", "Tue", "Wed", "Thu", "Fri"],
            },
            yAxis: {
              type: "value",
            },
            series: [
              {
                data: [120, 200, 150, 80, 70],
                type: "bar",
              },
            ],
          }),
      flag: false,
    };
    this.echart1 = React.createRef();
  }

  render() {
    return (
      <View style={styles.container}>
        <View>
          <Echarts
            ref={this.echart1}
            option={this.state.option1}
            onPress={this.onPress}
            height={600}
            width={300}
            backgroundColor={"#468B58"}
            renderLoading={() => (
              <View style={{ backgroundColor: "rgba(255,255,0,0)" }} />
            )}
          />
        </View>
        <View>
          <Text>
            {!this.state.value
              ? "Display the clicked value here"
              : "Clicked value: " + this.state.value}
          </Text>
        </View>
      </View>
    );
  }
  onPress = (e) => {
    this.setState({ value: e.value });
  };
}
const styles = StyleSheet.create({
  container: {
    backgroundColor: "#F5FCFF",
  },
  buttonContainer: {
    width: 300,
    marginTop: 5,
  },
});
```

## Usage Instructions
**Echarts component**
```javascript
  <Echarts
    ref={this.echart1}
    option={this.state.option1}
    onPress={this.onPress}
    height={600}
    width={300}
    backgroundColor={"#468B58"}
    renderLoading={() => (
      <View style={{ backgroundColor: "rgba(255,255,0,0)" }} />
    )}
  />
```

## Interface Description

> [!TIP] The "Platform" column indicates the platforms supported by the original third-party library for this attribute.

> [!TIP] The "HarmonyOS Support" column indicates whether the HarmonyOS platform supports this attribute: "yes" means supported, "no" means not supported, and "partially" means partially supported. The usage method is consistent across platforms, and the effect is consistent with iOS or Android.

### Properties
LottieViewProps

| Name                           | Type          |  Required | Platform   | HarmonyOS Support    | Description |
|------------------------------|--------------------|-----------|------|------------------|---------------|
| `option`          |  object   | yes      | All      | yes               | ECharts configuration item, option details refer to https://echarts.apache.org/zh/option.html#title |
| `backgroundColor` |  string   | no       | All      | yes               | Chart canvas background color |
| `width`           |  number   | no       | All      | yes               | Canvas width |
| `height`          |  number   | no       | All      | yes               | Canvas height |
| `renderLoading`   |  function | no       | All      | yes               | Loading mask, does not support customization by default. If customization is needed, please modify the react-native-secharts dependency source code main/dist/index.js startInLoadingState={true} | 
| `onPress`         |  function | no       | All      | yes               | Data click event in the canvas |

### Instance Methods
| Name                           | Type          | Required | Platform   | HarmonyOS Support    | Description |
|------------------------------|--------------------|-----------|------|------------------|---------------|
| `setOption` | function | no | All      | yes               | This parameter receives the option object. After version 1.5.0 of react-native-secharts, it is not recommended to use this method. You can directly use the component's internal state in React for binding. If you need to change it, simply setstate the new option. |
| `getImage`  | function | no | All      | yes               | Returns the base64 parameter of the function, which can be combined with RNFS to write to the album | 
| `clear`     | function | no | All      | yes               | Clear the ECharts canvas |

## Remaining Issues

## Other

The renderLoading property does not take effect after being set on Android and iOS. HarmonyOS behaves consistently with Android and iOS. [issue#109](https://github.com/shifeng1993/react-native-secharts/issues/109)

The original library uses online CDN, and the ECharts component requires network support to display normally. HarmonyOS behaves consistently with Android and iOS. [issue#79](https://github.com/shifeng1993/react-native-secharts/issues/79)

## Directory Structure
````
/react-native-secharts # Project root directory
├── example  # Example code directory 
├── main  # Component functional implementation code
│    └─ src  
│      └─ index.js  # Entry file
│    └─ dist/
|         ├── lib/  # Third-party library files 
|         │   └── echarts.min.js 
|         ├── tmp/ 
|         │   └── templates.js 
|         └── utils/  # Internal utility functions
|             ├── renderChart.js 
|             └── utils.js 
├── package.json  # Package configuration                    
````

## Contributing Code

## Open Source License

This project is based on [The MIT License (MIT)](https://github.com/shifeng1993/react-native-secharts/blob/master/LICENSE), please feel free to enjoy and participate in open source.