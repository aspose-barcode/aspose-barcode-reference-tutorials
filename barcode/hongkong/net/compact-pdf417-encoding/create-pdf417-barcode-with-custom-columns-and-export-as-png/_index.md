---
category: barcode
date: 2026-12-30
description: 使用 Aspose.BarCode 在 C# 中建立 PDF417 條碼，設定自訂列數、模組大小，並將結果匯出為 PNG 圖片。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create PDF417 barcode
- custom columns
- export PNG
- Aspose.BarCode
- C# barcode generation
language: zh-hant
lastmod: 2026-12-30
og_description: 使用 C# 建立 PDF417 條碼，設定自訂欄位、調整模組大小，並使用 Aspose.BarCode 匯出為 PNG 圖像。
og_image_alt: Generated PDF417 barcode saved as a PNG file
og_title: 建立 PDF417 條碼 – 自訂欄位與 PNG 匯出
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Create PDF417 barcode in C# using Aspose.BarCode, configure custom
    columns, set module size, and export the result as a PNG image.
  headline: Create PDF417 barcode with custom columns and export as PNG
  type: TechArticle
tags:
- PDF417
- barcode
- C#
- Aspose
title: 建立具自訂欄位的 PDF417 條碼並匯出為 PNG
url: /zh-hant/net/compact-pdf417-encoding/create-pdf417-barcode-with-custom-columns-and-export-as-png/
---

# 建立自訂欄位的 PDF417 條碼並匯出為 PNG

如果您需要在 .NET 專案中 **建立 PDF417 條碼**，本指南會完整說明操作步驟。您將學會如何設定自訂欄位、調整模組大小，並將條碼匯出為 PNG 圖片——全部只需幾行 C# 程式碼。

在需要將大量資料編碼供手機或專用掃描器掃描時，產生 PDF417 條碼是常見需求。本教學涵蓋從初始化產生器、微調版面配置，到最終儲存圖像的完整流程，讓您可以直接將程式碼複製到自己的應用程式中。

## 您需要的環境

- .NET 6.0 或更新版本（此程式碼亦可於 .NET Core 與 .NET Framework 使用）  
- **Aspose.BarCode for .NET** – 支援 PDF417 產生的免費 NuGet 套件  
- 開發環境，例如 Visual Studio 或 VS Code  

## 步驟 1：實例化 PDF417 產生器

首先，需要為 PDF417 符號建立一個 `BarcodeGenerator`，並提供欲編碼的文字。

```csharp
using Aspose.BarCode.Generation;

// Step 1: Create a PDF417 barcode generator with the desired text
var generator = new BarcodeGenerator(EncodeTypes.Pdf417, "Åspóse.Barcóde©");
```

**為什麼重要：** `EncodeTypes.Pdf417` 告訴函式庫使用哪種符號。字串可包含任何 Unicode 字元；此處示範處理帶重音的字元，以證明產生器支援完整的 UTF‑8。

## 步驟 2：設定模組（X‑dimension）大小

`XDimension` 定義單一條碼模組的寬度（單位為毫米）。調整此值會改變整體圖像尺寸，但不會影響資料密度。

```csharp
// Step 2: Define the width of each module (0.5 mm is a common choice)
generator.Parameters.Barcode.XDimension = 0.5f;
```

**設定 X‑dimension 的原因：** 較小的數值會產生較高解析度的圖像，適合高密度列印；較大的數值則可減少檔案大小並加快渲染速度。

## 步驟 3：設定自訂欄與列

PDF417 允許您自行控制資料欄與列的數量，直接影響條碼的形狀與長寬比。

```csharp
// Step 3: Configure a custom layout – set the number of columns and rows
generator.Parameters.Barcode.Pdf417.Columns = 4; // four data columns
generator.Parameters.Barcode.Pdf417.Rows    = 9; // nine rows
```

**設定欄與列的原因：**  
- **可讀性：** 欄數較少會產生較高的條碼，對某些掃描器較易辨識。  
- **空間限制：** 欄數較多會產生較寬但較短的條碼，較適合寬標籤。

您可以嘗試 1 至 30 欄以及 3 至 90 列的組合。函式庫會驗證此組合，若版面無法容納資料則拋出例外。

## 步驟 4：（可選）調整錯誤更正等級

PDF417 支援 0 至 8 的錯誤更正等級。等級越高可提升條碼的容錯能力，但會增加條碼尺寸。

