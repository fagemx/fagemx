# Kai Chen · AI 應用工程師

在遊戲公司，我替美術和行銷團隊開發廣告製作工具，從分鏡改稿、審片到每週交件統計，也負責部署、教學和維護。

自己做歷史短片《偷看底牌》時，我先和 AI 試剪一支，定下旁白節奏和字幕樣式，再把剪輯、字幕對位和混音交給 [Channel Studio](https://fagemx.github.io/cases/channel-studio/?via=creative#coldopen)。第一批做了 15 支母片，每支上架前我都會看一遍。

[企業工程](https://fagemx.github.io/) · [創意技術](https://fagemx.github.io/creative/) · [遊戲開發](https://fagemx.github.io/game-dev/)

## 團隊實際使用的系統

- **[片場工作檯](https://fagemx.github.io/cases/artbench/?via=fullstack#retake)**　設計師只想改第二段分鏡。重做時，第一段手調過的提示詞會保留下來，前後兩版也能切換比較。
- **[AD Growth](https://fagemx.github.io/cases/pgs-mis/?via=fde#rules)**　上週交過的廣告，這週補了三個尺寸，算幾件？週報先查首次合格交件日，把改稿和新交件分開。儀表板與 AI 助理讀取同一份快照。

## 個人專案

- **[knoome](https://fagemx.github.io/cases/knoome/?via=home#delivery)**　請生活助理 Bop 做比較頁、另附 Excel。如果只交了網頁，後端會標成「部分交付」，等兩份都到齊才結案。
- **[SentinelOps](https://fagemx.github.io/cases/sentinel-ops/?via=rd#results)**　測試 AI 助理什麼時候該提出變更。同一組 9 題各跑三輪，加入檢查後，多餘的提案從 14 張降到 4 張。模型仍可能引用正確紀錄卻填錯對象，這項檢查目前預設關閉。

## 開源專案與貢獻

[Okou（原 vm0）](https://github.com/okou-ai/okou/pulls?q=is%3Apr+author%3Afagemx+is%3Amerged) 已合併我提交的 18 筆 PR。其中一筆替用量 API 加入每日彙總。查整天可以直接讀總數，查下午兩點以後就回到明細，避免把上午的用量也算進來。[程式碼與測試 #2587](https://github.com/okou-ai/okou/pull/2587/files) · [兩筆資料試算](https://fagemx.github.io/cases/okou/?via=fullstack#boundary)

- [edda](https://github.com/fagemx/edda) · 用 Rust 記錄開發代理做過的決定，讓接手的代理能回查當時的理由。
- [Wusanto](https://github.com/fagemx/wusanto) · 先約定驗收指令，代理交件時在本機執行，通過才算完成。
- [ZeroField Studio](https://github.com/fagemx/ZeroField) · 編劇和導演在同一張分鏡表上改台詞、審運鏡，再交給 ComfyUI 出圖。
- [gstack-game](https://github.com/fagemx/gstack-game) · 給 Claude Code 的遊戲開發工具，從原型試玩、操作手感到修正後重測。
