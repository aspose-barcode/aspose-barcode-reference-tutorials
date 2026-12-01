---
category: general
date: 2026-11-30
description: 使用 Aspose.BarCode PDF417 在 C# 中建立條碼圖像。請參考此條碼產生器教學以快速取得結果。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create barcode image
- barcode generator tutorial
- aspose barcode pdf417
language: zh-hant
lastmod: 2026-11-30
og_description: 使用 Aspose.BarCode PDF417 於 C# 建立條碼圖像。本條碼產生器教學將一步一步示範。
og_image_alt: Screenshot showing a generated barcode image created with Aspose Barcode
  PDF417
og_title: 如何使用 Aspose Barcode PDF417 生成條碼圖像
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Create barcode image using Aspose.BarCode PDF417 in C#. Follow this
    barcode generator tutorial for quick results.
  headline: How to create barcode image with Aspose Barcode PDF417
  type: TechArticle
- description: Create barcode image using Aspose.BarCode PDF417 in C#. Follow this
    barcode generator tutorial for quick results.
  name: How to create barcode image with Aspose Barcode PDF417
  steps:
  - name: Initialise the barcode generator
    text: Create a `BarcodeGenerator` instance for the `MacroPdf417` symbology and
      supply the text you want to encode. The constructor automatically configures
      the generator for PDF417‑type barcodes.
  - name: Set basic appearance parameters
    text: Adjust the visual size of the barcode. `XDimension.Pixels` controls the
      width of a single module, while `Pdf417.Columns` sets how many columns appear
      in each row.
  - name: Define Macro PDF417 metadata (file segmentation)
    text: Macro PDF417 lets you embed information such as file ID, segment number,
      total segments, and a checksum. These fields are optional but essential when
      you need to split a large file across multiple barcodes.
  - name: Save the barcode as a PNG image
    text: Finally, write the generated barcode to disk. The `BarCodeImageFormat.Png`
      option produces a lossless image that retains sharp edges.
  type: HowTo
tags:
- barcode
- Aspose
- PDF417
title: 如何使用 Aspose Barcode PDF417 建立條碼影像
url: /zh-hant/net/compact-pdf417-encoding/how-to-create-barcode-image-with-aspose-barcode-pdf417/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何使用 Aspose Barcode PDF417 建立條碼影像

如果您需要在 .NET 應用程式中 **建立條碼影像**，Aspose.BarCode 能讓這件事變得相當簡單。本教學將帶您完成一個完整的 **條碼產生器教學**，產生 Macro PDF417 條碼、儲存為 PNG，並讓您調整所有相關的中繼資料。

您將學會如何安裝程式庫、設定 Macro PDF417 參數，以及驗證輸出結果。無需任何外部工具——只要有最新的 .NET 執行環境與 Aspose.BarCode NuGet 套件即可。

## 前置條件

在開始之前，請確保您已具備以下環境：

* 已安裝 .NET 6.0 SDK 或更新版本（此程式碼亦相容於 .NET Framework 4.6 以上）。  
* Visual Studio 2022（或任何支援 C# 的 IDE）。  
* 可連網下載 **Aspose.BarCode** NuGet 套件。

若缺少上述任一項，請先安裝，接下來的教學假設您已擁有可正常開發的環境。

## 條碼產生器教學：安裝 Aspose.BarCode

1. 在 Visual Studio 開啟您的解決方案。  
2. 於專案上點擊右鍵 → **Manage NuGet Packages…**。  
3. 搜尋 `Aspose.BarCode` 並點選 **Install**。  
4. 套件還原完成後，於檔案頂部加入必要的 `using` 指示詞：

```csharp
using System;
using Aspose.BarCode.Generation;
using Aspose.BarCode;
```

> **專業提示：** 目標設定為 `net6.0` 或更高版本，可充分利用 Aspose.BarCode 最新的效能優化。

## 如何使用 Aspose Barcode PDF417 建立條碼影像

本教學的核心是一個四步驟流程，與原始程式碼片段相同，但加入了說明、錯誤處理與註解。

