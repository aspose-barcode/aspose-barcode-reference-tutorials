---
category: general
date: 2026-11-30
description: 學習如何在 C# 中產生 PDF417 條碼並縮小條碼尺寸。此一步一步的教學示範如何設定條碼大小及儲存圖像。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- generate pdf417 barcode
- how to generate barcode image
- how to reduce barcode size
- how to set barcode size
language: zh-hant
lastmod: 2026-11-30
og_description: 在 C# 中快速產生 PDF417 條碼。跟隨本指南了解如何產生條碼圖像、縮小條碼尺寸，並設定條碼尺寸以獲得最佳效果。
og_image_alt: generate pdf417 barcode example showing a compact PNG image
og_title: 在 C# 中生成 PDF417 條碼 – 完整逐步指南
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Learn how to generate PDF417 barcode in C# and reduce barcode size.
    This step‑by‑step tutorial shows how to set barcode size and save the image.
  headline: How to generate PDF417 barcode in C# – a complete guide
  type: TechArticle
tags:
- barcode
- PDF417
- C#
- image generation
title: 在 C# 中生成 PDF417 條碼的完整指南
url: /zh-hant/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-a-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何在 C# 中產生 PDF417 條碼 – 完整指南

如果您需要 **產生 PDF417 條碼** 以用於行動票證、身分證或庫存標籤，本教學將一步步示範如何完成。您將看到如何產生條碼影像、縮小其尺寸，並僅用幾行 C# 程式碼設定條碼的精確尺寸。

在接下來的章節中，您會學會如何配置條碼產生器、調整模組尺寸、選擇欄位數量、啟用緊湊模式，最後將結果儲存為 PNG 檔案。無需外部工具——只需要 Aspose.BarCode for .NET 函式庫（或任何相容的 API）以及 .NET 開發環境。

---

## 需要的條件

在開始之前，請確保您具備：

* .NET 6.0 或更新版本（程式碼同樣適用於 .NET Core 與 .NET Framework）
* 參考 **Aspose.BarCode for .NET** NuGet 套件（`Aspose.BarCode`）
* 具備 C# 語法與 Visual Studio（或您偏好的 IDE）的基本認識

這些前置條件可確保程式碼在未額外設定的情況下順利編譯。

---

## 使用 C# 產生 PDF417 條碼（主要步驟）

第一步是建立 `BarcodeGenerator` 實例，並指定 `EncodeTypes.Pdf417` 類型。這會告訴函式庫使用哪種條碼符號。

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Step 1: Create a PDF417 barcode generator with the desired text
        BarcodeGenerator barcodeGenerator = new BarcodeGenerator(
            EncodeTypes.Pdf417,               // PDF417 symbology
            "Åspóse.Barcóde©");               // Data to encode (Unicode supported)

        // The rest of the configuration is handled in the next sections
    }
}
```

*為什麼這很重要*：以 `EncodeTypes.Pdf417` 建立產生器會自動選擇 PDF417 的正確編碼規則，PDF417 是一種堆疊式線性條碼，能儲存大量資料。

---

## 設定條碼尺寸 – 調整模組尺寸

條碼的視覺大小由 **模組 (X) 尺寸** 決定，亦即最小元素的寬度。您可以以像素為單位控制它：

```csharp
// Step 2: Define the module (X) dimension in pixels
barcodeGenerator.Parameters.Barcode.XDimension.Pixels = 2;
```

將 `XDimension.Pixels` 設為 **2** 可產生緊湊且易讀的條碼。較大的數值會增加整體寬度，較小的數值則使條碼更緊密。請依列印機 DPI 或螢幕解析度調整此值。

---

## 產生條碼影像 – 選擇欄位數與格式

PDF417 允許您指定欄位數，這會影響條碼的高度與寬度平衡。欄位較少會產生較高的條碼；欄位較多則會使條碼變寬。

```csharp
// Step 3: Set the number of columns for the PDF417 code
barcodeGenerator.Parameters.Barcode.Pdf417.Columns = 3;
```

設定欄位後，您可以以任何支援的格式產生影像（PNG、JPEG、BMP 等）。PNG 為無損格式，適合大多數 UI 場景。

---

## 縮小條碼尺寸 – 啟用緊湊模式

若需要更小的佔用空間，可透過啟用 **緊湊模式** 來截斷條碼。此模式會移除不必要的留白，減少最終影像大小，同時不影響資料完整性。

```csharp
// Step 4: Enable compact mode by truncating the barcode (reduces size)
barcodeGenerator.Parameters.Barcode.Pdf417.Truncate = true;
```

*小技巧*：緊湊模式特別適用於螢幕空間受限的行動應用程式。

---

## 儲存產生的條碼 – 最後一步

最後，將條碼寫入檔案。`Save` 方法接受檔案路徑與影像格式列舉。

```csharp
// Step 5: Save the generated barcode as a PNG image
string outputPath = @"C:\Barcodes\CompactPdf417.png";
barcodeGenerator.Save(outputPath, BarCodeImageFormat.Png);
```

執行程式後，`CompactPdf417.png` 內將包含符合您先前設定尺寸的清晰 PDF417 條碼。

---

## 完整、可執行的範例

將所有片段組合起來，即可得到一個可直接複製、貼上並執行的自包含程式：

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Create the generator with the desired text
        BarcodeGenerator barcodeGenerator = new BarcodeGenerator(
            EncodeTypes.Pdf417,
            "Åspóse.Barcóde©");

        // Set module size (how to set barcode size)
        barcodeGenerator.Parameters.Barcode.XDimension.Pixels = 2;

        // Choose column count (affects overall dimensions)
        barcodeGenerator.Parameters.Barcode.Pdf417.Columns = 3;

        // Reduce visual footprint (how to reduce barcode size)
        barcodeGenerator.Parameters.Barcode.Pdf417.Truncate = true;

        // Save as PNG (how to generate barcode image)
        string outputPath = @"C:\Barcodes\CompactPdf417.png";
        barcodeGenerator.Save(outputPath, BarCodeImageFormat.Png);

        Console.WriteLine($"Barcode saved to {outputPath}");
    }
}
```

