---
category: general
date: 2026-12-19
description: Learn how to set barcode height with a barcode generator C# and generate
  Planet barcode images. Complete step‑by‑step guide with full code.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- barcode generator C#
- generate planet barcode
- how to set barcode height
- C# barcode library
- Aspose.BarCode C#
language: en
lastmod: 2026-12-19
og_description: Barcode generator C# lets you generate Planet barcode images and control
  bar height. Follow this guide to set exact heights and save PNG files.
og_image_alt: Sample output of barcode generator C# creating a Planet barcode with
  custom height
og_title: Barcode generator C# – create Planet and RM4SCC barcodes
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: Learn how to set barcode height with a barcode generator C# and generate
    Planet barcode images. Complete step‑by‑step guide with full code.
  headline: How to use a barcode generator C# for Planet and RM4SCC barcodes
  type: TechArticle
- description: Learn how to set barcode height with a barcode generator C# and generate
    Planet barcode images. Complete step‑by‑step guide with full code.
  name: How to use a barcode generator C# for Planet and RM4SCC barcodes
  steps:
  - name: Expected output
    text: '| File name | Description | |-----------|-------------| | `PlanetAutoHeight.png`
      | Planet barcode with automatically calculated height. | | `RM4SCCAutoHeight.png`
      | RM4SCC barcode with automatic height. | | `PlanetHeight100.png` | Planet barcode
      forced to 100 px bar height. | | `RM4SCCHeight100.png`'
  - name: Changing DPI for high‑resolution printing
    text: 'If your final output is a print‑ready PDF, increase the image resolution
      before saving:'
  - name: Using other image formats
    text: The `BarCodeImageFormat` enum supports `Jpeg`, `Bmp`, `Gif`, and `Tiff`.
      Choose the format that matches your downstream workflow.
  - name: Handling invalid input
    text: The generator throws `ArgumentException` when the data string does not meet
      the symbology’s requirements. Wrap calls in `try / catch` to provide graceful
      error messages.
  type: HowTo
tags:
- barcode
- C#
- Aspose
title: How to use a barcode generator C# for Planet and RM4SCC barcodes
url: /python-java/general/how-to-use-a-barcode-generator-c-for-planet-and-rm4scc-barco/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# How to use a barcode generator C# for Planet and RM4SCC barcodes

If you need a **barcode generator C#** that lets you generate Planet barcode images and control the exact bar height, this tutorial shows you exactly how. You’ll see both automatic sizing and fixed‑height techniques, plus the reasoning behind each setting.

A barcode generator C# is useful for postal applications, inventory systems, and any scenario where you must embed machine‑readable data in a document. By the end of this guide you can:

* Generate Planet and RM4SCC barcodes programmatically.  
* Choose between automatic height calculation and a custom height of 100 px.  
* Save the results as PNG files ready for printing or web use.

No external documentation is required—everything you need is included in the code snippets below.

## Prerequisites

