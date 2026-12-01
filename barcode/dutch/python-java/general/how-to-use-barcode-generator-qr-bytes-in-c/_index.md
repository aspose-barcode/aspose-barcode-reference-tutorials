---
category: general
date: 2026-11-30
description: Barcode Generator QR Bytes‑tutorial laat zien hoe je ruwe byte‑data codeert
  en de QR‑codegrootte aanpast met Aspose.BarCode in C#. Leer stap voor stap.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- barcode generator qr bytes
- customize qr code size
language: nl
lastmod: 2026-11-30
og_description: De barcodegenerator QR-bytes tutorial legt uit hoe je ruwe bytes codeert
  en de QR-codegrootte aanpast met Aspose.BarCode. Volg het volledige C#‑voorbeeld.
og_image_alt: barcode generator QR bytes example showing a generated QR code in C#
og_title: Barcodegenerator QR-bytes in C# – volledige gids
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: barcode generator qr bytes tutorial shows how to encode raw byte data
    and customize QR code size using Aspose.BarCode in C#. Learn step‑by‑step.
  headline: How to use barcode generator QR bytes in C#
  type: TechArticle
- description: barcode generator qr bytes tutorial shows how to encode raw byte data
    and customize QR code size using Aspose.BarCode in C#. Learn step‑by‑step.
  name: How to use barcode generator QR bytes in C#
  steps:
  - name: '**Define raw bytes** – The `rawBytes` array contains the exact byte values
      you want the QR code to represent. Using the *bytes* mode ensures no character‑set
      conversion alters the data.'
    text: '**Define raw bytes** – The `rawBytes` array contains the exact byte values
      you want the QR code to represent. Using the *bytes* mode ensures no character‑set
      conversion alters the data.'
  - name: '**Convert to a string** – Aspose.BarCode expects a `string` input. The
      `StringBuilder` loop casts each byte to a `char` and builds the string without
      changing the underlying values.'
    text: '**Convert to a string** – Aspose.BarCode expects a `string` input. The
      `StringBuilder` loop casts each byte to a `char` and builds the string without
      changing the underlying values.'
  - name: '**Instantiate `BarcodeGenerator`** – The constructor receives `EncodeTypes.QR`
      to indicate a QR barcode and the `dataToEncode` string.'
    text: '**Instantiate `BarcodeGenerator`** – The constructor receives `EncodeTypes.QR`
      to indicate a QR barcode and the `dataToEncode` string.'
  - name: '**Customize QR code size** – `XDimension.Pixels` controls how many pixels
      each QR module occupies. Increasing this value makes the QR code larger and
      easier to scan on low‑resolution displays. The default is 2 pixels; setting
      it to 4 pixels doubles the overall size.'
    text: '**Customize QR code size** – `XDimension.Pixels` controls how many pixels
      each QR module occupies. Increasing this value makes the QR code larger and
      easier to scan on low‑resolution displays. The default is 2 pixels; setting
      it to 4 pixels doubles the overall size.'
  - name: '**Set encode mode to Bytes** – `QrEncodeMode.Bytes` tells the generator
      to treat the input as raw bytes rather than trying to interpret it as text or
      numeric data.'
    text: '**Set encode mode to Bytes** – `QrEncodeMode.Bytes` tells the generator
      to treat the input as raw bytes rather than trying to interpret it as text or
      numeric data.'
  - name: '**Add a label** – `TwoDDisplayText` places a human‑readable caption underneath
      the QR symbol, which can be useful for debugging or user interfaces.'
    text: '**Add a label** – `TwoDDisplayText` places a human‑readable caption underneath
      the QR symbol, which can be useful for debugging or user interfaces.'
  - name: '**Save as PNG** – The `Save` method writes the QR code to a file. You can
      change the format to `Jpeg`, `Bmp`, or `Svg` by using a different `BarCodeImageFormat`
      value.'
    text: '**Save as PNG** – The `Save` method writes the QR code to a file. You can
      change the format to `Jpeg`, `Bmp`, or `Svg` by using a different `BarCodeImageFormat`
      value.'
  type: HowTo
- questions:
  - answer: The generator will produce a QR code that encodes an empty string. Scanners
      return no data, which is a valid outcome. You may want to validate the input
      before creating the barcode.
    question: What if the byte array is empty?
  - answer: QR codes support mixed modes, but when you set `QrEncodeMode.Bytes`, the
      library treats the entire payload as raw bytes. To mix, keep the mode at `Auto`
      and let the library decide.
    question: Can I combine bytes with text?
  - answer: Use `qrGenerator.Parameters.Barcode.QR.ErrorLevel = QRCorrectionLevel.High;`
      (or `Medium`, `Quartile`, `Low`). Higher correction levels increase resilience
      to damage but reduce data capacity.
    question: How do I change the error‑correction level?
  - answer: No. Replace `BarCodeImageFormat.Png` with `Jpeg`, `Bmp`, or `Svg` depending
      on your downstream requirements.
    question: Is the PNG format mandatory?
  type: FAQPage
