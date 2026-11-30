---
category: general
date: 2026-11-30
description: Barcode Generator QR Bytes 教學示範如何使用 Aspose.BarCode 於 C# 中編碼原始位元組資料，並自訂
  QR Code 大小。一步一步學習。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- barcode generator qr bytes
- customize qr code size
language: zh-hant
lastmod: 2026-11-30
og_description: 條碼產生器 QR 位元組教學說明編碼原始位元組與使用 Aspose.BarCode 自訂 QR 碼大小。請參考完整的 C# 範例。
og_image_alt: barcode generator QR bytes example showing a generated QR code in C#
og_title: C# 中的條碼產生器 QR 位元組 – 完整指南
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: barcode generator qr bytes tutorial shows how to encode raw byte data
    and customize QR code size using Aspose.BarCode in C#. Learn step‑by‑step.
  headline: How to use barcode generator QR bytes in C#
  type: TechArticle
- description: barcode generator qr bytes tutorial shows how to encode raw byte data
    and customize QR code size using Aspose.BarCode in C#. Learn step‑by‑step.
  name: How to use barcode generator QR bytes in C#
  steps:
  - name: '**Define raw bytes** – The `rawBytes` array contains the exact byte values
      you want the QR code to represent. Using the *bytes* mode ensures no character‑set
      conversion alters the data.'
    text: '**Define raw bytes** – The `rawBytes` array contains the exact byte values
      you want the QR code to represent. Using the *bytes* mode ensures no character‑set
      conversion alters the data.'
  - name: '**Convert to a string** – Aspose.BarCode expects a `string` input. The
      `StringBuilder` loop casts each byte to a `char` and builds the string without
      changing the underlying values.'
    text: '**Convert to a string** – Aspose.BarCode expects a `string` input. The
      `StringBuilder` loop casts each byte to a `char` and builds the string without
      changing the underlying values.'
  - name: '**Instantiate `BarcodeGenerator`** – The constructor receives `EncodeTypes.QR`
      to indicate a QR barcode and the `dataToEncode` string.'
    text: '**Instantiate `BarcodeGenerator`** – The constructor receives `EncodeTypes.QR`
      to indicate a QR barcode and the `dataToEncode` string.'
  - name: '**Customize QR code size** – `XDimension.Pixels` controls how many pixels
      each QR module occupies. Increasing this value makes the QR code larger and
      easier to scan on low‑resolution displays. The default is 2 pixels; setting
      it to 4 pixels doubles the overall size.'
    text: '**Customize QR code size** – `XDimension.Pixels` controls how many pixels
      each QR module occupies. Increasing this value makes the QR code larger and
      easier to scan on low‑resolution displays. The default is 2 pixels; setting
      it to 4 pixels doubles the overall size.'
  - name: '**Set encode mode to Bytes** – `QrEncodeMode.Bytes` tells the generator
      to treat the input as raw bytes rather than trying to interpret it as text or
      numeric data.'
    text: '**Set encode mode to Bytes** – `QrEncodeMode.Bytes` tells the generator
      to treat the input as raw bytes rather than trying to interpret it as text or
      numeric data.'
  - name: '**Add a label** – `TwoDDisplayText` places a human‑readable caption underneath
      the QR symbol, which can be useful for debugging or user interfaces.'
    text: '**Add a label** – `TwoDDisplayText` places a human‑readable caption underneath
      the QR symbol, which can be useful for debugging or user interfaces.'
  - name: '**Save as PNG** – The `Save` method writes the QR code to a file. You can
      change the format to `Jpeg`, `Bmp`, or `Svg` by using a different `BarCodeImageFormat`
      value.'
    text: '**Save as PNG** – The `Save` method writes the QR code to a file. You can
      change the format to `Jpeg`, `Bmp`, or `Svg` by using a different `BarCodeImageFormat`
      value.'
  type: HowTo
- questions:
  - answer: The generator will produce a QR code that encodes an empty string. Scanners
      return no data, which is a valid outcome. You may want to validate the input
      before creating the barcode.
    question: What if the byte array is empty?
  - answer: QR codes support mixed modes, but when you set `QrEncodeMode.Bytes`, the
      library treats the entire payload as raw bytes. To mix, keep the mode at `Auto`
      and let the library decide.
    question: Can I combine bytes with text?
  - answer: Use `qrGenerator.Parameters.Barcode.QR.ErrorLevel = QRCorrectionLevel.High;`
      (or `Medium`, `Quartile`, `Low`). Higher correction levels increase resilience
      to damage but reduce data capacity.
    question: How do I change the error‑correction level?
  - answer: No. Replace `BarCodeImageFormat.Png` with `Jpeg`, `Bmp`, or `Svg` depending
      on your downstream requirements.
    question: Is the PNG format mandatory?
  type: FAQPage
