> Template version: v0.4.1

# <center>react-native-modal</center>

This project is based on [react-native-modal](https://github.com/react-native-modal/react-native-modal) develop。

| Name | Version | Release Information | Supported RN Version | Supported Autolink | Compile API Version | Community Baseline Version | npm Address     |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-modal   | ~ 14.0.1   | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-modal/releases) | 0.61.*     | No | API12+      | 14.0.0-rc.0  | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-modal) |

## Introduction

react-native-modal is used to pop modal window.

## Installation and Usage

Projects using the RNOH0.61 framework need to be configured according to this document. RNOH0.61 Framework Guidance Document: https://gitcode.com/CPF-RN/usage-docs/blob/br_rnoh0.61/en/rnoh0.61_usage.md

Go to the project directory and execute the following instruction:

**npm**

```bash
npm install @react-native-ohos/react-native-modal
```

**yarn**

```bash
yarn add @react-native-ohos/react-native-modal
```

## Link

|   Version                      | Supported Autolink	 | Supported RN Version |
|--------------------------------------|-----------------|------------|
| ~ 14.0.1                             |  No              |  0.61     |

Projects using AutoLink need to be configured according to this document, AutoLink framework guide:https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

## Constraints

### Compatibility

Verified in the following versions: 

1. RNOH: 0.61; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

## Usage example

The following code shows the basic use scenario of the repository:

> [!WARNING] The name of the imported repository remains unchanged.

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

## Instructions for Use
**Pop modal window**
```javascript
  <Modal testID={"modal"} isVisible={this.isVisible()}>
    <DefaultModalContent onPress={this.close} />
  </Modal>
```

## Interface Description

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

### API
| Name | Params | Return | Required | Platform | HarmonyOS Support | Description  |
|--------|-----|-------|-------|--------|-----|-----------------|
| `<Modal/>` | properties | void | yes | All | yes | modal window label. |

## Properties

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

| Name | Type | Default | Required | Platform | HarmonyOS Support | Description |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `animationIn` | `string` or `object` | "slideInUp" | no | all | yes | Modal show animation |
| `animationInTiming` | `number` | 300 | no | all | yes | Timing for the modal show animation (in ms) |
| `animationOut` | `string` or `object` | "slideOutDown" | no | all | yes | Modal hide animation |
| `animationOutTiming` | `number` | 300 | no | all | yes | Timing for the modal hide animation (in ms) |
| `avoidKeyboard` | `bool` | false | no | all | yes | Move the modal up if the keyboard is open |
| `coverScreen` | `bool` | true | no | all | yes | Will use RN `Modal` component to cover the entire screen wherever the modal is mounted in the component hierarchy |
| `hasBackdrop` | `bool` | true | no | all | yes | Render the backdrop |
| `backdropColor` | `string` | "black" | no | all | yes | The backdrop background color |
| `backdropOpacity` | `number` | 0.70 | no | all | yes | The backdrop opacity when the modal is visible |
| `backdropTransitionInTiming` | `number` | 300 | no | all | yes | The backdrop show timing (in ms) |
| `backdropTransitionOutTiming` | `number` | 300 | no | all | yes | The backdrop hide timing (in ms) |
| `customBackdrop` | `node` | null | no | all | yes | The custom backdrop element |
| `children` | `node` | **REQUIRED** | yes | all | yes | The modal content |
| `deviceHeight` | `number` | null | no | all | yes | Device height (useful on devices that can hide the navigation bar) |
| `deviceWidth` | `number` | null | no | all | yes | Device width (useful on devices that can hide the navigation bar) |
| `isVisible` | `bool` | **REQUIRED** | yes | all | yes | Show the modal? |
| `onBackButtonPress` | `func` | () => null | no | Android | yes | Called when the Android back button is pressed |
| `onBackdropPress` | `func` | () => null | no | all | yes | Called when the backdrop is pressed |
| `onModalWillHide` | `func` | () => null | no | all | yes | Called before the modal hide animation begins |
| `onModalHide` | `func` | () => null | no | all | yes | Called when the modal is completely hidden |
| `onModalWillShow` | `func` | () => null | no | all | yes | Called before the modal show animation begins |
| `onModalShow` | `func` | () => null | no | all | yes | Called when the modal is completely visible |
| `onSwipeStart` | `func` | () => null | no | all | yes | Called when the swipe action started |
| `onSwipeMove` | `func` | (percentageShown) => null | no | all | yes | Called on each swipe event |
| `onSwipeComplete` | `func` | ({ swipingDirection }) => null | no | all | yes | Called when the `swipeThreshold` has been reached |
| `onSwipeCancel` | `func` | () => null | no | all | yes | Called when the `swipeThreshold` has not been reached |
| `panResponderThreshold` | `number` | 4 | no | all | no | The threshold for when the panResponder should pick up swipe events |
| `scrollOffset` | `number` | 0 | no | all | no | When > 0, disables swipe-to-close, in order to implement scrollable content |
| `scrollOffsetMax` | `number` | 0 | no | all | yes | Used to implement overscroll feel when content is scrollable. See `/example` directory |
| `scrollTo` | `func` | null | no | all | yes | Used to implement scrollable modal. See `/example` directory for reference on how to use it |
| `scrollHorizontal` | `bool` | false | no | all | yes | Set to true if your scrollView is horizontal (for a correct scroll handling) |
| `swipeThreshold` | `number` | 100 | no | all | yes | Swiping threshold that when reached calls `onSwipeComplete` |
| `swipeDirection` | `string` or `array` | null | no | all | yes | Defines the direction where the modal can be swiped. Can be 'up', 'down', 'left, or 'right', or a combination of them like `['up','down']` |
| `useNativeDriver` | `bool` | false | no | all | yes | Defines if animations should use native driver |
| `useNativeDriverForBackdrop` | `bool` | null | no | all | yes | Defines if animations for backdrop should use native driver (to avoid flashing on android) |
| `hideModalContentWhileAnimating` | `bool` | false | no | all | no | Enhances the performance by hiding the modal content until the animations complete |
| `propagateSwipe` | `bool` or `func` | false | no | all | no | Allows swipe events to propagate to children components (eg a ScrollView inside a modal) |
| `style` | `any` | null | no | all | yes | Style applied to the modal |

## Known Issues

- [ ] The hideModalContentWhileAnimating property has no effect; it’s an upstream community bug.
- [ ] Consistent behavior across all three platforms. There are sliding conflict issues, and scrollOffset, propagateSwipe, and panResponderThreshold are not supported in this scenario.

## Other
  
## Directory Structure
````
/rntpc_react-native-modal  # Project root directory
├── src                  
│    └─ index.ts   # entry file       
├── README.md      # Chinese installation and usage instructions
├── README_en.md   # English installation and usage instructions                    
````
  
## Contribution code

Any issues found during use can be submitted as an [Issue](https://gitcode.com/openharmony-sig/rntpc_react-native-modal/issues), and of course, [PR](https://gitcode.com/openharmony-sig/rntpc_react-native-modal/pulls) submissions are also welcome.

## License

This project is licensed under [The MIT License (MIT)](https://github.com/react-native-modal/react-native-modal/blob/master/LICENSE.md) ，Please enjoy and participate freely in open source.
