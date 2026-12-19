---
category: general
date: 2026-12-19
description: Learn how to create barcode image in C#—generate a barcode, set columns,
  set rows, and save PNG files using Aspose.BarCode.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create barcode image
- how to generate barcode
- how to set columns
- how to set rows
- barcode generator c#
language: en
lastmod: 2026-12-19
og_description: Create barcode image in C# quickly. This tutorial shows how to generate
  a barcode, set columns, set rows, and save PNG files with Aspose.BarCode.
og_image_alt: C# code generating a barcode image with custom column and row settings
og_title: Create barcode image in C# – step‑by‑step guide
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: Learn how to create barcode image in C#—generate a barcode, set columns,
    set rows, and save PNG files using Aspose.BarCode.
  headline: How to create barcode image in C# with Aspose.BarCode
  type: TechArticle
tags:
- barcode
- C#
- Aspose.BarCode
title: How to create barcode image in C# with Aspose.BarCode
url: /python-java/general/how-to-create-barcode-image-in-c-with-aspose-barcode/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# How to create barcode image in C# with Aspose.BarCode

If you need to **create barcode image** in a .NET application, this guide shows you a complete, ready‑to‑run solution. You’ll see how to **generate a barcode**, adjust its column count, change the row count, and save the results as PNG files—all with the Aspose.BarCode library for C#.

Generating barcodes is a common requirement for inventory systems, ticketing platforms, and point‑of‑sale terminals. By the end of this tutorial you will have two PNG files (`DatabarCols4.png` and `DatabarRows3.png`) that illustrate how to control the layout of a DataBar Expanded Stacked barcode.

## Prerequisites

Before you start, make sure you have:

* .NET 6.0 SDK or later (the code also works with .NET Framework 4.6+)
* Visual Studio 2022 or any C#‑compatible IDE
* A NuGet reference to **Aspose.BarCode** (the free trial works for development)

You can add the package from the command line:

```bash
dotnet add package Aspose.BarCode
```

> **Pro tip:** If you plan to generate many barcodes in a batch, reuse a single `BarcodeGenerator` instance and only change the parameters that differ. This reduces memory allocations.

## Step 1: Set up the output folder

First, decide where the PNG files will be written. The code below creates the directory if it does not exist.

```csharp
using System;
using System.IO;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

string outputDir = Path.Combine(Environment.CurrentDirectory, "Barcodes");

// Ensure the folder exists
Directory.CreateDirectory(outputDir);
Console.WriteLine($"Output directory: {outputDir}");
```

## Step 2: Create a barcode generator and generate the base barcode

The **how to generate barcode** step uses `EncodeTypes.DatabarExpandedStacked`. This type supports column and row configuration, which we’ll modify later.

```csharp
// Step 2: Create a DataBar Expanded Stacked barcode generator
var barcodeGenerator = new BarcodeGenerator(
    EncodeTypes.DatabarExpandedStacked,
    "Databar Expanded Stacked long");

// The generator now holds a barcode object ready for customization
Console.WriteLine("Barcode generator instantiated.");
```

## Step 3: How to set columns – configure 4 columns

A DataBar barcode can be split into multiple columns. The default is 1 column, but you can change it with the `Columns` property.

```csharp
// Step 3: Set the number of columns (default rows remain unchanged)
barcodeGenerator.Parameters.Barcode.DataBar.Columns = 4;

// Save the image that reflects the column change
string colsPath = Path.Combine(outputDir, "DatabarCols4.png");
barcodeGenerator.Save(colsPath, BarCodeImageFormat.Png);
Console.WriteLine($"Barcode with 4 columns saved to {colsPath}");
```

**Why columns matter:** More columns spread the data horizontally, which can be useful when the barcode must fit a wide label or when scanning devices expect a specific layout.

## Step 4: How to set rows – configure 3 rows

After saving the column‑adjusted image, you can change the row count. The **how to set rows** step demonstrates this.

```csharp
// Step 4: Change the barcode to use a specific number of rows
barcodeGenerator.Parameters.Barcode.DataBar.Rows = 3;

// Save the image that reflects the row change
string rowsPath = Path.Combine(outputDir, "DatabarRows3.png");
barcodeGenerator.Save(rowsPath, BarCodeImageFormat.Png);
Console.WriteLine($"Barcode with 3 rows saved to {rowsPath}");
```

**Why rows matter:** Adding rows stacks the barcode vertically, which can reduce the overall width of the image and improve readability on narrow surfaces.

## Step 5: Full source code for quick copy‑paste

