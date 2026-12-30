---
category: barcode
date: 2026-12-30
description: Skapa PDF417‑streckkod i C# med Aspose.BarCode, konfigurera anpassade
  kolumner, ange modulstorlek och exportera resultatet som en PNG‑bild.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create PDF417 barcode
- custom columns
- export PNG
- Aspose.BarCode
- C# barcode generation
language: sv
lastmod: 2026-12-30
og_description: Skapa PDF417-streckkod i C# med anpassade kolumner, justera modulstorlek
  och exportera den som en PNG-bild med Aspose.BarCode.
og_image_alt: Generated PDF417 barcode saved as a PNG file
og_title: Skapa PDF417-streckkod – anpassade kolumner och PNG‑export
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
title: Skapa PDF417-streckkod med anpassade kolumner och exportera som PNG
url: /sv/net/compact-pdf417-encoding/create-pdf417-barcode-with-custom-columns-and-export-as-png/
---

# Skapa PDF417 streckkod med anpassade kolumner och exportera som PNG

Om du behöver **skapa PDF417 streckkod** i ett .NET‑projekt visar den här guiden exakt hur du gör det. Du lär dig hur du konfigurerar anpassade kolumner, ställer in modulstorleken och exporterar streckkoden som en PNG‑bild – allt i några få rader C#.

Att generera en PDF417 streckkod är vanligt när du vill koda stora mängder data för skanning på mobila enheter eller dedikerade skannrar. Denna handledning täcker allt från att initiera generatorn till att finjustera layouten och slutligen spara bilden, så att du kan kopiera koden rakt in i din egen applikation.

## Vad du behöver

- .NET 6.0 eller senare (koden fungerar även med .NET Core och .NET Framework)  
- **Aspose.BarCode for .NET** – ett gratis NuGet‑paket som stödjer PDF417‑generering  
- En utvecklingsmiljö såsom Visual Studio eller VS Code  

## Steg 1: Instansiera PDF417‑generatorn

Det första steget är att skapa en `BarcodeGenerator` för PDF417‑symbologi och ange den text du vill koda.

```csharp
using Aspose.BarCode.Generation;

// Step 1: Create a PDF417 barcode generator with the desired text
var generator = new BarcodeGenerator(EncodeTypes.Pdf417, "Åspóse.Barcóde©");
```

**Varför detta är viktigt:** `EncodeTypes.Pdf417` talar om för biblioteket vilken symbologi som ska användas. Strängen kan innehålla vilka Unicode‑tecken som helst; här demonstreras hantering av accentuerade tecken för att bevisa att generatorn stödjer full UTF‑8.

## Steg 2: Ställ in modulens (X‑dimension) storlek

`XDimension` definierar bredden på en enskild streckkodmodul i millimeter. Att justera den ändrar den totala bildstorleken utan att påverka datadensiteten.

```csharp
// Step 2: Define the width of each module (0.5 mm is a common choice)
generator.Parameters.Barcode.XDimension = 0.5f;
```

**Varför du sätter X‑dimension:** Ett mindre värde ger en högupplöst bild, vilket är användbart för högdensitetstryck. Ett större värde minskar filstorleken och påskyndar rendering.

## Steg 3: Konfigurera anpassade kolumner och rader

PDF417 låter dig styra antalet datakolumner och rader. Detta påverkar direkt streckkodens form och bildförhållande.

```csharp
// Step 3: Configure a custom layout – set the number of columns and rows
generator.Parameters.Barcode.Pdf417.Columns = 4; // four data columns
generator.Parameters.Barcode.Pdf417.Rows    = 9; // nine rows
```

**Varför du konfigurerar kolumner och rader:**  
- **Läsbarhet:** Färre kolumner ger en högre streckkod, vilket kan vara lättare för vissa skannrar.  
- **Platsbegränsningar:** Fler kolumner skapar en bredare men kortare streckkod, vilket passar bättre på breda etiketter.

Du kan experimentera med värden från 1 till 30 kolumner och 3 till 90 rader. Biblioteket validerar kombinationen och kastar ett undantag om layouten inte kan rymma datan.

## Steg 4: (Valfritt) Justera felkorrigeringsnivå

PDF417 stödjer felkorrigeringsnivåer från 0 till 8. En högre nivå ökar robustheten på bekostnad av streckkodens storlek.

```csharp
// Optional: increase error‑correction level for noisy environments
generator.Parameters.Barcode.Pdf417.ErrorLevel = 2;
```

## Steg 5: Exportera streckkoden som en PNG‑bild

När layouten är klar renderas streckkoden till en PNG‑fil. PNG bevarar förlustfri kvalitet, vilket gör den idealisk för vidare bearbetning eller utskrift.

```csharp
// Step 5: Save the generated barcode as a PNG image
string outputPath = @"C:\Barcodes\CustomLayout.png";
generator.Save(outputPath, BarCodeImageFormat.Png);
Console.WriteLine($"PDF417 barcode saved successfully to {outputPath}");
```

**Varför exportera som PNG:** PNG stödjer transparens och introducerar inga komprimeringsartefakter, vilket säkerställer att streckkoden förblir skarp för högupplösta skannrar.

### Förväntat resultat

När programmet körs skapas `CustomLayout.png` på den angivna platsen. Att öppna filen visar en ren PDF417‑streckkod med fyra kolumner och nio rader, redo för skanning.

![Create PDF417 barcode example](https://example.com/images/pdf417-sample.png "Create PDF417 barcode example")

*Bilden ovan (alt‑text: *Create PDF417 barcode example*) demonstrerar den slutliga PNG‑utmatningen.*

## Fullständig källfil

Nedan finns en komplett, självständig konsolapplikation som du kan kopiera‑klistra in i ett nytt projekt. Den innehåller felhantering och kommentarer som förklarar varje konfigurationssteg.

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

**Viktiga punkter i hela exemplet**

- `try/catch`‑blocket rapporterar konfigurationsfel (t.ex. ett ogiltigt kolumnantal).  
- Alla fyra primära nyckelord visas naturligt: *create PDF417 barcode*, *custom columns*, *export PNG*, och *C# barcode generation*.  
- Koden är klar att köras efter att ha lagt till `Aspose.BarCode`‑NuGet‑paketet (`dotnet add package Aspose.BarCode`).

## Vanliga variationer och kantfall

| Situation                              | Rekommenderad justering |
|----------------------------------------|--------------------------|
| **Stort datapaket** ( > 1 KB )         | Utelämna explicit `Columns`/`Rows` och låt Aspose beräkna optimal layout automatiskt. |
| **Transparent bakgrund behövs**        | `generator.Parameters.Barcode.BackgroundColor = System.Drawing.Color.Transparent;` |

## Vad bör du lära dig härnäst?

De följande handledningarna täcker närbesläktade ämnen som bygger vidare på teknikerna som demonstreras i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationssätt i dina egna projekt.

- [Create a PDF417 barcode with custom layout in C# using Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-with-custom-layout-in-c/)
- [How to create PDF417 barcode and export PNG in C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-and-export-png-in-c/)
- [Create PDF417 barcode in C# using Aspose.BarCode – step‑by‑step guide](/barcode/english/net/compact-pdf417-encoding/create-pdf417-barcode-in-c-using-aspose-barcode-step-by-step/)