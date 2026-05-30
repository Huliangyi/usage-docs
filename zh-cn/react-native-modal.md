> 文档模板：v0.4.1

# <center>react-native-modal</center>

本项目基于 [react-native-modal](https://github.com/react-native-modal/react-native-modal) 开发。

| 三方库名称    | 三方库版本    | 发布信息     | 支持RN版本    | Autolink     | 编译API版本     | 社区基线版本    | npm地址                |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-modal   | ~ 13.9.1   | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-modal/releases) | 0.61.*     | 否 | API12+      | 14.0.0-rc.0  | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-modal) |

## 简介

react-native-modal 用于弹出模态框。

## 下载安装

使用RNOH0.61框架的工程需要根据该文档配置，RNOH0.61框架指导文档：https://gitcode.com/CPF-RN/usage-docs/blob/br_rnoh0.61/zh-cn/rnoh0.61_usage.md

进入到工程目录并输入以下命令：

**npm**

```bash
npm install @react-native-oh-tpl/react-native-modal
```

**yarn**

```bash
yarn add @react-native-oh-tpl/react-native-modal
```


## Link

|  版本                         | 是否支持autolink | RN框架版本 |
|--------------------------------------|-----------------|------------|
| ~ 13.9.1                             |  No              |  0.61     |

使用AutoLink的工程需要根据该文档配置，Autolink框架指导文档：https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

## 约束与限制

### 兼容性

本文档内容基于以下版本验证通过：

1. RNOH: 0.61; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

 ## 使用示例
下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名不变。

```javascript
import React, { Component } from "react";
import { Button, StyleSheet, Text, View } from "react-native";
import Modal from "react-native-modal";

type Props = {
	onPress: () => any;
};
type State<P> = P & {
	visible: boolean;
};

const DefaultModalContent: React.FC<Props> = (props) => (
	<View style={styles.content}>
		<Text style={styles.contentTitle}>Hi 👋!</Text>
		<Button testID={"close-button"} onPress={props.onPress} title="Close" />
	</View>
);

abstract class ModalBaseScene<P extends object = {}> extends Component<any, State<P>> {
	abstract renderModal(): React.ReactElement<any>;
	// @ts-ignore
	constructor(props, state?: P) {
		super(props);
		// @ts-ignore
		this.state = {
			...state,
			visible: false
		};
	}

	open = () => this.setState({ visible: true } as any);
	close = () => this.setState({ visible: false } as any);
	isVisible = () => this.state.visible;
	public renderButton(): React.ReactElement<any> {
		return <Button testID={"modal-open-button"} onPress={this.open} title="Open" />;
	}
	render() {
		return (
			<View style={styles.view}>
				{this.renderButton()}
				{this.renderModal()}
			</View>
		);
	}
}

class DefaultModal extends ModalBaseScene {
	renderModal(): React.ReactElement<any> {
		return (
			<Modal testID={"modal"} isVisible={this.isVisible()}>
				<DefaultModalContent onPress={this.close} />
			</Modal>
		);
	}
}

const styles = StyleSheet.create({
	view: {
		flex: 1,
		alignItems: "center",
		justifyContent: "center"
	},
	content: {
		backgroundColor: "white",
		padding: 22,
		justifyContent: "center",
		alignItems: "center",
		borderRadius: 4,
		borderColor: "rgba(0, 0, 0, 0.1)"
	},
	contentTitle: {
		fontSize: 20,
		marginBottom: 12
	}
});

export default DefaultModal;
```

## 使用说明
**弹出模态框**
```javascript
  <Modal testID={"modal"} isVisible={this.isVisible()}>
    <DefaultModalContent onPress={this.close} />
  </Modal>
```

## 接口说明

> [!TIP] "平台"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS平台支持"列为 yes 表示 HarmonyOS平台支持 该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

### API
| 名称     | 参数 | 返回值 | 必填 | 平台 | HarmonyOS平台支持 | 描述  |
|--------|-----|-------|-------|--------|-----|-----------------|
| `<Modal/>` | properties | void | 是 | All | 是 | 模态框标签。 |

## 属性

> [!TIP] "平台"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS平台支持"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

