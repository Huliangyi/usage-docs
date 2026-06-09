# <center>react-native-udp</center>

This project is based on [react-native-udp](https://github.com/tradle/react-native-udp) development.

| Third-party Library Name | Third-party Library Version | Release Information | Supported RN Versions | Autolink | Compile API Version | Community Baseline Version | npm Address |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-udp | ~ 4.2.0    | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-udp/releases) | 0.77.* | No | API12+ | 4.1.7 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-udp) |

## Introduction

react-native-udp is a React Native library used to implement network communication based on the User Datagram Protocol (UDP) in mobile applications. UDP is a connectionless transport layer protocol known for low latency and minimal overhead, suitable for scenarios requiring high real-time performance but tolerating occasional packet loss.<br/>

## Download and Installation

Projects using the RNOH0.61 framework need to be configured according to this document. RNOH0.61 Framework Guidance Document: https://gitcode.com/CPF-RN/usage-docs/blob/br_rnoh0.61/en/rnoh0.61_usage.md

Enter the project directory and enter the following command:

**npm**

```bash
npm install @react-native-ohos/react-native-udp
```

**yarn**

```bash
yarn add @react-native-ohos/react-native-udp
```
## Link

|                                      | Whether to support autolink | RN framework version |
|--------------------------------------|-----------------|------------|
| ~4.2.0                             |  No              |  0.61    |

Projects using AutoLink need to configure according to this document. Autolink framework guide: https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

First, use DevEco Studio to open the HarmonyOS project `harmony` in the project.

### 1. Overrides RN SDK

To make the project depend on the same version of RN SDK, add the overrides field in the `oh-package.json5` file in the project root directory, pointing to the RN SDK version the project needs to use. The replaced version can be a specific version number, a fuzzy version, or a local HAR package or source code directory.

For the function of this field, please read [official description](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides-V5/ide-oh-package-json5-V5#zh-cn_topic_0000001792256137_overrides)

```json
{
  "overrides": {
    "@rnoh/react-native-openharmony": "^0.72.38" // ohpm online version
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony.har" // Point to the path of the local har package
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony" // Point to the source code path
  }
}
```

### 2. Introduce native code

Currently there are two methods:

- Introduce through har package;
- Directly link source code.

Method one: Introduce through har package (recommended)

> [!TIP] The har package is located in the `harmony` folder under the third-party library installation path.

Open `entry/oh-package.json5`, add the following dependencies

```json
"dependencies": {
    "@react-native-ohos/react-native-udp": "file:../../node_modules/@react-native-ohos/react-native-udp/harmony/react_native_udp.har"
  }
```

Click the `sync` button in the upper right corner

Or execute in the command line terminal:

```bash
cd entry
ohpm install
```

Method two: Directly link source code

> [!TIP] If you need to use direct source code linking, please refer to [Direct Source Code Linking Explanation](/link-source-code.md)

### 3. Configure CMakeLists and introduce UdpPackage

> [!TIP] If using <=4.1.7-0.0.2 version, please skip this chapter.

Open `entry/src/main/cpp/CMakeLists.txt`, add:

```diff
+ set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")

# RNOH_BEGIN: manual_package_linking_1
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-udp/src/main/cpp" ./rnoh_udp)
# RNOH_END: manual_package_linking_1

# RNOH_BEGIN: manual_package_linking_2
+ target_link_libraries(rnoh_app PUBLIC rnoh_udp)
# RNOH_END: manual_package_linking_2
```

Open `entry/src/main/cpp/PackageProvider.cpp`, add:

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

### 4. Introduce RNUdpPackage on ArkTs side

Open `entry/src/main/ets/RNPackagesFactory.ts`, add:

```diff
  ...
+ import {RNUdpPackage} from '@react-native-ohos/react-native-udp/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
+   new RNUdpPackage(ctx)
  ];
}
```

### Running

Click the `sync` button in the upper right corner

Or execute in the command line terminal:

```bash
cd entry
ohpm install
```

Then compile and run.


## Constraints and Limitations

### Compatibility

The content of this document is based on the following versions verified:

1. RNOH: 0.61; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

## Usage Example

The following code demonstrates the basic usage scenario of this library:

> [!WARNING] When using, the imported library name is `react-native-udp`.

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

## Usage Instructions

### API Usage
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


## Interface Description

> [!TIP] The "Platform" column indicates the platforms supported by this property in the original third-party library.

> [!TIP] The "HarmonyOS Support" column: yes indicates that the HarmonyOS platform supports this property; no indicates that it is not supported; partially indicates partial support. The usage method is consistent across platforms, and the effect corresponds to iOS or Android.

| Name           | Parameter Type  | Required           | Platform   | HarmonyOS Platform Support    | Description |
| -------------- | -------- | -------- | -------- | ----------- | ----------------- |
| close          | Function | false    | Android/iOS | yes               | Close the underlying socket and stop listening for data on it. If a callback function is provided, it is called when the close completes. |
| bind           | Function | false    | Android/iOS | yes               | For UDP sockets, causes the socket to listen for datagram messages on the specified port.|
| send           | Function | false    | Android/iOS | yes               | Sends (broadcasts) a datagram on the socket.|
| address        | Function | false    | Android/iOS | yes               | Returns an object containing the socket's address information.|
| setBroadcast   | Function | false    | Android/iOS | yes               | Sets or clears the SO_BROADCAST socket option.|
| addMembership  | Function | false    | Android/iOS | yes               | Via the IP_ADD_MEMBERSHIP socket option, tells the kernel to join a multicast group (multicastAddress and multicastInterface). |
| dropMembership | Function | false    | Android/iOS | yes               | Via the IP_DROP_MEMBERSHIP socket option, tells the kernel to leave a multicast group (multicastAddress). |


## Remaining Issues

## Other

## Directory Structure
````
/react-native-udp  # Project root directory
├── example  # Example project
├── harmony              # HarmonyOS adaptation code
│    └─ svg.har          # har package
│    └─ svg                  # HarmonyOS adaptation core code
│          └─ index.ets    # HarmonyOS adaptation code entry point    
├── index.js  # Entry file 
├── README.md  # Chinese installation and usage method
├── README_en.md  # English installation and usage method                   
````

## Code Contribution

If you encounter any problems during use, you can submit an [Issue](https://gitcode.com/openharmony-sig/rntpc_react-native-udp/issues). Of course, we also welcome you to submit a [PR](https://gitcode.com/openharmony-sig/rntpc_react-native-udp/pulls).

## Open Source License

This project is based on the [MIT License](https://gitcode.com/openharmony-sig/rntpc_react-native-udp/blob/master/LICENSE). Please feel free to enjoy and participate in open source.