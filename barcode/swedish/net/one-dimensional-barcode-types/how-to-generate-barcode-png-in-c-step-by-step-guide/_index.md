---
category: general
date: 2026-12-30
description: Lär dig hur du genererar streckkod‑PNG i C# med Aspose.BarCode. Den här
  handledningen visar dig hur du snabbt och pålitligt skapar en streckkodsbild i C#.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- generate barcode png
- create barcode image c#
- Aspose.BarCode C#
- MicroPdf417 barcode
- PNG barcode export
language: sv
lastmod: 2026-12-30
og_description: Generera streckkod PNG i C# med Aspose.BarCode. Följ den här kompletta
  guiden för att skapa streckkodsbilder i C# på några minuter.
og_image_alt: Example of generate barcode PNG using C# code
og_title: Generera streckkod PNG i C# – komplett steg‑för‑steg guide
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Learn how to generate barcode PNG in C# with Aspose.BarCode. This tutorial
    shows you how to create barcode image C# quickly and reliably.
  headline: How to generate barcode PNG in C# – step‑by‑step guide
  type: TechArticle
- description: Learn how to generate barcode PNG in C# with Aspose.BarCode. This tutorial
    shows you how to create barcode image C# quickly and reliably.
  name: How to generate barcode PNG in C# – step‑by‑step guide
  steps:
  - name: '**Cache the generator** – If you generate many barcodes with the same settings,
      reuse a single `BarcodeGenerator` instance to reduce memory allocation.'
    text: '**Cache the generator** – If you generate many barcodes with the same settings,
      reuse a single `BarcodeGenerator` instance to reduce memory allocation.'
  - name: '**Use async I/O** – Replace `Save` with `SaveAsync` (available in newer
      versions) to avoid blocking UI threads in desktop or web apps.'
    text: '**Use async I/O** – Replace `Save` with `SaveAsync` (available in newer
      versions) to avoid blocking UI threads in desktop or web apps.'
  - name: '**Compress PNG further** – Pass a `PngOptions` object with `CompressionLevel
      = 9` for smaller files without visual loss.'
    text: '**Compress PNG further** – Pass a `PngOptions` object with `CompressionLevel
      = 9` for smaller files without visual loss.'
  - name: '**Validate input length** – MicroPdf417 supports up to 1,500 characters.
      Trim or split longer strings before encoding.'
    text: '**Validate input length** – MicroPdf417 supports up to 1,500 characters.
      Trim or split longer strings before encoding.'
  type: HowTo
tags:
- barcode
- C#
- PNG
- Aspose
title: Hur man genererar streckkod PNG i C# – steg‑för‑steg‑guide
url: /sv/net/one-dimensional-barcode-types/how-to-generate-barcode-png-in-c-step-by-step-guide/
---

# Så genererar du streckkod PNG i C# – steg‑för‑steg‑guide

Om du behöver **generera streckkod PNG**‑filer från C#‑kod, visar den här guiden en komplett lösning. Oavsett om du bygger ett fraktetikett‑system eller en lager‑scanner, kommer du att lära dig hur du **skapar streckkod bild C#**‑projekt som producerar skarpa PNG‑utdata med bara några få kodrader.

I den här handledningen kommer du att:

* Installera det nödvändiga NuGet‑paketet.  
* Initiera en `BarcodeGenerator` för MicroPdf417‑formatet.  
* Justera storlek, kolumnantal och andra parametrar.  
* Spara resultatet som en PNG‑fil.  
* Verifiera utdata och hantera vanliga kantfall.

Stegen fungerar med .NET 6+ och det kostnadsfria Aspose.BarCode för .NET‑biblioteket, men koncepten gäller för alla streckkod‑genererings‑SDK:er som stödjer PNG‑export.

## Förutsättningar

Innan du börjar, se till att du har:

* Visual Studio 2022 (eller någon IDE som stödjer .NET 6+).  
* .NET 6 SDK installerat.  
* Internetåtkomst för att ladda ner Aspose.BarCode‑NuGet‑paketet.  
* Skrivrättigheter till den mapp där du planerar att spara PNG‑filen.

Inga ytterligare konfigurationsfiler krävs—allt ställs in programmässigt.

## Steg 1: Lägg till Aspose.BarCode NuGet‑paketet

Det första steget för att **generera streckkod PNG** är att referera ett bibliotek som kan rendera streckkoder. Aspose.BarCode är ett moget, fullt utrustat alternativ.

```bash
dotnet add package Aspose.BarCode
```

Kommandot lägger till den senaste stabila versionen (för närvarande 23.12) i din projektfil. När återställningen är klar kan du komma åt `Aspose.BarCode`‑namnutrymmet i dina C#‑källfiler.

> **Pro tip:** Om du föredrar ett kommersiellt‑fritt alternativ, leta efter `ZXing.Net` eller `BarcodeLib`. API‑et skiljer sig, men det övergripande flödet (initiera → konfigurera → spara) förblir detsamma.

## Steg 2: Initiera generatorn för en MicroPdf417‑streckkod

Nu kan du skapa en `BarcodeGenerator`‑instans som **skapar streckkod bild C#** åt dig. Exemplet nedan använder texten `"Åspóse.Barcóde©"` för att demonstrera Unicode‑hantering.

```csharp
using Aspose.BarCode.Generation;

