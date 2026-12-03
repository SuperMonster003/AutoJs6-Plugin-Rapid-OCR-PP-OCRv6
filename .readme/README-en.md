<!--suppress HtmlDeprecatedAttribute, HttpUrlsUsage -->

<div align="center">
  <p>
    <picture>
      <source srcset="https://github.com/SuperMonster003/AutoJs6-Plugin-Rapid-OCR-PP-OCRv6/blob/master/app/src/main/res/mipmap-night/ic_launcher.png?raw=true" media="(prefers-color-scheme: dark)" />
      <img src="https://github.com/SuperMonster003/AutoJs6-Plugin-Rapid-OCR-PP-OCRv6/blob/master/app/src/main/res/mipmap/ic_launcher.png?raw=true" alt="autojs6-plugin-rapid-ocr-pp-ocrv6-ic-launcher" border="0" width="128" />
    </picture>
  </p>

  <p>Rapid OCR Plugin for AutoJs6 PP-OCRv6 Small text recognition</p>

  <p>
    <a href="https://github.com/SuperMonster003/AutoJs6-Plugin-Rapid-OCR-PP-OCRv6/releases"><img alt="GitHub release (latest by date)" src="https://img.shields.io/github/v/release/SuperMonster003/AutoJs6-Plugin-Rapid-OCR-PP-OCRv6?label=Release"/></a>
    <a href="https://github.com/SuperMonster003/AutoJs6-Plugin-Rapid-OCR-PP-OCRv6/issues"><img alt="GitHub closed issues" src="https://img.shields.io/github/issues/SuperMonster003/AutoJs6-Plugin-Rapid-OCR-PP-OCRv6?color=A24232&label=Issues"/></a>
    <a href="https://github.com/SuperMonster003/AutoJs6-Plugin-Rapid-OCR-PP-OCRv6/blob/master/LICENSE"><img alt="GitHub License" src="https://img.shields.io/github/license/SuperMonster003/AutoJs6-Plugin-Rapid-OCR-PP-OCRv6?color=534BAE&label=License"/></a>
  </p>
</div>

******

### Languages

******

The current README.md supports the following languages:

