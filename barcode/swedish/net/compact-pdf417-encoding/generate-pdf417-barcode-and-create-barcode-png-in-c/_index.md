---
category: barcode
date: 2026-12-22
description: Generera PDF417‑streckkod i C# och lär dig hur du skapar en PNG‑bild
  med anpassad layout—snabbguide för streckkodsgenerering.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- generate PDF417 barcode
- how to create pdf417
- create barcode png
- PDF417 C# example
- Aspose.BarCode tutorial
language: sv
lastmod: 2026-12-22
og_description: Generera PDF417-streckkod i C# och lär dig hur du skapar en PNG-bild
  med anpassad layout. Följ det kompletta exemplet för att få en färdig‑till‑användning
  streckkodsfil.
og_image_alt: Generated PDF417 barcode saved as a PNG file
og_title: Generera PDF417‑streckkod och skapa streckkod‑PNG i C# – steg‑för‑steg‑guide
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Generate PDF417 barcode in C# and learn how to create a PNG image with
    custom layout—quick guide for barcode generation.
  headline: Generate PDF417 barcode and create barcode PNG in C#
  type: TechArticle
tags:
- PDF417
- barcode
- C#
title: Generera PDF417‑streckkod och skapa streckkod‑PNG i C#
url: /sv/net/compact-pdf417-encoding/generate-pdf417-barcode-and-create-barcode-png-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Generera PDF417-streckkod och skapa streckkod PNG i C#

Om du behöver **generera PDF417-streckkod** för ett boardingkort, biljett eller lageretikett, visar den här guiden exakt hur du gör det i C#. På de första raderna ser du ett komplett, körbart exempel som skapar en PDF417-streckkod och sparar den som en PNG-bild. Du får också lära dig **hur du skapar PDF417** med en anpassad layout så att streckkoden passar exakt den storlek du kräver.

Denna handledning täcker allt du behöver:

* Det nödvändiga NuGet‑paketet och namnrymderna.  
* Steg‑för‑steg‑kod som initierar generatorn, konfigurerar kolumner, rader och felkorrigering, och skriver PNG‑filen.  
* Tips för att hantera stora datasträngar, justera bildupplösning och bädda in streckkoden i ett PDF‑dokument.

Ingen tidigare erfarenhet av streckkodsbibliotek krävs—bara en grundläggande .NET‑utvecklingsmiljö.

## Förutsättningar

* .NET 6.0 SDK eller senare (koden fungerar också med .NET Core 3.1+).  
* Visual Studio 2022, VS Code eller någon C#‑kompatibel IDE.  
* **Aspose.BarCode for .NET** NuGet‑paketet (eller något bibliotek som exponerar en `BarcodeGenerator` med `EncodeTypes.Pdf417`). Installera det med:

```bash
dotnet add package Aspose.BarCode
```

## Steg 1: Initiera PDF417-streckkodsgeneratorn

Den första raden skapar en `BarcodeGenerator`‑instans, talar om för biblioteket att använda PDF417‑symbologi och tillhandahåller de data du vill koda.

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

// ...

// Step 1: Initialize a PDF417 barcode generator with the desired data
BarcodeGenerator generator = new BarcodeGenerator(
    EncodeTypes.Pdf417,
    "https://example.com/flight/AB1234");
```

**Varför detta är viktigt** – `EncodeTypes.Pdf417` väljer 2‑D PDF417‑standarden, som kan lagra upp till 1 800 tecken. Konstruktorn validerar också datalängden, så du får ett undantag tidigt om strängen är för lång.

## Steg 2: Konfigurera en anpassad layout (kolumner, rader och felkorrigering)

PDF417 låter dig styra antalet kolumner och rader, vilket direkt påverkar streckkodens bredd och höjd. Genom att justera dessa värden kan du anpassa streckkoden till en fördefinierad etikettstorlek.

```csharp
// Step 2: Configure a custom layout by setting columns, rows, and error correction
generator.Parameters.Barcode.Pdf417.Columns = 4;          // Number of data columns
generator.Parameters.Barcode.Pdf417.Rows = 9;             // Number of rows (height)
generator.Parameters.Barcode.Pdf417.ErrorLevel = 5;      // Range 0‑8, higher = more redundancy
```

**Varför du kan vilja ändra dessa inställningar**  

* **Kolumner** påverkar den horisontella storleken; färre kolumner gör streckkoden smalare.  
* **Rader** påverkar den vertikala storleken; fler rader ökar höjden men förbättrar läsbarheten på lågupplösta skannrar.  
* **ErrorLevel** lägger till redundanta data, användbart när streckkoden kan bli skadad eller skrivas på lågkvalitativt material.

## Steg 3: Spara streckkoden som en PNG-bild

PNG är förlustfri, vilket gör den idealisk för utskrift och skärmvisning. `Save`‑metoden skriver den genererade bilden till disk.

```csharp
using System;
using System.IO;

