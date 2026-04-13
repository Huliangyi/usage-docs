# <center>react-native-iap</center>

本项目基于 [react-native-iap](https://github.com/hyochan/react-native-iap) 开发。

.
该第三方库的仓库已迁移至 Gitcode，且支持直接从 npm 下载，新的包名为：`@react-native-ohos/react-native-iap` 版本所属关系如下：
| 三方库名称    | 三方库版本    | 发布信息     | 支持RN版本    | Autolink     | 编译API版本     | 社区基线版本    | npm地址                |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-iap |  ~ 13.0.5    | [Gitcode Releases](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-iap/releases) | 0.77.* | 否 | API12+ | 13.0.4 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-iap) |
| @react-native-ohos/react-native-iap  | ~ 13.0.5     | [Gitcode Releases](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-iap/releases) | 0.72.* | 否 | API12+ | 13.0.4 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-iap) |

## 简介

react-native-iap是一个使用符合Open IAP规范的高性能应用内购买库。
开发者可以通过该库轻松实现应用内购买功能，包括消耗型商品、非消耗型商品和订阅服务的购买与管理。

## 下载安装

进入到工程目录并输入以下命令：

**npm**

```bash
npm install @react-native-ohos/react-native-iap
```

**yarn**

```bash
yarn add @react-native-ohos/react-native-iap
```


## Link

|                                      | 是否支持autolink | RN框架版本 |
|--------------------------------------|-----------------|------------|
| ~ 13.0.5 (RN 0.77)                   |  No              |  0.77     |
| ~ 13.0.5 (RN 0.72)                   |  No             |  0.72     |

使用AutoLink的工程需要根据该文档配置，Autolink框架指导文档：https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

<details>
  <summary>ManualLink: 此步骤为手动配置原生依赖项的指导</summary>

首先需要使用 DevEco Studio 打开项目里的 HarmonyOS 工程 `harmony`。

### 2.1. Overrides RN SDK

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

### 2.2. 引入原生端代码

目前有两种方法：

- 通过 har 包引入；
- 直接链接源码。

方法一：通过 har 包引入（推荐）

> [!TIP] har 包位于三方库安装路径的 `harmony` 文件夹下。

打开 `entry/oh-package.json5`，添加以下依赖

```json
"dependencies": {
    "@react-native-ohos/react-native-iap": "file:../../node_modules/@react-native-ohos/react-native-iap/harmony/react_native_iap.har"
  }
```

点击右上角的 `sync` 按钮

或者在命令行终端执行：

```bash
cd entry
ohpm install
```

方法二：直接链接源码

> [!TIP] 如需使用直接链接源码，请参考[直接链接源码说明](/zh-cn/link-source-code.md)

### 2.3. 配置 CMakeLists 和引入 RNIapPackage

打开 `entry/src/main/cpp/CMakeLists.txt`，添加：

```diff
project(rnapp)
cmake_minimum_required(VERSION 3.4.1)
set(CMAKE_SKIP_BUILD_RPATH TRUE)
set(RNOH_APP_DIR "${CMAKE_CURRENT_SOURCE_DIR}")
set(NODE_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../../../node_modules")
+ set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")
set(RNOH_CPP_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../../../../../../react-native-harmony/harmony/cpp")
set(LOG_VERBOSITY_LEVEL 1)
set(CMAKE_ASM_FLAGS "-Wno-error=unused-command-line-argument -Qunused-arguments")
set(CMAKE_CXX_FLAGS "-fstack-protector-strong -Wl,-z,relro,-z,now,-z,noexecstack -s -fPIE -pie")
set(WITH_HITRACE_SYSTRACE 1) # for other CMakeLists.txt files to use
add_compile_definitions(WITH_HITRACE_SYSTRACE)

add_subdirectory("${RNOH_CPP_DIR}" ./rn)

# RNOH_BEGIN: manual_package_linking_1
add_subdirectory("../../../../sample_package/src/main/cpp" ./sample-package)
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-iap/src/main/cpp" ./iap)
# RNOH_END: manual_package_linking_1

file(GLOB GENERATED_CPP_FILES "./generated/*.cpp")

add_library(rnoh_app SHARED
    ${GENERATED_CPP_FILES}
    "./PackageProvider.cpp"
    "${RNOH_CPP_DIR}/RNOHAppNapiBridge.cpp"
)
target_link_libraries(rnoh_app PUBLIC rnoh)

# RNOH_BEGIN: manual_package_linking_2
target_link_libraries(rnoh_app PUBLIC rnoh_sample_package)
+ target_link_libraries(rnoh_app PUBLIC rnoh_iap)
# RNOH_END: manual_package_linking_2
```

