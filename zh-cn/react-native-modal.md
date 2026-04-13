> 模板版本：v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-modal</code> </h1>
</p>

本项目基于 [react-native-modal](https://github.com/react-native-modal/react-native-modal) 开发。

该第三方库的仓库已迁移至 Gitcode，且支持直接从 npm 下载，新的包名为：`@react-native-ohos/react-native-modal` 版本所属关系如下：

| 三方库名称                              | 三方库版本 | 发布信息                                                     | 支持RN版本 | Autolink | 编译API版本 | 社区基线版本 | npm地址                                                      |
| --------------------------------------- | ---------- | ------------------------------------------------------------ | ---------- | -------- | ----------- | ------------ | ------------------------------------------------------------ |
| @react-native-ohos/react-native-modal   | ~ 14.0.1   | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-modal/releases) | 0.82.*     | 否       | API12+      | 14.0.0-rc.0  | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-modal) |
| @react-native-ohos/react-native-modal   | ~ 14.0.1   | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-modal/releases) | 0.77.*     | 否       | API12+      | 14.0.0-rc.0  | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-modal) |
| @react-native-oh-tpl/react-native-modal | ~ 13.0.1   | [Gitcode Releases](https://github.com/react-native-oh-library/react-native-modal/releases) | 0.72.*     | 否       | API12+      | 13.0.1       | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-modal) |

## 1. 安装与使用

进入到工程目录并输入以下命令：

<!-- tabs:start -->

#### **npm**

```bash
# V13.0.1
npm install @react-native-oh-tpl/react-native-modal

# V14.0.1
npm install @react-native-ohos/react-native-modal
```

#### **yarn**

```bash
# V13.0.1
yarn add @react-native-oh-tpl/react-native-modal

# V14.0.1
yarn add @react-native-ohos/react-native-modal
```

<!-- tabs:end -->

下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名不变。

```ts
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

## 2. Link

|         | 是否支持autolink | RN框架版本 |
| ------- | ---------------- | ---------- |
| ~14.0.1 | No               | 0.82       |
| ~14.0.1 | No               | 0.77       |
| ~13.0.1 | No               | 0.72       |

## 3. 约束与限制

### 3.1. 兼容性

请到三方库相应的 Releases 发布地址查看 Release 配套的版本信息：

| 三方库版本 | 发布信息                                                     | 支持RN版本 |
| ---------- | ------------------------------------------------------------ | ---------- |
| 14.0.1     | [@react-native-ohos/react-native-modal Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-modal/releases) | 0.82       |
| 14.0.1     | [@react-native-ohos/react-native-modal Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-modal/releases) | 0.77       |
| 13.0.1     | [@react-native-oh-tpl/react-native-modal Releases](https://github.com/react-native-oh-library/react-native-modal/releases) | 0.72       |

## 4. 属性

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

| Name                           | Description                                                  | Type                 | Default                        | Required | Platform | HarmonyOS Support |
| ------------------------------ | ------------------------------------------------------------ | -------------------- | ------------------------------ | -------- | -------- | ----------------- |
| animationIn                    | 弹窗显示动画                                                 | `string` or `object` | "slideInUp"                    | no       | all      | yes               |
| animationInTiming              | 弹窗显示动画时长（毫秒）                                     | `number`             | 300                            | no       | all      | yes               |
| animationOut                   | 弹窗隐藏动画                                                 | `string` or `object` | "slideOutDown"                 | no       | all      | yes               |
| animationOutTiming             | 弹窗隐藏动画时长（毫秒）                                     | `number`             | 300                            | no       | all      | yes               |
| avoidKeyboard                  | 键盘弹出时是否自动上移弹窗                                   | `bool`               | false                          | no       | all      | yes               |
| coverScreen                    | 是否使用原生 Modal 组件覆盖整个屏幕                          | `bool`               | true                           | no       | all      | yes               |
| hasBackdrop                    | 渲染遮罩层                                                   | `bool`               | true                           | no       | all      | yes               |
| backdropColor                  | 遮罩层背景色                                                 | `string`             | "black"                        | no       | all      | yes               |
| backdropOpacity                | 弹窗显示时遮罩层的透明度                                     | `number`             | 0.70                           | no       | all      | yes               |
| backdropTransitionInTiming     | 遮罩层显示动画时长（毫秒）                                   | `number`             | 300                            | no       | all      | yes               |
| backdropTransitionOutTiming    | 遮罩层隐藏动画时长（毫秒）                                   | `number`             | 300                            | no       | all      | yes               |
| customBackdrop                 | 自定义遮罩层元素                                             | `node`               | null                           | no       | all      | yes               |
| children                       | 弹窗内容                                                     | `node`               | **REQUIRED**                   | yes      | all      | yes               |
| deviceHeight                   | 设备高度（适用于可隐藏导航栏的设备）                         | `number`             | null                           | no       | all      | yes               |
| deviceWidth                    | 设备宽度（适用于可隐藏导航栏的设备）                         | `number`             | null                           | no       | all      | yes               |
| isVisible                      | 是否显示弹窗                                                 | `bool`               | **REQUIRED**                   | yes      | all      | yes               |
| onBackButtonPress              | 安卓设备按下返回键时触发                                     | `func`               | () => null                     | no       | Android  | yes               |
| onBackdropPress                | 点击遮罩层时触发                                             | `func`               | () => null                     | no       | all      | yes               |
| onModalWillHide                | 弹窗隐藏动画开始前触发                                       | `func`               | () => null                     | no       | all      | yes               |
| onModalHide                    | 弹窗完全隐藏后触发                                           | `func`               | () => null                     | no       | all      | yes               |
| onModalWillShow                | 弹窗显示动画开始前触发                                       | `func`               | () => null                     | no       | all      | yes               |
| onModalShow                    | 弹窗完全显示后触发                                           | `func`               | () => null                     | no       | all      | yes               |
| onSwipeStart                   | 滑动操作开始时触发                                           | `func`               | () => null                     | no       | all      | yes               |
| onSwipeMove                    | 每次滑动事件触发时调用                                       | `func`               | (percentageShown) => null      | no       | all      | yes               |
| onSwipeComplete                | 达到滑动阈值时触发                                           | `func`               | ({ swipingDirection }) => null | no       | all      | yes               |
| onSwipeCancel                  | 未达到滑动阈值时触发                                         | `func`               | () => null                     | no       | all      | yes               |
| panResponderThreshold          | 触摸响应器开始识别滑动事件的阈值                             | `number`             | 4                              | no       | all      | no                |
| scrollOffset                   | 大于 0 时禁用滑动关闭功能，用于实现可滚动内容                | `number`             | 0                              | no       | all      | no                |
| scrollOffsetMax                | 用于实现内容可滚动时的越界滚动效果                           | `number`             | 0                              | no       | all      | yes               |
| scrollTo                       | 用于实现可滚动弹窗                                           | `func`               | null                           | no       | all      | yes               |
| scrollHorizontal               | 滚动视图为横向滚动时设为 true（保证滚动逻辑正常）            | `bool`               | false                          | no       | all      | yes               |
| swipeThreshold                 | 触发滑动完成回调的滑动阈值                                   | `number`             | 100                            | no       | all      | yes               |
| swipeDirection                 | 定义弹窗可滑动的方向，支持 up/down/left/right 单个值或数组组合 | `string` or `array`  | null                           | no       | all      | yes               |
| useNativeDriver                | 是否使用原生驱动执行动画                                     | `bool`               | false                          | no       | all      | yes               |
| useNativeDriverForBackdrop     | 遮罩层动画是否使用原生驱动（避免安卓端闪烁问题）             | `bool`               | null                           | no       | all      | yes               |
| hideModalContentWhileAnimating | 动画完成前隐藏弹窗内容以提升性能                             | `bool`               | false                          | no       | all      | no                |
| propagateSwipe                 | 允许滑动事件传递给子组件（如弹窗内的滚动视图）               | `bool` or `func`     | false                          | no       | all      | no                |
| style                          | 应用到弹窗的样式                                             | `any`                | null                           | no       | all      | yes               |

## 5. 静态方法

## 6. API

## 7. 遗留问题

- [ ] hideModalContentWhileAnimating属性无效果，上游社区bug。
- [ ] 三端表现一致，存在滑动冲突问题，在此场景下不支持scrollOffset，propagateSwipe，panResponderThreshold。

## 8. 其他

## 9. 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/react-native-modal/react-native-modal/blob/master/LICENSE.md) ，请自由地享受和参与开源。

