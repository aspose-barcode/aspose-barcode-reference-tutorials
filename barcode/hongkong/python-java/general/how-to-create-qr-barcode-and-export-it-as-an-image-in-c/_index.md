---
category: general
date: 2026-11-30
description: 學習如何在 C# 中建立 QR 條碼、產生 QR 代碼圖像，並啟用 ECI 編碼。一步一步的教學，附完整原始碼。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create qr barcode
- generate qr code image
- how to generate qr
- how to export qr
- how to enable eci
language: zh-hant
lastmod: 2026-11-30
og_description: 使用本完整教學在 C# 中建立 QR 條碼。學習如何產生 QR 二維碼圖像、啟用 ECI 編碼，並匯出結果。
og_image_alt: Screenshot showing a generated QR barcode created with C# code
og_title: 在 C# 中建立 QR 條碼 – 完整指南：生成與匯出圖像
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Learn how to create QR barcode, generate QR code image, and enable
    ECI encoding in C#. Step‑by‑step guide with full source code.
  headline: How to create QR barcode and export it as an image in C#
  type: TechArticle
tags:
- QR code
- C#
- BarcodeGenerator
title: 如何在 C# 中建立 QR 條碼並匯出為圖片
url: /zh-hant/python-java/general/how-to-create-qr-barcode-and-export-it-as-an-image-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何在 C# 中建立 QR 條碼並匯出為圖像

如果您需要為行銷活動、庫存系統或驗證流程 **create QR barcode**，本指南將逐步說明如何完成。我們將示範產生 QR code 圖像、為 UTF‑8 字元啟用 ECI，並將結果匯出為 PNG 檔案——全部使用 Aspose.BarCode 函式庫的 **BarcodeGenerator** 類別。

完成本教學後，您將得到一個可直接執行的 C# 程式，產生清晰的 QR 圖像，可嵌入網頁、列印於標籤或透過電郵發送。步驟亦說明 **how to enable ECI**，這是 QR 負載包含非 ASCII 文字時的常見需求。

## 前置條件

* .NET 6.0 或更新版本（程式碼亦相容 .NET Framework 4.7+）
* Visual Studio 2022 或任何 C# IDE
* **Aspose.BarCode for .NET** NuGet 套件 (`Install-Package Aspose.BarCode`)

不需要額外設定；函式庫會自動處理 QR 編碼。

## 步驟 1：建立 QR 條碼產生器 – **create qr barcode** 的核心

第一步是使用 `EncodeTypes.QR` 類型以及您想要編碼的文字，實例化 `BarcodeGenerator`。

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Step 1: Create a QR barcode generator with the desired text
        BarcodeGenerator generator = new BarcodeGenerator(EncodeTypes.QR, "Example text");
```

*為什麼需要這一步？*  
`BarcodeGenerator` 是所有條碼建立任務的入口。傳入 `EncodeTypes.QR` 後，函式庫會建立 QR 矩陣，第二個參數則提供負載。這是 **create QR barcode** 的關鍵部分。

## 步驟 2：設定模組大小 – 在 **generate QR code image** 時提升可讀性

QR 代碼由稱為模組的微小方格組成。調整像素尺寸 (`XDimension.Pixels`) 可控制每個模組在最終圖像中的大小。

```csharp
        // Step 2: Set the module size (pixel dimension) for better readability
        generator.Parameters.Barcode.XDimension.Pixels = 4;
```

`4` 像素每模組的設定會產生約 200 × 200 像素的圖像，適用於一般短負載，兼顧檔案大小與掃描可靠性。若需較大列印可提高此值，若在螢幕上顯示則可降低。

## 步驟 3：啟用 ECI 編碼 – 回答 **how to enable eci**

ECI（Extended Channel Interpretation）告訴 QR 掃描器資料使用特定字元集，例如 UTF‑8。當負載包含重音字元、表情符號或任何非 ASCII 符號時，此設定相當重要。

```csharp
        // Step 3: Enable ECI encoding mode and specify UTF‑8 as the character set
        generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ECIEncoding;
        generator.Parameters.Barcode.QR.QrECIEncoding = ECIEncodings.UTF8;