打开 `entry/src/main/cpp/PackageProvider.cpp`，添加：

```diff
#include "RNOH/PackageProvider.h"
#include "SamplePackage.h"
+ #include "ReactNativeIapPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
      std::make_shared<SamplePackage>(ctx),
+     std::make_shared<ReactNativeIapPackage>(ctx)
    };
}
```

### 2.4. 在 ArkTs 侧引入 IapPackage

打开 `entry/src/main/ets/RNPackagesFactory.ts`，添加：

```diff
  ...
+ import {IapPackage} from '@react-native-ohos/react-native-iap/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
+    new IapPackage(ctx)
  ];
}
```
</details>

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

1. RNOH: 0.72.90; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
2. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

### 权限要求

- 应用内购买需要网络权限

  在`entry/src/main/module.json5`中添加

```json
requestPermissions: [
  {
    name: "ohos.permission.INTERNET",
  },
],
```

## 使用示例
下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名不变。

```javascript
import React, { useEffect, useState } from "react";
import { View, Text, Button, Alert } from "react-native";
import {
  initConnection,
  endConnection,
  getProducts,
  getSubscriptions,
  requestPurchase,
  requestSubscription,
  finishTransaction,
  purchaseUpdatedListener,
  purchaseErrorListener,
} from "react-native-iap";

const App = () => {
  const [products, setProducts] = useState([]);
  const [subscriptions, setSubscriptions] = useState([]);

  useEffect(() => {
    // 初始化连接
    initConnection().then(() => {
      // 获取产品列表
      getProducts({ skus: ['com.example.product1'] })
        .then(setProducts)
        .catch(console.error);

      // 获取订阅列表
      getSubscriptions({ skus: ['com.example.subscription1'] })
        .then(setSubscriptions)
        .catch(console.error);
    });

    // 监听购买更新
    const purchaseUpdateSubscription = purchaseUpdatedListener(async (purchase) => {
      console.log('Purchase updated:', purchase);
      Alert.alert('购买成功', `产品ID: ${purchase.productId}`);

      // 完成交易
      await finishTransaction({ purchase });
    });

    // 监听购买错误
    const purchaseErrorSubscription = purchaseErrorListener((error) => {
      console.error('Purchase error:', error);
      Alert.alert('购买失败', error.message);
    });

    return () => {
      purchaseUpdateSubscription.remove();
      purchaseErrorSubscription.remove();
      endConnection();
    };
  }, []);

  const handleBuyProduct = async (sku) => {
    try {
      await requestPurchase({ sku });
    } catch (error) {
      console.error('Purchase error:', error);
    }
  };

  const handleBuySubscription = async (sku) => {
    try {
      await requestSubscription({ sku });
    } catch (error) {
      console.error('Subscription error:', error);
    }
  };

  return (
    <View style={{ flex: 1, padding: 20 }}>
      <Text>产品列表</Text>
      {products.map((product) => (
        <View key={product.productId} style={{ marginVertical: 10 }}>
          <Text>{product.title}</Text>
          <Text>{product.localizedPrice}</Text>
          <Button
            title="购买"
            onPress={() => handleBuyProduct(product.productId)}
          />
        </View>
      ))}

      <Text>订阅列表</Text>
      {subscriptions.map((subscription) => (
        <View key={subscription.productId} style={{ marginVertical: 10 }}>
          <Text>{subscription.title}</Text>
          <Text>{subscription.localizedPrice}</Text>
          <Button
            title="订阅"
            onPress={() => handleBuySubscription(subscription.productId)}
          />
        </View>
      ))}
    </View>
  );
};

export default App;
```

## 使用说明

### 使用前的准备工作
在接入react-native-iap功能的之前，请根据[开发准备](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/iap-preparations)对商品和应用信息进行配置，测试功能，还需要根据[沙盒测试](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/iap-sandbox)配置沙盒测试环境。

### 初始化连接
```javascript
import { initConnection, endConnection } from 'react-native-iap';

// 初始化连接
await initConnection();

// 断开连接
await endConnection();

```

