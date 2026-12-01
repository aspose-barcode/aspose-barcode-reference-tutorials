---
category: general
date: 2026-11-30
description: Leer hoe je een micro‑PDF417‑barcode maakt in C# en een barcode‑afbeelding
  genereert in C# met een compleet, uitvoerbaar voorbeeld.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create micro PDF417 barcode
- create barcode image C#
- Micro PDF417 C# example
- barcode generator C#
- barcode X‑dimension pixels
language: nl
lastmod: 2026-11-30
og_description: Maak een micro‑PDF417‑barcode in C# en maak een barcode‑afbeelding
  in C# met deze volledige tutorial die volledige broncode en best‑practice‑tips bevat.
og_image_alt: Screenshot of a generated micro PDF417 barcode saved as a PNG file
og_title: Micro PDF417‑barcode maken in C# – stapsgewijze handleiding
schemas:
- author: GroupDocs
  dateModified: '2026-11-30'
  description: Learn how to create micro PDF417 barcode in C# and create barcode image
    C# with a complete, runnable example.
  headline: How to create micro PDF417 barcode in C# and generate a barcode image
  type: TechArticle
tags:
- barcode
- C#
- PDF417
title: Hoe een micro PDF417-barcode te maken in C# en een barcode-afbeelding te genereren
url: /nl/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-in-c-and-generate-a-barco/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hoe een micro PDF417 barcode te maken in C# en een barcode‑afbeelding te genereren

Als je een **micro PDF417 barcode moet maken** in een .NET‑applicatie, laat deze gids je precies zien hoe je dat doet en hoe je **barcode‑afbeeldingen in C#** kunt maken die kunnen worden gebruikt in rapporten, etiketten of mobiele apps. Je ziet een volledig, kant‑klaar voorbeeld, begrijpt waarom elke instelling belangrijk is, en leert hoe je de code kunt aanpassen voor verschillende vereisten.

De tutorial behandelt:

* Het instellen van de barcode‑generatorbibliotheek  
* Het configureren van X‑dimensie en kolomaantal voor een Micro PDF417‑symbool  
* Het opslaan van het resultaat als een PNG‑bestand  
* Tips voor het omgaan met Unicode‑tekens en het schalen van de afbeelding  

Er is geen externe documentatie nodig—kopieer gewoon de code, voer deze uit, en je hebt een barcode‑afbeelding op schijf.

## Vereisten

Voordat je begint, zorg dat je het volgende hebt:

* .NET 6.0 of later (de code werkt ook met .NET Framework 4.7+)  
* Een referentie naar een barcode‑generatiebibliotheek die Micro PDF417 ondersteunt, zoals **Aspose.BarCode for .NET** of **GroupDocs.Barcode**. Het voorbeeld gebruikt de Aspose‑namespace, maar de API‑aanroepen zijn vergelijkbaar in andere bibliotheken.  
* Een IDE of editor waar je je prettig bij voelt (Visual Studio, Rider, of VS Code)

## Stap 1: Installeer de barcode‑bibliotheek

Voeg het NuGet‑pakket toe aan je project:

```bash
dotnet add package Aspose.BarCode
```

Het pakket levert de `BarcodeGenerator`‑klasse, de `EncodeTypes`‑enumeratie en de `BarCodeImageFormat`‑enum die later worden gebruikt.

## Stap 2: Initialiseert de generator en kies het Micro PDF417‑formaat

Het maken van een **Micro PDF417 barcode** begint met de `BarcodeGenerator`‑constructor. Je geeft de `EncodeTypes.MicroPdf417`‑enumwaarde en de tekst die je wilt coderen door.

```csharp
using Aspose.BarCode.Generation;
using Aspose.BarCode;

class Program
{
    static void Main()
    {
        // Step 2: Initialize the generator with Micro PDF417 and the data string
        var generator = new BarcodeGenerator(EncodeTypes.MicroPdf417, "Åspóse.Barcóde©");
```

