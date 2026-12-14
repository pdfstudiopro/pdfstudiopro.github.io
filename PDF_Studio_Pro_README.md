# PDF Studio Pro

免費、無廣告、完全離線的一站式 PDF 工具箱。

**線上使用**：<https://pdfstudiopro.github.io/>

## 專案簡介（GitHub Repository Description）

免費・無廣告・完全離線的一站式 PDF 工具箱：PDF 合併、拆分、壓縮與標註，AES-256 加／解密，PDF 轉 Word／PowerPoint／Excel，以及離線圖片壓縮。所有處理皆在瀏覽器記憶體完成，不上傳、不註冊、不留存。

## 它能做什麼

### PDF 編輯工作台

- 合併、拆分、壓縮 PDF
- 在 PDF 上標註與編輯
- 輸出皆為新檔案，不會覆寫原始文件

### 資安保險箱：紙鎖 Paperlock

- 使用 QPDF 核心執行 AES-256 加密與解密
- 設定開啟密碼與擁有者密碼
- 限制列印、複製／提取與編輯／組合權限（實際限制取決於 PDF 閱讀器）
- 檔案與密碼皆在本機記憶體處理，不上傳、不儲存

### 轉檔工作室：紙轉 Paperwitch

- PDF 轉 Word（.docx）
- PDF 轉 PowerPoint（.pptx）
- PDF 轉 Excel（.xlsx）
- 保留文字內容、字級與基本對齊；掃描頁面可依模式保留圖片備援
- 加密 PDF 請先在資安保險箱解密，再回到此處轉檔

### 圖片壓縮：紙輕 Paperlight

- 離線壓縮 JPEG、PNG、WebP 等圖片
- 保留原格式，或轉為 JPEG／PNG／WebP
- 原圖超過 2048px 時等比縮至 2048px；不放大原圖
- 重新編碼時會移除 EXIF，兼顧隱私與檔案體積

## 隱私與離線使用

- 所有運算都在瀏覽器記憶體完成。
- 不需要帳號、訂閱、註冊或網路連線即可處理檔案。
- 不會把 PDF、圖片或密碼上傳到伺服器。
- 重新整理或關閉分頁會清除尚未下載的工作成果；完成後請先下載檔案。

## 技術重點

- 單檔 `index.html` 部署於 GitHub Pages，可直接離線使用。
- 以瀏覽器端 JavaScript 與 WebAssembly 處理 PDF 與圖片。
- 主要第三方函式庫包括 PDF.js（Apache-2.0）、JSZip（MIT）、@cantoo/pdf-lib（MIT）與 QPDF（Apache-2.0）。

## 已知限制

- PDF 轉 Office 只能還原文字位置、字級、粗斜體與對齊；不保證完全還原原始排版、表格框線、合併儲存格或圖片位置。
- 掃描型 PDF 沒有文字層時，Word／PowerPoint 可使用整頁圖片備援；Excel 無法嵌入圖片，會留下空白工作表。
- 加密 PDF 需要先解密，才能進行部分編輯或轉檔。
- PDF 閱讀器對擁有者密碼與權限限制的落實程度可能不同。

## 本機執行

直接下載 `index.html` 並用現代瀏覽器開啟即可；或直接造訪 GitHub Pages 版本。

## Powered By JAMES

PDF Studio Pro — OFFLINE PDF WORKBENCH