### 获取产品列表
```javascript
import { getProducts, getSubscriptions } from 'react-native-iap';

// 获取消耗型和非消耗型产品
const products = await getProducts({
  skus: ['Product1', 'Product2'] // 产品ID列表
});

// 获取订阅产品
const subscriptions = await getSubscriptions({
  skus: ['Product1', 'Product2'] // 产品ID列表
});
```

### 发起购买
```javascript
import { requestPurchase, requestSubscription } from 'react-native-iap';

// 购买产品
await requestPurchase({
  sku: 'Product1',
});

// 购买订阅
await requestSubscription({
  sku: 'Product1',
});
```

### 完成交易
```javascript
import { finishTransaction } from 'react-native-iap';

// 完成交易
await finishTransaction({
  purchase: purchase,
  isConsumable: true, // 如果是消耗型产品，设置为 true
});
```

### 监听购买事件
```javascript
import {
  purchaseUpdatedListener,
  purchaseErrorListener,
  finishTransaction
} from 'react-native-iap';

useEffect(() => {
  // 监听购买成功
  const purchaseUpdate = purchaseUpdatedListener(async (purchase) => {
    console.log('Purchase successful:', purchase);
  });

  // 监听购买错误
  const purchaseError = purchaseErrorListener((error) => {
    console.error('Purchase failed:', error);
  });

  return () => {
    purchaseUpdate.remove();
    purchaseError.remove();
  };
}, []);
```

### 使用高阶组件 withIAPContext
```javascript
import React, { useEffect } from 'react';
import { View, Text, Button } from 'react-native';
import { withIAPContext, useIAPContext, getProducts, getSubscriptions, requestPurchase, finishTransaction } from 'react-native-iap';

const PurchaseScreen = () => {
  const { connected, products, subscriptions, currentPurchase, setProducts, setSubscriptions } = useIAPContext();

  useEffect(() => {
    if (connected) {
      getProducts({ skus: ['com.example.product1'] }).then(setProducts);
      getSubscriptions({ skus: ['com.example.subscription1'] }).then(setSubscriptions);
    }
  }, [connected, setProducts, setSubscriptions]);

  const handleBuyProduct = async (sku) => {
    try {
      await requestPurchase({ sku });
    } catch (error) {
      console.error('Purchase error:', error);
    }
  };

  useEffect(() => {
    if (currentPurchase) {
      console.log('Purchase updated:', currentPurchase);
      finishTransaction({ purchase: currentPurchase });
    }
  }, [currentPurchase]);

  return (
    <View style={{ flex: 1, padding: 20 }}>
      <Text>产品列表</Text>
      {products.map((product) => (
        <View key={product.productId} style={{ marginVertical: 10 }}>
          <Text>{product.title}</Text>
          <Text>{product.localizedPrice}</Text>
          <Button
            title="购买"
            onPress={() => handleBuyProduct(product.productId)}
          />
        </View>
      ))}
    </View>
  );
};

// 使用 withIAPContext 包裹组件
const App = withIAPContext(PurchaseScreen);

export default App;
```


## 接口说明

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "OpenHarmony Support"列为 yes 表示 OpenHarmony平台支持 该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

### 核心函数

