---
category: general
date: 2026-11-30
description: 在 C# 中建立 QR 條碼並將其儲存為 PNG 圖片。了解如何產生 QR、產生微型 QR，以及使用 Aspose.BarCode 建立
  QR 圖片。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create QR barcode
- how to generate QR
- generate micro QR
- create QR image
language: zh-hant
lastmod: 2026-11-30
og_description: 在 C# 中建立 QR 條碼並儲存為 PNG 圖像。跟隨本一步一步指南，學習如何產生 QR、產生微型 QR 以及建立 QR 圖像。
og_image_alt: Screenshot of a generated QR barcode saved as a PNG file
og_title: 如何製作 QR 條碼並匯出為 PNG 圖片
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Create QR barcode in C# and save it as a PNG image. Learn how to generate
    QR, generate micro QR, and create QR image with Aspose.BarCode.
  headline: How to create QR barcode and export it as a PNG image
  type: TechArticle
- description: Create QR barcode in C# and save it as a PNG image. Learn how to generate
    QR, generate micro QR, and create QR image with Aspose.BarCode.
  name: How to create QR barcode and export it as a PNG image
  steps:
  - name: '**Validate input length** before assigning it to the generator. If the
      string exceeds the capacity of the chosen version, the library throws an exception.'
    text: '**Validate input length** before assigning it to the generator. If the
      string exceeds the capacity of the chosen version, the library throws an exception.'
  - name: '**Wrap the generation in a `try/catch` block** to surface meaningful errors
      (e.g., out‑of‑memory, invalid path).'
    text: '**Wrap the generation in a `try/catch` block** to surface meaningful errors
      (e.g., out‑of‑memory, invalid path).'
  - name: '**Cache the generator** if you need to produce many QR codes with the same
      settings; only the payload string needs to change.'
    text: '**Cache the generator** if you need to produce many QR codes with the same
      settings; only the payload string needs to change.'
  - name: '**Dispose of the generator** when done (it implements `IDisposable`) to
      free native resources:'
    text: '**Dispose of the generator** when done (it implements `IDisposable`) to
      free native resources:'
  type: HowTo
tags:
- QR code
- C#
- Aspose.BarCode
- barcode generation
title: 如何建立 QR 條碼並匯出為 PNG 圖像
url: /zh-hant/python-java/general/how-to-create-qr-barcode-and-export-it-as-a-png-image/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何建立 QR 條碼並匯出為 PNG 圖像

如果您需要在 .NET 應用程式中 **建立 QR 條碼**，本指南會精確說明 **如何產生 QR** 代碼、設定 **Micro QR** 版本，以及 **建立 QR 圖像** 檔案，這些檔案可用於報告、行動應用程式或列印材料。此解決方案適用於最新的 Aspose.BarCode for .NET (v23.9)，僅需少量 C# 程式碼。

完成本教學後，您將得到一個可直接使用的 PNG 檔案，內含編碼文字 “ASPOSE” 的 Micro QR (M4)。相同方法適用於任何字串、任何 QR 版本以及任何支援的圖像格式。

## 前置條件

| Requirement | Reason |
|-------------|--------|
| .NET 6.0 SDK 或更新版本 | 為 C# 專案提供執行環境。 |
| Visual Studio 2022（或任何支援 .NET 的 IDE） | 讓專案建立與除錯更為便利。 |
| Aspose.BarCode for .NET NuGet 套件 | 提供範例中使用的 `BarcodeGenerator` 類別。 |
| 目標資料夾的寫入權限 | `qrGenerator.Save(...)` 成功執行所必需的。 |

您可以使用以下 CLI 指令加入 NuGet 套件：

```bash
dotnet add package Aspose.BarCode
```

> **專業提示：** 若您在 CI/CD 流程中工作，請固定套件版本以避免意外的破壞性變更。

## 步驟 1：初始化 QR 條碼產生器

第一行會建立一個 `BarcodeGenerator` 實例，告訴它必須產生 QR 代碼（`EncodeTypes.QR`），且編碼的內容為字串 `"ASPOSE"`。

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

