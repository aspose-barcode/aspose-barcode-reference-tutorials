---
category: barcode
date: 2026-12-30
description: Genereer PDF417‑barcode in C# snel. Leer hoe je compacte modus inschakelt,
  het aantal kolommen instelt en het resultaat opslaat als PNG‑afbeelding.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- generate PDF417 barcode in C#
- PDF417 column count
- compact mode PDF417
- Aspose.BarCode C#
- barcode image format PNG
language: nl
lastmod: 2026-12-30
og_description: Genereer PDF417‑barcode in C# met Aspose.BarCode. Deze gids laat zien
  hoe je compacte modus inschakelt, kolommen instelt en een PNG‑afbeelding maakt.
og_image_alt: Compact PDF417 barcode rendered as a PNG image
og_title: PDF417-barcode genereren in C# – compacte modus tutorial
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
title: PDF417‑barcode genereren in C# met compacte modus – stapsgewijze handleiding
url: /nl/net/compact-pdf417-encoding/generate-pdf417-barcode-in-c-with-compact-mode-step-by-step/
---

# PDF417-barcode genereren in C# met compacte modus – stapsgewijze gids

Als je **PDF417-barcode in C# wilt genereren**, leidt deze gids je door een complete, kant‑klaar oplossing. Je ziet hoe de Aspose.BarCode‑bibliotheek een compact PDF417‑symbool maakt, de module‑grootte aanpast en het resultaat opslaat als een PNG‑bestand.

Het genereren van een PDF417‑barcode is gebruikelijk wanneer je grote hoeveelheden data moet coderen voor tickets, boardingpasses of voorraadlabels. Aan het einde van deze tutorial heb je een zelfstandige console‑applicatie die een compact PDF417‑barcode‑afbeelding produceert met slechts een paar regels code.

## Waar deze tutorial over gaat

* Het installeren van het **Aspose.BarCode** NuGet‑pakket.  
* Het configureren van de X‑dimensie (module‑grootte) en het aantal kolommen.  
* Het inschakelen van compacte modus door het symbool te verkorten.  
* Het opslaan van de barcode als PNG‑afbeelding en het verifiëren van de output.  

**Voorwaarden**: .NET 6+ SDK, een C#‑compatibele IDE (Visual Studio, VS Code, Rider) en een internetverbinding om het NuGet‑pakket te installeren. Er is geen eerdere barcode‑ervaring vereist.

## Stap 1: Installeer de Aspose.BarCode‑bibliotheek

Open een terminal in je projectmap en voer uit:

```bash
dotnet add package Aspose.BarCode
```

Het `Aspose.BarCode`‑pakket levert `BarcodeGenerator`, `EncodeTypes` en de `BarCodeImageFormat`‑enum die in het voorbeeld worden gebruikt.

## Stap 2: Maak een console‑applicatie‑skelet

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

### Waarom elke regel belangrijk is

* **Initialiseer de generator** – `EncodeTypes.Pdf417` selecteert de PDF417‑symbologie. De voorbeeldtekst toont Unicode‑ondersteuning; PDF417 kan elke 8‑bit‑tekenset coderen.  
* **X‑dimensie** – Regelt de fysieke grootte van elke module (het kleinste zwarte of witte vierkant). Een waarde van `2` pixels levert een scherp beeld dat geschikt is voor de meeste schermen.  
* **Kolommen** – Past de breedte van de barcode aan. Minder kolommen maken het symbool smaller, maar verhogen het aantal rijen.  
* **Compacte modus** – Door `Truncate = true` te zetten, worden onnodige opvul‑rijen verwijderd, waardoor een compacter symbool ontstaat.  
* **Opslaan** – De `Save`‑methode schrijft de afbeelding naar schijf. `BarCodeImageFormat.Png` biedt verliesloze compressie, ideaal voor verdere verwerking of afdrukken.

## Extra PDF417‑instellingen die je nuttig kunt vinden

