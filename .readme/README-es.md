<!--suppress HtmlDeprecatedAttribute, HttpUrlsUsage -->

<div align="center">
  <p>
    <picture>
      <source srcset="https://github.com/SuperMonster003/AutoJs6-Plugin-Rapid-OCR-PP-OCRv6/blob/master/app/src/main/res/mipmap-night/ic_launcher.png?raw=true" media="(prefers-color-scheme: dark)" />
      <img src="https://github.com/SuperMonster003/AutoJs6-Plugin-Rapid-OCR-PP-OCRv6/blob/master/app/src/main/res/mipmap/ic_launcher.png?raw=true" alt="autojs6-plugin-rapid-ocr-pp-ocrv6-ic-launcher" border="0" width="128" />
    </picture>
  </p>

  <p>Plugin Rapid OCR para el reconocimiento de texto con PP-OCRv6 Small en AutoJs6</p>

  <p>
    <a href="https://github.com/SuperMonster003/AutoJs6-Plugin-Rapid-OCR-PP-OCRv6/releases"><img alt="GitHub release (latest by date)" src="https://img.shields.io/github/v/release/SuperMonster003/AutoJs6-Plugin-Rapid-OCR-PP-OCRv6?label=Release"/></a>
    <a href="https://github.com/SuperMonster003/AutoJs6-Plugin-Rapid-OCR-PP-OCRv6/issues"><img alt="GitHub closed issues" src="https://img.shields.io/github/issues/SuperMonster003/AutoJs6-Plugin-Rapid-OCR-PP-OCRv6?color=A24232&label=Issues"/></a>
    <a href="https://github.com/SuperMonster003/AutoJs6-Plugin-Rapid-OCR-PP-OCRv6/blob/master/LICENSE"><img alt="GitHub License" src="https://img.shields.io/github/license/SuperMonster003/AutoJs6-Plugin-Rapid-OCR-PP-OCRv6?color=534BAE&label=License"/></a>
  </p>
</div>

******

### Idiomas (Languages)

******

El README.md actual admite los siguientes idiomas:

