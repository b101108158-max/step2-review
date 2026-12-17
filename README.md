# 二階國考複習網站

醫師第二階段國考複習用的靜態網站：次專科教科書、分科題庫、考前衝刺講義、使用教學影片。

- `index.html`：總入口與使用說明
- `textbook/`、`qbank/`、`notes/`、`video/`：四個網頁，各自的資料在自己的 `data/` 裡
- 純靜態檔案，不需要後端；題庫的作答紀錄存在使用者瀏覽器的 localStorage

本機預覽：在這個資料夾執行 `python -m http.server 8000`，再開 http://localhost:8000/ （直接點兩下 index.html 開啟會讀不到資料）。

題目與官方答案取自考選部考畢試題；教科書圖片取自 Wikimedia Commons，授權標示在各圖下方；其餘內容由 AI 撰寫。