| 名称 | 参数类型 | 返回值 | 必填 | 平台 | OpenHarmony平台支持 | 描述 |
|------|---------|-------|------|------|------------------|-------|
| initConnection | / | Promise\<boolean\> | No | Android/IOS | Yes | 初始化与 IAP 服务的连接。 |
| endConnection | / | Promise\<boolean\> | No | Android/IOS | Yes | 断开与 IAP 服务的连接。 |
| setup | STOREKIT_OPTIONS | / | No | IOS | No | 选择不同版本的StoreKit。 |
| flushFailedPurchasesCachedAsPendingAndroid | / | Promise\<boolean\> | No | IOS | No | 刷新失败购买缓存。 |
| getSubscriptions | skus: Array\<string\> | Promise\<Subscription[]\> | Yes | Android/IOS | Yes | 获取产品列表（自动续期订阅商品）。 |
| getProducts | skus: Array\<string\> | Promise\<Product[]\> | Yes | Android/IOS | Yes | 获取产品列表（消耗型商品）。 |
| getAvailablePurchases | { alsoPublishToEventListener:boolean,<br> automaticallyFinishRestoredTransactions:boolean,<br> onlyIncludeActiveItems:boolean} | Promise\<Purchase[]\> | No | Android/IOS | Yes | 获取用户已购买但没消耗的商品。 |
| getPurchaseHistory | { alsoPublishToEventListener: boolean, <br> automaticallyFinishRestoredTransactions: boolean, <br> onlyIncludeActiveItems: boolean } | Promise\<Purchase[]\> | No | Android/IOS | Yes | 获取用户购买历史记录。 |
| getStorefront | / | Promise\<ProductPurchase\> | No | Android/IOS | No | 获取App Store和Google Play设备地区。 |
| getAppTransaction | / |{ appTransactionID:string,<br> originalAppVersion:string(鸿蒙不支持),<br> originalPurchaseDate:number(鸿蒙不支持),<br> deviceVerificationNonce:string(鸿蒙不支持),<br>appVersion:string, <br>signedDate:number,<br>environment:string } | No | IOS | Yes | 获取应用交易信息。 |
| requestPurchase | request:RequestPurchase | Promise\<ProductPurchase\> | Yes | Android/IOS | Yes | 购买商品（消耗型和非消耗型，鸿蒙对应消耗型）。 |
| requestSubscription | request:RequestPurchase | Promise\<SubscriptionPurchase\> | Yes | Android/IOS | Yes | 购买商品（自动续期订阅和非续期订阅商品，鸿蒙对应自动续期订阅）。 |
| finishTransaction | { purchase:Purchase,<br> isConsumable:boolean,<br> developerPayloadAndroid:string（鸿蒙不支持）} | Promise\<PurchaseResult \| boolean\> | Yes | Android/IOS | Yes | 确认完成所有订单。 |
| deepLinkToSubscriptions | { sku: string, isAmazonDevice: boolean } | Promise\<void\> | No | Android/IOS | Yes | 显示订阅管理页面。 |
| purchaseUpdatedListener | listener: (event: Purchase) => void,<br> errorCallback: (error: unknown) => void | / | No | Android/IOS | Yes | 监听购买更新。 |
| purchaseErrorListener | listener: (error: PurchaseError) => void | / | No | Android/IOS | Yes | 监听购买过程中发生的错误。 |
| promotedProductListener | listener: () => void | / | No | IOS | No | 监听推广产品事件。 |
| transactionListener | listener: (event: TransactionEvent) => void | / | No | IOS | No | 监听交易更新事件。 |
| useIAP | options:{ onPurchaseSuccess: (purchase: Purchase) => void,<br> onPurchaseError: (error: PurchaseError) => void, <br>onSyncError: (error: Error) => void,<br>shouldAutoSyncPurchases: boolean } | IAP_STATUS | IOS | Android/IOS | Yes | 自定义Hook，用于在React Native应用中集成应用内购买（IAP）功能。 |
| withIAPContext | Component: React.ComponentType<T> | / | Yes | Android/IOS | Yes | 全局的IAP上下文环境 |


#### IAP_STATUS

