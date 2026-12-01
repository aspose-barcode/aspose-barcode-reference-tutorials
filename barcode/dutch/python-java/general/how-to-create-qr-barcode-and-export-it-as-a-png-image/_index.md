---
category: general
date: 2026-11-30
description: Maak een QR‑barcode in C# en sla deze op als een PNG‑afbeelding. Leer
  hoe je een QR genereert, een micro‑QR genereert en een QR‑afbeelding maakt met Aspose.BarCode.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create QR barcode
- how to generate QR
- generate micro QR
- create QR image
language: nl
lastmod: 2026-11-30
og_description: Maak een QR‑barcode in C# en sla deze op als PNG‑afbeelding. Volg
  deze stap‑voor‑stap‑gids om te leren hoe je een QR genereert, een micro‑QR genereert
  en een QR‑afbeelding maakt.
og_image_alt: Screenshot of a generated QR barcode saved as a PNG file
og_title: Hoe maak je een QR‑barcode en exporteer je deze als PNG‑afbeelding
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Create QR barcode in C# and save it as a PNG image. Learn how to generate
    QR, generate micro QR, and create QR image with Aspose.BarCode.
  headline: How to create QR barcode and export it as a PNG image
  type: TechArticle
- description: Create QR barcode in C# and save it as a PNG image. Learn how to generate
    QR, generate micro QR, and create QR image with Aspose.BarCode.
  name: How to create QR barcode and export it as a PNG image
  steps:
  - name: '**Validate input length** before assigning it to the generator. If the
      string exceeds the capacity of the chosen version, the library throws an exception.'
    text: '**Validate input length** before assigning it to the generator. If the
      string exceeds the capacity of the chosen version, the library throws an exception.'
  - name: '**Wrap the generation in a `try/catch` block** to surface meaningful errors
      (e.g., out‑of‑memory, invalid path).'
    text: '**Wrap the generation in a `try/catch` block** to surface meaningful errors
      (e.g., out‑of‑memory, invalid path).'
  - name: '**Cache the generator** if you need to produce many QR codes with the same
      settings; only the payload string needs to change.'
    text: '**Cache the generator** if you need to produce many QR codes with the same
      settings; only the payload string needs to change.'
  - name: '**Dispose of the generator** when done (it implements `IDisposable`) to
      free native resources:'
    text: '**Dispose of the generator** when done (it implements `IDisposable`) to
      free native resources:'
  type: HowTo
tags:
- QR code
- C#
- Aspose.BarCode
- barcode generation
title: Hoe een QR-code te maken en deze als PNG-afbeelding te exporteren
url: /nl/python-java/general/how-to-create-qr-barcode-and-export-it-as-a-png-image/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hoe QR‑barcode te maken en exporteren als PNG‑afbeelding

Als je een **QR‑barcode** moet maken in een .NET‑applicatie, laat deze gids je precies zien **hoe QR‑codes** te genereren, een **Micro QR**‑versie te configureren, en **QR‑afbeeldings**‑bestanden te maken die kunnen worden gebruikt in rapporten, mobiele apps of gedrukte materialen. De oplossing werkt met de nieuwste Aspose.BarCode for .NET (v23.9) en vereist slechts een paar regels C#‑code.

Je voltooit deze tutorial met een kant‑klaar PNG‑bestand dat een Micro QR (M4) bevat met de tekst “ASPOSE”. dezelfde aanpak werkt voor elke string, elke QR‑versie en elk ondersteund afbeeldingsformaat.

## Vereisten

| Vereiste | Reden |
|----------|-------|
| .NET 6.0 SDK of later | Biedt de runtime voor C#‑projecten. |
| Visual Studio 2022 (of een IDE die .NET ondersteunt) | Maakt het aanmaken en debuggen van projecten gemakkelijker. |
| Aspose.BarCode for .NET NuGet package | Levert de `BarcodeGenerator`‑klasse die in het voorbeeld wordt gebruikt. |
| Schrijfrechten voor de doelmap | Vereist om `qrGenerator.Save(...)` te laten slagen. |

Je kunt het NuGet‑pakket toevoegen met de volgende CLI‑opdracht:

```bash
dotnet add package Aspose.BarCode
```

> **Pro tip:** Als je werkt in een CI/CD‑pipeline, pin dan de pakketversie om onverwachte brekende wijzigingen te voorkomen.

## Stap 1: Initialiseer de QR‑barcode‑generator

De eerste regel maakt een `BarcodeGenerator`‑instantie aan die weet dat hij een QR‑code moet produceren (`EncodeTypes.QR`) en dat de gecodeerde payload de string "ASPOSE" is.

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

