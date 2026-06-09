> 文档模板：v0.4.1

# <center>react-native-udp</center>

本项目基于 [react-native-udp](https://github.com/tradle/react-native-udp) 开发。

| 三方库名称    | 三方库版本    | 发布信息     | 支持RN版本    | Autolink     | 编译API版本     | 社区基线版本    | npm地址                |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-udp | ~ 4.2.0    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-udp/releases) | 0.77.* | 否 | API12+ | 4.1.7 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-udp) |

## 简介

react-native-udp 是一个 React Native 库，用于在移动应用中实现基于用户数据报协议（UDP）的网络通信。UDP 是一种无连接的传输层协议，以低延迟和最小开销著称，适用于对实时性要求高但可以容忍偶尔数据包丢失的场景。<br/>

## 下载安装

使用RNOH0.61框架的工程需要根据该文档配置，RNOH0.61框架指导文档：https://gitcode.com/CPF-RN/usage-docs/blob/br_rnoh0.61/zh-cn/rnoh0.61_usage.md

进入到工程目录并输入以下命令：

**npm**

```bash
npm install @react-native-ohos/react-native-udp
```

**yarn**

```bash
yarn add @react-native-ohos/react-native-udp
```
## Link

|                                      | 是否支持autolink | RN框架版本 |
|--------------------------------------|-----------------|------------|
| ~4.2.0                             |  No              |  0.61    |

使用AutoLink的工程需要根据该文档配置，Autolink框架指导文档：https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

首先需要使用 DevEco Studio 打开项目里的 HarmonyOS 工程 `harmony`。

### 1. Overrides RN SDK

为了让工程依赖同一个版本的 RN SDK，需要在工程根目录的 `oh-package.json5` 添加 overrides 字段，指向工程需要使用的 RN SDK 版本。替换的版本既可以是一个具体的版本号，也可以是一个模糊版本，还可以是本地存在的 HAR 包或源码目录。

