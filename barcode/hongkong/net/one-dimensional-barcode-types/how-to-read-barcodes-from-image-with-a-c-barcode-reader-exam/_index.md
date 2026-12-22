---
category: general
date: 2026-12-22
description: 學習如何在 C# 中從圖像讀取條碼，使用完整的條碼閱讀器範例，支援 Macro PDF417 欄位。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- read barcodes from image
- c# barcode reader example
- macro pdf417 decoding
- barcode processing C#
- Aspose.BarCode tutorial
language: zh-hant
lastmod: 2026-12-22
og_description: 使用 C# 透過完整條碼閱讀器範例，從圖像讀取條碼。依循逐步教學解碼 Macro PDF417 並存取擴充欄位。
og_image_alt: Screenshot showing C# console output after reading barcodes from an
  image
og_title: 在 C# 中從圖像讀取條碼 – 完整條碼閱讀器範例
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Learn how to read barcodes from image in C# using a complete barcode
    reader example that handles Macro PDF417 fields.
  headline: How to read barcodes from image with a C# barcode reader example
  type: TechArticle
tags:
- barcode
- C#
- image processing
title: 如何使用 C# 條碼閱讀器範例從圖像中讀取條碼
url: /zh-hant/net/one-dimensional-barcode-types/how-to-read-barcodes-from-image-with-a-c-barcode-reader-exam/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何使用 C# 條碼閱讀器範例從影像讀取條碼

如果您需要在 .NET 應用程式中 **從影像讀取條碼**，本指南提供一個可直接執行的 C# 條碼閱讀器範例。完成本教學後，您將擁有一個能解碼 Macro PDF417 條碼、印出基本資料，並擷取延伸 Macro PDF417 欄位的主控台程式。

從影像讀取條碼是庫存系統、文件數位化與行動掃描應用的常見需求。此處示範的方法可支援條碼函式庫所支援的任何影像檔，亦可延伸至其他條碼符號。

## 前置條件

開始之前，請確保您已具備：

* 已安裝 .NET 6 SDK 或更新版本（程式碼亦可在 .NET Framework 4.7.2+ 編譯）
* 如 Visual Studio 2022、Visual Studio Code 或 Rider 等 C# 開發環境
* **Aspose.BarCode for .NET** NuGet 套件（提供 `BarCodeReader`、`DecodeType` 與 `BarCodeResult` 類別）
* 含有 Macro PDF417 條碼的影像檔（例如 `MacroPdf417.png`）

使用以下指令將函式庫加入專案：

```bash
dotnet add package Aspose.BarCode
```

## 從影像讀取條碼 – 設定閱讀器

建立新的主控台專案並參考條碼函式庫。

```bash
dotnet new console -n BarcodeReaderDemo
cd BarcodeReaderDemo
dotnet add package Aspose.BarCode
```

開啟 `Program.cs`，加入必要的 `using` 指示詞：

```csharp
using System;
using Aspose.BarCode.BarCodeRecognition;
```

這些命名空間會公開您將使用的 `BarCodeReader`、`DecodeType` 與結果類別。

## 步驟 1：為 Macro PDF417 影像初始化 C# 條碼閱讀器

建立指向影像檔且告訴函式庫要偵測哪種符號的 `BarCodeReader` 實例。

```csharp
// Path to the image that contains the Macro PDF417 barcode
const string imagePath = @"YOUR_DIRECTORY\MacroPdf417.png";

// Create a barcode reader configured for Macro PDF417
using (BarCodeReader macroReader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
{
    // The reader is ready – proceed to decode the image
}
```

*為什麼這很重要*：指定 `DecodeType.MacroPdf417` 會將掃描限制在 Macro PDF417 格式，提升效能並避免其他條碼類型的誤判。

## 步驟 2：解碼影像中所有出現的條碼

單一影像可能包含多個 Macro PDF417 符號。遍歷 `ReadBarCodes()` 回傳的集合，以處理每一個條碼。

```csharp
// Decode every barcode found in the image
foreach (BarCodeResult barcode in macroReader.ReadBarCodes())
{
    // Process each barcode instance
}
```

