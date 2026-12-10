# handoff 交接 — ORDO 共用工程

更新：2026-12-09（台灣時間）。依 [docs文件規範](docs文件規範.md) 及 [ai實作準則](ai實作準則.md) 維護。本文件記錄工程現況與接續資訊，不新增實作、合併或發布授權。歷史見 [HISTORY](../HISTORY.md)；[整理前固定版本](https://github.com/changmonica02/ORDO-DOCS/blob/c358b84ff26a95b5a151ed78e551bf598cff4ce4/HANDOFF.md)。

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

**永久開發分支制度（2026-12-10）**：依 [AI 實作準則](ai實作準則.md#分支測試與發布)。NEXUS `develop`（自 main `316c2e3` 建立，CI `9d3e9e1`、停用自動部署 `bf4af92`），固定 Preview [ordo-nexus-test.vercel.app](https://ordo-nexus-test.vercel.app) 指向 READY 的 `316c2e3`；FICTIO 沿用原分支與固定網址，CI `d61fe5e`；Desktop Companion 沿用 `feature/m0-technical-foundation`，CI `30ceaa0`，固定 Preview [ordo-creator-studio-test.vercel.app](https://ordo-creator-studio-test.vercel.app) 指向 `a5c90ae`。三者日常 CI 修改已提交、結果待核對；未合併或正式發布。NEXUS 自動刪除分支仍啟用；FICTIO、Desktop Companion 已停用。GitHub 管理權限限制阻礙分支保護設定。NEXUS Vercel Supabase 變數僅配置 Production，Preview 帳號與資料隔離尚未完成；Creator Studio 與 NEXUS 保留現有登入保護。Player 工程停止狀態不因本次 CI 設定而解除。

## 索引

- [ORDO 與文件管理](#ordo)
- [NEXUS](#nexus)
- [FICTIO](#fictio)
- [Desktop Companion](#desktop-companion)

<a id="ordo"></a>

## ORDO 與文件管理

個別區段最後工程更新日期未記錄；本次規範整理不代表產品拆分或其他工程已重新授權。

### 接續基準
- 文件庫 [ORDO-DOCS](https://github.com/changmonica02/ORDO-DOCS) main；整理前基準 c358b84ff26a95b5a151ed78e551bf598cff4ce4。產品規格見各產品索引；跨產品決策見 [生態系規格](../ORDO/生態系規格.md)、[拆分與遷移](../ORDO/產品拆分與遷移.md)。
- FICTIO 已整合為八份文件，地圖補充及研究已歸入 [世界觀](../FICTIO/規格/世界觀.md)、歷史與來源；Desktop Companion 已完成 Creator Studio／Player 分離及 PSD 整合；生活已按功能重整；仍須核對其他 NEXUS 規格，全面排除文件中的技術架構、工程狀態及重複歷史，核對需求與相對連結。來源索引保留根目錄 [SOURCES](../SOURCES.md)；文件規範、AI 實作準則與交接集中於本資料夾。其他架構建議尚未確認或執行。已獲授權先移除確認收錄的重複規格及歷史截圖；其餘待完整性與依賴稽核後處理。
- 保留既有 ORDO 身分、非創作資料、共用附件及原始 Drive 素材。舊創作測試資料可捨棄，但正式拆分及清理尚未放行；先確認 FICTIO 完整功能、帳號、資料安全及遷移復原演練。不得直接切換正式環境。

<a id="nexus"></a>

## NEXUS

工程狀態：Life V3 已合併；後續工作待本輪指令授權。個別區段最後工程更新日期及當時採用的規格提交未記錄，接續時核對。

### 接續基準與交付
- [儲存庫](https://github.com/changmonica02/Nexus)；Life V3 [PR #244](https://github.com/changmonica02/Nexus/pull/244) 已合併，合併提交 5982df3de06c342b51ad65294a60a3e537ae5131。前序 #241、#242、#243 均已合併，不重啟舊分支或舊功能凍結。文件清理 [PR #245](https://github.com/changmonica02/Nexus/pull/245) 已獲授權合併，main 基準 `316c2e3113e10ed46347fc9a74c7632f83633f6b`；產品程式未更動，13 份驗證 SQL 保留於測試 fixture，完整 CI 16 組通過，未操作正式資料庫。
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

### 後續待辦（不自動授權）
- 筆記與文件：核對紙張、長段落、超高合併格、長雙欄、手動分頁、預覽與列印一致。
- 世界地圖創作能力接續移交 FICTIO，正式拆分前仍保護 NEXUS 現有資料與功能。
- 小米手環與生活的連動規劃
- 字卡的網路不穩時稍後上傳不影響作答
- 字典與學習：核對 catalog 第一義項摘要及 Word 詞性、快速建立構詞舊文案、一般匯入容錯與 Exchange v2；Android Chrome／PWA、iPad Safari 的朗讀、組字、觸控、離線冷啟動、Session 與真實跨裝置驗收仍待核對（歷史人工驗收 #60、發音 #195）。舊差距先確認現況，不自動重做。
- Life 與共用介面：核對歷史原支出關聯、跨期／提前／部分結算與撤銷、刪除後不重生、手機財務子頁、自訂欄位、標題、草稿及返回狀態；依現行規格逐項驗收，不恢復舊凍結。
- 正式遷移保護：歷史 B2 十份字典 Migration 已由 ledger `20261115054149` 合併套用；單例及例句約束對應 `20261115091246`／`20261115073017`／`20261115073539`。部分本機版本與正式 ledger 不同，生活清單舊 SQL 亦有未登錄情形；先核對實際 schema、RPC、權限與備份，不盲目補跑。其他歷史映射及回復限制見 [原 ARCHITECTURE](https://github.com/changmonica02/Nexus/blob/0b946681f2916e0d471463fe42fd14e7c986538b/docs/ARCHITECTURE.md) 與 [Life 正式遷移紀錄](https://github.com/changmonica02/Nexus/blob/0b946681f2916e0d471463fe42fd14e7c986538b/docs/life-release/production-migration-20261129.md)。


<a id="fictio"></a>


## FICTIO

最後工程更新：2026-12-10（台灣時間）。採用規格基準 `cffa534` 及本次使用者確認需求。17aa98f 完成圖片及三模板改良、修正建置錯誤，日常 Push／PR CI 通過並已部署固定 Preview；2572a75 提交選取後拖曳、浮動工具、穩定中央畫布、緊湊雙欄、外觀分頁及側幅圖片，日常 Push／PR CI 通過。ef0ad31 補強浮動操作、直接新增、長文定位、側幅選擇器與引用測試，並更新瀏覽器驗收流程；最新日常 CI 執行中，完整 Chromium／WebKit、實際畫面與真實裝置仍未驗證。側幅圖片沿用整卡公開權限，不另立機制。

### 接續基準與授權

- [儲存庫](https://github.com/changmonica02/ORDO-FICTIO)，分支 `feature/fictio-v1-product`、[Draft PR #2](https://github.com/changmonica02/ORDO-FICTIO/pull/2)，最新已核對 head 為 [ef0ad31](https://github.com/changmonica02/ORDO-FICTIO/commit/ef0ad31afdb05f168a8c17307334be98d24503c1)。接續時重新核對遠端及適用正式規格。
- [固定 Preview](https://ordo-fictio-test.vercel.app/) 指向 17aa98f 的 [READY 部署](https://ordo-fictio-ob0mnnzqp-lalala16.vercel.app)，部署 ID `dpl_EJFMmtXCZMky8zVcgnCUbiicXKqc`；已回讀別名確認。前版 ef7bde7 `dpl_6qU9zAT83fZsozcgyctqaW26gJrs` 保留供回復。ef0ad31 尚未部署，Production 未變更；完整瀏覽器與實機驗收待執行。
- 部署依共用 AI 實作準則：產品分支 `vercel.json` 已停用 Git 自動部署，GitHub Actions 自動測試維持。使用者要求「部署」時，手動建立指定分支最新提交的 Preview，建置成功後直接更新 `ordo-fictio-test.vercel.app`；建置失敗保留原版本，不變更 Production 或其別名。最新部署與別名須回讀確認。
- 正式切換、合併、OAuth 正式發布、實際資料清除及 Ready for Split 尚未放行。保護 ORDO 身分、其他產品資料、原圖與既有 Drive 綁定；可捨棄的測試創作及不建立舊素材遷移工具的範圍依 [Google Drive §4.5](../FICTIO/規格/Google%20Drive.md#45-效能及既有資料)，不等於授權清除。2026-12-10 使用者確認現有 FICTIO 資料均為可遺棄測試資料，不建立舊色票相容或遷移機制；遠端資料由使用者另行清理。
- 正式規格見 [FICTIO 索引](../FICTIO/README.md)、[產品規格](../FICTIO/規格/產品規格.md)、[角色卡](../FICTIO/規格/角色卡.md)、[Google Drive](../FICTIO/規格/Google%20Drive.md)、[小說](../FICTIO/規格/小說.md)、[創作資源庫](../FICTIO/規格/創作資源庫.md)、[世界觀](../FICTIO/規格/世界觀.md)；NEXUS 僅供共用介面及移植參考。

### 當前實作狀態

| 範圍 | 已交付與現況 |
| --- | --- |
| 帳號與 Drive | 由 Drive 工作階段 API 回傳已核對的 ORDO UUID，避免啟動重複驗證；查詢異常仍可獨立確認中央帳號。沿用服務端加密長期憑證、到期更新與租約，以及公開卡／待撤權的換綁與解除保護。Preview 原 `invalid_client` 問題已修復，真人授權仍待驗收。設定頁採帳號、連線服務、資料管理及關於 FICTIO 四區；保留既有換綁／解除／重新授權、備份與副本還原，明示不含私人原圖。 |
| 資料載入 | 先讀取已核對帳號與綁定的記憶體及 IndexedDB 快取，再依 Drive Changes API 背景核對；內容按需讀取，沿用圖片根目錄及素材授權核對。可逆操作先反映本機，同裝置分頁協調工作順序，以預先保留的 Drive 檔案 ID 防止重複寫入；不同裝置的並行版本可保留並確認。 |
| 共用介面 | 單欄側欄與帳號面板沿用。同步中、等待、失敗與授權異常收於右上入口，可查看待同步項目、重試及下載失敗草稿。工作區不持續顯示重複同步文字；新確認的角色卡專用置中儲存狀態尚待依正式規格重構。 |
| 角色卡 | 已實作編輯／檢視共用卡面、底部分頁、捲動保留、直接編輯、情境工具、指定位置插入、圖片來源、作品總覽及返回；既有表格公式、獨立網格、尺寸與碰撞、容器、普通頁、唯一衣櫃、隱藏復原、封面及私人模板接續使用。本次將基本資料與鍵值欄位整合為單一可直接填寫的多欄位元件，每排 1–4 格、依序比例排列、欄位佔格與排序；新版色票及兩分頁左側面板、四區屬性已提交。保留表格直接新增列及左上嵌入標籤。完整改版見下。 |
| 衣櫃、圖片集與垃圾桶 | 套裝與圖片沿用版本及歸屬核對。垃圾桶移入與還原先更新介面；永久刪除先核對公開撤權，分批清除相依歷史並保留最終刪除標記，支援中斷及部分完成後接續。使用者原圖與原有分享適用既有權限邊界。 |
| 世界觀 | 部分實作：原地圖編輯器、省界保護、宗教重疊與顯隱、地標／城鎮配置、位置鎖定、摘要與正文、同圖宗教與地標雙向關聯。 |
| 小說、資源庫及公開角色卡 | 部分實作：既有章節、私人模板版本、資源結構預覽、發布／撤權、帳號設定及經驗證檢舉者個人歷程；完整真實權限流程待驗收。 |
| 公開資訊頁 | 已實作匿名可讀的 `/about/`、`/privacy/`、`/terms/`、`/help/`、`/data-deletion/`、`/licenses/`，登入與設定入口、建置時產生第三方授權文字；不初始化私人工作區。法律內容仍待營運者確認，非已核定公告。 |

### 剩餘工作及待確認（不自動授權）

後續改版分三次獨立授權、實作及驗收，依序完成，不合併為一輪；接續既有產品分支與 Draft PR，先核對最新遠端、CI 及 Preview，不以歷史通過結果代替新驗收。

1. **全站改版**：依[產品規格](../FICTIO/規格/產品規格.md)統一全域頂欄、正式分類側欄、總覽標題／搜尋／排序／網格清單／作品卡、特殊管理頁、共用基礎元件、狀態及響應式；實際遷移全部適用頁面，專用頂欄共用真正置中狀態並取消作品切換下拉。保留功能、權限、資料及既有導覽。世界觀預設地圖縮圖與地圖效能細節於第三次接續。四張正式參考圖已嵌入產品規格，實際部署須逐項比對。
2. **角色卡改版**：依[角色卡 §4–7](../FICTIO/規格/角色卡.md)及兩張已收錄目標圖完成三欄畫布、全寬分頁、緊湊多欄位、控制點、情境屬性及衣櫃三區、下方新增套裝；頂欄不再有名稱旁切換箭頭，沿用第一次共用架構。保留獨立網格、資料引用、表格、元件及跨裝置能力。以實際部署截圖逐項比對，尚未完成。
3. **世界觀改版**：依[世界觀](../FICTIO/規格/世界觀.md)完成自然工具子頁、共用底部四操作工具列、河流直接選取與原地屬性、控制點增減、河口磁吸／較長脫離、定位／刪除置底、整批保存與右上重新生成河網；檢視原樣僅移除進階顯示，外層側欄沿用 NEXUS，人文不處理。接續地圖縮圖、既有快照讀取效能、相同種子渲染比對及真實觸控驗收。海岸頂點未定案不擴充，核心演算法不任意修改。五張正式參考圖已嵌入世界觀規格，實際部署須逐項比對。

既有人文待辦（政治體／行政區／文化詳情、文化重疊、宗教影響／管轄／聖地、未配置政治體與候選預覽）保留但不納入三次改版；球體／二十面體投影、海岸頂點、湖泊工具、六角地圖及局部高解析度維持既有暫緩或待確認範圍。

- OC／D&D／CoC 完整模板經使用者確認延後；保留現有模板與通用元件、公式、資料、排版、表格及私人模板保存，完整逐欄重現與專項驗收由使用者日後處理。
- Google OAuth：目前記錄為 External／Testing，scope 為 `drive.appdata`、`drive.file`，不擴大權限；Testing 非基本 scope 更新權杖七天到期、測試使用者上限 100。正式 External 仍需品牌驗證。管理者須確認營運者控制且可驗證的公開網域；Vercel 共用子網域資格尚未確認，若不能驗證須另用已擁有並映射的網域。設定候選為固定 Preview 的 `/about/`、`/privacy/`、`/terms/`、回呼 `/api/drive-connection`、授權網域 `ordo-fictio-test.vercel.app`；回呼與 Preview 憑證已由管理者設定，不再要求重做已修復的 Secret 操作。依 [品牌驗證](https://support.google.com/cloud/answer/13464321)、[網域驗證](https://support.google.com/cloud/answer/13804266)、[scope 分類](https://developers.google.com/workspace/drive/api/guides/api-specific-auth?hl=zh-tw) 及 [Testing 限制](https://support.google.com/cloud/answer/15549945) 於發布前核對。
- 法律公告待營運者確認法定名稱、地址／聯絡方式、支援信箱、生效日、適用法律、Google API 資料處理供應商、ORDO 帳號刪除管道、服務端刪除範圍及申請期限。

### 驗收與阻礙

| 項目 | 最近已知結果及剩餘驗收 |
| --- | --- |
| 工程驗證 | 5444a7c [日常 Push CI](https://github.com/changmonica02/ORDO-FICTIO/actions/runs/48464469650) 通過檢查、建置、單元測試；ef7bde7 [Push CI](https://github.com/changmonica02/ORDO-FICTIO/actions/runs/48464652434) 與 [PR CI](https://github.com/changmonica02/ORDO-FICTIO/actions/runs/48464658537) 均通過。CI 已依永久分支制度區分日常及完整回歸，Draft PR 不自動跑瀏覽器；完整 Chromium／WebKit 與真實觸控仍待執行。40f0918 為前版固定 Preview；086e88e [Push CI](https://github.com/changmonica02/ORDO-FICTIO/actions/runs/48456669035) 程式檢查、建置、單元測試通過，Chromium 直接拖曳斷言失敗，WebKit 未執行。c75cead 整合編輯與實際網格、左右面板開合，Push CI 通過；前版 1f79869 [Push CI](https://github.com/changmonica02/ORDO-FICTIO/actions/runs/48452977038) 與 [PR CI](https://github.com/changmonica02/ORDO-FICTIO/actions/runs/48452987324) 均通過。歷史 0f62baa 的 [Push CI](https://github.com/changmonica02/ORDO-FICTIO/actions/runs/48452280529) 型別／程式檢查、建置及單元測試通過，Chromium 在舊版未開啟版面工具即選取元件的步驟失敗；1f79869 修正測試流程及工具列焦點／歷史按鈕更新，待完整回歸。前一基準 dda2081 的 [Push CI](https://github.com/changmonica02/ORDO-FICTIO/actions/runs/48444640069) 與 [PR CI](https://github.com/changmonica02/ORDO-FICTIO/actions/runs/48444645639) 均通過型別／程式檢查、建置、123 項測試、Chromium 四尺寸完整回歸及 WebKit 同步／導覽／Drive 專項。設定頁測試原因為 `filter(has)` 內部錯誤限定 #app，已修正兩處相對選取，不延長等待、不刪測試。固定 Preview 資產已核對，設定頁及正式參考圖的實際渲染視覺比對仍未完成。歷史基準 3dad49c 型別檢查、建置、123 項測試、Chromium 四種視窗尺寸及 WebKit 同步／導覽通過。Chromium 另驗證多欄位的欄數、跨欄、窄版面板收合與檢視模式。[PR CI #470](https://github.com/changmonica02/ORDO-FICTIO/actions/runs/48269828550)。歷史基準 ff3b6d7 型別檢查、建置、120 項測試、Chromium 完整回歸（四種固定尺寸及分割視窗測試）與 WebKit 同步／導覽專項通過。雙工作階段衝突、斷線復原、分頁關閉重開及部分永久刪除接續皆以模擬 ORDO／Drive 驗證。另在雲端執行環境驗證換綁隔離、原 Drive 重新授權續傳及清空部分失敗後重試。[Push #455](https://github.com/changmonica02/ORDO-FICTIO/actions/runs/48229348461) · [PR #456](https://github.com/changmonica02/ORDO-FICTIO/actions/runs/48229355482)。 |
| OAuth 與資料庫 | Preview 憑證修正及診斷回歸見 [13d80a6](https://github.com/changmonica02/ORDO-FICTIO/commit/13d80a6dc8a93a6892a1dae64213acb1c2c109f3)、[Actions #450](https://github.com/changmonica02/ORDO-FICTIO/actions/runs/48191018185)。歷史確認公開角色卡與創作資源庫兩筆 migration 已登錄，持久綁定及舊版解除保護遷移已套用 Preview；既有綁定保留。不得據此推定正式環境已套用，接續核對 ledger。 |
| 真人帳號及同步 | 待原 Google 帳號授權、回呼成功、同一綁定的長期憑證寫入與更新、重新整理、登出再登入、第二裝置恢復、工作階段到期／撤權／換帳、雙裝置衝突、草稿復原及跨產品獨立登出。Testing 到期與正式發布後的長期授權須分別驗證。 |
| 效能 | Chromium 模擬 125 筆作品版本、另有 8 筆待刪除歷史，每請求延遲 80 ms、五輪中位數（每輪三次暖重整）。411de16 → ff3b6d7：冷啟動 410 → 400 ms（3 → 3），暖重整至工作區可操作 361 → 190 ms（3 → 1），帳號狀態恢復 181 → 183 ms（2 → 1），移至垃圾桶畫面更新 907 → 157 ms（7 → 0），永久刪除實際確認 2,854 → 1,332 ms（28 → 20）。暖重整後背景仍核對 Drive 變更。真人帳號及行動網路數據待量測。 |
| 實體裝置與角色卡 | 固定 Preview 角色卡入口可載入，工作區需要 ORDO 登入與 Drive 綁定。從空白卡開始的完整操作、新目標圖的部署視覺比對仍待驗收。待 iPad Chrome 分割視窗、手機／平板觸控、虛擬鍵盤、尺寸、選單、分頁、直接編輯、排版、小說章節返回與素材操作。基準 1bab8f2 的垂直分頁、選單外框、重整要求更新及載入緩慢曾未通過使用者驗收；新版模擬已驗證部分修正，真人複測仍待執行。 |
| 圖片、衣櫃及垃圾桶 | 模擬移入、還原、部分刪除失敗及重開接續已驗證。真實 Picker、圖片集外部異動、原圖保護、公開角色卡撤權及清空垃圾桶仍待實際操作。 |
| 公開與權限 | 待匿名整卡含圖發布／更新／撤權，資源庫投稿者、檢舉者及管理員的完整真實權限流程。六公開資訊頁匿名進入、重整、導覽、手機寬度及不呼叫私人 API 的歷史回歸見 [Actions #448](https://github.com/changmonica02/ORDO-FICTIO/actions/runs/48184080208)；法律及網域驗證仍待營運者。 |
| 正式發布 | 未執行；不得以 Preview 或 CI 通過替代。 |

真人驗收使用[固定 Preview](https://ordo-fictio-test.vercel.app/) 專用 ORDO 測試帳號、原 Drive、含角色卡／圖片／衣櫃／小說及可公開測試資料的兩台實體裝置。歷史部署、診斷、各功能逐輪驗收及完整量測條件見[整理前固定交接](https://github.com/changmonica02/ORDO-DOCS/blob/784b4e165752878657797e44513fed3a404322d4/%EF%BC%88%E5%BF%85%E7%9C%8B%EF%BC%89%E6%93%8D%E4%BD%9C%E8%A6%8F%E7%AF%84%E8%88%87%E6%B5%81%E7%A8%8B/handoff%E4%BA%A4%E6%8E%A5.md#fictio)、[HISTORY](../HISTORY.md) 與 PR #2。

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