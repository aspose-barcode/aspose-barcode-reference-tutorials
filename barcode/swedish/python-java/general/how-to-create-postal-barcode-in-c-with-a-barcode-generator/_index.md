---
category: general
date: 2026-11-30
description: Lär dig hur du skapar poststreckkod i C# med BarcodeGenerator, ställer
  in stapelhöjd och sparar streckkodsbilder effektivt.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create postal barcode
- set bar height
- how to generate barcode
- how to save barcode
- c# barcode generator
language: sv
lastmod: 2026-11-30
og_description: Skapa poststreckkod i C# snabbt. Den här handledningen visar hur du
  genererar streckkod, ställer in stapelhöjd och sparar streckkods‑filer med C#‑streckkodsgeneratorn.
og_image_alt: Screenshot of a postal barcode created with C# barcode generator
og_title: Skapa en poststreckkod i C# – steg‑för‑steg guide
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Learn how to create postal barcode in C# using the BarcodeGenerator,
    set bar height, and save barcode images efficiently.
  headline: How to create postal barcode in C# with a barcode generator
  type: TechArticle
tags:
- barcode
- C#
- imaging
title: Hur man skapar poststreckkod i C# med en streckkodsgenerator
url: /sv/python-java/general/how-to-create-postal-barcode-in-c-with-a-barcode-generator/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hur man skapar poststreckkod i C# med en streckkodsgenerator

Om du behöver **skapa poststreckkod** för ett postningssystem visar den här guiden hela arbetsflödet. Du får se hur du genererar streckkoden, ställer in stapelhöjden och sparar de resulterande PNG‑filerna med en C#‑streckkodsgenerator.

Att generera en poststreckkod kräver ingen komplex tredjepartstjänst. I slutet av den här handledningen har du två streckkodsbilder – en med en kort stapelhöjd på 10 pixlar och en annan med 30 pixlar – redo att skrivas ut på kuvert. De enda förutsättningarna är en .NET‑utvecklingsmiljö och `BarcodeGenerator`‑biblioteket.

## Förutsättningar

Innan du börjar, se till att du har:

* .NET 6.0 SDK eller senare installerat  
* En C#‑IDE såsom Visual Studio 2022 (valfri editor som stödjer .NET fungerar)  
* `BarcodeGenerator`‑NuGet‑paketet (t.ex. `Aspose.Barcode` eller motsvarande)  

Du kan installera paketet med följande kommando:

```bash
dotnet add package Aspose.Barcode
```

> **Proffstips:** Håll paketversionen uppdaterad; den senaste releasen lägger till stöd för nyare poststandarder.

## Steg 1: Initiera streckkodsgeneratorn och välj Planet‑formatet

Det första steget är att skapa en `BarcodeGenerator`‑instans som kodar data med **Planet**‑post‑symbologi. Planet är ett vanligt format för amerikanska ZIP‑plus‑4‑streckkoder.

```csharp
using Aspose.BarCode.Generation;

// Create a Planet barcode generator with the data to encode
BarcodeGenerator barcodeGenerator = new BarcodeGenerator(EncodeTypes.Planet, "123456");
```

`EncodeTypes.Planet`‑enumet talar om för biblioteket att använda rätt kodningsregler för poststreckkoder. Strängen `"123456"` representerar postnumret du vill bädda in.

## Steg 2: Ställ in stapelhöjd och andra vanliga dimensioner

En poststreckkod består av långa och korta staplar. Genom att justera kort‑stapelhöjden kan du uppfylla specifika utskriftskrav. Detta steg konfigurerar också modulbredden och den totala streckkodshöjden.

```csharp
// Set the width of a single module (the smallest bar unit)
barcodeGenerator.Parameters.Barcode.XDimension.Pixels = 4;

// Set the overall height of the barcode (tall bars)
barcodeGenerator.Parameters.Barcode.BarHeight.Pixels = 50;

// Set the short‑bar height for the postal barcode
barcodeGenerator.Parameters.Barcode.Postal.PostalShortBarHeight.Pixels = 10;
```

* `XDimension.Pixels` styr bredden på varje vertikal linje.  
* `BarHeight.Pixels` definierar höjden på de långa staplarna.  
* `PostalShortBarHeight.Pixels` bestämmer hur korta de korta staplarna blir.  

Dessa inställningar följer **set bar height**‑kravet för de flesta postutrustningar.

## Steg 3: Så sparar du streckkoden – första bilden med kort‑stapelhöjd 10 pixlar

Nu kan du generera bildfilen. `Save`‑metoden skriver streckkoden till filsystemet med det angivna formatet.

```csharp
barcodeGenerator.Save(@"C:\Barcodes\PostalPlanetShortBarHeight10Pixels.png",
                      BarCodeImageFormat.Png);
```

Filen `PostalPlanetShortBarHeight10Pixels.png` innehåller en poststreckkod där de korta staplarna är 10 pixlar höga. Du kan öppna PNG‑filen i vilken bildvisare som helst för att verifiera dimensionerna.

## Steg 4: Ändra kort‑stapelhöjden för ett annat utskriftsscenario

Om din skrivare kräver större visuell kontrast, öka kort‑stapelhöjden. Att ändra egenskapen efter den första sparningen påverkar **inte** den redan sparade bilden.

```csharp
// Update the short‑bar height to 30 pixels
barcodeGenerator.Parameters.Barcode.Postal.PostalShortBarHeight.Pixels = 30;
```