| Setting | Beschrijving | Typische waarde |
|---------|--------------|-----------------|
| `generator.Parameters.Barcode.Pdf417.Rows` | Maximale rijen; `0` laat de bibliotheek automatisch berekenen. | `0` |
| `generator.Parameters.Barcode.Pdf417.ErrorLevel` | Fout‑correctieniveau (0‑8). Hogere waarden verhogen de redundantie. | `2` |
| `generator.Parameters.Barcode.Pdf417.SecurityLevel` | Aantal fout‑correctie‑codewoorden. | `2` |
| `generator.Parameters.Barcode.Pdf417.Margin` | Witte marge rond de barcode (pixels). | `10` |

Experimenteer met deze waarden om te voldoen aan specifieke scanner‑vereisten of visuele beperkingen.

## Hoe compacte modus werkt – dieper inzicht

Compacte modus werkt door het symbool **af te kappen** na de laatste datarij. De bibliotheek bepaalt het minimale aantal rijen dat nodig is om je payload op te slaan en verwijdert alle lege opvul‑rijen. Dit verkleint de totale hoogte, wat vooral nuttig is bij mobiel ticketen waar schermruimte beperkt is.

> **Pro tip:** Wanneer je `Truncate` inschakelt, test de barcode altijd met je doel‑scanner. Sommige oudere scanners verwachten het volledige symbool en kunnen verkorte versies weigeren. Moderne scanners daarentegen verwerken compacte PDF417 zonder problemen.

## Dynamisch het aantal kolommen berekenen

Als je een barcode nodig hebt die binnen een specifieke breedte past, bereken je het aantal kolommen op basis van de gewenste module‑grootte:

```csharp
int targetWidthInPixels = 300; // Approx. 2 inches at 150 dpi
int moduleSize = 2;            // Must match XDimension.Pixels
int columns = targetWidthInPixels / moduleSize;
generator.Parameters.Barcode.Pdf417.Columns = Math.Max(1, columns);
```

Het aanpassen van het kolom‑aantal tijdens runtime laat je barcodes genereren die zich aanpassen aan verschillende labelgroottes of UI‑componenten.

## Verwachte output

Het uitvoeren van het programma maakt een bestand genaamd **CompactPdf417.png** aan in de projectmap. De afbeelding ziet er ongeveer zo uit:

![Compact PDF417 barcode rendered as a PNG image](https://example.com/placeholder.png){: .center-image alt="Compact PDF417 barcode rendered as a PNG image"}

De barcode bevat de Unicode‑string `"Åspóse.Barcóde©"` en wordt weergegeven in compacte modus, waardoor hij minder rijen inneemt dan een standaard PDF417‑symbool.

## Veelvoorkomende valkuilen en hoe ze te vermijden

1. **Unicode‑tekens worden niet weergegeven** – Zorg ervoor dat de bron‑string is gecodeerd als UTF‑8. De `BarcodeGenerator`‑constructor handelt dit automatisch af, maar als je de tekst uit een bestand leest, open het dan met `Encoding.UTF8`.  
2. **X‑dimensie te klein** – Waarden onder `1` pixel kunnen wazige output opleveren op high‑resolution printers. Houd je aan `1` px of hoger.  
3. **Scanner‑incompatibiliteit met compacte modus** – Test met de daadwerkelijke hardware. Als een scanner faalt, zet `Truncate = false` als fallback.  
4. **Bestandspad‑problemen** – Gebruik een absoluut pad of `Path.Combine(Environment.CurrentDirectory, "output.png")` om permissiefouten te voorkomen.

## Volledige broncode‑overzicht



## Wat moet je hierna leren?

De volgende tutorials behandelen nauw verwante onderwerpen die voortbouwen op de technieken die in deze gids worden gedemonstreerd. Elke bron bevat volledige werkende code‑voorbeelden met stapsgewijze uitleg om je te helpen extra API‑functies onder de knie te krijgen en alternatieve implementatie‑benaderingen in je eigen projecten te verkennen.

- [Generate PDF417 Barcodes with Aspose.BarCode for .NET – Compact PDF417 Encoding](/barcode/english/net/compact-pdf417-encoding/)
- [Generate PDF417 barcode as PNG in C# – step‑by‑step guide](/barcode/english/net/compact-pdf417-encoding/generate-pdf417-barcode-as-png-in-c-step-by-step-guide/)
- [How to generate micro pdf417 barcode in C# – step‑by‑step guide](/barcode/english/net/compact-pdf417-encoding/how-to-generate-micro-pdf417-barcode-in-c-step-by-step-guide/)