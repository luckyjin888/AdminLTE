# AdminLTE 4 繁體中文（zh-TW）

本分支保留官方英文頁面，並以獨立路由逐步新增繁體中文內容，不會覆蓋上游英文原始碼。

## 目前可用頁面

- /zh-TW/docs/faq.html：常見問題。
- /zh-TW/docs/changelog.html：版本更新紀錄（提供版本閱讀指引，完整逐版紀錄連結官方 CHANGELOG）。
- /zh-TW/docs/layout.html：版面配置。
- /zh-TW/docs/javascript/layout.html：版面配置 JavaScript 外掛。
- /zh-TW/docs/javascript/accessibility.html：無障礙功能 JavaScript 模組。
- /zh-TW/docs/javascript/card-widget.html：卡片工具 JavaScript 外掛。
- /zh-TW/docs/javascript/direct-chat.html：直接聊天 JavaScript 外掛。
- /zh-TW/docs/javascript/fullscreen.html：全螢幕 JavaScript 外掛。
- /zh-TW/docs/javascript/plugins-overview.html：JavaScript 外掛總覽。
- /zh-TW/docs/javascript/pushmenu.html：側邊欄切換 JavaScript 外掛。
- /zh-TW/docs/javascript/sidebar-search.html：側邊欄搜尋 JavaScript 外掛。
- /zh-TW/docs/javascript/treeview.html：樹狀選單 JavaScript 外掛。

- /zh-TW.html：繁體中文互動式儀表板示範。
- /zh-TW/examples/login.html：登入頁面。
- /zh-TW/examples/register.html：註冊頁面。
- /zh-TW/examples/lockscreen.html：鎖定畫面。
- /zh-TW/examples/login-v2.html：登入頁面 v2。
- /zh-TW/examples/register-v2.html：註冊頁面 v2。
- /zh-TW/examples/forgot-password.html：忘記密碼頁面。
- /zh-TW/pages/404.html：找不到頁面（404）。
- /zh-TW/pages/500.html：伺服器錯誤（500）。
- /zh-TW/docs/introduction.html：安裝方式。
- /zh-TW/docs/getting-started.html：開始使用。
- /zh-TW/docs/browser-support.html：瀏覽器支援。
- /zh-TW/docs/color-mode.html：色彩模式。
- /zh-TW/docs/license.html：授權條款。
- /zh-TW/docs/rtl.html：由右至左版面。
- /zh-TW/docs/how-to-contribute.html：如何貢獻。
- /zh-TW/docs/deployment.html：部署與效能。\n- /zh-TW/docs/migration.html：版本升級指南。\n- /zh-TW/docs/customization.html：自訂外觀。\n- /zh-TW/docs/layout-blueprint.html：版面結構藍圖。
- /zh-TW/docs/recipes.html：實用範例。
- /zh-TW/docs/integrations.html：建議整合套件。
- /zh-TW/docs/colors.html：色彩系統。
- /zh-TW/docs/components/miscellaneous.html：其他元件。
- /zh-TW/docs/components/info-box.html：資訊方塊。
- /zh-TW/docs/components/small-box.html：小型資訊方塊。
- /zh-TW/docs/components/card.html：卡片。
- /zh-TW/docs/components/alerts.html：通知訊息。
- /zh-TW/docs/components/callout.html：提示區塊。
- /zh-TW/docs/components/ribbons.html：緞帶標籤。
- /zh-TW/docs/components/main-sidebar.html：側邊導覽列。
- /zh-TW/docs/components/progress.html：進度條。
- /zh-TW/docs/components/accordion.html：手風琴。
- /zh-TW/docs/components/toasts.html：提示訊息。
- /zh-TW/docs/components/direct-chat.html：直接聊天。
- /zh-TW/docs/components/main-header.html：主導覽列。
- /zh-TW/docs/components/sidebar-menu.html：側邊欄選單。
- /zh-TW/docs/components/timeline.html：時間軸。
- /zh-TW/docs/components/tooltips-popovers.html：工具提示與彈出提示。

英文文件頁面若已有對應繁體中文版本，頁首語言選單會連到相同主題。尚未翻譯的頁面仍會導向繁體中文儀表板示範，不代表該頁已有完整翻譯。

## 語系資源

通用語系字串位於 src/html/locales/zh-TW.json。繁體中文文件內容位於 src/html/components/docs/zh-TW/，頁面路由位於 src/html/pages/zh-TW/docs/。

## 本地建置

執行 npm ci、npm run build 和 npm test。

## 翻譯範圍與限制

**目前尚未完成 AdminLTE 全站繁體中文化。** 官方原有 61 個示範頁和 43 個文件頁並未全部翻譯；目前完成的是上方列出的 9 個 Demo 頁面和 42 個文件主題；仍須對照官方完整路由清單驗收。未列出的頁面仍是英文原版。

後續仍須逐頁翻譯頁面標題、導覽、正文、表格、表單、圖表標籤、錯誤提示及無障礙文字，並逐一驗證連結與互動。不可只靠共用字典或自動替換英文詞彙宣稱完成全站翻譯。