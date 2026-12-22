---
category: general
date: 2026-12-22
description: Lär dig hur du läser streckkoder från en bild i C# med ett komplett streckkodsläsareexempel
  som hanterar Macro PDF417‑fält.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- read barcodes from image
- c# barcode reader example
- macro pdf417 decoding
- barcode processing C#
- Aspose.BarCode tutorial
language: sv
lastmod: 2026-12-22
og_description: Läs streckkoder från en bild med C# med ett komplett streckkodsläsare‑exempel.
  Följ steg‑för‑steg‑guiden för att avkoda Macro PDF417 och komma åt utökade fält.
og_image_alt: Screenshot showing C# console output after reading barcodes from an
  image
og_title: Läs av streckkoder från bild i C# – komplett exempel på streckkodsläsare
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
title: Hur man läser streckkoder från en bild med ett C#‑exempel på streckkodsläsare
url: /sv/net/one-dimensional-barcode-types/how-to-read-barcodes-from-image-with-a-c-barcode-reader-exam/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hur du läser streckkoder från en bild med ett C#‑streckkodsläsareexempel

Om du behöver **läsa streckkoder från bild** i en .NET‑applikation visar den här guiden ett färdigt C#‑streckkodsläsareexempel. I slutet av handledningen har du ett konsolprogram som avkodar en Macro PDF417‑streckkod, skriver ut grunddata och extraherar de utökade Macro PDF417‑fälten.

Att läsa streckkoder från bild är ett vanligt krav för lagersystem, dokumentdigitalisering och mobila skanningsappar. Metoden som demonstreras här fungerar med alla bildfiler som stöds av streckkodsbiblioteket och kan anpassas till andra streckkodssymboler.

## Förutsättningar

* .NET 6 SDK eller senare installerat (koden kompileras också med .NET Framework 4.7.2+)
* En C#‑utvecklingsmiljö såsom Visual Studio 2022, Visual Studio Code eller Rider
* NuGet‑paketet **Aspose.BarCode for .NET** (tillhandahåller klasserna `BarCodeReader`, `DecodeType` och `BarCodeResult`)
* En bildfil som innehåller en Macro PDF417‑streckkod (t.ex. `MacroPdf417.png`)

Lägg till biblioteket i ditt projekt med följande kommando:

```bash
dotnet add package Aspose.BarCode
```

## Läs streckkoder från bild – konfigurera läsaren

Skapa ett nytt konsolprojekt och referera till streckkodsbiblioteket.

```bash
dotnet new console -n BarcodeReaderDemo
cd BarcodeReaderDemo
dotnet add package Aspose.BarCode
```

Öppna `Program.cs` och lägg till de nödvändiga `using`‑direktiven:

```csharp
using System;
using Aspose.BarCode.BarCodeRecognition;
```

Dessa namnrymder exponerar `BarCodeReader`, `DecodeType` och result‑klassarna du kommer att använda.

## Steg 1: Initiera C#‑streckkodsläsaren för en Macro PDF417‑bild

Skapa en `BarCodeReader`‑instans som pekar på bildfilen och talar om för biblioteket vilken symbolik som ska sökas.

```csharp
// Path to the image that contains the Macro PDF417 barcode
const string imagePath = @"YOUR_DIRECTORY\MacroPdf417.png";

// Create a barcode reader configured for Macro PDF417
using (BarCodeReader macroReader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
{
    // The reader is ready – proceed to decode the image
}
```

*Varför detta är viktigt*: Att specificera `DecodeType.MacroPdf417` begränsar skanningen till Macro PDF417‑formatet, vilket förbättrar prestanda och undviker falska positiver från andra streckkodstyper.

## Steg 2: Avkoda alla streckkoder som finns i bilden

En enskild bild kan innehålla flera Macro PDF417‑symboler. Iterera genom samlingen som returneras av `ReadBarCodes()` för att hantera varje.

```csharp
// Decode every barcode found in the image
foreach (BarCodeResult barcode in macroReader.ReadBarCodes())
{
    // Process each barcode instance
}
```

`ReadBarCodes()` returnerar en `IEnumerable<BarCodeResult>` som du kan iterera säkert inom `using`‑blocket.

## Steg 3: Skriv ut grundläggande streckkodsinformation

Inuti loopen skriver du ut de vanligaste fälten: typnamnet och den avkodade texten.

```csharp
Console.WriteLine($"CodeType: {barcode.CodeTypeName}");
Console.WriteLine($"CodeText: {barcode.CodeText}");
```

`CodeTypeName` visar den exakta symboliken (t.ex. “MacroPdf417”), medan `CodeText` innehåller de råa data som kodats i streckkoden.

## Steg 4: Åtkomst till Macro PDF417‑specifika utökade fält

Macro PDF417 lägger till metadata som hjälper till att rekonstruera flerdelade dokument. Aspose.BarCode SDK exponerar dessa fält via egenskapen `Extended.Pdf417`.

```csharp
Console.WriteLine($"MacroPdf417FileID: {barcode.Extended.Pdf417.MacroPdf417FileID}");
Console.WriteLine($"MacroPdf417SegmentID: {barcode.Extended.Pdf417.MacroPdf417SegmentID}");
Console.WriteLine($"MacroPdf417SegmentCount: {barcode.Extended.Pdf417.MacroPdf417SegmentCount}");
Console.WriteLine($"MacroPdf417FileName: {barcode.Extended.Pdf417.MacroPdf417FileName}");
```

*Varför dessa fält är användbara*  

* **MacroPdf417FileID** identifierar unikt den logiska filen över alla segment.  
* **MacroPdf417SegmentID** anger sekvensnumret för det aktuella segmentet.  
* **MacroPdf417SegmentCount** visar hur många segment som tillhör filen.  
* **MacroPdf417FileName** lagrar det ursprungliga filnamnet, vilket kan användas för återuppbyggnad.

## Fullständigt körbart exempel

Nedan är den kompletta `Program.cs`‑filen som kombinerar alla steg. Ersätt `YOUR_DIRECTORY` med den faktiska sökvägen till din bild.



## Vad bör du lära dig härnäst?

Följande handledningar täcker närbesläktade ämnen som bygger på teknikerna som demonstreras i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationsmetoder i dina egna projekt.

- [c# streckkodsläsare‑handledning – läs Macro PDF417‑streckkoder steg för steg med GroupDocs.Barcode](/barcode/english/net/compact-pdf417-encoding/c-barcode-reader-tutorial-read-macro-pdf417-barcodes-step-by/)
- [Hur man läser macro PDF417‑streckkod i C# med Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-read-macro-pdf417-barcode-in-c-with-aspose-barcode/)
- [Hur man avkodar PDF417‑streckkoder i C# och läser streckkodsbilder i C#](/barcode/english/net/compact-pdf417-encoding/how-to-decode-pdf417-barcodes-in-c-and-read-barcode-image-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}