* .NET 6.0 or later (the sample works with .NET Framework 4.7+ as well).  
* Visual Studio 2022 or any C# IDE you prefer.  
* The **Aspose.BarCode for .NET** NuGet package (the most widely‑used barcode generator C# library).  

```bash
dotnet add package Aspose.BarCode
```

> **Pro tip:** Use the latest stable version of Aspose.BarCode to benefit from bug fixes and new barcode symbologies.

## Step 1: Set up the project and import namespaces

Create a new console application and add the required `using` directives. This step establishes the environment for the **barcode generator C#**.

```csharp
using System;
using Aspose.BarCode.Generation;
using Aspose.BarCode;
using Aspose.BarCode.Image;

namespace BarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // Define a folder where PNG files will be saved.
            string outputFolder = @"C:\Barcodes";
            // Ensure the folder exists.
            System.IO.Directory.CreateDirectory(outputFolder);
```

The `Aspose.BarCode.Generation` namespace contains the `BarcodeGenerator` class, the core of the **barcode generator C#** API.

## Step 2: Generate a Planet barcode with automatic height

When you don’t specify a height, the library calculates an optimal size based on the X‑dimension. This is the quickest way to **generate planet barcode** images.

```csharp
            // Step 2‑a: Create a Planet barcode generator.
            BarcodeGenerator planetAuto = new BarcodeGenerator(EncodeTypes.Planet, "123456");
            // Set the narrow bar width (X‑dimension) to 4 px.
            planetAuto.Parameters.Barcode.XDimension.Pixels = 4;
            // Save as PNG; height is automatically determined.
            planetAuto.Save($"{outputFolder}\\PlanetAutoHeight.png", BarCodeImageFormat.Png);
```

**Why it works:** The `BarHeight` property remains at its default value (`-1`), which tells the engine to compute the height that best fits the chosen symbology and X‑dimension.

## Step 3: Generate an RM4SCC barcode with automatic height

RM4SCC is the Finnish postal barcode. The same automatic‑height approach applies.

```csharp
            // Step 3‑a: Create an RM4SCC barcode generator.
            BarcodeGenerator rm4sccAuto = new BarcodeGenerator(EncodeTypes.RM4SCC, "123456");
            rm4sccAuto.Parameters.Barcode.XDimension.Pixels = 4;
            rm4sccAuto.Save($"{outputFolder}\\RM4SCCAutoHeight.png", BarCodeImageFormat.Png);
```

Now you have two PNG files where the library chose the best bar height for each symbology.

## Step 4: How to set barcode height – fixed 100 px for Planet

If you need a precise visual layout, you must answer **how to set barcode height**. The `BarHeight.Pixels` property lets you lock the height.

```csharp
            // Step 4‑a: Planet barcode with a fixed height of 100 px.
            BarcodeGenerator planetFixed = new BarcodeGenerator(EncodeTypes.Planet, "123456");
            planetFixed.Parameters.Barcode.XDimension.Pixels = 4;
            planetFixed.Parameters.Barcode.BarHeight.Pixels = 100; // <-- fixed height
            planetFixed.Save($"{outputFolder}\\PlanetHeight100.png", BarCodeImageFormat.Png);
```

Setting `BarHeight.Pixels` overrides the automatic calculation, guaranteeing that the rendered bars are exactly 100 px tall regardless of the X‑dimension.

## Step 5: How to set barcode height – fixed 100 px for RM4SCC

The same property works for RM4SCC. This demonstrates that **how to set barcode height** is consistent across symbologies.

```csharp
            // Step 5‑a: RM4SCC barcode with a fixed height of 100 px.
            BarcodeGenerator rm4sccFixed = new BarcodeGenerator(EncodeTypes.RM4SCC, "123456");
            rm4sccFixed.Parameters.Barcode.XDimension.Pixels = 4;
            rm4sccFixed.Parameters.Barcode.BarHeight.Pixels = 100; // <-- fixed height
            rm4sccFixed.Save($"{outputFolder}\\RM4SCCHeight100.png", BarCodeImageFormat.Png);
        }
    }
}
```

### Expected output

| File name | Description |
|-----------|-------------|
| `PlanetAutoHeight.png` | Planet barcode with automatically calculated height. |
| `RM4SCCAutoHeight.png` | RM4SCC barcode with automatic height. |
| `PlanetHeight100.png` | Planet barcode forced to 100 px bar height. |
| `RM4SCCHeight100.png` | RM4SCC barcode forced to 100 px bar height. |

Open any of the PNG files in an image viewer; you’ll see that the fixed‑height images have taller bars while the automatic versions keep the default proportions.

## Step 6: Common variations and edge cases

### Changing DPI for high‑resolution printing
If your final output is a print‑ready PDF, increase the image resolution before saving:

```csharp
planetFixed.Parameters.ImageResolution = 300; // DPI
planetFixed.Save($"{outputFolder}\\PlanetHeight100_300dpi.png", BarCodeImageFormat.Png);
```

### Using other image formats
The `BarCodeImageFormat` enum supports `Jpeg`, `Bmp`, `Gif`, and `Tiff`. Choose the format that matches your downstream workflow.

### Handling invalid input
The generator throws `ArgumentException` when the data string does not meet the symbology’s requirements. Wrap calls in `try / catch` to provide graceful error messages.

```csharp
try
{
    // generation code here
}
catch (ArgumentException ex)
{
    Console.WriteLine($"Invalid barcode data: {ex.Message}");
}
```

## Step 7: Pro tips for a robust barcode generator C# implementation

* **Consistent X‑dimension:** Keep the `XDimension.Pixels` value the same across all barcodes in a single document to avoid visual jitter.
* **Color customization:** Use `ForegroundColor` and `BackgroundColor` if you need non‑black bars.
* **Batch generation:** Loop over a collection of data strings to create a batch of PNG files—ideal for mailing labels.

```csharp
string[] values = { "123456", "654321", "112233" };
foreach (var val in values)
{
    var gen = new BarcodeGenerator(EncodeTypes.Planet, val);
    gen.Parameters.Barcode.XDimension.Pixels = 4;
    gen.Parameters.Barcode.BarHeight.Pixels = 100;
    gen.Save($"{outputFolder}\\Planet_{val}.png", BarCodeImageFormat.Png);
}
```

## Conclusion

You now have a complete **barcode generator C#** example that shows both how to **generate planet barcode** images and **how to set barcode height** for precise layout control. By adjusting `BarHeight.Pixels` you can switch between automatic sizing and a fixed 100 px height for any supported symbology.

Next, explore other features of Aspose.BarCode such as:

* Adding human‑readable text beneath the barcode.  
* Exporting directly to PDF for printable shipping labels.  
* Using the `EncodeTypes` enum to generate QR codes, Code‑128, DataMatrix, and more.

Experiment with different X‑dimensions, colors, and output formats to tailor the **barcode generator C#** to your project’s exact requirements. Happy coding!


## What Should You Learn Next?


The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step-by-step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [How to set width and generate a Planet barcode in C#](/barcode/english/python-java/general/how-to-set-width-and-generate-a-planet-barcode-in-c/)
- [Barcode generator example in C# – set width and height](/barcode/english/python-java/general/barcode-generator-example-in-c-set-width-and-height/)
- [How to save barcode images with Barcode Generator C# – step‑by‑step guide](/barcode/english/python-java/general/how-to-save-barcode-images-with-barcode-generator-c-step-by/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}