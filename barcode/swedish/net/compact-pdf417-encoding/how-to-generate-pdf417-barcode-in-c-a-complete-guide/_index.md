---
category: general
date: 2026-11-30
description: Lär dig hur du genererar PDF417‑streckkod i C# och minskar streckkodens
  storlek. Denna steg‑för‑steg‑handledning visar hur du ställer in streckkodens storlek
  och sparar bilden.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- generate pdf417 barcode
- how to generate barcode image
- how to reduce barcode size
- how to set barcode size
language: sv
lastmod: 2026-11-30
og_description: Generera PDF417‑streckkod i C# snabbt. Följ den här guiden för att
  lära dig hur du skapar streckkodsbild, minskar streckkodens storlek och ställer
  in streckkodens dimensioner för optimala resultat.
og_image_alt: generate pdf417 barcode example showing a compact PNG image
og_title: Generera PDF417‑streckkod i C# – fullständig steg‑för‑steg‑guide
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
title: Hur man genererar PDF417-streckkod i C# – en komplett guide
url: /sv/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-a-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hur man genererar PDF417-streckkod i C# – en komplett guide

Om du behöver **generera PDF417-streckkod** för en mobil biljett, ID‑kort eller lageretikett, visar den här handledningen exakt hur du gör det. Du kommer att se hur du genererar en streckkodsbild, minskar dess storlek och anger de exakta streckkodsdimensionerna med bara några rader C#‑kod.

I avsnitten som följer kommer du att lära dig hur du konfigurerar streckkodsgeneratorn, justerar moduldimensioner, väljer kolumnantal, aktiverar kompakt läge och slutligen sparar resultatet som en PNG‑fil. Inga externa verktyg krävs – bara Aspose.BarCode for .NET‑biblioteket (eller någon kompatibel API) och en .NET‑utvecklingsmiljö.

---

## Vad du behöver

* .NET 6.0 eller senare (koden fungerar med .NET Core och .NET Framework)
* En referens till NuGet‑paketet **Aspose.BarCode for .NET** (`Aspose.BarCode`)
* Grundläggande kunskap om C#‑syntax och Visual Studio (eller din föredragna IDE)

Dessa förutsättningar säkerställer att koden kompileras utan ytterligare konfiguration.

---

## Generera PDF417-streckkod med C# (primärt steg)

Det första steget är att skapa en instans av `BarcodeGenerator` och ange typen `EncodeTypes.Pdf417`. Detta talar om för biblioteket vilken symbolik som ska användas.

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

*Varför detta är viktigt*: Att instansiera generatorn med `EncodeTypes.Pdf417` väljer automatiskt de korrekta kodningsreglerna för PDF417, vilket är en staplad linjär streckkod som kan lagra stora mängder data.

---

## Hur man anger streckkodsstorlek – justering av moduldimensioner

En streckkods visuella storlek styrs av **modul (X)-dimensionen**, som definierar bredden på det minsta elementet. Du kan kontrollera den i pixlar:

```csharp
// Step 2: Define the module (X) dimension in pixels
barcodeGenerator.Parameters.Barcode.XDimension.Pixels = 2;
```

Att sätta `XDimension.Pixels` till **2** ger en kompakt men läsbar streckkod. Större värden ökar den totala bredden, medan mindre värden gör streckkoden tätare. Justera detta värde för att matcha skrivardpi eller skärmupplösning.

---

## Hur man genererar streckkodsbild – välja kolumner och format

PDF417 låter dig ange antalet kolumner, vilket påverkar balansen mellan streckkodens höjd och bredd. Färre kolumner ger en högre streckkod; fler kolumner gör den bredare.

```csharp
// Step 3: Set the number of columns for the PDF417 code
barcodeGenerator.Parameters.Barcode.Pdf417.Columns = 3;
```

Efter att ha konfigurerat kolumnerna kan du generera bilden i vilket stödformat som helst (PNG, JPEG, BMP osv.). PNG är förlustfri och fungerar bra för de flesta UI‑scenarier.

---

## Hur man minskar streckkodsstorlek – aktivera kompakt läge

När du behöver ett mindre fotavtryck, aktivera **kompakt läge** genom att trunkera streckkoden. Detta tar bort onödig marginal och minskar den slutliga bildstorleken utan att kompromissa med dataintegriteten.

```csharp
// Step 4: Enable compact mode by truncating the barcode (reduces size)
barcodeGenerator.Parameters.Barcode.Pdf417.Truncate = true;
```

*Tips*: Kompakt läge är särskilt användbart för mobila applikationer där skärmutrymmet är begränsat.

