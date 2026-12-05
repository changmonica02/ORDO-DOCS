# Desktop Companion｜桌面伴侶

非公開的客製化 2D 互動桌寵專案，獨立於 Nexus。正式品牌名稱尚未決定。

## 產品方向
初期提供完全形象客製化的 Q 版桌寵與角色擴充，同時使用一隻角色。支援持續行為、肢體互動、依操作程度變化的反應、文字及語音；養成為可開關的進階加購功能。
長期方向為統一 Player、角色套件、Creator Studio 與帳號收藏庫；定價、合作契約、創作者入駐及盈利方式尚未定案。

## 規劃文件
- [產品規格](docs/產品規格.md)：已確認需求與待決策事項。
- [技術架構](docs/技術架構.md)：候選技術、開源與授權、驗收機制、開發路線。
- [角色套件規格](docs/角色套件規格.md)：封裝契約、擴充規則及 Creator Studio。
- [Live2D 製作規格](docs/Live2D製作規格.md)：美術、建模、參數及協作驗收。

## Creator Studio 與 Player

Web Preview 首頁即 Creator Studio。開啟頁面會載入內建原創角色「晚安水獺」。點擊或長按頭部、移動游標撫摸、再拖曳抓起角色。觸控裝置可按「觸控撫摸」後在頭部滑動。在製作模式中調整元件與動作，切回互動預覽驗證規則。

1. 建立角色，匯入透明 PNG 後從素材建立元件。共用原始畫布的表情可以使用相同畫布位置，執行時會自動裁切與補償偏移。
2. 在「組裝」設定圖層、父元件、位置與旋轉中心。在「動作」試播模板，再到「互動」或「行為」指定動作。
3. 「儲存」寫入目前瀏覽器。「下載專案」則將設定與 PNG 一起寫入 `.petproject.json`，可在 Studio 或 Tauri Player 重新開啟。正式 `.petpack` 封裝仍待實作。

Tauri 預設啟動 Player。網頁可加上 `?tool=player` 驗證相同的角色執行流程。Player 與 Studio 共用 PixiJS 渲染、動畫、物理公式及手勢判定。Live2D 可從「Live2D 驗收」或 `?tool=live2d` 開啟。Electron M0 仍直接開啟原驗收頁。

### 編輯與互動驗收

- 「製作模式」可從圖層清單或畫布選取元件，拖曳移動、縮放或旋轉。選取框中央的十字標示旋轉中心。畫布平移與縮放只影響預覽。
- 圖層可重排、隱藏、鎖定變換及複製。動作、互動及行為清單只展開目前選取的設定。使用「復原」及「重做」切換專案修改。
- 在互動預覽中來回撫摸水獺頭部，觀察表情維持及停止後復原。拖曳頭部時，頭部跟著指標平移，身體沿掛點擺盪。既有專案可在組裝分頁替身體啟用「抓取時沿父元件懸吊」。
- 在「互動」選擇綁定元件，按「在畫布建立」後拖出範圍。建立後可調整形狀、移動、縮放並新增區域專屬反應。選取多邊形可編輯頂點。互動預覽可勾選「顯示互動區域」核對重疊與命中。
- 在「組裝」選取尾巴或星星掛飾，調整逐元件物理。在互動預覽抓動額頭可檢查擺盪及復原。畫布取得焦點後按 Escape，可比較睡覺狀態的尾巴與掛飾設定。
- 已安裝 Playwright 與 Chromium 時，可對執行中的預覽執行 `node tests/studio.browser.cjs`。可透過 `TEST_URL` 與 `CHROMIUM_EXECUTABLE` 指定驗收環境。

## M0 網頁驗收

使用 Node.js 22.12 以上版本，建議使用 Node.js 22 LTS。

```sh
npm ci
npm run dev
```

開啟 Vite 顯示的本機網址，再點選「Live2D 驗收」。也可用 `npm run build` 建置，再用 `npx vite preview apps/preview` 驗收建置版本。

