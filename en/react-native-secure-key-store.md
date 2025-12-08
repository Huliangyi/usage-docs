> Template version: v0.2.2

<p align="center">
  <h1 align="center"> <code>react-native-secure-key-store</code> </h1>
</p>
<p align="center">
    <a href="https://github.com/ovr/react-native-secure-key-store">
        <img src="https://img.shields.io/badge/platforms-android%20|%20ios%20|%20harmony%20-lightgrey.svg" alt="Supported platforms" />
    </a>
    <a href="https://github.com/ovr/react-native-secure-key-store/blob/master/LICENSE">
        <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License" />
    </a>
</p>

> [!TIP] [Github Address](https://github.com/react-native-oh-library/react-native-secure-key-store)

## Installation and Usage

Please check the release information of the third-party library for the matching version information:

| Library Version | Release Information | Supported RN Version |
| ---------- | ------------------------------------------------------------ | ---------- |
| 2.6.1      | [@react-native-ohos/react-native-secure-key-store Releases](https://github.com/react-native-oh-library/react-native-secure-key-store/releases) | 0.72, 0.77       |

For older versions not published to npm, please refer to the [Installation Guide](/en/tgz-usage.md) to install the tgz package.

Go to the project directory and execute the following instruction:

<!-- tabs:start -->

#### **npm**

```bash
# V2.6.1
npm install @react-native-ohos/react-native-secure-key-store
```

#### **yarn**

```bash
# V2.6.1
yarn add @react-native-ohos/react-native-secure-key-store
```

<!-- tabs:end -->

The following code shows the basic usage scenarios of this library:

> [!WARNING] The library name imported remains unchanged.

```ts
import React, { useState } from "react";
import { View, Text, StyleSheet, TextInput, Button, Alert, ScrollView, TouchableOpacity } from "react-native";
import RNSecureKeyStore, { ACCESSIBLE } from "react-native-secure-key-store";
const AppDemo: React.FC = () => {
  const [key, setKey] = useState<string>("key1");
  const [value, setValue] = useState<string>("value1");
  const [log, setLog] = useState<string>("");
  const handleSet = async () => {
    try {
      const res = await RNSecureKeyStore.set(key, value);
      setLog(prevLog => prevLog + `Set: key=${key}, value=${value}, res=${res}\n`);
      console.log("set res:", key, value, res);
    } catch (err) {
      Alert.alert("Set Error", JSON.stringify(err));
    }
  };

  const handleGet = async () => {
    try {
      const res = await RNSecureKeyStore.get(key);
      setLog(prevLog => prevLog + `Get: key=${key}, value=${value}, res=${res}\n`);
    } catch (err) {
      Alert.alert("Get Error", JSON.stringify(err));
    }
  };

  const handleRemove = async () => {
    try {
      const res = await RNSecureKeyStore.remove(key);
      setLog(prevLog => prevLog + `Remove: key=${key}, value=${value}, res=${res}\n`);
    } catch (err) {
      Alert.alert("Remove Error", JSON.stringify(err));
    }
  };

  return (
    <View style={styles.container}>
      <Text style={styles.label}>React - Native SecureKeyStore Demo</Text>

      <View style={{ width: "90%", marginTop: 16 }}>
        <Text>Key</Text>
        <View style={styles.inputWrapper}>
          <TextInput
            value={key}
            onChangeText={setKey}
            style={styles.input}
            placeholder="Enter key"
            autoCapitalize="none"
          />
          {key.length > 0 && (
            <TouchableOpacity onPress={() => setKey("")} style={styles.clearBtn}>
              <Text style={styles.clearText}>×</Text>
            </TouchableOpacity>
          )}
        </View>

        <Text style={{ marginTop: 8 }}>Value</Text>
        <View style={styles.inputWrapper}>
          <TextInput
            value={value}
            onChangeText={setValue}
            style={styles.input}
            placeholder="Enter value"
          />
          {value.length > 0 && (
            <TouchableOpacity onPress={() => setValue("")} style={styles.clearBtn}>
              <Text style={styles.clearText}>×</Text>
            </TouchableOpacity>
          )}
        </View>

        <View style={{ flexDirection: "row", justifyContent: "space-between", marginTop: 12 }}>
          <View style={{ flex: 1, marginRight: 6 }}>
            <Button title="Set" onPress={handleSet} />
          </View>
          <View style={{ flex: 1, marginLeft: 6 }}>
            <Button title="Get" onPress={handleGet} />
          </View>
          <View style={{ flex: 1, marginLeft: 6 }}>
            <Button title="Remove" onPress={handleRemove} color="#d9534f" />
          </View>
        </View>
      </View>

      <View style={{ flexDirection: 'row', justifyContent: 'space-between', alignItems: 'center', width: '90%', marginTop: 16 }}>
        <Text style={{ fontWeight: "600" }}>Log</Text>
        <Button title="Clear Log" onPress={() => setLog("")} />
      </View>
      <ScrollView style={styles.log} contentContainerStyle={{ padding: 8 }}>
        <Text>{ log || "No logs yet"}</Text>
      </ScrollView>
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: "flex-start",
    flexDirection: "column",
    alignItems: "center",
    paddingTop: 40,
  },
  label: {
    fontSize: 20,
    fontWeight: "600",
  },
  inputWrapper: {
    flexDirection: 'row',
    alignItems: 'center',
    borderColor: "#ccc",
    borderWidth: 1,
    borderRadius: 4,
    paddingHorizontal: 8,
    marginTop: 4,
    height: 40,
  },
  input: {
    flex: 1,
    height: '100%',
  },
  clearBtn: {
    marginLeft: 5,
    padding: 5,
  },
  clearText: {
    fontSize: 18,
    color: '#999',
  },
  log: {
    marginTop: 12,
    width: "90%",
    maxHeight: 200,
    borderColor: "#eee",
    borderWidth: 1,
    borderRadius: 4,
  },
});

export default AppDemo;
```

## Constraints

### Compatibility

To use this library, you need to use the correct React-Native and RNOH versions. In addition, you need to use the matching DevEco Studio and the phone ROM.

Please check the release information of the third-party library for the matching version information:

| Library Version | Release Information | Supported RN Version |
| ---------- | ------------------------------------------------------------ | ---------- |
| 2.6.1      | [@react-native-ohos/react-native-secure-key-store Releases](https://github.com/react-native-oh-library/react-native-secure-key-store/releases) | 0.72, 0.77       |

## Technical Implementation

### Secure Storage Mechanism

The HarmonyOS version uses the following technologies to implement secure storage:

1. **HUKS (HarmonyOS Universal KeyStore)**
   - Uses AES-256-GCM encryption algorithm
   - Keys are stored in a system-level secure area
   - Provides hardware-level security protection

2. **Preferences**
   - Used to store encrypted data
   - Data is stored in JSON format (including cipherText, iv, authTag)

### Encryption Process

```
Raw Data → AES-256-GCM Encryption → Base64 Encoding → Preferences Storage
```

## API

| Name                    | Description                                  | Type     | Required | Platform    | HarmonyOS Support |
| ----------------------- | -------------------------------------------- | -------- | -------- | ----------- | ----------------- |
| RNSecureKeyStore.set    | Securely stores the key-value pair.          | function | yes      | iOS/Android | yes               |
| RNSecureKeyStore.get    | Retrieves the value for the given key.       | function | yes      | iOS/Android | yes               |
| RNSecureKeyStore.remove | Removes the key-value pair.                  | function | yes      | iOS/Android | yes               |

```typescript
```

## Platform Differences

| Feature | HarmonyOS | iOS | Android |
|------|-----------|-----|---------|
| Encryption Algorithm | AES-256-GCM | Keychain System Encryption | AES-256-GCM |
| Key Storage | HUKS | Secure Enclave | Android KeyStore |
| accessible Option |  ❌ Ignored | ✅ Fully Supported | ❌ Ignored |
| setResetOnAppUninstallTo | ❌ Ignored | ✅ Supported |  ❌ Ignored |


## License

This project is licensed under [The MIT License (MIT)](https://github.com/ovr/react-native-secure-key-store/blob/master/LICENSE).
