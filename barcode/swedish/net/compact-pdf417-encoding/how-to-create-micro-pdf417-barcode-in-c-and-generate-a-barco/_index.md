---
category: general
date: 2026-11-30
description: Lär dig hur du skapar en micro PDF417‑streckkod i C# och genererar en
  streckkodsbild i C# med ett komplett, körbart exempel.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create micro PDF417 barcode
- create barcode image C#
- Micro PDF417 C# example
- barcode generator C#
- barcode X‑dimension pixels
language: sv
lastmod: 2026-11-30
og_description: Skapa micro PDF417‑streckkod i C# och skapa streckkodsbild i C# med
  den här kompletta handledningen som inkluderar fullständig källkod och bästa praxis‑tips.
og_image_alt: Screenshot of a generated micro PDF417 barcode saved as a PNG file
og_title: Skapa mikro‑PDF417‑streckkod i C# – steg‑för‑steg‑guide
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
title: Hur man skapar en micro‑PDF417‑streckkod i C# och genererar en streckkodsbild
url: /sv/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-in-c-and-generate-a-barco/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hur man skapar mikro PDF417 streckkod i C# och genererar en streckkodsbild

Om du behöver **create micro PDF417 barcode** i en .NET‑applikation visar den här guiden exakt hur du gör det och hur du **create barcode image C#**‑filer som kan användas i rapporter, etiketter eller mobilappar. Du får se ett komplett, färdigt‑att‑köra exempel, förstå varför varje inställning är viktig, och lära dig hur du anpassar koden för olika krav.

Handledaren täcker:

* Installera barcode‑generatorbiblioteket  
* Konfigurera X‑dimension och kolumnantal för en Micro PDF417‑symbol  
* Spara resultatet som en PNG‑fil  
* Tips för att hantera Unicode‑tecken och skala bilden  

Ingen extern dokumentation behövs—kopiera bara koden, kör den, så har du en streckkodsbild på disken.

## Förutsättningar

Innan du börjar, se till att du har:

* .NET 6.0 eller senare (koden fungerar också med .NET Framework 4.7+)
* En referens till ett streckkodsgenereringsbibliotek som stödjer Micro PDF417, såsom **Aspose.BarCode for .NET** eller **GroupDocs.Barcode**. Exemplet använder Aspose‑namnutrymmet, men API‑anropen är liknande i andra bibliotek.
* En IDE eller editor du är bekväm med (Visual Studio, Rider eller VS Code)

## Steg 1: Installera streckkodsbiblioteket

Lägg till NuGet‑paketet i ditt projekt:

```bash
dotnet add package Aspose.BarCode
```

Paketet tillhandahåller klassen `BarcodeGenerator`, uppräkningen `EncodeTypes` och enumen `BarCodeImageFormat` som används senare.

## Steg 2: Initiera generatorn och välj Micro PDF417‑formatet

Att skapa en **Micro PDF417 barcode** börjar med `BarcodeGenerator`‑konstruktorn. Du skickar in enum‑värdet `EncodeTypes.MicroPdf417` och den text du vill koda.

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

*Varför detta är viktigt*: `EncodeTypes.MicroPdf417` talar om för biblioteket att producera den kompakta versionen av PDF417, vilket är idealiskt för små etiketter eller mobila skärmar. Datat strängen kan innehålla Unicode‑tecken; generatorn väljer automatiskt rätt kodningsläge.

## Steg 3: Ställ in X‑dimension (modulbredd) i pixlar

X‑dimensionen styr hur bred varje streckkodmodul visas. Ett värde på 2 pixlar ger en tydlig, läsbar bild samtidigt som den totala storleken hålls liten.

```csharp
        // Step 3: Define the module width (X‑dimension) in pixels
        generator.Parameters.Barcode.XDimension.Pixels = 2;
```

**Tips**: Om du behöver en större streckkod för utskrift på en affisch, öka detta värde till 4 eller 5 pixlar. Att minska det under 1 pixel kan göra streckkoden oläslig för de flesta skannrar.

## Steg 4: Välj antal kolumner

Micro PDF417 låter dig ange hur många kolumner symbolen ska ha. Fyra kolumner balanserar läsbarhet och kompaktitet för de flesta användningsfall.

```csharp
        // Step 4: Set the number of columns (4 is a common default)
        generator.Parameters.Barcode.Pdf417.Columns = 4;
```