tags:
- QR code
- barcode
- C#
title: Hoe barcodegenerator QR-bytes te gebruiken in C#
url: /nl/python-java/general/how-to-use-barcode-generator-qr-bytes-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hoe de barcode generator QR bytes te gebruiken in C#

Als je met ruwe byte‑gegevens in een QR‑barcode moet werken, biedt de **barcode generator QR bytes**‑benadering de mogelijkheid om precies te coderen wat je opgeeft. Deze tutorial leidt je door het maken van een QR‑code vanuit een byte‑array en het **aanpassen van de QR‑codegrootte** in C#.

Je leert hoe je de byte‑payload voorbereidt, de generator configureert, de module‑dimensies aanpast en het resultaat opslaat als een afbeelding. De gids gaat ervan uit dat je de Aspose.BarCode for .NET‑bibliotheek geïnstalleerd hebt en een basisbegrip van C#‑syntaxis.

## Wat je nodig hebt

- .NET 6.0 of later (de code werkt ook met .NET Framework 4.6+)
- Aspose.BarCode for .NET (NuGet‑pakket `Aspose.BarCode`)
- Elke IDE die C# ondersteunt (Visual Studio, Rider, VS Code, enz.)

Het hebben van deze vereisten zorgt ervoor dat het voorbeeld compileert zonder extra configuratie.

## Hoe de barcode generator QR bytes te gebruiken in C#

Hieronder staat een compleet, uitvoerbaar programma dat de **barcode generator QR bytes**‑workflow demonstreert en laat zien hoe je de **QR‑codegrootte kunt aanpassen**.

```csharp
using System;
using System.Text;
using Aspose.BarCode.Generation;

namespace QrBytesExample
{
    class Program
    {
        static void Main()
        {
            // Step 1: Define the raw data to encode (bytes mode)
            byte[] rawBytes = { 0xFF, 0xFE, 0xFD, 0xFC, 0xFB, 0xFA, 0xF9 };

            // Step 2: Convert the byte array to a string that the generator can consume
            StringBuilder sb = new StringBuilder();
            foreach (byte b in rawBytes)
                sb.Append((char)b);
            string dataToEncode = sb.ToString();

            // Step 3: Create a QR barcode generator with the prepared data
            BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, dataToEncode);

            // Step 4: Adjust the size of the QR modules (pixels per module)
            // This is where we **customize QR code size**.
            qrGenerator.Parameters.Barcode.XDimension.Pixels = 4; // 4 pixels per module

            // Step 5: Set the encoding mode to Bytes so the raw byte values are used directly
            qrGenerator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.Bytes;

            // Step 6: Provide a human‑readable label that will appear below the QR code
            qrGenerator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "Bytes mode";

            // Step 7: Save the generated QR code as a PNG image
            qrGenerator.Save("QrEncodeModeBytes.png", BarCodeImageFormat.Png);

            Console.WriteLine("QR code generated successfully: QrEncodeModeBytes.png");
        }
    }
}
```

### Uitleg van elke stap

1. **Definieer ruwe bytes** – De `rawBytes`‑array bevat de exacte byte‑waarden die je wilt dat de QR‑code weergeeft. Het gebruik van de *bytes*‑modus zorgt ervoor dat geen karakterset‑conversie de gegevens wijzigt.

2. **Converteer naar een string** – Aspose.BarCode verwacht een `string`‑invoer. De `StringBuilder`‑lus cast elke byte naar een `char` en bouwt de string op zonder de onderliggende waarden te wijzigen.

3. **Instantieer `BarcodeGenerator`** – De constructor ontvangt `EncodeTypes.QR` om een QR‑barcode aan te geven en de `dataToEncode`‑string.

4. **Pas de QR‑codegrootte aan** – `XDimension.Pixels` bepaalt hoeveel pixels elke QR‑module inneemt. Het verhogen van deze waarde maakt de QR‑code groter en makkelijker te scannen op lage‑resolutie‑schermen. Standaard is 2 pixels; instellen op 4 pixels verdubbelt de totale grootte.

5. **Stel de encode‑modus in op Bytes** – `QrEncodeMode.Bytes` vertelt de generator om de invoer als ruwe bytes te behandelen in plaats van te proberen deze als tekst of numerieke data te interpreteren.

6. **Voeg een label toe** – `TwoDDisplayText` plaatst een mens‑leesbare bijschrift onder het QR‑symbool, wat nuttig kan zijn voor debugging of gebruikersinterfaces.

7. **Opslaan als PNG** – De `Save`‑methode schrijft de QR‑code naar een bestand. Je kunt het formaat wijzigen naar `Jpeg`, `Bmp` of `Svg` door een andere `BarCodeImageFormat`‑waarde te gebruiken.

#### Verwachte output

Het uitvoeren van het programma maakt een bestand genaamd **QrEncodeModeBytes.png** aan in de output‑map van het project. De afbeelding bevat een QR‑code die, bij het scannen, de oorspronkelijke byte‑reeks oplevert. Het bijschrift “Bytes mode” verschijnt onder het symbool.

