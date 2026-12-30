# handoff 交接 — ORDO 共用工程

文件結構整理：2026-12-16（台灣時間）；各產品最後工程核對日期見各區段。本文件僅記錄當前接續資訊，不授權實作、合併、部署或資料操作。依 [文件規範](docs文件規範.md) 及 [AI 實作準則](ai實作準則.md) 維護；每輪以現行狀態覆寫相關區段，不追加流水帳。歷史見 [HISTORY](../HISTORY.md) 及 [本次整理前完整交接](https://github.com/changmonica02/ORDO-DOCS/blob/76614194830acd97a1ab82ce2149f717b79b6b0c/（必看）操作規範與流程/handoff交接.md)。

## 共用接續方式

各產品依工作狀態、最後核對日期、工程基準、部署與驗收基準、有效待辦、特殊限制維護；已完成成果僅保留接續有用的部分。按需要記錄本輪目標、優先順序、排除事項及完成條件。驗收區分通過／失敗／未執行／受阻／延後／不適用；延後說明依據，未知明示未核對，證據連結須對應版本與環境。舊證據僅供接續參考，不視為最新驗收。正式規格以連結引用。

前次工程核對（2026-12-16）僅確認各開發分支 HEAD、既有文件與近期歷史；本次僅整理文件，未重新查詢產品 HEAD、CI、部署或資料庫。採用最新正式規格，開工時記錄實際規格提交；舊核對不等於當前結果。原授權及停止狀態不變。

- [ORDO 與文件管理](#ordo)
- [NEXUS](#nexus)
- [FICTIO](#fictio)
- [Desktop Companion](#desktop-companion)
- [Sonus](#sonus)

<a id="ordo"></a>

## ORDO 與文件管理

**當前工作：** 維持統一文件庫及各獨立產品，依 [生態系規格](../ORDO/生態系規格.md) 與 [NEXUS 退役創作資料保護](../NEXUS/規格/產品規格.md#退役創作資料保護) 保護 ORDO 身分、非創作資料、共用附件及原始 Drive 素材。舊 NEXUS 創作測試資料已授權銷毀並退役，不擴張授權至 FICTIO。文件維護依文件規範；已完成本輪結構、引用及拆分文件整理，後續按需查核。

**合併制度稽核（2026-12-30）：** 已唯讀核對 Nexus、FICTIO、Sonus、Commons、ORDO-WEB 與 ORDO-DOCS 的合併設定，均允許 Squash 與 Merge Commit；除 Nexus 外亦允許 Rebase。自動刪除設定及分支保護現況尚未確認。ORDO-WEB 八個工作分支中五個已納入 develop 祖先歷史，另三個（engineering-detail-simplification、users-interface、engineering-interface）須比對內容；FICTIO 三個工作分支中 unified-character-table、world-map-sidebar 已納入祖先歷史，world-map-toolbars 領先 17 筆須核對；world-map-sidebar 另有 PR #3 須確認狀態。ORDO-DOCS 已合併 PR #1 的來源分支仍存在。清理前須核對交付、未整合成果與 PR，不因本次稽核自行刪除。Desktop Companion 尚待核對。本次未修改產品設定、分支或部署；依 AI 實作準則接續。

**共用阻礙：** 舊紀錄顯示 GitHub 分支保護寫入受限、NEXUS 自動刪除分支曾啟用；FICTIO、Desktop Companion 曾已停用，Sonus 尚待核對。接續相關工程前確認現況。Actions 歷史成品已依授權批次清理；尚未確認剩餘成品及配額是否解除阻礙。涉及封裝或清理時再查實際配額及可下載性；歷史數字見 HISTORY。依現行保存政策處理，保留最新必要安裝檔；待辦沿用 Issues 與本交接，不保留全部歷史驗收成品。

### ORDO 官方網站

**工作狀態：** 官網一般開發暫停；依授權接續中央開發資源與意見回饋。

**最後工程核對：** 2026-12-28，核對 Nexus、FICTIO、Sonus 回饋入口及中央程式，修正重複提交與狀態更新結果；中央回饋 Migration 已套用，固定 Preview 已回查 READY。

**工程基準：** [ORDO-WEB](https://github.com/changmonica02/ORDO-WEB) · `develop` · [96fd401](https://github.com/changmonica02/ORDO-WEB/commit/96fd401a05d7956a184de7da51ddb675bce33993)。

**部署基準：** [正式入口](https://ordo-web-sigma.vercel.app)；[固定 Preview](https://ordo-web-test.vercel.app) 2026-12-28 確認 READY 為 96fd401，尚未合併或更新正式網站。Vercel 專案 ordo-web。

**接續及驗收：** 四產品 SVG、品牌及主要入口已實作；實際瀏覽器、裝置、公開存取、入口及主題操作待驗。Git 持續性連結未確認；獨立產品頁、下載版本、真實展示素材、元件化及多語言暫緩。Sonus／桌寵圖標暫定。不自行續作、購買網域、更名或發布。

**回饋接續：** 共用表單及四個管理分頁已實作，文字回報使用中央帳號與管理權限。舊版 Web 單元測試 6 項曾通過，本輪未重跑；中央回饋 Migration 已套用（ledger 20261228000451，來源 20261217000000_ordo_feedback.sql）；RLS 已啟用，anon 無 RPC 執行權，authenticated 無直接讀取或新增權限，三個 RPC 已建立。真實登入、管理員與 Windows 實機驗收待完成。Nexus、FICTIO、Sonus 共用入口及 Sonus 明確確認文字送出已核對，桌寵維持停止狀態。部署、合併及資料庫操作須另行授權。

**開發資源接續：** 管理員 API 及介面已接入 GitHub／Vercel 有限範圍統計與 JSON 快照匯出；完整歷史、持久保存、計費用量、伺服器端唯讀憑證及實際驗證待完成。已隨 96fd401 部署固定 Preview；資源快照持久化尚未套用資料庫遷移。

<a id="nexus"></a>

## NEXUS
 
**主題改版接續：** 全域主題美學及新增主題契約見 [產品規格](../NEXUS/規格/產品規格.md#全域主題美學)。2026-12-26 在 develop 整合全域色票與實際／預覽選擇器，保留已確認美學、裝飾及經典字卡；工程契約見 [主題註冊規格](https://github.com/changmonica02/Nexus/blob/30676793f3f4659335382f1f8efe427b2a91cdea/docs/theme-registry.md)。隔離 Chromium fixture 已驗證手機／平板／桌面 14 款首頁（42 組）及字卡正反面（84 組），所有預覽跨主題切換的受測樣式無污染；正式建置產物使用隔離登入資料，透過偏好設定切換 14 款 × 3 尺寸（42 組）皆成功。這是工程檢查，尚非真實帳號、全頁面或實機驗收。

**工作狀態：** 2026-12-26，主題整合已提交 develop，未合併 Nexus main；完整回歸 8/8 工作群組通過。

**最後工程核對：** 2026-12-26，develop HEAD、快速 CI、固定測試站 Preview 部署及瀏覽器新版 CSS；正式資料庫未重新核對。

**工程基準：** [儲存庫](https://github.com/changmonica02/Nexus) · main 前次 [1a02a5f](https://github.com/changmonica02/Nexus/commit/1a02a5f391b39e31804773f02df90eaaae67d884) · develop [30676793](https://github.com/changmonica02/Nexus/commit/30676793f3f4659335382f1f8efe427b2a91cdea)，保留永久分支 · [固定 Preview](https://ordo-nexus-test.vercel.app) · [規格](../NEXUS/README.md)。

**部署與驗收基準：** [快速 CI](https://github.com/changmonica02/Nexus/actions/runs/51814637715) 通過；[完整回歸 #948](https://github.com/changmonica02/Nexus/actions/runs/51814741581) 8/8 工作群組通過（含跨瀏覽器、隔離資料庫與正式建置 PWA）。固定 Preview ordo-nexus-test.vercel.app 已由舊提交 7c276f5 改指 30676793 的 Vercel READY 部署；Vercel 授權存取回傳 HTTP 200 並確認新版 CSS（3hn-esjn3d0sc.css），保留部署登入保護。日後以 README 固定網址為準，勿另建近似名稱的網址；登入後首頁、字卡及各功能全站視覺仍待實際帳號驗收。先前 [PR #259](https://github.com/changmonica02/Nexus/pull/259) 已合併且 [完整回歸](https://github.com/changmonica02/Nexus/actions/runs/51735569378) 8/8 通過；前次確認 Production 為 [3a6ee3c](https://vercel.com/lalala16/nexus/2HQKLmHkEwPhCcF72mcEkNjCBQG6) READY。本輪未改正式站、資料庫或使用者資料。

**字典與測試接續：** 完整交換僅支援 V3；V1/V2 寫入 RPC 退役，保留既有人工審核資料及 review context。V3 預覽不寫入，確認後以交易套用；正式 ledger 已核對本輪七份 migration，最後兩份退役遷移已成功套用（ledger 20261224022722／20261224022726）。回查 V3 baseline、確認交易及 review context RPC 存在且 anon 無執行權。測試依功能分組，日常精簡檢查、發布完整回歸、大型效能手動執行；不因節省資源削弱資料完整性或權限驗證，未量測節省幅度。

**資料簿接續：** 一般資料整理取代帳密入口，不提供專用加密；既有加密保管庫保留，不遷移或刪除。資料簿使用 owner RLS 及 revision 防止舊版本覆寫。字典管理入口使用 ORDO 中央權限 RPC，相關測試已更新。

**待辦及驗收：**
- 字卡網路不穩時延後上傳、不影響作答；字典 catalog 第一義項及 Word 詞性、構詞舊文案、一般匯入容錯及 V3 真實操作驗收。Android Chrome／PWA、iPad Safari 朗讀、組字、觸控、離線冷啟動、Session 及真實跨裝置待驗。
- Life：小米手環連動規劃；歷史原支出關聯、跨期／提前／部分結算及撤銷、終止後不重生、手機財務子頁、同步、自訂欄位、標題、草稿及返回狀態待驗。舊隔離 PostgreSQL 與 Chromium 測試通過不代表最新真實帳號驗收；此前使用者將實機登入驗收延後、移出當次合併條件。
- 創作、筆記、文件、簡報、製譜及網頁功能已退役，世界地圖已移植 FICTIO，不重新移植；舊操作指紋及退役攔截須保留。

**資料與環境限制：** Preview 與 Production 曾共用 Supabase、瀏覽器本機資料獨立；帳密另有環境隔離，不將測試操作擴張為正式資料授權。正式週期收支 migration 20261214090000／100000／110000 曾套用（最後 ledger 20261214075416）；退役 migration 20261214120000／130000 已套用，12 筆 owner-scoped retired_creation tombstone、creative_type／character_data／novel_settings 欄位已移除，保護 assistant_blocks、共用附件、學習、筆記、帳號及原操作指紋。角色性格偏向 20261211211000 屬退役，不補跑。舊字典十份 B2 migration ledger 20261115054149，單例及例句約束 20261115091246／20261115073017／20261115073539；部分舊 SQL 與 ledger 不一致。核對實際 schema、RPC、權限及備份，不盲目補跑。財務回復須保留原事件、金流及新異動。詳見 [原架構](https://github.com/changmonica02/Nexus/blob/0b946681f2916e0d471463fe42fd14e7c986538b/docs/ARCHITECTURE.md) 與 [Life 遷移紀錄](https://github.com/changmonica02/Nexus/blob/0b946681f2916e0d471463fe42fd14e7c986538b/docs/life-release/production-migration-20261129.md)。

<a id="fictio"></a>

## FICTIO

**工作狀態：** 開發接續，限本輪授權。

**最後工程核對：** 2026-12-17，依五張參考圖更新數學範例的版面、公式和標記，已提交開發分支並核對差異。既有函數圖編輯、幾何節點與標記操作保留，iPad 實機待驗。

**工程基準：** [儲存庫](https://github.com/changmonica02/ORDO-FICTIO) · `develop` [f81acd4](https://github.com/changmonica02/ORDO-FICTIO/commit/f81acd41d319d97bd5bd65b3d17ec054b1c3b32b)（五頁數學範例，規格基準 ORDO-DOCS 4b1609c 與 12-17 參考圖） · [Draft PR #2](https://github.com/changmonica02/ORDO-FICTIO/pull/2) · [固定 Preview](https://ordo-fictio-test.vercel.app) · [規格](../FICTIO/README.md)。

**部署與驗收基準：** 2026-12-17 依授權手動部署 `e23d639` 至 [固定 Preview](https://ordo-fictio-test.vercel.app)，Vercel READY，固定網址已回查指向該版本。該預覽提交的開發分支快速 [CI](https://github.com/changmonica02/ORDO-FICTIO/actions/runs/49995959531) 通過（型別／語法檢查、建置、單元測試；瀏覽器步驟按規則略過）。完整瀏覽器回歸及實機驗收待完成。未合併 main、未部署 Production；未授權正式拆分、OAuth 正式發布或遠端資料刪除。

**接續成果及相容性：** 角色卡依正式規格核對；Drive 持久綁定、版本衝突、草稿、快取、素材集與圖片 File ID 引用已接線，舊 Asset ID 唯讀相容，不寫集中索引或導入 Supabase 私人圖片索引。私人影音串流及音樂元件已接線，實機待驗，不再列為尚未實作。小說、世界觀、資源庫、公開角色卡與匿名資訊頁部分實作。筆記與簡報獨立工作區、可編輯公式、表格、圖表、手繪及五頁數學範例已有實作；最新排版與預覽成果仍須按正式規格核對。

**待辦及驗收：**
- 幾何編輯：P0/P1 及多選、對齊、群組已接線，保留既有資料契約和復原／重做儲存入口；25 項相關測試通過，最新 [草稿 PR 快速 CI](https://github.com/changmonica02/ORDO-FICTIO/actions/runs/49995966297) 通過。本輪 Chromium 已驗證指標縮放、吸附選單、圖層操作、站內刪除確認與窄幅觸控；仍需驗收 iPad 實機、真實 Drive 跨裝置同步、復原／重做與讀取舊圖形。旋轉及非等比例變換後的特殊路徑使用取樣輪廓，曲線交點與任意位置吸附以取樣近似，須驗證極端縮放精度。固定 Preview 目前仍為 e23d639。

- 筆記：側欄四種開合狀態、縮放後的紙面和捲動位置已在桌面與窄幅 Chromium 驗證，iPad 實機待驗；固定紙面比例、文字自動寬度、共用色盤及講義成果；依最新規格移除段落縮排、局部行距、段後間距專用控制與屬性，維持函數圖像。簡報依獨立工作區規格接續。
- 三階段改版（全站、角色卡、世界觀）依個別授權；角色卡多欄位、標題、縮放、主題、快捷鍵、拖曳、手機頂底欄、平板手勢、OC／D&D／CoC 模板及雷達標籤獨立字級待驗；平板側欄不改、不新增符合內容高度。公式與表格重構尚未授權，保留現行功能；舊統計表格、重複包裝及世界觀轉換先核對依賴。
- 世界觀自然工具、河流、縮圖與快照效能待接續；人文政治體／行政區／文化／宗教暫緩，球體／二十面體投影、海岸頂點、湖泊、六角地圖、局部高解析度待確認，不任意改核心演算法。
- 完整 Chromium／WebKit、新版實機及真實 ORDO／Drive 雙裝置授權、權杖更新／撤權、衝突／草稿復原、Picker／外部異動、原圖與垃圾桶、影音純音訊及跨裝置、衣櫃、小說返回、匿名發布／更新／撤權、資源庫權限待驗。舊 ETag 探測缺 ETag，測試檔已清除；依 Drive 規格驗證，不擴張權限。

**資料與發布限制：** 截至 12-07 舊創作測試資料可捨棄，不要求舊格式遷移，不等於授權刪除遠端資料；保護 ORDO 身分、其他產品、原 Drive 綁定及素材。公開角色卡／資源庫 migration 歷史已登錄，持久綁定與舊版解除保護曾套用 Preview，正式 ledger 待核對。OAuth 曾為 External／Testing、drive.appdata／drive.file、更新權杖七天、測試者上限 100；正式品牌／網域、法律公告、營運者資訊待確認，既有 Preview 回呼及憑證不重做。

<a id="desktop-companion"></a>

## Desktop Companion

**工作狀態：已停止，待重新授權。**

**最後工程核對：** 2026-12-16，開發分支 HEAD；封裝與部署未重新核對。

**工程基準：** [儲存庫](https://github.com/changmonica02/desktop-companion) · `develop` [00f61c9](https://github.com/changmonica02/desktop-companion/commit/00f61c920056861bf1a1a03dedaac6b51dd591c4)（12-16 回查） · [Draft PR #1](https://github.com/changmonica02/desktop-companion/pull/1) · [固定 Preview](https://ordo-creator-studio-test.vercel.app) · [規格](../Desktop-Companion/README.md)。

**部署與封裝基準：** 舊 Preview a5c90ae 曾受登入保護；最新部署未核對。12-14 曾保留並下載驗證 075606c 的 [Electron x64](https://github.com/changmonica02/desktop-companion/actions/runs/47464584201/artifacts/15907513893) 與 [Tauri x64](https://github.com/changmonica02/desktop-companion/actions/runs/47464584201/artifacts/15909341097)，原記錄 12-19 上午到期；接續時核對可下載性。封裝 CI 12-14 已改手動指定架構及保存天數。

**相容基準：** 既有專案與晚安水獺 1.0.0 相容性曾驗證；保持既有資料與商品相容。

| 優先 | 未完成事項（不自動授權） |
| --- | --- |
| P0 | 跨工作區物件選取、取消操作、刪除影響及跨區修正。 |
| P1 | 角色局部外觀覆寫與引用查詢；動畫軌道屬性／時間軸及引用；手勢、待機、鍵盤與綜合反應進階設定及區域、狀態、音訊引用導覽。 |
| P2 | 活動狀態、外觀型態及內部數值分組；個別復原、有效規則即時檢視及舊規則判定紀錄；商品多筆錯誤／警告定位。 |

**待驗：** 多層引用返回及刪除、規則命名／停用／試播、逐格圖片排序觸控、取消／結束復原原因、特殊變換及商品錯誤定位；舊專案修改→儲存→重開→新品封裝。桌面與實體平板拖曳、收合、掛點、影格、虛擬鍵盤及捲動；Photoshop、Clip Studio Paint、Procreate、愛筆思、Krita 實際輸出。舊 PSD 31 項單元測試及 Chromium、GIMP 3.0.4 輸出曾通過，非新版完整驗收。Windows Player 安裝升級、全域鍵盤、音訊、透明穿透、狀態復原及長時間資源量測；Live2D 合法模型完整製作流程。獨立型態及養成引擎未定案，不擴充；維持 Draft，不自行合併或發布。

<a id="sonus"></a>

## Sonus

**工作狀態：** M0 開發接續，限本輪授權。

**最後工程核對：** 2026-12-17，回饋程式與開發分支提交；安裝、部署與 CI 未重新核對。

**工程基準：** [私人儲存庫](https://github.com/changmonica02/sonus) · `develop` [1e1d246](https://github.com/changmonica02/sonus/commit/1e1d246be2728fbaaad46ddbe740eb286f8dce5d)（12-16 回查） · main 保存上游基準 bd44ed6；[固定 Preview](https://ordo-sonus-test.vercel.app)／[介面驗收](https://ordo-sonus-test.vercel.app/preview.html) · [規格](../Sonus/README.md)。Vercel 建置根目錄 web/，原始 Git 備份 Sonus-M0.zip 內 Sonus-M0.bundle。

**部署基準：** 最新 Preview、CI 及 Git 連線未重新核對；12-16 歷史記載緊湊化面板已提交、Preview 當時仍為前版。不得將前版部署視為最新版。M0 未合併。

**回饋接續：** 沿用原有問題標記及紀錄，新增明確確認後送出文字至中央管理中心，音訊保留本機。回饋單元測試 3 項通過，Windows 實機及中央服務尚待驗收。

**接續事項：** 近期重點為介面直覺性、緊湊配置、深色文字可讀性、首次啟動、遊戲快捷鍵、終端機隱藏；需以最新版核對實際成果。翻譯延遲等技術問題依使用者優先順序後續處理。

**安裝交付：** 12-14 Windows Server 2022 曾通過 56 項單元測試、封裝、安裝、重裝、解除安裝及測試資料保留；部分 Inno Setup 訊息回退英文。早期 Actions 配額及草稿上傳失敗已被後續 HISTORY 記錄的 [成功 CI](https://github.com/changmonica02/sonus/actions/runs/49229158908) 與 [私人 Release 草稿](https://github.com/changmonica02/sonus/releases/tag/untagged-2aa4787cdc1c44bb07b5) 取代；0.2.0 安裝檔及 SHA-256 已曾上傳，當前可下載性與最新版封裝待核對，不宣稱正式發布。

**待驗：** Windows 11 真實安裝及跨版本升級、WebView2、首次啟動及真實模型快取／下載、RTX 5070 CUDA、WASAPI／指定應用程式／Chrome、Ollama 與其他後端、遊戲快捷鍵、字幕拖曳／透明／穿透、多螢幕及實體行動裝置配對；問題紀錄、更新及回復、面板操作與主題。舊 Linux／Chromium 使用替代翻譯事件，tiny CPU 合成語音曾辨識日英但日文有錯字，不代表真實 GPU 或新版通過。合併前完成適用實機及最新完整回歸；訓練、手機原生 App、雙向語音、完整雲端 GPU 不納入 M0。



## Commons

**最後工程核對：** 2026-12-30，僅核對 GitHub 分支及 develop HEAD，未重新驗證 CI、部署或資料庫。

**工程基準：** [儲存庫](https://github.com/changmonica02/Commons) · develop [fd011a2](https://github.com/changmonica02/Commons/commit/fd011a228789badd599f003057e4c471094b9412)，M5.1 獨立資源與資料庫路由提交；遠端僅 main、develop。固定 Preview：https://ordo-commons-test.vercel.app；實際部署 SHA 與驗收結果待核對。後續依 [生態系規格](../ORDO/生態系規格.md) 及使用者授權接續。
