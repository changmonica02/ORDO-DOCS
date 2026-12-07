# handoff 交接 — ORDO 共用工程

更新：2026-12-07（台灣時間）。本文件僅記錄接續基準、交付範圍、剩餘工作、驗收證據及限制。產品要求以各產品正式規格為準；過往決策與成果見 [HISTORY](../HISTORY.md)。舊交接全文可由 [整理前固定版本](https://github.com/changmonica02/ORDO-DOCS/blob/c358b84ff26a95b5a151ed78e551bf598cff4ce4/HANDOFF.md) 查閱，不另建立副本。接續前重新核對遠端分支、PR 與實際環境。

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

### 2026-12-07｜角色卡與全站介面規格更新（僅文件）

使用者確認角色卡僅保留編輯與檢視兩種模式，版面工具納入編輯模式；完整儀表板式網格、通用元件、資料綁定、底部分頁及衣櫃特殊頁依 [角色卡](../FICTIO/規格/角色卡.md)，共用導覽、響應式介面、素材與狀態回饋依 [產品規格](../FICTIO/規格/產品規格.md)。本輪只更新正式文件，不修改產品程式、不部署、不執行 Migration，既有驗收紀錄不視為新規格已實作。

下一輪優先修復原 NEXUS 世界地圖於 FICTIO 的開啟能力：核對世界觀入口、原編輯器載入與必要依賴、既有地圖初始化及渲染、關閉重開與保存；先以實際裝置及既有世界觀驗證可開啟，再確認原有編輯工具，暫不新增或重新設計地圖、投影及演算法。錄影反映操作問題，尚未定位根因；既有模擬測試不能代替實機開啟驗收。世界觀正式功能規格不因當前修復優先序而刪減。

接續原 feature/fictio-v1-product 與 Draft PR #2，先核對最新遠端狀態，再按新角色卡規格稽核既有元件與資料、補齊缺失；同時修復全站側欄、溢出、操作層級與 Drive 狀態。保留已確認的素材隔離、公開撤權、跨裝置與拆分驗收要求。舊 NEXUS 測試創作資料不要求遷移，現行 FICTIO 作品及既有能力須保護。已知待驗收及 Ready for Split 未達成狀態沿用下列工程證據。

### 2026-12-07｜地圖疊圖、全螢幕觸控與模板差異

[Draft PR #2](https://github.com/changmonica02/ORDO-FICTIO/pull/2) 更新到 [6f0f855](https://github.com/changmonica02/ORDO-FICTIO/commit/6f0f855d54b00083d4e2212deb6cc294a5460448)。固定 [Preview](https://ordo-fictio-test.vercel.app/) 已指向此提交。世界地圖有獨立國界、地名與地質疊圖。全螢幕檢視支援單指平移與雙指縮放。角色卡套用模板新版前，可查看實際差異並確認或取消；開啟預覽會沿用資源庫下載流程，計入下載統計。

93 項本機測試、[Push #182](https://github.com/changmonica02/ORDO-FICTIO/actions/runs/47729918231) 與 [PR #183](https://github.com/changmonica02/ORDO-FICTIO/actions/runs/47729924550) 通過。Chromium 模擬驗證全螢幕單指平移、模板更新預覽取消、拒絕過期模板與確認後寫入。一般訪客的創作資源完整結構預覽仍待實作；真實裝置與分享驗收狀態見下。

### 2026-12-07｜NEXUS 原有地圖工具與非創作回歸

沿用 `feature/fictio-v1-product` 與 [Draft PR #2](https://github.com/changmonica02/ORDO-FICTIO/pull/2)。最新提交 [e03ca1d](https://github.com/changmonica02/ORDO-FICTIO/commit/e03ca1dd71f9c3d902ac7393957cfa30b42ce216)，前一批為 `fb9f249`。[Push #180](https://github.com/changmonica02/ORDO-FICTIO/actions/runs/47679670743) 與 [PR #181](https://github.com/changmonica02/ORDO-FICTIO/actions/runs/47679676474) 通過。固定 [Preview](https://ordo-fictio-test.vercel.app/) 指向此提交的 READY 部署 `dpl_r7zWQ8egARKkcd2u7BShL7mkivJj`。

- 直接接線 NEXUS 人文地理引擎，支援國家、省份、文化及道路建立、筆刷、擦除、命名、顏色、復原／重做，保護受國界變更影響的省份。移植河流控制點直接拖曳、經緯度套用高度筆刷、原有高度色帶、政治與文化顯示及全螢幕檢視。接通投稿者的歷史版本結構預覽。
- FICTIO 本機建置與 92 項測試通過；模擬 Chromium 通過建立國家、重新命名、儲存、重開及全螢幕進出。NEXUS 原庫 `0b94668` 的 118 項非創作回歸通過，涵蓋筆記、帳號與同步、字典、學習、生活財務、健康與清單。NEXUS 隔離回滾從原 Migration 加入學習及生活資料，已提交隔離拆分並從封存備份還原；保留雙帳號、學習字卡、生活行程及筆記／生活共用附件，還原後資料與 RLS 核對通過。
- 2026-12-07 使用者回報，第一台裝置儲存測試角色卡後，第二台裝置已取得更新。同一 ORDO／Drive 帳號的跨裝置讀取已取得真人證據；反向寫入、同時修改的衝突處理、匿名含圖分享／撤權與跨產品獨立登出仍待驗收。NEXUS 的 `NexusApp.tsx`、`AccountButton.tsx`、`AccountSettingsRow.tsx` 三處仍使用預設全域登出，必須改為產品內登出並在隔離環境驗收。NEXUS 仍只有 main；本輪 Supabase 連接器只可見 ORDO-FICTIO，完整 NEXUS schema 與正式同等隔離環境尚無可用來源。
- 原有功能仍缺地圖獨立的國界／地名／地質疊圖與全螢幕觸控平移、使用者套用角色模板新版前的差異預覽、一般訪客的創作資源完整結構預覽。正式規格另有人文宗教、城鎮／地標、條目正文與地圖雙向連結、檢舉者歷程，以及依本輪要求暫停的球體與二十面體投影。地圖直接海岸頂點與湖泊工具仍依正式規格的待確認／後續範圍。

**Ready for Split 尚未達成。** 搬移與回滾證據限隔離樣本，正式拆分、正式部署及遠端 Migration 本輪未執行。

### 2026-12-06｜NEXUS 原有能力移交、Drive 及拆分演練

最新產品提交 [03ab6b0](https://github.com/changmonica02/ORDO-FICTIO/commit/03ab6b0810af3ef030e385cb7cca216c4769ea7f)，前一批為 [036d998](https://github.com/changmonica02/ORDO-FICTIO/commit/036d998a7eb3f7c8defb27557ae63361ac5d266b)。沿用 feature/fictio-v1-product 與 Draft PR #2。90 項本機測試通過，[Push #176](https://github.com/changmonica02/ORDO-FICTIO/actions/runs/47651337157) 與 [PR #177](https://github.com/changmonica02/ORDO-FICTIO/actions/runs/47651340594) 通過。[固定 Preview](https://ordo-fictio-test.vercel.app/) 指向 READY 部署 dpl_HTMfSUYma57ifYt6fdgC2Xe1Np7x。首頁和匿名資源目錄回應 HTTP 200，未登入的公開卡寫入端點回應 HTTP 401。

- 沿用 NEXUS 空白、奇幻、現代、D&D 5e、CoC 7e 模板，以及高度與河道編輯邏輯。接上角色元件浮動編輯、區塊拖曳收合、部分共用欄位綁定、地形／河道草稿復原及批次儲存。模擬 Chromium 通過 D&D 5e、浮動元件重開、匿名衣櫃和小說導覽。實際地圖 Worker 以種子 42 生成 36,002 個地格，重開後河道批次修改仍存在。
- 私人圖片按實際 Drive 父資料夾檢查歸屬。複製與備份還原建立獨立素材並重對封面、相冊、套裝和地圖引用。資源下載重試沿用請求識別與私人模板 ID，垃圾桶內已有副本時顯示還原入口。
- 經明確確認後，公開卡針對已驗證的專屬素材資料夾建立知道連結者唯讀權限，並提供匿名套裝切換。模擬測試涵蓋撤權、既有外部共用保留和拒絕越界素材。沿用既有權限紀錄，遠端資料庫與 Production 本輪無變更。
- NEXUS 以現有資料庫測試基礎和四份 Migration 演練。隔離資料庫已先備份，提交創作樣本拆分操作，再從封存檔建立還原資料庫。核對兩帳號、學習筆記、共用附件及二進位內容，還原後資料一致。NEXUS 目前只有 main，未找到既有拆分分支或 PR，實際 NEXUS 程式與遠端資料維持唯讀。

**Ready for Split 尚未通過。** 接續優先直接移植 NEXUS 既有程式及必要接線。全新的球體／二十面體投影本輪暫停，未進產品分支。正式規格中的地圖視角與人文地理、資源完整結構預覽及檢舉者歷程等缺口仍待決。仍須真實 ORDO／Drive 測試帳號完成兩裝置同步、匿名含圖分享與撤權及 NEXUS 兩產品獨立登出。NEXUS 全域登出修正、與正式環境一致的隔離拆分還原及非創作回歸仍待授權或驗收。

### 2026-12-06｜資源庫遠端遷移、角色模板與公開閱讀

沿用 `feature/fictio-v1-product` 與 [Draft PR #2](https://github.com/changmonica02/ORDO-FICTIO/pull/2)，最新提交 [f4097ad](https://github.com/changmonica02/ORDO-FICTIO/commit/f4097adc83402d6a134c9fec0c9d11d3f5a84d8f)。前一輪 `88dcdad` 的 Push #168 與 PR #169 均已通過。[Push #172](https://github.com/changmonica02/ORDO-FICTIO/actions/runs/47647996515) 與 [PR #173](https://github.com/changmonica02/ORDO-FICTIO/actions/runs/47648001419) 查核時執行中。[固定 Preview](https://ordo-fictio-test.vercel.app/) 已回讀對應此提交的 READY 部署 `dpl_68u9iLKP47VdryLP9eqymtnBwpd1`，首頁與資源庫端點均回應 HTTP 200。Preview 以指定提交檔案部署，正式環境未切換。

依本輪授權，資源庫 Migration 已套用至獨立 Supabase 專案 ORDO-FICTIO `nfhhrrszncltxiuwyxty`，遠端登錄 `20261206120509 fictio_resource_library`。分支內 Migration 與 rollback 檔案名稱已對齊，內容沿用經驗證的 SQL。套用前重跑隔離驗證及回滾重套，確認六張表及目標函式皆尚未存在。套用後六張表均啟用 RLS，匿名與已登入角色無直接讀表權，管理 RPC 限服務端角色，資源清單 RPC 只回傳公開目錄。既有角色卡、Drive 綁定及分享鎖筆數維持 0／0／1。遠端交易測過初次發布、草稿隔離、發布新版、重複下載計數、下架與交易回滾，無測試資料殘留。未修改 NEXUS、ORDO 中央帳號或其他產品資料。

- 資源草稿可用相同的通用版面編輯器編輯分頁、區塊、元件、公式與欄位，支援延遲自動儲存、修訂號競爭檢查、重試及同分頁草稿保留。結構編輯與舊有發布、捨棄操作分開。
- 從有發布來源的私人模板建立角色卡時記錄穩定識別、來源版本與基準。可手動套用同來源新版本，保留角色值及自訂名稱、尺寸和移動。已移除或型別不相容的元件移入可編輯的「保留內容」區塊，舊作品可由版本紀錄還原。既有未記錄來源對應的角色卡保持原資料。
- 修正角色卡共同閱讀器載入既有元件時缺少素材資料。公開快照包含分頁、元件、可見值及用到的圖片，排除未引用素材和私人模板基準。發布前逐檔核對角色專屬資料夾的祖先階層。
- 地圖提供河流清單、定位、名稱與備註，透過既有地圖 Worker 驗證後寫入，同時保留可重開的地圖版本。

本機正式建置與 80 項測試通過。匿名瀏覽器確認公開創作資源可載入且目前沒有投稿。此瀏覽器沒有 ORDO 登入及 Drive 授權。FICTIO 遠端沒有可用的公開角色卡、Drive 綁定或資源庫管理員資料。資料庫顧問提示已啟用 RLS 而未開放直接查表，以及兩個公開唯讀 SECURITY DEFINER RPC 的刻意公開設計。

| 規格範圍 | 已驗證或已實作 | 差距與待驗收 |
| --- | --- | --- |
| 產品工作區、小說 | 角色卡、世界觀、小說與模板分開入口，小說總覽與章節流程已有前輪模擬證據。 | 使用真實帳號對所有路由、章節同步、刪除／還原及裝置返回完成驗收。 |
| 角色卡及模板 | 既有通用元件、三種模式、公式、表格及本輪有來源的模板更新。 | 原 NEXUS 元件細節與扳手編輯流程尚未完整對照、DnD／CoC 與既有奇幻現代版型及欄位綁定仍待補齊；舊角色卡缺來源對應時無法套用新版。 |
| 創作資源庫 | 遠端 schema 與匿名目錄可用。可建立、編輯草稿並自動儲存，資料層已驗證版本隔離。 | 實際登入投稿、跨裝置衝突、下載重試與管理員作業待驗收；檢舉者歷程、完整結構預覽仍有缺口。 |
| 世界觀與地圖 | 可使用既有地圖 Worker 生成及重算環境，查閱、定位與編輯河流名稱備註。 | 球體／網格模式、獨立海岸工具、河流新增與向量批次儲存、人文圖層與實機觸控待完成；高解析區域與附屬空間依規格的待確認範圍處理。 |
| Drive 和匿名分享 | 公開閱讀使用同一個角色元件渲染，已驗證異作品圖片在變更權限前遭拒。 | 現行仍以逐檔權限管理，待改為角色資料夾權限繼承與精確撤銷；完整衣櫃匿名展示、真實含圖發布／撤權、跨裝置衝突與備份復原待驗收。 |
| ORDO、NEXUS、部署 | 已核對 FICTIO 資料庫目標，Preview 對應產品提交。 | 須以指定測試帳號核對同一 ORDO UUID、跨產品登入／獨立登出與撤銷、非創作回歸、隔離拆分回滾及 Vercel Git 自動部署。 |

Ready for Split 與 Ready for Production 尚未達成。真實 Drive、匿名含圖與中央帳號驗收需在 Preview 提供已登入且已授權的測試工作階段。正式切換及跨產品結構修改依各輪授權處理。

### 2026-12-06｜中斷續作、資源庫及創作流程

[Draft PR #2](https://github.com/changmonica02/ORDO-FICTIO/pull/2) 保持 Draft，分支 `feature/fictio-v1-product` 目前為 [88dcdad](https://github.com/changmonica02/ORDO-FICTIO/commit/88dcdad3d9391faef70df18834b1b023fc68965e)。上一輪 [a2abdc2](https://github.com/changmonica02/ORDO-FICTIO/commit/a2abdc28927ed60bda8a34dd9f5c2451a38376b5) 已提交與部署，[Push #158](https://github.com/changmonica02/ORDO-FICTIO/actions/runs/47632412736)、[PR #159](https://github.com/changmonica02/ORDO-FICTIO/actions/runs/47632419062) 均成功。查核時 PR 與交接文字仍指向 `6dc3ee3`，本節為接續基準。

| 範圍 | 成果與驗收 |
| --- | --- |
| 小說 | 小說從清單進入總覽，章首與章尾提供上一章、選章、下一章。手機採覆蓋式目錄，返回先到總覽再到清單。複製時重對章節排序與搬入來源 ID。修正楷體與深色閱讀文字。 |
| 地圖 | 世界地圖在工作區與世界觀區塊呈現生態、洋流及換日線兩側岸線，河道線寬隨月份流量顯示。編輯器可手動重新計算自然環境。 |
| 模板與資源庫 | 私人模板與公開資源庫各有入口。公開投稿有固定連結、分頁、改編來源、檢舉與官方標記。作者可從歷史發布內容建立草稿及變更未來改編授權。補上改編保留、草稿修訂衝突、管理員分流與 SQL 回滾順序檢查。 |
| Drive | 修正工作區首次連結與重整讀取、作品素材移入垃圾桶及還原所呼叫的共用資料存取方法。 |
| 測試 | 本機建置及 73 項測試通過。390px Chromium 以模擬資料完成 Drive 連線、小說總覽與章節導覽、裝置返回、垃圾桶還原與匿名資源固定連結。以實際地圖 Worker 生成生態及洋流，重新計算後高度檢查碼與河流 ID 保持一致。隔離 PostgreSQL 已驗證匿名與作者／管理員隔離、下架、草稿衝突、來源刪除後改編保留及回滾重套。 前一個應用程式提交 `a6be89b` 的 [Push #166](https://github.com/changmonica02/ORDO-FICTIO/actions/runs/47644769980)、[PR #167](https://github.com/changmonica02/ORDO-FICTIO/actions/runs/47644774020) 成功。[88dcdad](https://github.com/changmonica02/ORDO-FICTIO/commit/88dcdad3d9391faef70df18834b1b023fc68965e) 的 [Push #168](https://github.com/changmonica02/ORDO-FICTIO/actions/runs/47644947818)、[PR #169](https://github.com/changmonica02/ORDO-FICTIO/actions/runs/47644952188) 在本輪查核時執行中。 |
| 固定 Preview | [固定 Preview](https://ordo-fictio-test.vercel.app/) 已回讀至 READY 部署 `dpl_4NFA2wnPUNVkniZcTKmmnRH9VnbD`，來源 [88dcdad](https://github.com/changmonica02/ORDO-FICTIO/commit/88dcdad3d9391faef70df18834b1b023fc68965e)，首頁 HTTP 200。以指定提交來源檔部署，Git 自動部署仍待修復。 |
| Supabase | 已確認 FICTIO 遠端 Migration 清單只有 `20261205060934 public_character_cards`。資源庫 `20261206140000` 尚未套用，Preview 資源庫 HTTP 503。套用須另行取得授權，並確認管理員資料及真實投稿驗收。Production 未切換。 |

待完成的工程包含角色卡舊元件與模板套用新版時的角色資料合併、資源庫草稿結構編輯與自動儲存、地圖球體／展開、獨立海岸及河流向量批次工具、人文圖層。尚待真實 Drive 雙裝置、匿名公開圖片與撤權、中央帳號跨產品及登出隔離驗收。Ready for Split 與 Ready for Production 尚未達成。

### 2026-12-06｜角色資料、地圖與小說功能接續

產品分支 `feature/fictio-v1-product` 與 Draft PR #2 沿用既有成果，最新 head 為 [`6dc3ee3`](https://github.com/changmonica02/ORDO-FICTIO/commit/6dc3ee3a9733e2441d4ba7b1aa0fd731a7ec406d)。PR 保持開啟 Draft，未新建分支。Production 未變更，未執行遠端 Migration。

| 範圍 | 最新狀態 |
| --- | --- |
| 角色卡資料格式 | 一般欄位、統計／雷達、自訂表格及其他具值元件的定義與角色實際值已分離；使用穩定 ID、型別／單位、自訂表格欄列結構及數值加總。公式採安全白名單語法，可跨元件／分頁引用，並處理循環與無效參照。私人模板清除角色值並重建識別碼。此批次完成資料層移植，不等於所有角色編輯器功能已完成。 |
| 世界地圖 | 已交付 Worker 預覽快取、預覽與完整生成分流、陸地比例、六種樣式、海陸／地形／河湖顯示偏好、快照匯入／匯出、球面高度編輯工具、月份氣候（溫度／降水／Köppen）、等高線、板塊邊界、可保存的平移／縮放視角及氣候圖例。氣候圖例沿用實際渲染色階，顯示溫度與降雨單位及 Köppen 中英文類型名稱。瀏覽操作與高度筆刷分開。正式規格的球體／網格、人文政治圖層、標註等完整功能仍待實作及驗收。 |
| 小說 | 正文工具列提供安全解析的標題／粗體／斜體；章節選取更新網址歷史，支援瀏覽器上一頁與深連結。完整列表管理及真實 Drive 工作流程尚未驗收。 |
| GitHub Actions | Push run [47618136835](https://github.com/changmonica02/ORDO-FICTIO/actions/runs/47618136835) 與 PR run [47618142045](https://github.com/changmonica02/ORDO-FICTIO/actions/runs/47618142045) 均成功；建置與測試通過。本機正式建置成功、30 項測試通過。 |
| 固定 Preview | [ordo-fictio-test.vercel.app](https://ordo-fictio-test.vercel.app/) 已指向 READY 部署 `dpl_CaALmyoxyjYXPHVh52VjGNhTdd9L`，metadata 來源提交 `6dc3ee3`。固定網址首頁、主程式及樣式表回應 HTTP 200，主程式回讀包含新圖例程式碼。瀏覽器首頁可開啟；地圖等創作路由要求連結 Google Drive，本輪未授予 Google OAuth 權限，因此不列為真實帳號端對端驗收。Vercel Git 來源部署仍回報 repository not found，目前以核對提交檔案直接部署；需修復 Git 連結以恢復自動部署。 |
| Supabase／創作資源庫 | 已確認遠端目前有 Drive 連結與公開角色卡相關資料表，沒有創作資源庫 schema。沒有執行遠端 Migration。創作資源庫投稿、版本、管理資料介接仍待實作；遠端 Migration 必須依操作規範先完成 schema、RLS、回復驗證並取得明確授權。 |

仍待完成：完整角色卡編輯功能與既有元件能力驗收、正式規格中的完整世界地圖、小說列表管理、創作資源庫投稿／版本／管理、真實 Google Drive 雙裝置／匿名公開圖片及跨產品帳號驗收。Ready for Split 與 Ready for Production 均未達成。登入、OAuth 授權與需使用者帳號的人工驗收不阻擋其餘可自主工程。

### 2026-12-05｜中斷後復核

FICTIO 產品分支與固定 Preview 已核對為 [9f4da56](https://github.com/changmonica02/ORDO-FICTIO/commit/9f4da56efdc2697305a522cf5e5af9fa82a7d052)。[CI #51](https://github.com/changmonica02/ORDO-FICTIO/actions/runs/47536957324) 通過，[固定 Preview](https://ordo-fictio-test.vercel.app) 部署為 `dpl_9Ebr2ESdpywnd68kVxs9DYsTnBv1`。作品編輯頁從 Picker 加入或替換圖片時，外部來源會複製到作品資料夾，直接位於該資料夾的圖片沿用原檔。Drive 圖片隔離測試五項通過，含副本及同資料夾重用。真實 Drive 帳號發布、讀取與撤權仍待驗收，先前七項驗收沿用。

角色卡來源入口為 NEXUS 的 `CharacterProfileView` 與 `CharacterBlockWorkspace`，小說入口為 `NovelReaderView`。仍待接通 FICTIO 資料層、處理子資料夾與移出後的引用，並驗證資料夾權限繼承。既有逐檔紀錄繼續保留。

### 2026-12-05｜最新素材歸屬決策與工作模式中斷接續

- 正式需求已更新至 [Google Drive](../FICTIO/規格/Google%20Drive.md)、[角色卡](../FICTIO/規格/角色卡.md) 與 [產品規格](../FICTIO/規格/產品規格.md)。素材依 Drive 實際資料夾歸屬，每個角色／世界觀獨立綁定；禁止跨作品原檔引用，外部選圖改為匯入獨立檔案。FICTIO 分享狀態與使用者自行設定的 Drive 共用獨立，公開頁只展示角色卡內容；沿用原規格的角色專屬資料夾唯讀分享及僅撤銷 FICTIO 自建權限。
- 最新唯讀查核 Draft PR #2 head `fa9b76b3041a2cf27cd5e6782b9df886a1b8a718`。現行 `product/drive.mjs` 使用共用創作素材根與按需建立作品資料夾；`product/app.mjs` 仍可 Picker 直接引用外部圖並跨作品移動；`api/public-character-card.js` 仍逐檔權限管理。須在完整角色卡移交期間同步收斂資料夾分類、專屬綁定、外部匯入、移出失效及垃圾桶；發布／撤權的完整整合以私人角色卡閱讀、儲存及素材行為穩定後進行。不得將所有基礎驗收完成作為既有元件移植的前置條件。先驗證資料夾權限繼承、匿名圖片讀取、外部既有權限與失敗補償；只有確認舊引用及權限紀錄安全處置後，才退場跨作品引用計數與逐檔協調，不直接刪除既有權限紀錄或已套用 Migration。保留同作品內引用、穩定 ID、所有權驗證及資料保護。
- 使用者已回報新版 `FICTIO_SUPABASE_SECRET_KEY` 設於既有 Vercel 專案的 Preview Secret，Production 未設定，原四筆環境變數保留。工作模式於重新部署與測試流程中因額度中斷；畫面顯示已進入產品模組及資料庫測試步驟，但沒有最終結果。接續先查核實際部署、提交與測試證據，不重複要求金鑰、不輸出憑證。此次僅更新 ORDO-DOCS，未修改產品程式、Migration、金鑰或部署；Ready for Split／Production 仍未達成。原有拆分及功能移交目標不變，執行順序以本文件下方更新的階段目標與工作流程為準。

### 2026-12-05｜Preview 伺服器金鑰與後續生態系稽核

FICTIO 後端優先使用此產品專案的新版 Supabase Secret Key，變數為 `FICTIO_SUPABASE_SECRET_KEY`，僅由 Vercel Preview 伺服器讀取。提交 `ab7717a` 以 apikey 標頭呼叫 FICTIO 資料服務，另外驗證中央使用者工作階段。缺少伺服器設定時，Drive 綁定及解除綁定會回報服務未就緒。新增的測試涵蓋新版金鑰優先順序、環境限制與誤填公開金鑰。環境盤點當下仍缺少特權變數；設定及重新部署後須以真實帳號驗證。

**後續生態系架構稽核與技術債**：盤點 ORDO 身分與 NEXUS Auth 的耦合（含 NEXUS 全域登出）、ORDO／NEXUS／FICTIO 的資料所有權及資料庫分工、跨專案權杖驗證與工作階段撤銷、後端金鑰權限範圍／輪替／撤銷，以及共用服務的維護責任。架構選項待稽核後決定。當前移交仍依原有權限隔離、資料保護、回滾與驗收要求執行。

### 2026-12-05 公開發布、Drive 綁定與拆分演練

| 範圍 | 已完成及證據 |
| --- | --- |
| 產品分支 | [Draft PR #2](https://github.com/changmonica02/ORDO-FICTIO/pull/2) head `939e885`。公開角色卡介面可發布、讀取、更新及撤權，文字讀取共用角色卡閱讀元件，匿名內容包含經驗證的引用圖片。圖片替換寫入同一個 Drive 版本。私人來源以 Drive 已儲存的版本檔案為準，公開資料層保留最小快照。發布涉及的實際能力仍以隔離與真人驗收結果區分。 |
| 權限處理 | 一次只允許一個 FICTIO 分享流程持有資料庫租約，快照寫入比對世代。逐檔記錄既有、FICTIO 建立及來源待確認的權限。發布失敗清理確認由 FICTIO 建立且無引用的權限；撤權先關閉公開網址，再依全域引用查核清理。權限建立回應遺失而無法判定來源時，保留紀錄並提示由原 Drive 帳號檢查，避免誤撤他人權限。Drive 規格另有角色素材資料夾整體公開條款，本次僅接通經確認的逐檔引用，尚未涵蓋整個衣櫃及素材資料夾。 |
| 帳號與工作區 | FICTIO 使用中央 Google 與既有電子郵件登入，工作階段鍵獨立，採本產品範圍登出；重新登入原中央 UUID 才可取回同分頁的 Drive 連結。FICTIO schema 綁定一個中央 UUID 與一個 Drive 身分。儲存前保留 Drive 檔案識別碼，支援斷線及回應遺失後重試；素材資料夾以作品 ID 辨識並支援進出 FICTIO 垃圾桶與重試。Preview 缺少寫入服務金鑰，中央 UUID／Drive 的真實綁定尚待驗收。 |
| Migration | 使用者已授權，僅套用至 ORDO-FICTIO `nfhhrrszncltxiuwyxty`。遠端版本 `20261205060934 public_character_cards`，分支 Migration 與 rollback 檔名已對齊版本。順序為資料表與初始租約列、啟用 RLS 及撤銷直接權限、匿名唯讀 RPC、伺服器管理 RPC。遠端五張資料表均啟用 RLS。使用公開金鑰測得匿名讀取不存在快照 HTTP 200／null、直接查表與管理 RPC HTTP 401／42501。讀取 RPC 公開執行之安全顧問提醒符合匿名產品入口設計，管理 RPC 限 service_role。 |
| 回滾與測試 | CI 包含新 PostgreSQL 隔離測試，涵蓋 Drive 綁定隔離、擁有者隔離、過期世代、共用引用、匿名存取及清除重套。遠端回滾先停止發布寫入、匯出快照／權限／引用／Drive 綁定，再依既有紀錄撤回無引用且確認由 FICTIO 建立的權限，保留來源不明的權限待處理；其後才以回滾 SQL 移除 RPC 與資料表。遠端回滾未執行。 |
| CI 與部署 | [PR CI](https://github.com/changmonica02/ORDO-FICTIO/actions/runs/47487541062)、[push CI](https://github.com/changmonica02/ORDO-FICTIO/actions/runs/47487536970) 均通過。固定 Preview READY 部署 `dpl_B8rCEJDpCVoF3FuGFJGtHnN9EpVE` 已回讀對應 `939e885`。未切換 Production。Vercel GitHub 安裝顯示受限制，連結同一專案回報 `repo_not_found`；本次以上傳指定提交檔案建置。 |
| NEXUS 唯讀查核與演練 | 查得共用 `pages` 以 `kind`、`creative_type` 表達創作分類，小說章節為 `novel_chapter`。`attachment_ids` 與 `primary_attachment_id` 為共用引用，`workspaceSync.ts` 仍依賴 `attachments`、`binaries`、tombstones 及 `apply_workspace_operations`；字典管理員及 OAuth 保留。沿用 NEXUS 既有 PostgreSQL 測試資料與 Migration，範本資料層隔離拆除／交易回滾 6 項斷言通過，工作區 7 項斷言通過，涵蓋同一附件仍被筆記引用、其他帳號資料保留、舊裝置重放拒絕、還原後資料一致。此結果涵蓋隔離樣本，尚欠全量正式 schema 及資料備份還原證據。 |
| 獨立登出阻礙 | NEXUS `AccountButton.tsx` 及 `AccountSettingsRow.tsx` 現行呼叫 `auth.signOut()`，預設全域撤銷；使用同一中央 Auth 時，NEXUS 登出仍會影響 FICTIO 的權杖更新。原任務限制 NEXUS 程式及正式環境唯讀，須另外取得 NEXUS 變更授權。 |
| 外部設定與人工驗收 | 固定 Preview 確認尚無 `FICTIO_SUPABASE_SERVICE_ROLE_KEY`，未登入發布測試回傳 503，使用者表示稍後設定。金鑰限 Preview 後須重新部署並驗收雙帳號、UUID、Drive 綁定、資料隔離、含圖匿名發布／同步／替換／撤權、共用圖、跨裝置草稿、其他創作類型。沿用先前已通過的七項。NEXUS 遠端最終依賴與帳號權限查核須集中切換 Supabase 組織。 |
| 尚未達成 | 拆分基礎就緒尚未達成。兩產品登出隔離、真實 Drive 發布與撤權、創作資源庫公開基礎及管理員流程、素材資料夾整體公開與完整非創作回歸仍有缺口。 |

### 2026-12-05 拆分基礎工程續作

| 範圍 | 實際證據與接續事項 |
| --- | --- |
| 已實作 | Draft PR #2 的 `98fa351` 對 Drive 讀取的暫時性網路錯誤、限流和伺服器錯誤加入有限退避，避免自動重送寫入。`3e89f0c` 在圖片移入 FICTIO 或 Drive 垃圾桶前重新讀取作品版本，保護仍被未刪除分支引用的圖片。跨裝置同時新增引用與移動素材仍需協調。 |
| CI 與 Preview | `3e89f0c` 的 [PR CI](https://github.com/changmonica02/ORDO-FICTIO/actions/runs/47485782374) 與 [push CI](https://github.com/changmonica02/ORDO-FICTIO/actions/runs/47485778202) 均通過。固定 Preview 已指向 READY 部署 `dpl_3ZBkhhGLVe5jcfxtLiGsh5v4hkjN`，回讀確認提交相符。GitHub 來源部署回報 `incorrect_git_source_info`，沿用基準部署的未變更檔案及指定提交的兩個變更檔案建置。自動部署未恢復。 |
| 資料庫隔離 | 本次唯讀確認 FICTIO 專案 public 無資料表、Migration 清單為空。既有 SQL 草案於隔離 PostgreSQL 通過 11 項斷言，涵蓋擁有者隔離、匿名唯讀、更新撤權，以及移除 RPC／資料表後重套。草案尚欠完整圖片權限生命週期，尚未形成最終 Migration 或提出遠端執行授權。 |
| NEXUS 唯讀稽核 | NEXUS 的範本資料層透過 `creation_template_mutate`，範本政策依賴公共字典的 `is_dictionary_admin()`。同步引擎讀取工作區 tombstones 與 binaries；健康紀錄 Migration 亦擴充 tombstone 類型，這些共用依賴需保留。地圖入口涉及 WorldMapManager、WorldMapCreator、WorldMapSyncStatus 和建置腳本。完整附件引用稽核、隔離拆分及備份還原演練仍待完成。 |
| 真實驗收 | 沿用前次七項通過。仍待中央既有 UUID、跨產品登出、權限與不同帳號隔離、Picker 取消與重新授權、雙裝置衝突與斷線、其他作品類型及含圖角色卡的發布、同步、撤權與匿名讀取。 |
| 拆分基礎就緒 | 尚未達成。公開發布與 Drive 權限建立、共用引用、補償及重試仍待實作；中央帳號整合、其他工作區與 NEXUS 演練仍有缺口。Supabase 目前授權 ORDO-FICTIO，下一次需要 NEXUS 遠端資料時再集中切換。 |

### 2026-12-05 公開圖片權限檢查與 Preview

產品 Draft PR #2 `16e8163` 新增角色卡的 Drive 圖片權限檢查，逐檔讀取即時資訊及逐頁查詢權限，區分既有公開、可提出分享、不可分享，拒絕資料夾與垃圾桶檔案。ORDO 登出保留 Drive 連結。三項隔離圖片權限檢查與 PR CI 47485155964 通過，固定 Preview 已指向 READY 部署 `dpl_4Dki259QoGxcQi4dymKQjrPWw4K2`。尚無 Drive 權限建立、共用引用追蹤、補償撤權、公開圖片匿名實測或產品端完整發布流程；遠端 Migration 未套用，未提出執行授權。

### 2026-12-05 中央帳號與公開資料層進度

Draft PR #2 `3aa4c81` 新增以 NEXUS ES256 JWKS 驗證簽章、issuer、audience、期限與 UUID，並向中央 Auth 核對使用者。公開角色卡 SQL 草案改用中央 UUID，將發布、更新與撤權限制於伺服器 RPC。隔離 PostgreSQL 已通過匿名唯讀、跨擁有者拒絕及回滾重套，合成權杖驗證通過 10 項檢查。遠端 Migration、固定 Preview 更新、真實中央登入及公開圖片仍待驗收。

使用者於 NEXUS Auth URL Configuration 加入 `https://ordo-fictio-test.vercel.app/`，確認兩筆 Redirect URLs 且保留既有規則。Vercel 以固定提交 `3aa4c81` 的 86 個 Git blob 建置，部署 `dpl_FKTT4xMAZwis1RQL4dMXpMiwrua4` 為 READY，固定別名已回讀確認。首頁及應用程式 HTTP 200，帳號程式包含中央 Auth 來源；公開卡端點 GET 回應 405。PR CI 47484366596 通過。真實中央登入、Drive 圖片權限及公開流程仍待驗收。未執行遠端 Migration。 發布端點待產品介面、Drive 圖片權限生命週期及伺服器金鑰整合。資料庫執行順序為資料表、RLS 與直接權限撤銷、匿名讀取 RPC、伺服器寫入 RPC。回滾先停用寫入並備份已發布資料，再移除 RPC 與資料表。

### 2026-12-05 真實服務整合驗收

- **產品基準**：沿用 [ORDO-FICTIO](https://github.com/changmonica02/ORDO-FICTIO) 的 `feature/fictio-v1-product`、[Draft PR #2](https://github.com/changmonica02/ORDO-FICTIO/pull/2)，最新產品提交仍為 [45782db](https://github.com/changmonica02/ORDO-FICTIO/commit/45782db3842f496c4a336c0c7b0f77d1619c8d24)。最新 PR CI [47476822830](https://github.com/changmonica02/ORDO-FICTIO/actions/runs/47476822830) 通過；PR 未合併。
- **Preview 部署**：沿用 Vercel 專案 `ordo-fictio-poc`，已將固定網址 [ordo-fictio-test.vercel.app](https://ordo-fictio-test.vercel.app/) 指向 READY 部署 `dpl_7R8riDHoEBje7tv8AECRwvm1upsf`，建置來源為既有產品提交 `45782db` 的重部署。回讀確認固定別名正確、首頁 HTTP 200、應用程式載入 `FICTIO_DRIVE_PREVIEW`。Preview-only 的 `FICTIO_SUPABASE_PUBLISHABLE_KEY`、`FICTIO_PICKER_KEY` 及 `FICTIO_DRIVE_PREVIEW=1` 已設定；未動 Production。Vercel 專案沒有連結 GitHub 儲存庫，因此沿用已核對提交來源重部署；自動部署整合仍未建立。
- **中央帳號**：已由 NEXUS 唯讀查核確認 Google 與 email 啟用、既有 Google identities 與 ES256 公開 JWKS。切回 ORDO-FICTIO 後，產品 Draft PR #2 提交 `b38a4ba` 將帳號客戶端改指向 NEXUS Auth，採 PKCE、FICTIO 專屬 session 儲存鍵及 local sign-out，匿名公開讀取仍由 FICTIO Supabase 處理。啟用 Preview 前需確認 NEXUS Auth 的固定 Preview 返回網址及設定 `FICTIO_ORDO_SUPABASE_PUBLISHABLE_KEY`。仍待用隔離帳號比對原 UUID、獨立工作階段、撤權及資料層的跨專案 JWT 驗證。
- **FICTIO 資料庫**：專案 `nfhhrrszncltxiuwyxty` 狀態 ACTIVE_HEALTHY；`public` 為 0 張資料表、0 筆 migration、0 個 Edge Functions，未套用任何 migration。`supabase/drafts/public_character_cards.sql` 已改為中央 UUID 與限制伺服器寫入，仍須另行取得遠端執行授權。待修正或確認 schema、RLS、撤權與刪除生命週期，完成隔離資料庫驗證、執行順序、資料保護與回滾演練後，再提出遠端 migration 執行授權。
- **Google OAuth 與 Drive**：2026-12-05 使用者在外部 Chrome 的固定 Preview，以既有 Google 測試帳號完成真實 Drive OAuth 授權。FICTIO 顯示 Drive 已連結及帳號名稱，未出現 `origin_mismatch`。人工 OAuth 初步驗收通過，證據範圍限該外部 Chrome 工作階段。沿用既有 Google Cloud 設定。Picker 取消及 Drive 重新授權仍待獨立驗收。
- **公開角色卡**：公開資料模型、匿名唯讀與圖片存取、更新及撤權尚未建立／驗收；尚無真實含圖片角色卡的匿名瀏覽及撤權證據，也未驗證私人素材隔離。
- **NEXUS 唯讀依賴稽核**：切換組織後查得 59 筆遠端 Migration，包含 `20261016062716 creation_template_library`。`pages`、`attachments`、`binaries` 及工作區 tombstones／receipts 有連到 `auth.users` 的擁有者外鍵；前三者的 RLS 含 `auth.uid()` 擁有者條件。五張創作模板表已存在，範本 SELECT 政策依擁有者、發布狀態或 `is_dictionary_admin()` 判定；四張模板相關表直接連到 `auth.users` 的外鍵未設定級聯刪除，帳號刪除路徑需另外驗證。此次僅唯讀，隔離拆分／回滾與真實跨專案登入尚待演練。
- **真實端對端驗收**：使用者於外部 Chrome 固定 Preview 及既有 Google 測試帳號回報七項通過：Picker 選圖、角色卡儲存、重新整理後資料保留、素材上傳、重新開啟後資料讀取、作品複製及垃圾桶還原。待驗收項目包括 Picker 取消、世界觀／小說／資源庫、複製引用與失敗清理、素材替換及連動、跨工作階段衝突／草稿保護、失敗重試與公開角色卡。

| 項目 | 判定 |
| --- | --- |
| Ready for Development | 是；既有產品分支與 CI 可繼續交付 |
| 拆分基礎就緒 | 否；中央身分、資料模型與安全公開流程、真實 Drive 和拆分回滾證據不足 |
| Ready for Split | 否 |
| Ready for Production | 否 |

### 2026-12-05｜FICTIO 創作編輯器與資料介面續作

| 範圍 | 實際結果與驗收 |
| --- | --- |
| 產品分支 | Draft PR #2 的 `feature/fictio-v1-product` head 為 [`34389bd`](https://github.com/changmonica02/ORDO-FICTIO/commit/34389bdb82d57bea8a6f56844b93d55babe68842)。沿用既有分支及 PR，未合併。 |
| 共用資料介面 | 結構化創作版本、素材讀寫與分享仍由 domain-facing data access adapter 呼叫，Google Drive 為目前來源；角色、世界觀及地圖編輯器不各自直接串接 Drive。 |
| 角色卡元件 | 保留使用／閱讀／版面三模式、原有通用元件、穩定欄位 ID、安全公式及自訂統計表；改為響應式網格，標準元件可同列最多三個，窄畫面自動堆疊。版面設計支援 300ms 觸控長按的區塊／元件拖曳，以及直接拖曳調整寬高；鍵盤移動控制仍可用。 |
| 衣櫃 | 可讀取角色 Drive 資料夾中的「衣櫃」及套裝子資料夾，切換套裝、瀏覽套裝圖片、預覽原圖，並將 Picker 選取圖片複製至指定套裝。選取套裝以資料夾 ID 保存，模板不攜帶私人選擇；分類子資料夾以穩定 appProperties ID 建立並重用。尚未提供 FICTIO 內重新命名套裝操作，Drive 直接更名後重開衣櫃會讀取新名稱。 |
| 世界觀與地圖 | 舊正文與欄位惰性轉為共用區塊資料並保留舊來源。世界觀可用相同三模式編輯器；地圖為可編排的大型區塊，多區塊可指向同一世界地圖專案 ID，讀者直接在世界觀內檢視，編輯時開啟既有地圖工作區。資料透過共用版本介面保存。 |
| 小說 | 保留單篇正文顯式轉章節、來源標記防重複搬入、章節增刪排序與閱讀偏好；獨立概述、閱讀目錄與字數統計已接線。 |
| 測試與 CI | [Actions #97](https://github.com/changmonica02/ORDO-FICTIO/actions/runs/47591081946) 建置與 45 項測試通過，涵蓋衣櫃資料夾 ID 儲存、模板隔離及既有編輯器、公式、地圖區塊與小說測試。 |
| Preview | 固定網址 [ordo-fictio-test.vercel.app](https://ordo-fictio-test.vercel.app/) 已指向 READY 部署 `dpl_BKANLTXy3vFjnajZ2TQs5yRBLRPY`，Vercel 回讀來源為 `34389bd`；首頁與 `/app.mjs` HTTP 200。未變更 Production，也未執行遠端 Migration。 |
| 尚待完成 | 角色基本資料照片選取、欄位定義與實際資料值全面拆分、正式世界地圖工具／圖層及 3D／展開檢視、創作資源庫投稿／版本／改編／管理流程仍待完成。 |
| 驗收限制與判定 | 本輪未以真實 Google Drive 帳號、雙裝置、匿名公開圖片或跨產品帳號進行端對端驗收；這些驗收不阻擋其他工程。拆分演練與完整公開資料流程未完成。Ready for Development：是；拆分基礎就緒、Ready for Split、Ready for Production：否。 |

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

### 階段目標｜ORDO × FICTIO 基礎工程與既有創作功能同步整合

直接接續 `feature/fictio-v1-product` 與 Draft PR #2，不新建分支或 PR，不另建驗證台。PR #1 僅作既有技術成果參考，必要且已核對的能力整合進正式產品。本輪接續既有基礎工程，同步開始完整創作功能移交；「拆分基礎就緒」仍是獨立驗收里程碑，但不再是開始移植元件的前置條件。優先沿用 NEXUS 成熟編輯器與元件，避免持續擴充將被取代的過渡性簡易編輯器。依賴具備即分批整合，不必等待所有基礎與分享驗收完成。Ready for Split／Ready for Production 仍須依正式規格完成完整功能、獨立驗收與回滾演練，不因流程調整降低標準。

#### 產品框架及基礎工作區

| 範圍 | 本輪交付要求 |
| --- | --- |
| 共用工作區 | 頂欄、側欄、手機與平板配置、功能導覽；帳號與設定可抵達，清楚顯示 Drive 連結、授權與儲存狀態。 |
| 創作首頁與列表 | 搜尋、排序、分類、建立及開啟項目；使用實際來源資料，不以假資料填補。 |
| 項目管理 | 建立、重新命名、複製、刪除及還原；依項目類型保護素材引用、權限及歷史。 |
| 共用編輯環境 | 統一儲存狀態、返回、短期草稿保護、錯誤提示及失敗重試；沿用或收斂既有資料存取介面，將編輯器的資料讀寫、素材讀取及儲存與 Drive 實作解耦，不讓各元件自行串接 Drive，不建立第二套正式資料來源。 |
| 功能承接 | 角色卡、世界觀（含世界地圖）、小說及創作資源庫沿用既有工作區、編輯器與元件能力，依正式規格分批移植並接通資料介面；素材管理與垃圾桶可抵達。 |
| 獨立運作 | 不需透過 NEXUS 開啟、登入或載入其程式；獨立建置、部署與驗收。 |

配置方向：頂欄顯示 FICTIO、目前工作區、帳號與設定；側欄提供首頁／角色卡／世界觀／小說／創作資源庫／素材管理／垃圾桶等可抵達入口，角色卡與世界觀維持正式規格的創作分類、小說獨立入口。主要內容區提供標題、搜尋、適用的分類排序、建立操作及作品列表或卡片，進入項目後顯示對應編輯工作區；Drive 連結與儲存狀態置於適當且易查閱的位置。窄畫面適應手機與平板，不強制照搬桌面排列。此為接續工程配置方向，不是固定尺寸、視覺樣式或七個同級導覽的正式定案；不得擅自變更產品規格中的功能歸屬。

#### 工作流程與階段驗收

以下依依賴關係推進，不是要求每一階段全面驗收通過後才開始下一階段。基礎工程與功能移交同步進行，已完成且符合最新規格的實作、測試與部署成果直接沿用。

1. **進度復原與最低必要基礎**：先核對既有 PR、提交、CI、固定 Preview、金鑰設定及已套用 Migration；保留中央帳號、Drive 連線、資料隔離及既有儲存能力。優先修正影響安全或阻礙元件整合的問題，包括作品資料夾專屬歸屬及跨作品引用限制。保留既有 NEXUS UUID、Google 身分、登入方式、管理員權限及非創作資料；不得以 email 合併身分。真實跨帳號與獨立登出驗收可與其他可獨立執行工作並行，但未通過不得宣告就緒。
2. **既有編輯器移交與共用資料介面同步整合**：稽核 NEXUS 現有編輯器、資料格式及依賴，優先移植角色卡三模式、版面、文字／數值與通用元件、表格、公式、範本；保留成熟互動及運算能力。沿用或收斂共用資料存取介面，集中處理結構化資料讀寫、穩定 ID、素材讀取、自動儲存、版本與錯誤狀態；不得每個元件各自接 Drive，也不得先搬完整介面而把所有資料相容性問題留到最後。衣櫃、插圖、雜圖等依實際 Drive 資料夾結構同步整合。按相依性分批完成移植、介接、測試及修正；其餘世界觀與地圖、小說、創作資源庫中可獨立執行的工作同步承接，避免重寫已可沿用的編輯器。
3. **Preview 私人作品整合驗收**：保留隔離測試帳號建立角色卡及其他測試作品的能力，不新增複雜功能封鎖機制。正式使用者尚不開放未完成的產品；未介接元件不得假裝能正式儲存。每批元件以實際資料驗證新增、編輯、刪除、儲存、重開及相依引用；完成私人角色卡的三模式、資料、版面、公式及素材整合。同步完善 Drive 綁定／解除／重新授權／更換帳號、系統資料與素材隔離、上傳／外部新增／改名／移動、垃圾桶與還原、雙裝置衝突及斷線／容量／授權失敗保護。隔離測試不代替真實 Drive 驗收。
4. **公開角色卡整合**：私人角色卡閱讀器、資料與素材行為穩定後，使用同一套完整閱讀渲染能力接續既有公開資料層，完成角色專屬資料夾分享、匿名唯讀、更新、撤權、原圖及私人隔離；不再擴充將被替換的簡易公開閱讀器。可提前執行獨立的資料夾權限、匿名讀取、權限來源保護及安全測試；完整公開流程驗收仍不可省略。依最新素材規格驗證舊權限及引用的安全處置，確認替代機制有效後才退場不再需要的跨作品引用計數與逐檔協調。
5. **完整功能及拆分準備驗收**：依正式規格逐項完成角色卡、世界觀與地圖、小說及創作資源庫等功能移交；未完成的複雜公式、進階排版、地形工具、投稿及管理員流程仍須驗收。以隔離測試帳號執行完整端對端流程，確認既有 UUID、獨立登入／登出、跨產品及跨帳號隔離、非創作資料保留、完整 Drive 生命週期與公開分享。持續盤點 NEXUS 創作專屬與共用依賴、資料所有權、附件及同步，完成隔離遷移、備份還原與回滾演練；不刪正式資料、不切換正式環境。拆分基礎就緒及 Ready for Split／Production 依各自實際驗收證據分別判定。
6. **正式拆分**：待 FICTIO 完整承接且 NEXUS 非創作功能、帳號、資料、權限及回滾驗收通過後，另依明確授權執行正式清理與切換。不得提前移除 NEXUS 創作程式、資料表或共用資源。

本輪持續執行可獨立完成的基礎工程及功能移交，不因單一里程碑尚未達成而中止其他工作。長期版本回收、進階同步最佳化與生態系資料庫分工等已記錄技術債可依風險後續處理，不延後作品歸屬、資料契約、儲存介面及必要安全隔離，也不取消正式驗收要求。不新增 ORDO 主 App、強制產品切換、跨產品自動登入、自有容量、跑團或未確認的產品功能。不新增 docs 文件、分支或 PR；使用既有 Draft PR #2 分批提交，更新本交接的實際成果與阻礙，保留正式規格及歷史的權責。若其他儲存庫需要寫入而沒有既有適用且已授權的分支，先完成唯讀稽核及 FICTIO 可執行部分，明列阻礙，不自行新建分支或直接寫入 NEXUS main。不得把尚未執行的驗收標為通過。

### 接續執行與驗收
- 世界觀依同一正式規格逐項核對 FICTIO 實作；舊 NEXUS 測試不得當作 FICTIO 驗收。優先確認獨立海岸工具、河湖重新對齊與錯誤定位、河流批次與高度交易、地圖圖層、人文資料、3D／展開檢視、真實觸控、生成品質及保存重開；區域高解析度、附屬空間等未定細節先確認。查核 Azgaar 建置依賴及乾淨建置，未確認前不得移除必要 vendor 或授權。重型 Worker 與瀏覽器歷史受阻項目核對最新 CI，不預設仍失敗或已通過。舊原型數值與相容方案僅供追溯，不重新執行原型或舊資料遷移。
1. 直接接續正式產品 PR #2，避免重做驗證台。依上述同步整合流程分批搬移既有創作能力；依 [FICTIO 規格索引](../FICTIO/README.md) 逐項比對。保留原產品程式及正式資料直到獨立功能驗收。
2. 使用隔離測試帳號核對 Preview 實際來源的 OAuth 授權與 Picker 設定、登入與重新授權、憑證到期及帳號隔離。正式綁定及長期授權仍待完成；不公開管理憑證。
3. 實測 Drive 雙向素材操作、原圖、批次部分失敗、同名、外部新增、移動、垃圾桶及還原；不得操作無關素材。
4. 實測兩裝置同改、斷線、容量不足、版本衝突、備份與中斷還原。隱藏資料區整區遺失的獨立備份及完整匯出仍屬待確認產品設計，見 [Google Drive 規格](../FICTIO/規格/Google%20Drive.md)。
5. 私人完整閱讀器及素材行為穩定後，完成公開角色卡完整匿名唯讀、原圖、更新、撤權與私人資料隔離；提前執行可獨立的安全驗證，確認僅撤銷 FICTIO 建立的公開權限。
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
