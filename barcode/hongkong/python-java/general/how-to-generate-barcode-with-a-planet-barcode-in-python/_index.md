---
category: general
date: 2026-12-22
description: 學習如何在 Python 中使用 Planet 符號系統產生條碼。本分步指南亦說明如何製作帶有空白條的 Planet 條碼。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to generate barcode
- create planet barcode
- Python barcode library
- Planet symbology
- empty bar barcode
- barcode image format PNG
language: zh-hant
lastmod: 2026-12-22
og_description: 如何使用 Planet 符號在 Python 中產生條碼。請依照本指南，以自訂尺寸和空白條製作 Planet 條碼。
og_image_alt: Python code generating a Planet barcode saved as PNG
og_title: 如何在 Python 中使用 Planet 條碼生成條碼
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Learn how to generate barcode in Python using the Planet symbology.
    This step‑by‑step guide also shows how to create planet barcode with empty bars.
  headline: How to generate barcode with a Planet barcode in Python
  type: TechArticle
- description: Learn how to generate barcode in Python using the Planet symbology.
    This step‑by‑step guide also shows how to create planet barcode with empty bars.
  name: How to generate barcode with a Planet barcode in Python
  steps:
  - name: Install the Aspose.BarCode package
    text: '```bash pip install aspose-barcode ```'
  - name: Expected output
    text: Running the script creates a file similar to the one shown below (the image
      is a placeholder for illustration purposes).
  - name: Adjusting image size and background color
    text: '```python barcode_generator.parameters.image.width = 300 # width in pixels
      barcode_generator.parameters.image.height = 150 # height in pixels barcode_generator.parameters.image.background_color
      = System.Drawing.Color.LightGray ```'
  - name: Changing the foreground color
    text: '```python barcode_generator.parameters.barcode.bar_color = System.Drawing.Color.DarkBlue
      ```'
  - name: Exporting to other formats
    text: '```python barcode_generator.save("PlanetBarcode.jpg", BarCodeImageFormat.JPEG)
      barcode_generator.save("PlanetBarcode.tif", BarCodeImageFormat.TIFF) ```'
  - name: Handling non‑numeric data
    text: Planet barcodes only accept up to six numeric characters. Attempting to
      encode `"ABC123"` raises an `ArgumentException`. Validate your input before
      calling `generate_planet_barcode`.
  type: HowTo
tags:
- barcode
- Python
- Aspose.BarCode
- image generation
title: 如何在 Python 中使用 Planet 條碼產生條碼
url: /zh-hant/python-java/general/how-to-generate-barcode-with-a-planet-barcode-in-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何在 Python 中產生 Planet 條碼

如果你需要了解 **如何在 Python 中產生條碼**，本指南將一步步帶領你完成整個流程。我們亦會示範如何 **建立 Planet 條碼**，並可自訂尺寸與空白條，最後將結果儲存為 PNG 圖片。

以程式方式產生條碼可省去使用圖形編輯器的手動步驟，並確保每次掃描的結果都一致。完成本教學後，你將能夠：

* 安裝所需的函式庫。
* 使用自己的資料初始化 Planet 條碼產生器。
* 調整 X‑dimension 以獲得更細緻的細節。
* 以空白（未填滿）條渲染條碼。
* 將影像儲存至磁碟並驗證輸出。

本範例使用 **Aspose.BarCode for Python via .NET** 函式庫，該函式庫支援超過 150 種條碼符號，包括少見的 Planet 格式。

## 前置條件

在開始之前，請確保你已具備以下條件：

| 需求 | 原因 |
|------|------|
| Python 3.9 or newer | 此函式庫以 .NET 6+ 為目標，透過 `pythonnet` 向 Python 暴露。 |
| `pip`（Python 套件管理員） | 用於安裝 Aspose.BarCode 套件。 |
| 可寫入的目錄，用於儲存輸出影像 | 腳本會將 PNG 檔案儲存至此位置。 |

### 安裝 Aspose.BarCode 套件

```bash
pip install aspose-barcode
```

如果遇到關於缺少 .NET 執行環境的 `ImportError`，請從 Microsoft 官方網站下載並安裝最新的 .NET 6 SDK，並確保 `dotnet` 已加入你的 PATH。

## 如何產生條碼 – 完整的 Python 範例

以下腳本是一個獨立且可執行的範例，**建立 Planet 條碼**、設定空白條，並將影像寫入 `PlanetEmptyBars.png`。

```python
# barcode_planet_example.py
import os
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

