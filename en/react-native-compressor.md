> 模板版本：v0.4.0

# <center>react-native-compressor</center>

This project is based on [react-native-compressor](https://github.com/numandev1/react-native-compressor) develop.

| Name | Version | Release Information | Supported RN Version | Supported Autolink | Compile API Version | Community Baseline Version | npm Address     |
| ------------ | ------------ | ------------------------------ | ------------- | ------------- |------------------------ | ------------- | ------------- |
| @react-native-ohos/react-native-compressor |  ~ 1.16.1    | [Gitcode Releases](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-compressor/releases) | 0.72.* / 0.77.* | No | API12+ | 1.16.0 | [Npm Address](https://www.npmjs.com/package/@react-native-ohos/react-native-compressor) |

## Introduction

React Native Compressor is a powerful media compression library, similar to WhatsApp's compression method, supporting automatic/manual compression, background uploads, and file downloads.

## Installation and Usage

Go to the project directory and execute the following instruction:

**npm**

```bash
npm install @react-native-ohos/react-native-compressor
```

**yarn**

```bash
yarn add @react-native-ohos/react-native-compressor
```


## Link

|                                      | Supported Autolink	 | Supported RN Version |
|--------------------------------------|-----------------|------------|
| ~ 1.16.1                             |  No              |  0.72     |
| ~ 1.16.1                             |  No              |  0.77    |

Projects using AutoLink need to be configured according to this document, AutoLink framework guide:https://gitcode.com/openharmony-sig/ohos_react_native/blob/master/docs/zh-cn/Autolinking.md

If the version you are using supports Autolink and the project has integrated Autolink, you can skip the ManualLink configuration.

<details>
  <summary>ManualLink: This step provides guidance for manually configuring native dependencies. </summary>

Open the `harmony` directory of the HarmonyOS project in DevEco Studio.

### 1. Overrides RN SDK

To ensure the project relies on the same version of the RN SDK, you need to add an `overrides` field in the project's root `oh-package.json5` file, specifying the RN SDK version to be used. The replacement version can be a specific version number, a semver range, or a locally available HAR package or source directory.

For more information about the purpose of this field, please refer to the [official documentation](https://developer.huawei.com/consumer/en/doc/harmonyos-guides-V5/ide-oh-package-json5-V5#en-us_topic_0000001792256137_overrides).

```json
{
  "overrides": {
    "@rnoh/react-native-openharmony": "^0.72.38" // ohpm version
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony.har" // a locally available HAR package
    // "@rnoh/react-native-openharmony" : "./react_native_openharmony" // source code directory
  }
}
```

### 2. Introducing Native Code

Currently, two methods are available:

- Use the HAR file.
- Directly link to the source code.

Method 1 (recommended): Use the HAR file.

> [!TIP] The HAR file is stored in the `harmony` directory in the installation path of the third-party library.

Open `entry/oh-package.json5` file and add the following dependencies:

```json
"dependencies": {
    "@react-native-ohos/react-native-compressor": "file:../../node_modules/@react-native-ohos/react-native-compressor/harmony/compressor.har"
  }
```

Click the `sync` button in the upper right corner.

Alternatively, run the following instruction on the terminal:

```bash
cd entry
ohpm install
```

Method 2: Directly link to the source code.

> [!TIP] For details, see [Directly Linking Source Code](/link-source-code.md).

### 3. Configuring CMakeLists and Introducing CompressorPackage

Open `entry/src/main/cpp/CMakeLists.txt` and add the following code:

```diff
project(rnapp)
cmake_minimum_required(VERSION 3.4.1)
set(CMAKE_SKIP_BUILD_RPATH TRUE)
set(RNOH_APP_DIR "${CMAKE_CURRENT_SOURCE_DIR}")
set(NODE_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../../../node_modules")
+ set(OH_MODULES "${CMAKE_CURRENT_SOURCE_DIR}/../../../oh_modules")
set(RNOH_CPP_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../../../../../../react-native-harmony/harmony/cpp")
set(LOG_VERBOSITY_LEVEL 1)
set(CMAKE_ASM_FLAGS "-Wno-error=unused-command-line-argument -Qunused-arguments")
set(CMAKE_CXX_FLAGS "-fstack-protector-strong -Wl,-z,relro,-z,now,-z,noexecstack -s -fPIE -pie")
set(WITH_HITRACE_SYSTRACE 1) # for other CMakeLists.txt files to use
add_compile_definitions(WITH_HITRACE_SYSTRACE)

add_subdirectory("${RNOH_CPP_DIR}" ./rn)

# RNOH_BEGIN: manual_package_linking_1
add_subdirectory("../../../../sample_package/src/main/cpp" ./sample-package)
+ add_subdirectory("${OH_MODULES}/@react-native-ohos/react-native-compressor/harmony/compressor/src/main/cpp" ./compressor)
# RNOH_END: manual_package_linking_1

file(GLOB GENERATED_CPP_FILES "./generated/*.cpp")

add_library(rnoh_app SHARED
    ${GENERATED_CPP_FILES}
    "./PackageProvider.cpp"
    "${RNOH_CPP_DIR}/RNOHAppNapiBridge.cpp"
)
target_link_libraries(rnoh_app PUBLIC rnoh)

# RNOH_BEGIN: manual_package_linking_2
target_link_libraries(rnoh_app PUBLIC rnoh_sample_package)
+ target_link_libraries(rnoh_app PUBLIC rnoh_compressor)
# RNOH_END: manual_package_linking_2
```
Open `entry/src/main/cpp/PackageProvider.cpp` and add the following code:

```diff
#include "RNOH/PackageProvider.h"
#include "SamplePackage.h"
+ #include "CompressorPackage.h"

using namespace rnoh;

std::vector<std::shared_ptr<Package>> PackageProvider::getPackages(Package::Context ctx) {
    return {
      std::make_shared<SamplePackage>(ctx),
+     std::make_shared<CompressorPackage>(ctx)
    };
}
```

### 4. Introduce CompressorPackage on the ArkTs side
Open the entry/src/main/ets/RNPackagesFactory.ts file and add the following code:

```diff
  ...
+ import { CompressorPackage } from '@react-native-ohos/react-native-compressor/ts';

export function createRNPackages(ctx: RNPackageContext): RNPackage[] {
  return [
+    new CompressorPackage(ctx)
  ];
}
```
</details>

###  Running

Click the `sync` button in the upper right corner.

Alternatively, run the following instruction on the terminal:

```bash
cd entry
ohpm install
```

Then build and run the code.



## Constraints

### Compatibility

To use this repository, you need to use the correct React-Native and RNOH versions. In addition, you need to use DevEco Studio and the ROM on your phone.

Verified in the following versions.

1. RNOH: 0.72.90; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;
2. RNOH: 0.77.18; SDK: HarmonyOS 6.0.0 Release SDK; IDE: DevEco Studio 6.0.0.858; ROM: 6.0.0.112;

### Permission Requirements

- If the app uses network file compression or upload/download features, it needs to request network permissions

    Include applicable permissions in the `entry/src/main/module.json5` file within the entry directory.

```json
requestPermissions: [
  {
    "name": "ohos.permission.INTERNET",
  },
],
```

## Usage example
The following code shows the basic use scenario of the repository:

> [!WARNING] The name of the imported repository remains unchanged.

```javascript
import React, { useState } from 'react';
import {
  View,
  Text,
  TouchableOpacity,
  StyleSheet,
  Alert,
  ScrollView,
  ActivityIndicator,
  TextInput
} from 'react-native';
import DocumentPicker from 'react-native-document-picker';
import {
  Video,
  Audio,
  Image,
  backgroundUpload,
  download,
  clearCache,
  getFileSize,
  UploadType,
  UploaderHttpMethod,
} from 'react-native-compressor';

const CompressorPage = () => {
  const [loading, setLoading] = useState(false);
  const [filePath, setFilePath] = useState('');
  const [uploadUrl, setUploadUrl] = useState('');
  const [downloadUrl, setDownloadUrl] = useState('');

  const pickFile = async () => {
    try {
      const result = await DocumentPicker.pick({
        type: [DocumentPicker.types.allFiles],
      });
      setFilePath(result[0].uri);
      Alert.alert('success', `Selected file: ${result[0].name}`);
    } catch (error) {
      if (DocumentPicker.isCancel(error)) {
        Alert.alert('error', 'User Deselect');
      } else {
        Alert.alert('error', 'File selection failed');
      }
    }
  };

  const showResult = (message: string) => {
    Alert.alert('result', message);
  };

  const showError = (error: any) => {
    Alert.alert('error', error?.message || 'Operation failed');
  };

  const compressImage = async () => {
    if (!filePath) {
      Alert.alert('prompt', 'Please select the file first');
      return;
    }
    setLoading(true);
    try {
      const result = await Image.compress(filePath);
      showResult(`Compressed image path: ${result}`);
    } catch (error) {
      showError(error);
    } finally {
      setLoading(false);
    }
  };

  const compressVideo = async () => {
    if (!filePath) {
      Alert.alert('prompt', 'Please select the file first');
      return;
    }
    setLoading(true);
    try {
      const result = await Video.compress(filePath);
      showResult(`Compressed video path: ${result}`);
    } catch (error) {
      showError(error);
    } finally {
      setLoading(false);
    }
  };

  const compressAudio = async () => {
    if (!filePath) {
      Alert.alert('prompt', 'Please select the file first');
      return;
    }
    setLoading(true);
    try {
      const result = await Audio.compress(filePath);
      showResult(`Compressed audio path: ${result}`);
    } catch (error) {
      showError(error);
    } finally {
      setLoading(false);
    }
  };

  const getFileInfo = async () => {
    if (!filePath) {
      Alert.alert('prompt', 'Please select the file first');
      return;
    }
    setLoading(true);
    try {
      const size = await getFileSize(filePath);
      showResult(`file size: ${size}`);
    } catch (error) {
      showError(error);
    } finally {
      setLoading(false);
    }
  };

  const clearCacheDir = async () => {
    setLoading(true);
    try {
      const result = await clearCache();
      showResult(`Clear cache results: ${result}`);
    } catch (error) {
      showError(error);
    } finally {
      setLoading(false);
    }
  };

  const uploadFile = async () => {
    if (!filePath || !uploadUrl) {
      Alert.alert('prompt', 'Please select the file first and enter the upload URL');
      return;
    }
    setLoading(true);
    try {
      const uploadId = await backgroundUpload(
        uploadUrl,
        filePath,
        {
          httpMethod: UploaderHttpMethod.POST,
          headers: {
            'Authorization': 'Bearer token',
          },
          uploadType: UploadType.MULTIPART,
        }
      );
      showResult(`上传ID: ${uploadId}`);
    } catch (error) {
      showError(error);
    } finally {
      setLoading(false);
    }
  };

  const downloadFile = async () => {
    if (!downloadUrl) {
      Alert.alert('prompt', 'Please enter the download URL');
      return;
    }
    setLoading(true);
    try {
      const result = await download(downloadUrl);
      showResult(`download results: ${result}`);
    } catch (error) {
      showError(error);
    } finally {
      setLoading(false);
    }
  };

  return (
    <ScrollView style={styles.container}>
      <Text style={styles.title}>React Native Compressor</Text>

      {loading && (
        <View style={styles.loadingContainer}>
          <ActivityIndicator size="large" color="#007AFF" />
          <Text style={styles.loadingText}>Processing...</Text>
        </View>
      )}

      <View style={styles.section}>
        <Text style={styles.label}>Select File</Text>
        <TouchableOpacity style={styles.button} onPress={pickFile}>
          <Text style={styles.buttonText}>Select File</Text>
        </TouchableOpacity>
        {filePath ? (
          <View style={styles.pathContainer}>
            <Text style={styles.pathLabel}>file path:</Text>
            <Text style={styles.pathText} numberOfLines={2}>
              {filePath}
            </Text>
          </View>
        ) : null}
      </View>

      <View style={styles.section}>
        <Text style={styles.label}>Compression function</Text>
        <TouchableOpacity style={styles.button} onPress={compressImage}>
          <Text style={styles.buttonText}>Compressed image</Text>
        </TouchableOpacity>
        <TouchableOpacity style={styles.button} onPress={compressVideo}>
          <Text style={styles.buttonText}>Compressed video</Text>
        </TouchableOpacity>
        <TouchableOpacity style={styles.button} onPress={compressAudio}>
          <Text style={styles.buttonText}>Compressed audio</Text>
        </TouchableOpacity>
      </View>

      <View style={styles.section}>
        <Text style={styles.label}>file operations</Text>
        <TouchableOpacity style={styles.button} onPress={getFileInfo}>
          <Text style={styles.buttonText}>Get file size</Text>
        </TouchableOpacity>
        <TouchableOpacity style={styles.button} onPress={clearCacheDir}>
          <Text style={styles.buttonText}>Clear cache</Text>
        </TouchableOpacity>
      </View>

      <View style={styles.section}>
        <Text style={styles.label}>upload and download</Text>
        <TextInput
          style={styles.input}
          placeholder="Enter upload URL"
          value={uploadUrl}
          onChangeText={setUploadUrl}
        />
        <TouchableOpacity style={styles.button} onPress={uploadFile}>
          <Text style={styles.buttonText}>Upload file</Text>
        </TouchableOpacity>
        <TextInput
          style={styles.input}
          placeholder="Enter download URL"
          value={downloadUrl}
          onChangeText={setDownloadUrl}
        />
        <TouchableOpacity style={styles.button} onPress={downloadFile}>
          <Text style={styles.buttonText}>Download file</Text>
        </TouchableOpacity>
      </View>
    </ScrollView>

  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    padding: 20,
    backgroundColor: '#F5F5F5',
  },
  title: {
    fontSize: 24,
    fontWeight: 'bold',
    textAlign: 'center',
    marginBottom: 20,
    color: '#333',
  },
  loadingContainer: {
    flexDirection: 'row',
    alignItems: 'center',
    justifyContent: 'center',
    padding: 10,
    backgroundColor: '#E3F2FD',
    borderRadius: 8,
    marginBottom: 20,
  },
  loadingText: {
    marginLeft: 10,
    color: '#007AFF',
  },
  section: {
    backgroundColor: '#FFFFFF',
    padding: 15,
    borderRadius: 8,
    marginBottom: 15,
  },
  label: {
    fontSize: 16,
    fontWeight: 'bold',
    marginBottom: 10,
    color: '#333',
  },
  button: {
    backgroundColor: '#007AFF',
    padding: 12,
    borderRadius: 8,
    alignItems: 'center',
    marginBottom: 10,
  },
  buttonText: {
    color: '#FFFFFF',
    fontSize: 14,
    fontWeight: '600',
  },
  pathContainer: {
    backgroundColor: '#F9F9F9',
    padding: 10,
    borderRadius: 8,
    marginTop: 10,
  },
  pathLabel: {
    fontSize: 12,
    color: '#666',
    marginBottom: 5,
  },
  pathText: {
    fontSize: 12,
    color: '#333',
  },
});

export default CompressorPage;
```

## Instructions for Use

### Video compression
```javascript
import React from "react";
import { View, Button, Text } from "react-native";
import { Video } from "@react-native-ohos/react-native-compressor";

const VideoCompressorExample = () => {
  const [compressedPath, setCompressedPath] = React.useState("");

  const compressVideo = async () => {
    try {
      const result = await Video.compress(
        "file://path/to/video.mp4",
        {
          compressionMethod: "auto",
          maxSize: 640,
          minimumFileSizeForCompress: 10,
        },
        (progress) => {
          console.log("Compression progress:", progress);
        }
      );
      setCompressedPath(result);
    } catch (error) {
      console.error("Compression failed:", error);
    }
  };

  return (
    <View style={{ padding: 20 }}>
      <Button title="Compress Video" onPress={compressVideo} />
      {compressedPath && <Text>Compressed: {compressedPath}</Text>}
    </View>
  );
};

export default VideoCompressorExample;
```

### Audio compression

```javascript
import { Audio } from "@react-native-ohos/react-native-compressor";

const compressAudio = async () => {
  try {
    const result = await Audio.compress(
      "file://path/to/audio.mp3",
      {
        quality: "medium",
        bitrate: 128000,
        samplerate: 44100,
        channels: 2
      }
    );
    console.log("Compressed audio:", result);
  } catch (error) {
    console.error("Compression failed:", error);
  }
};
```

### Image compression

```javascript
import { Image } from "@react-native-ohos/react-native-compressor";

const compressImage = async () => {
  try {
    const result = await Image.compress(
      "file://path/to/image.jpg",
      {
        compressionMethod: "auto",
        maxWidth: 1280,
        maxHeight: 1280,
        quality: 0.8,
        output: "jpg"
      }
    );
    console.log("Compressed image:", result);
  } catch (error) {
    console.error("Compression failed:", error);
  }
};
```

### File upload

```javascript
import { backgroundUpload, UploadType, UploaderHttpMethod } from "@react-native-ohos/react-native-compressor";

const uploadFile = async () => {
  try {
    const result = await backgroundUpload(
      "https://example.com/upload",
      "file://path/to/file.mp4",
      {
        uploadType: UploadType.MULTIPART,
        httpMethod: UploaderHttpMethod.POST,
        fieldName: "file",
        mimeType: "video/mp4",
        headers: {
          "Authorization": "Bearer token"
        }
      },
      (written, total) => {
        console.log(`Upload progress: ${written}/${total}`);
      }
    );
    console.log("Upload result:", result);
  } catch (error) {
    console.error("Upload failed:", error);
  }
};
```

### File Download

```javascript
import { download } from "@react-native-ohos/react-native-compressor";

const downloadFile = async () => {
  try {
    const result = await download(
      "https://example.com/file.mp4",
      (progress) => {
        console.log("Download progress:", progress);
      }
    );
    console.log("Downloaded file:", result);
  } catch (error) {
    console.error("Download failed:", error);
  }
};
```

### Create video thumbnail

```javascript
import { createVideoThumbnail } from "@react-native-ohos/react-native-compressor";

const createThumbnail = async () => {
  try {
    const thumbnail = await createVideoThumbnail(
      "file://path/to/video.mp4",
      {
        headers: {
          "Authorization": "Bearer token"
        }
      }
    );
    console.log("Thumbnail:", thumbnail);
    // { path, size, mime, width, height }
  } catch (error) {
    console.error("Failed to create thumbnail:", error);
  }
};
```

### Retrieve media metadata

```javascript
import { getVideoMetaData, getImageMetaData } from "@react-native-ohos/react-native-compressor";

const getVideoInfo = async () => {
  try {
    const info = await getVideoMetaData("file://path/to/video.mp4");
    console.log("Video metadata:", info);
    // { extension, size, duration, width, height }
  } catch (error) {
    console.error("Failed to get video metadata:", error);
  }
};

const getImageInfo = async () => {
  try {
    const info = await getImageMetaData("file://path/to/image.jpg");
    console.log("Image metadata:", info);
    // { ImageWidth, ImageHeight, Orientation, size, extension, exif }
  } catch (error) {
    console.error("Failed to get image metadata:", error);
  }
};
```

### Clear cache

```javascript
import { clearCache } from "@react-native-ohos/react-native-compressor";

const cleanCache = async () => {
  try {
    const result = await clearCache();
    console.log("Cache cleared:", result);
  } catch (error) {
    console.error("Failed to clear cache:", error);
  }
};
```

## Interface Description

> [!TIP] The **Platform** column indicates the platform where the properties are supported in the original third-party library.

> [!TIP] If the value of **HarmonyOS Support** is **yes**, it means that the HarmonyOS platform supports this property; **no** means the opposite; **partially** means some capabilities of this property are supported. The usage method is the same on different platforms and the effect is the same as that of iOS or Android.

### Core function

### Image
| Name | Params | Return | Required | Platform | HarmonyOS Support | Description |
|------|---------|-------|------|------|------------------|-------|
| compress| value：string,<br> options?: CompressorOptions  | Promise\<string\> | No | Android/IOS | Yes | Compress image files |

### CompressorOptions

| Name | Params | Return | Required | Platform | HarmonyOS Support | Description |
| ------ | ------ | ------ | ------ | ------------------ | ------- |
| compressionMethod | 'auto' \| 'manual' | No | Android/IOS | Yes | compression mode |
| maxWidth | number | No | Android/IOS | Yes | maximum width |
| maxHeight | number | No | Android/IOS | Yes | maximum height |
| quality | number | No | Android/IOS | Yes | compression quality (0-1) |
| input | 'base64' \| 'uri' | No | Android/IOS | Yes | input type |
| output | 'jpg' \| 'png' | No | Android/IOS | Yes | output format |
| disablePngTransparency | boolean | No | Android/IOS | Yes | When set to true, it will convert the transparent background of the PNG image to a white background, allowing for the use of quality compression parameters. The default setting is false, and the PNG image will maintain a transparent background with quality parameters ignored |
| returnableOutputType | 'uri' \| 'base64' | No | Android/IOS | Yes | return type |
| progressDivider | number | No | Android/IOS | Yes | Progress callback interval |
| downloadProgress | (progress: number) => void | No | Android/IOS | Yes | Download progress callback |

### Video

| Name | Params | Return | Required | Platform | HarmonyOS Support | Description |
|------|---------|-------|------|------|------------------|-------|
| compress | fileUrl：string,<br> options?: videoCompresssionType,<br> onProgress?: (progress: number) => void   | Promise\<string\> | No | Android/IOS | Yes | Compress video files |
| cancelCompression | cancellationId: string  | void | No | Android/IOS | Yes | Cancel video compression |
| activateBackgroundTask | onExpired?: (data: any) => void  | Promise\<any\> | No | Android/IOS | Yes | Activate backend tasks |
| deactivateBackgroundTask | \  | Promise\<any\> | No | Android/IOS | Yes | Disable backend tasks |


### videoCompresssionType

| Name | Params | Return | Required | Platform | HarmonyOS Support | Description |
| ------ | ------ | ------ | ------ | ------------------ | ------- |
| bitrate | number | No | Android/IOS | Yes | bitrate |
| maxSize | number | No | Android/IOS | Yes | Maximum size |
| compressionMethod | 'auto' \| 'manual' | No | Android/IOS | Yes | compression mode |
| minimumFileSizeForCompress | number | No | Android/IOS | Yes | Minimum compression threshold |
| getCancellationId | (id: string) => void | No | Android/IOS | Yes | Get Cancel ID callback |
| downloadProgress | (progress: number) => void | No | Android/IOS | Yes | Download progress callback |
| progressDivider | number | No | Android/IOS | Yes | Progress callback interval |

### Audio
| Name | Params | Return | Required | Platform | HarmonyOS Support | Description |
|------|---------|-------|------|------|------------------|-------|
| compress| url：string,<br> options?: audioCompresssionType  | Promise\<string\> | No | Android/IOS | Yes | Compress audio files |


### audioCompresssionType
| Name | Params | Return | Required | Platform | HarmonyOS Support | Description |
| ------ | ------ | ------ | ------ | ------------------ | ------- |
| bitrate | number | No | Android/IOS | Yes | bitrate (64000-320000) |
| quality | 'low' \| 'medium' \| 'high' | No | Android/IOS | Yes | quality level |
| samplerate | number | No | Android/IOS | Yes | sampling rate (44100-192000) |
| channels | number | No | Android/IOS | Yes | Channels  (1或2) |

### Tool Function Interface
| Name | Params | Return | Required | Platform | HarmonyOS Support | Description |
|--------|-----|-------|-------|--------|-----|-----------------|
| backgroundUpload  | url: string,<br>fileUrl: string,<br> options: UploaderOptions, onProgress?: (written: number, total: number) => void,<br> abortSignal?: AbortSignal | Promise<any> | No | Android/IOS | Yes | Upload files in the background |
| download | fileUrl: string,<br> downloadProgress?: (progress: number) => void,<br> progressDivider?: number | Promise<any> | No | Android/IOS | Yes | Download file |
| cancelUpload | uuid?: sting,<br> shouldCancelAll?: boolean | void | No | Android/IOS | Yes | Cancel upload task |
| createVideoThumbnail | fileUrl: string,<br> options?: {headers?: {[key: sting]: string}} | Promise<{path: string,<br> size: number,<br> mime: string,<br> width: number,<br> height: number}> | No | Android/IOS | Yes | Create video thumbnail |
| getVideoMetaData | filePath: string | Promise<{extension: string,<br> size: number,<br> duration: number,<br> width: number,<br> height: number}> | No | Android/IOS | Yes | Retrieve video metadata |
| getImageMetaData | filePath: string | Promise<{ImageWidth: number,<br> ImageHeight: number,<br> Orientation: number,<br> size: number,<br> extension: string,<br> exif: {[key: string]: string}}> | No | Android/IOS | Yes | Retrieve image metadata |
| clearCache | cacheDir?: string | Promise\<string\> | No | Android/IOS | Yes | Clear cache |
| generateFilePath | extension: string | Promise<\string\> | No | Android/IOS | Yes | Generate temporary file path
 |
| getFileSize | filePath: string | Promise<\string\> | No | Android/IOS | Yes | Get file size |
| getRealPath | path: string,<br> type: string = 'video' \| 'image'(HarmonyOS does not support) | Promise<\string\> | No | Android/IOS | Yes | Obtain the true path of the file |

### UploaderOptions
#### When the uploadType is UploadType.BINARY_CONTENT

| Name | Type | Required | Platform | HarmonyOS Support | Description |
| ------ | ------ | ------ | ------ | ------------------ | ------- |
| uploadType | UploadType.BINARY_CONTENT | No | Android/IOS | Yes | Upload Type |
| mimeType | string  | No | Android/IOS | Yes | MIME type |
| httpMethod | UploaderHttpMethod \| HttpMethod | No | Android/IOS | Yes | Upload request type |
| getCancellationId | (cancellationId: string) => void | No | Android/IOS | Yes | Get Cancel ID callback |
| headers | Record<string, string> | No | Android/IOS | Yes | Customize HTTP headers |


#### When the uploadType is UploadType.MULTIPART

| Name | Type | Required | Platform | HarmonyOS Support | Description |
| ------ | ------ | ------ | ------ | ------------------ | ------- |
| uploadType | UploadType.MULTIPART | Yes | Android/IOS | Yes | Upload Type |
| fieldName | string | No | Android/IOS | Yes | form field name |
| mimeType | string | No | Android/IOS | Yes |  MIME type |
| parameters | Record<string, string> | No | Android/IOS | Yes | Additional form fields |
| headers | Record<string, string> | No | Android/IOS | Yes | Customize HTTP headers |
| httpMethod | UploaderHttpMethod \| HttpMethod | No | Android/IOS | Yes | Upload request type |
| getCancellationId | (cancellationId: string) => void | No | Android/IOS | Yes | Get Cancel ID callback |

### HttpMethod = 'POST' | 'PUT' | 'PATCH';
| Name     | Platform | HarmonyOS Support | Description  |
|--------|-----|-----|-----|
| 'POST'|Android/IOS |Yes|POST request |
| 'PUT'|Android/IOS |Yes|PUT request |
| 'PATCH'|Android/IOS |No|PATCH request |
### Enumeration type
#### UploadType

| Name     | value  | Platform | HarmonyOS Support | Description  |
|--------|-----|-----|-----|-----|
| BINARY_CONTENT | 0 |Android/IOS |Yes|Binary content upload |
| MULTIPART | 1 | Android/IOS|Yes|multipart Form upload |

#### UploaderHttpMethod
| Name     | value  | Platform | HarmonyOS Support | Description  |
|--------|-----|-----|-----|-----|
| POST | 'POST' |Android/IOS|Yes| POST request |
| PUT | 'PUT' |Android/IOS|Yes| PUT request |
| PATCH | 'PATCH' |Android/IOS|No| PATCH request |

## Known Issues

UploaderHttpMethod, the PATCH attribute of HttpMethod, the type parameter of the getRealPath interface is not supported for HarmonyOS adaptation [issue # 2](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-compressor/issues/2)

Compression is not supported for media file formats[issue # 4](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-compressor/issues/4)

## Other
1. The maximum dimension of the video thumbnail is 512, and the other side is scaled according to the original aspect ratio of the video.

2. Supported media file formats for compression: <br/>
    Supporting image formats: JPEG, PNG, GIF, BMP, WebP, HEIC <br/>
    Support video formats: MP4, MKV, 3gp (API22+) <br/>
    Supports audio formats: WAV, MP3, MP4 <br/>

## Directory Structure
```
/react-native-compressor  # Project root directory
├── harmony              # HarmonyOS adaptation code
│    └─ compressor.har          # Har
│    └─ compressor                  # HarmonyOS Adaptation Core Code
│          └─ src/main/ets
│              └─ CompressorModule.ts  # Main Function Implementation
│              └─ common/type.ts  # Type definition
│          └─ src/main/cpp  # C++ native code
│              └─ capbilities/  # Audio codec
│              └─ transcoding/  # Transcoding function
├── src # RN code
│    └─ index.tsx  # entry file 
│    └─ Video/  # Video compression module
│    └─ Audio/  # Audio compression module
│    └─ Image/  # Image compression module
│    └─ utils/  # utility function
│    └─ Spec/  # TypeScript type definition
├── README.md  # Installation and usage methods in both Chinese and English
├── package.json  # Package configuration                  
```

## Contribution code

Any issues found during use can be submitted as an [Issue](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-compressor/issues), and of course, [PR](https://gitcode.com/OpenHarmony-RN/rntpc_react-native-compressor/pulls) submissions are also welcome.


## License

This project is licensed under [MIT License](https://github.com/numandev1/react-native-compressor/blob/main/LICENSE) ，Please enjoy and participate freely in open source。