// Step 1 – create the QR barcode generator with the desired text
BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, "ASPOSE");
```

**為什麼這很重要：**  
`EncodeTypes.QR` 告訴函式庫使用 QR 符號。如果省略此參數，產生器會退回至預設（Code128），產生的圖像將無法作為 QR 代碼被掃描。

## 步驟 2：定義模組大小（像素尺寸）

QR 代碼由方形模組組成。`XDimension` 屬性控制每個模組佔用多少像素。將其設為 `4` 會產生 4 × 4 像素的模組，兼顧螢幕可讀性與檔案大小。

```csharp
// Step 2 – adjust the size of each QR module (pixel dimension)
qrGenerator.Parameters.Barcode.XDimension.Pixels = 4;
```

**為什麼這很重要：**  
如果模組尺寸過小（例如 1 像素），在低解析度顯示器上可能無法辨識。相反地，若模組過大（例如 10 像素），會使圖像尺寸膨脹卻未帶來實質好處。

## 步驟 3：選擇所需的 Micro QR 版本

Micro QR 代碼有四個版本（M1‑M4）。M4 版可儲存最多 35 個數字字元或 21 個英數字元，非常適合短識別碼。以下程式碼會強制產生器使用 **Micro QR 版本 M4**。

```csharp
// Step 3 – select the specific Micro QR version (M4) to control data capacity
qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.VersionM4;
```

**為什麼這很重要：**  
若未明確設定版本，函式庫會自動挑選最小能容納資料的版本。對於需要確定版面配置——尤其是當您需要已知的模組數量以對齊其他圖形時——指定 `VersionM4` 可保證每次產生相同的尺寸。

## 步驟 4：將條碼儲存為 PNG 圖像

最後一步將產生的 QR 代碼寫入磁碟。PNG 為無損格式，可保留可靠掃描所需的清晰邊緣。

```csharp
// Step 4 – save the generated QR code as a PNG image
qrGenerator.Save("YOUR_DIRECTORY/QRVersionM4.png", BarCodeImageFormat.Png);
```

> **重要提示：** 請將 `YOUR_DIRECTORY` 替換為執行程式的機器上已存在的絕對或相對路徑。若資料夾不存在，`Save` 方法會拋出 `DirectoryNotFoundException`。

### 預期輸出

程式執行後，您會在目標資料夾中看到名為 **QRVersionM4.png** 的檔案。使用任何圖像檢視器開啟，即可看到乾淨的 Micro QR (M4) 編碼文字 “ASPOSE”。使用智慧手機的 QR 讀取器掃描此圖像，會回傳相同的文字。

![Aspose.BarCode 產生的 QR 代碼，顯示文字 “ASPOSE”。圖像已儲存為 PNG 檔案.](/images/qr-version-m4.png){: .center width="250"}

*圖像替代文字（供 SEO 與可及性使用）：* **使用 Aspose.BarCode 產生的 QR 條碼，示範如何建立 QR 條碼並將其儲存為 PNG 圖像**。

## 完整、可執行的範例

以下是一個獨立的主控台應用程式，將四個步驟整合在一起。將程式碼複製到新的 `Program.cs` 檔案，還原 NuGet 套件，然後執行。

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

namespace QrBarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // 1️⃣ Create the QR barcode generator with the desired text
            BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, "ASPOSE");

            // 2️⃣ Adjust the size of each QR module (pixel dimension)
            qrGenerator.Parameters.Barcode.XDimension.Pixels = 4;

            // 3️⃣ Select the specific Micro QR version (M4) to control data capacity
            qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.VersionM4;

            // 4️⃣ Save the generated QR code as a PNG image
            string outputPath = "QRVersionM4.png";
            qrGenerator.Save(outputPath, BarCodeImageFormat.Png);

            Console.WriteLine($"QR barcode saved to {outputPath}");
        }
    }
}
```

**完整範例說明**

* `using` 陳述式匯入 Aspose.BarCode 命名空間。
* 所有設定皆透過 `Parameters` 屬性完成，該屬性彙總條碼相關設定。
* `Save` 方法接受兩個參數：檔名（含路徑）以及目標圖像格式（`BarCodeImageFormat.Png`）。

