---
category: general
date: 2026-12-03
description: Läs streckkod från bild i C# med Aspose.BarCode. Följ den här steg‑för‑steg‑guiden
  för att avkoda Macro PDF417‑streckkoder i .NET.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- read barcode from image c#
- Aspose.BarCode
- Macro PDF417 decoding
- BarCodeReader C#
- C# barcode decoding
language: sv
lastmod: 2026-12-03
og_description: Läs streckkod från bild i C# med Aspose.BarCode. Denna guide visar
  hur du avkodar Macro PDF417‑streckkoder, komplett kod och bästa praxis.
og_image_alt: Screenshot of a C# console app decoding a barcode image
og_title: Läs streckkod från bild i C# – komplett Aspose.BarCode-handledning
schemas:
- author: Aspose
  dateModified: '2026-12-03'
  description: Read barcode from image C# using Aspose.BarCode. Follow this step‑by‑step
    guide to decode Macro PDF417 barcodes in .NET.
  headline: How to read barcode from image C# with Aspose.BarCode
  type: TechArticle
tags:
- barcode
- C#
- Aspose
- image processing
title: Hur man läser streckkod från bild i C# med Aspose.BarCode
url: /sv/net/one-dimensional-barcode-types/how-to-read-barcode-from-image-c-with-aspose-barcode/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hur man läser streckkod från bild C# med Aspose.BarCode

Om du behöver **läsa streckkod från bild C#**, visar den här handledningen en färdig‑till‑körning‑lösning. Du kommer att lära dig hur du laddar en PNG‑fil, anropar Aspose.BarCode `BarCodeReader` och extraherar Macro PDF417‑metadata som många frakt‑ och lagerhanteringssystem förlitar sig på.

Att läsa streckkoder från bilder är en vanlig uppgift inom logistik, detaljhandel och dokumenthantering. I slutet av den här guiden har du en konsolapplikation som skriver ut kodtypen, avkodad text och Macro File ID för varje Macro PDF417‑symbol som hittas i bilden.

## Vad den här handledningen täcker

* Den exakta NuGet‑paketet som krävs för streckkodavkodning.  
* Hur man konfigurerar `BarCodeReader` för **Macro PDF417**‑detektering.  
* Steg‑för‑steg‑kod med inline‑kommentarer som förklarar *varför* varje rad finns.  
* Tips för att hantera flera streckkoder i en enda bild och för felsökning av vanliga problem.  

**Förutsättningar**

* .NET 6.0 SDK eller senare installerad.  
* Grundläggande kunskap om C#‑konsolprojekt.  
* Tillgång till bildfilen som innehåller streckkoden (t.ex. `ExtPDF417Meta.png`).  

Om du redan har dessa saker kan du börja koda direkt.

## Steg 1: Installera Aspose.BarCode‑paketet

Öppna en terminal i din projektmapp och kör:

```bash
dotnet add package Aspose.BarCode
```

Paketet levererar `BarCodeReader`‑klassen och `DecodeType`‑enumerationen som används senare i handledningen. Att installera det en gång gör biblioteket tillgängligt för hela lösningen.

## Steg 2: Skapa en ny konsolapplikation

Skapa ett nytt konsolprojekt så att exemplet förblir isolerat:

```bash
dotnet new console -n BarcodeDemo
cd BarcodeDemo
```

Detta kommando genererar `Program.cs` och en projektfil som som standard riktar sig mot .NET 6.0.

## Steg 3: Lägg till koden för streckkodsläsning

Ersätt innehållet i `Program.cs` med följande kompletta exempel. Varje region är annoterad för att förtydliga dess syfte.

```csharp
using System;
using Aspose.BarCode.BarCodeImage;
using Aspose.BarCode.ReadRecognition;

namespace BarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // -------------------------------------------------
            // 1️⃣ Specify the path to the barcode image.
            // -------------------------------------------------
            // Update this string to point at your own PNG/JPEG/TIFF file.
            string imagePath = "YOUR_DIRECTORY/ExtPDF417Meta.png";

            // -------------------------------------------------
            // 2️⃣ Initialize BarCodeReader for Macro PDF417 barcodes.
            // -------------------------------------------------
            // DecodeType.MacroPdf417 tells the library to look for
            // the extended Macro PDF417 fields (File ID, Segment ID, etc.).
            using (BarCodeReader reader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
            {
                // -------------------------------------------------
                // 3️⃣ Iterate through each detected barcode.
                // -------------------------------------------------
                // The ReadBarCodes method returns an IEnumerable<BarCodeResult>.
                foreach (BarCodeResult result in reader.ReadBarCodes())
                {
                    // Output basic information.
                    Console.WriteLine($"Code Type: {result.CodeTypeName}");
                    Console.WriteLine($"Code Text: {result.CodeText}");

                    // -------------------------------------------------
                    // 4️⃣ Access Macro PDF417 specific metadata.
                    // -------------------------------------------------
                    // The Extended property holds format‑specific data.
                    // For Macro PDF417 we can read the File ID, Segment ID,
                    // and other optional fields.
                    Console.WriteLine($"Macro File ID: {result.Extended.Pdf417.MacroPdf417FileID}");
                    Console.WriteLine($"Macro Segment ID: {result.Extended.Pdf417.MacroPdf417SegmentID}");
                    Console.WriteLine($"Macro Segment Count: {result.Extended.Pdf417.MacroPdf417SegmentCount}");

                    // Add a separator for readability when multiple barcodes exist.
                    Console.WriteLine(new string('-', 40));
                }
            }

            // -------------------------------------------------
            // 5️⃣ Keep the console window open.
            // -------------------------------------------------
            Console.WriteLine("Decoding finished. Press any key to exit.");
            Console.ReadKey();
        }
    }
}
```