// Step 3: Save the generated barcode as a PNG image
string outputPath = Path.Combine(Directory.GetCurrentDirectory(), "CustomPdf417.png");
generator.Save(outputPath, BarCodeImageFormat.Png);
Console.WriteLine($"Barcode saved to {outputPath}");
```

**Vad du kommer att se** – En fil med namnet `CustomPdf417.png` visas i din projektmapp. När du öppnar den visas en ren PDF417‑streckkod som kodar den URL du angav.

## Fullt, körbart exempel

Skapa ett nytt konsolprojekt (`dotnet new console`), ersätt den genererade `Program.cs` med koden nedan och kör den. Programmet skapar PNG‑filen i samma mapp som den körbara filen.

```csharp
using System;
using System.IO;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Initialize the generator with the data to encode
        BarcodeGenerator generator = new BarcodeGenerator(
            EncodeTypes.Pdf417,
            "https://example.com/flight/AB1234");

        // Configure layout: 4 columns, 9 rows, medium error correction
        generator.Parameters.Barcode.Pdf417.Columns = 4;
        generator.Parameters.Barcode.Pdf417.Rows = 9;
        generator.Parameters.Barcode.Pdf417.ErrorLevel = 5;

        // Optional: increase image resolution for high‑quality prints
        generator.Parameters.ImageResolution = 300; // DPI

        // Save as PNG
        string outputPath = Path.Combine(Directory.GetCurrentDirectory(), "CustomPdf417.png");
        generator.Save(outputPath, BarCodeImageFormat.Png);

        Console.WriteLine($"Barcode saved to {outputPath}");
    }
}
```

**Förväntad konsolutmatning**

```
Barcode saved to C:\Path\To\Your\Project\CustomPdf417.png
```

Öppna PNG‑filen med någon bildvisare för att verifiera att streckkoden har genererats korrekt.

## Hantera stora datasträngar

PDF417 kan koda upp till 1 800 tecken, men standardinställningarna för kolumner/rader kanske inte räcker för mycket långa strängar. Om du får ett `ArgumentException` om otillräckligt antal rader, låt biblioteket beräkna optimal storlek:

```csharp
generator.Parameters.Barcode.Pdf417.AutoSize = true;
```

Att sätta `AutoSize` till `true` låter Aspose automatiskt välja kolumn-/radkombinationen som passar data, vilket tar bort behovet av manuell justering.

## Bädda in streckkoden i en PDF (valfritt)

Om du behöver streckkoden i en PDF‑rapport kan du spara den till en `MemoryStream` och lägga till den i ett Aspose.PDF‑dokument utan att skriva en mellanliggande fil:

```csharp
using System.IO;
using Aspose.Pdf;
using Aspose.Pdf.Text;

// ...

using (MemoryStream ms = new MemoryStream())
{
    // Write PNG data to the memory stream
    generator.Save(ms, BarCodeImageFormat.Png);
    ms.Position = 0; // reset stream for reading

    // Create a new PDF document
    Document pdfDoc = new Document();
    Page page = pdfDoc.Pages.Add();

    // Add the barcode image to the PDF page
    Image pdfImage = new Image
    {
        ImageStream = ms,
        Width = 200,
        Height = 100,
        HorizontalAlignment = HorizontalAlignment.Center
    };
    page.Paragraphs.Add(pdfImage);

    // Save the PDF
    string pdfPath = Path.Combine(Directory.GetCurrentDirectory(), "BarcodeReport.pdf");
    pdfDoc.Save(pdfPath);
    Console.WriteLine($"PDF with barcode saved to {pdfPath}");
}
```

Detta tillvägagångssätt håller allt i minnet, vilket är snabbare för webbtjänster som genererar PDF‑filer i farten.

## Vanliga fallgropar och hur du undviker dem

| Problem                              | Orsak                                   | Lösning |
|--------------------------------------|----------------------------------------|---------|
| Streckkoden blir suddig när den skrivs ut | PNG sparad med låg DPI                 | Sätt `generator.Parameters.ImageResolution = 300;` innan `Save`. |
| Skannern kan inte läsa streckkoden   | Otillräcklig felkorrigering            | Öka `ErrorLevel` (0‑8). |
| Fil‑ej‑hittad‑undantag                | Ogiltig utskrifts‑sökväg                | Använd `Path.Combine(Directory.GetCurrentDirectory(), ...)` eller ange en absolut sökväg. |
| Data trunkerad                       | Data överstiger 1 800 tecken            | Dela upp data i flera streckkoder eller byt till en symbologi med högre kapacitet (t.ex. QR). |

## Proffstips: Lägga till mänskligt läsbar text

Om du vill att det kodade värdet ska visas under streckkoden, aktivera bildtexten:

```csharp
generator.Parameters.Barcode.CodeText = "Flight AB1234";
generator.Parameters.Barcode.ShowCodeText = true;
```

Texten kommer att renderas automatiskt när du sparar bilden.

## Slutsats

Du vet nu hur du **genererar PDF417-streckkod** i C# och **skapar streckkod PNG**‑filer med en anpassad layout. Det kompletta exemplet täcker initiering, layoutkonfiguration, felkorrigering, bildupplösning och filsparning. Valfria avsnitt

## Vad bör du lära dig härnäst?

Följande handledningar täcker närbesläktade ämnen som bygger på teknikerna som demonstreras i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationsmetoder i dina egna projekt.

- [Hur man genererar PDF417-streckkod med Aspose – Komplett guide](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-with-aspose-complete-guide/)
- [Skapa en PDF417-streckkod med anpassad layout i C# med Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-with-custom-layout-in-c/)
- [Hur man genererar PDF417-streckkod i C# – kompakt exempel](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-compact-example/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}