- [简体中文 [zh-Hans]](https://github.com/SuperMonster003/AutoJs6-Plugin-Rapid-OCR-PP-OCRv6/blob/master/.readme/README-zh-Hans.md)
- [繁體中文 (香港) [zh-Hant-HK]](https://github.com/SuperMonster003/AutoJs6-Plugin-Rapid-OCR-PP-OCRv6/blob/master/.readme/README-zh-Hant-HK.md)
- [繁體中文 (台灣) [zh-Hant-TW]](https://github.com/SuperMonster003/AutoJs6-Plugin-Rapid-OCR-PP-OCRv6/blob/master/.readme/README-zh-Hant-TW.md)
- [English [en]](https://github.com/SuperMonster003/AutoJs6-Plugin-Rapid-OCR-PP-OCRv6/blob/master/.readme/README-en.md)
- [Français [fr]](https://github.com/SuperMonster003/AutoJs6-Plugin-Rapid-OCR-PP-OCRv6/blob/master/.readme/README-fr.md)
- Español [es] # actual
- [日本語 [ja]](https://github.com/SuperMonster003/AutoJs6-Plugin-Rapid-OCR-PP-OCRv6/blob/master/.readme/README-ja.md)
- [한국어 [ko]](https://github.com/SuperMonster003/AutoJs6-Plugin-Rapid-OCR-PP-OCRv6/blob/master/.readme/README-ko.md)
- [Русский [ru]](https://github.com/SuperMonster003/AutoJs6-Plugin-Rapid-OCR-PP-OCRv6/blob/master/.readme/README-ru.md)
- [العربية [ar]](https://github.com/SuperMonster003/AutoJs6-Plugin-Rapid-OCR-PP-OCRv6/blob/master/.readme/README-ar.md)

******

### Introducción

******

El plugin AutoJs6 Rapid OCR PP-OCRv6 Small proporciona detección y reconocimiento de texto basados en RapidOCR, ONNX Runtime y OpenCV. Puede devolver texto reconocido, valores de confianza y límites de texto.

******

### Funciones

******

- Proporciona el servicio OCR compartido con el ID de plugin `rapid-ocr-pp-ocrv6`, el motor `rapid-ocr` y la variante `pp-ocrv6`.
- Expone la interfaz AIDL de OCR mediante `org.autojs.plugin.PADDLE_OCR` y funciona con el mecanismo de descubrimiento de plugins OCR del host AutoJs6.
- Admite `ocr.rapid.recognizeText` para listas de cadenas y `ocr.rapid.detect` para texto, valores de confianza y límites.
- Admite imágenes codificadas y búferes de imagen `ARGB_8888` sin codificar.
- Proporciona APK para `arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64` y `universal`.
- Los metadatos del plugin, las instrucciones de uso, el README y el CHANGELOG están localizados en español, francés, ruso, árabe, japonés, coreano, inglés, chino simplificado, chino tradicional de Hong Kong y chino tradicional de Taiwán.
- Construido sobre RapidOCR, ONNX Runtime y OpenCV.
- Las imágenes admiten hasta 16777216 píxeles; los búferes de imagen sin procesar se limitan a 64 MiB
- La imagen codificada admite hasta 64 MiB mediante descriptores de archivo y tuberías

******

### Ejemplos de uso

******

Después de leer una imagen, use el módulo Rapid OCR para reconocer texto u obtener resultados detallados:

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

`recognizeText` devuelve una lista de cadenas, mientras que `detect` devuelve una lista de resultados detallados.

******

### Interfaz del plugin

******

El host puede descubrir e invocar el plugin con la siguiente identidad:

```text
action: org.autojs.plugin.PADDLE_OCR
engine: rapid-ocr
variant: pp-ocrv6
plugin id: rapid-ocr-pp-ocrv6
supported ABIs: arm64-v8a, armeabi-v7a, x86, x86_64, universal
```

Cada resultado de `detect` contiene `text`, `confidence` y `bounds`; la interfaz actual no proporciona un campo quad.

******

### Opciones de reconocimiento

******

La implementación actual del plugin lee las siguientes opciones de reconocimiento:

- `maxSideLen`: Longitud lateral máxima utilizada durante la detección. El valor predeterminado es `1024`.
- `scoreThreshold`: Umbral de puntuación de los cuadros de texto. El valor predeterminado es `0.5`.

******

### Recursos de modelos

******

La compilación descarga y verifica los siguientes 4 recursos de RapidOCR v3.10.0 en ModelScope:

- `PP-OCRv6_det_small.onnx`: Modelo de detección de texto PP-OCRv6 Small.
- `PP-OCRv6_rec_small.onnx`: Modelo de reconocimiento de texto PP-OCRv6 Small.
- `ch_ppocr_mobile_v2.0_cls_mobile.onnx`: Recurso de modelo auxiliar necesario durante la inicialización del motor.
- `ppocrv6_dict.txt`: Diccionario de reconocimiento PP-OCRv6.

PP-OCRv6 Small es un modelo multilingüe que reconoce chino simplificado, chino tradicional, inglés, japonés y muchos idiomas de escritura latina (la tabla de enrutamiento original enumera 52 códigos de idioma). El plugin no tiene opción de idioma y no es necesario indicarlo.

******

### Licencia y atribución

******

El código fuente del plugin se distribuye bajo MPL-2.0. Los modelos y el diccionario PP-OCRv6 incluidos son conversiones de RapidOCR de los modelos oficiales de PaddleOCR; los derechos de autor pertenecen a Baidu y a los titulares de derechos de PaddleOCR correspondientes, y se redistribuyen sin modificaciones bajo Apache-2.0. Los textos completos de las licencias y las atribuciones de ONNX Runtime (MIT), OpenCV (Apache-2.0) y otros componentes se incluyen en el APK en `assets/licenses/`; consulte [`THIRD_PARTY_NOTICES.md`](https://github.com/SuperMonster003/AutoJs6-Plugin-Rapid-OCR-PP-OCRv6/blob/master/app/src/main/assets/licenses/THIRD_PARTY_NOTICES.md). Los nombres se mencionan solo para indicar el origen y no implican respaldo.

******

### Historial de versiones

******

# v1.0.6

###### 2026/10/10

* `Aviso` Los modelos de detección y reconocimiento PP-OCRv6 Small, el modelo de clasificación auxiliar y el diccionario tienen hashes SHA-256 idénticos en ambas versiones; se actualiza la procedencia sin cambiar el comportamiento del reconocimiento
* `Corrección` El proceso del plugin se cerraba al reconocer imágenes de alta profundidad de bits, como PNG de 16 bits, que Android decodifica como RGBA_F16
* `Corrección` Los fallos nativos durante la carga del modelo o la inferencia cerraban el proceso del plugin; ahora se devuelven al host como errores
* `Mejora` Los iconos del centro de plugins usan los tamaños, posiciones, imágenes claras y oscuras y fondos circulares ajustados en Icon Studio, conservando fuentes y parámetros reproducibles
* `Mejora` Los iconos de información de la aplicación de Android comparten las imágenes y los fondos claros y oscuros de Icon Studio, conservando las imágenes transparentes del centro de plugins y las opciones del lanzador
* `Mejora` La inicialización del modelo verifica que los recursos se lean por completo y que el diccionario de reconocimiento coincida con las clases de salida del modelo
* `Mejora` El APK incluye los textos completos de licencia y las atribuciones de los modelos PP-OCRv6, ONNX Runtime, OpenCV y otros componentes de terceros (`assets/licenses/`)
* `Mejora` Las instrucciones del plugin describen la cobertura multilingüe de PP-OCRv6 Small y su licencia
* `Mejora` OpenCV se enlaza de forma estática y privada y solo se exportan los métodos JNI; el APK ya no incluye libopencv_java4.so, es más pequeño y las aplicaciones empaquetadas pueden usarlo junto con otra versión de OpenCV
* `Dependencia` Actualizada la fuente de los modelos RapidOCR de v3.9.1 a v3.10.0 y fijada la versión en `version.properties`
* `Dependencia` Reemplazado el runtime compartido de OpenCV 4.8.0 por las bibliotecas estáticas de OpenCV Android SDK 4.8.0

# v1.0.5

###### 2026/09/19

* `Corrección` Advertencias de lectura de SDK XML v4 con AGP 9.1 y comprobaciones de alineación nativa de APK activadas por error al ensamblar pruebas unitarias JVM, mediante los plugins de compilación compartidos 1.8.3
* `Mejora` compileSdk y targetSdk suben a 37 (Android 17); el comportamiento del plugin no depende del nuevo objetivo

# v1.0.4

###### 2026/09/13

* `Corrección` Acumulación de referencias locales JNI al convertir muchos bloques de texto, que podía desbordar la tabla de referencias en Android 7.x _[`issue #575`](https://github.com/SuperMonster003/AutoJs6/issues/575)_
* `Corrección` Búferes nativos y referencias JNI temporales retenidos al convertir cadenas durante la inicialización, y manejo incorrecto de cadenas vacías _[`issue #575`](https://github.com/SuperMonster003/AutoJs6/issues/575)_
* `Corrección` La versión y las ABI del centro de complementos coinciden con el APK instalado
* `Corrección` La imagen codificada admite hasta 64 MiB mediante descriptores de archivo y tuberías
* `Corrección` Las fechas de versión mantienen un formato uniforme en inglés
* `Mejora` Validación de las versiones, firmas y variantes completas de los APK antes de crear los archivos de descarga
* `Mejora` Las imágenes admiten hasta 16777216 píxeles; los búferes de imagen sin procesar se limitan a 64 MiB
* `Mejora` Ampliar el empaquetado de ABI nativas y los metadatos del complemento a arm64-v8a, armeabi-v7a, x86 y x86_64, con APK universales e individuales coherentes

##### Para consultar más historial de versiones

* [CHANGELOG-es.md](https://github.com/SuperMonster003/AutoJs6-Plugin-Rapid-OCR-PP-OCRv6/blob/master/app/src/main/assets/doc/CHANGELOG-es.md)

******

### Compilación

******

```powershell
.\gradlew.bat :app:assembleDebug
```

Compilación Release:

```powershell
.\gradlew.bat :app:assembleRelease
```

Los parámetros de compilación provienen de `version.properties`; el SDK mínimo actual es 24 y el SDK de destino es 37. `preBuild` descarga y verifica los recursos de modelos, y luego sincroniza las bibliotecas nativas de ONNX Runtime.

******

### Estructura de recursos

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

`strings.xml` contiene descripciones localizadas del plugin y `plugin_instruction.md` contiene instrucciones de uso mostradas por el host. Los archivos README y CHANGELOG se generan desde fuentes JSON mediante `.python/generate_markdown.py`. Solo se genera `README.md` en la raíz del repositorio y no se genera un `CHANGELOG.md` raíz.

******

### Enlaces

******

- Documentación OCR de AutoJs6: https://supermonster003.github.io/AutoJs6-Documentation/#/ocr
- Proyecto RapidOCR: https://github.com/RapidAI/RapidOCR
- Recursos de modelos de ModelScope: https://www.modelscope.cn/models/RapidAI/RapidOCR
- ONNX Runtime: https://onnxruntime.ai/
- OpenCV: https://github.com/opencv/opencv


[16 KB page alignment and build verification](https://github.com/SuperMonster003/AutoJs6-Plugin-Rapid-OCR-PP-OCRv6/blob/master/docs/16kb.md)
