> 模板版本：v0.2.1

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


## 安装说明

### 第一步(下载):
在项目根目录打开终端运行：

 `npm i @react-native-oh-tpl/react-native-splash-screen --save`

### 第二步 (安装):
终端运行：

`react-native link @react-native-oh-tpl/react-native-splash-screen` 或 `rnpm link @react-native-oh-tpl/react-native-splash-screen`

### 第三步(配置):

1. 新建启动页SplashScreenPage.ets，代码如下：

```js
import { SplashScreen } from '@react-native-oh-tpl/react-native-splash-screen/src/main/ets/SplashScreenView'

@Component
export struct SplashScreenPage {
  build() {
    Row() {
      SplashScreenView();
    }
  }
}
```

2. main_pages.json 内添加 `SplashScreenPage`，代码如下：
```js
{
  "src": [
    "pages/SplashScreenPage"
  ]
}
```

3. 修改EntryAbility.ets，添加如下代码：
```js
import { SplashScreen } from '@react-native-oh-tpl/react-native-splash-screen/src/main/ets/SplashScreen'

onWindowStageCreate(windowStage: window.WindowStage): void {
  let startWindowIcon = $r('app.media.splashIcon'); // 启动页图片
  let startWindowBackground = "#FFFFFF"; // 启动页背景色
  let startPageUrl = 'pages/SplashScreenPage'; // 启动页
  SplashScreen.show(this.context, windowStage, startWindowIcon, startWindowBackground, startPageUrl).then(() => {
    super.onWindowStageCreate(windowStage);
  })
}
```

## 使用说明

将 `react-native-splash-screen` 导入你的JS 文件；
在适当的时候关闭启动屏幕（如：启动初始化完成后）:

```JavaScript
import SplashScreen from '@react-native-oh-tpl/react-native-splash-screen/src/RNSplashScreenModule';

export default class WelcomePage extends Component {

    componentDidMount() {
        SplashScreen.hide(); // 关闭启动屏幕
    }
}
```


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