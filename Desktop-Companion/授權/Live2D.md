# Live2D M0 本機測試來源

|項目|測試版本與來源|適用條款與使用方式|
|---|---|---|
|Cubism Core for Web（本輪）|官方 SDK for Web 5-r.5 內附 Core 6.0.1，與官方 hosting `/sdk-web/core/06/live2dcubismcore.min.js` 檔案雜湊一致，SHA-256 `8741f739779b5d5210872bd3d7d99f0f1e56e6c87409e7d26d6bb4b80aa1ef47`|驗收者從官方來源取得。Core／Framework 的發行條款仍獨立適用。|
|Cubism Core for Web（舊版相容）|官方 Core hosting 清單的 `/sdk-web/core/05/live2dcubismcore.min.js`，實際 Core 回報 5.1.0（83951616），SHA-256 `25ae938cb4fe282ce189b357bcc97e603d1e1f7ec78bf04150d401c23cdc792f`|適用 [Live2D Proprietary Software License Agreement](https://www.live2d.com/eula/live2d-proprietary-software-license-agreement_en.html)。驗收者從[官方來源](https://www.live2d.com/en/sdk/download/web/)取得並選取本機檔案。|
|Cubism Web Framework|本機使用的 pixi-live2d-display 0.4.0 `dist/cubism4.min.js` 內含對應版本的 Cubism Framework 實作，SHA-256 `af1267e6d52759b245766c578d905bfa025b532d5c3cc727c370957c4409e21b`|套件本身採 MIT，Framework 另依 [Live2D Open Software License Agreement](https://www.live2d.com/eula/live2d-open-software-license-agreement_en.html)。保留原始檔與聲明，驗收者自行選取本機轉接檔。軟體分發及衍生作品發行依各條款另行判斷。|
|Cubism SDK for Web|官方發行下載頁提供的完整套件，與單獨 Core、Framework 組件分開審查|官方下載頁要求同意 Proprietary 與 Open Software 兩種條款。M0 的成品由驗收者提供執行檔，完整 SDK 未納入。|
|Haru 官方樣本|[Haru](https://www.live2d.com/en/learn/sample/haru/) 日文 PRO 樣本的 runtime，全包 SHA-256 `3686daa9ed014d0d56c623ef66ba85132fbee3558d2e3e34a154d833c86cebdd`|適用 [Free Material License Agreement](https://www.live2d.com/eula/live2d-free-material-license-agreement_en.html) 與 [Sample Data Terms of Use](https://www.live2d.com/en/learn/sample/model-terms/)。本輪在非公開環境實測。|

> This content uses sample data owned and copyrighted by Live2D Inc. The sample data are utilized in accordance with terms and conditions set by Live2D Inc. This content itself is created at the author’s sole discretion.

Core、Framework 執行檔、Haru 模型及素材皆由驗收者在自己的裝置準備。M0 應用程式碼、GitHub Actions 產物及 Vercel 靜態建置均不含上述檔案。

若未來隨應用提供任何 Live2D 元件、內建模型或可擴充模型，請分別依其版本條款、模型授權與 [Cubism SDK Release License](https://www.live2d.com/en/sdk/license/) 確認發行條件與著作權標示。SDK 元件、商標和角色權利仍歸各權利人。

本輪評估將轉接程式一起出貨。0.4.0 的 UMD 包含 Cubism Framework，套件的 MIT 授權只涵蓋相應程式碼。現階段仍由使用者獨立下載本機檔案，專案新增的相容層只呼叫 Core API，未修改或重新發行上游 UMD、Core 或官方樣本。
