---
category: general
date: 2026-12-30
description: Decodeer macro‑PDF417‑barcode met een C#‑barcodelezer‑voorbeeld dat laat
  zien hoe alle macro‑PDF417‑velden uit een afbeelding te extraheren.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- decode macro PDF417 barcode
- c# barcode reader example
- macro pdf417 extended properties
- read barcode in C#
- barcode decoding tutorial
language: nl
lastmod: 2026-12-30
og_description: Decodeer macro PDF417‑barcode met een C#‑barcodelezer‑voorbeeld. Volg
  de stapsgewijze handleiding om alle Macro PDF417‑metadata uit een afbeelding te
  lezen.
og_image_alt: Diagram showing decode macro PDF417 barcode process in C#
og_title: Decodeer macro PDF417‑barcode met C# – compleet lezer‑voorbeeld
schemas:
- author: GroupDocs
  dateModified: '2026-12-30'
  description: Decode macro PDF417 barcode using a C# barcode reader example that
    shows how to extract all Macro PDF417 fields from an image.
  headline: Decode macro PDF417 barcode with C# barcode reader example
  type: TechArticle
tags:
- barcode
- C#
- PDF417
title: Decodeer macro PDF417-barcode met C# barcodelezer‑voorbeeld
url: /nl/net/compact-pdf417-encoding/decode-macro-pdf417-barcode-with-c-barcode-reader-example/
---

# Macro PDF417 barcode decoderen met C# barcode lezer voorbeeld

Als je een **macro PDF417 barcode** moet **decoderen** in een .NET‑applicatie, laat deze tutorial je een compleet, kant‑klaar C# barcode lezer voorbeeld zien. Je ziet hoe je de lezer configureert, over gedetecteerde symbolen iterereert en elke uitgebreide Macro PDF417‑eigenschap ophaalt, zoals bestand‑ID, segment‑ID, checksum en tijdstempel.

Het lezen van macro‑PDF417‑gegevens is gebruikelijk bij het scannen van verzendlabels, instapkaarten of elk document dat een grote payload over meerdere symbolen verdeelt. Deze gids behandelt de volledige workflow zodat je de oplossing kunt integreren in een point‑of‑sale‑systeem, een mobiele scan‑app of een back‑office batch‑processor.