Below is the complete, self‑contained program. Copy it into a new console project (`dotnet new console`) and run it. The two PNG files will appear in the `Barcodes` folder.

```csharp
using System;
using System.IO;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

namespace BarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // -----------------------------------------------------------------
            // 1️⃣ Set up output directory
            // -----------------------------------------------------------------
            string outputDir = Path.Combine(Environment.CurrentDirectory, "Barcodes");
            Directory.CreateDirectory(outputDir);
            Console.WriteLine($"Output directory: {outputDir}");

            // -----------------------------------------------------------------
            // 2️⃣ Create the generator (how to generate barcode)
            // -----------------------------------------------------------------
            var barcodeGenerator = new BarcodeGenerator(
                EncodeTypes.DatabarExpandedStacked,
                "Databar Expanded Stacked long");

            // -----------------------------------------------------------------
            // 3️⃣ Set columns (how to set columns)
            // -----------------------------------------------------------------
            barcodeGenerator.Parameters.Barcode.DataBar.Columns = 4;
            string colsPath = Path.Combine(outputDir, "DatabarCols4.png");
            barcodeGenerator.Save(colsPath, BarCodeImageFormat.Png);
            Console.WriteLine($"Saved barcode with 4 columns → {colsPath}");

            // -----------------------------------------------------------------
            // 4️⃣ Set rows (how to set rows)
            // -----------------------------------------------------------------
            barcodeGenerator.Parameters.Barcode.DataBar.Rows = 3;
            string rowsPath = Path.Combine(outputDir, "DatabarRows3.png");
            barcodeGenerator.Save(rowsPath, BarCodeImageFormat.Png);
            Console.WriteLine($"Saved barcode with 3 rows → {rowsPath}");

            // -----------------------------------------------------------------
            // 5️⃣ Finish
            // -----------------------------------------------------------------
            Console.WriteLine("Barcode image creation complete.");
        }
    }
}
```

### Expected output

Running the program prints console messages similar to:

```
Output directory: C:\Projects\BarcodeDemo\Barcodes
Barcode generator instantiated.
Saved barcode with 4 columns → C:\Projects\BarcodeDemo\Barcodes\DatabarCols4.png
Saved barcode with 3 rows → C:\Projects\BarcodeDemo\Barcodes\DatabarRows3.png
Barcode image creation complete.
```

Open the two PNG files to see the visual difference:

* **DatabarCols4.png** – a single row split into four horizontal columns.  
* **DatabarRows3.png** – the same data stacked in three vertical rows.

Both images are valid **barcode images** that can be scanned by any standard DataBar reader.

## Common questions & edge cases

| Question | Answer |
|----------|--------|
| *Can I use a different barcode type?* | Yes. Replace `EncodeTypes.DatabarExpandedStacked` with any supported type (e.g., `EncodeTypes.Code128`). Column/row settings only apply to DataBar families. |
| *What if I need a different image format?* | Change `BarCodeImageFormat.Png` to `Jpeg`, `Bmp`, or `Gif`. The `Save` method automatically handles the conversion. |
| *Do I need to dispose the generator?* | `BarcodeGenerator` implements `IDisposable`. In a long‑running service, wrap it in a `using` block or call `Dispose()` when finished. |
| *How to set the image size?* | Use `barcodeGenerator.Parameters.Image.Width` and `Height` before calling `Save`. |
| *Is the free trial sufficient for production?* | The trial disables the watermark and is fine for development. Purchase a license for production use. |

## Conclusion

You now know how to **create barcode image** files in C# using Aspose.BarCode, how to **generate a barcode**, how to **set columns**, and how to **set rows**. The complete example demonstrates the entire workflow from project setup to saved PNG files.

Next, you might explore:

* Adding custom **barcode colors** (`Parameters.Barcode.ForeColor` / `BackColor`)
* Embedding the barcode into a PDF with Aspose.PDF
* Generating multiple barcodes in a loop for bulk inventory labeling

Happy coding, and feel free to experiment with other barcode symbologies and image settings!


## What Should You Learn Next?


The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step-by-step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [How to set barcode columns and rows with C# BarcodeGenerator](/barcode/english/python-java/general/how-to-set-barcode-columns-and-rows-with-c-barcodegenerator/)
- [How to generate barcode set custom size and save image in C#](/barcode/english/python-java/general/how-to-generate-barcode-set-custom-size-and-save-image-in-c/)
- [How to create barcode image with Aspose.Barcode in C#](/barcode/english/python-java/general/how-to-create-barcode-image-with-aspose-barcode-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}