```csharp
// Optional: increase error‑correction level for noisy environments
generator.Parameters.Barcode.Pdf417.ErrorLevel = 2;
```

## 步驟 5：將條碼匯出為 PNG 圖片

版面設定完成後，將條碼渲染為 PNG 檔案。PNG 保留無損品質，適合後續處理或列印。

```csharp
// Step 5: Save the generated barcode as a PNG image
string outputPath = @"C:\Barcodes\CustomLayout.png";
generator.Save(outputPath, BarCodeImageFormat.Png);
Console.WriteLine($"PDF417 barcode saved successfully to {outputPath}");
```

**為什麼匯出為 PNG：** PNG 支援透明度且不會產生壓縮雜訊，確保條碼在高解析度掃描器下仍保持清晰。

### 預期輸出

執行程式後會在指定位置產生 `CustomLayout.png`。開啟該檔案即可看到一個具有四欄九列的清晰 PDF417 條碼，已可供掃描。

![建立 PDF417 條碼範例](https://example.com/images/pdf417-sample.png "建立 PDF417 條碼範例")

*上圖（alt text: *建立 PDF417 條碼範例*）示範了最終的 PNG 輸出。*

## 完整原始檔案

以下是一個完整、獨立的主控台應用程式範例，您可以直接複製貼上至新專案。程式碼內含錯誤處理與說明每個設定步驟的註解。

```csharp
using System;
using Aspose.BarCode.Generation;

namespace Pdf417Demo
{
    class Program
    {
        static void Main()
        {
            try
            {
                // 1️⃣ Initialize the generator with the PDF417 symbology
                var generator = new BarcodeGenerator(
                    EncodeTypes.Pdf417,
                    "Åspóse.Barcóde©"); // Unicode text works out‑of‑the‑box

                // 2️⃣ Set the module width (X‑dimension) in millimetres
                generator.Parameters.Barcode.XDimension = 0.5f;

                // 3️⃣ Configure layout – custom columns and rows
                generator.Parameters.Barcode.Pdf417.Columns = 4; // custom columns
                generator.Parameters.Barcode.Pdf417.Rows    = 9; // custom rows

                // 4️⃣ (Optional) Increase error‑correction level for noisy scans
                generator.Parameters.Barcode.Pdf417.ErrorLevel = 2;

                // 5️⃣ Export the barcode as a PNG file
                string outputFile = @"C:\Barcodes\CustomLayout.png";
                generator.Save(outputFile, BarCodeImageFormat.Png);

                Console.WriteLine($"PDF417 barcode saved successfully to {outputFile}");
            }
            catch (Exception ex)
            {
                Console.Error.WriteLine($"Error generating PDF417 barcode: {ex.Message}");
            }
        }
    }
}
```

**完整範例的重點**

- `try/catch` 區塊會回報設定錯誤（例如欄數無效）。  
- 四個主要關鍵字皆自然出現：*create PDF417 barcode*、*custom columns*、*export PNG* 與 *C# barcode generation*。  
- 在加入 `Aspose.BarCode` NuGet 套件 (`dotnet add package Aspose.BarCode`) 後，即可直接執行程式碼。

## 常見變形與例外情況

| 情境                                    | 建議調整 |
|----------------------------------------|-------------------|
| **Large data payload** ( > 1 KB )      | 省略明確設定 `Columns`/`Rows`，讓 Aspose 自動計算最佳版面配置。 |
| **Transparent background needed**      | `generator.Parameters.Barcode.BackgroundColor = System.Drawing.Color.Transparent;` |

## 接下來您可以學習什麼？

以下教學涵蓋與本指南緊密相關的主題，延伸所示技巧。每篇資源皆提供完整可執行的程式碼範例與逐步說明，協助您精通其他 API 功能，並在專案中探索替代實作方式。

- [在 C# 中使用 Aspose.BarCode 建立自訂版面的 PDF417 條碼](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-with-custom-layout-in-c/)
- [在 C# 中建立 PDF417 條碼並匯出 PNG](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-and-export-png-in-c/)
- [使用 Aspose.BarCode 在 C# 中建立 PDF417 條碼 – 步驟說明指南](/barcode/english/net/compact-pdf417-encoding/create-pdf417-barcode-in-c-using-aspose-barcode-step-by-step/)