---
category: general
date: 2026-11-30
description: Vytvořte obrázek čárového kódu pomocí Aspose.BarCode PDF417 v C#. Postupujte
  podle tohoto tutoriálu generátoru čárových kódů pro rychlé výsledky.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create barcode image
- barcode generator tutorial
- aspose barcode pdf417
language: cs
lastmod: 2026-11-30
og_description: Vytvořte obrázek čárového kódu pomocí Aspose.BarCode PDF417 v C#.
  Tento tutoriál generátoru čárových kódů vám ukáže krok za krokem.
og_image_alt: Screenshot showing a generated barcode image created with Aspose Barcode
  PDF417
og_title: Jak vytvořit obrázek čárového kódu pomocí Aspose Barcode PDF417
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Create barcode image using Aspose.BarCode PDF417 in C#. Follow this
    barcode generator tutorial for quick results.
  headline: How to create barcode image with Aspose Barcode PDF417
  type: TechArticle
- description: Create barcode image using Aspose.BarCode PDF417 in C#. Follow this
    barcode generator tutorial for quick results.
  name: How to create barcode image with Aspose Barcode PDF417
  steps:
  - name: Initialise the barcode generator
    text: Create a `BarcodeGenerator` instance for the `MacroPdf417` symbology and
      supply the text you want to encode. The constructor automatically configures
      the generator for PDF417‑type barcodes.
  - name: Set basic appearance parameters
    text: Adjust the visual size of the barcode. `XDimension.Pixels` controls the
      width of a single module, while `Pdf417.Columns` sets how many columns appear
      in each row.
  - name: Define Macro PDF417 metadata (file segmentation)
    text: Macro PDF417 lets you embed information such as file ID, segment number,
      total segments, and a checksum. These fields are optional but essential when
      you need to split a large file across multiple barcodes.
  - name: Save the barcode as a PNG image
    text: Finally, write the generated barcode to disk. The `BarCodeImageFormat.Png`
      option produces a lossless image that retains sharp edges.
  type: HowTo
tags:
- barcode
- Aspose
- PDF417
title: Jak vytvořit obrázek čárového kódu pomocí Aspose Barcode PDF417
url: /cs/net/compact-pdf417-encoding/how-to-create-barcode-image-with-aspose-barcode-pdf417/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak vytvořit obrázek čárového kódu pomocí Aspose Barcode PDF417

Pokud potřebujete **vytvořit obrázek čárového kódu** v .NET aplikaci, Aspose.BarCode vám to usnadní. Tento návod vás provede kompletním **tutorialem generátoru čárových kódů**, který vytvoří Macro PDF417 čárový kód, uloží jej jako PNG a umožní vám upravit veškerá relevantní metadata.

Dozvíte se, jak nainstalovat knihovnu, nakonfigurovat parametry Macro PDF417 a ověřit výstup. Nepotřebujete žádné externí nástroje – stačí aktuální .NET runtime a NuGet balíček Aspose.BarCode.

## Předpoklady

Než začnete, ujistěte se, že máte:

