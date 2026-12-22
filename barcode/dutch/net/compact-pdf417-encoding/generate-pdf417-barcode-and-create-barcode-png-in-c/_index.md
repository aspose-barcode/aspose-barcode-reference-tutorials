---
category: barcode
date: 2026-12-22
description: Genereer PDF417‑barcode in C# en leer hoe je een PNG‑afbeelding met aangepaste
  lay‑out maakt—snelle gids voor barcodegeneratie.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- generate PDF417 barcode
- how to create pdf417
- create barcode png
- PDF417 C# example
- Aspose.BarCode tutorial
language: nl
lastmod: 2026-12-22
og_description: Genereer PDF417‑barcode in C# en leer hoe je een PNG‑afbeelding met
  aangepaste lay‑out maakt. Volg het volledige voorbeeld om een kant‑en‑klare barcode‑bestand
  te krijgen.
og_image_alt: Generated PDF417 barcode saved as a PNG file
og_title: Genereer PDF417‑barcode en maak barcode‑PNG in C# – stapsgewijze gids
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Generate PDF417 barcode in C# and learn how to create a PNG image with
    custom layout—quick guide for barcode generation.
  headline: Generate PDF417 barcode and create barcode PNG in C#
  type: TechArticle
tags:
- PDF417
- barcode
- C#
title: Genereer PDF417‑barcode en maak barcode‑PNG in C#
url: /nl/net/compact-pdf417-encoding/generate-pdf417-barcode-and-create-barcode-png-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Genereer PDF417-barcode en maak barcode-PNG in C#

Als je een **PDF417-barcode** moet genereren voor een instapkaart, ticket of inventarislabel, laat deze gids je precies zien hoe je dat doet in C#. In de eerste paar regels zie je een compleet, uitvoerbaar voorbeeld dat een PDF417-barcode maakt en opslaat als een PNG-afbeelding. Je leert ook **hoe je PDF417 kunt maken** met een aangepaste lay-out zodat de barcode precies past bij de gewenste grootte.

Deze tutorial behandelt alles wat je nodig hebt:

* Het vereiste NuGet‑pakket en de namespaces.  
* Stap‑voor‑stap code die de generator initialiseert, kolommen, rijen en foutcorrectie configureert, en het PNG‑bestand schrijft.  
* Tips voor het verwerken van grote gegevensreeksen, het aanpassen van de beeldresolutie en het insluiten van de barcode in een PDF‑document.

Ervaring met barcode‑bibliotheken is niet vereist—alleen een basis .NET‑ontwikkelomgeving.

## Vereisten

* .NET 6.0 SDK of later (de code werkt ook met .NET Core 3.1+).  
* Visual Studio 2022, VS Code, of een andere C#‑compatibele IDE.  
* Het **Aspose.BarCode for .NET** NuGet‑pakket (of een andere bibliotheek die een `BarcodeGenerator` met `EncodeTypes.Pdf417` exposeert). Installeer het met:

```bash
dotnet add package Aspose.BarCode
```

## Stap 1: Initialiseert de PDF417-barcodegenerator

De eerste regel maakt een `BarcodeGenerator`‑instantie, vertelt de bibliotheek om de PDF417‑symbologie te gebruiken, en levert de gegevens die je wilt coderen.

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

// ...

// Step 1: Initialize a PDF417 barcode generator with the desired data
BarcodeGenerator generator = new BarcodeGenerator(
    EncodeTypes.Pdf417,
    "https://example.com/flight/AB1234");
