# 家庭會考智慧題庫

手機優先的靜態網站第一版，適合部署至 Cloudflare Pages。

## 本版功能
- 七、八年級學生切換（目前為同裝置體驗身分，尚非真正登入）
- 年度、科目、課程年級、單元、難度篩選
- 隨機抽題、逐題作答、自動批改與解析
- 個人錯題本、各科學習統計、家長總覽
- localStorage 分別保存兩位學生在本機的練習紀錄

## 本版資料聲明
內附題目為原創示範練習題，不是 111–115 年官方歷屆試題。官方歷屆題目須逐題依官方來源核對、標記年級/單元及確認可使用範圍後再匯入。

## Cloudflare Pages
將此 GitHub repository 連接 Cloudflare Pages，Framework preset 選 None，Build command 留空，Build output directory 設為 /（根目錄）。

## 待辦
- 真正帳號驗證及家長/學生權限
- Cloudflare D1 或其他資料庫雲端同步
- 官方歷屆試題匯入與逐題標註
- 英文聽力音檔與播放功能
