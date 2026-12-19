---
category: general
date: 2026-12-19
description: Lär dig hur du skapar streckkodsbilder i C# — generera en streckkod,
  ange kolumner, ange rader och spara PNG‑filer med Aspose.BarCode.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create barcode image
- how to generate barcode
- how to set columns
- how to set rows
- barcode generator c#
language: sv
lastmod: 2026-12-19
og_description: Skapa streckkodbild i C# snabbt. Denna handledning visar hur du genererar
  en streckkod, ställer in kolumner, ställer in rader och sparar PNG‑filer med Aspose.BarCode.
og_image_alt: C# code generating a barcode image with custom column and row settings
og_title: Skapa streckkodbild i C# – steg‑för‑steg guide
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: Learn how to create barcode image in C#—generate a barcode, set columns,
    set rows, and save PNG files using Aspose.BarCode.
  headline: How to create barcode image in C# with Aspose.BarCode
  type: TechArticle
tags:
- barcode
- C#
- Aspose.BarCode
title: Hur man skapar streckkodsbild i C# med Aspose.BarCode
url: /sv/python-java/general/how-to-create-barcode-image-in-c-with-aspose-barcode/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hur man skapar streckkodbild i C# med Aspose.BarCode

Om du behöver **skapa streckkodbild** i en .NET‑applikation visar den här guiden en komplett, färdig‑att‑köra lösning. Du kommer att se hur du **genererar en streckkod**, justerar antalet kolumner, ändrar antalet rader och sparar resultaten som PNG‑filer—allt med Aspose.BarCode‑biblioteket för C#.

Att generera streckkoder är ett vanligt krav för lagersystem, biljettplattformar och kassaterminaler. I slutet av den här handledningen kommer du att ha två PNG‑filer (`DatabarCols4.png` och `DatabarRows3.png`) som visar hur man styr layouten för en DataBar Expanded Stacked‑streckkod.

## Förutsättningar

* .NET 6.0 SDK eller senare (koden fungerar också med .NET Framework 4.6+)
* Visual Studio 2022 eller någon C#‑kompatibel IDE
* En NuGet‑referens till **Aspose.BarCode** (den kostnadsfria provversionen fungerar för utveckling)

Du kan lägga till paketet från kommandoraden:

```bash
dotnet add package Aspose.BarCode
```

> **Proffstips:** Om du planerar att generera många streckkoder i en batch, återanvänd en enda `BarcodeGenerator`‑instans och ändra bara de parametrar som skiljer sig. Detta minskar minnesallokeringar.

## Steg 1: Ställ in utdatamappen

Först, bestäm var PNG‑filerna ska skrivas. Koden nedan skapar katalogen om den inte finns.

```csharp
using System;
using System.IO;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

string outputDir = Path.Combine(Environment.CurrentDirectory, "Barcodes");

// Ensure the folder exists
Directory.CreateDirectory(outputDir);
Console.WriteLine($"Output directory: {outputDir}");
```

## Steg 2: Skapa en streckkodsgenerator och generera basstreckkoden

Steget **hur man genererar streckkod** använder `EncodeTypes.DatabarExpandedStacked`. Denna typ stödjer kolumn‑ och radkonfiguration, som vi kommer att ändra senare.

```csharp
// Step 2: Create a DataBar Expanded Stacked barcode generator
var barcodeGenerator = new BarcodeGenerator(
    EncodeTypes.DatabarExpandedStacked,
    "Databar Expanded Stacked long");

// The generator now holds a barcode object ready for customization
Console.WriteLine("Barcode generator instantiated.");
```

## Steg 3: Hur man ställer in kolumner – konfigurera 4 kolumner

En DataBar‑streckkod kan delas upp i flera kolumner. Standard är 1 kolumn, men du kan ändra den med egenskapen `Columns`.

```csharp
// Step 3: Set the number of columns (default rows remain unchanged)
barcodeGenerator.Parameters.Barcode.DataBar.Columns = 4;

// Save the image that reflects the column change
string colsPath = Path.Combine(outputDir, "DatabarCols4.png");
barcodeGenerator.Save(colsPath, BarCodeImageFormat.Png);
Console.WriteLine($"Barcode with 4 columns saved to {colsPath}");
```

**Varför kolumner är viktiga:** Fler kolumner sprider data horisontellt, vilket kan vara användbart när streckkoden måste passa en bred etikett eller när skanningsenheter förväntar sig en specifik layout.

## Steg 4: Hur man ställer in rader – konfigurera 3 rader

Efter att ha sparat den kolumnjusterade bilden kan du ändra antalet rader. Steget **hur man ställer in rader** demonstrerar detta.

```csharp
// Step 4: Change the barcode to use a specific number of rows
barcodeGenerator.Parameters.Barcode.DataBar.Rows = 3;

// Save the image that reflects the row change
string rowsPath = Path.Combine(outputDir, "DatabarRows3.png");
barcodeGenerator.Save(rowsPath, BarCodeImageFormat.Png);
Console.WriteLine($"Barcode with 3 rows saved to {rowsPath}");
```

**Varför rader är viktiga:** Att lägga till rader staplar streckkoden vertikalt, vilket kan minska bildens totala bredd och förbättra läsbarheten på smala ytor.

## Steg 5: Fullständig källkod för snabb kopiering

