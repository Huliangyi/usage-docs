> Template version：v0.3.0

<p align="center">
  <h1 align="center"> <code>watermelondb</code> </h1>
</p>

This project is developed based on [watermelondb@[v0.28.1-0](https://github.com/Nozbe/WatermelonDB)].

Please go to the Releases page of the third-party library to check the matching version information: [@react-native-ohos/watermelondb Releases](Nozbe/WatermelonDB: 🍉 Reactive & asynchronous database for powerful React and React Native apps ⚡️(https://github.com/Nozbe/WatermelonDB)). For older versions that have not been released to npm, please refer to the Installation [Install Guide](/zh-cn/tgz-usage.md)。

 information:
| Third-party library version | Release information | Supported RN version |
| ---------- | -------------------------------------------------------------------------------------------------------------------------- | ------------ |
| v0.28.1-0    | [@react-native-ohos/watermelondb Releases](https://github.com/) | 0.72/0.77    |

## 1. Installation and Usage

Go to the project directory and execute the following instruction：

#### npm

```bash
npm install @react-native-ohos/watermelondb
```

#### yarn

```bash
yarn add @react-native-ohos/watermelondb
```

The following code demonstrates the basic usage scenarios of this library:

> [!WARNING] The library name imported remains unchanged during usage.
### watermelondb example
```js
import React, { useCallback, useEffect, useMemo, useState } from 'react';
import {
  Alert,
  FlatList,
  Pressable,
  SafeAreaView,
  ScrollView,
  StyleSheet,
  Text,
  View,
} from 'react-native';
import { Database } from '@react-native-ohos/watermelondb';
import SQLiteAdapter from '@react-native-ohos/watermelondb/adapters/sqlite';
import { DatabaseProvider, useDatabase } from '@react-native-ohos/watermelondb/react';
import { mySchema } from './models/schema';
import { dbModels } from './models/index.js';

const adapter = new SQLiteAdapter({
  dbName: 'WatermelonRelationDemo',
  schema: mySchema,
  jsi: false,
  log: (sql) => console.log('SQL执行:', sql),
  onSetUpError: (error) => {
    console.error('[WatermelonDemo*] 初始化数据库失败', error);
  },
});

const database = new Database({
  adapter,
  modelClasses: dbModels,
});

const SAMPLE_MOVIES = [
  {
    title: '星际穿越',
    posterImage:
      'https://image.tmdb.org/t/p/original/rAiYTfKGqDCRIIqo664sY9XZIvQ.jpg',
    genre: '科幻',
    description: '一段跨越宇宙与时间、寻找新家园的旅程。',
  },
  {
    title: '疯狂动物城',
    posterImage:
      'https://image.tmdb.org/t/p/original/hlK0e0wAQ3VLuJcsfIYPvb4JVud.jpg',
    genre: '动画',
    description: '一只兔子警官与狐狸搭档，揭开阴谋、守护城市。',
  },
  {
    title: '速度与激情 10',
    posterImage:
      'https://image.tmdb.org/t/p/original/qDRGPAcQoW8Wuig9bvoLpHwf1gU.jpg',
    genre: '动作',
    description: '家人永远是第一位，飙车、爆炸、热血永不停歇。',
  },
];

const SAMPLE_REVIEWS = [
  '剧情紧凑，完全停不下来！',
  '配乐太棒了，影院体验绝佳。',
  '主角魅力满分，期待续作。',
  '画面惊艳，值得二刷三刷。',
  '故事内核很温暖，看完心情很好。',
];

const randomItem = (items) => items[Math.floor(Math.random() * items.length)];

const formatDate = (value) => {
  if (!value) {
    return '未知';
  }
  try {
    const date = value instanceof Date ? value : new Date(value);
    return date.toISOString().slice(0, 10);
  } catch (error) {
    return '未知';
  }
};

const ActionButton = ({ label, onPress, type = 'default' }) => {
  const background =
    type === 'danger'
      ? styles.dangerButton
      : type === 'secondary'
      ? styles.secondaryButton
      : styles.primaryButton;
  return (
    <Pressable
      style={[styles.buttonWrapper, background]}
      onPress={onPress}
      android_ripple={{ color: 'rgba(255, 255, 255, 0.2)' }}>
      <Text style={styles.buttonText}>{label}</Text>
    </Pressable>
  );
};

const MovieCard = ({ movie, onAddReview, onRename, onDelete }) => {
  const [reviews, setReviews] = useState([]);
  const [movieInfo, setMovieInfo] = useState(movie.getMovie());

  useEffect(() => {
    const subscription = movie.reviews.observe().subscribe({
      next: (list) => setReviews(list),
      error: (error) => console.warn('订阅评论失败', error),
    });
    return () => subscription.unsubscribe();
  }, [movie]);

    // 订阅 movie 对象的变化，以便在更新时刷新 UI
    useEffect(() => {
      const subscription = movie.observe().subscribe({
        next: (updatedMovie) => {
          const newInfo = updatedMovie.getMovie();
          console.log('%c watermelondbConsoleLogger movie card updated:', 'color: #0e93e0;background: #aaefe5;', {
            id: updatedMovie.id,
            newTitle: newInfo.title,
          });
          setMovieInfo(newInfo);
        },
        error: (error) => console.warn('订阅电影变化失败', error),
      });
      return () => subscription.unsubscribe();
    }, [movie]);
  
    const info = movieInfo;

  return (
    <View style={styles.card}>
      <Text style={styles.movieTitle}>{info.title}</Text>
      <Text style={styles.movieGenre}>{info.genre}</Text>
      <Text style={styles.movieDesc}>{info.description}</Text>
      <Text style={styles.movieMeta}>上映日期：{formatDate(info.releaseDateAt)}</Text>
      <Text style={styles.movieMeta}>短评：{reviews.length} 条</Text>
      {reviews.slice(0, 2).map((review) => (
        <Text key={review.id} style={styles.reviewItem}>
          · {review.body}
        </Text>
      ))}
      {reviews.length > 2 ? (
        <Text style={styles.reviewItem}>· ……</Text>
      ) : null}
      <View style={styles.cardActions}>
        <ActionButton label="新增短评" onPress={() => onAddReview(movie)} />
        <ActionButton label="随机改名" type="secondary" onPress={() => onRename(movie)} />
        <ActionButton label="删除影片" type="danger" onPress={() => onDelete(movie)} />
      </View>
    </View>
  );
};

const MovieScreen = () => {
  const databaseInstance = useDatabase();
  const moviesCollection = useMemo(
    () => databaseInstance.collections.get('movies'),
    [databaseInstance],
  );

  const [movies, setMovies] = useState([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    const subscription = moviesCollection.query().observe().subscribe({
      next: (list) => {
        console.log('%c watermelondbConsoleLogger movies list updated:', 'color: #0e93e0;background: #aaefe5;', {
          count: list.length,
          titles: list.map(m => m.title),
        });
        setMovies(list);
        setLoading(false);
      },
      error: (error) => console.error('订阅电影列表失败', error),
    });
    return () => subscription.unsubscribe();
  }, [moviesCollection]);

  const seedDemoData = useCallback(async () => {
    console.log(
      '%c watermelondbConsoleLogger moviesCollection:',
      'color: #0e93e0;background: #aaefe5;',
      moviesCollection,
    );
    const current = await moviesCollection.query().fetch();
    console.log(
      '%c watermelondbConsoleLogger current:',
      'color: #0e93e0;background: #aaefe5;',
      current,
    );
    if (current.length > 0) {
      Alert.alert('提示', '数据库中已经有电影数据，无需重复导入。');
      return;
    }
    await databaseInstance.write(async () => {
      await Promise.all(
        SAMPLE_MOVIES.map((payload, index) =>
          moviesCollection.create((movie) => {
            movie.title = payload.title;
            movie.genre = payload.genre;
            movie.posterImage = payload.posterImage;
            movie.description = payload.description;
            movie.releaseDateAt = new Date(Date.now() - index * 24 * 60 * 60 * 1000);
          }),
        ),
      );
    });
  }, [databaseInstance, moviesCollection]);

  const addRandomMovie = useCallback(async () => {
    const payload = randomItem(SAMPLE_MOVIES);
    await databaseInstance.write(async () => {
      await moviesCollection.create((movie) => {
        movie.title = `${payload.title} · ${Math.floor(Math.random() * 100)}`;
        movie.genre = payload.genre;
        movie.posterImage = payload.posterImage;
        movie.description = payload.description;
        movie.releaseDateAt = new Date();
      });
    });
  }, [databaseInstance, moviesCollection]);

  const addReview = useCallback(
    async (movie) => {
      await databaseInstance.write(async () => {
        await movie.addReview(randomItem(SAMPLE_REVIEWS));
      });
    },
    [databaseInstance],
  );

  const renameMovie = useCallback(
    async (movie) => {
      try {
        console.log('%c watermelondbConsoleLogger renameMovie before:', 'color: #0e93e0;background: #aaefe5;', movie.title);
        await databaseInstance.write(async () => {
          await movie.update((record) => {
            const baseTitle = record.title.split(' · ')[0];
            const newTitle = `${baseTitle} · v${Math.floor(Math.random() * 10 + 1)}`;
            console.log('%c watermelondbConsoleLogger renameMovie updating:', 'color: #0e93e0;background: #aaefe5;', {
              oldTitle: record.title,
              baseTitle,
              newTitle,
            });
            record.title = newTitle;
          });
        });
        console.log('%c watermelondbConsoleLogger renameMovie after:', 'color: #0e93e0;background: #aaefe5;', movie.title);
      } catch (error) {
        console.error('[WatermelonDemo] 随机改名失败', error);
        Alert.alert('错误', `随机改名失败: ${error.message}`);
      }
    },
    [databaseInstance],
  );

  const deleteMovie = useCallback(
    async (movie) => {
      await databaseInstance.write(async () => movie.deleteMovie());
    },
    [databaseInstance],
  );

  const clearAll = useCallback(async () => {
    await databaseInstance.write(async () => {
      const allMovies = await moviesCollection.query().fetch();
      await Promise.all(allMovies.map((movie) => movie.deleteMovie()));
    });
  }, [databaseInstance, moviesCollection]);

  // 1. 测试关联查询：查询指定电影的所有评论
  const testRelationQuery = useCallback(async () => {
    if (movies.length === 0) {
      Alert.alert("提示", "请先添加电影数据");
      return;
    }
    try {
      const targetMovie = movies[0]; // 取第一个电影
      const reviews = await targetMovie.reviews.fetch(); // 测试 Relation.fetch()
      const reviewTexts = reviews.map(r => r.body).join("\n- ");
      Alert.alert(
        `电影《${targetMovie.title}》的评论`,
        reviewTexts || "暂无评论"
      );
    } catch (error) {
      console.error("关联查询测试失败", error);
      Alert.alert("错误", "关联查询测试失败：" + error.message);
    }
  }, [movies]);

  // 2. 测试批量添加评论（测试 has_many 关联批量操作）
  const testBulkAddReviews = useCallback(async () => {
    if (movies.length === 0) {
      Alert.alert("提示", "请先添加电影数据");
      return;
    }
    try {
      const targetMovie = movies[0];
      await databaseInstance.write(async () => {
        // 批量添加3条评论
        for (let i = 0; i < 3; i++) {
          await targetMovie.addReview(`批量测试评论 ${i + 1}：${randomItem(SAMPLE_REVIEWS)}`);
        }
      });
      Alert.alert("成功", `已为《${targetMovie.title}》批量添加3条评论`);
    } catch (error) {
      console.error("批量添加评论测试失败", error);
      Alert.alert("错误", "批量添加评论失败：" + error.message);
    }
  }, [movies, databaseInstance]);

  // 3. 测试事务回滚（故意制造错误，验证事务原子性）
  const testTransactionRollback = useCallback(async () => {
    if (movies.length === 0) {
      Alert.alert("提示", "请先添加电影数据");
      return;
    }
    try {
      const targetMovie = movies[0];
      await databaseInstance.write(async () => {
        // 第一步：正常添加评论
        await targetMovie.addReview("事务测试：这是一条正常评论");
        // 第二步：故意抛出错误，验证事务回滚（上面的评论应被撤销）
        throw new Error("故意触发事务回滚测试");
      });
    } catch (error) {
      console.warn("事务回滚测试触发", error.message);
      // 验证评论是否被回滚
      const reviews = await targetMovie.reviews.fetch();
      const hasTestReview = reviews.some(r => r.body.includes("事务测试"));
      Alert.alert(
        "事务回滚测试结果",
        hasTestReview 
          ? "测试失败：事务未回滚" 
          : "测试成功：事务已回滚（错误前的操作被撤销）"
      );
    }
  }, [movies, databaseInstance]);

  // 在 MovieScreen 组件的 useCallback 方法区域添加
  const deleteReview = useCallback(
    async (review) => {
      try {
        await databaseInstance.write(async () => {
          await review.deleteReview(); // 调用 Review 模型的 deleteReview 方法
        });
        Alert.alert("成功", "评论已删除");
      } catch (error) {
        console.error("删除评论失败", error);
        Alert.alert("错误", `删除评论失败: ${error.message}`);
      }
    },
    [databaseInstance]
  );

  return (
    <SafeAreaView style={styles.container}>
      <ScrollView contentContainerStyle={styles.content}>
        <Text style={styles.title}>WatermelonDB 示例</Text>
        <View style={styles.actionRow}>
          <ActionButton label="导入示例电影" onPress={seedDemoData} />
          <ActionButton label="随机新增" type="secondary" onPress={addRandomMovie} />
          <ActionButton label="清空所有" type="danger" onPress={clearAll} />
          <ActionButton label="测试关联查询" type="secondary" onPress={testRelationQuery} />
          <ActionButton label="测试批量添加评论" onPress={testBulkAddReviews} />
          <ActionButton label="测试事务回滚" type="danger" onPress={testTransactionRollback} />
        </View>
        <Text style={styles.countText}>当前共有 {movies.length} 部电影</Text>
        {loading ? (
          <Text style={styles.loadingText}>正在加载数据...</Text>
        ) : movies.length === 0 ? (
          <Text style={styles.loadingText}>暂无电影，请先导入示例数据。</Text>
        ) : (
          movies.map((movie) => (
            <MovieCard
              key={movie.id}
              movie={movie}
              onAddReview={addReview}
              onRename={renameMovie}
              onDelete={deleteMovie}
            />
          ))
        )}
      </ScrollView>
    </SafeAreaView>
  );
};

export default function WatermelonRelaDemo() {
  console.log('%c watermelondbConsoleLogger WatermelonDemo:', 'color: #0e93e0;background: #aaefe5;', 'WatermelonDemo');
  return (
    <DatabaseProvider database={database}>
      <MovieScreen />
    </DatabaseProvider>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#0b132b',
  },
  content: {
    padding: 16,
    paddingBottom: 32,
  },
  title: {
    fontSize: 24,
    fontWeight: 'bold',
    color: '#f9f9f9',
    marginBottom: 8,
  },
  subtitle: {
    fontSize: 14,
    color: '#c5c9d3',
    marginBottom: 16,
    lineHeight: 20,
  },
  actionRow: {
    flexDirection: 'row',
    flexWrap: 'wrap',
    gap: 12,
    marginBottom: 16,
  },
  countText: {
    color: '#f9f9f9',
    marginBottom: 12,
  },
  loadingText: {
    color: '#c5c9d3',
    fontStyle: 'italic',
  },
  card: {
    backgroundColor: '#1c2541',
    borderRadius: 12,
    padding: 16,
    marginBottom: 16,
  },
  movieTitle: {
    fontSize: 18,
    fontWeight: 'bold',
    color: '#ffffff',
  },
  movieGenre: {
    color: '#5bc0be',
    marginTop: 4,
  },
  movieDesc: {
    color: '#d1d5db',
    marginTop: 8,
    lineHeight: 18,
  },
  movieMeta: {
    color: '#9aa0ac',
    marginTop: 4,
  },
  reviewItem: {
    color: '#c5c9d3',
    marginTop: 4,
  },
  cardActions: {
    flexDirection: 'row',
    flexWrap: 'wrap',
    gap: 10,
    marginTop: 12,
  },
  buttonWrapper: {
    paddingVertical: 8,
    paddingHorizontal: 14,
    borderRadius: 999,
  },
  primaryButton: {
    backgroundColor: '#5bc0be',
  },
  secondaryButton: {
    backgroundColor: '#3a506b',
  },
  dangerButton: {
    backgroundColor: '#ef476f',
  },
  buttonText: {
    color: '#fff',
    fontWeight: '600',
  },
});
```

## Link

This step is a guide for manually configuring native dependencies.
First, you need to open the HarmonyOS project harmony in the project using DevEco Studio.

### 1.Add overrides field to oh-package.json in the project root directory

```json
{
  "overrides": {
    "@rnoh/react-native-openharmony" : "./react_native_openharmony"
  }
}
```

### 2. There are currently two methods:

Import via har package (this method will be deprecated after the IDE improves related functions, and it is the preferred method currently);
Link source code directly.

Method 1: Import via har package (recommended)

> [!TIP] The HAR package can be found in the harmony subfolder of the third-party library's installation directory.

Open the entry/oh-package.json5 file and append the following dependencies:

```json
"dependencies": {
    "@rnoh/react-native-openharmony": "0.72.32",
    "@react-native-ohos/watermelondb": "file:../../../harmony/watermelondb"
  }
```

Click the sync button at the top right corner.

Or run this command in the terminal:

```bash
cd entry
ohpm install
```

Method 2: Link the source code directly

> [!TIP] For direct source code linking, refer to [Direct Source Code Linking Instructions](/zh-cn/link-source-code.md)

### 3.Configure CMakeLists and import WatermelonDBPackage

open `entry/src/main/cpp/CMakeLists.txt`，add：

```diff
project(rnapp)
cmake_minimum_required(VERSION 3.4.1)
set(CMAKE_SKIP_BUILD_RPATH TRUE)
set(RNOH_APP_DIR "${CMAKE_CURRENT_SOURCE_DIR}")
set(NODE_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../../../node_modules")
set(OH_MODULE_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")
set(RNOH_CPP_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules/@rnoh/react-native-openharmony/src/main/cpp")
set(RNOH_GENERATED_DIR "${CMAKE_CURRENT_SOURCE_DIR}/generated")
set(LOG_VERBOSITY_LEVEL 1)
set(CMAKE_ASM_FLAGS "-Wno-error=unused-command-line-argument -Qunused-arguments")
set(CMAKE_CXX_FLAGS "-fstack-protector-strong -Wl,-z,relro,-z,now,-z,noexecstack -s -fPIE -pie")
set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")

set(WITH_HITRACE_SYSTRACE 1) # for other CMakeLists.txt files to use
add_compile_definitions(WITH_HITRACE_SYSTRACE)

add_subdirectory("${RNOH_CPP_DIR}" ./rn)

# RNOH_BEGIN: manual_package_linking_1
# RNOH_END: manual_package_linking_1

file(GLOB GENERATED_CPP_FILES "${CMAKE_CURRENT_SOURCE_DIR}/generated/*.cpp") # this line is needed by codegen v1

add_subdirectory("${OH_MODULES}/@react-native-ohos/watermelondb/src/main/cpp" ./watermelondb)



add_library(rnoh_app SHARED
    ${GENERATED_CPP_FILES}
    "./PackageProvider.cpp"
    "${RNOH_CPP_DIR}/RNOHAppNapiBridge.cpp"
)
target_link_libraries(rnoh_app PUBLIC rnoh)

# RNOH_BEGIN: manual_package_linking_2
target_link_libraries(rnoh_app PUBLIC watermelondb)


# RNOH_END: manual_package_linking_2
```

open `entry/src/main/cpp/PackageProvider.cpp`，add：

```diff
#include "RNOH/PackageProvider.h"
#include "generated/RNOHGeneratedPackage.h"
 #include "WatermelondbPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(
    Package::Context ctx) {
  return {
      std::make_shared<RNOHGeneratedPackage>(ctx), // generated by codegen v1
         std::make_shared<WatermelondbPackage>(ctx)
  };
}
```

### 4. Import the watermelondb module on the ArkTS side

open `entry/src/main/ets/RNPackagesFactory.ts`，add：

```diff
...
+ import type {RNPackageContext, RNPackage} from '@rnoh/react-native-openharmony/ts';
+ import { WatermelonDBPackage } from '@react-native-ohos/watermelondb';

+ export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
+  return [
+    new WatermelonDBPackage(ctx)
+  ];
+ }
...
...
```

### 5.Run

Click the sync button in the upper right corner.

Alternatively, execute the following command in the terminal:

```bash
cd entry
ohpm install
```

Then compile and run the project.

##  Constraints and Limitations

### Compatibility Support

The content of this document has been verified based on the following versions：
1. RNOH：0.72.90; SDK：HarmonyOS NEXT Developer DB3; IDE: DevEco Studio: 5.0.5.220; ROM：NEXT.0.0.105;
2. RNOH：0.77.18; SDK：HarmonyOS 6.0.0 Release; IDE: DevEco Studio 6.0.0.858; ROM：6.0.0.112;

#### Add permissions to module.json5 under the entry directory.

Open `entry/src/main/module.json5`，add：

```diff
...
"requestPermissions": [
+  {
+    "name": "ohos.permission.INTERNET",
+  }
]
```

#### Add the reason for applying for the above permissions in the entry directory

Open `entry/src/main/resources/base/element/string.json`，add：

```diff
...
{
  "string": [
+    {
+      "name": "module_desc",
+      "value": "moudle description"
+    },
+    {
+      "name": "EntryAbility_desc",
+      "value": "description"
+    },
+    {
+      "name": "EntryAbility_label",
+      "value": "WatermelonDB"
+    },
  ]
}
```

## Properties

> [!TIP] "Platform"This column shows which platforms the property supports in the original third-party library。

> [!TIP] "HarmonyOS Support"A value of "yes" in this column means the HarmonyOS platform supports the property; "no" means it does not; "partially" means partial support. The usage method is consistent across platforms, and the effect is comparable to that on iOS or Android。

**Collection class**
| Name                                          | Description                                   | Type     | Required | Platform    | HarmonyOS Support |
| --------------------------------------------- | --------------------------------------------- | -------- | -------- | ----------- | ----------------- |
| db                                            | Get the reference to the database instance that this collection belongs to                | function | no       | iOS/Android | yes               |
| find                                          | Query for matching records in the collection based on specified conditions              | function | no       | iOS/Android | yes               |
| findAndObserve                                | Query records and establish responsive observation to monitor data changes        | function | no       | iOS/Android | yes               |
| create                                        | Create and save new records in the collection                      | function | no       | iOS/Android | yes               |
| prepareCreate                                 | Pre - create a record object without immediately persisting it to the database          | function | no       | iOS/Android | yes               |
| prepareCreateFromDirtyRaw                     | Pre - create a record object from raw unvalidated data            | function | no       | iOS/Android | yes               |
| disposableFromDirtyRaw                        | Create a one - time temporary record based on raw dirty data        | function | no       | iOS/Android | yes               |
| table                                         | Get the name of the database table corresponding to this collection                  | function | no       | iOS/Android | yes               |
| schema                                        | Get the data table structure definition corresponding to this collection                | function | no       | iOS/Android | yes               |
| experimentalSubscribe                         | Subscribe to collection - level data change notifications                    | function | no       | iOS/Android | yes               |

**Database class**
| Name                                          | Description                                   | Type     | Required | Platform    | HarmonyOS Support |
| --------------------------------------------- | --------------------------------------------- | -------- | -------- | ----------- | ----------------- |
| get                                           | Retrieve a specific record from the database according to the model class and ID        | function | no       | iOS/Android | yes               |
| localStorage                                  | Get the local storage adapter of the database for key - value pair data      | function | no       | iOS/Android | yes               |
| batch                                         | Create batch operations to efficiently perform multiple database writes         | function | no       | iOS/Android | yes               |
| write                                         | Perform database modification operations in a write transaction                | function | no       | iOS/Android | yes               |
| read                                          | Perform database query operations in a read - only transaction                | function | no       | iOS/Android | yes               |
| action                                        | Perform database actions that require read and write permissions                  | function | no       | iOS/Android | yes               |
| withChangesForTables                          | Create an observer that monitors data changes in specified tables                | function | no       | iOS/Android | yes               |
| experimentalSubscribe                         | Subscribe to database - level change notifications                      | function | no       | iOS/Android | yes               |
| unsafeResetDatabase                           | Completely reset the database and clear all data                  | function | no       | iOS/Android | yes               |
| \_ensurelnWtiter                              | Ensure that the current operation is executed in the write thread                  | function | no       | iOS/Android | yes               |
| \_fataError                                   | Handle database fatal errors and terminate the connection                  | function | no       | iOS/Android | yes               |

**Relation class**
| Name                                          | Description                                   | Type     | Required | Platform    | HarmonyOS Support |
| --------------------------------------------- | --------------------------------------------- | -------- | -------- | ----------- | ----------------- |
| get id                                        | Get the unique identifier of the associated target model                  | function | no       | iOS/Android | yes               |
| set id                                        | Set the identifier value of the associated target model                    | function | no       | iOS/Android | yes               |
| fetch                                         | Asynchronously obtain the promise of complete data of the associated record                | function | no       | iOS/Android | yes               |
| then                                          | Support Promise chain calls to process asynchronously obtained associated data | function | no       | iOS/Android | yes               |
| set                                           | Establish an association relationship with another model instance                | function | no       | iOS/Android | yes               |
| observe                                       | Monitor real - time changes in associated model data                    | function | no       | iOS/Android | yes               |

**Model class**
| Name                                          | Description                                   | Type     | Required | Platform    | HarmonyOS Support |
| --------------------------------------------- | --------------------------------------------- | -------- | -------- | ----------- | ----------------- |
| associations                                  | Define the association relationship mapping between the model and other data tables        | function | no       | iOS/Android | yes               |
| prepareMarkAsDeleted                          | Mark as deleted status                                | function | no       | iOS/Android | yes               |
| \_getChanges                                  | Get the model change observation object                          | function | no       | iOS/Android | yes               |
| get id                                        | Get the unique identifier of the instance                          | function | no       | iOS/Android | yes               |
| get syncStatus                                | Get the data synchronization status                              | function | no       | iOS/Android | yes               |
| update                                        | Update the model and submit immediately                            | function | no       | iOS/Android | yes               |
| prepareUpdate                                 | Prepare for update                                      | function | no       | iOS/Android | yes               |
| prepareDestroyPermanently                     | Prepare for permanent destruction without execution                          | function | no       | iOS/Android | yes               |
| markAsDeleted                                 | Delete the model and submit                                | function | no       | iOS/Android | yes               |
| destroyPermanently                            | Permanently delete model records                              | function | no       | iOS/Android | yes               |
| experimentalMarkAsDeleted                     | Soft delete function                                    | function | no       | iOS/Android | yes               |
| experimentalDestroyPermanently                | Permanent delete function                                  | function | no       | iOS/Android | yes               |
| observe                                       | Monitor model data changes                              | function | no       | iOS/Android | yes               |
| collection                                    | Get the associated data set                              | function | no       | iOS/Android | yes               |
| get collections                               | Get all collection mappings                              | function | no       | iOS/Android | yes               |
| get database                                  | Get the database instance                                | function | no       | iOS/Android | yes               |
| get db                                        | Get the database instance                                | function | no       | iOS/Android | yes               |
| get asModel                                   | Return its own instance                                  | function | no       | iOS/Android | yes               |
| callWriter                                    | Perform operations in the write thread                            | function | no       | iOS/Android | yes               |
| callReader                                    | Perform queries in the read thread                            | function | no       | iOS/Android | yes               |
| subAction                                     | Perform sub - operations in a transaction                            | function | no       | iOS/Android | yes               |
| get table                                     | Get the corresponding data table name                              | function | no       | iOS/Android | yes               |
| prepareCreate                                 | Prepare to create a model                                  | function | no       | iOS/Android | yes               |
| \_prepareCreateFromDirtyRaw                   | Create a model from dirty data                              | function | no       | iOS/Android | yes               |
| \_disposableFromDirtyRaw                      | Create a one - time model                                | function | no       | iOS/Android | yes               |
| experimentalSubscribe                         | Experimental subscription to model changes                            | function | no       | iOS/Android | yes               |
| \_notifyChanged                               | Internally notify model changes                              | function | no       | iOS/Android | yes               |
| \_notifyDestroyed                             | Internally notify model destruction                              | function | no       | iOS/Android | yes               |
| \_getRaw                                      | Internally get the original field value                            | function | no       | iOS/Android | yes               |
| \_setRaw                                      | Internally set field values and mark changes                      | function | no       | iOS/Android | yes               |
| \_dangerouslySetRawWithoutMarkingColumnChange | Internally unsafely set field values                          | function | no       | iOS/Android | yes               |
| \_ensureCanSetRaw                             | Internally ensure that raw values can be set                          | function | no       | iOS/Android | yes               |
| \_ensureNotDisposable                         | Internally ensure non - disposable instances                          | function | no       | iOS/Android | yes               |

**Query class**
| Name                                          | Description                                   | Type     | Required | Platform    | HarmonyOS Support |
| --------------------------------------------- | --------------------------------------------- | -------- | -------- | ----------- | ----------------- |
| pipe                                          | Perform chain conversion operations on query results                    | function | no       | iOS/Android | yes               |
| fetch                                         | Execute the query immediately to get results                          | function | no       | iOS/Android | yes               |
| then                                          | Support Promise chain calls for query results                 | function | no       | iOS/Android | yes               |
| observe                                       | Monitor real - time changes in query results                        | function | no       | iOS/Android | yes               |
| observeWithColumns                            | Monitor query results of specific field changes                    | function | no       | iOS/Android | yes               |
| fetchCount                                    | Get the quantity statistics of query results                        | function | no       | iOS/Android | yes               |
| get count                                     | Get the total number of query results                              | function | no       | iOS/Android | yes               |
| observeCount                                  | Monitor changes in the number of query results                        | function | no       | iOS/Android | yes               |
| fetchIds                                      | Get the ID list of query results                        | function | no       | iOS/Android | yes               |
| unsafeFetchRaw                                | Unsafely get raw query data                      | function | no       | iOS/Android | yes               |
| experimentalSubscribe                         | Experimental query subscription function                            | function | no       | iOS/Android | yes               |
| experimentalSubscribeWithColumns              | Experimental field change subscription                            | function | no       | iOS/Android | yes               |
| experimentalSubscribeToCount                  | Experimental quantity change subscription                            | function | no       | iOS/Android | yes               |
| markAllAsDeleted                              | Mark all query results as soft deleted                      | function | no       | iOS/Android | yes               |
| destroyAllPermanently                         | Permanently delete all query results                          | function | no       | iOS/Android | yes               |
| get modelClass                                | Get the model class corresponding to the query                          | function | no       | iOS/Android | yes               |
| get table                                     | Get the main table name of the query                            | function | no       | iOS/Android | yes               |
| get secondaryTables                           | Get the associated tables involved in the query                          | function | no       | iOS/Android | yes               |
| get allTables                                 | Get all tables related to the query                            | function | no       | iOS/Android | yes               |
| get associations                              | Get the association relationships of the query                            | function | no       | iOS/Android | yes               |
| serialize                                     | Serialize the query into a transferable format                        | function | no       | iOS/Android | yes               |

**Schema class**
| Name                                          | Description                                   | Type     | Required | Platform    | HarmonyOS Support |
| --------------------------------------------- | --------------------------------------------- | -------- | -------- | ----------- | ----------------- |
| tableName                                     | Define the name of the database table                            | function | no       | iOS/Android | yes               |
| columnName                                    | Define the name of the database field                          | function | no       | iOS/Android | yes               |
| appSchema                                     | Define the structural schema of the entire application database                  | function | no       | iOS/Android | yes               |
| validateColumnsSchema                         | Verify the validity of the field schema definition                      | function | no       | iOS/Android | yes               |
| tableSchema                                   | Define the structure and field configuration of a single data table                | function | no       | iOS/Android | yes               |

## Pending Issues

- [ ] The onFacesDetected capability cannot be implemented. [issue#1](https://github.com/react-native-oh-library/react-native-camera/issues/8)

## Others

- Attributes: The notAuthorizedView and pendingAuthorizationView attributes are exclusive to Android. They refer to the UIs displayed when applying for authorization, while HarmonyOS already provides a pop-up window for the authorization process.
- This attribute is exclusive to the Android platform and does not take effect on iOS systems. [Refer to the README file of the source library for details](https://github.com/react-native-camera/react-native-camera/blob/v3.40.0/docs/RNCamera.md#android-ratio)

## Open Source License

This project is based on [The MIT License (MIT)](https://github.com/Nozbe/WatermelonDB/blob/master/LICENSE) ，Feel free to enjoy and contribute to the open source project。
