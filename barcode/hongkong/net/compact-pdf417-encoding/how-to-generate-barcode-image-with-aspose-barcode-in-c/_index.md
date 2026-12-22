---
category: general
date: 2026-12-22
description: 如何使用 Aspose.BarCode for .NET 產生條碼圖像。學習建立帶有 MacroPdf417 欄位的 PDF417 條碼，並將其儲存為
  PNG。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to generate barcode image
- how to create pdf417 barcode
- Aspose.BarCode C#
- MacroPdf417 example
- barcode image PNG
language: zh-hant
lastmod: 2026-12-22
og_description: 如何使用 Aspose.BarCode for .NET 產生條碼圖像並建立 MacroPdf417 PNG。請跟隨這個完整、逐步的教學。
og_image_alt: Screenshot of a generated MacroPdf417 barcode image produced by Aspose.BarCode
  in C#
og_title: 如何使用 Aspose.BarCode 產生條碼圖像 – C# 指南
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: How to generate barcode image using Aspose.BarCode for .NET. Learn
    to create a PDF417 barcode with MacroPdf417 fields and save it as PNG.
  headline: How to generate barcode image with Aspose.BarCode in C#
  type: TechArticle
tags:
- barcode
- C#
- Aspose
- PDF417
title: 如何在 C# 中使用 Aspose.BarCode 生成條碼圖像
url: /zh-hant/net/compact-pdf417-encoding/how-to-generate-barcode-image-with-aspose-barcode-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何在 C# 中使用 Aspose.BarCode 產生條碼影像

如果您需要在文件自動化工作流程中 **產生條碼影像**，本指南將向您展示確切的步驟。您還將學習 **如何建立符合 MacroPdf417 規範的 pdf417 條碼** 資料，全部透過一個單一、獨立的 C# 程式完成。

在建立運送標籤、庫存系統或安全文件時，產生條碼影像是常見需求。完成本教學後，您將擁有一個可執行的主控台應用程式，能輸出包含完整設定的 MacroPdf417 符號的 PNG 檔案。

## 前置條件

* .NET 6.0 SDK 或更新版本已安裝  
* Visual Studio 2022（或任何支援 .NET 的 IDE）  
* **Aspose.BarCode for .NET** 的有效授權（免費試用版可用於開發）

將 Aspose.BarCode NuGet 套件加入您的專案：

```bash
dotnet add package Aspose.BarCode
```

此套件提供本教學中廣泛使用的 `BarcodeGenerator` 類別。

## MacroPdf417 概述

MacroPdf417 是標準 PDF417 二維條碼的擴充功能。它允許您將大型資料負載分割至多個條碼符號，之後再重新組合。您設定的宏欄位——檔案 ID、段落 ID、總段落數量等——使掃描器能辨識符號之間的關聯。

Aspose.BarCode 透過 `Parameters.Barcode.Pdf417` 屬性群公開這些欄位，您只需指派值；函式庫會處理編碼與檢查碼計算。

## 步驟 1：產生條碼影像 – 建立產生器

第一步是為 **MacroPdf417** 符號建立 `BarcodeGenerator` 實例，並提供您想要編碼的文字。文字可包含 Unicode 字元，函式庫內建支援。

```csharp
using Aspose.BarCode.Generation;
using Aspose.BarCode;

// Create a generator for MacroPdf417 with Unicode text
using (BarcodeGenerator generator = new BarcodeGenerator(EncodeTypes.MacroPdf417, "Åspóse.Barcóde©"))
{
    // The generator is now ready for further configuration
```

> **為何重要：** 使用正確的 `EncodeTypes` 來實例化產生器，會告訴引擎將資料視為 MacroPdf417 符號。Unicode 字串示範了函式庫能在不額外步驟的情況下處理非 ASCII 字元。

## 步驟 2：產生條碼影像 – 定義基本外觀

可讀的條碼需要適當的模組大小與欄位數。`XDimension` 屬性控制單一模組（最小條或空白）的寬度。調整 `Columns` 會影響整體形狀與資料容量。

