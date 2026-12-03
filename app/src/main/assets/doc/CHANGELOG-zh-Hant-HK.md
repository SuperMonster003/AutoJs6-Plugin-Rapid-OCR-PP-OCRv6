******

### 發行歷史

******

# v1.0.7

###### 2026/12/03

* `優化` 插件中心中的使用說明重新編寫, 分為開始使用, 在腳本中使用與運行要求三部分
* `優化` 指向 autojs6.com 的連結改為 GitHub 上的地址 (該域名將於 2027 年 3 月到期)

# v1.0.6

###### 2026/10/10

* `提示` PP-OCRv6 Small 檢測模型, 識別模型, 輔助分類模型和字典在兩個版本中的 SHA-256 均一致; 本次更新模型來源記錄, 識別行為保持不變
* `修復` 識別 16 位 PNG 等高位深圖像時插件進程崩潰的問題 (Android 會將其解碼為 RGBA_F16)
* `修復` 模型加載或推理出現原生異常時插件進程直接崩潰的問題, 現改為向宿主返回錯誤
* `優化` 外掛程式中心圖示採用統一工作台調整後的尺寸, 位置, 明暗圖稿與圓形底色, 保留可重建原稿和參數
* `優化` Android 系統應用程式資訊圖示與圖示工作台共用圖稿及明暗底色, 保留外掛程式中心透明圖稿與現有啟動器選項
* `優化` 模型初始化時校驗資產是否完整讀取, 以及識別字典與模型輸出類別數是否一致
* `優化` APK 內附帶 PP-OCRv6 模型, ONNX Runtime, OpenCV 等第三方組件的許可全文與署名 (`assets/licenses/`)
* `優化` 插件說明補充 PP-OCRv6 Small 的多語言識別範圍及許可資訊
* `優化` OpenCV 改為私有靜態鏈接, 只導出 JNI 方法, APK 不再攜帶 libopencv_java4.so 且體積更小, 打包應用中可與其他版本的 OpenCV 同時使用
* `依賴` RapidOCR 模型來源版本從 v3.9.1 升級至 v3.10.0, 並在 `version.properties` 中統一鎖定模型版本
* `依賴` 以 OpenCV Android SDK 4.8.0 靜態庫替換 OpenCV 4.8.0 共享運行庫

# v1.0.5

###### 2026/09/19

* `修復` AGP 9.1 構建時的 SDK XML v4 解析警告及 JVM 單元測試組裝任務誤觸發 APK 原生程式庫對齊檢查的問題 (共用構建外掛 1.8.3)
* `優化` 將 compileSdk 與 targetSdk 提升到 37 (Android 17), 插件行為不受新目標版本影響

# v1.0.4

###### 2026/09/13

* `修復` 識別結果包含大量文本塊時, JNI 局部引用持續累積, 可能導致 Android 7.x 引用表溢出的問題 _[`issue #575`](https://github.com/SuperMonster003/AutoJs6/issues/575)_
* `修復` 初始化字串轉換遺留原生緩衝區和 JNI 臨時引用, 以及空字串處理異常的問題 _[`issue #575`](https://github.com/SuperMonster003/AutoJs6/issues/575)_
* `修復` 外掛中心顯示的版本與 ABI 資訊符合實際安裝的 APK
* `修復` 編碼圖像最大為 64 MiB, 支援檔案描述符和管道傳輸
* `修復` 版本日期保持統一的英文格式
* `優化` 發佈下載檔案產生前校驗 APK 版本, 簽署與完整變體集合
* `優化` 影像最多包含 16777216 個像素, 原始影像緩衝區上限為 64 MiB
* `優化` 擴展原生 ABI 打包與插件中繼資料至 arm64-v8a, armeabi-v7a, x86 和 x86_64, 同步通用 APK 與各 ABI 獨立 APK

# v1.0.3

###### 2026/09/12

* `修復` 插件服務重建或重複初始化引擎時, 字典重複附加導致識別文字偏移的問題
* `修復` 重新初始化時遺留舊 ONNX Session 的問題, 並循序處理同一程序內的初始化與識別以避免狀態競爭

# v1.0.2

###### 2026/09/12

* `修復` 修復原生庫未打包 `libc++_shared.so` 的問題: CMake 現在顯式使用 `c++_shared` STL, 由 AGP 隨 4 個 ABI 一併打包 NDK r28.2 的 libc++, 16 KB 頁大小設備上不再因缺少依賴而無法載入 OCR 引擎
* `修復` Rapid OCR 原生依賴清理開關未初始化時 `clean` 任務執行失敗
* `優化` 同步 OpenCV 4.8.0 原生庫至 NDK r28c (Clang 19.0.1) 重編版本 (donor: AutoJs6-Plugin-OpenCV), 4 個 ABI 的 `libopencv_java4.so` 保持 16 KB `PT_LOAD` 對齊並附帶 provenance 清單

# v1.0.1

###### 2026/09/11

* `修復` 在同一個打包應用中依次使用 Paddle OCR 和 Rapid OCR 時可能崩潰的問題
* `優化` 建置階段校驗 64 位原生程式庫的 16 KB 頁面大小對齊, 檢查 manifest 契約並輸出 JSON 報告
* `依賴` 升級 ONNX Runtime (com.microsoft.onnxruntime:onnxruntime-android) 版本 1.18.0 -> 1.21.1
* `依賴` 升級 OpenCV 版本 4.5.3 -> 4.8.0

# v1.0.0

###### 2026/09/01

* `新增` Rapid OCR (PP-OCRv6 Small) 插件標識, 插件 ID 為 `rapid-ocr-pp-ocrv6`, 引擎為 `rapid-ocr`, 變體為 `pp-ocrv6`.
* `新增` `PADDLE_OCR` AIDL 服務以及 `recognizeText` 和 `detect` 接口. `recognizeText` 返回文本字串, `detect` 為每個結果返回 `text`, `confidence` 和 `bounds`.
* `新增` 支援編碼圖像和原始 `ARGB_8888` 圖像. Android 13 在可用時使用 `SharedMemory`, 在 `SharedMemory` 不可用或失敗時回退到串流讀取.
* `新增` 基於 `PP-OCRv6 Small` 檢測和識別模型, `ONNX Runtime` 與 `OpenCV Mobile` 實現本地文本檢測和識別.
* `新增` 支援用於識別的 `maxSideLen` 和 `scoreThreshold` 選項.
* `新增` 將 `preBuild` 接入模型資源下載和 `SHA-256` 摘要驗證, 並同步 `ONNX Runtime` 原生庫.
* `新增` 西班牙語, 法語, 俄語, 阿拉伯語, 日語, 韓語, 英語, 簡體中文, 香港繁體中文和台灣繁體中文的插件資訊及使用說明.
* `新增` `JSON` 源文件和 `Python` 生成器, 用於生成多語言 `README` 與 `CHANGELOG` 文件.
* `新增` `arm64-v8a`, `armeabi-v7a`, `x86_64` 和 `universal` APK 變體. 發佈文件名包含版本和 `ABI`, 歸檔副本包含 `CRC32` 摘要.
* `優化` 統一 README 版式與 Gradle 平台版本管理方式
