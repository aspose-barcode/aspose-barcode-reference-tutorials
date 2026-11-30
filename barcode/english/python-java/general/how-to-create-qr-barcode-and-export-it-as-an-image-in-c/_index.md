---
category: general
date: 2026-11-30
description: Learn how to create QR barcode, generate QR code image, and enable ECI
  encoding in C#. Step‑by‑step guide with full source code.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create qr barcode
- generate qr code image
- how to generate qr
- how to export qr
- how to enable eci
language: en
lastmod: 2026-11-30
og_description: Create QR barcode in C# with this complete tutorial. Learn how to
  generate QR code image, enable ECI encoding, and export the result.
og_image_alt: Screenshot showing a generated QR barcode created with C# code
og_title: Create QR barcode in C# – full guide to generate and export images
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
title: How to create QR barcode and export it as an image in C#
url: /python-java/general/how-to-create-qr-barcode-and-export-it-as-an-image-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# How to create QR barcode and export it as an image in C#

If you need to **create QR barcode** for a marketing campaign, inventory system, or authentication flow, this guide shows you exactly how to do it. We'll walk through generating a QR code image, enabling ECI for UTF‑8 characters, and exporting the result to a PNG file—all with the **BarcodeGenerator** class from the Aspose.BarCode library.

You’ll finish the tutorial with a ready‑to‑run C# program that produces a crisp QR image you can embed in a webpage, print on a label, or send via email. The steps also cover **how to enable ECI**, a common requirement when the QR payload contains non‑ASCII text.

## Prerequisites

Before you start, make sure you have:

* .NET 6.0 or later (the code also works with .NET Framework 4.7+)
* Visual Studio 2022 or any C# IDE
* The **Aspose.BarCode for .NET** NuGet package (`Install-Package Aspose.BarCode`)

No additional configuration is required; the library handles QR encoding out of the box.

## Step 1: Create QR barcode generator – the core of **create qr barcode**

The first operation is to instantiate `BarcodeGenerator` with the `EncodeTypes.QR` type and the text you want to encode.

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

*Why this step?*  
`BarcodeGenerator` is the entry point for all barcode creation tasks. By passing `EncodeTypes.QR`, you tell the library to build a QR matrix, and the second argument supplies the payload. This is the essential part of **create QR barcode**.

## Step 2: Set the module size – improves readability when you **generate QR code image**

A QR code consists of tiny squares called modules. Adjusting the pixel dimension (`XDimension.Pixels`) controls how large each module appears in the final image.

```csharp
        // Step 2: Set the module size (pixel dimension) for better readability
        generator.Parameters.Barcode.XDimension.Pixels = 4;
```

A value of `4` pixels per module yields a 200 × 200‑pixel image for a typical short payload, which balances file size and scan reliability. You can increase the value for larger prints or decrease it for compact on‑screen display.

## Step 3: Enable ECI encoding – the answer to **how to enable eci**

ECI (Extended Channel Interpretation) tells a QR scanner that the data uses a specific character set, such as UTF‑8. This is crucial when your payload includes accented characters, emojis, or any non‑ASCII symbols.

```csharp
        // Step 3: Enable ECI encoding mode and specify UTF‑8 as the character set
        generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ECIEncoding;
        generator.Parameters.Barcode.QR.QrECIEncoding = ECIEncodings.UTF8;
```

*Why enable ECI?*  
Without ECI, the QR reader assumes ISO‑8859‑1, which can corrupt multilingual text. Setting `QrEncodeMode` to `ECIEncoding` and selecting `UTF8` guarantees that the encoded bytes match the original string.

## Step 4: Save the QR code image – the final piece to **how to export qr**

After configuring the generator, you simply call `Save`. The method accepts a file path and an image format enum.

```csharp
        // Step 4: Save the generated QR code image to a file
        generator.Save("QrEncodeModeECIEncoding.png", BarCodeImageFormat.Png);
    }
}
```

The PNG format preserves sharp edges, which scanners prefer. The file `QrEncodeModeECIEncoding.png` will appear in the project’s output folder (usually `bin\Debug\net6.0`).

## Complete example – from **create qr barcode** to a ready‑to‑use image

Putting all the pieces together, here is the full, self‑contained program:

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

### Expected output

Running the program creates `UnicodeQr.png`. Opening the file shows a standard QR matrix that, when scanned with a smartphone, decodes to:

```
Пример текста с Unicode 🚀
```

Because we **enabled ECI**, the scanner correctly displays the Cyrillic characters and the rocket emoji.

## How to generate QR code image in different formats

If you need a JPEG, BMP, or SVG instead of PNG, simply change the `BarCodeImageFormat` argument:

```csharp
generator.Save("QrCode.jpg", BarCodeImageFormat.Jpeg);
generator.Save("QrCode.svg", BarCodeImageFormat.Svg);
```

All formats preserve the same encoding settings, so **how to generate QR** remains consistent across image types.

## How to export QR for web applications

Web APIs often return the QR image as a byte array. You can adapt the previous code as follows:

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

This snippet answers **how to export QR** from a server‑side endpoint without touching the file system.

## Common pitfalls and best practices

| Issue | Why it happens | Fix |
|-------|----------------|-----|
| Scanners return garbled text | ECI not enabled when payload contains Unicode | Set `QrEncodeMode = ECIEncoding` and `QrECIEncoding = UTF8` |
| Image appears blurry after scaling | Low `XDimension.Pixels` value | Increase the pixel dimension (e.g., `6` or `8`) before saving |
| File path throws `UnauthorizedAccessException` | Attempting to write outside the app’s writeable directory | Use a relative path or the `%TEMP%` folder |
| PNG file size is large | High module size + no compression | Use `BarCodeImageFormat.Jpeg` for lossy compression, or lower `XDimension` |

### Pro tip

When you **create QR barcode** for printing on physical media, generate a vector format (`Svg`) and let the printer handle rasterization. Vector images scale without losing sharpness, ensuring the QR remains scannable at any size.

## Next steps

* **Generate QR code image** with custom colors (`generator.Parameters.Barcode.ForeColor = Color.Blue;`).
* Add a logo in the QR center using `generator.Parameters.Barcode.QR.QrLogo`.
* Explore other barcode types (DataMatrix, PDF417) using the same `BarcodeGenerator` class.

By mastering **create QR barcode**, **generate QR code image**, **how to enable ECI**, and **how to export QR**, you can embed robust, multilingual QR codes into any .NET application.

---


## What Should You Learn Next?


The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step-by-step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [How to Generate QR Code Image in Python with Aspose.Barcode – Full Guide](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)
- [How to generate QR code java using Aspose.BarCode library](/barcode/english/java/barcode-rendering-techniques/)
- [How to create PDF417 barcode image in C# – complete guide](/barcode/english/net/compact-pdf417-encoding/generate-pdf417-barcode-in-c-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}