- [简体中文 [zh-Hans]](https://github.com/SuperMonster003/AutoJs6-Plugin-Rapid-OCR-PP-OCRv6/blob/master/.readme/README-zh-Hans.md)
- [繁體中文 (香港) [zh-Hant-HK]](https://github.com/SuperMonster003/AutoJs6-Plugin-Rapid-OCR-PP-OCRv6/blob/master/.readme/README-zh-Hant-HK.md)
- [繁體中文 (台灣) [zh-Hant-TW]](https://github.com/SuperMonster003/AutoJs6-Plugin-Rapid-OCR-PP-OCRv6/blob/master/.readme/README-zh-Hant-TW.md)
- English [en] # current
- [Français [fr]](https://github.com/SuperMonster003/AutoJs6-Plugin-Rapid-OCR-PP-OCRv6/blob/master/.readme/README-fr.md)
- [Español [es]](https://github.com/SuperMonster003/AutoJs6-Plugin-Rapid-OCR-PP-OCRv6/blob/master/.readme/README-es.md)
- [日本語 [ja]](https://github.com/SuperMonster003/AutoJs6-Plugin-Rapid-OCR-PP-OCRv6/blob/master/.readme/README-ja.md)
- [한국어 [ko]](https://github.com/SuperMonster003/AutoJs6-Plugin-Rapid-OCR-PP-OCRv6/blob/master/.readme/README-ko.md)
- [Русский [ru]](https://github.com/SuperMonster003/AutoJs6-Plugin-Rapid-OCR-PP-OCRv6/blob/master/.readme/README-ru.md)
- [العربية [ar]](https://github.com/SuperMonster003/AutoJs6-Plugin-Rapid-OCR-PP-OCRv6/blob/master/.readme/README-ar.md)

******

### Introduction

******

The AutoJs6 Rapid OCR PP-OCRv6 Small Plugin provides text detection and recognition based on RapidOCR, ONNX Runtime, and OpenCV. It can return recognized text, confidence values, and text bounds.

******

### Features

******

- Provides the shared OCR plugin service with plugin ID `rapid-ocr-pp-ocrv6`, engine `rapid-ocr`, and variant `pp-ocrv6`.
- Exposes the OCR AIDL interface through `org.autojs.plugin.PADDLE_OCR` and works with the AutoJs6 host OCR plugin discovery flow.
- Supports `ocr.rapid.recognizeText` for string lists and `ocr.rapid.detect` for text, confidence values, and bounds.
- Supports encoded image input and raw `ARGB_8888` image buffer input.
- Provides `arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64`, and `universal` APKs.
- Plugin metadata, usage instructions, README, and CHANGELOG are localized for Spanish, French, Russian, Arabic, Japanese, Korean, English, Simplified Chinese, Hong Kong Traditional Chinese, and Taiwan Traditional Chinese.
- Built on RapidOCR, ONNX Runtime, and OpenCV.
- Images may contain at most 16777216 pixels; raw image buffers are limited to 64 MiB
- Encoded image input is limited to 64 MiB and supports file descriptors and pipes

******

### Usage Examples

******

After reading an image, use the Rapid OCR module to recognize text or obtain detailed results:

```js
let image = images.read("./sample.png");

let texts = ocr.rapid.recognizeText(image, {
    variant: "pp-ocrv6",
});
console.log(texts);

let results = ocr.rapid.detect(image, {
    variant: "pp-ocrv6",
    maxSideLen: 1024,
    scoreThreshold: 0.5,
});
console.log(results);

image.recycle();
```

`recognizeText` returns a string list, while `detect` returns a list of detailed recognition results.

******

### Plugin Interface

******

The host can discover and invoke the plugin with the following identity:

```text
action: org.autojs.plugin.PADDLE_OCR
engine: rapid-ocr
variant: pp-ocrv6
plugin id: rapid-ocr-pp-ocrv6
supported ABIs: arm64-v8a, armeabi-v7a, x86, x86_64, universal
```

Each `detect` result contains `text`, `confidence`, and `bounds`; the current interface does not provide a quad field.

******

### Recognition Options

******

The current plugin implementation reads the following recognition options:

- `maxSideLen`: Maximum side length used during detection. The default is `1024`.
- `scoreThreshold`: Text box score threshold. The default is `0.5`.

******

### Model Assets

******

The build downloads and verifies the following 4 assets from RapidOCR v3.10.0 on ModelScope:

- `PP-OCRv6_det_small.onnx`: PP-OCRv6 Small text detection model.
- `PP-OCRv6_rec_small.onnx`: PP-OCRv6 Small text recognition model.
- `ch_ppocr_mobile_v2.0_cls_mobile.onnx`: Auxiliary model asset required during engine initialization.
- `ppocrv6_dict.txt`: PP-OCRv6 recognition dictionary.

PP-OCRv6 Small is a multilingual model that recognizes Simplified Chinese, Traditional Chinese, English, Japanese and many Latin-script languages (the upstream routing table lists 52 language codes). The plugin has no language option, and no language needs to be specified.

******

### License and Attribution

******

The plugin source code is licensed under MPL-2.0. The bundled PP-OCRv6 models and dictionary are RapidOCR conversions of official PaddleOCR models; copyright belongs to Baidu and the applicable PaddleOCR rights holders, and they are redistributed unmodified under Apache-2.0. Full license texts and attributions for ONNX Runtime (MIT), OpenCV (Apache-2.0) and other components are packaged in the APK under `assets/licenses/`; see [`THIRD_PARTY_NOTICES.md`](https://github.com/SuperMonster003/AutoJs6-Plugin-Rapid-OCR-PP-OCRv6/blob/master/app/src/main/assets/licenses/THIRD_PARTY_NOTICES.md). Names are mentioned only to describe origin and do not imply endorsement.

******

### Release History

******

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

##### For more release history

* [CHANGELOG-en.md](https://github.com/SuperMonster003/AutoJs6-Plugin-Rapid-OCR-PP-OCRv6/blob/master/app/src/main/assets/doc/CHANGELOG-en.md)

******

### Build

******

```powershell
.\gradlew.bat :app:assembleDebug
```

Release build:

```powershell
.\gradlew.bat :app:assembleRelease
```

Build parameters come from `version.properties`; the current minimum SDK is 24 and target SDK is 37. `preBuild` downloads and verifies model assets, then synchronizes ONNX Runtime native libraries.

******

### Resource Layout

******

```text
.readme/lang_*.json
.changelog/lang_*.json
.python/generate_markdown.py
app/src/main/assets/doc/CHANGELOG-*.md
app/src/main/res/values-*/strings.xml
app/src/main/res/raw-*/plugin_instruction.md
libs/rapidocr/src/main/assets/models/
```

`strings.xml` contains localized plugin descriptions, and `plugin_instruction.md` contains usage instructions displayed by the host. README and CHANGELOG files are generated from JSON sources by `.python/generate_markdown.py`. Only `README.md` is generated in the repository root, and no root `CHANGELOG.md` is generated.

******

### Links

******

- AutoJs6 OCR documentation: https://supermonster003.github.io/AutoJs6-Documentation/#/ocr
- RapidOCR project: https://github.com/RapidAI/RapidOCR
- ModelScope model assets: https://www.modelscope.cn/models/RapidAI/RapidOCR
- ONNX Runtime: https://onnxruntime.ai/
- OpenCV: https://github.com/opencv/opencv


[16 KB page alignment and build verification](https://github.com/SuperMonster003/AutoJs6-Plugin-Rapid-OCR-PP-OCRv6/blob/master/docs/16kb.md)