## Steg 5: Så sparar du streckkoden – andra bilden med kort‑stapelhöjd 30 pixlar

Spara streckkoden igen för att generera en andra bild som återspeglar den nya kort‑stapelhöjden.

```csharp
barcodeGenerator.Save(@"C:\Barcodes\PostalPlanetShortBarHeight30Pixels.png",
                      BarCodeImageFormat.Png);
```

Du har nu två PNG‑filer, var och en som demonstrerar en annan konfiguration av kort‑stapelhöjd. Båda bilderna är redo att inkluderas i postetiketter eller massutskrifter.

![Poststreckkod skapad med C#-streckkodsgenerator](postal-barcode-example.png "Skapa poststreckkod i C# – exempelutdata")

*Skärmdumpen ovan visar streckkoden som genererades i Steg 3.*

## Varför varje inställning är viktig

* **Modulbredd (`XDimension`)** – Bestämmer den totala bredden på streckkoden. För smala moduler kan skanningen bli opålitlig; för breda moduler ökar etikettstorleken.  
* **Lång‑stapelhöjd (`BarHeight`)** – Styr den maximala höjden. De flesta poststandarder kräver minst 0,5 tum för de långa staplarna.  
* **Kort‑stapelhöjd (`PostalShortBarHeight`)** – Kontrasten mellan långa och korta staplar är kritisk för optiska skannrar. Justera detta värde så att det matchar din skrivar‑DPI.  

Att förstå dessa parametrar hjälper dig att uppfylla USPS‑ eller andra postmyndigheters specifikationer utan extra efterbearbetning.

## Edge cases och vanliga variationer

| Situation | Justering |
|-----------|-----------|
| **Olika poststreckkodssymboler** (t.ex. **POSTNET**) | Byt ut `EncodeTypes.Planet` mot `EncodeTypes.Postnet`. |
| **Högre upplösning** | Öka `XDimension.Pixels` och `BarHeight.Pixels` proportionellt. |
| **Spara som SVG för vektorskalning** | Använd `BarCodeImageFormat.Svg` i `Save`‑anropet. |
| **Generera flera streckkoder i en loop** | Återanvänd samma `BarcodeGenerator`‑instans och ändra bara `CodeText`‑egenskapen före varje `Save`. |

Dessa variationer visar hur samma **c# barcode generator** kan användas i många postningsarbetsflöden.

## Komplett, körbar kodexempel

Kopiera följande program till ett nytt konsolprojekt för att se hela processen i aktion.

```csharp
using System;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // 1️⃣ Initialize generator for Planet format
        BarcodeGenerator generator = new BarcodeGenerator(EncodeTypes.Planet, "123456");

        // 2️⃣ Configure dimensions
        generator.Parameters.Barcode.XDimension.Pixels = 4;          // Module width
        generator.Parameters.Barcode.BarHeight.Pixels = 50;        // Tall bar height
        generator.Parameters.Barcode.Postal.PostalShortBarHeight.Pixels = 10; // Short bar = 10px

        // 3️⃣ Save first image (short‑bar height 10 px)
        generator.Save(@"C:\Barcodes\PostalPlanetShortBarHeight10Pixels.png",
                       BarCodeImageFormat.Png);
        Console.WriteLine("Saved barcode with short‑bar height 10 px.");

        // 4️⃣ Change short‑bar height
        generator.Parameters.Barcode.Postal.PostalShortBarHeight.Pixels = 30;

        // 5️⃣ Save second image (short‑bar height 30 px)
        generator.Save(@"C:\Barcodes\PostalPlanetShortBarHeight30Pixels.png",
                       BarCodeImageFormat.Png);
        Console.WriteLine("Saved barcode with short‑bar height 30 px.");
    }
}
```

När du kör programmet skapas de två PNG‑filerna som visades tidigare. Ingen ytterligare konfiguration krävs.

## Slutsats

Du vet nu hur du **skapar poststreckkod** i C# med en streckkodsgenerator, **ställer in stapelhöjd** och **sparar streckkodsbilder** i PNG‑format. Exemplet täcker de viktigaste parametrarna, demonstrerar två olika kort‑stapelhöjder och visar hur du kan anpassa koden för andra poststandarder eller utskriftsformat.

Nästa steg du kan utforska är:

* Integrera de genererade streckkoderna i ett automatiserat postningsarbetsflöde  
* Använda `BarCodeImageFormat.Svg` för skalbara vektorgrafikfiler  
* Lägga till felhanteringslogik för ogiltiga postnummer  

Experimentera med inställningarna för att matcha din skrivar‑DPI och posttjänstens specifikationer. Lycka till med kodningen!

## Vad bör du lära dig härnäst?

De följande handledningarna täcker närbesläktade ämnen som bygger på teknikerna som demonstrerats i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationsmetoder i dina egna projekt.

- [How to create postal barcode images in C# using Aspose.BarCode](/barcode/english/python-java/general/how-to-create-postal-barcode-images-in-c-using-aspose-barcod/)
- [How to create postal barcode in C# with custom size and PNG output](/barcode/english/python-java/general/how-to-create-postal-barcode-in-c-with-custom-size-and-png-o/)
- [Create Postal Barcode Images – Change Barcode Height Easily](/barcode/english/python-java/general/create-postal-barcode-images-change-barcode-height-easily/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}