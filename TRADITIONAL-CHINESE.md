# AdminLTE 4 繁體中文（zh-TW）

本分支保留官方英文頁面，並逐步新增繁體中文頁面。繁體中文內容使用獨立路由，不會覆蓋上游英文原始碼。

## 目前可用頁面

- `/zh-TW.html`：繁體中文互動式儀表板示範，可切換英文與繁體中文。
- `/zh-TW/docs/introduction.html`：安裝方式。
- `/zh-TW/docs/getting-started.html`：開始使用。
- `/zh-TW/docs/browser-support.html`：瀏覽器支援。
- `/zh-TW/docs/color-mode.html`：色彩模式。
- `/zh-TW/docs/license.html`：授權條款。
- `/zh-TW/docs/rtl.html`：由右至左版面。
- `/zh-TW/docs/how-to-contribute.html`：如何貢獻。
- `/zh-TW/docs/components/miscellaneous.html`：其他元件。
- `/zh-TW/docs/components/info-box.html`：資訊方塊。
- `/zh-TW/docs/components/small-box.html`：小型資訊方塊。
- `/zh-TW/docs/components/card.html`：卡片。
- `/zh-TW/docs/components/alerts.html`：通知訊息。
- `/zh-TW/docs/components/callout.html`：提示區塊。
- `/zh-TW/docs/components/ribbons.html`：緞帶標籤。
- `/zh-TW/docs/components/main-sidebar.html`：側邊導覽列。\n- `/zh-TW/docs/components/progress.html`：進度條。\n- `/zh-TW/docs/components/accordion.html`：手風琴。\n- `/zh-TW/docs/components/toasts.html`：提示訊息。

英文文件頁面若已有對應的繁體中文版本，頁首語言選單會連到相同主題的繁體中文頁面。尚未翻譯的頁面目前仍會導向繁體中文儀表板示範，不代表該頁已有完整翻譯。

## 語系資源

通用語系字串位於 `src/html/locales/zh-TW.json`。目前已翻譯的文件內容位於 `src/html/components/docs/zh-TW/`，頁面路由位於 `src/html/pages/zh-TW/docs/`。

## 本地建置

需要符合專案 `package.json` 指定的 Node.js 與 npm 版本：

```bash
npm ci
npm run build
npm test
```

建置後，繁體中文頁面會輸出到 `dist/zh-TW.html` 和 `dist/zh-TW/docs/`。

## 翻譯範圍與限制

**目前尚未完成 AdminLTE 全站繁體中文化。** 官方原有 61 個示範頁和 42 個文件頁並未全部翻譯；目前完成的是上方列出的儀表板示範與 18 個文件主題。未列出的頁面仍是英文原版。

後續應逐頁翻譯頁面標題、導覽、正文、表格、表單、圖表標籤、錯誤提示及無障礙文字，並逐一驗證連結與互動。不可只靠共用字典或自動替換英文詞彙宣稱完成全站翻譯。