**預期輸出**：主控台會印出檔案路徑，PNG 影像則顯示一個緊湊的 PDF417 條碼，編碼字串為 `"Åspóse.Barcóde©"`。

---

## 常見問題與例外處理

| 問題 | 解答 |
|----------|--------|
| *如果資料字元超過單一 PDF417 符號可容納的上限，該怎麼辦？* | PDF417 會自動將資料分割成多列。您可以增加 `Columns` 或讓函式庫自行處理列溢位。 |
| *我可以更改錯誤更正等級嗎？* | 可以。使用 `barcodeGenerator.Parameters.Barcode.Pdf417.ErrorLevel = Pdf417ErrorLevel.Level3;`（等級 0–8）。較高等級會提升冗餘度，但也會增加尺寸。 |
| *如何產生背景透明的條碼？* | 在呼叫 `Save` 前設定 `barcodeGenerator.Parameters.Barcode.BackgroundColor = System.Drawing.Color.Transparent;` |
| *支援 Unicode 嗎？* | 完全支援。範例中使用了 `Å` 與 `©` 等字元，函式庫會在內部以 UTF‑8 編碼。 |
| *如果我需要 JPEG 而不是 PNG 該怎麼做？* | 將 `BarCodeImageFormat.Png` 改為 `BarCodeImageFormat.Jpeg`，並可透過 `barcodeGenerator.Parameters.Image.JpegQuality` 調整品質。 |

以上答案針對開發者在條碼產生過程中常會遇到的「如果…」情境提供了解決方案。

---

## 最佳實踐與效能建議

* **重複使用產生器**：若在迴圈中產生多筆條碼，只需變更 `CodeText` 屬性，而非每次都重新建立物件。
* **快取 XDimension**：對於相同列印機 DPI 的條碼，可先快取模組尺寸，避免每次重新計算。
* **驗證輸入資料**：在編碼前先檢查資料是否為 null 或空字串，PDF417 會對此拋出例外。
* **釋放物件**：使用完畢後（例如將產生器包在 `using` 區塊）即時釋放原生資源。

---

## 往後的步驟

既然您已掌握 **如何產生條碼影像**、**如何縮小條碼尺寸**，以及 **如何設定條碼尺寸**，接下來可以探索以下相關主題：

* **在 PDF 中嵌入條碼** – 使用 Aspose.PDF 將 PNG 直接放置於文件頁面上。
* **掃描 PDF417 條碼** – 整合 Aspose.BarCode 的 `BarcodeReader` 以解碼剛剛產生的影像。
* **在 ASP.NET Core 中動態產生條碼** – 將 PNG 作為 HTTP 回應返回，實現即時渲染。

這些延伸主題皆以本指南的概念為基礎，能進一步擴充您的條碼工作流程。

---

## 結論

您現在已擁有一套完整、可投入生產環境的 **在 C# 中產生 PDF417 條碼** 方法。透過設定模組尺寸、欄位數與緊湊模式，您即可掌控 **如何設定條碼尺寸** 與 **如何縮小條碼尺寸**，而 `Save` 呼叫則示範了 **如何產生條碼影像**（PNG 格式）。請自行嘗試不同設定，將程式碼整合至自家服務，享受無需外部工具的可靠條碼產生體驗。

## 接下來該學什麼？

以下教學與本指南緊密相關，能進一步深化您對 API 功能的掌握，並探索在專案中實作的其他方式。每篇資源皆提供完整可執行的程式碼範例與逐步說明。

- [如何在 C# 中產生 PDF417 條碼並設定條碼尺寸](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-and-set-barcode-size/)
- [如何在 C# 中產生 PDF417 條碼 – 步驟說明](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-step-by-step-guide/)
- [如何在 C# 中產生微型 PDF417 條碼 – 步驟說明](/barcode/english/net/compact-pdf417-encoding/how-to-generate-micro-pdf417-barcode-in-c-step-by-step-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}