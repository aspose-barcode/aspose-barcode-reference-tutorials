---
category: general
date: 2026-12-30
description: 使用 C# 條碼閱讀器範例解碼 Macro PDF417 條碼，示範如何從圖像中提取所有 Macro PDF417 欄位。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- decode macro PDF417 barcode
- c# barcode reader example
- macro pdf417 extended properties
- read barcode in C#
- barcode decoding tutorial
language: zh-hant
lastmod: 2026-12-30
og_description: 使用 C# 條碼閱讀器範例解碼宏式 PDF417 條碼。按照一步步指南，從圖像中讀取所有 Macro PDF417 元資料。
og_image_alt: Diagram showing decode macro PDF417 barcode process in C#
og_title: 使用 C# 解碼 Macro PDF417 條碼 – 完整讀取範例
schemas:
- author: GroupDocs
  dateModified: '2026-12-30'
  description: Decode macro PDF417 barcode using a C# barcode reader example that
    shows how to extract all Macro PDF417 fields from an image.
  headline: Decode macro PDF417 barcode with C# barcode reader example
  type: TechArticle
tags:
- barcode
- C#
- PDF417
title: 使用 C# 條碼閱讀器範例解碼宏 PDF417 條碼
url: /zh-hant/net/compact-pdf417-encoding/decode-macro-pdf417-barcode-with-c-barcode-reader-example/
---

# 使用 C# 條碼閱讀器範例解碼宏式 PDF417 條碼

如果您需要在 .NET 應用程式中 **解碼宏式 PDF417 條碼**，本教學將示範一個完整、可直接執行的 C# 條碼閱讀器範例。您將看到如何設定閱讀器、遍歷偵測到的符號，並取得每個擴充的 Macro PDF417 屬性，例如檔案 ID、段落 ID、檢查碼與時間戳記。

在掃描運送標籤、登機證或任何將大量資料分割成多個符號的文件時，閱讀 macro‑PDF417 資料相當常見。本指南涵蓋完整工作流程，讓您能將此解決方案整合至 POS 系統、行動掃描應用程式或後端批次處理器。

