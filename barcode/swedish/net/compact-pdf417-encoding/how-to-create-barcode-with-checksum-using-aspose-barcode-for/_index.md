---
category: general
date: 2026-12-30
description: Lär dig hur du skapar streckkod med kontrollsumma i C# genom att generera
  en Macro PDF417‑streckkod som inkluderar metadata på filnivå och en CCITT‑16‑kontrollsumma.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create barcode with checksum
- macro PDF417 barcode
- Aspose.BarCode C#
- barcode metadata in C#
- barcode checksum example
language: sv
lastmod: 2026-12-30
og_description: Skapa streckkod med kontrollsumma i C# med Aspose.BarCode. Denna handledning
  visar hur du konfigurerar en Macro PDF417‑streckkod, sätter metadata och lägger
  till en CCITT‑16‑kontrollsumma.
og_image_alt: Macro PDF417 barcode generated in C# that includes a CCITT‑16 checksum
og_title: Skapa streckkod med kontrollsumma i C# – steg‑för‑steg guide
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Learn how to create barcode with checksum in C# by generating a Macro
    PDF417 barcode that includes file‑level metadata and a CCITT‑16 checksum.
  headline: How to create barcode with checksum using Aspose.BarCode for C#
  type: TechArticle
tags:
- barcode
- C#
- Aspose
title: Hur man skapar streckkod med kontrollsumma med Aspose.BarCode för C#
url: /sv/net/compact-pdf417-encoding/how-to-create-barcode-with-checksum-using-aspose-barcode-for/
---

# Så skapar du streckkod med kontrollsumma med Aspose.BarCode för C#

Om du behöver **skapa streckkod med kontrollsumma** i en .NET‑applikation, guidar den här handledningen dig genom hela processen. Du kommer att generera en Macro PDF417‑streckkod, lägga till metadata på filnivå och bädda in en CCITT‑16‑kontrollsumma — allt med Aspose.BarCode för C#.

Att generera en streckkod som innehåller en kontrollsumma garanterar dataintegritet när koden skannas av efterföljande system. Denna tutorial täcker allt från projektuppsättning till den slutgiltiga PNG‑bilden, så att du kan kopiera koden direkt in i ditt eget projekt.

## Vad du kommer att lära dig

* Hur du installerar och refererar Aspose.BarCode‑biblioteket.  
* Hur du konfigurerar en **Macro PDF417‑streckkod** med anpassad text.  
* Hur du ställer in streckkodens utseende, såsom modulbredd och kolumnantal.  
* Hur du lägger till metadata på filnivå (fil‑ID, segment‑ID, filnamn osv.).  
* Hur du bäddar in en **streckkodskontrollsumma** med CCITT‑16‑algoritmen.  
* Hur du sparar streckkoden som en PNG‑bild.

## Förutsättningar