![Decode macro PDF417 barcode process in C#](placeholder.png "Decode macro PDF417 barcode process in C#")

## Vereisten

Voordat je begint, zorg dat je het volgende hebt:

* .NET 6.0 SDK of later (de code werkt ook met .NET Framework 4.7+)
* Een C# IDE (Visual Studio, Rider, of VS Code met de C# extensie)
* Het **GroupDocs.Barcode** NuGet‑pakket, dat `BarCodeReader`, `DecodeType` en de `Extended.Pdf417` eigenschapsgroep levert
* Een afbeeldingsbestand dat een Macro PDF417 barcode bevat (het voorbeeld gebruikt `ExtPDF417Meta.png`)

> **Pro tip:** Als je geen voorbeeldafbeelding hebt, genereer er dan één met een gratis online Macro PDF417 generator en sla deze op als PNG.

## Stap 1: Installeer de barcode‑bibliotheek

Open een terminal in de projectmap en voer uit:

```bash
dotnet add package GroupDocs.Barcode
```

Het pakket voegt de `BarCodeReader`‑klasse, de `DecodeType`‑enumeratie en het `BarCodeResult`‑object toe dat de `Extended.Pdf417` macro‑velden blootlegt.

## Stap 2: Maak een nieuw console‑project

```bash
dotnet new console -n MacroPdf417Demo
cd MacroPdf417Demo
```

Dit maakt een `Program.cs`‑bestand aan waar je de demo‑code plaatst.

## Stap 3: Voeg het afbeeldingspad toe en initialiseert de lezer

```csharp
using System;
using GroupDocs.Barcode;
using GroupDocs.Barcode.Enums;

class Program
{
    static void Main()
    {
        // Define the path to the image that contains a Macro PDF417 barcode
        string imagePath = "YOUR_DIRECTORY/ExtPDF417Meta.png";

        // Create a BarCodeReader for the image, specifying the MacroPdf417 decode type
        using (BarCodeReader reader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
        {
            // Iterate through all detected barcodes in the image
            foreach (BarCodeResult result in reader.ReadBarCodes())
            {
                // Basic barcode information
                Console.WriteLine($"Code type: {result.CodeTypeName}");
                Console.WriteLine($"Code text: {result.CodeText}");

                // Macro PDF417 specific extended properties
                Console.WriteLine($"Macro file ID: {result.Extended.Pdf417.MacroPdf417FileId}");
                Console.WriteLine($"Macro segment ID: {result.Extended.Pdf417.MacroPdf417SegmentId}");
                Console.WriteLine($"Macro segments count: {result.Extended.Pdf417.MacroPdf417SegmentsCount}");
                Console.WriteLine($"Macro file name: {result.Extended.Pdf417.MacroPdf417FileName}");
                Console.WriteLine($"Macro checksum: {result.Extended.Pdf417.MacroPdf417Checksum}");
                Console.WriteLine($"Macro file size: {result.Extended.Pdf417.MacroPdf417FileSize}");
                Console.WriteLine($"Macro timestamp: {result.Extended.Pdf417.MacroPdf417TimeStamp}");
                Console.WriteLine($"Macro addressee: {result.Extended.Pdf417.MacroPdf417Addressee}");
                Console.WriteLine($"Macro sender: {result.Extended.Pdf417.MacroPdf417Sender}");
                Console.WriteLine($"Macro terminator: {result.Extended.Pdf417.MacroPdf417Terminator}");
            }
        }
    }
}
```

### Waarom dit werkt

* **`DecodeType.MacroPdf417`** vertelt de bibliotheek om te zoeken naar de macro‑variant, die extra metadata bevat naast de reguliere PDF417‑payload.  
* **`result.Extended.Pdf417`** toont de aanvullende velden die zijn gedefinieerd door de ISO/IEC 15438‑standaard voor macro‑symbolen. Directe toegang elimineert de noodzaak voor handmatige parsing.

## Stap 4: Bouw en voer het voorbeeld uit

```bash
dotnet run
```

Je zou output moeten zien die lijkt op het volgende (waarden hangen af van de bronafbeelding):

```
Code type: MacroPdf417
Code text: https://example.com/track?id=12345
Macro file ID: 42
Macro segment ID: 1
Macro segments count: 3
Macro file name: shipment_data.pdf
Macro checksum: 0x1A2B
Macro file size: 204800
Macro timestamp: 2023-04-12T08:45:00Z
Macro addressee: Warehouse A
Macro sender: Logistics Co.
Macro terminator: True
```

De console drukt zowel de mens‑leesbare payload (`CodeText`) als elke **Macro PDF417 extended property** af. Je kunt deze waarden nu opslaan in een database, de checksum valideren of gesplitste bestanden opnieuw samenstellen.

## C# barcode lezer voorbeeld: meerdere symbolen verwerken

In real‑world‑scenario's kan één afbeelding meerdere Macro PDF417‑symbolen bevatten (bijvoorbeeld een meer‑pagina document). Dezelfde `foreach`‑lus verwerkt al elk symbool, maar je wilt ze wellicht groeperen op `MacroPdf417FileId` om de originele data te reconstrueren.

```csharp
using System.Collections.Generic;
using System.Linq;

// Assume the reader has already been created as shown above
var segments = new SortedDictionary<int, BarCodeResult>();

foreach (BarCodeResult result in reader.ReadBarCodes())
{
    int fileId = result.Extended.Pdf417.MacroPdf417FileId;
    int segmentId = result.Extended.Pdf417.MacroPdf417SegmentId;
    // Store the result by its segment order
    segments[segmentId] = result;
}

// Reassemble the payload in correct order
string fullPayload = string.Concat(
    segments.OrderBy(kvp => kvp.Key)
            .Select(kvp => kvp.Value.CodeText));

Console.WriteLine($"Reassembled payload: {fullPayload}");
```

**Uitleg**

* Het woordenboek gebruikt de segment‑ID als sleutel, waardoor de juiste volgorde gegarandeerd is.  
* `OrderBy` zorgt ervoor dat de segmenten worden aaneengeschakeld in de volgorde die door de barcode‑specificatie is gedefinieerd.  
* Dit patroon is de aanbevolen manier om een groot bericht dat over meerdere Macro PDF417‑symbolen is gesplitst, weer op te bouwen.

## Veelvoorkomende valkuilen en hoe ze te vermijden

| Issue | Why it happens | Fix |
|-------|----------------|-----|
| **No results returned** | De afbeelding is te onscherp of de `DecodeType` is ingesteld op `Pdf417` in plaats van `MacroPdf417`. | Zorg ervoor dat je `DecodeType.MacroPdf417` gebruikt en een hoge‑resolutie afbeelding (≥300 dpi) levert. |
| **Extended properties are null** | De bibliotheekversie is ouder dan macro‑specifieke extensies. | Upgrade naar het nieuwste GroupDocs.Barcode‑pakket. |
| **Incorrect segment order** | Vertrouwen op de volgorde van `ReadBarCodes()` in plaats van de segment‑ID. | Gebruik de segment‑ID (`MacroPdf417SegmentId`) om te sorteren, zoals hierboven getoond. |
| **Checksum mismatch** | Beschadigde barcode of een niet‑overeenkomend fout‑correctieniveau. | Valideer `MacroPdf417Checksum` tegen een berekende checksum; als deze faalt, vraag om een opnieuw gescande afbeelding. |

## Voorbeeld uitbreiden

Je kunt de macro‑lezer combineren met andere decode‑types in één aanroep:

```csharp
using (BarCodeReader reader = new BarCodeReader(
    imagePath,
    DecodeType.MacroPdf417 | DecodeType.QR | DecodeType.Code128))
{
    // The same loop now returns QR codes, Code128, and Macro PDF417 symbols.
}
```

Dit is handig wanneer een label een QR‑code voor snelle URL‑toegang combineert met een Macro PDF417‑blok voor bulk‑data. Het toont ook hoe je **barcode lezen in C#** over meerdere symbologieën kunt uitvoeren zonder afzonderlijke lezers te maken.

## Conclusion

## Wat moet je hierna leren?

De volgende tutorials behandelen nauw verwante onderwerpen die voortbouwen op de technieken die in deze gids worden gedemonstreerd. Elke bron bevat complete werkende code‑voorbeelden met stap‑voor‑stap uitleg om je te helpen extra API‑functies onder de knie te krijgen en alternatieve implementatie‑benaderingen in je eigen projecten te verkennen.

- [c# barcode lezer tutorial – Macro PDF417 barcodes stap voor stap lezen met GroupDocs.Barcode](/barcode/english/net/compact-pdf417-encoding/c-barcode-reader-tutorial-read-macro-pdf417-barcodes-step-by/)
- [Barcode genereren C# met Macro PDF417 – volledig voorbeeld](/barcode/english/net/compact-pdf417-encoding/generate-barcode-c-with-macro-pdf417-full-example/)
- [Hoe macro PDF417 barcode lezen in C# met Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-read-macro-pdf417-barcode-in-c-with-aspose-barcode/)