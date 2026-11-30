---
category: general
date: 2026-11-30
description: barcode generator qr bytes tutorial shows how to encode raw byte data
  and customize QR code size using Aspose.BarCode in C#. Learn step‑by‑step.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- barcode generator qr bytes
- customize qr code size
language: en
lastmod: 2026-11-30
og_description: barcode generator qr bytes tutorial explains encoding raw bytes and
  customizing QR code size with Aspose.BarCode. Follow the complete C# example.
og_image_alt: barcode generator QR bytes example showing a generated QR code in C#
og_title: Barcode generator QR bytes in C# – full guide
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
title: How to use barcode generator QR bytes in C#
url: /python-java/general/how-to-use-barcode-generator-qr-bytes-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# How to use barcode generator QR bytes in C#

If you need to work with raw byte data in a QR barcode, the **barcode generator QR bytes** approach lets you encode exactly what you provide. This tutorial walks you through creating a QR code from a byte array and **customizing QR code size** in C#.

You’ll learn how to prepare the byte payload, configure the generator, adjust the module dimensions, and save the result as an image. The guide assumes you have the Aspose.BarCode for .NET library installed and a basic understanding of C# syntax.

## What you’ll need

- .NET 6.0 or later (the code also works with .NET Framework 4.6+)
- Aspose.BarCode for .NET (NuGet package `Aspose.BarCode`)
- Any IDE that supports C# (Visual Studio, Rider, VS Code, etc.)

Having these prerequisites ensures the example compiles without additional configuration.

## How to use barcode generator QR bytes in C#

Below is a complete, runnable program that demonstrates the **barcode generator QR bytes** workflow and shows how to **customize QR code size**.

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

### Explanation of each step

1. **Define raw bytes** – The `rawBytes` array contains the exact byte values you want the QR code to represent. Using the *bytes* mode ensures no character‑set conversion alters the data.

2. **Convert to a string** – Aspose.BarCode expects a `string` input. The `StringBuilder` loop casts each byte to a `char` and builds the string without changing the underlying values.

3. **Instantiate `BarcodeGenerator`** – The constructor receives `EncodeTypes.QR` to indicate a QR barcode and the `dataToEncode` string.

4. **Customize QR code size** – `XDimension.Pixels` controls how many pixels each QR module occupies. Increasing this value makes the QR code larger and easier to scan on low‑resolution displays. The default is 2 pixels; setting it to 4 pixels doubles the overall size.

5. **Set encode mode to Bytes** – `QrEncodeMode.Bytes` tells the generator to treat the input as raw bytes rather than trying to interpret it as text or numeric data.

6. **Add a label** – `TwoDDisplayText` places a human‑readable caption underneath the QR symbol, which can be useful for debugging or user interfaces.

7. **Save as PNG** – The `Save` method writes the QR code to a file. You can change the format to `Jpeg`, `Bmp`, or `Svg` by using a different `BarCodeImageFormat` value.

#### Expected output

Running the program creates a file named **QrEncodeModeBytes.png** in the project's output folder. The image contains a QR code that, when scanned, yields the original byte sequence. The caption “Bytes mode” appears below the symbol.

![barcode generator QR bytes example](images/qr-example.png){: .align-center alt="barcode generator QR bytes example"}

## Customize QR code size with XDimension

The size of a QR code is determined by two factors:

| Factor                         | How to adjust                                 |
|--------------------------------|-----------------------------------------------|
| **Module pixel size**          | `qrGenerator.Parameters.Barcode.XDimension.Pixels = <int>` |
| **Overall image dimensions**  | Use `qrGenerator.Save(..., BarCodeImageFormat.Png, new Size(width, height))` (optional) |

Increasing `Pixels` from the default **2** to **4** (as shown in the example) doubles the width and height of the QR matrix. If you need a QR code that fits a specific print area, experiment with values between **2** and **10**. Larger values improve readability on screens but increase file size.

**Pro tip:** When you plan to embed the QR code in a PDF or print it on a label, set `Pixels` to a value that matches the target DPI. For 300 DPI printing, a pixel size of **6** or **8** typically yields crisp results.

## Handle edge cases and common questions

- **What if the byte array is empty?**  
  The generator will produce a QR code that encodes an empty string. Scanners return no data, which is a valid outcome. You may want to validate the input before creating the barcode.

- **Can I combine bytes with text?**  
  QR codes support mixed modes, but when you set `QrEncodeMode.Bytes`, the library treats the entire payload as raw bytes. To mix, keep the mode at `Auto` and let the library decide.

- **How do I change the error‑correction level?**  
  Use `qrGenerator.Parameters.Barcode.QR.ErrorLevel = QRCorrectionLevel.High;` (or `Medium`, `Quartile`, `Low`). Higher correction levels increase resilience to damage but reduce data capacity.

- **Is the PNG format mandatory?**  
  No. Replace `BarCodeImageFormat.Png` with `Jpeg`, `Bmp`, or `Svg` depending on your downstream requirements.

## Full source listing

For convenience, here is the entire program in one block. Copy it into a new console project, add the Aspose.BarCode NuGet package, and run.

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

## Conclusion

You now have a complete **barcode generator QR bytes** solution that encodes raw byte data and lets you **customize QR code size** through the `XDimension.Pixels` property. By adjusting the pixel size and optionally the error‑correction level, you can generate QR codes that meet the visual and


## What Should You Learn Next?


The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step-by-step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [How to Encode Aztec Bytes Using Barcode Generator .NET](/barcode/english/net/aztec-barcode-encoding/aztec-bytes-encoding/)
- [How to use Aspose barcode generation to customize barcode size in C#](/barcode/english/python-java/general/how-to-use-aspose-barcode-generation-to-customize-barcode-si/)
- [Barcode generator tutorial: create and customize barcodes](/barcode/english/python-java/general/barcode-generator-tutorial-create-and-customize-barcodes/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}