### 步驟 1：初始化條碼產生器

建立一個 `BarcodeGenerator` 實例，使用 `MacroPdf417` 符號並提供欲編碼的文字。建構子會自動為 PDF417 類型條碼完成設定。

```csharp
// Initialise the generator with Macro PDF417 and the payload text
using (BarcodeGenerator generator = new BarcodeGenerator(
           EncodeTypes.MacroPdf417,
           "Åspóse.Barcóde©"))
{
    // All further configuration occurs inside this using block
```

*為何重要：* `EncodeTypes.MacroPdf417` 列舉會告訴 Aspose 使用 Macro PDF417 格式，該格式支援檔案分段的中繼資料，適合大型文件。

### 步驟 2：設定基本外觀參數

調整條碼的視覺尺寸。`XDimension.Pixels` 控制單一模組的寬度，而 `Pdf417.Columns` 則決定每列的欄位數量。

```csharp
    // Visual appearance
    generator.Parameters.Barcode.XDimension.Pixels = 2;   // module width
    generator.Parameters.Barcode.Pdf417.Columns = 5;    // columns per row
```

*為何重要：* 較小的 `XDimension` 會產生較高解析度的影像，但若數值過小，低 DPI 掃描器可能無法正確讀取條碼。

### 步驟 3：定義 Macro PDF417 中繼資料（檔案分段）

Macro PDF417 允許您嵌入檔案 ID、段號、總段數與檢查碼等資訊。這些欄位為選填，但在需要將大型檔案切割成多個條碼時相當必要。

```csharp
    // Macro PDF417 metadata
    generator.Parameters.Barcode.Pdf417.MacroPdf417FileID = 12345678;
    generator.Parameters.Barcode.Pdf417.MacroPdf417SegmentID = 12;
    generator.Parameters.Barcode.Pdf417.MacroPdf417SegmentsCount = 20;
    generator.Parameters.Barcode.Pdf417.MacroPdf417FileName = "file01";
    generator.Parameters.Barcode.Pdf417.MacroPdf417Checksum = 1234; // CCITT‑16 example
    generator.Parameters.Barcode.Pdf417.MacroPdf417FileSize = 400_000; // bytes
    generator.Parameters.Barcode.Pdf417.MacroPdf417TimeStamp = new DateTime(2019, 11, 1);
    generator.Parameters.Barcode.Pdf417.MacroPdf417Addressee = "street";
    generator.Parameters.Barcode.Pdf417.MacroPdf417Sender = "aspose";
    generator.Parameters.Barcode.Pdf417.MacroPdf417Terminator = Pdf417MacroTerminator.Set;
```

*為何重要：* 每個屬性直接對應到 Macro PDF417 控制區塊的一段資訊。掃描器讀取條碼後，可利用這些值還原原始檔案。

### 步驟 4：將條碼儲存為 PNG 影像

最後，將產生的條碼寫入磁碟。使用 `BarCodeImageFormat.Png` 會產生無損影像，保留清晰的邊緣。

```csharp
    // Persist the barcode as PNG
    string outputPath = @"YOUR_DIRECTORY\ExtPDF417Meta.png";
    generator.Save(outputPath, BarCodeImageFormat.Png);
}
```

> **結果：** 程式執行完畢後，`ExtPDF417Meta.png` 會出現在指定的資料夾中。開啟檔案即可看到高對比度的 Macro PDF417 條碼，內含您設定的載荷文字與中繼資料。

## aspose barcode pdf417：驗證結果

您可以使用任何 PDF417 掃描應用程式（市面上有許多免費手機 App）來確認條碼是否包含預期資料。掃描 PNG 後，檢查：

* 可讀文字與 **Åspóse.Barcóde©** 相符。  
* 中繼資料欄位（File ID、Segment ID 等）出現在掃描器的詳細資訊中。

若掃描器回報錯誤，請再次確認以下項目：

* `XDimension` 未設定低於 1 像素。  
* 所有數值型中繼資料均在 PDF417 規範定義的範圍內（例如 File ID ≤ 2³²‑1）。  
* 檔案路徑具寫入權限，否則會拋出 `UnauthorizedAccessException`。

