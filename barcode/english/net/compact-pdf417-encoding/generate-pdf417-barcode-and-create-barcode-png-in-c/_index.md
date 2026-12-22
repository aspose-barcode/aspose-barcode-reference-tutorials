---
category: barcode
date: 2026-12-22
description: Generate PDF417 barcode in C# and learn how to create a PNG image with
  custom layout—quick guide for barcode generation.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- generate PDF417 barcode
- how to create pdf417
- create barcode png
- PDF417 C# example
- Aspose.BarCode tutorial
language: en
lastmod: 2026-12-22
og_description: Generate PDF417 barcode in C# and learn how to create a PNG image
  with custom layout. Follow the complete example to get a ready‑to‑use barcode file.
og_image_alt: Generated PDF417 barcode saved as a PNG file
og_title: Generate PDF417 barcode and create barcode PNG in C# – step‑by‑step guide
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Generate PDF417 barcode in C# and learn how to create a PNG image with
    custom layout—quick guide for barcode generation.
  headline: Generate PDF417 barcode and create barcode PNG in C#
  type: TechArticle
tags:
- PDF417
- barcode
- C#
title: Generate PDF417 barcode and create barcode PNG in C#
url: /net/compact-pdf417-encoding/generate-pdf417-barcode-and-create-barcode-png-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Generate PDF417 barcode and create barcode PNG in C#

If you need to **generate PDF417 barcode** for a boarding pass, ticket, or inventory tag, this guide shows you exactly how to do it in C#. In the first few lines you’ll see a complete, runnable example that creates a PDF417 barcode and saves it as a PNG image. You’ll also learn **how to create PDF417** with a custom layout so the barcode fits the exact size you require.

This tutorial covers everything you need:

* The required NuGet package and namespaces.  
* Step‑by‑step code that initializes the generator, configures columns, rows, and error‑correction, and writes the PNG file.  
* Tips for handling large data strings, adjusting image resolution, and embedding the barcode in a PDF document.

No prior experience with barcode libraries is required—just a basic .NET development environment.

## Prerequisites

* .NET 6.0 SDK or later (the code also works with .NET Core 3.1+).  
* Visual Studio 2022, VS Code, or any C#‑compatible IDE.  
* The **Aspose.BarCode for .NET** NuGet package (or any library that exposes a `BarcodeGenerator` with `EncodeTypes.Pdf417`). Install it with:

```bash
dotnet add package Aspose.BarCode
```

## Step 1: Initialize the PDF417 barcode generator

The first line creates a `BarcodeGenerator` instance, tells the library to use the PDF417 symbology, and supplies the data you want to encode.

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

// ...

// Step 1: Initialize a PDF417 barcode generator with the desired data
BarcodeGenerator generator = new BarcodeGenerator(
    EncodeTypes.Pdf417,
    "https://example.com/flight/AB1234");
```

**Why this matters** – `EncodeTypes.Pdf417` selects the 2‑D PDF417 standard, which can store up to 1 800 characters. The constructor also validates the data length, so you get an exception early if the string is too long.

## Step 2: Configure a custom layout (columns, rows, and error correction)

PDF417 lets you control the number of columns and rows, which directly influences the barcode’s width and height. Adjusting these values helps you fit the barcode into a predefined label size.

```csharp
// Step 2: Configure a custom layout by setting columns, rows, and error correction
generator.Parameters.Barcode.Pdf417.Columns = 4;          // Number of data columns
generator.Parameters.Barcode.Pdf417.Rows = 9;             // Number of rows (height)
generator.Parameters.Barcode.Pdf417.ErrorLevel = 5;      // Range 0‑8, higher = more redundancy
```

**Why you might change these settings**  

* **Columns** affect the horizontal size; fewer columns make the barcode narrower.  
* **Rows** affect the vertical size; more rows increase height but improve readability on low‑resolution scanners.  
* **ErrorLevel** adds redundant data, useful when the barcode may be damaged or printed on low‑quality media.

## Step 3: Save the barcode as a PNG image

PNG is lossless, making it ideal for printing and screen display. The `Save` method writes the generated image to disk.

```csharp
using System;
using System.IO;

