---
category: general
date: 2026-12-30
description: 在 Python 中快速建立條碼圖像——生成帶自訂欄位的 Databar Expanded Stacked 條碼、加入文字，並學習如何將條碼儲存為
  PNG。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create barcode image
- generate barcode with text
- how to configure columns
- barcode generator python
- how to save barcode
language: zh-hant
lastmod: 2026-12-30
og_description: 使用本教學在 Python 中建立條碼圖像。學習產生帶文字的條碼、設定欄位，並將條碼儲存為 PNG。
og_image_alt: Python‑generated Databar Expanded Stacked barcode with 4 columns saved
  as PNG
og_title: 在 Python 中創建條碼圖像 – 步驟指南
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Create barcode image in Python quickly—generate a Databar Expanded
    Stacked barcode with custom columns, add text, and learn how to save barcode as
    PNG.
  headline: How to create barcode image in Python and configure columns
  type: TechArticle
tags:
- barcode
- python
- image-generation
title: 如何在 Python 中建立條碼圖像並設定欄位
url: /zh-hant/python-java/general/how-to-create-barcode-image-in-python-and-configure-columns/
---

# 如何在 Python 中建立條碼圖像並設定欄位

如果您需要從 Python 程式碼**建立條碼圖像**檔案，本指南將逐步說明。 我們將產生一個包含自訂文字的 Databar Expanded Stacked 條碼，設定欄位數量，然後將結果儲存為 PNG 檔案。  

許多開發者想知道如何**產生帶文字的條碼**，同時控制版面細節，例如欄位數。 本教學解答此問題，並提供可直接執行的範例。

您將逐步完成整個流程，從安裝所需函式庫、客製化條碼參數，到最終寫入圖像至磁碟。 不需要額外文件——只要複製程式碼、執行，即可取得可嵌入報告、標籤或網頁的條碼圖像。

## 前置條件

* 已安裝 Python 3.8+。
* 能取得 `python-barcode` 套件或任何提供 `BarcodeGenerator` 類別的條碼 SDK（本範例使用假想的 `aspose.barcode` 風格 API，但概念適用於大多數函式庫）。
* 具備寫入欲儲存圖像之目錄的權限。

如果尚未安裝該函式庫，請執行以下指令：

```bash
pip install aspose-barcode
```

> **專業提示：** 使用虛擬環境 (`python -m venv venv`) 以保持相依性隔離。

## 步驟 1：匯入條碼類別並建立產生器

要**建立條碼圖像**檔案，您必須先以所需的符號系統與欲編碼的文字實例化產生器物件。

```python
# Step 1: Import required classes
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

# Initialize the generator for Databar Expanded Stacked with custom text
generator = BarcodeGenerator(
    EncodeTypes.DatabarExpandedStacked,      # symbology
    "Databar Expanded Stacked long"         # text to encode
)
```

*此步驟的重要性*：`BarcodeGenerator` 將條碼類型（`EncodeTypes.DatabarExpandedStacked`）與可讀文字結合。若省略文字參數，產生的圖像將為空或僅含預設資料，這樣就失去了**產生帶文字的條碼**的目的。

## 步驟 2：設定條碼的欄位數

預設情況下，Databar Expanded Stacked 格式使用單一欄位。若要調整視覺密度，可於 `data_bar` 參數群組上設定 `columns` 屬性。

```python
# Step 2: Configure the barcode to use 4 columns
generator.parameters.barcode.data_bar.columns = 4
```

### 了解欄位設定

* **功能說明**：增加欄位數會將編碼資料分散到更多垂直切片，使條碼變寬，但在較大尺寸印刷時更易被掃描器讀取。
* **使用時機**：若您的標籤有足夠的水平空間或需要更高的掃描可靠度，建議設定欄位。
* **例外情況**：將 `columns` 設為超出允許範圍（通常為 1‑4）的值會拋出例外。若值來源於使用者輸入，務必先驗證。

## 步驟 3：將條碼儲存為圖像檔案

產生器已完整設定後，您可以**儲存條碼**輸出為 PNG 檔（或任何支援的格式）。`save` 方法接受目標路徑與圖像格式列舉值。

```python
# Step 3: Save the generated barcode as a PNG image
output_path = "YOUR_DIRECTORY/DatabarExpandedCols4.png"
generator.save(output_path, BarCodeImageFormat.PNG)
print(f"Barcode image saved to {output_path}")
```

*此步驟的重要性*：`save` 操作會將點陣圖寫入磁碟，讓您能在 PDF、HTML 頁面中嵌入檔案，或直接列印。使用 `BarCodeImageFormat.PNG` 可確保無損壓縮與廣泛相容性。

