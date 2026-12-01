---
category: general
date: 2026-11-30
description: Maak een barcode‑afbeelding met Aspose.BarCode PDF417 in C#. Volg deze
  barcode‑generatorhandleiding voor snelle resultaten.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create barcode image
- barcode generator tutorial
- aspose barcode pdf417
language: nl
lastmod: 2026-11-30
og_description: Maak een barcode‑afbeelding met Aspose.BarCode PDF417 in C#. Deze
  barcode‑generatorhandleiding laat je stap‑voor‑stap zien.
og_image_alt: Screenshot showing a generated barcode image created with Aspose Barcode
  PDF417
og_title: Hoe een barcode‑afbeelding te maken met Aspose Barcode PDF417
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
title: Hoe een barcode‑afbeelding te maken met Aspose Barcode PDF417
url: /nl/net/compact-pdf417-encoding/how-to-create-barcode-image-with-aspose-barcode-pdf417/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hoe een barcode‑afbeelding te maken met Aspose Barcode PDF417

Als je een **barcode‑afbeelding wilt maken** in een .NET‑applicatie, maakt Aspose.BarCode het werk eenvoudig. Deze gids leidt je door een volledige **barcode‑generator‑tutorial** die een Macro PDF417‑barcode genereert, opslaat als PNG, en je alle relevante metadata laat aanpassen.

Je leert hoe je de bibliotheek installeert, Macro PDF417‑parameters configureert en de output verifieert. Er zijn geen externe tools nodig—alleen een recente .NET‑runtime en het Aspose.BarCode‑NuGet‑pakket.

## Vereisten

Voordat je begint, zorg dat je het volgende hebt:

