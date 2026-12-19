---
category: general
date: 2026-12-19
description: 學習如何使用 C# 條碼產生器設定條碼高度，並產生 Planet 條碼圖像。完整的逐步指南，附上完整程式碼。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- barcode generator C#
- generate planet barcode
- how to set barcode height
- C# barcode library
- Aspose.BarCode C#
language: zh-hant
lastmod: 2026-12-19
og_description: Barcode generator C# 讓您生成 Planet 條碼圖像並控制條碼高度。請遵循本指南設定精確的高度並儲存 PNG
  檔案。
og_image_alt: Sample output of barcode generator C# creating a Planet barcode with
  custom height
og_title: 條碼產生器 C# – 建立 Planet 與 RM4SCC 條碼
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: Learn how to set barcode height with a barcode generator C# and generate
    Planet barcode images. Complete step‑by‑step guide with full code.
  headline: How to use a barcode generator C# for Planet and RM4SCC barcodes
  type: TechArticle
- description: Learn how to set barcode height with a barcode generator C# and generate
    Planet barcode images. Complete step‑by‑step guide with full code.
  name: How to use a barcode generator C# for Planet and RM4SCC barcodes
  steps:
  - name: Expected output
    text: '| File name | Description | |-----------|-------------| | `PlanetAutoHeight.png`
      | Planet barcode with automatically calculated height. | | `RM4SCCAutoHeight.png`
      | RM4SCC barcode with automatic height. | | `PlanetHeight100.png` | Planet barcode
      forced to 100 px bar height. | | `RM4SCCHeight100.png`'
  - name: Changing DPI for high‑resolution printing
    text: 'If your final output is a print‑ready PDF, increase the image resolution
      before saving:'
  - name: Using other image formats
    text: The `BarCodeImageFormat` enum supports `Jpeg`, `Bmp`, `Gif`, and `Tiff`.
      Choose the format that matches your downstream workflow.
  - name: Handling invalid input
    text: The generator throws `ArgumentException` when the data string does not meet
      the symbology’s requirements. Wrap calls in `try / catch` to provide graceful
      error messages.
  type: HowTo
tags:
- barcode
- C#
- Aspose
title: 如何在 C# 中使用條碼產生器產生 Planet 與 RM4SCC 條碼
url: /zh-hant/python-java/general/how-to-use-a-barcode-generator-c-for-planet-and-rm4scc-barco/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何在 C# 中使用條碼產生器產生 Planet 與 RM4SCC 條碼

如果你需要一個 **barcode generator C#**，能產生 Planet 條碼影像並精確控制條紋高度，本教學將一步步示範。你將看到自動尺寸與固定高度兩種做法，以及每種設定背後的原理。

條碼產生器 C# 在郵件應用、庫存系統以及任何需要在文件中嵌入機器可讀資料的情境都相當實用。完成本指南後，你將能：

* 程式化產生 Planet 與 RM4SCC 條碼。  
* 在自動計算高度與自訂 100 px 高度之間切換。  
* 將結果儲存為 PNG 檔，直接用於列印或網頁。

不需要額外文件——以下程式碼片段已包含所有必需資訊。

## 前置條件

* .NET 6.0 或更新版本（此範例亦支援 .NET Framework 4.7+）。  
* Visual Studio 2022 或任何你慣用的 C# IDE。  
* **Aspose.BarCode for .NET** NuGet 套件（最廣泛使用的 barcode generator C# 函式庫）。  

```bash
dotnet add package Aspose.BarCode
```

> **小技巧：** 使用最新的穩定版 Aspose.BarCode，可取得錯誤修正與最新條碼符號支援。

## 步驟 1：建立專案並匯入命名空間

建立一個新的主控台應用程式，並加入必要的 `using` 指令。此步驟會為 **barcode generator C#** 建立執行環境。

```csharp
using System;
using Aspose.BarCode.Generation;
using Aspose.BarCode;
using Aspose.BarCode.Image;

namespace BarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // Define a folder where PNG files will be saved.
            string outputFolder = @"C:\Barcodes";
            // Ensure the folder exists.
            System.IO.Directory.CreateDirectory(outputFolder);
```

`Aspose.BarCode.Generation` 命名空間內的 `BarcodeGenerator` 類別，就是 **barcode generator C#** API 的核心。

## 步驟 2：以自動高度產生 Planet 條碼

當未指定高度時，函式庫會根據 X‑dimension 計算最佳尺寸。這是產生 **generate planet barcode** 影像的最快方式。

```csharp
            // Step 2‑a: Create a Planet barcode generator.
            BarcodeGenerator planetAuto = new BarcodeGenerator(EncodeTypes.Planet, "123456");
            // Set the narrow bar width (X‑dimension) to 4 px.
            planetAuto.Parameters.Barcode.XDimension.Pixels = 4;
            // Save as PNG; height is automatically determined.
            planetAuto.Save($"{outputFolder}\\PlanetAutoHeight.png", BarCodeImageFormat.Png);
```

**為什麼會這樣運作：** `BarHeight` 屬性保留預設值（`-1`），表示引擎會自行計算最適合所選符號與 X‑dimension 的高度。

## 步驟 3：以自動高度產生 RM4SCC 條碼

RM4SCC 為芬蘭郵件條碼。自動高度的做法同樣適用。

```csharp
            // Step 3‑a: Create an RM4SCC barcode generator.
            BarcodeGenerator rm4sccAuto = new BarcodeGenerator(EncodeTypes.RM4SCC, "123456");
            rm4sccAuto.Parameters.Barcode.XDimension.Pixels = 4;
            rm4sccAuto.Save($"{outputFolder}\\RM4SCCAutoHeight.png", BarCodeImageFormat.Png);
```