### 預期輸出

執行上述三個步驟會產生名為 `DatabarExpandedCols4.png` 的檔案。開啟該檔案會看到一張**條碼圖像**，外觀類似下方示意圖：

![具有 4 個欄位的 Databar Expanded Stacked 條碼](databar_expanded_cols4.png){alt="Python 產生的具有 4 個欄位的 Databar Expanded Stacked 條碼，已儲存為 PNG"}

圖像在條碼下方包含編碼文字「Databar Expanded Stacked long」，證明我們已成功**產生帶文字的條碼**。

## 完整、可執行的範例

將所有步驟整合起來，以下是一個可自行複製貼上至 `create_barcode.py` 並執行的完整腳本：

```python
"""
Full example: create barcode image in Python,
configure columns, and save as PNG.
"""

from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

def create_databar_expanded_stacked(output_dir: str, filename: str = "DatabarExpandedCols4.png"):
    # Initialize generator with desired text
    generator = BarcodeGenerator(
        EncodeTypes.DatabarExpandedStacked,
        "Databar Expanded Stacked long"
    )

    # Configure to use 4 columns
    generator.parameters.barcode.data_bar.columns = 4

    # Build full output path
    output_path = f"{output_dir}/{filename}"

    # Save as PNG
    generator.save(output_path, BarCodeImageFormat.PNG)
    print(f"Barcode image saved to {output_path}")

if __name__ == "__main__":
    # Replace with your actual directory
    create_databar_expanded_stacked("YOUR_DIRECTORY")
```

執行此腳本會產生前述相同的 PNG 檔。您可以自由調整 `columns` 值、`EncodeTypes` 列舉或文字字串，以符合自己的使用情境。

## 常見問題與疑難排解

| Question | Answer |
|----------|--------|
| **我可以產生其他條碼類型嗎？** | 可以。將 `EncodeTypes.DatabarExpandedStacked` 替換為任何支援的列舉值，例如 `EncodeTypes.Code128` 或 `EncodeTypes.QR`。 |
| **如果目錄不存在該怎麼辦？** | `save` 方法會拋出 `FileNotFoundError`。請先建立目錄（`os.makedirs(output_dir, exist_ok=True)`）。 |
| **如何變更圖像格式？** | 傳入不同的 `BarCodeImageFormat` 值，例如 `BarCodeImageFormat.JPEG` 或 `BarCodeImageFormat.BMP`。 |
| **有沒有辦法設定圖像解析度？** | 有。於呼叫 `save` 前調整 `generator.parameters.image.resolution`。 |
| **如果需要將條碼嵌入 PDF 該怎麼辦？** | 先產生 PNG，之後使用 PDF 函式庫（例如 `reportlab`）將圖像插入。 |

## 生產環境使用建議

* **驗證輸入** – 總是對傳入產生器的文字進行清理，以避免來源為使用者時的注入攻擊。
* **快取產生的圖像** – 若相同條碼被重複請求，請將 PNG 儲存並從磁碟或 CDN 提供。
* **批次處理** – 將產生邏輯包在迴圈中，以一次產生多個條碼，並重複使用單一 `BarcodeGenerator` 實例以提升效能。

## 結論

現在您已了解如何在 Python 中**建立條碼圖像**檔案、**產生帶文字的條碼**、**設定欄位**，以及**將條碼儲存**為 PNG。遵循這三步驟——初始化產生器、調整欄位數、寫入圖像——即可在任何 Python 驅動的工作流程中嵌入條碼，無論是庫存系統或自動化報告產生。

想要進一步探索嗎？試著產生 QR Code、調整顏色，或使用 `reportlab` 直接將輸出整合至 PDF。這些延伸功能皆基於本教學的基礎，讓學習曲線更加平順。

祝程式開發愉快！

## 接下來該學什麼？

以下教學涵蓋與本指南密切相關的主題，並以此為基礎。每個資源皆提供完整可執行的程式碼範例與逐步說明，協助您精通其他 API 功能，並在專案中探索替代實作方式。

- [如何使用 Aspose.BarCode 在 Python 中建立條碼圖像](/barcode/english/python-java/general/how-to-create-barcode-image-in-python-with-aspose-barcode/)
- [如何建立 QR 條碼並匯出為 PNG 圖像](/barcode/english/python-java/general/how-to-create-qr-barcode-and-export-it-as-a-png-image/)
- [如何使用 Python 建立郵政條碼圖像](/barcode/english/python-java/general/how-to-create-postal-barcode-image-with-python/)