// Step 2: Initialize the generator for a MicroPdf417 barcode with the desired text
var barcodeGenerator = new BarcodeGenerator(
    EncodeTypes.MicroPdf417,
    "Åspóse.Barcóde©");
```

*Varför detta är viktigt:* `EncodeTypes.MicroPdf417`‑enumet talar om för biblioteket att använda den kompakta PDF417‑varianten, vilket är idealiskt för små etiketter. Konstruktorn accepterar också den data du vill koda och hanterar UTF‑8 automatiskt.

## Steg 3: Ställ in X‑dimensionen (modulbredd)

X‑dimensionen styr bredden på en enskild streckkodmodul (det minsta strecket). Ett värde på 2 pixlar ger en läsbar bild utan onödig filstorlek.

```csharp
// Step 3: Set the X‑dimension (module width) to 2 pixels
barcodeGenerator.Parameters.Barcode.XDimension.Pixels = 2;
```

Att öka pixelantalet gör streckkoden större och lättare att skanna på lågupplösta skärmar, medan en minskning sparar utrymme. Experimentera med värden mellan 1 och 4 för att matcha ditt printers DPI.

## Steg 4: Välj antal kolumner för PDF417‑layouten

MicroPdf417 kan renderas i 1‑4 kolumner. Fler kolumner ger en mer kvadratisk streckkod, vilket kan passa bättre på en fyrkantig etikett.

```csharp
// Step 4: Choose the number of columns (1‑4) for the PDF417 layout
barcodeGenerator.Parameters.Barcode.Pdf417.Columns = 4;
```

Om du behöver en högre streckkod, sänk kolumnantalet. Biblioteket balanserar automatiskt raderna för att rymma den kodade datan.

## Generera streckkod PNG med Aspose.BarCode

Det sista steget är att exportera streckkoden till en PNG‑fil. PNG bevarar skarpa kanter och stödjer transparens, vilket gör det till det föredragna formatet för webben och tryck.

```csharp
using System.IO;

// Define output directory and file name
string outputDir = Path.Combine(Directory.GetCurrentDirectory(), "Barcodes");
Directory.CreateDirectory(outputDir);               // Ensure the folder exists
string outputPath = Path.Combine(outputDir, "MicroPdf417.png");

// Step 5: Save the generated barcode as a PNG image
barcodeGenerator.Save(outputPath, BarCodeImageFormat.Png);
Console.WriteLine($"Barcode saved to: {outputPath}");
```

`BarCodeImageFormat.Png`‑enumet garanterar förlustfri komprimering, vilket är avgörande för pålitlig skanning.

### Förväntad utdata

Efter att programmet har körts bör du se en fil med namnet `MicroPdf417.png` som liknar platshållaren nedan:

![Generate barcode PNG example](placeholder.png){alt="Exempel på generering av streckkod PNG med C#‑kod"}

Öppna filen i någon bildvisare för att bekräfta att streckkoden är skarp och att den kodade texten matchar `"Åspóse.Barcóde©"`.

## Steg 6: Verifiera streckkoden programatiskt (valfritt)

Om du vill automatiskt bekräfta att den sparade PNG‑filen kan avkodas, kan du använda samma biblioteks `BarcodeReader`:

```csharp
using Aspose.BarCode.BarCodeRecognition;

