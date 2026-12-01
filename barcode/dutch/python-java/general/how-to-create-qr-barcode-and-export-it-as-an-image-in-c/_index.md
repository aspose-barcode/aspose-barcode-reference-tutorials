---
category: general
date: 2026-11-30
description: Leer hoe je een QR‑barcode maakt, een QR‑code‑afbeelding genereert en
  ECI‑codering inschakelt in C#. Stapsgewijze handleiding met volledige broncode.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create qr barcode
- generate qr code image
- how to generate qr
- how to export qr
- how to enable eci
language: nl
lastmod: 2026-11-30
og_description: Maak QR-barcode in C# met deze volledige tutorial. Leer hoe je een
  QR-code‑afbeelding genereert, ECI‑codering inschakelt en het resultaat exporteert.
og_image_alt: Screenshot showing a generated QR barcode created with C# code
og_title: QR-barcode maken in C# – volledige gids voor het genereren en exporteren
  van afbeeldingen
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
title: Hoe een QR‑barcode te maken en deze als afbeelding te exporteren in C#
url: /nl/python-java/general/how-to-create-qr-barcode-and-export-it-as-an-image-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hoe QR‑barcode te maken en te exporteren als afbeelding in C#

Als je een **QR‑barcode wilt maken** voor een marketingcampagne, inventarisatiesysteem of authenticatiestroom, laat deze gids je precies zien hoe je dat doet. We lopen door het genereren van een QR‑code‑afbeelding, het inschakelen van ECI voor UTF‑8‑tekens, en het exporteren van het resultaat naar een PNG‑bestand—allemaal met de **BarcodeGenerator**‑klasse van de Aspose.BarCode‑bibliotheek.

Je eindigt de tutorial met een kant‑klaar C#‑programma dat een scherpe QR‑afbeelding produceert die je kunt insluiten in een webpagina, afdrukken op een label, of verzenden via e‑mail. De stappen behandelen ook **hoe je ECI inschakelt**, een veelvoorkomende vereiste wanneer de QR‑payload niet‑ASCII‑tekst bevat.

## Vereisten

Voordat je begint, zorg dat je het volgende hebt:

* .NET 6.0 of later (de code werkt ook met .NET Framework 4.7+)
* Visual Studio 2022 of een andere C#‑IDE
* Het **Aspose.BarCode for .NET** NuGet‑pakket (`Install-Package Aspose.BarCode`)

Er is geen extra configuratie nodig; de bibliotheek behandelt QR‑codering out‑of‑the‑box.

## Stap 1: Maak QR‑barcode‑generator – de kern van **create qr barcode**

De eerste handeling is het instantieren van `BarcodeGenerator` met het type `EncodeTypes.QR` en de tekst die je wilt coderen.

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

*Waarom deze stap?*  
`BarcodeGenerator` is het toegangspunt voor alle barcode‑creatie‑taken. Door `EncodeTypes.QR` door te geven, vertel je de bibliotheek een QR‑matrix te bouwen, en het tweede argument levert de payload. Dit is het essentiële onderdeel van **create QR barcode**.

## Stap 2: Stel de module‑grootte in – verbetert leesbaarheid wanneer je **generate QR code image**

Een QR‑code bestaat uit kleine vierkantjes die modules worden genoemd. Het aanpassen van de pixel‑dimensie (`XDimension.Pixels`) bepaalt hoe groot elke module verschijnt in de uiteindelijke afbeelding.

```csharp
        // Step 2: Set the module size (pixel dimension) for better readability
        generator.Parameters.Barcode.XDimension.Pixels = 4;
```

Een waarde van `4` pixels per module levert een 200 × 200‑pixel afbeelding op voor een typische korte payload, wat een goede balans biedt tussen bestandsgrootte en scan‑betrouwbaarheid. Je kunt de waarde verhogen voor grotere afdrukken of verlagen voor compacte weergave op scherm.

## Stap 3: Schakel ECI‑codering in – het antwoord op **how to enable eci**

ECI (Extended Channel Interpretation) vertelt een QR‑scanner dat de data een specifiek teken­set gebruikt, zoals UTF‑8. Dit is cruciaal wanneer je payload accenten, emoji’s of andere niet‑ASCII‑symbolen bevat.

```csharp
        // Step 3: Enable ECI encoding mode and specify UTF‑8 as the character set
        generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ECIEncoding;
        generator.Parameters.Barcode.QR.QrECIEncoding = ECIEncodings.UTF8;
```

