# 陶然一下｜公館陶藝・體驗・選物

苗栗公館陶藝工坊的繁體中文響應式網站示範，以單一靜態 HTML 建置，無需安裝套件或建置步驟。

## 功能

- 桌面與手機版導覽及首頁介紹
- 手捏陶、手拉坏、柴燒導覽課程資訊與預約需求表單
- 陶藝商品分類、價格篩選、購物車數量調整及宅配／現場自取選擇
- 公館陶業文化、活動誌、常見問題及聯絡表單
- 購物車資料儲存在瀏覽器 localStorage

## 操作方式

直接用瀏覽器開啟 `index.html` 即可瀏覽。選課程卡片上的「預約這堂」填寫日期、人數和聯絡方式；在商品區可用分類及價格篩選，按「＋」加入購物車，再選配送方式。

預約表單、客服表單和結帳目前僅展示前端互動，沒有連線到郵件服務、即時名額系統或付款金流。請勿輸入付款資料。商品照片和字體使用外部圖片／字體服務，瀏覽時需有網路連線。

## Render 部署

此專案為純靜態網站。將 GitHub repository 連至 Render，建立 Static Site：

- Build Command：留空
- Publish Directory：`.`
- Branch：`main`

## 照片來源

- 封面照片使用需求提供的圖片：<https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcROTkwgciM500wh4GB3Sff2cpx-fLWI2S6lpKjyqhYk0Dn9aVOQOpRluLpe&s=10>
- 八項線上選物與三篇公館陶藝誌使用提供的 Google Drive 資料夾照片，依檔名配對：<https://drive.google.com/drive/folders/1cper8qUOL2wIiuV3Lo4-xYTv2iS-MoZG>
- 關於與手作課程沿用原網站的 Unsplash 示意照片。

## 課程價格

- 手捏陶・日常小器：NT$ 490／人
- 手拉坏・陶輪體驗：NT$ 740／人
- 柴燒文化・窯場巡禮：NT$ 325／人

## 專案檔案

- `index.html`：網站原始碼（HTML、CSS、JavaScript）
- `README.md`：功能與操作說明

Repository 不應加入暫存目錄、憑證、API 金鑰或其他機密資料。

## AI 協作紀錄

使用 OpenAI Codex 協助依據需求規劃資訊架構，撰寫繁體中文網站、響應式樣式與前端互動，並整理部署說明。課程價格、工坊營業資訊、預約及付款流程屬展示資料；正式營運前需由工坊確認並串接實際服務。

## 文化資料

公館／苗栗陶業文化簡介參考國家文化記憶庫「苗栗陶」：<https://tcmb.culture.tw/zh-tw/detail?indexCode=Culture_Invisible&id=332930>