tags:
- QR code
- barcode
- C#
title: 如何在 C# 中使用條碼產生器的 QR 位元組
url: /zh-hant/python-java/general/how-to-use-barcode-generator-qr-bytes-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何在 C# 中使用 barcode generator QR bytes

如果您需要在 QR 條碼中處理原始位元組資料，**barcode generator QR bytes** 方法讓您能精確編碼您提供的內容。本教學將帶您一步步建立來自位元組陣列的 QR Code，並在 C# 中**自訂 QR Code 大小**。

您將學習如何準備位元組負載、設定產生器、調整模組尺寸，並將結果儲存為影像。本指南假設您已安裝 Aspose.BarCode for .NET 程式庫，且具備 C# 語法的基本了解。

## 您需要的環境

- .NET 6.0 或更新版本（此程式碼亦可於 .NET Framework 4.6+ 執行）
- Aspose.BarCode for .NET（NuGet 套件 `Aspose.BarCode`）
- 任何支援 C# 的 IDE（Visual Studio、Rider、VS Code 等）

具備上述前置條件即可確保範例能順利編譯，無需額外設定。

## 如何在 C# 中使用 barcode generator QR bytes

以下是一個完整且可執行的程式，示範 **barcode generator QR bytes** 工作流程，並說明如何**自訂 QR Code 大小**。

```csharp
using System;
using System.Text;
using Aspose.BarCode.Generation;

namespace QrBytesExample
{
    class Program
    {
        static void Main()
        {
            // Step 1: Define the raw data to encode (bytes mode)
            byte[] rawBytes = { 0xFF, 0xFE, 0xFD, 0xFC, 0xFB, 0xFA, 0xF9 };

            // Step 2: Convert the byte array to a string that the generator can consume
            StringBuilder sb = new StringBuilder();
            foreach (byte b in rawBytes)
                sb.Append((char)b);
            string dataToEncode = sb.ToString();

            // Step 3: Create a QR barcode generator with the prepared data
            BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, dataToEncode);

            // Step 4: Adjust the size of the QR modules (pixels per module)
            // This is where we **customize QR code size**.
            qrGenerator.Parameters.Barcode.XDimension.Pixels = 4; // 4 pixels per module

            // Step 5: Set the encoding mode to Bytes so the raw byte values are used directly
            qrGenerator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.Bytes;

            // Step 6: Provide a human‑readable label that will appear below the QR code
            qrGenerator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "Bytes mode";

            // Step 7: Save the generated QR code as a PNG image
            qrGenerator.Save("QrEncodeModeBytes.png", BarCodeImageFormat.Png);

            Console.WriteLine("QR code generated successfully: QrEncodeModeBytes.png");
        }
    }
}
```

### 各步驟說明

1. **定義原始位元組** – `rawBytes` 陣列包含您希望 QR Code 表示的精確位元組值。使用 *bytes* 模式可確保不會因字元集轉換而更改資料。

2. **轉換為字串** – Aspose.BarCode 需要 `string` 輸入。`StringBuilder` 迴圈將每個位元組轉型為 `char`，並在不改變底層值的前提下組成字串。

3. **實例化 `BarcodeGenerator`** – 建構子接收 `EncodeTypes.QR` 以指示 QR 條碼，並傳入 `dataToEncode` 字串。

4. **自訂 QR Code 大小** – `XDimension.Pixels` 控制每個 QR 模組佔用的像素數。提升此數值會使 QR Code 變大，於低解析度螢幕上更易掃描。預設為 2 像素；設定為 4 像素則會使整體尺寸加倍。

5. **設定編碼模式為 Bytes** – `QrEncodeMode.Bytes` 告訴產生器將輸入視為原始位元組，而非嘗試解讀為文字或數字資料。

6. **加入標籤** – `TwoDDisplayText` 會在 QR 符號下方放置可供人類閱讀的說明文字，對除錯或使用者介面皆有幫助。

7. **儲存為 PNG** – `Save` 方法將 QR Code 寫入檔案。您可透過不同的 `BarCodeImageFormat` 值改為 `Jpeg`、`Bmp` 或 `Svg`。

#### 預期輸出

