# PDF Studio Pro 專案說明

單檔離線 PDF 工作台。一個 HTML 檔、雙擊即開、不連網、不上傳、不下載任何外部依賴。

- 目前版本：**v1.5.0**（檔名 `index.html`）
- 檔案大小：**9,179,116 B**
- MD5：`81d06af60ae8d9d30a6cbea0d1cacb78`
- 執行環境：任何支援 `<iframe srcdoc>` 與 `postMessage` 的現代瀏覽器（Chrome／Edge／Firefox／Safari 近三年版本）

---

## 一、整體架構

外殼（shell）負責導覽、主題、檔案轉發；五個工具各自以 **base64 payload + `iframe srcdoc`** 內嵌，切到分頁才解碼載入。

```
index.html（外殼）
├── <nav id="pdf-suite-nav">          導覽列：5 個分頁 + 說明 + 主題鈕
├── <section id="editor-panel">       → iframe #editor-frame        （直接 srcdoc 內嵌）
├── <section id="pdf-vault-panel">    → iframe #pdf-vault-frame     （srcdoc 內嵌）
├── <section id="convert-panel">      → iframe #convert-frame       ← paperwitch-payload
├── <section id="squash-panel">       → iframe #squash-frame        ← imagesquash-payload
└── <section id="merge-panel">        → iframe #merge-frame         ← imgmerge-payload
```

三個以 `<script type="text/plain" id="*-payload">` 存放的 base64 區塊：

| payload id | 對應工具 | base64 長度（約） |
|---|---|---|
| `paperwitch-payload` | 轉檔工作室（紙轉） | 2.48 MB |
| `imagesquash-payload` | 圖片壓縮（紙輕） | 59 KB |
| `imgmerge-payload` | 圖片合併（紙冊） | 774 KB |

**為什麼用 payload**：開檔時不必解析三百萬字元的 HTML，只有使用者真的切到該分頁才解碼（`frame.dataset.loaded === '1'` 防重複），首次載入維持在可接受時間。

---

## 二、五個分頁

| # | 分頁 | 內部代號 | 職責 |
|---|---|---|---|
| 1 | 編輯工作台 | `editor` | PDF 合併、拆分、頁面提取、標註、壓縮 |
| 2 | 資安保險箱 | `vault` | PDF AES-256 加密／解密（WebCrypto，字串密碼不落盤） |
| 3 | 轉檔工作室 | `convert` | Office ↔ PDF 雙向轉換 |
| 4 | 圖片壓縮 | `squash` | 批次圖片壓縮（WebP／JPEG／AVIF） |
| 5 | 圖片合併 | `merge` | 多張圖片 → 一份 PDF |

### 轉檔工作室（紙轉）的五個模式

順序即為介面選項順序，**第一項是 Office 轉 PDF**：

1. **Office 轉 PDF** — `.docx`／`.pptx`／`.xlsx`（含巨集版與範本）。OOXML 解析 → 隱藏 iframe 排版 → 每頁點陣化 + 隱形文字層 → PDF。文字可選取、可搜尋。
2. **轉 Word** — PDF → `.docx`
3. **轉 PPT** — PDF → `.pptx`
4. **轉 Excel** — PDF → `.xlsx`
5. **提取圖片** — PDF／Office 檔 → 原圖（已併入圖片提取工具）

> 限制：舊版 `.doc`／`.ppt`／`.xls`、有密碼的檔案不支援；動畫、影片、公式重算、條件式格式不會套用；字型用本機已安裝字型，缺字時以相近字型替代。

---

## 三、剪貼簿（Ctrl+V）設計

外殼與 iframe 共用一套轉發鏈，核心是全域函式 `window.suiteClip(e)`：

1. **抓檔案的順序**
   `clipboardData.files` → `clipboardData.items`（`kind === 'file'`）。
2. **從 Word／Outlook 複製多張圖**
   `files` 只有 1 張時，改讀 `text/rtf` 的 `\pngblip`／`\jpegblip` 原始位元組；RTF 找不到再讀 `text/html` 的 `data:image/*;base64`。以「張數較多者」為準。
