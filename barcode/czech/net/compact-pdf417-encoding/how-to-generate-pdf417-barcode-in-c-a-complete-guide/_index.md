---
category: general
date: 2026-11-30
description: Naučte se generovat čárový kód PDF417 v C# a zmenšit jeho velikost. Tento
  krok‑za‑krokem návod ukazuje, jak nastavit velikost čárového kódu a uložit obrázek.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- generate pdf417 barcode
- how to generate barcode image
- how to reduce barcode size
- how to set barcode size
language: cs
lastmod: 2026-11-30
og_description: Rychle generujte čárový kód PDF417 v C#. Postupujte podle tohoto návodu,
  abyste se naučili, jak vytvořit obrázek čárového kódu, zmenšit jeho velikost a nastavit
  velikost čárového kódu pro optimální výsledky.
og_image_alt: generate pdf417 barcode example showing a compact PNG image
og_title: Vytvořte čárový kód PDF417 v C# – kompletní průvodce krok za krokem
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Learn how to generate PDF417 barcode in C# and reduce barcode size.
    This step‑by‑step tutorial shows how to set barcode size and save the image.
  headline: How to generate PDF417 barcode in C# – a complete guide
  type: TechArticle
tags:
- barcode
- PDF417
- C#
- image generation
title: Jak v C# generovat čárový kód PDF417 – kompletní průvodce
url: /cs/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-a-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak generovat PDF417 čárový kód v C# – kompletní průvodce

Pokud potřebujete **vytvořit PDF417 čárový kód** pro mobilní vstupenku, ID kartu nebo štítek zásob, tento tutoriál vám přesně ukáže, jak na to. Ukážeme vám, jak vygenerovat obrázek čárového kódu, zmenšit jeho velikost a nastavit přesné rozměry čárového kódu pomocí několika řádků C# kódu.

V následujících sekcích se naučíte, jak nakonfigurovat generátor čárových kódů, upravit rozměry modulů, zvolit počet sloupců, povolit kompaktní režim a nakonec výsledek uložit jako PNG soubor. Nepotřebujete žádné externí nástroje – stačí knihovna **Aspose.BarCode for .NET** (nebo jakékoli kompatibilní API) a vývojové prostředí .NET.

---

## Co budete potřebovat

Než začnete, ujistěte se, že máte:

* .NET 6.0 nebo novější (kód funguje s .NET Core i .NET Framework)
* Odkaz na NuGet balíček **Aspose.BarCode for .NET** (`Aspose.BarCode`)
* Základní znalosti syntaxe C# a Visual Studio (nebo vašeho preferovaného IDE)

Tyto předpoklady zajistí, že se kód zkompiluje bez další konfigurace.

---

## Generování PDF417 čárového kódu v C# (hlavní krok)

Prvním krokem je vytvořit instanci `BarcodeGenerator` a specifikovat typ `EncodeTypes.Pdf417`. Tím knihovně řeknete, jakou symbologii má použít.

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Step 1: Create a PDF417 barcode generator with the desired text
        BarcodeGenerator barcodeGenerator = new BarcodeGenerator(
            EncodeTypes.Pdf417,               // PDF417 symbology
            "Åspóse.Barcóde©");               // Data to encode (Unicode supported)

        // The rest of the configuration is handled in the next sections
    }
}
```

*Proč je to důležité*: Instancování generátoru s `EncodeTypes.Pdf417` automaticky vybere správná pravidla kódování pro PDF417, což je vrstvený lineární čárový kód schopný uložit velké množství dat.

---

## Jak nastavit velikost čárového kódu – úprava rozměrů modulů

Vizuelní velikost čárového kódu určuje **rozměr modulu (X)**, který definuje šířku nejmenšího prvku. Můžete jej ovládat v pixelech:

```csharp
// Step 2: Define the module (X) dimension in pixels
barcodeGenerator.Parameters.Barcode.XDimension.Pixels = 2;
```

Nastavením `XDimension.Pixels` na **2** získáte kompaktní, ale čitelný čárový kód. Větší hodnoty zvětší celkovou šířku, menší hodnoty kód zúží. Přizpůsobte tuto hodnotu podle DPI tiskárny nebo rozlišení obrazovky.

---

## Jak vygenerovat obrázek čárového kódu – výběr sloupců a formátu

PDF417 umožňuje specifikovat počet sloupců, což ovlivňuje poměr výšky a šířky čárového kódu. Méně sloupců vytvoří vyšší čárový kód; více sloupců jej učiní širším.

```csharp
// Step 3: Set the number of columns for the PDF417 code
barcodeGenerator.Parameters.Barcode.Pdf417.Columns = 3;
```

Po nastavení sloupců můžete obrázek vygenerovat v libovolném podporovaném formátu (PNG, JPEG, BMP atd.). PNG je bezztrátové a dobře funguje ve většině UI scénářů.

---

## Jak zmenšit velikost čárového kódu – povolení kompaktního režimu

Když potřebujete menší stopu, povolte **kompaktní režim** tím, že oříznete čárový kód. Tím se odstraní zbytečné odsazení a sníží se konečná velikost obrázku, aniž by se ohrozila integrita dat.

```csharp
// Step 4: Enable compact mode by truncating the barcode (reduces size)
barcodeGenerator.Parameters.Barcode.Pdf417.Truncate = true;
```

*Tip*: Kompaktní režim je zvláště užitečný pro mobilní aplikace, kde je obrazová plocha omezená.

---

## Uložení vygenerovaného čárového kódu – závěrečný krok

Nakonec zapíšete čárový kód do souboru. Metoda `Save` přijímá cestu k souboru a výčtový typ formátu obrázku.

```csharp
// Step 5: Save the generated barcode as a PNG image
string outputPath = @"C:\Barcodes\CompactPdf417.png";
barcodeGenerator.Save(outputPath, BarCodeImageFormat.Png);
```

Po spuštění programu bude soubor `CompactPdf417.png` obsahovat ostrý PDF417 čárový kód, který respektuje nastavené rozměry.

---

## Kompletní, spustitelný příklad

Sestavením všech částí získáte samostatný program, který můžete zkopírovat, vložit a spustit:

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Create the generator with the desired text
        BarcodeGenerator barcodeGenerator = new BarcodeGenerator(
            EncodeTypes.Pdf417,
            "Åspóse.Barcóde©");

        // Set module size (how to set barcode size)
        barcodeGenerator.Parameters.Barcode.XDimension.Pixels = 2;

        // Choose column count (affects overall dimensions)
        barcodeGenerator.Parameters.Barcode.Pdf417.Columns = 3;

        // Reduce visual footprint (how to reduce barcode size)
        barcodeGenerator.Parameters.Barcode.Pdf417.Truncate = true;

        // Save as PNG (how to generate barcode image)
        string outputPath = @"C:\Barcodes\CompactPdf417.png";
        barcodeGenerator.Save(outputPath, BarCodeImageFormat.Png);

        Console.WriteLine($"Barcode saved to {outputPath}");
    }
}
```

