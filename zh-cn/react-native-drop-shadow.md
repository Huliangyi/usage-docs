> 模板版本：v0.1.3

<p align="center">
  <h1 align="center"> <code>react-native-drop-shadow</code> </h1>
</p>
<p align="center">
    <a href="https://github.com/hoanglam10499/react-native-drop-shadow">
        <img src="https://img.shields.io/badge/platforms-android%20|%20ios%20|%20windows%20|%20harmony%20-lightgrey.svg" alt="Supported platforms" />
    </a>
        <a href="https://github.com/hoanglam10499/react-native-drop-shadow/blob/master/LICENSE">
        <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License" />
    </a>
</p>

问题是阴影不适用于 Android 中的 React Native。此视图采用其子项，创建位图表示形式，对其进行模糊处理并着色以样式化阴影值，就像在 iOS 中一样

## 安装与使用
进入到工程目录并输入以下命令：

#### **yarn**

```bash
yarn add react-native-drop-shadow
```
如果使用了 `minSdkVersion = 16`:
```bash
yarn add react-native-drop-shadow@0.0.4
```

### 局限性
- Android 的位图限制为 2048x2048，但这可能取决于 API 版本。
- 使用位图渲染来模拟阴影，如果同时渲染多个阴影和动画，则阴影可能会影响性能。

### 用法

```js
import DropShadow from "react-native-drop-shadow";
```

```js
export default function usage() {
  return (
    <DropShadow
      style={{
        shadowColor: "#000",
        shadowOffset: {
          width: 0,
          height: 0,
        },
        shadowOpacity: 1,
        shadowRadius: 5,
      }}
    >
      ...
    </DropShadow>
  );
}
```

### 与 FlatList 一起使用

```js
export default function withFlatList() {
  return (
    <FlatList
      data={[""]}
      keyExtractor={(item, index) => "List-" + index}
      CellRendererComponent={DropShadow} // <==== add line
      renderItem={({ item, index }) => (
        <DropShadow
          style={{
            shadowColor: "#000",
            shadowOffset: {
              width: 0,
              height: 0,
            },
            shadowOpacity: 1,
            shadowRadius: 5,
          }}
        >
          ...
        </DropShadow>
      )}
    />
  );
}
```

### 与动画视图一起使用
要使它代替 ，您需要用来创建 的可动画版本。例如：Animated.ViewAnimated.createAnimatedComponentDropShadow。

```js
const AnimatedDropShadow = Animated.createAnimatedComponent(DropShadow);

export default function withAnimatedViews() {
  return (
    <AnimatedDropShadow
      style={{
        shadowColor: "#000",
        shadowOffset: {
          width: 0,
          height: 0,
        },
        shadowOpacity: 1,
        shadowRadius: 5,
      }}
    >
      ...
    </AnimatedDropShadow>
  );
}
```
然后，您可以使用`AnimatedDropShadow`来代替`Animated.View` 。

## 遗留问题

## 其他

## 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/hoanglam10499/react-native-drop-shadow/blob/master/LICENSE) ，请自由地享受和参与开源。