現在你會得到兩個 PNG 檔，函式庫已為每種符號選擇最佳的條紋高度。

## 步驟 4：設定條碼高度 – Planet 固定 100 px

若需要精確的視覺排版，就必須回答 **how to set barcode height**。`BarHeight.Pixels` 屬性允許你鎖定高度。

```csharp
            // Step 4‑a: Planet barcode with a fixed height of 100 px.
            BarcodeGenerator planetFixed = new BarcodeGenerator(EncodeTypes.Planet, "123456");
            planetFixed.Parameters.Barcode.XDimension.Pixels = 4;
            planetFixed.Parameters.Barcode.BarHeight.Pixels = 100; // <-- fixed height
            planetFixed.Save($"{outputFolder}\\PlanetHeight100.png", BarCodeImageFormat.Png);
```

設定 `BarHeight.Pixels` 會覆寫自動計算，保證條紋高度恆為 100 px，無論 X‑dimension 為何。

## 步驟 5：設定條碼高度 – RM4SCC 固定 100 px

相同的屬性同樣適用於 RM4SCC，證明 **how to set barcode height** 在不同符號間保持一致。

```csharp
            // Step 5‑a: RM4SCC barcode with a fixed height of 100 px.
            BarcodeGenerator rm4sccFixed = new BarcodeGenerator(EncodeTypes.RM4SCC, "123456");
            rm4sccFixed.Parameters.Barcode.XDimension.Pixels = 4;
            rm4sccFixed.Parameters.Barcode.BarHeight.Pixels = 100; // <-- fixed height
            rm4sccFixed.Save($"{outputFolder}\\RM4SCCHeight100.png", BarCodeImageFormat.Png);
        }
    }
}
```

### 預期輸出

| 檔案名稱 | 說明 |
|-----------|------|
| `PlanetAutoHeight.png` | Planet 條碼，使用自動計算的高度。 |
| `RM4SCCAutoHeight.png` | RM4SCC 條碼，使用自動高度。 |
| `PlanetHeight100.png` | Planet 條碼，條紋高度固定為 100 px。 |
| `RM4SCCHeight100.png` | RM4SCC 條碼，條紋高度固定為 100 px。 |

在圖像檢視器中開啟任一 PNG 檔，你會看到固定高度的圖檔條紋較高，而自動版本則保持預設比例。

## 步驟 6：常見變化與例外情況

### 調整 DPI 以符合高解析度列印
若最終輸出為可列印的 PDF，請在儲存前提升影像解析度：

```csharp
planetFixed.Parameters.ImageResolution = 300; // DPI
planetFixed.Save($"{outputFolder}\\PlanetHeight100_300dpi.png", BarCodeImageFormat.Png);
```

### 使用其他影像格式
`BarCodeImageFormat` 列舉支援 `Jpeg`、`Bmp`、`Gif` 與 `Tiff`。依你的後續工作流程選擇合適格式。

### 處理無效輸入
當資料字串不符合符號規範時，產生器會拋出 `ArgumentException`。請使用 `try / catch` 包裝呼叫，以提供友善的錯誤訊息。

```csharp
try
{
    // generation code here
}
catch (ArgumentException ex)
{
    Console.WriteLine($"Invalid barcode data: {ex.Message}");
}
```

## 步驟 7：打造穩健 barcode generator C# 的實作技巧

* **一致的 X‑dimension：** 在同一文件內的所有條碼保持相同的 `XDimension.Pixels` 值，可避免視覺抖動。  
* **顏色客製化：** 若需要非黑色條紋，可使用 `ForegroundColor` 與 `BackgroundColor`。  
* **批次產生：** 迭代資料字串集合，批次產生 PNG 檔——非常適合郵寄標籤。

```csharp
string[] values = { "123456", "654321", "112233" };
foreach (var val in values)
{
    var gen = new BarcodeGenerator(EncodeTypes.Planet, val);
    gen.Parameters.Barcode.XDimension.Pixels = 4;
    gen.Parameters.Barcode.BarHeight.Pixels = 100;
    gen.Save($"{outputFolder}\\Planet_{val}.png", BarCodeImageFormat.Png);
}
```

## 結論

現在你已掌握完整的 **barcode generator C#** 範例，示範了如何 **generate planet barcode** 以及 **how to set barcode height** 以達到精確排版。只要調整 `BarHeight.Pixels`，即可在自動尺寸與固定 100 px 高度之間自由切換，支援所有支援的符號。

接下來，可探索 Aspose.BarCode 的其他功能，例如：

* 在條碼下方加入可讀文字。  
* 直接匯出為 PDF，以製作可列印的運送標籤。  
* 使用 `EncodeTypes` 列舉產生 QR Code、Code‑128、DataMatrix 等其他條碼。

嘗試不同的 X‑dimension、顏色與輸出格式，將 **barcode generator C#** 完全客製化以符合專案需求。祝開發順利！

## 接下來該學什麼？

以下教學與本指南緊密相關，能進一步深化你所學的技巧。每篇資源皆提供完整可執行的程式碼範例與逐步說明，協助你掌握更多 API 功能，並在自己的專案中探索替代實作方式。

- [How to set width and generate a Planet barcode in C#](/barcode/english/python-java/general/how-to-set-width-and-generate-a-planet-barcode-in-c/)
- [Barcode generator example in C# – set width and height](/barcode/english/python-java/general/barcode-generator-example-in-c-set-width-and-height/)
- [How to save barcode images with Barcode Generator C# – step‑by‑step guide](/barcode/english/python-java/general/how-to-save-barcode-images-with-barcode-generator-c-step-by/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}