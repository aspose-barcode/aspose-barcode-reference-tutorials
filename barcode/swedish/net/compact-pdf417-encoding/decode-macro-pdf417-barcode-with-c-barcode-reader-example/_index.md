---
category: general
date: 2026-12-30
description: Dekoda macro PDF417-streckkod med ett C#-exempel på streckkodsläsare
  som visar hur man extraherar alla Macro PDF417-fält från en bild.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- decode macro PDF417 barcode
- c# barcode reader example
- macro pdf417 extended properties
- read barcode in C#
- barcode decoding tutorial
language: sv
lastmod: 2026-12-30
og_description: Dekoda macro PDF417‑streckkod med ett C#‑streckkodsläsareexempel.
  Följ den steg‑för‑steg‑guiden för att läsa all Macro PDF417‑metadata från en bild.
og_image_alt: Diagram showing decode macro PDF417 barcode process in C#
og_title: Avkoda macro PDF417‑streckkod med C# – komplett läsarexempel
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
title: Avkoda macro PDF417‑streckkod med exempel på C#‑streckkodsläsare
url: /sv/net/compact-pdf417-encoding/decode-macro-pdf417-barcode-with-c-barcode-reader-example/
---

# Avkoda macro PDF417 streckkod med C# streckkodsläsare‑exempel

Om du behöver **avkoda macro PDF417 streckkod** i en .NET‑applikation visar den här handledningen ett komplett, färdigt‑att‑köra C#‑streckkodsläsare‑exempel. Du får se hur du konfigurerar läsaren, itererar över upptäckta symboler och hämtar varje utökad Macro PDF417‑egenskap såsom fil‑ID, segment‑ID, kontrollsumma och tidsstämpel.

Reading macro‑PDF417 data is common when scanning shipping labels, boarding passes, or any document that splits a large payload across multiple symbols. This guide covers the whole workflow so you can integrate the solution into a point‑of‑sale system, a mobile scanning app, or a back‑office batch processor.

![Decode macro PDF417 barcode process in C#](placeholder.png "Decode macro PDF417 barcode process in C#")

## Förutsättningar

Innan du börjar, se till att du har:

* .NET 6.0 SDK eller senare (koden fungerar också med .NET Framework 4.7+)
* En C#‑IDE (Visual Studio, Rider eller VS Code med C#‑tillägget)
* **GroupDocs.Barcode**‑NuGet‑paketet, som tillhandahåller `BarCodeReader`, `DecodeType` och egenskapsgruppen `Extended.Pdf417`
* En bildfil som innehåller en Macro PDF417‑streckkod (exemplet använder `ExtPDF417Meta.png`)

> **Proffstips:** Om du inte har en exempelbild, generera en med en gratis online‑Macro PDF417‑generator och spara den som PNG.

## Steg 1: Installera streckkodsbiblioteket

Öppna en terminal i projektmappen och kör:

```bash
dotnet add package GroupDocs.Barcode
```

Paketet lägger till klassen `BarCodeReader`, uppräkningen `DecodeType` och objektet `BarCodeResult` som exponerar makrofälten `Extended.Pdf417`.

## Steg 2: Skapa ett nytt konsolprojekt

```bash
dotnet new console -n MacroPdf417Demo
cd MacroPdf417Demo
```

Detta skapar en `Program.cs`‑fil där du placerar demo‑koden.

## Steg 3: Lägg till bildsökvägen och initiera läsaren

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

### Varför detta fungerar

* **`DecodeType.MacroPdf417`** talar om för biblioteket att leta efter macro‑varianten, som innehåller extra metadata utöver den vanliga PDF417‑payloaden.  
* **`result.Extended.Pdf417`** exponerar de extra fälten som definieras av ISO/IEC 15438‑standarden för makrosymboler. Att komma åt dem direkt eliminerar behovet av manuell parsning.

## Steg 4: Bygg och kör exemplet

```bash
dotnet run
```

Du bör se en utskrift liknande följande (värdena beror på källbilden):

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

Konsolen skriver ut både den mänskligt läsbara payloaden (`CodeText`) och varje **Macro PDF417‑utökad egenskap**. Du kan nu lagra dessa värden i en databas, validera kontrollsumman eller återmontera delade filer.

## C#‑streckkodsläsare‑exempel: hantera flera symboler

I verkliga scenarier kan en enda bild innehålla flera Macro PDF417‑symboler (t.ex. ett flersidigt dokument). Samma `foreach`‑loop bearbetar redan varje symbol, men du kanske vill gruppera dem efter `MacroPdf417FileId` för att återuppbygga den ursprungliga datan.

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

**Förklaring**

* Ordboken använder segment‑ID som nyckel, vilket garanterar korrekt ordning.  
* `OrderBy` säkerställer att segmenten sammanfogas i den sekvens som definieras av streckkodsspecifikationen.  
* Detta mönster är det rekommenderade sättet att återuppbygga ett stort meddelande som delats över flera Macro PDF417‑symboler.

## Vanliga fallgropar och hur du undviker dem

| Problem | Varför det händer | Lösning |
|-------|----------------|-----|
| **Inga resultat returnerade** | Bilden är för suddig eller `DecodeType` är satt till `Pdf417` istället för `MacroPdf417`. | Se till att du använder `DecodeType.MacroPdf417` och tillhandahåller en högupplöst bild (≥300 dpi). |
| **Utökade egenskaper är null** | Biblioteksversionen föregår makro‑specifika tillägg. | Uppgradera till den senaste GroupDocs.Barcode‑paketet. |
| **Felaktig segmentordning** | Lita på ordningen från `ReadBarCodes()` istället för segment‑ID. | Använd segment‑ID (`MacroPdf417SegmentId`) för att sortera, som visas ovan. |
| **Kontrollsummeavvikelse** | Skadad streckkod eller felaktig felkorrigeringsnivå. | Validera `MacroPdf417Checksum` mot en beräknad kontrollsumma; om den misslyckas, begär en omskannad bild. |

## Utöka exemplet

Du kan kombinera makroläsaren med andra avkodningstyper i ett enda anrop:

```csharp
using (BarCodeReader reader = new BarCodeReader(
    imagePath,
    DecodeType.MacroPdf417 | DecodeType.QR | DecodeType.Code128))
{
    // The same loop now returns QR codes, Code128, and Macro PDF417 symbols.
}
```

Detta är praktiskt när en etikett blandar en QR‑kod för snabb URL‑åtkomst och ett Macro PDF417‑block för massdata. Det visar också hur du kan **läsa streckkod i C#** över flera symboltyper utan att skapa separata läsare.

## Slutsats
## Vad bör du lära dig härnäst?


De följande handledningarna täcker närbesläktade ämnen som bygger på teknikerna som demonstreras i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationsmetoder i dina egna projekt.

- [c# streckkodsläsare‑handledning – läs Macro PDF417‑streckkoder steg för steg med GroupDocs.Barcode](/barcode/english/net/compact-pdf417-encoding/c-barcode-reader-tutorial-read-macro-pdf417-barcodes-step-by/)
- [Generera streckkod C# med Macro PDF417 – fullständigt exempel](/barcode/english/net/compact-pdf417-encoding/generate-barcode-c-with-macro-pdf417-full-example/)
- [Hur man läser macro PDF417‑streckkod i C# med Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-read-macro-pdf417-barcode-in-c-with-aspose-barcode/)