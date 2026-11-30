---
category: general
date: 2026-11-30
description: Skapa QR‑streckkod i C# och spara den som en PNG‑bild. Lär dig hur du
  genererar QR, genererar mikro‑QR och skapar QR‑bild med Aspose.BarCode.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create QR barcode
- how to generate QR
- generate micro QR
- create QR image
language: sv
lastmod: 2026-11-30
og_description: Skapa QR‑streckkod i C# och spara den som en PNG‑bild. Följ den här
  steg‑för‑steg‑guiden för att lära dig hur du genererar QR, genererar micro‑QR och
  skapar QR‑bild.
og_image_alt: Screenshot of a generated QR barcode saved as a PNG file
og_title: Hur man skapar en QR‑kod och exporterar den som en PNG‑bild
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
title: Hur man skapar en QR‑kod och exporterar den som en PNG‑bild
url: /sv/python-java/general/how-to-create-qr-barcode-and-export-it-as-a-png-image/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hur man skapar QR‑streckkod och exporterar den som en PNG‑bild

Om du behöver **create QR barcode** i en .NET‑applikation visar den här guiden exakt **how to generate QR**‑koder, hur du konfigurerar en **Micro QR**‑version och **create QR image**‑filer som kan användas i rapporter, mobilappar eller tryckt material. Lösningen fungerar med den senaste Aspose.BarCode för .NET (v23.9) och kräver bara några få rader C#‑kod.

Du avslutar den här handledningen med en färdig‑att‑använda PNG‑fil som innehåller en Micro QR (M4) som kodar texten “ASPOSE”. Samma metod fungerar för vilken sträng som helst, vilken QR‑version som helst och vilket stödjande bildformat som helst.

## Förutsättningar

| Krav | Anledning |
|------|-----------|
| .NET 6.0 SDK eller senare | Tillhandahåller runtime för C#‑projekt. |
| Visual Studio 2022 (eller någon IDE som stödjer .NET) | Gör projekt‑skapande och felsökning enklare. |
| Aspose.BarCode för .NET NuGet‑paket | Tillhandahåller `BarcodeGenerator`‑klassen som används i exemplet. |
| Skrivbehörighet till mål‑mappen | Krävs för att `qrGenerator.Save(...)` ska lyckas. |

Du kan lägga till NuGet‑paketet med följande CLI‑kommando:

```bash
dotnet add package Aspose.BarCode
```

> **Pro tip:** Om du arbetar i en CI/CD‑pipeline, fäst paketversionen för att undvika oväntade brytande förändringar.

## Steg 1: Initiera QR‑streckkodsgeneratorn

Den första raden skapar en `BarcodeGenerator`‑instans som vet att den måste producera en QR‑kod (`EncodeTypes.QR`) och att den kodade nyttolasten är strängen `"ASPOSE"`.

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

