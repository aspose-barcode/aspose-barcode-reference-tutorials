---
category: barcode
date: 2026-12-30
description: Rychle generujte čárový kód PDF417 v C#. Naučte se, jak povolit kompaktní
  režim, nastavit počet sloupců a uložit výsledek jako PNG obrázek.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- generate PDF417 barcode in C#
- PDF417 column count
- compact mode PDF417
- Aspose.BarCode C#
- barcode image format PNG
language: cs
lastmod: 2026-12-30
og_description: Vytvořte čárový kód PDF417 v C# pomocí Aspose.BarCode. Tento návod
  ukazuje, jak povolit kompaktní režim, nastavit sloupce a vytvořit PNG obrázek.
og_image_alt: Compact PDF417 barcode rendered as a PNG image
og_title: Generování čárového kódu PDF417 v C# – tutoriál kompaktního režimu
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
title: Vytvořte čárový kód PDF417 v C# s kompaktním režimem – krok za krokem
url: /cs/net/compact-pdf417-encoding/generate-pdf417-barcode-in-c-with-compact-mode-step-by-step/
---

# Vytvoření PDF417 čárového kódu v C# s kompaktním režimem – krok za krokem

Pokud potřebujete **vytvořit PDF417 čárový kód v C#**, tento návod vás provede kompletním, připraveným řešením. Uvidíte, jak knihovna Aspose.BarCode vytvoří kompaktní PDF417 symbol, přizpůsobí velikost modulu a uloží výsledek jako PNG soubor.

Vytváření PDF417 čárového kódu je běžné, když musíte zakódovat velké množství dat pro vstupenky, palubní průkazy nebo štítky inventáře. Na konci tohoto tutoriálu budete mít samostatný konzolový program, který vytvoří obrázek kompaktního PDF417 čárového kódu pomocí jen několika řádků kódu.

## Co tento tutoriál pokrývá

* Instalace NuGet balíčku **Aspose.BarCode**.  
* Konfigurace X‑dimenze (velikost modulu) a počtu sloupců.  
* Aktivace kompaktního režimu zkrácením symbolu.  
* Uložení čárového kódu jako PNG obrázku a ověření výstupu.  

**Požadavky**: .NET 6+ SDK, IDE kompatibilní s C# (Visual Studio, VS Code, Rider) a internetové připojení pro instalaci NuGet balíčku. Předchozí zkušenost s čárovými kódy není nutná.

## Krok 1: Instalace knihovny Aspose.BarCode

Otevřete terminál ve složce projektu a spusťte:

```bash
dotnet add package Aspose.BarCode
```

Balíček `Aspose.BarCode` poskytuje třídy `BarcodeGenerator`, `EncodeTypes` a výčtový typ `BarCodeImageFormat`, které jsou použity v příkladu.

## Krok 2: Vytvoření kostry konzolové aplikace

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

### Proč je každá řádka důležitá

* **Inicializace generátoru** – `EncodeTypes.Pdf417` vybírá symbologii PDF417. Ukázkový text demonstruje podporu Unicode; PDF417 může kódovat libovolnou 8‑bitovou znakovou sadu.  
* **X‑dimenze** – Řídí fyzickou velikost každého modulu (nejmenšího černého nebo bílého čtverečku). Hodnota `2` pixelů poskytuje ostrý obrázek vhodný pro většinu obrazovek.  
* **Sloupce** – Nastavuje šířku čárového kódu. Méně sloupců zúží symbol, ale zvýší počet řádků.  
* **Kompaktní režim** – Nastavení `Truncate = true` odstraňuje zbytečné řádky vycpávky a vytváří těsnější symbol.  
* **Uložení** – Metoda `Save` zapíše obrázek na disk. `BarCodeImageFormat.Png` poskytuje bezztrátovou kompresi, ideální pro další zpracování nebo tisk.

## Další nastavení PDF417, která mohou být užitečná