// Step 1 – create the QR barcode generator with the desired text
BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, "ASPOSE");
```

**Waarom dit belangrijk is:**  
`EncodeTypes.QR` vertelt de bibliotheek om de QR‑symbologie te gebruiken. Als je dit argument wegliet, valt de generator terug op de standaard (Code128), en zou de resulterende afbeelding niet scanbaar zijn als een QR‑code.

## Stap 2: Definieer de modulegrootte (pixelafmeting)

Een QR‑code bestaat uit vierkante modules. De eigenschap `XDimension` bepaalt hoeveel pixels elke module inneemt. Instellen op `4` levert een 4 × 4 pixel‑module op, wat een balans biedt tussen leesbaarheid op het scherm en bestandsgrootte.

```csharp
// Step 2 – adjust the size of each QR module (pixel dimension)
qrGenerator.Parameters.Barcode.XDimension.Pixels = 4;
```

**Waarom dit belangrijk is:**  
Als de modulegrootte te klein is (bijv. 1 pixel), kan de code onleesbaar worden op laag‑resolutie‑schermen. Omgekeerd vergroot een zeer grote module (bijv. 10 pixels) de afbeeldingsgrootte zonder praktisch voordeel toe te voegen.

## Stap 3: Kies de Micro QR‑versie die je nodig hebt

Micro QR‑codes komen in vier versies (M1‑M4). Versie M4 kan tot 35 numerieke tekens of 21 alfanumerieke tekens opslaan, waardoor het ideaal is voor korte identifiers. De volgende regel dwingt de generator om **Micro QR‑versie M4** te gebruiken.

```csharp
// Step 3 – select the specific Micro QR version (M4) to control data capacity
qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.VersionM4;
```

**Waarom dit belangrijk is:**  
Zonder de versie expliciet in te stellen, kiest de bibliotheek de kleinste versie die past bij de data. Voor deterministische lay-outs — vooral wanneer je een bekend aantal modules nodig hebt voor uitlijning met andere grafische elementen — garandeert het specificeren van `VersionM4` elke keer dezelfde afmetingen.

## Stap 4: Sla de barcode op als PNG‑afbeelding

De laatste stap schrijft de gegenereerde QR‑code naar schijf. PNG is verliesvrij, waardoor de scherpe randen behouden blijven die nodig zijn voor betrouwbaar scannen.

```csharp
// Step 4 – save the generated QR code as a PNG image
qrGenerator.Save("YOUR_DIRECTORY/QRVersionM4.png", BarCodeImageFormat.Png);
```

> **Belangrijk:** Vervang `YOUR_DIRECTORY` door een absoluut of relatief pad dat bestaat op de machine waarop de code wordt uitgevoerd. De `Save`‑methode zal een `DirectoryNotFoundException` werpen als de map niet bestaat.

### Verwachte output

Na het uitvoeren van het programma vind je een bestand met de naam **QRVersionM4.png** in de doelmap. Het openen in een willekeurige afbeeldingsviewer toont een nette Micro QR (M4) die het woord “ASPOSE” codeert. Het scannen van de afbeelding met een smartphone‑QR‑lezer geeft dezelfde tekst terug.

![QR‑code gegenereerd door Aspose.BarCode met de tekst “ASPOSE”. De afbeelding is opgeslagen als PNG‑bestand.](/images/qr-version-m4.png){: .center width="250"}

*Afbeeldings‑alt‑tekst (voor SEO & toegankelijkheid):* **QR‑barcode gegenereerd met Aspose.BarCode die laat zien hoe je een QR‑barcode maakt en opslaat als PNG‑afbeelding**.

## Volledig, uitvoerbaar voorbeeld

Hieronder staat een zelfstandige console‑applicatie die alle vier stappen combineert. Kopieer de code naar een nieuw `Program.cs`‑bestand, herstel de NuGet‑pakketten en voer het uit.

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

namespace QrBarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // 1️⃣ Create the QR barcode generator with the desired text
            BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, "ASPOSE");

            // 2️⃣ Adjust the size of each QR module (pixel dimension)
            qrGenerator.Parameters.Barcode.XDimension.Pixels = 4;

            // 3️⃣ Select the specific Micro QR version (M4) to control data capacity
            qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.VersionM4;

            // 4️⃣ Save the generated QR code as a PNG image
            string outputPath = "QRVersionM4.png";
            qrGenerator.Save(outputPath, BarCodeImageFormat.Png);

            Console.WriteLine($"QR barcode saved to {outputPath}");
        }
    }
}
```

**Uitleg van het volledige voorbeeld**

* De `using`‑instructies importeren de Aspose.BarCode‑namespace.
* Alle configuratie wordt uitgevoerd via de eigenschap `Parameters`, die barcode‑specifieke instellingen groepeert.
* De `Save`‑methode ontvangt twee argumenten: de bestandsnaam (inclusief pad) en het gewenste afbeeldingsformaat (`BarCodeImageFormat.Png`).

Het uitvoeren van het programma geeft het volgende weer:

```
QR barcode saved to QRVersionM4.png
```

