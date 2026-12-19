---
category: general
date: 2026-12-19
description: Naučte se, jak vytvořit obrázek čárového kódu v C# – vygenerovat čárový
  kód, nastavit sloupce, nastavit řádky a uložit PNG soubory pomocí Aspose.BarCode.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create barcode image
- how to generate barcode
- how to set columns
- how to set rows
- barcode generator c#
language: cs
lastmod: 2026-12-19
og_description: Rychle vytvořte obrázek čárového kódu v C#. Tento tutoriál ukazuje,
  jak vygenerovat čárový kód, nastavit sloupce, nastavit řádky a uložit soubory PNG
  pomocí Aspose.BarCode.
og_image_alt: C# code generating a barcode image with custom column and row settings
og_title: Vytvořte obrázek čárového kódu v C# – průvodce krok za krokem
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: Learn how to create barcode image in C#—generate a barcode, set columns,
    set rows, and save PNG files using Aspose.BarCode.
  headline: How to create barcode image in C# with Aspose.BarCode
  type: TechArticle
tags:
- barcode
- C#
- Aspose.BarCode
title: How to create barcode image in C# with Aspose.BarCode
url: /cs/python-java/general/how-to-create-barcode-image-in-c-with-aspose-barcode/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak vytvořit obrázek čárového kódu v C# s Aspose.BarCode

Pokud potřebujete **vytvořit obrázek čárového kódu** v .NET aplikaci, tento návod vám ukáže kompletní, připravené řešení. Uvidíte, jak **generovat čárový kód**, upravit počet sloupců, změnit počet řádků a uložit výsledky jako PNG soubory – vše pomocí knihovny Aspose.BarCode pro C#.

Generování čárových kódů je běžná potřeba pro inventární systémy, platformy pro prodej vstupenek a terminály místa prodeje. Na konci tohoto tutoriálu budete mít dva PNG soubory (`DatabarCols4.png` a `DatabarRows3.png`), které ukazují, jak řídit rozvržení DataBar Expanded Stacked čárového kódu.

## Požadavky

Než začnete, ujistěte se, že máte:

* .NET 6.0 SDK nebo novější (kód také funguje s .NET Framework 4.6+)
* Visual Studio 2022 nebo jakékoli IDE kompatibilní s C#
* NuGet referenci na **Aspose.BarCode** (bezplatná zkušební verze stačí pro vývoj)

Balíček můžete přidat z příkazové řádky:

```bash
dotnet add package Aspose.BarCode
```

> **Pro tip:** Pokud plánujete generovat mnoho čárových kódů najednou, znovu použijte jedinou instanci `BarcodeGenerator` a měňte pouze odlišné parametry. Tím snížíte alokace paměti.

## Krok 1: Nastavení výstupní složky

Nejprve rozhodněte, kam budou PNG soubory zapisovány. Níže uvedený kód vytvoří adresář, pokud neexistuje.

```csharp
using System;
using System.IO;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

string outputDir = Path.Combine(Environment.CurrentDirectory, "Barcodes");

// Ensure the folder exists
Directory.CreateDirectory(outputDir);
Console.WriteLine($"Output directory: {outputDir}");
```

## Krok 2: Vytvoření generátoru čárových kódů a vygenerování základního čárového kódu

Krok **jak generovat čárový kód** používá `EncodeTypes.DatabarExpandedStacked`. Tento typ podporuje konfiguraci sloupců i řádků, kterou později upravíme.

```csharp
// Step 2: Create a DataBar Expanded Stacked barcode generator
var barcodeGenerator = new BarcodeGenerator(
    EncodeTypes.DatabarExpandedStacked,
    "Databar Expanded Stacked long");

// The generator now holds a barcode object ready for customization
Console.WriteLine("Barcode generator instantiated.");
```

## Krok 3: Nastavení sloupců – konfigurace 4 sloupců

DataBar čárový kód může být rozdělen do více sloupců. Výchozí nastavení je 1 sloupec, ale můžete jej změnit pomocí vlastnosti `Columns`.

```csharp
// Step 3: Set the number of columns (default rows remain unchanged)
barcodeGenerator.Parameters.Barcode.DataBar.Columns = 4;

// Save the image that reflects the column change
string colsPath = Path.Combine(outputDir, "DatabarCols4.png");
barcodeGenerator.Save(colsPath, BarCodeImageFormat.Png);
Console.WriteLine($"Barcode with 4 columns saved to {colsPath}");
```

**Proč jsou sloupce důležité:** Více sloupců rozprostře data horizontálně, což může být užitečné, když čárový kód musí zapadnout na širokou etiketu nebo když skenovací zařízení očekává konkrétní rozvržení.

## Krok 4: Nastavení řádků – konfigurace 3 řádků

Po uložení obrázku s upraveným počtem sloupců můžete změnit počet řádků. Krok **jak nastavit řádky** to demonstruje.

```csharp
// Step 4: Change the barcode to use a specific number of rows
barcodeGenerator.Parameters.Barcode.DataBar.Rows = 3;

// Save the image that reflects the row change
string rowsPath = Path.Combine(outputDir, "DatabarRows3.png");
barcodeGenerator.Save(rowsPath, BarCodeImageFormat.Png);
Console.WriteLine($"Barcode with 3 rows saved to {rowsPath}");
```

**Proč jsou řádky důležité:** Přidání řádků slouží k vertikálnímu naskládání čárového kódu, což může zmenšit celkovou šířku obrázku a zlepšit čitelnost na úzkých plochách.

