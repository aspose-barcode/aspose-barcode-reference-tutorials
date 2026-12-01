---
category: general
date: 2026-11-30
description: barcode generator qr bytes tutorial visar hur man kodar rå byte‑data
  och anpassar QR‑kodens storlek med Aspose.BarCode i C#. Lär dig steg för steg.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- barcode generator qr bytes
- customize qr code size
language: sv
lastmod: 2026-11-30
og_description: Barcode Generator QR‑bytes handledning förklarar kodning av råa byte
  och anpassning av QR‑kodens storlek med Aspose.BarCode. Följ det kompletta C#‑exemplet.
og_image_alt: barcode generator QR bytes example showing a generated QR code in C#
og_title: Streckkodsgenerator QR‑bytes i C# – fullständig guide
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
title: Hur man använder streckkodsgeneratorns QR‑bytes i C#
url: /sv/python-java/general/how-to-use-barcode-generator-qr-bytes-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Så använder du barcode generator QR bytes i C#

Om du behöver arbeta med rå byte‑data i en QR‑streckkod låter **barcode generator QR bytes**‑metoden dig koda exakt det du tillhandahåller. Denna handledning guidar dig genom att skapa en QR‑kod från en byte‑array och **anpassa QR‑kodens storlek** i C#.

Du kommer att lära dig hur du förbereder byte‑payloaden, konfigurerar generatorn, justerar modulernas dimensioner och sparar resultatet som en bild. Handledningen förutsätter att du har Aspose.BarCode for .NET‑biblioteket installerat och en grundläggande förståelse för C#‑syntax.

## Vad du behöver

- .NET 6.0 eller senare (koden fungerar även med .NET Framework 4.6+)
- Aspose.BarCode for .NET (NuGet‑paket `Aspose.BarCode`)
- Valfri IDE som stödjer C# (Visual Studio, Rider, VS Code, etc.)

Att ha dessa förutsättningar säkerställer att exemplet kompileras utan ytterligare konfiguration.

## Så använder du barcode generator QR bytes i C#

Nedan finns ett komplett, körbart program som demonstrerar **barcode generator QR bytes**‑arbetsflödet och visar hur du **anpassar QR‑kodens storlek**.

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

### Förklaring av varje steg

1. **Define raw bytes** – `rawBytes`‑arrayen innehåller de exakta byte‑värden du vill att QR‑koden ska representera. Att använda *bytes*‑läget säkerställer att ingen teckenuppsättningskonvertering förändrar datan.

2. **Convert to a string** – Aspose.BarCode förväntar sig en `string`‑indata. `StringBuilder`‑loopen kastar varje byte till ett `char` och bygger strängen utan att ändra de underliggande värdena.

3. **Instantiate `BarcodeGenerator`** – Konstruktorn får `EncodeTypes.QR` för att indikera en QR‑streckkod samt strängen `dataToEncode`.

4. **Customize QR code size** – `XDimension.Pixels` styr hur många pixlar varje QR‑modul upptar. Att öka detta värde gör QR‑koden större och lättare att skanna på lågupplösta skärmar. Standardvärdet är 2 pixlar; att sätta det till 4 pixlar fördubblar den totala storleken.

5. **Set encode mode to Bytes** – `QrEncodeMode.Bytes` talar om för generatorn att behandla indatan som råa bytes snarare än att försöka tolka den som text eller numerisk data.

6. **Add a label** – `TwoDDisplayText` placerar en mänskligt läsbar rubrik under QR‑symbolen, vilket kan vara användbart för felsökning eller användargränssnitt.

7. **Save as PNG** – `Save`‑metoden skriver QR‑koden till en fil. Du kan ändra formatet till `Jpeg`, `Bmp` eller `Svg` genom att använda ett annat `BarCodeImageFormat`‑värde.

#### Förväntat resultat

När programmet körs skapas en fil med namnet **QrEncodeModeBytes.png** i projektets output‑mapp. Bilden innehåller en QR‑kod som, när den skannas, ger den ursprungliga byte‑sekvensen. Rubriken “Bytes mode” visas under symbolen.

![barcode generator QR bytes example](images/qr-example.png){: .align-center alt="barcode generator QR bytes example"}

## Anpassa QR‑kodens storlek med XDimension

Storleken på en QR‑kod bestäms av två faktorer:

| Faktor                         | Hur du justerar                                 |
|--------------------------------|-------------------------------------------------|
| **Module pixel size**          | `qrGenerator.Parameters.Barcode.XDimension.Pixels = <int>` |
| **Overall image dimensions**  | Använd `qrGenerator.Save(..., BarCodeImageFormat.Png, new Size(width, height))` (valfritt) |

Att öka `Pixels` från standard **2** till **4** (som i exemplet) fördubblar bredden och höjden på QR‑matrisen. Om du behöver en QR‑kod som passar ett specifikt utskriftsområde, experimentera med värden mellan **2** och **10**. Större värden förbättrar läsbarheten på skärmar men ökar filstorleken.

**Pro tip:** När du planerar att bädda in QR‑koden i en PDF eller skriva ut den på en etikett, sätt `Pixels` till ett värde som matchar mål‑DPI. För 300 DPI‑utskrift ger en pixelförstorlek på **6** eller **8** vanligtvis skarpa resultat.

## Hantera kantfall och vanliga frågor

- **Vad händer om byte‑arrayen är tom?**  
  Generatorn skapar en QR‑kod som kodar en tom sträng. Skannrar returnerar ingen data, vilket är ett giltigt resultat. Du kan vilja validera indatan innan du skapar streckkoden.

- **Kan jag kombinera bytes med text?**  
  QR‑koder stödjer blandade lägen, men när du sätter `QrEncodeMode.Bytes` behandlar biblioteket hela payloaden som råa bytes. För att blanda, håll läget på `Auto` och låt biblioteket bestämma.

- **Hur ändrar jag felkorrigeringsnivån?**  
  Använd `qrGenerator.Parameters.Barcode.QR.ErrorLevel = QRCorrectionLevel.High;` (eller `Medium`, `Quartile`, `Low`). Högre korrigeringsnivåer ökar motståndskraften mot skador men minskar datakapaciteten.

- **Är PNG‑formatet obligatoriskt?**  
  Nej. Ersätt `BarCodeImageFormat.Png` med `Jpeg`, `Bmp` eller `Svg` beroende på dina efterföljande krav.

## Fullständig källkod

För enkelhetens skull är hela programmet i ett block nedan. Kopiera det till ett nytt konsolprojekt, lägg till Aspose.BarCode NuGet‑paketet och kör.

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

## Slutsats

Du har nu en komplett **barcode generator QR bytes**‑lösning som kodar rå byte‑data och låter dig **anpassa QR‑kodens storlek** via egenskapen `XDimension.Pixels`. Genom att justera pixelförstorleken och eventuellt felkorrigeringsnivån kan du generera QR‑koder som uppfyller både visuella och

## Vad bör du lära dig härnäst?


De följande handledningarna täcker närbesläktade ämnen som bygger vidare på teknikerna som demonstrerats i denna guide. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationsmetoder i dina egna projekt.

- [How to Encode Aztec Bytes Using Barcode Generator .NET](/barcode/english/net/aztec-barcode-encoding/aztec-bytes-encoding/)
- [How to use Aspose barcode generation to customize barcode size in C#](/barcode/english/python-java/general/how-to-use-aspose-barcode-generation-to-customize-barcode-si/)
- [Barcode generator tutorial: create and customize barcodes](/barcode/english/python-java/general/barcode-generator-tutorial-create-and-customize-barcodes/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}