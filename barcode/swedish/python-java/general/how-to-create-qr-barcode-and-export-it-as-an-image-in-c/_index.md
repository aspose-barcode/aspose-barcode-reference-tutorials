---
category: general
date: 2026-11-30
description: Lär dig hur du skapar QR‑streckkod, genererar QR‑kodbild och aktiverar
  ECI‑kodning i C#. Steg‑för‑steg‑guide med fullständig källkod.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create qr barcode
- generate qr code image
- how to generate qr
- how to export qr
- how to enable eci
language: sv
lastmod: 2026-11-30
og_description: Skapa QR-streckkod i C# med den här kompletta handledningen. Lär dig
  hur du genererar en QR-kodbild, aktiverar ECI-kodning och exporterar resultatet.
og_image_alt: Screenshot showing a generated QR barcode created with C# code
og_title: Skapa QR‑kod i C# – komplett guide för att generera och exportera bilder
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Learn how to create QR barcode, generate QR code image, and enable
    ECI encoding in C#. Step‑by‑step guide with full source code.
  headline: How to create QR barcode and export it as an image in C#
  type: TechArticle
tags:
- QR code
- C#
- BarcodeGenerator
title: Hur man skapar en QR‑kod och exporterar den som en bild i C#
url: /sv/python-java/general/how-to-create-qr-barcode-and-export-it-as-an-image-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Så skapar du QR‑streckkod och exporterar den som en bild i C#

Om du behöver **create QR barcode** för en marknadsföringskampanj, ett lagerhanteringssystem eller ett autentiseringsflöde, visar den här guiden exakt hur du gör. Vi går igenom hur du genererar en QR‑kodbild, aktiverar ECI för UTF‑8‑tecken och exporterar resultatet till en PNG‑fil – allt med **BarcodeGenerator**‑klassen från Aspose.BarCode‑biblioteket.

Du avslutar tutorialen med ett färdigt C#‑program som producerar en skarp QR‑bild som du kan bädda in på en webbsida, skriva ut på en etikett eller skicka via e‑post. Stegen täcker också **how to enable ECI**, ett vanligt krav när QR‑payloaden innehåller icke‑ASCII‑text.

## Förutsättningar

Innan du börjar, se till att du har:

* .NET 6.0 eller senare (koden fungerar också med .NET Framework 4.7+)
* Visual Studio 2022 eller någon annan C#‑IDE
* **Aspose.BarCode for .NET**‑NuGet‑paketet (`Install-Package Aspose.BarCode`)

Ingen extra konfiguration krävs; biblioteket hanterar QR‑kodning direkt ur lådan.

## Steg 1: Skapa QR‑streckkodsgenerator – kärnan i **create qr barcode**

Den första operationen är att instansiera `BarcodeGenerator` med typen `EncodeTypes.QR` och den text du vill koda.

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Step 1: Create a QR barcode generator with the desired text
        BarcodeGenerator generator = new BarcodeGenerator(EncodeTypes.QR, "Example text");
```

*Varför detta steg?*  
`BarcodeGenerator` är ingångspunkten för alla streckkodsskapande‑uppgifter. Genom att skicka `EncodeTypes.QR` talar du om för biblioteket att bygga en QR‑matris, och det andra argumentet levererar payloaden. Detta är den väsentliga delen av **create QR barcode**.

## Steg 2: Ställ in modulstorlek – förbättrar läsbarheten när du **generate QR code image**

En QR‑kod består av små fyrkanter som kallas moduler. Genom att justera pixeldimensionen (`XDimension.Pixels`) styr du hur stora varje modul visas i den slutgiltiga bilden.

```csharp
        // Step 2: Set the module size (pixel dimension) for better readability
        generator.Parameters.Barcode.XDimension.Pixels = 4;
```

Ett värde på `4` pixlar per modul ger en 200 × 200‑pixel bild för en typisk kort payload, vilket balanserar filstorlek och skanningspålitlighet. Du kan öka värdet för större utskrifter eller minska det för kompakt skärmvisning.

## Steg 3: Aktivera ECI‑kodning – svaret på **how to enable eci**

ECI (Extended Channel Interpretation) talar om för en QR‑scanner att data använder en specifik teckenuppsättning, t.ex. UTF‑8. Detta är avgörande när payloaden innehåller accentuerade tecken, emojis eller andra icke‑ASCII‑symboler.

```csharp
        // Step 3: Enable ECI encoding mode and specify UTF‑8 as the character set
        generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ECIEncoding;
        generator.Parameters.Barcode.QR.QrECIEncoding = ECIEncodings.UTF8;
