---
category: general
date: 2026-12-19
description: 學習如何在 C# 中建立條碼圖像——生成條碼、設定列、設定行，並使用 Aspose.BarCode 儲存 PNG 檔案。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create barcode image
- how to generate barcode
- how to set columns
- how to set rows
- barcode generator c#
language: zh-hant
lastmod: 2026-12-19
og_description: 快速在 C# 中建立條碼圖像。本教學示範如何產生條碼、設定欄位、設定列，並使用 Aspose.BarCode 儲存 PNG 檔案。
og_image_alt: C# code generating a barcode image with custom column and row settings
og_title: 在 C# 中建立條碼圖像 – 逐步指南
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: Learn how to create barcode image in C#—generate a barcode, set columns,
    set rows, and save PNG files using Aspose.BarCode.
  headline: How to create barcode image in C# with Aspose.BarCode
  type: TechArticle
tags:
- barcode
- C#
- Aspose.BarCode
title: 如何在 C# 中使用 Aspose.BarCode 建立條碼圖片
url: /zh-hant/python-java/general/how-to-create-barcode-image-in-c-with-aspose-barcode/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何在 C# 中使用 Aspose.BarCode 建立條碼影像

如果您需要在 .NET 應用程式中 **建立條碼影像**，本指南將提供完整、可直接執行的解決方案。您將會看到如何 **產生條碼**、調整欄位數、變更列數，並將結果儲存為 PNG 檔案——全部使用 Aspose.BarCode 的 C# 函式庫。

產生條碼是庫存系統、票務平台及銷售點終端機的常見需求。完成本教學後，您將擁有兩個 PNG 檔案（`DatabarCols4.png` 與 `DatabarRows3.png`），示範如何控制 DataBar Expanded Stacked 條碼的版面配置。

## 前置條件

* .NET 6.0 SDK 或更新版本（程式碼亦可於 .NET Framework 4.6+ 執行）
* Visual Studio 2022 或任何相容 C# 的 IDE
* NuGet 參考至 **Aspose.BarCode**（免費試用版適用於開發）

您可以從指令列加入此套件：

```bash
dotnet add package Aspose.BarCode
```

> **專業提示：** 若您打算批次產生大量條碼，請重複使用單一 `BarcodeGenerator` 實例，僅變更不同的參數。這樣可減少記憶體配置。

## 步驟 1：設定輸出資料夾

首先，決定 PNG 檔案的寫入位置。以下程式碼會在資料夾不存在時自動建立。

```csharp
using System;
using System.IO;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

string outputDir = Path.Combine(Environment.CurrentDirectory, "Barcodes");

// Ensure the folder exists
Directory.CreateDirectory(outputDir);
Console.WriteLine($"Output directory: {outputDir}");
```

## 步驟 2：建立條碼產生器並產生基礎條碼

此 **產生條碼** 步驟使用 `EncodeTypes.DatabarExpandedStacked`。此類型支援欄位與列的設定，我們稍後會進行調整。

```csharp
// Step 2: Create a DataBar Expanded Stacked barcode generator
var barcodeGenerator = new BarcodeGenerator(
    EncodeTypes.DatabarExpandedStacked,
    "Databar Expanded Stacked long");

// The generator now holds a barcode object ready for customization
Console.WriteLine("Barcode generator instantiated.");
```

## 步驟 3：設定欄位 – 設定為 4 欄

DataBar 條碼可以分割成多個欄位。預設為 1 欄，但您可以透過 `Columns` 屬性變更。

```csharp
// Step 3: Set the number of columns (default rows remain unchanged)
barcodeGenerator.Parameters.Barcode.DataBar.Columns = 4;

// Save the image that reflects the column change
string colsPath = Path.Combine(outputDir, "DatabarCols4.png");
barcodeGenerator.Save(colsPath, BarCodeImageFormat.Png);
Console.WriteLine($"Barcode with 4 columns saved to {colsPath}");
```

**為何欄位重要：** 更多欄位會水平展開資料，當條碼需適配寬標籤或掃描設備要求特定版面時相當有用。

## 步驟 4：設定列 – 設定為 3 列

在儲存已調整欄位的影像後，您可以變更列數。此 **設定列** 步驟即示範此操作。

```csharp
// Step 4: Change the barcode to use a specific number of rows
barcodeGenerator.Parameters.Barcode.DataBar.Rows = 3;

// Save the image that reflects the row change
string rowsPath = Path.Combine(outputDir, "DatabarRows3.png");
barcodeGenerator.Save(rowsPath, BarCodeImageFormat.Png);
Console.WriteLine($"Barcode with 3 rows saved to {rowsPath}");
```

**為何列重要：** 增加列會垂直堆疊條碼，能減少影像的整體寬度，提升在狹窄表面上的可讀性。

## 步驟 5：完整原始碼，快速複製貼上

以下為完整、獨立的程式。將其複製到新建的主控台專案（`dotnet new console`）中並執行。兩個 PNG 檔案會出現在 `Barcodes` 資料夾中。

