<!-- {% raw %} -->
> 模板版本：v0.2.2

<p align="center">
  <h1 align="center"><code><a href="https://github.com/oblador/react-native-vector-icons">react-native-vector-icons</a></code> </h1>
</p>
<p align="center">
    <a href="https://github.com/oblador/react-native-vector-icons">
        <img src="https://img.shields.io/badge/platforms-android%20%7C%20ios%20%7C%20windows%20%7C%20macos%20%7C%20harmony%20-lightgrey.svg" alt="Supported platforms" />
    </a>
    <a href="https://github.com/oblador/react-native-vector-icons/blob/master/LICENSE">
        <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License" />
    </a>
</p>


> [!TIP] [Github 地址](https://github.com/oblador/react-native-vector-icons)

## 安装与使用

进入到工程目录并输入以下命令：

<!-- tabs:start -->

#### **npm**

```bash
npm install react-native-vector-icons@10.0.3
```

#### **yarn**

```bash
yarn add react-native-vector-icons@10.0.3
```

<!-- tabs:end -->

下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名不变。

```js
import { createIconSet } from 'react-native-vector-icons';

import FontAwesome5 from 'react-native-vector-icons/FontAwesome5';
import FontAwesome6 from 'react-native-vector-icons/FontAwesome6';
import Fontisto from 'react-native-vector-icons/Fontisto';
import Foundation from 'react-native-vector-icons/Foundation';
import Ionicons from 'react-native-vector-icons/Ionicons';
import MaterialCommunityIcons from 'react-native-vector-icons/MaterialCommunityIcons';
import MaterialIcons from 'react-native-vector-icons/MaterialIcons';
import SimpleLineIcons from 'react-native-vector-icons/SimpleLineIcons';
import Octicons from 'react-native-vector-icons/Octicons';
import Zocial from 'react-native-vector-icons/Zocial';
import AntDesign from 'react-native-vector-icons/AntDesign';
import Entypo from 'react-native-vector-icons/Entypo';
import EvilIcons from 'react-native-vector-icons/EvilIcons';
import Feather from 'react-native-vector-icons/Feather';
import FontAwesome from 'react-native-vector-icons/FontAwesome';

export function VectorIconsDemo() {

  return (
    <ScrollView style={{ padding:20 }}>
        <AntDesign.Button
            name="forward"
            backgroundColor="#3b5998"
            size={20}
          >
        AntDesign forward
        </AntDesign.Button>

        <Entypo.Button
            name="app-store"
            backgroundColor="#3b5998"
            size={20}
          >
        Entypo app-store
        </Entypo.Button>

        <EvilIcons.Button
            name="bell"
            backgroundColor="#3b5998"
            size={20}
          >
        EvilIcons bell
        </EvilIcons.Button>

        <Feather.Button
            name="sunrise"
            backgroundColor="#3b5998"
            size={20}
          >
        Feather sunrise
        </Feather.Button>
        <FontAwesome.Button
            name="glass"
            backgroundColor="#3b5998"
            size={20}
          >
          FontAwesome glass
        </FontAwesome.Button>
        

        <FontAwesome5.Button
            name="angry"
            backgroundColor="#3b5998"
            size={20}
          >
          FontAwesome5_regular angry
        </FontAwesome5.Button>
        <FontAwesome5.Button
            name="adn"
            backgroundColor="#3b5998"
            size={20}
          >
          FontAwesome5_brands adn
        </FontAwesome5.Button>
        <FontAwesome5.Button
            name="ad"
            backgroundColor="#3b5998"
            size={20} 
            
          >
          FontAwesome5_solid ad
        </FontAwesome5.Button>

        <FontAwesome6.Button
            name="adn"
            backgroundColor="#3b5998"
            size={20} 
          >
          FontAwesome6_brands adn
        </FontAwesome6.Button>
        <FontAwesome6.Button
            name="bookmark"
            backgroundColor="#3b5998"
            size={20} 
            solid
          >
          FontAwesome6_regular bookmark
        </FontAwesome6.Button>
        <FontAwesome6.Button
            name="apple-whole"
            backgroundColor="#3b5998"
            size={20}
          >
          FontAwesome6_solid apple-whole
        </FontAwesome6.Button>
        <Fontisto.Button
            name="aws"
            backgroundColor="#3b5998"
            size={20}
          >
          Fontisto aws
        </Fontisto.Button>
        <Foundation.Button
            name="archive"
            backgroundColor="#3b5998"
            size={20}
          >
          Foundation archive
        </Foundation.Button>
        <Ionicons.Button
            name="aperture"
            backgroundColor="#3b5998"
            size={20}
          >
          Ionicons aperture
        </Ionicons.Button>
        <MaterialCommunityIcons.Button
              name="zip-box"
              backgroundColor="#3b5998"
              size={20}
            >
          MaterialCommunityIcons zip-box
        </MaterialCommunityIcons.Button>
        <MaterialIcons.Button
              name="airplay"
              backgroundColor="#3b5998"
              size={20}
            >
          MaterialIcons airplay
        </MaterialIcons.Button>
        <Octicons.Button
            name="share"
            backgroundColor="#3b5998"
            size={20}
          >
          Octicons share
        </Octicons.Button>
        <SimpleLineIcons.Button
            name="mouse"
            backgroundColor="#3b5998"
            size={20}
          >
          SimpleLineIcons mouse
        </SimpleLineIcons.Button>
        <Zocial.Button
            name="rss"
            backgroundColor="#3b5998"
            size={20}
          >
          Zocial rss
        </Zocial.Button>
    </ScrollView>
  );
}

```

## Link

目前 HarmonyOS 暂不支持 AutoLink，所以 Link 步骤需要手动配置。

首先需要使用 DevEco Studio 打开项目里的 HarmonyOS 工程 `harmony`

### 在 ArkTs 侧引入和注册字体文件

步骤一：
    复制 `node_modules/react-native-vector-icons/Fonts` 目录下的字体文件到  `entry/src/main/ets/assets/fonts` 目录下(如使用了外部字体文件，需要将*.ttf文件复制过来)

步骤二：
    打开 `entry/src/main/ets/pages/Index.ets`，添加以下代码

```ts
    import font from '@ohos.font';
    //...

    //定义字体文件的 familyName 和 familySrc
    //注意: familyName 要和 react-native-vector-icons 目录下 [字体名.js] 中的 familyName 对应，当前库版本10.0.3，版本不同名字可能不同，请到对应文件中查看
    //特别注意：FontAwesome 系列中字体的 familyName 需要通过代码逻辑自行理解
    const fonts: font.FontOptions[] = [
        {
            familyName: 'anticon',
            familySrc: '/assets/fonts/AntDesign.ttf'
        },
        {
            familyName: 'Entypo',
            familySrc: '/assets/fonts/Entypo.ttf'
        },
        {
            familyName: 'EvilIcons',
            familySrc: '/assets/fonts/EvilIcons.ttf'
        },
        {
            familyName: 'Feather',
            familySrc: '/assets/fonts/Feather.ttf'
        },
        {
            familyName: 'FontAwesome',
            familySrc: '/assets/fonts/FontAwesome.ttf'
        },
        {
            familyName: 'FontAwesome5Brands-Regular',
            familySrc: '/assets/fonts/FontAwesome5_Brands.ttf'
        },
        {
            familyName: 'FontAwesome5Free-Regular',
            familySrc: '/assets/fonts/FontAwesome5_Regular.ttf'
        },
        {
            familyName: 'FontAwesome5Free-Solid',
            familySrc: '/assets/fonts/FontAwesome5_Solid.ttf'
        },

        {
            familyName: 'FontAwesome6Brands-Regular',
            familySrc: '/assets/fonts/FontAwesome6_Brands.ttf'
        },
        {
            familyName: 'FontAwesome6Free-Regular',
            familySrc: '/assets/fonts/FontAwesome6_Regular.ttf'
        },
        {
            familyName: 'FontAwesome6Free-Solid',
            familySrc: '/assets/fonts/FontAwesome6_Solid.ttf'
        },

        {
            familyName: 'Fontisto',
            familySrc: '/assets/fonts/Fontisto.ttf'
        },
        {
            familyName: 'fontcustom',
            familySrc: '/assets/fonts/Foundation.ttf'
        },
        {
            familyName: 'Ionicons',
            familySrc: '/assets/fonts/Ionicons.ttf'
        },
        {
            familyName: 'Material Design Icons',
            familySrc: '/assets/fonts/MaterialCommunityIcons.ttf'
        },
        {
            familyName: 'Material Icons',
            familySrc: '/assets/fonts/MaterialIcons.ttf'
        },
        {
            familyName: 'Octicons',
            familySrc: '/assets/fonts/Octicons.ttf'
        },
        {
            familyName: 'simple-line-icons',
            familySrc: '/assets/fonts/SimpleLineIcons.ttf'
        },
        {
            familyName: 'zocial',
            familySrc: '/assets/fonts/Zocial.ttf'
        },
        //以下三种为外部字体，这里是举例说明，以用户实际为准
        {
            familyName: 'icomoon',
            familySrc: '/assets/fonts/icomoon.ttf'
        },
        {
            familyName: 'fontello',
            familySrc: '/assets/fonts/fontello.ttf'
        },
        {
            familyName: 'poppy-icon',
            familySrc: '/assets/fonts/test.ttf'
        }
    ]

    @Entry
    @Component
    struct Index {
        //...
        aboutToAppear() {
            //...

            //注册字体文件
            for (const customFont of fonts) {
                font.registerFont(customFont)
            }
        }
        //...
    }
```
#### 提醒：自定义字体也需要用同样的方法在此注册

## 约束与限制

### 兼容性

本文档内容基于以下版本验证通过：

1.RNOH：0.72.26; SDK：HarmonyOS NEXT Developer Beta1; IDE：DevEco Studio 5.0.3.300; ROM：3.0.0.25;


## 遗留问题

- [ ] getImageSource和getImageSourceSync原生方法可以将字体文件绘制成Bitmap位图供 `Image` 组件使用，Harmony OS侧暂时不支持

## 其他

## 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/oblador/react-native-vector-icons/blob/master/LICENSE) ，请自由地享受和参与开源。

<!-- {% endraw %} -->