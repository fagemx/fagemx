# Kai Chen · AI 應用工程師

我在遊戲公司負責 AI 廣告製作工具和交件平台的前後端開發，也負責部署、教學和維護。設計師可以逐鏡改稿，主管能查每週交件量和影片成本。

開源 AI 代理平台 **Okou** 已合併我提交的 [18 筆 PR](https://github.com/okou-ai/okou/pulls?q=is%3Apr+author%3Afagemx+is%3Amerged)。其中一筆把任務清單從最多三次資料庫查詢改成[一次查完](https://fagemx.github.io/cases/okou/?via=fullstack#joins)，缺少代理名稱的紀錄也會保留。

[作品集](https://fagemx.github.io/) · [企業導入](https://fagemx.github.io/fde/) · [AI 研發](https://fagemx.github.io/rd/) · [全端開發](https://fagemx.github.io/fullstack/) · [English](https://fagemx.github.io/en/)

## 團隊實際使用的系統

- **[AD Growth](https://fagemx.github.io/cases/pgs-mis/?via=fde#migration) · Python、PostgreSQL、MCP**　和主管確認哪些改稿不算新交件，把規則寫進週報。儀表板和 AI 助理共用同一份資料快照。切換報表流程前，逐一比對新舊系統輸出的 24 份 CSV，排除路徑和執行時間後，內容全部一致。
- **[AdFactory](https://fagemx.github.io/cases/adfactory/?via=home#review) 與 [片場工作檯](https://fagemx.github.io/cases/artbench/?via=fullstack#retake) · 影片製作與審片**　設計師可以單獨重做一段分鏡，保留其他段落的手改稿。審片時圈出的修改意見跟著鏡頭走，前一鏡剪短了，標記仍指向原本的動作。

## Arch Skill · 設計審查與測試驗收

[ZeroField](https://github.com/fagemx/ZeroField) 曾把劇本裡的動作和對白併進場名。修正後，再把舊版解析函式載回來跑一次，[新增的 5 個測試全都失敗](https://github.com/fagemx/ZeroField/blob/61fe3c212807288e4b5100559284bbed26886bdb/docs/verification/spec16a-r16-c1/c1-independent-recheck.md?plain=1#L31-L47)。這樣才知道，測試確實抓得到當初的錯。

後來我把這些審查和驗收步驟整理成 **[Arch Skill](https://github.com/fagemx/arch-skill-public)**。其中一道練習取材自影片製作流程。伺服器已經預留點數，網頁卻逾時了。使用者再送一次，後端怎麼認出是同一筆訂單？[中文說明](https://github.com/fagemx/arch-skill-public/blob/main/README.zh-TW.md) · [影片訂單重送的審查範例](https://github.com/fagemx/arch-skill-public/tree/main/evals/retry-review)

## 個人專案與測試

| 專案 | 可以驗證什麼 |
| --- | --- |
| [Studio Hub](https://github.com/fagemx/studio-hub-demo) · Go、PostgreSQL | 影片生成任務共用 100 點。同時送出 50 筆請求，每筆要預留 7 點，14 筆成功、36 筆餘額不足，[帳本和錢包都剩 2 點](https://github.com/fagemx/studio-hub-demo/blob/main/internal/billing/service_test.go)。 |
| [SentinelOps](https://github.com/fagemx/sentinel-ops-demo) · Python、FastAPI | 用 9 道維運問題測本機模型，每題跑 3 輪。加入檢查後，多餘提案從 14 張降到 4 張。助理仍會把變更對象填錯，因此[預設關閉這組規則](https://fagemx.github.io/cases/sentinel-ops/?via=rd#results)。 |
| [Character Runtime](https://github.com/fagemx/character-runtime-demo) · Python | 互動故事裡的修錶師太早說出謎底。[兩輪離線對話](https://github.com/fagemx/character-runtime-demo/blob/main/demo.py)示範怎麼分開處理「角色知道了什麼」和「玩家找到了什麼」。 |

**其他作品**　[生活助理 knoome](https://fagemx.github.io/cases/knoome/?via=home#delivery) · [《偷看底牌》短片製作](https://fagemx.github.io/cases/channel-studio/?via=creative#coldopen) · [創意技術](https://fagemx.github.io/creative/) · [遊戲開發](https://fagemx.github.io/game-dev/)

**開發工具**　[edda 決策紀錄](https://github.com/fagemx/edda) · [Wusanto 交件驗收](https://github.com/fagemx/wusanto) · [gstack-game 遊戲開發](https://github.com/fagemx/gstack-game)
