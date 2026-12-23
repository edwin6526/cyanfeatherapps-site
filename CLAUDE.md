# CyanFeather Apps 品牌首頁

這是 cyanfeatherapps.com 的品牌首頁，push 到 main 後 Cloudflare 自動部署，約 1–2 分鐘生效。

## 不可違反規則
1. 只改 index.html 的內容與樣式，不要新增框架、build 步驟或套件。維持單檔結構。
2. 顏色集中在 index.html 上方的 CSS 變數區，改配色先改變數，不要到處寫死顏色。
3. 產品狀態照實寫，狀態變更前先跟我確認。目前狀態：
   - 青羽對帳：已上線，連結 https://shopee.cyanfeatherapps.com
   - SyncInbox：即將推出（Shopify 審核中，不要寫已上線）
   - 企業財務分析：開發中
   - COI Tracker：開發中
   - 磁碟分析工具：開發中
4. 產品目前十個以內，用卡片排版；新增產品就是多一張卡，照現有卡片的結構複製再改文字。
5. 聯絡信箱固定 cyanfeather930329@gmail.com，不要改成其他信箱。
6. 手機版不能橫向捲動，改完檢查手機寬度排版。
7. 不要碰 DNS、Email Routing 或任何 Cloudflare 設定，這個 repo 只管首頁內容。

## 每次改完
- commit 並 push 到 main
- 回報：改了什麼、commit 訊息
- 提醒我等 1–2 分鐘後重新整理 cyanfeatherapps.com 確認