```

*為什麼要啟用 ECI？*  
若未啟用 ECI，QR 讀取器會預設使用 ISO‑8859-1，可能導致多語言文字損壞。將 `QrEncodeMode` 設為 `ECIEncoding` 並選擇 `UTF8`，即可確保編碼位元組與原始字串相符。

## 步驟 4：儲存 QR 代碼圖像 – 完成 **how to export qr** 的最後一步

設定完產生器後，只需呼叫 `Save`。此方法接受檔案路徑與圖像格式列舉值。

```csharp
        // Step 4: Save the generated QR code image to a file
        generator.Save("QrEncodeModeECIEncoding.png", BarCodeImageFormat.Png);
    }
}
```

PNG 格式保留銳利邊緣，較受掃描器青睞。檔案 `QrEncodeModeECIEncoding.png` 會出現在專案的輸出資料夾（通常為 `bin\Debug\net6.0`）。

## 完整範例 – 從 **create qr barcode** 到可直接使用的圖像

將所有步驟整合起來，以下是完整、獨立的程式範例：

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Create a QR barcode generator with the desired text
        BarcodeGenerator generator = new BarcodeGenerator(EncodeTypes.QR, "Пример текста с Unicode 🚀");

        // Adjust module size for clearer rendering
        generator.Parameters.Barcode.XDimension.Pixels = 5;

        // Enable ECI encoding (UTF‑8) to support Unicode characters
        generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ECIEncoding;
        generator.Parameters.Barcode.QR.QrECIEncoding = ECIEncodings.UTF8;

        // Export the QR code as a PNG image
        generator.Save("UnicodeQr.png", BarCodeImageFormat.Png);
    }
}
```

### 預期輸出

執行程式會產生 `UnicodeQr.png`。開啟該檔案會看到標準的 QR 矩陣，使用智慧型手機掃描後會解碼為：

```
Пример текста с Unicode 🚀
```

因為我們 **enabled ECI**，掃描器會正確顯示西里爾字元與火箭表情符號。

## 如何以不同格式產生 QR 代碼圖像

若需要 JPEG、BMP 或 SVG 而非 PNG，只要更改 `BarCodeImageFormat` 參數即可：

```csharp
generator.Save("QrCode.jpg", BarCodeImageFormat.Jpeg);
generator.Save("QrCode.svg", BarCodeImageFormat.Svg);
```

所有格式皆保留相同的編碼設定，因此 **how to generate QR** 在各圖像類型間保持一致。

## 如何為 Web 應用程式匯出 QR

Web API 常會以位元組陣列回傳 QR 圖像。您可以將先前的程式碼改寫如下：

```csharp
using System.IO;

// Generate the image in memory
using (MemoryStream ms = new MemoryStream())
{
    generator.Save(ms, BarCodeImageFormat.Png);
    byte[] qrBytes = ms.ToArray();

    // Example: write the bytes to an ASP.NET Core response
    // context.Response.ContentType = "image/png";
    // await context.Response.Body.WriteAsync(qrBytes);
}
```

此程式碼片段說明了 **how to export QR**，可在伺服器端端點直接回傳而不需寫入檔案系統。

## 常見陷阱與最佳實踐

| 問題 | 發生原因 | 解決方式 |
|-------|----------------|-----|
| 掃描器返回亂碼 | 負載含 Unicode 時未啟用 ECI | 設定 `QrEncodeMode = ECIEncoding` 並將 `QrECIEncoding = UTF8` |
| 圖像縮放後變模糊 | `XDimension.Pixels` 值過低 | 在儲存前提升像素尺寸（例如 `6` 或 `8`） |
| 檔案路徑拋出 `UnauthorizedAccessException` | 嘗試寫入應用程式可寫入目錄之外 | 使用相對路徑或 `%TEMP%` 資料夾 |
| PNG 檔案大小過大 | 模組尺寸過大且未壓縮 | 使用 `BarCodeImageFormat.Jpeg` 進行有損壓縮，或降低 `XDimension` |

### 專業提示

當您 **create QR barcode** 用於實體媒介列印時，請產生向量格式（`Svg`），讓印表機負責點陣化。向量圖像可無損縮放，確保 QR 在任何尺寸下皆可掃描。

## 後續步驟

* **Generate QR code image** 使用自訂顏色（`generator.Parameters.Barcode.ForeColor = Color.Blue;`）。
* 使用 `generator.Parameters.Barcode.QR.QrLogo` 在 QR 中心加入標誌。
* 使用相同的 `BarcodeGenerator` 類別探索其他條碼類型（DataMatrix、PDF417）。

掌握 **create QR barcode**、**generate QR code image**、**how to enable ECI** 與 **how to export QR** 後，您即可在任何 .NET 應用程式中嵌入穩健且支援多語言的 QR 代碼。

---

## 接下來該學什麼？

以下教學涵蓋與本指南緊密相關的主題，並以此為基礎。每個資源皆提供完整可執行的程式碼範例與逐步說明，協助您精通其他 API 功能，並在專案中探索替代實作方式。

- [如何使用 Aspose.Barcode 在 Python 中產生 QR 代碼圖像 – 完整指南](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)
- [如何使用 Aspose.BarCode 函式庫在 Java 中產生 QR 代碼](/barcode/english/java/barcode-rendering-techniques/)
- [如何在 C# 中建立 PDF417 條碼圖像 – 完整指南](/barcode/english/net/compact-pdf417-encoding/generate-pdf417-barcode-in-c-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}