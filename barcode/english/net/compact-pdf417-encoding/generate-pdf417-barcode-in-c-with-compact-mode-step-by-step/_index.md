---
category: barcode
date: 2026-12-30
description: Generate PDF417 barcode in C# quickly. Learn how to enable compact mode,
  set column count, and save the result as a PNG image.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- generate PDF417 barcode in C#
- PDF417 column count
- compact mode PDF417
- Aspose.BarCode C#
- barcode image format PNG
language: en
lastmod: 2026-12-30
og_description: Generate PDF417 barcode in C# using Aspose.BarCode. This guide shows
  how to enable compact mode, set columns, and produce a PNG image.
og_image_alt: Compact PDF417 barcode rendered as a PNG image
og_title: Generate PDF417 barcode in C# – compact mode tutorial
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Generate PDF417 barcode in C# quickly. Learn how to enable compact
    mode, set column count, and save the result as a PNG image.
  headline: Generate PDF417 barcode in C# with compact mode – step‑by‑step guide
  type: TechArticle
- description: Generate PDF417 barcode in C# quickly. Learn how to enable compact
    mode, set column count, and save the result as a PNG image.
  name: Generate PDF417 barcode in C# with compact mode – step‑by‑step guide
  steps:
  - name: '**Unicode characters not rendering** – Ensure the source string is encoded
      as UTF‑8. The `BarcodeGenerator` constructor handles this automatically, but
      if you read the text from a file, open it with `Encoding.UTF8`.'
    text: '**Unicode characters not rendering** – Ensure the source string is encoded
      as UTF‑8. The `BarcodeGenerator` constructor handles this automatically, but
      if you read the text from a file, open it with `Encoding.UTF8`.'
  - name: '**X‑dimension too small** – Values below `1` pixel can produce blurry output
      on high‑resolution printers. Stick to `1` px or higher.'
    text: '**X‑dimension too small** – Values below `1` pixel can produce blurry output
      on high‑resolution printers. Stick to `1` px or higher.'
  - name: '**Scanner incompatibility with compact mode** – Test with the actual hardware.
      If a scanner fails, set `Truncate = false` as a fallback.'
    text: '**Scanner incompatibility with compact mode** – Test with the actual hardware.
      If a scanner fails, set `Truncate = false` as a fallback.'
  - name: '**File‑path issues** – Use an absolute path or `Path.Combine(Environment.CurrentDirectory,
      "output.png")` to avoid permission errors.'
    text: '**File‑path issues** – Use an absolute path or `Path.Combine(Environment.CurrentDirectory,
      "output.png")` to avoid permission errors.'
  type: HowTo
tags:
- PDF417
- C#
- barcode
- image generation
title: Generate PDF417 barcode in C# with compact mode – step‑by‑step guide
url: /net/compact-pdf417-encoding/generate-pdf417-barcode-in-c-with-compact-mode-step-by-step/
---

# Generate PDF417 barcode in C# with compact mode – step‑by‑step guide

If you need to **generate PDF417 barcode in C#**, this guide walks you through a complete, ready‑to‑run solution. You’ll see how the Aspose.BarCode library creates a compact PDF417 symbol, customizes the module size, and saves the result as a PNG file.

Generating a PDF417 barcode is common when you have to encode large amounts of data for tickets, boarding passes, or inventory labels. By the end of this tutorial you’ll have a standalone console program that produces a compact PDF417 barcode image with just a few lines of code.

## What this tutorial covers

* Installing the **Aspose.BarCode** NuGet package.  
* Configuring the X‑dimension (module size) and column count.  
* Enabling compact mode by truncating the symbol.  
* Saving the barcode as a PNG image and verifying the output.  

**Prerequisites**: .NET 6+ SDK, a C#‑compatible IDE (Visual Studio, VS Code, Rider), and an internet connection to install the NuGet package. No prior barcode experience is required.

## Step 1: Install the Aspose.BarCode library

Open a terminal in your project folder and run:

```bash
dotnet add package Aspose.BarCode
```

The `Aspose.BarCode` package provides `BarcodeGenerator`, `EncodeTypes`, and the `BarCodeImageFormat` enum used in the example.

## Step 2: Create a console‑application skeleton

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

namespace Pdf417Demo
{
    class Program
    {
        static void Main(string[] args)
        {
            GeneratePdf417();
        }

        /// <summary>
        /// Generates a compact PDF417 barcode and saves it as a PNG file.
        /// </summary>
        private static void GeneratePdf417()
        {
            // -----------------------------------------------------------------
            // Step 3: Initialise the generator with PDF417 and the payload text
            // -----------------------------------------------------------------
            var generator = new BarcodeGenerator(EncodeTypes.Pdf417, "Åspóse.Barcóde©");

            // -----------------------------------------------------------------
            // Step 4: Set the module size (X‑dimension) in pixels
            // -----------------------------------------------------------------
            generator.Parameters.Barcode.XDimension.Pixels = 2;   // 2 px per module

            // -----------------------------------------------------------------
            // Step 5: Define the column count for the PDF417 symbol
            // -----------------------------------------------------------------
            generator.Parameters.Barcode.Pdf417.Columns = 3;      // fewer columns → narrower barcode

            // -----------------------------------------------------------------
            // Step 6: Activate compact mode by truncating empty rows
            // -----------------------------------------------------------------
            generator.Parameters.Barcode.Pdf417.Truncate = true;

            // -----------------------------------------------------------------
            // Step 7: Save the generated barcode as a PNG image
            // -----------------------------------------------------------------
            string outputPath = "CompactPdf417.png";
            generator.Save(outputPath, BarCodeImageFormat.Png);

            Console.WriteLine($"PDF417 barcode saved to {outputPath}");
        }
    }
}
```

