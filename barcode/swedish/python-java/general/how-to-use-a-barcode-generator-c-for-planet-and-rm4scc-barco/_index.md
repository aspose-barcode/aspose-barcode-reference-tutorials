---
category: general
date: 2026-12-19
description: Lär dig hur du ställer in streckkodshöjd med en streckkodsgenerator i
  C# och genererar Planet‑streckkods­bilder. Komplett steg‑för‑steg‑guide med fullständig
  kod.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- barcode generator C#
- generate planet barcode
- how to set barcode height
- C# barcode library
- Aspose.BarCode C#
language: sv
lastmod: 2026-12-19
og_description: Barcode generator C# låter dig generera Planet‑streckkods­bilder och
  kontrollera stapelhöjden. Följ den här guiden för att ange exakta höjder och spara
  PNG‑filer.
og_image_alt: Sample output of barcode generator C# creating a Planet barcode with
  custom height
og_title: Streckkodsgenerator C# – skapa Planet- och RM4SCC-streckkoder
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: Learn how to set barcode height with a barcode generator C# and generate
    Planet barcode images. Complete step‑by‑step guide with full code.
  headline: How to use a barcode generator C# for Planet and RM4SCC barcodes
  type: TechArticle
- description: Learn how to set barcode height with a barcode generator C# and generate
    Planet barcode images. Complete step‑by‑step guide with full code.
  name: How to use a barcode generator C# for Planet and RM4SCC barcodes
  steps:
  - name: Expected output
    text: '| File name | Description | |-----------|-------------| | `PlanetAutoHeight.png`
      | Planet barcode with automatically calculated height. | | `RM4SCCAutoHeight.png`
      | RM4SCC barcode with automatic height. | | `PlanetHeight100.png` | Planet barcode
      forced to 100 px bar height. | | `RM4SCCHeight100.png`'
  - name: Changing DPI for high‑resolution printing
    text: 'If your final output is a print‑ready PDF, increase the image resolution
      before saving:'
  - name: Using other image formats
    text: The `BarCodeImageFormat` enum supports `Jpeg`, `Bmp`, `Gif`, and `Tiff`.
      Choose the format that matches your downstream workflow.
  - name: Handling invalid input
    text: The generator throws `ArgumentException` when the data string does not meet
      the symbology’s requirements. Wrap calls in `try / catch` to provide graceful
      error messages.
  type: HowTo
tags:
- barcode
- C#
- Aspose
title: Hur man använder en streckkodsgenerator i C# för Planet- och RM4SCC-streckkoder
url: /sv/python-java/general/how-to-use-a-barcode-generator-c-for-planet-and-rm4scc-barco/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Så här använder du en barcode generator C# för Planet‑ och RM4SCC‑streckkoder

Om du behöver en **barcode generator C#** som låter dig generera Planet‑streckkods‑bilder och kontrollera den exakta stapelhöjden, visar den här handledningen exakt hur du gör. Du får se både automatisk storlek och fast‑höjd‑tekniker, samt resonemanget bakom varje inställning.

En barcode generator C# är användbar för postapplikationer, lagersystem och alla scenarier där du måste bädda in maskinläsbara data i ett dokument. När du är klar med den här guiden kan du:

* Generera Planet‑ och RM4SCC‑streckkoder programmässigt.  
* Välja mellan automatisk höjdkalkyl och en anpassad höjd på 100 px.  
* Spara resultaten som PNG‑filer redo för utskrift eller webbanvändning.

Ingen extern dokumentation krävs – allt du behöver finns med i kodsnuttarna nedan.

## Förutsättningar

