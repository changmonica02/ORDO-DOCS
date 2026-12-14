# handoff 交接 — ORDO 共用工程

更新：2026-12-14（台灣時間）。依 [docs文件規範](docs文件規範.md) 及 [ai實作準則](ai實作準則.md) 維護。本文件記錄工程現況與接續資訊，不新增實作、合併或發布授權。歷史見 [HISTORY](../HISTORY.md)；[整理前固定版本](https://github.com/changmonica02/ORDO-DOCS/blob/c358b84ff26a95b5a151ed78e551bf598cff4ce4/HANDOFF.md)。

## 共用交接須知與格式

每輪交付或明確停止、授權變更時，**以現行狀態覆寫相關產品區段，不按輪次追加交接章節。** 先核對遠端、既有狀態及本輪證據；更新唯一有效接續基準、按功能整合成果與驗收、移除已完成或失效的待辦及被取代的操作指令。未完成、失敗、受阻、暫緩、凍結及未解除的授權限制持續保留；舊證據若仍有效，明示其提交、環境及適用範圍，不將其視為新版驗收。重要歷史成果依 HISTORY 格式記錄，詳細排查、舊部署與歷次驗收以固定 Git 版本、PR 或 CI 連結追溯，不另存歷史交接文件。正式規格以連結引用，避免平行正文。

| 區段 | 必要資訊 |
| --- | --- |
| 接續基準與授權 | 個別更新日期（台灣時間）、工程狀態、儲存庫、程式與 ORDO-DOCS 規格提交、分支、PR、適用 Preview／環境及授權界線。 |
| 本輪工作 | 確認目標、優先順序、排除事項、特殊限制、相關規格與完成條件。 |
| 已交付 | 實際成果、提交／PR、重要決策與影響。 |
| 剩餘工作 | 本輪缺口、後續已確認待辦分列；依需要提供依賴、規格及接續方法。 |
| 驗收 | 交付層級、驗收項目、狀態、對應提交／環境、條件、結果及證據連結；區分模擬與真實驗收。 |
| 阻礙與待確認 | 阻礙、影響、必要人工操作或授權、暫緩／凍結事項及可接續工作。 |

驗收狀態：通過／失敗／未執行／受阻／延後／不適用。延後記錄依據，未知資料明示未核對。依實際需要使用表格或段落；既有區段於相關工程更新時依上述覆寫規則統一；交付前核對是否仍有過時指令、重複待辦或互相矛盾的狀態，不為排版刪除有效資訊。

**永久開發分支制度（2026-12-10）**：依 [AI 實作準則](ai實作準則.md#分支測試與發布)。NEXUS `develop`（自 main `316c2e3` 建立，CI `11179d3`（2026-12-11 精簡；前基準 `9d3e9e1`）、停用自動部署 `bf4af92`），固定 Preview [ordo-nexus-test.vercel.app](https://ordo-nexus-test.vercel.app) 最近已核對為 READY 的 `be6d2f0`；NEXUS 已完成 #246 合併、同步及正式部署；FICTIO 沿用原分支與固定網址，CI `d61fe5e`；Desktop Companion 沿用 `feature/m0-technical-foundation`，CI `30ceaa0`，固定 Preview [ordo-creator-studio-test.vercel.app](https://ordo-creator-studio-test.vercel.app) 指向 `a5c90ae`。NEXUS 最新完整 CI 通過，FICTIO 與 Desktop Companion 的個別現況見下方。NEXUS 自動刪除分支仍啟用；FICTIO、Desktop Companion 已停用。GitHub 管理權限限制阻礙分支保護設定。NEXUS Vercel Supabase 變數僅配置 Production，Preview 帳號與資料隔離尚未完成；Creator Studio 與 NEXUS 保留現有登入保護。Player 工程停止狀態不因本次 CI 設定而解除。

## 索引

- [ORDO 與文件管理](#ordo)
- [NEXUS](#nexus)
- [FICTIO](#fictio)
- [Desktop Companion](#desktop-companion)
- [Sonus](#sonus)

<a id="ordo"></a>

## ORDO 與文件管理

個別區段最後工程更新：2026-12-14（台灣時間）；官網本輪暫告一段落。既有產品拆分及其他工程授權不變。

### 接續基準
- 文件庫 [ORDO-DOCS](https://github.com/changmonica02/ORDO-DOCS) main；整理前基準 c358b84ff26a95b5a151ed78e551bf598cff4ce4。產品規格見各產品索引；跨產品決策見 [生態系規格](../ORDO/生態系規格.md)、[拆分與遷移](../ORDO/產品拆分與遷移.md)。
- FICTIO 已整合為八份文件，地圖補充及研究已歸入 [世界觀](../FICTIO/規格/世界觀.md)、歷史與來源；Desktop Companion 已完成 Creator Studio／Player 分離及 PSD 整合；生活已按功能重整；仍須核對其他 NEXUS 規格，全面排除文件中的技術架構、工程狀態及重複歷史，核對需求與相對連結。來源索引保留根目錄 [SOURCES](../SOURCES.md)；文件規範、AI 實作準則與交接集中於本資料夾。其他架構建議尚未確認或執行。已獲授權先移除確認收錄的重複規格及歷史截圖；其餘待完整性與依賴稽核後處理。
- 保留既有 ORDO 身分、非創作資料、共用附件及原始 Drive 素材。舊 NEXUS 創作測試資料已依明確授權銷毀並正式退役；FICTIO 本身的正式發布、資料操作及完整實機驗收仍依各自授權與驗收條件，不得將 NEXUS 的授權擴張至 FICTIO。

- 2026-12-14 已依授權清理 GitHub Actions 歷史成品。Desktop Companion 移除 45 份已被取代的封裝（3,995,614,366 bytes），由 47 份降至 2 份。保留 [Electron x64](https://github.com/changmonica02/desktop-companion/actions/runs/47464584201/artifacts/15907513893) 與 [Tauri x64](https://github.com/changmonica02/desktop-companion/actions/runs/47464584201/artifacts/15909341097)，兩份均對應成功執行的提交 `075606c`，已實際下載並通過 ZIP 完整性檢查，合計 168,684,398 bytes，台灣時間 2026-12-19 上午到期。Windows 實機驗收沿用既有待辦。
- NEXUS 首輪移除 54 份可重建的 `nexus-map-core`（884,363,928 bytes）。第二輪依使用者確認清理剩餘的歷史自動化驗收、診斷成品及可重建地圖預覽。API 核對移除 1,313 份、1,168,782,392 bytes，剩下 20 份歷史成品（51,819,099 bytes）受瀏覽器網址政策限制，另有 13 份後續 CI 成品保留。未完成事項仍依原 Issues、Handoff 與正式規格追蹤，後續依最新版本重新驗收。GitHub Billing 回查仍為 0.5 GB／0.5 GB。受阻的執行紀錄 [43677308021](https://github.com/changmonica02/Nexus/actions/runs/43677308021)、[43575655683](https://github.com/changmonica02/Nexus/actions/runs/43575655683)、[43573578511](https://github.com/changmonica02/Nexus/actions/runs/43573578511)、[43555573128](https://github.com/changmonica02/Nexus/actions/runs/43555573128)、[43377568683](https://github.com/changmonica02/Nexus/actions/runs/43377568683)、[43371312866](https://github.com/changmonica02/Nexus/actions/runs/43371312866)、[43367015681](https://github.com/changmonica02/Nexus/actions/runs/43367015681)、[43169506447](https://github.com/changmonica02/Nexus/actions/runs/43169506447)、[43167676146](https://github.com/changmonica02/Nexus/actions/runs/43167676146)、[43168117096](https://github.com/changmonica02/Nexus/actions/runs/43168117096)。ORDO-FICTIO、Sonus、ORDO-WEB 與 ORDO-DOCS 在首輪清理前後均為 0 份。
- API 確認共移除 99 份、4,879,978,294 bytes。清理前後的 [GitHub Billing](https://github.com/settings/billing) 仍顯示 Actions 儲存 0.5 GB／0.5 GB。Sonus Windows 成品上傳仍待配額恢復後驗證。本輪無新增或重跑 Workflow。

### ORDO 官網
- 接續基準：[ORDO-WEB](https://github.com/changmonica02/ORDO-WEB)（私人庫），永久開發分支 `develop`，正式分支 `main`；Vercel Hobby 專案 `ordo-web`。正式入口 [ordo-web-sigma.vercel.app](https://ordo-web-sigma.vercel.app)，初始提交 `984aeb9`；固定 Preview [ordo-web-test.vercel.app](https://ordo-web-test.vercel.app)，最新提交 [41d6e0a](https://github.com/changmonica02/ORDO-WEB/commit/41d6e0ae25da9ad9f8842ef01d23f074f9f23604)，[部署紀錄](https://vercel.com/lalala16/ordo-web/ordo-jylryuwml-lalala16-vercel-app)。Vercel 已回報 READY 及固定 Preview 別名正常；未合併 main 或更新正式網站。
- 已交付：輕量 HTML／CSS／SVG 首頁、確認的母品牌標誌及 favicon、四產品識別與功能示意、正式 NEXUS／FICTIO 網頁入口、未發布安裝檔提示、主題切換與記憶、響應式版面及頁尾。規格見 [生態系規格](../ORDO/生態系規格.md#ordo-官方網站)。未修改任何旗下產品或資料庫。
- 驗收：建置及 Preview 綁定通過；實際瀏覽器、各裝置與主題操作、公開存取及入口完整驗收未執行。產品展示為 SVG 示意而非截圖，FICTIO 色碼依截圖近似，Sonus／桌寵識別暫定。
- 剩餘及暫緩：實際畫面驗收、Git 持續性連結尚未確認（手動 Git 來源部署已成功）、獨立產品頁、正式安裝檔與版本資訊、真實展示素材、元件化與多語言等。使用者指示先維持現況；不自動續作、合併、正式發布、購買網域或更名。日常部署採授權後手動 Preview，避免推送自動部署。

<a id="nexus"></a>

## NEXUS

最後工程更新為 2026-12-14（台灣時間）。週期收支與 NEXUS 創作退役已合併、套用正式資料庫並部署；後續實機驗收尚未執行。

### 接續基準與交付
- 週期收支原驗證基準為 [be6d2f0](https://github.com/changmonica02/Nexus/commit/be6d2f0711933a177dcb7bc19d18e47cbd222501)，起點為 [22b1a8c](https://github.com/changmonica02/Nexus/commit/22b1a8c685d821bcee493ef1d3761f34f377c9ec)。本輪規格基準為 ORDO-DOCS `fcc9b19`。固定 [Preview](https://ordo-nexus-test.vercel.app/) 已部署 `be6d2f0`，Vercel READY、別名已回讀確認；使用者回報可接受並授權合併。
- 已接通共同分攤雙向收付款、部分與預先結算、餘額調整、撤銷、單人及多人自動補登、計費方式顯示與同一方案內雙向轉換。舊分攤可續結，帳務保存原期費用與本人負擔，統計依個人費用、代收代付與現金流呈現。
- 資料庫沿用 `life_finance_records` 與既有工作區 RPC。移除待套用遷移中的舊方案整批轉換，後續遷移驗證期別、異動、實際金流及舊條件保存。自動補登以同一版本及期別重用工作區操作識別碼，兩台離線測試裝置可各自完成同步。已保存的新異動須連同原事件與金流保留，回復前須先核對資料與客戶端相容性。
- [儲存庫](https://github.com/changmonica02/Nexus)；Life V3 [PR #244](https://github.com/changmonica02/Nexus/pull/244) 已合併，合併提交 5982df3de06c342b51ad65294a60a3e537ae5131。前序 #241、#242、#243 均已合併，不重啟舊分支或舊功能凍結。文件清理 [PR #245](https://github.com/changmonica02/Nexus/pull/245) 已獲授權合併，main 基準 `316c2e3113e10ed46347fc9a74c7632f83633f6b`；產品程式未更動，13 份驗證 SQL 保留於測試 fixture，完整 CI 16 組通過，未操作正式資料庫。
- V3 已交付四入口生活導覽、共用標題切換與表單、行動版財務操作、自訂共同分攤、週期取消／刪除、結算撤銷及部分頁內草稿與返回狀態保存。最新 PR 補上日曆焦點、字典版本、地圖草稿衝突及財務偏好整合。正式要求見 [生活](../NEXUS/規格/生活.md)、[產品規格](../NEXUS/規格/產品規格.md)。

### 本次合併與遷移狀態（2026-12-14）
- 現行唯一程式基準為 main 與 develop 的 [e06df27](https://github.com/changmonica02/Nexus/commit/e06df27c054a92832f7fbd5f985d3b8ff5f4cf43)；[PR #246](https://github.com/changmonica02/Nexus/pull/246) 已依授權以 Merge Commit 合併，永久開發分支同步完成（ahead／behind 均為 0）。合併前提交 [3ce34c1](https://github.com/changmonica02/Nexus/commit/3ce34c1dc2f2269b295f50d458b9f772f67098a5) 的 [完整 CI](https://github.com/changmonica02/Nexus/actions/runs/49255394041) 14／14 組成功。
- Vercel Production [部署紀錄](https://vercel.com/lalala16/nexus/FKw7tC4isEAR4BjC82TCknhEcCzR)（dpl_FKw7tC4isEAR4BjC82TCknhEcCzR）已回查 READY，Git main SHA 與合併提交一致。固定 Preview 最近已核對的版本仍為 be6d2f0（dpl_3X2jX9469m2hrLVjbqemGwbo6Rr5），未宣稱已更新至正式版；Preview 與 Production 共用 Supabase，資料操作須注意正式環境影響。
- 正式 Supabase 已套用共同分攤與週期收支三份 migration（20261214090000、20261214100000、20261214110000；最後一份 ledger 20261214075416），既有兩份共同分攤方案保留，付款約束與兩個新觸發器已核對。角色性格偏向 20261211211000 未套用，屬退役範圍，不補跑。
- 依明確授權永久銷毀 8 筆 creative、4 筆 novel_chapter，12 筆 owner-scoped tombstone 已精確標記 retired_creation。正式 migration 20261214120000_retire_creative_page_writes 與 20261214130000_remove_retired_creation_columns 均先回滾試行、再正式套用；後者已確認 ledger 登錄。RPC 保留舊操作指紋與退役攔截，頁面約束阻止創作復生；三個創作欄位 creative_type、character_data、novel_settings 及 RPC 欄位依賴已移除，assistant_blocks、共用附件、筆記、學習及帳號保留。回查筆記 9、學習集 2、附件 15、帳號 5、退役頁面 0、退役標記 12。未操作 FICTIO 或 Drive 原始檔。
- 本機初始化、儲存及備份排除退役創作資料及欄位；歷史已送出或待傳操作保留原始指紋以安全確認收據。共用瀏覽器 fixture 移除退役創作資料初始化，導覽測試恢復通過；獨立退役測試及 CI 清單覆蓋保留。歷史 migration 保留追溯，不當成現行創作功能。

### 驗收與正式環境
| 項目 | 最近可確認結果 |
| --- | --- |
| 週期收支 GitHub CI | [Development fast checks](https://github.com/changmonica02/Nexus/actions/runs/49238354674) |
| 週期收支型別與建置 | `tsc --noEmit`、`npm run build` 通過 |
| 週期收支及回歸 | 137 項生活與工作區同步測試通過。隔離 PostgreSQL（PGlite）執行實際 migrations 及 RPC，驗證舊帳務保留、轉換後繼續結算、權限隔離、偽造快照與重複期別拒絕、現金紀錄保留，以及兩台離線裝置補登後的同步 |
| 瀏覽器驗收 | Chromium 財務流程與五組響應式尺寸通過，涵蓋手動扣款、收付款、雙向轉換、結清後隱藏、撤銷及日曆入口 |
| 新版 Preview 與實機 | 依使用者授權沿用正式 Supabase，固定 Preview 已部署 `be6d2f0`；使用者回報無問題並授權合併，未逐項回報手機、iPad Safari、桌面及跨裝置同步結果 |
| #244 快速檢查 | [通過](https://github.com/changmonica02/Nexus/actions/runs/47452133649) |
| #244 完整回歸 | [通過](https://github.com/changmonica02/Nexus/actions/runs/47452998534) |
| #244 球面網格 | [通過](https://github.com/changmonica02/Nexus/actions/runs/47452133711) |
| 人工操作 | 使用者將 Preview 登入及手機、平板、桌面真實帳號驗收移出合併條件，略過／延後，不是通過 |
| 正式資料庫 | 本輪財務與退役 migration 已套用；正式 schema、資料筆數、RPC 退役條件及刪除標記回查通過；未執行正式真實帳號同步 |
| #246 最新完整回歸 | [14／14 組通過](https://github.com/changmonica02/Nexus/actions/runs/49255394041)，涵蓋 Workspace、Life、學習、字典、筆記、樂譜、共用、清單及建置 |
| 正式前端 | Vercel Production READY，提交 e06df27 一致；正式登入後操作與真實跨裝置同步未驗收 |

### 後續待辦（不自動授權）
- 筆記與文件：核對紙張、長段落、超高合併格、長雙欄、手動分頁、預覽與列印一致。
- 世界地圖核心已移植至 FICTIO；核對 `feature/fictio-v1-product` 的 `d85f21b` 確認地圖引擎、編輯器、自然與人文工具、草稿及儲存接線仍存在。NEXUS main 與 develop 已移除對應核心程式；不再將重新移植列為合併前待辦。未逐項驗證所有舊實驗及功能等效性；正式創作頁面已依後續授權銷毀；帳號及共用資源保護仍有效。
- 小米手環與生活的連動規劃
- 字卡的網路不穩時稍後上傳不影響作答
- 字典與學習：核對 catalog 第一義項摘要及 Word 詞性、快速建立構詞舊文案、一般匯入容錯與 Exchange v2；Android Chrome／PWA、iPad Safari 的朗讀、組字、觸控、離線冷啟動、Session 與真實跨裝置驗收仍待核對（歷史人工驗收 #60、發音 #195）。舊差距先確認現況，不自動重做。
- Life 與共用介面：用 Preview 測試帳號核對歷史原支出關聯、跨期／提前／部分結算與撤銷、終止後不重生、手機財務子頁及同步狀態。其他生活待辦包括自訂欄位、標題、草稿及返回狀態。
- 正式遷移保護：歷史 B2 十份字典 Migration 已由 ledger `20261115054149` 合併套用；單例及例句約束對應 `20261115091246`／`20261115073017`／`20261115073539`。部分本機版本與正式 ledger 不同，生活清單舊 SQL 亦有未登錄情形；先核對實際 schema、RPC、權限與備份，不盲目補跑。其他歷史映射及回復限制見 [原 ARCHITECTURE](https://github.com/changmonica02/Nexus/blob/0b946681f2916e0d471463fe42fd14e7c986538b/docs/ARCHITECTURE.md) 與 [Life 正式遷移紀錄](https://github.com/changmonica02/Nexus/blob/0b946681f2916e0d471463fe42fd14e7c986538b/docs/life-release/production-migration-20261129.md)。


<a id="fictio"></a>

## FICTIO

更新：2026-12-12（台灣時間）。角色卡排版、OC 三頁、屬性欄、快捷鍵及行動介面，以及後續人格識別八項雙欄、個人資源與生活能力等高、電腦檢視沿用倍率及雙擊恢復 50%、評分直接修改數值、直覺移至感官能力，均已部署至 b13c122；日常 CI 通過，固定 Preview READY，實際介面及完整回歸待驗。後續 1f47735 將標題元件改為真正的大標題，元件標題、副標題與前綴文字可分別調整五種字級及主題色，既有文字可主動轉為標題；已提交、未部署；0d75d6a 將 OC 基本資料及外貌特徵預設改為靠左、配色參考預設隱藏色碼，9292e51 增加多欄位統一／自訂對齊及各欄位獨立屬性；98c5c21 保留一般標題元件原有外框與內距預設，修正 OC 編號測試。最新日常 CI 通過，以上變更均已部署至固定 Preview，實機與完整瀏覽器回歸待驗。圖片仍採 Drive File ID 直接引用。

### 接續基準

| 項目 | 現況 |
| --- | --- |
| 程式 | [ORDO-FICTIO](https://github.com/changmonica02/ORDO-FICTIO) · `feature/fictio-v1-product` · [Draft PR #2](https://github.com/changmonica02/ORDO-FICTIO/pull/2)（未合併） |
| 最新提交 | [98c5c21](https://github.com/changmonica02/ORDO-FICTIO/commit/98c5c21ada32fc0e2303d677426e4f382ca34ce3)；圖片直接引用基準 [4e7584a](https://github.com/changmonica02/ORDO-FICTIO/commit/4e7584af229b3956cfd230500193a0eb567c8a35) |
| 固定 Preview | [ordo-fictio-test.vercel.app](https://ordo-fictio-test.vercel.app/)；98c5c21，READY，`dpl_AEk4rr7WQy53uVzzUAzF5Mpa2f1p`；已回讀固定別名確認 |
| 文件基準 | [FICTIO 正式規格索引](../FICTIO/README.md)；本輪更新前基準 `fd96eb8422d3017ef353be4e23599db15207a27a` |

依共用準則接續永久分支；Git 自動部署已停用，CI 維持。明確授權後手動部署最新提交至固定 Preview，失敗保留原版並回讀別名。未授權合併、Production、正式拆分、OAuth 正式發布或遠端資料刪除。截至 2026-12-07 已確認的舊創作測試資料可捨棄，不須舊格式遷移；保護 ORDO 身分、其他產品、Drive 綁定及原圖。

### 已交付

| 範圍 | 現行成果 |
| --- | --- |
| 角色卡 | 36 欄網格、位置鎖定、群組選取、純文字、標籤、頁首／尾及獨立五色主題、分頁排版比例 75–125%、統一字級與內距、符合寬度縮放、偏向／評分／雷達視覺改善；多欄位選取、換行及三列標題屬性；恢復兩端對齊的群組分界拖曳與縮放換算，評分可單／雙欄、主題固定元件底色、畫布留白縮減與檢視捲軸隱藏／滑鼠拖曳／電腦編輯切檢視沿用倍率及雙擊恢復 50%（觸控維持 100%）、元件快捷鍵（同卡跨頁，不支援跨卡）。平板側欄不改，不新增符合內容高度。音樂三種樣式與旋轉預覽，實際播放未接入。 |
| 資料與模板 | 標籤恢復為通用元件，關係元件退役；創作內容不引用、不共用、公式拒絕私有欄位，僅計算類欄位可引用。OC 第一頁自由發揮事項高 6 格；第二頁人物設定 10 個編號元件、第三頁能力與素質 11 個編號元件，性格特質雙欄合併、與價值觀同寬、生活能力雙欄；人格識別八項雙欄（原四項在左，依附類型、心理防衛機制、人格原型、愛之語在右），名稱對齊組分別 5em、7em；人格摘要區核心印象寬 13 格、人格識別寬 22 格，均高 11 格，個人資源移除生活保障及資訊資源後剩八項，兩元件同高 15 格（待實機驗收）；不覆蓋舊卡、不提供同步或升級。測試卡可捨棄，不保留舊引用相容性；未刪除遠端資料。 |
| 帳號、Drive、共用介面 | 持久綁定及憑證更新、快取優先與背景核對、同步佇列及衝突保護、設定與同步異常入口；共用圖片集、衣櫃、備份還原、垃圾桶及公開撤權保護。Preview OAuth 憑證錯誤已修復；手機底欄新增分頁固定右側、單排頂欄中央儲存狀態及單一編輯／檢視按鈕、右側屬性預留捲軸及無框箭頭、總覽精簡排序、標籤與私人模板圖示更新。 |
| 圖片引用與顯示 | 新圖片以 Drive File ID 直接引用，舊 Asset ID 對應唯讀相容；不寫入集中索引、不導入 Supabase 私人圖片索引。修正重繪網址生命週期及有限縮圖快取；圖片診斷、版本識別及 ETag 測試已接入。 |
| 其他創作及公開 | 小說、世界觀地圖、人文條目、資源庫、私人模板、公開角色卡與檢舉歷程部分實作；六匿名資訊頁及第三方授權入口已建立，法律內容未核定。 |

### 當前阻礙與驗收

- 9292e51 日常 CI 因兩項標題預設與 OC 編號測試失敗；98c5c21 修正後 [日常 CI](https://github.com/changmonica02/ORDO-FICTIO/actions/runs/48996113226) 通過（語法、建置、單元測試），[Vercel Preview](https://ordo-fictio-2kx30w0qk-lalala16.vercel.app/) READY，固定網址回讀確認；正式別名維持原部署，Draft PR #2 未合併。完整 Chromium／WebKit 與新版實機操作未執行。舊 [圖片日常 CI #906](https://github.com/changmonica02/ORDO-FICTIO/actions/runs/48943594551) 通過；固定 Preview 已確認 READY。使用者回報圖片可匯入及穩定顯示；真實跨裝置、舊引用、手動替換及公開圖片回歸未完整驗收。伺服器端 ETag 探測 T02 缺少 ETag（HTTP 200），暫時檔案已清除（204），不採集中索引寫入或 Supabase 移轉方案。後續依 [Google Drive 規格](../FICTIO/規格/Google%20Drive.md) 驗收。
- 前輪改良：SVG 方格／點陣、預設外觀、分數、偏向、音樂與工具面板。87d6666 語法、建置、單元測試通過；e537a26 移除本輪過度細化的跨瀏覽器專項測試，保留既有回歸及功能單元測試，日常分支／Draft PR 不安裝或執行瀏覽器回歸，非 Draft PR、main push 或手動觸發保留既有完整流程，同一事件與分支的過期 CI 自動取消。最新 [精簡 CI #805](https://github.com/changmonica02/ORDO-FICTIO/actions/runs/48738011006) 通過；依使用者授權已部署 e537a26 至固定 Preview，READY 且別名已確認。完整瀏覽器回歸未作為本輪部署門檻，視覺與實機驗收仍待完成。

- [2928c77 CI](https://github.com/changmonica02/ORDO-FICTIO/actions/runs/48730487981)：程式檢查、建置、143/143 單元測試及六公開資訊頁通過；Chromium `checkSharedShell` 開啟角色卡等待分頁列逾時，WebKit 未執行。469ae8d 已補測試資料 `basicBlock.id` 與版本 3；[新 CI](https://github.com/changmonica02/ORDO-FICTIO/actions/runs/48731337048) 查詢時執行中，尚未確認修復結果。不得以延長等待或停用測試代替修正。
- 36 欄定位與排版比例已分離；畫布縮放具符合寬度操作，雷達標籤字級完全獨立於 SVG 縮放尚未完成。待驗多欄位選取、三列屬性與收合、排版比例、OC 三頁新建模板（既有卡不更新）、雙欄評分、性格左右對應及編號、主題底色、快捷鍵與文字輸入隔離、兩端對齊拖曳、側欄捲軸、手機頂欄真正置中與長名稱、底欄新增分頁、排序及圖示、拖曳吸附、檢視捲動及 iPad 手勢；自動化通過不代表實機驗收。
- 真實驗收仍缺 ORDO／原 Drive 授權、權杖更新與撤權、雙裝置同步／衝突／草稿復原、Picker 與外部異動、原圖及垃圾桶保護、衣櫃、小說返回、匿名含圖發布／更新／撤權及資源庫角色權限。使用固定 Preview 測試帳號與兩台實體裝置；歷史模擬與效能證據不視為新版驗收。
- 公開角色卡／資源庫 migration 歷史已登錄，持久綁定與舊版解除保護已套用 Preview；正式環境須另核對 ledger。OAuth 仍 External／Testing，僅 `drive.appdata`、`drive.file`，更新權杖七天、測試者上限 100；正式品牌／網域驗證、法律公告與營運者資料待確認。既有 Preview 回呼及憑證不需重做。

### 後續工作（不自動授權）

| 範圍 | 接續事項 |
| --- | --- |
| 三階段改版 | 依序獨立授權全站、角色卡、世界觀，按[產品規格](../FICTIO/規格/產品規格.md)、[角色卡](../FICTIO/規格/角色卡.md)、[世界觀](../FICTIO/規格/世界觀.md)及已收錄參考圖驗收。角色卡本輪已有部分成果；世界觀自然工具、河流、縮圖及快照效能待接續，人文不納入。 |
| 角色卡後續 | MP3／串流／實際播放暫緩；公式與表格重構未授權（僅自訂表格及分數內嵌公式、其他相容元件引用，日後取消獨立公式與表格引用），現有功能保留。舊統計表格、重複包裝及世界觀轉換仍需依賴確認。OC 視覺、D&D／CoC 完整模板專項驗收待辦。 |
| 規格同步 | 本次已更新角色卡、產品規格及 HISTORY；創作資源庫沿用既有規格；未完成視覺要求保留正式規格與待驗事項，不另立文件。 |
| 其他暫緩 | 人文政治體／行政區／文化／宗教等既有待辦保留；球體／二十面體投影、海岸頂點、湖泊、六角地圖及局部高解析度維持暫緩或待確認，不任意改核心演算法。 |

完整歷史證據、舊部署、效能量測、OAuth 設定候選與營運者法律欄位見[精簡前固定交接](https://github.com/changmonica02/ORDO-DOCS/blob/34a6a349cc6e01fb9387f5e01463f23d1cb070f6/%EF%BC%88%E5%BF%85%E7%9C%8B%EF%BC%89%E6%93%8D%E4%BD%9C%E8%A6%8F%E7%AF%84%E8%88%87%E6%B5%81%E7%A8%8B/handoff%E4%BA%A4%E6%8E%A5.md#fictio)、[HISTORY](../HISTORY.md) 及 PR #2。

<a id="desktop-companion"></a>

## Desktop Companion

工程狀態：已停止，待重新授權。個別區段最後工程更新日期及當時採用的規格提交未記錄，接續時核對。

### 接續基準
- [儲存庫](https://github.com/changmonica02/desktop-companion)，分支 feature/m0-technical-foundation，[Draft PR #1](https://github.com/changmonica02/desktop-companion/pull/1)，產品功能基準 a5c90aea146ffe702a4da6cbb979f2b5fe7ae471；文件清理後 head 075606c932b5b77f8d29fcfd7b71493ae21bed01，未合併。
- 使用者已停止前一輪工程；僅在重新授權接續時進行實作。Preview 曾受 Vercel 登入保護，線上操作驗收未完成。
- 規格見 [桌寵索引](../Desktop-Companion/README.md)。[Creator Studio](../Desktop-Companion/規格/Creator%20Studio.md) 與 [Player](../Desktop-Companion/規格/Player.md) 規格已分離，PSD 已整合；既有專案及商品相容性不得因工作區重構而破壞。

### 已交付
- 五工作區、左右面板及獨立發布視窗；素材／圖層搜尋、畫布拖曳、父子元件調整、旋轉中心、物理掛點、關鍵影格、逐格動畫、反應與狀態測試、引用往返、復原及發布錯誤定位。
- 最新提交將面板改為拖曳分隔線、雙擊回復、鍵盤微調、觸控及窄畫面單抽屜。
- PSD 支援預覽、分層匯入、透明裁切、隱藏素材、重新匯入配對、保留引用及整筆復原。舊版專案與歷史晚安水獺 1.0.0 商品相容性已有本機驗證。

### 後續待辦（停止狀態，待重新授權）
| 優先順序 | 待處理 |
| --- | --- |
| P0 | 完整跨工作區物件選取、取消操作、刪除影響與跨區修正 |
| P1 角色 | 局部外觀覆寫及各類引用影響查詢 |
| P1 動畫 | 分離軌道屬性與時間軸操作，補齊動畫引用查詢 |
| P1 反應 | 統整手勢、待機、鍵盤及綜合規則的進階設定與區域、狀態、音訊引用導覽 |
| P2 系統 | 活動狀態、外觀型態及內部數值分組 |
| P2 測試 | 個別復原結果、有效規則即時檢視及舊規則完整判定紀錄 |
| P2 商品 | 多筆錯誤、警告及其定位 |

### 驗收與阻礙
- 原 Studio 第二輪待核對：多層引用跳轉後刪除來源、各類規則命名／停用／試播、逐格圖片排序觸控、獨立型態及養成引擎（未定案不擴充）、效果結束與取消復原原因、特殊變換及底層商品錯誤位置。確認歷史專案修改→儲存→重開→新品封裝完整證據；既有相容載入不等同完整流程通過。
- 原 PR 記錄 PSD 階段 31 項單元測試、型別、建置、Chromium 專案重載／商品封裝／Player 載入通過；GIMP 3.0.4 實際分層輸出已驗證。不得據此宣稱最新面板調整或所有繪圖軟體皆已驗收。
- 先核對最新提交與 Preview，完成桌面、實體平板的拖曳、收合、掛點、影格、返回來源、虛擬鍵盤與捲動。Photoshop、Clip Studio Paint、Procreate、愛筆思、Krita 實際輸出仍待逐項查證。
- Windows Player 安裝及升級同識別碼商品、全域鍵盤、音訊、透明區域穿透、狀態復原及長時間資源量測仍待實機驗收。已有 30／60 FPS 短時量測不等於長期通過。
- Live2D 本機測試曾有合法模型載入及動作驗證，完整新版製作流程仍需對應合法素材與實測；不得以靜態圖代替。維持 Draft，不自行合併或發布。
<a id="sonus"></a>

## Sonus

2026-12-14（台灣時間）。規格見 [Sonus](../Sonus/README.md)。[私人程式庫](https://github.com/changmonica02/sonus)以原始碼快照初始化。預設 `main` 的 [`bd44ed6`](https://github.com/changmonica02/sonus/commit/bd44ed65d0d32afd975940aeefa01488260f694e) 對應上游 `86b07ea`，永久開發分支 `dev` 的 [`bcae6d5`](https://github.com/changmonica02/sonus/commit/bcae6d5ce7d5180b21e334ab85753b51cf7825f6) 對應原 M0 `e09063d`。GitHub 回傳的樹雜湊與原始 Git 備份完全相同。原始兩分支與完整歷史仍保存在 `Sonus-M0.zip` 內的 `Sonus-M0.bundle`。M0 尚未合併至 `main`。

Vercel [固定 Preview](https://ordo-sonus-test.vercel.app)已綁定 `dev`，原基準 `bcae6d5` 已部署並驗證未連線狀態；既有已部署提交 [`06ab4e6`](https://github.com/changmonica02/sonus/commit/06ab4e6a817b7823034d734a22cb9fafbe3da338) 已依授權手動部署至 READY staging `dpl_HmU6PVspVQ26jXhfqD1Sdrz73sEs`，固定網址回讀確認。新增[介面驗收入口](https://ordo-sonus-test.vercel.app/preview.html)，支援 1180×820 桌面比例與響應式網頁切換；前一提交 `2ca308f` 整合音訊來源、手動啟停、即時字幕與獨立浮動字幕開關。DOM 參照及部署 JSON 靜態核對通過；該次 Preview 提交當時無 CI 執行紀錄，登入後瀏覽器操作及 Windows 實機尚未驗收。首次部署因未保留 web/ 路徑失敗，修正上傳路徑後 READY，未變更正式環境。建置根目錄採 `web/`。依 [AI 實作準則](ai實作準則.md#分支測試與發布) 採永久開發分支 `dev`、日常精簡 CI、明確授權後手動部署固定 Preview，建置失敗保留原可用版本並核對固定網址；不啟用推送自動部署，持續 Git 整合不是交付條件。已核對 Vercel Git 連線清單未列 Sonus，固定網址對應 `06ab4e6`。日常 CI 與合併前完整 CI 的實際設定仍待核對；經過適用 Windows 實機驗收、最新版本完整 CI 回歸及明確授權後才合併至 `main`，合併後保留 `dev` 並同步 main。已確認 `main` 為預設分支。GitHub 遠端的分支保護與合併後自動刪除設定尚未驗證，現有連線沒有寫入相關設定的功能。

Linux Python 測試涵蓋配對驗證、來源驗證、雙面板同步、字幕設定與位置保存、Chrome WebSocket PCM 轉換。Chromium 在 1366×850、768×1024、390×844 驗證配對、開始／停止、清除歷史與儲存字幕設定，翻譯事件使用測試替代。實際 faster-whisper tiny CPU 推論已辨識出合成英文及日文的語言，日文逐字稿有辨識錯字。Windows 11 的跨平台相依解析已通過，仍待主機實驗確認 RTX 5070 CUDA、WASAPI／應用程式音訊擷取、實際 Ollama 翻譯、WebView2、字幕拖曳／透明／穿透與實體行動裝置配對。上述驗收完成後才進行 `main` 合併。

### Windows 安裝驗收

2026-12-14。程式基準為 [`f4c5631`](https://github.com/changmonica02/sonus/commit/f4c5631387f847e6b61838c831e58b39a78f8eb5)。開工採用 ORDO-DOCS `2d8d8e8`。 Windows 建置已改由 `dev` 的工作流程檔變更觸發。雲端瀏覽器未登入私人庫，且預設分支缺少原工作流程。採分支推送觸發以保留主線。修正 Inno Setup 缺少繁體中文語系檔、以版本資源的數字檢查版本、等待解除安裝子程序完成。 [第一輪語系檔錯誤](https://github.com/changmonica02/sonus/actions/runs/49222604369)、[第二輪版本檢查錯誤](https://github.com/changmonica02/sonus/actions/runs/49223298618) 及 [最後一次 Windows 建置](https://github.com/changmonica02/sonus/actions/runs/49225619288)。

Windows Server 2022 通過 56 項單元測試、相依套件與 AI 函式庫封裝、Inno Setup 編譯、版本及 SHA-256 檢查、乾淨安裝、開始功能表與桌面捷徑、已安裝 EXE 封裝檢查、同版本重裝和解除安裝。保留檢查使用 Sonus 資料目錄及 Whisper／Ollama 快取中的測試檔。Inno Setup 部分錯誤及進度訊息回退英文。

**交付受阻。** [第三輪](https://github.com/changmonica02/sonus/actions/runs/49224174548)及第四輪皆因 Actions 成品儲存配額已滿而無法上傳。第四輪 GitHub Release 草稿上傳另遭 HTTP 403，未建立草稿。runner 產出的 0.2.0 安裝檔 SHA-256 為 `d5d326d9529094765ecf6070a072e3baca68e008fb92bbf6797daa3ab3594ed6`，成品未保留，沒有下載連結。最新 `dev` [`b16ac10`](https://github.com/changmonica02/sonus/commit/b16ac102cea78c1af2b8a54bcef5f9d4510954bc) 已移除無效草稿備援並恢復唯讀權限，該次僅整理交付設定，未再執行 Windows 建置。Actions 配額恢復後可從 [第三輪](https://github.com/changmonica02/sonus/actions/runs/49224174548)重跑 Windows 工作，以取得已驗證安裝流程的成品。

實機待驗 Windows 11 的圖形式安裝及首次啟動引導、WebView2 面板、實際 Whisper 與 Ollama 下載、跨版本升級、真實模型快取、CUDA／RTX 5070 推論與音訊擷取。本輪未合併 Sonus main、未部署或正式發布。

### 翻譯情境與遊戲術語庫接續狀態

2026-12-14：翻譯情境功能提交 [b7fe048](https://github.com/changmonica02/sonus/commit/b7fe048f23582d6527e813c752323c801e98f5ab)，前基準 `e4b2914`；採用 ORDO-DOCS `5af549cc43cb9ae2c6a1411dc8ea60109da63386`。已提交三情境、舊設定遷移、通用／特戰英豪各 15 筆初始術語、最多 12 組本機相關詞比對、三翻譯後端共用輸入、面板設定保存及單元測試案例。遠端差異與分支回讀已核對；該提交本身無 push workflow run。Windows 建置與單元測試證據見上方，三後端及面板實際驗收仍待完成。
