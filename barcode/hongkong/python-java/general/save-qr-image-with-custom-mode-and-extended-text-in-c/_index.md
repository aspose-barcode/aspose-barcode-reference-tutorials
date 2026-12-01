---
category: general
date: 2026-11-30
description: 在 C# 中透過設定 QR 模式、客製化條碼，並以 UTF‑8 文字建立擴充 QR 代碼，以儲存 QR 圖像。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- save QR image
- how set QR mode
- how customize QR
- create extended QR code
- how to add UTF8
language: zh-hant
lastmod: 2026-11-30
og_description: 在 C# 中透過設定 QR 模式、客製化條碼，並加入 UTF‑8 文字，儲存 QR 圖片，以產生擴充 QR 碼。
og_image_alt: Screenshot showing a saved QR image generated with custom mode and extended
  text
og_title: 在 C# 中以自訂模式儲存 QR 圖片
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Save QR image in C# by setting QR mode, customizing the barcode, and
    creating an extended QR code with UTF‑8 text.
  headline: Save QR image with custom mode and extended text in C#
  type: TechArticle
- description: Save QR image in C# by setting QR mode, customizing the barcode, and
    creating an extended QR code with UTF‑8 text.
  name: Save QR image with custom mode and extended text in C#
  steps:
  - name: Prerequisites
    text: '- .NET 6.0 or later (the sample targets .NET 6) - Aspose.BarCode for .NET
      NuGet package (`Install-Package Aspose.BarCode`) - An IDE or editor of your
      choice (Visual Studio, VS Code, Rider, etc.)'
  - name: Full source code
    text: '```csharp using System; using Aspose.BarCode.Generation; using Aspose.BarCode.Encoding;'
  - name: How to set QR mode for extended codetext
    text: 'The QR specification defines several encoding modes (Numeric, Alphanumeric,
      Byte, Kanji). When you need to mix character sets, you must enable the **ExtendedCodetext**
      mode:'
  - name: How to customize QR appearance
    text: 'Customizing a QR code is more than just changing its size. You can control:'
  - name: Create extended QR code with multiple encodings
    text: 'The `QrExtCodetextBuilder` abstracts the low‑level ECI syntax. Each call
      to `AddECICodetext` creates a segment:'
  - name: How to add UTF‑8 text to a QR code
    text: 'Adding UTF‑8 is a single line:'
  - name: Verify that the image was saved
    text: 'After running the program, you should see a file named `QrEncodeModeExtendedCodetext.png`
      in the execution directory. Opening the file reveals a QR symbol with three
      distinct text blocks encoded inside it. Scanning the code with a modern QR reader
      displays:'
  type: HowTo
tags:
- QR code
- C#
- Aspose.BarCode
- barcode generation
title: 在 C# 中以自訂模式與擴充文字儲存 QR 圖像
url: /zh-hant/python-java/general/save-qr-image-with-custom-mode-and-extended-text-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 使用自訂模式與擴充文字儲存 QR 圖片於 C#

如果您需要在控制編碼模式的同時 **儲存 QR 圖片**，本指南將逐步說明如何操作。您將學習如何設定 QR 模式、客製化條碼外觀，以及建立混合多種字元集（包括 UTF‑8 文字）的擴充 QR 代碼。

產生包含不同編碼的 QR 代碼在您想要在單一符號中嵌入多語言資料時非常有用。以下範例使用 Aspose.BarCode for .NET 函式庫，但概念同樣適用於任何支援擴充 codetext 的 QR 產生 API。

## 儲存 QR 圖片 – 步驟說明指南

以下各節將逐一說明每個必要動作。所有程式碼片段皆為完整且可直接執行的範例。

### 前置條件

- .NET 6.0 或更新版本（範例目標為 .NET 6）
- Aspose.BarCode for .NET NuGet 套件（`Install-Package Aspose.BarCode`）
- 您選擇的 IDE 或編輯器（Visual Studio、VS Code、Rider 等）

### 完整原始碼

```csharp
using System;
using Aspose.BarCode.Generation;
using Aspose.BarCode.Encoding;

namespace QRCodeDemo
{
    class Program
    {
        static void Main()
        {
            // Step 1: Build an extended codetext that mixes several encodings
            QrExtCodetextBuilder qrBuilder = new QrExtCodetextBuilder();

            // Add an ECI segment for Windows‑1251 (Cyrillic) text
            qrBuilder.AddECICodetext(ECIEncodings.Win1251, "Aspose");

            // Add an ECI segment for UTF‑8 text – this answers the “how to add UTF8” question
            qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");

            // Add an ECI segment for UTF‑16BE text
            qrBuilder.AddECICodetext(ECIEncodings.UTF16BE, "を行く");

            // Append plain (non‑ECI) text at the end of the QR code
            qrBuilder.AddPlainCodetext("!!!");

            // Step 2: Create a QR barcode generator using the extended codetext
            BarcodeGenerator generator = new BarcodeGenerator(
                EncodeTypes.QR,
                qrBuilder.GetExtendedCodetext()
            );

            // Step 3: Configure the QR mode – this shows “how set QR mode”
            generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ExtendedCodetext;

            // Step 4: Customize visual appearance – this demonstrates “how customize QR”
            generator.Parameters.Barcode.XDimension.Pixels = 4; // size of a single module
            generator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "ExtendedCodetext mode";

            // Step 5: Save the generated QR code image – the core “save QR image” operation
            string outputPath = "QrEncodeModeExtendedCodetext.png";
            generator.Save(outputPath, BarCodeImageFormat.Png);

            Console.WriteLine($"QR code saved to {outputPath}");
        }
    }
}
```

**程式功能說明**

