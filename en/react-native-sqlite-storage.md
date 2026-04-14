> Template version: v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-sqlite-storage</code> </h1>
</p>

This project is based on [react-native-sqlite-storage](https://github.com/andpor/react-native-sqlite-storage) 。

This third-party library has been migrated to Gitcode and is now available for direct download from npm, the new package name is：`@react-native-ohos/react-native-sqlite-storage` The version correspondence details are as follows：
| Name | Version | Release Information | Supported RN Version | Supported Autolink | Compile API Version | Community Baseline Version | npm Address     |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-sqlite-storage |  ~6.2.0   | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-sqlite-storage/releases) | 0.82 | Yes | API12+ | 6.0.1 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-sqlite-storage) |
| @react-native-ohos/react-native-sqlite-storage |  ~6.1.0   | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-sqlite-storage/releases) | 0.77 | No | API12+ | 6.0.1 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-sqlite-storage) |
| @react-native-ohos/react-native-sqlite-storage | ~6.0.3   | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-sqlite-storage/releases) | 0.72 | Yes | API12+ | 6.0.1 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-sqlite-storage) | 
| @react-native-oh-tpl/react-native-sqlite-storage | <= 6.0.1-0.1.1@deprecated      | [Github Releases](https://github.com/react-native-oh-library/react-native-sqlite-storage/releases) | 0.72 | No | API12+ | 6.0.1 | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-sqlite-storage) | 

## 1. Installation and Usage

Go to the project directory and execute the following instruction:

<!-- tabs:start -->

#### **npm**

```bash
npm install @react-native-ohos/react-native-sqlite-storage
```

#### **yarn**

```bash
yarn add @react-native-ohos/react-native-sqlite-storage
```

The following code shows the basic use scenario of the repository:

> [!WARNING] The name of the imported repository remains unchanged.

```js
import React, { Component } from 'react';
import { View, Text, TouchableOpacity, ScrollView, StyleSheet } from 'react-native';
import SQLite from 'react-native-sqlite-storage';

// 全局基础配置
SQLite.DEBUG(true);
SQLite.enablePromise(false);

const db_name = 'Test.db';
const db_version = '1.0';
const db_displayname = 'SQLite Test Database';
const db_size = 200000;
let db;

class SQLiteDemo extends Component {
  constructor(props) {
    super(props);
    this.state = {
      progress: [],
    };
  }

  updateProgress = (text) => {
    this.setState((prevState) => ({
      progress: [...prevState.progress, text],
    }));
  };

  // 1. 打开/初始化数据库
  loadDB = () => {
    this.updateProgress('Opening database...');
    db = SQLite.openDatabase(
      db_name, db_version, db_displayname, db_size,
      () => { this.updateProgress('Database OPENED successfully'); },
      (err) => { this.updateProgress('Database OPEN Error: ' + err.message); }
    );
  };

  // 2. 事务分发与写操作 (执行建表、表插入等)
  populateDB = () => {
    if (!db) return this.updateProgress('Error: Please Open DB first');
    this.updateProgress('Populating database...');
    db.transaction((tx) => {
      tx.executeSql('DROP TABLE IF EXISTS Users;');
      tx.executeSql(
        'CREATE TABLE IF NOT EXISTS Users(id INTEGER PRIMARY KEY NOT NULL, name VARCHAR(55))',
        [],
        () => this.updateProgress('Table created successfully'),
        (err) => this.updateProgress('Table create failed: ' + err.message)
      );
      tx.executeSql('INSERT INTO Users (name) VALUES ("HarmonyOS");', []);
      tx.executeSql('INSERT INTO Users (name) VALUES ("React Native");', []);
      this.updateProgress('Insert queries executed');
    });
  };

  // 3. 执行查询操作并解析结果集
  queryData = () => {
    if (!db) return this.updateProgress('Error: Please Open DB first');
    this.updateProgress('Querying data...');
    db.transaction((tx) => {
      tx.executeSql(
        'SELECT * FROM Users',
        [],
        (tx, results) => {
          let len = results.rows.length;
          this.updateProgress('Query completed, total rows: ' + len);
          for (let i = 0; i < len; i++) {
            let row = results.rows.item(i);
            this.updateProgress('Record ' + i + ': ' + row.name);
          }
        },
        (err) => this.updateProgress('Query error: ' + err.message)
      );
    });
  };

  // 4. 重置与清理操作 (关闭与删除)
  closeDB = () => {
    if (db) {
      db.close(
        () => {
          this.updateProgress('Database CLOSED');
          db = null;
        },
        (err) => this.updateProgress('Database CLOSE Error: ' + err.message)
      );
    } else {
      this.updateProgress('Database is already closed');
    }
  };

  deleteDB = () => {
    this.updateProgress('Deleting database...');
    this.closeDB(); 
    SQLite.deleteDatabase(
      db_name,
      () => this.updateProgress('Database DELETED'),
      (err) => this.updateProgress('Database DELETE Error: ' + err.message)
    );
    SQLite.deleteDatabase(
      'test2.db',
      () => this.updateProgress('test2.db DELETED'),
      (err) => this.updateProgress('test2.db DELETE Error: ' + err.message)
    );
  }

  // 5. 附加其他数据库
  attachDB = () => {
    if (db) {
       this.updateProgress('Attaching test2.db...');
       let dbMaster = SQLite.openDatabase('test2.db', db_version, db_displayname, db_size, () => {
          dbMaster.attach(
            db_name, 
            'aliasName', 
            () => this.updateProgress('Database Attached successfully'), 
            (err) => this.updateProgress('Attach ERROR: ' + err.message)
          );
       });
    } else {
      this.updateProgress('Error: Master DB not open');
    }
  }

  render() {
    return (
      <View style={styles.container}>
        <View style={styles.toolbar}>
          <TouchableOpacity style={styles.btn} onPress={this.loadDB}><Text style={styles.btnText}>Open DB</Text></TouchableOpacity>
          <TouchableOpacity style={styles.btn} onPress={this.populateDB}><Text style={styles.btnText}>Populate</Text></TouchableOpacity>
          <TouchableOpacity style={styles.btn} onPress={this.queryData}><Text style={styles.btnText}>Query</Text></TouchableOpacity>
          <TouchableOpacity style={styles.btn} onPress={this.attachDB}><Text style={styles.btnText}>Attach</Text></TouchableOpacity>
          <TouchableOpacity style={styles.btnDanger} onPress={this.closeDB}><Text style={styles.btnText}>Close DB</Text></TouchableOpacity>
          <TouchableOpacity style={styles.btnDanger} onPress={this.deleteDB}><Text style={styles.btnText}>Delete DB</Text></TouchableOpacity>
        </View>
        <ScrollView style={styles.logContainer}>
          {this.state.progress.map((item, index) => (
            <Text key={index} style={styles.logText}>{item}</Text>
          ))}
        </ScrollView>
      </View>
    );
  }
}

const styles = StyleSheet.create({
  container: { flex: 1, padding: 10 },
  toolbar: { flexDirection: 'row', flexWrap: 'wrap', marginBottom: 10 },
  btn: { paddingHorizontal: 10, paddingVertical: 8, margin: 5, borderWidth: 1, borderColor: '#ccc' },
  btnDanger: { paddingHorizontal: 10, paddingVertical: 8, margin: 5, borderWidth: 1, borderColor: '#ccc' },
  btnText: { color: '#333', fontSize: 14 },
  logContainer: { flex: 1, backgroundColor: '#f5f5f5', padding: 10, borderWidth: 1, borderColor: '#eee' },
  logText: { color: '#333', fontSize: 13, marginBottom: 5 }
});
export default SQLiteDemo;
```

## 2. Use Codegen

This library has been adapted for `Codegen`. Before using it, you need to proactively generate the bridge code for the third-party library. For details, please refer to the [Codegen Usage Documentation](/codegen.md).

## 3. Link

|                                      | Is supported autolink | Supported RN Version |
|--------------------------------------|-----------------------|----------------------|
| ~6.2.0                               |  Yes                  |  0.82                |
| ~6.1.0                               |  No                   |  0.77                |
| ~6.0.2                               |  Yes                  |  0.72                |
| <= 6.0.1-0.1.1@deprecated            |  No                   |  0.72                |

Using AutoLink need to be configured according to this document, Autolink Framework Guide Documentation: https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

If the version you use supports Autolink and the project has been connected to Autolink, skip the ManualLink configuration.
<details>
  <summary>ManualLink: this step is a guide to manually configure native dependencies.</summary>

First, use DevEco Studio to open the HarmonyOS project `harmony` in the project directory.

### 3.1. Overrides RN SDK

To ensure the project relies on the same version of the RN SDK, you need to add an `overrides` field in the project's root `oh-package.json5` file, specifying the RN SDK version to be used. The replacement version can be a specific version number, a semver range, or a locally available HAR package or source directory.

For more information about the purpose of this field, please refer to the [official documentation](https://developer.huawei.com/consumer/en/doc/harmonyos-guides-V5/ide-oh-package-json5-V5#en-us_topic_0000001792256137_overrides).
```json
{
  "overrides": {
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony"
  }
}
```

### 3.2. Introducing Native Code

Currently, two methods are available:


Method 1 (recommended): Use the HAR file.

> [!TIP] The HAR file is stored in the `harmony` directory in the installation path of the third-party library.

Open `entry/oh-package.json5` file and add the following dependencies:

```json
"dependencies": {
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony",
    "@react-native-ohos/react-native-sqlite-storage": "file:../../node_modules/@react-native-ohos/react-native-sqlite-storage/harmony/sqlite_storage.har"
  }
```

Click the `sync` button in the upper right corner.

Alternatively, run the following instruction on the terminal:

```bash
cd entry
ohpm install
```

Method 2: Directly link to the source code.

> [!TIP] For details, see [Directly Linking Source Code](/link-source-code.md).

### 3.3. Configure CMakeLists and import SQLitePluginPackage

> If you are using version <= 6.0.1-0.1.1, please skip this chapter.

Open the `entry/src/main/cpp/CMakeLists.txt` file and add the following code:

```diff
...

project(rnapp)
cmake_minimum_required(VERSION 3.4.1)
set(RNOH_APP_DIR "${CMAKE_CURRENT_SOURCE_DIR}")
+ set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")
set(RNOH_CPP_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../../../../../../react-native-harmony/harmony/cpp")

add_subdirectory("${RNOH_CPP_DIR}" ./rn)

# RNOH_END: manual_package_linking_1
add_subdirectory("../../../../sample_package/src/main/cpp" ./sample-package)
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-sqlite-storage/src/main/cpp" ./sqlite_storage)
# RNOH_END: manual_package_linking_1

add_library(rnoh_app SHARED
    "./PackageProvider.cpp"
    "${RNOH_CPP_DIR}/RNOHAppNapiBridge.cpp"
)

target_link_libraries(rnoh_app PUBLIC rnoh)

# RNOH_BEGIN: manual_package_linking_2
target_link_libraries(rnoh_app PUBLIC rnoh_sample_package)
+ target_link_libraries(rnoh_app PUBLIC rnoh_sqlite_storage)
# RNOH_BEGIN: manual_package_linking_2
```

Open the `entry/src/main/cpp/PackageProvider.cpp` file and add the following code:

```diff
#include "RNOH/PackageProvider.h"
+ #include "SQLitePluginPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
+        std::make_shared<SQLitePluginPackage>(ctx)
}
```

### 3.4. Introducing SQLitePluginPackage to ArkTS

Open the  `entry/src/main/ets/RNPackagesFactory.ts` file and add the following code:

```diff
  ...
+ import {SqliteStoragePackage} from '@react-native-ohos/react-native-sqlite-storage/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
    new SamplePackage(ctx),
+   new SqliteStoragePackage(ctx)
  ];
}
```

</details>

## 3.5. Running

Click the `sync` button in the upper right corner.

Alternatively, run the following instruction on the terminal:

```bash
cd entry
ohpm install
```

Then build and run the code.

## 4. Constraints

### 4.1. Compatibility

This document is verified based on the following versions:

1. RNOH: 0.72.96; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
2. RNOH: 0.72.33; SDK: HarmonyOS NEXT B1; IDE: DevEco Studio: 5.0.3.900; ROM: Next.0.0.71;
3. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
4. RNOH: 0.82.1; SDK: HarmonyOS 6.0.1 Release SDK; IDE: DevEco Studio 6.0.1 Release; ROM:6.0.0.328 SP52;

## 5. Static Methods
> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

| Name | Description | Type | Required | Platform | HarmonyOS Support  |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| openDatabase  | Opens or initializes        | void  | yes |All     |  yes |
| transaction  | SQL transaction distribution        | void  | yes |All     |  yes |
| close  |Closes or releases a previously opened resource      | void  |  yes |All     |  yes |
| deleteDatabase  |Deletes a resource       |void   |  yes | All   |  yes |
| attach  | Connects or associates with an external resource or database  |  void  |  yes | All   |  yes|
| executeSql  |Executes a batch of SQL statements in the background without blocking the current thread or process | void   |  yes |All     |  yes |

## 6. Known Issues

## 7. Others

## 8. License

This project is licensed under [The MIT License (MIT)](https://github.com/andpor/react-native-sqlite-storage/blob/master/LICENSE).