| 属性 | 类型 | 必填 | 平台 | OpenHarmony平台支持 | 描述 |
| ------ | ------ | ------ | ------ | ------------------ | ------- |
| connected | boolean | No | Android/IOS | Yes | IAP服务连接状态，是否已初始化成功 |
| products | Product[] | No | Android/IOS | Yes | inapp商品列表 |
| promotedProductsIOS | Product[] | No | IOS | No | IOS上被App Store推荐的商品列表 (仅IOS)|
| subscriptions | Subscription[] | No | Android/IOS | Yes | subs商品列表 |
| purchaseHistory | Purchase[] | No | Android/IOS | Yes | 用户的购买历史记录（所有交易） |
| availablePurchases | Purchase[] | No | Android/IOS | Yes | 当前已购买未消耗购买项 |
| currentPurchase | Purchase \| undefined | No | Android/IOS | Yes | 当前正在进行的购买交易信息 |
| currentPurchaseError | PurchaseError \| undefined | No | Android/IOS | Yes | 当前购买发生的错误信息 |
| initConnectionError | Error \| undefined | No | Android/IOS | Yes | 初始化IAP连接时的错误 |
| clearCurrentPurchase |  () => void | No | Android/IOS | Yes | 清除当前正在进行的购买信息 |
| clearCurrentPurchaseError | () => void | No | Android/IOS | Yes | 清除当前购买的错误信息 |
| finishTransaction | ({purchase, isConsumable, developerPayloadAndroid}) => Promise\<string \| PurchaseResult \| boolean \| void\> | No | Android/IOS | Yes | 完成交易 |
| getAvailablePurchases | () => Promise\<void\> | No | Android/IOS | Yes | 获取所有已购买未消耗购买项，并更新availablePurchases状态 |
| getPurchaseHistory | () => Promise\<void\> | No | Android/IOS | Yes | 获取购买历史，并更新purchaseHistory 状态 |
| getProducts | ({skus: string[]}) => Promise\<void\> | No | Android/IOS | Yes | 根据 SKU 列表查询inapp商品，合并到products 状态 |
| getSubscriptions | ({skus: string[]}) => Promise\<void\> | No | Android/IOS | Yes | 根据SKU 列表查询subs商品，合并到 subscriptions状态 |
| requestPurchase | RequestPurchase | No | Android/IOS | Yes | 发起inapp商品购买请求 |
| requestSubscription | RequestSubscription | No | Android/IOS | Yes | 发起subs商品购买请求 |
| restorePurchases | () => Promise\<void\> | No | Android/IOS | Yes | 恢复用户所有有效购买 |
| validateReceipt | (sku: string, androidOptions?: {...}) => Promise<any\> | No | Android/IOS | No | 验证购买收据 |

#### Product
| 属性 | 类型 | 必填 | 平台 | OpenHarmony平台支持 | 描述 |
|------|------|------|------|------------------|-------|
| name | string | No | Android | Yes | 产品名称 |
| type | 'inapp' \| 'iap' \| Yes | Android/IOS | Yes | 产品类型 |
| productld | string | Yes | Android/IOS | Yes | 产品唯一标识符 |
| id | string | No | Android/IOS | No | productld 的别名 |
| productlds | string[] | No | Android/IOS | No | 产品描述 |
| title | string | Yes | Android/IOS | No | 产品标题 |
| description | string | Yes | Android/IOS | Yes | 产品描述 |
| price | string | Yes | Android/IOS | Yes | 产品价格（字符串形式，如“1.99"） |
| currency | string | Yes | Android/IOS | Yes | 货币代码（如"USD"） |
| localizedPrice | string | Yes | Android/IOS | Yes | 本地化价格字符串（如“S1.99"） |
| displayPrice | string | No | Android/IOS | No | localizedPrice的别名（expo-iap兼容） |
| originalPrice | string | No | Android/IOS | Yes | 原价（促销时使用）|
| countryCode | string | No | Android/IOS | No | 国家代码（如"US"）|
| oneTimePurchaseOfferDetails | object | Yes | Android | Yes | 一次性购买详情对象（仅非订阅商品） |
| displayName | string | No | IOS | Yes | 产品名称 |
| isFamilyShareable | boolean | Yes | IOS | Yes | 是否支持家人共享 |
| JsonRepresentation | string | No | IOS | Yes | 产品的原始JSON数据 |
| subscription | any | Yes | IOS | Yes | 订阅信息对象（仅当产品为自动续期订阅时存在，类型为SubscriptionInfo）|

#### oneTimePurchaseOfferDetails
| 属性 | 类型 | 必填 | 平台 | OpenHarmony平台支持 | 描述 |
|------|------|------|------|------------------|-------|
| priceCurrencyCode | string | No | Android | Yes | 价格货币代码 |
| formattedPrice | string | No | Android | Yes | 格式化后的价格 |
| priceAmountMicros | objestringct | No | Android | Yes | 价格微单位 |

