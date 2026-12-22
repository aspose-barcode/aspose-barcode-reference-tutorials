---
category: general
date: 2026-12-22
description: 學習在使用簡易 Python 產生器建立 Planet 條碼時，如何儲存條碼及設定尺寸。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to save barcode
- how to set dimensions
- create planet barcode
- barcode generator usage
language: zh-hant
lastmod: 2026-12-22
og_description: 如何快速儲存條碼：本指南將教您如何設定尺寸並使用 Python 產生 Planet 條碼。
og_image_alt: Screenshot showing a saved Planet barcode PNG created by the tutorial
og_title: 如何使用 Planet 產生器儲存條碼並設定尺寸
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Learn how to save barcode and how to set dimensions when creating a
    Planet barcode with a simple Python generator.
  headline: How to save barcode and set dimensions using Planet generator
  type: TechArticle
- description: Learn how to save barcode and how to set dimensions when creating a
    Planet barcode with a simple Python generator.
  name: How to save barcode and set dimensions using Planet generator
  steps:
  - name: Expected output
    text: Running the script creates a file named `PostalPlanetAutoHeight.png` inside
      `YOUR_DIRECTORY`. Opening the image shows a clean Planet barcode that encodes
      `123456`, with each module 4 px wide and the height automatically calculated.
  - name: Changing the image format
    text: 'If your workflow requires JPEG for web delivery, modify the `save` call:'
  - name: Adding a border or background color
    text: 'The generator’s `parameters` object offers many visual tweaks:'
  - name: Handling errors gracefully
    text: 'When writing production‑grade code, wrap the save operation in a try‑except
      block to catch I/O errors:'
  - name: Next steps
    text: '* Explore other `EncodeTypes` to generate QR codes or Code128 barcodes.
      * Experiment with `generator.parameters` to customize colors, margins, and text
      captions. * Integrate the generator into a Flask or Django web service for on‑demand
      barcode creation.'
  type: HowTo
tags:
- barcode
- Python
- Aspose
title: 如何使用 Planet 產生器儲存條碼及設定尺寸
url: /zh-hant/python-java/general/how-to-save-barcode-and-set-dimensions-using-planet-generato/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何使用 Planet 產生器儲存條碼並設定尺寸

**How to save barcode** 是在程式化產生條碼時常見的任務。在本教學中，你將學習 **如何設定尺寸** 以及 **使用 Aspose.BarCode Python API 建立 Planet 條碼** 圖片，然後將它們儲存為磁碟上的 PNG 檔案。

你將一步步完成整個流程——從安裝 SDK、客製化 X‑dimension，到最後將影像寫入檔案。完成後，你會得到一個完整且可執行的腳本，能直接放入任何 Python 專案中使用。無需額外文件說明；本指南自成一體，適用於 Aspose.BarCode 22.9（撰寫時的最新版本）。

## 前置條件

* 已安裝 Python 3.8 或更新版本。
* 有效的 Aspose.BarCode for Python 授權（或使用 30 天評估金鑰）。
* 具備基本的 Python 匯入與物件導向程式碼概念。

如果需要安裝 SDK，請執行：

```bash
pip install aspose-barcode
```

> **專業提示：** 使用虛擬環境 (`python -m venv .venv`) 以保持相依套件的隔離。

## 步驟 1：匯入函式庫並實例化 Planet 條碼產生器

當你想要 **建立 Planet 條碼** 圖片時，第一件事就是建立一個 `BarcodeGenerator` 物件。建構子接受兩個參數：條碼類型 (`EncodeTypes.Planet`) 與要編碼的資料。

```python
# Step 1: Create a Planet barcode generator with the data to encode
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

# The string "123456" is the payload that will be encoded in the Planet symbol
generator = BarcodeGenerator(EncodeTypes.Planet, "123456")
```

*為何重要：* `BarcodeGenerator` 是承載所有條碼設定的核心物件。指定 `EncodeTypes.Planet` 即告訴函式庫使用 Planet 符號，這在郵務應用中相當適合。

## 步驟 2：設定尺寸 – 調整 X‑dimension（模組寬度）

Planet 條碼會自動根據 X‑dimension 計算高度。將 X‑dimension 設為特定像素值，即可在不手動計算高度的情況下控制整體尺寸。

```python
# Step 2: Set the X‑dimension (module width) to 4 pixels for automatic height scaling
generator.parameters.barcode.x_dimension.pixels = 4
```

*說明：*  
* `generator.parameters.barcode.x_dimension` 是一個屬性群組，用於控制單一條碼模組的寬度。  
* 設定為 `4` 像素表示每根條（或空白）寬 4 px。函式庫會按比例縮放條碼高度，保持 Planet 符號的正確長寬比。

> **常見問題：** *如果需要更大的條碼該怎麼辦？*  
> 增加像素值（例如 `8` 或 `12`）。高度會自動調整，無需額外的高度邏輯。

## 步驟 3：儲存條碼 – 將影像持久化為 PNG

現在生成器已完成設定，你可以 **將條碼儲存** 為檔案。`save` 方法接受檔案路徑與影像格式列舉值。

```python
# Step 3: Save the barcode as a PNG image
output_path = "YOUR_DIRECTORY/PostalPlanetAutoHeight.png"
generator.save(output_path, BarCodeImageFormat.Png)
print(f"Barcode saved to {output_path}")
```

