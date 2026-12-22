---
category: general
date: 2026-12-22
description: Learn how to read barcodes from image in C# using a complete barcode
  reader example that handles Macro PDF417 fields.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- read barcodes from image
- c# barcode reader example
- macro pdf417 decoding
- barcode processing C#
- Aspose.BarCode tutorial
language: en
lastmod: 2026-12-22
og_description: Read barcodes from image with C# using a full barcode reader example.
  Follow the step‑by‑step guide to decode Macro PDF417 and access extended fields.
og_image_alt: Screenshot showing C# console output after reading barcodes from an
  image
og_title: Read barcodes from image in C# – complete barcode reader example
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Learn how to read barcodes from image in C# using a complete barcode
    reader example that handles Macro PDF417 fields.
  headline: How to read barcodes from image with a C# barcode reader example
  type: TechArticle
tags:
- barcode
- C#
- image processing
title: How to read barcodes from image with a C# barcode reader example
url: /net/one-dimensional-barcode-types/how-to-read-barcodes-from-image-with-a-c-barcode-reader-exam/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# How to read barcodes from image with a C# barcode reader example

If you need to **read barcodes from image** in a .NET application, this guide shows you a ready‑to‑run C# barcode reader example. By the end of the tutorial you will have a console program that decodes a Macro PDF417 barcode, prints the basic data, and extracts the extended Macro PDF417 fields.

Reading barcodes from image is a common requirement for inventory systems, document digitization, and mobile scanning apps. The approach demonstrated here works with any image file supported by the barcode library and can be adapted to other barcode symbologies.

## Prerequisites

Before you start, make sure you have:

* .NET 6 SDK or later installed (the code also compiles with .NET Framework 4.7.2+)
* A C# development environment such as Visual Studio 2022, Visual Studio Code, or Rider
* The **Aspose.BarCode for .NET** NuGet package (provides `BarCodeReader`, `DecodeType`, and `BarCodeResult` classes)
* An image file that contains a Macro PDF417 barcode (e.g., `MacroPdf417.png`)

Add the library to your project with the following command:

```bash
dotnet add package Aspose.BarCode
```

## Read barcodes from image – set up the reader

Create a new console project and reference the barcode library.

```bash
dotnet new console -n BarcodeReaderDemo
cd BarcodeReaderDemo
dotnet add package Aspose.BarCode
```

Open `Program.cs` and add the required `using` directives:

```csharp
using System;
using Aspose.BarCode.BarCodeRecognition;
```

These namespaces expose the `BarCodeReader`, `DecodeType`, and result classes you will use.

## Step 1: Initialize the C# barcode reader for a Macro PDF417 image

Create a `BarCodeReader` instance that points to the image file and tells the library which symbology to look for.

```csharp
// Path to the image that contains the Macro PDF417 barcode
const string imagePath = @"YOUR_DIRECTORY\MacroPdf417.png";

// Create a barcode reader configured for Macro PDF417
using (BarCodeReader macroReader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
{
    // The reader is ready – proceed to decode the image
}
```

*Why this matters*: Specifying `DecodeType.MacroPdf417` limits the scan to the Macro PDF417 format, which improves performance and avoids false positives from other barcode types.

## Step 2: Decode all barcodes present in the image

A single image can contain multiple Macro PDF417 symbols. Iterate through the collection returned by `ReadBarCodes()` to handle each one.

```csharp
// Decode every barcode found in the image
foreach (BarCodeResult barcode in macroReader.ReadBarCodes())
{
    // Process each barcode instance
}
```

`ReadBarCodes()` returns an `IEnumerable<BarCodeResult>` that you can enumerate safely inside the `using` block.

## Step 3: Output basic barcode information

Inside the loop, print the most common fields: the type name and the decoded text.

```csharp
Console.WriteLine($"CodeType: {barcode.CodeTypeName}");
Console.WriteLine($"CodeText: {barcode.CodeText}");
```

`CodeTypeName` tells you the exact symbology (e.g., “MacroPdf417”), while `CodeText` contains the raw data encoded in the barcode.

## Step 4: Access Macro PDF417 specific extended fields

Macro PDF417 adds metadata that helps reconstruct multi‑segment documents. The Aspose.BarCode SDK exposes these fields through the `Extended.Pdf417` property.

```csharp
Console.WriteLine($"MacroPdf417FileID: {barcode.Extended.Pdf417.MacroPdf417FileID}");
Console.WriteLine($"MacroPdf417SegmentID: {barcode.Extended.Pdf417.MacroPdf417SegmentID}");
Console.WriteLine($"MacroPdf417SegmentCount: {barcode.Extended.Pdf417.MacroPdf417SegmentCount}");
Console.WriteLine($"MacroPdf417FileName: {barcode.Extended.Pdf417.MacroPdf417FileName}");
```

*Why these fields are useful*  

* **MacroPdf417FileID** uniquely identifies the logical file across all segments.  
* **MacroPdf417SegmentID** indicates the sequence number of the current segment.  
* **MacroPdf417SegmentCount** reveals how many segments belong to the file.  
* **MacroPdf417FileName** stores the original filename, which can be used for reconstruction.

## Complete runnable example

Below is the full `Program.cs` file that combines all steps. Replace `YOUR_DIRECTORY` with the actual path to your image.

```csharp
using System;
using Aspose.BarCode.BarCodeRecognition;

namespace BarcodeReaderDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // Path to the image that contains the Macro PDF417 barcode
            const string imagePath = @"YOUR_DIRECTORY\MacroPdf417.png";

            // Create a barcode reader configured for Macro PDF417
            using (BarCodeReader macroReader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
            {
                // Decode every barcode found in the image
                foreach (BarCodeResult barcode in macroReader.ReadBarCodes())
                {
                    // Basic information
                    Console.WriteLine($"CodeType: {barcode.CodeTypeName}");
                    Console.WriteLine($"CodeText: {barcode.CodeText}");

                    // Extended Macro PDF417 fields
                    Console.WriteLine($"MacroPdf417FileID: {barcode.Extended.Pdf417.MacroPdf417FileID}");
                    Console.WriteLine($"MacroPdf417SegmentID: {barcode.Extended.Pdf417.MacroPdf417SegmentID}");
                    Console.WriteLine($"MacroPdf417SegmentCount: {barcode.Extended.Pdf417.MacroPdf417SegmentCount}");
                    Console.WriteLine($"MacroPdf417FileName: {barcode.Extended.Pdf417.MacroPdf417FileName}");


## What Should You Learn Next?


The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step-by-step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [c# barcode reader tutorial – read Macro PDF417 barcodes step by step using GroupDocs.Barcode](/barcode/english/net/compact-pdf417-encoding/c-barcode-reader-tutorial-read-macro-pdf417-barcodes-step-by/)
- [How to read macro PDF417 barcode in C# with Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-read-macro-pdf417-barcode-in-c-with-aspose-barcode/)
- [How to decode PDF417 barcodes in C# and read barcode image C#](/barcode/english/net/compact-pdf417-encoding/how-to-decode-pdf417-barcodes-in-c-and-read-barcode-image-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}