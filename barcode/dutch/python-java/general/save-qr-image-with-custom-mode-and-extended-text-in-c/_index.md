---
category: general
date: 2026-11-30
description: QR-afbeelding opslaan in C# door de QR-modus in te stellen, de barcode
  aan te passen en een uitgebreide QR-code met UTF‑8‑tekst te maken.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- save QR image
- how set QR mode
- how customize QR
- create extended QR code
- how to add UTF8
language: nl
lastmod: 2026-11-30
og_description: QR-afbeelding opslaan in C# door QR-modus in te stellen, de barcode
  aan te passen en UTF‑8-tekst toe te voegen om een uitgebreide QR-code te maken.
og_image_alt: Screenshot showing a saved QR image generated with custom mode and extended
  text
og_title: QR-afbeelding opslaan met aangepaste modus in C#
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
title: QR-afbeelding opslaan met aangepaste modus en uitgebreide tekst in C#
url: /nl/python-java/general/save-qr-image-with-custom-mode-and-extended-text-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# QR-afbeelding opslaan met aangepaste modus en uitgebreide tekst in C#

Als je **QR-afbeelding wilt opslaan** terwijl je de coderingsmodus beheert, laat deze gids je precies zien hoe je dat doet. Je leert hoe je de QR-modus instelt, het uiterlijk van de barcode aanpast, en een uitgebreide QR-code maakt die verschillende tekensets combineert — inclusief UTF‑8-tekst.

Het genereren van een QR-code die verschillende coderingen bevat is handig wanneer je meertalige gegevens in één symbool wilt opnemen. Het onderstaande voorbeeld maakt gebruik van de Aspose.BarCode for .NET-bibliotheek, maar de concepten zijn toepasbaar op elke QR‑generatie‑API die uitgebreide codetekst ondersteunt.

## QR-afbeelding opslaan – stapsgewijze handleiding

De volgende secties leiden je door elke vereiste handeling. Elk codefragment is compleet en klaar om uit te voeren.

### Vereisten

- .NET 6.0 of later (het voorbeeld richt zich op .NET 6)
- Aspose.BarCode for .NET NuGet‑pakket (`Install-Package Aspose.BarCode`)
- Een IDE of editor naar keuze (Visual Studio, VS Code, Rider, etc.)

### Volledige broncode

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

**Wat het programma doet**

1. Maak een builder voor uitgebreide QR‑codetekst – de `QrExtCodetextBuilder` stelt je in staat meerdere ECI (Extended Channel Interpretations) segmenten te concateneren.
2. Voeg ECIs toe voor Windows‑1251, UTF‑8 en UTF‑16BE, waarmee precies wordt getoond **hoe UTF8‑tekst** toe te voegen naast andere coderingen.
3. Voeg platte tekst toe (`"!!!"`) die geen ECI‑markering nodig heeft.
4. Instantieer `BarcodeGenerator` met `EncodeTypes.QR` en de gecombineerde codetekst.
5. Stel de QR‑coderingsmodus in op `ExtendedCodetext`, waarmee **hoe QR-modus in te stellen** wordt beantwoord.
6. Pas de barcode aan – pixelgrootte en mens‑leesbare weergavetekst illustreren **hoe QR aan te passen**.
7. Sla de QR‑afbeelding op als een PNG‑bestand, waarmee het primaire doel van **QR-afbeelding opslaan** wordt bereikt.

### Hoe QR-modus in te stellen voor uitgebreide codetekst

De QR-specificatie definieert verschillende coderingsmodi (Numeric, Alphanumeric, Byte, Kanji). Wanneer je tekensets wilt combineren, moet je de **ExtendedCodetext**‑modus inschakelen:

```csharp
generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ExtendedCodetext;
```

Door deze eigenschap in te stellen, wordt de generator verteld de ECI‑markeringen die je met `QrExtCodetextBuilder` hebt toegevoegd te respecteren. Zonder deze modus zou de bibliotheek de hele tekenreeks behandelen als één byte‑reeks, waardoor de beoogde meertalige lay-out verloren gaat.

### Hoe QR‑uiterlijk aan te passen

Het aanpassen van een QR-code is meer dan alleen de grootte wijzigen. Je kunt het volgende regelen:

| Eigenschap                              | Effect |
|---------------------------------------|--------|
| `XDimension.Pixels`                   | Width of a single QR module (pixel) |
| `CodeTextParameters.TwoDDisplayText` | Text shown under the QR symbol |
| `BarCodeColor` (optional)            | Foreground color of the bars |
| `BackgroundColor` (optional)         | Background fill color |

Voorbeeld uit de code:

```csharp
generator.Parameters.Barcode.XDimension.Pixels = 4;
generator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "ExtendedCodetext mode";
```

