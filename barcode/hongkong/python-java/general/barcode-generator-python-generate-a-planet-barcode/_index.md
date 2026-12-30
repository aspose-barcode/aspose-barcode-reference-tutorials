---
category: general
date: 2026-12-30
description: 條碼產生器 Python 教學示範如何產生 Planet 條碼、建立空白條，並將條碼圖像儲存為 PNG。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- barcode generator python
- how to generate planet barcode
- create planet barcode
- barcode image save
- how to create empty barcode
language: zh-hant
lastmod: 2026-12-30
og_description: Python 條碼產生器可讓您產生 Planet 條碼、設定空白條，並儲存條碼圖像。跟隨此一步一步的教學，掌握 Python 條碼製作。
og_image_alt: barcode generator python example output showing empty Planet barcode
  PNG
og_title: Python 條碼產生器 – 完整指南：創建 Planet 條碼
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Barcode generator python tutorial shows how to generate a Planet barcode,
    create empty bars, and save the barcode image as PNG.
  headline: 'Barcode generator python: generate a Planet barcode'
  type: TechArticle
tags:
- barcode
- python
- imaging
title: 條碼產生器 Python：產生 Planet 條碼
url: /zh-hant/python-java/general/barcode-generator-python-generate-a-planet-barcode/
---

# Barcode generator python: 產生 Planet 條碼

如果你需要從 Python 程式碼 **產生 Planet 條碼**，**barcode generator python** 讓這個過程變得簡單。本教學會精確說明 **如何產生 planet 條碼**（含空白條）以及如何 **barcode image save** 結果為 PNG 檔案。

你將學會：

* 安裝 Aspose.BarCode 的 Python 程式庫。
* 使用產生器建立 **planet 條碼**。
* 調整條寬並切換為空白（未填充）條。
* 使用 **barcode image save** 方法儲存條碼影像。
* 將範例延伸至不同尺寸、格式或自訂資料。

本指南假設你具備基本的 Python 知識，且已有可運作的開發環境（建議使用 Python 3.8 以上）。

---

## Prerequisites

| 需求 | 原因說明 |
|------|----------|
| Python 3.8 或更新版本 | Aspose.BarCode Python 套件以 Python 3.8+ 為目標。 |
| `pip`（Python 套件管理員） | 用於安裝條碼程式庫。 |
| 對儲存 PNG 的資料夾具有寫入權限 | **barcode image save** 步驟會將檔案寫入磁碟。 |

如果你符合上述需求，即可開始。

---

## Step 1 – 安裝條碼程式庫

取得 **barcode generator python** 最可靠的方式是透過 PyPI。  
在終端機執行以下指令：

```bash
pip install aspose-barcode
```

`aspose-barcode` 套件包含本教學中會使用到的 `BarcodeGenerator` 類別。  
安裝完成後，你可以匯入所需的符號：

```python
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat
```

> **Pro tip:** 使用虛擬環境（`python -m venv venv`）以將相依套件與其他專案隔離。

---

## Step 2 – 使用 barcode generator python 建立 planet 條碼

現在程式庫已可使用，請以 **planet 條碼** 格式以及欲編碼的資料建立產生器實例：

```python
# Step 2: Initialise a Planet barcode with the data "123456"
barcode_generator = BarcodeGenerator(EncodeTypes.Planet, "123456")
```

*`EncodeTypes.Planet`* 會告訴產生器使用 Planet 符號，該符號常用於郵政服務。  
第二個參數是原始資料字串；你可以將 `"123456"` 替換為符合 Planet 規格的任意數字字串。

---

## Step 3 – 如何建立空白條碼 – 設定空白（未填充）條

一般的 Planet 條碼會印出實心條，但許多郵政系統需要 **empty bars**（未填充的條）。  
以下程式碼會切換此行為：

```python
# Step 3: Configure the barcode to use empty (unfilled) bars
barcode_generator.parameters.barcode.filled_bars = False
```

將 `filled_bars` 設為 `False` 會指示渲染器僅繪製每條的輪廓，內部保持透明。  
這就是在 Planet 格式中 **如何建立空白條碼** 的核心。

---

## Step 4 – 設定條寬（像素）以提升可讀性

你可以使用 `x_dimension` 屬性控制每條的視覺粗細。  
`4` 像素的數值在大多數螢幕顯示上表現良好：

```python
# Step 4: Set the width of each bar (in pixels)
barcode_generator.parameters.barcode.x_dimension.pixels = 4
```

如果需要更細或更粗的外觀，請相應調整此整數值。  
較大的數值會產生較粗的條，對於低解析度印表機的列印很有幫助。

---

## Step 5 – barcode image save – 匯出條碼為 PNG

