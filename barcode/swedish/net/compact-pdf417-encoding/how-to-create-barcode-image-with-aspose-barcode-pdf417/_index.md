---
category: general
date: 2026-11-30
description: Skapa streckkodbild med Aspose.BarCode PDF417 i C#. Följ den här streckkodsgeneratorhandledningen
  för snabba resultat.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create barcode image
- barcode generator tutorial
- aspose barcode pdf417
language: sv
lastmod: 2026-11-30
og_description: Skapa streckkodbild med Aspose.BarCode PDF417 i C#. Denna handledning
  för streckkodsgeneratorn visar dig steg för steg.
og_image_alt: Screenshot showing a generated barcode image created with Aspose Barcode
  PDF417
og_title: Hur du skapar en streckkodbild med Aspose Barcode PDF417
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Create barcode image using Aspose.BarCode PDF417 in C#. Follow this
    barcode generator tutorial for quick results.
  headline: How to create barcode image with Aspose Barcode PDF417
  type: TechArticle
- description: Create barcode image using Aspose.BarCode PDF417 in C#. Follow this
    barcode generator tutorial for quick results.
  name: How to create barcode image with Aspose Barcode PDF417
  steps:
  - name: Initialise the barcode generator
    text: Create a `BarcodeGenerator` instance for the `MacroPdf417` symbology and
      supply the text you want to encode. The constructor automatically configures
      the generator for PDF417‑type barcodes.
  - name: Set basic appearance parameters
    text: Adjust the visual size of the barcode. `XDimension.Pixels` controls the
      width of a single module, while `Pdf417.Columns` sets how many columns appear
      in each row.
  - name: Define Macro PDF417 metadata (file segmentation)
    text: Macro PDF417 lets you embed information such as file ID, segment number,
      total segments, and a checksum. These fields are optional but essential when
      you need to split a large file across multiple barcodes.
  - name: Save the barcode as a PNG image
    text: Finally, write the generated barcode to disk. The `BarCodeImageFormat.Png`
      option produces a lossless image that retains sharp edges.
  type: HowTo
tags:
- barcode
- Aspose
- PDF417
title: Hur man skapar en streckkodbild med Aspose Barcode PDF417
url: /sv/net/compact-pdf417-encoding/how-to-create-barcode-image-with-aspose-barcode-pdf417/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Så skapar du streckkodbild med Aspose Barcode PDF417

Om du behöver **skapa streckkodbild** i en .NET‑applikation gör Aspose.BarCode jobbet enkelt. Den här guiden leder dig genom en komplett **barcode generator tutorial** som producerar en Macro PDF417‑streckkod, sparar den som PNG och låter dig justera all relevant metadata. Du kommer att lära dig hur du installerar biblioteket, konfigurerar Macro PDF417‑parametrar och verifierar resultatet. Inga externa verktyg krävs—bara en aktuell .NET‑runtime och Aspose.BarCode‑NuGet‑paketet.

## Förutsättningar