![barcode generator QR bytes voorbeeld](images/qr-example.png){: .align-center alt="barcode generator QR bytes voorbeeld"}

## QR‑codegrootte aanpassen met XDimension

De grootte van een QR‑code wordt bepaald door twee factoren:

| Factor                         | Hoe aan te passen                                 |
|--------------------------------|-----------------------------------------------|
| **Module pixel size**          | `qrGenerator.Parameters.Barcode.XDimension.Pixels = <int>` |
| **Overall image dimensions**  | Gebruik `qrGenerator.Save(..., BarCodeImageFormat.Png, new Size(width, height))` (optioneel) |

Het verhogen van `Pixels` van de standaard **2** naar **4** (zoals in het voorbeeld) verdubbelt de breedte en hoogte van de QR‑matrix. Als je een QR‑code nodig hebt die in een specifiek afdrukgebied past, experimenteer dan met waarden tussen **2** en **10**. Grotere waarden verbeteren de leesbaarheid op schermen maar vergroten de bestandsgrootte.

**Pro tip:** Wanneer je van plan bent de QR‑code in een PDF in te sluiten of af te drukken op een label, stel `Pixels` in op een waarde die overeenkomt met de doel‑DPI. Voor 300 DPI‑afdrukken levert een pixelgrootte van **6** of **8** doorgaans scherpe resultaten op.

## Randgevallen en veelgestelde vragen behandelen

- **Wat als de byte‑array leeg is?**  
  De generator zal een QR‑code produceren die een lege string codeert. Scanners geven geen data terug, wat een geldig resultaat is. Je wilt mogelijk de invoer valideren voordat je de barcode maakt.

- **Kan ik bytes combineren met tekst?**  
  QR‑codes ondersteunen gemengde modi, maar wanneer je `QrEncodeMode.Bytes` instelt, behandelt de bibliotheek de volledige payload als ruwe bytes. Om te mixen, houd de modus op `Auto` en laat de bibliotheek beslissen.

- **Hoe wijzig ik het fout‑correctieniveau?**  
  Gebruik `qrGenerator.Parameters.Barcode.QR.ErrorLevel = QRCorrectionLevel.High;` (of `Medium`, `Quartile`, `Low`). Hogere correctieniveaus verhogen de weerstand tegen schade maar verminderen de datacapaciteit.

- **Is het PNG‑formaat verplicht?**  
  Nee. Vervang `BarCodeImageFormat.Png` door `Jpeg`, `Bmp` of `Svg` afhankelijk van je downstream‑vereisten.

## Volledige broncode

Voor het gemak staat hier het volledige programma in één blok. Kopieer het naar een nieuw console‑project, voeg het Aspose.BarCode‑NuGet‑pakket toe en voer het uit.

```csharp
using System;
using System.Text;
using Aspose.BarCode.Generation;

namespace QrBytesExample
{
    class Program
    {
        static void Main()
        {
            byte[] rawBytes = { 0xFF, 0xFE, 0xFD, 0xFC, 0xFB, 0xFA, 0xF9 };
            StringBuilder sb = new StringBuilder();
            foreach (byte b in rawBytes)
                sb.Append((char)b);
            string dataToEncode = sb.ToString();

            BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, dataToEncode);
            qrGenerator.Parameters.Barcode.XDimension.Pixels = 4;
            qrGenerator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.Bytes;
            qrGenerator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "Bytes mode";
            qrGenerator.Save("QrEncodeModeBytes.png", BarCodeImageFormat.Png);

            Console.WriteLine("QR code generated successfully: QrEncodeModeBytes.png");
        }
    }
}
```

## Conclusie

Je hebt nu een complete **barcode generator QR bytes**‑oplossing die ruwe byte‑data codeert en je **QR‑codegrootte kunt aanpassen** via de `XDimension.Pixels`‑eigenschap. Door de pixelgrootte en eventueel het fout‑correctieniveau aan te passen, kun je QR‑codes genereren die voldoen aan de visuele en

## Wat moet je hierna leren?

De volgende tutorials behandelen nauw verwante onderwerpen die voortbouwen op de technieken die in deze gids worden getoond. Elke bron bevat volledige werkende code‑voorbeelden met stapsgewijze uitleg om je te helpen extra API‑functies onder de knie te krijgen en alternatieve implementatie‑benaderingen in je eigen projecten te verkennen.

- [Hoe Aztec Bytes te coderen met Barcode Generator .NET](/barcode/english/net/aztec-barcode-encoding/aztec-bytes-encoding/)
- [Hoe Aspose barcode‑generatie te gebruiken om barcode‑grootte aan te passen in C#](/barcode/english/python-java/general/how-to-use-aspose-barcode-generation-to-customize-barcode-si/)
- [Barcode generator tutorial: barcodes maken en aanpassen](/barcode/english/python-java/general/barcode-generator-tutorial-create-and-customize-barcodes/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}