#### SubscriptionIOS
| 属性 | 类型 | 必填 | 平台 | OpenHarmony平台支持 | 描述 |
|------|------|------|------|------------------|-------|
| platform | SubscriptionPlatform.ios | Yes | IOS | No | 平台类型，固定值'os' |
| type | string | No | IOS | Yes | 产品类型标识，固定为'subs' |
| discounts | Discount[] | No | IOS | Yes | 促销优惠列表 |
| introductoryPrice | string | No | IOS | Yes | 优惠价格字符串 |
| introductoryPriceAsAmountIOS | string | No | IOS | Yes | 优惠价格（含货币符号） |
| introductoryPricePaymentModeIOS | 'FREETRIAL'\|'PAYASYOUGO'\|'PAYUPFRONT'\|'' | No | IOS | Yes | 优惠付款模式 |
| introductoryPriceNumberOfPeriodsIOS | string | No | IOS | Yes | 优惠周期数 |
| introductoryPriceSubscriptionPeriodIOS | 'DAY'\|WEEK'\|'MONTH'\|'YEAR'\|" | No | IOS | Yes | 优惠周期单位 |
| subscriptionPeriodNumberIOS | string | No | IOS | Yes | 正常订阅周期长度数值 |
| subscriptionPeriodUnitIOS | 'DAY'\|WEEK'\|'MONTH'\|'YEAR'\|"  | No | IOS | Yes | 正常订阅周期单位 |

#### Discount
| 属性 | 类型 | 必填 | 平台 | OpenHarmony平台支持 | 描述 |
|------|------|------|------|------------------|-------|
| identifier | string | Yes | IOS | Yes | 优惠标识符 |
| type | string | Yes | IOS | Yes | 优惠类型 |
| numberOfPeriods | string | Yes | IOS | Yes | 优惠周期数 |
| price | string | Yes | IOS | Yes | 价格数值字符串 |
| localizedPrice | string | Yes | IOS | Yes | 本地化价格 |
| paymentMode | "\|'FREETRIAL'\|'PAYASYOUGO'\|'PAYUPFRONT' | Yes | IOS | Yes | 付款模式 |
| subscriptionPeriod | string | Yes | IOS | Yes | 订阅周期 |

#### Purchase
###### ProductPurchase
| 属性 | 类型 | 必填 | 平台 | OpenHarmony平台支持 | 描述 |
|------|------|------|------|------------------|-------|
| productId | string | Yes | Android/IOS | Yes | 产品唯一标识符 |
| id | string | No | Android/IOS | No | productld 的别名 |
| ids | string[] | No | Android/IOS | No | 多商品购买时的ID列表 |
| transactionld | string | No | Android/IOS | Yes | 交易唯一标识符 |
| transactionDate | number | Yes | Android/IOS | Yes | 交易时间戳 （毫秒） |
| transactionReceipt | string | Yes | Android/IOS | No | 交易收据数据（原始字符串） |
| purchaseToken | string | No | Android/IOS | Yes | 购买token |
| quantityIOS | number | No | IOS | Yes | 购买数量 |
| originalTransactionDateIOS | number | No | IOS | No | 原始交易时间戳（用于续订） |
| originalTransactionldentifierIOS | string | No | IOS | No | 原始交易ID |
| verificationResultIOS | string | No | IOS | No | StoreKit 2验证结果 |
| appAccountToken | string | No | IOS | No | 用户账户UUID |
| jwsRepresentationIos| string | No | IOS | Yes | JWS 格式收据 |
| environmentIos | string | No | IOS | Yes | 环境：Production/Sandbox/Xcode |
| storefrontCountryCodeIos | string | No | IOS | Yes | 商店国家代码（如"USA"） |
| reasonIos | string | No | IOS | No | 交易原因 |
| offerIos | { id: string, <br>type: string, <br>paymentMode: string（不支持） } | No | IOS | Yes | 使用的优惠信息 |
| priceIos | number | No | IOS | Yes | 交易时的价格 |
| currencyIos | string | No | IOS | Yes | 交易时的货币代码价格 |
| expirationDateIos | number | No | IOS | Yes | 交订阅过期时间戳(仅订阅) |
| webOrderLineltemldIos | number | No | IOS | No | Web订单ID |
| appBundleldIos | string | No | IOS | Yes | App Bundle ID |
| productTypeIos | string | No | IOS | Yes | 产品类型 |
| subscriptionGroupldIos | string | No | IOS | Yes | 订阅组ID（仅订阅）|
| isUpgradedIos | boolean | No | IOS | No | 是否升级订阅 |
| ownershipTypeIos | string | No | IOS | No | 所有权类型（PURCHASED主动购买/FAMILY_SHARED家庭共享）|
| reasonStringRepresentationIos | string | No | IOS | No | 交易原因可读字符串 |
| transactionReasonIOS | TransactionReason \|string | No | IOS | No | 交易原因枚举（PURCHASE主动购买/RENEWAL自动续订） |
| revocationDateIos | number | No | IOS | Yes | 退款/撤销时间戳 |
| revocationReasonIos | number | No | IOS | Yes | 退款原因（0=其他，1=意外购买） |
| productlds | string[] | No | Android | No | 产品ID列表（批量购买）|
| dataAndroid | string | No | Android | No | 原始购买数据JSON 字符串 |
| signatureAndroid | string | No | Android | Yes | 是否自动续订（仅订阅） |
| purchaseStateAndroid | PurchaseStateAndroid | No | Android | No | 购买状态（0=未知，1=已购，2=待处理）|
| isAcknowledgedAndroid | boolean | No | Android | Yes | 是否已确认（消耗品/非消耗品）|
| packageNameAndroid | string | No | Android | Yes | 应用包名 |
| developerPayloadAndroid | string | No | Android | Yes | 开发者自定义字段 |
| obfuscatedAccountldAndroid | string | No | Android | No | 混淆的账户ID |
| obfuscatedProfileldAndroid | string | No | Android | No | 混淆的档案ID |
| userldAmazon | string | No | Android | No | Amazon 用户ID |
| userMarketplaceAmazon | string | No | Android | No | Amazon 市场代码 |
| userlsonAmazon | string | No | Android | No | 用户信息JSON |
| isCanceledAmazon | boolean | No | Android | Yes | 订阅是否已取消 |