## Krok 5: Kompletní zdrojový kód pro rychlé zkopírování

Níže je kompletní, samostatný program. Zkopírujte jej do nového konzolového projektu (`dotnet new console`) a spusťte. Dva PNG soubory se objeví ve složce `Barcodes`.

```csharp
using System;
using System.IO;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

namespace BarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // -----------------------------------------------------------------
            // 1️⃣ Set up output directory
            // -----------------------------------------------------------------
            string outputDir = Path.Combine(Environment.CurrentDirectory, "Barcodes");
            Directory.CreateDirectory(outputDir);
            Console.WriteLine($"Output directory: {outputDir}");

            // -----------------------------------------------------------------
            // 2️⃣ Create the generator (how to generate barcode)
            // -----------------------------------------------------------------
            var barcodeGenerator = new BarcodeGenerator(
                EncodeTypes.DatabarExpandedStacked,
                "Databar Expanded Stacked long");

            // -----------------------------------------------------------------
            // 3️⃣ Set columns (how to set columns)
            // -----------------------------------------------------------------
            barcodeGenerator.Parameters.Barcode.DataBar.Columns = 4;
            string colsPath = Path.Combine(outputDir, "DatabarCols4.png");
            barcodeGenerator.Save(colsPath, BarCodeImageFormat.Png);
            Console.WriteLine($"Saved barcode with 4 columns → {colsPath}");

            // -----------------------------------------------------------------
            // 4️⃣ Set rows (how to set rows)
            // -----------------------------------------------------------------
            barcodeGenerator.Parameters.Barcode.DataBar.Rows = 3;
            string rowsPath = Path.Combine(outputDir, "DatabarRows3.png");
            barcodeGenerator.Save(rowsPath, BarCodeImageFormat.Png);
            Console.WriteLine($"Saved barcode with 3 rows → {rowsPath}");

            // -----------------------------------------------------------------
            // 5️⃣ Finish
            // -----------------------------------------------------------------
            Console.WriteLine("Barcode image creation complete.");
        }
    }
}
```

### Očekávaný výstup

Spuštění programu vypíše zprávy do konzole podobné těmto:

```
Output directory: C:\Projects\BarcodeDemo\Barcodes
Barcode generator instantiated.
Saved barcode with 4 columns → C:\Projects\BarcodeDemo\Barcodes\DatabarCols4.png
Saved barcode with 3 rows → C:\Projects\BarcodeDemo\Barcodes\DatabarRows3.png
Barcode image creation complete.
```

Otevřete oba PNG soubory a podívejte se na vizuální rozdíl:

* **DatabarCols4.png** – jeden řádek rozdělený do čtyř horizontálních sloupců.  
* **DatabarRows3.png** – stejná data naskládaná ve třech vertikálních řádcích.

Oba obrázky jsou platné **obrázky čárových kódů**, které může načíst jakýkoli standardní DataBar čtečka.

## Často kladené otázky a okrajové případy

| Otázka | Odpověď |
|----------|--------|
| *Mohu použít jiný typ čárového kódu?* | Ano. Nahraďte `EncodeTypes.DatabarExpandedStacked` libovolným podporovaným typem (např. `EncodeTypes.Code128`). Nastavení sloupců/řádků platí jen pro rodiny DataBar. |
| *Co když potřebuji jiný formát obrázku?* | Změňte `BarCodeImageFormat.Png` na `Jpeg`, `Bmp` nebo `Gif`. Metoda `Save` automaticky provede konverzi. |
| *Musím generátor uvolnit?* | `BarcodeGenerator` implementuje `IDisposable`. V dlouho běžící službě jej zabalte do `using` bloku nebo zavolejte `Dispose()` po dokončení. |
| *Jak nastavit velikost obrázku?* | Použijte `barcodeGenerator.Parameters.Image.Width` a `Height` před voláním `Save`. |
| *Je bezplatná zkušební verze dostačující pro produkci?* | Zkušební verze odstraňuje vodoznak a je vhodná pro vývoj. Pro produkční nasazení zakupte licenci. |

## Závěr

Nyní víte, jak **vytvořit obrázek čárového kódu** v C# pomocí Aspose.BarCode, jak **generovat čárový kód**, jak **nastavit sloupce** a jak **nastavit řádky**. Kompletní příklad demonstruje celý pracovní postup od nastavení projektu až po uložené PNG soubory.

Dále můžete zkusit:

* Přidání vlastních **barev čárového kódu** (`Parameters.Barcode.ForeColor` / `BackColor`)
* Vložení čárového kódu do PDF pomocí Aspose.PDF
* Generování více čárových kódů ve smyčce pro hromadné označování inventáře

Šťastné programování a nebojte se experimentovat s dalšími symbologiemi čárových kódů a nastaveními obrázků!

## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto návodu. Každý zdroj obsahuje kompletní funkční ukázky kódu s podrobnými vysvětleními, která vám pomohou zvládnout další funkce API a prozkoumat alternativní přístupy ve vašich projektech.

- [Jak nastavit sloupce a řádky čárového kódu s C# BarcodeGenerator](/barcode/english/python-java/general/how-to-set-barcode-columns-and-rows-with-c-barcodegenerator/)
- [Jak generovat čárový kód s vlastní velikostí a uložit obrázek v C#](/barcode/english/python-java/general/how-to-generate-barcode-set-custom-size-and-save-image-in-c/)
- [Jak vytvořit obrázek čárového kódu s Aspose.Barcode v C#](/barcode/english/python-java/general/how-to-create-barcode-image-with-aspose-barcode-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}