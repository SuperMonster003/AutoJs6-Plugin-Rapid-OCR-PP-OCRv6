******

### Historial de versiones

******

# v1.0.7

###### 2026/12/04

* `Mejora` Se reescribieron las instrucciones del Centro de plugins en tres partes: primeros pasos, uso en scripts y requisitos
* `Mejora` Se reemplazaron los enlaces a autojs6.com por sus direcciones en GitHub (el dominio caduca en marzo de 2027)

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

# v1.0.3

###### 2026/09/12

* `Corrección` Texto reconocido incorrecto tras recrear el servicio o inicializar el motor repetidamente debido a la adición repetida del diccionario OCR
* `Corrección` Sesiones ONNX anteriores retenidas durante la reinicialización y condiciones de carrera entre la inicialización y el reconocimiento en el mismo proceso

# v1.0.2

###### 2026/09/12

* `Corrección` Corregida la ausencia de `libc++_shared.so` en las bibliotecas nativas empaquetadas: CMake usa ahora explícitamente la STL `c++_shared`, AGP incluye la libc++ del NDK r28.2 para las 4 ABI y el motor OCR vuelve a cargarse en dispositivos con páginas de 16 KB
* `Corrección` El comando `clean` fallaba cuando no se inicializaba la opción de limpieza de las dependencias nativas de Rapid OCR
* `Mejora` Sincronizada la biblioteca nativa OpenCV 4.8.0 con la reconstrucción NDK r28c (Clang 19.0.1) (donante: AutoJs6-Plugin-OpenCV); `libopencv_java4.so` de las 4 ABI mantiene la alineación `PT_LOAD` de 16 KB e incluye un manifiesto de provenance

# v1.0.1

###### 2026/09/11

* `Corrección` Un cierre inesperado al usar Paddle OCR y Rapid OCR consecutivamente en la misma aplicación empaquetada
* `Mejora` Verificación de compilación de la alineación de páginas de 16 KB en bibliotecas nativas de 64 bits, con controles del contrato manifest e informes JSON
* `Dependencia` Actualizacion de ONNX Runtime (com.microsoft.onnxruntime:onnxruntime-android) version 1.18.0 -> 1.21.1
* `Dependencia` Actualización de versión de OpenCV de 4.5.3 a 4.8.0

# v1.0.0

###### 2026/09/01

* `Función` Se añadió la identidad del complemento Rapid OCR (PP-OCRv6 Small) con ID `rapid-ocr-pp-ocrv6`, motor `rapid-ocr` y variante `pp-ocrv6`.
* `Función` Se añadieron el servicio AIDL `PADDLE_OCR` y las interfaces `recognizeText` y `detect`. `recognizeText` devuelve cadenas de texto, mientras `detect` devuelve `text`, `confidence` y `bounds` para cada resultado.
* `Función` Se admiten imágenes codificadas e imágenes `ARGB_8888` sin procesar. Android 13 usa `SharedMemory` cuando está disponible, con lectura por flujo como alternativa cuando `SharedMemory` no está disponible o falla.
* `Función` Se añadieron detección y reconocimiento local de texto con los modelos de detección y reconocimiento `PP-OCRv6 Small`, `ONNX Runtime` y `OpenCV Mobile`.
* `Función` Se admiten las opciones `maxSideLen` y `scoreThreshold` para el reconocimiento.
* `Función` Se conectó `preBuild` con la descarga de recursos de modelos, la verificación de sus resúmenes `SHA-256` y la sincronización de bibliotecas nativas `ONNX Runtime`.
* `Función` Se añadieron metadatos e instrucciones de uso para español, francés, ruso, árabe, japonés, coreano, inglés, chino simplificado, chino tradicional de Hong Kong y chino tradicional de Taiwán.
* `Función` Se añadieron fuentes `JSON` y un generador `Python` para documentos `README` y `CHANGELOG` multilingües.
* `Función` Se añadieron variantes APK para `arm64-v8a`, `armeabi-v7a`, `x86_64` y `universal`. Los nombres de archivos publicados incluyen la versión y la variante `ABI`, y las copias archivadas incluyen un resumen `CRC32`.
* `Mejora` Unificar el diseño del README y la gestión de versiones de la plataforma Gradle
