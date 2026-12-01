---
category: general
date: 2026-11-30
description: Leer hoe je een PDF417‑barcode genereert in C# en de barcodegrootte verkleint.
  Deze stapsgewijze tutorial laat zien hoe je de barcodegrootte instelt en de afbeelding
  opslaat.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- generate pdf417 barcode
- how to generate barcode image
- how to reduce barcode size
- how to set barcode size
language: nl
lastmod: 2026-11-30
og_description: Genereer PDF417-barcode in C# snel. Volg deze gids om te leren hoe
  je een barcode‑afbeelding genereert, de barcodegrootte verkleint en de barcodegrootte
  instelt voor optimale resultaten.
og_image_alt: generate pdf417 barcode example showing a compact PNG image
og_title: PDF417‑barcode genereren in C# – volledige stapsgewijze handleiding
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Learn how to generate PDF417 barcode in C# and reduce barcode size.
    This step‑by‑step tutorial shows how to set barcode size and save the image.
  headline: How to generate PDF417 barcode in C# – a complete guide
  type: TechArticle
tags:
- barcode
- PDF417
- C#
- image generation
title: Hoe PDF417‑barcode te genereren in C# – een complete gids
url: /nl/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-a-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hoe PDF417-barcode te genereren in C# – een volledige gids

Als je een **PDF417-barcode** moet genereren voor een mobiel ticket, identiteitskaart of voorraadlabel, laat deze tutorial je precies zien hoe je dat doet. Je ziet hoe je een barcode‑afbeelding genereert, de grootte verkleint en de exacte barcode‑afmetingen instelt met slechts een paar regels C#‑code.

In de volgende secties leer je hoe je de barcode‑generator configureert, module‑afmetingen aanpast, het aantal kolommen kiest, compact‑modus inschakelt en uiteindelijk het resultaat opslaat als een PNG‑bestand. Er zijn geen externe tools nodig – alleen de Aspose.BarCode for .NET‑bibliotheek (of een compatibele API) en een .NET‑ontwikkelomgeving.

---

## Wat je nodig hebt

* .NET 6.0 of later (de code werkt met .NET Core en .NET Framework)
* Een referentie naar het **Aspose.BarCode for .NET** NuGet‑pakket (`Aspose.BarCode`)
* Basiskennis van C#‑syntaxis en Visual Studio (of je favoriete IDE)

Deze vereisten zorgen ervoor dat de code compileert zonder extra configuratie.

---

## PDF417-barcode genereren met C# (primaire stap)

De eerste stap is een instantie van `BarcodeGenerator` maken en het type `EncodeTypes.Pdf417` opgeven. Dit vertelt de bibliotheek welke symbologie gebruikt moet worden.

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Step 1: Create a PDF417 barcode generator with the desired text
        BarcodeGenerator barcodeGenerator = new BarcodeGenerator(
            EncodeTypes.Pdf417,               // PDF417 symbology
            "Åspóse.Barcóde©");               // Data to encode (Unicode supported)

        // The rest of the configuration is handled in the next sections
    }
}
```

*Waarom dit belangrijk is*: Het instantieren van de generator met `EncodeTypes.Pdf417` selecteert automatisch de juiste coderingsregels voor PDF417, een gestapelde lineaire barcode die grote hoeveelheden data kan opslaan.

---

## Hoe de barcode‑grootte in te stellen – module‑afmetingen aanpassen

De visuele grootte van een barcode wordt bepaald door de **module (X)‑dimensie**, die de breedte van het kleinste element definieert. Je kunt dit in pixels regelen:

```csharp
// Step 2: Define the module (X) dimension in pixels
barcodeGenerator.Parameters.Barcode.XDimension.Pixels = 2;
```

Het instellen van `XDimension.Pixels` op **2** levert een compacte maar leesbare barcode op. Grotere waarden vergroten de totale breedte, terwijl kleinere waarden de barcode strakker maken. Pas deze waarde aan om overeen te komen met de DPI van de printer of de schermresolutie.

---

## Hoe een barcode‑afbeelding te genereren – kolommen en formaat kiezen

PDF417 laat je het aantal kolommen specificeren, wat de balans tussen hoogte en breedte van de barcode beïnvloedt. Minder kolommen geven een hogere barcode; meer kolommen maken deze breder.

```csharp
// Step 3: Set the number of columns for the PDF417 code
barcodeGenerator.Parameters.Barcode.Pdf417.Columns = 3;
```

Na het configureren van de kolommen kun je de afbeelding genereren in elk ondersteund formaat (PNG, JPEG, BMP, enz.). PNG is verliesvrij en werkt goed voor de meeste UI‑scenario's.

---

## Hoe de barcode‑grootte te verkleinen – compact‑modus inschakelen

Wanneer je een kleinere footprint nodig hebt, schakel je **compact‑modus** in door de barcode te verkorten. Dit verwijdert onnodige padding en verkleint de uiteindelijke afbeeldingsgrootte zonder de gegevensintegriteit te compromitteren.

```csharp
// Step 4: Enable compact mode by truncating the barcode (reduces size)
barcodeGenerator.Parameters.Barcode.Pdf417.Truncate = true;
```

*Tip*: Compact‑modus is vooral nuttig voor mobiele toepassingen waar schermruimte beperkt is.

---

## Het gegenereerde barcode opslaan – laatste stap

Schrijf tenslotte de barcode naar een bestand. De `Save`‑methode accepteert een bestandspad en een enum voor het afbeeldingsformaat.

```csharp
// Step 5: Save the generated barcode as a PNG image
string outputPath = @"C:\Barcodes\CompactPdf417.png";
barcodeGenerator.Save(outputPath, BarCodeImageFormat.Png);
```

Wanneer je het programma uitvoert, zal `CompactPdf417.png` een scherpe PDF417-barcode bevatten die de door jou ingestelde afmetingen respecteert.

---

## Volledig, uitvoerbaar voorbeeld

Alle onderdelen samenvoegen levert een zelfstandige applicatie op die je kunt kopiëren, plakken en uitvoeren:

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Create the generator with the desired text
        BarcodeGenerator barcodeGenerator = new BarcodeGenerator(
            EncodeTypes.Pdf417,
            "Åspóse.Barcóde©");

        // Set module size (how to set barcode size)
        barcodeGenerator.Parameters.Barcode.XDimension.Pixels = 2;

        // Choose column count (affects overall dimensions)
        barcodeGenerator.Parameters.Barcode.Pdf417.Columns = 3;

        // Reduce visual footprint (how to reduce barcode size)
        barcodeGenerator.Parameters.Barcode.Pdf417.Truncate = true;

        // Save as PNG (how to generate barcode image)
        string outputPath = @"C:\Barcodes\CompactPdf417.png";
        barcodeGenerator.Save(outputPath, BarCodeImageFormat.Png);

        Console.WriteLine($"Barcode saved to {outputPath}");
    }
}
```