| Nastavení | Popis | Typická hodnota |
|-----------|-------|-----------------|
| `generator.Parameters.Barcode.Pdf417.Rows` | Maximální počet řádků; `0` nechá knihovnu vypočítat automaticky. | `0` |
| `generator.Parameters.Barcode.Pdf417.ErrorLevel` | Úroveň korekce chyb (0‑8). Vyšší hodnoty zvyšují redundanci. | `2` |
| `generator.Parameters.Barcode.Pdf417.SecurityLevel` | Počet kódových slov pro korekci chyb. | `2` |
| `generator.Parameters.Barcode.Pdf417.Margin` | Bílý okraj kolem čárového kódu (pixely). | `10` |

Experimentujte s těmito hodnotami, abyste splnili konkrétní požadavky skeneru nebo vizuální omezení.

## Jak funguje kompaktní režim – podrobnější pohled

Kompaktní režim funguje **zkrácením** symbolu po posledním řádku s daty. Knihovna určí minimální počet řádků potřebných k uložení vašeho payloadu a zahodí všechny prázdné řádky vycpávky. Tím se sníží celková výška, což je zvláště užitečné pro mobilní vstupenky, kde je obrazovka omezená.

> **Tip:** Když povolíte `Truncate`, vždy otestujte čárový kód s vaším cílovým skenerem. Některé starší skenery očekávají plno‑rozměrný symbol a mohou odmítnout zkrácené verze. Moderní skenery však s kompaktním PDF417 nemají problémy.

## Dynamické výpočty počtu sloupců

Pokud potřebujete čárový kód, který se vejde do konkrétní šířky, vypočítejte počet sloupců na základě požadované velikosti modulu:

```csharp
int targetWidthInPixels = 300; // Approx. 2 inches at 150 dpi
int moduleSize = 2;            // Must match XDimension.Pixels
int columns = targetWidthInPixels / moduleSize;
generator.Parameters.Barcode.Pdf417.Columns = Math.Max(1, columns);
```

Úprava počtu sloupců za běhu vám umožní generovat čárové kódy, které se přizpůsobí různým velikostem štítků nebo UI komponentám.

## Očekávaný výstup

Spuštěním programu se vytvoří soubor **CompactPdf417.png** ve složce projektu. Obrázek vypadá podobně jako ilustrace níže:

![Komaptní PDF417 čárový kód vykreslený jako PNG obrázek](https://example.com/placeholder.png){: .center-image alt="Komaptní PDF417 čárový kód vykreslený jako PNG obrázek"}

Čárový kód obsahuje Unicode řetězec `"Åspóse.Barcóde©"` a je vykreslen v kompaktním režimu, takže zabírá méně řádků než standardní PDF417 symbol.

## Časté problémy a jak se jim vyhnout

1. **Unicode znaky se nevykreslují** – Ujistěte se, že zdrojový řetězec je kódován jako UTF‑8. Konstruktor `BarcodeGenerator` to provádí automaticky, ale pokud čtete text ze souboru, otevřete jej s `Encoding.UTF8`.  
2. **X‑dimenze je příliš malá** – Hodnoty pod `1` pixel mohou na vysoce rozlišených tiskárnách způsobit rozmazaný výstup. Držte se `1` px nebo vyšší.  
3. **Nekompatibilita skeneru s kompaktním režimem** – Testujte se skutečným hardwarem. Pokud skener selže, nastavte `Truncate = false` jako záložní řešení.  
4. **Problémy s cestou k souboru** – Použijte absolutní cestu nebo `Path.Combine(Environment.CurrentDirectory, "output.png")`, abyste předešli chybám oprávnění.

## Kompletní přehled zdrojového kódu



## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto návodu. Každý zdroj obsahuje kompletní funkční kódové příklady s krok‑za‑krokem vysvětlením, aby vám pomohl zvládnout další funkce API a prozkoumat alternativní implementační přístupy ve vašich projektech.

- [Generate PDF417 Barcodes with Aspose.BarCode for .NET – Compact PDF417 Encoding](/barcode/english/net/compact-pdf417-encoding/)
- [Generate PDF417 barcode as PNG in C# – step‑by‑step guide](/barcode/english/net/compact-pdf417-encoding/generate-pdf417-barcode-as-png-in-c-step-by-step-guide/)
- [How to generate micro pdf417 barcode in C# – step‑by‑step guide](/barcode/english/net/compact-pdf417-encoding/how-to-generate-micro-pdf417-barcode-in-c-step-by-step-guide/)