******

### Release History

******

# v1.0.7

###### 2026/12/03

* `Improvement` Rewrote the instructions shown in Plugin Center in three parts: getting started, using it in scripts and requirements
* `Improvement` Updated the links to autojs6.com to their GitHub addresses (the domain expires in March 2027)

# v1.0.6

###### 2026/10/10

* `Hint` The PP-OCRv6 Small detection and recognition models, auxiliary classification model, and dictionary have identical SHA-256 hashes in both versions; this updates model provenance without changing recognition behavior
* `Fix` The plugin process crashed when recognizing high bit depth images such as 16-bit PNG files, which Android decodes as RGBA_F16
* `Fix` Native failures during model loading or inference aborted the plugin process; they are now reported to the host as errors
* `Improvement` Plugin Center icons use the sizes, positions, light and dark artwork, and circular backgrounds adjusted in Icon Studio, retaining reproducible sources and parameters
* `Improvement` Android App info icons share Icon Studio artwork and light/dark backgrounds while preserving transparent Plugin Center artwork and existing launcher choices
* `Improvement` Model initialization verifies that assets are read completely and that the recognition dictionary matches the model output classes
* `Improvement` The APK bundles full license texts and attributions for the PP-OCRv6 models, ONNX Runtime, OpenCV and other third-party components (`assets/licenses/`)
* `Improvement` Plugin instructions describe the multilingual coverage of PP-OCRv6 Small and its licensing
* `Improvement` OpenCV is linked statically and privately with only the JNI methods exported; the APK no longer ships libopencv_java4.so, is smaller, and packaged apps can use it alongside another OpenCV version
* `Dependency` Upgrade the RapidOCR model source from v3.9.1 to v3.10.0 and pin the model version in `version.properties`
* `Dependency` Replace the OpenCV 4.8.0 shared runtime with the static libraries of the OpenCV Android SDK 4.8.0

# v1.0.5

###### 2026/09/19

* `Fix` SDK XML v4 parsing warnings with AGP 9.1 and APK native alignment checks incorrectly triggered by JVM unit-test assembly tasks, using shared build plugins 1.8.3
* `Improvement` Raise compileSdk and targetSdk to 37 (Android 17); the plugin's behavior does not depend on the new target

# v1.0.4

###### 2026/09/13

* `Fix` JNI local references accumulated when converting many text blocks, potentially overflowing the reference table on Android 7.x _[`issue #575`](https://github.com/SuperMonster003/AutoJs6/issues/575)_
* `Fix` Native buffers and temporary JNI references retained during initialization string conversion, and incorrect handling of empty strings _[`issue #575`](https://github.com/SuperMonster003/AutoJs6/issues/575)_
* `Fix` Plugin center version and ABI information matches the installed plugin APK
* `Fix` Encoded image input is limited to 64 MiB and supports file descriptors and pipes
* `Fix` Version dates use a consistent English format
* `Improvement` Validate release APK versions, signing and the complete variant set before creating download artifacts
* `Improvement` Images may contain at most 16777216 pixels; raw image buffers are limited to 64 MiB
* `Improvement` Extend native ABI packaging and plugin metadata to arm64-v8a, armeabi-v7a, x86 and x86_64, with matching universal and per-ABI APKs

# v1.0.3

###### 2026/09/12

* `Fix` Incorrect recognized text after plugin service recreation or repeated engine initialization caused by appending the OCR dictionary again
* `Fix` Old ONNX sessions retained during reinitialization and races between initialization and recognition in the same process

# v1.0.2

###### 2026/09/12

* `Fix` Fixed the missing `libc++_shared.so` in the packaged native libraries: CMake now uses the `c++_shared` STL explicitly so AGP bundles the NDK r28.2 libc++ for all 4 ABIs, and the OCR engine loads again on 16 KB page size devices
* `Fix` The `clean` task failed when the Rapid OCR native dependency cleanup flag was not initialized
* `Improvement` Synced the OpenCV 4.8.0 native library to the NDK r28c (Clang 19.0.1) rebuild (donor: AutoJs6-Plugin-OpenCV); `libopencv_java4.so` for all 4 ABIs keeps 16 KB `PT_LOAD` alignment and ships with a provenance manifest

# v1.0.1

###### 2026/09/11

* `Fix` A crash when Paddle OCR and Rapid OCR are used sequentially in the same packaged app
* `Improvement` Build verification of 16 KB page alignment for 64-bit native libraries, including manifest contract checks and JSON reports
* `Dependency` Upgraded ONNX Runtime (com.microsoft.onnxruntime:onnxruntime-android) version 1.18.0 -> 1.21.1
* `Dependency` Upgraded OpenCV version from 4.5.3 -> 4.8.0

# v1.0.0

###### 2026/09/01

* `Feature` Added the Rapid OCR (PP-OCRv6 Small) plugin identity with plugin ID `rapid-ocr-pp-ocrv6`, engine `rapid-ocr`, and variant `pp-ocrv6`.
* `Feature` Added the `PADDLE_OCR` AIDL service with `recognizeText` and `detect`. `recognizeText` returns `text` strings, while `detect` returns `text`, `confidence`, and `bounds` for each result.
* `Feature` Supported encoded images and raw `ARGB_8888` images. Android 13 uses `SharedMemory` when available, with a stream fallback when `SharedMemory` is unavailable or fails.
* `Feature` Added local text detection and recognition with `PP-OCRv6 Small` detection and recognition models, `ONNX Runtime`, and `OpenCV Mobile`.
* `Feature` Supported `maxSideLen` and `scoreThreshold` options for recognition.
* `Feature` Connected `preBuild` to download model assets, verify their `SHA-256` digests, and synchronize native `ONNX Runtime` libraries.
* `Feature` Added localized plugin metadata and usage instructions for Spanish, French, Russian, Arabic, Japanese, Korean, English, Simplified Chinese, Hong Kong Traditional Chinese, and Taiwan Traditional Chinese.
* `Feature` Added `JSON` sources and a `Python` generator for multilingual `README` and `CHANGELOG` documents.
* `Feature` Added APK variants for `arm64-v8a`, `armeabi-v7a`, `x86_64`, and `universal`. Release filenames include the version and `ABI`, and archived copies include a `CRC32` digest.
* `Improvement` Standardize the README layout and Gradle platform version management