1. 從[官方 SDK 下載頁](https://www.live2d.com/en/sdk/download/web/)取得 Cubism SDK for Web **5-r.5**。依官方條款解壓縮並找出 `Core/live2dcubismcore.min.js`。這個檔案載入後應顯示 **Core 6.0.1**。
2. 「本機渲染執行檔」可分次選取 Core 與 [pixi-live2d-display 0.4.0 的 `cubism4.min.js`](https://cdn.jsdelivr.net/npm/pixi-live2d-display@0.4.0/dist/cubism4.min.js)。有安裝儲存庫相依套件時，也能從 `node_modules/pixi-live2d-display/dist/cubism4.min.js` 選取轉接程式。若瀏覽器直接顯示程式碼，使用另存連結或執行 `npm pack pixi-live2d-display@0.4.0` 再從壓縮檔取出 `package/dist/cubism4.min.js`。
3. 選取合法模型資料夾，例如依[官方樣本條款](https://www.live2d.com/en/learn/sample/model-terms/)取得的 [Haru](https://www.live2d.com/en/learn/sample/haru/) 解壓後的 `runtime`。只有一份模型索引時會自動選取，按「載入／重新載入」後，首幀成功繪製才啟用動畫與參數控制。模型檔案由應用程式在本機讀取，更換 Core 時重新開啟預覽。
4. 選擇一段動畫並按「播放」。勾選循環後重新播放，觀察是否在動作結束後重播。
5. 觀察參數值，再用滑桿改變頭部角度。選擇 `PARAM_ANGLE_X`（Haru）或 `ParamAngleX`（部分模型），在角色有像素的區域按住並水平拖曳。驗收的是模型參數變形。
6. 驗證 30／60 FPS 上限與角色大小。卸載後應清除畫面，並可重新載入。另用測試副本移除一張貼圖，確認錯誤訊息指出缺少的素材。

## M0 Windows 實機驗收

從私人儲存庫 [Actions](https://github.com/changmonica02/desktop-companion/actions/workflows/m0.yml) 開啟對應分支或 PR 的成功執行，在 Artifacts 下載 `m0-tauri-windows-x64-<SHA>`。Electron M0 的測試版也可在 Actions 下載。解壓縮後執行 `desktop-companion-m0.exe`。Tauri 需要本機已安裝 Microsoft Edge WebView2 Evergreen Runtime。

- 在 Player 頁面點選「Live2D 驗收」，沿用網頁步驟準備本機檔案。請在 Tauri 使用同一份模型、動畫和大小驗收各模式。保留相同視窗寬高、螢幕解析度、縮放比例與電源模式。
- 按「透明桌面模式」。用標題拖曳視窗，再以一般權限記事本置於下方，分別點擊角色、透明空白處與控制列。確認透明區域能點擊底下視窗，角色區可以拖曳參數，控制列仍可以操作。以另一視窗確認置頂。多螢幕高 DPI 時重做一次。
- 在工作管理員記錄框架與子程序的 CPU、GPU、記憶體，以及畫面 FPS。以 30／60 FPS 分別測量，先暖機 60 秒，再記錄 60 秒動畫播放與 60 秒反覆拖曳。可另外持續播放 30 分鐘後核對記憶體與渲染穩定性。詳見技術架構的測量表。
- `BUILD.txt` 包含程式版本、commit 與建置架構。測試程式為免安裝、未簽署版本，透過私人 GitHub Actions 取得。

本機建置可執行 `npm run build` 和 `npm run build:electron`。在 Windows 以 Rust 1.100.1 與 MSVC x64 工具鏈執行：

```powershell
cargo +1.100.1 build --locked --release --target x86_64-pc-windows-msvc --manifest-path apps/player/tauri/Cargo.toml
```

## 自動化檢查

```sh
npm run lint
npm run typecheck
npm test
npm run build
```

真實模型回歸使用 `tests/live2d.browser.cjs`。先啟動建置後的網頁預覽，再用已安裝 Chromium 的 Playwright 執行該檔案。以環境變數 `TEST_URL` 指定預覽網址、`CORE_FILE` 指定官方 Core、`HARU_DIRECTORY` 指定 Haru 的 runtime、`MISSING_ASSET_DIRECTORY` 指定只保留 Haru 模型索引的測試目錄。Playwright 另外安裝時，可用 `PLAYWRIGHT_MODULE` 指定其套件路徑。這項測試會使用本機素材，因此 CI 預設執行單元測試與建置。

[Draft PR #1](https://github.com/changmonica02/desktop-companion/pull/1) 提供最新受保護的 Web Preview 與 Windows 下載。Vercel 專案設定見[技術架構](docs/技術架構.md)。第三方通知集中於 [docs/授權聲明](docs/授權聲明)。

## 開發原則
- 規劃文件區分已確認需求、候選方案及暫緩事項，不自行擴張當期範圍。
- Player、Creator Studio、Web Preview 共用核心規則；渲染與桌面功能保持可替換。
- 使用 feature branch、PR、CI 與人工驗收；真實桌面功能不得只以網頁或示意圖驗收。
- 原始碼及未發布角色保持非公開，第三方程式碼及素材採用前確認授權；Live2D 商業發行另行確認。
- 大型素材與結構化資料分離，不將未授權素材或密鑰提交 Git。

規劃基準：2026-11-30。

### 台詞、聲音與自主行為驗收

在「台詞與行為」匯入音訊、設定音量與台詞群組，再從規則清單選擇觸發、條件與效果。相鄰效果間隔為 0 時同步執行。儲存及下載專案會一併保留音訊。開啟「晚安水獺」的互動預覽，點臉頰會聽到輕響並看到一句台詞。閒置 15 秒會入睡，移動畫布上的游標或按鍵可喚醒。瀏覽器可能要求先點擊畫布才能播放聲音。

## 商品套件與 Windows Player

在 Studio「商品」填寫商品識別碼、作者、名稱、三段數字版本及封面。「驗證商品」會建立套件並用 Player 的載入器重新讀取。「匯出 .petpack」另存可交付的商品。商品設定隨製作專案儲存。晚安水獺測試商品位於 `apps/preview/public/samples/goodnight-otter.petpack`，部署後可從 `/samples/goodnight-otter.petpack` 下載。

Player 的「匯入角色」接受商品套件及內部驗收專案。正式套件以商品識別碼管理，同一識別碼只接受較高版本。重新啟動會恢復上次選取的商品。偏好與收藏庫位於該 Windows 使用者的 WebView2 資料目錄。網頁預覽依網站來源分開保存。

### Windows 發行與實機驗收

GitHub Actions 的 M0 validation 會在 Windows x64 建置 Tauri 專用前端、免安裝執行檔及每位使用者安裝的 NSIS 安裝程式。從該次執行的 Tauri 成品下載 ZIP。可直接執行 `desktop-companion-m0.exe`，或執行 `DesktopCompanion-Setup-x64.exe` 安裝，執行環境需具備 WebView2。此版使用專案圖示，尚未簽章，Windows 可能顯示無法辨識發行者或 SmartScreen 提示。

切到「桌面常駐」後以系統匣顯示、隱藏、切換角色、設定或結束。實機驗收應在其他應用程式上方測試透明區點擊、不透明區拖曳、混合 DPI、拔除螢幕、鎖定與解除鎖定、開機啟動和安裝移除。全域鍵盤及系統閒置取樣由使用者啟用。本機測試可執行 `node tests/petpack.browser.cjs`；效能量測為 `node tests/player-performance.cjs`，用 TEST_URL 指定建置後的預覽，CHROMIUM_EXECUTABLE 指定 Chromium。
