---
category: general
date: 2026-12-22
description: 學習如何在 Python 中產生條碼、設定欄位、設定列，並使用條碼產生器儲存圖像。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to generate barcode
- how to set columns
- how to set rows
- barcode generator python
language: zh-hant
lastmod: 2026-12-22
og_description: 如何在 Python 中產生條碼、設定欄與列，並使用條碼產生器匯出為 PNG。
og_image_alt: Python code generating a Databar Expanded Stacked barcode saved as PNG
og_title: 如何使用 Python 產生條碼 – 設定欄與列
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Learn how to generate barcode in Python, set columns, set rows, and
    save the image using a barcode generator.
  headline: How to generate barcode with Python, set columns and rows
  type: TechArticle
- description: Learn how to generate barcode in Python, set columns, set rows, and
    save the image using a barcode generator.
  name: How to generate barcode with Python, set columns and rows
  steps:
  - name: '**Validate input** – never trust external data for `columns` and `rows`.
      Ensure they fall within the allowed range.'
    text: '**Validate input** – never trust external data for `columns` and `rows`.
      Ensure they fall within the allowed range.'
  - name: '**Cache generated images** – if the same barcode is requested repeatedly,
      store the PNG on disk or in memory to avoid recomputation.'
    text: '**Cache generated images** – if the same barcode is requested repeatedly,
      store the PNG on disk or in memory to avoid recomputation.'
  - name: '**Thread safety** – `BarcodeGenerator` instances are not thread‑safe. Create
      a new instance per request in a web service.'
    text: '**Thread safety** – `BarcodeGenerator` instances are not thread‑safe. Create
      a new instance per request in a web service.'
  - name: '**Performance** – Rendering a barcode takes ~10‑30 ms on a modern CPU.
      For batch processing, consider reusing a single generator and only updating
      the `text` property.'
    text: '**Performance** – Rendering a barcode takes ~10‑30 ms on a modern CPU.
      For batch processing, consider reusing a single generator and only updating
      the `text` property.'
  type: HowTo
tags:
- barcode
- python
- image generation
title: 如何使用 Python 生成條碼，設定列與行
url: /zh-hant/python-java/general/how-to-generate-barcode-with-python-set-columns-and-rows/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何使用 Python 產生條碼，設定欄與列

如果你需要在 Python 應用程式中 **產生條碼**，本指南會向你展示完整的工作流程。你將會看到如何設定欄位、如何設定列，並使用流行的條碼產生器函式庫將結果匯出為 PNG 檔案。

以程式方式產生條碼可省去使用桌面工具的手動步驟，並讓你直接將影像嵌入報告、發票或行動應用程式中。以下範例使用 `aspose-barcode` 套件，支援 Databar Expanded Stacked 格式，但其概念同樣適用於任何提供 `BarcodeGenerator`‑style API 的函式庫。

## 前置條件

在開始之前，請確保你已具備：

* 已安裝 Python 3.8 或更新版本。
* 具備 pip 相容的環境（virtualenv、conda，或系統直譯器）。
* 有網路連線以安裝 `aspose-barcode` 套件（或其他遵循相同模式的條碼產生器）。

```bash
pip install aspose-barcode
```

> **專業提示：** 若你偏好純 Python 實作，`python-barcode` 套件亦可使用，但目前尚未支援本教學中使用的 Databar Expanded Stacked 符號系統。

## 第一步：匯入函式庫並建立產生器（產生條碼）

第一步是匯入所需的類別，並實例化一個 `BarcodeGenerator`。建構子接受兩個參數：條碼類型 (`EncodeTypes.DatabarExpandedStacked`) 與你想要編碼的文字。

```python
from aspose.barcode import BarCodeGenerator, EncodeTypes, BarCodeImageFormat

# Create a generator for a Databar Expanded Stacked barcode with the desired text
generator = BarCodeGenerator(
    EncodeTypes.DatabarExpandedStacked,
    "Databar Expanded Stacked long"
)
```

*為什麼這很重要：* 實例化產生器會配置內部的渲染引擎，並準備接受版面配置參數。沒有這個物件就無法修改欄或列。

## 第二步：設定條碼版面 – 設定 4 欄 3 列（設定欄，設定列）

大多數 2‑D 條碼都會公開版面屬性，例如欄數與列數。在 Aspose API 中，這些屬性可透過 `generator.parameters.barcode.data_bar` 取得。

```python
# Set 4 columns
generator.parameters.barcode.data_bar.columns = 4

# Set 3 rows
generator.parameters.barcode.data_bar.rows = 3
```

*為什麼需要設定欄與列：* Databar Expanded Stacked 格式在擴大矩陣大小時可編碼更多資料。調整欄與列讓你在可讀性與儲存資訊量之間取得平衡。

### 了解欄與列的限制

* **最大欄數：** 9（視符號系統版本而定）。
* **最大列數：** 9。
* **最小值：** 1 欄與 1 列。

若傳入超出上述範圍的值，函式庫會拋出 `ValueError`。請務必在套用前驗證使用者輸入。

## 第三步：將產生的條碼儲存為 PNG 圖片（條碼產生器 Python）

完成版面設定後，即可將條碼渲染為圖像檔案。`save` 方法接受目標路徑與欲輸出的圖像格式。

