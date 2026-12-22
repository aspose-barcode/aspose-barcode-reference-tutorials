---
category: barcode
date: 2026-12-22
description: 在 C# 中產生 PDF417 條碼，並學習如何以自訂版面建立 PNG 圖像——條碼生成快速指南。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- generate PDF417 barcode
- how to create pdf417
- create barcode png
- PDF417 C# example
- Aspose.BarCode tutorial
language: zh-hant
lastmod: 2026-12-22
og_description: 生成 PDF417 條碼於 C#，並學習如何以自訂版面建立 PNG 圖像。遵循完整範例即可取得可直接使用的條碼檔案。
og_image_alt: Generated PDF417 barcode saved as a PNG file
og_title: 在 C# 中產生 PDF417 條碼並建立條碼 PNG – 步驟指南
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Generate PDF417 barcode in C# and learn how to create a PNG image with
    custom layout—quick guide for barcode generation.
  headline: Generate PDF417 barcode and create barcode PNG in C#
  type: TechArticle
tags:
- PDF417
- barcode
- C#
title: 在 C# 中產生 PDF417 條碼並建立條碼 PNG
url: /zh-hant/net/compact-pdf417-encoding/generate-pdf417-barcode-and-create-barcode-png-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 產生 PDF417 條碼並在 C# 中建立條碼 PNG

如果你需要為登機證、票券或庫存標籤 **產生 PDF417 條碼**，本指南會一步一步示範如何在 C# 中完成。前幾行會展示一個完整且可執行的範例，建立 PDF417 條碼並將其儲存為 PNG 圖片。你還會學習 **如何以自訂版面** 建立 PDF417，使條碼符合你所需的精確尺寸。

本教學涵蓋你所需的全部內容：

* 所需的 NuGet 套件與命名空間。  
* 一步一步的程式碼，初始化產生器、設定欄位、列數與錯誤更正，並寫入 PNG 檔案。  
* 處理大型資料字串、調整影像解析度，以及將條碼嵌入 PDF 文件的技巧。

不需要任何條碼函式庫的先前經驗——只要具備基本的 .NET 開發環境即可。

## 前置條件

* .NET 6.0 SDK 或更新版本（此程式碼亦相容於 .NET Core 3.1+）。  
* Visual Studio 2022、VS Code，或任何相容 C# 的 IDE。  
* **Aspose.BarCode for .NET** NuGet 套件（或任何提供 `BarcodeGenerator` 且支援 `EncodeTypes.Pdf417` 的函式庫）。使用以下方式安裝：

```bash
dotnet add package Aspose.BarCode
```

## 步驟 1：初始化 PDF417 條碼產生器

第一行會建立 `BarcodeGenerator` 實例，告訴函式庫使用 PDF417 符號，並提供要編碼的資料。

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

// ...

// Step 1: Initialize a PDF417 barcode generator with the desired data
BarcodeGenerator generator = new BarcodeGenerator(
    EncodeTypes.Pdf417,
    "https://example.com/flight/AB1234");
```

**為什麼這很重要** – `EncodeTypes.Pdf417` 會選擇 2‑D PDF417 標準，最多可儲存 1 800 個字元。建構子同時會驗證資料長度，若字串過長會提前拋出例外。

## 步驟 2：設定自訂版面（欄位、列數與錯誤更正）

PDF417 允許你控制欄位與列數，這直接影響條碼的寬度與高度。調整這些數值可協助你將條碼符合預先定義的標籤尺寸。

```csharp
// Step 2: Configure a custom layout by setting columns, rows, and error correction
generator.Parameters.Barcode.Pdf417.Columns = 4;          // Number of data columns
generator.Parameters.Barcode.Pdf417.Rows = 9;             // Number of rows (height)
generator.Parameters.Barcode.Pdf417.ErrorLevel = 5;      // Range 0‑8, higher = more redundancy
```

**為什麼你可能需要變更這些設定**  

* **Columns** 影響水平尺寸；欄位較少會使條碼變窄。  
* **Rows** 影響垂直尺寸；列數較多會提升高度，但在低解析度掃描器上可提升可讀性。  
* **ErrorLevel** 會加入冗餘資料，適用於條碼可能受損或印在低品質媒介的情況。

## 步驟 3：將條碼儲存為 PNG 圖片

PNG 為無損格式，適合列印與螢幕顯示。`Save` 方法會將產生的影像寫入磁碟。

```csharp
using System;
using System.IO;

