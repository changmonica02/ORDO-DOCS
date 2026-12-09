# handoff 交接 — ORDO 共用工程

更新：2026-12-09（台灣時間）。依 [docs文件規範](docs文件規範.md) 及 [ai實作準則](ai實作準則.md) 維護。本文件記錄工程現況與接續資訊，不新增實作、合併或發布授權。歷史見 [HISTORY](../HISTORY.md)；[整理前固定版本](https://github.com/changmonica02/ORDO-DOCS/blob/c358b84ff26a95b5a151ed78e551bf598cff4ce4/HANDOFF.md)。

## 共用交接須知與格式

每輪交付或明確停止、授權變更時更新相關產品區段。保留有效需求與接續證據；完成或失效的待辦移出現行清單，必要歷史歸入 HISTORY。正式規格以連結引用，避免平行正文。

| 區段 | 必要資訊 |
| --- | --- |
| 接續基準與授權 | 個別更新日期（台灣時間）、工程狀態、儲存庫、程式與 ORDO-DOCS 規格提交、分支、PR、適用 Preview／環境及授權界線。 |
| 本輪工作 | 確認目標、優先順序、排除事項、特殊限制、相關規格與完成條件。 |
| 已交付 | 實際成果、提交／PR、重要決策與影響。 |
| 剩餘工作 | 本輪缺口、後續已確認待辦分列；依需要提供依賴、規格及接續方法。 |
| 驗收 | 交付層級、驗收項目、狀態、對應提交／環境、條件、結果及證據連結；區分模擬與真實驗收。 |
| 阻礙與待確認 | 阻礙、影響、必要人工操作或授權、暫緩／凍結事項及可接續工作。 |

驗收狀態：通過／失敗／未執行／受阻／延後／不適用。延後記錄依據，未知資料明示未核對。依實際需要使用表格或段落；既有區段於相關工程更新時逐步統一，不為排版刪除有效資訊。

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
- 已集中原始文字文件、分離字典與學習、統一歷史與交接、移除 13 份獨立驗收文件並將有效條款納入正式規格。FICTIO 完整整合後全庫現有 36 份；91 份附屬資產僅保留來源連結。
- FICTIO 已整合為八份文件，地圖補充及研究已歸入 [世界觀](../FICTIO/規格/世界觀.md)、歷史與來源；Desktop Companion 已完成 Creator Studio／Player 分離及 PSD 整合；生活已按功能重整；仍須核對其他 NEXUS 規格，全面排除文件中的技術架構、工程狀態及重複歷史，核對需求與相對連結。來源索引保留根目錄 [SOURCES](../SOURCES.md)；文件規範、AI 實作準則與交接集中於本資料夾。其他架構建議尚未確認或執行。已獲授權先移除確認收錄的重複規格及歷史截圖；其餘待完整性與依賴稽核後處理。
- 保留既有 ORDO 身分、非創作資料、共用附件及原始 Drive 素材。舊創作測試資料可捨棄，但正式拆分及清理尚未放行；先確認 FICTIO 完整功能、帳號、資料安全及遷移復原演練。不得直接切換正式環境。

<a id="nexus"></a>

## NEXUS

工程狀態：Life V3 已合併；後續工作待本輪指令授權。個別區段最後工程更新日期及當時採用的規格提交未記錄，接續時核對。

### 接續基準與交付
- [儲存庫](https://github.com/changmonica02/Nexus)；Life V3 [PR #244](https://github.com/changmonica02/Nexus/pull/244) 已合併，合併提交 5982df3de06c342b51ad65294a60a3e537ae5131。前序 #241、#242、#243 均已合併，不重啟舊分支或舊功能凍結。文件集中後清理 PR #245 已合併，main 基準 `316c2e3113e10ed46347fc9a74c7632f83633f6b`；產品程式未更動。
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
- 文件退場：[PR #245](https://github.com/changmonica02/Nexus/pull/245)，提交 `e942cac`，移除舊規格及發布資料包，13 份驗證 SQL 原樣移至測試 fixture；完整 CI 16 組通過，經使用者授權合併 main（`316c2e3`）；未操作正式資料庫，正式部署未核對。

<a id="fictio"></a>


## FICTIO

### 共用導覽與帳號狀態（2026-12-09）

- 接續 ORDO-DOCS `0c4cc48`、`feature/fictio-v1-product` 與 [Draft PR #2](https://github.com/changmonica02/ORDO-FICTIO/pull/2)。[產品提交 411de16](https://github.com/changmonica02/ORDO-FICTIO/commit/411de1654bfbe025f3410882aeceaffb1e3236f4) 已上 [固定 Preview](https://ordo-fictio-test.vercel.app/#settings)。部署 `dpl_2mPqrYUPEY6BPCEuaBZeRBxV53w8` 為 READY，固定網址已回讀對應提交。
- 主導覽維持原分類及單欄排列，短視窗可在側欄內捲動。右上按鈕控制帳號面板，點擊外部、切換頁面、按 Escape 或視窗縮放時收起。正常登入與自動恢復顯示在帳號面板，綁定確認及手動恢復顯示四秒通知，Drive 異常可由帳號入口查閱或處理。帳號、Drive 持久綁定、OAuth 與資料庫行為沿用原流程。
- 型別檢查、建置、118 項測試、四種固定視窗的瀏覽器回歸及同一頁面 15 次來回縮放通過。Chromium 通過完整瀏覽器回歸，WebKit 通過共用導覽、15 次縮放與 Drive 提示專項。測試使用模擬 ORDO／Drive 回應，涵蓋觸控、鍵盤、頁面切換、異常保留與成功通知消失。[Push #451](https://github.com/changmonica02/ORDO-FICTIO/actions/runs/48212001657) · [PR #452](https://github.com/changmonica02/ORDO-FICTIO/actions/runs/48212009818)。
- 待實機驗收 iPad Chrome 分割視窗與使用者帳號狀態。前一輪的真實 OAuth 回呼、長期憑證寫入及重整恢復沿用下列交接。

### Drive OAuth 連線故障（2026-12-09）

- 2026-12-09 已修復 Preview 的 OAuth 用戶端設定。對同一 Client ID 以合成授權碼直接測試，管理者提供的兩組憑證皆得到 `400 invalid_grant`，對照錯誤憑證得到 `401 invalid_client`。以 Vercel 敏感變數更新 `FICTIO_DRIVE_CLIENT_SECRET` 為既有較新密鑰，重建後同一產品交換函式以 Preview 設定得到 `400 invalid_grant`。來源提交 `13d80a6`，已切換[固定 Preview](https://ordo-fictio-test.vercel.app/#settings)至 [READY 部署](https://vercel.com/lalala16/ordo-fictio-poc/48G6nx4gwsDRYxbgWpFu1rdU5uH2)。保留原綁定與 Drive 資料。使用者原帳號授權、長期憑證寫入及重新整理後工作區恢復待驗收。

- 執行期複核：以同一套產品程式和 Preview 設定建立隔離診斷部署。程式常數、執行期 Client ID 與實際送往 Google 的完整 ID 一致，回呼網址完全吻合。環境變數中的 Client Secret 有值、沒有空白或引號，比對結果與 Google Console 所列的兩組已啟用憑證末四碼皆不符。實際 POST 表單、權杖端點、欄位及 PKCE verifier 語法通過核對，權杖端點再次回覆 `401 invalid_client`。這次使用合成授權碼，結果無法判定兩組 Google 密鑰是否失效。根因排查收斂到 Vercel 使用的憑證值與已啟用密鑰不符。固定 Preview 的部署早於本輪密鑰更新，仍需在管理者正確填入完整憑證後重建和切換。[Vercel 執行期診斷](https://vercel.com/lalala16/ordo-fictio-poc/DH8MAub71FtcJJtmVY7k3MG8Wm6v)。

- 使用者更新 Preview Secret 後，Vercel 確認設定時間已變更。隔離建置以新值重測，Google 權杖端點仍回覆 HTTP 401 `invalid_client`，Supabase 讀取仍成功。Google 授權入口導向登入頁。已重建產品候選 Preview，固定網址保留原部署。下一步由營運者核對同一 Web OAuth 用戶端、Secret 已啟用，並以完整原值更新。見 [重測紀錄](https://vercel.com/lalala16/ordo-fictio-poc/AhiLvyvziRKML6g3AumMxvHRwgRS)。

- 繼續 [Draft PR #2](https://github.com/changmonica02/ORDO-FICTIO/pull/2)，採用 ORDO-DOCS `9de28eb`。原固定 Preview 是 `799f097`；最新診斷提交為 [`13d80a6`](https://github.com/changmonica02/ORDO-FICTIO/commit/13d80a6dc8a93a6892a1dae64213acb1c2c109f3)。
- 以同一 Vercel 專案的 Preview 變數執行隔離建置探查，向 Google 權杖端點送出不含真實帳號資料的診斷請求，得到 HTTP 401 `invalid_client`。Client ID 與既有用戶端吻合，固定回呼值正確，`VERCEL_ENV` 為 Preview，金鑰可解碼為 32 bytes，部署憑證可呼叫 Supabase `manage_fictio_drive` 讀取。資料庫保留一筆綁定且尚無長期更新權杖。探查紀錄見 [Vercel Build Logs](https://vercel.com/lalala16/ordo-fictio-poc/92epCMJpxuZKg6X7qHk7ZDtXLYCA)。
- Drive 伺服器診斷只記錄代碼、階段及上游 HTTP 狀態等固定欄位。回歸涵蓋原帳號綁定保護、Google 錯誤、資料庫錯誤、部署設定及加密權杖寫入。型別檢查、建置與 118 項測試已通過，完整流程見 [Actions #450](https://github.com/changmonica02/ORDO-FICTIO/actions/runs/48191018185)。程式候選 [Vercel Preview](https://vercel.com/lalala16/ordo-fictio-poc/EK7H4pENoUCWFcY3gJhqDkw8EGq6) 為 READY。
- 營運者須直接在 Vercel Preview 更新既有 Google OAuth 用戶端的 `FICTIO_DRIVE_CLIENT_SECRET`。更新後應重建候選、核對 Google 不再回覆 `invalid_client`，再切換固定 Preview。使用者在固定網址以原 Google 帳號重新授權一次，工程端核對回呼成功、同一 Drive 帳號的憑證寫入，以及重整後能載入原工作區。未改動加密金鑰、綁定、雲端資料或 OAuth 發布狀態。

### Drive 持久綁定修正（2026-12-08）

- 沿用產品提交 [`410f566`](https://github.com/changmonica02/ORDO-FICTIO/commit/410f566f3d2d602b8c97029cb364e5bae442834e)、`feature/fictio-v1-product` 與 [Draft PR #2](https://github.com/changmonica02/ORDO-FICTIO/pull/2)。Drive 綁定以中央 ORDO UUID 關聯，必要授權憑證由服務端加密保存並供更新權杖流程使用；私人工作區透過獨立 Drive 連線 API 恢復，避免依賴公開角色卡服務。
- FICTIO 預覽資料庫已套用持久綁定遷移及舊版解除綁定保護，既有綁定保留。帳號設定支援原 Google 帳號重新授權、確認後換綁及解除；原 Drive 仍有公開卡或待撤權素材時，必須先完成撤權。
- Vercel Preview 已確認存在 Drive Client ID、回呼網址、Client Secret 及 token 加密金鑰等變數；僅核對名稱與 Preview 目標，未讀取密鑰值。Google OAuth 為 External／Testing，管理者已設定回呼及 Client Secret；實際 OAuth 同意、refresh token 更新及跨裝置仍待真人帳號驗收。
- CI 的程式檢查、建置、單元測試與 Chromium 回歸通過，涵蓋私人工作區不依賴公開服務、暫時錯誤保留綁定、公開閱讀與頁面分頁。最後驗收：[GitHub Actions #448](https://github.com/changmonica02/ORDO-FICTIO/actions/runs/48184080208)。固定 Preview 已切換至下方本輪 READY 部署；Production、OAuth 發布及 PR 合併均未操作。

### 公開資訊與 OAuth 發布準備（2026-12-09）

- 依 ORDO-DOCS `10bbd988` 及既有 FICTIO 正式規格，接續 `feature/fictio-v1-product`／Draft PR #2。以既有靜態建置輸出六頁：`/about/`、`/privacy/`、`/terms/`、`/help/`、`/data-deletion/`、`/licenses/`。登入入口、帳號設定及「關於 FICTIO」提供導覽；頁面不載入私人工作區、ORDO 登入或 Drive 初始化，第三方相依套件授權文字於建置時產生。
- 六頁已通過匿名直接進入、重新整理、完整導覽、手機寬度無水平溢位及不呼叫私人 API 的瀏覽器檢查；公開角色卡瀏覽器回歸亦通過。固定 [Preview](https://ordo-fictio-test.vercel.app/) 已指向 READY 部署 [`dpl_2h8DSSCiHompJ6mJxJByGM4BdHgF`](https://vercel.com/lalala16/ordo-fictio-poc/2h8DSSCiHompJ6mJxJByGM4BdHgF)，獨立部署網址為 <https://ordo-fictio-c2o61z5l1-lalala16.vercel.app/>。根路徑、六頁及 `/world-map-notices.txt` 固定網址均回應 HTTP 200。PR CI #448 通過；分支最新提交 `1a15207`。
- Google Auth Platform 網址欄位候選：首頁 `https://ordo-fictio-test.vercel.app/about/`；隱私權政策 `https://ordo-fictio-test.vercel.app/privacy/`；服務條款 `https://ordo-fictio-test.vercel.app/terms/`；回呼 URI `https://ordo-fictio-test.vercel.app/api/drive-connection`；授權網域欄位值 `ordo-fictio-test.vercel.app`。回呼和 Preview OAuth 設定已由管理者完成。首頁與政策網址需同一個可公開、可驗證且由營運者控制的網域；目前 Vercel 共用子網域的所有權資格未證實，須由管理者在 Search Console／OAuth Console 實際驗證；若不能驗證，需改用已擁有並映射到 Vercel 的網域。
- 目前 scope 為 `drive.appdata` 與 `drive.file`，Google 將兩者列為非機密 scope；不需擴大 scope，也未要求敏感或受限制 scope 審查。External／Testing 的測試使用者上限為 100；非基本 scope 授權的 refresh token 七天後會到期。正式 External 應用仍需品牌驗證。依 [Google 品牌驗證要求](https://support.google.com/cloud/answer/13464321)、[網域驗證說明](https://support.google.com/cloud/answer/13804266)、[Drive scope 分類](https://developers.google.com/workspace/drive/api/guides/api-specific-auth?hl=zh-tw) 及 [External／Testing 限制](https://support.google.com/cloud/answer/15549945) 核對。
- 隱私權、服務條款、資料刪除及第三方授權頁按目前程式與資料行為撰寫。正式公告前待營運者集中確認：法定名稱、聯絡地址／方式、支援信箱、生效日、適用法律；Google API 資料處理供應商名單；ORDO 帳號刪除管道、服務端紀錄刪除範圍及申請處理期限。頁面目前明示待確認資訊，完成前不應當成已核定法律公告。
- 真實 Google 帳號持久授權尚未驗收。管理者／使用者需在固定 Preview 以原綁定 Google 帳號授權一次，核對重新整理、登出再登入及第二裝置是否沿用同一綁定，並記錄 Testing 七天後到期行為。正式長期授權結果只能在管理者完成 Google 品牌驗證及發布後另行驗收。

### 介面規劃（2026-12-08，僅規格）

- 已確認寬窄版首頁架構、浮動檢視排列面板、角色卡獨立網格方向、直接拖曳尺寸及精簡屬性面板、非浮動底部分頁；見 [產品規格](../FICTIO/規格/產品規格.md) 與 [角色卡](../FICTIO/規格/角色卡.md)。本次未修改產品程式、部署或驗收。
- 待確認角色卡總覽細節、元件分類及專屬屬性、容器整併、欄位型別與引用入口、其他工作區；既有正式能力不因討論提案縮減。七張參考圖已收錄於 docs/assets/ui-reference/ 並嵌入正式規格；新增元件選擇器為暫定參考。清單、排列面板、單層搜尋欄角色卡總覽、獨立屬性及欄位編輯圖待補。

### 角色卡編輯體驗與共用介面（2026-12-08）

- 採用 ORDO-DOCS `3858cb4`，產品由 `376a181` 更新至 [`01f7047`](https://github.com/changmonica02/ORDO-FICTIO/commit/01f7047f797d7ebf6846a05b5988bf8bf02f2241)，沿用 `feature/fictio-v1-product` 與 [Draft PR #2](https://github.com/changmonica02/ORDO-FICTIO/pull/2)。
- 點擊資料直接編輯。選取元件先顯示情境工具，點擊屬性才開啟設定。支援由指定區塊或元件前後插入、直接新增欄位、拖曳新增及排序替代操作。圖片來源選擇依原素材規格提供裝置上傳、FICTIO 圖片集與 Google Drive 授權，回到原本元件。操作沿用現有卡面尺寸、網格資料與底部分頁。
- 角色卡總覽依使用者示意調整內嵌搜尋、圖示檢視切換、封面邊界、人物預設圖示與卡片資訊列。共用視覺樣式涵蓋側邊導覽、更多操作、對話視窗、面板、輸入焦點與實際儲存狀態。
- [固定 Preview](https://ordo-fictio-test.vercel.app/#character) 對應本提交，部署 `dpl_2qJsCF1c7JdMyeFhiWJhRCmZjudN`，使用同一提交的建置來源檔。部署為 READY，線上確認角色卡入口可載入。瀏覽器尚未登入 ORDO 或連結 Drive。
- 本機型別檢查、建置、113 項測試與桌面、橫直向平板、手機四種 Chromium 視窗尺寸通過。驗證內容含直接填寫與取消、選取與開啟屬性的區別、精確插入位置、圖片來源取消、總覽切換與既有地圖回歸。[Push #363](https://github.com/changmonica02/ORDO-FICTIO/actions/runs/48011420056) 與 [PR #364](https://github.com/changmonica02/ORDO-FICTIO/actions/runs/48011426649) 均通過。
- 真實 ORDO／Google Drive 圖檔授權、上傳與替換，以及實體觸控鍵盤、匿名含圖發布與撤權仍待實際帳號驗收。

### 角色卡工作區重構（2026-12-08）

- 採用 ORDO-DOCS `5781b65`。產品由 `d7ddc92` 推進至 [376a181](https://github.com/changmonica02/ORDO-FICTIO/commit/376a1813071ced64012b0548e3c5ff8b20ea38c2)，沿用 `feature/fictio-v1-product` 與 [Draft PR #2](https://github.com/changmonica02/ORDO-FICTIO/pull/2)。
- 編輯與檢視共用卡面及底部分頁。同一卡片切換模式保留頁面和正文捲動位置。浮動工具面板在平板與手機按需開啟，桌面可並排顯示。角色值與表格儲存格在正文直接修改，元件設定隨選取顯示；新增欄位、元件及區塊可就地進行。沿用普通頁、衣櫃唯一性、隱藏復原與封面規則。
- 總覽分層呈現作品與搜尋控制。新增輕量作品選擇器、依來源返回及專屬分享、素材與儲存入口。作品狀態沿用實際 Drive 儲存結果，失敗可重試。資料模型、發布流程及既有 Migration 沿用。
- [固定 Preview](https://ordo-fictio-test.vercel.app/#character) 對應 [376a181](https://github.com/changmonica02/ORDO-FICTIO/commit/376a1813071ced64012b0548e3c5ff8b20ea38c2)，部署 `dpl_42QxHWTm7p41iJuUtK5jEzbjttC9` 為 READY。既有 Vercel Git 來源仍回報 `incorrect_git_source_info`，沿用來源檔部署。線上確認首頁與角色卡入口可載入，測試瀏覽器尚未登入 ORDO 或連結 Drive。
- 型別檢查、建置、113 項測試及 1366×850、1180×820、820×1180、390×844 Chromium 模擬通過。操作涵蓋直接新增／編輯欄位、作品搜尋、依來源返回、模式切換捲動保留、衣櫃、底部分頁建立／隱藏／復原、公開閱讀與世界地圖回歸。[Push #359](https://github.com/changmonica02/ORDO-FICTIO/actions/runs/47993620229) 與 [PR #360](https://github.com/changmonica02/ORDO-FICTIO/actions/runs/47993625323) 均通過。
- 真實 ORDO／Drive 儲存、同步與匿名含圖發布及撤權，以及實體裝置操作仍待驗收。保留前次交接的其他範圍與待辦。

### 前次接續與驗收資料

### 接續基準與授權

- 2026-12-08（台灣時間）。本輪採用 ORDO-DOCS `861d89c`，產品由 `1bab8f2` 推進至 [`d7ddc92`](https://github.com/changmonica02/ORDO-FICTIO/commit/d7ddc922cad4408d896c7d99b462d06f9229f248)。分支 `feature/fictio-v1-product` 與 [Draft PR #2](https://github.com/changmonica02/ORDO-FICTIO/pull/2) 持續使用。
- [固定 Preview](https://ordo-fictio-test.vercel.app/) 部署 `dpl_HUBnDt7GEEWc5kqbaDqhhDVsXJuj`（READY）。Git 來源回報 `incorrect_git_source_info`，以同一遠端提交的建置來源檔部署。線上瀏覽器確認公開目錄可載入及 ORDO／Drive 設定入口；瀏覽器未登入。[Push #355](https://github.com/changmonica02/ORDO-FICTIO/actions/runs/47988714202) 與 [PR #356](https://github.com/changmonica02/ORDO-FICTIO/actions/runs/47988721766) 均通過型別檢查、建置、113 項測試及瀏覽器回歸。
- 適用 [產品規格](../FICTIO/規格/產品規格.md)、[角色卡](../FICTIO/規格/角色卡.md)、[Google Drive](../FICTIO/規格/Google%20Drive.md)、[小說](../FICTIO/規格/小說.md)、[創作資源庫](../FICTIO/規格/創作資源庫.md) 及 [世界觀](../FICTIO/規格/世界觀.md)。NEXUS 供共用介面參考，未修改。Supabase 唯讀確認現有公開角色卡與創作資源庫的兩筆 migration 已登錄。正式切換、合併、實際資料清除及 Ready for Split 仍未放行；既有原圖及其他產品資料須保護。既有測試創作可捨棄的範圍與不建立舊素材遷移工具的決策，依 [Google Drive §4.5](../FICTIO/規格/Google%20Drive.md#45-效能及既有資料)。

### 目前狀態

| 項目 | 實作與驗收狀態 |
| --- | --- |
| Drive 恢復與索引 | **已完成實作，待人工驗收。** 啟動合併重複 ORDO 查詢；Drive 由伺服器確認一次 Google 身分與既有綁定，再核對版本。處理暫時的驗證鎖競爭，保留真正到期、撤權和綁定異常提示。作品清單減少分頁查詢及無須使用時的舊索引讀取，正文按開啟需求讀取，編輯器只在展開切換清單時建立其列項。圖片索引與縮圖只在已核對 Drive 版本和素材歸屬後重用；作品封面可沿既有穩定 Asset ID 載入。使用者在基準版本回報的提示原文與真實觸發條件仍待以本人帳號核對。 |
| 更多操作與角色卡底部分頁 | **已完成實作，待人工驗收。** 作品總覽、編輯器、衣櫃和地圖使用同套浮動選單，保留既有操作並補角色卡總覽封面入口。限定全站主導覽樣式範圍，修正一般頁、衣櫃、版面工具、檢視及公開閱讀的底部分頁與捲動容器。Chromium 驗證視窗邊界、外部點擊、Escape、觸控、分頁維持單列及正文捲動。基準版本的截圖未通過；新版實際使用者畫面待驗。 |
| 通用角色卡與私人模板 | **部分實作。** 既有獨立位置、高度、碰撞、固定位置、拖曳／縮放、表格欄列與穩定公式引用沿用。新增姓名以外的常用欄位獨立元件、正文內點擊編輯、空白分頁接收元件、巢狀容器欄數接線、儲存後保留版面復原記錄，以及模板／公開快照保留容器與圖片顯示設定。仍須逐項核對跨頂層區塊的獨立畫布定位、舊卡基本資料呈現、跨裝置排版、資料相依刪除與各表格欄型的完整操作。 |
| 衣櫃、圖片集及垃圾桶 | **部分實作，待人工驗收。** 套裝選取立即反映，再沿原草稿流程儲存；圖檔及索引版本與路徑仍會核對。垃圾桶可確認後按此次清單清空，沿用逐項撤權、永久刪除與保留清除標記流程。實體裝置須驗證套裝連續切換、失敗回饋、Picker、根目錄異動、縮圖與原圖、還原及保留外部原圖。 |
| 世界觀 | **部分實作。** 原地圖編輯器接回國界調整的省界保護。加入宗教分布重疊、顯隱及地標／城鎮未配置、配置、位置鎖定、定位、摘要、正文及雙向關聯。球體／二十面體投影、海岸頂點、湖泊工具、六角地圖與局部高解析度依既有暫緩或待確認範圍處理。 |
| 小說、創作資源庫、公開角色卡及帳號 | **部分實作，待人工驗收。** 既有小說章節、私人模板版本、資源結構預覽、撤權與帳號設定接續使用；創作資源庫補上只能由已驗證檢舉者讀取的個人歷程，保留原有管理流程。尚須核對全部資源角色權限與真實投稿流程、手機章節返回、含圖公開／撤權，以及帳號切換及獨立登出。 |
| 正式規格剩餘功能 | **尚未實作。** 現行角色卡上層區塊的網格仍各自定位。世界觀的政治體／行政區／文化詳情整合、文化重疊、宗教影響／管轄／聖地分層、未配置政治體及分布候選預覽仍待接續。已加入的雙向關聯適用同一地圖的宗教和地標。 |
| 使用者回報的基準版缺陷 | **基準版已有相關實作，使用者驗收未通過。** `1bab8f2` 回報了垂直分頁、更多操作外框、重新整理要求更新及載入緩慢。新版的模擬回歸已另行驗證；此紀錄保留供真人複測。 |
| OC／D&D／CoC 完整模板 | **經使用者確認延後。** 現有模板以及通用元件、公式、資料、排版、表格和私人模板保存仍可使用。完整逐欄重現、專屬排版修繕及專項驗收由使用者日後處理。 |

### 量測與驗收

Chromium 四種尺寸為 1366×850、1180×820、820×1180、390×844。回歸涵蓋實際選單與分頁幾何、普通頁、衣櫃、版面工具、檢視、公開閱讀、封面設定入口及欄位取消編輯。Drive 測資驗證了有效刷新、外部版本異動、短效授權到期、綁定不符與撤權。同一提交以實際地圖 Worker 生成地圖，驗證更多操作、宗教與城鎮雙向關聯、正文及版本儲存。雲端儲存與授權使用模擬資料。

相同 Chromium 測資含 125 筆作品版本及每個模擬請求 80 ms 延遲。以下為五輪中位數，重新整理每輪三次。請求數以 Chromium 送出的資料請求計算。

| 量測 | 基準 → 本輪時間 | 基準 → 本輪請求數 |
| --- | --- | --- |
| 冷啟動到作品清單 | 869 → 685 ms | 6 → 3 |
| 暖快取連續重新整理 | 844 → 663 ms | 6 → 3 |
| 開啟角色卡 | 179 → 173 ms | 1 → 1 |
| 返回清單後切換另一張卡 | 220 → 199 ms | 1 → 1 |

請用 [固定 Preview](https://ordo-fictio-test.vercel.app/) 的專用 ORDO 測試帳號連結原 Google Drive，準備包含角色卡、圖片、衣櫃、小說與可公開測試資料的兩台實體裝置。集中核對重新整理發生的提示原文及時間、工作階段到期／撤權／不同 Google 帳號、Picker 與圖片集異動、雙裝置衝突及草稿恢復、跨產品登出、匿名整卡含圖的發布／更新／撤權、資源庫的投稿者／檢舉者／管理員，以及平板及手機的實體觸控和尺寸。以上真實驗收尚待執行。

先前證據與逐項追溯見 [本輪開工前交接](https://github.com/changmonica02/ORDO-DOCS/blob/861d89ccea597c3f72895fbc54529bf0b13210b6/%EF%BC%88%E5%BF%85%E7%9C%8B%EF%BC%89%E6%93%8D%E4%BD%9C%E8%A6%8F%E7%AF%84%E8%88%87%E6%B5%81%E7%A8%8B/handoff%E4%BA%A4%E6%8E%A5.md#fictio) 與 [HISTORY](../HISTORY.md#2026-12-08)。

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