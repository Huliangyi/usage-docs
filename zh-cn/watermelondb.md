> 模板版本：v0.3.0

<p align="center">
  <h1 align="center"> <code>watermelondb</code> </h1>
</p>

本项目基于 [watermelondb@[v0.28.1-0](https://github.com/Nozbe/WatermelonDB)]开发。

请到三方库的 Releases 发布地址查看配套的版本信息：[@react-native-ohos/watermelondb Releases]([Nozbe/WatermelonDB：🍉 适用于强大 React 和 React Native 应用 ⚡️ 的反应式与异步数据库](https://github.com/Nozbe/WatermelonDB))。对于未发布到 npm 的旧版本，请参考[安装指南](/zh-cn/tgz-usage.md)安装 tgz 包。

| 三方库版本 | 发布信息                                                                                                                   | 支持 RN 版本 |
| ---------- | -------------------------------------------------------------------------------------------------------------------------- | ------------ |
| v0.28.1-0    | [@react-native-ohos/watermelondb Releases](https://github.com/) | 0.72/0.77    |

## 1. 安装与使用

进入到工程目录并输入以下命令：

#### npm

```bash
npm install @react-native-ohos/watermelondb
```

#### yarn

```bash
yarn add @react-native-ohos/watermelondb
```

下面的代码展示了这个库的基本使用场景：

> [!WARNING] 使用时 import 的库名不变。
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

此步骤为手动配置原生依赖项的指导。

首先需要使用 DevEco Studio 打开项目里的 HarmonyOS 工程 `harmony`。

### 1.在工程根目录的 `oh-package.json` 添加 overrides字段

为了让工程依赖同一个版本的 RN SDK，需要在工程根目录的 `oh-package.json5` 添加 overrides 字段，指向工程需要使用的 RN SDK 版本。替换的版本既可以是一个具体的版本号，也可以是一个模糊版本，还可以是本地存在的 HAR 包或源码目录。

关于该字段的作用请阅读[官方说明](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides-V5/ide-oh-package-json5-V5#zh-cn_topic_0000001792256137_overrides)：

```json
{
  "overrides": {
    "@rnoh/react-native-openharmony" : "./react_native_openharmony"
  }
}
```

### 2. 引入原生端代码

目前有两种方法：

1. 通过 har 包引入（在 IDE 完善相关功能后该方法会被遗弃，目前首选此方法）；
2. 直接链接源码。

方法一：通过 har 包引入（推荐）

> [!TIP] har 包位于三方库安装路径的 `harmony` 文件夹下。

打开 `entry/oh-package.json5`，添加以下依赖

```json
"dependencies": {
    "@rnoh/react-native-openharmony": "0.72.32",
    "@react-native-ohos/watermelondb": "file:../../../harmony/watermelondb"
  }
```

点击右上角的 `sync` 按钮

或者在终端执行：

```bash
cd entry
ohpm install
```

方法二：直接链接源码

> [!TIP] 如需使用直接链接源码，请参考[直接链接源码说明](/zh-cn/link-source-code.md)

### 3. 配置 CMakeLists 和引入 WatermelonDBPackage

打开 `entry/src/main/cpp/CMakeLists.txt`，添加：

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

打开 `entry/src/main/cpp/PackageProvider.cpp`，添加：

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

### 4. 在 ArkTs 侧引入 watermelondb 组件

找到 `entry/src/main/ets/RNPackagesFactory.ts`，添加：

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

### 5.运行

点击右上角的 `sync` 按钮

或者在终端执行：

```bash
cd entry
ohpm install
```

然后编译、运行即可。

##  约束与限制

### 兼容性

本文档内容基于以下版本验证通过：
1. RNOH：0.72.90; SDK：HarmonyOS NEXT Developer DB3; IDE: DevEco Studio: 5.0.5.220; ROM：NEXT.0.0.105;
2. RNOH：0.77.18; SDK：HarmonyOS 6.0.0 Release; IDE: DevEco Studio 6.0.0.858; ROM：6.0.0.112;

###  权限要求

#### 在 entry 目录下的 module.json5 中添加权限

打开 `entry/src/main/module.json5`，添加：

```diff
...
"requestPermissions": [
+  {
+    "name": "ohos.permission.INTERNET",
+  }
]
```

#### 在 entry 目录下添加申请以上权限的原因

打开 `entry/src/main/resources/base/element/string.json`，添加：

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

## 属性

> [!TIP] "Platform"列表示该属性在原三方库上支持的平台。

> [!TIP] "HarmonyOS Support"列为 yes 表示 HarmonyOS 平台支持该属性；no 则表示不支持；partially 表示部分支持。使用方法跨平台一致，效果对标 iOS 或 Android 的效果。

**Collection 类**
| Name                                          | Description                                   | Type     | Required | Platform    | HarmonyOS Support |
| --------------------------------------------- | --------------------------------------------- | -------- | -------- | ----------- | ----------------- |
| db                                            | 获取该集合所属的数据库实例引用                | function | no       | iOS/Android | yes               |
| find                                          | 根据指定条件查询集合中匹配的记录              | function | no       | iOS/Android | yes               |
| findAndObserve                                | 查询记录并建立响应式观察以监听数据变更        | function | no       | iOS/Android | yes               |
| create                                        | 在集合中创建并保存新纪录                      | function | no       | iOS/Android | yes               |
| prepareCreate                                 | 预创建记录对象但不立即持久化到数据库          | function | no       | iOS/Android | yes               |
| prepareCreateFromDirtyRaw                     | 从原始未经验证的数据预创建记录对象            | function | no       | iOS/Android | yes               |
| disposableFromDirtyRaw                        | 基于原始脏数据创建一次性使用的临时记录        | function | no       | iOS/Android | yes               |
| table                                         | 获取该集合对应的数据库表名称                  | function | no       | iOS/Android | yes               |
| schema                                        | 获取该集合对应的数据表结构定义                | function | no       | iOS/Android | yes               |
| experimentalSubscribe                         | 订阅集合级别的数据变更通知                    | function | no       | iOS/Android | yes               |

**Database 类**
| Name                                          | Description                                   | Type     | Required | Platform    | HarmonyOS Support |
| --------------------------------------------- | --------------------------------------------- | -------- | -------- | ----------- | ----------------- |
| get                                           | 根据模型类型和 ID 从数据库获取特定记录        | function | no       | iOS/Android | yes               |
| localStorage                                  | 获取数据库的本地存储适配器用于键值对数据      | function | no       | iOS/Android | yes               |
| batch                                         | 创建批量操作以高效执行多个数据库写入          | function | no       | iOS/Android | yes               |
| write                                         | 在写入事务中执行数据库修改操作                | function | no       | iOS/Android | yes               |
| read                                          | 在只读事务中执行数据库查询操作                | function | no       | iOS/Android | yes               |
| action                                        | 执行需要读写权限的数据库动作                  | function | no       | iOS/Android | yes               |
| withChangesForTables                          | 创建监听指定表数据变更的观察者                | function | no       | iOS/Android | yes               |
| experimentalSubscribe                         | 订阅数据库级别的变更通知                      | function | no       | iOS/Android | yes               |
| unsafeResetDatabase                           | 完全重置数据库并清除所有数据                  | function | no       | iOS/Android | yes               |
| \_ensurelnWtiter                              | 确保当前在写入线程中执行操作                  | function | no       | iOS/Android | yes               |
| \_fataError                                   | 处理数据库致命错误并终止连接                  | function | no       | iOS/Android | yes               |

**Relation 类**
| Name                                          | Description                                   | Type     | Required | Platform    | HarmonyOS Support |
| --------------------------------------------- | --------------------------------------------- | -------- | -------- | ----------- | ----------------- |
| get id                                        | 获取关联目标模型的唯一标识符                  | function | no       | iOS/Android | yes               |
| set id                                        | 设置关联目标模型的标识符值                    | function | no       | iOS/Android | yes               |
| fetch                                         | 异步获取关联记录的完整数据承诺                | function | no       | iOS/Android | yes               |
| then                                          | 支持 Promise 链式调用，处理异步获取的关联数据 | function | no       | iOS/Android | yes               |
| set                                           | 建立与另一个模型实例的关联关系                | function | no       | iOS/Android | yes               |
| observe                                       | 监听关联模型数据的实时变化                    | function | no       | iOS/Android | yes               |

**Model 类**
| Name                                          | Description                                   | Type     | Required | Platform    | HarmonyOS Support |
| --------------------------------------------- | --------------------------------------------- | -------- | -------- | ----------- | ----------------- |
| associations                                  | 定义模型与其他数据表之间的关联关系映射        | function | no       | iOS/Android | yes               |
| prepareMarkAsDeleted                          | 标记为删除状态                                | function | no       | iOS/Android | yes               |
| \_getChanges                                  | 获取模型变更观察对象                          | function | no       | iOS/Android | yes               |
| get id                                        | 获取实例的唯一标识符                          | function | no       | iOS/Android | yes               |
| get syncStatus                                | 获取数据同步状态                              | function | no       | iOS/Android | yes               |
| update                                        | 更新模型并立即提交                            | function | no       | iOS/Android | yes               |
| prepareUpdate                                 | 准备更新                                      | function | no       | iOS/Android | yes               |
| prepareDestroyPermanently                     | 准备永久销毁但不执行                          | function | no       | iOS/Android | yes               |
| markAsDeleted                                 | 删除模型并提交                                | function | no       | iOS/Android | yes               |
| destroyPermanently                            | 永久删除模型记录                              | function | no       | iOS/Android | yes               |
| experimentalMarkAsDeleted                     | 软删除功能                                    | function | no       | iOS/Android | yes               |
| experimentalDestroyPermanently                | 永久删除功能                                  | function | no       | iOS/Android | yes               |
| observe                                       | 监听模型数据变化                              | function | no       | iOS/Android | yes               |
| collection                                    | 获取所属数据集合                              | function | no       | iOS/Android | yes               |
| get collections                               | 获取所有集合映射                              | function | no       | iOS/Android | yes               |
| get database                                  | 获取数据库实例                                | function | no       | iOS/Android | yes               |
| get db                                        | 获取数据库实例                                | function | no       | iOS/Android | yes               |
| get asModel                                   | 返回自身实例                                  | function | no       | iOS/Android | yes               |
| callWriter                                    | 在写入线程执行操作                            | function | no       | iOS/Android | yes               |
| callReader                                    | 在读取线程执行查询                            | function | no       | iOS/Android | yes               |
| subAction                                     | 在事务中执行子操作                            | function | no       | iOS/Android | yes               |
| get table                                     | 获取对应数据表名                              | function | no       | iOS/Android | yes               |
| prepareCreate                                 | 准备创建模型                                  | function | no       | iOS/Android | yes               |
| \_prepareCreateFromDirtyRaw                   | 从脏数据创建模型                              | function | no       | iOS/Android | yes               |
| \_disposableFromDirtyRaw                      | 创建一次性模型                                | function | no       | iOS/Android | yes               |
| experimentalSubscribe                         | 实验性订阅模型变更                            | function | no       | iOS/Android | yes               |
| \_notifyChanged                               | 内部通知模型变更                              | function | no       | iOS/Android | yes               |
| \_notifyDestroyed                             | 内部通知模型销毁                              | function | no       | iOS/Android | yes               |
| \_getRaw                                      | 内部获取原始字段值                            | function | no       | iOS/Android | yes               |
| \_setRaw                                      | 内部设置字段值并标记变更                      | function | no       | iOS/Android | yes               |
| \_dangerouslySetRawWithoutMarkingColumnChange | 内部不安全设置字段值                          | function | no       | iOS/Android | yes               |
| \_ensureCanSetRaw                             | 内部确保可设置原始值                          | function | no       | iOS/Android | yes               |
| \_ensureNotDisposable                         | 内部确保非一次性实例                          | function | no       | iOS/Android | yes               |

**Query 类**
| Name                                          | Description                                   | Type     | Required | Platform    | HarmonyOS Support |
| --------------------------------------------- | --------------------------------------------- | -------- | -------- | ----------- | ----------------- |
| pipe                                          | 对查询结果进行链式转换操作                    | function | no       | iOS/Android | yes               |
| fetch                                         | 立即执行查询获取结果                          | function | no       | iOS/Android | yes               |
| then                                          | 支持 Promise 链式调用查询结果                 | function | no       | iOS/Android | yes               |
| observe                                       | 监听查询结果的实时变化                        | function | no       | iOS/Android | yes               |
| observeWithColumns                            | 监听特定字段变化的查询结果                    | function | no       | iOS/Android | yes               |
| fetchCount                                    | 获取查询结果的数量统计                        | function | no       | iOS/Android | yes               |
| get count                                     | 获取查询结果总数                              | function | no       | iOS/Android | yes               |
| observeCount                                  | 监听查询结果数量的变化                        | function | no       | iOS/Android | yes               |
| fetchIds                                      | 获取查询结果的 ID 列表                        | function | no       | iOS/Android | yes               |
| unsafeFetchRaw                                | 不安全地获取原始查询数据                      | function | no       | iOS/Android | yes               |
| experimentalSubscribe                         | 实验性查询订阅功能                            | function | no       | iOS/Android | yes               |
| experimentalSubscribeWithColumns              | 实验性字段变化订阅                            | function | no       | iOS/Android | yes               |
| experimentalSubscribeToCount                  | 实验性数量变化订阅                            | function | no       | iOS/Android | yes               |
| markAllAsDeleted                              | 标记所有查询结果为软删除                      | function | no       | iOS/Android | yes               |
| destroyAllPermanently                         | 永久删除所有查询结果                          | function | no       | iOS/Android | yes               |
| get modelClass                                | 获取查询对应的模型类                          | function | no       | iOS/Android | yes               |
| get table                                     | 获取查询的主表名称                            | function | no       | iOS/Android | yes               |
| get secondaryTables                           | 获取查询涉及的关联表                          | function | no       | iOS/Android | yes               |
| get allTables                                 | 获取查询所有相关表                            | function | no       | iOS/Android | yes               |
| get associations                              | 获取查询的关联关系                            | function | no       | iOS/Android | yes               |
| serialize                                     | 序列化查询为可传输格式                        | function | no       | iOS/Android | yes               |

**Schema 类**
| Name                                          | Description                                   | Type     | Required | Platform    | HarmonyOS Support |
| --------------------------------------------- | --------------------------------------------- | -------- | -------- | ----------- | ----------------- |
| tableName                                     | 定义数据库表的名称                            | function | no       | iOS/Android | yes               |
| columnName                                    | 定义数据库字段的名称                          | function | no       | iOS/Android | yes               |
| appSchema                                     | 定义整个应用数据库的结构模式                  | function | no       | iOS/Android | yes               |
| validateColumnsSchema                         | 验证字段模式定义的合法性                      | function | no       | iOS/Android | yes               |
| tableSchema                                   | 定义单个数据表的结构和字段配置                | function | no       | iOS/Android | yes               |

## 5.遗留问题

- [ ] onFacesDetected 能力无法实现 [issue#1](https://github.com/react-native-oh-library/react-native-camera/issues/8)

## 6.其他

- notAuthorizedView 属性,pendingAuthorizationView 属性是 android 独有的属性，申请授权时显示的 UI，harmony 已经提供授权时的弹窗。
- ratio 是 android 独有的属性，在 ios 无效果 [源库 readme 位置](https://github.com/react-native-camera/react-native-camera/blob/v3.40.0/docs/RNCamera.md#android-ratio)

## 7.开源协议

本项目基于 [MIT License (MIT)](https://github.com/Nozbe/WatermelonDB/blob/master/LICENSE) ，请自由地享受和参与开源。