`ReadBarCodes()` 會回傳 `IEnumerable<BarCodeResult>`，您可以在 `using` 區塊內安全列舉。

## 步驟 3：輸出基本條碼資訊

在迴圈內，印出最常用的欄位：類型名稱與解碼文字。

```csharp
Console.WriteLine($"CodeType: {barcode.CodeTypeName}");
Console.WriteLine($"CodeText: {barcode.CodeText}");
```

`CodeTypeName` 告訴您確切的符號（例如 “MacroPdf417”），而 `CodeText` 則包含條碼中編碼的原始資料。

## 步驟 4：存取 Macro PDF417 專屬的延伸欄位

Macro PDF417 會加入有助於重建多段文件的中繼資料。Aspose.BarCode SDK 透過 `Extended.Pdf417` 屬性公開這些欄位。

```csharp
Console.WriteLine($"MacroPdf417FileID: {barcode.Extended.Pdf417.MacroPdf417FileID}");
Console.WriteLine($"MacroPdf417SegmentID: {barcode.Extended.Pdf417.MacroPdf417SegmentID}");
Console.WriteLine($"MacroPdf417SegmentCount: {barcode.Extended.Pdf417.MacroPdf417SegmentCount}");
Console.WriteLine($"MacroPdf417FileName: {barcode.Extended.Pdf417.MacroPdf417FileName}");
```

*這些欄位的用途*  

* **MacroPdf417FileID** 能在所有段落中唯一識別邏輯檔案。  
* **MacroPdf417SegmentID** 表示目前段落的序號。  
* **MacroPdf417SegmentCount** 顯示檔案包含多少段。  
* **MacroPdf417FileName** 儲存原始檔名，可用於重建。

## 完整可執行範例

以下為結合所有步驟的完整 `Program.cs` 檔案。請將 `YOUR_DIRECTORY` 替換為實際的影像路徑。

```csharp
using System;
using Aspose.BarCode.BarCodeRecognition;

namespace BarcodeReaderDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // Path to the image that contains the Macro PDF417 barcode
            const string imagePath = @"YOUR_DIRECTORY\MacroPdf417.png";

            // Create a barcode reader configured for Macro PDF417
            using (BarCodeReader macroReader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
            {
                // Decode every barcode found in the image
                foreach (BarCodeResult barcode in macroReader.ReadBarCodes())
                {
                    // Basic information
                    Console.WriteLine($"CodeType: {barcode.CodeTypeName}");
                    Console.WriteLine($"CodeText: {barcode.CodeText}");

                    // Extended Macro PDF417 fields
                    Console.WriteLine($"MacroPdf417FileID: {barcode.Extended.Pdf417.MacroPdf417FileID}");
                    Console.WriteLine($"MacroPdf417SegmentID: {barcode.Extended.Pdf417.MacroPdf417SegmentID}");
                    Console.WriteLine($"MacroPdf417SegmentCount: {barcode.Extended.Pdf417.MacroPdf417SegmentCount}");
                    Console.WriteLine($"MacroPdf417FileName: {barcode.Extended.Pdf417.MacroPdf417FileName}");


## 接下來您應該學習什麼？

以下教學與本指南的技術緊密相關，能在此基礎上進一步擴展。每篇資源皆提供完整可執行的程式碼範例與逐步說明，協助您掌握更多 API 功能，並探索在專案中實作的其他方式。

- [c# 條碼閱讀器教學 – 使用 GroupDocs.Barcode 逐步讀取 Macro PDF417 條碼](/barcode/english/net/compact-pdf417-encoding/c-barcode-reader-tutorial-read-macro-pdf417-barcodes-step-by/)
- [如何在 C# 中使用 Aspose.BarCode 讀取 Macro PDF417 條碼](/barcode/english/net/compact-pdf417-encoding/how-to-read-macro-pdf417-barcode-in-c-with-aspose-barcode/)
- [如何在 C# 中解碼 PDF417 條碼並讀取條碼影像](/barcode/english/net/compact-pdf417-encoding/how-to-decode-pdf417-barcodes-in-c-and-read-barcode-image-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}