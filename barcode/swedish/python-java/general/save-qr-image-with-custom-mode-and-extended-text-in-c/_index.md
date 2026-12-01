---
category: general
date: 2026-11-30
description: Spara QR-bild i C# genom att ställa in QR-läge, anpassa streckkoden och
  skapa en utökad QR-kod med UTF‑8-text.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- save QR image
- how set QR mode
- how customize QR
- create extended QR code
- how to add UTF8
language: sv
lastmod: 2026-11-30
og_description: Spara QR‑bild i C# genom att ställa in QR‑läge, anpassa streckkoden
  och lägga till UTF‑8‑text för att skapa en utökad QR‑kod.
og_image_alt: Screenshot showing a saved QR image generated with custom mode and extended
  text
og_title: Spara QR-bild med anpassat läge i C#
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Save QR image in C# by setting QR mode, customizing the barcode, and
    creating an extended QR code with UTF‑8 text.
  headline: Save QR image with custom mode and extended text in C#
  type: TechArticle
- description: Save QR image in C# by setting QR mode, customizing the barcode, and
    creating an extended QR code with UTF‑8 text.
  name: Save QR image with custom mode and extended text in C#
  steps:
  - name: Prerequisites
    text: '- .NET 6.0 or later (the sample targets .NET 6) - Aspose.BarCode for .NET
      NuGet package (`Install-Package Aspose.BarCode`) - An IDE or editor of your
      choice (Visual Studio, VS Code, Rider, etc.)'
  - name: Full source code
    text: '```csharp using System; using Aspose.BarCode.Generation; using Aspose.BarCode.Encoding;'
  - name: How to set QR mode for extended codetext
    text: 'The QR specification defines several encoding modes (Numeric, Alphanumeric,
      Byte, Kanji). When you need to mix character sets, you must enable the **ExtendedCodetext**
      mode:'
  - name: How to customize QR appearance
    text: 'Customizing a QR code is more than just changing its size. You can control:'
  - name: Create extended QR code with multiple encodings
    text: 'The `QrExtCodetextBuilder` abstracts the low‑level ECI syntax. Each call
      to `AddECICodetext` creates a segment:'
  - name: How to add UTF‑8 text to a QR code
    text: 'Adding UTF‑8 is a single line:'
  - name: Verify that the image was saved
    text: 'After running the program, you should see a file named `QrEncodeModeExtendedCodetext.png`
      in the execution directory. Opening the file reveals a QR symbol with three
      distinct text blocks encoded inside it. Scanning the code with a modern QR reader
      displays:'
  type: HowTo
tags:
- QR code
- C#
- Aspose.BarCode
- barcode generation
title: Spara QR-bild med anpassat läge och utökad text i C#
url: /sv/python-java/general/save-qr-image-with-custom-mode-and-extended-text-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Spara QR‑bild med anpassat läge och utökad text i C#

Om du behöver **spara QR‑bild** samtidigt som du styr kodningsläget, visar den här guiden exakt hur du gör. Du lär dig hur du ställer in QR‑läge, anpassar streckkodens utseende och skapar en utökad QR‑kod som blandar flera teckenuppsättningar – inklusive UTF‑8‑text.

Att generera en QR‑kod som innehåller olika kodningar är användbart när du vill bädda in flerspråkig data i en enda symbol. Exemplet nedan använder Aspose.BarCode för .NET‑biblioteket, men koncepten gäller för alla QR‑genererings‑API:er som stödjer utökad kodtext.

## Spara QR‑bild – steg‑för‑steg‑guide

Följande avsnitt går igenom varje nödvändig åtgärd. Varje kodsnutt är komplett och klar att köras.

### Förutsättningar

- .NET 6.0 eller senare (exemplet riktar sig mot .NET 6)
- Aspose.BarCode för .NET NuGet‑paket (`Install-Package Aspose.BarCode`)
- En IDE eller editor du föredrar (Visual Studio, VS Code, Rider, osv.)

### Fullständig källkod