def generate_planet_barcode(data: str, output_path: str, x_pixels: int = 4, filled: bool = False):
    """
    Generates a Planet barcode with the given data.

    Args:
        data: The string to encode (Planet supports numeric data up to 6 digits).
        output_path: Full file path where the PNG image will be saved.
        x_pixels: Width of a single module (X‑dimension) in pixels. Default is 4 for finer detail.
        filled: When False the bars are rendered empty (unfilled). When True they are solid.
    """
    # Step 1: Create a Planet barcode generator with the desired data
    barcode_generator = BarcodeGenerator(EncodeTypes.PLANET, data)

    # Step 2: Set the module (X) dimension to the requested pixel size
    barcode_generator.parameters.barcode.x_dimension.pixels = x_pixels

    # Step 3: Configure the barcode to render empty (unfilled) bars
    barcode_generator.parameters.barcode.filled_bars = filled

    # Ensure the output directory exists
    os.makedirs(os.path.dirname(output_path), exist_ok=True)

    # Step 4: Save the generated barcode as a PNG image
    barcode_generator.save(output_path, BarCodeImageFormat.PNG)

    print(f"Barcode saved to {output_path}")

if __name__ == "__main__":
    # Example usage – change the values as needed
    data_to_encode = "123456"                     # Planet accepts up to 6 numeric characters
    output_file = "output/PlanetEmptyBars.png"   # Adjust the directory to your preference

    generate_planet_barcode(
        data=data_to_encode,
        output_path=output_file,
        x_pixels=4,        # finer detail than the default 2‑pixel module
        filled=False      # render empty bars (the core of this tutorial)
    )
```

**每個步驟的重要性**

1. **Creating the generator** – `BarcodeGenerator` 類別是所有條碼類型的入口點。傳入 `EncodeTypes.PLANET` 即告訴函式庫使用 Planet 符號，這在某些國家的郵政服務中非常適合。
2. **Setting the X‑dimension** – `x_dimension.pixels` 屬性控制單一模組的寬度。設定為 `4` 可產生較高解析度的條碼，仍保持可掃描，同時提供更多視覺細節。
3. **Empty bar rendering** – 將 `filled_bars` 設為 `False` 會指示渲染器僅繪製條的輪廓。當你需要「空心」外觀以符合品牌或設計限制時，此功能非常有用。
4. **Saving as PNG** – `BarCodeImageFormat.PNG` 產生無損影像，保留可靠掃描所需的清晰邊緣。

### 預期輸出

執行腳本會產生與下圖類似的檔案（此影像僅作示範用的佔位圖）。

![由 Python 產生的空白條 Planet 條碼](/images/planet-empty-bars.png){: .align-center alt="Python 程式碼產生的 Planet 條碼並儲存為 PNG"}

在任何影像檢視器中開啟 `output/PlanetEmptyBars.png`；你應該會看到一個由未填滿條組成的矩形圖案，代表數字字串 `123456`。使用支援 Planet 的條碼閱讀器掃描此影像，將會回傳原始資料。

## 建立自訂選項的 Planet 條碼步驟

如果你需要進一步微調條碼，Aspose.BarCode API 提供許多額外參數。以下列出在 **建立 Planet 條碼** 影像時常見的變化。

### 調整影像尺寸與背景顏色

```python
barcode_generator.parameters.image.width = 300   # width in pixels
barcode_generator.parameters.image.height = 150  # height in pixels
barcode_generator.parameters.image.background_color = System.Drawing.Color.LightGray
```

### 更改前景顏色

```python
barcode_generator.parameters.barcode.bar_color = System.Drawing.Color.DarkBlue
```

### 匯出為其他格式

```python
barcode_generator.save("PlanetBarcode.jpg", BarCodeImageFormat.JPEG)
barcode_generator.save("PlanetBarcode.tif", BarCodeImageFormat.TIFF)
```

### 處理非數字資料

Planet 條碼僅接受最多六個數字字元。嘗試編碼 `"ABC123"` 會拋出 `ArgumentException`。在呼叫 `generate_planet_barcode` 前請先驗證你的輸入。

```python
if not data.isdigit() or len(data) > 6:
    raise ValueError("Planet barcode requires 1‑6 numeric characters.")