```

**Waarom dit belangrijk is** – `EncodeTypes.Pdf417` selecteert de 2‑D PDF417‑standaard, die tot 1 800 tekens kan opslaan. De constructor valideert ook de gegevenslengte, zodat je vroeg een uitzondering krijgt als de string te lang is.

## Stap 2: Configureer een aangepaste lay-out (kolommen, rijen en foutcorrectie)

PDF417 stelt je in staat het aantal kolommen en rijen te regelen, wat direct de breedte en hoogte van de barcode beïnvloedt. Het aanpassen van deze waarden helpt je de barcode in een vooraf gedefinieerde labelgrootte te passen.

```csharp
// Step 2: Configure a custom layout by setting columns, rows, and error correction
generator.Parameters.Barcode.Pdf417.Columns = 4;          // Number of data columns
generator.Parameters.Barcode.Pdf417.Rows = 9;             // Number of rows (height)
generator.Parameters.Barcode.Pdf417.ErrorLevel = 5;      // Range 0‑8, higher = more redundancy
```

**Waarom je deze instellingen zou kunnen wijzigen**  

* **Columns** beïnvloeden de horizontale grootte; minder kolommen maken de barcode smaller.  
* **Rows** beïnvloeden de verticale grootte; meer rijen verhogen de hoogte maar verbeteren de leesbaarheid op scanners met lage resolutie.  
* **ErrorLevel** voegt redundante gegevens toe, nuttig wanneer de barcode beschadigd kan raken of op media van lage kwaliteit wordt afgedrukt.

## Stap 3: Sla de barcode op als een PNG‑afbeelding

PNG is verliesloos, waardoor het ideaal is voor afdrukken en weergave op schermen. De `Save`‑methode schrijft de gegenereerde afbeelding naar de schijf.

```csharp
using System;
using System.IO;

// Step 3: Save the generated barcode as a PNG image
string outputPath = Path.Combine(Directory.GetCurrentDirectory(), "CustomPdf417.png");
generator.Save(outputPath, BarCodeImageFormat.Png);
Console.WriteLine($"Barcode saved to {outputPath}");
```

**Wat je zult zien** – Een bestand genaamd `CustomPdf417.png` verschijnt in je projectmap. Het openen ervan toont een nette PDF417-barcode die de door jou opgegeven URL codeert.

## Volledig, uitvoerbaar voorbeeld

Maak een nieuw console‑project (`dotnet new console`), vervang de gegenereerde `Program.cs` door de onderstaande code, en voer het uit. Het programma maakt het PNG‑bestand aan in dezelfde map als het uitvoerbare bestand.

```csharp
using System;
using System.IO;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Initialize the generator with the data to encode
        BarcodeGenerator generator = new BarcodeGenerator(
            EncodeTypes.Pdf417,
            "https://example.com/flight/AB1234");

        // Configure layout: 4 columns, 9 rows, medium error correction
        generator.Parameters.Barcode.Pdf417.Columns = 4;
        generator.Parameters.Barcode.Pdf417.Rows = 9;
        generator.Parameters.Barcode.Pdf417.ErrorLevel = 5;

        // Optional: increase image resolution for high‑quality prints
        generator.Parameters.ImageResolution = 300; // DPI

        // Save as PNG
        string outputPath = Path.Combine(Directory.GetCurrentDirectory(), "CustomPdf417.png");
        generator.Save(outputPath, BarCodeImageFormat.Png);

        Console.WriteLine($"Barcode saved to {outputPath}");
    }
}
```

**Verwachte console‑output**

```
Barcode saved to C:\Path\To\Your\Project\CustomPdf417.png
```

Open het PNG‑bestand met een willekeurige afbeeldingsviewer om te verifiëren dat de barcode correct is gegenereerd.

## Omgaan met grote gegevensreeksen

PDF417 kan tot 1 800 tekens coderen, maar de standaard kolom‑/rij‑instellingen zijn mogelijk niet voldoende voor zeer lange strings. Als je een `ArgumentException` krijgt over onvoldoende rijen, laat de bibliotheek de optimale grootte berekenen:

```csharp
generator.Parameters.Barcode.Pdf417.AutoSize = true;
```

Het instellen van `AutoSize` op `true` laat Aspose automatisch de kolom‑/rij‑combinatie kiezen die bij de gegevens past, waardoor handmatige afstemming niet meer nodig is.

## Barcode insluiten in een PDF (optioneel)

Als je de barcode in een PDF‑rapport nodig hebt, kun je deze opslaan naar een `MemoryStream` en toevoegen aan een Aspose.PDF‑document zonder een tussenbestand te schrijven:

```csharp
using System.IO;
using Aspose.Pdf;
using Aspose.Pdf.Text;

