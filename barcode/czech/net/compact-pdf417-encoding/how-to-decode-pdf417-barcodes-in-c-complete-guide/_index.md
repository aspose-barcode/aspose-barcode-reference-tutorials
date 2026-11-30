---
category: general
date: 2026-11-30
description: Naučte se, jak dekódovat PDF417 čárové kódy v C# s Aspose.BarCode. Tento
  průvodce krok za krokem také ukazuje, jak číst obrázky čárových kódů a efektivně
  zpracovávat více čárových kódů.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to decode pdf417
- how to read barcode
- read multiple barcodes
language: cs
lastmod: 2026-11-30
og_description: Jak dekódovat čárové kódy PDF417 v C# pomocí Aspose.BarCode. Postupujte
  podle tohoto návodu a naučte se číst obrázky čárových kódů a načítat více čárových
  kódů najednou.
og_image_alt: Screenshot showing how to decode PDF417 barcodes in C#
og_title: Jak dekódovat čárové kódy PDF417 v C# – rychlý, kompletní návod
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Learn how to decode PDF417 barcodes in C# with Aspose.BarCode. This
    step‑by‑step guide also shows how to read barcode images and read multiple barcodes
    efficiently.
  headline: How to decode PDF417 barcodes in C# – complete guide
  type: TechArticle