**Edge case**: Vid kodning av mycket långa strängar kan biblioteket automatiskt öka kolumnantalet. Du kan åsidosätta detta beteende genom att också sätta `Rows` om du behöver en fast layout.

## Steg 5: Spara streckkoden som en PNG‑bild

Slutligen, skriv streckkoden till en fil. PNG bevarar de skarpa kanterna som behövs för pålitlig skanning.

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

Efter att ha kört programmet hittar du `MicroPdf417.png` på ditt skrivbord. När du öppnar filen visas en ren Micro PDF417‑symbol som kodar den ursprungliga Unicode‑texten.

## Fullt, körbart exempel

När alla bitar sätts ihop, här är den kompletta källfilen du kan kopiera in i ett nytt konsolprojekt:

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

### Förväntad output

När programmet körs skrivs en bekräftelse rad ut:

```
Barcode saved to C:\Users\<YourUser>\Desktop\MicroPdf417.png
```

Att öppna PNG‑filen visar en kompakt Micro PDF417‑streckkod som kodar strängen `Åspóse.Barcóde©`.

## Vanliga frågor och hur man hanterar dem

| Question | Answer |
|----------|--------|
| **Kan jag generera andra bildformat?** | Ja. Ersätt `BarCodeImageFormat.Png` med `Jpeg`, `Bmp` eller `Gif` beroende på dina efterföljande krav. |
| **Vad händer om streckkoden ser för liten ut på hög‑DPI‑skärmar?** | Öka `XDimension.Pixels` eller sätt `generator.Parameters.Barcode.YDimension.Pixels` för att kontrollera vertikal skalning. |
| **Behöver jag ställa in felkorrigering manuellt?** | Micro PDF417 använder inbyggd felkorrigering; biblioteket väljer automatiskt den optimala nivån baserat på din datalängd. |
| **Hur bäddar jag in PNG‑filen i en PDF‑rapport?** | Använd ett PDF‑bibliotek (t.ex. iText7) för att lägga till bildströmmen som returneras av `generator.GenerateBarCodeImage()` istället för att först spara till disk. |
| **Är Unicode‑texten säker för alla skannrar?** | De flesta moderna skannrar stödjer UTF‑8 i PDF417. Om du stöter på kompatibilitetsproblem, ersätt specialtecken med deras ASCII‑motsvarigheter innan kodning. |

## Pro‑tips: återanvänd generatorn för batch‑behandling

Om du behöver skapa många streckkoder (t.ex. för en produktkatalog), instansiera `BarcodeGenerator` en gång, ändra `generator.CodeText` för varje objekt och anropa `Save` upprepade gånger. Detta undviker overheaden av att återskapa objektet och snabbar upp batch‑jobb.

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

## Slutsats

Du vet nu hur du **create micro PDF417 barcode** i C# och **create barcode image C#**‑filer som är redo för utskrift, inbäddning eller digital distribution. Exemplet visar de väsentliga stegen—initiering av generatorn, konfiguration av X‑dimension och kolumner, samt sparande av en PNG‑bild—samt täcker vanliga variationer som olika bildformat, skalning och batch‑behandling.

### Vad du kan utforska härnäst

* **Skanna streckkoden** med ett mobilt SDK (t.ex. ZXing.Net) för att verifiera läsbarhet.  
* **Generera andra 2‑D‑symboler** som QR‑kod eller Data Matrix med samma `BarcodeGenerator`‑klass.  
* **Anpassa färger** genom att sätta `generator.Parameters.Barcode.ForeColor` och `BackColor`.  
* **Integrera med ASP.NET Core** för att leverera streckkods­bilder på begäran via en API‑endpoint.

Känn dig fri att experimentera med inställningarna, ersätta exempeltexten och integrera koden i dina egna projekt. Lycka till med kodandet!

## Vad bör du lära dig härnäst?

Följande handledningar täcker närbesläktade ämnen som bygger på teknikerna som demonstrerats i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationsmetoder i dina egna projekt.

- [Hur man skapar mikro PDF417 streckkod och konverterar den till PNG i C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-and-convert-it-to-png-in/)
- [Skapa streckkod PNG i C# – fullständig guide till GS1 Micro PDF417](/barcode/english/net/gs1-barcode-encoding/create-barcode-png-in-c-full-guide-to-gs1-micro-pdf417/)
- [Hur man skapar mikro PDF417 streckkod i C# – steg‑för‑steg‑guide](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-in-c-step-by-step-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}