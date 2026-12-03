******

### 發行歷史

******

# v1.0.7

###### 2026/12/03

* `改善` 外掛中心中的使用說明重新撰寫, 分為開始使用, 在指令碼中使用與執行需求三部分
* `改善` 指向 autojs6.com 的連結改為 GitHub 上的網址 (該網域將於 2027 年 3 月到期)

# v1.0.6

###### 2026/10/10

* `提示` PP-OCRv6 Small 偵測模型, 辨識模型, 輔助分類模型和字典在兩個版本中的 SHA-256 均一致; 本次更新模型來源紀錄, 辨識行為保持不變
* `修正` 辨識 16 位元 PNG 等高位元深度影像時外掛行程當機的問題 (Android 會將其解碼為 RGBA_F16)
* `修正` 模型載入或推論發生原生例外時外掛行程直接當機的問題, 現改為向宿主回傳錯誤
* `改善` 外掛程式中心圖示採用統一工作台調整後的尺寸, 位置, 明暗圖稿與圓形底色, 保留可重建原稿和參數
* `改善` Android 系統應用程式資訊圖示與圖示工作台共用圖稿及明暗底色, 保留外掛程式中心透明圖稿與現有啟動器選項
* `改善` 模型初始化時驗證資產是否完整讀取, 以及辨識字典與模型輸出類別數是否一致
* `改善` APK 內附帶 PP-OCRv6 模型, ONNX Runtime, OpenCV 等第三方元件的授權全文與署名 (`assets/licenses/`)
* `改善` 外掛說明補充 PP-OCRv6 Small 的多語言辨識範圍及授權資訊
* `改善` OpenCV 改為私有靜態連結, 只匯出 JNI 方法, APK 不再附帶 libopencv_java4.so 且體積更小, 打包的應用程式中可與其他版本的 OpenCV 同時使用
* `相依性` RapidOCR 模型來源版本從 v3.9.1 升級至 v3.10.0, 並在 `version.properties` 中統一鎖定模型版本
* `相依性` 以 OpenCV Android SDK 4.8.0 靜態函式庫取代 OpenCV 4.8.0 共用執行階段函式庫

# v1.0.5

###### 2026/09/19

* `修正` AGP 9.1 建置時的 SDK XML v4 解析警告及 JVM 單元測試組裝工作誤觸發 APK 原生程式庫對齊檢查的問題 (共用建置外掛 1.8.3)
* `改善` 將 compileSdk 與 targetSdk 提升到 37 (Android 17), 外掛程式行為不受新目標版本影響

# v1.0.4

###### 2026/09/13

* `修正` 辨識結果包含大量文字區塊時, JNI 區域參照持續累積, 可能導致 Android 7.x 參照表溢位的問題 _[`issue #575`](https://github.com/SuperMonster003/AutoJs6/issues/575)_
* `修正` 初始化字串轉換遺留原生緩衝區和 JNI 暫存參照, 以及空字串處理異常的問題 _[`issue #575`](https://github.com/SuperMonster003/AutoJs6/issues/575)_
* `修正` 外掛中心顯示的版本與 ABI 資訊符合實際安裝的 APK
* `修正` 編碼影像最大為 64 MiB, 支援檔案描述元和管線傳輸
* `修正` 版本日期保持統一的英文格式
* `改善` 發行下載檔案產生前驗證 APK 版本, 簽章與完整變體集合
* `改善` 影像最多包含 16777216 個像素, 原始影像緩衝區上限為 64 MiB
* `改善` 擴充原生 ABI 封裝與外掛中繼資料至 arm64-v8a, armeabi-v7a, x86 和 x86_64, 同步通用 APK 與各 ABI 獨立 APK

# v1.0.3

###### 2026/09/12

* `修正` 外掛服務重建或重複初始化引擎時, 字典重複附加導致辨識文字偏移的問題
* `修正` 重新初始化時遺留舊 ONNX Session 的問題, 並循序處理同一處理程序內的初始化與辨識以避免狀態競爭

# v1.0.2

###### 2026/09/12

* `修正` 修復原生程式庫未打包 `libc++_shared.so` 的問題: CMake 現在明確使用 `c++_shared` STL, 由 AGP 隨 4 個 ABI 一併打包 NDK r28.2 的 libc++, 16 KB 分頁大小裝置上不再因缺少相依而無法載入 OCR 引擎
* `修正` Rapid OCR 原生依賴清理開關未初始化時 `clean` 任務執行失敗
* `改善` 同步 OpenCV 4.8.0 原生程式庫至 NDK r28c (Clang 19.0.1) 重新建置版本 (donor: AutoJs6-Plugin-OpenCV), 4 個 ABI 的 `libopencv_java4.so` 保持 16 KB `PT_LOAD` 對齊並附帶 provenance 清單

# v1.0.1

###### 2026/09/11

* `修正` 在同一個打包應用中依序使用 Paddle OCR 和 Rapid OCR 時可能崩潰的問題
* `改善` 建置階段校驗 64 位原生函式庫的 16 KB 頁面大小對齊, 檢查 manifest 契約並輸出 JSON 報告
* `相依性` 升級 ONNX Runtime (com.microsoft.onnxruntime:onnxruntime-android) 版本 1.18.0 -> 1.21.1
* `相依性` 升級 OpenCV 版本 4.5.3 -> 4.8.0

# v1.0.0

###### 2026/09/01

* `新增` Rapid OCR (PP-OCRv6 Small) 外掛識別資訊, 外掛 ID 為 `rapid-ocr-pp-ocrv6`, 引擎為 `rapid-ocr`, 變體為 `pp-ocrv6`.
* `新增` `PADDLE_OCR` AIDL 服務以及 `recognizeText` 和 `detect` 介面. `recognizeText` 回傳文字字串, `detect` 為每個結果回傳 `text`, `confidence` 和 `bounds`.
* `新增` 支援編碼影像和原始 `ARGB_8888` 影像. Android 13 在可用時使用 `SharedMemory`, 在 `SharedMemory` 不可用或失敗時回退到串流讀取.
* `新增` 基於 `PP-OCRv6 Small` 偵測和辨識模型, `ONNX Runtime` 與 `OpenCV Mobile` 實作本機文字偵測和辨識.
* `新增` 支援用於辨識的 `maxSideLen` 和 `scoreThreshold` 選項.
* `新增` 將 `preBuild` 接入模型資源下載及 `SHA-256` 摘要驗證, 並同步 `ONNX Runtime` 原生程式庫.
* `新增` 西班牙文, 法文, 俄文, 阿拉伯文, 日文, 韓文, 英文, 簡體中文, 香港繁體中文和台灣繁體中文的外掛中繼資料與使用說明.
* `新增` `JSON` 來源檔和 `Python` 產生器, 用於產生多語言 `README` 與 `CHANGELOG` 文件.
* `新增` `arm64-v8a`, `armeabi-v7a`, `x86_64` 和 `universal` APK 變體. 發佈檔名包含版本和 `ABI`, 封存副本包含 `CRC32` 摘要.
* `改善` 統一 README 版式與 Gradle 平台版本管理方式