* .NET 6.0 SDK of later geïnstalleerd (de code werkt ook met .NET Framework 4.6+).  
* Visual Studio 2022 (of een IDE die C# ondersteunt).  
* Internettoegang om het **Aspose.BarCode**‑NuGet‑pakket te downloaden.

Als een van deze ontbreekt, installeer deze dan eerst; de rest van de tutorial gaat uit van een werkende ontwikkelomgeving.

## Barcode‑generator‑tutorial: Installeer Aspose.BarCode

1. Open je oplossing in Visual Studio.  
2. Klik met de rechtermuisknop op het project → **Manage NuGet Packages…**.  
3. Zoek naar `Aspose.BarCode` en klik op **Install**.  
4. Nadat het pakket is hersteld, voeg de benodigde `using`‑directieven toe aan de bovenkant van je bestand:

```csharp
using System;
using Aspose.BarCode.Generation;
using Aspose.BarCode;
```

> **Pro tip:** Target `net6.0` of hoger om te profiteren van de nieuwste prestatie‑verbeteringen in Aspose.BarCode.

## Hoe een barcode‑afbeelding te maken met Aspose Barcode PDF417

De kern van de tutorial is een vier‑stappen‑proces dat de oorspronkelijke code‑snippet weerspiegelt, maar context, foutafhandeling en commentaar toevoegt.

### Stap 1: Initialise de barcode‑generator

Maak een `BarcodeGenerator`‑instantie aan voor de `MacroPdf417`‑symbologie en geef de tekst op die je wilt coderen. De constructor configureert de generator automatisch voor PDF417‑type barcodes.

```csharp
// Initialise the generator with Macro PDF417 and the payload text
using (BarcodeGenerator generator = new BarcodeGenerator(
           EncodeTypes.MacroPdf417,
           "Åspóse.Barcóde©"))
{
    // All further configuration occurs inside this using block
```

*Waarom dit belangrijk is:* De `EncodeTypes.MacroPdf417`‑enum vertelt Aspose om het Macro PDF417‑formaat te gebruiken, dat metadata voor bestandssegmentatie ondersteunt, nuttig voor grote documenten.

### Stap 2: Stel basis‑uiterlijk‑parameters in

Pas de visuele grootte van de barcode aan. `XDimension.Pixels` bepaalt de breedte van een enkele module, terwijl `Pdf417.Columns` het aantal kolommen per rij instelt.

```csharp
    // Visual appearance
    generator.Parameters.Barcode.XDimension.Pixels = 2;   // module width
    generator.Parameters.Barcode.Pdf417.Columns = 5;    // columns per row
```

*Waarom dit belangrijk is:* Een kleinere `XDimension` levert een hogere resolutie afbeelding op, maar zeer kleine waarden kunnen de barcode onleesbaar maken voor scanners met lage DPI.

### Stap 3: Definieer Macro PDF417‑metadata (bestandssegmentatie)

Macro PDF417 stelt je in staat om informatie zoals bestands‑ID, segment‑nummer, totaal aantal segmenten en een controlesom in te sluiten. Deze velden zijn optioneel maar essentieel wanneer je een groot bestand over meerdere barcodes moet verdelen.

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

*Waarom dit belangrijk is:* Elke eigenschap correspondeert direct met een segment van het Macro PDF417‑control‑block. Wanneer een scanner de barcode leest, kan hij het originele bestand reconstrueren met deze waarden.

### Stap 4: Sla de barcode op als PNG‑afbeelding

Schrijf tenslotte de gegenereerde barcode naar schijf. De `BarCodeImageFormat.Png`‑optie produceert een verliesvrije afbeelding die scherpe randen behoudt.

```csharp
    // Persist the barcode as PNG
    string outputPath = @"YOUR_DIRECTORY\ExtPDF417Meta.png";
    generator.Save(outputPath, BarCodeImageFormat.Png);
}
```

> **Resultaat:** Na het uitvoeren van het programma verschijnt `ExtPDF417Meta.png` in de opgegeven map. Het openen van het bestand toont een hoog‑contrast Macro PDF417‑barcode die zowel de payload‑tekst als de ingestelde metadata codeert.

## aspose barcode pdf417: het resultaat verifiëren

Je kunt bevestigen dat de barcode de verwachte gegevens bevat met behulp van een PDF417‑scanner‑app (er bestaan veel gratis mobiele apps). Scan de PNG en controleer dat:

* De mens‑leesbare tekst overeenkomt met **Åspóse.Barcóde©**.  
* De metadata‑velden (File ID, Segment ID, enz.) verschijnen in de gedetailleerde weergave van de scanner.

Als de scanner fouten meldt, controleer dan het volgende:

* `XDimension` is niet ingesteld onder 1 pixel.  
* Alle numerieke metadata‑waarden liggen binnen de bereiken gedefinieerd door de PDF417‑specificatie (bijv. File ID ≤ 2³²‑1).  
* Het bestandspad is beschrijfbaar; anders wordt een `UnauthorizedAccessException` gegooid.

## Veelvoorkomende variaties en randgevallen

| Situatie | Aanpassing |
|-----------|------------|
| **Unicode‑tekens veroorzaken coderingsproblemen** | Zorg ervoor dat het bronbestand is opgeslagen met UTF‑8‑codering en geef `EncodeTypes.MacroPdf417` door (wat Unicode ondersteunt). |
| **Grote bestanden vereisen meer dan 20 segmenten** | Verhoog `MacroPdf417SegmentsCount` dienovereenkomstig; de maximaal ondersteunde waarde is 999. |
| **Hogere resolutie nodig voor afdrukken** | Verhoog `XDimension.Pixels` naar 4 of 5 en exporteer als `BarCodeImageFormat.Tiff` voor CMYK‑compatibele output. |
| **Uitvoeren op .NET Framework 4.6** | Dezelfde code werkt; verwijs gewoon naar de juiste Aspose.BarCode DLL‑versie. |

## Volledig, uitvoerbaar voorbeeld

Kopieer het onderstaande blok naar een nieuw console‑project (`dotnet new console`) en vervang `YOUR_DIRECTORY` door een geldig map‑pad op jouw machine.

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

Het uitvoeren van het programma geeft een bevestigingsregel weer en maakt het PNG‑bestand aan. Open de afbeelding met een willekeurige afbeeldingsviewer om de gegenereerde barcode te zien.

## Conclusie

Deze tutorial liet je zien hoe je een **barcode‑afbeelding** maakt met de **Macro PDF417**‑implementatie van Aspose.BarCode. Je hebt de bibliotheek geïnstalleerd, het uiterlijk en de metadata geconfigureerd, het resultaat opgeslagen en de output geverifieerd.  

Vanaf hier kun je extra **barcode‑generator‑tutorials** verkennen.

## Wat moet je hierna leren?

De volgende tutorials behandelen nauw verwante onderwerpen die voortbouwen op de technieken die in deze gids worden getoond. Elke bron bevat volledige werkende code‑voorbeelden met stap‑voor‑stap‑uitleg om je te helpen extra API‑functies onder de knie te krijgen en alternatieve implementatie‑benaderingen in je eigen projecten te verkennen.

- [Maak PDF417‑barcode in C# met Aspose.BarCode – stap‑voor‑stap gids](/barcode/english/net/compact-pdf417-encoding/create-pdf417-barcode-in-c-using-aspose-barcode-step-by-step/)
- [Hoe een PDF417‑barcode‑afbeelding te maken in C# met Macro PDF417‑opties](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-image-in-c-with-macro-pdf417-op/)
- [Hoe barcodes uit een afbeelding te lezen met C# en Aspose.BarCode – stap‑voor‑stap gids](/barcode/english/net/one-dimensional-barcode-types/how-to-read-barcodes-from-image-using-c-step-by-step-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}