```csharp
    // Define basic appearance
    generator.Parameters.Barcode.XDimension = 2.0;   // width of a single module in points
    generator.Parameters.Barcode.Pdf417.Columns = 5; // number of columns in the symbol
```

> **專業提示：** `XDimension` 設為 2 點在螢幕顯示的 PNG 上表現良好。若需高解析度列印輸出，請提升此數值。

## 步驟 3：建立 pdf417 條碼 – 設定 MacroPdf417 專屬欄位

MacroPdf417 需要多個輔助欄位。這些欄位在一般 PDF417 中屬於可選，但當您打算將資料分割至多個條碼時，對於啟用宏的符號則為必填。

```csharp
    // MacroPdf417 fields
    generator.Parameters.Barcode.Pdf417.MacroPdf417FileID = 12345678;               // unique file identifier
    generator.Parameters.Barcode.Pdf417.MacroPdf417SegmentID = 12;                  // this segment's index (0‑based)
    generator.Parameters.Barcode.Pdf417.MacroPdf417SegmentsCount = 20;             // total number of segments
    generator.Parameters.Barcode.Pdf417.MacroPdf417FileName = "file01";             // logical file name
    generator.Parameters.Barcode.Pdf417.MacroPdf417Checksum = 1234;                // optional CCITT‑16 checksum
    generator.Parameters.Barcode.Pdf417.MacroPdf417FileSize = 400_000;              // file size in bytes
    generator.Parameters.Barcode.Pdf417.MacroPdf417TimeStamp = new DateTime(2019, 11, 1);
    generator.Parameters.Barcode.Pdf417.MacroPdf417Addressee = "street";
    generator.Parameters.Barcode.Pdf417.MacroPdf417Sender = "aspose";
    generator.Parameters.Barcode.Pdf417.MacroPdf417Terminator = Pdf417MacroTerminator.Set;
```

> **每個欄位的重要性：**  
> * `MacroPdf417FileID` 在所有段落中唯一識別整個資料集。  
> * `MacroPdf417SegmentID` 告訴解碼器此符號代表序列的哪一部分。  
> * `MacroPdf417SegmentsCount` 讓掃描器知道何時已收集完整集合。  
> * `MacroPdf417Checksum` 提供錯誤偵測功能，對大型檔案尤為有用。

若省略任何這些欄位，產生的條碼仍會是有效的 PDF417，但符合規範的讀取器將不會將其辨識為宏符號。

## 步驟 4：產生條碼影像 – 儲存 PNG 檔案

最後，將條碼寫入影像檔案。Aspose.BarCode 支援 PNG、JPEG、BMP、GIF 與 TIFF。PNG 為無損格式，最適合後續處理。

```csharp
    // Save the barcode as PNG
    generator.Save("MacroPdf417.png", BarCodeImageFormat.Png);
}
```

產生的檔案 **MacroPdf417.png** 包含清晰、高對比度的 MacroPdf417 符號，可直接列印或嵌入 PDF 中。

## 完整、可執行範例

將以下程式碼複製到新的主控台專案（`dotnet new console`）中並執行。程式會在專案的輸出資料夾產生 PNG。



## 接下來您應該學習什麼？

以下教學涵蓋與本指南緊密相關的主題，並在此基礎上延伸。每個資源皆提供完整可運作的程式碼範例與逐步說明，協助您精通更多 API 功能，並在自己的專案中探索替代實作方式。

- [如何在 .NET 中使用 Aspose.BarCode 產生 PDF417 條碼影像](/barcode/english/net/compact-pdf417-encoding/how-to-create-barcode-image-with-aspose-barcode-pdf417/)
- [如何在 C# 中使用 MacroPdf417 產生條碼影像](/barcode/english/net/compact-pdf417-encoding/how-to-generate-barcode-image-with-macropdf417-in-c/)
- [如何在 C# 中建立 micro pdf417 條碼並產生 PNG](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-and-generate-png-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}