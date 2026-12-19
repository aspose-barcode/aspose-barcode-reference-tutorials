---
category: general
date: 2026-12-19
description: Leer hoe je een barcode‑afbeelding maakt in C#—genereer een barcode,
  stel kolommen in, stel rijen in en sla PNG‑bestanden op met Aspose.BarCode.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create barcode image
- how to generate barcode
- how to set columns
- how to set rows
- barcode generator c#
language: nl
lastmod: 2026-12-19
og_description: Creëer snel een barcode‑afbeelding in C#. Deze tutorial laat zien
  hoe je een barcode genereert, kolommen instelt, rijen instelt en PNG‑bestanden opslaat
  met Aspose.BarCode.
og_image_alt: C# code generating a barcode image with custom column and row settings
og_title: Barcode-afbeelding maken in C# – stapsgewijze handleiding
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
title: Hoe een barcode‑afbeelding te maken in C# met Aspose.BarCode
url: /nl/python-java/general/how-to-create-barcode-image-in-c-with-aspose-barcode/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hoe een barcode‑afbeelding te maken in C# met Aspose.BarCode

Als je een **barcode‑afbeelding** moet maken in een .NET‑applicatie, laat deze gids je een complete, kant‑klaar oplossing zien. Je ziet hoe je een **barcode genereert**, het aantal kolommen aanpast, het aantal rijen wijzigt, en de resultaten opslaat als PNG‑bestanden—alles met de Aspose.BarCode‑bibliotheek voor C#.

Barcodes genereren is een veelvoorkomende eis voor voorraadbeheersystemen, ticketplatformen en point‑of‑sale‑terminals. Aan het einde van deze tutorial heb je twee PNG‑bestanden (`DatabarCols4.png` en `DatabarRows3.png`) die laten zien hoe je de lay‑out van een DataBar Expanded Stacked‑barcode kunt regelen.

## Vereisten

* .NET 6.0 SDK of later (de code werkt ook met .NET Framework 4.6+)
* Visual Studio 2022 of een andere C#‑compatibele IDE
* Een NuGet‑referentie naar **Aspose.BarCode** (de gratis proefversie werkt voor ontwikkeling)

Je kunt het pakket toevoegen via de opdrachtregel:

```bash
dotnet add package Aspose.BarCode
```

> **Pro tip:** Als je van plan bent om veel barcodes in één batch te genereren, hergebruik dan een enkele `BarcodeGenerator`‑instantie en wijzig alleen de parameters die verschillen. Dit vermindert geheugenallocaties.

## Stap 1: De uitvoermap instellen

Bepaal eerst waar de PNG‑bestanden worden weggeschreven. De onderstaande code maakt de map aan als deze nog niet bestaat.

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

## Stap 2: Een barcode‑generator maken en de basis‑barcode genereren

De **hoe‑een‑barcode‑genereren** stap gebruikt `EncodeTypes.DatabarExpandedStacked`. Dit type ondersteunt kolom‑ en rij‑configuratie, die we later zullen aanpassen.

```csharp
// Step 2: Create a DataBar Expanded Stacked barcode generator
var barcodeGenerator = new BarcodeGenerator(
    EncodeTypes.DatabarExpandedStacked,
    "Databar Expanded Stacked long");

// The generator now holds a barcode object ready for customization
Console.WriteLine("Barcode generator instantiated.");
```

## Stap 3: Hoe kolommen in te stellen – configureer 4 kolommen

Een DataBar‑barcode kan worden opgesplitst in meerdere kolommen. Standaard is 1 kolom, maar je kunt dit wijzigen met de `Columns`‑eigenschap.

```csharp
// Step 3: Set the number of columns (default rows remain unchanged)
barcodeGenerator.Parameters.Barcode.DataBar.Columns = 4;

// Save the image that reflects the column change
string colsPath = Path.Combine(outputDir, "DatabarCols4.png");
barcodeGenerator.Save(colsPath, BarCodeImageFormat.Png);
Console.WriteLine($"Barcode with 4 columns saved to {colsPath}");
```

**Waarom kolommen belangrijk zijn:** Meer kolommen verspreiden de data horizontaal, wat nuttig kan zijn wanneer de barcode op een breed label moet passen of wanneer scanners een specifieke lay‑out verwachten.

## Stap 4: Hoe rijen in te stellen – configureer 3 rijen

Na het opslaan van de kolom‑aangepaste afbeelding kun je het aantal rijen wijzigen. De **hoe‑rijen‑in‑te‑stellen** stap toont dit.