**Verwachte output**: De console print het bestandspad, en de PNG‑afbeelding toont een compacte PDF417-barcode die de string `"Åspóse.Barcóde©"` codeert.

---

## Veelgestelde vragen en afhandeling van randgevallen

| Vraag | Antwoord |
|----------|--------|
| *Wat als de data meer tekens bevat dan één PDF417‑symbool kan bevatten?* | PDF417 splitst de data automatisch over meerdere rijen. Je kunt `Columns` verhogen of de bibliotheek de rij‑overloop laten afhandelen. |
| *Kan ik het foutcorrectieniveau wijzigen?* | Ja. Gebruik `barcodeGenerator.Parameters.Barcode.Pdf417.ErrorLevel = Pdf417ErrorLevel.Level3;` (Level0–Level8). Hogere niveaus verhogen de redundantie maar ook de grootte. |
| *Hoe genereer ik een barcode met een transparante achtergrond?* | Stel `barcodeGenerator.Parameters.Barcode.BackgroundColor = System.Drawing.Color.Transparent;` in vóór het aanroepen van `Save`. |
| *Wordt Unicode ondersteund?* | Absoluut. Het voorbeeld gebruikt tekens zoals `Å` en `©`. De bibliotheek codeert ze intern met UTF‑8. |
| *Wat als ik een JPEG in plaats van PNG nodig heb?* | Vervang `BarCodeImageFormat.Png` door `BarCodeImageFormat.Jpeg`. Pas de kwaliteit aan via `barcodeGenerator.Parameters.Image.JpegQuality`. |

Deze antwoorden anticiperen op de “wat als”‑scenario’s die ontwikkelaars vaak tegenkomen bij het werken met barcode‑generatie.

---

## Best practices en prestatietips

* **Herbruik de generator** als je veel barcodes in een lus moet maken — wijzig alleen de `CodeText`‑eigenschap in plaats van het object opnieuw te maken.
* **Cache XDimension‑waarden** bij het genereren van barcodes voor dezelfde printer‑DPI om herberekening van de grootte te vermijden.
* **Valideer invoergegevens** vóór het coderen; PDF417 gooit een uitzondering bij null‑ of lege strings.
* **Dispose objecten** wanneer ze niet meer nodig zijn (bijv. de generator in een `using`‑blok plaatsen) om native resources snel vrij te geven.

---

## Volgende stappen

Nu je weet **hoe je een barcode‑afbeelding genereert**, **hoe je de barcode‑grootte verkleint**, en **hoe je de barcode‑grootte instelt**, kun je gerelateerde onderwerpen verkennen:

* **De barcode in een PDF insluiten** – gebruik Aspose.PDF om de PNG direct op een documentpagina te plaatsen.
* **PDF417‑barcodes scannen** – integreer Aspose.BarCode’s `BarcodeReader` om de afbeelding die je zojuist hebt gemaakt te decoderen.
* **Dynamische barcode‑generatie in ASP.NET Core** – retourneer de PNG als een HTTP‑respons voor realtime weergave.

Elk van deze uitbreidingen bouwt voort op de concepten die in deze gids worden behandeld en vergroot de bruikbaarheid van je barcode‑workflow.

---

## Conclusie

Je beschikt nu over een volledige, productie‑klare methode om **PDF417-barcode** te genereren in C#. Door module‑afmetingen, kolomtelling en compact‑modus te configureren, beheer je **hoe je de barcode‑grootte instelt** en **hoe je de barcode‑grootte verkleint**, terwijl de `Save`‑aanroep laat zien **hoe je een barcode‑afbeelding genereert** in PNG‑formaat. Experimenteer met verschillende instellingen, integreer de code in je eigen services, en geniet van betrouwbare barcode‑generatie zonder externe tools.

## Wat moet je hierna leren?

De volgende tutorials behandelen nauw verwante onderwerpen die voortbouwen op de technieken die in deze gids worden gedemonstreerd. Elke bron bevat complete werkende code‑voorbeelden met stap‑voor‑stap‑uitleg om je te helpen extra API‑functies onder de knie te krijgen en alternatieve implementatie‑benaderingen in je eigen projecten te verkennen.

- [Hoe PDF417-barcode te genereren in C# en barcode‑grootte in te stellen](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-and-set-barcode-size/)
- [Hoe PDF417-barcode te genereren in C# – stapsgewijze gids](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-step-by-step-guide/)
- [Hoe micro PDF417-barcode te genereren in C# – stapsgewijze gids](/barcode/english/net/compact-pdf417-encoding/how-to-generate-micro-pdf417-barcode-in-c-step-by-step-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}