```csharp
using System;
using Aspose.BarCode.Generation;
using Aspose.BarCode.Encoding;

namespace QRCodeDemo
{
    class Program
    {
        static void Main()
        {
            // Step 1: Build an extended codetext that mixes several encodings
            QrExtCodetextBuilder qrBuilder = new QrExtCodetextBuilder();

            // Add an ECI segment for Windows‑1251 (Cyrillic) text
            qrBuilder.AddECICodetext(ECIEncodings.Win1251, "Aspose");

            // Add an ECI segment for UTF‑8 text – this answers the “how to add UTF8” question
            qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");

            // Add an ECI segment for UTF‑16BE text
            qrBuilder.AddECICodetext(ECIEncodings.UTF16BE, "を行く");

            // Append plain (non‑ECI) text at the end of the QR code
            qrBuilder.AddPlainCodetext("!!!");

            // Step 2: Create a QR barcode generator using the extended codetext
            BarcodeGenerator generator = new BarcodeGenerator(
                EncodeTypes.QR,
                qrBuilder.GetExtendedCodetext()
            );

            // Step 3: Configure the QR mode – this shows “how set QR mode”
            generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ExtendedCodetext;

            // Step 4: Customize visual appearance – this demonstrates “how customize QR”
            generator.Parameters.Barcode.XDimension.Pixels = 4; // size of a single module
            generator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "ExtendedCodetext mode";

            // Step 5: Save the generated QR code image – the core “save QR image” operation
            string outputPath = "QrEncodeModeExtendedCodetext.png";
            generator.Save(outputPath, BarCodeImageFormat.Png);

            Console.WriteLine($"QR code saved to {outputPath}");
        }
    }
}
```

**Vad programmet gör**

1. **Skapa en builder för utökad QR‑kodtext** – `QrExtCodetextBuilder` låter dig sammanfoga flera ECI‑segment (Extended Channel Interpretations).
2. **Lägg till ECIs** för Windows‑1251, UTF‑8 och UTF‑16BE, vilket visar exakt **hur man lägger till UTF8**‑text tillsammans med andra kodningar.
3. **Lägg till vanlig text** (`"!!!"`) som inte kräver en ECI‑markör.
4. **Instansiera `BarcodeGenerator`** med `EncodeTypes.QR` och den kombinerade kodtexten.
5. **Ställ in QR‑kodningsläget** till `ExtendedCodetext`, vilket svarar på **hur man sätter QR‑läge**.
6. **Anpassa streckkoden** – pixelstorlek och mänskligt läsbar displaytext illustrerar **hur man anpassar QR**.
7. **Spara QR‑bilden** som en PNG‑fil, vilket uppfyller huvudmålet **spara QR‑bild**.

### Hur man ställer in QR‑läge för utökad kodtext

QR‑specifikationen definierar flera kodningslägen (Numeric, Alphanumeric, Byte, Kanji). När du behöver blanda teckenuppsättningar måste du aktivera **ExtendedCodetext**‑läget:

```csharp
generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ExtendedCodetext;
```

Genom att sätta denna egenskap talar du om för generatorn att respektera de ECI‑markörer du lagt till med `QrExtCodetextBuilder`. Utan detta läge skulle biblioteket behandla hela strängen som en enda byte‑sekvens och förlora den avsedda flerspråkiga layouten.

### Hur man anpassar QR‑utseendet

Att anpassa en QR‑kod är mer än att bara ändra storleken. Du kan styra:

| Egenskap                              | Effekt |
|---------------------------------------|--------|
| `XDimension.Pixels`                   | Bredden på en enskild QR‑modul (pixel) |
| `CodeTextParameters.TwoDDisplayText` | Text som visas under QR‑symbolen |
| `BarCodeColor` (valfritt)            | Förgrundsfärg på strecken |
| `BackgroundColor` (valfritt)         | Bakgrundsfärg |

Exempel från koden:

```csharp
generator.Parameters.Barcode.XDimension.Pixels = 4;
generator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "ExtendedCodetext mode";
```

Dessa inställningar ger dig en QR‑kod som både är skannbar och estetiskt anpassad till ditt UI.

