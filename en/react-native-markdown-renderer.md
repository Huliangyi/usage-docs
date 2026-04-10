> Template version: v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-markdown-renderer</code> </h1>
</p>
<p align="center">
    <a href="https://github.com/mientjan/react-native-markdown-renderer">
        <img src="https://img.shields.io/badge/platforms-android%20|%20iOS%20|%20harmony%20-lightgrey.svg" alt="Supported platforms" />
    </a>
    <a href="https://github.com/mientjan/react-native-markdown-renderer/blob/master/LICENSE">
        <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License" />
    </a>
</p>

This project is based on [react-native-markdown-renderer](https://github.com/mientjan/react-native-markdown-renderer)。

This third-party library has been migrated to Gitcode and is now available for direct download from npm, the new package name is: `@react-native-ohos/react-native-markdown-renderer `, The version correspondence details are as follows:

|Name| Version | Release Information | Supported RN Version |Supported Autolink|Compile API Version|Community Baseline Version|npm Address|
|-------|-------|-----| ---------- |---------- |---------- |---------- |---------- |
|@react-native-ohos/react-native-markdown-renderer| ~3.3.0 | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-markdown-renderer/releases) | 0.77.*  / 0.82.* |No|API12+|3.2.8 |[Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-markdown-renderer)|
|@react-native-oh-tpl/react-native-markdown-renderer| ~3.2.8 | [Github Releases](https://github.com/react-native-oh-library/react-native-markdown-renderer/releases) | 0.72.*     |No|API12+|3.2.8 |[Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-markdown-renderer)|

## 1. Installation and Usage



**npm**

```bash
# 0.72
npm install @react-native-oh-tpl/react-native-markdown-renderer
# 0.77
npm install @react-native-ohos/react-native-markdown-renderer
```

#### **yarn**

```bash
# 0.72
yarn add @react-native-oh-tpl/react-native-markdown-renderer
# 0.77
yarn add @react-native-ohos/react-native-markdown-renderer
```

The following code shows the basic use scenario of the repository:

> [!WARNING] The name of the imported repository remains unchanged.

```js
import react from "react";
import { PureComponent } from "react-native";
import Markdown from "react-native-markdown-renderer";

const copy = `# h1 Heading 8-)

| Option | Description |
| ------ | ----------- |
| data   | path to data files to supply the data that will be passed into templates. |
| engine | engine to be used for processing templates. Handlebars is the default. |
| ext    | extension to be used for dest files. |
`;

export default class Page extends PureComponent {
  static propTypes = {};
  static defaultProps = {};

  render() {
    return <Markdown>{copy}</Markdown>;
  }
}
```

## 2. Link

|                                      | Is supported autolink | Supported RN Versio |
|--------------------------------------|-----------------|------------|
| ~3.3.0                          |  No              |  0.82     |
| ~3.2.8                           |  No              |  0.72/0.77  |


Using AutoLink need to be configured according to this document, Autolink Framework Guide Documentation: https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

This library is a JS library. There is no need for native configuration. Just install it and use it directly.

## 3. Constraints

### 3.1. Compatibility

This document is verified based on the following versions:

1. RNOH: 0.72.20; SDK: HarmonyOS NEXT Developer Beta1; IDE: DevEco Studio 5.0.3.200; ROM: 3.0.0.18;
2. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.868; ROM: 6.0.0.112;
3. RNOH: 0.82.7;  SDK: HarmonyOS 6.0.1 Release SDK; IDE: DevEco Studio 6.0.1.260; ROM: 6.0.0.130 SP15;

## 4. Markdown components

The default export is the Markdown component.

The core functionality of the Markdown component is rendering Markdown syntax. Usage format (note: `copy` is a string that conforms to Markdown syntax): `<Markdown>{copy}</Markdown>`.
Note: `copy` must be a Markdown-formatted string supported by the component. For detailed supported syntax, see: [Syntax Support](https://github.com/mientjan/react-native-markdown-renderer/blob/master/README.md)

## 5. Components Properties

Props of the Markdown component

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

| Name       | Description                                                                                      | Type     | Required | Platform    | HarmonyOS Support |
| ---------- | ------------------------------------------------------------------------------------------------ | -------- | -------- | ----------- | ----------------- |
| style      | Overrides the built-in style of the original Markdown component                                  | object   | no       | iOS/Android | yes               |
| rules      | Rendering rule of the markdowm syntax tag in the Markdown component.                             | function | yes      | iOS/Android | yes               |
| markdownit | The `md` instance of the `MarkdownIt` class, used to override the default MarkdownIt instance (default: `MarkdownIt({typographer: true})`) | object   | yes      | iOS/Android | yes               |

## 6. Library Variables, Wrapper Classes, and Utility Functions

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

This library exports a series of internally defined constants, wrapper classes, and utility functions.

### 6.1. Internally Defined Constants

| Name        | Description            | Type   | Required | Platform    | HarmonyOS Support |
| ----------- | ---------------------- | ------ | -------- | ----------- | ----------------- |
| renderRules | Internally defined rendering rules object | object | no       | iOS/Android | yes               |
| styles      | Internally defined style object            | object | no       | iOS/Android | yes               |

### 6.2. Wrapper Classes

| Name            | Description                           | Type   | Required | Platform    | HarmonyOS Support |
| --------------- | ------------------------------------- | ------ | -------- | ----------- | ----------------- |
| AstRenderer     | Internally wrapped AST rendering class                  | object | no       | iOS/Android | yes               |
| PluginContainer | Internally defined plugin container class for `blockPlugin` | object | no       | iOS/Android | yes               |
| MarkdownIt      | Default exported object from the internally used `markdown-it` library | object | no       | iOS/Android | yes               |

### 6.3. Utility Functions

| Name           | Description                                                                                    | Type     | Required | Platform    | HarmonyOS Support |
| -------------- | ---------------------------------------------------------------------------------------------- | -------- | -------- | ----------- | ----------------- |
| applyStyle     | Converts the specified `displayName` component to a `Text` component and applies `style`       | function | no       | iOS/Android | yes               |
| getUniqueID    | Gets a UUID timestamp string as a unique identifier                                             | function | yes      | iOS/Android | yes               |
| openUrl        | Opens the default app and navigates to the specified URL                                        | function | yes      | iOS/Android | yes               |
| hasParents     | Checks whether the specified `parents` array contains an element of the specified `type` (internal method, should not be called directly) | function | yes      | iOS/Android | yes               |
| parser         | Converts the specified `source` into a `View` component using the renderer method and `MarkdownIt` object (internal method, should not be called directly) | function | yes      | iOS/Android | yes               |
| stringToTokens | Converts the specified `source` into a token array using the `parse` method of the `MarkdownIt` object (internal method, should not be called directly) | function | yes      | iOS/Android | yes               |
| tokensToAST    | Converts a token array into an AST (abstract syntax tree) (internal method, should not be called directly) | function | yes      | iOS/Android | yes               |
| blockPlugin    | JavaScript plugin method that provides support for Blockquotes syntax in Markdown               | function | yes      | iOS/Android | yes               |

## 7. Known Issues

## 8. Others

## 9. License

This project is licensed under [The MIT License (MIT)](https://github.com/killserver/react-native-markdown-renderer/blob/main/LICENSE).
