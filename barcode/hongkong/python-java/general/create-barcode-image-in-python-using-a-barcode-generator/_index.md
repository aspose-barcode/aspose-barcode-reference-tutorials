---
category: general
date: 2026-12-30
description: 快速在 Python 中建立條碼圖像。了解如何使用 Python 條碼產生器產生條碼並將其儲存為 PNG。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create barcode image
- how to generate barcode
- python barcode generator
- Databar Expanded Stacked Python
- barcode layout rows columns
language: zh-hant
lastmod: 2026-12-30
og_description: 使用本完整教學於 Python 中建立條碼圖像。學習如何產生條碼、設定列與欄，並儲存為 PNG。
og_image_alt: Generated Databar Expanded Stacked barcode saved as a PNG image
og_title: 在 Python 中建立條碼圖像 – 逐步指南
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Create barcode image in Python quickly. Learn how to generate barcode
    with a Python barcode generator and save it as PNG.
  headline: Create barcode image in Python using a barcode generator
  type: TechArticle
tags:
- barcode
- python
- image generation
title: 使用條碼產生器於 Python 建立條碼圖像
url: /zh-hant/python-java/general/create-barcode-image-in-python-using-a-barcode-generator/
---

# 使用條碼產生器在 Python 中建立條碼圖像

如果你需要在 Python 中 **建立條碼圖像**，本指南會向你展示完整步驟。你將會看到如何使用 Python 條碼產生器 **產生條碼**、設定版面配置，並將結果寫入 PNG 檔案。

在建立庫存系統、票務平台或任何需要機器可讀識別碼的應用程式時，產生條碼是很常見的需求。在本教學中，你將學會：

* 安裝所需的函式庫。
* 為 Databar Expanded Stacked 符號初始化條碼產生器。
* 設定 3 列 × 5 行的自訂版面配置。
* 將最終的 **條碼圖像** 儲存為 PNG 檔案。

不需要事先了解此函式庫——只要有可運作的 Python 3 環境即可。

## 安裝與匯入所需函式庫

在撰寫任何程式碼之前，先加入提供 `BarcodeGenerator` 的函式庫。最受歡迎的選擇是 **Aspose.BarCode for Python via .NET**（以下範例使用 `aspose.barcode` 套件）。使用 `pip` 安裝：

```bash
pip install aspose-barcode
```

現在匯入你需要的符號：

```python
# Import the core classes from the Aspose.BarCode package
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat
```

*為什麼這個匯入很重要*：`BarcodeGenerator` 會建立條碼物件，`EncodeTypes` 用於選擇符號類型，而 `BarCodeImageFormat` 告訴函式庫要寫入哪種影像格式。

## 使用 Python 條碼產生器建立條碼圖像

第一個功能步驟是以所需的符號類型與欲編碼的文字實例化產生器。在此範例中，我們使用 **Databar Expanded Stacked** 類型，適合處理長數字字串。

```python
# Step 1: Create a barcode generator for the Databar Expanded Stacked symbology
barcode_generator = BarcodeGenerator(
    EncodeTypes.DatabarExpandedStacked,
    "Databar Expanded Stacked long"
)
```

`EncodeTypes.DatabarExpandedStacked` 常數告訴引擎產生堆疊式條碼，其可容納的資料量比一般線性條碼更多。第二個參數是將被編碼的人類可讀文字。

## 調整條碼版面的列與欄

堆疊式條碼可以以格子方式排列。控制列與欄可讓你將圖像放入標籤或 UI 元件的特定空間。

```python
# Step 2: Configure the barcode layout – 3 rows and 5 columns
barcode_generator.parameters.barcode.data_bar.rows = 3
barcode_generator.parameters.barcode.data_bar.columns = 5
```

設定 `rows = 3` 與 `columns = 5` 會建立 3 × 5 的子條碼矩陣。若需要其他形狀，只要變更這兩個屬性即可。函式庫會驗證組合，若版面不支援，會拋出具說明性的例外。

## 將條碼儲存為 PNG 圖像

最後，將產生的圖像寫入磁碟。PNG 為無損且廣受支援的格式，非常適合後續處理（例如嵌入 PDF 或透過 HTTP 傳送）。

