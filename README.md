# 🎄 聖誕堆杯挑戰｜Christmas Cup Challenge

一款專為兒童聖誕節活動設計的實體堆杯遊戲出題器。使用手機、平板或投影設備顯示隨機杯子造型，讓兩組小朋友依照畫面完成相同的堆疊挑戰。

## 🎮 遊戲規則

- 共有 20 個杯子，分成兩組，每組 10 個。
- 每組有 5 種顏色，每種顏色各 2 個杯子。
- 每題隨機使用 1～10 個杯子，同一顏色最多出現 2 個。
- 杯口可以朝上或朝下。
- 兩組依照相同題目，還原杯子的顏色、位置、堆疊高度及杯口方向。
- 建議由主持人確認造型正確，最先完成的隊伍獲勝。

## ✨ 功能

- 隨機產生杯子數量、顏色、位置與朝向。
- 六種排列：橫排、直排／高塔、階梯形、橋形、自由混合與金字塔形。
- 支援指定杯子數量及排列方式。
- 可自訂五種杯子顏色，以配合實際使用的杯子。
- 一鍵切換下一題，電腦也可使用空白鍵。
- 響應式網頁，適合手機、平板及電腦。
- 支援全螢幕顯示（依瀏覽器支援情況）。

## 🚀 開始使用

1. 將遊戲 HTML 檔案命名為 `index.html`。
2. 使用瀏覽器開啟網頁。
3. 按下「下一題」產生新的堆杯挑戰。
4. 需要調整顏色、數量或排列時，開啟「出題設定」。

遊戲使用原生 HTML、CSS 和 JavaScript，所有出題邏輯均在瀏覽器執行，不需要安裝套件或建立後端伺服器。

## 🌐 使用 GitHub Pages 發布

1. 在 GitHub 建立一個公開的 Repository。
2. 將 `index.html` 和 `README.md` 上傳至 Repository 根目錄。
3. 前往 **Settings → Pages**。
4. 在 **Build and deployment** 中，將 Source 設定為 **Deploy from a branch**。
5. 選擇 `main` 分支與 `/ (root)` 資料夾，按下 **Save**。
6. 等待部署完成，再開啟 Pages 顯示的正式網址。

網址範例：`https://你的GitHub帳號.github.io/你的Repository名稱/`

公開發布後，參加遊戲的人可以直接透過網址使用，不必登入 GitHub。

參考：[GitHub Pages 官方部署說明](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## 📂 檔案結構

```text
/
├── index.html    # 遊戲畫面、樣式與出題邏輯
└── README.md     # 專案及使用說明
```

## 🎁 注意事項

- 可於活動開始前確認網頁顏色與實體杯子一致。
- 堆疊造型以程式規則檢查支撐位置；不同杯型及材質的穩定度仍需以實體操作為準。
- 手機請直接開啟已發布的網址，避免使用檔案預覽功能，以免 JavaScript 無法正常運作。
