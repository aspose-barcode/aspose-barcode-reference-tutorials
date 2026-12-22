---
category: barcode
date: 2026-12-22
description: Vytvořte PDF417 čárový kód v C# a naučte se, jak vytvořit PNG obrázek
  s vlastním rozložením — rychlý průvodce generováním čárových kódů.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- generate PDF417 barcode
- how to create pdf417
- create barcode png
- PDF417 C# example
- Aspose.BarCode tutorial
language: cs
lastmod: 2026-12-22
og_description: Vygenerujte čárový kód PDF417 v C# a naučte se, jak vytvořit PNG obrázek
  s vlastním rozvržením. Postupujte podle kompletního příkladu a získejte připravený
  soubor s čárovým kódem.
og_image_alt: Generated PDF417 barcode saved as a PNG file
og_title: Generujte čárový kód PDF417 a vytvořte PNG čárového kódu v C# – krok za
  krokem.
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
title: Generovat čárový kód PDF417 a vytvořit PNG čárového kódu v C#
url: /cs/net/compact-pdf417-encoding/generate-pdf417-barcode-and-create-barcode-png-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Vytvořte PDF417 čárový kód a vytvořte PNG soubor čárového kódu v C#

Pokud potřebujete **vytvořit PDF417 čárový kód** pro palubní vstupenku, lístek nebo inventární štítek, tento návod vám přesně ukáže, jak to provést v C#. V prvních několika řádcích uvidíte kompletní, spustitelný příklad, který vytvoří PDF417 čárový kód a uloží jej jako PNG obrázek. Také se naučíte **jak vytvořit PDF417** s vlastním rozvržením, aby čárový kód přesně odpovídal požadované velikosti.

Tento tutoriál pokrývá vše, co potřebujete:

* Požadovaný NuGet balíček a jmenné prostory.  
* Krok‑za‑krokem kód, který inicializuje generátor, konfiguruje sloupce, řádky a korekci chyb, a zapisuje PNG soubor.  
* Tipy pro práci s dlouhými řetězci dat, úpravu rozlišení obrázku a vložení čárového kódu do PDF dokumentu.

Předchozí zkušenost s knihovnami čárových kódů není vyžadována – stačí základní .NET vývojové prostředí.

## Požadavky

* .NET 6.0 SDK nebo novější (kód také funguje s .NET Core 3.1+).  
* Visual Studio 2022, VS Code nebo jakékoli IDE kompatibilní s C#.  
* NuGet balíček **Aspose.BarCode for .NET** (nebo jakákoli knihovna, která poskytuje `BarcodeGenerator` s `EncodeTypes.Pdf417`). Nainstalujte jej pomocí:

```bash
dotnet add package Aspose.BarCode
```

## Krok 1: Inicializace generátoru PDF417 čárového kódu

První řádek vytvoří instanci `BarcodeGenerator`, řekne knihovně, aby použila symbologii PDF417, a poskytne data, která chcete zakódovat.

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

// ...

// Step 1: Initialize a PDF417 barcode generator with the desired data
BarcodeGenerator generator = new BarcodeGenerator(
    EncodeTypes.Pdf417,
    "https://example.com/flight/AB1234");
```

**Proč je to důležité** – `EncodeTypes.Pdf417` vybírá 2‑D standard PDF417, který může uložit až 1 800 znaků. Konstruktor také ověřuje délku dat, takže při příliš dlouhém řetězci získáte výjimku již na začátku.

## Krok 2: Konfigurace vlastního rozvržení (sloupce, řádky a korekce chyb)

PDF417 vám umožňuje řídit počet sloupců a řádků, což přímo ovlivňuje šířku a výšku čárového kódu. Úprava těchto hodnot vám pomůže umístit čárový kód do předdefinované velikosti štítku.

```csharp
// Step 2: Configure a custom layout by setting columns, rows, and error correction
generator.Parameters.Barcode.Pdf417.Columns = 4;          // Number of data columns
generator.Parameters.Barcode.Pdf417.Rows = 9;             // Number of rows (height)
generator.Parameters.Barcode.Pdf417.ErrorLevel = 5;      // Range 0‑8, higher = more redundancy
```

**Proč byste mohli měnit tato nastavení**  

* **Columns** ovlivňuje horizontální velikost; méně sloupců dělá čárový kód užší.  
* **Rows** ovlivňuje vertikální velikost; více řádků zvyšuje výšku, ale zlepšuje čitelnost na skenerech s nízkým rozlišením.  
* **ErrorLevel** přidává redundantní data, užitečné, když může být čárový kód poškozen nebo tištěn na médiu nízké kvality.

## Krok 3: Uložení čárového kódu jako PNG obrázek

PNG je bezztrátový formát, což ho činí ideálním pro tisk a zobrazení na obrazovce. Metoda `Save` zapíše vygenerovaný obrázek na disk.

```csharp
using System;
using System.IO;