* .NET 6.0 SDK eller senare installerat (koden fungerar också med .NET Framework 4.6+).  
* Visual Studio 2022 (eller någon IDE som stödjer C#).  
* Internetåtkomst för att ladda ner **Aspose.BarCode**‑NuGet‑paketet.

Om någon av dessa saknas, installera dem först; resten av guiden förutsätter en fungerande utvecklingsmiljö.

## Barcode generator tutorial: installera Aspose.BarCode

1. Öppna din lösning i Visual Studio.  
2. Högerklicka på projektet → **Manage NuGet Packages…**.  
3. Sök efter `Aspose.BarCode` och klicka på **Install**.  
4. När paketet har återställts, lägg till de nödvändiga `using`‑direktiven högst upp i din fil:

```csharp
using System;
using Aspose.BarCode.Generation;
using Aspose.BarCode;
```

> **Pro tip:** Sikta på `net6.0` eller högre för att dra nytta av de senaste prestandaförbättringarna i Aspose.BarCode.

## Så skapar du streckkodbild med Aspose Barcode PDF417

Kärnan i guiden är en fyrstegsprocess som speglar det ursprungliga kodexemplet men lägger till kontext, felhantering och kommentarer.

### Steg 1: Initiera streckkodsgeneratorn

Skapa en `BarcodeGenerator`‑instans för `MacroPdf417`‑symbologin och ange den text du vill koda. Konstruktorn konfigurerar automatiskt generatorn för PDF417‑typ streckkoder.

```csharp
// Initialise the generator with Macro PDF417 and the payload text
using (BarcodeGenerator generator = new BarcodeGenerator(
           EncodeTypes.MacroPdf417,
           "Åspóse.Barcóde©"))
{
    // All further configuration occurs inside this using block
```

*Varför detta är viktigt:* `EncodeTypes.MacroPdf417`‑enumet talar om för Aspose att använda Macro PDF417‑formatet, som stödjer metadata för filsegmentering som är användbar för stora dokument.

### Steg 2: Ställ in grundläggande utseendeparametrar

Justera den visuella storleken på streckkoden. `XDimension.Pixels` styr bredden på en enskild modul, medan `Pdf417.Columns` anger hur många kolumner som visas i varje rad.

```csharp
    // Visual appearance
    generator.Parameters.Barcode.XDimension.Pixels = 2;   // module width
    generator.Parameters.Barcode.Pdf417.Columns = 5;    // columns per row
```

*Varför detta är viktigt:* En mindre `XDimension` ger en högre upplösning, men mycket små värden kan göra streckkoden oläslig på låg‑dpi‑skannrar.

### Steg 3: Definiera Macro PDF417‑metadata (filsegmentering)

Macro PDF417 låter dig bädda in information som fil‑ID, segmentnummer, totalt antal segment och en kontrollsumma. Dessa fält är valfria men nödvändiga när du behöver dela upp en stor fil över flera streckkoder.

```csharp
    // Macro PDF417 metadata
    generator.Parameters.Barcode.Pdf417.MacroPdf417FileID = 12345678;
    generator.Parameters.Barcode.Pdf417.MacroPdf417SegmentID = 12;
    generator.Parameters.Barcode.Pdf417.MacroPdf417SegmentsCount = 20;
    generator.Parameters.Barcode.Pdf417.MacroPdf417FileName = "file01";
    generator.Parameters.Barcode.Pdf417.MacroPdf417Checksum = 1234; // CCITT‑16 example
    generator.Parameters.Barcode.Pdf417.MacroPdf417FileSize = 400_000; // bytes
    generator.Parameters.Barcode.Pdf417.MacroPdf417TimeStamp = new DateTime(2019, 11, 1);
    generator.Parameters.Barcode.Pdf417.MacroPdf417Addressee = "street";
    generator.Parameters.Barcode.Pdf417.MacroPdf417Sender = "aspose";
    generator.Parameters.Barcode.Pdf417.MacroPdf417Terminator = Pdf417MacroTerminator.Set;
```

*Varför detta är viktigt:* Varje egenskap mappar direkt till ett segment av Macro PDF417‑kontrollblocket. När en skanner läser streckkoden kan den återskapa den ursprungliga filen med hjälp av dessa värden.

### Steg 4: Spara streckkoden som en PNG‑bild

Slutligen skriver du den genererade streckkoden till disk. `BarCodeImageFormat.Png`‑alternativet skapar en förlustfri bild som behåller skarpa kanter.

```csharp
    // Persist the barcode as PNG
    string outputPath = @"YOUR_DIRECTORY\ExtPDF417Meta.png";
    generator.Save(outputPath, BarCodeImageFormat.Png);
}
```

> **Resultat:** Efter att programmet har körts visas `ExtPDF417Meta.png` i den angivna mappen. När du öppnar filen visas en högkontrast Macro PDF417‑streckkod som kodar både nyttolast‑texten och den metadata du angav.

## aspose barcode pdf417: verifiera resultatet

Du kan bekräfta att streckkoden innehåller den förväntade datan med någon PDF417‑skannerapp (det finns många gratis mobilappar). Skanna PNG‑filen och kontrollera att:

* Den mänskligt läsbara texten matchar **Åspóse.Barcóde©**.  
* Metadata‑fälten (File ID, Segment ID, etc.) visas i skannarens detaljerade vy.

Om skannern rapporterar fel, dubbelkolla följande:

* `XDimension` är inte inställd på under 1 pixel.  
* Alla numeriska metadata‑värden ligger inom de intervall som PDF417‑specifikationen definierar (t.ex. File ID ≤ 2³²‑1).  
* Filvägen är skrivbar; annars kastas ett `UnauthorizedAccessException`.

## Vanliga variationer och kantfall

| Situation | Justering |
|-----------|-----------|
| **Unicode‑tecken orsakar kodningsproblem** | Se till att källfilen sparas med UTF‑8‑kodning och skicka `EncodeTypes.MacroPdf417` (som stödjer Unicode). |
| **Stora filer kräver mer än 20 segment** | Öka `MacroPdf417SegmentsCount` därefter; det maximalt stödjade värdet är 999. |
| **Högre upplösning behövs för utskrift** | Höj `XDimension.Pixels` till 4 eller 5 och exportera som `BarCodeImageFormat.Tiff` för CMYK‑kompatibel utdata. |
| **Kör på .NET Framework 4.6** | Samma kod fungerar; referera bara till rätt version av Aspose.BarCode‑DLL. |

## Fullt, körbart exempel

Kopiera blocket nedan till ett nytt konsolprojekt (`dotnet new console`) och ersätt `YOUR_DIRECTORY` med en giltig mappväg på din maskin.

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

namespace BarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // Initialise the generator for Macro PDF417
            using (BarcodeGenerator generator = new BarcodeGenerator(
                       EncodeTypes.MacroPdf417,
                       "Åspóse.Barcóde©"))
            {
                // Appearance settings
                generator.Parameters.Barcode.XDimension.Pixels = 2;
                generator.Parameters.Barcode.Pdf417.Columns = 5;

                // Macro PDF417 metadata
                generator.Parameters.Barcode.Pdf417.MacroPdf417FileID = 12345678;
                generator.Parameters.Barcode.Pdf417.MacroPdf417SegmentID = 12;
                generator.Parameters.Barcode.Pdf417.MacroPdf417SegmentsCount = 20;
                generator.Parameters.Barcode.Pdf417.MacroPdf417FileName = "file01";
                generator.Parameters.Barcode.Pdf417.MacroPdf417Checksum = 1234;
                generator.Parameters.Barcode.Pdf417.MacroPdf417FileSize = 400_000;
                generator.Parameters.Barcode.Pdf417.MacroPdf417TimeStamp = new DateTime(2019, 11, 1);
                generator.Parameters.Barcode.Pdf417.MacroPdf417Addressee = "street";
                generator.Parameters.Barcode.Pdf417.MacroPdf417Sender = "aspose";
                generator.Parameters.Barcode.Pdf417.MacroPdf417Terminator = Pdf417MacroTerminator.Set;

                // Save as PNG
                string outputPath = @"YOUR_DIRECTORY\ExtPDF417Meta.png";
                generator.Save(outputPath, BarCodeImageFormat.Png);
                Console.WriteLine($"Barcode image saved to: {outputPath}");
            }
        }
    }
}
```

När programmet körs skrivs en bekräftelserad ut och PNG‑filen skapas. Öppna bilden med någon bildvisare för att se den genererade streckkoden.

## Slutsats

Denna guide visade hur du **skapar streckkodbild** med Aspose.BarCode:s **Macro PDF417**‑implementation. Du installerade biblioteket, konfigurerade utseende och metadata, sparade resultatet och verifierade utdata.  

Härifrån kan du utforska ytterligare **barcode generator tutorial**


## Vad bör du lära dig härnäst?

Följande guider täcker närbesläktade ämnen som bygger på teknikerna som demonstrerats i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementeringsmetoder i dina egna projekt.

- [Skapa PDF417‑streckkod i C# med Aspose.BarCode – steg‑för‑steg‑guide](/barcode/english/net/compact-pdf417-encoding/create-pdf417-barcode-in-c-using-aspose-barcode-step-by-step/)
- [Hur man skapar PDF417‑streckkodbild i C# med Macro PDF417‑alternativ](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-image-in-c-with-macro-pdf417-op/)
- [Hur man läser streckkoder från bild med C# och Aspose.BarCode – steg‑för‑steg‑guide](/barcode/english/net/one-dimensional-barcode-types/how-to-read-barcodes-from-image-using-c-step-by-step-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}