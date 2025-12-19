> 模板版本：v0.3.0

<p align="center">
  <h1 align="center"> <code>react-native-camera</code> </h1>
</p>

本项目基于 [react-native-camera@v3.40.0](https://github.com/react-native-camera/react-native-camera/tree/v3.40.0) 开发。

请到三方库的 Releases 发布地址查看配套的版本信息：[@react-native-ohos/react-native-camera Releases](https://github.com/react-native-oh-library/react-native-camera/releases)。对于未发布到npm的旧版本，请参考[安装指南](/zh-cn/tgz-usage.md)安装tgz包。

| 三方库版本 | 发布信息                                                                                                                   | 支持RN版本 |
| ---------- | -------------------------------------------------------------------------------------------------------------------------- | ---------- |
| v3.40.0    | [@react-native-ohos/react-native-camera Releases](https://github.com/react-native-oh-library/react-native-camera/releases) | 0.72/0.77  |

## 1. 安装与使用

进入到工程目录并输入以下命令：

#### **npm**

```bash
npm install @react-native-ohos/react-native-camera
```

#### **yarn**

```bash
yarn add @react-native-ohos/react-native-camera
```

下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名不变。

```js
import * as React from 'react';
import { Text, View } from 'react-native';
import { RNCamera } from 'react-native-camera';
import {
    StyleSheet,
} from 'react-native';

export function CameraExample() {
    return (
        <View>
            <View style={[styles.button, styles.margin20]}
                onTouchEnd={() => {
                    const options = {
                        quality: 0.5,
                        base64: true,
                        width: 300,
                        height: 300,
                    };
                    this.camera.takePictureAsync(options).then((photoResult) => {
                        console.log("takepicture result:" + photoResult?.path)
                    });

                }
                }>
                <Text style={styles.buttonText}>测试takepicture</Text>
            </View>
   

            <RNCamera
                ref={ref => {
                    this.camera = ref;
                }}
                style={styles.cameraPreview}
            >
            </RNCamera>
        </View>
    );
}

const styles = StyleSheet.create({
    container: {
        flex: 1,
        paddingTop: 10,
        backgroundColor: '#000',
    },
    button: {
        width: 160,
        height: 36,
        backgroundColor: 'hsl(190, 50%, 70%)',
        paddingHorizontal: 16,
        paddingVertical: 8,
        borderRadius: 8,
    },
    margin20: {
        marginLeft: 20
    },
    buttonText: {
        width: '100%',
        height: '100%',
        fontWeight: 'bold',
    },
    cameraPreview: { width: '100%', aspectRatio: 56 / 100 }
});

export default CameraExample;
```

## 2. Manual Link

此步骤为手动配置原生依赖项的指导。

首先需要使用 DevEco Studio 打开项目里的 HarmonyOS 工程 `harmony`。

### 2.1. Overrides RN SDK

为了让工程依赖同一个版本的 RN SDK，需要在工程根目录的 `oh-package.json5` 添加 overrides 字段，指向工程需要使用的 RN SDK 版本。替换的版本既可以是一个具体的版本号，也可以是一个模糊版本，还可以是本地存在的 HAR 包或源码目录。

关于该字段的作用请阅读[官方说明](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides-V5/ide-oh-package-json5-V5#zh-cn_topic_0000001792256137_overrides)：

```json
{
  "overrides": {
    "@rnoh/react-native-openharmony": "^0.72.38" // ohpm 在线版本
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony.har" // 指向本地 har 包的路径
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony" // 指向源码路径
  }
}
```

### 2.2. 引入原生端代码

目前有两种方法：

1. 通过 har 包引入（在 IDE 完善相关功能后该方法会被遗弃，目前首选此方法）；
2. 直接链接源码。

方法一：通过 har 包引入（推荐）

> [!TIP] har 包位于三方库安装路径的 `harmony` 文件夹下。

打开 `entry/oh-package.json5`，添加以下依赖

```json
"dependencies": {
    "@react-native-ohos/react-native-camera": "file:../../node_modules/@react-native-ohos/react-native-camera/harmony/reactNativeCamera.har"
  }
```

点击右上角的 `sync` 按钮

或者在终端执行：

```bash
cd entry
ohpm install
```

方法二：直接链接源码

> [!TIP] 如需使用直接链接源码，请参考[直接链接源码说明](/zh-cn/link-source-code.md)

### 2.3.配置 CMakeLists 和引入 NativeCameraPackage

打开 `entry/src/main/cpp/CMakeLists.txt`，添加：

```diff
+ set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")

# RNOH_BEGIN: manual_package_linking_1
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-camera/src/main/cpp" ./reactNativeCamera)
# RNOH_END: manual_package_linking_1

# RNOH_BEGIN: manual_package_linking_2
+ target_link_libraries(rnoh_app PUBLIC rnoh_native_camera)
# RNOH_END: manual_package_linking_2
```

打开 `entry/src/main/cpp/PackageProvider.cpp`，添加：

```diff
#include "RNOH/PackageProvider.h"
#include "generated/RNOHGeneratedPackage.h"
+ #include "NativeCameraPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
      std::make_shared<RNOHGeneratedPackage>(ctx),
+      std::make_shared<NativeCameraPackage>(ctx)
    };
}
```

### 2.4.在 ArkTs 侧引入 react-native-camera 组件

找到 `function buildCustomRNComponent()`，一般位于 `entry/src/main/ets/pages/index.ets` 或 `entry/src/main/ets/rn/LoadBundle.ets`，添加：

```diff
...
+ import { ReactCameraView } from '@react-native-ohos/react-native-camera';

@Builder
export function buildCustomRNComponent(ctx: ComponentBuilderContext) {
...
+    if (ctx.componentName === ReactCameraView.NAME) {
+      ReactCameraView({
+        ctx: ctx.rnComponentContext,
+        tag: ctx.tag,
+      })
+    }
...
}
...
```

> [!TIP] 本库使用了混合方案，需要添加组件名。

在 `entry/src/main/ets/pages/index.ets` 或 `entry/src/main/ets/rn/LoadBundle.ets` 找到常量 `arkTsComponentNames` 在其数组里添加组件名

```diff
const arkTsComponentNames: Array<string> = [
  SampleView.NAME,
  GeneratedSampleView.NAME,
  PropsDisplayer.NAME,
+ ReactCameraView.NAME
  ];
```

### 2.5.在 ArkTs 侧引入 ReactNativeCameraPackage

打开 `entry/src/main/ets/RNPackagesFactory.ts`，添加：

```diff
... 
+ import { ReactNativeCameraPackage, FaceDectorPackage } from '@react-native-ohos/react-native-camera/ts';
export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
    new SamplePackage(ctx),
+   new ReactNativeCameraPackage(ctx),
+   new FaceDectorPackage(ctx)
  ];
}
```

### 2.6.运行

点击右上角的 `sync` 按钮

或者在终端执行：

```bash
cd entry
ohpm install
```

然后编译、运行即可。

## 3.  约束与限制

### 3.1. 兼容性

要使用此库，需要使用正确的 React-Native 和 RNOH 版本。另外，还需要使用配套的 DevEco Studio 和 手机 ROM。

请到三方库相应的 Releases 发布地址查看 Release 配套的版本信息：[@react-native-ohos/react-native-camera Releases](https://github.com/react-native-oh-library/react-native-camera/releases)

### 3.2. 权限要求

#### 在 entry 目录下的module.json5中添加权限

打开 `entry/src/main/module.json5`，添加：

```diff
...
"requestPermissions": [
+  {
+    "name": "ohos.permission.CAMERA",
+    "reason": "$string:camera_reason",
+    "usedScene": {
+      "abilities": [
+        "EntryAbility"
+      ],
+      "when":"inuse"
+    }
+  },
+  {
+    "name": "ohos.permission.MICROPHONE",
+    "reason": "$string:microphone_reason",
+    "usedScene": {
+      "abilities": [
+        "EntryAbility"
+      ],
+      "when":"inuse"
+    }
+  },
]
```

#### 在 entry 目录下添加申请以上权限的原因

打开 `entry/src/main/resources/base/element/string.json`，添加：

```diff
...
{
  "string": [
+    {
+      "name": "camera_reason",
+      "value": "使用相机"
+    },
+    {
+      "name": "microphone_reason",
+      "value": "使用麦克风"
+    },
  ]
}
```

## 4. 属性

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

| Name                             | Description                    | Type     | Required | Platform    | HarmonyOS Support |
| -------------------------------- | ------------------------------ | -------- | -------- | ----------- | ----------------- |
|Collection类                           |   | |   | |            |
| db                            | 获取该集合所属的数据库实例引用    | function | no       | iOS/Android | yes               |
| find                         | 根据指定条件查询集合中匹配的记录           | function | no       | iOS/Android | yes               |
| findAndObserve                             | 查询记录并建立响应式观察以监听数据变更    | function | no       | iOS/Android | yes               |
| create                          |在集合中创建并保存新纪录         | function | no       | iOS/Android | yes               |
|prepareCreate               | 预创建记录对象但不立即持久化到数据库     | function | no       | iOS/Android | yes               |
| prepareCreateFromDirtyRaw               | 从原始未经验证的数据预创建记录对象         | function | no       | iOS/Android | yes               |
| disposableFromDirtyRaw                         | 基于原始脏数据创建一次性使用的临时记录            | function | no       | iOS/Android | yes               |
| table| 获取该集合对应的数据库表名称         | function | no       | iOS/Android | yes               |
| schema                        | 获取该集合对应的数据表结构定义          | function | no       | iOS/Android | yes               |
| experimentalSubscribe| 订阅集合级别的数据变更通知       | function | no       | iOS/Android | yes               |
| Database类|      |  |     |  |             |
| get            | 根据模型类型和ID从数据库获取特定记录          | function | no       | iOS/Android | yes               |
| localStorage| 获取数据库的本地存储适配器用于键值对数据             | function | no       |  iOS/Android| yes               |
|batch     | 创建批量操作以高效执行多个数据库写入             | function | no       | iOS/Android     | yes               |
| write                 | 在写入十五中执行数据库修改操作       | function | no       |  iOS/Android| yes               |
|read          | 在只读事务中执行数据库查询操作          | function | no       |  iOS/Android| yes               |
| action                   | 执行需要读写权限的数据库动作          | function | no       | iOS/Android | yes               |
|withChangesForTables                    | 创建监听指定表数据变更的观察者             | function | no       | iOS/Android | yes               |
| experimentalSubscribe            | 订阅数据库级别的变更通知         | function | no       | iOS/Android | yes               |
| unsafeResetDatabase                    | 完全重置数据库并清除所有数据             | function | no       | iOS/Android     | yes               |
| _ensurelnWtiter                | 确保当前在写入线程中执行操作             | function | no       |iOS/Android    | yes               |
| _fataError                     | 处理数据库致命错误并终止连接         | function   | no       |  iOS/Android    | yes               |
| Relation类                    |          |    |        |     | |
|get id                        | 获取关联目标模型的唯一标识符            | function | no       | iOS/Android | yes               |
| set id                       | 设置关联目标模型的标识符值           | function | no       | iOS/Android | yes               |
| fetch                      | 异步获取关联记录的完整数据承诺   | function | no       | iOS/Android | yes               |
| then            | 支持Promise链式调用，处理异步获取的关联数据       | function | no       | iOS/Android     | yes               |
| set                      |建立与另一个模型实例的关联关系 | function | no       | iOS/Android    | yes               |
| observe                    | 监听关联模型数据的实时变化 | function | no       | iOS/Android    | yes               |
| Model类                    |  |  |       |      |               |
| associations                             | 定义模型与其他数据表之间的关联关系映射     | function | no       | iOS/Android | yes               |
| prepareMarkAsDeleted                        | 标记为删除状态           | function | no       | iOS/Android | yes               |
| _getChanges                           | 获取模型变更观察对象   | function | no       | iOS/Android | yes               |
| get id                         | 获取实例的唯一标识符         | function | no       | iOS/Android | yes               |
|          get syncStatus     |获取数据同步状态     | function | no       | iOS/Android | yes               |
|  update                      | 更新模型并立即提交         | function | no       | iOS/Android | yes               |
|             prepareUpdate            | 准备更新             | function | no       | iOS/Android | yes               |
| prepareDestroyPermanently                   | 准备永久销毁但不执行         | function | no       | iOS/Android | yes               |
|  markAsDeleted                       | 删除模型并提交           | function | no       | iOS/Android | yes               |
|      destroyPermanently             | 永久删除模型记录    | function | no       | iOS/Android | yes               |
|  experimentalMarkAsDeleted           | 软删除功能            | function | no       | iOS/Android | yes               |
|  experimentalDestroyPermanently |永久删除功能             | function | no       | iOS/Android| yes               |
| observe     |监听模型数据变化            | function | no       | iOS/Android| yes               |
| collection                 | 获取所属数据集合      | function | no       | iOS/Android| yes               |
|  get collections           | 获取所有集合映射       | function | no       | iOS/Android| yes               |
|   get database                |获取数据库实例        | function | no       | iOS/Android | yes               |
|    get db                   | 获取数据库实例            | function | no       | iOS/Android | yes               |
|get asModel               | 返回自身实例          | function | no       | iOS/Android | yes               |
|callWriter                     | 在写入线程执行操作             | function | no       | iOS/Android| yes               |
| callReader               | 在读取线程执行查询           | function | no       | iOS/Android| yes               |
|    subAction                   |在事务中执行子操作      | function | no       | iOS/Android| yes               |
|  get table                      | 获取对应数据表名             | function | no       | iOS/Android | yes               |
| prepareCreate                      | 准备创建模型           | function | no       | iOS/Android | yes               |
|  _prepareCreateFromDirtyRaw                        | 从脏数据创建模型   | function | no       | iOS/Android | yes               |
| _disposableFromDirtyRaw            | 创建一次性模型      | function | no       | iOS/Android| yes               |
|   experimentalSubscribe                   | 实验性订阅模型变更 | function | no       | iOS/Android| yes               |
|    _notifyChanged                    | 内部通知模型变更   | function | no       | iOS/Android | yes               |
| _notifyDestroyed                        | 内部通知模型销毁   | function | no       | iOS/Android | yes               |
| _getRaw                        | 内部获取原始字段值   | function | no       | iOS/Android | yes               |
| _setRaw                      | 内部设置字段值并标记变更  | function | no       | iOS/Android | yes               |
|_dangerouslySetRawWithoutMarkingColumnChange               | 内部不安全设置字段值   | function | no       | iOS/Android | yes               |
|  _ensureCanSetRaw                     | 内部确保可设置原始值   | function | no       | iOS/Android | yes               |
| _ensureNotDisposable| 内部确保非一次性实例   | function | no       | iOS/Android | yes               |
| Query类                     |  |  |       |      |               |
| pipe                             | 对查询结果进行链式转换操作     | function | no       | iOS/Android | yes               |
| fetch()                          | 立即执行查询获取结果           | function | no       | iOS/Android | yes               |
| then                             | 支持Promise链式调用查询结果    | function | no       | iOS/Android | yes               |
| observe                          | 监听查询结果的实时变化         | function | no       | iOS/Android | yes               |
| observeWithColumns               | 监听特定字段变化的查询结果     | function | no       | iOS/Android | yes               |
| fetchCount                       | 获取查询结果的数量统计         | function | no       | iOS/Android | yes               |
| get count                        | 获取查询结果总数               | function | no       | iOS/Android | yes               |
| observeCount                     | 监听查询结果数量的变化         | function | no       | iOS/Android | yes               |
| fetchIds                         | 获取查询结果的ID列表           | function | no       | iOS/Android | yes               |
| unsafeFetchRaw                   | 不安全地获取原始查询数据       | function | no       | iOS/Android | yes               |
| experimentalSubscribe            | 实验性查询订阅功能             | function | no       | iOS/Android | yes               |
| experimentalSubscribeWithColumns | 实验性字段变化订阅             | function | no       | iOS/Android    | yes               |
| experimentalSubscribeToCount     | 实验性数量变化订阅             | function | no       | iOS/Android     | yes               |
| markAllAsDeleted                 | 标记所有查询结果为软删除       | function | no       | iOS/Android     | yes               |
| destroyAllPermanently            | 永久删除所有查询结果           |function   | no       | iOS/Android    | yes               |
| get modelClass                   | 获取查询对应的模型类           | function | no       | iOS/Android | yes               |
| get table                        | 获取查询的主表名称             | function | no       | iOS/Android | yes               |
| get secondaryTables              | 获取查询涉及的关联表           | function | no       | iOS/Android | yes               |
| get allTables                    | 获取查询所有相关表             | function | no       | iOS/Android     | yes               |
| get associations                 | 获取查询的关联关系             | function | no       | iOS/Android     | yes               |
| serialize                        | 序列化查询为可传输格式         | function   | no       | iOS/Android    | yes               |
|Schema类| 
| tableName                        | 定义数据库表的名称             | function | no       | iOS/Android | yes               |
| columnName                       | 定义数据库字段的名称           | function | no       | iOS/Android | yes               |
| appSchema                        | 定义整个应用数据库的结构模式   | function | no       | iOS/Android | yes               |
| validateColumnsSchema            | 验证字段模式定义的合法性       | function | no       |iOS/Android     | yes               |
| tableSchema                      | 定义单个数据表的结构和字段配置 | function | no       | iOS/Android     | yes               |

## 

5.遗留问题

- [ ] onFacesDetected能力无法实现 [issue#1](https://github.com/react-native-oh-library/react-native-camera/issues/8)

## 6.其他

- notAuthorizedView属性,pendingAuthorizationView属性是android独有的属性，申请授权时显示的UI，harmony已经提供授权时的弹窗。
- ratio是android独有的属性，在ios无效果 [源库readme位置](https://github.com/react-native-camera/react-native-camera/blob/v3.40.0/docs/RNCamera.md#android-ratio)

## 7.开源协议

本项目基于 [MIT License (MIT)](https://github.com/react-native-camera/react-native-camera/blob/master/LICENSE) ，请自由地享受和参与开源。