### Varför varje del är viktig

* **`DecodeType.MacroPdf417`** – Utan denna flagga skulle läsaren behandla streckkoden som en vanlig PDF417 och ignorera makrofälten.  
* **`result.Extended.Pdf417`** – `Extended`‑objektet exponerar format‑specifika tillägg; för Macro PDF417 tillhandahåller det det filomfattande identifieraren som binder ihop flera segment.  
* **`using` statement** – Säkerställer att inhemska resurser (filhandtag, bildbuffertar) frigörs omedelbart, vilket förhindrar minnesläckor i långvariga tjänster.

## Steg 4: Bygg och kör applikationen

Kompilera projektet:

```bash
dotnet build
```

Kör den:

```bash
dotnet run
```

Förutsatt att bilden innehåller en giltig Macro PDF417‑symbol bör du se en utskrift liknande:

```
Code Type: MacroPdf417
Code Text: https://example.com/invoice/12345
Macro File ID: 42
Macro Segment ID: 1
Macro Segment Count: 3
----------------------------------------
Decoding finished. Press any key to exit.
```

Om ingen streckkod upptäcks, kontrollera att bildsökvägen är korrekt och att streckkoden är tillräckligt tydlig för optisk igenkänning. Att öka bildkontrasten eller konvertera bilden till gråskala förbättrar ofta upptäcktsgraden.

## Steg 5: Hantera flera streckkoder i en bild (valfritt)

Vissa fraktetiketter inbäddar flera Macro PDF417‑symboler sida vid sida. Samma `foreach`‑loop bearbetar redan varje resultat, men du kanske vill samla dem i en lista för senare aggregering:

```csharp
var macroBarcodes = new List<BarCodeResult>();
foreach (BarCodeResult result in reader.ReadBarCodes())
{
    macroBarcodes.Add(result);
}

// Example: concatenate all decoded texts.
string combinedText = string.Join("; ", macroBarcodes.Select(r => r.CodeText));
Console.WriteLine($"Combined Text: {combinedText}");
```

Detta mönster låter dig behandla bilden som en behållare av relaterad data, ett vanligt scenario i batch‑skanningssystem.

## Pro‑tips och vanliga fallgropar

* **Image quality matters** – Aspose.BarCode fungerar bäst med minst 300 dpi. Använd en bildredigerare för att skala upp lågupplösta skanningar innan du matar dem till läsaren.  
* **Specify the correct `DecodeType`** – Om du byter till en standard‑PDF417, ersätt `DecodeType.MacroPdf417` med `DecodeType.Pdf417`. Biblioteket kommer då att ignorera makrofält.  
* **Thread safety** – `BarCodeReader`‑instanser är inte trådsäkra. Skapa en separat läsare per tråd när du avkodar bilder parallellt.  
* **License enforcement** – Gratis utvärderingsläge lägger till ett litet vattenmärke på det avkodade resultatet. Applicera en giltig Aspose‑licens för att ta bort det i produktion.  

## Slutsats

Du vet nu hur du **läser streckkod från bild C#** med Aspose.BarCode, konfigurerar läsaren för Macro PDF417 och extraherar både den mänskligt läsbara texten och makro‑metadata. Den kompletta, körbara koden demonstrerar bästa praxis såsom resursdisponering, detaljerad loggning och valfri hantering av flera streckkoder.

Nästa steg, utforska relaterade ämnen som **C# streckkodavkodning** för QR‑koder, DataMatrix eller Code128 genom att ändra `DecodeType`‑enumerationen. Du kan också integrera denna logik i ASP.NET Core‑API:er för att erbjuda realtids‑streckkodsskanningstjänster för mobilappar eller webbportaler. Lycka till med kodningen!

## Vad bör du lära dig härnäst?

Följande handledningar täcker närbesläktade ämnen som bygger på teknikerna som demonstreras i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationsmetoder i dina egna projekt.

- [Hur man läser macro PDF417 streckkod i C# med Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-read-macro-pdf417-barcode-in-c-with-aspose-barcode/)
- [Hur man avkodar PDF417 streckkoder i C# och läser streckkod bild C#](/barcode/english/net/compact-pdf417-encoding/how-to-decode-pdf417-barcodes-in-c-and-read-barcode-image-c/)
- [Generera PDF417 streckkod bild med Aspose.BarCode i C# – steg‑för‑steg‑guide](/barcode/english/net/compact-pdf417-encoding/how-to-create-barcode-image-with-pdf417-in-c-step-by-step-gu/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}