###### SubscriptionPurchase
| 属性 | 类型 | 必填 | 平台 | OpenHarmony平台支持 | 描述 |
|------|------|------|------|------------------|-------|
| autoRenewingAndroid | boolean | No | Android | Yes | 是否自动续订（仅订阅） |
| originalTransactionDateIOS | number | No | IOS | No | 原始交易时间截（用于续订） |
| originalTransactionldentifierIOS | string | No | IOS | No | 原始交易ID |
| verificationResultIOS | string | No | IOS | No | StoreKit 2验证结果 |
| transactionReasonIOS | TransactionReason \| string | No | IOS | No | 交易原因枚举（PURCHASE主动购买/RENEWAL自动续订） |

#### RequestPurchase
| 属性 | 类型 | 必填 | 平台 | OpenHarmony平台支持 | 描述 |
|------|------|------|------|------------------|-------|
| sku | string | Yes | IOS | Yes | 单个商品SKU(iOS 原生只支持单商品购买) |
| andDangerouslyFinishTransactionAutomaticallyIOS | string | No | IOS | No | 是否自动完成交易 |
| appAccountToken | string | No | IOS | No | UUID格式的用户账户标识，用于将交易关联到特定用户 |
| quantity | string | No | IOS | Yes | 购买数量 |
| withOffer | string | No | IOS | Yes | 促销优惠或introductory优惠信息，用于应用内优惠码 | 

#### RequestSubscription
| 属性 | 类型 | 必填 | 平台 | OpenHarmony平台支持 | 描述 |
|------|------|------|------|------------------|-------|
| sku | string | Yes | IOS | Yes | 单个商品SKU(iOS 原生只支持单商品购买) |
| andDangerouslyFinishTransactionAutomaticallyIOS | string | No | IOS | No | 是否自动完成交易 |
| appAccountToken | string | No | IOS | No | UUID格式的用户账户标识，用于将交易关联到特定用户 |
| quantity | string | No | IOS | Yes | 购买数量 |
| withOffer | string | No | IOS | Yes | 促销优惠或introductory优惠信息，用于应用内优惠码 | 

#### PurchaseError
| 属性 | 类型 | 必填 | 平台 | OpenHarmony平台支持 | 描述 |
|------|------|------|------|------------------|-------|
| name | string | Yes | Android | Yes | 固定为'[react-native-iap]: PurchaseError' |
| message | string | Yes | Android | Yes | 错误描述信息 |
| responseCode | number | No | Android | Yes | 平台相关的响应码 |
| debugMessage | string | No | Android | Yes | 调试信息，通常为平台原生错误详情 |
| code | ErrorCode | No | Android | Yes | 标准化的错误码枚举值 |
| productId | string | No | Android | Yes | 发生错误时关联的商品ID |
| platform | 'ios'\|'android' | No | Android | No | 发生错误的平台 |