- description: Learn how to decode PDF417 barcodes in C# with Aspose.BarCode. This
    step‑by‑step guide also shows how to read barcode images and read multiple barcodes
    efficiently.
  name: How to decode PDF417 barcodes in C# – complete guide
  steps:
  - name: Create a `BarCodeReader` for a Macro PDF417 image
    text: '```csharp using Aspose.BarCode; using Aspose.BarCode.ReadEngine;'
  - name: Read all barcodes found in the image
    text: Macro PDF417 can embed several segments into a single image, so you must
      iterate over the results.
  - name: Output basic information and Macro PDF417 metadata
    text: '```csharp foreach (BarCodeResult barcodeResult in barcodeReader.ReadBarCodes())
      { Console.WriteLine($"CodeType: {barcodeResult.CodeTypeName}"); Console.WriteLine($"CodeText:
      {barcodeResult.CodeText}");'
  - name: Handle edge cases and common pitfalls
    text: '| Situation | What to watch for | Recommended fix | |-----------|-------------------|-----------------|
      | **No barcode found** | `ReadBarCodes()` returns an empty collection. | Check
      `if (!barcodeReader.ReadBarCodes().Any())` and log a friendly message. | | **Corrupted
      segment** | Some fields (e.g.,'
  - name: Assemble the full program
    text: Below is the complete, self‑contained console application. Copy it into
      a new `.csproj` and run it; it will decode the PDF417 image and print every
      piece of metadata.
  - name: Example filter for
    text: ' ## What Should You Learn Next?


      The following tutorials cover closely related topics that build on the techniques
      demonstrated in this guide. Each resource includes complete working code examples
      with step-by-step explanations to help you master additional API features and
      explore alternative implementation approaches in your own projects.

      - [How to decode PDF417 and read multiple barcodes in C#](/barcode/english/net/compact-pdf417-encoding/read-multiple-barcodes-c-complete-guide-with-pdf417/)
      - [How to generate PDF417 barcodes in C# with Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcodes-in-c-with-aspose-barcode/)
      - [How to read macro PDF417 barcode in C# with Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-read-macro-pdf417-barcode-in-c-with-aspose-barcode/)

      {{< /blocks/products/pf/tutorial-page-section >}} {{< /blocks/products/pf/main-container
      >}} {{< /blocks/products/pf/main-wrap-class >}} {{< blocks/products/products-backtop-button
      >}}'
  type: HowTo
tags:
- barcode decoding
- PDF417
- C#
title: Jak dekódovat čárové kódy PDF417 v C# – kompletní průvodce
url: /cs/net/compact-pdf417-encoding/how-to-decode-pdf417-barcodes-in-c-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak dekódovat PDF417 čárové kódy v C# – kompletní průvodce

Pokud potřebujete vědět **jak dekódovat PDF417** čárové kódy v .NET aplikaci, tento tutoriál vám poskytne připravené řešení. Uvidíte přesně, jak načíst obrázky s čárovými kódy, extrahovat rozšířené metadata Macro PDF417 a **číst více čárových kódů** ze stejného obrázku.

Příklad používá knihovnu Aspose.BarCode .NET, která podporuje kompletní specifikaci PDF417, včetně rozšíření Macro PDF417, jež nesou informace na úrovni souboru. Na konci tohoto průvodce budete schopni vložit kód do libovolného C# projektu a okamžitě začít dekódovat PDF417 kódy.

## Požadavky

Než začnete, ujistěte se, že máte:

* .NET 6.0 nebo novější (kód funguje také s .NET Framework 4.7+)
* Aktuální verzi **Aspose.BarCode for .NET** NuGet balíčku  
  ```bash
  dotnet add package Aspose.BarCode
  ```
* Soubor s obrázkem, který obsahuje Macro PDF417 čárový kód (například `ExtPDF417Meta.png`)
* Základní znalosti C# konzolových aplikací

Žádné další SDK ani externí nástroje nejsou potřeba.

## Jak dekódovat PDF417 čárové kódy – krok za krokem

Následující sekce vás provede každou částí procesu. Hlavní klíčové slovo se objevuje v nadpisu pro SEO, zatímco sekundární klíčová slova jsou přirozeně zapracována do textu.

### Krok 1: Vytvořit `BarCodeReader` pro obrázek s Macro PDF417

```csharp
using Aspose.BarCode;
using Aspose.BarCode.ReadEngine;

// Specify the path to your barcode image and the decode type.
using (BarCodeReader barcodeReader = new BarCodeReader(
           "YOUR_DIRECTORY/ExtPDF417Meta.png",
           DecodeType.MacroPdf417))
{
    // The reader is now ready to scan the image.
}
```

**Proč je tento krok důležitý** – Třída `BarCodeReader` je vstupním bodem pro **jak číst data z čárového kódu**. Předáním `DecodeType.MacroPdf417` říkáte enginu, aby hledal formát PDF417 **a** jeho Macro rozšíření, která nesou metadata na úrovni souboru, jako jsou ID segmentů a časová razítka.

### Krok 2: Přečíst všechny čárové kódy nalezené na obrázku

Macro PDF417 může vložit několik segmentů do jednoho obrázku, takže je třeba iterovat přes výsledky.

```csharp
// Step 2: Read all barcodes found in the image
foreach (BarCodeResult barcodeResult in barcodeReader.ReadBarCodes())
{
    // Process each barcodeResult inside the loop.
}
```

**Jak to řeší „číst více čárových kódů“** – `ReadBarCodes()` vrací kolekci, nikoli jen jediný výsledek. Toto je doporučený způsob, jak **číst více čárových kódů**, když se objeví společně (např. naskládané PDF417 symboly).

### Krok 3: Vypsat základní informace a metadata Macro PDF417

```csharp
foreach (BarCodeResult barcodeResult in barcodeReader.ReadBarCodes())
{
    Console.WriteLine($"CodeType: {barcodeResult.CodeTypeName}");
    Console.WriteLine($"CodeText: {barcodeResult.CodeText}");

    // Macro PDF417 specific fields
    Console.WriteLine($"MacroPdf417FileID: {barcodeResult.Extended.Pdf417.MacroPdf417FileID}");
    Console.WriteLine($"MacroPdf417SegmentID: {barcodeResult.Extended.Pdf417.MacroPdf417SegmentID}");
    Console.WriteLine($"MacroPdf417SegmentsCount: {barcodeResult.Extended.Pdf417.MacroPdf417SegmentsCount}");
    Console.WriteLine($"MacroPdf417FileName: {barcodeResult.Extended.Pdf417.MacroPdf417FileName}");
    Console.WriteLine($"MacroPdf417Checksum: {barcodeResult.Extended.Pdf417.MacroPdf417Checksum}");
    Console.WriteLine($"MacroPdf417FileSize: {barcodeResult.Extended.Pdf417.MacroPdf417FileSize}");
    Console.WriteLine($"MacroPdf417TimeStamp: {barcodeResult.Extended.Pdf417.MacroPdf417TimeStamp}");
    Console.WriteLine($"MacroPdf417Addressee: {barcodeResult.Extended.Pdf417.MacroPdf417Addressee}");
    Console.WriteLine($"MacroPdf417Sender: {barcodeResult.Extended.Pdf417.MacroPdf417Sender}");
    Console.WriteLine($"MacroPdf417Terminator: {barcodeResult.Extended.Pdf417.MacroPdf417Terminator}");
}
```

**Vysvětlení** – Každý `BarCodeResult` obsahuje obecná pole (`CodeTypeName`, `CodeText`) plus objekt `Extended.Pdf417`, který ukládá metadata Macro PDF417. Tyto vlastnosti vám umožní zrekonstruovat původní soubor, který byl rozdělen do několika PDF417 segmentů.

#### Očekávaný výstup v konzoli

```
CodeType: MacroPdf417
CodeText: https://example.com/document.pdf
MacroPdf417FileID: 12345
MacroPdf417SegmentID: 1
MacroPdf417SegmentsCount: 3
MacroPdf417FileName: document.pdf
MacroPdf417Checksum: 0x1A2B
MacroPdf417FileSize: 254321
MacroPdf417TimeStamp: 2023-04-01T12:34:56Z
MacroPdf417Addressee: John Doe
MacroPdf417Sender: Acme Corp
MacroPdf417Terminator: True
```

Pokud obrázek obsahuje tři segmenty, smyčka vytiskne tři podobné bloky, každý s jiným `MacroPdf417SegmentID`.

### Krok 4: Ošetřit okrajové případy a běžné úskalí

| Situace | Na co si dát pozor | Doporučené řešení |
|-----------|-------------------|-----------------|
| **Žádný čárový kód nenalezen** | `ReadBarCodes()` vrací prázdnou kolekci. | Zkontrolujte `if (!barcodeReader.ReadBarCodes().Any())` a zaznamenejte přátelskou zprávu. |
| **Poškozený segment** | Některá pole (např. `MacroPdf417Checksum`) mohou být `null`. | Ošetřete každou vlastnost pomocí operátoru null‑coalescing (`?? "N/A"`). |
| **Velké obrázky** | Dekódování může být pomalejší u vysokých rozlišení PNG. | Zmenšete obrázek na maximální šířku 1500 px před předáním čtečce. |
| **Více typů čárových kódů** | Obrázek může také obsahovat QR kódy. | Inicializujte čtečku s `DecodeType.AllSupported` a filtrujte výsledky podle `CodeTypeName`. |

Tyto tipy zvyšují spolehlivost při implementaci **jak číst data z čárového kódu** v produkčních systémech.

### Krok 5: Sestavit kompletní program

Níže je kompletní, samostatná konzolová aplikace. Zkopírujte ji do nového `.csproj` a spusťte; dekóduje PDF417 obrázek a vytiskne všechna metadata.

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.ReadEngine;

class Program
{
    static void Main()
    {
        // Path to the image that contains one or more Macro PDF417 barcodes.
        const string imagePath = "YOUR_DIRECTORY/ExtPDF417Meta.png";

        // Initialise the reader for MacroPdf417.
        using (BarCodeReader barcodeReader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
        {
            var results = barcodeReader.ReadBarCodes();

            if (results.Count == 0)
            {
                Console.WriteLine("No PDF417 barcodes were detected in the image.");
                return;
            }

            // Iterate over each detected barcode – this is how you read multiple barcodes.
            foreach (BarCodeResult result in results)
            {
                Console.WriteLine($"CodeType: {result.CodeTypeName}");
                Console.WriteLine($"CodeText: {result.CodeText}");

                // Macro PDF417 metadata – may be null if the image lacks extensions.
                var pdf417 = result.Extended?.Pdf417;
                if (pdf417 != null)
                {
                    Console.WriteLine($"MacroPdf417FileID: {pdf417.MacroPdf417FileID ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417SegmentID: {pdf417.MacroPdf417SegmentID ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417SegmentsCount: {pdf417.MacroPdf417SegmentsCount ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417FileName: {pdf417.MacroPdf417FileName ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417Checksum: {pdf417.MacroPdf417Checksum ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417FileSize: {pdf417.MacroPdf417FileSize ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417TimeStamp: {pdf417.MacroPdf417TimeStamp ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417Addressee: {pdf417.MacroPdf417Addressee ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417Sender: {pdf417.MacroPdf417Sender ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417Terminator: {pdf417.MacroPdf417Terminator ?? "N/A"}");
                }
                else
                {
                    Console.WriteLine("Macro PDF417 metadata not available.");
                }

                Console.WriteLine(new string('-', 40));
            }
        }
    }
}
```

**Proč je to doporučený přístup** – Program následuje přesně sekvenci potřebnou pro **jak dekódovat PDF417**: vytvořit čtečku, zavolat `ReadBarCodes()`, projít výsledky a bezpečně přistupovat k rozšířeným polím. Všechny potřebné `using` direktivy jsou zahrnuty a kód se zkompiluje s jedinou NuGet referencí.

## Jak efektivně číst obrázky s čárovými kódy

Když potřebujete detekovat jen jeden typ čárového kódu, nahraďte `DecodeType.MacroPdf417` za `DecodeType.Pdf417`. Pokud chcete univerzální skener, který automaticky zvolí nejlepší algoritmus, použijte `DecodeType.AllSupported`. Tato flexibilita vám umožní odpovědět na širší otázku **jak číst data z čárového kódu** v mnoha scénářích bez změny jádra logiky.

## Čtení více čárových kódů z jednoho obrázku

Metoda `ReadBarCodes()` vrací `BarCodeResultCollection`. I když obrázek obsahuje jen jeden PDF417 symbol, kolekce stále funguje, což znamená, že můžete vždy psát kód, který **čte více čárových kódů** bez dalších podmínek. Pro obrázky, které kombinují různé symbologie (např. PDF417 + QR), stejná smyčka odhalí každý z nich a můžete filtrovat podle `result.CodeTypeName`.

### Příklad filtru pro

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}