// Step 3: Save the generated barcode as a PNG image
string outputPath = Path.Combine(Directory.GetCurrentDirectory(), "CustomPdf417.png");
generator.Save(outputPath, BarCodeImageFormat.Png);
Console.WriteLine($"Barcode saved to {outputPath}");
```

**你會看到的結果** – 專案資料夾中會出現名為 `CustomPdf417.png` 的檔案。開啟後會看到一個乾淨的 PDF417 條碼，編碼了你提供的 URL。

## 完整、可執行的範例

建立一個新的主控台專案（`dotnet new console`），將產生的 `Program.cs` 替換為以下程式碼，然後執行。程式會在可執行檔相同的資料夾中產生 PNG 檔案。

```csharp
using System;
using System.IO;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Initialize the generator with the data to encode
        BarcodeGenerator generator = new BarcodeGenerator(
            EncodeTypes.Pdf417,
            "https://example.com/flight/AB1234");

        // Configure layout: 4 columns, 9 rows, medium error correction
        generator.Parameters.Barcode.Pdf417.Columns = 4;
        generator.Parameters.Barcode.Pdf417.Rows = 9;
        generator.Parameters.Barcode.Pdf417.ErrorLevel = 5;

        // Optional: increase image resolution for high‑quality prints
        generator.Parameters.ImageResolution = 300; // DPI

        // Save as PNG
        string outputPath = Path.Combine(Directory.GetCurrentDirectory(), "CustomPdf417.png");
        generator.Save(outputPath, BarCodeImageFormat.Png);

        Console.WriteLine($"Barcode saved to {outputPath}");
    }
}
```

**預期的主控台輸出**

```
Barcode saved to C:\Path\To\Your\Project\CustomPdf417.png
```

使用任何圖像檢視器開啟 PNG 檔案，以驗證條碼是否正確產生。

## 處理大型資料字串

PDF417 最多可編碼 1 800 個字元，但預設的欄位/列設定可能不足以容納非常長的字串。若收到關於列數不足的 `ArgumentException`，可讓函式庫自行計算最佳尺寸：

```csharp
generator.Parameters.Barcode.Pdf417.AutoSize = true;
```

將 `AutoSize` 設為 `true`，即可讓 Aspose 自動選擇符合資料的欄位/列組合，免除手動調整的需求。

## 將條碼嵌入 PDF（可選）

如果需要在 PDF 報告中加入條碼，可將其儲存至 `MemoryStream`，再直接加入 Aspose.PDF 文件，無需寫入中介檔案：

```csharp
using System.IO;
using Aspose.Pdf;
using Aspose.Pdf.Text;

// ...

using (MemoryStream ms = new MemoryStream())
{
    // Write PNG data to the memory stream
    generator.Save(ms, BarCodeImageFormat.Png);
    ms.Position = 0; // reset stream for reading

    // Create a new PDF document
    Document pdfDoc = new Document();
    Page page = pdfDoc.Pages.Add();

    // Add the barcode image to the PDF page
    Image pdfImage = new Image
    {
        ImageStream = ms,
        Width = 200,
        Height = 100,
        HorizontalAlignment = HorizontalAlignment.Center
    };
    page.Paragraphs.Add(pdfImage);

    // Save the PDF
    string pdfPath = Path.Combine(Directory.GetCurrentDirectory(), "BarcodeReport.pdf");
    pdfDoc.Save(pdfPath);
    Console.WriteLine($"PDF with barcode saved to {pdfPath}");
}
```

此作法全程在記憶體中處理，對於即時產生 PDF 的 Web 服務而言速度更快。

## 常見陷阱與避免方法

| 問題                                 | 原因                                   | 解決方法 |
|-------------------------------------|----------------------------------------|----------|
| 列印時條碼模糊                       | PNG 以低 DPI 儲存                       | 在 `Save` 之前設定 `generator.Parameters.ImageResolution = 300;` |
| 掃描器無法讀取條碼                   | 錯誤更正不足                           | 提升 `ErrorLevel`（0‑8）。 |
| 找不到檔案例外                       | 輸出路徑無效                           | 使用 `Path.Combine(Directory.GetCurrentDirectory(), ...)` 或提供絕對路徑。 |
| 資料被截斷                           | 資料超過 1 800 個字元                   | 將資料分割成多個條碼，或改用容量更大的符號（例如 QR）。 |

## 專業提示：加入可讀文字

如果你想讓編碼值顯示在條碼下方，可啟用說明文字：

```csharp
generator.Parameters.Barcode.CodeText = "Flight AB1234";
generator.Parameters.Barcode.ShowCodeText = true;
```

儲存影像時，文字會自動渲染。

## 結論

現在你已了解如何在 C# 中 **產生 PDF417 條碼**，以及如何以自訂版面 **建立條碼 PNG** 檔案。完整範例涵蓋初始化、版面配置、錯誤更正調整、影像解析度與檔案儲存。可選章節

## 接下來該學什麼？

以下教學涵蓋與本指南密切相關的主題，並以此為基礎延伸技術。每個資源皆提供完整可執行的程式碼範例與逐步說明，協助你精通其他 API 功能，並在自己的專案中探索替代實作方式。

- [如何使用 Aspose 產生 PDF417 條碼 – 完整指南](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-with-aspose-complete-guide/)
- [使用 Aspose.BarCode 在 C# 中以自訂版面建立 PDF417 條碼](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-with-custom-layout-in-c/)
- [如何在 C# 中產生 PDF417 條碼 – 精簡範例](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-compact-example/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}