```python
# Save the generated barcode as a PNG image
output_path = "output/DatabarExpandedStacked_4x3.png"
generator.save(output_path, BarCodeImageFormat.Png)
print(f"Barcode saved to {output_path}")
```

*為什麼使用 PNG：* PNG 保持無損品質，對於依賴清晰邊緣的掃描器至關重要。若需要較小的檔案，可改用 `BarCodeImageFormat.Jpeg`，但需留意壓縮產生的雜訊。

### 預期輸出

開啟 `DatabarExpandedStacked_4x3.png` 後，會看到一個高對比度的黑白條碼，矩陣為 4 × 3。使用標準條碼閱讀器掃描此圖像，應回傳原始文字 `"Databar Expanded Stacked long"`。

![Python 條碼產生器輸出顯示 Databar Expanded Stacked 條碼](https://example.com/images/databar-expanded-stacked.png){.align-center alt="Python 條碼產生器輸出顯示 Databar Expanded Stacked 條碼"}

## 完整、可執行的腳本

將所有步驟整合後，即可得到一個可直接複製、貼上並執行的單一腳本：

```python
# -*- coding: utf-8 -*-
"""
How to generate barcode in Python, set columns and rows,
and save as PNG using Aspose.BarCode.
"""

from aspose.barcode import BarCodeGenerator, EncodeTypes, BarCodeImageFormat
import os

def main():
    # Ensure the output directory exists
    out_dir = "output"
    os.makedirs(out_dir, exist_ok=True)

    # Step 1: create the generator (how to generate barcode)
    generator = BarCodeGenerator(
        EncodeTypes.DatabarExpandedStacked,
        "Databar Expanded Stacked long"
    )

    # Step 2: configure layout (how to set columns, how to set rows)
    generator.parameters.barcode.data_bar.columns = 4  # set 4 columns
    generator.parameters.barcode.data_bar.rows = 3     # set 3 rows

    # Step 3: save as PNG (barcode generator python)
    output_file = os.path.join(out_dir, "DatabarExpandedStacked_4x3.png")
    generator.save(output_file, BarCodeImageFormat.Png)

    print(f"Barcode generated and saved to: {output_file}")

if __name__ == "__main__":
    main()
```

執行腳本會產生前述的 PNG 檔案。你可以變更 `columns` 與 `rows` 的值，以測試不同的矩陣大小。

## 常見變化與邊緣案例

| 情況 | 要變更的項目 | 原因 |
|-----------|----------------|-----|
| **不同的符號系統** | 將 `EncodeTypes.DatabarExpandedStacked` 替換為 `EncodeTypes.QR` 或 `EncodeTypes.Code128`。 | 讓你使用相同的產生器模式產生 QR Code、Code‑128 等其他條碼。 |
| **動態文字** | 傳入變數取代硬編碼的字串。 | 在編碼訂單號、URL 或使用者 ID 時非常實用。 |
| **自訂顏色** | 使用 `generator.parameters.barcode.back_color = Color.White` 與 `generator.parameters.barcode.fore_color = Color.Blue`。 | 提升視覺與品牌指南的整合度。 |
| **錯誤處理** | 將產生區塊包在 `try/except` 中，以捕捉欄/列數值無效時的 `ValueError`。 | 防止使用者輸入超出範圍時程式當機。 |

## 生產環境使用小技巧

1. **驗證輸入** – 絕不要直接信任外部傳入的 `columns` 與 `rows`，必須確保其落在允許的範圍內。  
2. **快取產生的影像** – 若相同條碼被頻繁請求，可將 PNG 儲存於磁碟或記憶體，以避免重複計算。  
3. **執行緒安全** – `BarcodeGenerator` 實例並非執行緒安全，請在 Web 服務的每個請求中建立新實例。  
4. **效能** – 在現代 CPU 上渲染條碼大約需要 10‑30 ms。若需批次處理，可考慮重複使用同一個產生器，只更新 `text` 屬性。

## 結論

你現在已掌握 **產生條碼** 的 Python 方法、**設定欄**、**設定列**，以及如何使用 **條碼產生器 Python** 函式庫將結果儲存。完整腳本示範了從安裝套件到產生可供掃描的 PNG 檔案的端到端流程。

接下來，可探索相關主題，例如 **如何在 Python 中產生 QR Code**、**如何在 PDF 報告中嵌入條碼**，或 **如何在 Flask API 中即時產生條碼**。這些主題皆建立在本指南的基本步驟之上，讓你能自信地擴充解決方案。

祝程式開發順利，願你的掃描永遠無誤！

## 接下來該學什麼？

以下教學涵蓋與本指南技術緊密相關的主題，每篇都提供完整可執行的程式碼範例與逐步說明，協助你精通更多 API 功能，並在自己的專案中探索不同的實作方式。

- [如何使用 Aspose.BarCode 在 Python 中產生條碼影像](/barcode/english/python-java/general/how-to-generate-barcode-images-in-python-using-aspose-barcod/)
- [如何在 Python 中的條碼產生器範例中儲存 PNG](/barcode/english/python-java/general/how-to-save-png-from-a-barcode-generator-example-in-python/)
- [如何使用 Aspose.Barcode 在 Python 中產生 QR Code 影像 – 完整指南](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}