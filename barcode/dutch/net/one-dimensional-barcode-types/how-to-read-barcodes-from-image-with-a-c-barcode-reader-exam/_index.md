---
category: general
date: 2026-12-22
description: Leer hoe je barcodes uit een afbeelding kunt lezen in C# met een volledig
  barcode‑lezer‑voorbeeld dat Macro PDF417‑velden verwerkt.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- read barcodes from image
- c# barcode reader example
- macro pdf417 decoding
- barcode processing C#
- Aspose.BarCode tutorial
language: nl
lastmod: 2026-12-22
og_description: Lees barcodes van een afbeelding met C# met een volledig barcode‑lezer
  voorbeeld. Volg de stapsgewijze handleiding om Macro PDF417 te decoderen en toegang
  te krijgen tot uitgebreide velden.
og_image_alt: Screenshot showing C# console output after reading barcodes from an
  image
og_title: Lees barcodes uit een afbeelding in C# – compleet voorbeeld van barcodelezer
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Learn how to read barcodes from image in C# using a complete barcode
    reader example that handles Macro PDF417 fields.
  headline: How to read barcodes from image with a C# barcode reader example
  type: TechArticle
tags:
- barcode
- C#
- image processing
title: Hoe barcodes uit een afbeelding lezen met een C# barcodelezer voorbeeld
url: /nl/net/one-dimensional-barcode-types/how-to-read-barcodes-from-image-with-a-c-barcode-reader-exam/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hoe barcodes uit afbeelding lezen met een C# barcode lezer voorbeeld

Als je **barcodes uit een afbeelding** moet lezen in een .NET‑applicatie, laat deze gids je een kant‑klaar C# barcode lezer voorbeeld zien. Aan het einde van de tutorial heb je een console‑programma dat een Macro PDF417‑barcode decodeert, de basisgegevens afdrukt en de uitgebreide Macro PDF417‑velden extraheert.

Barcodes uit een afbeelding lezen is een veelvoorkomende eis voor voorraadbeheersystemen, documentdigitalisering en mobiele scan‑apps. De hier getoonde aanpak werkt met elk afbeeldingsbestand dat door de barcode‑bibliotheek wordt ondersteund en kan worden aangepast aan andere barcode‑symbologieën.

## Vereisten

* .NET 6 SDK of later geïnstalleerd (de code compileert ook met .NET Framework 4.7.2+)
* Een C# ontwikkelomgeving zoals Visual Studio 2022, Visual Studio Code, of Rider
* Het **Aspose.BarCode for .NET** NuGet‑pakket (biedt de klassen `BarCodeReader`, `DecodeType` en `BarCodeResult`)
* Een afbeeldingsbestand dat een Macro PDF417‑barcode bevat (bijv. `MacroPdf417.png`)

Voeg de bibliotheek toe aan je project met de volgende opdracht:

```bash
dotnet add package Aspose.BarCode
```

## Barcodes uit afbeelding lezen – de lezer instellen

Maak een nieuw console‑project aan en verwijs naar de barcode‑bibliotheek.

```bash
dotnet new console -n BarcodeReaderDemo
cd BarcodeReaderDemo
dotnet add package Aspose.BarCode
```

Open `Program.cs` en voeg de vereiste `using`‑directieven toe:

```csharp
using System;
using Aspose.BarCode.BarCodeRecognition;
```

Deze namespaces maken de `BarCodeReader`, `DecodeType` en result‑klassen beschikbaar die je zult gebruiken.

## Stap 1: Initialiseert de C# barcode lezer voor een Macro PDF417‑afbeelding

Maak een `BarCodeReader`‑instantie die naar het afbeeldingsbestand wijst en de bibliotheek vertelt naar welke symbologie gezocht moet worden.

```csharp
// Path to the image that contains the Macro PDF417 barcode
const string imagePath = @"YOUR_DIRECTORY\MacroPdf417.png";

// Create a barcode reader configured for Macro PDF417
using (BarCodeReader macroReader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
{
    // The reader is ready – proceed to decode the image
}
```

*Waarom dit belangrijk is*: Het specificeren van `DecodeType.MacroPdf417` beperkt de scan tot het Macro PDF417‑formaat, wat de prestaties verbetert en valse positieven van andere barcode‑typen voorkomt.

## Stap 2: Decodeer alle barcodes die in de afbeelding aanwezig zijn

Een enkele afbeelding kan meerdere Macro PDF417‑symbolen bevatten. Doorloop de collectie die wordt geretourneerd door `ReadBarCodes()` om elk exemplaar te verwerken.