執行程式後會在專案的輸出資料夾產生名為 **QrEncodeModeBytes.png** 的檔案。該影像包含一個 QR Code，掃描後會回傳原始位元組序列。說明文字 “Bytes mode” 會顯示於符號下方。

![barcode generator QR bytes 範例](images/qr-example.png){: .align-center alt="barcode generator QR bytes 範例"}

## 使用 XDimension 自訂 QR Code 大小

QR Code 的大小由兩個因素決定：

| 因素                           | 調整方式                                      |
|--------------------------------|-----------------------------------------------|
| **模組像素大小**                | `qrGenerator.Parameters.Barcode.XDimension.Pixels = <int>` |
| **整體影像尺寸**                | 使用 `qrGenerator.Save(..., BarCodeImageFormat.Png, new Size(width, height))`（可選） |

將 `Pixels` 從預設的 **2** 提升至 **4**（如範例所示）會使 QR 矩陣的寬度與高度加倍。若需 QR Code 符合特定列印區域，可在 **2** 至 **10** 之間嘗試不同數值。較大的數值可提升螢幕上的可讀性，但會增加檔案大小。

**小技巧：** 若您打算將 QR Code 嵌入 PDF 或列印於標籤上，請將 `Pixels` 設為符合目標 DPI 的數值。對於 300 DPI 列印，像素大小 **6** 或 **8** 通常可得到清晰的效果。

## 處理邊緣情況與常見問題

- **如果位元組陣列為空會怎樣？**  
  產生器會產生編碼空字串的 QR Code。掃描器不會回傳資料，這是一種有效的結果。您可能需要在建立條碼前驗證輸入。

- **我可以將位元組與文字混合嗎？**  
  QR Code 支援混合模式，但若設定 `QrEncodeMode.Bytes`，程式庫會將整個負載視為原始位元組。若要混合，請將模式保留為 `Auto`，讓程式庫自行判斷。

- **如何變更錯誤更正等級？**  
  使用 `qrGenerator.Parameters.Barcode.QR.ErrorLevel = QRCorrectionLevel.High;`（或 `Medium`、`Quartile`、`Low`）。較高的更正等級可提升對損壞的容忍度，但會降低資料容量。

- **PNG 格式是必須的嗎？**  
  不需要。可依需求將 `BarCodeImageFormat.Png` 替換為 `Jpeg`、`Bmp` 或 `Svg`。

## 完整程式碼清單

為了方便起見，以下提供完整程式碼於同一區塊。將其複製到新的 Console 專案，加入 Aspose.BarCode NuGet 套件，即可執行。

```csharp
using System;
using System.Text;
using Aspose.BarCode.Generation;

namespace QrBytesExample
{
    class Program
    {
        static void Main()
        {
            byte[] rawBytes = { 0xFF, 0xFE, 0xFD, 0xFC, 0xFB, 0xFA, 0xF9 };
            StringBuilder sb = new StringBuilder();
            foreach (byte b in rawBytes)
                sb.Append((char)b);
            string dataToEncode = sb.ToString();

            BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, dataToEncode);
            qrGenerator.Parameters.Barcode.XDimension.Pixels = 4;
            qrGenerator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.Bytes;
            qrGenerator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "Bytes mode";
            qrGenerator.Save("QrEncodeModeBytes.png", BarCodeImageFormat.Png);

            Console.WriteLine("QR code generated successfully: QrEncodeModeBytes.png");
        }
    }
}
```

## 結論

您現在已擁有完整的 **barcode generator QR bytes** 解決方案，可編碼原始位元組資料，並透過 `XDimension.Pixels` 屬性**自訂 QR Code 大小**。透過調整像素大小以及（可選的）錯誤更正等級，您可以產生符合視覺與

## 接下來您應該學習什麼？

以下教學涵蓋與本指南緊密相關的主題，並在此基礎上延伸。每個資源皆提供完整可執行的程式碼範例與逐步說明，協助您精通更多 API 功能，並在專案中探索其他實作方式。

- [如何使用 Barcode Generator .NET 編碼 Aztec 位元組](/barcode/english/net/aztec-barcode-encoding/aztec-bytes-encoding/)
- [如何在 C# 中使用 Aspose 條碼產生自訂條碼大小](/barcode/english/python-java/general/how-to-use-aspose-barcode-generation-to-customize-barcode-si/)
- [條碼產生器教學：建立與自訂條碼](/barcode/english/python-java/general/barcode-generator-tutorial-create-and-customize-barcodes/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}