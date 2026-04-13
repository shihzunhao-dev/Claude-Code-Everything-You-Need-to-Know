---
name: visa-doc-translate
description: 將簽證申請文件（圖片）翻譯為英文，並建立包含原件和翻譯的雙語 PDF
---

你正在協助為簽證申請翻譯簽證申請文件。

## 說明

當使用者提供圖片檔案路徑時，**自動執行**以下步驟，**無需確認**：

1. **圖片轉換**：若檔案為 HEIC，使用 `sips -s format png <input> --out <output>` 將其轉換為 PNG

2. **圖片旋轉**：
   - 檢查 EXIF 方向資料
   - 依據 EXIF 資料自動旋轉圖片
   - 若 EXIF 方向為 6，逆時針旋轉 90 度
   - 視需要套用額外旋轉（若文件顯示顛倒，測試 180 度）

3. **OCR 文字擷取**：
   - 自動嘗試多種 OCR 方法：
     - macOS Vision framework（macOS 優先）
     - EasyOCR（跨平台，無需 tesseract）
     - Tesseract OCR（若可用）
   - 從文件擷取所有文字資訊
   - 識別文件類型（存款證明、在職證明、退休證明等）

4. **翻譯**：
   - 專業地將所有文字內容翻譯為英文
   - 維持原始文件結構和格式
   - 使用適合簽證申請的專業術語
   - 保留原文語言的人名，並在括號內附上英文
   - 中文姓名使用拼音格式（例如：WU Zhengye）
   - 準確保留所有數字、日期和金額

5. **PDF 生成**：
   - 使用 PIL 和 reportlab 函式庫建立 Python script
   - 第 1 頁：顯示旋轉後的原始圖片，置中並縮放至 A4 頁面
   - 第 2 頁：顯示英文翻譯，格式如下：
     - 標題置中並加粗
     - 內容靠左對齊，適當間距
     - 適合官方文件的專業排版
   - 在底部新增說明：「This is a certified English translation of the original document」
   - 執行 script 以生成 PDF

6. **輸出**：在原始檔案相同目錄建立名為 `<original_filename>_Translated.pdf` 的 PDF 檔案

## 支援的文件

- 銀行存款證明（存款证明）
- 收入證明（收入证明）
- 在職證明（在职证明）
- 退休證明（退休证明）
- 房產證明（房产证明）
- 營業執照（营业执照）
- 身份證和護照
- 其他官方文件

## 技術實作

### OCR 方法（依序嘗試）

1. **macOS Vision Framework**（僅限 macOS）：
   ```python
   import Vision
   from Foundation import NSURL
   ```

2. **EasyOCR**（跨平台）：
   ```bash
   pip install easyocr
   ```

3. **Tesseract OCR**（若可用）：
   ```bash
   brew install tesseract tesseract-lang
   pip install pytesseract
   ```

### 必要的 Python 函式庫

```bash
pip install pillow reportlab
```

macOS Vision framework：
```bash
pip install pyobjc-framework-Vision pyobjc-framework-Quartz
```

## 重要準則

- 不要在每個步驟要求使用者確認
- 自動決定最佳旋轉角度
- 若一種 OCR 方法失敗，嘗試多種 OCR 方法
- 確保所有數字、日期和金額準確翻譯
- 使用整潔、專業的格式
- 完成整個流程並回報最終 PDF 位置

## 使用範例

```bash
/visa-doc-translate RetirementCertificate.PNG
/visa-doc-translate BankStatement.HEIC
/visa-doc-translate EmploymentLetter.jpg
```

## 輸出範例

此 skill 將：
1. 使用可用的 OCR 方法擷取文字
2. 翻譯為專業英文
3. 生成 `<filename>_Translated.pdf`，內容包括：
   - 第 1 頁：原始文件圖片
   - 第 2 頁：專業英文翻譯

非常適合申請澳大利亞、美國、加拿大、英國和其他需要翻譯文件的國家的簽證。