### Skapa utökad QR‑kod med flera kodningar

`QrExtCodetextBuilder` abstraherar den lågnivå‑ECI‑syntaksen. Varje anrop till `AddECICodetext` skapar ett segment:

```csharp
qrBuilder.AddECICodetext(ECIEncodings.Win1251, "Aspose");
qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");
qrBuilder.AddECICodetext(ECIEncodings.UTF16BE, "を行く");
```

- **Win1251** – användbart för kyrilliska skript.
- **UTF‑8** – täcker de flesta moderna språk, vilket är anledningen till att du ofta frågar **hur man lägger till UTF8**.
- **UTF‑16BE** – krävs för vissa östasiatiska tecken.

När `GetExtendedCodetext()` anropas returnerar buildern en enda sträng som innehåller de korrekta ECI‑markörerna. QR‑generatorn inbäddar sedan varje segment exakt som du definierat.

### Hur man lägger till UTF‑8‑text i en QR‑kod

Att lägga till UTF‑8 är en enda rad:

```csharp
qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");
```

Eftersom QR‑generatorn redan är i **ExtendedCodetext**‑läge, kodas UTF‑8‑segmentet med rätt ECI‑identifierare (26). Detta säkerställer att skannrar som förstår ECIs avkodar texten korrekt.

### Verifiera att bilden sparades

Efter att programmet har körts bör du se en fil med namnet `QrEncodeModeExtendedCodetext.png` i körkatalogen. När du öppnar filen visas en QR‑symbol med tre distinkta textblock kodade i den. Skannar du koden med en modern QR‑läsare visas:

```
Aspose
常に先
を行く!!!
```

Om filen saknas, dubbelkolla att applikationen har skrivrättigheter till mål‑mappen.

## Vanliga fallgropar och pro‑tips

- **Glöm inte att sätta `QrEncodeMode`** – utan detta ignoreras ECI‑markörerna och QR‑koden blir en vanlig byte‑ström.
- **Pixelstorlek spelar roll** – ett värde under 2 px kan göra symbolen oläslig på lågupplösta skärmar.
- **UTF‑8 vs UTF‑16** – välj UTF‑8 om du inte har ett specifikt krav på UTF‑16, eftersom UTF‑8 ger en mindre QR‑symbol.
- **Testning** – testa alltid den genererade QR‑koden med minst två olika skanner‑appar (t.ex. Android Camera, ZXing) för att bekräfta att alla ECI‑segment tolkas korrekt.

## Slutsats

Du vet nu hur du **sparar QR‑bild** samtidigt som du styr QR‑läget, anpassar visuella egenskaper och bygger en **utökad QR‑kod** som blandar flera teckenkodningar – inklusive **hur man lägger till UTF8**‑text. Det kompletta exemplet demonstrerar varje steg från att bygga den utökade kodtexten till att spara den slutgiltiga PNG‑filen.

Härifrån kan du utforska:

- Lägga till felkorrigeringsnivåer (`generator.Parameters.Barcode.QR.ErrorLevel`)
- Inbädda logotyper eller bilder i QR‑symbolen
- Generera andra 2‑D‑streckkoder (DataMatrix, Aztec) med liknande utökade‑text‑tekniker

Känn dig fri att experimentera med olika ECIs, modul‑storlekar och färger för att matcha ditt programs varumärke. Lycka till med kodandet!

## Vad bör du lära dig härnäst?

De följande handledningarna täcker närbesläktade ämnen som bygger vidare på teknikerna som demonstrerats i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationsmetoder i dina egna projekt.

- [How to save barcode as an image – complete C# guide](/barcode/english/net/compact-pdf417-encoding/how-to-save-barcode-as-an-image-complete-c-guide/)
- [Create barcode image and save PNG format in C# with Aspose.BarCode](/barcode/english/net/one-dimensional-barcode-types/create-barcode-image-and-save-png-format-in-c/)
- [How to Generate QR Code Image in Python with Aspose.Barcode – Full Guide](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}