3. **重新命名**
   貼上的圖片統一改名為 `貼上圖片_HHMMSS_N.ext`，避免同名覆蓋。
4. **文字輸入保護**
   焦點在 `input`／`textarea`／`contenteditable` 且剪貼簿有純文字時回傳 `null`，交還瀏覽器預設貼上行為。

外殼再用 `suiteSendFiles(files, pasted)` 把檔案送進「目前開啟的那個工具」：

| 分頁 | 收檔函式（iframe 內） |
|---|---|
| 編輯工作台 | `handleFiles(files)` |
| 資安保險箱 | `suitePick(files)` |
| 轉檔工作室 | `suiteAddFiles(files, pasted)` |
| 圖片壓縮 | `addFiles(files, pasted)` |
| 圖片合併 | `ImgPdfApp.addFiles(...)`／`ImgPdfApp.pasteFiles(...)` |

外殼另有三支守門腳本：

- `v150-focus`：切換分頁時把留在舊 iframe 的焦點收回外殼，貼上才會送到目前工具。
- `v1225-outer-paste`：焦點在導覽列時也能接住 `Ctrl+V`。
- `v1224-outer-print`：列印舞台放在頂層文件，避免 iframe 直接列印被裁切。

---

## 四、介面規範

- **品牌**：PDF Studio Pro / `EDIT & SECURE / INTEGRATED SUITE` / `Powered By JAMES` / `本機離線處理`
- **設計語言**：「紙系列」——米紙底、墨綠字、細線分隔、數字小標。
- **雙主題**：
  - 編輯工作台 **固定暗黑**（主題鈕 `disabled`，glyph 顯示 🔒）
  - 其餘四個工具**預設明亮**，可自由切換並記住選擇
  - 儲存鍵 `localStorage['pdfsuite-paper-theme']`（只認 `dark`，其餘一律視為明亮）
  - 外殼屬性 `data-shell="dark|warm"`；iframe 屬性 `data-theme="dark|light"`
- **同步方式**：外殼 `postMessage({type:'suite-theme', theme})` 廣播給四個紙系 iframe；編輯台固定收 `dark`。
- **響應式**：390 px 寬仍不出現橫向捲動（`scrollWidth === clientWidth`）。

---

## 五、版本演進

| 版本 | 重點 |
|---|---|
| v1.0–v1.2 | 四工具整合、雙主題、手機可用 |
| v1.3.0 | 併入「圖片合併」為第 5 分頁 |
| v1.4.x | 編輯台鎖暗黑、四工具預設明亮 |
| **v1.5.0** | 剪貼簿全鏈路強化（多檔貼上、RTF 多圖）、轉檔新增 Office 轉 PDF 並置於第一項、併入圖片提取 |

---

## 六、已知限制

1. 剪貼簿能否一次拿到多個檔案，取決於作業系統與來源程式；從檔案總管複製多個檔案（Windows）可拿到多筆，從部分程式複製則只有一張。
2. 舊版 Office 格式（`.doc`／`.ppt`／`.xls`）與加密檔需先另存為新版格式。
3. 掃描式 PDF 沒有文字層，轉 Word／Excel 時會保留為圖片。
4. 圖片合併 iframe 的檔案接收綁在 `window` 層 `drop`，自動化測試需對 `contentWindow` 派送事件（真人操作不受影響）。
5. 大檔（>100 MB PDF）在記憶體不足的機器上可能失敗，建議先壓縮或拆分。

---

## 七、開發備註

- **修改 payload 的鐵律**：先解 base64 → 改純文字 → 重新 base64 → 回填，最後驗證 base64 可解、HTML 標籤平衡（`<script>` 開閉數相同）。
- **字串替換前必驗 `count == 1`**，避免誤傷同名字串。
- **主題/顏色驗證**：`getComputedStyle` 需等 transition 結束（≥260 ms），並在切換時暫時關閉 transition。
- **瀏覽器自動化**：8 MB 以上單檔在容器內開圖容易吃滿記憶體，建議拆 payload 單獨驗證工具本體，最後再做一次整包確認。

---

`PDF Studio Pro` · 100% 離線 · 無追蹤 · 無上傳
