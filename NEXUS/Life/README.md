# NEXUS Life 規格索引

狀態：集中規格候選版（2026-12-05）；尚未完成全量需求覆蓋及程式驗收，不取代原庫正式規格，直到引用切換經核對。來源固定於 NEXUS `8ff977b0cb0fad2acfa261bff58abd45a6328280`。以下保留有效契約與已確認需求，不代表實作完成。

## 文件分工

- [生活總覽](./生活總覽.md)
- [日曆與任務](./日曆與任務.md)
- [財務](./財務.md)
- [健康](./健康.md)
- [清單](./清單.md)
- [共用操作與驗收](./共用操作與驗收.md)

## 優先規則與衝突紀錄

- V3 §1–8 的明確新操作取代較早相衝突的 UI；V2 期別、歷史、帳務及相容契約保留。工程紀錄不得當成新需求。
- 四入口取代五入口；今日首頁優先當天事項，不用財務圖表占主要空間。健康仍保留歷史日期切換。既有儀表板保留，今日主頁與自訂儀表板的具體切換位置待核對。
- V3 自訂金額取代新建／編輯平均或比例；本人固定成員、總額自動加總，舊歷史按原規則讀取。獨立多人定期收付仍保留原語意。
- 財務獨立週期頁取代 12/01 收支同頁完整管理方案。V3 首頁排序優先，舊財務統計及規劃能力保留但不指定為首頁首要區塊。
- 健康四入口取代六入口；生理紀錄以自訂分類及區間為主，舊經期資料保留。舊症狀等欄位是否仍提供新增入口待核對，不能擅自刪除歷史。
- 健康後續規劃要求重量訓練逐組紀錄，但基礎規格排除專業逐組執行系統；先區分記錄與訓練執行，具體邊界待確認。
- 生活自訂圖示退場取代早期個別欄位圖示選擇要求。顏色、附件、封面與系統圖示保留。
- 計時仍由全站工具提供共用能力，V3 生活紀錄承接計時入口，不另建平行計時資料；入口細節待核對。
- 匯率：基礎規格排除即時外部匯率，較早財務規劃提及評估自動參考來源；保留手動／歷史匯率，自動來源未定案。
- 草稿可跨同一瀏覽器分頁文件載入恢復是最新實作紀錄，需求以返回保留、帳號隔離、正式儲存／捨棄清理為準，不宣稱已驗收。

## 來源清冊

- 來源：[docs/生活功能.md](https://github.com/changmonica02/Nexus/blob/8ff977b0cb0fad2acfa261bff58abd45a6328280/docs/%E7%94%9F%E6%B4%BB%E5%8A%9F%E8%83%BD.md)。
- 來源：[docs/生活規劃.md](https://github.com/changmonica02/Nexus/blob/8ff977b0cb0fad2acfa261bff58abd45a6328280/docs/%E7%94%9F%E6%B4%BB%E8%A6%8F%E5%8A%83.md)。
- 來源：[docs/生活V2重構規格.md](https://github.com/changmonica02/Nexus/blob/8ff977b0cb0fad2acfa261bff58abd45a6328280/docs/%E7%94%9F%E6%B4%BBV2%E9%87%8D%E6%A7%8B%E8%A6%8F%E6%A0%BC.md)。
- 來源：[docs/生活V3重構規格.md](https://github.com/changmonica02/Nexus/blob/8ff977b0cb0fad2acfa261bff58abd45a6328280/docs/%E7%94%9F%E6%B4%BBV3%E9%87%8D%E6%A7%8B%E8%A6%8F%E6%A0%BC.md)。
- 來源：[docs/life-lists/refinement.md](https://github.com/changmonica02/Nexus/blob/8ff977b0cb0fad2acfa261bff58abd45a6328280/docs/life-lists/refinement.md)。
- 來源：[docs/life-finance/README.md](https://github.com/changmonica02/Nexus/blob/8ff977b0cb0fad2acfa261bff58abd45a6328280/docs/life-finance/README.md)。
- 來源：[docs/life-health/README.md](https://github.com/changmonica02/Nexus/blob/8ff977b0cb0fad2acfa261bff58abd45a6328280/docs/life-health/README.md)。
- 來源：[docs/life-ux/README.md](https://github.com/changmonica02/Nexus/blob/8ff977b0cb0fad2acfa261bff58abd45a6328280/docs/life-ux/README.md)。
- 來源：[docs/SPEC.md](https://github.com/changmonica02/Nexus/blob/8ff977b0cb0fad2acfa261bff58abd45a6328280/docs/SPEC.md)。

補充文件、SPEC 的跨模組細節、所有實作與驗收證據仍需逐條覆蓋核對；未列入此候選版不表示取消需求。原庫不修改。PR #244 仍為 Draft。