// Load the saved PNG and attempt to decode
using var reader = new BarcodeReader(outputPath, DecodeType.MicroPdf417);
if (reader.Read())
{
    Console.WriteLine($"Decoded text: {reader.GetCodeText()}");
}
else
{
    Console.WriteLine("Failed to decode the barcode.");
}
```

Att köra detta kodstycke bör skriva ut originaltexten, vilket bevisar att **generera streckkod PNG**‑processen lyckades från början till slut.

## Hantera vanliga kantfall

| Situation                              | Vad du bör hålla utkik efter                              | Rekommenderad åtgärd |
|----------------------------------------|-----------------------------------------------------------|----------------------|
| Unicode‑tecken blir förvrängda         | Inmatning innehåller tecken utanför BMP (t.ex. emojis).   | Säkerställ att källfilen sparas som UTF‑8 och sätt `barcodeGenerator.Parameters.Barcode.CodeTextEncoding = Encoding.UTF8;`. |
| PNG‑filen är tom eller korrupt         | Destinationsmappen finns inte eller du saknar skrivbehörighet. | Anropa `Directory.CreateDirectory(Path.GetDirectoryName(outputPath));` innan `Save`. |
| Streckkoden är för liten för skanning  | X‑dimension satt till 1 pixel på en lågupplöst skrivare.   | Öka `XDimension.Pixels` till 3 eller 4, eller byt till ett högre upplösningsformat som TIFF. |
| För många kolumner ger “Data exceeds capacity” | Du valde 4 kolumner för en mycket lång datasträng.        | Minska kolumnantalet eller dela upp datan på flera streckkoder. |

Genom att förutse dessa scenarier kan du göra din **skapa streckkod bild C#**‑lösning robust i produktionsmiljöer.

## Pro‑tips för en produktionsklar implementation

1. **Cacha generatorn** – Om du genererar många streckkoder med samma inställningar, återanvänd en enda `BarcodeGenerator`‑instans för att minska minnesallokering.  
2. **Använd async I/O** – Byt ut `Save` mot `SaveAsync` (tillgängligt i nyare versioner) för att undvika att blockera UI‑trådar i skrivbords‑ eller webbappar.  
3. **Komprimera PNG ytterligare** – Skicka ett `PngOptions`‑objekt med `CompressionLevel = 9` för mindre filer utan visuell förlust.  
4. **Validera inmatningslängd** – MicroPdf417 stödjer upp till 1 500 tecken. Trimma eller dela längre strängar innan kodning.

## Fullt fungerande exempel

Nedan finns en fristående konsolapplikation som samlar alla stegen. Kopiera koden till ett nytt `.csproj`‑projekt och kör det; den kommer att generera `MicroPdf417.png` i projektets `Barcodes`‑mapp.

```csharp
using System;
using System.IO;
using System.Text;
using Aspose.BarCode.Generation;
using Aspose.BarCode.BarCodeRecognition;

class Program
{
    static void Main()
    {
        // 1️⃣ Define output path and ensure the directory exists
        string outputDir = Path.Combine(Directory.GetCurrentDirectory(), "Barcodes");
        Directory.CreateDirectory(outputDir);
        string outputPath = Path.Combine(outputDir, "MicroPdf417.png");

        // 2️⃣ Initialize generator with Unicode text
        var generator = new BarcodeGenerator(EncodeTypes.MicroPdf417, "Åspóse.Barcóde©");
        generator.Parameters.Barcode.CodeTextEncoding = Encoding.UTF8; // guarantee proper encoding

        // 3️⃣ Configure size and layout
        generator.Parameters.Barcode.XDimension.Pixels = 2;   // module width
        generator.Parameters.Barcode.Pdf417.Columns = 4;    // column count

        // 4️⃣ Save as PNG
        generator.Save(outputPath, BarCodeImageFormat.Png);
        Console.WriteLine($"Barcode saved to: {outputPath}");

        // 5️⃣ Optional verification
        using var reader = new BarcodeReader(outputPath, DecodeType.MicroPdf417);
        if (reader.Read())
        {
            Console.WriteLine($"Decoded text: {reader.GetCodeText()}");
        }
        else
        {
            Console.WriteLine("Failed to decode the generated barcode.");
        }
    }
}
```

När programmet körs skapas PNG‑filen och den avkodade texten skrivs ut, vilket bekräftar att **generera streckkod PNG**‑arbetsflödet fungerar felfritt.

## Slutsats

Du vet nu hur du **genererar streckkod PNG**‑filer i C# och hur du **skapar streckkod bild C#**‑lösningar som är pålitliga, konfigurerbara och redo för produktion. Genom att installera Aspose.BarCode, initiera generatorn, justera dimensioner, välja kolumnlayout och spara som PNG får du en högkvalitativ streckkod med minimal kod.

**Nästa steg du kan utforska**

* Skapa streckkod bild C# för andra symboler såsom QR, Code128 eller DataMatrix.  
* Integrera PNG‑genereringen i en ASP.NET

## Vad bör du lära dig härnäst?

De följande handledningarna täcker närbesläktade ämnen som bygger vidare på teknikerna som demonstrerats i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationsmetoder i dina egna projekt.

- [Hur man skapar micro pdf417 streckkod och genererar PNG i C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-and-generate-png-in-c/)
- [Generera PDF417 streckkod som PNG i C# – steg‑för‑steg‑guide](/barcode/english/net/compact-pdf417-encoding/generate-pdf417-barcode-as-png-in-c-step-by-step-guide/)
- [Skapa streckkod bild och spara PNG-format i C# med Aspose.BarCode](/barcode/english/net/one-dimensional-barcode-types/create-barcode-image-and-save-png-format-in-c/)