執行程式會輸出：

```
QR barcode saved to QRVersionM4.png
```

並在與可執行檔相同的資料夾中建立圖像檔案。

## 處理常見變化

| Situation | What to change | Reason |
|-----------|----------------|--------|
| **不同的載荷** | 將 `"ASPOSE"` 替換為任意 UTF‑8 字串（例如 `"https://example.com"`）。 | QR 代碼可編碼 URL、聯絡資訊或任何短文字。 |
| **較大的 QR 版本** | 設定 `qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.Version7;`（或任何非 Micro 版本）。 | 當資料超出 Micro QR 容量時需要。 |
| **更高解析度** | 將 `XDimension.Pixels` 增加至 `6` 或 `8`。 | 於大型表面列印時，每個模組需清晰可見。 |
| **不同的圖像格式** | 使用 `BarCodeImageFormat.Jpeg` 或 `BarCodeImageFormat.Bmp`。 | JPEG 可減少網路使用的檔案大小，BMP 可能為舊系統所需。 |
| **透明背景** | 設定 `qrGenerator.Parameters.Barcode.BackgroundColor = Color.Transparent;`。 | 允許 QR 代碼置於有色 UI 元素上而不會出現白色方框。 |

### 邊緣情況考量

* **目錄權限：** 若應用程式在受限的服務帳號下執行，請確保目標資料夾具備寫入權限。
* **Unicode 字元：** Aspose.BarCode 支援 UTF‑8，但某些較舊的掃描器可能無法處理特定文字。請以目標掃描硬體進行測試。
* **版本自動選擇：** 當省略 `QrVersion` 設定時，函式庫會挑選最小可容納的版本。此方式對動態資料便利，但最終圖像尺寸可能不易預測。

## 生產環境程式碼的最佳實踐

1. **驗證輸入長度** 在將字串指派給產生器之前。若字串超出所選版本的容量，函式庫會拋出例外。
2. **將產生過程包在 `try/catch` 區塊** 內，以顯示有意義的錯誤（例如記憶體不足、路徑無效）。
3. **快取產生器** 若需大量產生相同設定的 QR 代碼；僅需變更載荷字串。
4. **使用完畢後釋放產生器**（它實作 `IDisposable`）以釋放原生資源：

   ```csharp
   using (BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, data))
   {
       // configuration and Save calls
   }
   ```

## 結論

您現在已了解如何 **建立 QR 條碼**、控制其大小、選擇 **Micro QR** 版本，以及在 C# 中 **建立 QR 圖像** 檔案。遵循這四個步驟——初始化、模組尺寸設定、版本選擇與儲存——即可在應用程式需要的任何地方嵌入 QR 代碼，無論是電子郵件附件或螢幕覆蓋層。

接下來，您可以探索相關主題，例如 **如何產生具有不同錯誤更正等級的 QR** 代碼、在 QR 符號中嵌入標誌，或從 CSV 清單批次產生 QR 圖像。這些皆以本指南的基礎為出發點，並可使用相同的 Aspose.BarCode API 實作。

歡迎嘗試更大的模組、其他格式或動態資料來源。如有任何問題，Aspose.BarCode 文件與社群論壇提供詳細範例與故障排除技巧。祝開發愉快！

## 接下來該學什麼？

以下教學涵蓋與本指南緊密相關的主題，並以此為基礎。每個資源皆包含完整可執行的程式碼範例與逐步說明，協助您精通其他 API 功能，並在專案中探索替代實作方式。

- [如何使用 Aspose.Barcode 建立條碼圖像 – 步驟說明指南](/barcode/english/python-java/general/how-to-create-barcode-image-with-aspose-barcode-step-by-step/)
- [在 C# 中使用 Aspose.BarCode 建立條碼圖像並儲存為 PNG 格式](/barcode/english/net/one-dimensional-barcode-types/create-barcode-image-and-save-png-format-in-c/)
- [如何建立 micro pdf417 條碼並在 C# 中產生 PNG](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-and-generate-png-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}