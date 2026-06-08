> 文档模板：v0.4.1

# <center>react-native-secharts</center>

## 简介

react-native-secharts 基于 WebView 封装ECharts 4的React Native图表组件，用于在移动端应用中实现丰富的数据可视化效果。

## 下载安装

使用RNOH0.61框架的工程需要根据该文档配置，RNOH0.61框架指导文档：https://gitcode.com/CPF-RN/usage-docs/blob/br_rnoh0.61/zh-cn/rnoh0.61_usage.md

进入到工程目录并输入以下命令：

**npm**

```bash
npm install react-native-secharts@1.7.0
```

**yarn**

```bash
yarn add react-native-secharts@1.7.0
```

## Link

本库 HarmonyOS 侧实现依赖 react-native-webview 的原生端代码，如已在 HarmonyOS 工程中引入过该库，则无需再次引入，可跳过本章节步骤，直接使用。

如未引入请参照[react-native-webview 文档](/react-native-webview.md)进行引入

## 约束与限制

### 兼容性

本文档内容基于以下版本验证通过：

1. RNOH: 0.61; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

> [!WARNING] 该库依赖的在线echart文件链接已失效，需要替换新域名链接引入才能正常使用

```js

// node_modules\react-native-secharts\main\dist\tmp\templates.js

//  <script type="text/javascript" src="https://cdn.bootcss.com/echarts/4.2.1/echarts.min.js"></script> // 该链接证书已于2025年3月10日星期一 09:02:41失效
+   <script type="text/javascript" src="https://cdnjs.cloudflare.com/ajax/libs/echarts/4.2.1/echarts.min.js"></script>
```

## 使用示例
下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名不变。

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
              ? "这里显示被点击的值"
              : "被点击的值：" + this.state.value}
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

## 使用说明
**Echarts组件**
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

## 接口说明

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS平台支持 该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

### 属性
LottieViewProps

| 名称                           | 类型          |  必填            | 平台   | HarmonyOS平台支持    | 描述 |
|------------------------------|--------------------|---------------|------|------------------|---------------|
| `option`          |  object   | yes      | All      | yes               | echarts 配置项，option 详情参见 https://echarts.apache.org/zh/option.html#title |
| `backgroundColor` |  string   | no       | All      | yes               | 图表画布背景色 |
| `width`           |  number   | no       | All      | yes               | 画布宽度 |
| `height`          |  number   | no       | All      | yes               | 画布高度 |
| `renderLoading`   |  function | no       | All      | yes               | loading 时遮罩，默认不支持自定义，如需自定义，请修改 react-native-secharts 依赖的源码 main/dist/index.js 中 startInLoadingState={true} | 
| `onPress`         |  function | no       | All      | yes               | 画布中数据点击事件 |


### 实例方法
| 名称                           | 类型          | 必填            | 平台   | HarmonyOS平台支持    | 描述 |
|------------------------------|--------------------|---------------|------|------------------|---------------|
| `setOption` | function | no | All      | yes               | 该参数接收 option 对象，1.5.0 之后版本的 react-native-secharts 不建议使用此方法了，可以直接用 react 的组件内 state 进行绑定，如果需要变更，直接 setstate 新的 option 即可。） |
| `getImage`  | function | no | All      | yes               | 返回函数的参数 base64，可结合 RNFS 写入相册 | 
| `clear`     | function | no | All      | yes               | 清空 echarts 画布 |


## 遗留问题

## 其他

renderLoading 属性在 Android 和 iOS 设置之后不生效，HarmonyOS 与 Android,iOS 表现一致。 [issue#109](https://github.com/shifeng1993/react-native-secharts/issues/109)

原库使用了在线 CDN，Echarts 组件需在网络支持下才能正常展示，HarmonyOS 与 Android,iOS 表现一致。 [issue#79](https://github.com/shifeng1993/react-native-secharts/issues/79)
  
## 目录结构
````
/react-native-secharts # 项目根目录
├── example  # 示例代码目录 
├── main  # 组件功能实现代码
│    └─ src  
│      └─ index.js  # 入口文件
│    └─ dist/
|         ├── lib/  # 三方库文件 
|         │   └── echarts.min.js 
|         ├── tmp/ 
|         │   └── templates.js 
|         └── utils/  # 内部工具函数
|             ├── renderChart.js 
|             └── utils.js 
├── package.json  # 包配置                    
````
  
## 贡献代码
  
## 开源协议

本项目基于 [The MIT License(MIT)](https://github.com/shifeng1993/react-native-secharts/blob/master/LICENSE) ，请自由地享受和参与开源。
