---
category: general
date: 2026-11-30
description: 學習如何在 C# 中建立微型 PDF417 條碼，並使用完整可執行範例產生條碼圖像。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create micro PDF417 barcode
- create barcode image C#
- Micro PDF417 C# example
- barcode generator C#
- barcode X‑dimension pixels
language: zh-hant
lastmod: 2026-11-30
og_description: 在 C# 中建立微型 PDF417 條碼，並使用本完整教學產生條碼圖像，教學包含完整原始碼與最佳實踐技巧。
og_image_alt: Screenshot of a generated micro PDF417 barcode saved as a PNG file
og_title: 使用 C# 建立微型 PDF417 條碼 – 逐步指南
schemas:
- author: GroupDocs
  dateModified: '2026-11-30'
  description: Learn how to create micro PDF417 barcode in C# and create barcode image
    C# with a complete, runnable example.
  headline: How to create micro PDF417 barcode in C# and generate a barcode image
  type: TechArticle
tags:
- barcode
- C#
- PDF417
title: 如何在 C# 中建立微型 PDF417 條碼並產生條碼圖像
url: /zh-hant/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-in-c-and-generate-a-barco/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何在 C# 中建立微型 PDF417 條碼並產生條碼圖像

如果您需要在 .NET 應用程式中**建立微型 PDF417 條碼**，本指南會精確說明如何操作，以及如何**建立 C# 條碼圖像**檔案，可用於報表、標籤或行動應用程式。您將看到完整、可直接執行的範例，了解每個設定為何重要，並學習如何依不同需求調整程式碼。

本教學涵蓋：

* 設定條碼產生器函式庫  
* 為 Micro PDF417 符號設定 X‑dimension 與欄位數量  
* 將結果儲存為 PNG 檔案  
* 處理 Unicode 字元與圖像縮放的技巧  

不需要外部文件說明——只要複製程式碼、執行，即可在磁碟上得到條碼圖像。

## 前置條件

在開始之前，請確保您具備：

* .NET 6.0 或更新版本（程式碼亦相容於 .NET Framework 4.7+）  
* 參考支援 Micro PDF417 的條碼產生函式庫，例如 **Aspose.BarCode for .NET** 或 **GroupDocs.Barcode**。本範例使用 Aspose 命名空間，但 API 呼叫在其他函式庫中亦相似。  
* 您熟悉的 IDE 或編輯器（Visual Studio、Rider 或 VS Code）

## 步驟 1：安裝條碼函式庫

將 NuGet 套件加入您的專案：

```bash
dotnet add package Aspose.BarCode
```

此套件提供 `BarcodeGenerator` 類別、`EncodeTypes` 列舉以及稍後會用到的 `BarCodeImageFormat` 列舉。

## 步驟 2：初始化產生器並選擇 Micro PDF417 格式

建立**Micro PDF417 條碼**是從 `BarcodeGenerator` 建構子開始。您需要傳入 `EncodeTypes.MicroPdf417` 列舉值以及要編碼的文字。

```csharp
using Aspose.BarCode.Generation;
using Aspose.BarCode;

class Program
{
    static void Main()
    {
        // Step 2: Initialize the generator with Micro PDF417 and the data string
        var generator = new BarcodeGenerator(EncodeTypes.MicroPdf417, "Åspóse.Barcóde©");
```

*為何重要*：`EncodeTypes.MicroPdf417` 告訴函式庫產生 PDF417 的緊湊版，適合小型標籤或行動螢幕。資料字串可包含 Unicode 字元，產生器會自動選擇適當的編碼模式。

## 步驟 3：設定 X‑dimension（模組寬度）像素值

X‑dimension 控制每個條碼模組的寬度。設定為 2 像素即可產生清晰、可掃描的圖像，同時保持整體尺寸小巧。

```csharp
        // Step 3: Define the module width (X‑dimension) in pixels
        generator.Parameters.Barcode.XDimension.Pixels = 2;
```

**提示**：若需在海報上列印較大的條碼，可將此值提升至 4 或 5 像素。將其降至低於 1 像素會使大多數掃描器無法辨識條碼。

## 步驟 4：選擇欄位數量

Micro PDF417 允許您指定符號的欄位數量。四欄在大多數使用情境下兼顧可讀性與緊湊性。

```csharp
        // Step 4: Set the number of columns (4 is a common default)
        generator.Parameters.Barcode.Pdf417.Columns = 4;
```

**邊緣情況**：編碼非常長的字串時，函式庫可能會自動增加欄位數。若需要固定版面，可同時設定 `Rows` 以覆寫此行為。

## 步驟 5：將條碼儲存為 PNG 圖像

最後，將條碼寫入檔案。PNG 能保留掃描所需的銳利邊緣。

```csharp
        // Step 5: Save the generated barcode as a PNG file
        string outputPath = Path.Combine(
            Environment.GetFolderPath(Environment.SpecialFolder.Desktop),
            "MicroPdf417.png");

        generator.Save(outputPath, BarCodeImageFormat.Png);
        Console.WriteLine($"Barcode saved to {outputPath}");
    }
}
```

