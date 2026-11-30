---
category: general
date: 2026-11-30
description: Leer hoe je PDF417‑barcodes decodeert in C# met Aspose.BarCode. Deze
  stapsgewijze handleiding laat ook zien hoe je barcode‑afbeeldingen kunt lezen en
  meerdere barcodes efficiënt kunt uitlezen.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to decode pdf417
- how to read barcode
- read multiple barcodes
language: nl
lastmod: 2026-11-30
og_description: Hoe PDF417-barcodes te decoderen in C# met Aspose.BarCode. Volg deze
  gids om te leren hoe je barcode‑afbeeldingen kunt lezen en meerdere barcodes in
  één stap kunt lezen.
og_image_alt: Screenshot showing how to decode PDF417 barcodes in C#
og_title: Hoe PDF417-barcodes te decoderen in C# – snelle, volledige gids
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Learn how to decode PDF417 barcodes in C# with Aspose.BarCode. This
    step‑by‑step guide also shows how to read barcode images and read multiple barcodes
    efficiently.
  headline: How to decode PDF417 barcodes in C# – complete guide
  type: TechArticle
- description: Learn how to decode PDF417 barcodes in C# with Aspose.BarCode. This
    step‑by‑step guide also shows how to read barcode images and read multiple barcodes
    efficiently.
  name: How to decode PDF417 barcodes in C# – complete guide
  steps:
  - name: Create a `BarCodeReader` for a Macro PDF417 image
    text: '```csharp using Aspose.BarCode; using Aspose.BarCode.ReadEngine;'
  - name: Read all barcodes found in the image
    text: Macro PDF417 can embed several segments into a single image, so you must
      iterate over the results.
  - name: Output basic information and Macro PDF417 metadata
    text: '```csharp foreach (BarCodeResult barcodeResult in barcodeReader.ReadBarCodes())
      { Console.WriteLine($"CodeType: {barcodeResult.CodeTypeName}"); Console.WriteLine($"CodeText:
      {barcodeResult.CodeText}");'
  - name: Handle edge cases and common pitfalls
    text: '| Situation | What to watch for | Recommended fix | |-----------|-------------------|-----------------|
      | **No barcode found** | `ReadBarCodes()` returns an empty collection. | Check
      `if (!barcodeReader.ReadBarCodes().Any())` and log a friendly message. | | **Corrupted
      segment** | Some fields (e.g.,'
  - name: Assemble the full program
    text: Below is the complete, self‑contained console application. Copy it into
      a new `.csproj` and run it; it will decode the PDF417 image and print every
      piece of metadata.
  - name: Example filter for
    text: ' ## What Should You Learn Next?


      The following tutorials cover closely related topics that build on the techniques
      demonstrated in this guide. Each resource includes complete working code examples
      with step-by-step explanations to help you master additional API features and
      explore alternative implementation approaches in your own projects.

      - [How to decode PDF417 and read multiple barcodes in C#](/barcode/english/net/compact-pdf417-encoding/read-multiple-barcodes-c-complete-guide-with-pdf417/)
      - [How to generate PDF417 barcodes in C# with Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcodes-in-c-with-aspose-barcode/)
      - [How to read macro PDF417 barcode in C# with Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-read-macro-pdf417-barcode-in-c-with-aspose-barcode/)

      {{< /blocks/products/pf/tutorial-page-section >}} {{< /blocks/products/pf/main-container
      >}} {{< /blocks/products/pf/main-wrap-class >}} {{< blocks/products/products-backtop-button
      >}}'
  type: HowTo
tags:
- barcode decoding
- PDF417
- C#
title: Hoe PDF417-barcodes te decoderen in C# – volledige gids
url: /nl/net/compact-pdf417-encoding/how-to-decode-pdf417-barcodes-in-c-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hoe PDF417 barcodes te decoderen in C# – volledige gids

Als je wilt weten **hoe PDF417 te decoderen** in een .NET‑applicatie, biedt deze tutorial een kant‑klaar werkende oplossing. Je ziet precies hoe je barcode‑afbeeldingen kunt lezen, de uitgebreide Macro PDF417‑metadata kunt extraheren, en **meerdere barcodes** uit dezelfde afbeelding kunt **lezen**.

Het voorbeeld maakt gebruik van de Aspose.BarCode .NET‑bibliotheek, die de volledige PDF417‑specificatie ondersteunt, inclusief de Macro PDF417‑extensies die bestands‑niveau‑informatie bevatten. Aan het einde van deze gids kun je de code in elk C#‑project plaatsen en direct beginnen met het decoderen van PDF417‑codes.

## Vereisten

* .NET 6.0 of later (de code werkt ook met .NET Framework 4.7+)
* Een recente versie van het **Aspose.BarCode for .NET** NuGet‑pakket  
  ```bash
  dotnet add package Aspose.BarCode
  ```
* Een afbeeldingsbestand dat een Macro PDF417‑barcode bevat (bijvoorbeeld `ExtPDF417Meta.png`)
* Basiskennis van C#‑console‑applicaties

Er zijn geen extra SDK's of externe tools vereist.

## Hoe PDF417 barcodes te decoderen – stap‑voor‑stap

De volgende secties lopen elk onderdeel van het proces door. Het primaire trefwoord staat in de kop om aan SEO‑vereisten te voldoen, terwijl de secundaire trefwoorden natuurlijk door de tekst zijn verweven.

### Stap 1: Maak een `BarCodeReader` voor een Macro PDF417‑afbeelding

```csharp
using Aspose.BarCode;
using Aspose.BarCode.ReadEngine;

// Specify the path to your barcode image and the decode type.
using (BarCodeReader barcodeReader = new BarCodeReader(
           "YOUR_DIRECTORY/ExtPDF417Meta.png",
           DecodeType.MacroPdf417))
{
    // The reader is now ready to scan the image.
}
```

**Waarom deze stap belangrijk is** – De `BarCodeReader`‑klasse is het startpunt voor **hoe barcode‑gegevens te lezen**. Door `DecodeType.MacroPdf417` door te geven, vertel je de engine om naar het PDF417‑formaat **en** de Macro‑extensies te zoeken, die bestands‑niveau‑metadata bevatten zoals segment‑ID's en tijdstempels.

### Stap 2: Lees alle barcodes die in de afbeelding zijn gevonden

Macro PDF417 kan meerdere segmenten in één afbeelding embedden, dus moet je over de resultaten itereren.

```csharp
// Step 2: Read all barcodes found in the image
foreach (BarCodeResult barcodeResult in barcodeReader.ReadBarCodes())
{
    // Process each barcodeResult inside the loop.
}
```

**Hoe dit “meerdere barcodes lezen” aanpakt** – `ReadBarCodes()` retourneert een collectie, niet slechts één resultaat. Dit is de aanbevolen manier om **meerdere barcodes te lezen** wanneer ze samen voorkomen (bijv. gestapelde PDF417‑symbolen).

### Stap 3: Geef basisinformatie en Macro PDF417‑metadata weer

```csharp
foreach (BarCodeResult barcodeResult in barcodeReader.ReadBarCodes())
{
    Console.WriteLine($"CodeType: {barcodeResult.CodeTypeName}");
    Console.WriteLine($"CodeText: {barcodeResult.CodeText}");

    // Macro PDF417 specific fields
    Console.WriteLine($"MacroPdf417FileID: {barcodeResult.Extended.Pdf417.MacroPdf417FileID}");
    Console.WriteLine($"MacroPdf417SegmentID: {barcodeResult.Extended.Pdf417.MacroPdf417SegmentID}");
    Console.WriteLine($"MacroPdf417SegmentsCount: {barcodeResult.Extended.Pdf417.MacroPdf417SegmentsCount}");
    Console.WriteLine($"MacroPdf417FileName: {barcodeResult.Extended.Pdf417.MacroPdf417FileName}");
    Console.WriteLine($"MacroPdf417Checksum: {barcodeResult.Extended.Pdf417.MacroPdf417Checksum}");
    Console.WriteLine($"MacroPdf417FileSize: {barcodeResult.Extended.Pdf417.MacroPdf417FileSize}");
    Console.WriteLine($"MacroPdf417TimeStamp: {barcodeResult.Extended.Pdf417.MacroPdf417TimeStamp}");
    Console.WriteLine($"MacroPdf417Addressee: {barcodeResult.Extended.Pdf417.MacroPdf417Addressee}");
    Console.WriteLine($"MacroPdf417Sender: {barcodeResult.Extended.Pdf417.MacroPdf417Sender}");
    Console.WriteLine($"MacroPdf417Terminator: {barcodeResult.Extended.Pdf417.MacroPdf417Terminator}");
}
```

**Uitleg** – Elke `BarCodeResult` bevat de generieke velden (`CodeTypeName`, `CodeText`) plus een `Extended.Pdf417`‑object dat de Macro PDF417‑metadata opslaat. Deze eigenschappen stellen je in staat het oorspronkelijke bestand te reconstrueren dat in meerdere PDF417‑segmenten is opgesplitst.

#### Verwachte console‑output

```
CodeType: MacroPdf417
CodeText: https://example.com/document.pdf
MacroPdf417FileID: 12345
MacroPdf417SegmentID: 1
MacroPdf417SegmentsCount: 3
MacroPdf417FileName: document.pdf
MacroPdf417Checksum: 0x1A2B
MacroPdf417FileSize: 254321
MacroPdf417TimeStamp: 2023-04-01T12:34:56Z
MacroPdf417Addressee: John Doe
MacroPdf417Sender: Acme Corp
MacroPdf417Terminator: True
```

Als de afbeelding drie segmenten bevat, zal de lus drie vergelijkbare blokken afdrukken, elk met een andere `MacroPdf417SegmentID`.

### Stap 4: Afhandelen van randgevallen en veelvoorkomende valkuilen

| Situatie | Waar op letten | Aanbevolen oplossing |
|-----------|-------------------|-----------------|
| **Geen barcode gevonden** | `ReadBarCodes()` retourneert een lege collectie. | Controleer `if (!barcodeReader.ReadBarCodes().Any())` en log een vriendelijke boodschap. |
| **Beschadigd segment** | Sommige velden (bijv. `MacroPdf417Checksum`) kunnen `null` zijn. | Bescherm elk eigendom met een null‑coalescing operator (`?? "N/A"`). |
| **Grote afbeeldingen** | Decoderen kan trager zijn bij hoge‑resolutie PNG's. | Verklein de afbeelding tot maximaal 1500 px breedte voordat je deze aan de reader geeft. |
| **Meerdere barcode‑typen** | De afbeelding kan ook QR‑codes bevatten. | Initialiseert de reader met `DecodeType.AllSupported` en filter de resultaten op `CodeTypeName`. |

Deze tips verbeteren de betrouwbaarheid wanneer je **hoe barcode te lezen**‑logica implementeert in productiesystemen.

### Stap 5: Stel het volledige programma samen

Hieronder staat de volledige, zelfstandige console‑applicatie. Kopieer deze naar een nieuw `.csproj` en voer hem uit; hij zal de PDF417‑afbeelding decoderen en alle metadata afdrukken.

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.ReadEngine;

class Program
{
    static void Main()
    {
        // Path to the image that contains one or more Macro PDF417 barcodes.
        const string imagePath = "YOUR_DIRECTORY/ExtPDF417Meta.png";

        // Initialise the reader for MacroPdf417.
        using (BarCodeReader barcodeReader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
        {
            var results = barcodeReader.ReadBarCodes();

            if (results.Count == 0)
            {
                Console.WriteLine("No PDF417 barcodes were detected in the image.");
                return;
            }

            // Iterate over each detected barcode – this is how you read multiple barcodes.
            foreach (BarCodeResult result in results)
            {
                Console.WriteLine($"CodeType: {result.CodeTypeName}");
                Console.WriteLine($"CodeText: {result.CodeText}");

                // Macro PDF417 metadata – may be null if the image lacks extensions.
                var pdf417 = result.Extended?.Pdf417;
                if (pdf417 != null)
                {
                    Console.WriteLine($"MacroPdf417FileID: {pdf417.MacroPdf417FileID ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417SegmentID: {pdf417.MacroPdf417SegmentID ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417SegmentsCount: {pdf417.MacroPdf417SegmentsCount ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417FileName: {pdf417.MacroPdf417FileName ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417Checksum: {pdf417.MacroPdf417Checksum ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417FileSize: {pdf417.MacroPdf417FileSize ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417TimeStamp: {pdf417.MacroPdf417TimeStamp ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417Addressee: {pdf417.MacroPdf417Addressee ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417Sender: {pdf417.MacroPdf417Sender ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417Terminator: {pdf417.MacroPdf417Terminator ?? "N/A"}");
                }
                else
                {
                    Console.WriteLine("Macro PDF417 metadata not available.");
                }

                Console.WriteLine(new string('-', 40));
            }
        }
    }
}
```

**Waarom dit de aanbevolen aanpak is** – Het programma volgt de exacte volgorde die nodig is voor **hoe PDF417 te decoderen**: maak de reader, roep `ReadBarCodes()` aan, loop door de resultaten, en krijg veilig toegang tot uitgebreide velden. Alle benodigde `using`‑directieven zijn aanwezig, en de code compileert met één NuGet‑referentie.

## Hoe barcode‑afbeeldingen efficiënt te lezen

Wanneer je slechts één barcode‑type hoeft te detecteren, vervang je `DecodeType.MacroPdf417` door `DecodeType.Pdf417`. Als je een universele scanner wilt die automatisch het beste algoritme kiest, gebruik dan `DecodeType.AllSupported`. Deze flexibiliteit stelt je in staat de bredere vraag **hoe barcode te lezen** in veel scenario's te beantwoorden zonder de kernlogica te wijzigen.

## Meerdere barcodes lezen uit één afbeelding

De `ReadBarCodes()`‑methode retourneert een `BarCodeResultCollection`. Zelfs als de afbeelding slechts één PDF417‑symbool bevat, werkt de collectie nog steeds, wat betekent dat je altijd code kunt schrijven die **meerdere barcodes leest** zonder extra voorwaarden. Voor afbeeldingen die verschillende symbolen combineren (bijv. PDF417 + QR), zal dezelfde lus elk symbool naar voren brengen, en kun je filteren op `result.CodeTypeName`.

### Voorbeeldfilter voor

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}