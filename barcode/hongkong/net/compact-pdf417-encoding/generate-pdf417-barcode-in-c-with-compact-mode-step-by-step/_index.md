---
category: barcode
date: 2026-12-30
description: 快速在 C# 產生 PDF417 條碼。了解如何啟用緊湊模式、設定列數，並將結果儲存為 PNG 圖像。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- generate PDF417 barcode in C#
- PDF417 column count
- compact mode PDF417
- Aspose.BarCode C#
- barcode image format PNG
language: zh-hant
lastmod: 2026-12-30
og_description: 使用 C# 及 Aspose.BarCode 產生 PDF417 條碼。本指南說明如何啟用緊湊模式、設定欄位數，並產生 PNG 圖像。
og_image_alt: Compact PDF417 barcode rendered as a PNG image
og_title: 在 C# 中生成 PDF417 條碼 – 緊湊模式教學
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Generate PDF417 barcode in C# quickly. Learn how to enable compact
    mode, set column count, and save the result as a PNG image.
  headline: Generate PDF417 barcode in C# with compact mode – step‑by‑step guide
  type: TechArticle
- description: Generate PDF417 barcode in C# quickly. Learn how to enable compact
    mode, set column count, and save the result as a PNG image.
  name: Generate PDF417 barcode in C# with compact mode – step‑by‑step guide
  steps:
  - name: '**Unicode characters not rendering** – Ensure the source string is encoded
      as UTF‑8. The `BarcodeGenerator` constructor handles this automatically, but
      if you read the text from a file, open it with `Encoding.UTF8`.'
    text: '**Unicode characters not rendering** – Ensure the source string is encoded
      as UTF‑8. The `BarcodeGenerator` constructor handles this automatically, but
      if you read the text from a file, open it with `Encoding.UTF8`.'
  - name: '**X‑dimension too small** – Values below `1` pixel can produce blurry output
      on high‑resolution printers. Stick to `1` px or higher.'
    text: '**X‑dimension too small** – Values below `1` pixel can produce blurry output
      on high‑resolution printers. Stick to `1` px or higher.'
  - name: '**Scanner incompatibility with compact mode** – Test with the actual hardware.
      If a scanner fails, set `Truncate = false` as a fallback.'
    text: '**Scanner incompatibility with compact mode** – Test with the actual hardware.
      If a scanner fails, set `Truncate = false` as a fallback.'
  - name: '**File‑path issues** – Use an absolute path or `Path.Combine(Environment.CurrentDirectory,
      "output.png")` to avoid permission errors.'
    text: '**File‑path issues** – Use an absolute path or `Path.Combine(Environment.CurrentDirectory,
      "output.png")` to avoid permission errors.'
  type: HowTo
tags:
- PDF417
- C#
- barcode
- image generation
title: 在 C# 中使用緊湊模式生成 PDF417 條碼 – 逐步指南
url: /zh-hant/net/compact-pdf417-encoding/generate-pdf417-barcode-in-c-with-compact-mode-step-by-step/
---

# 產生 PDF417 條碼（C#）的緊湊模式 – 步驟教學

如果你需要 **在 C# 中產生 PDF417 條碼**，本教學將帶你完成一個完整、可直接執行的解決方案。你將會看到 Aspose.BarCode 函式庫如何建立緊湊的 PDF417 符號、調整模組大小，並將結果儲存為 PNG 檔案。

產生 PDF417 條碼在需要為票證、登機證或庫存標籤編碼大量資料時相當常見。完成本教學後，你將擁有一個獨立的主控台程式，只需幾行程式碼即可產生緊湊的 PDF417 條碼影像。

## 本教學涵蓋內容

* 安裝 **Aspose.BarCode** NuGet 套件。  
* 設定 X‑dimension（模組大小）與欄位數。  
* 透過截斷符號啟用緊湊模式。  
* 將條碼儲存為 PNG 影像並驗證輸出。  

**先決條件**：.NET 6+ SDK、支援 C# 的 IDE（Visual Studio、VS Code、Rider），以及可連網下載 NuGet 套件的環境。無需事先具備條碼相關經驗。

## 步驟 1：安裝 Aspose.BarCode 函式庫

在專案資料夾的終端機中執行：

```bash
dotnet add package Aspose.BarCode
```

`Aspose.BarCode` 套件提供 `BarcodeGenerator`、`EncodeTypes` 以及範例中使用的 `BarCodeImageFormat` 列舉。

## 步驟 2：建立主控台應用程式骨架

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

namespace Pdf417Demo
{
    class Program
    {
        static void Main(string[] args)
        {
            GeneratePdf417();
        }

        /// <summary>
        /// Generates a compact PDF417 barcode and saves it as a PNG file.
        /// </summary>
        private static void GeneratePdf417()
        {
            // -----------------------------------------------------------------
            // Step 3: Initialise the generator with PDF417 and the payload text
            // -----------------------------------------------------------------
            var generator = new BarcodeGenerator(EncodeTypes.Pdf417, "Åspóse.Barcóde©");

            // -----------------------------------------------------------------
            // Step 4: Set the module size (X‑dimension) in pixels
            // -----------------------------------------------------------------
            generator.Parameters.Barcode.XDimension.Pixels = 2;   // 2 px per module

            // -----------------------------------------------------------------
            // Step 5: Define the column count for the PDF417 symbol
            // -----------------------------------------------------------------
            generator.Parameters.Barcode.Pdf417.Columns = 3;      // fewer columns → narrower barcode

            // -----------------------------------------------------------------
            // Step 6: Activate compact mode by truncating empty rows
            // -----------------------------------------------------------------
            generator.Parameters.Barcode.Pdf417.Truncate = true;

            // -----------------------------------------------------------------
            // Step 7: Save the generated barcode as a PNG image
            // -----------------------------------------------------------------
            string outputPath = "CompactPdf417.png";
            generator.Save(outputPath, BarCodeImageFormat.Png);

            Console.WriteLine($"PDF417 barcode saved to {outputPath}");
        }
    }
}
```

