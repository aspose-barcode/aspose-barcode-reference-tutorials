---
category: barcode
date: 2026-12-30
description: Generate a PDF417 barcode in C# using Aspose.BarCode, configure custom columns, set module size, and export the result as a PNG image.
draft: false
images:
- https://static.aspose.app/barcode/og-image.png
keywords:
- create PDF417 barcode
- custom columns
- export PNG
- Aspose.BarCode
- C# barcode generation
language: en
lastmod: 2026-12-30
og_description: Generate a PDF417 barcode in C# with custom columns, adjust module size, and export it as a PNG image using Aspose.BarCode.
og_image_alt: Generated PDF417 barcode saved as a PNG file
og_title: Generate PDF417 barcode – custom columns & PNG export
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Generate a PDF417 barcode in C# using Aspose.BarCode, configure custom columns, set module size, and export the result as a PNG image.
  headline: Generate PDF417 barcode with custom columns and export as PNG
  type: TechArticle
tags:
- PDF417
- barcode
- C#
- Aspose
title: Generate PDF417 barcode using Aspose.BarCode with custom columns and export as PNG
url: /net/compact-pdf417-encoding/create-pdf417-barcode-with-custom-columns-and-export-as-png/
---

# Generate PDF417 barcode using Aspose.BarCode with custom columns and export as PNG

If you need to **create PDF417 barcode** in a .NET project, this guide shows you exactly how to do it. You’ll learn how to configure custom columns, set the module size, and export the barcode as a PNG image—all in a few lines of C#.

Generating a PDF417 barcode is common when you want to encode large amounts of data for scanning on mobile devices or dedicated scanners. This tutorial covers everything from initializing the generator to tweaking the layout and finally saving the image, so you can copy the code straight into your own application.

## What you’ll need

- .NET 6.0 or later (the code works with .NET Core and .NET Framework as well)  
- **Aspose.BarCode for .NET** – a free NuGet package that supports PDF417 generation  
- A development environment such as Visual Studio or VS Code  

## Step 1: Instantiate the PDF417 generator

The first step is to create a `BarcodeGenerator` for the PDF417 symbology and provide the text you want to encode.

```csharp
using Aspose.BarCode.Generation;

// Step 1: Create a PDF417 barcode generator with the desired text
var generator = new BarcodeGenerator(EncodeTypes.Pdf417, "Åspóse.Barcóde©");
```

**Why this matters:** `EncodeTypes.Pdf417` tells the library which symbology to use. The string can contain any Unicode characters; here we demonstrate handling accented characters to prove that the generator supports full UTF‑8.

## Step 2: Set the module (X‑dimension) size

`XDimension` defines the width of a single barcode module in millimetres. Adjusting it changes the overall image size without affecting data density.

```csharp
// Step 2: Define the width of each module (0.5 mm is a common choice)
generator.Parameters.Barcode.XDimension = 0.5f;
```

**Why you set X‑dimension:** A smaller value yields a higher‑resolution image, which is useful for high‑density printing. A larger value reduces file size and speeds up rendering.

## Step 3: Configure custom columns and rows

PDF417 allows you to control the number of data columns and rows. This directly influences the barcode’s shape and aspect ratio.

```csharp
// Step 3: Configure a custom layout – set the number of columns and rows
generator.Parameters.Barcode.Pdf417.Columns = 4; // four data columns
generator.Parameters.Barcode.Pdf417.Rows    = 9; // nine rows
```

**Why you configure columns and rows:**  
- **Readability:** Fewer columns produce a taller barcode, which can be easier for certain scanners.  
- **Space constraints:** More columns create a wider but shorter barcode, fitting better on wide labels.

You can experiment with values from 1 to 30 columns and 3 to 90 rows. The library validates the combination and throws an exception if the layout cannot accommodate the data.

## Step 4: (Optional) Adjust error‑correction level

