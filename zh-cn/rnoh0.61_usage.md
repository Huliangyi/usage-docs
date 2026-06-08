
# RNOH0.61 框架使用指导

## 简介

RNOH 0.61 是以 RNOH 0.77 为基底打补丁，在原有接口外层新增适配桥接层。

## 安装与使用

#### 1. 进入到工程目录并输入以下命令：
> [!TIP] # 处替换为 tgz 包的路径

#### **npm**

```bash
npm install @react-native-oh/react-native-harmony@0.77.64

npm install @react-native-oh/react-native-harmony-61-interop@file:#
```

#### **yarn**

```bash
yarn add @react-native-oh/react-native-harmony@0.77.64

yarn add @react-native-oh/react-native-harmony-61-interop@file:#
```


#### 2. Overrides RN SDK

为了让工程依赖同一个 RNOH0.77 基底版本，需要在工程根目录的 `oh-package.json5` 添加 overrides 字段，指向工程需要使用的 RNOH0.77 的版本。替换的版本既可以是一个具体的版本号，也可以是一个模糊版本，还可以是本地存在的 HAR 包或源码目录。

关于该字段的作用请阅读[官方说明](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides-V5/ide-oh-package-json5-V5#zh-cn_topic_0000001792256137_overrides)

```json
{
  "overrides": {
    "@rnoh/react-native-openharmony": "^0.77.64" // ohpm 在线版本
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony.har" // 指向本地 har 包的路径
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony" // 指向源码路径
  }
}
```

#### 3. 引入Har包

打开 `entry/oh-package.json5`，添加以下依赖

```json
"dependencies": {
    "@rnoh/react-native-openharmony-61-interop": "file:./react_native_harmony_61_interop.har",
  }
```

##### 4. 配置 CMakeLists 和引入 ReactNativeHarmony61InteropPackage

打开 `entry/src/main/cpp/CMakeLists.txt`，添加：

```diff
+ set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")

# RNOH_BEGIN: manual_package_linking_1
+ add_subdirectory("${OH_MODULES}/@rnoh/react-native-openharmony-61-interop/src/main/cpp" ./react-native-harmony-61-interop)
# RNOH_END: manual_package_linking_1

# RNOH_BEGIN: manual_package_linking_2
+ target_link_libraries(rnoh_app PUBLIC rnoh_interop_61)
# RNOH_END: manual_package_linking_2
```

打开 `entry/src/main/cpp/PackageProvider.cpp`，添加：

```diff
#include "RNOH/PackageProvider.h"
#include "generated/RNOHGeneratedPackage.h"
+ #include "ReactNativeHarmony61InteropPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
      std::make_shared<RNOHGeneratedPackage>(ctx),
+     std::make_shared<ReactNativeHarmony61InteropPackage>(ctx),
    };
}
```

#### 5. 在 ArkTs 侧引入 ReactNativeHarmony61InteropPackage

打开 `entry/src/main/ets/RNPackagesFactory.ts`，添加：

```diff
  ...
+ import ReactNativeHarmony61InteropPackage from "@rnoh/react-native-openharmony-61-interop";

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
+    new ReactNativeHarmony61InteropPackage(ctx)
  ];
}
```

#### 6. 运行

点击右上角的 `sync` 按钮

或者在终端执行：

```bash
cd entry
ohpm install
```

然后编译、运行即可。
