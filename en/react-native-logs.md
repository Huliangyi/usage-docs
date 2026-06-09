> Template version: v0.4.1

# <center>react-native-logs</center>

## Introduction

react-native-logs is a component used for logging!

## Installation and Usage

Projects using the RNOH0.61 framework need to be configured according to this document. RNOH0.61 Framework Guidance Document: https://gitcode.com/CPF-RN/usage-docs/blob/br_rnoh0.61/en/rnoh0.61_usage.md

Go to the project directory and execute the following instruction:

**npm**

```bash
npm install react-native-logs@5.6.0
```

**yarn**

```bash
yarn add react-native-logs@5.6.0
```
## Constraints

### Compatibility

This document is verified based on the following versions:

1. RNOH: 0.61; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

### Permission Requirements

## Example

The following code shows the basic use scenario of the repository:

> [!WARNING] The name of the imported repository remains unchanged.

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

## How to Use


## Available APIs

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Platform Support** is **yes**, it means that the OpenHarmony platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

### Configuration Properties

| Name         | Parameter Type                 | Required  | Platform  | HarmonyOS Platform Support | Description          |
|--------------|------------------------|------|------|--------------|----------------------|
| severity | string | yes | all | yes | Minimum log level (only output logs ≥ this level) |
| transport | function or [function] | yes | all | yes | Log transport method (single / multiple transport functions) |
| transportOptions | Object | yes | all | yes | Configuration options for the transport function (different transports correspond to different configs) |
| levels | Object | yes | all | yes | Custom log levels ({level name: weight value}) |
| async | boolean | yes | all | yes | Whether to execute logs asynchronously (to avoid blocking the main thread) |
| asyncFunc | function | yes | all | yes | Asynchronous execution function (custom async logic) |
| stringifyFunc | function | yes | all | yes | Custom log content serialization function |
| formatFunc | function | yes | all | yes | Custom log formatting function |
| dateFormat | string or function | yes | all | yes | Date format (time/local/utc/iso or a custom function) |
| printLevel | boolean | yes | all | yes | Whether to print the log level |
| printDate | boolean | yes | all | yes | Whether to print the log time |
| fixedExtLvlLength | boolean | yes | all | yes | Align namespace / level character length (beautify output) |
| enabled | boolean | yes | all | yes | Globally enable / disable logging |
| enabledExtensions | string[] | yes | all | yes | Enable logging only for the specified namespaces |
### Instance method

| Name         | Parameter Type                 | Required  | Platform  | HarmonyOS Platform Support | Description          |
|--------------|------------------------|------|------|--------------|----------------------|
| debug() | None | no | all | yes | Output a debug-level log |
| info() | None | no | all | yes | Output an info-level log |
| warn() | None | no | all | yes | Output a warn-level log |
| error() | None | no| all | yes | Output an error-level log |
| Custom levels | None |no | all | yes | E.g. configuring trace:0 generates trace() |
| extend | None |no | all | yes | Create a namespaced log instance (returns a new instance with the same level methods) |
| enable | None | no | all | yes | Enable logging / a specified namespace's logging (no argument enables globally) |
| disable | None | no | all | yes | Disable logging / a specified namespace's logging (no argument disables globally) |
| getExtensions | None | no| all | yes | Get the list of all created namespaces |
| setSeverity | None | no| all | yes | Set the minimum log level (e.g. "info" outputs only info/warn/error) |
| getSeverity | None |no | all | yes | Get the currently configured minimum log level |
| patchConsole | None |no | all | yes | Override native console methods (so console.log/warn etc. use the current log instance) |
| getOriginalConsole | None | no | all | yes | Get the native console object (restore native console usage) |
| consoleTransport | None | no | all | yes | Color-highlighted console output (supports custom colors per level / namespace) |
| mapConsoleTransport | None | no | all | yes | Map log levels to native console methods (e.g. debug→console.log, error→console.error) |
| fileAsyncTransport | None |no | all | yes | Asynchronously write logs to a file (depends on RNFS/Expo FileSystem, supports splitting files by date) |
| sentryTransport | None | no | all | yes | Integrate with Sentry (specified level as error, the rest as breadcrumbs) |
| crashlyticsTransport | None |no | all | yes | Integrate with Crashlytics (specified level logs reported as errors) |
| safeStringify | None | no | all | yes | Safe serialization function (handles circular references, Error, functions and other non-serializable values) |
| stringifyFunc | None |no | all | yes | Default log content serialization function (wraps safeStringify) |

## Known Issues

## Other

## Directory Structure

````
/react-native-logs  # Project root directory
├── src                  # JS code
│    └─ transports  # Type definition folder
│    └─ index  # Main Function        
├── README.md           # Installation and Usage Guide
````

## License

The repository is based on [The MIT License (MIT)](https://github.com/mowispace/react-native-logs/blob/master/LICENSE).