1. **建立擴充 QR 代碼文字的建構器** – `QrExtCodetextBuilder` 允許您串接多個 ECI（Extended Channel Interpretations）段落。  
2. **加入 ECIs** 以支援 Windows‑1251、UTF‑8 與 UTF‑16BE，示範如何在其他編碼中 **加入 UTF8** 文字。  
3. **附加純文字**（`"!!!"`），此類文字不需要 ECI 標記。  
4. **實例化 `BarcodeGenerator`**，使用 `EncodeTypes.QR` 與組合後的 codetext。  
5. **設定 QR 編碼模式** 為 `ExtendedCodetext`，說明 **如何設定 QR 模式**。  
6. **客製化條碼** – 像素大小與可讀顯示文字示範 **如何客製化 QR**。  
7. **將 QR 圖片** 儲存為 PNG 檔案，完成 **儲存 QR 圖片** 的主要目標。

### 如何為擴充 codetext 設定 QR 模式

QR 規格定義了多種編碼模式（Numeric、Alphanumeric、Byte、Kanji）。當需要混合字元集時，必須啟用 **ExtendedCodetext** 模式：

```csharp
generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ExtendedCodetext;
```

設定此屬性會告訴產生器遵循您使用 `QrExtCodetextBuilder` 加入的 ECI 標記。若未啟用此模式，函式庫會將整個字串視為單一位元組序列，導致原本的多語言排版遺失。

### 如何客製化 QR 外觀

客製化 QR 代碼不僅僅是改變大小，您還可以控制：

| 屬性                                 | 效果                                 |
|--------------------------------------|--------------------------------------|
| `XDimension.Pixels`                  | 單一 QR 模組（像素）的寬度            |
| `CodeTextParameters.TwoDDisplayText`| QR 符號下方顯示的文字                |
| `BarCodeColor` (optional)            | 條碼前景色（可選）                    |
| `BackgroundColor` (optional)         | 背景填充色（可選）                    |

程式碼範例：

```csharp
generator.Parameters.Barcode.XDimension.Pixels = 4;
generator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "ExtendedCodetext mode";
```

這些設定讓您得到既可掃描又符合 UI 美感的 QR 代碼。

### 建立包含多種編碼的擴充 QR 代碼

`QrExtCodetextBuilder` 抽象化了低階的 ECI 語法。每次呼叫 `AddECICodetext` 都會產生一個段落：

```csharp
qrBuilder.AddECICodetext(ECIEncodings.Win1251, "Aspose");
qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");
qrBuilder.AddECICodetext(ECIEncodings.UTF16BE, "を行く");
```

- **Win1251** – 適用於西里爾字母腳本。  
- **UTF‑8** – 覆蓋大多數現代語言，這也是為何常被問到 **如何加入 UTF8**。  
- **UTF‑16BE** – 某些東亞字符所需。

當呼叫 `GetExtendedCodetext()` 時，建構器會回傳一個包含適當 ECI 標記的單一字串。QR 產生器隨即依您定義的方式嵌入每個段落。

### 如何在 QR 代碼中加入 UTF‑8 文字

加入 UTF‑8 只需一行程式碼：

```csharp
qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");
```

因為 QR 產生器已處於 **ExtendedCodetext** 模式，UTF‑8 段落會使用正確的 ECI 識別碼（26）編碼。這確保支援 ECI 的掃描器能正確解譯文字。

### 驗證圖片是否已儲存

執行程式後，您應該會在執行目錄看到名為 `QrEncodeModeExtendedCodetext.png` 的檔案。開啟該檔案會看到一個 QR 符號，內含三個不同的文字區塊。使用現代 QR 讀取器掃描後會顯示：

```
Aspose
常に先
を行く!!!
```

若找不到檔案，請再次確認應用程式對目標資料夾具有寫入權限。

## 常見陷阱與專業提示

- **不要忘記設定 `QrEncodeMode`** – 若未設定，ECI 標記會被忽略，QR 會變成普通的位元組串流。  
- **像素大小很重要** – 小於 2 px 的值可能導致在低解析度顯示器上無法辨識符號。  
- **UTF‑8 與 UTF‑16** – 除非有特定需求，否則建議使用 UTF‑8，因為 UTF‑8 產生的 QR 符號較小。  
- **測試** – 必須使用至少兩個不同的掃描應用程式（例如 Android 相機、ZXing）測試產生的 QR 代碼，以確認所有 ECI 段落皆正確解譯。

## 結論

您現在已掌握在控制 QR 模式、客製化視覺屬性，同時建立混合多種字元編碼的 **擴充 QR 代碼**（包括 **如何加入 UTF8** 文字）的完整流程。完整範例示範了從建構擴充 codetext 到持久化最終 PNG 檔案的每一步。

接下來您可以探索：

- 加入錯誤更正等級（`generator.Parameters.Barcode.QR.ErrorLevel`）  
- 在 QR 符號內嵌入標誌或圖片  
- 使用類似的擴充文字技術產生其他 2‑D 條碼（DataMatrix、Aztec）

隨意嘗試不同的 ECI、模組大小與顏色，以符合您應用程式的品牌風格。祝開發順利！

## 接下來該學什麼？

以下教學與本指南所示技術密切相關，提供完整的程式碼範例與逐步說明，協助您掌握更多 API 功能並在專案中探索其他實作方式。

- [如何將條碼儲存為圖片 – 完整 C# 教學](/barcode/english/net/compact-pdf417-encoding/how-to-save-barcode-as-an-image-complete-c-guide/)
- [在 C# 中使用 Aspose.BarCode 建立條碼圖片並儲存為 PNG 格式](/barcode/english/net/one-dimensional-barcode-types/create-barcode-image-and-save-png-format-in-c/)
- [如何使用 Aspose.Barcode 於 Python 產生 QR 代碼圖片 – 完整指南](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}