Deze instellingen geven je een QR-code die zowel scanbaar als esthetisch passend bij je UI is.

### Maak een uitgebreide QR-code met meerdere coderingen

De `QrExtCodetextBuilder` abstraheert de low‑level ECI‑syntaxis. Elke aanroep van `AddECICodetext` maakt een segment:

```csharp
qrBuilder.AddECICodetext(ECIEncodings.Win1251, "Aspose");
qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");
qrBuilder.AddECICodetext(ECIEncodings.UTF16BE, "を行く");
```

- **Win1251** – nuttig voor Cyrillische scripts.
- **UTF‑8** – dekt de meeste moderne talen, daarom vraag je vaak **hoe UTF8 toe te voegen**.
- **UTF‑16BE** – vereist voor bepaalde Oost‑Aziatische tekens.

Wanneer `GetExtendedCodetext()` wordt aangeroepen, retourneert de builder een enkele tekenreeks die de juiste ECI‑markeringen bevat. De QR-generator voegt vervolgens elk segment precies in zoals jij het hebt gedefinieerd.

### Hoe UTF‑8‑tekst toe te voegen aan een QR-code

UTF‑8 toevoegen is één regel:

```csharp
qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");
```

Omdat de QR-generator al in **ExtendedCodetext**‑modus staat, wordt het UTF‑8‑segment gecodeerd met de juiste ECI‑identifier (26). Dit zorgt ervoor dat scanners die ECIs begrijpen de tekst correct decoderen.

### Verifiëren dat de afbeelding is opgeslagen

Na het uitvoeren van het programma zou je een bestand met de naam `QrEncodeModeExtendedCodetext.png` in de uitvoermap moeten zien. Het openen van het bestand onthult een QR-symbool met drie afzonderlijke tekstblokken die erin gecodeerd zijn. Het scannen van de code met een moderne QR-lezer toont:

```
Aspose
常に先
を行く!!!
```

Als het bestand ontbreekt, controleer dan dubbel of de applicatie schrijfrechten heeft voor de doelmap.

## Veelvoorkomende valkuilen en pro‑tips

- **Vergeet niet `QrEncodeMode` in te stellen** – zonder dit worden de ECI‑markeringen genegeerd en wordt de QR een gewone byte‑stroom.
- **Pixelgrootte is belangrijk** – een waarde lager dan 2 px kan het symbool onleesbaar maken op schermen met lage resolutie.
- **UTF‑8 vs UTF‑16** – kies UTF‑8 tenzij je een specifieke eis hebt voor UTF‑16, omdat UTF‑8 een kleiner QR-symbool oplevert.
- **Testen** – test de gegenereerde QR-code altijd met ten minste twee verschillende scanner‑apps (bijv. Android Camera, ZXing) om te bevestigen dat alle ECI‑segmenten correct worden geïnterpreteerd.

## Conclusie

Je weet nu hoe je **QR-afbeelding kunt opslaan** terwijl je de QR-modus beheert, visuele eigenschappen aanpast, en een **uitgebreide QR-code** bouwt die verschillende tekencoderingen combineert — inclusief **hoe UTF8‑tekst toe te voegen**. Het volledige voorbeeld toont elke stap, van het bouwen van de uitgebreide codetekst tot het opslaan van het uiteindelijke PNG‑bestand.

Vanaf hier kun je verder verkennen:

- Toevoegen van foutcorrectieniveaus (`generator.Parameters.Barcode.QR.ErrorLevel`)
- Logos of afbeeldingen in het QR-symbool insluiten
- Andere 2‑D‑barcodes genereren (DataMatrix, Aztec) met vergelijkbare uitgebreide‑teksttechnieken

Voel je vrij om te experimenteren met verschillende ECIs, modulegroottes en kleuren om aan te sluiten bij de branding van je applicatie. Veel plezier met coderen!

## Wat moet je hierna leren?

De volgende tutorials behandelen nauw verwante onderwerpen die voortbouwen op de technieken die in deze gids worden getoond. Elke bron bevat volledige werkende code‑voorbeelden met stapsgewijze uitleg om je te helpen extra API‑functies onder de knie te krijgen en alternatieve implementatie‑benaderingen in je eigen projecten te verkennen.

- [Hoe barcode op te slaan als afbeelding – volledige C#‑gids](/barcode/english/net/compact-pdf417-encoding/how-to-save-barcode-as-an-image-complete-c-guide/)
- [Barcode‑afbeelding maken en PNG‑formaat opslaan in C# met Aspose.BarCode](/barcode/english/net/one-dimensional-barcode-types/create-barcode-image-and-save-png-format-in-c/)
- [Hoe QR‑code‑afbeelding te genereren in Python met Aspose.Barcode – volledige gids](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}