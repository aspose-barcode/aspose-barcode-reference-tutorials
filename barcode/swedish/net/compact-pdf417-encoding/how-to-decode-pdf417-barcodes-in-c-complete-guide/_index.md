---
category: general
date: 2026-11-30
description: Lär dig hur du avkodar PDF417‑streckkoder i C# med Aspose.BarCode. Denna
  steg‑för‑steg‑guide visar också hur du läser streckkodsbilder och läser flera streckkoder
  effektivt.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to decode pdf417
- how to read barcode
- read multiple barcodes
language: sv
lastmod: 2026-11-30
og_description: Hur man avkodar PDF417‑streckkoder i C# med Aspose.BarCode. Följ den
  här guiden för att lära dig hur du läser streckkodsbilder och läser flera streckkoder
  i ett enda steg.
og_image_alt: Screenshot showing how to decode PDF417 barcodes in C#
og_title: Hur man avkodar PDF417‑streckkoder i C# – snabb, komplett guide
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
title: Hur man avkodar PDF417‑streckkoder i C# – komplett guide
url: /sv/net/compact-pdf417-encoding/how-to-decode-pdf417-barcodes-in-c-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Så dekodar du PDF417‑streckkoder i C# – komplett guide

Om du behöver veta **how to decode PDF417** streckkoder i en .NET‑applikation, ger den här handledningen dig en färdig‑att‑köra‑lösning. Du kommer att se exakt hur du läser streckkodsbilder, extraherar den utökade Macro PDF417‑metadata och **read multiple barcodes** från samma bild.

Exemplet använder Aspose.BarCode .NET‑biblioteket, som stödjer hela PDF417‑specifikationen, inklusive Macro PDF417‑tillägg som bär fil‑nivåinformation. I slutet av den här guiden kommer du att kunna klistra in koden i vilket C#‑projekt som helst och börja avkoda PDF417‑koder omedelbart.

## Förutsättningar

* .NET 6.0 eller senare (koden fungerar också med .NET Framework 4.7+)
* En aktuell version av **Aspose.BarCode for .NET** NuGet‑paketet  
  ```bash
  dotnet add package Aspose.BarCode
  ```
* En bildfil som innehåller en Macro PDF417‑streckkod (t.ex. `ExtPDF417Meta.png`)
* Grundläggande kunskap om C#‑konsolapplikationer

Inga ytterligare SDK:er eller externa verktyg krävs.

## Så dekodar du PDF417‑streckkoder – steg‑för‑steg

Följande avsnitt går igenom varje del av processen. Det primära nyckelordet visas i rubriken för att tillgodose SEO, medan de sekundära nyckelorden vävs in naturligt i texten.

### Steg 1: Skapa en `BarCodeReader` för en Macro PDF417‑bild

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

**Varför detta steg är viktigt** – `BarCodeReader`‑klassen är ingångspunkten för **how to read barcode**‑data. Genom att skicka `DecodeType.MacroPdf417` talar du om för motorn att leta efter PDF417‑formatet **och** dess Macro‑tillägg, som bär fil‑nivåmetadata såsom segment‑ID:n och tidsstämplar.

### Steg 2: Läs alla streckkoder som finns i bilden

Macro PDF417 kan bädda in flera segment i en enda bild, så du måste iterera över resultaten.

```csharp
// Step 2: Read all barcodes found in the image
foreach (BarCodeResult barcodeResult in barcodeReader.ReadBarCodes())
{
    // Process each barcodeResult inside the loop.
}
```

**Hur detta hanterar “read multiple barcodes”** – `ReadBarCodes()` returnerar en samling, inte bara ett enskilt resultat. Detta är det rekommenderade sättet att **read multiple barcodes** när de visas tillsammans (t.ex. staplade PDF417‑symboler).

### Steg 3: Skriv ut grundläggande information och Macro PDF417‑metadata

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

**Förklaring** – Varje `BarCodeResult` innehåller de generiska fälten (`CodeTypeName`, `CodeText`) plus ett `Extended.Pdf417`‑objekt som lagrar Macro PDF417‑metadata. Dessa egenskaper låter dig återskapa den ursprungliga filen som delades upp i flera PDF417‑segment.

#### Förväntad konsolutmatning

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

Om bilden innehåller tre segment kommer loopen att skriva ut tre liknande block, var och en med ett annat `MacroPdf417SegmentID`.

### Steg 4: Hantera kantfall och vanliga fallgropar

| Situation | Vad att hålla utkik efter | Rekommenderad åtgärd |
|-----------|---------------------------|----------------------|
| **Ingen streckkod hittad** | `ReadBarCodes()` returnerar en tom samling. | Kontrollera `if (!barcodeReader.ReadBarCodes().Any())` och logga ett vänligt meddelande. |
| **Korrupt segment** | Vissa fält (t.ex. `MacroPdf417Checksum`) kan vara `null`. | Skydda varje egenskap med en null‑koaliseringsoperator (`?? "N/A"`). |
| **Stora bilder** | Avkodning kan vara långsammare på högupplösta PNG‑filer. | Ändra storlek på bilden till högst 1500 px i bredd innan den skickas till läsaren. |
| **Flera streckkodstyper** | Bilden kan också innehålla QR‑koder. | Initiera läsaren med `DecodeType.AllSupported` och filtrera resultat efter `CodeTypeName`. |

Dessa tips förbättrar pålitligheten när du implementerar **how to read barcode**‑logik i produktionssystem.

### Steg 5: Sätt ihop hela programmet

Nedan är den kompletta, fristående konsolapplikationen. Kopiera den till ett nytt `.csproj` och kör den; den kommer att avkoda PDF417‑bilden och skriva ut varje metadata.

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

**Varför detta är det rekommenderade tillvägagångssättet** – Programmet följer den exakta sekvensen som behövs för **how to decode PDF417**: skapa läsaren, anropa `ReadBarCodes()`, loopa genom resultaten och säkert komma åt utökade fält. Alla nödvändiga `using`‑direktiv finns med, och koden kompileras med en enda NuGet‑referens.

## Så läser du streckkodsbilder effektivt

När du bara behöver upptäcka en enda streckkodstyp, ersätt `DecodeType.MacroPdf417` med `DecodeType.Pdf417`. Om du vill ha en universell scanner som automatiskt väljer den bästa algoritmen, använd `DecodeType.AllSupported`. Denna flexibilitet låter dig besvara den bredare frågan **how to read barcode** i många scenarier utan att ändra kärnlogiken.

## Läser flera streckkoder från en enda bild

`ReadBarCodes()`‑metoden returnerar en `BarCodeResultCollection`. Även om bilden bara innehåller en PDF417‑symbol fungerar samlingen fortfarande, vilket betyder att du alltid kan skriva kod som **read multiple barcodes** utan extra villkor. För bilder som kombinerar olika symboler (t.ex. PDF417 + QR) kommer samma loop att visa varje, och du kan filtrera efter `result.CodeTypeName`.

### Exempelfilter för

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}