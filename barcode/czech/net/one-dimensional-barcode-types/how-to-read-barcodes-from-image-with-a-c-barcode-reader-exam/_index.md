---
category: general
date: 2026-12-22
description: Naučte se číst čárové kódy z obrázku v C# pomocí kompletního příkladu
  čtečky čárových kódů, který zvládá pole Macro PDF417.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- read barcodes from image
- c# barcode reader example
- macro pdf417 decoding
- barcode processing C#
- Aspose.BarCode tutorial
language: cs
lastmod: 2026-12-22
og_description: Čtěte čárové kódy z obrázku v C# pomocí kompletního příkladu čtečky
  čárových kódů. Postupujte podle průvodce krok po kroku pro dekódování Macro PDF417
  a přístup k rozšířeným polím.
og_image_alt: Screenshot showing C# console output after reading barcodes from an
  image
og_title: Čtení čárových kódů z obrázku v C# – kompletní příklad čtečky čárových kódů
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
title: Jak číst čárové kódy z obrázku pomocí příkladu čtečky čárových kódů v C#
url: /cs/net/one-dimensional-barcode-types/how-to-read-barcodes-from-image-with-a-c-barcode-reader-exam/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak číst čárové kódy z obrázku pomocí příkladu čtečky čárových kódů v C#

Pokud potřebujete **číst čárové kódy z obrázku** v .NET aplikaci, tento průvodce vám ukáže připravený příklad čtečky čárových kódů v C#. Na konci tutoriálu budete mít konzolový program, který dekóduje čárový kód Macro PDF417, vypíše základní data a získá rozšířené pole Macro PDF417.

Čtení čárových kódů z obrázku je běžnou požadavkem pro inventární systémy, digitalizaci dokumentů a mobilní skenovací aplikace. Přístup předvedený zde funguje s libovolným souborem obrázku podporovaným knihovnou čárových kódů a lze jej přizpůsobit i pro jiné symbologie čárových kódů.

## Předpoklady

* .NET 6 SDK nebo novější nainstalovaný (kód také kompiluje s .NET Framework 4.7.2+)
* Vývojové prostředí C# jako Visual Studio 2022, Visual Studio Code nebo Rider
* NuGet balíček **Aspose.BarCode for .NET** (poskytuje třídy `BarCodeReader`, `DecodeType` a `BarCodeResult`)
* Soubor obrázku, který obsahuje čárový kód Macro PDF417 (např. `MacroPdf417.png`)

Přidejte knihovnu do svého projektu pomocí následujícího příkazu:

```bash
dotnet add package Aspose.BarCode
```

## Čtení čárových kódů z obrázku – nastavení čtečky

Vytvořte nový konzolový projekt a odkažte na knihovnu čárových kódů.

```bash
dotnet new console -n BarcodeReaderDemo
cd BarcodeReaderDemo
dotnet add package Aspose.BarCode
```

Otevřete `Program.cs` a přidejte požadované `using` direktivy:

```csharp
using System;
using Aspose.BarCode.BarCodeRecognition;
```

Tyto jmenné prostory zpřístupňují třídy `BarCodeReader`, `DecodeType` a třídy výsledků, které budete používat.

## Krok 1: Inicializace čtečky čárových kódů v C# pro obrázek Macro PDF417

Vytvořte instanci `BarCodeReader`, která ukazuje na soubor obrázku a říká knihovně, kterou symbologii má hledat.

```csharp
// Path to the image that contains the Macro PDF417 barcode
const string imagePath = @"YOUR_DIRECTORY\MacroPdf417.png";

// Create a barcode reader configured for Macro PDF417
using (BarCodeReader macroReader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
{
    // The reader is ready – proceed to decode the image
}
```

*Proč je to důležité*: Specifikování `DecodeType.MacroPdf417` omezuje skenování na formát Macro PDF417, což zlepšuje výkon a zabraňuje falešným pozitivům od jiných typů čárových kódů.

## Krok 2: Dekódování všech čárových kódů přítomných v obrázku

Jeden obrázek může obsahovat více symbolů Macro PDF417. Procházejte kolekci vrácenou metodou `ReadBarCodes()`, abyste zpracovali každý z nich.

```csharp
// Decode every barcode found in the image
foreach (BarCodeResult barcode in macroReader.ReadBarCodes())
{
    // Process each barcode instance
}
```

`ReadBarCodes()` vrací `IEnumerable<BarCodeResult>`, které můžete bezpečně enumerovat uvnitř bloku `using`.

## Krok 3: Výpis základních informací o čárovém kódu

Uvnitř smyčky vypište nejčastější pole: název typu a dekódovaný text.

```csharp
Console.WriteLine($"CodeType: {barcode.CodeTypeName}");
Console.WriteLine($"CodeText: {barcode.CodeText}");
```

`CodeTypeName` vám říká přesnou symbologii (např. “MacroPdf417”), zatímco `CodeText` obsahuje surová data zakódovaná v čárovém kódu.

## Krok 4: Přístup k rozšířeným polím specifickým pro Macro PDF417

Macro PDF417 přidává metadata, která pomáhají rekonstruovat více‑segmentové dokumenty. SDK Aspose.BarCode zpřístupňuje tato pole přes vlastnost `Extended.Pdf417`.

```csharp
Console.WriteLine($"MacroPdf417FileID: {barcode.Extended.Pdf417.MacroPdf417FileID}");
Console.WriteLine($"MacroPdf417SegmentID: {barcode.Extended.Pdf417.MacroPdf417SegmentID}");
Console.WriteLine($"MacroPdf417SegmentCount: {barcode.Extended.Pdf417.MacroPdf417SegmentCount}");
Console.WriteLine($"MacroPdf417FileName: {barcode.Extended.Pdf417.MacroPdf417FileName}");
```

*Proč jsou tato pole užitečná*  

* **MacroPdf417FileID** jednoznačně identifikuje logický soubor napříč všemi segmenty.  
* **MacroPdf417SegmentID** udává pořadové číslo aktuálního segmentu.  
* **MacroPdf417SegmentCount** ukazuje, kolik segmentů patří k souboru.  
* **MacroPdf417FileName** ukládá původní název souboru, který může být použit pro rekonstrukci.

## Kompletní spustitelný příklad

Níže je celý soubor `Program.cs`, který kombinuje všechny kroky. Nahraďte `YOUR_DIRECTORY` skutečnou cestou k vašemu obrázku.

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


## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto průvodci. Každý zdroj obsahuje kompletní funkční ukázky kódu s podrobnými vysvětleními, které vám pomohou zvládnout další funkce API a prozkoumat alternativní přístupy k implementaci ve vašich projektech.

- [c# tutorial čtečky čárových kódů – čtení Macro PDF417 čárových kódů krok za krokem pomocí GroupDocs.Barcode](/barcode/english/net/compact-pdf417-encoding/c-barcode-reader-tutorial-read-macro-pdf417-barcodes-step-by/)
- [Jak číst macro PDF417 čárový kód v C# s Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-read-macro-pdf417-barcode-in-c-with-aspose-barcode/)
- [Jak dekódovat PDF417 čárové kódy v C# a číst obrázek čárového kódu v C#](/barcode/english/net/compact-pdf417-encoding/how-to-decode-pdf417-barcodes-in-c-and-read-barcode-image-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}