*Waarom dit belangrijk is*: `EncodeTypes.MicroPdf417` vertelt de bibliotheek om de compacte versie van PDF417 te produceren, wat ideaal is voor kleine etiketten of mobiele schermen. De gegevensreeks kan Unicode‑tekens bevatten; de generator selecteert automatisch de juiste coderingsmodus.

## Stap 3: Stel de X‑dimensie (module‑breedte) in pixels in

De X‑dimensie bepaalt hoe breed elk barcode‑module wordt weergegeven. Een waarde van 2 pixels levert een duidelijke, scanbare afbeelding op terwijl de totale grootte klein blijft.

```csharp
        // Step 3: Define the module width (X‑dimension) in pixels
        generator.Parameters.Barcode.XDimension.Pixels = 2;
```

**Tip**: Als je een grotere barcode nodig hebt voor afdrukken op een poster, verhoog deze waarde naar 4 of 5 pixels. Het verlagen onder 1 pixel kan de barcode onleesbaar maken voor de meeste scanners.

## Stap 4: Kies het aantal kolommen

Micro PDF417 laat je opgeven hoeveel kolommen het symbool moet hebben. Vier kolommen bieden een goede balans tussen leesbaarheid en compactheid voor de meeste toepassingen.

```csharp
        // Step 4: Set the number of columns (4 is a common default)
        generator.Parameters.Barcode.Pdf417.Columns = 4;
```

**Randgeval**: Bij het coderen van zeer lange tekenreeksen kan de bibliotheek automatisch het kolomaantal verhogen. Je kunt dit gedrag overschrijven door ook `Rows` in te stellen als je een vaste lay-out nodig hebt.

## Stap 5: Sla de barcode op als een PNG‑afbeelding

Schrijf tenslotte de barcode naar een bestand. PNG behoudt de scherpe randen die nodig zijn voor betrouwbare scanning.

```csharp
        // Step 5: Save the generated barcode as a PNG file
        string outputPath = Path.Combine(
            Environment.GetFolderPath(Environment.SpecialFolder.Desktop),
            "MicroPdf417.png");

        generator.Save(outputPath, BarCodeImageFormat.Png);
        Console.WriteLine($"Barcode saved to {outputPath}");
    }
}
```

Na het uitvoeren van het programma vind je `MicroPdf417.png` op je bureaublad. Het openen van het bestand toont een nette Micro PDF417‑symbool dat de oorspronkelijke Unicode‑tekst codeert.

## Volledig, uitvoerbaar voorbeeld

Door alle onderdelen samen te voegen, hier is het volledige bronbestand dat je kunt kopiëren naar een nieuw console‑project:

```csharp
using System;
using System.IO;
using Aspose.BarCode.Generation;
using Aspose.BarCode;

namespace BarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // Initialize generator with Micro PDF417 and sample data
            var generator = new BarcodeGenerator(EncodeTypes.MicroPdf417, "Åspóse.Barcóde©");

            // Configure visual properties
            generator.Parameters.Barcode.XDimension.Pixels = 2;   // module width
            generator.Parameters.Barcode.Pdf417.Columns = 4;    // column count

            // Determine output location (desktop for convenience)
            string outputPath = Path.Combine(
                Environment.GetFolderPath(Environment.SpecialFolder.Desktop),
                "MicroPdf417.png");

            // Save as PNG
            generator.Save(outputPath, BarCodeImageFormat.Png);

            Console.WriteLine($"Barcode saved to {outputPath}");
        }
    }
}
```

### Verwachte output

Het uitvoeren van het programma geeft een bevestigingsregel weer:

```
Barcode saved to C:\Users\<YourUser>\Desktop\MicroPdf417.png
```

Het openen van de PNG toont een compacte Micro PDF417‑barcode die de tekenreeks `Åspóse.Barcóde©` codeert.

## Veelgestelde vragen en hoe ze op te lossen

