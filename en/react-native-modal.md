> Template version: v0.4.0

<p align="center">
  <h1 align="center"> <code>react-native-modal</code> </h1>
</p>

This project is based on [react-native-modal](https://github.com/react-native-modal/react-native-modal) .

This third-party library has been migrated to Gitcode and is now available for direct download from npm, the new package name is: `@react-native-ohos/react-native-modal`, The version correspondence details are as follows:

| Name                                    | Version  | Release Information                                          | Supported RN Version | Supported Autolink | Compile API Version | Community Baseline Version | npm Address                                                  |
| --------------------------------------- | -------- | ------------------------------------------------------------ | -------------------- | ------------------ | ------------------- | -------------------------- | ------------------------------------------------------------ |
| @react-native-ohos/react-native-modal   | ~ 14.0.1 | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-modal/releases) | 0.82.*               | No                 | API12+              | 14.0.0-rc.0                | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-modal) |
| @react-native-ohos/react-native-modal   | ~ 14.0.1 | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-modal/releases) | 0.77.*               | No                 | API12+              | 14.0.0-rc.0                | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-modal) |
| @react-native-oh-tpl/react-native-modal | ~ 13.0.1 | [Gitcode Releases](https://github.com/react-native-oh-library/react-native-modal/releases) | 0.72.*               | No                 | API12+              | 13.0.1                     | [Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/react-native-modal) |

## 1. Installation and Usage

Go to the project directory and execute the following instruction:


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

The following code shows the basic use scenario of the repository:

> [!WARNING] The name of the imported repository remains unchanged.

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

|         | Supported Autolink | Supported RN Version |
| ------- | ------------------ | -------------------- |
| ~14.0.1 | No                 | 0.82                 |
| ~14.0.1 | No                 | 0.77                 |
| ~13.0.1 | No                 | 0.72                 |

## 3. Constraints

### 3.1 Compatibility

Check the release version information in the release address of the third-party library: 

| Version | Release Information                                          | Supported RN Version |
| ------- | ------------------------------------------------------------ | -------------------- |
| 14.0.1  | [@react-native-ohos/react-native-modal Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-modal/releases) | 0.82                 |
| 14.0.1  | [@react-native-ohos/react-native-modal Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-modal/releases) | 0.77                 |
| 13.0.1  | [@react-native-oh-tpl/react-native-modal Releases](https://github.com/react-native-oh-library/react-native-modal/releases) | 0.72                 |

## 4. Properties

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

| Name | Description | Type | Default | Required | Platform | HarmonyOS Support |
| --- | --- | --- | --- | --- | --- | --- |
| animationIn | Modal show animation | `string` or `object` | "slideInUp" | no | all | yes |
| animationInTiming | Timing for the modal show animation (in ms) | `number` | 300 | no | all | yes |
| animationOut | Modal hide animation | `string` or `object` | "slideOutDown" | no | all | yes |
| animationOutTiming | Timing for the modal hide animation (in ms) | `number` | 300 | no | all | yes |
| avoidKeyboard | Move the modal up if the keyboard is open | `bool` | false | no | all | yes |
| coverScreen | Will use RN `Modal` component to cover the entire screen wherever the modal is mounted in the component hierarchy | `bool` | true | no | all | yes |
| hasBackdrop | Render the backdrop | `bool` | true | no | all | yes |
| backdropColor | The backdrop background color | `string` | "black" | no | all | yes |
| backdropOpacity | The backdrop opacity when the modal is visible | `number` | 0.70 | no | all | yes |
| backdropTransitionInTiming | The backdrop show timing (in ms) | `number` | 300 | no | all | yes |
| backdropTransitionOutTiming | The backdrop hide timing (in ms) | `number` | 300 | no | all | yes |
| customBackdrop | The custom backdrop element | `node` | null | no | all | yes |
| children | The modal content | `node` | **REQUIRED** | yes | all | yes |
| deviceHeight | Device height (useful on devices that can hide the navigation bar) | `number` | null | no | all | yes |
| deviceWidth | Device width (useful on devices that can hide the navigation bar) | `number` | null | no | all | yes |
| isVisible | Show the modal? | `bool` | **REQUIRED** | yes | all | yes |
| onBackButtonPress | Called when the Android back button is pressed | `func` | () => null | no | Android | yes |
| onBackdropPress | Called when the backdrop is pressed | `func` | () => null | no | all | yes |
| onModalWillHide | Called before the modal hide animation begins | `func` | () => null | no | all | yes |
| onModalHide | Called when the modal is completely hidden | `func` | () => null | no | all | yes |
| onModalWillShow | Called before the modal show animation begins | `func` | () => null | no | all | yes |
| onModalShow | Called when the modal is completely visible | `func` | () => null | no | all | yes |
| onSwipeStart | Called when the swipe action started | `func` | () => null | no | all | yes |
| onSwipeMove | Called on each swipe event | `func` | (percentageShown) => null | no | all | yes |
| onSwipeComplete | Called when the `swipeThreshold` has been reached | `func` | ({ swipingDirection }) => null | no | all | yes |
| onSwipeCancel | Called when the `swipeThreshold` has not been reached | `func` | () => null | no | all | yes |
| panResponderThreshold | The threshold for when the panResponder should pick up swipe events | `number` | 4 | no | all | no |
| scrollOffset | When > 0, disables swipe-to-close, in order to implement scrollable content | `number` | 0 | no | all | no |
| scrollOffsetMax | Used to implement overscroll feel when content is scrollable. See `/example` directory | `number` | 0 | no | all | yes |
| scrollTo | Used to implement scrollable modal. See `/example` directory for reference on how to use it | `func` | null | no | all | yes |
| scrollHorizontal | Set to true if your scrollView is horizontal (for a correct scroll handling) | `bool` | false | no | all | yes |
| swipeThreshold | Swiping threshold that when reached calls `onSwipeComplete` | `number` | 100 | no | all | yes |
| swipeDirection | Defines the direction where the modal can be swiped. Can be 'up', 'down', 'left, or 'right', or a combination of them like `['up','down']` | `string` or `array` | null | no | all | yes |
| useNativeDriver | Defines if animations should use native driver | `bool` | false | no | all | yes |
| useNativeDriverForBackdrop | Defines if animations for backdrop should use native driver (to avoid flashing on android) | `bool` | null | no | all | yes |
| hideModalContentWhileAnimating | Enhances the performance by hiding the modal content until the animations complete | `bool` | false | no | all | no |
| propagateSwipe | Allows swipe events to propagate to children components (eg a ScrollView inside a modal) | `bool` or `func` | false | no | all | no |
| style | Style applied to the modal | `any` | null | no | all | yes |

## 5. Static Methods

## 6. APIs

## 7. Known Issues

- [ ] The hideModalContentWhileAnimating property has no effect; it’s an upstream community bug.
- [ ] Consistent behavior across all three platforms. There are sliding conflict issues, and scrollOffset, propagateSwipe, and panResponderThreshold are not supported in this scenario.

## 8. Others

## 9. License

This project is licensed under [The MIT License (MIT)](https://github.com/react-native-modal/react-native-modal/blob/master/LICENSE.md).

