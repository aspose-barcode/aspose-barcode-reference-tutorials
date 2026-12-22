---
category: general
date: 2026-12-22
description: Hoe een barcode‑afbeelding te genereren met Aspose.BarCode voor .NET.
  Leer een PDF417‑barcode met MacroPdf417‑velden te maken en deze op te slaan als
  PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to generate barcode image
- how to create pdf417 barcode
- Aspose.BarCode C#
- MacroPdf417 example
- barcode image PNG
language: nl
lastmod: 2026-12-22
og_description: Hoe een barcode‑afbeelding te genereren en een MacroPdf417‑PNG te
  maken met Aspose.BarCode voor .NET. Volg deze volledige, stap‑voor‑stap tutorial.
og_image_alt: Screenshot of a generated MacroPdf417 barcode image produced by Aspose.BarCode
  in C#
og_title: Hoe een barcode‑afbeelding te genereren met Aspose.BarCode – C#‑gids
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
title: Hoe barcode‑afbeelding te genereren met Aspose.BarCode in C#
url: /nl/net/compact-pdf417-encoding/how-to-generate-barcode-image-with-aspose-barcode-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hoe een barcode‑afbeelding te genereren met Aspose.BarCode in C#

Als je **hoe je een barcode‑afbeelding genereert** voor een document‑automatiseringsworkflow, laat deze gids je de exacte stappen zien. Je leert ook **hoe je pdf417‑barcode**‑gegevens maakt die voldoen aan de MacroPdf417‑specificatie, alles met een enkel, zelfstandig C#‑programma.

Het genereren van een barcode‑afbeelding is een veelvoorkomende eis wanneer je verzendetiketten, voorraadsystemen of beveiligde documenten maakt. Aan het einde van deze tutorial heb je een uitvoerbare console‑applicatie die een PNG‑bestand produceert met een volledig geconfigureerd MacroPdf417‑symbool.

## Vereisten

Voordat je begint, zorg dat je het volgende hebt:

* .NET 6.0 SDK of later geïnstalleerd  
* Visual Studio 2022 (of een IDE die .NET ondersteunt)  
* Een actieve licentie voor **Aspose.BarCode for .NET** (een gratis proefversie werkt voor ontwikkeling)

Voeg het Aspose.BarCode NuGet‑pakket toe aan je project:

```bash
dotnet add package Aspose.BarCode
```

Het pakket levert de `BarcodeGenerator`‑klasse die door de hele tutorial heen wordt gebruikt.

## Overzicht van MacroPdf417

MacroPdf417 is een uitbreiding van de standaard PDF417 2‑D‑barcode. Het stelt je in staat een grote payload over meerdere barcode‑symbolen te verdelen en later weer samen te voegen. De macro‑velden die je instelt — file ID, segment ID, totaal aantal segmenten, enzovoort — stellen een scanner in staat de relatie tussen de symbolen te herkennen.

Aspose.BarCode maakt deze velden beschikbaar via de `Parameters.Barcode.Pdf417`‑eigenschapsgroep, zodat je alleen waarden hoeft toe te wijzen; de bibliotheek verzorgt de codering en de berekening van de controlesom.

## Stap 1: Hoe een barcode‑afbeelding te genereren – maak de generator

De eerste stap is het aanmaken van een `BarcodeGenerator`‑instantie voor de **MacroPdf417**‑symbologie en het opgeven van de tekst die je wilt coderen. De tekst kan Unicode‑tekens bevatten, wat de bibliotheek direct ondersteunt.

```csharp
using Aspose.BarCode.Generation;
using Aspose.BarCode;

// Create a generator for MacroPdf417 with Unicode text
using (BarcodeGenerator generator = new BarcodeGenerator(EncodeTypes.MacroPdf417, "Åspóse.Barcóde©"))
{
    // The generator is now ready for further configuration
```