```csharp
using System;
using System.IO;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

namespace BarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // -----------------------------------------------------------------
            // 1️⃣ Set up output directory
            // -----------------------------------------------------------------
            string outputDir = Path.Combine(Environment.CurrentDirectory, "Barcodes");
            Directory.CreateDirectory(outputDir);
            Console.WriteLine($"Output directory: {outputDir}");

            // -----------------------------------------------------------------
            // 2️⃣ Create the generator (how to generate barcode)
            // -----------------------------------------------------------------
            var barcodeGenerator = new BarcodeGenerator(
                EncodeTypes.DatabarExpandedStacked,
                "Databar Expanded Stacked long");

            // -----------------------------------------------------------------
            // 3️⃣ Set columns (how to set columns)
            // -----------------------------------------------------------------
            barcodeGenerator.Parameters.Barcode.DataBar.Columns = 4;
            string colsPath = Path.Combine(outputDir, "DatabarCols4.png");
            barcodeGenerator.Save(colsPath, BarCodeImageFormat.Png);
            Console.WriteLine($"Saved barcode with 4 columns → {colsPath}");

            // -----------------------------------------------------------------
            // 4️⃣ Set rows (how to set rows)
            // -----------------------------------------------------------------
            barcodeGenerator.Parameters.Barcode.DataBar.Rows = 3;
            string rowsPath = Path.Combine(outputDir, "DatabarRows3.png");
            barcodeGenerator.Save(rowsPath, BarCodeImageFormat.Png);
            Console.WriteLine($"Saved barcode with 3 rows → {rowsPath}");

            // -----------------------------------------------------------------
            // 5️⃣ Finish
            // -----------------------------------------------------------------
            Console.WriteLine("Barcode image creation complete.");
        }
    }
}
```

### 預期輸出

執行程式時會在主控台印出類似以下的訊息：

```
Output directory: C:\Projects\BarcodeDemo\Barcodes
Barcode generator instantiated.
Saved barcode with 4 columns → C:\Projects\BarcodeDemo\Barcodes\DatabarCols4.png
Saved barcode with 3 rows → C:\Projects\BarcodeDemo\Barcodes\DatabarRows3.png
Barcode image creation complete.
```

開啟兩個 PNG 檔案以觀察視覺差異：

* **DatabarCols4.png** – 單一列分成四個水平欄位。  
* **DatabarRows3.png** – 相同資料堆疊成三個垂直列。

兩張影像皆為有效的 **條碼影像**，可被任何標準的 DataBar 讀取器掃描。

## 常見問題與邊緣情況

| 問題 | 回答 |
|----------|--------|
| *我可以使用其他條碼類型嗎？* | 可以。將 `EncodeTypes.DatabarExpandedStacked` 替換為任何支援的類型（例如 `EncodeTypes.Code128`）。欄位/列的設定僅適用於 DataBar 系列。 |
| *如果我需要不同的影像格式呢？* | 將 `BarCodeImageFormat.Png` 改為 `Jpeg`、`Bmp` 或 `Gif`。`Save` 方法會自動處理轉換。 |
| *我需要釋放產生器嗎？* | `BarcodeGenerator` 實作了 `IDisposable`。在長時間執行的服務中，請將其包在 `using` 區塊內，或在完成後呼叫 `Dispose()`。 |
| *如何設定影像大小？* | 在呼叫 `Save` 之前，使用 `barcodeGenerator.Parameters.Image.Width` 與 `Height` 進行設定。 |
| *免費試用版足以用於正式環境嗎？* | 試用版會移除浮水印，適合開發使用。正式環境請購買授權。 |

## 結論

現在您已了解如何使用 Aspose.BarCode 在 C# 中 **建立條碼影像** 檔案、如何 **產生條碼**、如何 **設定欄位**，以及如何 **設定列**。完整範例示範了從專案設定到儲存 PNG 檔案的整個工作流程。

接下來，您可以探索：

* 加入自訂 **條碼顏色**（`Parameters.Barcode.ForeColor` / `BackColor`）
* 使用 Aspose.PDF 將條碼嵌入 PDF
* 在迴圈中產生多個條碼，以進行大量庫存標籤

祝程式開發順利，歡迎隨意嘗試其他條碼符號與影像設定！

## 接下來您可以學習什麼？

以下教學涵蓋與本指南緊密相關的主題，建立在此處示範的技術之上。每個資源皆提供完整可執行的程式碼範例與逐步說明，協助您精通更多 API 功能，並在專案中探索替代實作方式。

- [如何使用 C# BarcodeGenerator 設定條碼欄位與列](/barcode/english/python-java/general/how-to-set-barcode-columns-and-rows-with-c-barcodegenerator/)
- [如何產生條碼、設定自訂大小並在 C# 中儲存影像](/barcode/english/python-java/general/how-to-generate-barcode-set-custom-size-and-save-image-in-c/)
- [如何在 C# 中使用 Aspose.Barcode 建立條碼影像](/barcode/english/python-java/general/how-to-create-barcode-image-with-aspose-barcode-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}