**Očekávaný výstup**: Konzole vypíše cestu k souboru a PNG obrázek zobrazí kompaktní PDF417 čárový kód, který kóduje řetězec `"Åspóse.Barcóde©"`.

---

## Často kladené otázky a řešení okrajových případů

| Otázka | Odpověď |
|----------|--------|
| *Co když data obsahují více znaků, než jeden PDF417 symbol dokáže pojmout?* | PDF417 automaticky rozdělí data do více řádků. Můžete zvýšit `Columns` nebo nechat knihovnu zvládnout přetečení řádků. |
| *Mohu změnit úroveň korekce chyb?* | Ano. Použijte `barcodeGenerator.Parameters.Barcode.Pdf417.ErrorLevel = Pdf417ErrorLevel.Level3;` (Level0–Level8). Vyšší úrovně zvyšují redundanci, ale také velikost. |
| *Jak vygenerovat čárový kód s průhledným pozadím?* | Nastavte `barcodeGenerator.Parameters.Barcode.BackgroundColor = System.Drawing.Color.Transparent;` před voláním `Save`. |
| *Je podporováno Unicode?* | Rozhodně. Příklad používá znaky jako `Å` a `©`. Knihovna je interně kóduje pomocí UTF‑8. |
| *Co když potřebuji JPEG místo PNG?* | Nahraďte `BarCodeImageFormat.Png` za `BarCodeImageFormat.Jpeg`. Kvalitu upravte pomocí `barcodeGenerator.Parameters.Image.JpegQuality`. |

Tyto odpovědi předvídají scénáře „co když“, se kterými se vývojáři často setkávají při generování čárových kódů.

---

## Nejlepší postupy a tipy pro výkon

* **Znovu používejte generátor**, pokud potřebujete vytvořit mnoho čárových kódů v cyklu – měňte pouze vlastnost `CodeText` místo opětovného vytváření objektu.
* **Ukládejte hodnoty XDimension** při generování čárových kódů pro stejnou DPI tiskárny, abyste se vyhnuli opakovanému přepočítávání velikosti.
* **Validujte vstupní data** před kódováním; PDF417 vyhodí výjimku u `null` nebo prázdných řetězců.
* **Uvolňujte objekty**, když je již nepotřebujete (např. zabalte generátor do `using` bloku), aby se rychle uvolnily nativní prostředky.

---

## Další kroky

Nyní, když víte **jak generovat obrázek čárového kódu**, **jak zmenšit velikost čárového kódu** a **jak nastavit velikost čárového kódu**, můžete prozkoumat související témata:

* **Vložení čárového kódu do PDF** – použijte Aspose.PDF k umístění PNG přímo na stránku dokumentu.
* **Skenování PDF417 čárových kódů** – integrujte `BarcodeReader` z Aspose.BarCode pro dekódování právě vytvořeného obrázku.
* **Dynamické generování čárových kódů v ASP.NET Core** – vraťte PNG jako HTTP odpověď pro renderování za běhu.

Každé z těchto rozšíření staví na konceptech představených v tomto průvodci a rozšiřuje užitečnost vašeho workflow s čárovými kódy.

---

## Závěr

Nyní máte kompletní, produkčně připravenou metodu pro **generování PDF417 čárového kódu** v C#. Konfigurací rozměrů modulů, počtu sloupců a kompaktního režimu řídíte **jak nastavit velikost čárového kódu** a **jak zmenšit velikost čárového kódu**, zatímco volání `Save` ukazuje **jak generovat obrázek čárového kódu** ve formátu PNG. Experimentujte s různými nastaveními, integrujte kód do vlastních služeb a užívejte si spolehlivé generování čárových kódů bez externích nástrojů.

## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto průvodci. Každý zdroj obsahuje kompletní funkční ukázky kódu s podrobnými vysvětleními, která vám pomohou zvládnout další funkce API a prozkoumat alternativní implementační přístupy ve vašich projektech.

- [How to generate PDF417 barcode in C# and set barcode size](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-and-set-barcode-size/)
- [How to generate PDF417 barcode in C# – step‑by‑step guide](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-step-by-step-guide/)
- [How to generate micro PDF417 barcode in C# – step‑by‑step guide](/barcode/english/net/compact-pdf417-encoding/how-to-generate-micro-pdf417-barcode-in-c-step-by-step-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}