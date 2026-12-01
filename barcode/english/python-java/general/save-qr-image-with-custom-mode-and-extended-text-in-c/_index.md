---
category: general
date: 2026-11-30
description: Save QR image in C# by setting QR mode, customizing the barcode, and
  creating an extended QR code with UTF‑8 text.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- save QR image
- how set QR mode
- how customize QR
- create extended QR code
- how to add UTF8
language: en
lastmod: 2026-11-30
og_description: Save QR image in C# by setting QR mode, customizing the barcode, and
  adding UTF‑8 text to create an extended QR code.
og_image_alt: Screenshot showing a saved QR image generated with custom mode and extended
  text
og_title: Save QR image with custom mode in C#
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
title: Save QR image with custom mode and extended text in C#
url: /python-java/general/save-qr-image-with-custom-mode-and-extended-text-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Save QR image with custom mode and extended text in C#

If you need to **save QR image** while controlling the encoding mode, this guide shows you exactly how to do it. You’ll learn how to set QR mode, customize the barcode’s appearance, and create an extended QR code that mixes several character sets—including UTF‑8 text.

Generating a QR code that contains different encodings is useful when you want to embed multilingual data in a single symbol. The example below uses the Aspose.BarCode for .NET library, but the concepts apply to any QR‑generation API that supports extended codetext.

## Save QR image – step‑by‑step guide

The following sections walk you through each required action. Every code snippet is complete and ready to run.

### Prerequisites

- .NET 6.0 or later (the sample targets .NET 6)
- Aspose.BarCode for .NET NuGet package (`Install-Package Aspose.BarCode`)
- An IDE or editor of your choice (Visual Studio, VS Code, Rider, etc.)

### Full source code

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

**What the program does**

1. **Create a builder for extended QR code text** – the `QrExtCodetextBuilder` lets you concatenate multiple ECI (Extended Channel Interpretations) segments.
2. **Add ECIs** for Windows‑1251, UTF‑8, and UTF‑16BE, showing exactly **how to add UTF8** text alongside other encodings.
3. **Append plain text** (`"!!!"`) that does not need an ECI marker.
4. **Instantiate `BarcodeGenerator`** with `EncodeTypes.QR` and the combined codetext.
5. **Set the QR encoding mode** to `ExtendedCodetext`, answering **how set QR mode**.
6. **Customize the barcode** – pixel size and human‑readable display text illustrate **how customize QR**.
7. **Save the QR image** as a PNG file, fulfilling the primary goal of **save QR image**.

### How to set QR mode for extended codetext

The QR specification defines several encoding modes (Numeric, Alphanumeric, Byte, Kanji). When you need to mix character sets, you must enable the **ExtendedCodetext** mode:

```csharp
generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ExtendedCodetext;
```

Setting this property tells the generator to respect the ECI markers you added with `QrExtCodetextBuilder`. Without this mode, the library would treat the whole string as a single byte sequence, losing the intended multilingual layout.

### How to customize QR appearance

Customizing a QR code is more than just changing its size. You can control:

| Property                              | Effect |
|---------------------------------------|--------|
| `XDimension.Pixels`                   | Width of a single QR module (pixel) |
| `CodeTextParameters.TwoDDisplayText` | Text shown under the QR symbol |
| `BarCodeColor` (optional)            | Foreground color of the bars |
| `BackgroundColor` (optional)         | Background fill color |

Example from the code:

```csharp
generator.Parameters.Barcode.XDimension.Pixels = 4;
generator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "ExtendedCodetext mode";
```

These settings give you a QR code that is both scannable and aesthetically aligned with your UI.

### Create extended QR code with multiple encodings

The `QrExtCodetextBuilder` abstracts the low‑level ECI syntax. Each call to `AddECICodetext` creates a segment:

```csharp
qrBuilder.AddECICodetext(ECIEncodings.Win1251, "Aspose");
qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");
qrBuilder.AddECICodetext(ECIEncodings.UTF16BE, "を行く");
```

- **Win1251** – useful for Cyrillic scripts.
- **UTF‑8** – covers most modern languages, which is why you often ask **how to add UTF8**.
- **UTF‑16BE** – required for certain East‑Asian characters.

When `GetExtendedCodetext()` is called, the builder returns a single string that contains the appropriate ECI markers. The QR generator then embeds each segment exactly as you defined it.

### How to add UTF‑8 text to a QR code

Adding UTF‑8 is a single line:

```csharp
qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");
```

Because the QR generator is already in **ExtendedCodetext** mode, the UTF‑8 segment is encoded using the correct ECI identifier (26). This ensures scanners that understand ECIs will decode the text correctly.

### Verify that the image was saved

After running the program, you should see a file named `QrEncodeModeExtendedCodetext.png` in the execution directory. Opening the file reveals a QR symbol with three distinct text blocks encoded inside it. Scanning the code with a modern QR reader displays:

```
Aspose
常に先
を行く!!!
```

If the file is missing, double‑check that the application has write permission to the target folder.

## Common pitfalls and pro tips

- **Do not forget to set `QrEncodeMode`** – without this, the ECI markers are ignored and the QR becomes a plain byte stream.
- **Pixel size matters** – a value lower than 2 px can make the symbol unreadable on low‑resolution displays.
- **UTF‑8 vs UTF‑16** – choose UTF‑8 unless you have a specific requirement for UTF‑16, because UTF‑8 produces a smaller QR symbol.
- **Testing** – always test the generated QR code with at least two different scanner apps (e.g., Android Camera, ZXing) to confirm that all ECI segments are interpreted correctly.

## Conclusion

You now know how to **save QR image** while controlling the QR mode, customizing visual properties, and building an **extended QR code** that mixes several character encodings—including **how to add UTF8** text. The complete example demonstrates every step from building the extended codetext to persisting the final PNG file.

From here you can explore:

- Adding error‑correction levels (`generator.Parameters.Barcode.QR.ErrorLevel`)
- Embedding logos or images inside the QR symbol
- Generating other 2‑D barcodes (DataMatrix, Aztec) with similar extended‑text techniques

Feel free to experiment with different ECIs, module sizes, and colors to match your application’s branding. Happy coding!


## What Should You Learn Next?


The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step-by-step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [How to save barcode as an image – complete C# guide](/barcode/english/net/compact-pdf417-encoding/how-to-save-barcode-as-an-image-complete-c-guide/)
- [Create barcode image and save PNG format in C# with Aspose.BarCode](/barcode/english/net/one-dimensional-barcode-types/create-barcode-image-and-save-png-format-in-c/)
- [How to Generate QR Code Image in Python with Aspose.Barcode – Full Guide](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}