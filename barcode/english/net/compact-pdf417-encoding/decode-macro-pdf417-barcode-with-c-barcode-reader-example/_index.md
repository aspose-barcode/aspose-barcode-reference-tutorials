---
category: general
date: 2026-12-30
description: Decode macro PDF417 barcode using a C# barcode reader example that shows
  how to extract all Macro PDF417 fields from an image.
draft: false
images:
- /barcode/english/net/compact-pdf417-encoding/decode-macro-pdf417-barcode-with-c-barcode-reader-example/og-image.png
keywords:
- decode macro PDF417 barcode
- c# barcode reader example
- macro pdf417 extended properties
- read barcode in C#
- barcode decoding tutorial
language: en
lastmod: 2026-12-30
og_description: Decode macro PDF417 barcode with a C# barcode reader example. Follow
  the step‑by‑step guide to read all Macro PDF417 metadata from an image.
og_image_alt: Diagram showing decode macro PDF417 barcode process in C#
og_title: Decode macro PDF417 barcode with C# – complete reader example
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
title: Use GroupDocs.Barcode to decode Macro PDF417 barcodes in C# – full example
url: /net/compact-pdf417-encoding/decode-macro-pdf417-barcode-with-c-barcode-reader-example/
---

# Use GroupDocs.Barcode to decode Macro PDF417 barcodes in C# – full example

If you need to **decode macro PDF417 barcode** in a .NET application, this tutorial shows you a complete, ready‑to‑run C# barcode reader example. You’ll see how to configure the reader, iterate over detected symbols, and pull every extended Macro PDF417 property such as file ID, segment ID, checksum, and timestamp.

Reading macro‑PDF417 data is common when scanning shipping labels, boarding passes, or any document that splits a large payload across multiple symbols. This guide covers the whole workflow so you can integrate the solution into a point‑of‑sale system, a mobile scanning app, or a back‑office batch processor.

![Decode macro PDF417 barcode process in C#](/barcode/english/net/compact-pdf417-encoding/decode-macro-pdf417-barcode-with-c-barcode-reader-example/og-image.png "Decode macro PDF417 barcode process in C#")

## Prerequisites

Before you start, make sure you have:

* .NET 6.0 SDK or later (the code also works with .NET Framework 4.7+)
* A C# IDE (Visual Studio, Rider, or VS Code with the C# extension)
* The **GroupDocs.Barcode** NuGet package, which provides `BarCodeReader`, `DecodeType`, and the `Extended.Pdf417` property group
* An image file that contains a Macro PDF417 barcode (the example uses `ExtPDF417Meta.png`)

> **Pro tip:** If you don’t have a sample image, generate one with a free online Macro PDF417 generator and save it as PNG.

## Step 1: Install the barcode library

Open a terminal in the project folder and run:

```bash
dotnet add package GroupDocs.Barcode
```

The package adds the `BarCodeReader` class, the `DecodeType` enumeration, and the `BarCodeResult` object that exposes the `Extended.Pdf417` macro fields.

## Step 2: Create a new console project

```bash
dotnet new console -n MacroPdf417Demo
cd MacroPdf417Demo
```

This creates a `Program.cs` file where you’ll place the demo code.

## Step 3: Add the image path and initialize the reader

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

### Why this works

* **`DecodeType.MacroPdf417`** tells the library to look for the macro variant, which contains extra metadata beyond the regular PDF417 payload.  
* **`result.Extended.Pdf417`** exposes the additional fields defined by the ISO/IEC 15438 standard for macro symbols. Accessing them directly eliminates the need for manual parsing.

## Step 4: Build and run the example

```bash
dotnet run
```

You should see output similar to the following (values depend on the source image):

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

The console prints both the human‑readable payload (`CodeText`) and every **Macro PDF417 extended property**. You can now store these values in a database, validate the checksum, or reassemble split files.

## C# barcode reader example: handling multiple symbols

In real‑world scenarios a single image may contain several Macro PDF417 symbols (for example, a multi‑page document). The same `foreach` loop already processes each symbol, but you might want to group them by `MacroPdf417FileId` to reconstruct the original data.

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

**Explanation**

* The dictionary uses the segment ID as the key, guaranteeing correct ordering.  
* `OrderBy` ensures the segments are concatenated in the sequence defined by the barcode spec.  
* This pattern is the recommended way to rebuild a large message split across multiple Macro PDF417 symbols.

## Common pitfalls and how to avoid them

| Issue | Why it happens | Fix |
|-------|----------------|-----|
| **No results returned** | The image is too blurry or the `DecodeType` is set to `Pdf417` instead of `MacroPdf417`. | Ensure you pass `DecodeType.MacroPdf417` and provide a high‑resolution image (≥300 dpi). |
| **Extended properties are null** | The library version predates macro‑specific extensions. | Upgrade to the latest GroupDocs.Barcode package. |
| **Incorrect segment order** | Relying on the order of `ReadBarCodes()` rather than the segment ID. | Use the segment ID (`MacroPdf417SegmentId`) to sort, as shown above. |
| **Checksum mismatch** | Corrupted barcode or mismatched error‑correction level. | Validate `MacroPdf417Checksum` against a computed checksum; if it fails, request a rescanned image. |

## Extending the example

You can combine the macro reader with other decode types in a single call:

```csharp
using (BarCodeReader reader = new BarCodeReader(
    imagePath,
    DecodeType.MacroPdf417 | DecodeType.QR | DecodeType.Code128))
{
    // The same loop now returns QR codes, Code128, and Macro PDF417 symbols.
}
```

This is handy when a label mixes a QR code for quick URL access and a Macro PDF417 block for bulk data. It also demonstrates how you can **read barcode in C#** across multiple symbologies without creating separate readers.

## Conclusion
## What should you learn next?

The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step‑by‑step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [C# barcode reader tutorial – read Macro PDF417 barcodes step by step using GroupDocs.Barcode](/barcode/english/net/compact-pdf417-encoding/c-barcode-reader-tutorial-read-macro-pdf417-barcodes-step-by/)
- [Generate barcode C# with Macro PDF417 – full example](/barcode/english/net/compact-pdf417-encoding/generate-barcode-c-with-macro-pdf417-full-example/)
- [How to read macro PDF417 barcode in C# with Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-read-macro-pdf417-barcode-in-c-with-aspose-barcode/)