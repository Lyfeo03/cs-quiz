# CS 面试刷题 · HKBU ISA

HKBU 计算机科学（ISA 方向）面试题库的手机刷题网页。174 道中英对照选择题（选项与解析均为中英双语），一页一题，选完立即给出对错、英文解析、中文解析和追问。

当前数据版本：**v2.0**（四个选项长度拉平，每个选项英文在上、中文在下）。

纯静态站点，没有后端、没有依赖、没有构建步骤。进度存在浏览器 `localStorage`，不上传任何数据。

## 文件结构

| 文件 | 作用 |
|---|---|
| `index.html` | 应用本体：首页、答题页、结果页，以及全部样式和逻辑 |
| `questions.js` | 题库数据（`window.QUIZ_DATA`），要加题只改这一个文件 |
| `manifest.json` | 让手机把网页"添加到主屏幕"后以独立应用方式打开 |
| `sw.js` | Service Worker，首次打开后断网也能刷 |
| `icon-192.png` / `icon-512.png` / `apple-touch-icon.png` | 应用图标 |
| `_build/` | 生成 `questions.js` 用的源文件与脚本（可删，不影响运行） |

## 怎么加题（长期累积）

打开 `questions.js`，在 `questions` 数组末尾加一个对象，字段如下：

```js
{
  id: "18.1",                 // 唯一编号，建议「章号.序号」
  ch: 18,                     // 章节号，需与 chapters 里的 id 对应
  grp: "Topic name",          // 卡片顶部的小标签（英文主题）
  qe: "English question?",    // 英文题干
  qc: "中文题干？",            // 中文题干
  o: [
    { en: "Option A (English)", cn: "选项 A 的中文" },
    { en: "Option B (English)", cn: "选项 B 的中文" },
    { en: "Option C (English)", cn: "选项 C 的中文" },
    { en: "Option D (English)", cn: "选项 D 的中文" }
  ],
  a: 0,                       // 正确选项在 o 中的下标：0=A, 1=B, 2=C, 3=D
  en: "English explanation.", // 英文解析
  cn: "中文解析。",            // 中文解析
  fu: ""                      // 可选：追问，留空则不显示
}
```

如果新增了章节，还要在 `chapters` 数组里加一项：`{ "id": 18, "en": "Chapter title", "cn": "章节中文名" }`。

注意：

- `o` 里选项顺序就是页面显示顺序，**不需要自己打乱**；如果希望答案位置随机，手动调整选项顺序并同步改 `a`。
- 选项文字里不要写 HTML 标签，页面按纯文本渲染；`en` 与 `cn` 都必须填，页面把英文显示在主行、中文显示在下面一行。
- 出题时四个选项的英文长度尽量接近，避免"最长那个就是答案"的线索。
- 改完保存，刷新页面即可；`meta.total` 只是展示用，实际题数按数组长度计算。

## 本地预览

直接双击 `index.html` 即可。或起一个本地服务：

```bash
python -m http.server 8000
# 打开 http://localhost:8000
```

## 部署到 GitHub Pages

1. 在 GitHub 新建一个公开仓库，例如 `cs-quiz`。
2. 把本目录下的 `index.html`、`questions.js`、`manifest.json`、`sw.js` 和三个图标文件上传到仓库根目录（`_build/` 不必上传）。
3. 仓库 **Settings → Pages → Build and deployment**：Source 选 `Deploy from a branch`，Branch 选 `main`、目录 `/ (root)`，保存。
4. 等 1–2 分钟，访问 `https://<你的用户名>.github.io/cs-quiz/`。

之后每次更新题库，只需替换 `questions.js`（以及有改动时替换 `index.html`），Pages 会自动重新发布。

## 手机上怎么用

1. 用手机浏览器（iPhone 用 Safari，Android 用 Chrome）打开上面的网址。
2. **iPhone**：点底部分享按钮 → 「添加到主屏幕」→ 添加。**Android Chrome**：点右上角菜单 → 「添加到主屏幕」或「安装应用」。
3. 之后从主屏幕图标进入，全屏无地址栏；首次加载后断网也能打开。
4. 进度存在当前浏览器里：换浏览器、清缓存或使用无痕模式会丢失进度。

## 数据来源

题目由 `面试题库_HKBU_CS_ISA.html`（174 题、17 章）改写为选择题，题干、解析、追问沿用原文；选项为新增。`_build/` 里保留了原始解析 JSON（`questions_raw.json`）、v2 双语选项文本（`v2_01.txt`–`v2_06.txt`，格式为 `* 英文 | 中文`）和合并脚本（`build_data.py`）。改完选项文本后运行 `python _build/build_data.py` 即可重新生成 `questions.js`（选项顺序按题目 id 的哈希固定打乱）。
