# <center>react-native-iap</center>

This project is based on [react-native-iap](https://github.com/hyochan/react-native-iap) develop.

| Name | Version | Release Information | Supported RN Version | Supported Autolink | Compile API Version | Community Baseline Version | npm Address     |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-iap |  ~ 13.0.5    | [Gitcode Releases](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-iap/releases) | 0.72.* \/ 0.77.* | No | API12+ | 13.0.4 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-iap) |

## Introduction

React Native IAP is a high-performance in app purchasing library that complies with the Open IAP specification. Developers can easily implement in app purchasing functions through this library, including the purchase and management of consumable goods, non consumable goods, and subscription services.

## Installation and Usage

Go to the project directory and execute the following instruction:

**npm**

```bash
npm install @react-native-ohos/react-native-iap
```

**yarn**

```bash
yarn add @react-native-ohos/react-native-iap
```


## Link

|                                      | Supported Autolink	 | Supported RN Version |
|--------------------------------------|-----------------|------------|
| ~ 13.0.5 (RN 0.77)                   |  No              |  0.77     |
| ~ 13.0.5 (RN 0.72)                   |  No             |  0.72     |

Projects using AutoLink need to be configured according to this document, AutoLink framework guide:https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

If the version you are using supports Autolink and the project has integrated Autolink, you can skip the ManualLink configuration.

<details>
  <summary>ManualLink: This step provides guidance for manually configuring native dependencies. </summary>

Open the `harmony` directory of the HarmonyOS project in DevEco Studio.

### 1. Overrides RN SDK

To ensure the project relies on the same version of the RN SDK, you need to add an `overrides` field in the project's root `oh-package.json5` file, specifying the RN SDK version to be used. The replacement version can be a specific version number, a semver range, or a locally available HAR package or source directory.

