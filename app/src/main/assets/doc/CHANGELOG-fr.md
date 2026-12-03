******

### Historique des versions

******

# v1.0.7

###### 2026/12/04

* `Amélioration` Réécriture des instructions affichées dans le Centre des plugins en trois parties: prise en main, utilisation dans les scripts et prérequis
* `Amélioration` Remplacement des liens vers autojs6.com par leurs adresses GitHub (ce domaine expire en mars 2027)

# v1.0.6

###### 2026/10/10

* `Note` Les modèles de détection et de reconnaissance PP-OCRv6 Small, le modèle de classification auxiliaire et le dictionnaire ont des empreintes SHA-256 identiques dans les deux versions; seule la provenance est mise à jour, sans changement du comportement de reconnaissance
* `Correctif` Le processus du plugin plantait lors de la reconnaissance d'images à haute profondeur de bits, comme les PNG 16 bits, qu'Android décode en RGBA_F16
* `Correctif` Les erreurs natives lors du chargement du modèle ou de l'inférence arrêtaient le processus du plugin; elles sont désormais renvoyées à l'hôte comme erreurs
* `Amélioration` Les icônes du centre de plugins utilisent les tailles, positions, images claires et sombres et fonds circulaires réglés dans Icon Studio, avec les sources et paramètres permettant de les reproduire
* `Amélioration` Les icônes des informations d'application Android utilisent les illustrations et les fonds clairs et sombres d'Icon Studio, en conservant les images transparentes du centre de plugins et les choix du lanceur
* `Amélioration` L'initialisation du modèle vérifie la lecture complète des ressources et la correspondance entre le dictionnaire de reconnaissance et les classes de sortie du modèle
* `Amélioration` L'APK inclut les textes complets des licences et les attributions des modèles PP-OCRv6, d'ONNX Runtime, d'OpenCV et des autres composants tiers (`assets/licenses/`)
* `Amélioration` Les instructions du plugin décrivent la couverture multilingue de PP-OCRv6 Small et sa licence
* `Amélioration` OpenCV est lié de manière statique et privée et seules les méthodes JNI sont exportées; l'APK n'inclut plus libopencv_java4.so, il est plus léger et les applications empaquetées peuvent l'utiliser avec une autre version d'OpenCV
* `Dépendance` Mise à jour de la source des modèles RapidOCR de v3.9.1 vers v3.10.0 et verrouillage de la version dans `version.properties`
* `Dépendance` Remplacement du runtime partagé OpenCV 4.8.0 par les bibliothèques statiques du SDK Android OpenCV 4.8.0

# v1.0.5

###### 2026/09/19

* `Correctif` Avertissements de lecture SDK XML v4 avec AGP 9.1 et contrôles d'alignement natif des APK déclenchés par erreur lors de l'assemblage des tests unitaires JVM, avec les plugins de compilation partagés 1.8.3
* `Amélioration` compileSdk et targetSdk passent à 37 (Android 17) ; le comportement du plugin ne dépend pas de la nouvelle cible

# v1.0.4

###### 2026/09/13