#### ErrorCode
| 属性 | 类型 | 必填 | 平台 | OpenHarmony平台支持 | 描述 |
|------|------|------|------|------------------|-------|
| E_UNKNOWN | enum | No | Android/IOS |Yes| 未知错误 |
| E_USER_CANCELLED | enum | No | Android/IOS |Yes| 用户主动取消了购买流程|
| E_USER_ERROR | enum | No | Android/IOS |No| 用户操作导致的错误|
| E_ITEM_UNAVAILABLE | enum | No | Android/IOS |Yes| 请求的商品在当前商店中不存在、已下架或不可购买|
| E_REMOTE_ERROR | enum | No | Android/IOS |No| 与支付服务端通信时发生远端错误 |
| E_NETWORK_ERROR | enum | No | Android/IOS |Yes| 网络不可用或请求超时等网络层问题|
| E_SERVICE_ERROR | enum | No | Android/IOS |No| 支付服务本身出错|
| E_RECEIPT_FAILED | enum | No | Android/IOS |No| 收据验证失败|
| E_RECEIPT_FINISHED_FAILED | enum | No | Android/IOS |No| 尝试完成（finish）交易收据时失败，可能导致交易无法结束 |
| E_NOT_PREPARED | enum | No | Android/IOS |No| IAP 尚未初始化完成，无法进行购买操作 |
| E_NOT_ENDED| enum | No | Android/IOS |No| 上一个购买流程未结束 |
| E_ALREADY_OWNED| enum | No | Android/IOS |Yes| 用户已拥有该商品 |
| E_DEVELOPER_ERROR| enum | No | Android/IOS |No|开发者配置问题 |
| E_BILLING_RESPONSE_JSON_PARSE_ERROR| enum | No | Android/IOS |No|解析商店返回的 JSON 数据失败 |
| E_DEFERRED_PAYMENT | enum | No | Android/IOS |No| 延迟支付 |
| E_INTERRUPTED| enum | No | Android/IOS |No| 购买过程中被中断 |
| E_IAP_NOT_AVAILABLE | enum | No | Android/IOS |Yes| 当前设备或系统环境不支持应用内购买 |
| E_PURCHASE_ERROR| enum | No | Android/IOS |No| 通用的购买失败错误，没有更具体的分类|
| E_SYNC_ERROR | enum | No | Android/IOS |No| 同步购买记录或交易状态时出错 |
| E_TRANSACTION_VALIDATION_FAILED| enum | No | Android/IOS |No| 交易验证失败 |
| E_ACTIVITY_UNAVAILABLE| enum | No | Android/IOS |No|（Android）启动购买所需的 Activity 不可用（如上下文无效） |
| E_ALREADY_PREPARED| enum | No | Android/IOS |No| IAP 已经处于准备就绪状态，重复准备操作导致的冲突 |
| E_PENDING| enum | No | Android/IOS |No| 购买请求处于待处理状态（例如等待用户输入密码或二次确认）|
| E_CONNECTION_CLOSED| enum | No | Android/IOS |No| 与商店服务的连接意外关闭 |

## 遗留问题

部分功能接口、参数、返回值、错误码，由于鸿蒙侧没有对应的接口和属性字段，不支持 [issue # 2](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-iap/issues/2)

## 其他

无

## 目录结构
````
/react-native-iap  # 项目根目录
├── harmony              # 鸿蒙适配代码
│    └─ react_native_iap.har          # har包
│    └─ react_native_iap                  # 鸿蒙适配核心代码
│          └─ Index.ets    # 鸿蒙适配代码入口    
│          └─ src/main/ets  
│              └─ IapPackage  # IAP包封装   
├── src                  # RN代码
│    └─ index.ts  # 入口文件 
│    └─ iap.ts  # 核心IAP功能实现
│    └─ types/  # 类型定义
│    └─ hooks/  # React Hooks
│    └─ modules/  # 平台特定模块
│    └─ utils/  # 工具函数
├── README.md           # 英文安装使用方法    
├── README_zh.md   # 中文安装使用方法                    
````

## 贡献代码

使用过程中发现任何问题都可以提交 [Issue](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-iap/issues)，当然，也非常欢迎提交 [PR](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-iap/pulls)。

## 开源协议

本项目基于 [MIT License](https://github.com/hyochan/react-native-iap/blob/main/LICENSE.md) ，请自由地享受和参与开源。