```

## 常見陷阱與專業提示

| 陷阱 | 如何避免 |
|------|----------|
| **缺少 .NET 執行環境** | 安裝最新的 .NET 6 SDK，並驗證 `dotnet --info` 能正常執行且無錯誤。 |
| **資料長度不正確** | Planet 條碼最多接受六位數字；請視需要截斷或補齊字串。 |
| **檔案權限錯誤** | 確保寫入的目錄已存在且你擁有寫入權限。可使用如範例所示的 `os.makedirs(..., exist_ok=True)`。 |
| **影像尺寸異常** | 預設影像尺寸可能對列印而言太小；請明確設定 `image.width` 與 `image.height`。 |
| **`filled_bars` 旗標混淆** | `True` 會渲染實心條；`False` 會渲染輪廓。請再次確認此旗標是否符合你需要的視覺樣式。 |

**專業提示：** 在批次產生大量條碼時，重複使用同一個 `BarcodeGenerator` 實例，僅更新 `code_text` 屬性。這可減少物件建立的開銷，提升處理速度。

## 驗證條碼是否正常

儲存 PNG 後，你可以使用任何免費的條碼掃描應用程式（例如 ZXing Companion）來確認資料：

1. 在手機上開啟掃描應用程式。
2. 將相機對準顯示在螢幕上的 `PlanetEmptyBars.png`。
3. 應用程式應顯示 `123456`（或你所編碼的任何資料）。

如果掃描器回報錯誤，請檢查以下項目：

* 影像未被壓縮（使用 PNG 以確保無損品質）。
* X‑dimension 設定未過低（值小於 2 像素可能導致無法辨識）。
* 條碼資料符合 Planet 僅接受數字的規則。

## 結論

在本教學中，你學會了在 Python 中 **產生條碼**，以及如何 **建立帶空白條的 Planet 條碼**，包括自訂模組大小與 PNG 輸出。完整且可執行的範例展示了所有必要步驟——從安裝 Aspose.BarCode 套件到驗證最終影像。

你現在可以在此基礎上擴展：

* 透過更換 `EncodeTypes.PLANET` 產生其他符號（QR、Code128、DataMatrix）。
* 將條碼產生整合至 Web 服務或批次處理管線。
* 自訂顏色、尺寸與影像格式，以符合品牌指引。

祝程式開發順利，願你的掃描永遠精準無誤！

## 接下來你可以學習什麼？

以下教學涵蓋與本指南緊密相關的主題，並在此基礎上延伸技術。每個資源皆包含完整可運作的程式碼範例與逐步說明，協助你精通更多 API 功能，並在自己的專案中探索其他實作方式。

- [如何使用 Python 建立 Planet 條碼 PNG](/barcode/english/python-java/general/how-to-create-planet-barcode-png-with-python/)
- [如何在 Python 中使用 Planet 格式建立帶文字的條碼](/barcode/english/python-java/general/how-to-create-barcode-with-text-using-the-planet-format-in-p/)
- [如何建立帶實心與空白條的 Planet 條碼](/barcode/english/python-java/general/how-to-create-planet-barcode-with-filled-and-empty-bars/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}