## 常見變化與邊緣案例

| 情況 | 調整 |
|-----------|------------|
| **Unicode 字元導致編碼問題** | 確保原始檔案以 UTF‑8 編碼儲存，並傳入 `EncodeTypes.MacroPdf417`（支援 Unicode）。 |
| **大型檔案需要超過 20 個段落** | 依需求調高 `MacroPdf417SegmentsCount`；支援的最大值為 999。 |
| **列印需要更高解析度** | 將 `XDimension.Pixels` 提升至 4 或 5，並以 `BarCodeImageFormat.Tiff` 輸出，以符合 CMYK 印刷需求。 |
| **在 .NET Framework 4.6 上執行** | 相同程式碼仍可使用，只需參考對應版本的 Aspose.BarCode DLL。 |

## 完整、可執行的範例

將下方程式碼複製到新建的主控台專案（`dotnet new console`），並將 `YOUR_DIRECTORY` 替換為您機器上有效的資料夾路徑。

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

namespace BarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // Initialise the generator for Macro PDF417
            using (BarcodeGenerator generator = new BarcodeGenerator(
                       EncodeTypes.MacroPdf417,
                       "Åspóse.Barcóde©"))
            {
                // Appearance settings
                generator.Parameters.Barcode.XDimension.Pixels = 2;
                generator.Parameters.Barcode.Pdf417.Columns = 5;

                // Macro PDF417 metadata
                generator.Parameters.Barcode.Pdf417.MacroPdf417FileID = 12345678;
                generator.Parameters.Barcode.Pdf417.MacroPdf417SegmentID = 12;
                generator.Parameters.Barcode.Pdf417.MacroPdf417SegmentsCount = 20;
                generator.Parameters.Barcode.Pdf417.MacroPdf417FileName = "file01";
                generator.Parameters.Barcode.Pdf417.MacroPdf417Checksum = 1234;
                generator.Parameters.Barcode.Pdf417.MacroPdf417FileSize = 400_000;
                generator.Parameters.Barcode.Pdf417.MacroPdf417TimeStamp = new DateTime(2019, 11, 1);
                generator.Parameters.Barcode.Pdf417.MacroPdf417Addressee = "street";
                generator.Parameters.Barcode.Pdf417.MacroPdf417Sender = "aspose";
                generator.Parameters.Barcode.Pdf417.MacroPdf417Terminator = Pdf417MacroTerminator.Set;

                // Save as PNG
                string outputPath = @"YOUR_DIRECTORY\ExtPDF417Meta.png";
                generator.Save(outputPath, BarCodeImageFormat.Png);
                Console.WriteLine($"Barcode image saved to: {outputPath}");
            }
        }
    }
}
```

執行程式後會在主控台印出確認訊息，並產生 PNG 檔案。使用任何影像檢視器開啟，即可看到產生的條碼。

## 結論

本教學示範了如何使用 Aspose.BarCode 的 **Macro PDF417** 實作 **建立條碼影像**。您已完成程式庫安裝、外觀與中繼資料設定、結果儲存與驗證。  

接下來，您可以探索更多 **條碼產生器教學** 的進階功能。

## 接下來該學什麼？

以下教學與本指南緊密相關，能在此基礎上延伸技術。每篇資源皆提供完整可執行的程式碼範例與逐步說明，協助您精通其他 API 功能，並在專案中嘗試不同的實作方式。

- [在 C# 使用 Aspose.BarCode 建立 PDF417 條碼 – 步驟說明指南](/barcode/english/net/compact-pdf417-encoding/create-pdf417-barcode-in-c-using-aspose-barcode-step-by-step/)
- [如何在 C# 使用 Macro PDF417 選項建立 PDF417 條碼影像](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-image-in-c-with-macro-pdf417-op/)
- [如何使用 C# 與 Aspose.BarCode 從影像讀取條碼 – 步驟說明指南](/barcode/english/net/one-dimensional-barcode-types/how-to-read-barcodes-from-image-using-c-step-by-step-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}