---
category: general
date: 2026-12-19
description: Lär dig hur du sparar streckkodsbilder i C# och hur du ställer in aspektförhållandet
  för DataBar Stacked Omnidirectional‑streckkoder med ett komplett, körbart exempel.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to save barcode
- how to set aspect ratio
- DataBar Stacked Omnidirectional barcode
- C# barcode generation
- barcode image format
language: sv
lastmod: 2026-12-19
og_description: Hur man sparar streckkodsbilder i C# och hur man ställer in bildförhållandet
  för DataBar Stacked Omnidirectional‑streckkoder – en steg‑för‑steg‑guide med fullständig
  kod.
og_image_alt: Example showing how to save barcode image with aspect ratio 15
og_title: Hur man sparar streckkodsbilder och ställer in bildförhållandet i C#
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: Learn how to save barcode images in C# and how to set aspect ratio
    for DataBar Stacked Omnidirectional barcodes with a complete, runnable example.
  headline: How to save barcode images and set aspect ratio in C#
  type: TechArticle
tags:
- barcode
- C#
- Aspose.BarCode
title: Hur man sparar streckkodsbilder och ställer in bildförhållandet i C#
url: /sv/python-java/general/how-to-save-barcode-images-and-set-aspect-ratio-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hur man sparar streckkodsbilder och ställer in bildförhållande i C#

Om du behöver veta **how to save barcode** bilder i C#, visar den här guiden de exakta stegen. Vi kommer också att gå igenom **how to set aspect ratio** för DataBar Stacked Omnidirectional streckkoder, så att du kan kontrollera den visuella densiteten hos de genererade symbolerna. I slutet av handledningen kommer du att ha två PNG-filer—varje med ett annat bildförhållande—sparade i en mapp du väljer.

Denna handledning förutsätter att du har en aktuell version av Aspose.BarCode för .NET-biblioteket och en grundläggande förståelse för C#. Inga externa tjänster krävs; allt körs lokalt. Du kommer att lära dig att:

* Definiera en utdata-mapp på ett säkert sätt.
* Generera en DataBar Stacked Omnidirectional streckkod med exempeldata.
* Justera den minsta stapelbredden (X‑Dimension) för skarp rendering.
* Ändra **aspect ratio** för DataBar-symbolen.
* Spara streckkoden som PNG-filer med rätt bildformat.

---

## Hur man sparar streckkodsbilder i C#

Det första steget är att förbereda miljön för att spara filer. Koden nedan skapar utdata-mappen om den ännu inte finns, och initierar sedan streckkodsgeneratorn.

```csharp
using System;
using System.IO;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Step 1: Define the output folder and ensure it exists
        string outputFolder = Path.Combine(
            Environment.GetFolderPath(Environment.SpecialFolder.Desktop),
            "Barcodes");

        if (!Directory.Exists(outputFolder))
        {
            Directory.CreateDirectory(outputFolder);
        }

        // Step 2: Create a DataBar Stacked Omnidirectional barcode generator
        BarcodeGenerator barcode = new BarcodeGenerator(
            EncodeTypes.DatabarStackedOmniDirectional,
            "(01)12345678901231");

        // Step 3: Set the smallest bar width (X‑Dimension) to 2 pixels
        barcode.Parameters.Barcode.XDimension.Pixels = 2;

        // The remaining steps are explained in the next section.
    }
}
```

**Varför detta är viktigt:**  
*Att skapa mappen programatiskt* förhindrar `FileNotFoundException` när du anropar `Save`. Inställningen `XDimension` styr den minsta stapelbredden, vilket direkt påverkar läsbarheten för den sparade bilden.

---

## Hur man ställer in bildförhållande för DataBar-streckkoder

DataBar-symbologin låter dig kontrollera förhållandet mellan höjd och bredd via egenskapen **AspectRatio**. Att ändra detta värde förändrar hur “tall” streckkoden ser ut utan att påverka den kodade datan.

```csharp
        // Step 4: Set aspect ratio to 15 and save the first image
        barcode.Parameters.Barcode.DataBar.AspectRatio = 15;
        string file15 = Path.Combine(outputFolder, "DatabarAspectRatio15.png");
        barcode.Save(file15, BarCodeImageFormat.Png);

        // Step 5: Change aspect ratio to 30 and save the second image
        barcode.Parameters.Barcode.DataBar.AspectRatio = 30;
        string file30 = Path.Combine(outputFolder, "DatabarAspectRatio30.png");
        barcode.Save(file30, BarCodeImageFormat.Png);

        Console.WriteLine($"Barcodes saved to: {outputFolder}");
    }
}
```

**Varför du bör ställa in bildförhållandet:**  
Standard‑aspect ratio kan ge en streckkod som ser för komprimerad ut för vissa skannrar eller tryckprocesser. Genom att justera förhållandet kan du:

