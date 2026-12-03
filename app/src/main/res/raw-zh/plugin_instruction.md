Rapid OCR (PP-OCRv6 Small) 为 AutoJs6 脚本识别屏幕或图片中的文字, 识别在本机离线完成. 可以仅获取文字, 也可以同时获取每段文字的置信度与位置, 用于查找界面上的文字或读取图片内容.

### 开始使用

1. 确认 AutoJs6 插件中心里本插件已启用.
2. 在脚本中调用 `ocr.rapid()` 识别当前屏幕, 或调用 `ocr.rapid("图片路径")` 识别图片文件, 示例见下文.

### 在脚本中使用

识别当前屏幕上的文字, 返回文字数组 (首次运行时会请求截图权限):

```js
let texts = ocr.rapid();
console.log(texts);
```

识别图片文件中的文字:

```js
let texts = ocr.rapid("./test.png");
console.log(texts);
```

需要置信度与位置时改用 `detect`, 每项结果包含文字, 置信度与矩形范围:

```js
let results = ocr.rapid.detect("./test.png");
results
    .filter((o) => o.confidence >= 0.8)
    .forEach((o) => console.log(o.text, o.bounds));
```

- PP-OCRv6 Small 是多语言模型, 无需指定语言即可识别简体中文, 繁体中文, 英文, 日文以及多种拉丁字母语言.
- 安装了多个 Rapid OCR 插件时, 默认使用的插件可以在本插件设置页的 "变体优先级" 中调整; 也可以在调用时指定, 例如 `ocr.rapid("./test.png", { variant: "v6" })`.

### 运行要求

- Android 7.0 或更高版本, AutoJs6 6.8.0 或更高版本.
- 识别屏幕时需要允许 AutoJs6 截图.

更多用法 (识别区域, 结果筛选等) 见 AutoJs6 文档的 [光学字符识别 (OCR)](https://supermonster003.github.io/AutoJs6-Documentation/#/ocr) 章节.