| 名称     | 类型 | 默认值 |必填 | 平台 | HarmonyOS平台支持 | 描述  |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `animationIn` | `string` or `object` | "slideInUp" | no | all | yes | 弹窗显示动画 |
| `animationInTiming` | `number` | 300 | no | all | yes | 弹窗显示动画时长（毫秒） |
| `animationOut` | `string` or `object` | "slideOutDown" | no | all | yes | 弹窗隐藏动画 |
| `animationOutTiming` | `number` | 300 | no | all | yes | 弹窗隐藏动画时长（毫秒） |
| `avoidKeyboard` | `bool` | false | no | all | yes | 键盘弹出时是否自动上移弹窗 |
| `coverScreen` | `bool` | true | no | all | yes | 是否使用原生 Modal 组件覆盖整个屏幕 |
| `hasBackdrop` | `bool` | true | no | all | yes | 渲染遮罩层 |
| `backdropColor` | `string` | "black" | no | all | yes | 遮罩层背景色 |
| `backdropOpacity` | `number` | 0.70 | no | all | yes | 弹窗显示时遮罩层的透明度 |
| `backdropTransitionInTiming` | `number` | 300 | no | all | yes | 遮罩层显示动画时长（毫秒） |
| `backdropTransitionOutTiming` | `number` | 300 | no | all | yes | 遮罩层隐藏动画时长（毫秒） |
| `customBackdrop` | `node` | null | no | all | yes | 自定义遮罩层元素 |
| `children` | `node` | **REQUIRED** | yes | all | yes | 弹窗内容 |
| `deviceHeight` | `number` | null | no | all | yes | 设备高度（适用于可隐藏导航栏的设备） |
| `deviceWidth` | `number` | null | no | all | yes | 设备宽度（适用于可隐藏导航栏的设备） |
| `isVisible` | `bool` | **REQUIRED** | yes | all | yes | 是否显示弹窗 |
| `onBackButtonPress` | `func` | () => null | no | Android | yes | 安卓设备按下返回键时触发 |
| `onBackdropPress` | `func` | () => null | no | all | yes | 点击遮罩层时触发 |
| `onModalWillHide` | `func` | () => null | no | all | yes | 弹窗隐藏动画开始前触发 |
| `onModalHide` | `func` | () => null | no | all | yes | 弹窗完全隐藏后触发 |
| `onModalWillShow` | `func` | () => null | no | all | yes | 弹窗显示动画开始前触发 |
| `onModalShow` | `func` | () => null | no | all | yes | 弹窗完全显示后触发 |
| `onSwipeStart` | `func` | () => null | no | all | yes | 滑动操作开始时触发 |
| `onSwipeMove` | `func` | (percentageShown) => null | no | all | yes | 每次滑动事件触发时调用 |
| `onSwipeComplete` | `func` | ({ swipingDirection }) => null | no | all | yes | 达到滑动阈值时触发 |
| `onSwipeCancel` | `func` | () => null | no | all | yes | 未达到滑动阈值时触发 |
| `panResponderThreshold` | `number` | 4 | no | all | no | 触摸响应器开始识别滑动事件的阈值 |
| `scrollOffset` | `number` | 0 | no | all | no | 大于 0 时禁用滑动关闭功能，用于实现可滚动内容 |
| `scrollOffsetMax` | `number` | 0 | no | all | yes | 用于实现内容可滚动时的越界滚动效果 |
| `scrollTo` | `func` | null | no | all | yes | 用于实现可滚动弹窗 |
| `scrollHorizontal` | `bool` | false | no | all | yes | 滚动视图为横向滚动时设为 true（保证滚动逻辑正常） |
| `swipeThreshold` | `number` | 100 | no | all | yes | 触发滑动完成回调的滑动阈值 |
| `swipeDirection` | `string` or `array` | null | no | all | yes | 定义弹窗可滑动的方向，支持 up/down/left/right 单个值或数组组合 |
| `useNativeDriver` | `bool` | false | no | all | yes | 是否使用原生驱动执行动画 |
| `useNativeDriverForBackdrop` | `bool` | null | no | all | yes | 遮罩层动画是否使用原生驱动（避免安卓端闪烁问题） |
| `hideModalContentWhileAnimating` | `bool` | false | no | all | no | 动画完成前隐藏弹窗内容以提升性能 |
| `propagateSwipe` | `bool` or `func` | false | no | all | no | 允许滑动事件传递给子组件（如弹窗内的滚动视图） |
| `style` | `any` | null | no | all | yes | 应用到弹窗的样式 |

## 遗留问题

- [ ] hideModalContentWhileAnimating属性无效果，上游社区bug。
- [ ] 三端表现一致，存在滑动冲突问题，在此场景下不支持scrollOffset，propagateSwipe，panResponderThreshold。

## 其他
  
## 目录结构
````
/rntpc_react-native-modal  # 项目根目录
├── src
│    └─ index.ts   # 入口文件       
├── README.md      # 中文安装使用方法
├── README_en.md   # 英文安装使用方法                     
````
  
## 贡献代码

使用过程中发现任何问题都可以提交 [Issue](https://gitcode.com/openharmony-sig/rntpc_react-native-modal/issues)，当然，也非常欢迎提交 [PR](https://gitcode.com/openharmony-sig/rntpc_react-native-modal/pulls) 。
  
## 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/react-native-modal/react-native-modal/blob/master/LICENSE.md) ，请自由地享受和参与开源。