*Waarom ECI inschakelen?*  
Zonder ECI gaat de QR‑lezer uit van ISO‑8859‑1, wat meertalige tekst kan corrumperen. Het instellen van `QrEncodeMode` op `ECIEncoding` en het kiezen van `UTF8` garandeert dat de gecodeerde bytes overeenkomen met de oorspronkelijke string.

## Stap 4: Sla de QR‑code‑afbeelding op – het laatste stuk voor **how to export qr**

Na het configureren van de generator roep je simpelweg `Save` aan. De methode accepteert een bestandspad en een enum voor het afbeeldingsformaat.

```csharp
        // Step 4: Save the generated QR code image to a file
        generator.Save("QrEncodeModeECIEncoding.png", BarCodeImageFormat.Png);
    }
}
```

Het PNG‑formaat behoudt scherpe randen, wat scanners verkiezen. Het bestand `QrEncodeModeECIEncoding.png` verschijnt in de output‑map van het project (meestal `bin\Debug\net6.0`).

## Volledig voorbeeld – van **create qr barcode** naar een kant‑klaar beeld

Alle onderdelen samengevoegd, hier is het volledige, zelfstandige programma:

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

### Verwachte output

Het uitvoeren van het programma maakt `UnicodeQr.png`. Het openen van het bestand toont een standaard QR‑matrix die, wanneer gescand met een smartphone, decodeert naar:

```
Пример текста с Unicode 🚀
```

Omdat we **ECI hebben ingeschakeld**, toont de scanner de Cyrillische tekens en de raket‑emoji correct.

## Hoe QR‑code‑afbeelding genereren in verschillende formaten

Als je een JPEG, BMP of SVG in plaats van PNG nodig hebt, wijzig je eenvoudig het `BarCodeImageFormat`‑argument:

```csharp
generator.Save("QrCode.jpg", BarCodeImageFormat.Jpeg);
generator.Save("QrCode.svg", BarCodeImageFormat.Svg);
```

Alle formaten behouden dezelfde coderingsinstellingen, zodat **how to generate QR** consistent blijft over afbeeldingssoorten heen.

## Hoe QR exporteren voor web‑applicaties

Web‑API’s retourneren vaak de QR‑afbeelding als een byte‑array. Je kunt de vorige code als volgt aanpassen:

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

Dit fragment beantwoordt **how to export QR** vanuit een server‑side endpoint zonder het bestandssysteem aan te raken.

## Veelvoorkomende valkuilen en best practices

| Issue | Why it happens | Fix |
|-------|----------------|-----|
| Scanners return garbled text | ECI not enabled when payload contains Unicode | Set `QrEncodeMode = ECIEncoding` and `QrECIEncoding = UTF8` |
| Image appears blurry after scaling | Low `XDimension.Pixels` value | Increase the pixel dimension (e.g., `6` or `8`) before saving |
| File path throws `UnauthorizedAccessException` | Attempting to write outside the app’s writeable directory | Use a relative path or the `%TEMP%` folder |
| PNG file size is large | High module size + no compression | Use `BarCodeImageFormat.Jpeg` for lossy compression, or lower `XDimension` |

### Pro tip

Wanneer je **QR‑barcode maakt** voor druk op fysiek materiaal, genereer dan een vectorformaat (`Svg`) en laat de printer de rasterisatie afhandelen. Vectorafbeeldingen schalen zonder scherpteverlies, waardoor de QR op elke grootte scanbaar blijft.

## Volgende stappen

* **Generate QR code image** met aangepaste kleuren (`generator.Parameters.Barcode.ForeColor = Color.Blue;`).
* Voeg een logo toe in het midden van de QR met `generator.Parameters.Barcode.QR.QrLogo`.
* Verken andere barcode‑typen (DataMatrix, PDF417) met dezelfde `BarcodeGenerator`‑klasse.

Door **create QR barcode**, **generate QR code image**, **how to enable ECI**, en **how to export QR** onder de knie te krijgen, kun je robuuste, meertalige QR‑codes in elke .NET‑applicatie integreren.

---


## Wat moet je hierna leren?


De volgende tutorials behandelen nauw verwante onderwerpen die voortbouwen op de technieken die in deze gids worden getoond. Elke bron bevat complete werkende code‑voorbeelden met stap‑voor‑stap uitleg om je te helpen extra API‑functies te beheersen en alternatieve implementatie‑benaderingen in je eigen projecten te verkennen.

- [How to Generate QR Code Image in Python with Aspose.Barcode – Full Guide](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)
- [How to generate QR code java using Aspose.BarCode library](/barcode/english/java/barcode-rendering-techniques/)
- [How to create PDF417 barcode image in C# – complete guide](/barcode/english/net/compact-pdf417-encoding/generate-pdf417-barcode-in-c-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}