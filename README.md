## 陳凱法 · AI 應用工程師

我在遊戲公司負責廣告製作工具的前後端開發、部署、教學和維護。**約 7 位設計師**用 [AdFactory](https://fagemx.github.io/cases/adfactory/?via=home) 從文案做到第一版粗剪。我也在 [片場工作檯](https://fagemx.github.io/cases/artbench/?via=fullstack#architecture) 加入版本管理，讓設計師能逐鏡選回舊稿。

交件平台 [AD Growth](https://fagemx.github.io/cases/pgs-mis/?via=fde) 由我一人負責開發。我和主管確認計件規則，用 Python、PostgreSQL 整合 **5 款遊戲** 的製作表。兩位主管曾用它查交件和費用。AI 助理透過唯讀 MCP 查詢，和儀表板共用[同一份資料快照](https://fagemx.github.io/cases/pgs-mis/?via=fde#pipeline)。

[作品集](https://fagemx.github.io/) · [AI 研發](https://fagemx.github.io/rd/) · [企業導入](https://fagemx.github.io/fde/) · [English](https://fagemx.github.io/en/)

### 參與 Okou 開發 · [18 筆合併 PR](https://github.com/okou-ai/okou/pulls?q=is%3Apr+author%3Afagemx+is%3Amerged)

我用[兩個 LEFT JOIN](https://github.com/okou-ai/okou/pull/2501/files) 把任務清單的查詢從最多三次減到一次，缺少代理名稱的任務也會保留。

修改用量報表時，[維護者提醒我](https://github.com/okou-ai/okou/pull/2587#issuecomment-3866200019)，兩次查詢結果相同，也可能是重算了兩次。[我改了測試](https://github.com/okou-ai/okou/pull/2587/commits/cde3477128a2d0bcc1056e4359cb5d7106977099)，確認報表真的寫進快取。[我的回覆](https://github.com/okou-ai/okou/pull/2587#issuecomment-3866206265)

### 個人專案與測試

- **Studio Hub · Go、PostgreSQL**　團隊共用一筆影片生成點數。我把預扣點數和建立任務放進[同一筆交易](https://github.com/fagemx/studio-hub-demo/blob/5bf1b1a74592c868f092a2e1bca895f2b4b4e6a2/internal/engine/service.go#L503-L670)，[任務沒建成就不扣點](https://github.com/fagemx/studio-hub-demo/blob/5bf1b1a74592c868f092a2e1bca895f2b4b4e6a2/internal/engine/reservation_approval_test.go#L144-L196)。測試時，我對同一個帳戶[同時送出 50 筆請求](https://github.com/fagemx/studio-hub-demo/blob/5bf1b1a74592c868f092a2e1bca895f2b4b4e6a2/internal/billing/service_test.go#L70-L159)，確認餘額不會透支，帳本也對得上。
- **SentinelOps · Python、FastAPI**　我試過讓 AI 維運助理在開單前，先確認使用者有沒有要求變更。[本機測試](https://github.com/fagemx/sentinel-ops-demo/blob/39135a6b62db03b465ec513ee1f7c54f19c45611/README.md?plain=1#L7-L21)裡，多開的單從 14 張降到 4 張。但我逐筆核對時發現，使用者指定的是 A，助理卻[連續三輪都填了日誌裡的 B](https://fagemx.github.io/cases/sentinel-ops/?via=rd#guard)。這條規則仍預設關閉。
- **[ZeroField](https://fagemx.github.io/cases/zerofield/#merge) · Python**　編劇改了台詞，導演還能採用 AI 的運鏡建議。我把整頁的版本檢查改成[逐格比對](https://github.com/fagemx/ZeroField/commit/4ad9aa2ad9f9f3202a4b081f808600e0764a22c7)，[改到同一格](https://github.com/fagemx/ZeroField/blob/61fe3c212807288e4b5100559284bbed26886bdb/tests/test_table_proposals.py#L72-L92)才請人選。

我和 Claude Code、Codex 協作開發，自己審查程式、驗收結果。我把審查方法整理成 [Arch Skill](https://github.com/fagemx/arch-skill-public/blob/main/README.zh-TW.md)，附上[訂單重送的審查範例](https://github.com/fagemx/arch-skill-public/tree/main/evals/retry-review)。

[模型微調與採用評估](https://github.com/fagemx/character-runtime-demo/blob/main/EVALUATION.md) · [edda 決策檢索評測](https://github.com/fagemx/edda/tree/main/evals/recall)