* `Correctif` Accumulation de références locales JNI lors de la conversion de nombreux blocs de texte, pouvant saturer la table de références sous Android 7.x _[`issue #575`](https://github.com/SuperMonster003/AutoJs6/issues/575)_
* `Correctif` Tampons natifs et références JNI temporaires conservés lors de la conversion des chaînes pendant l'initialisation, et traitement incorrect des chaînes vides _[`issue #575`](https://github.com/SuperMonster003/AutoJs6/issues/575)_
* `Correctif` Les informations de version et d'ABI du centre des plugins correspondent à l'APK installé
* `Correctif` Les images encodées sont limitées à 64 MiB avec prise en charge des fichiers et des tubes
* `Correctif` Les dates de version utilisent un format anglais uniforme
* `Amélioration` Validation des versions, signatures et variantes complètes des APK avant la création des fichiers à télécharger
* `Amélioration` Les images peuvent contenir jusqu'à 16777216 pixels; les tampons bruts sont limités à 64 MiB
* `Amélioration` Étendre les ABI natives et les métadonnées du plugin à arm64-v8a, armeabi-v7a, x86 et x86_64, avec des APK universels et par ABI cohérents

# v1.0.3

###### 2026/09/12

* `Correctif` Texte reconnu incorrect après la recréation du service ou des initialisations répétées du moteur, causé par l'ajout répété du dictionnaire OCR
* `Correctif` Anciennes sessions ONNX conservées lors de la réinitialisation et accès concurrents entre l'initialisation et la reconnaissance dans le même processus

# v1.0.2

###### 2026/09/12

* `Correctif` Correction de l'absence de `libc++_shared.so` dans les bibliothèques natives empaquetées : CMake utilise désormais explicitement la STL `c++_shared`, AGP embarque la libc++ du NDK r28.2 pour les 4 ABI et le moteur OCR se charge de nouveau sur les appareils à pages de 16 Ko
* `Correctif` Échec de la tâche `clean` lorsque l'option de nettoyage des dépendances natives de Rapid OCR n'était pas initialisée
* `Amélioration` Bibliothèque native OpenCV 4.8.0 synchronisée avec la recompilation NDK r28c (Clang 19.0.1) (donneur : AutoJs6-Plugin-OpenCV) ; `libopencv_java4.so` des 4 ABI conserve l'alignement `PT_LOAD` de 16 Ko et embarque un manifeste de provenance

# v1.0.1

###### 2026/09/11

* `Correctif` Un plantage lors de l'utilisation successive de Paddle OCR et Rapid OCR dans la même application empaquetée
* `Amélioration` Vérification à la compilation de l'alignement des pages de 16 KB des bibliothèques natives 64 bits, avec contrôle du contrat manifest et rapports JSON
* `Dépendance` Mise a niveau de ONNX Runtime (com.microsoft.onnxruntime:onnxruntime-android) version 1.18.0 -> 1.21.1
* `Dépendance` Mise à jour de OpenCV version 4.5.3 à 4.8.0

# v1.0.0

###### 2026/09/01

* `Fonctionnalité` Ajout des informations identifiant le plugin Rapid OCR (PP-OCRv6 Small) avec ID de plugin `rapid-ocr-pp-ocrv6`, moteur `rapid-ocr`, et variante `pp-ocrv6`.
* `Fonctionnalité` Ajout du service AIDL `PADDLE_OCR` et des interfaces `recognizeText` et `detect`. `recognizeText` renvoie des chaînes de texte, tandis que `detect` renvoie `text`, `confidence` et `bounds` pour chaque résultat.
* `Fonctionnalité` Prise en charge des images encodées et des images `ARGB_8888` brutes. Sous Android 13, `SharedMemory` est utilisé quand il reste disponible, avec une lecture en flux comme solution de repli quand `SharedMemory` reste indisponible ou échoue.
* `Fonctionnalité` Ajout de la détection et de la reconnaissance locales de texte avec les modèles de détection et de reconnaissance `PP-OCRv6 Small`, `ONNX Runtime` et `OpenCV Mobile`.
* `Fonctionnalité` Prise en charge des options `maxSideLen` et `scoreThreshold` pour la reconnaissance.
* `Fonctionnalité` Connexion de `preBuild` au téléchargement des ressources de modèles, à la vérification de leurs sommes `SHA-256` et à la synchronisation des bibliothèques natives `ONNX Runtime`.
* `Fonctionnalité` Ajout des métadonnées de plugin et des instructions pour espagnol, français, russe, arabe, japonais, coréen, anglais, chinois simplifié, chinois traditionnel de Hong Kong et chinois traditionnel de Taïwan.
* `Fonctionnalité` Ajout de sources `JSON` et du générateur `Python` pour les documents `README` et `CHANGELOG` multilingues.
* `Fonctionnalité` Ajout de variantes APK pour `arm64-v8a`, `armeabi-v7a`, `x86_64` et `universal`. Les noms des fichiers publiés incluent la version et la variante `ABI`, et les copies archivées incluent une somme `CRC32`.
* `Amélioration` Uniformiser la mise en page du README et la gestion des versions de la plateforme Gradle
