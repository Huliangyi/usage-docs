# Document Template: v0.4.1

# <center>react-native-svg(CAPI)</center>

This project is based on [react-native-svg](https://github.com/software-mansion/react-native-svg).

| Third-party Library Name | Third-party Library Version | Release Information | Supported RN Version | Autolink | Compilation API Version | Community Baseline Version | npm Address |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-svg | ~15.12.1 | [Gitcode Releases](https://gitcode.com/openharmony-sig/rntpc_react-native-svg/releases) | 0.77.* | No | API15+ | 15.12.0 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-svg) |

## Introduction

react-native-svg is the standard, cross-platform, natively rendered SVG (Scalable Vector Graphics) library in the React Native ecosystem, used to directly draw vector graphics, icons, charts, and animations within the app — with no distortion on scaling, small file size, and dynamic color changes.<br/>

## Download and Installation

Projects using the RNOH0.61 framework need to be configured according to this document. RNOH0.61 Framework Guidance Document: https://gitcode.com/CPF-RN/usage-docs/blob/br_rnoh0.61/en/rnoh0.61_usage.md

Enter the project directory and input the following commands:

**npm**

```bash
npm install react-native-svg@15.12.0
npm install @react-native-ohos/react-native-svg
```

**yarn**

```bash
yarn add react-native-svg@15.12.0
yarn add @react-native-ohos/react-native-svg
```
## Link

|                                      | Supports Autolink | RN Framework Version |
|--------------------------------------|-----------------|------------|
| ~15.12.1             |  No              |  0.77     |

Projects using Autolink need to configure according to this document. Autolink framework guide: https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/en/Autolinking.md

First, use DevEco Studio to open the HarmonyOS project `harmony`.

### 1. Overrides RN SDK

To make the project depend on the same version of the RN SDK, add the overrides field in the `oh-package.json5` at the project root directory, pointing to the RN SDK version required. The replacement version can be a specific version number, a fuzzy version, or a locally existing HAR package or source directory.

For more details, refer to the [official documentation](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides-V5/ide-oh-package-json5-V5#zh-cn_topic_0000001792256137_overrides)

```json
{
  "overrides": {
    "@rnoh/react-native-openharmony": "^0.72.38" // ohpm online version
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony.har" // path to local har package
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony" // path to source code
  }
}
```

### 2. Importing Native Code

There are two methods:

- Import via har package;
- Link source code directly.

Method 1: Import via har package (recommended)

> [!TIP] The har package is located in the `harmony` folder of the third-party library installation path.

Open `entry/oh-package.json5` and add the following dependency

```json
"dependencies": {
    "@react-native-ohos/react-native-svg": "file:../../node_modules/@react-native-ohos/react-native-svg/harmony/svg.har"
  }
```

Click the `sync` button in the upper right corner

Or execute in the command line terminal:

```bash
cd entry
ohpm install
```

Method 2: Link source code directly

> [!TIP] For direct source code linking, please refer to [Direct Source Code Linking Guide](/link-source-code.md)

### 3. Configure CMakeLists and Import SVGPackage

> [!TIP] Required for version v15.0.2 and above

Open `entry/src/main/cpp/CMakeLists.txt` and add:

```diff
+ set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")

# RNOH_BEGIN: manual_package_linking_1
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-svg/src/main/cpp" ./svg)
# RNOH_END: manual_package_linking_1

# RNOH_BEGIN: manual_package_linking_2
+ target_link_libraries(rnoh_app PUBLIC rnoh_svg)
# RNOH_END: manual_package_linking_2
```

Open `entry/src/main/cpp/PackageProvider.cpp` and add:

```diff
#include "RNOH/PackageProvider.h"
#include "generated/RNOHGeneratedPackage.h"
+ #include "SVGPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
        std::make_shared<RNOHGeneratedPackage>(ctx),
+       std::make_shared<SVGPackage>(ctx),
    };
}
```

### 4. Import SvgPackage on the ArkTS Side

Open `entry/src/main/ets/RNPackagesFactory.ts` and add:

```diff
  ...
+ import { SvgPackage } from '@react-native-ohos/react-native-svg/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
+   new SvgPackage(ctx),
  ];
}
```

### Running

Click the `sync` button in the upper right corner

Or execute in the command line terminal:

```bash
cd entry
ohpm install
```

Then compile and run.

### Import and Register Font Files on the ArkTS Side (Optional, this module always requires manual configuration)

> [!TIP] This item is optional; only required when using the Text component's fontFamily property to specify a font.

Step 1:
    Copy font files to the `entry/src/main/resources/rawfile/assets/fonts` directory (if using external font files, copy the *.ttf files here)

Step 2:
    Open `entry/src/main/ets/pages/Index.ets` and add the following code


    const fonts: Record<string, Resource> = {
        "Noto Sans Pau Cin Hau": $rawfile("assets/fonts/Noto Sans Pau Cin Hau.ttf") ,
        "NotoSansVai-Regular": $rawfile("assets/fonts/NotoSansVai-Regular.ttf") ,
        "HarmonyOS_Sans_Condensed_Regular_Italic": $rawfile("assets/fonts/HarmonyOS_Sans_Condensed_Regular_Italic.ttf")
        "HarmonyOS_Sans_Digit_Medium": $rawfile("assets/fonts/HarmonyOS_Sans_Digit_Medium.ttf")
    }
    
    @Entry
    @Component
    struct Index {
        //...
        build() {
            Column(){
                //...
    
                // Register font files
                RNApp({
                rnInstanceConfig: {
                    //...
                    fontResourceByFontFamily: fonts
                },
                //...
            }
            
        }
        //...
    }

## Constraints and Limitations

### Compatibility

This document has been verified with the following versions:

1. RNOH: 0.61; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

## Usage Example

The following code demonstrates the basic usage of this library:

> [!WARNING] When using, the import library name is 'react-native-svg'.

```javascript
import React from 'react';
import { StyleSheet,SafeAreaView } from 'react-native';
import { Svg,Path } from 'react-native-svg';

export default function App() {
  return (
    <SafeAreaView style={styles.container}>
      <Svg width="100" height="100">
        <Path d="M90 0 L0 180 L180 180 Z" fill="red" />
      </Svg>
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  container: {
    flex:1,
    backgroundColor: 'grey',
  },
});
```

## Usage Instructions

### Pattern, Rect Usage
```javascript
import {Pattern, Rect} from 'react-native-svg';

const MyPattern = () => {
  return (
    <Pattern id="myPattern" patternUnits="userSpaceOnUse" width="30" height="6">
      <Rect x={0} y={0} height={4} width={30} rx={2} ry={2} fill={'#D38600'} />
    </Pattern>
  );
};
```

### G, Circle Usage
```javascript
import {G, Circle, Pattern, Rect} from 'react-native-svg';

const SvgCompont = () => {
  return (
    <G id="shape">
      <Circle cx="100" cy="100" r="50" stroke="black" />
    </G>
  );
};
```

### Pattern, Rect Usage
```javascript
import {Pattern, Rect} from 'react-native-svg';
import {useState} from 'react';

const MyPattern = () => {
  return (
    <Pattern id="myPattern" patternUnits="userSpaceOnUse" width="30" height="6">
      <Rect x={0} y={0} height={4} width={30} rx={2} ry={2} fill={'#D38600'} />
    </Pattern>
  );
};
```

### Stop, LinearGradient Usage
```javascript
import {Stop, LinearGradient} from 'react-native-svg';
areaGradientComponent: () => (
	<LinearGradient id="ggrd" x1="0" y1="0" x2={'0'} y2={'1'}>
		<Stop offset="0" stopColor={'blue'} />
		<Stop offset="1" stopColor={'yellow'} />
	</LinearGradient>
),
```

### Svg, Circle Usage
```javascript
import Svg, {Circle, Text as SvgText} from 'react-native-svg';
<Svg
  key={index}
  width={innerComponentWidth}
  height={innerComponentHeight}>
  <Circle
	cx={innerComponentWidth / 2}
	cy={innerComponentHeight / 2}
	r={
	  (Math.min(innerComponentWidth, innerComponentHeight) /
		2) *
	  0.8
	}
	fill="rgba(255,255,255,0.7)"
	stroke="gray"
	strokeWidth={1}
  />
</Svg>

...

externalLabelComponent={item => (
  <SvgText>{item?.label}</SvgText>
)}
				
externalLabelComponent2={
  isExternalLabelComponent
	? item => <SvgText>{item?.icon}</SvgText>
	: undefined
}

```

### Path Usage
```javascript
import {Svg,Path,Circle} from 'react-native-svg';
pieInnerComponent: () => {
  return (
	<Path
	  strokeLinecap="round"
	  stroke="red"
	  strokeWidth="8"
	  d="M5 8 l40 0"
	/>
  );
},
```

## Interface Description

For detailed information, see [react-native-svg documentation](https://github.com/software-mansion/react-native-svg/blob/main/USAGE.md)

> [!TIP] The "Platform" column indicates the platforms supported by this property in the original third-party library.

> [!TIP] The "HarmonyOS Support" column indicates whether the HarmonyOS platform supports this property: "yes" means supported, "no" means not supported, and "partially" means partially supported. Usage is consistent across platforms, with effects matching iOS or Android.

**Svg**: Parent component for drawing components

| Name                           | Type          | Required          | Platform   | HarmonyOS Support    | Description |
| :-----------------: | :------------------: | :-------------: | :------: | :------: | :---------------: |
| width | number| string | Yes | All | Yes | Component width |
| height | number| string | Yes | All | Yes | Component height |
| viewBox | string | No | All | Yes | Component viewport |
| color | string | No | All | Yes | Color |
| title | string | No | All | Yes | Component title |
| preserveAspectRatio | string | No | All | Yes | Whether to force uniform scaling |
| style | object | No | All | Yes | Controls the visual appearance and layout of the component |

**G**: Container for grouping other SVG elements

| Name                           | Type          | Required          | Platform   | HarmonyOS Support    | Description |
| :-----: | :---------: | :-------------: | -------- | -------- | ----------------- |
| opacity | number| string | No | All | Yes | Opacity |

**Path**: Path drawing component, generates closed custom shapes based on drawing paths

| Name                           | Type          | Required          | Platform   | HarmonyOS Support    | Description |
| :-----: | :------------------: | :----: | -------- | -------- | ----------------- |
| d | string | Yes | All | Yes | Path drawing command string |
| opacity | number | No | All | Yes | Opacity |

**Rect**: Rectangle drawing component, generates rectangular shapes based on corner position, width, and height

| Name                           | Type          | Required          | Platform   | HarmonyOS Support    | Description |
| :-----: | :---------------: | :-------------: | -------- | -------- | ----------------- |
| x | number| string | No | All | Yes | Translation distance on the x-axis |
| y | number| string | No | All | Yes | Translation distance on the y-axis |
| width | number| string | Yes | All | Yes | Element width |
| height | number| string | Yes | All | Yes | Element height |
| rx | number| string | No | All | Yes | Defines the radius on the x-axis |
| ry | number| string | No | All | Yes | Defines the radius on the y-axis |
| opacity | number| string | No | All | Yes | Opacity |

**Image**: Image element, supports JPEG, PNG formats

> [!WARNING]
>
> Note: Image depends on SDK and ROM version Canary3 Sp2 or above.

| Name       | Type          | Required          | Platform   | HarmonyOS Support    | Description |
| :--------: | :-------------: | :-------------: | -------- | -------- | -------------- |
| x | number| string | No | All | Yes | Translation distance on the x-axis |
| y | number| string | No | All | Yes | Translation distance on the y-axis |
| width | number| string | Yes | All | Yes | Element width |
| height | number| string | Yes | All | Yes | Element height |
| href | source| string | Yes | All | Yes | Image resource reference |
| xlinkHref | RNImageProps ['source'] | string | No | All | Yes | URL specifying the image to embed |
| preserveAspectRatio | string | No | All | Yes | Controls how the image aspect ratio is maintained within the given container size |
| opacity | source| string | No | All | Yes | Opacity |

**Circle**: Circle drawing component, generates circular shapes based on center point and radius

| Name       | Type          | Required          | Platform   | HarmonyOS Support    | Description |
| :-----: | :-------------------: | :-------------: | -------- | -------- | ----------------- |
| r | number| string | Yes | All | Yes | Circle radius |
| cx | number| string | No | All | Yes | Circle center translation on the x-axis |
| cy | number| string | No | All | Yes | Circle center translation on the y-axis |
| opacity | number | No | All | Yes | Opacity |

**Polygon**: Polygon drawing component, creates shapes with at least three sides

| Name       | Type          | Required          | Platform   | HarmonyOS Support    | Description |
| :-----: | :----------------------------: | :------------: | -------- | -------- | ----------------- |
| points | string| array | Yes | All | Yes | Defines the x and y coordinates of each polygon corner |
| opacity | number | No | All | Yes | Opacity |

**Polyline**: Polyline component, creates a trajectory composed of line segments

| Name       | Type          | Required          | Platform   | HarmonyOS Support    | Description |
| :-----: | :------------------------------: | :------------: | -------- | -------- | ----------------- |
| points | string| array | Yes | All | Yes | Defines the x and y coordinates of each polyline endpoint |
| opacity | number | No | All | Yes | Opacity |

**Defs**: Container for grouping other SVG elements

> Note: This component has no attributes

| Name       | Type          | Required          | Platform   | HarmonyOS Support    | Description |
| :--: | :---------: | :--: | -------- | -------- | ----------------- |
|  /   |      Yes      |  /   | /        | All      | /                |

**LinearGradient**: Used to define a linear gradient

| Name       | Type          | Required          | Platform   | HarmonyOS Support    | Description |
| :---------------: | :------------------------------------: | :-------------------------------------: | -------- | -------- | ----------------- |
| x1 | number| string | No | All | Yes | Translation distance on the x-axis |
| y1 | number| string | No | All | Yes | Translation distance on the y-axis |
| x2 | number| string | No | All | Yes | Translation distance on the x-axis |
| y2 | number| string | No | All | Yes | Translation distance on the y-axis |
| gradientUnits | 'userSpaceOnUse' | 'objectBoundingBox' | No | All | Yes | Specifies the coordinate system used by element attributes |
| gradientTransform | ColumnMajorTransformMatrix | string | No | All | Yes | Specifies the transformation from the element's current coordinate system to the target coordinate system |

**RadialGradient**: Used to define a radial gradient

> [!WARNING]
>
> Note: RadialGradient depends on SDK and ROM version Canary3 Sp2 or above.

| Name       | Type          | Required          | Platform   | HarmonyOS Support    | Description |
| :---------------: | :------------------------------------: | :-------------------------------------: | -------- | -------- | ----------------- |
| fx | number| string | No | All | Yes | x-axis coordinate of the start circle |
| fy | number| string | No | All | Yes | y-axis coordinate of the start circle |
| rx | number| string | No | All | Yes | x-axis radius of the end ellipse |
| ry | number| string | No | All | Yes | y-axis radius of the end ellipse |
| cx | number| string | No | All | Yes | x-axis coordinate of the end circle |
| cy | number| string | No | All | Yes | y-axis coordinate of the end circle |
| r | number| string | No | All | Yes | Radius of the end circle |
| gradientUnits | 'userSpaceOnUse' | 'objectBoundingBox' | No | All | Yes | Specifies the coordinate system used by element attributes |
| gradientTransform | ColumnMajorTransformMatrix | string | No | All | Yes | Specifies the transformation from the element's current coordinate system to the target coordinate system |

**Stop**: Defines a color stop on the gradient

| Name       | Type          | Required          | Platform   | HarmonyOS Support    | Description |
| :---------: | :------------: | :----: | -------- | -------- | ----------------- |
| stopColor | string | No | All | Yes | Gradient color |
| stopOpacity | string | No | All | Yes | Gradient color opacity |
| offset | string | No | All | Yes | Gradient color relative position |

**Mask**: Defines an alpha mask for compositing the current object into the background

| Name       | Type          | Required          | Platform   | HarmonyOS Support    | Description |
| :--------------: | ------------------------- | ---------- | -------- | -------- | :---------------: |
| id | string | No | All | Yes | Unique identifier |
| x | NumberProp | No | All | Yes | Top-left corner x-coordinate |
| y | NumberProp | No | All | Yes | Top-left corner y-coordinate |
| width | NumberProp | No | All | Yes | Element width |
| height | NumberProp | No | All | Yes | Element height |
| maskUnits | TMaskUnits | No | All | Yes | Defines the coordinate system for x, y, width, height; default is objectBoundingBox, can use objectBoundingBox|userSpaceOnUse |
| maskContentUnits | TMaskUnits | No | All | Yes | Defines the coordinate system for content; default is userSpaceOnUse, can use objectBoundingBox|userSpaceOnUse |

**Use**: Reuses SVG elements

| Name       | Type          | Required          | Platform   | HarmonyOS Support    | Description |
| :-------: | :-------------------: | :-------------: | -------- | -------- | ----------------- |
| x | number| string | No | All | Yes | Translation distance on the x-axis |
| y | number| string | No | All | Yes | Translation distance on the y-axis |
| width | number| string | No | All | Yes | Element width |
| height | number| string | No | All | Yes | Element height |
| href | source| string | Yes | All | Yes | Image resource reference |
| xlinkHref | string | No | All | Yes | Specifies a URI pointing to an element defined in the SVG document |
| opacity | number| string | No | All | Yes | Opacity |

**Ellipse**: Ellipse drawing component, based on a center coordinate and its x and y radius

| Name       | Type          | Required          | Platform   | HarmonyOS Support    | Description |
| :-----: | :-------------------: | :-------------: | -------- | -------- | ----------------- |
| cx | number| string | No | All | Yes | Circle center translation on the x-axis |
| cy | number| string | No | All | Yes | Circle center translation on the y-axis |
| rx | number| string | No | All | Yes | Defines the radius on the x-axis |
| ry | number| string | No | All | Yes | Defines the radius on the y-axis |
| opacity | number| string | No | All | Yes | Opacity |

**ClipPath**: Defines a clipping path that can be used as the clipPath attribute value of other elements

| Name       | Type          | Required          | Platform   | HarmonyOS Support    | Description |
| :--: | :---------: | :--: | -------- | -------- | ----------------- |
| id | string | No | All | Yes | Unique identifier of the element. |

**Marker**: Used to add markers on drawing components

| Name       | Type          | Required          | Platform   | HarmonyOS Support    | Description |
| :-----------------: | :----------------------------------------------------: | :-------------: | -------- | -------- | ----------------- |
| id | string | Yes | All | Yes | Assigns a unique name to the element |
| viewBox | string | No | All | Yes | Position and size of the viewport in user space |
| refX | number| string | No | All | Yes | x-coordinate of the marker reference point |
| refY | number| string | No | All | Yes | y-coordinate of the marker reference point |
| markerUnits | string | No | All | Yes | Coordinate system of markerWidth and markerHeight attributes and the marker content |
| orient | string | No | All | Yes | How the marker rotates when placed at the corresponding position on the shape |
| markerWidth | number| string | No | All | Yes | Width of the marker's viewport |
| markerHeight | number| string | No | All | Yes | Height of the marker's viewport |

**Pattern**: Used to define a graphic object that can be referenced to tile and redraw the graphic object to cover a certain area.

| Name       | Type          | Required          | Platform   | HarmonyOS Support    | Description |
| :-----------------: | :-----------------------------------------------------------------------: | :-------------: | -------- | -------- | ----------------- |
| id | string | No | All | Yes | Assigns a unique name to the element |
| x | number| string | No | All | Yes | x-coordinate of the marker reference point |
| y | number| string | No | All | Yes | y-coordinate of the marker reference point |
| width | number| string | No | All | Yes | Width of the marker's viewport |
| height | number| string | No | All | Yes | Height of the marker's viewport |
| patternUnits | string | No | All | Yes | Indicates which coordinate system the pattern element's geometry attributes use. |
| patternContentUnit | string | No | All | Yes | Indicates which coordinate system the pattern element's geometry attributes use. |
| patternTransform | string | No | All | Yes | Defines a list of transformations applied to pattern tiles |
| viewBox | string | No | All | Yes | Defines the position and size of the viewport in user space |
| preserveAspectRatio | string | No | All | Yes | Indicates how an element with a viewBox providing a given aspect ratio must adapt to a viewport with a different aspect ratio. |

**Symbol**: Used to define a graphic template object that can be instantiated with a <use> element

| Name       | Type          | Required          | Platform   | HarmonyOS Support    | Description |
| :-----------------: | :--------------------------: | :-------------: | -------- | -------- | ----------------- |
| id | string | Yes | All | Yes | Assigns a unique name to the element |
| viewBox | string | No | All | Yes | Defines the position and size of the viewport in user space |
| preserveAspectRatio | string | No | All | Yes | Indicates how an element with a viewBox providing a given aspect ratio must adapt to a viewport with a different aspect ratio. |

**Line**: SVG basic shape for creating a line connecting two points.

| Name       | Type          | Required          | Platform   | HarmonyOS Support    | Description |
| :-----: | :--------------: | :-------------: | -------- | -------- | ----------------- |
| x1 | number| string | No | All | Yes | Start point of the line on the x-axis |
| y1 | number| string | No | All | Yes | Start point of the line on the y-axis |
| x2 | number| string | No | All | Yes | End point of the line on the x-axis |
| y2 | number| string | No | All | Yes | End point of the line on the y-axis |
| opacity | number| string | No | All | Yes | Opacity |

**Text**: Draws graphic elements composed of text

| Name       | Type          | Required          | Platform   | HarmonyOS Support    | Description |
| :--------: | :------------------------------: | :-------------: | -------- | -------- | ----------------- |
| x | number|string | No | All | Yes | x-coordinate of the text baseline start point |
| y | number|string | No | All | Yes | y-coordinate of the text baseline start point |
| dx | number|string | No | All | Yes | Horizontally moves the text position from the previous text element |
| dy | number| string | No | All | Yes | Vertically moves the text position from the previous text element |
| rotate | array | No | All | Yes | Rotates the direction of each individual glyph |
| opacity | number | No | All | Yes | Opacity |
| inlineSize | number | No | All | No | Horizontal or vertical size |
| alignmentBaseline| string | NO | ALL | Yes | Specifies the alignment baseline of the text |
| baselineShift | number| string | No | All | Yes | Sets vertical position adjustment |
| lengthAdjust | string | No | All | Yes | Adjusts text to fit specific layout constraints |
| textLength | number | No | All | Yes | Specifies the length at which the text should be rendered |

**TSpan**: Draws text or sub-text within Text

| Name       | Type          | Required          | Platform   | HarmonyOS Support    | Description |
| :--------: | :------------------------------: | :-------------: | -------- | -------- | ----------------- |
| x | number|string | No | All | Yes | x-coordinate of the text baseline start point |
| y | number|string | No | All | Yes | y-coordinate of the text baseline start point |
| dx | number|string | No | All | Yes | Horizontally moves the text position from the previous text element |
| dy | number| string | No | All | Yes | Vertically moves the text position from the previous text element |
| rotate | array | No | All | Yes | Rotates the direction of each individual glyph |
| opacity | number | No | All | Yes | Opacity |
| inlineSize | number | No | All | Yes | Horizontal or vertical size |

**TextPath**: To render text along a path shape, enclose the text in a TextPath element with an href attribute referencing a Path element.

| Name       | Type          | Required          | Platform   | HarmonyOS Support    | Description |
| :---------: | :--------------------------------: | :-------------: | -------- | -------- | ----------------- |
| href | string | No | All | No | URL of the path or basic shape used to render text |
| xlinkHref | string | No | All | No | URL of the path or basic shape used to render text |
| method | string | No | All | No | Method for rendering individual glyphs along the path |
| spacing | string | No | All | No | Spacing between drawn characters |
| side | string | No | All | No | Which side of the path the text should be rendered on |
| midLine | string | No | All | No | Midline |
| startOffset | number| string | No | All | No | Offset at which text begins to be drawn along the path |

**SvgAst**: Renders SVG by passing an AST

| Name       | Type          | Required          | Platform   | HarmonyOS Support    | Description |
| :------: | :--------------------------: | :------: | :------: | :------: | :---------------: |
| ast | JsxAST | Yes | All | Yes | AST tree obtained by parsing an SVG string |
| override | object | No | All | Yes | Override SVG styles, such as width and height |

**SvgFromUri**: Renders SVG by passing a URI address

| Name       | Type          | Required          | Platform   | HarmonyOS Support    | Description |
| :------: | :-------------------: | :------: | :------: | :------: | :---------------: |
| uri | string | Yes | All | Yes | SVG resource address |
| override | object | No | All | Yes | Override SVG styles, such as width and height |

**SvgFromXml**: Renders SVG by passing a string

| Name       | Type          | Required          | Platform   | HarmonyOS Support    | Description |
| :------: | :-------------------: | :------: | :------: | :------: | :---------------: |
| xml | string | Yes | All | Yes | SVG code string |
| override | object | No | All | Yes | Override SVG styles, such as width and height |

**SvgXml**: Renders SVG by passing a string

| Name       | Type          | Required          | Platform   | HarmonyOS Support    | Description |
| :------: | :-------------------: | :------: | :------: | :------: | :---------------: |
| xml | string | Yes | All | Yes | SVG code string |
| override | object | No | All | Yes | Override SVG styles, such as width and height |

**SvgUri**: Renders SVG by passing a URI address

| Name       | Type          | Required          | Platform   | HarmonyOS Support    | Description |
| :------: | :-------------------: | :------: | :------: | :------: | :---------------: |
| uri | string | Yes | All | Yes | SVG resource address |
| override | object | No | All | Yes | Override SVG styles, such as width and height |
| onError | function | No | All | Yes | Triggered on error |
| onLoad | function | No | All | Yes | Triggered on successful load |
| fallback | function | No | All | Yes | Element shown during loading |

**ForeignObject**: Allows nesting non-SVG content into SVG

| Name       | Type          | Required          | Platform   | HarmonyOS Support    | Description |
| :----: | :---------------: | :-------------: | -------- | -------- | ----------------- |
| x | number| string | No | All | Yes | Translation distance on the x-axis |
| y | number| string | No | All | Yes | Translation distance on the y-axis |
| width | number| string | No | All | Yes | Element width |
| height | number| string | No | All | Yes | Element height |
| SvgNodeCommonProps.opacity | number | No | All | Yes | Sets opacity |
| SvgNodeCommonProps.matrix | Array<number> | No | All | Yes | Sets transform animation |
| SvgNodeCommonProps.mask | string | No | All | Yes | Specifies using Mask element for masking effect |
| SvgNodeCommonProps.clipPath| string | No | All | Yes | Specifies and associates a clip path |
| SvgNodeCommonProps.clipRule| string | No | All | Yes | Sets the clip rule |
| SvgRenderableCommonProps | object | No | All | No | Object |
| SvgGroupCommonProps | object | No | All | No | Object |

**Common Props**:

Common props component attribute support on HarmonyOS side

| Name       | Type   | Default      | Required          | Platform   | HarmonyOS Support    | Tag Support Description | Description |
| :--------------: | :-----------------------------------------: | :---------: | :-------: | :------: | :------: | :------:  | :------:  |
| fill                  | string             | #000     | No       | All      | Yes  | Circle, Ellipse, G, Path, Polygon, Polyline, Rect, Svg, TSpan, Text | Sets the fill area color                                               |
| fillOpacity           | number             | 1        | No       | All      | Yes  | Circle, Ellipse, G, Path, Polygon, Polyline, Rect, Svg, TSpan, Text | Sets the fill area opacity                                             |
| fillRule              | number             | 1        | No       | All      | Yes  | Path, Polygon, Polyline                                      | Sets the fill rule                                                   |
| clipRule              | string             | evenodd  | No       | All      | Yes  | Path                                                         | Sets the clip rule                                                   |
| clipPath              | string             | none     | No       | All      | Yes  | Rect                                                         | Specifies and associates a clip path                                         |
| stroke                | string             | none     | No       | All      | Yes  | Circle, Ellipse, G, Line, Path, Polygon, Polyline, Rect, TSpan, Text | Sets the stroke color; no stroke by default when not set                           |
| strokeWidth           | number             | 1        | No       | All      | Yes  | Circle, Ellipse, G, Line, Path, Polygon, Polyline, Rect, TSpan, Text | Sets the stroke width                                                   |
| strokeOpacity         | number             | 1        | No       | All      | Yes  | Circle, Ellipse, G, Line, Path, Polygon, Polyline, Rect, TSpan, Text | Stroke opacity                                                     |
| strokeDasharray       | number             | none     | No       | All      | Yes  | Circle, Ellipse, G, Line, Path, Polygon, Polyline, Rect, TSpan, Text | Dash pattern used for stroking                                     |
| strokeDashoffset      | number             | 1        | No       | All      | Yes  | Circle, Ellipse, G, Line, Path, Polygon, Polyline, Rect, TSpan, Text | Specifies the distance from the dash pattern to the start of the path                              |
| strokeLinecap         | string             | butt     | No       | All      | Yes  | Line                                                         | Sets the shape at the ends of the path                                             |
| strokeLinejoin        | string             | miter    | No       | All      | Yes  | Path, TSpan, Text                                            | Specifies the shape used at the corners of the path                                     |
| strokeMiterlimit      | number             | 4        | No       | All      | No   |                                                              | Sets the limit on the ratio of miter length to stroke-width                    |
| vectorEffect          | string             | none     | No       | All      | Yes  | Circle, Ellipse, Path, Rect                                  | Specifies the vector effect to use when drawing the object                                 |
| translate             | numberArray        | 0,0      | No       | All      | Yes  | Circle, Ellipse, G, Image, Line, Path, Polygon, Polyline, Rect, TSpan, Text | Sets translation                                                       |
| translateX            | number             | 0        | No       | All      | Yes  | Circle, Ellipse, G, Image, Line, Path, Polygon, Polyline, Rect, TSpan, Text | Sets x-axis translation                                                  |
| translateY            | number             | 0        | No       | All      | Yes  | Circle, Ellipse, G, Image, Line, Path, Polygon, Polyline, Rect, TSpan, Text | Sets y-axis translation                                                  |
| origin                | numberArray        | 0,0      | No       | All      | Yes  | Circle, Ellipse, G, Image, Line, Path, Polygon, Polyline, Rect, TSpan, Text | Changes the origin of an element's transformation                                         |
| originX               | number             | 0        | No       | All      | Yes  | Circle, Ellipse, G, Image, Line, Path, Polygon, Polyline, Rect, TSpan, Text | Changes the x-coordinate of an element's transform origin (invalid alone, requires other properties like rotation) |
| originY               | number             | 0        | No       | All      | Yes  | Circle, Ellipse, G, Image, Line, Path, Polygon, Polyline, Rect, TSpan, Text | Changes the y-coordinate of an element's transform origin (invalid alone, requires other properties like rotation) |
| scale                 | numberArray        | 1,1     | No       | All      | Yes  | Circle, Ellipse, G, Image, Line, Path, Polygon, Polyline, Rect, TSpan, Text | Defines the scale size                                                   |
| scaleX                | number             | 1        | No       | All      | Yes  | Circle, Ellipse, G, Image, Line, Path, Polygon, Polyline, Rect, TSpan, Text | Defines the x-axis scale size                                              |
| scaleY                | number             | 1        | No       | All      | Yes  | Circle, Ellipse, G, Image, Line, Path, Polygon, Polyline, Rect, TSpan, Text | Defines the y-axis scale size                                              |
| rotation              | number             | 0        | No       | All      | Yes  | Circle, Ellipse, G, Image, Line, Path, Polygon, Polyline, Rect, TSpan, Text | Sets the rotation angle                                                   |
| x                     | number             | 0        | No       | All      | Yes  | Circle, Ellipse, G, Image, Line, Path, Polygon, Polyline, Rect, TSpan, Text | Identifies an x-axis coordinate                                              |
| y                     | number             | 0        | No       | All      | Yes  | Circle, Ellipse, G, Image, Line, Path, Polygon, Polyline, Rect, TSpan, Text | Identifies a y-axis coordinate                                              |
| transform<sup>changed in 15.13.0</sup> | string\|TransformArray | - | No | All | Yes | Circle, Ellipse, G, Image, Line, Path, Polygon, Polyline, Rect, TSpan, Text | Defines a list of transformation rules applied to the element and its children; before v15.13.0, transform only supports string type; from v15.13.0 onward, transform supports both string type and Transform Object arrays |
| marker                | string             | -        | No       | All      | Yes  | Line                                                         | Specifies the marker style for all vertices of a path                                     |
| markerStart           | string             | -        | No       | All      | Yes  | Circle, Ellipse, Path, Rect                                  | Specifies the marker style used at the start of the path                                   |
| markerMid             | string             | -        | No       | All      | Yes  | Circle, Ellipse, Rect                                        | Specifies the marker style used at middle vertices of the path                               |
| markerEnd             | string             | -        | No       | All      | Yes  | Circle, Ellipse, Line, Path, Rect                            | Specifies the marker style used at the end of the path                                   |
| mask                  | string             | -        | No       | All      | Yes  | Circle, Rect                                                 | Specifies using Mask element for masking effect on an element                           |
| id                    | string             | -        | No       | All      | Yes  | ClipPath, Circle, Ellipse, G, LinearGradient, Mask, Marker, Rect, Pattern, Symbol, Path | Sets the node id                                                    |
| opacity               | number             | 1        | No       | All      | Yes  | Circle, Ellipse, G, Image, Line, Path, Polygon, Polyline, Rect, TSpan, Text | Sets opacity                                                     |
| display               | string             | inline   | No       | All      | Yes  | Circle, Ellipse, Path, Polygon, Polyline, Rect                | Controls the display mode of the element                                             |
| pointerEvents         | string             |          | No       | All      | Yes  | Svg                                                          | Sets how the element responds to click events                                       |

FontProps component attribute support on HarmonyOS side

| Name       | Type   | Default         | Required          | Platform   | HarmonyOS Support    | Tag Support Description | Description |
| :-------------------: | :----------------------------------------------------------: | :----------------: | :-----: | :------: | :------: | ----------------- | ------------ |
| font                  | FontObject (object) | none   | No       | All      | Partially | Text, TSpan | Sets a font for text layout                                   |
| fontSize              | string        | medium | No       | All      | Yes       | Text, TSpan | Font size from baseline to baseline when setting multiline text to solid in a multiline layout environment |
| fontWeight            | string        | normal | No       | All      | Yes       | Text, TSpan | The thickness or brightness of the glyph used to render text relative to other fonts in the same font family   |
| fontStyle             | string        | normal | No       | All      | Yes       | Text, TSpan | Specifies the text rendering style                                             |
| fontVariant           |               |        | No       | All      | No        |           | Sets the text font variant                                             |
| fontStretch           | string        | normal | No       | All      | No        |           | Controls the font stretch degree                                             |
| fontFamily            | string        | normal | No       | All      | Partially | Text, TSpan | Specifies the text font                                                 |
| textAnchor            | string        | start  | No       | All      | Yes       | Text, TSpan | Specifies the alignment of text relative to its anchor point                           |
| textDecoration        | string        | -      | No       | All      | No        |           | Sets text decoration effect                                             |
| letterSpacing         | number        | 1      | No       | All      | Yes       | Text, TSpan | Sets character spacing or letter spacing                                       |
| wordSpacing           | number        | 1      | No       | All      | Yes       | Text, TSpan | Sets the distance between English words                                       |
| kerning               | number        | 0      | No       | All      | No        |           | Sets the spacing between characters                                           |
| fontFeatureSettings   | string        | normal | No       | All      | No        |           | Font feature control                                                 |
| fontVariantLigatures  | string        | normal | No       | All      | No        |           | Controls ligatures in text                                               |
| fontVariationSettings | string        | normal | No       | All      | No        |           | Sets font width, height, slant, etc.                               |

## 5. Static Methods

> [!TIP] The "Platform" column indicates the platforms supported by this property in the original third-party library.

> [!TIP] The "HarmonyOS Support" column indicates whether the HarmonyOS platform supports this property: "yes" means supported, "no" means not supported, and "partially" means partially supported. Usage is consistent across platforms, with effects matching iOS or Android.

| Name       | Type          | Required          | Platform   | HarmonyOS Support    | Description |
| :------------------: | :------------------------: | :------: | :------: | :------: | :---------------: |
| parse | function | No | All | Yes | Parses an SVG string into JsxAST |
| err<sup>15.0.x</sup> | function | No | All | Yes | Prints logs |
| camelCase | function | No | All | Yes | Converts the first letter of a string to uppercase |
| fetchText | function | No | All | Yes | Parses an SVG string into JsxAST |
## Remaining Issues

- [ ] isPointInFill — determine if a point coordinate is on the fill — not implemented
- [ ] isPointInStroke — determine if a point coordinate is on the stroke — not implemented
- [ ] getTotalLength — get the total length of the path — not implemented
- [ ] getPointAtLength — get point coordinate information on the path — not implemented
- [ ] getBBox — get the bounding box information of the component — not implemented
- [ ] getCTM — get the matrix information relative to the parent component — not implemented
- [ ] getScreenCTM — get the matrix information of the component — not implemented
- [ ] getRawResource — get resource files in Android — not implemented
- [X] foreignObject — allows SVG to use external components — implemented
- [ ] filter — can add various visual effects to SVG graphics — not implemented
- [ ] TextPath functions href, xlinkHref, startOffset, method, spacing, midLine, side — not implemented
- [ ] Text, TSpan component properties rotate, fontFamily, wordSpacing — not implemented 
- [ ] The err property introduced from 'react-native-svg/src/ReactNativeSVG' community library in Xml component; this property is exposed by the community library — not implemented [#2845](https://github.com/software-mansion/react-native-svg/pull/2845)  


## Other

## Directory Structure
````
/react-native-svg  # Project root directory
├── example  # Example project
├── harmony              # HarmonyOS adaptation code
│    └─ svg.har          # har package
│    └─ svg/src/main/cpp                  # HarmonyOS adaptation core code
├── src              
│    └─ css      
│        └─ index.ets    # HarmonyOS adaptation code entry     
├── README.md  # Installation and usage guide
           
````

## Contributing Code

If you encounter any problems during use, you can submit an [Issue](https://gitcode.com/CPF-RN/rntpc_react-native-svg/issues). Of course, we also welcome [PR](https://gitcode.com/CPF-RN/rntpc_react-native-svg/pulls) submissions.

## Open Source License

This project is based on [The MIT License (MIT)](https://github.com/react-native-oh-library/react-native-svg/blob/harmony/LICENSE). Please feel free to enjoy and participate in open source.
