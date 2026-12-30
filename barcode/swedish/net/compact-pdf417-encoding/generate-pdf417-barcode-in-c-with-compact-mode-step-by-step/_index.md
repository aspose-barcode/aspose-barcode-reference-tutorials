---
category: barcode
date: 2026-12-30
description: Generera PDF417‑streckkod i C# snabbt. Lär dig hur du aktiverar kompakt
  läge, ställer in kolumnantalet och sparar resultatet som en PNG‑bild.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- generate PDF417 barcode in C#
- PDF417 column count
- compact mode PDF417
- Aspose.BarCode C#
- barcode image format PNG
language: sv
lastmod: 2026-12-30
og_description: Generera PDF417‑streckkod i C# med Aspose.BarCode. Denna guide visar
  hur du aktiverar kompakt läge, ställer in kolumner och skapar en PNG‑bild.
og_image_alt: Compact PDF417 barcode rendered as a PNG image
og_title: Generera PDF417-streckkod i C# – kompakt läge handledning
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Generate PDF417 barcode in C# quickly. Learn how to enable compact
    mode, set column count, and save the result as a PNG image.
  headline: Generate PDF417 barcode in C# with compact mode – step‑by‑step guide
  type: TechArticle
- description: Generate PDF417 barcode in C# quickly. Learn how to enable compact
    mode, set column count, and save the result as a PNG image.
  name: Generate PDF417 barcode in C# with compact mode – step‑by‑step guide
  steps:
  - name: '**Unicode characters not rendering** – Ensure the source string is encoded
      as UTF‑8. The `BarcodeGenerator` constructor handles this automatically, but
      if you read the text from a file, open it with `Encoding.UTF8`.'
    text: '**Unicode characters not rendering** – Ensure the source string is encoded
      as UTF‑8. The `BarcodeGenerator` constructor handles this automatically, but
      if you read the text from a file, open it with `Encoding.UTF8`.'
  - name: '**X‑dimension too small** – Values below `1` pixel can produce blurry output
      on high‑resolution printers. Stick to `1` px or higher.'
    text: '**X‑dimension too small** – Values below `1` pixel can produce blurry output
      on high‑resolution printers. Stick to `1` px or higher.'
  - name: '**Scanner incompatibility with compact mode** – Test with the actual hardware.
      If a scanner fails, set `Truncate = false` as a fallback.'
    text: '**Scanner incompatibility with compact mode** – Test with the actual hardware.
      If a scanner fails, set `Truncate = false` as a fallback.'
  - name: '**File‑path issues** – Use an absolute path or `Path.Combine(Environment.CurrentDirectory,
      "output.png")` to avoid permission errors.'
    text: '**File‑path issues** – Use an absolute path or `Path.Combine(Environment.CurrentDirectory,
      "output.png")` to avoid permission errors.'
  type: HowTo
tags:
- PDF417
- C#
- barcode
- image generation
title: Generera PDF417‑streckkod i C# med kompakt läge – steg‑för‑steg‑guide
url: /sv/net/compact-pdf417-encoding/generate-pdf417-barcode-in-c-with-compact-mode-step-by-step/
---

# Generera PDF417 streckkod i C# med kompakt läge – steg‑för‑steg guide

Om du behöver **generera PDF417 streckkod i C#**, så guidar den här guiden dig genom en komplett, färdig‑att‑köra lösning. Du kommer att se hur Aspose.BarCode‑biblioteket skapar en kompakt PDF417‑symbol, anpassar modulstorleken och sparar resultatet som en PNG‑fil.

Att generera en PDF417‑streckkod är vanligt när du måste koda stora mängder data för biljetter, boardingkort eller lageretiketter. I slutet av den här handledningen har du ett fristående konsolprogram som producerar en kompakt PDF417‑streckkodbild med bara några få kodrader.

## Vad den här handledningen täcker

* Installerar **Aspose.BarCode** NuGet‑paketet.  
* Konfigurerar X‑dimensionen (modulstorlek) och antalet kolumner.  
* Aktiverar kompakt läge genom att trunkera symbolen.  
* Sparar streckkoden som en PNG‑bild och verifierar resultatet.  

**Förutsättningar**: .NET 6+ SDK, en C#‑kompatibel IDE (Visual Studio, VS Code, Rider) och en internetanslutning för att installera NuGet‑paketet. Ingen tidigare erfarenhet av streckkoder krävs.

## Steg 1: Installera Aspose.BarCode‑biblioteket

Öppna en terminal i din projektmapp och kör:

```bash
dotnet add package Aspose.BarCode
```

`Aspose.BarCode`‑paketet tillhandahåller `BarcodeGenerator`, `EncodeTypes` och `BarCodeImageFormat`‑enum som används i exemplet.

## Steg 2: Skapa ett konsol‑applikations‑skelett

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

namespace Pdf417Demo
{
    class Program
    {
        static void Main(string[] args)
        {
            GeneratePdf417();
        }

        /// <summary>
        /// Generates a compact PDF417 barcode and saves it as a PNG file.
        /// </summary>
        private static void GeneratePdf417()
        {
            // -----------------------------------------------------------------
            // Step 3: Initialise the generator with PDF417 and the payload text
            // -----------------------------------------------------------------
            var generator = new BarcodeGenerator(EncodeTypes.Pdf417, "Åspóse.Barcóde©");

            // -----------------------------------------------------------------
            // Step 4: Set the module size (X‑dimension) in pixels
            // -----------------------------------------------------------------
            generator.Parameters.Barcode.XDimension.Pixels = 2;   // 2 px per module

            // -----------------------------------------------------------------
            // Step 5: Define the column count for the PDF417 symbol
            // -----------------------------------------------------------------
            generator.Parameters.Barcode.Pdf417.Columns = 3;      // fewer columns → narrower barcode

            // -----------------------------------------------------------------
            // Step 6: Activate compact mode by truncating empty rows
            // -----------------------------------------------------------------
            generator.Parameters.Barcode.Pdf417.Truncate = true;

            // -----------------------------------------------------------------
            // Step 7: Save the generated barcode as a PNG image
            // -----------------------------------------------------------------
            string outputPath = "CompactPdf417.png";
            generator.Save(outputPath, BarCodeImageFormat.Png);

            Console.WriteLine($"PDF417 barcode saved to {outputPath}");
        }
    }
}
```