// Step 3: Save the generated barcode as a PNG image
string outputPath = Path.Combine(Directory.GetCurrentDirectory(), "CustomPdf417.png");
generator.Save(outputPath, BarCodeImageFormat.Png);
Console.WriteLine($"Barcode saved to {outputPath}");
```

**What you’ll see** – A file named `CustomPdf417.png` appears in your project folder. Opening it shows a clean PDF417 barcode that encodes the URL you supplied.

## Full, runnable example

Create a new console project (`dotnet new console`), replace the generated `Program.cs` with the code below, and run it. The program creates the PNG file in the same folder as the executable.

```csharp
using System;
using System.IO;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Initialize the generator with the data to encode
        BarcodeGenerator generator = new BarcodeGenerator(
            EncodeTypes.Pdf417,
            "https://example.com/flight/AB1234");

        // Configure layout: 4 columns, 9 rows, medium error correction
        generator.Parameters.Barcode.Pdf417.Columns = 4;
        generator.Parameters.Barcode.Pdf417.Rows = 9;
        generator.Parameters.Barcode.Pdf417.ErrorLevel = 5;

        // Optional: increase image resolution for high‑quality prints
        generator.Parameters.ImageResolution = 300; // DPI

        // Save as PNG
        string outputPath = Path.Combine(Directory.GetCurrentDirectory(), "CustomPdf417.png");
        generator.Save(outputPath, BarCodeImageFormat.Png);

        Console.WriteLine($"Barcode saved to {outputPath}");
    }
}
```

**Expected console output**

```
Barcode saved to C:\Path\To\Your\Project\CustomPdf417.png
```

Open the PNG file with any image viewer to verify that the barcode is generated correctly.

## Handling large data strings

PDF417 can encode up to 1 800 characters, but the default column/row settings may not be enough for very long strings. If you receive an `ArgumentException` about insufficient rows, let the library calculate the optimal size:

```csharp
generator.Parameters.Barcode.Pdf417.AutoSize = true;
```

Setting `AutoSize` to `true` lets Aspose automatically choose the column/row combination that fits the data, removing the need for manual tuning.

## Embedding the barcode in a PDF (optional)

If you need the barcode inside a PDF report, you can save it to a `MemoryStream` and add it to an Aspose.PDF document without writing an intermediate file:

```csharp
using System.IO;
using Aspose.Pdf;
using Aspose.Pdf.Text;

// ...

using (MemoryStream ms = new MemoryStream())
{
    // Write PNG data to the memory stream
    generator.Save(ms, BarCodeImageFormat.Png);
    ms.Position = 0; // reset stream for reading

    // Create a new PDF document
    Document pdfDoc = new Document();
    Page page = pdfDoc.Pages.Add();

    // Add the barcode image to the PDF page
    Image pdfImage = new Image
    {
        ImageStream = ms,
        Width = 200,
        Height = 100,
        HorizontalAlignment = HorizontalAlignment.Center
    };
    page.Paragraphs.Add(pdfImage);

    // Save the PDF
    string pdfPath = Path.Combine(Directory.GetCurrentDirectory(), "BarcodeReport.pdf");
    pdfDoc.Save(pdfPath);
    Console.WriteLine($"PDF with barcode saved to {pdfPath}");
}
```

This approach keeps everything in memory, which is faster for web services that generate PDFs on the fly.

## Common pitfalls and how to avoid them

| Issue                               | Cause                                   | Fix |
|-------------------------------------|----------------------------------------|-----|
| Barcode appears blurry when printed | PNG saved at low DPI                    | Set `generator.Parameters.ImageResolution = 300;` before `Save`. |
| Scanner cannot read the barcode    | Insufficient error correction           | Increase `ErrorLevel` (0‑8). |
| File‑not‑found exception            | Invalid output path                     | Use `Path.Combine(Directory.GetCurrentDirectory(), ...)` or provide an absolute path. |
| Data truncated                      | Data exceeds 1 800 characters           | Split the data into multiple barcodes or switch to a higher‑capacity symbology (e.g., QR). |

## Pro tip: Adding human‑readable text

If you want the encoded value to appear below the barcode, enable the caption:

```csharp
generator.Parameters.Barcode.CodeText = "Flight AB1234";
generator.Parameters.Barcode.ShowCodeText = true;
```

The text will be rendered automatically when you save the image.

## Conclusion

You now know how to **generate PDF417 barcode** in C# and **create barcode PNG** files with a custom layout. The complete example covers initialization, layout configuration, error‑correction tuning, image resolution, and file saving. Optional sections


## What Should You Learn Next?


The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step-by-step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [How to Generate PDF417 Barcode with Aspose – Complete Guide](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-with-aspose-complete-guide/)
- [Create a PDF417 barcode with custom layout in C# using Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-with-custom-layout-in-c/)
- [How to generate PDF417 barcode in C# – compact example](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-compact-example/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}