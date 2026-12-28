# ORDO-DOCS

ORDO 生態系集中維護的產品規格、工程交接、歷史與來源。依產品及功能查閱，不另維護平行技術規格。

## 工作入口

先依 [AI 實作準則的閱讀範圍](（必看）操作規範與流程/ai實作準則.md#1-工作依據) 選擇必要文件；安全、授權及驗收要求不因閱讀範圍縮減而失效。

- [文件規範](（必看）操作規範與流程/docs文件規範.md)：文件權責及維護方式。
- [AI 實作準則](（必看）操作規範與流程/ai實作準則.md)：授權、工程、測試、發布及交付。
- [Handoff](（必看）操作規範與流程/handoff交接.md)：共用限制及各產品最新已知接續狀態。

## 產品及工程入口

| 產品規格 | 程式庫 | 交接 | 固定 Preview |
| --- | --- | --- | --- |
| [ORDO 官網](ORDO/生態系規格.md#ordo-官方網站) | [ORDO-WEB](https://github.com/changmonica02/ORDO-WEB) | [官網](（必看）操作規範與流程/handoff交接.md#ordo-官方網站) | [官網](https://ordo-web-test.vercel.app) |
| [NEXUS](NEXUS/README.md) | [Nexus](https://github.com/changmonica02/Nexus) | [NEXUS](（必看）操作規範與流程/handoff交接.md#nexus) | [NEXUS](https://ordo-nexus-test.vercel.app) |
| [FICTIO](FICTIO/README.md) | [ORDO-FICTIO](https://github.com/changmonica02/ORDO-FICTIO) | [FICTIO](（必看）操作規範與流程/handoff交接.md#fictio) | [FICTIO](https://ordo-fictio-test.vercel.app) |
| [Desktop Companion](Desktop-Companion/README.md) | [desktop-companion](https://github.com/changmonica02/desktop-companion) | [桌寵](（必看）操作規範與流程/handoff交接.md#desktop-companion) | [Creator Studio](https://ordo-creator-studio-test.vercel.app) |
| [Sonus](Sonus/README.md) | [sonus](https://github.com/changmonica02/sonus) | [Sonus](（必看）操作規範與流程/handoff交接.md#sonus) | [Sonus](https://ordo-sonus-test.vercel.app) |
| [Commons](ORDO/生態系規格.md#commons) | [Commons](https://github.com/changmonica02/Commons) | [測試站](https://ordo-commons-test.vercel.app) | [正式站](https://ordo-commons.vercel.app) |

固定 Preview 是開發驗收入口，非正式發布版本；Player 使用開發環境或測試套件。分支、發布及停止狀態由交接維護，不由索引推定。

## 共用規格與追溯

- [ORDO 生態系與帳號](ORDO/README.md)
- [HISTORY](HISTORY.md)：重要決策及實際成果。
- [SOURCES](SOURCES.md)：固定歷史來源、上游授權及必要復原資產。