---

## Spara den genererade streckkoden – sista steget

Till sist, skriv streckkoden till en fil. `Save`‑metoden accepterar en filsökväg och en bildformat‑enum.

```csharp
// Step 5: Save the generated barcode as a PNG image
string outputPath = @"C:\Barcodes\CompactPdf417.png";
barcodeGenerator.Save(outputPath, BarCodeImageFormat.Png);
```

När du kör programmet kommer `CompactPdf417.png` att innehålla en skarp PDF417-streckkod som följer de storleksinställningar du definierade.

---

## Fullt, körbart exempel

När alla delar sätts ihop får du ett fristående program som du kan kopiera, klistra in och köra:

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

**Förväntad output**: Konsolen skriver ut filsökvägen, och PNG‑bilden visar en kompakt PDF417-streckkod som kodar strängen `"Åspóse.Barcóde©"`.

---

## Vanliga frågor och hantering av kantfall

| Fråga | Svar |
|----------|--------|
| *Vad händer om data innehåller fler tecken än en enskild PDF417‑symbol kan rymma?* | PDF417 delar automatiskt upp data i flera rader. Du kan öka `Columns` eller låta biblioteket hantera radöversvämning. |
| *Kan jag ändra felkorrigeringsnivån?* | Ja. Använd `barcodeGenerator.Parameters.Barcode.Pdf417.ErrorLevel = Pdf417ErrorLevel.Level3;` (Level0–Level8). Högre nivåer ökar redundansen men också storleken. |
| *Hur genererar jag en streckkod med transparent bakgrund?* | Sätt `barcodeGenerator.Parameters.Barcode.BackgroundColor = System.Drawing.Color.Transparent;` innan du anropar `Save`. |
| *Stöds Unicode?* | Absolut. Exemplet använder tecken som `Å` och `©`. Biblioteket kodar dem med UTF‑8 internt. |
| *Vad händer om jag behöver en JPEG istället för PNG?* | Byt `BarCodeImageFormat.Png` mot `BarCodeImageFormat.Jpeg`. Justera kvalitet via `barcodeGenerator.Parameters.Image.JpegQuality`. |

---

## Bästa praxis och prestandatips

* **Återanvänd generatorn** om du behöver skapa många streckkoder i en loop – ändra bara `CodeText`‑egenskapen istället för att återskapa objektet.
* **Cacha XDimension‑värden** när du genererar streckkoder för samma skrivardpi för att undvika omräkning av storlek.
* **Validera indata** innan kodning; PDF417 kastar ett undantag för null‑ eller tomma strängar.
* **Disposera objekt** när du är klar (t.ex. omslut generatorn i ett `using`‑block) för att snabbt frigöra inhemska resurser.

---

## Nästa steg

Nu när du vet **hur man genererar streckkodsbild**, **hur man minskar streckkodsstorlek**, och **hur man anger streckkodsstorlek**, kan du utforska relaterade ämnen:

* **Bädda in streckkoden i en PDF** – använd Aspose.PDF för att placera PNG‑filen direkt på en dokumentsida.
* **Skanna PDF417‑streckkoder** – integrera Aspose.BarCode’s `BarcodeReader` för att avkoda bilden du just skapade.
* **Dynamisk streckkodsgenerering i ASP.NET Core** – returnera PNG som ett HTTP‑svar för rendering i farten.

---

## Slutsats

Du har nu en komplett, produktionsklar metod för att **generera PDF417-streckkod** i C#. Genom att konfigurera moduldimensioner, kolumnantal och kompakt läge styr du **hur man anger streckkodsstorlek** och **hur man minskar streckkodsstorlek**, medan `Save`‑anropet visar **hur man genererar streckkodsbild** i PNG‑format. Experimentera med olika inställningar, integrera koden i dina egna tjänster och njut av pålitlig streckkodsgenerering utan externa verktyg.

## Vad bör du lära dig härnäst?

Följande handledningar täcker närbesläktade ämnen som bygger på teknikerna som demonstreras i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementeringsmetoder i dina egna projekt.

- [Hur man genererar PDF417-streckkod i C# och anger streckkodsstorlek](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-and-set-barcode-size/)
- [Hur man genererar PDF417-streckkod i C# – steg‑för‑steg‑guide](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-step-by-step-guide/)
- [Hur man genererar micro PDF417-streckkod i C# – steg‑för‑steg‑guide](/barcode/english/net/compact-pdf417-encoding/how-to-generate-micro-pdf417-barcode-in-c-step-by-step-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}