```csharp
// Decode every barcode found in the image
foreach (BarCodeResult barcode in macroReader.ReadBarCodes())
{
    // Process each barcode instance
}
```

`ReadBarCodes()` retourneert een `IEnumerable<BarCodeResult>` die je veilig kunt enumereren binnen het `using`‑blok.

## Stap 3: Basis barcode‑informatie weergeven

Binnen de lus, druk je de meest voorkomende velden af: de type‑naam en de gedecodeerde tekst.

```csharp
Console.WriteLine($"CodeType: {barcode.CodeTypeName}");
Console.WriteLine($"CodeText: {barcode.CodeText}");
```

`CodeTypeName` geeft je de exacte symbologie (bijv. “MacroPdf417”), terwijl `CodeText` de ruwe gegevens bevat die in de barcode zijn gecodeerd.

## Stap 4: Toegang tot Macro PDF417‑specifieke uitgebreide velden

Macro PDF417 voegt metadata toe die helpt bij het reconstrueren van multi‑segment documenten. De Aspose.BarCode SDK maakt deze velden beschikbaar via de `Extended.Pdf417`‑property.

```csharp
Console.WriteLine($"MacroPdf417FileID: {barcode.Extended.Pdf417.MacroPdf417FileID}");
Console.WriteLine($"MacroPdf417SegmentID: {barcode.Extended.Pdf417.MacroPdf417SegmentID}");
Console.WriteLine($"MacroPdf417SegmentCount: {barcode.Extended.Pdf417.MacroPdf417SegmentCount}");
Console.WriteLine($"MacroPdf417FileName: {barcode.Extended.Pdf417.MacroPdf417FileName}");
```

*Waarom deze velden nuttig zijn*  

* **MacroPdf417FileID** identificeert het logische bestand uniek over alle segmenten.  
* **MacroPdf417SegmentID** geeft het volgnummer van het huidige segment aan.  
* **MacroPdf417SegmentCount** onthult hoeveel segmenten tot het bestand behoren.  
* **MacroPdf417FileName** slaat de oorspronkelijke bestandsnaam op, die kan worden gebruikt voor reconstructie.

## Volledig uitvoerbaar voorbeeld

Hieronder staat het volledige `Program.cs`‑bestand dat alle stappen combineert. Vervang `YOUR_DIRECTORY` door het daadwerkelijke pad naar je afbeelding.

```csharp
using System;
using Aspose.BarCode.BarCodeRecognition;

namespace BarcodeReaderDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // Path to the image that contains the Macro PDF417 barcode
            const string imagePath = @"YOUR_DIRECTORY\MacroPdf417.png";

            // Create a barcode reader configured for Macro PDF417
            using (BarCodeReader macroReader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
            {
                // Decode every barcode found in the image
                foreach (BarCodeResult barcode in macroReader.ReadBarCodes())
                {
                    // Basic information
                    Console.WriteLine($"CodeType: {barcode.CodeTypeName}");
                    Console.WriteLine($"CodeText: {barcode.CodeText}");

                    // Extended Macro PDF417 fields
                    Console.WriteLine($"MacroPdf417FileID: {barcode.Extended.Pdf417.MacroPdf417FileID}");
                    Console.WriteLine($"MacroPdf417SegmentID: {barcode.Extended.Pdf417.MacroPdf417SegmentID}");
                    Console.WriteLine($"MacroPdf417SegmentCount: {barcode.Extended.Pdf417.MacroPdf417SegmentCount}");
                    Console.WriteLine($"MacroPdf417FileName: {barcode.Extended.Pdf417.MacroPdf417FileName}");


## Wat moet je hierna leren?

De volgende tutorials behandelen nauw verwante onderwerpen die voortbouwen op de technieken die in deze gids worden getoond. Elke bron bevat volledige werkende code‑voorbeelden met stap‑voor‑stap uitleg om je te helpen extra API‑functies onder de knie te krijgen en alternatieve implementatie‑benaderingen in je eigen projecten te verkennen.

- [c# barcode lezer tutorial – Macro PDF417 barcodes stap voor stap lezen met GroupDocs.Barcode](/barcode/english/net/compact-pdf417-encoding/c-barcode-reader-tutorial-read-macro-pdf417-barcodes-step-by/)
- [Hoe macro PDF417 barcode lezen in C# met Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-read-macro-pdf417-barcode-in-c-with-aspose-barcode/)
- [Hoe PDF417 barcodes decoderen in C# en barcode‑afbeelding lezen C#](/barcode/english/net/compact-pdf417-encoding/how-to-decode-pdf417-barcodes-in-c-and-read-barcode-image-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}