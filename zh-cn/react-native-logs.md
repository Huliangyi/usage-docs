> 模板版本：v0.4.1

# <center>react-native-logs</center>

## 简介
react-native-logs是一个用来打印日志的组件

## 下载安装

使用RNOH0.61框架的工程需要根据该文档配置，RNOH0.61框架指导文档：https://gitcode.com/CPF-RN/usage-docs/blob/br_rnoh0.61/zh-cn/rnoh0.61_usage.md

进入到工程目录并输入以下命令：

**npm**

```bash
npm install react-native-logs@5.6.0
```

**yarn**

```bash
yarn add react-native-logs@5.6.0
```
## 约束与限制

### 兼容性

本文档内容基于以下版本验证通过：

1. RNOH: 0.61; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

### 权限要求

## 使用示例

下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名不变。

```javascript
import React, { useEffect, useRef, useState } from "react";
import {
  StyleSheet,
  View,
  TouchableOpacity,
  ScrollView,
  Text,
} from "react-native";
import RNFS from "react-native-fs";

const DebugLogs = () => {
  const [files, setFiles] = useState([]);
  const [file, setFile] = useState(null);
  const [logs, setLogs] = useState(null);

  const fileViewRef = useRef(null);

  useEffect(() => {
    RNFS.readdir(RNFS.DocumentDirectoryPath + "/logs").then((result) => {
      if (result) {
        setFiles(result);
      }
    });
  }, []);

  useEffect(() => {
    if (file) {
      RNFS.readFile(RNFS.DocumentDirectoryPath + "/logs/" + file, "utf8").then(
        (result) => {
          setLogs(result);
        }
      );
    }
  }, [file]);

  return (
    <View style={styles.container}>
      <View style={{ flex: 1, paddingHorizontal: 5, width: "100%" }}>
        <ScrollView
          style={{
            height: "20%",
            borderRadius: 10,
            borderBottomWidth: 2,
          }}
          contentContainerStyle={{ padding: 10 }}
          ref={fileViewRef}
          onContentSizeChange={() =>
            fileViewRef.current &&
            fileViewRef.current.scrollToEnd({ animated: true })
          }
        >
          {files.map((item: string, index: number) => {
            return (
              <TouchableOpacity
                key={index}
                onPress={() => {
                  setFile(item);
                }}
              >
                <Text>- {item}</Text>
              </TouchableOpacity>
            );
          })}
        </ScrollView>
        <ScrollView
          style={{
            height: "65%",
            marginTop: "2%",
            marginBottom: 10,
            borderRadius: 10,
          }}
          contentContainerStyle={{ padding: 10 }}
          ref={fileViewRef}
          onContentSizeChange={() =>
            fileViewRef.current &&
            fileViewRef.current.scrollToEnd({ animated: true })
          }
        >
          {logs ? <Text>{logs}</Text> : <Text>SELECT LOG FILE...</Text>}
        </ScrollView>
      </View>
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    paddingTop: 10,
    justifyContent: "center",
    alignItems: "center",
  },
  title: {
    marginTop: 10,
    marginBottom: 10,
    maxWidth: "50%",
  },
});

export { DebugLogs };
```

## 使用说明


## 接口说明

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS平台支持"列为 yes 表示 HarmonyOS平台支持 该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

### 配置参数

| 名称       | 参数类型                            | 必填 | 平台 | HarmonyOS平台支持 | 描述           |
| ---------- | ----------------------------------- | ---- | ---- | ------------------- | -------------- |
| severity | string | yes | all | yes | 最小日志级别（仅输出≥该级别的日志） |
| transport | function or [function] | yes | all | yes | 日志传输方式（单个 / 多个传输函数） |
| transportOptions | Object | yes | all | yes | 传输函数的配置项（不同传输对应不同配置） |
| levels | Object | yes | all | yes | 自定义日志级别（{级别名：权重值}） |
| async | boolean | yes | all | yes | 是否异步执行日志（避免阻塞主线程） |
| asyncFunc | function | yes | all | yes | 异步执行函数（自定义异步逻辑） |
| stringifyFunc | function | yes | all | yes | 自定义日志内容序列化函数 |
| formatFunc | function | yes | all | yes | 自定义日志格式化函数 |
| dateFormat | string or function | yes | all | yes | 日期格式（time/local/utc/iso 或自定义函数） |
| printLevel | boolean | yes | all | yes | 是否打印日志级别 |
| printDate | boolean | yes | all | yes | 是否打印日志时间 |
| fixedExtLvlLength | boolean | yes | all | yes | 对齐命名空间 / 级别字符长度（美化输出） |
| enabled | boolean | yes | all | yes | 全局启用 / 禁用日志 |
| enabledExtensions | string[] | yes | all | yes | 仅启用指定命名空间的日志 |

### 实例方法
| 名称       | 参数类型                            | 必填 | 平台 | HarmonyOS平台支持 | 描述           |
| ---------- | ----------------------------------- | ---- | ---- | ------------------- | -------------- |
| debug() | 无 | no | all | yes | 输出 debug 级别日志 |
| info() | 无 | no | all | yes | 输出 info 级别日志 |
| warn() | 无 | no | all | yes | 输出 warn 级别日志 |
| error() | 无 |no | all | yes | 输出 error 级别日志 |
| 自定义级别 | 无 | no | all | yes | 如配置 trace:0 则生成 trace() |
| extend | 无 | no | all | yes | 创建命名空间日志实例（返回带相同级别方法的新实例） |
| enable | 无 | no | all | yes | 启用日志 / 指定命名空间日志（无参则启用全局） |
| disable | 无 | no | all | yes | 禁用日志 / 指定命名空间日志（无参则禁用全局） |
| getExtensions | 无 |no | all | yes | 获取已创建的所有命名空间列表 |
| setSeverity | 无 | no | all | yes | 设置最小日志级别（如 "info" 则仅输出 info/warn/error） |
| getSeverity | 无 | no | all | yes | 获取当前设置的最小日志级别 |
| patchConsole | 无 | no | all | yes | 覆盖原生 console 方法（使 console.log/warn 等使用当前日志实例） |
| getOriginalConsole | 无 |no | all | yes | 获取原生 console 对象（恢复原生控制台使用） |
| consoleTransport | 无 | no | all | yes | 带颜色高亮的控制台输出（支持级别 / 命名空间自定义颜色） |
| mapConsoleTransport | 无 | no | all | yes | 映射日志级别到原生 console 方法（如 debug→console.log、error→console.error） |
| fileAsyncTransport | 无 |no | all | yes | 异步写入日志到文件（依赖 RNFS/Expo FileSystem，支持按日期拆分文件） |
| sentryTransport | 无 |no | all | yes | 对接 Sentry（指定级别为错误，其余为面包屑） |
| crashlyticsTransport | 无 | no | all | yes | 对接 Crashlytics（指定级别日志上报为错误） |
| safeStringify | 无 | no | all | yes | 安全序列化函数（处理循环引用、Error、函数等不可序列化值） |
| stringifyFunc | 无 | no | all | yes | 默认日志内容序列化函数（基于 safeStringify 封装） |


## 遗留问题


## 其他


## 目录结构

````
/react-native-logs  # 项目根目录
├── src                  # JS代码
│    └─ transports  # 类型定义文件夹
│    └─ index #主要功能       
├── README.md           # 安装使用方法  
````

## 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/mowispace/react-native-logs/blob/master/LICENSE) ，请自由地享受和参与开源。