```python
# Step 3: Save the generated barcode as a PNG image
output_path = "YOUR_DIRECTORY/DatabarExpandedRows3Cols5.png"
barcode_generator.save(output_path, BarCodeImageFormat.PNG)
print(f"Barcode image saved to {output_path}")
```

腳本執行完畢後，你會在指定的資料夾中看到名為 `DatabarExpandedRows3Cols5.png` 的檔案。開啟該檔案即可看到清晰、高對比度的條碼，已可供掃描使用。

### 預期輸出

執行完整腳本會在主控台輸出類似以下的訊息：

```
Barcode image saved to YOUR_DIRECTORY/DatabarExpandedRows3Cols5.png
```

而 PNG 檔案則如下所示（概念示意圖）：

```
+---------------------------------------------------+
| █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ |
| █           Databar Expanded Stacked long       █ |
+---------------------------------------------------+
```

實際的像素尺寸取決於函式庫的預設 DPI（通常為 300 dpi）。若需要較小的檔案，可透過 `barcode_generator.save(..., resolution=200)` 調整 DPI。

## 使用其他符號類型產生條碼

相同的模式適用於 Aspose.BarCode 支援的任何符號類型。將 `EncodeTypes.DatabarExpandedStacked` 替換為其他常數，例如 `EncodeTypes.QR`（用於 QR Code）或 `EncodeTypes.Code128`（用於傳統線性條碼）。

```python
# Example: generate a QR code instead
qr_generator = BarcodeGenerator(EncodeTypes.QR, "https://example.com")
qr_generator.save("qr_example.png", BarCodeImageFormat.PNG)
```

**提示**：切換符號類型時，版面屬性（`rows`、`columns`）可能不適用。請務必參考 API 文件以了解所選類型的需求。

## 常見問題與除錯

| 症狀 | 可能原因 | 解決方法 |
|--------|--------------|-----|
| `AttributeError: 'BarcodeGenerator' object has no attribute 'parameters'` | 使用過時的 `aspose-barcode` 版本。 | 使用 `pip install --upgrade aspose-barcode` 進行升級。 |
| 儲存的圖像是空白或全白 | 文字字串超出所選符號的容量。 | 縮短資料或選擇容量更高的符號（例如 `DatabarExpandedStacked`）。 |
| PNG 檔案太大 | 預設 DPI 為 300。 | 在 `save()` 時傳入較低的 `resolution` 參數（例如 `resolution=150`）。 |
| 掃描器無法讀取條碼 | 對比度對掃描設備而言太低。 | 確保背景為白色、前景為黑色；避免使用抗鋸齒設定。 |

提前解決這些問題，可在將條碼產生整合至更大工作流程時節省時間。

## 後續步驟與相關主題

既然你已能以程式方式 **建立條碼圖像**，接下來可能想要：

* **將 PNG 嵌入 PDF 報告** – 參考我們的「How to add images to PDF with Python」教學。
* **在 Flask API 中即時產生條碼** – 學習如何將 PNG 作為 HTTP 回應返回。
* **批次處理 CSV 商品代碼清單** – 迭代每一列，對每筆資料呼叫相同的產生器。

所有這些延伸功能皆使用你剛學到的核心模式：實例化產生器、設定參數，然後儲存結果。

--- 

*你現在已了解如何使用專用條碼產生器在 Python 中 **產生條碼** 圖像。可嘗試不同的列/欄設定、測試其他符號類型，並將程式碼整合到自己的應用程式中。*

## 接下來該學什麼？

以下教學涵蓋與本指南密切相關的主題，並以此為基礎延伸技術。每個資源皆提供完整可執行的程式碼範例與逐步說明，協助你精通更多 API 功能，並在自己的專案中探索其他實作方式。

- [如何在 Python 中從條碼產生器範例儲存 PNG](/barcode/english/python-java/general/how-to-save-png-from-a-barcode-generator-example-in-python/)
- [使用 Python 產生 QR 條碼並儲存圖像](/barcode/english/python/general/generate-qr-barcode-and-save-image-with-python/)
- [如何使用 Python 產生條碼，設定欄與列](/barcode/english/python-java/general/how-to-generate-barcode-with-python-set-columns-and-rows/)