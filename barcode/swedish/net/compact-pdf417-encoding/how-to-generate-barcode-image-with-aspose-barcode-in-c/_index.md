---
category: general
date: 2026-12-22
description: Hur man genererar streckkodbild med Aspose.BarCode för .NET. Lär dig
  att skapa en PDF417‑streckkod med MacroPdf417‑fält och spara den som PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to generate barcode image
- how to create pdf417 barcode
- Aspose.BarCode C#
- MacroPdf417 example
- barcode image PNG
language: sv
lastmod: 2026-12-22
og_description: Hur man genererar streckkodbild och skapar en MacroPdf417 PNG med
  Aspose.BarCode för .NET. Följ den här kompletta, steg‑för‑steg‑handledningen.
og_image_alt: Screenshot of a generated MacroPdf417 barcode image produced by Aspose.BarCode
  in C#
og_title: Hur man genererar streckkodbild med Aspose.BarCode – C#‑guide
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
title: Hur man genererar streckkodbild med Aspose.BarCode i C#
url: /sv/net/compact-pdf417-encoding/how-to-generate-barcode-image-with-aspose-barcode-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hur man genererar streckkodbild med Aspose.BarCode i C#

Om du behöver **hur man genererar streckkodbild** för ett dokumentautomatiseringsflöde, visar den här guiden dig de exakta stegen. Du kommer också att lära dig **hur man skapar pdf417 streckkod**-data som följer MacroPdf417-specifikationen, allt med ett enda, självständigt C#-program.

Att generera en streckkodbild är ett vanligt krav när du bygger fraktetiketter, lagersystem eller säkra dokument. I slutet av den här handledningen kommer du att ha ett körbart konsolprogram som skriver ut en PNG-fil som innehåller en fullt konfigurerad MacroPdf417-symbol.

## Förutsättningar

* .NET 6.0 SDK eller senare installerat  
* Visual Studio 2022 (eller någon IDE som stödjer .NET)  
* En aktiv licens för **Aspose.BarCode for .NET** (en gratis provversion fungerar för utveckling)

Add the Aspose.BarCode NuGet package to your project:

```bash
dotnet add package Aspose.BarCode
```

Paketet tillhandahåller klassen `BarcodeGenerator` som används genom hela den här handledningen.

## Översikt av MacroPdf417

MacroPdf417 är en utökning av den standardiserade PDF417 2‑D streckkoden. Den låter dig dela upp en stor datamängd över flera streckkodssymboler och sedan sätta ihop dem igen senare. De makrofält du anger—fil‑ID, segment‑ID, totalt antal segment osv.—gör det möjligt för en scanner att känna igen relationen mellan symbolerna.

Aspose.BarCode exponerar dessa fält via egenskapsgruppen `Parameters.Barcode.Pdf417`, så du bara behöver tilldela värden; biblioteket hanterar kodning och beräkning av kontrollsumman.

## Steg 1: Hur man genererar streckkodbild – skapa generatorn

Det första steget är att skapa en `BarcodeGenerator`-instans för **MacroPdf417**-symbologin och ange den text du vill koda. Texten kan innehålla Unicode-tecken, vilket biblioteket stöder direkt.

```csharp
using Aspose.BarCode.Generation;
using Aspose.BarCode;

// Create a generator for MacroPdf417 with Unicode text
using (BarcodeGenerator generator = new BarcodeGenerator(EncodeTypes.MacroPdf417, "Åspóse.Barcóde©"))
{
    // The generator is now ready for further configuration
```

> **Varför detta är viktigt:** Att instansiera generatorn med rätt `EncodeTypes` talar om för motorn att behandla data som en MacroPdf417-symbol. Unicode‑strängen visar att biblioteket kan hantera icke‑ASCII‑tecken utan extra steg.

## Steg 2: Hur man genererar streckkodbild – definiera grundläggande utseende

En läsbar streckkod kräver en lämplig modulstorlek och kolumnantal. Egenskapen `XDimension` styr bredden på en enskild modul (det minsta strecket eller utrymmet). Att justera `Columns` påverkar den övergripande formen och datakapaciteten.

```csharp
    // Define basic appearance
    generator.Parameters.Barcode.XDimension = 2.0;   // width of a single module in points
    generator.Parameters.Barcode.Pdf417.Columns = 5; // number of columns in the symbol
```

> **Proffstips:** En `XDimension` på 2 punkter fungerar bra för PNG‑bilder som visas på skärm. Öka värdet för högupplöst utskriftsoutput.

## Steg 3: Hur man skapar pdf417 streckkod – ange MacroPdf417‑specifika fält

MacroPdf417 kräver flera hjälpfält. Dessa fält är valfria i en vanlig PDF417 men obligatoriska för en makro‑aktiverad symbol när du avser att dela upp data över flera streckkoder.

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

> **Varför varje fält är viktigt:**  
> * `MacroPdf417FileID` identifierar unikt hela datamängden över alla segment.  
> * `MacroPdf417SegmentID` talar om för avkodaren vilken del av sekvensen denna symbol representerar.  
> * `MacroPdf417SegmentsCount` låter scannern veta när den har samlat in hela mängden.  
> * `MacroPdf417Checksum` lägger till fel‑detekteringskapacitet, särskilt användbart för stora filer.

Om du utelämnar något av dessa fält kommer den genererade streckkoden fortfarande att vara en giltig PDF417, men den kommer inte att kännas igen som en makrosymbol av kompatibla läsare.

## Steg 4: Hur man genererar streckkodbild – spara PNG‑filen

Slutligen, skriv streckkoden till en bildfil. Aspose.BarCode stödjer PNG, JPEG, BMP, GIF och TIFF. PNG är förlustfri och idealisk för vidare bearbetning.

```csharp
    // Save the barcode as PNG
    generator.Save("MacroPdf417.png", BarCodeImageFormat.Png);
}
```

Den resulterande filen, **MacroPdf417.png**, innehåller en tydlig, högkontrast MacroPdf417-symbol som är klar för utskrift eller inbäddning i PDF‑filer.

## Fullt, körbart exempel

Kopiera koden nedan till ett nytt konsolprojekt (`dotnet new console`) och kör det. Programmet skapar PNG‑filen i projektets utdata‑mapp.



## Vad bör du lära dig härnäst?

Följande handledningar täcker närbesläktade ämnen som bygger på teknikerna som demonstreras i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationsmetoder i dina egna projekt.

- [Hur man genererar en PDF417 streckkodbild med Aspose.BarCode i .NET](/barcode/english/net/compact-pdf417-encoding/how-to-create-barcode-image-with-aspose-barcode-pdf417/)
- [Hur man genererar streckkodbild med MacroPdf417 i C#](/barcode/english/net/compact-pdf417-encoding/how-to-generate-barcode-image-with-macropdf417-in-c/)
- [Hur man skapar micro pdf417 streckkod och genererar PNG i C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-and-generate-png-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}