// Step 3: Save the generated barcode as a PNG image
string outputPath = Path.Combine(Directory.GetCurrentDirectory(), "CustomPdf417.png");
generator.Save(outputPath, BarCodeImageFormat.Png);
Console.WriteLine($"Barcode saved to {outputPath}");
```

**Co uvidíte** – Soubor pojmenovaný `CustomPdf417.png` se objeví ve složce projektu. Po jeho otevření uvidíte čistý PDF417 čárový kód, který zakóduje URL, kterou jste zadali.

## Kompletní, spustitelný příklad

Vytvořte nový konzolový projekt (`dotnet new console`), nahraďte vygenerovaný `Program.cs` kódem níže a spusťte jej. Program vytvoří PNG soubor ve stejné složce jako spustitelný soubor.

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

**Očekávaný výstup v konzoli**

```
Barcode saved to C:\Path\To\Your\Project\CustomPdf417.png
```

Otevřete PNG soubor v libovolném prohlížeči obrázků a ověřte, že čárový kód byl vygenerován správně.

## Práce s dlouhými řetězci dat

PDF417 může zakódovat až 1 800 znaků, ale výchozí nastavení sloupců/řádků nemusí být dostatečné pro velmi dlouhé řetězce. Pokud obdržíte `ArgumentException` o nedostatku řádků, nechte knihovnu vypočítat optimální velikost:

```csharp
generator.Parameters.Barcode.Pdf417.AutoSize = true;
```

Nastavení `AutoSize` na `true` umožní Aspose automaticky zvolit kombinaci sloupců/řádků, která odpovídá datům, čímž se eliminuje potřeba ručního ladění.

## Vložení čárového kódu do PDF (volitelné)

Pokud potřebujete čárový kód uvnitř PDF zprávy, můžete jej uložit do `MemoryStream` a přidat do dokumentu Aspose.PDF bez zápisu mezilehlého souboru:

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

Tento přístup udržuje vše v paměti, což je rychlejší pro webové služby, které generují PDF za běhu.

## Časté úskalí a jak se jim vyhnout

| Problém                              | Příčina                                 | Řešení |
|--------------------------------------|----------------------------------------|--------|
| Čárový kód je při tisku rozmazaný   | PNG uloženo s nízkým DPI               | Nastavte `generator.Parameters.ImageResolution = 300;` před voláním `Save`. |
| Skener nedokáže čárový kód přečíst   | Nedostatečná korekce chyb               | Zvyšte `ErrorLevel` (0‑8). |
| Výjimka soubor‑nenalezen              | Neplatná výstupní cesta                 | Použijte `Path.Combine(Directory.GetCurrentDirectory(), ...)` nebo zadejte absolutní cestu. |
| Data jsou oříznuta                    | Data překračují 1 800 znaků             | Rozdělte data do více čárových kódů nebo přejděte na symbologii s vyšší kapacitou (např. QR). |

## Profesionální tip: Přidání lidsky čitelného textu

Pokud chcete, aby zakódovaná hodnota byla zobrazena pod čárovým kódem, povolte popisek:

```csharp
generator.Parameters.Barcode.CodeText = "Flight AB1234";
generator.Parameters.Barcode.ShowCodeText = true;
```

Text bude automaticky vykreslen při uložení obrázku.

## Závěr

Nyní víte, jak **vytvořit PDF417 čárový kód** v C# a **vytvořit PNG soubory čárových kódů** s vlastním rozvržením. Kompletní příklad zahrnuje inicializaci, konfiguraci rozvržení, ladění korekce chyb, rozlišení obrázku a ukládání souboru. Volitelné sekce

## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto návodu. Každý zdroj obsahuje kompletní funkční příklady kódu s podrobnými vysvětleními, které vám pomohou zvládnout další funkce API a prozkoumat alternativní přístupy k implementaci ve vašich projektech.

- [How to Generate PDF417 Barcode with Aspose – Complete Guide](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-with-aspose-complete-guide/)
- [Create a PDF417 barcode with custom layout in C# using Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-with-custom-layout-in-c/)
- [How to generate PDF417 barcode in C# – compact example](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-compact-example/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}