en maakt het afbeeldingsbestand aan in dezelfde map als het uitvoerbare bestand.

## Veelvoorkomende variaties behandelen

| Situatie | Wat te wijzigen | Reden |
|----------|----------------|-------|
| **Andere payload** | Vervang `"ASPOSE"` door een willekeurige UTF‑8‑string (bijv. `"https://example.com"`). | QR‑codes kunnen URL’s, contactinfo of elke korte tekst coderen. |
| **Grotere QR‑versie** | Stel `qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.Version7;` in (of een andere niet‑Micro versie). | Nodig wanneer de data de capaciteit van Micro QR overschrijdt. |
| **Hogere resolutie** | Verhoog `XDimension.Pixels` naar `6` of `8`. | Handig voor afdrukken op grote oppervlakken waar elke module duidelijk zichtbaar moet zijn. |
| **Ander afbeeldingsformaat** | Gebruik `BarCodeImageFormat.Jpeg` of `BarCodeImageFormat.Bmp`. | JPEG verkleint de bestandsgrootte voor webgebruik, BMP kan vereist zijn door legacy‑systemen. |
| **Transparante achtergrond** | Stel `qrGenerator.Parameters.Barcode.BackgroundColor = Color.Transparent;` in. | Maakt het mogelijk de QR‑code over gekleurde UI‑elementen te plaatsen zonder een witte doos. |

### Overwegingen voor randgevallen

* **Map‑rechten:** Als de applicatie draait onder een beperkt service‑account, zorg ervoor dat de doelmap schrijfrechten heeft.
* **Unicode‑tekens:** Aspose.BarCode ondersteunt UTF‑8, maar sommige oudere scanners kunnen bepaalde scripts niet verwerken. Test met de beoogde scanner‑hardware.
* **Versie‑auto‑selectie:** Wanneer je de `QrVersion`‑instelling weglaten, kiest de bibliotheek de kleinste passende versie. Dit is handig voor dynamische data, maar maakt de uiteindelijke afbeeldingsgrootte onvoorspelbaar.

## Best practices voor productiecodel

1. **Valideer de invoerlengte** voordat je deze aan de generator toewijst. Als de string de capaciteit van de gekozen versie overschrijdt, gooit de bibliotheek een uitzondering.
2. **Plaats de generatie in een `try/catch`‑blok** om betekenisvolle fouten (bijv. out‑of‑memory, ongeldig pad) zichtbaar te maken.
3. **Cache de generator** als je veel QR‑codes moet produceren met dezelfde instellingen; alleen de payload‑string hoeft te veranderen.
4. **Dispose de generator** wanneer deze niet meer nodig is (hij implementeert `IDisposable`) om native resources vrij te geven:

   ```csharp
   using (BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, data))
   {
       // configuration and Save calls
   }
   ```

## Conclusie

Je weet nu hoe je **QR‑barcode** kunt **maken**, de grootte kunt regelen, een **Micro QR**‑versie kunt selecteren, en **QR‑afbeeldings**‑bestanden kunt creëren in C#. Door de vier stappen te volgen — initialisatie, module‑grootte, versie‑selectie en opslaan — kun je QR‑codes overal in je applicatie embedden, van e‑mailbijlagen tot overlay‑op‑scherm.

Vervolgens kun je gerelateerde onderwerpen verkennen, zoals **hoe QR‑codes** te genereren met verschillende foutcorrectieniveaus, logo's in QR‑symbolen te embedden, of QR‑afbeeldingen in batch te genereren vanuit een CSV‑lijst. Elk van deze bouwt voort op de hier behandelde basisprincipes en kan worden geïmplementeerd met dezelfde Aspose.BarCode‑API.

Voel je vrij om te experimenteren met grotere modules, alternatieve formaten of dynamische gegevensbronnen. Als je vragen hebt, bieden de Aspose.BarCode‑documentatie en community‑forums gedetailleerde voorbeelden en tips voor probleemoplossing. Veel plezier met coderen!

## Wat moet je hierna leren?

De volgende tutorials behandelen nauw verwante onderwerpen die voortbouwen op de technieken die in deze gids worden gedemonstreerd. Elke bron bevat volledige werkende code‑voorbeelden met stapsgewijze uitleg om je te helpen extra API‑functies onder de knie te krijgen en alternatieve implementatie‑benaderingen in je eigen projecten te verkennen.

- [Hoe een barcode‑afbeelding te maken met Aspose.Barcode – stap‑voor‑stap gids](/barcode/english/python-java/general/how-to-create-barcode-image-with-aspose-barcode-step-by-step/)
- [Barcode‑afbeelding maken en PNG‑formaat opslaan in C# met Aspose.BarCode](/barcode/english/net/one-dimensional-barcode-types/create-barcode-image-and-save-png-format-in-c/)
- [Hoe een micro pdf417‑barcode te maken en PNG te genereren in C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-and-generate-png-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}