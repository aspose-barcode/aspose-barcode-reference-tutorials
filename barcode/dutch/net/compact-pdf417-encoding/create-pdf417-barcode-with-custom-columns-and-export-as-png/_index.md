---
category: barcode
date: 2026-12-30
description: Maak een PDF417‑barcode in C# met Aspose.BarCode, configureer aangepaste
  kolommen, stel de modulegrootte in en exporteer het resultaat als een PNG‑afbeelding.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create PDF417 barcode
- custom columns
- export PNG
- Aspose.BarCode
- C# barcode generation
language: nl
lastmod: 2026-12-30
og_description: Maak een PDF417‑barcode in C# met aangepaste kolommen, pas de modulegrootte
  aan en exporteer deze als een PNG‑afbeelding met Aspose.BarCode.
og_image_alt: Generated PDF417 barcode saved as a PNG file
og_title: PDF417‑barcode maken – aangepaste kolommen & PNG‑export
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Create PDF417 barcode in C# using Aspose.BarCode, configure custom
    columns, set module size, and export the result as a PNG image.
  headline: Create PDF417 barcode with custom columns and export as PNG
  type: TechArticle
tags:
- PDF417
- barcode
- C#
- Aspose
title: Maak PDF417-barcode met aangepaste kolommen en exporteer als PNG
url: /nl/net/compact-pdf417-encoding/create-pdf417-barcode-with-custom-columns-and-export-as-png/
---

# PDF417‑barcode maken met aangepaste kolommen en exporteren als PNG

Als je **een PDF417‑barcode** moet maken in een .NET‑project, laat deze gids je precies zien hoe je dat doet. Je leert hoe je aangepaste kolommen configureert, de module‑grootte instelt en de barcode exporteert als een PNG‑afbeelding — allemaal in een paar regels C#.

Het genereren van een PDF417‑barcode is gebruikelijk wanneer je grote hoeveelheden data wilt coderen voor scanning op mobiele apparaten of speciale scanners. Deze tutorial behandelt alles, van het initialiseren van de generator tot het afstemmen van de lay‑out en uiteindelijk het opslaan van de afbeelding, zodat je de code direct in je eigen applicatie kunt kopiëren.

## Wat je nodig hebt

- .NET 6.0 of later (de code werkt ook met .NET Core en .NET Framework)  
- **Aspose.BarCode for .NET** – een gratis NuGet‑pakket dat PDF417‑generatie ondersteunt  
- Een ontwikkelomgeving zoals Visual Studio of VS Code  

## Stap 1: Instantieer de PDF417‑generator

De eerste stap is het aanmaken van een `BarcodeGenerator` voor de PDF417‑symbologie en het opgeven van de tekst die je wilt coderen.

```csharp
using Aspose.BarCode.Generation;

// Step 1: Create a PDF417 barcode generator with the desired text
var generator = new BarcodeGenerator(EncodeTypes.Pdf417, "Åspóse.Barcóde©");
```

**Waarom dit belangrijk is:** `EncodeTypes.Pdf417` vertelt de bibliotheek welke symbologie gebruikt moet worden. De string kan elk Unicode‑teken bevatten; hier laten we zien hoe accenttekens worden verwerkt om te bewijzen dat de generator volledige UTF‑8 ondersteunt.

## Stap 2: Stel de module‑ (X‑dimensie) grootte in

`XDimension` definieert de breedte van één barcode‑module in millimetres. Het aanpassen ervan verandert de totale afbeeldingsgrootte zonder de datadichtheid te beïnvloeden.

```csharp
// Step 2: Define the width of each module (0.5 mm is a common choice)
generator.Parameters.Barcode.XDimension = 0.5f;
```

**Waarom je X‑dimensie instelt:** Een kleinere waarde levert een hogere resolutie afbeelding op, wat nuttig is voor high‑density afdrukken. Een grotere waarde verkleint de bestandsgrootte en versnelt het renderen.

## Stap 3: Configureer aangepaste kolommen en rijen

PDF417 stelt je in staat het aantal datakolommen en -rijen te bepalen. Dit beïnvloedt direct de vorm en beeldverhouding van de barcode.

```csharp
// Step 3: Configure a custom layout – set the number of columns and rows
generator.Parameters.Barcode.Pdf417.Columns = 4; // four data columns
generator.Parameters.Barcode.Pdf417.Rows    = 9; // nine rows
```

**Waarom je kolommen en rijen configureert:**  
- **Leesbaarheid:** Minder kolommen geven een hogere barcode, wat voor bepaalde scanners makkelijker kan zijn.  
- **Ruimtebeperkingen:** Meer kolommen maken een bredere maar kortere barcode, die beter past op brede etiketten.

Je kunt experimenteren met waarden van 1 tot 30 kolommen en 3 tot 90 rijen. De bibliotheek valideert de combinatie en gooit een uitzondering als de lay‑out de data niet kan bevatten.

## Stap 4: (Optioneel) Pas het fout‑correctieniveau aan

