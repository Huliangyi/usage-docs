<!-- {% raw %} -->
> 模板版本：v0.2.2

<p align="center">
  <h1 align="center"> <code>react-native-splash-screen</code> </h1>
</p>
<p align="center">
    <a href="https://github.com/crazycodeboy/react-native-splash-screen">
        <img src="https://img.shields.io/badge/platforms-android%20|%20ios%20|%20harmony%20-lightgrey.svg" alt="Supported platforms" />
    </a>
    <a href="https://github.com/react-native-oh-library/react-native-splash-screen/blob/master/LICENSE">
        <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License" />
    </a>
</p>

> [!TIP] [Github 地址](https://github.com/react-native-oh-library/react-native-splash-screen)

## 安装与使用

请到三方库的 Releases 发布地址查看配套的版本信息：[@react-native-oh-tpl/react-native-splash-screen Releases](https://github.com/react-native-oh-library/react-native-splash-screen/releases)，并下载适用版本的 tgz 包。


进入到工程目录并输入以下命令：

> [!TIP] # 处替换为 tgz 包的路径

<!-- tabs:start -->

#### **npm**

```bash
npm install @react-native-oh-tpl/react-native-splash-screen@file:#
```

#### **yarn**

```bash
yarn add @react-native-oh-tpl/react-native-splash-screen@file:#
```

<!-- tabs:end -->

下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名不变。


```tsx

1. 新建启动页SplashScreenPage.ets，代码如下：
import { SplashScreen } from '@react-native-oh-tpl/react-native-splash-screen/src/main/ets/SplashScreenView'
@Component
export struct SplashScreenPage {
  build() {
    Row() {
      SplashScreenView();
    }
  }
}

2. main_pages.json 内添加 `SplashScreenPage`，代码如下：
{
  "src": [
    "pages/SplashScreenPage"
  ]
}

3. 修改EntryAbility.ets，添加如下代码：
import { SplashScreen } from '@react-native-oh-tpl/react-native-splash-screen/src/main/ets/SplashScreen'
onWindowStageCreate(windowStage: window.WindowStage): void {
  let startWindowIcon = $r('app.media.splashIcon'); // 启动页图片
  let startWindowBackground = "#FFFFFF"; // 启动页背景色
  let startPageUrl = 'pages/SplashScreenPage'; // 启动页
  SplashScreen.show(this.context, windowStage, startWindowIcon, startWindowBackground, startPageUrl).then(() => {
    super.onWindowStageCreate(windowStage);
  })
}

4. 在适当的时候关闭启动屏幕（如：启动初始化完成后）:
import SplashScreen from '@react-native-oh-tpl/react-native-splash-screen/src/RNSplashScreenModule';
export default class WelcomePage extends Component {
    componentDidMount() {
        SplashScreen.hide(); // 关闭启动屏幕
    }
}
```


## Link

目前鸿蒙暂不支持 AutoLink，所以 Link 步骤需要手动配置。

首先需要使用 DevEco Studio 打开项目里的鸿蒙工程 `harmony`

### 在工程根目录的 `oh-package.json` 添加 overrides 字段

```json
{
  ...
  "overrides": {
    "@rnoh/react-native-openharmony" : "./react_native_openharmony"
  }
}
```

### 引入原生端代码

目前有两种方法：

1. 通过 har 包引入（在 IDE 完善相关功能后该方法会被遗弃，目前首选此方法）；
2. 直接链接源码。

方法一：通过 har 包引入（推荐）

> [!TIP] har 包位于三方库安装路径的 `harmony` 文件夹下。

打开 `entry/oh-package.json5`，添加以下依赖

```json
"dependencies": {
    "@rnoh/react-native-openharmony": "file:../react_native_openharmony",
    "@react-native-oh-tpl/react-native-splash-screen": "file:../../node_modules/@react-native-oh-tpl/react-native-splash-screen/harmony/splash-screen.har"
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

### 在 ArkTs 侧引入 SplashScreenPackage

打开 `entry/src/main/ets/RNPackagesFactory.ts`，添加：

```diff
...
+ import {SplashScreenPackage} from '@react-native-oh-tpl/react-native-splash-screen/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
    new SamplePackage(ctx),
+   new SplashScreenPackage(ctx)
  ];
}
```

### 运行

点击右上角的 `sync` 按钮

或者在终端执行：

```bash
cd entry
ohpm install
```

然后编译、运行即可。


## 约束与限制

### 兼容性

要使用此库，需要使用正确的 React-Native 和 RNOH 版本。另外，还需要使用配套的 DevEco Studio 和 手机 ROM。

请到三方库相应的 Releases 发布地址查看 Release 配套的版本信息：[Releases](https://github.com/react-native-oh-library/react-native-splash-screen/releases)

本文档内容基于以下版本验证通过：

1. RNOH: 0.72.20; SDK：HarmonyOS NEXT Developer Preview2; IDE：DevEco Studio 5.0.3.200; ROM：3.0.0.18;


## 方法

> [!tip] "Platform"列表示该属性在原三方库上支持的平台。

> [!tip] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。


Name | Description | Type | Required | HarmonyOS   Support
-- | -- | -- | -- | --
show() | 打开启动屏幕(原生方法) | Function | Yes | Yes |  
hide() | 关闭启动屏幕 | Function | Yes | Yes |  


## 属性

> [!tip] "Platform"列表示该属性在原三方库上支持的平台。

> [!tip] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

**show()** 方法的参数

| Name                                                      | Description                                                                                                         | Type     | Required | Platform | HarmonyOS Support |
| --------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- | -------- | -------- | -------- | ----------------- |
| abilityContext | 应用上下文 | UIAbilityContext | Yes | HarmonyOS | Yes |
| windowStage | 窗口管理器 | window.WindowStage | Yes | HarmonyOS | Yes |
| iconResource | 启动页图片 | Resource | Yes | HarmonyOS | Yes |
| backgroundColor | 启动页背景色 | string | Yes | HarmonyOS | Yes |
| pageUrl | 首页路由 | bool | Yes | HarmonyOS | Yes |


## 遗留问题


## 其他

## 开源协议

本项目基于 [MIT License](https://github.com/react-native-oh-library/react-native-splash-screen/blob/master/LICENSE) ，请自由地享受和参与开源。
<!-- {% endraw %} -->