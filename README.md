## 陳凱法 · AI 應用工程師

我從 2023 年起開發 AI 應用。2025 年 9 月加入遊戲公司後，我和設計師一起改進廣告製作流程，負責工具的前後端開發、部署和教學。

以前，設計師得逐一處理素材。後來，**約 7 位設計師**能自己用 [AdFactory](https://fagemx.github.io/cases/adfactory/?via=home) 從文案做出第一版粗剪，看完整支廣告再決定要改哪一鏡。

在分鏡工具 [片場工作檯](https://fagemx.github.io/cases/artbench/?via=fullstack#architecture) 裡，我讓設計師可以逐鏡選回舊稿，其他修改都能保留。12 週內，**5 位設計師**用它處理了 108 筆廣告需求。

2026 年 7 月到 12 月，交件平台 [AD Growth](https://fagemx.github.io/cases/pgs-mis/?via=fde) 由我一人開發和維護。我和主管確認哪些改稿要算新交件，用 Python 和 PostgreSQL 整合 5 款遊戲的製作表。**兩位主管**用它查交件和費用。AI 助理透過唯讀 MCP 查詢，和儀表板共用[同一份資料快照](https://fagemx.github.io/cases/pgs-mis/?via=fde#pipeline)。

[作品集](https://fagemx.github.io/) · [AI 研發](https://fagemx.github.io/rd/) · [企業導入](https://fagemx.github.io/fde/) · [English](https://fagemx.github.io/en/)

### 參與 Okou 開發 · [18 筆合併 PR](https://github.com/okou-ai/okou/pulls?q=is%3Apr+author%3Afagemx+is%3Amerged)

我用[兩個 LEFT JOIN](https://github.com/okou-ai/okou/pull/2501/files) 把任務清單的查詢從最多三次減到一次，缺少代理名稱的任務也會保留。

修改用量報表時，[維護者提醒我](https://github.com/okou-ai/okou/pull/2587#issuecomment-3866200019)，兩次查詢結果相同，也可能是重算了兩次。[我改了測試](https://github.com/okou-ai/okou/pull/2587/commits/cde3477128a2d0bcc1056e4359cb5d7106977099)，確認報表真的寫進快取。[我的回覆](https://github.com/okou-ai/okou/pull/2587#issuecomment-3866206265)

### 個人專案與測試

- **Studio Hub · Go、PostgreSQL**　團隊共用影片生成點數。我把預扣點數和建立任務放進[同一筆交易](https://github.com/fagemx/studio-hub-demo/blob/059f6b987b81837a999d430464b9e78152350c7b/internal/engine/service.go#L503-L681)，[任務沒建成就不扣點](https://github.com/fagemx/studio-hub-demo/blob/059f6b987b81837a999d430464b9e78152350c7b/internal/engine/reservation_approval_test.go#L144-L198)。[同時送出 50 筆請求](https://github.com/fagemx/studio-hub-demo/blob/059f6b987b81837a999d430464b9e78152350c7b/internal/billing/service_test.go#L70-L159)時，餘額和帳本也對得上。<br>以前，重送已退款的任務還會收到「已排隊」通知。我改成[只有新任務入列才通知](https://github.com/fagemx/studio-hub-demo/pull/2)。
- **SentinelOps · Python、FastAPI**　測試時，重啟後的封鎖清單空了，核准紀錄卻還在。[分開重啟資料庫和應用程式](https://github.com/fagemx/sentinel-ops-demo/blob/886af992589f1e40d3891d2c92b322cf01669ed5/docs/restart.md)後，才發現應用程式每次啟動都會把設定改回預設值。現在只補缺少的設定。<br>在 AI 助理的[開單測試](https://github.com/fagemx/sentinel-ops-demo/blob/886af992589f1e40d3891d2c92b322cf01669ed5/README.md?plain=1#L7-L21)裡，新規則把多開的變更單從 14 張減到 4 張，卻[連續三輪放過填錯設備的提案](https://fagemx.github.io/cases/sentinel-ops/?via=rd#guard)，所以仍預設關閉。
- **[ZeroField](https://fagemx.github.io/cases/zerofield/#merge) · Python**　編劇改了台詞，導演還能採用 AI 的運鏡建議。我把整頁的版本檢查改成[逐格比對](https://github.com/fagemx/ZeroField/commit/4ad9aa2ad9f9f3202a4b081f808600e0764a22c7)，[改到同一格](https://github.com/fagemx/ZeroField/blob/61fe3c212807288e4b5100559284bbed26886bdb/tests/test_table_proposals.py#L72-L92)才請人選。

我和 Claude Code、Codex 協作開發，自己審查程式、驗收結果。我把審查方法整理成 [Arch Skill](https://github.com/fagemx/arch-skill-public/blob/main/README.zh-TW.md)，附上[訂單重送的審查範例](https://github.com/fagemx/arch-skill-public/tree/main/evals/retry-review)。

[模型微調與採用評估](https://github.com/fagemx/character-runtime-demo/blob/main/EVALUATION.md) · [edda 決策檢索評測](https://github.com/fagemx/edda/tree/main/evals/recall)