Nedan är det kompletta, fristående programmet. Kopiera det till ett nytt konsolprojekt (`dotnet new console`) och kör det. De två PNG‑filerna kommer att visas i mappen `Barcodes`.

```csharp
using System;
using System.IO;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

namespace BarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // -----------------------------------------------------------------
            // 1️⃣ Set up output directory
            // -----------------------------------------------------------------
            string outputDir = Path.Combine(Environment.CurrentDirectory, "Barcodes");
            Directory.CreateDirectory(outputDir);
            Console.WriteLine($"Output directory: {outputDir}");

            // -----------------------------------------------------------------
            // 2️⃣ Create the generator (how to generate barcode)
            // -----------------------------------------------------------------
            var barcodeGenerator = new BarcodeGenerator(
                EncodeTypes.DatabarExpandedStacked,
                "Databar Expanded Stacked long");

            // -----------------------------------------------------------------
            // 3️⃣ Set columns (how to set columns)
            // -----------------------------------------------------------------
            barcodeGenerator.Parameters.Barcode.DataBar.Columns = 4;
            string colsPath = Path.Combine(outputDir, "DatabarCols4.png");
            barcodeGenerator.Save(colsPath, BarCodeImageFormat.Png);
            Console.WriteLine($"Saved barcode with 4 columns → {colsPath}");

            // -----------------------------------------------------------------
            // 4️⃣ Set rows (how to set rows)
            // -----------------------------------------------------------------
            barcodeGenerator.Parameters.Barcode.DataBar.Rows = 3;
            string rowsPath = Path.Combine(outputDir, "DatabarRows3.png");
            barcodeGenerator.Save(rowsPath, BarCodeImageFormat.Png);
            Console.WriteLine($"Saved barcode with 3 rows → {rowsPath}");

            // -----------------------------------------------------------------
            // 5️⃣ Finish
            // -----------------------------------------------------------------
            Console.WriteLine("Barcode image creation complete.");
        }
    }
}
```

### Förväntad output

När programmet körs skrivs konsolmeddelanden liknande följande:

```
Output directory: C:\Projects\BarcodeDemo\Barcodes
Barcode generator instantiated.
Saved barcode with 4 columns → C:\Projects\BarcodeDemo\Barcodes\DatabarCols4.png
Saved barcode with 3 rows → C:\Projects\BarcodeDemo\Barcodes\DatabarRows3.png
Barcode image creation complete.
```

Öppna de två PNG‑filerna för att se den visuella skillnaden:

* **DatabarCols4.png** – en enda rad uppdelad i fyra horisontella kolumner.  
* **DatabarRows3.png** – samma data staplad i tre vertikala rader.

Båda bilderna är giltiga **streckkodsbilder** som kan skannas av vilken standard DataBar‑läsare som helst.

## Vanliga frågor & kantfall

| Fråga | Svar |
|----------|--------|
| *Kan jag använda en annan streckkodstyp?* | Ja. Ersätt `EncodeTypes.DatabarExpandedStacked` med någon stödjande typ (t.ex. `EncodeTypes.Code128`). Kolumn-/radinställningar gäller endast för DataBar‑familjer. |
| *Vad händer om jag behöver ett annat bildformat?* | Ändra `BarCodeImageFormat.Png` till `Jpeg`, `Bmp` eller `Gif`. `Save`‑metoden hanterar konverteringen automatiskt. |
| *Behöver jag disponera generatorn?* | `BarcodeGenerator` implementerar `IDisposable`. I en långlivad tjänst, omslut den i ett `using`‑block eller anropa `Dispose()` när du är klar. |
| *Hur ställer jag in bildstorleken?* | Använd `barcodeGenerator.Parameters.Image.Width` och `Height` innan du anropar `Save`. |
| *Är den kostnadsfria provversionen tillräcklig för produktion?* | Provversionen inaktiverar vattenstämpeln och är okej för utveckling. Köp en licens för produktionsanvändning. |

## Slutsats

Du vet nu hur du **skapar streckkodsbilder** i C# med Aspose.BarCode, hur du **genererar en streckkod**, hur du **ställer in kolumner** och hur du **ställer in rader**. Det kompletta exemplet demonstrerar hela arbetsflödet från projektuppsättning till sparade PNG‑filer.

Nästa steg kan du utforska:

* Lägga till anpassade **streckkodsfärger** (`Parameters.Barcode.ForeColor` / `BackColor`)
* Bädda in streckkoden i en PDF med Aspose.PDF
* Generera flera streckkoder i en loop för massetikettering av lager

Lycka till med kodandet, och känn dig fri att experimentera med andra streckkodssymboler och bildinställningar!

## Vad bör du lära dig härnäst?

Följande handledningar täcker närbesläktade ämnen som bygger på teknikerna som demonstrerats i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationsmetoder i dina egna projekt.

- [Hur man ställer in streckkodskolumner och rader med C# BarcodeGenerator](/barcode/english/python-java/general/how-to-set-barcode-columns-and-rows-with-c-barcodegenerator/)
- [Hur man genererar streckkod med anpassad storlek och sparar bild i C#](/barcode/english/python-java/general/how-to-generate-barcode-set-custom-size-and-save-image-in-c/)
- [Hur man skapar streckkodbild med Aspose.Barcode i C#](/barcode/english/python-java/general/how-to-create-barcode-image-with-aspose-barcode-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}