```csharp
// Step 4: Change the barcode to use a specific number of rows
barcodeGenerator.Parameters.Barcode.DataBar.Rows = 3;

// Save the image that reflects the row change
string rowsPath = Path.Combine(outputDir, "DatabarRows3.png");
barcodeGenerator.Save(rowsPath, BarCodeImageFormat.Png);
Console.WriteLine($"Barcode with 3 rows saved to {rowsPath}");
```

**Waarom rijen belangrijk zijn:** Het toevoegen van rijen stapelt de barcode verticaal, wat de totale breedte van de afbeelding kan verkleinen en de leesbaarheid op smalle oppervlakken kan verbeteren.

## Stap 5: Volledige broncode voor snel kopiëren‑en‑plakken

Hieronder staat het volledige, zelfstandige programma. Kopieer het naar een nieuw console‑project (`dotnet new console`) en voer het uit. De twee PNG‑bestanden verschijnen in de `Barcodes`‑map.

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

### Verwachte output

Het uitvoeren van het programma geeft console‑berichten weer die lijken op:

```
Output directory: C:\Projects\BarcodeDemo\Barcodes
Barcode generator instantiated.
Saved barcode with 4 columns → C:\Projects\BarcodeDemo\Barcodes\DatabarCols4.png
Saved barcode with 3 rows → C:\Projects\BarcodeDemo\Barcodes\DatabarRows3.png
Barcode image creation complete.
```

Open de twee PNG‑bestanden om het visuele verschil te zien:

* **DatabarCols4.png** – een enkele rij opgesplitst in vier horizontale kolommen.  
* **DatabarRows3.png** – dezelfde data gestapeld in drie verticale rijen.

Beide afbeeldingen zijn geldige **barcode‑afbeeldingen** die door elke standaard DataBar‑lezer kunnen worden gescand.

## Veelgestelde vragen & randgevallen

| Vraag | Antwoord |
|----------|--------|
| *Kan ik een ander barcode‑type gebruiken?* | Ja. Vervang `EncodeTypes.DatabarExpandedStacked` door elk ondersteund type (bijv. `EncodeTypes.Code128`). Kolom‑/rij‑instellingen zijn alleen van toepassing op DataBar‑families. |
| *Wat als ik een ander afbeeldingsformaat nodig heb?* | Verander `BarCodeImageFormat.Png` naar `Jpeg`, `Bmp` of `Gif`. De `Save`‑methode verwerkt de conversie automatisch. |
| *Moet ik de generator vrijgeven?* | `BarcodeGenerator` implementeert `IDisposable`. In een langlopende service, plaats het in een `using`‑blok of roep `Dispose()` aan het einde aan. |
| *Hoe stel ik de afbeeldingsgrootte in?* | Gebruik `barcodeGenerator.Parameters.Image.Width` en `Height` vóór het aanroepen van `Save`. |
| *Is de gratis proefversie voldoende voor productie?* | De proefversie schakelt het watermerk uit en is geschikt voor ontwikkeling. Koop een licentie voor productiegebruik. |

## Conclusie

Je weet nu hoe je **barcode‑afbeeldings**bestanden in C# maakt met Aspose.BarCode, hoe je een **barcode genereert**, hoe je **kolommen instelt**, en hoe je **rijen instelt**. Het volledige voorbeeld toont de volledige workflow van project‑opzet tot opgeslagen PNG‑bestanden.

Vervolgens kun je het volgende verkennen:

* Aangepaste **barcode‑kleuren** toevoegen (`Parameters.Barcode.ForeColor` / `BackColor`)
* De barcode inbedden in een PDF met Aspose.PDF
* Meerdere barcodes genereren in een lus voor bulk‑inventaris‑labeling

Veel plezier met coderen, en voel je vrij om te experimenteren met andere barcode‑symbologieën en afbeeldingsinstellingen!

## Wat moet je hierna leren?

De volgende tutorials behandelen nauw verwante onderwerpen die voortbouwen op de technieken die in deze gids worden gedemonstreerd. Elke bron bevat complete werkende code‑voorbeelden met stap‑voor‑stap‑uitleg om je te helpen extra API‑functies onder de knie te krijgen en alternatieve implementatie‑benaderingen in je eigen projecten te verkennen.

- [Hoe barcode‑kolommen en -rijen in te stellen met C# BarcodeGenerator](/barcode/english/python-java/general/how-to-set-barcode-columns-and-rows-with-c-barcodegenerator/)
- [Hoe een barcode te genereren met aangepaste grootte en afbeelding op te slaan in C#](/barcode/english/python-java/general/how-to-generate-barcode-set-custom-size-and-save-image-in-c/)
- [Hoe een barcode‑afbeelding te maken met Aspose.Barcode in C#](/barcode/english/python-java/general/how-to-create-barcode-image-with-aspose-barcode-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}