For more information about the purpose of this field, please refer to the [official documentation](https://developer.huawei.com/consumer/en/doc/harmonyos-guides-V5/ide-oh-package-json5-V5#en-us_topic_0000001792256137_overrides).

```json
{
  "overrides": {
    "@rnoh/react-native-openharmony": "^0.72.38" // ohpm version
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony.har" // a locally available HAR package
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony" // source code directory
  }
}
```

### 2. Introducing Native Code

Currently, two methods are available:

- Use the HAR file.
- Directly link to the source code.

Method 1 (recommended): Use the HAR file.

> [!TIP] The HAR file is stored in the `harmony` directory in the installation path of the third-party library.

Open `entry/oh-package.json5` file and add the following dependencies:

```json
"dependencies": {
    "@react-native-ohos/react-native-iap": "file:../../node_modules/@react-native-ohos/react-native-iap/harmony/react_native_iap.har"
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

### 3. Configuring CMakeLists and Introducing RNIapPackage

Open `entry/src/main/cpp/CMakeLists.txt` and add the following code:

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
Open `entry/src/main/cpp/PackageProvider.cpp` and add the following code:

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

### 4. Introduce IapPackage on the ArkTs side
Open the entry/src/main/ets/RNPackagesFactory.ts file and add the following code:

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

###  Running

Click the `sync` button in the upper right corner.

Alternatively, run the following instruction on the terminal:

```bash
cd entry
ohpm install
```

Then build and run the code.



## Constraints

### Compatibility

To use this repository, you need to use the correct React-Native and RNOH versions. In addition, you need to use DevEco Studio and the ROM on your phone.

Verified in the following versions.

1. RNOH: 0.72.90; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
2. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

### Permission Requirements

- In app purchases require network access

    Include applicable permissions in the `entry/src/main/module.json5` file within the entry directory.

```json
requestPermissions: [
  {
    "name": "ohos.permission.INTERNET",
  },
],
```

- If the JSON file used has dependent image resources or uses the imageAssetsFolder property, the resource files need to be placed in the corresponding path under the HarmonyOS project rawfile directory.

rawfile path: `entry/src/main/resources/rawfile`

## Usage example
The following code shows the basic use scenario of the repository:

> [!WARNING] The name of the imported repository remains unchanged.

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
    // Initialize connection
    initConnection().then(() => {
      // Get product list
      getProducts({ skus: ['com.example.product1'] })
        .then(setProducts)
        .catch(console.error);

      // Get subscription list
      getSubscriptions({ skus: ['com.example.subscription1'] })
        .then(setSubscriptions)
        .catch(console.error);
    });

    // Monitor purchase updates
    const purchaseUpdateSubscription = purchaseUpdatedListener(async (purchase) => {
      console.log('Purchase updated:', purchase);
      Alert.alert('Purchase successful', `Product ID: ${purchase.productId}`);

      // complete the transaction
      await finishTransaction({ purchase });
    });

    // Monitoring purchase errors
    const purchaseErrorSubscription = purchaseErrorListener((error) => {
      console.error('Purchase error:', error);
      Alert.alert('Purchase failed', error.message);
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
      <Text>Product List</Text>
      {products.map((product) => (
        <View key={product.productId} style={{ marginVertical: 10 }}>
          <Text>{product.title}</Text>
          <Text>{product.localizedPrice}</Text>
          <Button
            title="buy"
            onPress={() => handleBuyProduct(product.productId)}
          />
        </View>
      ))}

      <Text>Subscription list</Text>
      {subscriptions.map((subscription) => (
        <View key={subscription.productId} style={{ marginVertical: 10 }}>
          <Text>{subscription.title}</Text>
          <Text>{subscription.localizedPrice}</Text>
          <Button
            title="subscribe"
            onPress={() => handleBuySubscription(subscription.productId)}
          />
        </View>
      ))}
    </View>
  );
};

export default App;
```

## Instructions for Use

### Preparation before use
Before accessing the react native app feature, please follow [Development Preparation](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/iap-preparations) Configure product and application information, test functionality, and conduct [sandbox testing](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/iap-sandbox) Configure sandbox testing environment.

### Initialize connection
```javascript
import { initConnection, endConnection } from 'react-native-iap';

// Initialize connection
await initConnection();

// Disconnect
await endConnection();

```

### Get product list
```javascript
import { getProducts, getSubscriptions } from 'react-native-iap';

// Obtain consumable and non consumable products
const products = await getProducts({
  skus: ['Product1', 'Product2'] // Product ID List
});

// Get subscription products
const subscriptions = await getSubscriptions({
  skus: ['Product1', 'Product2'] // Product ID List
});
```

### Initiate purchase
```javascript
import { requestPurchase, requestSubscription } from 'react-native-iap';

// purchase products
await requestPurchase({
  sku: 'Product1',
});

// Purchase a subscription
await requestSubscription({
  sku: 'Product1',
});
```

### complete the transaction
```javascript
import { finishTransaction } from 'react-native-iap';

// complete the transaction
await finishTransaction({
  purchase: purchase,
  isConsumable: true, // If it is a consumable product, set it to true
});
```

### Monitor purchase events
```javascript
import {
  purchaseUpdatedListener,
  purchaseErrorListener,
  finishTransaction
} from 'react-native-iap';

useEffect(() => {
  // Monitor successful purchase
  const purchaseUpdate = purchaseUpdatedListener(async (purchase) => {
    console.log('Purchase successful:', purchase);
  });

  // Monitoring purchase errors
  const purchaseError = purchaseErrorListener((error) => {
    console.error('Purchase failed:', error);
  });

  return () => {
    purchaseUpdate.remove();
    purchaseError.remove();
  };
}, []);
```

### Using advanced components withIAPContext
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
      <Text>Product List</Text>
      {products.map((product) => (
        <View key={product.productId} style={{ marginVertical: 10 }}>
          <Text>{product.title}</Text>
          <Text>{product.localizedPrice}</Text>
          <Button
            title="buy"
            onPress={() => handleBuyProduct(product.productId)}
          />
        </View>
      ))}
    </View>
  );
};

// Wrap components with withIAPContext
const App = withIAPContext(PurchaseScreen);

