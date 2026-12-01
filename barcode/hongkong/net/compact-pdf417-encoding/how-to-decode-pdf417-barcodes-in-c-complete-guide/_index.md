---
category: general
date: 2026-11-30
description: 學習如何在 C# 中使用 Aspose.BarCode 解碼 PDF417 條碼。本一步一步的指南亦示範如何讀取條碼圖像以及高效地讀取多個條碼。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to decode pdf417
- how to read barcode
- read multiple barcodes
language: zh-hant
lastmod: 2026-11-30
og_description: 如何在 C# 中使用 Aspose.BarCode 解碼 PDF417 條碼。請跟隨本指南學習如何讀取條碼圖像，以及一次性讀取多個條碼。
og_image_alt: Screenshot showing how to decode PDF417 barcodes in C#
og_title: 如何在 C# 中解碼 PDF417 條碼 – 快速完整指南
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Learn how to decode PDF417 barcodes in C# with Aspose.BarCode. This
    step‑by‑step guide also shows how to read barcode images and read multiple barcodes
    efficiently.
  headline: How to decode PDF417 barcodes in C# – complete guide
  type: TechArticle
- description: Learn how to decode PDF417 barcodes in C# with Aspose.BarCode. This
    step‑by‑step guide also shows how to read barcode images and read multiple barcodes
    efficiently.
  name: How to decode PDF417 barcodes in C# – complete guide
  steps:
  - name: Create a `BarCodeReader` for a Macro PDF417 image
    text: '```csharp using Aspose.BarCode; using Aspose.BarCode.ReadEngine;'
  - name: Read all barcodes found in the image
    text: Macro PDF417 can embed several segments into a single image, so you must
      iterate over the results.
  - name: Output basic information and Macro PDF417 metadata
    text: '```csharp foreach (BarCodeResult barcodeResult in barcodeReader.ReadBarCodes())
      { Console.WriteLine($"CodeType: {barcodeResult.CodeTypeName}"); Console.WriteLine($"CodeText:
      {barcodeResult.CodeText}");'
  - name: Handle edge cases and common pitfalls
    text: '| Situation | What to watch for | Recommended fix | |-----------|-------------------|-----------------|
      | **No barcode found** | `ReadBarCodes()` returns an empty collection. | Check
      `if (!barcodeReader.ReadBarCodes().Any())` and log a friendly message. | | **Corrupted
      segment** | Some fields (e.g.,'
  - name: Assemble the full program
    text: Below is the complete, self‑contained console application. Copy it into
      a new `.csproj` and run it; it will decode the PDF417 image and print every
      piece of metadata.
  - name: Example filter for
    text: ' ## What Should You Learn Next?


      The following tutorials cover closely related topics that build on the techniques
      demonstrated in this guide. Each resource includes complete working code examples
      with step-by-step explanations to help you master additional API features and
      explore alternative implementation approaches in your own projects.

      - [How to decode PDF417 and read multiple barcodes in C#](/barcode/english/net/compact-pdf417-encoding/read-multiple-barcodes-c-complete-guide-with-pdf417/)
      - [How to generate PDF417 barcodes in C# with Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcodes-in-c-with-aspose-barcode/)
      - [How to read macro PDF417 barcode in C# with Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-read-macro-pdf417-barcode-in-c-with-aspose-barcode/)

      {{< /blocks/products/pf/tutorial-page-section >}} {{< /blocks/products/pf/main-container
      >}} {{< /blocks/products/pf/main-wrap-class >}} {{< blocks/products/products-backtop-button
      >}}'
  type: HowTo
tags:
- barcode decoding
- PDF417
- C#
title: 如何在 C# 中解碼 PDF417 條碼 – 完整指南
url: /zh-hant/net/compact-pdf417-encoding/how-to-decode-pdf417-barcodes-in-c-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何在 C# 中解碼 PDF417 條碼 – 完整指南

如果您需要了解 **how to decode PDF417** 條碼於 .NET 應用程式中，本教學提供即用的解決方案。您將會看到如何讀取條碼影像、擷取擴充的 Macro PDF417 中繼資料，並 **read multiple barcodes** 從同一張圖片中。

本範例使用 Aspose.BarCode .NET 函式庫，該函式庫支援完整的 PDF417 規範，包含承載檔案層級資訊的 Macro PDF417 擴充功能。完成本指南後，您即可將程式碼直接放入任何 C# 專案，立即開始解碼 PDF417 條碼。

## 前置條件

在開始之前，請確保您已具備：

* .NET 6.0 或更新版本（程式碼亦相容 .NET Framework 4.7+）
* 最近版本的 **Aspose.BarCode for .NET** NuGet 套件  
  ```bash
  dotnet add package Aspose.BarCode
  ```
* 含有 Macro PDF417 條碼的影像檔（例如 `ExtPDF417Meta.png`）
* 具備 C# 主控台應用程式的基本知識

不需要額外的 SDK 或外部工具。

## 如何解碼 PDF417 條碼 – 步驟說明

以下各節將逐步說明整個流程。主要關鍵字出現在標題中以符合 SEO，次要關鍵字則自然散佈於全文。

### 步驟 1：為 Macro PDF417 影像建立 `BarCodeReader`

```csharp
using Aspose.BarCode;
using Aspose.BarCode.ReadEngine;

// Specify the path to your barcode image and the decode type.
using (BarCodeReader barcodeReader = new BarCodeReader(
           "YOUR_DIRECTORY/ExtPDF417Meta.png",
           DecodeType.MacroPdf417))
{
    // The reader is now ready to scan the image.
}
```

**Why this step matters** – `BarCodeReader` 類別是 **how to read barcode** 資料的入口點。透過傳入 `DecodeType.MacroPdf417`，您告訴引擎搜尋 PDF417 格式 **以及** 其 Macro 擴充，這些擴充會攜帶檔案層級的中繼資料，例如段落 ID 與時間戳記。

### 步驟 2：讀取影像中找到的所有條碼

```csharp
// Step 2: Read all barcodes found in the image
foreach (BarCodeResult barcodeResult in barcodeReader.ReadBarCodes())
{
    // Process each barcodeResult inside the loop.
}
```

**How this addresses “read multiple barcodes”** – `ReadBarCodes()` 會回傳集合，而非單一結果。這是當多個條碼同時出現（例如堆疊的 PDF417 符號）時，建議使用的 **read multiple barcodes** 方式。

### 步驟 3：輸出基本資訊與 Macro PDF417 中繼資料

```csharp
foreach (BarCodeResult barcodeResult in barcodeReader.ReadBarCodes())
{
    Console.WriteLine($"CodeType: {barcodeResult.CodeTypeName}");
    Console.WriteLine($"CodeText: {barcodeResult.CodeText}");

    // Macro PDF417 specific fields
    Console.WriteLine($"MacroPdf417FileID: {barcodeResult.Extended.Pdf417.MacroPdf417FileID}");
    Console.WriteLine($"MacroPdf417SegmentID: {barcodeResult.Extended.Pdf417.MacroPdf417SegmentID}");
    Console.WriteLine($"MacroPdf417SegmentsCount: {barcodeResult.Extended.Pdf417.MacroPdf417SegmentsCount}");
    Console.WriteLine($"MacroPdf417FileName: {barcodeResult.Extended.Pdf417.MacroPdf417FileName}");
    Console.WriteLine($"MacroPdf417Checksum: {barcodeResult.Extended.Pdf417.MacroPdf417Checksum}");
    Console.WriteLine($"MacroPdf417FileSize: {barcodeResult.Extended.Pdf417.MacroPdf417FileSize}");
    Console.WriteLine($"MacroPdf417TimeStamp: {barcodeResult.Extended.Pdf417.MacroPdf417TimeStamp}");
    Console.WriteLine($"MacroPdf417Addressee: {barcodeResult.Extended.Pdf417.MacroPdf417Addressee}");
    Console.WriteLine($"MacroPdf417Sender: {barcodeResult.Extended.Pdf417.MacroPdf417Sender}");
    Console.WriteLine($"MacroPdf417Terminator: {barcodeResult.Extended.Pdf417.MacroPdf417Terminator}");
}
```

**Explanation** – 每個 `BarCodeResult` 包含通用欄位（`CodeTypeName`、`CodeText`）以及儲存 Macro PDF417 中繼資料的 `Extended.Pdf417` 物件。透過這些屬性，您可以重建被分割成多個 PDF417 段落的原始檔案。

#### 預期的主控台輸出

```
CodeType: MacroPdf417
CodeText: https://example.com/document.pdf
MacroPdf417FileID: 12345
MacroPdf417SegmentID: 1
MacroPdf417SegmentsCount: 3
MacroPdf417FileName: document.pdf
MacroPdf417Checksum: 0x1A2B
MacroPdf417FileSize: 254321
MacroPdf417TimeStamp: 2023-04-01T12:34:56Z
MacroPdf417Addressee: John Doe
MacroPdf417Sender: Acme Corp
MacroPdf417Terminator: True
```

若影像包含三個段落，迴圈會列印三個類似的區塊，每個區塊的 `MacroPdf417SegmentID` 都不同。

### 步驟 4：處理邊緣情況與常見陷阱

| 情況 | 需要留意的地方 | 推薦的修正方式 |
|-----------|-------------------|-----------------|
| **未偵測到條碼** | `ReadBarCodes()` 回傳空集合。 | 檢查 `if (!barcodeReader.ReadBarCodes().Any())`，並記錄友善訊息。 |
| **段落損毀** | 某些欄位（例如 `MacroPdf417Checksum`）可能為 `null`。 | 使用 null 合併運算子 (`?? "N/A"`) 來保護每個屬性。 |
| **大型影像** | 在高解析度 PNG 上解碼可能較慢。 | 在送入讀取器前，將影像寬度調整至最高 1500 px。 |
| **多種條碼類型** | 影像可能同時包含 QR code。 | 以 `DecodeType.AllSupported` 初始化讀取器，並依 `CodeTypeName` 篩選結果。 |

這些技巧可提升在生產系統中實作 **how to read barcode** 邏輯的可靠性。

### 步驟 5：組合完整程式

以下為完整、獨立的主控台應用程式範例。將其複製到新的 `.csproj` 中並執行，即可解碼 PDF417 影像並列印所有中繼資料。

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.ReadEngine;

class Program
{
    static void Main()
    {
        // Path to the image that contains one or more Macro PDF417 barcodes.
        const string imagePath = "YOUR_DIRECTORY/ExtPDF417Meta.png";

        // Initialise the reader for MacroPdf417.
        using (BarCodeReader barcodeReader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
        {
            var results = barcodeReader.ReadBarCodes();

            if (results.Count == 0)
            {
                Console.WriteLine("No PDF417 barcodes were detected in the image.");
                return;
            }

            // Iterate over each detected barcode – this is how you read multiple barcodes.
            foreach (BarCodeResult result in results)
            {
                Console.WriteLine($"CodeType: {result.CodeTypeName}");
                Console.WriteLine($"CodeText: {result.CodeText}");

                // Macro PDF417 metadata – may be null if the image lacks extensions.
                var pdf417 = result.Extended?.Pdf417;
                if (pdf417 != null)
                {
                    Console.WriteLine($"MacroPdf417FileID: {pdf417.MacroPdf417FileID ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417SegmentID: {pdf417.MacroPdf417SegmentID ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417SegmentsCount: {pdf417.MacroPdf417SegmentsCount ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417FileName: {pdf417.MacroPdf417FileName ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417Checksum: {pdf417.MacroPdf417Checksum ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417FileSize: {pdf417.MacroPdf417FileSize ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417TimeStamp: {pdf417.MacroPdf417TimeStamp ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417Addressee: {pdf417.MacroPdf417Addressee ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417Sender: {pdf417.MacroPdf417Sender ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417Terminator: {pdf417.MacroPdf417Terminator ?? "N/A"}");
                }
                else
                {
                    Console.WriteLine("Macro PDF417 metadata not available.");
                }

                Console.WriteLine(new string('-', 40));
            }
        }
    }
}
```

**Why this is the recommended approach** – 此程式遵循 **how to decode PDF417** 所需的完整流程：建立讀取器、呼叫 `ReadBarCodes()`、遍歷結果，並安全存取擴充欄位。所有必要的 `using` 指令皆已包含，且程式碼僅需一個 NuGet 參考即可編譯。

## 如何有效率地讀取條碼影像

若僅需偵測單一條碼類型，請將 `DecodeType.MacroPdf417` 改為 `DecodeType.Pdf417`。若想要一個自動選擇最佳演算法的通用掃描器，則使用 `DecodeType.AllSupported`。此彈性讓您在多種情境下回應更廣泛的問題 **how to read barcode**，而無需更改核心程式邏輯。

## 從單一影像讀取多條條碼

`ReadBarCodes()` 方法會回傳 `BarCodeResultCollection`。即使影像僅包含一個 PDF417 符號，集合仍然可用，這表示您始終可以撰寫能 **read multiple barcodes** 的程式碼，而不需額外條件判斷。對於結合不同符號（例如 PDF417 + QR）的影像，同一個迴圈會列出每個結果，您可依 `result.CodeTypeName` 進行篩選。

### Example filter for

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}