// ...

using (MemoryStream ms = new MemoryStream())
{
    // Write PNG data to the memory stream
    generator.Save(ms, BarCodeImageFormat.Png);
    ms.Position = 0; // reset stream for reading

    // Create a new PDF document
    Document pdfDoc = new Document();
    Page page = pdfDoc.Pages.Add();

    // Add the barcode image to the PDF page
    Image pdfImage = new Image
    {
        ImageStream = ms,
        Width = 200,
        Height = 100,
        HorizontalAlignment = HorizontalAlignment.Center
    };
    page.Paragraphs.Add(pdfImage);

    // Save the PDF
    string pdfPath = Path.Combine(Directory.GetCurrentDirectory(), "BarcodeReport.pdf");
    pdfDoc.Save(pdfPath);
    Console.WriteLine($"PDF with barcode saved to {pdfPath}");
}
```

Deze aanpak houdt alles in het geheugen, wat sneller is voor webservices die PDF’s on‑the‑fly genereren.

## Veelvoorkomende valkuilen en hoe ze te vermijden

| Probleem                            | Oorzaak                                 | Oplossing |
|-------------------------------------|----------------------------------------|-----------|
| Barcode is onscherp bij afdrukken   | PNG opgeslagen met lage DPI            | Stel `generator.Parameters.ImageResolution = 300;` in vóór `Save`. |
| Scanner kan de barcode niet lezen   | Onvoldoende foutcorrectie             | Verhoog `ErrorLevel` (0‑8). |
| Bestand‑niet‑gevonden‑exception      | Ongeldig uitvoerpad                    | Gebruik `Path.Combine(Directory.GetCurrentDirectory(), ...)` of geef een absoluut pad op. |
| Gegevens afgekapt                   | Gegevens overschrijden 1 800 tekens    | Splits de gegevens over meerdere barcodes of schakel over naar een symbologie met hogere capaciteit (bijv. QR). |

## Pro‑tip: Menselijk leesbare tekst toevoegen

Als je wilt dat de gecodeerde waarde onder de barcode verschijnt, schakel dan de bijschrift in:

```csharp
generator.Parameters.Barcode.CodeText = "Flight AB1234";
generator.Parameters.Barcode.ShowCodeText = true;
```

De tekst wordt automatisch gerenderd wanneer je de afbeelding opslaat.

## Conclusie

Je weet nu hoe je een **PDF417-barcode** kunt **genereren** in C# en **barcode‑PNG**‑bestanden kunt maken met een aangepaste lay-out. Het volledige voorbeeld behandelt initialisatie, lay-outconfiguratie, foutcorrectie‑afstemming, beeldresolutie en het opslaan van bestanden. Optionele secties

## Wat moet je hierna leren?

De volgende tutorials behandelen nauw verwante onderwerpen die voortbouwen op de technieken die in deze gids worden gedemonstreerd. Elke bron bevat complete werkende code‑voorbeelden met stap‑voor‑stap uitleg om je te helpen extra API‑functies onder de knie te krijgen en alternatieve implementatie‑benaderingen in je eigen projecten te verkennen.

- [Hoe PDF417-barcode te genereren met Aspose – Complete gids](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-with-aspose-complete-guide/)
- [Maak een PDF417-barcode met aangepaste lay-out in C# met Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-with-custom-layout-in-c/)
- [Hoe PDF417-barcode te genereren in C# – compact voorbeeld](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-compact-example/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}