export default App;
```


## Interface Description

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

### Core function

| Name | Params | Return | Required | Platform | HarmonyOS Support | Description |
|------|---------|-------|------|------|------------------|-------|
| initConnection | / | Promise\<boolean\> | No | Android/IOS | Yes | Initialize the connection with IAP service. |
| endConnection | / | Promise\<boolean\> | No | Android/IOS | Yes | Disconnect from IAP service. |
| setup | STOREKIT_OPTIONS | / | No | IOS | No | Choose different versions of StoreKit. |
| flushFailedPurchasesCachedAsPendingAndroid | / | Promise\<boolean\> | No | IOS | No | Refresh failed purchase cache. |
| getSubscriptions | skus: Array\<string\> | Promise\<Subscription[]\> | Yes | Android/IOS | Yes | Get product list (automatic renewal subscription and non renewal subscription products, corresponding to HarmonyOS automatic renewal subscription products). |
| getProducts | skus: Array\<string\> | Promise\<Product[]\> | Yes | Android/IOS | Yes | Get product list (consumable and non consumable products, corresponding to Hongmeng's consumable products). |
| getAvailablePurchases | { alsoPublishToEventListener:boolean,<br> automaticallyFinishRestoredTransactions:boolean,<br> onlyIncludeActiveItems:boolean} | Promise\<Purchase[]\> | No | Android/IOS | Yes | Retrieve products that the user has purchased but not consumed. |
| getPurchaseHistory | { alsoPublishToEventListener: boolean, <br> automaticallyFinishRestoredTransactions: boolean, <br> onlyIncludeActiveItems: boolean } | Promise\<Purchase[]\> | No | Android/IOS | Yes | Retrieve user purchase history. |
| getStorefront | / | Promise\<ProductPurchase\> | No | Android/IOS | No | Obtain the regions of App Store and Google Play devices. |
| getAppTransaction | / |{ appTransactionID:string,<br> originalAppVersion:string(Harmony not support),<br> originalPurchaseDate:number(Harmony not support),<br> deviceVerificationNonce:string(Harmony not support),<br>appVersion:string, <br>signedDate:number,<br>environment:string } | No | IOS | Yes | Obtain application transaction information. |
| requestPurchase | request:RequestPurchase | Promise\<ProductPurchase\> | Yes | Android/IOS | Yes | Purchase goods (consumable and non consumable, HarmonyOS corresponds to consumable). |
| requestSubscription | request:RequestSubscription | Promise\<SubscriptionPurchase\> | Yes | Android/IOS | Yes | Purchase products (automatic renewal subscription and non renewal subscription products, with HarmonyOS corresponding to automatic renewal subscription). |
| finishTransaction | { purchase:Purchase,<br> isConsumable:boolean,<br> developerPayloadAndroid:string（Harmony not support）} | Promise\<PurchaseResult \| boolean\> | Yes | Android/IOS | Yes | Confirm the completion of the order. |
| deepLinkToSubscriptions | { sku: string, isAmazonDevice: boolean } | Promise\<void\> | No | Android/IOS | Yes | Display the subscription management page. |
| purchaseUpdatedListener | listener: (event: Purchase) => void,<br> errorCallback: (error: unknown) => void | / | No | Android/IOS | Yes | Monitor purchase updates. |
| purchaseErrorListener | listener: (error: PurchaseError) => void | / | No | Android/IOS | Yes | Monitor errors that occur during the purchasing process. |
| promotedProductListener | listener: () => void | / | No | IOS | No | Monitor and promote product events. |
| transactionListener | listener: (event: TransactionEvent) => void | / | No | IOS | No | Monitor transaction update events. |
| useIAP | options:{ onPurchaseSuccess: (purchase: Purchase) => void,<br> onPurchaseError: (error: PurchaseError) => void, <br>onSyncError: (error: Error) => void,<br>shouldAutoSyncPurchases: boolean } | IAP_STATUS | IOS | Android/IOS | Yes | Custom Hooks for integrating in app purchase (IAP) functionality in React Native applications. |
| withIAPContext | Component: React.ComponentType<T> | / | Yes | Android/IOS | Yes | Global IAP contextual environment |

#### IAP_STATUS

| Name | Type | Required | Platform | HarmonyOS Support | Description |
| ------ | ------ | ------ | ------ | ------------------ | ------- |
| connected | boolean | No | Android/IOS | Yes | IAP service connection status, has it been successfully initialized |
| products | Product[] | No | Android/IOS | Yes | Inapp Product List |
| promotedProductsIOS | Product[] | No | IOS | No | List of products recommended by the App Store on IOS (IOS only)|
| subscriptions | Subscription[] | No | Android/IOS | Yes | List of subs products |
| purchaseHistory | Purchase[] | No | Android/IOS | Yes | User's purchase history (all transactions) |
| availablePurchases | Purchase[] | No | Android/IOS | Yes | Currently purchased but not consumed items |
| currentPurchase | Purchase \| undefined | No | Android/IOS | Yes | Current ongoing purchase transaction information |
| currentPurchaseError | PurchaseError \| undefined | No | Android/IOS | Yes | Current purchase error message |
| initConnectionError | Error \| undefined | No | Android/IOS | Yes | Error initializing IAP connection |
| clearCurrentPurchase |  () => void | No | Android/IOS | Yes | Clear the current ongoing purchase information |
| clearCurrentPurchaseError | () => void | No | Android/IOS | Yes | Clear the error message of the current purchase |
| finishTransaction | ({purchase, isConsumable, developerPayloadAndroid}) => Promise\<string \| PurchaseResult \| boolean \| void\> | No | Android/IOS | Yes | complete the transaction |
| getAvailablePurchases | () => Promise\<void\> | No | Android/IOS | Yes | Retrieve all purchased but not consumed items and update the status of available purchases |
| getPurchaseHistory | () => Promise\<void\> | No | Android/IOS | Yes | Retrieve purchase history and update purchaseHistory status |
| getProducts | ({skus: string[]}) => Promise\<void\> | No | Android/IOS | Yes | Retrieve inapp products from SKU list and merge them into products status |
| getSubscriptions | ({skus: string[]}) => Promise\<void\> | No | Android/IOS | Yes | Search for sub products based on SKU list and merge them into the subscription status |
| requestPurchase | RequestPurchase | No | Android/IOS | Yes | Initiate an inapp product purchase request |
| requestSubscription | RequestSubscription | No | Android/IOS | Yes | Initiate a sub product purchase request |
| restorePurchases | () => Promise\<void\> | No | Android/IOS | Yes | Restore all valid user purchases |
| validateReceipt | (sku: string, androidOptions?: {...}) => Promise<any\> | No | IOS | No | Verify purchase receipt |

#### Product
| Name | Type | Required | Platform | HarmonyOS Support | Description |
|------|------|------|------|------------------|-------|
| name | string | No | Android | Yes | Product name |
| type | 'inapp' \| 'iap' | Yes | Android/IOS | Yes | Product Type |
| productId | string | Yes | Android/IOS | Yes | Product Unique Identifier |
| id | string | No | Android/IOS | No | Alias of productId |
| productIds | string[] | No | Android/IOS | No | Product ID array |
| title | string | Yes | Android/IOS | No | Product Title |
| description | string | Yes | Android/IOS | Yes | Product description |
| price | string | Yes | Android/IOS | Yes | Product price (in string form, such as "1.99") |
| currency | string | Yes | Android/IOS | Yes | Currency code (such as "USD") |
| localizedPrice | string | Yes | Android/IOS | Yes | Localized price string (such as "$1.99") |
| displayPrice | string | No | Android/IOS | No | Alias for localizedPrice (compatible with expo iap) |
| originalPrice | string | No | Android/IOS | Yes | Original price (used during promotion)|
| countryCode | string | No | Android/IOS | No | Country code (such as "US")|
| oneTimePurchaseOfferDetails | object | Yes | Android | Yes | Single purchase details object (only for non subscription products) |
| displayName | string | No | IOS | Yes | Product name |
| isFamilyShareable | boolean | Yes | IOS | No | Does it support family sharing |
| JsonRepresentation | string | No | IOS | Yes | The raw JSON data of the product |
| subscription | any | Yes | IOS | Yes | Subscription information object (only exists when the product is an automatic renewal subscription, type is SubscriptInfo)|

#### oneTimePurchaseOfferDetails
| Name | Type | Required | Platform | HarmonyOS Support | Description |
|------|------|------|------|------------------|-------|
| priceCurrencyCode | string | No | Android | Yes | Price Currency Code |
| formattedPrice | string | No | Android | Yes | The formatted price |SubscriptionIOS
| priceAmountMicros | objestringct | No | Android | Yes | Price micro units |

#### SubscriptionIOS
| Name | Type | Required | Platform | HarmonyOS Support | Description |
|------|------|------|------|------------------|-------|
| platform | SubscriptionPlatform.ios | Yes | IOS | Yes | Platform type, fixed value 'ios' (The fixed value of the HarmonyOS system is Harmony) |
| type | string | No | IOS | Yes | Product type identification, fixed value 'subs' |
| discounts | Discount[] | No | IOS | Yes | Promotion and Discount List |
| introductoryPrice | string | No | IOS | Yes | Discounted price string |
| introductoryPriceAsAmountIOS | string | No | IOS | Yes | Discounted price (including currency symbol) |
| introductoryPricePaymentModeIOS | 'FREETRIAL'\|'PAYASYOUGO'\|'PAYUPFRONT'\|'' | No | IOS | Yes | Discounted payment mode |
| introductoryPriceNumberOfPeriodsIOS | string | No | IOS | Yes | Number of discount cycles |
| introductoryPriceSubscriptionPeriodIOS | 'DAY'\|WEEK'\|'MONTH'\|'YEAR'\|" | No | IOS | Yes | Discount Period Unit |
| subscriptionPeriodNumberIOS | string | No | IOS | Yes | Normal subscription cycle length value |
| subscriptionPeriodUnitIOS | 'DAY'\|WEEK'\|'MONTH'\|'YEAR'\|"  | No | IOS | Yes | Normal subscription cycle unit |

#### Discount
| Name | Type | Required | Platform | HarmonyOS Support | Description |
|------|------|------|------|------------------|-------|
| identifier | string | Yes | IOS | Yes | Discount identifier |
| type | string | Yes | IOS | Yes | Discount Type |
| numberOfPeriods | string | Yes | IOS | Yes | Number of discount cycles |
| price | string | Yes | IOS | Yes | Price numerical string |
| localizedPrice | string | Yes | IOS | Yes | Localized pricing |
| paymentMode | "\|'FREETRIAL'\|'PAYASYOUGO'\|'PAYUPFRONT' | Yes | IOS | Yes | Payment mode |
| subscriptionPeriod | string | Yes | IOS | Yes | subscription cycle |

#### Purchase
###### ProductPurchase
| Name | Type | Required | Platform | HarmonyOS Support | Description |
|------|------|------|------|------------------|-------|
| productId | string | Yes | Android/IOS | Yes | Product Unique Identifier |
| id | string | No | Android/IOS | No | Alias of productId |
| ids | string[] | No | Android/IOS | No | List of IDs for purchasing multiple products |
| transactionld | string | No | Android/IOS | Yes | Unique identifier for transactions |
| transactionDate | number | Yes | Android/IOS | Yes | Transaction timestamp (in milliseconds) |
| transactionReceipt | string | Yes | Android/IOS | Yes | Transaction receipt data (original string) |
| purchaseToken | string | No | Android/IOS | Yes | Purchase Token |
| quantityIOS | number | No | IOS | Yes | Purchase Quantity |
| originalTransactionDateIOS | number | No | IOS | No | Original transaction timestamp (for renewal) |
| originalTransactionldentifierIOS | string | No | IOS | No | Original Transaction ID |
| verificationResultIOS | string | No | IOS | No | StoreKit 2 Verification Results |
| appAccountToken | string | No | IOS | No | User Account UUID |
| jwsRepresentationIos| string | No | IOS | Yes | JWS format receipt |
| environmentIos | string | No | IOS | Yes | Environment: Production/Sandbox/XCode |
| storefrontCountryCodeIos | string | No | IOS | Yes | Store country code (such as "USA") |
| reasonIos | string | No | IOS | No | Reason for transaction |
| offerIos | { id: string, <br>type: string, <br>paymentMode: string（not supported） } | No | IOS | Yes | Discount information used |
| priceIos | number | No | IOS | Yes | Price at the time of transaction |
| currencyIos | string | No | IOS | Yes | Currency code price at the time of transaction |
| expirationDateIos | number | No | IOS | Yes | Submit subscription expiration timestamp (subscription only) |
| webOrderLineltemldIos | number | No | IOS | No | Web Order ID |
| appBundleldIos | string | No | IOS | Yes | App Bundle ID |
| productTypeIos | string | No | IOS | Yes | Product Type |
| subscriptionGroupldIos | string | No | IOS | Yes | Subscription group ID (subscription only)|
| isUpgradedIos | boolean | No | IOS | No | Do you want to upgrade your subscription |
| ownershipTypeIos | string | No | IOS | No | Ownership Type (PURCHASED Active Purchase/FAMILY_SHARED Home Sharing)|
| reasonStringRepresentationIos | string | No | IOS | No | Transaction reason readable string |
| transactionReasonIOS | TransactionReason \|string | No | IOS | No | Reason enumeration for transactions (PURCHASE active purchase/ENEWAL automatic renewal) |
| revocationDateIos | number | No | IOS | Yes | Refund/revocation timestamp |
| revocationReasonIos | number | No | IOS | Yes | Reason for refund (0=Other, 1=Unexpected purchase) |
| productIds | string[] | No | Android | No | Product ID List (Bulk Purchase)|
| dataAndroid | string | No | Android | No | Original purchase data JSON string |
| signatureAndroid | string | No | Android | Yes | Whether to automatically renew (subscription only) |
| purchaseStateAndroid | PurchaseStateAndroid | No | Android | No | Purchase status (0=unknown, 1=purchased, 2=pending)|
| isAcknowledgedAndroid | boolean | No | Android | Yes | Has it been confirmed (consumables/non consumables)|
| packageNameAndroid | string | No | Android | Yes | Application package name |
| developerPayloadAndroid | string | No | Android | Yes | Developer defined fields |
| obfuscatedAccountldAndroid | string | No | Android | No | Confused account ID |
| obfuscatedProfileldAndroid | string | No | Android | No | Confused file ID |
| userldAmazon | string | No | Android | No | Amazon User ID |
| userMarketplaceAmazon | string | No | Android | No | Amazon Marketplace Code |
| userlsonAmazon | string | No | Android | No | User Information JSON |
| isCanceledAmazon | boolean | No | Android | Yes | Has the subscription been cancelled |

###### SubscriptionPurchase
| Name | Type | Required | Platform | HarmonyOS Support | Description |
|------|------|------|------|------------------|-------|
| autoRenewingAndroid | boolean | No | Android | Yes | Whether to automatically renew (subscription only) |
| originalTransactionDateIOS | number | No | IOS | No | Original transaction deadline (for renewal) |
| originalTransactionldentifierIOS | string | No | IOS | No | Original Transaction ID |
| verificationResultIOS | string | No | IOS | No | StoreKit 2 Verification Results |
| transactionReasonIOS | TransactionReason \| string | No | IOS | No | Reason enumeration for transactions (PURCHASE active purchase/ENEWAL automatic renewal) |

#### RequestPurchase
| Name | Type | Required | Platform | HarmonyOS Support | Description |
|------|------|------|------|------------------|-------|
| sku | string | Yes | IOS | Yes | Single SKU (iOS native only supports single item purchase) |
| andDangerouslyFinishTransactionAutomaticallyIOS | string | No | IOS | No | Is the transaction automatically completed |
| appAccountToken | string | No | IOS | Yes | User account identifier in UUID format, used to associate transactions with specific users |
| quantity | string | No | IOS | Yes | Purchase Quantity |
| withOffer | string | No | IOS | Yes | Promotional or introductory discount information for in app discount codes | 

#### RequestSubscription
| Name | Type | Required | Platform | HarmonyOS Support | Description |
|------|------|------|------|------------------|-------|
| sku | string | Yes | IOS | Yes | Single SKU (iOS native only supports single item purchase) |
| andDangerouslyFinishTransactionAutomaticallyIOS | string | No | IOS | No | Is the transaction automatically completed |
| appAccountToken | string | No | IOS | Yes | User account identifier in UUID format, used to associate transactions with specific users |
| quantity | string | No | IOS | Yes | Purchase Quantity |
| withOffer | string | No | IOS | Yes | Promotional or introductory discount information for in app discount codes | 

#### PurchaseError
| Name | Type | Required | Platform | HarmonyOS Support | Description |
|------|------|------|------|------------------|-------|
| name | string | Yes | Android | Yes | Fixed as '[react-native-iap]: PurchaseError' |
| message | string | Yes | Android | Yes | Error description information |
| responseCode | number | No | Android | Yes | Platform related response codes |
| debugMessage | string | No | Android | Yes | Debugging information, usually platform native error details |
| code | ErrorCode | No | Android | Yes | Standardized error code enumeration values |
| productId | string | No | Android | Yes | The associated product ID when an error occurs |
| platform | 'ios'\|'android' | No | Android | Yes | The platform where the error occurred (The fixed value of the HarmonyOS system is Harmony)|

#### ErrorCode
| Name | Type | Required | Platform | HarmonyOS Support | Description |
|------|------|------|------|------------------|-------|
| E_UNKNOWN | enum | No | Android/IOS |Yes| Unknown error |
| E_USER_CANCELLED | enum | No | Android/IOS |Yes| The user voluntarily cancelled the purchase process|
| E_USER_ERROR | enum | No | Android/IOS |No| Errors caused by user actions|
| E_ITEM_UNAVAILABLE | enum | No | Android/IOS |Yes| The requested item does not exist in the current store, has been taken down, or is not available for purchase|
| E_REMOTE_ERROR | enum | No | Android/IOS |No| Remote error occurred while communicating with the payment server |
| E_NETWORK_ERROR | enum | No | Android/IOS |Yes| Network layer issues such as network unavailability or request timeout |
| E_SERVICE_ERROR | enum | No | Android/IOS |No| The payment service itself has an error|
| E_RECEIPT_FAILED | enum | No | Android/IOS |No| Receipt verification failed |
| E_RECEIPT_FINISHED_FAILED | enum | No | Android/IOS |No| Attempt to complete transaction receipt failed, which may result in the transaction not being able to end |
| E_NOT_PREPARED | enum | No | Android/IOS |No| IAP has not been initialized yet, unable to perform purchase operation |
| E_NOT_ENDED| enum | No | Android/IOS |No| The previous purchase process has not ended yet |
| E_ALREADY_OWNED| enum | No | Android/IOS |Yes| The user already owns the product |
| E_DEVELOPER_ERROR| enum | No | Android/IOS |No| Developer configuration issues |
| E_BILLING_RESPONSE_JSON_PARSE_ERROR| enum | No | Android/IOS |No| Failed to parse the JSON data returned by the store |
| E_DEFERRED_PAYMENT | enum | No | Android/IOS |No| deferred payment |
| E_INTERRUPTED| enum | No | Android/IOS |No| Interrupted during the purchasing process |
| E_IAP_NOT_AVAILABLE | enum | No | Android/IOS |Yes| The current device or system environment does not support in app purchases |
| E_PURCHASE_ERROR| enum | No | Android/IOS |No| Universal purchase failure error, without more specific classification |
| E_SYNC_ERROR | enum | No | Android/IOS |No| Error synchronizing purchase records or transaction status |
| E_TRANSACTION_VALIDATION_FAILED| enum | No | Android/IOS |No| Transaction verification failed |
| E_ACTIVITY_UNAVAILABLE| enum | No | Android/IOS |No|The activity required to initiate the purchase on Android is not available (if the context is invalid) |
| E_ALREADY_PREPARED| enum | No | Android/IOS |No| IAP is already in a ready state, conflicts caused by repeated preparation operations |
| E_PENDING| enum | No | Android/IOS |No| The purchase request is in a pending state (such as waiting for the user to enter a password or confirm again)|
| E_CONNECTION_CLOSED| enum | No | Android/IOS |No| The connection to the store service unexpectedly closed |

## Known Issues

Due to the lack of corresponding interfaces and attribute fields on the HarmonyOS side, some functional interfaces, parameters, return values, and error codes are not supported [issue # 2](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-iap/issues/2)

## Other

## Directory Structure
```
/react-native-iap  # project root directory
├── harmony              # HarmonyOS adaptation code
│    └─ react_native_iap.har          # har
│    └─ react_native_iap                  # HarmonyOS Adaptation Core Code
│          └─ Index.ets    # Hongmeng Adaptation Code Entrance    
│          └─ src/main/ets  
│              └─ IapPackage  # IAP package encapsulation   
│              └─ IapModule  # IAP native implementation
├── src                  # RN code
│    └─ index.ts  # entry file 
│    └─ iap.ts  # Implementation of Core IAP Function
│    └─ eventEmitter.ts  # Implementation of event monitoring functionality 
│    └─ purchaseError.ts  # IAP Error Codes
│    └─ NativeIap.ts # TurboModule file
│    └─ types/  # type definition
│    └─ hooks/  # React Hooks
│    └─ modules/  # Platform specific modules
│    └─ utils/  # utility function
│    └─ internal/ # Platform selection logic
├── README.md   # README Document                  
```

## Contribution code

Any issues found during use can be submitted as an [Issue](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-iap/issues), and of course, [PR](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-iap/pulls) submissions are also welcome.


## License

This project is licensed under [MIT License](https://github.com/hyochan/react-native-iap/blob/main/LICENSE.md) ，Please enjoy and participate freely in open source。