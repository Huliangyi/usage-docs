模板版本：v0.2.1

<p align="center">
  <h1 align="center"> <code>react-use</code> </h1>
</p>
<p align="center">
    <a href="https://github.com/streamich/react-use">
        <img src="https://img.shields.io/badge/platforms-android%20|%20ios%20|%20harmony%20-lightgrey.svg" alt="Supported platforms" />
    </a>
    <a href="https://github.com/streamich/react-use/blob/master/LICENSE">
        <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License" />
    </a>
</p>

> [!TIP] [Github 地址](https://github.com/streamich/react-use)

## 安装与使用

进入到工程目录并输入以下命令：

<!-- tabs:start -->

#### **npm**

```bash
npm install react-use@17.5.0
```

#### **yarn**

```bash
yarn add react-use@17.5.0
```

> [!TIP] 如果依赖安装报错，请执行：

```bash
npm install react-use@17.5.0 --legacy-peer-deps
```

> [!TIP] 如果要体验全部demo效果，还需要安装以下依赖：
```bash
npm install @types/lodash --legacy-peer-deps
npm install rxjs --legacy-peer-deps
npm install rebound --legacy-peer-deps
```

<!-- tabs:end -->

## 兼容性

在以下版本验证通过

1. RNOH：0.72.20; SDK：HarmonyOS NEXT Developer Preview2; IDE：DevEco Studio 5.0.3.29; ROM：3.0.0.18;

## API

>[!tip] "Platform"列表示该属性在原三方库上支持的平台。

>[!tip] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

详情请查看[react-use 官方文档](https://github.com/streamich/react-use/blob/master/README.md)

| Category      | Name                                                     | Description                                                  | Type     | Required | Platform    | HarmonyOS Support |
| :------------ | :------------------------------------------------------- | ------------------------------------------------------------ | -------- | -------- | ----------- | ----------------- |
| Sensors       | useMotion                                                | tracks state of device's motion sensor                       | Function | NO       | Android/ios | YES               |
| Sensors       | useBattery                                               | tracks device battery state                                  | Function | NO       | web         | NO                |
| Sensors       | useGeolocation                                           | tracks geo location state of user's device                   | Function | NO       | web         | NO                |
| Sensors       | useHover and useHoverDirty                               | tracks mouse hover state of some element                     | Function | NO       | web         | NO                |
| Sensors       | useHash                                                  | tracks location hash value                                   | Function | NO       | web         | NO                |
| Sensors       | useIdle                                                  | tracks whether user is being inactive                        | Function | NO       | web         | NO                |
| Sensors       | useIntersection                                          | tracks an HTML element's intersection                        | Function | NO       | web         | NO                |
| Sensors       | useKey, useKeyPress, useKeyboardJs, and useKeyPressEvent | track keys                                                   | Function | NO       | web         | NO                |
| Sensors       | useLocation and useSearchParam                           | tracks page navigation bar location state                    | Function | NO       | web         | NO                |
| Sensors       | useLongPress                                             | tracks long press gesture of some element                    | Function | NO       | web         | NO                |
| Sensors       | useMedia                                                 | tracks state of a CSS media query                            | Function | NO       | web         | NO                |
| Sensors       | useMediaDevices                                          | tracks state of connected hardware devices                   | Function | NO       | web         | NO                |
| Sensors       | useMouse and useMouseHovered                             | tracks state of mouse position                               | Function | NO       | web         | NO                |
| Sensors       | useMouseWheel                                            | tracks deltaY of scrolled mouse wheel                        | Function | NO       | web         | NO                |
| Sensors       | useNetworkState                                          | tracks the state of browser's network connection             | Function | NO       | web         | NO                |
| Sensors       | useOrientation                                           | tracks state of device's screen orientation                  | Function | NO       | web         | NO                |
| Sensors       | usePageLeave                                             | triggers when mouse leaves page boundaries                   | Function | NO       | web         | NO                |
| Sensors       | useScratch                                               | tracks mouse click-and-scrub state                           | Function | NO       | web         | NO                |
| Sensors       | useScroll                                                | tracks an HTML element's scroll position                     | Function | NO       | web         | NO                |
| Sensors       | useScrolling                                             | tracks whether HTML element is scrolling                     | Function | NO       | web         | NO                |
| Sensors       | useStartTyping                                           | detects when user starts typing                              | Function | NO       | web         | NO                |
| Sensors       | useWindowScroll                                          | tracks `Window` scroll position                              | Function | NO       | web         | NO                |
| Sensors       | useWindowSize                                            | tracks `Window` dimensions                                   | Function | NO       | web         | NO                |
| Sensors       | useMeasure and useSize                                   | tracks an HTML element's dimensions                          | Function | NO       | web         | NO                |
| Sensors       | createBreakpoint                                         | tracks `innerWidth`                                          | Function | NO       | web         | NO                |
| Sensors       | useScrollbarWidth                                        | detects browser's native scrollbars width                    | Function | NO       | web         | NO                |
| Sensors       | usePinchZoom                                             | tracks pointer events to detect pinch zoom in and out status | Function | NO       | web         | NO                |
| UI            | useAudio                                                 | plays audio and exposes its controls                         | Function | NO       | web         | NO                |
| UI            | useClickAway                                             | triggers callback when user clicks outside target area       | Function | NO       | web         | NO                |
| UI            | useCss                                                   | dynamically adjusts CSS                                      | Function | NO       | web         | NO                |
| UI            | useDrop and useDropArea                                  | tracks file, link and copy-paste drops                       | Function | NO       | web         | NO                |
| UI            | useFullscreen                                            | display an element or video full-screen                      | Function | NO       | web         | NO                |
| UI            | useSlider                                                | provides slide behavior over any HTML element                | Function | NO       | web         | NO                |
| UI            | useSpeech                                                | synthesizes speech from a text string                        | Function | NO       | web         | NO                |
| UI            | useVibrate                                               | provide physical feedback using the [Vibration API](https://developer.mozilla.org/en-US/docs/Web/API/Vibration_API) | Function | NO       | web         | NO                |
| UI            | useVideo                                                 | plays video, tracks its state, and exposes playback controls | Function | NO       | web         | NO                |
| Animations    | useRaf                                                   | re-renders component on each `requestAnimationFrame`         | Function | NO       | Android/ios | YES               |
| Animations    | useInterval and useHarmonicIntervalFn                    | re-renders component on a set interval using `setInterval`   | Function | NO       | Android/ios | YES               |
| Animations    | useSpring                                                | interpolates number over time according to spring dynamics   | Function | NO       | Android/ios | YES               |
| Animations    | useTimeout                                               | re-renders component after a timeout                         | Function | NO       | Android/ios | YES               |
| Animations    | useTimeoutFn                                             | calls given function after a timeout                         | Function | NO       | Android/ios | YES               |
| Animations    | useTween                                                 | re-renders component, while tweening a number from 0 to 1    | Function | NO       | Android/ios | YES               |
| Animations    | useUpdate                                                | returns a callback, which re-renders component when called.  | Function | NO       | Android/ios | YES               |
| Side-effects  | useAsync useAsyncFn and useAsyncRetry                    | resolves an `async` function                                 | Function | NO       | Android/ios | YES               |
| Side-effects  | useBeforeUnload                                          | shows browser alert when user try to reload or close the page | Function | NO       | Android/ios | YES               |
| Side-effects  | useCookie                                                | provides way to read, update and delete a cookie             | Function | NO       | Android/ios | YES               |
| Side-effects  | useDebounce                                              | debounces a function                                         | Function | NO       | Android/ios | YES               |
| Side-effects  | useError                                                 | error dispatcher                                             | Function | NO       | Android/ios | YES               |
| Side-effects  | useRafLoop                                               | calls given function inside the RAF loop                     | Function | NO       | Android/ios | YES               |
| Side-effects  | useThrottle`and`useThrottleFn                            | throttles a function                                         | Function | NO       | Android/ios | YES               |
| Side-effects  | useCopyToClipboard                                       | copies text to clipboard                                     | Function | NO       | web         | NO                |
| Side-effects  | useFavicon                                               | sets favicon of the page                                     | Function | NO       | web         | NO                |
| Side-effects  | useLocalStorage                                          | manages a value in `localStorage`                            | Function | NO       | web         | NO                |
| Side-effects  | useLockBodyScroll                                        | lock scrolling of the body element                           | Function | NO       | web         | NO                |
| Side-effects  | useSessionStorage                                        | manages a value in `sessionStorage`                          | Function | NO       | web         | NO                |
| Side-effects  | useTitle                                                 | sets title of the page                                       | Function | NO       | web         | NO                |
| Side-effects  | usePermission                                            | query permission status for browser APIs                     | Function | NO       | web         | NO                |
| Lifecycles    | useEffectOnce                                            | a modified [`useEffect`](https://reactjs.org/docs/hooks-reference.html#useeffect) hook that only runs once | Function | NO       | Android/ios | YES               |
| Lifecycles    | useLifecycles                                            | calls `mount` and `unmount` callbacks                        | Function | NO       | Android/ios | YES               |
| Lifecycles    | useMountedState and useUnmountPromise                    | track if component is mounted                                | Function | NO       | Android/ios | YES               |
| Lifecycles    | useLogger                                                | logs in console as component goes through life-cycles        | Function | NO       | Android/ios | YES               |
| Lifecycles    | useMount                                                 | calls `mount` callbacks                                      | Function | NO       | Android/ios | YES               |
| Lifecycles    | useUnmount                                               | calls `unmount` callbacks                                    | Function | NO       | Android/ios | YES               |
| Lifecycles    | useUpdateEffect                                          | run an `effect` only on updates                              | Function | NO       | Android/ios | YES               |
| Lifecycles    | useIsomorphicLayoutEffect                                | `useLayoutEffect` that that works on server                  | Function | NO       | Android/ios | YES               |
| Lifecycles    | usePromise                                               | resolves promise only while component is mounted             | Function | NO       | web         | NO                |
| Lifecycles    | useEvent                                                 | subscribe to events                                          | Function | NO       | web         | NO                |
| Lifecycles    | useDeepCompareEffect and useCustomCompareEffect          | run an `effect` depending on deep comparison of its dependencies | Function | NO       | Android/ios | YES               |
| State         | createMemo                                               | factory of memoized hooks                                    | Function | NO       | Android/ios | YES               |
| State         | createReducerContext and createStateContext              | factory of hooks for a sharing state between components      | Function | NO       | Android/ios | YES               |
| State         | useDefault                                               | returns the default value when state is `null` or `undefined` | Function | NO       | Android/ios | YES               |
| State         | useGetSet                                                | as if [`useGetSet`](https://github.com/streamich/react-use/blob/master/docs/useGetSet.md) and [`useSetState`](https://github.com/streamich/react-use/blob/master/docs/useSetState.md) had a baby | Function | NO       | Android/ios | YES               |
| State         | useGetSetState                                           | as if [`useGetSet`](https://github.com/streamich/react-use/blob/master/docs/useGetSet.md) and [`useSetState`](https://github.com/streamich/react-use/blob/master/docs/useSetState.md) had a baby. | Function | NO       | Android/ios | YES               |
| State         | useLatest                                                | returns the latest state or props                            | Function | NO       | Android/ios | YES               |
| State         | usePrevious                                              | returns the previous state or props                          | Function | NO       | Android/ios | YES               |
| State         | usePreviousDistinct                                      | like `usePrevious` but with a predicate to determine if `previous` should update | Function | NO       | Android/ios | YES               |
| State         | useObservable                                            | tracks latest value of an `Observable`                       | Function | NO       | Android/ios | YES               |
| State         | useRafState                                              | creates `setState` method which only updates after `requestAnimationFrame` | Function | NO       | Android/ios | YES               |
| State         | useSetState                                              | creates `setState` method which works like `this.setState`   | Function | NO       | Android/ios | YES               |
| State         | useStateList                                             | circularly iterates over an array                            | Function | NO       | Android/ios | YES               |
| State         | useToggle                                                | tracks state of a boolean                                    | Function | NO       | Android/ios | YES               |
| State         | useCounter                                               | tracks state of a number                                     | Function | NO       | Android/ios | YES               |
| State         | useList                                                  | tracks state of an array                                     | Function | NO       | Android/ios | YES               |
| State         | useMap                                                   | tracks state of an object                                    | Function | NO       | Android/ios | YES               |
| State         | useSet                                                   | tracks state of a Set                                        | Function | NO       | Android/ios | YES               |
| State         | useQueue                                                 | implements simple queue                                      | Function | NO       | Android/ios | YES               |
| State         | useStateValidator                                        | tracks state of an object                                    | Function | NO       | Android/ios | YES               |
| State         | useStateWithHistory                                      | stores previous state values and provides handles to travel through them | Function | NO       | Android/ios | YES               |
| State         | useMultiStateValidator                                   | alike the `useStateValidator`, but tracks multiple states at a time | Function | NO       | Android/ios | YES               |
| State         | useMediatedState                                         | like the regular `useState` but with mediation by custom function | Function | NO       | Android/ios | YES               |
| State         | useFirstMountState                                       | check if current render is first                             | Function | NO       | Android/ios | YES               |
| State         | useRendersCount                                          | count component renders                                      | Function | NO       | Android/ios | YES               |
| State         | createGlobalState                                        | cross component shared state                                 | Function | NO       | Android/ios | YES               |
| State         | useMethods                                               | neat alternative to `useReducer`                             | Function | NO       | Android/ios | YES               |
| State         | createReducer                                            | factory of reducer hooks with custom middleware              | Function | NO       | web         | NO                |
| Miscellaneous | useEnsuredForwardedRef                                   | use a React.forwardedRef safely                              | Function | NO       | Android/ios | YES               |

## 遗留问题

## 其他

## 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/streamich/react-use/blob/master/LICENSE) ，请自由地享受和参与开源。