* .NET 6.0 SDK nebo novější nainstalovaný (kód funguje také s .NET Framework 4.6+).  
* Visual Studio 2022 (nebo jakékoli IDE podporující C#).  
* Přístup k internetu pro stažení **Aspose.BarCode** NuGet balíčku.

Pokud vám něco chybí, nejprve to nainstalujte; zbytek tutoriálu předpokládá funkční vývojové prostředí.

## Tutorial generátoru čárových kódů: instalace Aspose.BarCode

1. Otevřete řešení ve Visual Studiu.  
2. Klikněte pravým tlačítkem na projekt → **Manage NuGet Packages…**.  
3. Vyhledejte `Aspose.BarCode` a klikněte na **Install**.  
4. Po obnovení balíčku přidejte požadované `using` direktivy na začátek souboru:

```csharp
using System;
using Aspose.BarCode.Generation;
using Aspose.BarCode;
```

> **Tip:** Cílová platforma `net6.0` nebo vyšší vám umožní využít nejnovější optimalizace výkonu v Aspose.BarCode.

## Jak vytvořit obrázek čárového kódu pomocí Aspose Barcode PDF417

Jádrem tutoriálu je čtyřkrokový proces, který odráží původní ukázkový kód, ale přidává kontext, ošetření chyb a komentáře.

### Krok 1: Inicializace generátoru čárových kódů

Vytvořte instanci `BarcodeGenerator` pro symbologii `MacroPdf417` a zadejte text, který chcete zakódovat. Konstruktor automaticky nastaví generátor pro čárové kódy typu PDF417.

```csharp
// Initialise the generator with Macro PDF417 and the payload text
using (BarcodeGenerator generator = new BarcodeGenerator(
           EncodeTypes.MacroPdf417,
           "Åspóse.Barcóde©"))
{
    // All further configuration occurs inside this using block
```

*Proč je to důležité:* Výčtový typ `EncodeTypes.MacroPdf417` říká Aspose, aby použil formát Macro PDF417, který podporuje metadata pro segmentaci souboru, užitečná u velkých dokumentů.

### Krok 2: Nastavení základních parametrů vzhledu

Upravte vizuální velikost čárového kódu. `XDimension.Pixels` určuje šířku jednoho modulu, zatímco `Pdf417.Columns` nastavuje počet sloupců v každém řádku.

```csharp
    // Visual appearance
    generator.Parameters.Barcode.XDimension.Pixels = 2;   // module width
    generator.Parameters.Barcode.Pdf417.Columns = 5;    // columns per row
```

*Proč je to důležité:* Menší `XDimension` vede k vyššímu rozlišení obrázku, ale příliš malé hodnoty mohou způsobit nečitelnost čárového kódu na skeneru s nízkým DPI.

### Krok 3: Definice metadat Macro PDF417 (segmentace souboru)

Macro PDF417 umožňuje vložit informace jako ID souboru, číslo segmentu, celkový počet segmentů a kontrolní součet. Tyto pole jsou volitelná, ale nezbytná, pokud potřebujete rozdělit velký soubor na více čárových kódů.

```csharp
    // Macro PDF417 metadata
    generator.Parameters.Barcode.Pdf417.MacroPdf417FileID = 12345678;
    generator.Parameters.Barcode.Pdf417.MacroPdf417SegmentID = 12;
    generator.Parameters.Barcode.Pdf417.MacroPdf417SegmentsCount = 20;
    generator.Parameters.Barcode.Pdf417.MacroPdf417FileName = "file01";
    generator.Parameters.Barcode.Pdf417.MacroPdf417Checksum = 1234; // CCITT‑16 example
    generator.Parameters.Barcode.Pdf417.MacroPdf417FileSize = 400_000; // bytes
    generator.Parameters.Barcode.Pdf417.MacroPdf417TimeStamp = new DateTime(2019, 11, 1);
    generator.Parameters.Barcode.Pdf417.MacroPdf417Addressee = "street";
    generator.Parameters.Barcode.Pdf417.MacroPdf417Sender = "aspose";
    generator.Parameters.Barcode.Pdf417.MacroPdf417Terminator = Pdf417MacroTerminator.Set;
```

*Proč je to důležité:* Každá vlastnost přímo mapuje na segment řídícího bloku Macro PDF417. Když skener načte čárový kód, může pomocí těchto hodnot zrekonstruovat původní soubor.

### Krok 4: Uložení čárového kódu jako PNG obrázku

Nakonec zapište vygenerovaný čárový kód na disk. Volba `BarCodeImageFormat.Png` vytvoří bezztrátový obrázek, který zachová ostré hrany.

```csharp
    // Persist the barcode as PNG
    string outputPath = @"YOUR_DIRECTORY\ExtPDF417Meta.png";
    generator.Save(outputPath, BarCodeImageFormat.Png);
}
```

> **Výsledek:** Po spuštění programu se v určené složce objeví soubor `ExtPDF417Meta.png`. Otevřením souboru uvidíte vysoce kontrastní Macro PDF417 čárový kód, který kóduje jak text payloadu, tak metadata, která jste nastavili.

## aspose barcode pdf417: ověření výsledku

Můžete potvrdit, že čárový kód obsahuje očekávaná data pomocí libovolné PDF417 skenovací aplikace (existuje mnoho bezplatných mobilních aplikací). Naskenujte PNG a zkontrolujte, že:

* Lidsky čitelný text odpovídá **Åspóse.Barcóde©**.  
* Metadata (File ID, Segment ID atd.) jsou viditelná v podrobném zobrazení skeneru.

Pokud skener hlásí chyby, zkontrolujte následující:

* `XDimension` není nastavena pod 1 pixel.  
* Všechna číselná metadata spadají do rozsahů definovaných specifikací PDF417 (např. File ID ≤ 2³²‑1).  
* Cesta k souboru je zapisovatelná; jinak bude vyhozena výjimka `UnauthorizedAccessException`.

## Běžné varianty a okrajové případy

| Situace | Úprava |
|-----------|------------|
| **Unicode znaky způsobují problémy s kódováním** | Ujistěte se, že zdrojový soubor je uložen v kódování UTF‑8 a použijte `EncodeTypes.MacroPdf417` (který podporuje Unicode). |
| **Velké soubory vyžadují více než 20 segmentů** | Zvyšte `MacroPdf417SegmentsCount` podle potřeby; maximální podporovaná hodnota je 999. |
| **Vyšší rozlišení pro tisk** | Zvyšte `XDimension.Pixels` na 4 nebo 5 a exportujte jako `BarCodeImageFormat.Tiff` pro výstup kompatibilní s CMYK. |
| **Běh na .NET Framework 4.6** | Stejný kód funguje; stačí odkazovat na odpovídající verzi Aspose.BarCode DLL. |

## Kompletní, spustitelný příklad

Zkopírujte blok níže do nového konzolového projektu (`dotnet new console`) a nahraďte `YOUR_DIRECTORY` platnou cestou ke složce na vašem počítači.

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

namespace BarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // Initialise the generator for Macro PDF417
            using (BarcodeGenerator generator = new BarcodeGenerator(
                       EncodeTypes.MacroPdf417,
                       "Åspóse.Barcóde©"))
            {
                // Appearance settings
                generator.Parameters.Barcode.XDimension.Pixels = 2;
                generator.Parameters.Barcode.Pdf417.Columns = 5;

                // Macro PDF417 metadata
                generator.Parameters.Barcode.Pdf417.MacroPdf417FileID = 12345678;
                generator.Parameters.Barcode.Pdf417.MacroPdf417SegmentID = 12;
                generator.Parameters.Barcode.Pdf417.MacroPdf417SegmentsCount = 20;
                generator.Parameters.Barcode.Pdf417.MacroPdf417FileName = "file01";
                generator.Parameters.Barcode.Pdf417.MacroPdf417Checksum = 1234;
                generator.Parameters.Barcode.Pdf417.MacroPdf417FileSize = 400_000;
                generator.Parameters.Barcode.Pdf417.MacroPdf417TimeStamp = new DateTime(2019, 11, 1);
                generator.Parameters.Barcode.Pdf417.MacroPdf417Addressee = "street";
                generator.Parameters.Barcode.Pdf417.MacroPdf417Sender = "aspose";
                generator.Parameters.Barcode.Pdf417.MacroPdf417Terminator = Pdf417MacroTerminator.Set;

                // Save as PNG
                string outputPath = @"YOUR_DIRECTORY\ExtPDF417Meta.png";
                generator.Save(outputPath, BarCodeImageFormat.Png);
                Console.WriteLine($"Barcode image saved to: {outputPath}");
            }
        }
    }
}
```

Spuštěním programu se vypíše potvrzovací řádek a vytvoří se PNG soubor. Otevřete obrázek libovolným prohlížečem, abyste viděli vygenerovaný čárový kód.

## Závěr

Tento tutoriál vám ukázal, jak **vytvořit obrázek čárového kódu** pomocí implementace **Macro PDF417** v Aspose.BarCode. Nainstalovali jste knihovnu, nakonfigurovali vzhled i metadata, uložili výsledek a ověřili výstup.  

Odtud můžete dále zkoumat další **tutorial generátoru čárových kódů**


## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto průvodci. Každý zdroj obsahuje kompletní funkční ukázky kódu s podrobnými vysvětleními, aby vám pomohl zvládnout další funkce API a prozkoumat alternativní přístupy ve vlastních projektech.

- [Vytvořit PDF417 čárový kód v C# pomocí Aspose.BarCode – krok za krokem](/barcode/english/net/compact-pdf417-encoding/create-pdf417-barcode-in-c-using-aspose-barcode-step-by-step/)
- [Jak vytvořit PDF417 čárový kód obrázek v C# s možnostmi Macro PDF417](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-image-in-c-with-macro-pdf417-op/)
- [Jak číst čárové kódy z obrázku v C# pomocí Aspose.BarCode – krok za krokem](/barcode/english/net/one-dimensional-barcode-types/how-to-read-barcodes-from-image-using-c-step-by-step-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}