*為何需要這樣做：* PNG 提供無損壓縮，使條碼在列印或網頁顯示時保持清晰。如果需要其他格式（JPEG、BMP、TIFF），只要將 `BarCodeImageFormat.Png` 替換為對應的列舉值即可。

### 預期輸出

執行腳本會在 `YOUR_DIRECTORY` 中產生名為 `PostalPlanetAutoHeight.png` 的檔案。開啟影像後會看到一個乾淨的 Planet 條碼，編碼為 `123456`，每個模組寬 4 px，且高度已自動計算。

## 完整、可執行的範例

以下是完整程式碼，你可以將其複製貼上至名為 `generate_planet_barcode.py` 的檔案並執行：

```python
# generate_planet_barcode.py
# -------------------------------------------------
# Complete example: create, configure, and save a Planet barcode
# -------------------------------------------------

from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat
import os

def main():
    # Ensure the output directory exists
    output_dir = "output"
    os.makedirs(output_dir, exist_ok=True)

    # 1️⃣ Create the generator with the payload
    generator = BarcodeGenerator(EncodeTypes.Planet, "123456")

    # 2️⃣ Set the X‑dimension to control size (4 px = moderate size)
    generator.parameters.barcode.x_dimension.pixels = 4

    # 3️⃣ Save as PNG
    output_file = os.path.join(output_dir, "PostalPlanetAutoHeight.png")
    generator.save(output_file, BarCodeImageFormat.Png)

    print(f"✅ Barcode saved successfully: {output_file}")

if __name__ == "__main__":
    main()
```

執行 `python generate_planet_barcode.py` 後會輸出：

```
✅ Barcode saved successfully: output/PostalPlanetAutoHeight.png
```

此影像現在可用於郵寄標籤、物流軟體，或任何接受 Planet 條碼的系統。

## 進階使用（可選）

### 更改影像格式

如果你的工作流程需要使用 JPEG 於網路傳遞，請修改 `save` 呼叫：

```python
generator.save(output_file.replace(".png", ".jpg"), BarCodeImageFormat.Jpeg)
```

### 添加邊框或背景顏色

生成器的 `parameters` 物件提供許多視覺調整選項：

```python
# Add a light gray background
generator.parameters.barcode.back_color = (220, 220, 220)  # RGB tuple

# Add a thin black border
generator.parameters.barcode.border_width = 1
generator.parameters.barcode.border_color = (0, 0, 0)
```

當條碼必須顯示在彩色表單上時，這些設定相當有用。

### 優雅地處理錯誤

在撰寫正式等級的程式碼時，請將儲存操作包在 try‑except 區塊中，以捕捉 I/O 錯誤：

```python
try:
    generator.save(output_path, BarCodeImageFormat.Png)
except Exception as e:
    print(f"❌ Failed to save barcode: {e}")
```

## 常見問題

| 問題 | 答案 |
|----------|--------|
| **我需要手動指定高度嗎？** | 不需要。對於 Planet 條碼，高度是由 X‑dimension 推算出的，只要設定 `x_dimension.pixels` 即可。 |
| **我可以編碼更長的字串嗎？** | Planet 符號支援最多 12 個數字字元。超過此長度會拋出 `ArgumentException`。 |
| **產生的 PNG 適合印表機使用嗎？** | 適合。PNG 為無損格式，解析度由 X‑dimension 決定。若需更高 DPI 輸出，可增加像素值。 |
| **我還能產生其他類型的條碼嗎？** | 同一個 `BarcodeGenerator` 類別支援 QR、Code128、DataMatrix 等多種條碼——只要將 `EncodeTypes.Planet` 改成其他列舉值即可。 |

## 結論

你現在已掌握 **如何儲存條碼** 圖片、**如何設定尺寸**，以及使用 Aspose.BarCode Python 函式庫 **建立 Planet 條碼** 符號的方法。完整腳本示範了 **條碼產生器的使用** 從頭到尾，你也可以依需求擴充至其他格式、顏色或錯誤處理情境。

### 後續步驟

* 探索其他 `EncodeTypes` 以產生 QR Code 或 Code128 條碼。  
* 嘗試使用 `generator.parameters` 自訂顏色、邊距與文字說明。  
* 將產生器整合至 Flask 或 Django 網路服務，以實現即時條碼產生。

祝編程愉快，盡情享受只需幾行 Python 便能產生的清晰、可列印條碼吧！

## 接下來該學什麼？

以下教學涵蓋與本指南緊密相關的主題，並在此基礎上進一步延伸。每個資源皆提供完整可執行的程式碼範例與逐步說明，協助你精通更多 API 功能，並在自己的專案中探索替代實作方式。

- [如何在 Python 中從條碼產生器範例儲存 PNG](/barcode/english/python-java/general/how-to-save-png-from-a-barcode-generator-example-in-python/)
- [如何使用 Python 建立 Planet 條碼 PNG](/barcode/english/python-java/general/how-to-create-planet-barcode-png-with-python/)
- [如何在 Python 中使用 Planet 格式建立帶文字的條碼](/barcode/english/python-java/general/how-to-create-barcode-with-text-using-the-planet-format-in-p/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}