关于该字段的作用请阅读[官方说明](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides-V5/ide-oh-package-json5-V5#zh-cn_topic_0000001792256137_overrides)

```json
{
  "overrides": {
    "@rnoh/react-native-openharmony": "^0.72.38" // ohpm 在线版本
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony.har" // 指向本地 har 包的路径
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony" // 指向源码路径
  }
}
```

### 2. 引入原生端代码

目前有两种方法：

- 通过 har 包引入；
- 直接链接源码。

方法一：通过 har 包引入（推荐）

> [!TIP] har 包位于三方库安装路径的 `harmony` 文件夹下。

打开 `entry/oh-package.json5`，添加以下依赖

```json
"dependencies": {
    "@react-native-ohos/react-native-udp": "file:../../node_modules/@react-native-ohos/react-native-udp/harmony/react_native_udp.har"
  }
```

点击右上角的 `sync` 按钮

或者在命令行终端执行：

```bash
cd entry
ohpm install
```

方法二：直接链接源码

> [!TIP] 如需使用直接链接源码，请参考[直接链接源码说明](/link-source-code.md)

### 3. 配置 CMakeLists 和引入 UdpPackage

> [!TIP] 若使用的是 <=4.1.7-0.0.2版本，请跳过本章。

打开 `entry/src/main/cpp/CMakeLists.txt`，添加：

```diff
+ set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")

# RNOH_BEGIN: manual_package_linking_1
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-udp/src/main/cpp" ./rnoh_udp)
# RNOH_END: manual_package_linking_1

# RNOH_BEGIN: manual_package_linking_2
+ target_link_libraries(rnoh_app PUBLIC rnoh_udp)
# RNOH_END: manual_package_linking_2
```

打开 `entry/src/main/cpp/PackageProvider.cpp`，添加：

```diff
#include "RNOH/PackageProvider.h"
#include "generated/RNOHGeneratedPackage.h"
+ #include "UdpPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
        std::make_shared<RNOHGeneratedPackage>(ctx),
+       std::make_shared<UdpPackage>(ctx),
    };
}
```

### 4. 在 ArkTs 侧引入 RNUdpPackage Package

打开 `entry/src/main/ets/RNPackagesFactory.ts`，添加：

```diff
  ...
+ import {RNUdpPackage} from '@react-native-ohos/react-native-udp/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
+   new RNUdpPackage(ctx)
  ];
}
```

### 运行

点击右上角的 `sync` 按钮

或者在命令行终端执行：

```bash
cd entry
ohpm install
```

然后编译、运行即可。


## 约束与限制

### 兼容性

本文档内容基于以下版本验证通过：

1. RNOH: 0.61; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

## 使用示例

下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名为 `react-native-udp`。

```javascript
import React, {Component} from 'react';
import {ScrollView, StyleSheet, Text, View} from 'react-native';

import dgram from 'react-native-udp';

function randomPort() {
  return (Math.random() * 60536) | (0 + 5000); // 60536-65536
}

function toByteArray(obj) {
  var uint = new Uint8Array(obj.length);
  for (var i = 0, l = obj.length; i < l; i++) {
    uint[i] = obj.charCodeAt(i);
  }

  return new Uint8Array(uint);
}

class App extends Component {
  constructor(props) {
    super(props);

    this.updateChatter = this.updateChatter.bind(this);
    this.state = {chatter: []};
  }

  updateChatter(msg) {
    this.setState({
      chatter: this.state.chatter.concat([msg]),
    });
  }

  componentDidMount() {
    let self = this;

    let a = dgram.createSocket('udp4');
    let aPort = randomPort();
    a.bind(aPort, function(err) {
      if (err) throw err;
      self.updateChatter('a bound to ' + JSON.stringify(a.address()));
    });

    let b = dgram.createSocket('udp4');
    var bPort = randomPort();
    b.bind(bPort, function(err) {
      if (err) throw err;
      self.updateChatter('b bound to ' + JSON.stringify(b.address()));
    });

    a.on('message', function(data, rinfo) {
      var str = String.fromCharCode.apply(null, new Uint8Array(data));
      self.updateChatter(
        'a received echo ' + str + ' ' + JSON.stringify(rinfo),
      );
      a.close();
      b.close();
    });

    b.on('message', function(data, rinfo) {
      var str = String.fromCharCode.apply(null, new Uint8Array(data));
      self.updateChatter('b received ' + str + ' ' + JSON.stringify(rinfo));

      // echo back
      b.send(data, 0, data.length, aPort, '127.0.0.1', function(err) {
        if (err) throw err;
        self.updateChatter('b echoed data');
      });
    });

    b.once('listening', function() {
      var msg = toByteArray('hello');
      a.send(msg, 0, msg.length, bPort, '127.0.0.1', function(err) {
        if (err) throw err;
        self.updateChatter('a sent data');
      });
    });
  }

  render() {
    return (
      <View style={styles.container}>
        <ScrollView>
          {this.state.chatter.map((msg, index) => {
            return (
              <Text key={index} style={styles.welcome}>
                {msg}
              </Text>
            );
          })}
        </ScrollView>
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
  welcome: {
    fontSize: 20,
    textAlign: 'center',
    margin: 10,
  },
  instructions: {
    textAlign: 'center',
    color: '#333333',
    marginBottom: 5,
  },
});

export default App;
```

## 使用说明

###  API 使用
```javascript
import dgram from 'react-native-udp';


export function UDPTest() {
    
    const [udpA, setUDPA] = useState(null);
    const [aPort,setAPort] = useState(null);
    const [bAddress, setBAddress] = useState('');
    const [aMessage,setASendMessage] = useState('');
    const [aReciveTex, setARText] = useState('');

    const udpPort= 12345;
    const membershipAddress = '230.0.0.1'

    const createAndBindUDP = () =>{
        if (udpA) {
            return;
        }
        let a = dgram.createSocket('udp4');
        a.bind(udpPort, function(err) {
            if (err) throw err;
        });
        
        a.on('message', function(data, rinfo) {
            var str = String.fromCharCode.apply(null, new Uint8Array(data));
            console.log("udpA recive message:"+str+' '+JSON.stringify(rinfo))
            setARText("udpA recive message:"+str+' '+JSON.stringify(rinfo))
        });
        setUDPA(a);
        setAPort(aPort);
    };
    
    const sendMessageTOB = () =>{
        if(!udpA){
            Alert.alert("udpA is null ")
            return;
        }
        var msg = toByteArray(aMessage);
        udpA.send(msg, 0, msg.length, udpPort, bAddress, function(err) {
            if (err) Alert.alert("err:"+err);
        });
    }
    
    const sendBroadcastMessage=()=>{
        if(!udpA){
            Alert.alert("udpA is null ")
            return;
        }
        console.log("sendBroadcastMessage")
        var msg = toByteArray('sendBroadcastMessage hello');
        udpA.send(msg, 0, msg.length, udpPort, "255.255.255.255", function(err) {
            if (err) Alert.alert("err:"+err);
        });
    }

    const getAddress = () =>{
        let addressInfo = udpA.address();
        Alert.alert("Title","aUdp info"+ JSON.stringify(addressInfo))
    }

    const addAMembership = ()=>{
        udpA.addMembership(membershipAddress)
    }

    const dropMembership = ()=>{
        udpA.dropMembership(membershipAddress)
    }

    const sendGroupMessage = ()=>{
        let message = " 123welcome to the groupxxxxx"
        var msg = toByteArray(message);
        udpA.send(msg, 0, msg.length, udpPort, membershipAddress, function(err) {
            if (err) Alert.alert("err:"+err);
        });
    }

    useEffect(() => {
        if(udpA) {
            return () => {
                udpA.close()
            };
        }
    }, [udpA]);
```


## 接口说明

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

| 名称           | 参数类型  | 必填           | 平台   | HarmonyOS平台支持    | 描述 |
| -------------- | -------- | -------- | -------- | ----------- | ----------------- |
| close          | Function | false    | Android/iOS | yes               | 关闭底层套接字，并停止监听其上的数据。如果提供了回调函数，则在关闭完成后调用。 |
| bind           | Function | false    | Android/iOS | yes               | 对于UDP套接字，使其在指定端口上监听数据报消息。|
| send           | Function | false    | Android/iOS | yes               | 在该套接字上发送（广播）一个数据报。|
| address        | Function | false    | Android/iOS | yes               | 返回一个对象，包含该套接字的地址信息。|
| setBroadcast   | Function | false    | Android/iOS | yes               | 设置或清除SO_BROADCAST套接字选项。|
| addMembership  | Function | false    | Android/iOS | yes               | 通过IP_ADD_MEMBERSHIP套接字选项，通知内核加入指定的多播组（multicastAddress 和 multicastInterface）。 |
| dropMembership | Function | false    | Android/iOS | yes               | 通过IP_DROP_MEMBERSHIP套接字选项，通知内核离开指定的多播组（multicastAddress）。 |


## 遗留问题

## 其他

## 目录结构
````
/react-native-udp  # 项目根目录
├── example  # 示例工程
├── harmony              # 鸿蒙适配代码
│    └─ svg.har          # har包
│    └─ svg                  # 鸿蒙适配核心代码
│          └─ index.ets    # 鸿蒙适配代码入口    
├── index.js  # 入口文件 
├── README.md  # 中文安装使用方法
├── README_en.md  # 英文安装使用方法                   
````

## 贡献代码

使用过程中发现任何问题都可以提交 [Issue](https://gitcode.com/openharmony-sig/rntpc_react-native-udp/issues)，当然，也非常欢迎提交 [PR](https://gitcode.com/openharmony-sig/rntpc_react-native-udp/pulls) 。

## 开源协议

本项目基于 [MIT License](https://gitcode.com/openharmony-sig/rntpc_react-native-udp/blob/master/LICENSE) ，请自由地享受和参与开源。