| Vraag | Antwoord |
|----------|--------|
| **Kan ik andere afbeeldingsformaten genereren?** | Ja. Vervang `BarCodeImageFormat.Png` door `Jpeg`, `Bmp` of `Gif` afhankelijk van je downstream‑vereisten. |
| **Wat als de barcode te klein lijkt op high‑DPI‑schermen?** | Verhoog `XDimension.Pixels` of stel `generator.Parameters.Barcode.YDimension.Pixels` in om de verticale schaal te regelen. |
| **Moet ik foutcorrectie handmatig instellen?** | Micro PDF417 gebruikt ingebouwde foutcorrectie; de bibliotheek kiest automatisch het optimale niveau op basis van de lengte van je gegevens. |
| **Hoe voeg ik de PNG toe aan een PDF‑rapport?** | Gebruik een PDF‑bibliotheek (bijv. iText7) om de afbeeldingsstroom die wordt geretourneerd door `generator.GenerateBarCodeImage()` toe te voegen in plaats van eerst op schijf op te slaan. |
| **Is de Unicode‑tekst veilig voor alle scanners?** | De meeste moderne scanners ondersteunen UTF‑8 in PDF417. Als je compatibiliteitsproblemen ondervindt, vervang dan speciale tekens door hun ASCII‑equivalenten vóór het coderen. |

## Pro‑tip: hergebruik de generator voor batchverwerking

Als je veel barcodes moet maken (bijv. voor een productcatalogus), instantieer je de `BarcodeGenerator` één keer, wijzig je `generator.CodeText` voor elk item, en roep je `Save` herhaaldelijk aan. Dit voorkomt de overhead van het opnieuw maken van het object en versnelt batch‑taken.

```csharp
var generator = new BarcodeGenerator(EncodeTypes.MicroPdf417, string.Empty);
generator.Parameters.Barcode.XDimension.Pixels = 2;
generator.Parameters.Barcode.Pdf417.Columns = 4;

foreach (var product in productList)
{
    generator.CodeText = product.Sku;          // set new data
    string fileName = $"{product.Sku}.png";
    generator.Save(Path.Combine(outputFolder, fileName), BarCodeImageFormat.Png);
}
```

## Conclusie

Je weet nu hoe je een **micro PDF417 barcode** in C# kunt **maken** en **barcode‑afbeeldingen in C#** kunt genereren die klaar zijn voor afdrukken, inbedden of digitale distributie. Het voorbeeld toont de essentiële stappen — het initialiseren van de generator, het configureren van X‑dimensie en kolommen, en het opslaan van een PNG‑afbeelding — en behandelt tevens veelvoorkomende variaties zoals verschillende afbeeldingsformaten, schalen en batchverwerking.

### Wat je hierna kunt verkennen

* **Scan de barcode** met een mobiele SDK (bijv. ZXing.Net) om de leesbaarheid te verifiëren.  
* **Genereer andere 2‑D‑symbolen** zoals QR‑code of Data Matrix met dezelfde `BarcodeGenerator`‑klasse.  
* **Pas kleuren aan** door `generator.Parameters.Barcode.ForeColor` en `BackColor` in te stellen.  
* **Integreer met ASP.NET Core** om barcode‑afbeeldingen op aanvraag te leveren via een API‑endpoint.

Voel je vrij om te experimenteren met de instellingen, vervang de voorbeeldtekst, en integreer de code in je eigen projecten. Veel programmeerplezier!

## Wat moet je hierna leren?

De volgende tutorials behandelen nauw verwante onderwerpen die voortbouwen op de technieken die in deze gids worden getoond. Elke bron bevat volledige werkende code‑voorbeelden met stapsgewijze uitleg om je te helpen extra API‑functies onder de knie te krijgen en alternatieve implementatie‑benaderingen in je eigen projecten te verkennen.

- [Hoe een micro PDF417 barcode te maken en om te zetten naar PNG in C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-and-convert-it-to-png-in/)
- [Barcode PNG maken in C# – volledige gids voor GS1 Micro PDF417](/barcode/english/net/gs1-barcode-encoding/create-barcode-png-in-c-full-guide-to-gs1-micro-pdf417/)
- [Hoe een micro PDF417 barcode te maken in C# – stapsgewijze gids](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-in-c-step-by-step-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}