* .NET 6.0 eller senare (exemplet fungerar även med .NET Framework 4.7+).  
* Visual Studio 2022 eller någon annan C#‑IDE du föredrar.  
* **Aspose.BarCode for .NET**‑paketet från NuGet (det mest använda barcode generator C#‑biblioteket).  

```bash
dotnet add package Aspose.BarCode
```

> **Proffstips:** Använd den senaste stabila versionen av Aspose.BarCode för att dra nytta av buggfixar och nya streckkodssymboler.

## Steg 1: Skapa projektet och importera namnrymder

Skapa en ny konsolapplikation och lägg till de nödvändiga `using`‑direktiven. Detta steg etablerar miljön för **barcode generator C#**.

```csharp
using System;
using Aspose.BarCode.Generation;
using Aspose.BarCode;
using Aspose.BarCode.Image;

namespace BarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // Define a folder where PNG files will be saved.
            string outputFolder = @"C:\Barcodes";
            // Ensure the folder exists.
            System.IO.Directory.CreateDirectory(outputFolder);
```

Namnrymden `Aspose.BarCode.Generation` innehåller klassen `BarcodeGenerator`, kärnan i **barcode generator C#**‑API:et.

## Steg 2: Generera en Planet‑streckkod med automatisk höjd

När du inte anger en höjd beräknar biblioteket en optimal storlek baserat på X‑dimensionen. Detta är det snabbaste sättet att **generate planet barcode**‑bilder.

```csharp
            // Step 2‑a: Create a Planet barcode generator.
            BarcodeGenerator planetAuto = new BarcodeGenerator(EncodeTypes.Planet, "123456");
            // Set the narrow bar width (X‑dimension) to 4 px.
            planetAuto.Parameters.Barcode.XDimension.Pixels = 4;
            // Save as PNG; height is automatically determined.
            planetAuto.Save($"{outputFolder}\\PlanetAutoHeight.png", BarCodeImageFormat.Png);
```

**Varför det fungerar:** `BarHeight`‑egenskapen behåller sitt standardvärde (`-1`), vilket talar om för motorn att beräkna den höjd som bäst passar den valda symbolen och X‑dimensionen.

## Steg 3: Generera en RM4SCC‑streckkod med automatisk höjd

RM4SCC är den finska poststreckkoden. Samma automatiska‑höjd‑metod gäller.

```csharp
            // Step 3‑a: Create an RM4SCC barcode generator.
            BarcodeGenerator rm4sccAuto = new BarcodeGenerator(EncodeTypes.RM4SCC, "123456");
            rm4sccAuto.Parameters.Barcode.XDimension.Pixels = 4;
            rm4sccAuto.Save($"{outputFolder}\\RM4SCCAutoHeight.png", BarCodeImageFormat.Png);
```

Nu har du två PNG‑filer där biblioteket valt den bästa stapelhöjden för varje symbol.

## Steg 4: Så här anger du stapelhöjd – fast 100 px för Planet

Om du behöver en exakt visuell layout måste du svara på **how to set barcode height**. `BarHeight.Pixels`‑egenskapen låter dig låsa höjden.

```csharp
            // Step 4‑a: Planet barcode with a fixed height of 100 px.
            BarcodeGenerator planetFixed = new BarcodeGenerator(EncodeTypes.Planet, "123456");
            planetFixed.Parameters.Barcode.XDimension.Pixels = 4;
            planetFixed.Parameters.Barcode.BarHeight.Pixels = 100; // <-- fixed height
            planetFixed.Save($"{outputFolder}\\PlanetHeight100.png", BarCodeImageFormat.Png);
```

Genom att sätta `BarHeight.Pixels` åsidosätts den automatiska beräkningen, vilket garanterar att de renderade staplarna exakt är 100 px höga oavsett X‑dimension.

## Steg 5: Så här anger du stapelhöjd – fast 100 px för RM4SCC

Samma egenskap fungerar för RM4SCC. Detta visar att **how to set barcode height** är konsekvent över symboler.

```csharp
            // Step 5‑a: RM4SCC barcode with a fixed height of 100 px.
            BarcodeGenerator rm4sccFixed = new BarcodeGenerator(EncodeTypes.RM4SCC, "123456");
            rm4sccFixed.Parameters.Barcode.XDimension.Pixels = 4;
            rm4sccFixed.Parameters.Barcode.BarHeight.Pixels = 100; // <-- fixed height
            rm4sccFixed.Save($"{outputFolder}\\RM4SCCHeight100.png", BarCodeImageFormat.Png);
        }
    }
}
```

### Förväntad utdata

| Filnamn | Beskrivning |
|-----------|-------------|
| `PlanetAutoHeight.png` | Planet‑streckkod med automatiskt beräknad höjd. |
| `RM4SCCAutoHeight.png` | RM4SCC‑streckkod med automatisk höjd. |
| `PlanetHeight100.png` | Planet‑streckkod tvingad till 100 px stapelhöjd. |
| `RM4SCCHeight100.png` | RM4SCC‑streckkod tvingad till 100 px stapelhöjd. |

Öppna någon av PNG‑filerna i en bildvisare; du kommer att se att bilderna med fast höjd har högre staplar medan de automatiska versionerna behåller standardproportionerna.

## Steg 6: Vanliga variationer och kantfall

### Ändra DPI för högupplöst utskrift
Om ditt slutresultat är en utskriftsklar PDF, öka bildens upplösning innan du sparar:

```csharp
planetFixed.Parameters.ImageResolution = 300; // DPI
planetFixed.Save($"{outputFolder}\\PlanetHeight100_300dpi.png", BarCodeImageFormat.Png);
```

### Använda andra bildformat
`BarCodeImageFormat`‑enumet stöder `Jpeg`, `Bmp`, `Gif` och `Tiff`. Välj det format som passar ditt efterföljande arbetsflöde.

### Hantera ogiltig indata
Generatorn kastar `ArgumentException` när datasträngen inte uppfyller symbolens krav. Omslut anropen med `try / catch` för att ge vänliga felmeddelanden.

```csharp
try
{
    // generation code here
}
catch (ArgumentException ex)
{
    Console.WriteLine($"Invalid barcode data: {ex.Message}");
}
```

## Steg 7: Proffstips för en robust barcode generator C#‑implementation

* **Enhetlig X‑dimension:** Håll `XDimension.Pixels`‑värdet samma för alla streckkoder i ett dokument för att undvika visuell jitter.
* **Färg‑anpassning:** Använd `ForegroundColor` och `BackgroundColor` om du behöver icke‑svarta staplar.
* **Batch‑generering:** Loopa över en samling datasträngar för att skapa en batch av PNG‑filer – idealiskt för postetiketter.

```csharp
string[] values = { "123456", "654321", "112233" };
foreach (var val in values)
{
    var gen = new BarcodeGenerator(EncodeTypes.Planet, val);
    gen.Parameters.Barcode.XDimension.Pixels = 4;
    gen.Parameters.Barcode.BarHeight.Pixels = 100;
    gen.Save($"{outputFolder}\\Planet_{val}.png", BarCodeImageFormat.Png);
}
```

## Slutsats

Du har nu ett komplett **barcode generator C#**‑exempel som visar både hur du **generate planet barcode**‑bilder och **how to set barcode height** för exakt layoutkontroll. Genom att justera `BarHeight.Pixels` kan du växla mellan automatisk storlek och en fast 100 px‑höjd för vilken stödjande symbol som helst.

Nästa steg är att utforska andra funktioner i Aspose.BarCode, såsom:

* Lägga till mänskligt läsbar text under streckkoden.  
* Exportera direkt till PDF för utskrivbara fraktetiketter.  
* Använda `EncodeTypes`‑enumet för att generera QR‑koder, Code‑128, DataMatrix och mer.

Experimentera med olika X‑dimensioner, färger och utdataformat för att skräddarsy **barcode generator C#** efter ditt projekts exakta krav. Lycka till med kodningen!

## Vad bör du lära dig härnäst?

De följande handledningarna täcker nära besläktade ämnen som bygger vidare på teknikerna som demonstrerats i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationssätt i dina egna projekt.

- [Hur man ställer in bredd och genererar en Planet‑streckkod i C#](/barcode/english/python-java/general/how-to-set-width-and-generate-a-planet-barcode-in-c/)
- [Barcode generator‑exempel i C# – ställ in bredd och höjd](/barcode/english/python-java/general/barcode-generator-example-in-c-set-width-and-height/)
- [Hur man sparar streckkods‑bilder med Barcode Generator C# – steg‑för‑steg‑guide](/barcode/english/python-java/general/how-to-save-barcode-images-with-barcode-generator-c-step-by/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}