// Step 1 – create the QR barcode generator with the desired text
BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, "ASPOSE");
```

**Varför detta är viktigt:**  
`EncodeTypes.QR` talar om för biblioteket att använda QR‑symbologi. Om du utelämnade detta argument skulle generatorn falla tillbaka till standard (Code128), och den resulterande bilden skulle inte vara läsbar som en QR‑kod.

## Steg 2: Definiera modulstorlek (pixeldimension)

En QR‑kod består av fyrkantiga moduler. `XDimension`‑egenskapen styr hur många pixlar varje modul upptar. Att sätta den till `4` ger en 4 × 4 pixel‑modul, vilket balanserar läsbarhet på skärm och filstorlek.

```csharp
// Step 2 – adjust the size of each QR module (pixel dimension)
qrGenerator.Parameters.Barcode.XDimension.Pixels = 4;
```

**Varför detta är viktigt:**  
Om modulstorleken är för liten (t.ex. 1 pixel) kan koden bli oläslig på lågupplösta skärmar. Omvänt, en mycket stor modul (t.ex. 10 pixlar) ökar bildstorleken utan att tillföra praktisk nytta.

## Steg 3: Välj den Micro QR‑version du behöver

Micro QR‑koder finns i fyra versioner (M1‑M4). Version M4 kan lagra upp till 35 numeriska tecken eller 21 alfanumeriska tecken, vilket gör den idealisk för korta identifierare. Följande rad tvingar generatorn att använda **Micro QR version M4**.

```csharp
// Step 3 – select the specific Micro QR version (M4) to control data capacity
qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.VersionM4;
```

**Varför detta är viktigt:**  
Utan att explicit ange versionen väljer biblioteket den minsta versionen som rymmer data. För deterministiska layouter — särskilt när du behöver ett känt modulantal för justering med annan grafik — garanterar att specificera `VersionM4` samma dimensioner varje gång.

## Steg 4: Spara streckkoden som en PNG‑bild

Det sista steget skriver den genererade QR‑koden till disk. PNG är förlustfri, vilket bevarar de skarpa kanterna som krävs för pålitlig avläsning.

```csharp
// Step 4 – save the generated QR code as a PNG image
qrGenerator.Save("YOUR_DIRECTORY/QRVersionM4.png", BarCodeImageFormat.Png);
```

> **Important:** Ersätt `YOUR_DIRECTORY` med en absolut eller relativ sökväg som finns på maskinen som kör koden. `Save`‑metoden kommer att kasta ett `DirectoryNotFoundException` om mappen inte finns.

### Förväntat resultat

Efter att programmet har körts hittar du en fil med namnet **QRVersionM4.png** i mål‑mappen. Att öppna den i någon bildvisare visar en ren Micro QR (M4) som kodar ordet “ASPOSE”. Att skanna bilden med en smartphone‑QR‑läsare returnerar samma text.

![QR‑kod genererad av Aspose.BarCode som visar texten “ASPOSE”. Bilden är sparad som en PNG‑fil.](/images/qr-version-m4.png){: .center width="250"}

*Bild‑alt‑text (för SEO & tillgänglighet):* **QR‑streckkod genererad med Aspose.BarCode som visar hur man skapar QR‑streckkod och sparar den som en PNG‑bild**.

## Fullt, körbart exempel

Nedan är en fristående konsolapplikation som samlar alla fyra stegen. Kopiera koden till en ny `Program.cs`‑fil, återställ NuGet‑paketen och kör den.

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

**Förklaring av det fullständiga exemplet**

* `using`‑satserna importerar Aspose.BarCode‑namnutrymmet.
* All konfiguration utförs via `Parameters`‑egenskapen, som grupperar streckkod‑specifika inställningar.
* `Save`‑metoden tar emot två argument: filnamnet (inklusive sökväg) och önskat bildformat (`BarCodeImageFormat.Png`).

Kör programmet så skriver det ut:

```
QR barcode saved to QRVersionM4.png
```

och skapar bildfilen i samma mapp som den körbara filen.

## Hantera vanliga variationer

| Situation | Vad som ska ändras | Anledning |
|-----------|--------------------|-----------|
| **Olika nyttolast** | Ersätt `"ASPOSE"` med någon UTF‑8‑sträng (t.ex. `"https://example.com"`). | QR‑koder kan koda URL:er, kontaktinformation eller någon kort text. |
| **Större QR‑version** | Ställ in `qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.Version7;` (eller någon icke‑Micro‑version). | Behövs när data överskrider kapaciteten för Micro QR. |
| **Högre upplösning** | Öka `XDimension.Pixels` till `6` eller `8`. | Användbart för utskrift på stora ytor där varje modul måste vara tydligt synlig. |
| **Annat bildformat** | Använd `BarCodeImageFormat.Jpeg` eller `BarCodeImageFormat.Bmp`. | JPEG minskar filstorleken för webbbruk, BMP kan krävas av äldre system. |
| **Transparent bakgrund** | Ställ in `qrGenerator.Parameters.Barcode.BackgroundColor = Color.Transparent;`. | Gör det möjligt att placera QR‑koden över färgade UI‑element utan en vit ruta. |

### Särskilda fall att beakta

* **Directory permissions:** Om applikationen körs under ett begränsat service‑konto, säkerställ att mål‑mappen ger skrivbehörighet.
* **Unicode characters:** Aspose.BarCode stödjer UTF‑8, men vissa äldre skannrar kanske inte hanterar vissa skript. Testa med den avsedda skannrar‑hårdvaran.
* **Version‑auto selection:** När du utelämnar `QrVersion`‑inställningen väljer biblioteket den minsta passande versionen. Detta är bekvämt för dynamisk data men gör den slutliga bildstorleken oförutsägbar.

## Bästa praxis för produktionskod

1. **Validate input length** innan du tilldelar den till generatorn. Om strängen överskrider kapaciteten för den valda versionen kastar biblioteket ett undantag.
2. **Wrap the generation in a `try/catch` block** för att visa meningsfulla fel (t.ex. minnesbrist, ogiltig sökväg).
3. **Cache the generator** om du behöver producera många QR‑koder med samma inställningar; endast nyttolast‑strängen behöver ändras.
4. **Dispose of the generator** när du är klar (den implementerar `IDisposable`) för att frigöra inhemska resurser:

   ```csharp
   using (BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, data))
   {
       // configuration and Save calls
   }
   ```

## Slutsats

Du vet nu hur du **create QR barcode**, styr dess storlek, väljer en **Micro QR**‑version och **create QR image**‑filer i C#. Genom att följa de fyra stegen — initiering, modulstorlek, versionsval och sparande — kan du bädda in QR‑koder var din applikation än behöver dem, från e‑postbilagor till skärm‑överlägg.

Nästa steg är att utforska relaterade ämnen såsom **how to generate QR**‑koder med olika felkorrigeringsnivåer, inbäddning av logotyper i QR‑symboler, eller batch‑generering av QR‑bilder från en CSV‑lista. Var och en av dessa bygger på grunderna som behandlats här och kan implementeras med samma Aspose.BarCode‑API.

Känn dig fri att experimentera med större moduler, alternativa format eller dynamiska datakällor. Om du stöter på frågor så erbjuder Aspose.BarCode‑dokumentationen och community‑forum detaljerade exempel och felsökningstips. Lycka till med kodningen!

## Vad bör du lära dig härnäst?

Följande handledningar täcker närbesläktade ämnen som bygger på teknikerna som demonstrerats i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationsmetoder i dina egna projekt.

- [Hur man skapar streckkodbild med Aspose.Barcode – steg‑för‑steg‑guide](/barcode/english/python-java/general/how-to-create-barcode-image-with-aspose-barcode-step-by-step/)
- [Skapa streckkodbild och spara i PNG‑format i C# med Aspose.BarCode](/barcode/english/net/one-dimensional-barcode-types/create-barcode-image-and-save-png-format-in-c/)
- [Hur man skapar micro pdf417‑streckkod och genererar PNG i C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-and-generate-png-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}