### Varför varje rad är viktig

* **Initialisera generatorn** – `EncodeTypes.Pdf417` väljer PDF417‑symbologi. Exempeltexten demonstrerar Unicode‑stöd; PDF417 kan koda vilket 8‑bit teckenset som helst.  
* **X‑dimension** – Styr den fysiska storleken på varje modul (den minsta svarta eller vita kvadraten). Ett värde på `2` pixlar ger en skarp bild som passar de flesta skärmar.  
* **Columns** – Justerar streckkodens bredd. Färre kolumner gör symbolen smalare men ökar antalet rader.  
* **Compact mode** – Inställningen `Truncate = true` tar bort onödiga utfyllnadsrader och skapar en kompaktare symbol.  
* **Save** – Metoden `Save` skriver bilden till disk. `BarCodeImageFormat.Png` ger förlustfri komprimering, idealisk för vidare bearbetning eller utskrift.

## Ytterligare PDF417‑inställningar som kan vara användbara

| Inställning | Beskrivning | Typiskt värde |
|------------|-------------|---------------|
| `generator.Parameters.Barcode.Pdf417.Rows` | Maximalt antal rader; `0` låter biblioteket beräkna automatiskt. | `0` |
| `generator.Parameters.Barcode.Pdf417.ErrorLevel` | Felkorrigeringsnivå (0‑8). Högre värden ökar redundansen. | `2` |
| `generator.Parameters.Barcode.Pdf417.SecurityLevel` | Antal felkorrigeringskodord. | `2` |
| `generator.Parameters.Barcode.Pdf417.Margin` | Vit marginal runt streckkoden (pixlar). | `10` |

Experimentera med dessa värden för att möta specifika skannermåsten eller visuella begränsningar.

## Så fungerar kompakt läge – djupdykning

Kompakt läge fungerar genom att **trunkera** symbolen efter den sista dataraden. Biblioteket bestämmer det minsta antalet rader som behövs för att lagra din data och kastar bort eventuella tomma utfyllnadsrader. Detta minskar den totala höjden, vilket är särskilt användbart för mobila biljetter där skärmutrymmet är begränsat.

> **Proffstips:** När du aktiverar `Truncate`, testa alltid streckkoden med din målskanner. Vissa äldre skannrar förväntar sig en full‑stor symbol och kan avvisa trunkerade versioner. Moderna skannrar hanterar dock kompakt PDF417 utan problem.

## Dynamisk beräkning av kolumnantal

Om du behöver en streckkod som passar inom en specifik bredd, beräkna kolumnantalet baserat på önskad modulstorlek:

```csharp
int targetWidthInPixels = 300; // Approx. 2 inches at 150 dpi
int moduleSize = 2;            // Must match XDimension.Pixels
int columns = targetWidthInPixels / moduleSize;
generator.Parameters.Barcode.Pdf417.Columns = Math.Max(1, columns);
```

Att justera kolumnantalet vid körning låter dig generera streckkoder som anpassar sig till olika etikettstorlekar eller UI‑komponenter.

## Förväntat resultat

När programmet körs skapas en fil med namnet **CompactPdf417.png** i projektmappen. Bilden ser liknande ut som illustrationen nedan:

![Kompakt PDF417 streckkod renderad som en PNG‑bild](https://example.com/placeholder.png){: .center-image alt="Kompakt PDF417 streckkod renderad som en PNG‑bild"}

Streckkoden innehåller Unicode‑strängen `"Åspóse.Barcóde©"` och renderas i kompakt läge, så den tar färre rader än en standard‑PDF417‑symbol.

## Vanliga fallgropar och hur du undviker dem

1. **Unicode‑tecken renderas inte** – Se till att källsträngen är kodad som UTF‑8. `BarcodeGenerator`‑konstruktorn hanterar detta automatiskt, men om du läser texten från en fil, öppna den med `Encoding.UTF8`.  
2. **X‑dimension för liten** – Värden under `1` pixel kan ge suddig utskrift på högupplösta skrivare. Håll dig till `1` px eller högre.  
3. **Skannerinkompatibilitet med kompakt läge** – Testa med den faktiska hårdvaran. Om en skanner misslyckas, sätt `Truncate = false` som en reserv.  
4. **Fil‑sökvägsproblem** – Använd en absolut sökväg eller `Path.Combine(Environment.CurrentDirectory, "output.png")` för att undvika behörighetsfel.

## Fullständig källkodssammanfattning



## Vad bör du lära dig härnäst?

Följande handledningar täcker närliggande ämnen som bygger på teknikerna som demonstreras i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationsmetoder i dina egna projekt.

- [Generera PDF417‑streckkoder med Aspose.BarCode för .NET – Kompakt PDF417‑kodning](/barcode/english/net/compact-pdf417-encoding/)
- [Generera PDF417‑streckkod som PNG i C# – steg‑för‑steg guide](/barcode/english/net/compact-pdf417-encoding/generate-pdf417-barcode-as-png-in-c-step-by-step-guide/)
- [Hur man genererar micro PDF417‑streckkod i C# – steg‑för‑steg guide](/barcode/english/net/compact-pdf417-encoding/how-to-generate-micro-pdf417-barcode-in-c-step-by-step-guide/)