```

*Varför aktivera ECI?*  
Utan ECI antar QR‑läsaren ISO‑8859‑1, vilket kan förstöra flerspråkig text. Genom att sätta `QrEncodeMode` till `ECIEncoding` och välja `UTF8` garanteras att de kodade bytena matchar den ursprungliga strängen.

## Steg 4: Spara QR‑kodbilden – sista delen för **how to export qr**

Efter att du har konfigurerat generatorn anropar du helt enkelt `Save`. Metoden tar emot en filsökväg och ett bildformat‑enum.

```csharp
        // Step 4: Save the generated QR code image to a file
        generator.Save("QrEncodeModeECIEncoding.png", BarCodeImageFormat.Png);
    }
}
```

PNG‑formatet bevarar skarpa kanter, vilket skannrar föredrar. Filen `QrEncodeModeECIEncoding.png` kommer att hamna i projektets output‑mapp (vanligtvis `bin\Debug\net6.0`).

## Komplett exempel – från **create qr barcode** till en färdig bild

Sätter vi ihop alla bitar får du det fullständiga, självständiga programmet:

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Create a QR barcode generator with the desired text
        BarcodeGenerator generator = new BarcodeGenerator(EncodeTypes.QR, "Пример текста с Unicode 🚀");

        // Adjust module size for clearer rendering
        generator.Parameters.Barcode.XDimension.Pixels = 5;

        // Enable ECI encoding (UTF‑8) to support Unicode characters
        generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ECIEncoding;
        generator.Parameters.Barcode.QR.QrECIEncoding = ECIEncodings.UTF8;

        // Export the QR code as a PNG image
        generator.Save("UnicodeQr.png", BarCodeImageFormat.Png);
    }
}
```

### Förväntad output

När programmet körs skapas `UnicodeQr.png`. När du öppnar filen ser du en standard‑QR‑matris som, vid skanning med en smartphone, avkodas till:

```
Пример текста с Unicode 🚀
```

Eftersom vi **enabled ECI** visar skannern korrekt de kyrilliska tecknen och raket‑emojin.

## Hur man genererar QR‑kodbild i olika format

Om du behöver JPEG, BMP eller SVG istället för PNG, ändra helt enkelt argumentet `BarCodeImageFormat`:

```csharp
generator.Save("QrCode.jpg", BarCodeImageFormat.Jpeg);
generator.Save("QrCode.svg", BarCodeImageFormat.Svg);
```

Alla format behåller samma kodningsinställningar, så **how to generate QR** förblir konsekvent över bildtyper.

## Hur man exporterar QR för webbapplikationer

Webb‑API:er returnerar ofta QR‑bilden som en byte‑array. Du kan anpassa föregående kod så här:

```csharp
using System.IO;

// Generate the image in memory
using (MemoryStream ms = new MemoryStream())
{
    generator.Save(ms, BarCodeImageFormat.Png);
    byte[] qrBytes = ms.ToArray();

    // Example: write the bytes to an ASP.NET Core response
    // context.Response.ContentType = "image/png";
    // await context.Response.Body.WriteAsync(qrBytes);
}
```

Detta kodstycke svarar på **how to export QR** från en server‑sidig endpoint utan att röra filsystemet.

## Vanliga fallgropar och bästa praxis

| Problem | Varför det händer | Lösning |
|---------|-------------------|---------|
| Skannrar returnerar förvrängd text | ECI är inte aktiverat när payloaden innehåller Unicode | Sätt `QrEncodeMode = ECIEncoding` och `QrECIEncoding = UTF8` |
| Bilden blir suddig efter skalning | Lågt `XDimension.Pixels`‑värde | Öka pixeldimensionen (t.ex. `6` eller `8`) innan du sparar |
| Filsökväg ger `UnauthorizedAccessException` | Försök att skriva utanför applikationens skrivbara katalog | Använd en relativ sökväg eller `%TEMP%`‑mappen |
| PNG‑filstorleken är stor | Stor modulstorlek + ingen komprimering | Använd `BarCodeImageFormat.Jpeg` för förlustkomprimering, eller minska `XDimension` |

### Proffstips

När du **create QR barcode** för utskrift på fysiskt material, generera ett vektorformat (`Svg`) och låt skrivaren hantera rasteriseringen. Vektor­bilder skalas utan att förlora skärpa, vilket säkerställer att QR‑koden förblir skannbar i alla storlekar.

## Nästa steg

* **Generate QR code image** med anpassade färger (`generator.Parameters.Barcode.ForeColor = Color.Blue;`).
* Lägg till en logotyp i QR‑centret med `generator.Parameters.Barcode.QR.QrLogo`.
* Utforska andra streckkodstyper (DataMatrix, PDF417) med samma `BarcodeGenerator`‑klass.

Genom att behärska **create QR barcode**, **generate QR code image**, **how to enable ECI** och **how to export QR** kan du bädda in robusta, flerspråkiga QR‑koder i vilken .NET‑applikation som helst.

---


## Vad bör du lära dig härnäst?


Följande tutorials täcker närbesläktade ämnen som bygger vidare på teknikerna som demonstreras i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationsmetoder i dina egna projekt.

- [How to Generate QR Code Image in Python with Aspose.Barcode – Full Guide](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)
- [How to generate QR code java using Aspose.BarCode library](/barcode/english/java/barcode-rendering-techniques/)
- [How to create PDF417 barcode image in C# – complete guide](/barcode/english/net/compact-pdf417-encoding/generate-pdf417-barcode-in-c-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}