# SmartAttendance-OCR
AI-powered handwritten student ID recognition and attendance management system using Gemini API, OCR, and JavaScript.
[README.md](https://github.com/user-attachments/files/36071793/README.md)
# SmartAttendance OCR

**AI-Powered Handwritten Student ID Recognition & Attendance Management**  
**AI 手寫學號辨識與出席管理系統**

一套使用 **HTML、CSS、JavaScript** 開發的瀏覽器點名工具。上傳白板或簽到照片後，透過 **Google Gemini Vision API** 或 **Tesseract.js** 讀取手寫學號，與事先匯入的學生名單進行比對，協助建立出席紀錄，並匯出 Excel／CSV。

> 本專案以「**學號優先、姓名作為名單資訊**」為原則，辨識時會忽略學號開頭的 `C`。AI 判斷仍可能出錯，請人工核對待確認項目與自動登記結果。

## 主要功能

- **固定名單管理**：支援 Excel／CSV／TSV 匯入、貼上名單，以及手動新增、修改、刪除學生。
- **AI 手寫學號辨識**：利用 Gemini 視覺模型辨識白板、簽到紙等照片中的手寫數字；不要求固定欄數或排列方式。
- **本機 OCR 備選**：提供 Tesseract.js 英文／數字 OCR 模式，不需將照片傳送至 Gemini。
- **學號正規化與名單比對**：例如 `C114118202` 與 `114118202` 視為同一學號；辨識結果與固定名單比對，避免直接建立不明學生資料。
- **多區域辨識與影像處理**：可框選辨識區域、分區重疊掃描、裁切放大候選影像，並合併重複讀數。
- **人工核對及補登**：對疑似讀錯、截短或衝突的學號顯示待確認標記，支援照片定位、手動框選與修正。
- **錯誤恢復與診斷**：提供失敗區域補掃、待確認局部補辨、辨識診斷 CSV 匯出及匯入。
- **出席匯出**：依完整名單產生 `.xlsx`／`.csv`。出席者為 `1`，未出席者欄位**留白**；Excel 在有待確認資料時可另外提供待確認工作表。
- **瀏覽器本機儲存**：學生名單與出席狀態儲存在目前瀏覽器的 `localStorage`，不需要自行架設資料庫。

## 技術組成

| 類別 | 使用技術 | 用途 |
| --- | --- | --- |
| 前端 | HTML5、CSS3、Vanilla JavaScript | 介面、互動與資料管理 |
| AI 視覺辨識 | Google Gemini API（REST / Fetch API） | 手寫學號影像理解 |
| 本機 OCR | Tesseract.js | 本機數字文字辨識 |
| 影像處理 | Canvas API | 裁切、放大、掃描區域與座標標記 |
| 試算表 | SheetJS（XLSX） | Excel 名單匯入與出席匯出 |
| 本機儲存 | Web Storage / localStorage | 保存固定名單及點名狀態 |
| 非同步處理 | Fetch API、Async/Await、AbortController | API 請求、取消與錯誤處理 |

## 專案結構

```text
SmartAttendance-OCR/
├── index.html       # 完整前端與辨識流程
├── README.md        # 專案介紹與操作說明
└── .gitignore       # 排除私密資料與本機輸出
```

目前為**單一 HTML 檔案的前端應用**，不需要 Node.js、資料庫或建置流程。Tesseract.js 與 SheetJS 由 CDN 載入，使用相關功能時需能連上網路。

## 快速開始

1. 下載本專案，使用 Chrome 或 Edge 開啟 `index.html`。
2. 在「**① 固定學生名單**」匯入 Excel／CSV，或手動輸入學號和姓名。
3. 在「**② 上傳照片**」選擇白板或簽到照片（支援多張照片）。
4. 選擇辨識模式：
   - **AI 視覺辨識**：至 [Google AI Studio](https://aistudio.google.com/apikey) 取得自己的 Gemini API Key，貼入網頁並勾選同意將照片送至雲端辨識。
   - **本機傳統 OCR**：選擇 Tesseract.js 模式，不需 Gemini API Key；手寫文字辨識品質可能較低。
5. 視照片情況使用「**框選辨識範圍**」，選擇掃描深度，按「**開始辨識學號**」。
6. 檢查照片上的綠色／橘色標記及「**④ 辨識結果與待確認**」，必要時人工修正或補登。
7. 點選「**匯出 Excel**」或「**匯出 CSV**」下載本次點名結果。下一次點名可以清空出席狀態，但保留固定名單。

### 名單輸入範例

| 學號 | 姓名 |
| --- | --- |
| C114118202 | 王同學 |
| 114118203 | 李同學 |
| C114118204 | 陳同學 |

上述皆為**虛構範例**，請勿將真實學生名單提交至公開 GitHub 儲存庫。

### 出席匯出範例

| 學號 | 姓名 | 出席 |
| --- | --- | --- |
| C114118202 | 王同學 | 1 |
| 114118203 | 李同學 | |
| C114118204 | 陳同學 | 1 |

系統保留完整名單；只有出席學生填 `1`，未出席欄位留白，不輸出 `0`。

## 辨識流程

```text
匯入固定名單
    ↓
上傳手寫學號照片
    ↓
Gemini / Tesseract OCR 辨識
    ↓
學號標準化（忽略 C 前綴）與候選去重
    ↓
固定名單比對
    ├── 可確認匹配 → 出席 1
    └── 疑似讀錯或衝突 → 待人工確認／局部補辨
    ↓
匯出完整名單（出席 1；未出席空白）
```

## 使用限制與安全注意事項

- **Gemini API 額度**：多區掃描會產生多次請求，可能遇到 HTTP `429`（額度或速率限制）與 `503`（服務繁忙）；用量、費用與可選模型依 Google 當時的政策及帳號設定而定。
- **API Key**：網頁不會將 Key 儲存到 `localStorage`，但 Gemini 請求是由**瀏覽器前端直接發出**。請勿在原始碼中寫入金鑰，也不要將私用 Key 分享給他人；若要提供公開多人使用服務，應改成由後端安全管理金鑰。
- **學生資料隱私**：雲端模式會將使用者選擇的照片傳送至 Google 處理。請先確認已取得適當授權；不要將真實學生照片、學號、姓名、診斷檔或匯出成績公開提交至 Repository。
- **資料保存**：`localStorage` 不會跨瀏覽器／裝置自動同步；清除瀏覽器網站資料也可能移除本機名單及紀錄，請定期備份或匯出。
- **辨識準確性**：照片反光、模糊、筆跡重疊與排版差異都可能影響結果；AI 比對成功不代表無需人工確認。本工具應作為點名輔助，而非免審核的成績判定依據。

## 後續規劃

- 以匿名測試資料建立可重複的辨識準確率／耗時基準
- 改善 API 用量管理及失敗區域補掃效率
- 導入後端金鑰管理與身分驗證，支援安全的多人使用
- 視需求增加跨裝置名單與紀錄同步

---

**Repository**：`SmartAttendance-OCR`  
**Project type**：Front-end / AI Integration / OCR / Attendance Management
