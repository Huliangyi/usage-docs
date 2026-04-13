> Template Version：v0.4.0

<p align="center">
  <h1 align="center"> <code>rn-tourguide</code> </h1>
</p>
<p align="center">
    <a href="https://github.com/xcarpentier/rn-tourguide">
        <img src="https://img.shields.io/badge/platforms-ios%20|%20android%20|%20web%20|%20harmony%20-lightgrey.svg" alt="Supported platforms" />
    </a>
    <a href="https://github.com/xcarpentier/rn-tourguide/blob/master/LICENSE">
        <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License" />
    </a>
</p>

This project is based on [rn-tourguide](https://github.com/xcarpentier/rn-tourguide) .

Please go to the Releases release address of the third-party library to view the supporting version information: [@react-native-ohos/rn-tourguide Releases](https://gitcode.com/openharmony-sig/rntpc_rn-tourguide/releases). For older versions that are not published to npm, install the tgz package by referring to the [Installation Guide](/tgz-usage-en.md).

|Name| Version | Release Information | Supported RN Version |Supported Autolink|Compile API Version|Community Baseline Version|npm Address|
|-------|-------|-----| ---------- |---------- |---------- |---------- |---------- |
|@react-native-ohos/rn-tourguide | ~3.4.0 | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_rn-tourguide/releases)               | 0.77/0.82       |NO|API12+|3.3.2 |[Npm Address](https://www.npmjs.com/package/@react-native-ohos/rn-tourguide)|
|@react-native-oh-tpl/rn-tourguide| ~3.3.0-0.0.2 | [Github Releases](https://github.com/react-native-oh-library/rn-tourguide/releases)               | 0.72       |NO|API12+|3.3.0 |[Npm Address](https://www.npmjs.com/package/@react-native-oh-tpl/rn-tourguide)|

## 1. Installation and Usage

<!-- tabs:start -->

#### **npm**

```bash

# 0.72
npm install @react-native-oh-tpl/rn-tourguide

# 0.77/0.82
npm install @react-native-ohos/rn-tourguide
```

#### **yarn**

```bash
# 0.72
yarn add @react-native-oh-tpl/rn-tourguide

# 0.77/0.82
yarn add @react-native-ohos/rn-tourguide
```

<!-- tabs:end -->

The following code shows the basic use scenario of the repository:

> [!WARNING] The name of the imported repository remains unchanged.

```jsx
import * as React from 'react'
import {
  Image,
  Platform,
  StyleSheet,
  Text,
  TouchableOpacity,
  View,
} from 'react-native'
import {
  TourGuideProvider,
  TourGuideZone,
  TourGuideZoneByPosition,
  useTourGuideController
} from 'rn-tourguide'

const uri =
  'https://pbs.twimg.com/profile_images/1223192265969016833/U8AX9Lfn_400x400.jpg'

export default function () {
  return (
    <TourGuideProvider {...{ borderRadius: 16, androidStatusBarVisible: true }}>
      <AppContent />
    </TourGuideProvider>
  )
}

const AppContent = () => {
  const iconProps = { size: 40, color: '#888' }

  const { start, canStart, stop, eventEmitter } = useTourGuideController()

  React.useEffect(() => {
    if (canStart) {
      start()
    }
  }, [canStart]) 

  React.useEffect(() => {
    eventEmitter?.on('start', () => console.log('start'))
    eventEmitter?.on('stop', () => console.log('stop'))
    eventEmitter?.on('stepChange', () => console.log(`stepChange`))
    return () => eventEmitter?.off('*', () => {})
  }, [])
  return (
    <View style={styles.container}>
      <TourGuideZone
        keepTooltipPosition
        zone={1}
        text={'A react-native-copilot remastered! 🎉'}
        borderRadius={16}
      >
        <Text style={styles.title}>
          {'Welcome to the demo of\n"rn-tourguide"'}
        </Text>
      </TourGuideZone>
      <View style={styles.middleView}>
        <TouchableOpacity style={styles.button} onPress={() => start()}>
          <Text style={styles.buttonText}>START THE TUTORIAL!</Text>
        </TouchableOpacity>

        <TourGuideZone zone={2} shape={'rectangle_and_keep'}>
          <TouchableOpacity style={styles.button} onPress={() => start(4)}>
            <Text style={styles.buttonText}>Step 4</Text>
          </TouchableOpacity>
        </TourGuideZone>
        <TouchableOpacity style={styles.button} onPress={() => start(2)}>
          <Text style={styles.buttonText}>Step 2</Text>
        </TouchableOpacity>
        <TouchableOpacity style={styles.button} onPress={stop}>
          <Text style={styles.buttonText}>Stop</Text>
        </TouchableOpacity>
        <TourGuideZone
          zone={6}
          shape='circle'
          text={'With animated SVG morphing with awesome flubber 🍮💯'}
        >
          <Image source={{uri}} style={styles.profilePhoto} />
        </TourGuideZone>
      </View>
      <View style={styles.row}>
        <TourGuideZone zone={3} shape={'circle'} tooltipBottomOffset={200}>
          <Text style={styles.text}>Text1</Text>
        </TourGuideZone>
        <Text style={styles.text}>Text2</Text>
        <Text style={styles.text}>Text3</Text>
     
        <TourGuideZone zone={4} shape={'rectangle'}>
          <Text style={styles.text}>Text4</Text>
        </TourGuideZone>
        <TourGuideZone zone={5} shape={'circle'}>
          <Text style={styles.text}>Text5</Text>
        </TourGuideZone>
      </View>
      {Platform.OS !== 'web' ? (
        <TourGuideZoneByPosition
          zone={1}
          shape={'circle'}
          isTourGuide
          top={250}
          left={50}
          width={64}
          height={64}
        />
      ) : null}
    </View>
  )
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#fff',
    alignItems: 'center',
    paddingTop: 40,
  },
  title: {
    fontSize: 24,
    textAlign: 'center',
  },
  profilePhoto: {
    width: 140,
    height: 140,
    borderRadius: 70,
    marginVertical: 20,
  },
  middleView: {
    flex: 1,
    alignItems: 'center',
  },
  button: {
    backgroundColor: '#2980b9',
    paddingVertical: 10,
    paddingHorizontal: 15,
    margin: 2,
  },
  buttonText: {
    color: 'white',
    fontSize: 16,
  },
  row: {
    width: '100%',
    padding: 15,
    flexDirection: 'row',
    justifyContent: 'space-between',
  },
  text: {
    fontSize: 20,
  }
})

```

## 2. Link

The HarmonyOS implementation of this library depends on the native code from @react-native-oh-tpl/react-native-svg. If this library is included into your HarmonyOS application, there is no need to include it again; you can skip the steps in this section and use it directly. 

If it is not included, follow the guide provided in [@react-native-oh-tpl/react-native-svg](https://gitcode.com/OpenHarmony-RN/usage-docs/blob/master/en/react-native-svg-capi.md#link) to add it to your project.

## 3. Constraints

### 3.1. Compatibility

To use this repository, you need to use the correct React-Native and RNOH versions. In addition, you need to use DevEco Studio and the ROM on your phone.

1. RNOH: 0.72.27; SDK: HarmonyOS 5.1.1 Release SDK; IDE: DevEco Studio 5.1.1 Release; ROM: 5.0.1.120;
2. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
3. RNOH: 0.82.1; SDK: HarmonyOS 6.0.1 Release SDK; IDE: DevEco Studio 6.0.1 Release; ROM:6.0.0.328 SP52;

## 4. Properties

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

### 4.1. TourGuideProvider
| Name | Description | Type | Required | Platform | HarmonyOS Support  |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| tooltipComponent  | Tooltip component | React.ComponentType<TooltipProps>  | NO | ALL      | YES |
| tooltipStyle  | Tooltip style | StyleProp<ViewStyle>  | NO | ALL      | YES |
| labels  | Button labels shown in the tooltip (skip, previous, next, finish) | Labels | NO | ALL      | YES |
| startAtMount  | Whether to start the tour automatically when mounted; if a string is provided, it starts the corresponding tour as the tourKey | boolean/string | NO | ALL      | YES |
| androidStatusBarVisible  | Whether the Android status bar is visible | boolean | NO | Android      | NO |
| backdropColor  | Backdrop color | string | NO | ALL      | YES |
| verticalOffset | Vertical offset | number | NO | ALL      | YES |
| wrapperStyle  | Wrapper style | StyleProp<ViewStyle> | NO | ALL      | YES |
| maskOffset  | Offset around the highlighted area | number | NO | ALL      | YES |
| borderRadius  | Corner radius when the shape is rectangle | number | NO | ALL      | YES |
| animationDuration  | Animation duration | number | NO | ALL      | YES |
| children  | React.ReactNode component(s) | React.ReactNode | YES | ALL      | YES |
| dismissOnPress  | Whether to display a tappable dismiss area | boolean | NO | ALL      | YES |
| preventOutsideInteraction  | Prevent default interactions outside the tour area | boolean | NO | ALL      | YES |

### 4.2. TourGuideZone
| Name | Description | Type | Required | Platform | HarmonyOS Support  |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| zone  | A positive number indicating the order of the step in the full tour flow | number  | YES | ALL      | YES |
| tourKey  | Unique key of the tour flow, used to distinguish multiple independent tour flows; defaults to `_default` | string  | NO | ALL      | YES |
| isTourGuide  | If false, returns children directly without wrapping | boolean  | NO | ALL      | YES |
| text  | Text shown in the tooltip | string  | NO | ALL      | YES |
| shape  | Highlight shape | Shape  | NO | ALL      | YES |
| maskOffset  | Offset around the highlighted area | number  | NO | ALL      | YES |
| borderRadius  | Corner radius when the shape is rectangle | number  | NO | ALL      | YES |
| children  | React.ReactNode component(s) | React.ReactNode  | NO | ALL      | YES |
| style  | Style | StyleProp<ViewStyle>  | NO | ALL      | YES |
| keepTooltipPosition  | Keep tooltip position fixed | boolean  | NO | ALL      | YES |
| tooltipBottomOffset  | Distance between the tooltip and the bottom of the container | number  | NO | ALL      | YES |
| borderRadiusObject  | Corner radius settings for the highlighted mask area | BorderRadiusObject  | NO | ALL      | YES |

### 4.3. Tooltip
| Name | Description | Type | Required | Platform | HarmonyOS Support  |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| isFirstStep  | Whether this is the first step | boolean  | NO | ALL      | YES |
| isLastStep  | Whether this is the last step | boolean  | NO | ALL      | YES |
| currentStep  | Current step | IStep  | YES | ALL      | YES |
| labels  | Button labels shown in the tooltip (skip, previous, next, finish) | Labels  | NO | ALL      | YES |
| handleNext  | Function to handle moving to the next step | Function  | NO | ALL      | YES |
| handlePrev  | Function to handle moving to the previous step | Function  | NO | ALL      | YES |
| handleStop  | Function to handle stopping the tour | Function  | NO | ALL      | YES |

### 4.4. TourGuideZoneByPosition
| Name | Description | Type | Required | Platform | HarmonyOS Support  |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| zone  | A positive number indicating the order of the step in the full tour flow | number  | YES | ALL      | YES |
| tourKey  | Unique key of the tour flow; defaults to `_default` | string  | NO | ALL      | YES |
| isTourGuide  | If false, returns children directly without wrapping | boolean  | NO | ALL      | YES |
| top  | Distance from the top | number/string  | NO | ALL      | YES |
| left  | Distance from the left | number/string  | NO | ALL      | YES |
| right  | Distance from the right | number/string  | NO | ALL      | YES |
| bottom  | Distance from the bottom | number/string  | NO | ALL      | YES |
| width  | Width of the highlighted mask area | number/string  | NO | ALL      | YES |
| height  | Height of the highlighted mask area | number/string  | NO | ALL      | YES |
| shape  | Highlight shape | Shape  | NO | ALL      | YES |
| borderRadiusObject  | Corner radius settings for the highlighted mask area | BorderRadiusObject  | NO | ALL      | YES |
| containerStyle  | Style of the mask wrapper layer | StyleProp<ViewStyle>  | NO | ALL      | YES |
| keepTooltipPosition  | Keep tooltip position fixed | boolean  | NO | ALL      | YES |
| tooltipBottomOffset  | Distance between the tooltip and the bottom of the container | number  | NO | ALL      | YES |
| text  | Text shown in the tooltip | string  | NO | ALL      | YES |

### 4.5. useTourGuideController
| Name | Description | Type | Required | Platform | HarmonyOS Support  |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| start  | Start the tour | Function  | YES | ALL      | YES |
| stop  | Stop the current tour | Function  | NO | ALL      | YES |
| eventEmitter  | Event emitter | Function/undefined  | YES | ALL      | YES |
| getCurrentStep  | Get the mask/tooltip current step component | Function/undefined  | YES | ALL      | YES |
| canStart  | Whether the tour can start | boolean/undefined  | YES | ALL      | YES |
| tourKey  | Tour key | string  | YES | ALL      | YES |
| TourGuideZone  | Tour guide zone component | Function  | YES | ALL      | YES |
| TourGuideZoneByPosition  | Positioned tour guide zone component | Function  | YES | ALL      | YES |

### 4.6. TourGuideContext

Use useContext(TourGuideContext) to access and control the tour flow directly.

| Name | Description | Type | Required | Platform | HarmonyOS Support  |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| start  | Start the tour for the specified tourKey | Function | - | ALL      | YES |
| stop  | Stop the tour for the specified tourKey | Function | - | ALL      | YES |
| canStart  | Startable status for each tourKey | Object | - | ALL      | YES |
| setTourKey  | Switch the current tourKey | Function | - | ALL      | YES |
| registerStep  | Dynamically register a step | Function | - | ALL      | YES |
| unregisterStep  | Dynamically unregister a step | Function | - | ALL      | YES |
| getCurrentStep  | Get the current step of the specified tourKey | Function | - | ALL      | YES |
| eventEmitter  | Event emitters for each tourKey | Object | - | ALL      | YES |

### 4.7. IStep

Data structure of a step, describing each step in the tour.

| Name | Description | Type | Required | Platform | HarmonyOS Support  |
| ---- | ----------- | ---- | -------- | -------- | ------------------ |
| name  | Unique name identifier of the step | string  | YES | ALL      | YES |
| order  | Order of the step | number  | YES | ALL      | YES |
| visible  | Whether this step participates in the tour flow | boolean  | NO | ALL      | YES |
| target  | Measured target object corresponding to this step | any  | YES | ALL      | YES |
| text  | Text content displayed in the tooltip | string  | YES | ALL      | YES |
| shape  | Shape of the highlighted area | Shape  | NO | ALL      | YES |
| maskOffset  | Offset around the highlighted area | number  | NO | ALL      | YES |
| borderRadius  | Corner radius of rectangular highlight area | number  | NO | ALL      | YES |
| keepTooltipPosition  | Whether to keep tooltip position unchanged when switching steps | boolean  | NO | ALL      | YES |
| tooltipBottomOffset  | Additional Y-axis offset of the tooltip | number  | NO | ALL      | YES |
| borderRadiusObject  | Per-corner radius settings | BorderRadiusObject  | NO | ALL      | YES |

### 4.8. Type Definitions

#### 4.8.1 Shape
| Value | Description |
|---|---|
| circle | Circular highlight; the previous step highlight disappears when switching steps |
| rectangle | Rectangular highlight; the previous step highlight disappears when switching steps |
| circle_and_keep | Circular highlight; keeps the previous step highlight when switching steps (up to 2 highlights at the same time) |
| rectangle_and_keep | Rectangular highlight; keeps the previous step highlight when switching steps (up to 2 highlights at the same time) |

#### 4.8.2 Labels

| Field | Type | Description |
|---|---|---|
| skip | string | Text of the Skip button |
| previous | string | Text of the Previous button |
| next | string | Text of the Next button |
| finish | string | Text of the Finish button |

#### 4.8.3 BorderRadiusObject

| Field | Type | Description |
|---|---|---|
| topLeft | number | Radius of the top-left corner |
| topRight | number | Radius of the top-right corner |
| bottomRight | number | Radius of the bottom-right corner |
| bottomLeft | number | Radius of the bottom-left corner |

#### 4.8.4 eventEmitter

| Method | Type | Description |
|---|---|---|
| on | Function | Register an event listener |
| off | Function | Remove an event listener |
| emit | Function | Emit an event |

Built-in events: start (tour starts), stop (tour stops), and stepChange (step switch). Custom events are also supported.

## 5. Known Issues

## 6. Others

## 7. License

This project is licensed under [The MIT License (MIT)](https://github.com/xcarpentier/rn-tourguide/blob/master/LICENSE).
