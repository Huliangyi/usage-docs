> 模板版本：v0.2.2

<p align="center">
  <h1 align="center"> <code>react-native-calendars</code> </h1>
</p>
<p align="center">
    <a href="https://github.com/wix/react-native-calendars">
        <img src="https://img.shields.io/badge/platforms-android%20|%20ios%20|%20harmony%20-lightgrey.svg" alt="Supported platforms" />
    </a>
    <a href="https://github.com/wix/react-native-calendars/blob/master/LICENSE">
        <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License" />
    </a>
</p>

> [!TIP] [Github 地址](https://github.com/wix/react-native-calendars/tree/1.1304.1)

## 安装与使用

进入到工程目录并输入以下命令：

#### **npm**

```bash
#0.72
npm install --save react-native-calendars@1.1304.1
#0.77
npm install --save react-native-calendars@1.1313.0
```

#### **yarn**

```bash
#0.72
yarn add react-native-calendars@1.1304.1
#0.77
yarn add react-native-calendars@1.1313.0
```

下面的代码展示了这个库的基本使用场景：

```js
import React, { useState } from "react";
import { Calendar, CalendarList, Agenda ,AgendaList,CalendarProvider,ExpandableCalendar,Timeline,WeekCalendar} from "react-native-calendars";
import { View, StyleSheet, Text } from "react-native";

const MySvgComponent = () => {
  const [selected, setSelected] = useState("");
  const data = [
    {
        title: "Main",
        data: ["Pizza"]
    },
    {
        title: "sides",
        data: ["French Fries"]
    }
  ]
  return (
    <View style={styles.container}>
      <Calendar
        onDayPress={(day) => {
          setSelected(day.dateString);
        }}
        markedDates={{
          [selected]: {
            selected: true,
            disableTouchEvent: true,
            selectedColor: "orange",
          },
        }}
      />
      <Agenda
        items={{
        '2012-05-22': [{name: 'item 1 - any js object', height: 80, day: ''}],
        '2012-05-23': [{name: 'item 2 - any js object', height: 80, day: ''}],
        '2012-05-24': [],
        '2012-05-25': [{name: 'item 3 - any js object', height: 80, day: ''}, {name: 'any js object', height: 80, day: ''}]
       }}
      />
       <AgendaList
        sections={data}
        renderItem={({ item }) => (
            <View style={{ padding: 20 }}>
                <Text>{ item.name } - { item.data } </Text>
            </View>
        )}
        scrollToNextEvent={true}
      />
       <CalendarProvider
        date={'yyyy-MM-dd'}
      />
       <ExpandableCalendar
        disablePan={false}
      />
       <Timeline
        theme={{
                backgroundColor: '#ffffff',
                calendarBackground: '#ffffff',
                textSectionTitleColor: '#b6c1cd',
                textSectionTitleDisabledColor: '#d9e1e8',
                selectedDayBackgroundColor: '#00adf5',
                selectedDayTextColor: '#ffffff',
                todayTextColor: '#00adf5',
                dayTextColor: '#2d4150',                          
              }}
      />
       <WeekCalendar
        hideDayNames={true}
      />
    </View>
  );
 
};

const styles = StyleSheet.create({
  container: {
    position: "absolute",
    bottom: 210,
    width: "100%",
    alignItems: "center",
    justifyContent: "center",
    borderWidth: 1,
    backgroundColor: "#CC00FF",
  },
});
export default MySvgComponent;
```

## 约束与限制

### 兼容性

本文档内容基于以下版本验证：

1. RNOH: 0.72.28; SDK：HarmonyOS-Next-DB1 5.0.0.25; IDE：DevEco Studio  5.0.3.535; ROM：5.0.0.31; 

## 属性

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。
### Theme

| Name                                            | Description                                          | Type                      | Required | Platform | HarmonyOS Support |
| :---------------------------------------------- | :--------------------------------------------------- | :------------------------ | :------- | :------- | :---------------- |
| timelineContainer                               | Style object for the timeline container              | `object`                  | No       | All      | Yes               |
| contentStyle                                    | View style for the content area                      | `ViewStyle`               | No       | All      | Yes               |
| event                                           | Style object for events                              | `object`                  | No       | All      | Yes               |
| eventTitle                                      | Style object for event titles                        | `object`                  | No       | All      | Yes               |
| eventSummary                                    | Style object for event summaries                     | `object`                  | No       | All      | Yes               |
| eventTimes                                      | Style object for event times                         | `object`                  | No       | All      | Yes               |
| line                                            | Style for the timeline line                          | `object`                  | No       | All      | Yes               |
| verticalLine                                    | Style object for vertical lines                      | `object`                  | No       | All      | Yes               |
| nowIndicatorLine                                | Style for the current time indicator line            | `object`                  | No       | All      | Yes               |
| nowIndicatorKnob                                | Style for the current time indicator knob            | `object`                  | No       | All      | Yes               |
| timeLabel                                       | Style object for time labels                         | `object`                  | No       | All      | Yes               |
| todayTextColor                                  | Text color for today's date                          | `string`                  | No       | All      | Yes               |
| calendarBackground                              | Calendar background color                            | `string`                  | No       | All      | Yes               |
| indicatorColor                                  | Indicator color                                      | `string`                  | No       | All      | Yes               |
| textSectionTitleColor                           | Text color for section titles                        | `string`                  | No       | All      | Yes               |
| textSectionTitleDisabledColor                   | Text color for disabled section titles               | `string`                  | No       | All      | Yes               |
| dayTextColor                                    | Text color for days                                  | `string`                  | No       | All      | Yes               |
| selectedDayTextColor                            | Text color for selected days                         | `string`                  | No       | All      | Yes               |
| monthTextColor                                  | Text color for months                                | `string`                  | No       | All      | Yes               |
| selectedDayBackgroundColor                      | Background color for selected days                   | `string`                  | No       | All      | Yes               |
| arrowColor                                      | Arrow color                                          | `string`                  | No       | All      | Yes               |
| textDisabledColor                               | Text color for disabled elements                     | `string`                  | No       | All      | Yes               |
| textInactiveColor                               | Text color for inactive elements                     | `string`                  | No       | All      | Yes               |
| backgroundColor                                 | Background color (Deprecated, will be removed in V2) | `string`                  | No       | All      | Yes               |
| dotColor                                        | Color for date dots                                  | `string`                  | No       | All      | Yes               |
| selectedDotColor                                | Color for dots on selected dates                     | `string`                  | No       | All      | Yes               |
| disabledArrowColor                              | Color for disabled arrows                            | `string`                  | No       | All      | Yes               |
| textDayFontFamily                               | Font family for day text                             | `TextStyle['fontFamily']` | No       | All      | Yes               |
| textMonthFontFamily                             | Font family for month text                           | `TextStyle['fontFamily']` | No       | All      | Yes               |
| textDayHeaderFontFamily                         | Font family for day header text                      | `TextStyle['fontFamily']` | No       | All      | Yes               |
| textDayFontWeight                               | Font weight for day text                             | `TextStyle['fontWeight']` | No       | All      | Yes               |
| textMonthFontWeight                             | Font weight for month text                           | `TextStyle['fontWeight']` | No       | All      | Yes               |
| textDayHeaderFontWeight                         | Font weight for day header text                      | `TextStyle['fontWeight']` | No       | All      | Yes               |
| textDayFontSize                                 | Font size for day text                               | `number`                  | No       | All      | Yes               |
| textMonthFontSize                               | Font size for month text                             | `number`                  | No       | All      | Yes               |
| textDayHeaderFontSize                           | Font size for day header text                        | `number`                  | No       | All      | Yes               |
| agendaDayTextColor                              | Text color for agenda days                           | `string`                  | No       | All      | Yes               |
| agendaDayNumColor                               | Color for agenda day numbers                         | `string`                  | No       | All      | Yes               |
| agendaTodayColor                                | Color for today's date in agenda                     | `string`                  | No       | All      | Yes               |
| agendaKnobColor                                 | Color for the agenda knob                            | `string`                  | No       | All      | Yes               |
| todayButtonFontFamily                           | Font family for the today button text                | `TextStyle['fontFamily']` | No       | All      | Yes               |
| todayButtonFontWeight                           | Font weight for the today button text                | `TextStyle['fontWeight']` | No       | All      | Yes               |
| todayButtonFontSize                             | Font size for the today button text                  | `number`                  | No       | All      | Yes               |
| textDayStyle                                    | Text style for days                                  | `TextStyle`               | No       | All      | Yes               |
| dotStyle                                        | Style for date dots                                  | `object`                  | No       | All      | Yes               |
| arrowStyle                                      | Style for arrows                                     | `ViewStyle`               | No       | All      | Yes               |
| todayBackgroundColor                            | Background color for today's date                    | `string`                  | No       | All      | Yes               |
| disabledDotColor                                | Color for disabled date dots                         | `string`                  | No       | All      | Yes               |
| inactiveDotColor                                | Color for inactive date dots                         | `string`                  | No       | All      | Yes               |
| todayDotColor                                   | Color for the dot on today's date                    | `string`                  | No       | All      | Yes               |
| todayButtonTextColor                            | Text color for the today button                      | `string`                  | No       | All      | Yes               |
| todayButtonPosition                             | Position of the today button                         | `string`                  | No       | All      | Yes               |
| arrowHeight                                     | Height of arrows                                     | `number`                  | No       | All      | Yes               |
| arrowWidth                                      | Width of arrows                                      | `number`                  | No       | All      | Yes               |
| weekVerticalMargin                              | Vertical margin for weeks                            | `number`                  | No       | All      | Yes               |
| reservationsBackgroundColor<sup>1.1313.0+</sup> | Background color for reservations                    | `string`                  | No       | All      | Yes               |
| stylesheet.calendar                             | Overall style configuration for the calendar         | `object`                  | No       | All      | Yes               |
| stylesheet.calendar.main                        | Style for the main calendar container                | `object`                  | No       | All      | Yes               |
| stylesheet.calendar.header                      | Style for the calendar header                        | `object`                  | No       | All      | Yes               |
| stylesheet.day                                  | Style configuration for days                         | `object`                  | No       | All      | Yes               |
| stylesheet.day.basic                            | Style for basic days                                 | `object`                  | No       | All      | Yes               |
| stylesheet.day.period                           | Style for period days                                | `object`                  | No       | All      | Yes               |
| stylesheet.dot                                  | Style configuration for date dots                    | `object`                  | No       | All      | Yes               |
| stylesheet.marking                              | Style configuration for markings                     | `object`                  | No       | All      | Yes               |
| stylesheet.'calendar-list'                      | Style configuration for the calendar list            | `object`                  | No       | All      | Yes               |
| stylesheet.'calendar-list'.main                 | Style for the main calendar list container           | `object`                  | No       | All      | Yes               |
| stylesheet.agenda                               | Style configuration for the agenda                   | `object`                  | No       | All      | Yes               |
| stylesheet.agenda.main                          | Style for the main agenda container                  | `object`                  | No       | All      | Yes               |
| stylesheet.agenda.list                          | Style for the agenda list                            | `object`                  | No       | All      | Yes               |
| stylesheet.expandable                           | Style configuration for expandable components        | `object`                  | No       | All      | Yes               |
| stylesheet.expandable.main                      | Style for the main expandable component container    | `object`                  | No       | All      | Yes               |

### Agenda 

| Name              | Description                                                  | Type           | Required | Platform | HarmonyOS Support |
| ----------------- | ------------------------------------------------------------ | -------------- | -------- | -------- | ----------------- |
| items             | the list of items that have to be displayed in agenda. If you want to render item as empty date the value of date key has to be an empty array []. If there exists no value for date key it is considered that the date in question is not yet loaded | AgendaSchedule | no       | All      | yes               |
| selected          | initially selected day                                       | string         | no       | All      | yes               |
| hideKnob          | Whether to hide the knob                                     | boolean        | no       | All      | yes               |
| showClosingKnob   | Whether the knob should always be visible (when hideKnob = false) | boolean        | no       | All      | yes               |
| loadItemsForMonth | Handler which gets executed when items for a certain month should be loaded (month became visible) | function       | no       | All      | yes               |
| onDayChange       | Handler which gets executed when day changes while scrolling agenda list | function       | no       | All      | yes               |
| onCalendarToggled | Handler which gets executed when the calendar is opened or closed | function       | no       | All      | yes               |
| renderKnob        | Replace default agenda's knob with a custom one              | function       | no       | All      | yes               |
| renderList        | override inner list with a custom implemented component      | function       | no       | All      | yes               |

### AgendaList 

| Name              | Description                                                  | Type      | Required | Platform | HarmonyOS Support |
| ----------------- | ------------------------------------------------------------ | --------- | -------- | -------- | ----------------- |
| theme             | Specify theme properties to override specific styles for calendar parts | Theme     | no       | All      | yes               |
| dayFormat         | Day format in section title. Formatting values: http://arshaw.com/xdate/#Formatting | string    | no       | All      | yes               |
| useMoment         | Whether to use moment.js for date string formatting          | boolean   | no       | All      | yes               |
| markToday         | Whether to mark today's title with the 'Today, ...' string   | boolean   | no       | All      | yes               |
| avoidDateUpdates  | Whether to block the date change in calendar (and calendar context provider) when agenda scrolls | boolean   | no       | All      | yes               |
| scrollToNextEvent | hether to enable scrolling the agenda list to the next date with content when pressing a day without content | boolean   | no       | All      | yes               |
| viewOffset        | Offset scroll to the section                                 | number    | no       | All      | yes               |
| sectionStyle      | The style passed to the section view                         | ViewStyle | no       | All      | yes               |
| dayFormatter      | A function to custom format the section header's title       | function  | no       | All      | yes               |
| infiniteListProps | If defined, uses InfiniteList instead of SectionList. This feature is experimental and subject to change. | object    | no       | All      | yes               |

### Calendar 

| Name                                    | Description                                                  | Type                 | Required | Platform | HarmonyOS Support |
| --------------------------------------- | ------------------------------------------------------------ | -------------------- | -------- | -------- | ----------------- |
| theme                                   | Specify theme properties to override specific styles for calendar parts | Theme                | no       | All      | yes               |
| style                                   | Specify style for calendar container element                 | StyleProp<ViewStyle> | no       | All      | yes               |
| current                                 | Initially visible month                                      | string               | no       | All      | yes               |
| initialDate                             | Initially visible month. If changed will initialize the calendar to this value | string               | no       | All      | yes               |
| minDate                                 | Minimum date that can be selected, dates before minDate will be grayed out | string               | no       | All      | yes               |
| maxDate                                 | Maximum date that can be selected, dates after maxDate will be grayed out | string               | no       | All      | yes               |
| markedDates                             | Collection of dates that have to be marked                   | MarkedDates          | no       | All      | yes               |
| hideExtraDays                           | Do not show days of other months in month page               | boolean              | no       | All      | yes               |
| showSixWeeks                            | Always show six weeks on each month (only when hideExtraDays = false) | boolean              | no       | All      | yes               |
| disableMonthChange                      | Disables changing month when click on days of other months (when hideExtraDays is false) | boolean              | no       | All      | yes               |
| enableSwipeMonths                       | Enable the option to swipe between months                    | boolean              | no       | All      | yes               |
| disabledByDefault                       | Disable days by default                                      | boolean              | no       | All      | yes               |
| headerStyle                             | Style passed to the header                                   | StyleProp<ViewStyle> | no       | All      | yes               |
| customHeader                            | Allow rendering a totally custom header                      | any                  | no       | All      | yes               |
| onDayPress                              | Handler which gets executed on day press                     | function             | no       | All      | yes               |
| onDayLongPress                          | Handler which gets executed on day long press                | function             | no       | All      | yes               |
| onMonthChange                           | Handler which gets executed when month changes in calendar   | function             | no       | All      | yes               |
| onVisibleMonthsChange                   | Handler which gets executed when visible month changes in calendar | function             | no       | All      | yes               |
| disabledByWeekDays<sup> 1.1313.0+</sup> | Disable dates by days of the week (Sunday=0)                 | number[]             | no       | All      | yes               |
| testID                                  | Test ID                                                      | string               | no       | All      | yes               |
| allowSelectionOutOfRange                | Allow selection of dates before minDate or after maxDate     | boolean              | no       | All      | yes               |


### CalendarList 

| Name                | Description                                                  | Type      | Required | Platform | HarmonyOS Support |
| ------------------- | ------------------------------------------------------------ | --------- | -------- | -------- | ----------------- |
| pastScrollRange     | Max amount of months allowed to scroll to the past           | number    | no       | All      | yes               |
| futureScrollRange   | Max amount of months allowed to scroll to the future         | number    | no       | All      | yes               |
| calendarStyle       | Specify style for calendar container element                 | ViewStyle | no       | All      | yes               |
| calendarHeight      | Dynamic calendar height                                      | number    | no       | All      | yes               |
| calendarWidth       | Used when calendar scroll is horizontal, (when pagingEnabled = false) | number    | no       | All      | yes               |
| staticHeader        | Whether to use a fixed header that doesn't scroll (when horizontal = true) | boolean   | no       | All      | yes               |
| showScrollIndicator | Whether to enable or disable vertical / horizontal scroll indicator | boolean   | no       | All      | yes               |
| animateScroll       | Whether to animate the auto month scroll                     | boolean   | no       | All      | yes               |

### CalendarProvider 

| Name                                        | Description                                                  | Type                      | Required | Platform | HarmonyOS Support |
| ------------------------------------------- | ------------------------------------------------------------ | ------------------------- | -------- | -------- | ----------------- |
| theme                                       | Specify theme properties to override specific styles for calendar parts | Theme                     | no       | All      | yes               |
| style                                       | Specify style for calendar container element                 | ViewStyle                 | no       | All      | yes               |
| date                                        | Initial date in 'yyyy-MM-dd' format                          | string                    | no       | All      | yes               |
| showTodayButton                             | Whether to show the today button                             | boolean                   | no       | All      | yes               |
| todayButtonStyle                            | Today button's style                                         | ViewStyle                 | no       | All      | yes               |
| todayBottomMargin                           | Today button's top position                                  | number                    | no       | All      | yes               |
| disabledOpacity                             | The opacity for the disabled today button (0-1)              | number                    | no       | All      | yes               |
| onDateChanged                               | Handler which gets executed when the date changes            | function                  | no       | All      | yes               |
| onMonthChange                               | Handler which gets executed when the month changes changes   | function                  | no       | All      | yes               |
| disableAutoDaySelection<sup>1.1313.0+</sup> | The calendar navigation type in which to disable the auto day selection (get options from ExpandableCalendar.navigationTypes) | CalendarNavigationTypes[] | no       | All      | yes               |
| numberOfDays                                | The number of days to present in the timeline calendar       | number                    | no       | All      | yes               |
| timelineLeftInset                           | The left inset of the timeline calendar (sidebar width), default is 72 | number                    | no       | All      | yes               |

### ExpandableCalendar A

| Name                  | Description                                                  | Type                | Required | Platform | HarmonyOS Support |
| --------------------- | ------------------------------------------------------------ | ------------------- | -------- | -------- | ----------------- |
| initialPosition       | The initial position of the calendar ('open' or 'closed')    | Positions           | no       | All      | yes               |
| disablePan            | Whether to disable the pan gesture and disable the opening and closing of the calendar (initialPosition will persist) | boolean             | no       | All      | yes               |
| hideKnob              | Whether to hide the knob                                     | boolean             | no       | All      | yes               |
| leftArrowImageSource  | The source for the left arrow image                          | ImageSourcePropType | no       | All      | yes               |
| rightArrowImageSource | The source for the right arrow image                         | ImageSourcePropType | no       | All      | yes               |
| allowShadow           | Whether to have shadow/elevation for the calendar            | boolean             | no       | All      | yes               |
| disableWeekScroll     | Whether to disable the week scroll in closed position        | boolean             | no       | All      | yes               |
| openThreshold         | The threshold for opening the calendar with the pan gesture  | number              | no       | All      | yes               |
| closeThreshold        | closeThreshold                                               | number              | no       | All      | yes               |
| onCalendarToggled     | Handler which gets executed when the calendar is opened or closed | function            | no       | All      | yes               |
| closeOnDayPress       | Whether to close the calendar on day press. Default = true   | boolean             | no       | All      | yes               |

### Timeline 

| Name                     | Description                                                  | Type               | Required | Platform | HarmonyOS Support |
| ------------------------ | ------------------------------------------------------------ | ------------------ | -------- | -------- | ----------------- |
| theme                    | Specify theme properties to override specific styles for calendar parts | Theme              | no       | All      | yes               |
| style                    | Specify style for calendar container element                 | ViewStyle          | no       | All      | yes               |
| events                   | List of events to render on the timeline                     | Event[]            | no       | All      | yes               |
| start                    | The timeline day start time                                  | number             | no       | All      | yes               |
| end                      | The timeline day end time                                    | number             | no       | All      | yes               |
| scrollToFirst            | Whether to scroll to the first event                         | boolean            | no       | All      | yes               |
| format24h                | Whether to use 24 hours format for the timeline hours        | boolean            | no       | All      | yes               |
| onEventPress             | Handler which gets executed when event is pressed            | function           | no       | All      | yes               |
| onBackgroundLongPress    | Handler which gets executed when background is long pressed. Pass to handle creation of a new event | function           | no       | All      | yes               |
| onBackgroundLongPressOut | Handler which gets executed when background's long pressed released. Pass to handle creation of a new event | function           | no       | All      | yes               |
| renderEvent              | Specify a custom event block                                 | function           | no       | All      | yes               |
| date                     | The date / dates of this timeline instance in ISO format (e.g. 2011-10-25) | string \|string[]  | no       | All      | yes               |
| eventTapped              | Use onEventPress instead                                     | function           | no       | All      | yes               |
| scrollToNow              | Should scroll to current time when loaded                    | boolean            | no       | All      | yes               |
| initialTime              | Initial time to scroll to                                    | object             | no       | All      | yes               |
| showNowIndicator         | Whether to show now indicator                                | boolean            | no       | All      | yes               |
| scrollOffset             | A scroll offset value that the timeline will sync with       | nmber              | no       | All      | yes               |
| onChangeOffset           | Listen to onScroll event of the timeline component           | function           | no       | All      | yes               |
| overlapEventsSpacing     | Spacing between overlapping events                           | number             | no       | All      | yes               |
| rightEdgeSpacing         | Spacing to keep at the right edge (for background press)     | number             | no       | All      | yes               |
| unavailableHours         | Range of available hours                                     | UnavailableHours[] | no       | All      | yes               |
| unavailableHoursColor    | Background color for unavailable hours                       | string             | no       | All      | yes               |
| numberOfDays             | The number of days to present in the timeline calendar       | number             | no       | All      | yes               |
| timelineLeftInset        | The left inset of the timeline calendar (sidebar width), default is 72 | number             | no       | All      | yes               |
| testID                   | Identifier for testing                                       | string             | no       | All      | yes               |

### WeekCalendar 

| Name        | Description                                       | Type    | Required | Platform | HarmonyOS Support |
| ----------- | ------------------------------------------------- | ------- | -------- | -------- | ----------------- |
| allowShadow | Whether to have shadow/elevation for the calendar | boolean | no       | All      | yes               |


## 遗留问题

## 其他

## 开源协议

本项目基于 [The MIT License (MIT)](https://github.com/wix/react-native-calendars/blob/master/LICENSE) ，请自由地享受和参与开源。