* Öka vertikalt utrymme för bättre skannertolerans (`AspectRatio = 30`).
* Minska vertikalt utrymme när du behöver en kompakt etikett (`AspectRatio = 15`).

**Edge‑case tip:** Värden utanför intervallet 10–40 kan orsaka förvrängning eller renderingsfel. Testa alltid den genererade bilden med din målskanner.

---

## Fullt, körbart exempel

Nedan är det kompletta programmet som du kan kopiera, klistra in och köra. Det inkluderar alla nödvändiga `using`-direktiv, mapphantering, streckkodskonfiguration och sparlogik.

```csharp
using System;
using System.IO;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Define and create the output folder
        string outputFolder = Path.Combine(
            Environment.GetFolderPath(Environment.SpecialFolder.Desktop),
            "Barcodes");

        if (!Directory.Exists(outputFolder))
        {
            Directory.CreateDirectory(outputFolder);
        }

        // Initialize the barcode generator with sample GTIN data
        BarcodeGenerator barcode = new BarcodeGenerator(
            EncodeTypes.DatabarStackedOmniDirectional,
            "(01)12345678901231");

        // Set the smallest bar width to 2 pixels for crisp edges
        barcode.Parameters.Barcode.XDimension.Pixels = 2;

        // First image – aspect ratio 15
        barcode.Parameters.Barcode.DataBar.AspectRatio = 15;
        string file15 = Path.Combine(outputFolder, "DatabarAspectRatio15.png");
        barcode.Save(file15, BarCodeImageFormat.Png);

        // Second image – aspect ratio 30
        barcode.Parameters.Barcode.DataBar.AspectRatio = 30;
        string file30 = Path.Combine(outputFolder, "DatabarAspectRatio30.png");
        barcode.Save(file30, BarCodeImageFormat.Png);

        Console.WriteLine($"Barcodes saved to: {outputFolder}");
    }
}
```

**Förväntat resultat**

När programmet körs skapas två PNG-filer i `~/Desktop/Barcodes`:

* `DatabarAspectRatio15.png` – en relativt kompakt streckkod.
* `DatabarAspectRatio30.png` – en högre streckkod med mer vertikalt utrymme.

Båda filerna innehåller samma kodade data `(01)12345678901231` och kan skannas av vilken DataBar‑kompatibel läsare som helst.

---

## Vanliga fallgropar och praktiska tips

| Issue | How to avoid / fix |
|-------|--------------------|
| **Utdatamappen finns inte** | Använd `Directory.CreateDirectory` som visat; den är idempotent. |
| **Otillräckliga skrivbehörigheter** | Spara till en användar‑skrivbar plats (t.ex. Desktop eller `Environment.SpecialFolder.MyDocuments`). |
| **Fel bildformat** | `BarCodeImageFormat.Png` producerar förlustfria bilder; byt till `Jpeg` endast om filstorlek är ett problem. |
| **Aspect ratio utanför intervallet** | Håll värdet mellan 10 och 40; testa med din skanner för att hitta optimal ratio. |
| **Streckkoden är suddig** | Öka `XDimension.Pixels` (t.ex. till 3 eller 4) för högre upplösning, särskilt för tryckt media. |

---

## Slutsats

Du vet nu **how to save barcode** bilder i C# och **how to set aspect ratio** för DataBar Stacked Omnidirectional-symboler. Det kompletta exemplet demonstrerar mappförberedelse, streckkodsskapande, aspect‑ratio-manipulation och filsparning—allt i ett enda, självständigt program.

Från här kan du utforska:

* Generera andra streckkodstyper (`EncodeTypes.QR`, `EncodeTypes.Code128`, etc.).
* Exportera till ytterligare format (`BarCodeImageFormat.Jpeg`, `BarCodeImageFormat.Svg`).
* Dynamiskt justera `XDimension` baserat på utdataupplösning.
* Integrera de genererade bilderna i PDF‑filer eller rapporter.

Känn dig fri att experimentera med olika aspect ratios och bildformat för att matcha ditt projekts skanningskrav. Lycka till med kodningen!

## Vad bör du lära dig härnäst?

Följande handledningar täcker närbesläktade ämnen som bygger på teknikerna som demonstrerats i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationsmetoder i dina egna projekt.

- [Hur man genererar streckkodsbild i C# med DataBar Stacked Omni‑Directional](/barcode/english/python-java/general/how-to-generate-barcode-image-in-c-with-databar-stacked-omni/)
- [Hur man skapar streckkodsbild och justerar dess aspect ratio i C#](/barcode/english/python-java/general/how-to-create-barcode-image-and-adjust-its-aspect-ratio-in-c/)
- [Hur man sparar streckkodsbilder i C# med BarcodeGenerator API](/barcode/english/python-java/general/how-to-save-barcode-images-in-c-using-the-barcodegenerator-a/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}