### Why each line matters

* **Initialise the generator** – `EncodeTypes.Pdf417` selects the PDF417 symbology. The sample text demonstrates Unicode support; PDF417 can encode any 8‑bit character set.  
* **X‑dimension** – Controls the physical size of each module (the smallest black or white square). A value of `2` pixels yields a crisp image suitable for most screens.  
* **Columns** – Adjusts the barcode’s width. Fewer columns make the symbol narrower but increase the number of rows.  
* **Compact mode** – Setting `Truncate = true` removes unnecessary padding rows, producing a tighter symbol.  
* **Save** – The `Save` method writes the image to disk. `BarCodeImageFormat.Png` provides lossless compression, ideal for further processing or printing.

## Additional PDF417 settings you may find useful

| Setting | Description | Typical value |
|---------|-------------|---------------|
| `generator.Parameters.Barcode.Pdf417.Rows` | Maximum rows; `0` lets the library calculate automatically. | `0` |
| `generator.Parameters.Barcode.Pdf417.ErrorLevel` | Error‑correction level (0‑8). Higher values increase redundancy. | `2` |
| `generator.Parameters.Barcode.Pdf417.SecurityLevel` | Number of error‑correction codewords. | `2` |
| `generator.Parameters.Barcode.Pdf417.Margin` | White margin around the barcode (pixels). | `10` |

Experiment with these values to meet specific scanner requirements or visual constraints.

## How compact mode works – deeper dive

Compact mode works by **truncating** the symbol after the last data row. The library determines the minimal number of rows needed to store your payload and discards any empty padding rows. This reduces the overall height, which is especially useful for mobile ticketing where screen real estate is limited.

> **Pro tip:** When you enable `Truncate`, always test the barcode with your target scanner. Some legacy scanners expect the full‑size symbol and may reject truncated versions. Modern scanners, however, handle compact PDF417 without issues.

## Dynamically calculating column count

If you need a barcode that fits within a specific width, compute the column count based on the desired module size:

```csharp
int targetWidthInPixels = 300; // Approx. 2 inches at 150 dpi
int moduleSize = 2;            // Must match XDimension.Pixels
int columns = targetWidthInPixels / moduleSize;
generator.Parameters.Barcode.Pdf417.Columns = Math.Max(1, columns);
```

Adjusting the column count at runtime lets you generate barcodes that adapt to different label sizes or UI components.

## Expected output

Running the program creates a file named **CompactPdf417.png** in the project folder. The image looks similar to the illustration below:

![Compact PDF417 barcode rendered as a PNG image](https://example.com/placeholder.png){: .center-image alt="Compact PDF417 barcode rendered as a PNG image"}

The barcode contains the Unicode string `"Åspóse.Barcóde©"` and is rendered in compact mode, so it occupies fewer rows than a standard PDF417 symbol.

## Common pitfalls and how to avoid them

1. **Unicode characters not rendering** – Ensure the source string is encoded as UTF‑8. The `BarcodeGenerator` constructor handles this automatically, but if you read the text from a file, open it with `Encoding.UTF8`.  
2. **X‑dimension too small** – Values below `1` pixel can produce blurry output on high‑resolution printers. Stick to `1` px or higher.  
3. **Scanner incompatibility with compact mode** – Test with the actual hardware. If a scanner fails, set `Truncate = false` as a fallback.  
4. **File‑path issues** – Use an absolute path or `Path.Combine(Environment.CurrentDirectory, "output.png")` to avoid permission errors.

## Full source code recap

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

namespace Pdf417Demo
{
    class Program
    {
        static void Main(string[] args) => GeneratePdf417();

        private static void GeneratePdf417()
        {
            var generator = new BarcodeGenerator(EncodeTypes.Pdf417, "Åspóse.Barcóde©");
            generator.Parameters.Barcode.XDimension.Pixels = 2;
            generator
## What Should You Learn Next?


The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step-by-step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [Generate PDF417 Barcodes with Aspose.BarCode for .NET – Compact PDF417 Encoding](/barcode/english/net/compact-pdf417-encoding/)
- [Generate PDF417 barcode as PNG in C# – step‑by‑step guide](/barcode/english/net/compact-pdf417-encoding/generate-pdf417-barcode-as-png-in-c-step-by-step-guide/)
- [How to generate micro pdf417 barcode in C# – step‑by‑step guide](/barcode/english/net/compact-pdf417-encoding/how-to-generate-micro-pdf417-barcode-in-c-step-by-step-guide/)