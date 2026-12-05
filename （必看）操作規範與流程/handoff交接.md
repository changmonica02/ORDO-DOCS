# handoff 交接 — ORDO 共用工程

更新：2026-12-05（台灣時間）。本文件僅記錄接續基準、交付範圍、剩餘工作、驗收證據及限制。產品要求以各產品正式規格為準；過往決策與成果見 [HISTORY](../HISTORY.md)。舊交接全文可由 [整理前固定版本](https://github.com/changmonica02/ORDO-DOCS/blob/c358b84ff26a95b5a151ed78e551bf598cff4ce4/HANDOFF.md) 查閱，不另建立副本。接續前重新核對遠端分支、PR 與實際環境。

## 操作前必讀

- [docs文件規範](docs文件規範.md)
- [ai實作準則](ai實作準則.md)

本文件保留原交接及各產品工程狀態，搬移不代表重新授權任何產品實作、合併或發布。

## 索引

- [ORDO 與文件管理](#ordo)
- [NEXUS](#nexus)
- [FICTIO](#fictio)
- [Desktop Companion](#desktop-companion)

<a id="ordo"></a>

## ORDO 與文件管理

### 接續基準
- 文件庫 [ORDO-DOCS](https://github.com/changmonica02/ORDO-DOCS) main；整理前基準 c358b84ff26a95b5a151ed78e551bf598cff4ce4。產品規格見各產品索引；跨產品決策見 [生態系規格](../ORDO/生態系規格.md)、[拆分與遷移](../ORDO/產品拆分與遷移.md)。
- 已集中原始文字文件、分離字典與學習、統一歷史與交接、移除 13 份獨立驗收文件並將有效條款納入正式規格。FICTIO 完整整合後全庫現有 36 份；91 份附屬資產僅保留來源連結。
- FICTIO 已整合為八份文件，地圖補充及研究已歸入 [世界觀](../FICTIO/規格/世界觀.md)、歷史與來源；Desktop Companion 已完成 Creator Studio／Player 分離及 PSD 整合；生活已按功能重整；仍須核對其他 NEXUS 規格，全面排除文件中的技術架構、工程狀態及重複歷史，核對需求與相對連結。來源索引保留根目錄 [SOURCES](../SOURCES.md)；文件規範、AI 實作準則與交接集中於本資料夾。其他架構建議尚未確認或執行。已獲授權先移除確認收錄的重複規格及歷史截圖；其餘待完整性與依賴稽核後處理。
- 保留既有 ORDO 身分、非創作資料、共用附件及原始 Drive 素材。舊創作測試資料可捨棄，但正式拆分及清理尚未放行；先確認 FICTIO 完整功能、帳號、資料安全及遷移復原演練。不得直接切換正式環境。

<a id="nexus"></a>

## NEXUS

### 接續基準與交付
- [儲存庫](https://github.com/changmonica02/Nexus)；Life V3 [PR #244](https://github.com/changmonica02/Nexus/pull/244) 已合併，合併提交 5982df3de06c342b51ad65294a60a3e537ae5131。前序 #241、#242、#243 均已合併，不重啟舊分支或舊功能凍結。合併後文件清理提交 0b946681f2916e0d471463fe42fd14e7c986538b 已確認為 main；產品程式未更動。
- V3 已交付四入口生活導覽、共用標題切換與表單、行動版財務操作、自訂共同分攤、週期取消／刪除、結算撤銷及部分頁內草稿與返回狀態保存。最新 PR 補上日曆焦點、字典版本、地圖草稿衝突及財務偏好整合。正式要求見 [生活](../NEXUS/規格/生活.md)、[產品規格](../NEXUS/規格/產品規格.md)。

### 驗收與正式環境
| 項目 | 最近可確認結果 |
| --- | --- |
| #244 快速檢查 | [通過](https://github.com/changmonica02/Nexus/actions/runs/47452133649) |
| #244 完整回歸 | [通過](https://github.com/changmonica02/Nexus/actions/runs/47452998534) |
| #244 球面網格 | [通過](https://github.com/changmonica02/Nexus/actions/runs/47452133711) |
| 人工操作 | 使用者將 Preview 登入及手機、平板、桌面真實帳號驗收移出合併條件，略過／延後，不是通過 |
| 正式資料庫 | 歷史紀錄確認九份生活遷移及提前結算、期別條款遷移已登錄；#244 無新增遷移，合併前僅唯讀核對 |
| 正式前端 | 本次未重新核對部署及真實同步，不以合併推定已上線 |

### 剩餘工作
- 筆記與文件：核對紙張、長段落、超高合併格、長雙欄、手動分頁、預覽與列印一致。
- 世界地圖創作能力接續移交 FICTIO，正式拆分前仍保護 NEXUS 現有資料與功能。
- 小米手環與生活的連動規劃
- 字卡的網路不穩時稍後上傳不影響作答

<a id="fictio"></a>

## FICTIO

### 2026-12-05 真實服務環境

- 固定 Preview 為 [ordo-fictio-test.vercel.app](https://ordo-fictio-test.vercel.app/)，已回讀別名指向 READY 部署 `dpl_Dshh33nGjDs9ryGUfihyYSLSi1Wq`，提交 `45782db`。來源為 GitHub 固定提交的 85 個檔案，逐檔核對 blob SHA 後交給 Vercel 建置，沿用 `npm ci`、`npm run build`、`dist`；PR CI 47476822830 通過。GitHub 自動部署整合仍未確認，下一次手動部署須重指別名。
- Preview 已設定 `FICTIO_SUPABASE_PUBLISHABLE_KEY`，仍缺限制來源的 `FICTIO_PICKER_KEY`。`FICTIO_DRIVE_PREVIEW` 未開啟，現行程式依此開關提供測試入口。Google Cloud 專案編號 160395590924 的既有 Drive OAuth 用戶端須允許固定站的 JavaScript 來源，啟用 Drive API 和 Picker API。Drive 採 GIS popup，無需新增 redirect URI。ORDO 登入另需核對中央 Google provider，現行 FICTIO callback 為 `https://nfhhrrszncltxiuwyxty.supabase.co/auth/v1/callback`，Supabase 須允許固定測試站返回網址；現行客戶端直接使用 FICTIO Auth，尚不能承接既有 NEXUS UUID。
- FICTIO Supabase public 仍無資料表、遷移紀錄為空，安全性顧問未回報項目。唯一產品 SQL 在 `supabase/drafts/public_character_cards.sql`，順序為資料表、RLS 和撤銷直接權限、唯讀 RPC、授予 anon/authenticated 執行。草案無安全發布寫入途徑，owner_id 外鍵依賴本專案 auth.users，須先釐清中央主體及刪除生命週期。回滾順序為先移除 RPC，再移除資料表；有資料時先備份並驗證回復。本輪未套用，尚未提出執行授權。
- 真實帳號、Drive、跨工作階段與公開驗收待續。Ready for Development：是。拆分基礎就緒、Ready for Split、Ready for Production：否。

### 2026-12-05 實作及驗收

| 範圍 | 本輪結果 |
| --- | --- |
| 分支、提交與 CI | 沿用 [Draft PR #2](https://github.com/changmonica02/ORDO-FICTIO/pull/2) 與 `feature/fictio-v1-product`，最新提交為 [45782db](https://github.com/changmonica02/ORDO-FICTIO/commit/45782db3842f496c4a336c0c7b0f77d1619c8d24)。該提交 push run [47476818795](https://github.com/changmonica02/ORDO-FICTIO/actions/runs/47476818795) 及 PR run [47476822830](https://github.com/changmonica02/ORDO-FICTIO/actions/runs/47476822830) 均成功。期間兩個中間提交曾分別因語法錯誤及測試替身缺少 Drive file ID 失敗，均已修正；以最新兩組成功結果為準。PR 仍為 Draft，未合併。 |
| 創作項目複製 | 新增完整子樹複製：產生新穩定 ID、保留內容、重映射副本內引用並保留外部引用；複製工作逐項寫入 Drive，部分失敗時嘗試刪除已建立的副本版本並提示清理失敗。新增單元測試涵蓋 ID 與引用映射，且最新 CI 通過。此為程式與 CI 驗證，尚未用真實 Drive 帳號驗收。 |
| 工作區及生命週期 | 延續先前響應式導覽、搜尋排序、私人模板、垃圾桶入口、背景同步版本保護及錯誤提示。改名、一般建立、刪除／還原已有介面或模擬 Drive 測試紀錄；本輪未完成真實 Drive 的角色卡、世界觀、小說、資源庫和素材全生命週期驗收。共用素材引用保護、FICTIO 垃圾桶清空後移至 Drive 原生垃圾桶、永久清除及跨裝置寫入仍待實作或驗收，不得視為完成。 |
| 中央帳號與資料庫 | FICTIO Supabase 為 ACTIVE_HEALTHY，但 `public` 目前 0 張資料表、遷移清單為空、測得 auth.users 為 0；尚無中央帳號、RLS、公開分享或產品資料層。Vercel `ordo-fictio-poc` 專案目前沒有環境變數，Preview 顯示中央 ORDO 帳號未啟用。NEXUS main 為 `0b946681`，正式部署仍對應該提交。本輪未建立第三個 Supabase 專案、未套用任何遠端遷移，也未修改 NEXUS。 |
| Google OAuth 與 Drive | 透過目前 Preview 點選「連結 Google Drive」後，頁面回報「Google 授權視窗已關閉或無法開啟」，因此無法進入真實 Google OAuth／Picker；沒有實際 ORDO 與 Drive 綁定、上傳、重開、權限變更或公開圖片驗收。先前 Chromium 模擬 Drive 結果僅屬模擬服務測試。需使用者在可完成 Google OAuth 的瀏覽器工作階段協助授權後，才能繼續真實服務驗收。 |
| NEXUS 唯讀拆分稽核 | 針對 main `0b946681` 靜態核對創作頁面型別與路由分派、角色卡／小說／資源庫程式、共享 `StorageAdapter`、世界地圖儲存對 workspace owner／attachments／binaries／同步的依賴，以及相關遷移。確認 `pages`、附件、二進位、工作區同步與管理員判定 `is_dictionary_admin()` 是共用依賴；角色卡、小說及五張創作模板資料表與 `creation_template_*` RPC 為創作專屬候選。帳號刪除 migration `20260929_account_deletion.sql` 僅新增 opt-in 的 `delete_own_account`，套用時不會刪除資料，帳號刪除透過 auth.users 外鍵 cascade；不得把它與創作資料清除混為一談。唯讀盤點仍未完整覆蓋所有路由、RLS、環境變數與部署依賴，且沒有在隔離真實 NEXUS 環境做完整拆分／回滾演練；不宣稱稽核完成。 |
| Preview 與部署 | Vercel 私有 GitHub 來源部署問題仍未解決；現存 READY Preview 對應舊提交 `56101f0`，不是本輪最新 `45782db`，故不得當作最新版本部署或驗收證據。未更新正式網域或切換正式環境。 |

**判定**　Ready for Development：是（既有產品分支、CI 可持續交付）。拆分基礎就緒：否；Ready for Split：否；Ready for Production：否。主要缺口為中央身分與產品資料層、真實 OAuth／Drive、完整生命週期與公開圖片驗收、最新提交 Preview，以及 NEXUS 完整依賴稽核及隔離拆分／回滾演練。

### 前序接續基準
- POC PR #1 的獨有規格及工程資料尚待完整性核對；不得刪除仍需驗證的 POC 文件與程式。
- [儲存庫](https://github.com/changmonica02/ORDO-FICTIO)；產品分支 feature/fictio-v1-product，[Draft PR #2](https://github.com/changmonica02/ORDO-FICTIO/pull/2)，產品功能基準 65b358c48101b4fded97f77d7b60602c776840b3；文件清理後 head 917b8e5136692a7ff5937513151de94494c133eb。
- [Draft POC PR #1](https://github.com/changmonica02/ORDO-FICTIO/pull/1)，head 43f95f97688271afa8a68ee376f479798aeda4a4；使用者 Google Drive 與 Picker 實測已記錄於該分支。兩筆 PR 均未合併。
- [產品 Preview](https://ordo-fictio-9r6acad81-lalala16.vercel.app/)；[產品 CI](https://github.com/changmonica02/ORDO-FICTIO/actions/runs/47306143950) 五項測試通過，已驗證首頁、帳號設定、角色卡入口及未授權狀態。此為 PR 記載之證據，本次未重跑。
- Ready for Development：是；Ready for Split／Ready for Production：否。前置專案存取曾受阻後恢復；完整跨產品帳號及真實 Drive 驗收未完成。

### 已交付與規格差距
| 範圍 | 已交付 | 尚待完成 |
| --- | --- | --- |
| 創作工作區 | 響應式導覽、首頁、設定、角色卡搜尋與閱讀、自訂欄位、小說章節、世界觀條目、單向關聯及版本 | 完整角色卡三模式、通用範本、版面、公式、表格、衣櫃、文書編輯器、分類與創作資源庫 |
| 世界觀（含世界地圖） | 重用 NEXUS 地圖生成能力，接入生成、雲端儲存、重開 | 原編輯工具、圖層、區域地圖及完整操作驗收 |
| 私人資料 | 版本保存、衝突分支保護、分頁草稿、結構化備份下載、以副本還原 | 真實雙裝置驗證、重複版本處置、長期容量與讀取成本、備份中斷續傳及部分副本處理 |
| 素材 | 上傳、多選、拖曳、搜尋、原圖讀取、改名、移動及復原入口 | 外部新增及授權、資料夾管理、引用保護、FICTIO 自訂垃圾桶與項目連動；目前刪除項目僅標記狀態，只有 FICTIO 建立的圖片可移動或送入垃圾桶 |
| 帳號與分享 | 帳號介接、匿名公開入口草案 | 中央帳號正式綁定、既有 Google 身分與權限、完整公開角色卡與圖片、撤權及匿名隔離 |

### 階段目標｜ORDO × FICTIO 獨立產品基礎框架與 NEXUS 拆分準備

直接接續 `feature/fictio-v1-product` 與 Draft PR #2，不新建分支或 PR，不另建驗證台。PR #1 僅作既有技術成果參考，必要且已核對的能力整合進正式產品。本輪目標為「拆分基礎就緒」（足以開始移交創作程式），並非 Ready for Split 或 Ready for Production；後兩者仍須依正式拆分規格完成既有創作功能移交、獨立驗收與回滾演練。

#### 產品框架及基礎工作區

| 範圍 | 本輪交付要求 |
| --- | --- |
| 共用工作區 | 頂欄、側欄、手機與平板配置、功能導覽；帳號與設定可抵達，清楚顯示 Drive 連結、授權與儲存狀態。 |
| 創作首頁與列表 | 搜尋、排序、分類、建立及開啟項目；使用實際來源資料，不以假資料填補。 |
| 項目管理 | 建立、重新命名、複製、刪除及還原；依項目類型保護素材引用、權限及歷史。 |
| 共用編輯環境 | 統一儲存狀態、返回、短期草稿保護、錯誤提示及失敗重試；保留各編輯器所需差異，不建立第二套資料來源。 |
| 功能承接 | 角色卡、世界觀（含世界地圖）、小說及創作資源庫具可擴充的實際工作區；素材管理與垃圾桶可抵達。 |
| 獨立運作 | 不需透過 NEXUS 開啟、登入或載入其程式；獨立建置、部署與驗收。 |

配置方向：頂欄顯示 FICTIO、目前工作區、帳號與設定；側欄提供首頁／角色卡／世界觀／小說／創作資源庫／素材管理／垃圾桶等可抵達入口，角色卡與世界觀維持正式規格的創作分類、小說獨立入口。主要內容區提供標題、搜尋、適用的分類排序、建立操作及作品列表或卡片，進入項目後顯示對應編輯工作區；Drive 連結與儲存狀態置於適當且易查閱的位置。窄畫面適應手機與平板，不強制照搬桌面排列。此為接續工程配置方向，不是固定尺寸、視覺樣式或七個同級導覽的正式定案；不得擅自變更產品規格中的功能歸屬。

#### 工作流程與階段驗收

1. **中央帳號及權限**：保留既有 NEXUS UUID、Google 身分、登入方式、管理員權限及非創作資料；驗證兩產品獨立登入／登出、帳號及產品隔離、Drive 授權獨立。不得以 email 直接合併身分。
2. **Drive 資料框架**：完成綁定／解除／重新授權／更換帳號，系統資料與素材隔離、實際自動儲存與重開、雙裝置衝突保護、素材上傳／外部新增／改名／移動、垃圾桶與還原、斷線／容量／授權失敗保護。沿用既有正式產品成果，驗證實際 Drive，不以模擬替代。
3. **FICTIO 工作區**：依上表完成共用操作及實際項目承接，整合既有角色卡、世界觀、小說等初步功能；不為基礎框架重寫已完成的編輯器。依正式規格管理路由、資料引用及獨立部署。
4. **端對端驗收與拆分準備**：使用隔離測試帳號驗證登入→建立→儲存→重開→跨裝置→素材→刪除／還原；以含基本內容及圖片的角色卡驗證匿名唯讀、公開更新、撤權與私人隔離，此測試不代表完整角色卡元件已驗收。盤點 NEXUS 創作專屬及共用依賴、資料所有權、附件與同步，準備並驗證隔離遷移及回滾演練；不刪正式資料、不切換正式環境。
5. **後續功能移交**：基礎就緒後接續移植既有完整角色卡、世界觀與地圖、小說及創作資源庫能力，再依正式規格逐項驗收；完整元件、複雜公式、進階排版、地形工具與投稿審核不作本輪基礎框架完成門檻，但不取消其正式要求。
6. **正式拆分**：待 FICTIO 完整承接且 NEXUS 非創作功能、帳號、資料、權限及回滾驗收通過後，另依明確授權執行正式清理與切換。不得提前移除 NEXUS 創作程式、資料表或共用資源。

本輪集中第 1–4 項，可獨立完成的工作持續實作及驗收；不新增 ORDO 主 App、強制產品切換、跨產品自動登入、自有容量、跑團或未確認的產品功能。不新增 docs 文件、分支或 PR；使用既有 Draft PR #2 分批提交，更新本交接的實際成果與阻礙，保留正式規格及歷史的權責。若其他儲存庫需要寫入而沒有既有適用且已授權的分支，先完成唯讀稽核及 FICTIO 可執行部分，明列阻礙，不自行新建分支或直接寫入 NEXUS main。不得把尚未執行的驗收標為通過。

### 接續執行與驗收
- 世界觀依同一正式規格逐項核對 FICTIO 實作；舊 NEXUS 測試不得當作 FICTIO 驗收。優先確認獨立海岸工具、河湖重新對齊與錯誤定位、河流批次與高度交易、地圖圖層、人文資料、3D／展開檢視、真實觸控、生成品質及保存重開；區域高解析度、附屬空間等未定細節先確認。查核 Azgaar 建置依賴及乾淨建置，未確認前不得移除必要 vendor 或授權。重型 Worker 與瀏覽器歷史受阻項目核對最新 CI，不預設仍失敗或已通過。舊原型數值與相容方案僅供追溯，不重新執行原型或舊資料遷移。
1. 直接接續正式產品 PR #2，避免重做驗證台。完整搬移既有創作能力；依 [FICTIO 規格索引](../FICTIO/README.md) 逐項比對。保留原產品程式及正式資料直到獨立功能驗收。
2. 使用隔離測試帳號核對 Preview 實際來源的 OAuth 授權與 Picker 設定、登入與重新授權、憑證到期及帳號隔離。正式綁定及長期授權仍待完成；不公開管理憑證。
3. 實測 Drive 雙向素材操作、原圖、批次部分失敗、同名、外部新增、移動、垃圾桶及還原；不得操作無關素材。
4. 實測兩裝置同改、斷線、容量不足、版本衝突、備份與中斷還原。隱藏資料區整區遺失的獨立備份及完整匯出仍屬待確認產品設計，見 [Google Drive 規格](../FICTIO/規格/Google%20Drive.md)。
5. 完成公開角色卡完整匿名唯讀、原圖、更新、撤權與私人資料隔離；確認僅撤銷 FICTIO 建立的公開權限。
6. 驗證跨產品真實身分、UUID、管理員權限、獨立登出、撤銷及非創作資料；完成隔離遷移與回復演練後才可評估 Ready for Split。不得依合成測試或舊 POC 宣告正式可用。

<a id="desktop-companion"></a>

## Desktop Companion

### 接續基準
- [儲存庫](https://github.com/changmonica02/desktop-companion)，分支 feature/m0-technical-foundation，[Draft PR #1](https://github.com/changmonica02/desktop-companion/pull/1)，產品功能基準 a5c90aea146ffe702a4da6cbb979f2b5fe7ae471；文件清理後 head 075606c932b5b77f8d29fcfd7b71493ae21bed01，未合併。
- 使用者已停止前一輪工程；僅在重新授權接續時進行實作。Preview 曾受 Vercel 登入保護，線上操作驗收未完成。
- 規格見 [桌寵索引](../Desktop-Companion/README.md)。[Creator Studio](../Desktop-Companion/規格/Creator%20Studio.md) 與 [Player](../Desktop-Companion/規格/Player.md) 規格已分離，PSD 已整合；既有專案及商品相容性不得因工作區重構而破壞。

### 已交付
- 五工作區、左右面板及獨立發布視窗；素材／圖層搜尋、畫布拖曳、父子元件調整、旋轉中心、物理掛點、關鍵影格、逐格動畫、反應與狀態測試、引用往返、復原及發布錯誤定位。
- 最新提交將面板改為拖曳分隔線、雙擊回復、鍵盤微調、觸控及窄畫面單抽屜。
- PSD 支援預覽、分層匯入、透明裁切、隱藏素材、重新匯入配對、保留引用及整筆復原。舊版專案與歷史晚安水獺 1.0.0 商品相容性已有本機驗證。

### 剩餘工作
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