> **Waarom dit belangrijk is:** Het instantiëren van de generator met de juiste `EncodeTypes` vertelt de engine de data als een MacroPdf417‑symbool te behandelen. De Unicode‑string toont aan dat de bibliotheek niet‑ASCII‑tekens kan verwerken zonder extra stappen.

## Stap 2: Hoe een barcode‑afbeelding te genereren – definieer basisuiterlijk

Een leesbare barcode heeft een geschikte module‑grootte en kolom‑aantal nodig. De eigenschap `XDimension` bepaalt de breedte van één module (de kleinste balk of spatie). Het aanpassen van `Columns` beïnvloedt de algehele vorm en de gegevenscapaciteit.

```csharp
    // Define basic appearance
    generator.Parameters.Barcode.XDimension = 2.0;   // width of a single module in points
    generator.Parameters.Barcode.Pdf417.Columns = 5; // number of columns in the symbol
```

> **Pro tip:** Een `XDimension` van 2 points werkt goed voor PNG‑bestanden die op het scherm worden weergegeven. Verhoog de waarde voor hoge‑resolutie‑afdrukken.

## Stap 3: Hoe een pdf417‑barcode te maken – stel MacroPdf417‑specifieke velden in

MacroPdf417 vereist verschillende aanvullende velden. Deze velden zijn optioneel in een gewone PDF417, maar verplicht voor een macro‑enabled symbool wanneer je data over meerdere barcodes wilt verdelen.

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

> **Waarom elk veld belangrijk is:**  
> * `MacroPdf417FileID` identificeert de volledige dataset uniek over alle segmenten.  
> * `MacroPdf417SegmentID` geeft de decoder aan welk deel van de reeks dit symbool vertegenwoordigt.  
> * `MacroPdf417SegmentsCount` laat de scanner weten wanneer de volledige set is verzameld.  
> * `MacroPdf417Checksum` voegt foutdetectie toe, vooral nuttig voor grote bestanden.

Als je een van deze velden weglaten, blijft de gegenereerde barcode een geldige PDF417, maar wordt deze niet herkend als een macro‑symbool door conforme lezers.

## Stap 4: Hoe een barcode‑afbeelding te genereren – sla het PNG‑bestand op

Schrijf tenslotte de barcode naar een afbeeldingsbestand. Aspose.BarCode ondersteunt PNG, JPEG, BMP, GIF en TIFF. PNG is verliesvrij en ideaal voor verdere verwerking.

```csharp
    // Save the barcode as PNG
    generator.Save("MacroPdf417.png", BarCodeImageFormat.Png);
}
```

Het resulterende bestand, **MacroPdf417.png**, bevat een duidelijk, hoog‑contrast MacroPdf417‑symbool dat klaar is om afgedrukt of in PDF‑bestanden ingebed te worden.

## Volledig, uitvoerbaar voorbeeld

Kopieer de onderstaande code naar een nieuw console‑project (`dotnet new console`) en voer het uit. Het programma maakt de PNG aan in de output‑map van het project.



## Wat moet je hierna leren?

De volgende tutorials behandelen nauw verwante onderwerpen die voortbouwen op de technieken die in deze gids worden gedemonstreerd. Elke bron bevat volledige werkende code‑voorbeelden met stap‑voor‑stap‑uitleg om je te helpen extra API‑functies onder de knie te krijgen en alternatieve implementatie‑benaderingen in je eigen projecten te verkennen.

- [Hoe een PDF417‑barcode‑afbeelding te genereren met Aspose.BarCode in .NET](/barcode/english/net/compact-pdf417-encoding/how-to-create-barcode-image-with-aspose-barcode-pdf417/)
- [Hoe een barcode‑afbeelding te genereren met MacroPdf417 in C#](/barcode/english/net/compact-pdf417-encoding/how-to-generate-barcode-image-with-macropdf417-in-c/)
- [Hoe een micro pdf417‑barcode te maken en PNG te genereren in C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-and-generate-png-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}