執行程式後，您會在桌面上找到 `MicroPdf417.png`。開啟該檔案即可看到乾淨的 Micro PDF417 符號，且已編碼原始的 Unicode 文字。

## 完整、可執行範例

將所有片段組合起來，以下是可直接複製到新 Console 專案的完整原始檔案：

```csharp
using System;
using System.IO;
using Aspose.BarCode.Generation;
using Aspose.BarCode;

namespace BarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // Initialize generator with Micro PDF417 and sample data
            var generator = new BarcodeGenerator(EncodeTypes.MicroPdf417, "Åspóse.Barcóde©");

            // Configure visual properties
            generator.Parameters.Barcode.XDimension.Pixels = 2;   // module width
            generator.Parameters.Barcode.Pdf417.Columns = 4;    // column count

            // Determine output location (desktop for convenience)
            string outputPath = Path.Combine(
                Environment.GetFolderPath(Environment.SpecialFolder.Desktop),
                "MicroPdf417.png");

            // Save as PNG
            generator.Save(outputPath, BarCodeImageFormat.Png);

            Console.WriteLine($"Barcode saved to {outputPath}");
        }
    }
}
```

### 預期輸出

執行程式會在主控台印出確認訊息：

```
Barcode saved to C:\Users\<YourUser>\Desktop\MicroPdf417.png
```

開啟 PNG 後會顯示一個緊湊的 Micro PDF417 條碼，編碼字串為 `Åspóse.Barcóde©`。

## 常見問題與處理方式

| 問題 | 答案 |
|----------|--------|
| **我可以產生其他圖像格式嗎？** | 可以。將 `BarCodeImageFormat.Png` 替換為 `Jpeg`、`Bmp` 或 `Gif`，視下游需求而定。 |
| **如果條碼在高 DPI 螢幕上看起來太小怎麼辦？** | 增加 `XDimension.Pixels`，或設定 `generator.Parameters.Barcode.YDimension.Pixels` 以控制垂直縮放。 |
| **我需要手動設定錯誤更正嗎？** | Micro PDF417 內建錯誤更正；函式庫會根據資料長度自動選擇最佳等級。 |
| **如何在 PDF 報表中嵌入 PNG？** | 使用 PDF 函式庫（例如 iText7）將 `generator.GenerateBarCodeImage()` 回傳的圖像串流加入，而不是先儲存至磁碟。 |
| **Unicode 文字對所有掃描器都安全嗎？** | 大多數現代掃描器支援 PDF417 的 UTF‑8。若遇相容性問題，請在編碼前將特殊字元替換為 ASCII 等價字元。 |

## 專業提示：重複使用產生器進行批次處理

如果需要產生大量條碼（例如產品目錄），可僅實例化一次 `BarcodeGenerator`，然後為每個項目修改 `generator.CodeText`，並重複呼叫 `Save`。這樣可避免重建物件的開銷，提升批次作業效能。

```csharp
var generator = new BarcodeGenerator(EncodeTypes.MicroPdf417, string.Empty);
generator.Parameters.Barcode.XDimension.Pixels = 2;
generator.Parameters.Barcode.Pdf417.Columns = 4;

foreach (var product in productList)
{
    generator.CodeText = product.Sku;          // set new data
    string fileName = $"{product.Sku}.png";
    generator.Save(Path.Combine(outputFolder, fileName), BarCodeImageFormat.Png);
}
```

## 結論

您現在已掌握如何在 C# 中**建立微型 PDF417 條碼**以及**建立 C# 條碼圖像**檔案，這些檔案可直接用於列印、嵌入或數位發佈。範例示範了初始化產生器、設定 X‑dimension 與欄位數量、以及儲存 PNG 圖像的關鍵步驟，同時也說明了常見變化（如不同圖像格式、縮放與批次處理）。

### 接下來可以探索的內容

* **使用行動 SDK（例如 ZXing.Net）掃描條碼**，驗證可讀性。  
* **使用相同的 `BarcodeGenerator` 類別產生其他 2‑D 符號**，如 QR Code 或 Data Matrix。  
* **自訂顏色**：設定 `generator.Parameters.Barcode.ForeColor` 與 `BackColor`。  
* **結合 ASP.NET Core**，透過 API 端點即時提供條碼圖像。

歡迎自行嘗試不同設定、替換範例文字，並將程式碼整合到自己的專案中。祝開發愉快！

## 接下來該學什麼？

以下教學與本指南示範的技術緊密相關，能幫助您進一步掌握 API 功能並探索其他實作方式：

- [How to create micro PDF417 barcode and convert it to PNG in C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-and-convert-it-to-png-in/)
- [Create barcode PNG in C# – full guide to GS1 Micro PDF417](/barcode/english/net/gs1-barcode-encoding/create-barcode-png-in-c-full-guide-to-gs1-micro-pdf417/)
- [How to create micro PDF417 barcode in C# – step‑by‑step guide](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-in-c-step-by-step-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}