PDF417 supports error‑correction levels from 0 to 8. A higher level increases robustness at the cost of barcode size.

```csharp
// Optional: increase error‑correction level for noisy environments
generator.Parameters.Barcode.Pdf417.ErrorLevel = 2;
```

## Step 5: Export the barcode as a PNG image

Once the layout is set, render the barcode to a PNG file. PNG preserves loss‑less quality, making it ideal for further processing or printing.

```csharp
// Step 5: Save the generated barcode as a PNG image
string outputPath = @"C:\Barcodes\CustomLayout.png";
generator.Save(outputPath, BarCodeImageFormat.Png);
Console.WriteLine($"PDF417 barcode saved successfully to {outputPath}");
```

**Why export as PNG:** PNG supports transparency and does not introduce compression artifacts, ensuring the barcode remains crisp for high‑resolution scanners.

### Expected output

Running the program creates `CustomLayout.png` at the specified location. Opening the file shows a clean PDF417 barcode with four columns and nine rows, ready for scanning.

![Create PDF417 barcode example](https://static.aspose.app/barcode/pdf417-sample.png "Create PDF417 barcode example")

*The image above (alt text: *Create PDF417 barcode example*) demonstrates the final PNG output.*

## Full source file

Below is a complete, self‑contained console application you can copy‑paste into a new project. It includes error handling and comments that explain each configuration step.

```csharp
using System;
using Aspose.BarCode.Generation;

namespace Pdf417Demo
{
    class Program
    {
        static void Main()
        {
            try
            {
                // 1️⃣ Initialize the generator with the PDF417 symbology
                var generator = new BarcodeGenerator(
                    EncodeTypes.Pdf417,
                    "Åspóse.Barcóde©"); // Unicode text works out‑of‑the‑box

                // 2️⃣ Set the module width (X‑dimension) in millimetres
                generator.Parameters.Barcode.XDimension = 0.5f;

                // 3️⃣ Configure layout – custom columns and rows
                generator.Parameters.Barcode.Pdf417.Columns = 4; // custom columns
                generator.Parameters.Barcode.Pdf417.Rows    = 9; // custom rows

                // 4️⃣ (Optional) Increase error‑correction level for noisy scans
                generator.Parameters.Barcode.Pdf417.ErrorLevel = 2;

                // 5️⃣ Export the barcode as a PNG file
                string outputFile = @"C:\Barcodes\CustomLayout.png";
                generator.Save(outputFile, BarCodeImageFormat.Png);

                Console.WriteLine($"PDF417 barcode saved successfully to {outputFile}");
            }
            catch (Exception ex)
            {
                Console.Error.WriteLine($"Error generating PDF417 barcode: {ex.Message}");
            }
        }
    }
}
```

**Key points in the full example**

- The `try/catch` block reports configuration errors (e.g., an invalid column count).  
- All four primary keywords appear naturally: *create PDF417 barcode*, *custom columns*, *export PNG*, and *C# barcode generation*.  
- The code is ready to run after adding the `Aspose.BarCode` NuGet package (`dotnet add package Aspose.BarCode`).

## Common variations and edge cases

| Situation                              | Recommended tweak |
|----------------------------------------|-------------------|
| **Large data payload** ( > 1 KB )      | Omit explicit `Columns`/`Rows` and let Aspose calculate the optimal layout automatically. |
| **Transparent background needed**      | `generator.Parameters.Barcode.BackgroundColor = System.Drawing.Color.Transparent;` |

## What should you learn next?

The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step‑by‑step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [Create a PDF417 barcode with custom layout in C# using Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-with-custom-layout-in-c/)
- [How to create PDF417 barcode and export PNG in C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-and-export-png-in-c/)
- [Create PDF417 barcode in C# using Aspose.BarCode – step‑by‑step guide](/barcode/english/net/compact-pdf417-encoding/create-pdf417-barcode-in-c-using-aspose-barcode-step-by-step/)