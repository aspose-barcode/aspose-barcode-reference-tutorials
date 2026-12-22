---
category: general
date: 2026-12-22
description: Как сгенерировать изображение штрихкода с помощью Aspose.BarCode для
  .NET. Узнайте, как создать штрихкод PDF417 с полями MacroPdf417 и сохранить его
  в формате PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to generate barcode image
- how to create pdf417 barcode
- Aspose.BarCode C#
- MacroPdf417 example
- barcode image PNG
language: ru
lastmod: 2026-12-22
og_description: Как сгенерировать изображение штрихкода и создать PNG MacroPdf417
  с помощью Aspose.BarCode для .NET. Следуйте этому полному пошаговому руководству.
og_image_alt: Screenshot of a generated MacroPdf417 barcode image produced by Aspose.BarCode
  in C#
og_title: Как сгенерировать изображение штрихкода с помощью Aspose.BarCode – руководство
  по C#
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: How to generate barcode image using Aspose.BarCode for .NET. Learn
    to create a PDF417 barcode with MacroPdf417 fields and save it as PNG.
  headline: How to generate barcode image with Aspose.BarCode in C#
  type: TechArticle
tags:
- barcode
- C#
- Aspose
- PDF417
title: Как сгенерировать изображение штрихкода с помощью Aspose.BarCode в C#
url: /ru/net/compact-pdf417-encoding/how-to-generate-barcode-image-with-aspose-barcode-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Как сгенерировать изображение штрихкода с Aspose.BarCode на C#

Если вам нужно **создать изображение штрихкода** для рабочего процесса автоматизации документов, это руководство покажет вам точные шаги. Вы также узнаете, **как создать штрихкод pdf417**, соответствующий спецификации MacroPdf417, всё в одном автономном C#‑приложении.

Генерация изображения штрихкода — распространённая задача при создании транспортных этикеток, систем учёта запасов или защищённых документов. К концу этого руководства у вас будет готовое консольное приложение, которое выводит PNG‑файл с полностью настроенным символом MacroPdf417.

## Prerequisites

Before you start, make sure you have:

* .NET 6.0 SDK or later installed  
* Visual Studio 2022 (or any IDE that supports .NET)  
* An active license for **Aspose.BarCode for .NET** (a free trial works for development)

Add the Aspose.BarCode NuGet package to your project:

```bash
dotnet add package Aspose.BarCode
```

The package provides the `BarcodeGenerator` class used throughout this tutorial.

## Overview of MacroPdf417

MacroPdf417 is an extension of the standard PDF417 2‑D barcode. It lets you split a large payload across multiple barcode symbols and then reassemble them later. The macro fields you set—file ID, segment ID, total segment count, etc.—allow a scanner to recognize the relationship between symbols.

Aspose.BarCode exposes these fields through the `Parameters.Barcode.Pdf417` property group, so you only need to assign values; the library handles encoding and checksum calculation.

## Шаг 1: Как сгенерировать изображение штрихкода – создать генератор

The first step is creating a `BarcodeGenerator` instance for the **MacroPdf417** symbology and providing the text you want to encode. The text may contain Unicode characters, which the library supports out of the box.

```csharp
using Aspose.BarCode.Generation;
using Aspose.BarCode;

// Create a generator for MacroPdf417 with Unicode text
using (BarcodeGenerator generator = new BarcodeGenerator(EncodeTypes.MacroPdf417, "Åspóse.Barcóde©"))
{
    // The generator is now ready for further configuration
```

> **Why this matters:** Instantiating the generator with the correct `EncodeTypes` tells the engine to treat the data as a MacroPdf417 symbol. The Unicode string demonstrates that the library can handle non‑ASCII characters without additional steps.

## Шаг 2: Как сгенерировать изображение штрихкода – задать базовый внешний вид

A readable barcode needs an appropriate module size and column count. The `XDimension` property controls the width of a single module (the smallest bar or space). Adjusting `Columns` influences the overall shape and data capacity.

```csharp
    // Define basic appearance
    generator.Parameters.Barcode.XDimension = 2.0;   // width of a single module in points
    generator.Parameters.Barcode.Pdf417.Columns = 5; // number of columns in the symbol
```

> **Pro tip:** An `XDimension` of 2 points works well for screen‑display PNGs. Increase the value for high‑resolution print output.

## Шаг 3: Как создать pdf417 штрихкод – задать специфические поля MacroPdf417

MacroPdf417 requires several auxiliary fields. These fields are optional in a regular PDF417 but mandatory for a macro‑enabled symbol when you intend to split data across multiple barcodes.

```csharp
    // MacroPdf417 fields
    generator.Parameters.Barcode.Pdf417.MacroPdf417FileID = 12345678;               // unique file identifier
    generator.Parameters.Barcode.Pdf417.MacroPdf417SegmentID = 12;                  // this segment's index (0‑based)
    generator.Parameters.Barcode.Pdf417.MacroPdf417SegmentsCount = 20;             // total number of segments
    generator.Parameters.Barcode.Pdf417.MacroPdf417FileName = "file01";             // logical file name
    generator.Parameters.Barcode.Pdf417.MacroPdf417Checksum = 1234;                // optional CCITT‑16 checksum
    generator.Parameters.Barcode.Pdf417.MacroPdf417FileSize = 400_000;              // file size in bytes
    generator.Parameters.Barcode.Pdf417.MacroPdf417TimeStamp = new DateTime(2019, 11, 1);
    generator.Parameters.Barcode.Pdf417.MacroPdf417Addressee = "street";
    generator.Parameters.Barcode.Pdf417.MacroPdf417Sender = "aspose";
    generator.Parameters.Barcode.Pdf417.MacroPdf417Terminator = Pdf417MacroTerminator.Set;
```

> **Why each field is important:**  
> * `MacroPdf417FileID` uniquely identifies the whole data set across all segments.  
> * `MacroPdf417SegmentID` tells the decoder which part of the sequence this symbol represents.  
> * `MacroPdf417SegmentsCount` lets the scanner know when it has collected the complete set.  
> * `MacroPdf417Checksum` adds error‑detection capability, especially useful for large files.

If you omit any of these fields, the generated barcode will still be a valid PDF417, but it will not be recognized as a macro symbol by compliant readers.

## Шаг 4: Как сгенерировать изображение штрихкода – сохранить PNG‑файл

Finally, write the barcode to an image file. Aspose.BarCode supports PNG, JPEG, BMP, GIF, and TIFF. PNG is lossless and ideal for further processing.

```csharp
    // Save the barcode as PNG
    generator.Save("MacroPdf417.png", BarCodeImageFormat.Png);
}
```

The resulting file, **MacroPdf417.png**, contains a clear, high‑contrast MacroPdf417 symbol ready for printing or embedding in PDFs.

## Full, runnable example

Copy the code below into a new console project (`dotnet new console`) and run it. The program creates the PNG in the project’s output folder.



## Что вам следует изучить дальше?

The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step-by-step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [Как создать изображение штрихкода PDF417 с Aspose.BarCode в .NET](/barcode/english/net/compact-pdf417-encoding/how-to-create-barcode-image-with-aspose-barcode-pdf417/)
- [Как сгенерировать изображение штрихкода с MacroPdf417 на C#](/barcode/english/net/compact-pdf417-encoding/how-to-generate-barcode-image-with-macropdf417-in-c/)
- [Как создать микрошрихкод pdf417 и сгенерировать PNG на C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-and-generate-png-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}