最後，將產生的影像寫入磁碟。  
**barcode image save** 方法接受目標路徑與欲輸出的影像格式：

```python
# Step 5: Save the barcode image as a PNG file
output_path = "output/PostalPlanetEmptyBars.png"
barcode_generator.save(output_path, BarCodeImageFormat.PNG)
print(f"Barcode saved to {output_path}")
```

在執行腳本前，請確保 `output` 目錄已存在，否則 Python 會拋出 `FileNotFoundError`。  
你可以以程式方式建立資料夾：

```python
import os
os.makedirs(os.path.dirname(output_path), exist_ok=True)
```

產生的 PNG 檔案包含一個空條 Planet 條碼，外觀如下（僅供示意）：

![barcode generator python 範例輸出顯示空白 Planet 條碼 PNG](https://example.com/planet-empty.png "由 barcode generator python 產生的空白 Planet 條碼")

*Alt text: barcode generator python 範例輸出顯示空白 Planet 條碼 PNG.*

---

## 完整可執行範例

將上述步驟整合起來，以下是一個完整且可執行的腳本，示範 **如何產生 planet 條碼**、使用空白條建立 **planet 條碼**，以及 **barcode image save** 結果：

```python
# full_example.py
import os
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

def generate_planet_barcode(data: str, output_file: str, bar_width: int = 4,
                            filled: bool = False) -> None:
    """
    Generates a Planet barcode with the given data and saves it as a PNG.

    Args:
        data: Numeric string to encode (e.g., "123456").
        output_file: Full path where the PNG will be stored.
        bar_width: Width of each bar in pixels (default 4).
        filled: When False, creates an empty (unfilled) barcode.
    """
    # Initialise the generator with Planet symbology
    generator = BarcodeGenerator(EncodeTypes.Planet, data)

    # Configure bar width
    generator.parameters.barcode.x_dimension.pixels = bar_width

    # Choose filled or empty bars
    generator.parameters.barcode.filled_bars = filled

    # Ensure the output directory exists
    os.makedirs(os.path.dirname(output_file), exist_ok=True)

    # Save the image as PNG
    generator.save(output_file, BarCodeImageFormat.PNG)
    print(f"Barcode saved to {output_file}")

if __name__ == "__main__":
    # Example usage
    generate_planet_barcode(
        data="123456",
        output_file="output/PostalPlanetEmptyBars.png",
        bar_width=4,
        filled=False  # This creates an empty barcode
    )
```

執行 `python full_example.py` 會產生 `output/PostalPlanetEmptyBars.png`。  
使用任何影像檢視器開啟該檔案，以確認條碼正確呈現。

---

## 常見問題與邊緣案例處理

| 問題 | 回答 |
|------|------|
| **我可以產生實心 Planet 條碼嗎？** | 將 `filled=True`（或省略此行）即可使用實心條。 |
| **`barcode image save` 支援哪些格式？** | Aspose.BarCode 支援 PNG、JPEG、BMP、GIF、TIFF 與 SVG。將 `BarCodeImageFormat.PNG` 改為其他列舉值即可。 |
| **如果我的資料包含非數字字元會怎樣？** | Planet 條碼僅接受數字資料。若提供字母會拋出驗證錯誤。 |
| **如何在不影響條寬的情況下變更影像尺寸？** | 調整 `generator.parameters.image.width` 與 `height` 屬性；條會按比例縮放。 |
| **有沒有方法加入可讀的說明文字？** | 在儲存前使用 `generator.parameters.caption.visible = True`，並設定 `generator.parameters.caption.text = "Your text"`。 |

---

## 生產環境使用技巧

* **快取產生器**：如果需要大量產生具有相同設定的條碼，重複使用同一實例可減少開銷。  
* **驗證輸入**：在呼叫 `generate_planet_barcode` 前先驗證資料，以避免執行時例外。  
* **批次處理**：遍歷資料字串清單，將每個 PNG 寫入唯一命名的檔案。  
* **效能**：對於大型批次，建議考慮  

---

## 接下來該學什麼？

以下教學涵蓋與本指南示範技術密切相關的主題。每個資源皆提供完整可執行的程式碼範例與逐步說明，協助你精通更多 API 功能，並在專案中探索替代實作方式。

- [完整條碼產生器教學：在 Python 中建立 Planet 條碼](/barcode/english/python-java/general/complete-barcode-generator-tutorial-for-creating-a-planet-ba/)
- [如何在 Python 中從條碼產生器範例儲存 PNG](/barcode/english/python-java/general/how-to-save-png-from-a-barcode-generator-example-in-python/)
- [如何在 Python 中使用 Planet 格式建立帶文字的條碼](/barcode/english/python-java/general/how-to-create-barcode-with-text-using-the-planet-format-in-p/)