### 為何每一行都很重要

* **初始化產生器** – `EncodeTypes.Pdf417` 會選擇 PDF417 符號。範例文字示範 Unicode 支援；PDF417 能編碼任何 8 位元字元集。  
* **X‑dimension** – 控制每個模組（最小的黑或白方塊）的實體大小。`2` 像素的值可產生在大多數螢幕上清晰的影像。  
* **Columns** – 調整條碼的寬度。欄位較少會使符號變窄，但會增加列數。  
* **緊湊模式** – 設定 `Truncate = true` 會移除不必要的填充列，產生更緊密的符號。  
* **Save** – `Save` 方法將影像寫入磁碟。`BarCodeImageFormat.Png` 提供無損壓縮，適合後續處理或列印。

## 可能有用的其他 PDF417 設定

| 設定 | 說明 | 常見值 |
|---------|-------------|---------------|
| `generator.Parameters.Barcode.Pdf417.Rows` | 最大列數；`0` 讓函式庫自動計算。 | `0` |
| `generator.Parameters.Barcode.Pdf417.ErrorLevel` | 錯誤更正等級（0‑8）。等級越高冗餘度越高。 | `2` |
| `generator.Parameters.Barcode.Pdf417.SecurityLevel` | 錯誤更正碼字數量。 | `2` |
| `generator.Parameters.Barcode.Pdf417.Margin` | 條碼四周的白色邊距（像素）。 | `10` |

可依據特定掃描器需求或視覺限制，試驗調整這些數值。

## 緊湊模式的運作原理 – 深入探討

緊湊模式透過 **截斷** 符號最後一列資料之後的空白列來實現。函式庫會計算儲存你的資料所需的最少列數，並捨棄任何空的填充列。這會降低整體高度，對於螢幕空間受限的行動票務特別有用。

> **專業小技巧：** 啟用 `Truncate` 後，務必使用目標掃描器測試條碼。某些舊版掃描器預期完整尺寸的符號，可能會拒絕截斷版。現代掃描器則能順利處理緊湊 PDF417。

## 動態計算欄位數

若需條碼符合特定寬度，可根據期望的模組大小計算欄位數：

```csharp
int targetWidthInPixels = 300; // Approx. 2 inches at 150 dpi
int moduleSize = 2;            // Must match XDimension.Pixels
int columns = targetWidthInPixels / moduleSize;
generator.Parameters.Barcode.Pdf417.Columns = Math.Max(1, columns);
```

在執行時調整欄位數，讓你能產生適應不同標籤尺寸或 UI 元件的條碼。

## 預期輸出

執行程式後會在專案資料夾產生名為 **CompactPdf417.png** 的檔案。影像大致如下圖所示：

![以 PNG 圖像呈現的緊湊 PDF417 條碼](https://example.com/placeholder.png){: .center-image alt="以 PNG 圖像呈現的緊湊 PDF417 條碼"}

條碼內含 Unicode 字串 `"Åspóse.Barcóde©"`，且以緊湊模式呈現，因此比標準 PDF417 符號佔用更少的列。

## 常見問題與避免方式

1. **Unicode 字元未正確顯示** – 確認來源字串以 UTF‑8 編碼。`BarcodeGenerator` 建構子會自動處理，但若從檔案讀取文字，請以 `Encoding.UTF8` 開啟。  
2. **X‑dimension 設定過小** – 小於 `1` 像素的值在高解析度印表機上會產生模糊輸出。建議使用 `1` 像素或以上。  
3. **掃描器不相容緊湊模式** – 必須以實機測試。若掃描器失敗，可將 `Truncate = false` 作為備援。  
4. **檔案路徑問題** – 使用絕對路徑或 `Path.Combine(Environment.CurrentDirectory, "output.png")` 以避免權限錯誤。

## 完整程式碼回顧



## 接下來該學什麼？

以下教學與本指南的技巧密切相關，能幫助你進一步掌握 API 功能，並探索在專案中實作的其他方式。

- [Generate PDF417 Barcodes with Aspose.BarCode for .NET – Compact PDF417 Encoding](/barcode/english/net/compact-pdf417-encoding/)
- [Generate PDF417 barcode as PNG in C# – step‑by‑step guide](/barcode/english/net/compact-pdf417-encoding/generate-pdf417-barcode-as-png-in-c-step-by-step-guide/)
- [How to generate micro pdf417 barcode in C# – step‑by‑step guide](/barcode/english/net/compact-pdf417-encoding/how-to-generate-micro-pdf417-barcode-in-c-step-by-step-guide/)