![在 C# 中解碼宏式 PDF417 條碼的流程](placeholder.png "在 C# 中解碼宏式 PDF417 條碼的流程")

## 前置條件

在開始之前，請確保您已具備：

* .NET 6.0 SDK 或更新版本（程式碼亦相容於 .NET Framework 4.7+）
* C# 開發環境 (Visual Studio、Rider，或安裝 C# 擴充功能的 VS Code)
* **GroupDocs.Barcode** NuGet 套件，提供 `BarCodeReader`、`DecodeType` 以及 `Extended.Pdf417` 屬性群組
* 包含 Macro PDF417 條碼的影像檔（範例使用 `ExtPDF417Meta.png`）

> **專業提示：** 若您沒有樣本影像，可使用免費的線上 Macro PDF417 產生器產生並儲存為 PNG。

## 步驟 1：安裝條碼函式庫

在專案資料夾開啟終端機並執行以下指令：

```bash
dotnet add package GroupDocs.Barcode
```

此套件會加入 `BarCodeReader` 類別、`DecodeType` 列舉，以及提供 `Extended.Pdf417` 宏欄位的 `BarCodeResult` 物件。

## 步驟 2：建立新的主控台專案

```bash
dotnet new console -n MacroPdf417Demo
cd MacroPdf417Demo
```

此指令會產生 `Program.cs` 檔案，您可在其中放入示範程式碼。

## 步驟 3：加入影像路徑並初始化閱讀器

```csharp
using System;
using GroupDocs.Barcode;
using GroupDocs.Barcode.Enums;

class Program
{
    static void Main()
    {
        // Define the path to the image that contains a Macro PDF417 barcode
        string imagePath = "YOUR_DIRECTORY/ExtPDF417Meta.png";

        // Create a BarCodeReader for the image, specifying the MacroPdf417 decode type
        using (BarCodeReader reader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
        {
            // Iterate through all detected barcodes in the image
            foreach (BarCodeResult result in reader.ReadBarCodes())
            {
                // Basic barcode information
                Console.WriteLine($"Code type: {result.CodeTypeName}");
                Console.WriteLine($"Code text: {result.CodeText}");

                // Macro PDF417 specific extended properties
                Console.WriteLine($"Macro file ID: {result.Extended.Pdf417.MacroPdf417FileId}");
                Console.WriteLine($"Macro segment ID: {result.Extended.Pdf417.MacroPdf417SegmentId}");
                Console.WriteLine($"Macro segments count: {result.Extended.Pdf417.MacroPdf417SegmentsCount}");
                Console.WriteLine($"Macro file name: {result.Extended.Pdf417.MacroPdf417FileName}");
                Console.WriteLine($"Macro checksum: {result.Extended.Pdf417.MacroPdf417Checksum}");
                Console.WriteLine($"Macro file size: {result.Extended.Pdf417.MacroPdf417FileSize}");
                Console.WriteLine($"Macro timestamp: {result.Extended.Pdf417.MacroPdf417TimeStamp}");
                Console.WriteLine($"Macro addressee: {result.Extended.Pdf417.MacroPdf417Addressee}");
                Console.WriteLine($"Macro sender: {result.Extended.Pdf417.MacroPdf417Sender}");
                Console.WriteLine($"Macro terminator: {result.Extended.Pdf417.MacroPdf417Terminator}");
            }
        }
    }
}
```

### 為什麼這樣可行

* **`DecodeType.MacroPdf417`** 告訴函式庫尋找宏變體，該變體在一般 PDF417 負載之外還包含額外的中繼資料。  
* **`result.Extended.Pdf417`** 會顯示 ISO/IEC 15438 標準為宏符號定義的額外欄位。直接存取這些欄位即可免除手動解析的需求。

## 步驟 4：建置並執行範例

```bash
dotnet run
```

您應該會看到類似以下的輸出（數值取決於來源影像）：

```
Code type: MacroPdf417
Code text: https://example.com/track?id=12345
Macro file ID: 42
Macro segment ID: 1
Macro segments count: 3
Macro file name: shipment_data.pdf
Macro checksum: 0x1A2B
Macro file size: 204800
Macro timestamp: 2023-04-12T08:45:00Z
Macro addressee: Warehouse A
Macro sender: Logistics Co.
Macro terminator: True
```

主控台會同時印出可讀的負載 (`CodeText`) 與所有 **Macro PDF417 擴充屬性**。您現在可以將這些值存入資料庫、驗證檢查碼，或重新組合被切割的檔案。

## C# 條碼閱讀器範例：處理多個符號

在實務情境中，單張影像可能包含多個 Macro PDF417 符號（例如多頁文件）。相同的 `foreach` 迴圈已會處理每個符號，但您可能需要依 `MacroPdf417FileId` 進行分組，以重建原始資料。

```csharp
using System.Collections.Generic;
using System.Linq;

// Assume the reader has already been created as shown above
var segments = new SortedDictionary<int, BarCodeResult>();

foreach (BarCodeResult result in reader.ReadBarCodes())
{
    int fileId = result.Extended.Pdf417.MacroPdf417FileId;
    int segmentId = result.Extended.Pdf417.MacroPdf417SegmentId;
    // Store the result by its segment order
    segments[segmentId] = result;
}

// Reassemble the payload in correct order
string fullPayload = string.Concat(
    segments.OrderBy(kvp => kvp.Key)
            .Select(kvp => kvp.Value.CodeText));

Console.WriteLine($"Reassembled payload: {fullPayload}");
```

**說明**

* 字典使用段落 ID 作為鍵值，確保正確的排序。  
* `OrderBy` 確保段落依條碼規範定義的順序串接。  
* 此模式是重建跨多個 Macro PDF417 符號分割的大訊息的建議做法。

## 常見陷阱與避免方法

| 問題 | 發生原因 | 解決方法 |
|------|----------|----------|
| **未返回結果** | 影像過於模糊，或 `DecodeType` 設為 `Pdf417` 而非 `MacroPdf417`。 | 確認傳入 `DecodeType.MacroPdf417`，並提供高解析度影像（≥300 dpi）。 |
| **擴充屬性為 null** | 函式庫版本早於支援宏特定擴充的版本。 | 升級至最新的 GroupDocs.Barcode 套件。 |
| **段落順序不正確** | 依賴 `ReadBarCodes()` 的返回順序而非段落 ID。 | 如上所示，使用段落 ID (`MacroPdf417SegmentId`) 進行排序。 |
| **檢查碼不匹配** | 條碼損毀或錯誤更正層級不符。 | 驗證 `MacroPdf417Checksum` 是否與計算出的檢查碼相符；若失敗，請求重新掃描影像。 |

## 擴充範例

您可以在一次呼叫中將宏閱讀器與其他解碼類型結合：

```csharp
using (BarCodeReader reader = new BarCodeReader(
    imagePath,
    DecodeType.MacroPdf417 | DecodeType.QR | DecodeType.Code128))
{
    // The same loop now returns QR codes, Code128, and Macro PDF417 symbols.
}
```

當標籤同時混合 QR code（快速 URL 存取）與 Macro PDF417 區塊（大量資料）時，此方式相當方便。它亦示範了如何在 C# 中 **讀取條碼**，跨多種符號而不必建立多個閱讀器。

## 結論

## 接下來該學什麼？

以下教學涵蓋與本指南緊密相關的主題，並以此示範的技巧為基礎。每個資源皆提供完整可執行的程式碼範例與逐步說明，協助您精通更多 API 功能，並在自己的專案中探索其他實作方式。

- [c# 條碼閱讀器教學 – 使用 GroupDocs.Barcode 逐步讀取 Macro PDF417 條碼](/barcode/english/net/compact-pdf417-encoding/c-barcode-reader-tutorial-read-macro-pdf417-barcodes-step-by/)
- [使用 Macro PDF417 產生 C# 條碼 – 完整範例](/barcode/english/net/compact-pdf417-encoding/generate-barcode-c-with-macro-pdf417-full-example/)
- [如何在 C# 使用 Aspose.BarCode 讀取 macro PDF417 條碼](/barcode/english/net/compact-pdf417-encoding/how-to-read-macro-pdf417-barcode-in-c-with-aspose-barcode/)