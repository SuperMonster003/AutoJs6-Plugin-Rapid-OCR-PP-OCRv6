<!--suppress HtmlDeprecatedAttribute, HttpUrlsUsage -->

<div align="center">
  <p>
    <picture>
      <source srcset="https://github.com/SuperMonster003/AutoJs6-Plugin-Rapid-OCR-PP-OCRv6/blob/master/app/src/main/res/mipmap-night/ic_launcher.png?raw=true" media="(prefers-color-scheme: dark)" />
      <img src="https://github.com/SuperMonster003/AutoJs6-Plugin-Rapid-OCR-PP-OCRv6/blob/master/app/src/main/res/mipmap/ic_launcher.png?raw=true" alt="autojs6-plugin-rapid-ocr-pp-ocrv6-ic-launcher" border="0" width="128" />
    </picture>
  </p>

  <p>Plugin Rapid OCR pour la reconnaissance de texte PP-OCRv6 Small dans AutoJs6</p>

  <p>
    <a href="https://github.com/SuperMonster003/AutoJs6-Plugin-Rapid-OCR-PP-OCRv6/releases"><img alt="GitHub release (latest by date)" src="https://img.shields.io/github/v/release/SuperMonster003/AutoJs6-Plugin-Rapid-OCR-PP-OCRv6?label=Release"/></a>
    <a href="https://github.com/SuperMonster003/AutoJs6-Plugin-Rapid-OCR-PP-OCRv6/issues"><img alt="GitHub closed issues" src="https://img.shields.io/github/issues/SuperMonster003/AutoJs6-Plugin-Rapid-OCR-PP-OCRv6?color=A24232&label=Issues"/></a>
    <a href="https://github.com/SuperMonster003/AutoJs6-Plugin-Rapid-OCR-PP-OCRv6/blob/master/LICENSE"><img alt="GitHub License" src="https://img.shields.io/github/license/SuperMonster003/AutoJs6-Plugin-Rapid-OCR-PP-OCRv6?color=534BAE&label=License"/></a>
  </p>
</div>

******

### Langues (Languages)

******

Le README.md actuel prend en charge les langues suivantes:

- [简体中文 [zh-Hans]](https://github.com/SuperMonster003/AutoJs6-Plugin-Rapid-OCR-PP-OCRv6/blob/master/.readme/README-zh-Hans.md)
- [繁體中文 (香港) [zh-Hant-HK]](https://github.com/SuperMonster003/AutoJs6-Plugin-Rapid-OCR-PP-OCRv6/blob/master/.readme/README-zh-Hant-HK.md)
- [繁體中文 (台灣) [zh-Hant-TW]](https://github.com/SuperMonster003/AutoJs6-Plugin-Rapid-OCR-PP-OCRv6/blob/master/.readme/README-zh-Hant-TW.md)
- [English [en]](https://github.com/SuperMonster003/AutoJs6-Plugin-Rapid-OCR-PP-OCRv6/blob/master/.readme/README-en.md)
- Français [fr] # actuel
- [Español [es]](https://github.com/SuperMonster003/AutoJs6-Plugin-Rapid-OCR-PP-OCRv6/blob/master/.readme/README-es.md)
- [日本語 [ja]](https://github.com/SuperMonster003/AutoJs6-Plugin-Rapid-OCR-PP-OCRv6/blob/master/.readme/README-ja.md)
- [한국어 [ko]](https://github.com/SuperMonster003/AutoJs6-Plugin-Rapid-OCR-PP-OCRv6/blob/master/.readme/README-ko.md)
- [Русский [ru]](https://github.com/SuperMonster003/AutoJs6-Plugin-Rapid-OCR-PP-OCRv6/blob/master/.readme/README-ru.md)
- [العربية [ar]](https://github.com/SuperMonster003/AutoJs6-Plugin-Rapid-OCR-PP-OCRv6/blob/master/.readme/README-ar.md)

******

### Introduction

******

Le plugin AutoJs6 Rapid OCR PP-OCRv6 Small fournit la détection et la reconnaissance de texte avec RapidOCR, ONNX Runtime et OpenCV. Il peut renvoyer le texte reconnu, les valeurs de confiance et les limites du texte.

******

### Fonctions

******

- Fournit le service OCR partagé avec l'ID de plugin `rapid-ocr-pp-ocrv6`, le moteur `rapid-ocr` et la variante `pp-ocrv6`.
- Expose l'interface AIDL OCR via `org.autojs.plugin.PADDLE_OCR` et fonctionne avec le mécanisme de découverte des plugins OCR de l'hôte AutoJs6.
- Prend en charge `ocr.rapid.recognizeText` pour les listes de chaînes et `ocr.rapid.detect` pour le texte, les valeurs de confiance et les limites.
- Prend en charge les images encodées et les tampons d'image `ARGB_8888` bruts.
- Fournit des APK pour `arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64` et `universal`.
- Les métadonnées du plugin, les instructions d'utilisation, le README et le CHANGELOG sont localisés en espagnol, français, russe, arabe, japonais, coréen, anglais, chinois simplifié, chinois traditionnel de Hong Kong et chinois traditionnel de Taïwan.
- Construit avec RapidOCR, ONNX Runtime et OpenCV.
- Les images peuvent contenir jusqu'à 16777216 pixels; les tampons bruts sont limités à 64 MiB
- Les images encodées sont limitées à 64 MiB avec prise en charge des fichiers et des tubes

******

### Exemples d'utilisation

******

Après avoir lu une image, utilisez le module Rapid OCR pour reconnaître le texte ou obtenir des résultats détaillés:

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

`recognizeText` renvoie une liste de chaînes, tandis que `detect` renvoie une liste de résultats détaillés.

******

### Interface du plugin

******

L'hôte peut découvrir et appeler le plugin avec l'identité suivante:

```text
action: org.autojs.plugin.PADDLE_OCR
engine: rapid-ocr
variant: pp-ocrv6
plugin id: rapid-ocr-pp-ocrv6
supported ABIs: arm64-v8a, armeabi-v7a, x86, x86_64, universal
```

Chaque résultat de `detect` contient `text`, `confidence` et `bounds`; l'interface actuelle ne fournit pas de champ quad.

******

### Options de reconnaissance

******

L'implémentation actuelle du plugin lit les options de reconnaissance suivantes:

- `maxSideLen`: Longueur latérale maximale utilisée pendant la détection. La valeur par défaut est `1024`.
- `scoreThreshold`: Seuil de score des zones de texte. La valeur par défaut est `0.5`.

******

### Ressources des modèles

******

La compilation télécharge et vérifie les 4 ressources suivantes de RapidOCR v3.10.0 sur ModelScope:

- `PP-OCRv6_det_small.onnx`: Modèle de détection de texte PP-OCRv6 Small.
- `PP-OCRv6_rec_small.onnx`: Modèle de reconnaissance de texte PP-OCRv6 Small.
- `ch_ppocr_mobile_v2.0_cls_mobile.onnx`: Ressource de modèle auxiliaire requise pendant l'initialisation du moteur.
- `ppocrv6_dict.txt`: Dictionnaire de reconnaissance PP-OCRv6.

PP-OCRv6 Small est un modèle multilingue qui reconnaît le chinois simplifié, le chinois traditionnel, l'anglais, le japonais et de nombreuses langues à écriture latine (la table de routage amont liste 52 codes de langue). Le plugin n'a pas d'option de langue et il n'est pas nécessaire d'en indiquer une.

******

### Licence et attribution

******

Le code source du plugin est sous licence MPL-2.0. Les modèles et le dictionnaire PP-OCRv6 inclus sont des conversions RapidOCR des modèles officiels PaddleOCR; les droits d'auteur appartiennent à Baidu et aux ayants droit de PaddleOCR concernés, et ils sont redistribués sans modification sous Apache-2.0. Les textes complets des licences et les mentions d'attribution d'ONNX Runtime (MIT), d'OpenCV (Apache-2.0) et des autres composants sont inclus dans l'APK sous `assets/licenses/`; voir [`THIRD_PARTY_NOTICES.md`](https://github.com/SuperMonster003/AutoJs6-Plugin-Rapid-OCR-PP-OCRv6/blob/master/app/src/main/assets/licenses/THIRD_PARTY_NOTICES.md). Les noms cités servent uniquement à indiquer l'origine et n'impliquent aucune approbation.

******

### Historique des versions

******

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

##### Pour consulter davantage d'historique des versions

* [CHANGELOG-fr.md](https://github.com/SuperMonster003/AutoJs6-Plugin-Rapid-OCR-PP-OCRv6/blob/master/app/src/main/assets/doc/CHANGELOG-fr.md)

******

### Compilation

******

```powershell
.\gradlew.bat :app:assembleDebug
```

Compilation Release:

```powershell
.\gradlew.bat :app:assembleRelease
```

Les paramètres de compilation proviennent de `version.properties`; le SDK minimum actuel est 24 et le SDK cible est 37. `preBuild` télécharge et vérifie les ressources des modèles, puis synchronise les bibliothèques natives ONNX Runtime.

******

### Structure des ressources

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

`strings.xml` contient les descriptions localisées du plugin et `plugin_instruction.md` contient les instructions d'utilisation affichées par l'hôte. Les fichiers README et CHANGELOG sont générés depuis les sources JSON par `.python/generate_markdown.py`. Seul `README.md` est généré à la racine du dépôt et aucun `CHANGELOG.md` racine n'est généré.

******

### Liens

******

- Documentation OCR AutoJs6: https://supermonster003.github.io/AutoJs6-Documentation/#/ocr
- Projet RapidOCR: https://github.com/RapidAI/RapidOCR
- Ressources de modèles ModelScope: https://www.modelscope.cn/models/RapidAI/RapidOCR
- ONNX Runtime: https://onnxruntime.ai/
- OpenCV: https://github.com/opencv/opencv


[16 KB page alignment and build verification](https://github.com/SuperMonster003/AutoJs6-Plugin-Rapid-OCR-PP-OCRv6/blob/master/docs/16kb.md)