* .NET 6.0 eller senare (koden fungerar även med .NET Framework 4.6+).  
* Visual Studio 2022 (eller någon IDE som stödjer C#).  
* En aktiv NuGet‑licens för **Aspose.BarCode** eller en gratis utvärderingsnyckel.  
* Grundläggande kunskap om C#‑syntax.

## Steg 1: Installera Aspose.BarCode via NuGet

Öppna Package Manager Console och kör:

```powershell
Install-Package Aspose.BarCode
```

Paketet lägger till namnutrymmet `Aspose.BarCode.Generation`, som innehåller klassen `BarcodeGenerator` som används genom hela tutorialen.

## Steg 2: Skapa en streckkodsgenerator för Macro PDF417

Det första kodblocket skapar en `BarcodeGenerator`‑instans som producerar en **Macro PDF417‑streckkod**. Enum‑värdet `EncodeTypes.MacroPdf417` talar om för biblioteket vilken symbolik som ska användas, och det andra argumentet anger den mänskligt läsbara texten.

```csharp
using Aspose.BarCode.Generation;
using System;

class Program
{
    static void Main()
    {
        // Step 2: Create a barcode generator for Macro PDF417 with the desired text
        using (BarcodeGenerator barcodeGenerator =
               new BarcodeGenerator(EncodeTypes.MacroPdf417, "Åspóse.Barcóde©"))
        {
            // Subsequent steps are performed inside this using block
```

**Varför detta är viktigt:** Att initiera generatorn inom ett `using`‑statement garanterar att resurser som inte hanteras av .NET (t.ex. bildbuffertar) frigörs automatiskt.

## Steg 3: Ställ in grundläggande streckkodsupplägg

Att justera modulbredden (`XDimension`) och antalet kolumner bestämmer den övergripande storleken och tätheten på streckkoden. Dessa inställningar är väsentliga när streckkoden måste passa en specifik etikettstorlek.

```csharp
            // Step 3: Set the basic barcode appearance
            barcodeGenerator.Parameters.Barcode.XDimension.Pixels = 2;   // module width
            barcodeGenerator.Parameters.Barcode.Pdf417.Columns = 5;    // number of columns
```

**Varför detta är viktigt:** En mindre `XDimension` ger en mer kompakt streckkod, medan fler kolumner ökar det horisontella utrymmet som krävs. Välj värden som matchar din utskriftsutrustning.

## Steg 4: Definiera Macro PDF417‑metadata på filnivå

Macro PDF417 låter dig dela upp en stor datamängd över flera streckkodssymboler. Metadata‑fälten (FileId, SegmentId osv.) gör det möjligt för en scanner att återskapa den ursprungliga filen.

```csharp
            // Step 4: Define Macro PDF417 file‑level metadata
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417FileId = 12345678;
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417SegmentId = 12;
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417SegmentsCount = 20;
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417FileName = "file01";
```

**Varför detta är viktigt:** Utan korrekt metadata kan en scanner inte avgöra i vilken ordning de segmenterade symbolerna ska sättas ihop, vilket leder till dataförlust.

## Steg 5: Lägg till en kontrollsumma och ytterligare macro‑information

En kontrollsumma validerar integriteten hos den kodade datan. För Macro PDF417 är standardalgoritmen CCITT‑16, som du kan ange explicit via egenskapen `MacroPdf417Checksum`.

```csharp
            // Step 5: Add additional macro information (checksum, size, timestamp, etc.)
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417Checksum = 1234; // CCITT‑16 example
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417FileSize = 400_000; // bytes
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417TimeStamp = new DateTime(2019, 11, 1);
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417Addressee = "street";
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417Sender = "aspose";
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417Terminator = Pdf417MacroTerminator.Set;
```

**Varför detta är viktigt:** Kontrollsumman (`MacroPdf417Checksum`) gör att scannern kan upptäcka överföringsfel. De övriga fälten (filstorlek, tidsstämpel, avsändare osv.) är valfria men ofta nödvändiga i logistik‑ eller dokumenthanteringssystem.

## Steg 6: Spara streckkoden som en PNG‑bild

Till sist exporterar du den genererade streckkoden till en PNG‑fil. Du kan byta format till JPEG, BMP eller TIFF genom att ersätta `BarCodeImageFormat.Png`.

```csharp
            // Step 6: Save the generated barcode as a PNG image
            barcodeGenerator.Save("ExtPDF417Meta.png", BarCodeImageFormat.Png);
        } // End of using block – resources are released here
    }
}
```

### Förväntad output


## Vad du bör lära dig härnäst?


Följande handledningar täcker närbesläktade ämnen som bygger vidare på teknikerna som demonstreras i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationsmetoder i dina egna projekt.

- [How to create macro PDF417 barcode in C# using Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-create-macro-pdf417-barcode-in-c-using-aspose-barcode/)
- [How to create PDF417 barcode image in C# with Macro PDF417 options](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-image-in-c-with-macro-pdf417-op/)
- [How to Create PDF417 Barcode with Aspose – Complete Step‑by‑Step Guide](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-with-aspose-complete-step-by-st/)