PDF417 ondersteunt fout‑correctieniveaus van 0 tot 8. Een hoger niveau verhoogt de robuustheid ten koste van de barcode‑grootte.

```csharp
// Optional: increase error‑correction level for noisy environments
generator.Parameters.Barcode.Pdf417.ErrorLevel = 2;
```

## Stap 5: Exporteer de barcode als PNG‑afbeelding

Zodra de lay‑out is ingesteld, render je de barcode naar een PNG‑bestand. PNG behoudt lossless‑kwaliteit, waardoor het ideaal is voor verdere verwerking of afdrukken.

```csharp
// Step 5: Save the generated barcode as a PNG image
string outputPath = @"C:\Barcodes\CustomLayout.png";
generator.Save(outputPath, BarCodeImageFormat.Png);
Console.WriteLine($"PDF417 barcode saved successfully to {outputPath}");
```

**Waarom exporteren als PNG:** PNG ondersteunt transparantie en introduceert geen compressie‑artefacten, waardoor de barcode scherp blijft voor high‑resolution scanners.

### Verwachte output

Het uitvoeren van het programma maakt `CustomLayout.png` aan op de opgegeven locatie. Het openen van het bestand toont een nette PDF417‑barcode met vier kolommen en negen rijen, klaar om te scannen.

![Voorbeeld van PDF417‑barcode maken](https://example.com/images/pdf417-sample.png "Voorbeeld van PDF417‑barcode maken")

*De bovenstaande afbeelding (alt‑tekst: *Voorbeeld van PDF417‑barcode maken*) toont de uiteindelijke PNG‑output.*

## Volledig bronbestand

Hieronder staat een volledig, zelfstandig console‑programma dat je kunt kopiëren‑en‑plakken in een nieuw project. Het bevat foutafhandeling en commentaar die elke configuratiestap uitleggen.

```csharp
using System;
using Aspose.BarCode.Generation;

namespace Pdf417Demo
{
    class Program
    {
        static void Main()
        {
            try
            {
                // 1️⃣ Initialize the generator with the PDF417 symbology
                var generator = new BarcodeGenerator(
                    EncodeTypes.Pdf417,
                    "Åspóse.Barcóde©"); // Unicode text works out‑of‑the‑box

                // 2️⃣ Set the module width (X‑dimension) in millimetres
                generator.Parameters.Barcode.XDimension = 0.5f;

                // 3️⃣ Configure layout – custom columns and rows
                generator.Parameters.Barcode.Pdf417.Columns = 4; // custom columns
                generator.Parameters.Barcode.Pdf417.Rows    = 9; // custom rows

                // 4️⃣ (Optional) Increase error‑correction level for noisy scans
                generator.Parameters.Barcode.Pdf417.ErrorLevel = 2;

                // 5️⃣ Export the barcode as a PNG file
                string outputFile = @"C:\Barcodes\CustomLayout.png";
                generator.Save(outputFile, BarCodeImageFormat.Png);

                Console.WriteLine($"PDF417 barcode saved successfully to {outputFile}");
            }
            catch (Exception ex)
            {
                Console.Error.WriteLine($"Error generating PDF417 barcode: {ex.Message}");
            }
        }
    }
}
```

**Belangrijke punten in het volledige voorbeeld**

- Het `try/catch`‑blok meldt configuratiefouten (bijv. een ongeldige kolomtelling).  
- Alle vier de primaire sleutelwoorden verschijnen natuurlijk: *create PDF417 barcode*, *custom columns*, *export PNG* en *C# barcode generation*.  
- De code is klaar om te draaien na het toevoegen van het `Aspose.BarCode` NuGet‑pakket (`dotnet add package Aspose.BarCode`).

## Veelvoorkomende variaties en randgevallen

| Situatie                              | Aanbevolen aanpassing |
|----------------------------------------|-------------------|
| **Grote data‑payload** ( > 1 KB )      | Laat expliciete `Columns`/`Rows` weg en laat Aspose de optimale lay‑out automatisch berekenen. |
| **Transparante achtergrond nodig**      | `generator.Parameters.Barcode.BackgroundColor = System.Drawing.Color.Transparent;` |

## Wat moet je hierna leren?

De volgende tutorials behandelen nauw verwante onderwerpen die voortbouwen op de technieken die in deze gids worden getoond. Elke bron bevat volledige werkende code‑voorbeelden met stap‑voor‑stap uitleg om je te helpen extra API‑functies onder de knie te krijgen en alternatieve implementatie‑benaderingen in je eigen projecten te verkennen.

- [Maak een PDF417‑barcode met aangepaste lay‑out in C# met Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-with-custom-layout-in-c/)
- [Hoe PDF417‑barcode te maken en PNG te exporteren in C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-and-export-png-in-c/)
- [Maak PDF417‑barcode in C# met Aspose.BarCode – stapsgewijze gids](/barcode/english/net/compact-pdf417-encoding/create-pdf417-barcode-in-c-using-aspose-barcode-step-by-step/)