---
category: general
date: 2026-11-30
description: Naučte se, jak vytvořit mikro PDF417 čárový kód v C# a vytvořit obrázek
  čárového kódu v C# s kompletním, spustitelným příkladem.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create micro PDF417 barcode
- create barcode image C#
- Micro PDF417 C# example
- barcode generator C#
- barcode X‑dimension pixels
language: cs
lastmod: 2026-11-30
og_description: Vytvořte mikro PDF417 čárový kód v C# a vytvořte obrázek čárového
  kódu v C# s tímto kompletním tutoriálem, který obsahuje úplný zdrojový kód a tipy
  na nejlepší postupy.
og_image_alt: Screenshot of a generated micro PDF417 barcode saved as a PNG file
og_title: Vytvořte mikro PDF417 čárový kód v C# – průvodce krok za krokem
schemas:
- author: GroupDocs
  dateModified: '2026-11-30'
  description: Learn how to create micro PDF417 barcode in C# and create barcode image
    C# with a complete, runnable example.
  headline: How to create micro PDF417 barcode in C# and generate a barcode image
  type: TechArticle
tags:
- barcode
- C#
- PDF417
title: Jak vytvořit mikro PDF417 čárový kód v C# a vygenerovat obrázek čárového kódu
url: /cs/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-in-c-and-generate-a-barco/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak vytvořit mikro PDF417 čárový kód v C# a vygenerovat obrázek čárového kódu

Pokud potřebujete **vytvořit mikro PDF417 čárový kód** v .NET aplikaci, tento návod vám přesně ukáže, jak to provést a jak **vytvořit obrázek čárového kódu v C#** soubory, které lze použít ve zprávách, štítcích nebo mobilních aplikacích. Uvidíte kompletní, připravený‑k‑spuštění příklad, pochopíte, proč má každé nastavení význam, a naučíte se přizpůsobit kód pro různé požadavky.

Návod pokrývá:

* Nastavení knihovny pro generování čárových kódů  
* Konfiguraci X‑dimenze a počtu sloupců pro symbol Micro PDF417  
* Uložení výsledku jako PNG souboru  
* Tipy pro práci s Unicode znaky a škálování obrázku  

Externí dokumentace není potřeba — stačí zkopírovat kód, spustit ho a na disku budete mít obrázek čárového kódu.

## Požadavky

Než začnete, ujistěte se, že máte:

* .NET 6.0 nebo novější (kód funguje také s .NET Framework 4.7+)  
* Odkaz na knihovnu pro generování čárových kódů, která podporuje Micro PDF417, například **Aspose.BarCode for .NET** nebo **GroupDocs.Barcode**. Příklad používá jmenný prostor Aspose, ale volání API jsou podobná i v jiných knihovnách.  
* IDE nebo editor, se kterým jste zvyklí pracovat (Visual Studio, Rider nebo VS Code)

## Krok 1: Nainstalujte knihovnu pro čárové kódy

Přidejte NuGet balíček do svého projektu:

```bash
dotnet add package Aspose.BarCode
```

Balíček poskytuje třídu `BarcodeGenerator`, výčtový typ `EncodeTypes` a výčet `BarCodeImageFormat`, které se použijí později.

## Krok 2: Inicializujte generátor a zvolte formát Micro PDF417

Vytvoření **Micro PDF417 čárového kódu** začíná konstruktoru `BarcodeGenerator`. Předáte mu hodnotu výčtu `EncodeTypes.MicroPdf417` a text, který chcete zakódovat.

```csharp
using Aspose.BarCode.Generation;
using Aspose.BarCode;

class Program
{
    static void Main()
    {
        // Step 2: Initialize the generator with Micro PDF417 and the data string
        var generator = new BarcodeGenerator(EncodeTypes.MicroPdf417, "Åspóse.Barcóde©");
```

*Proč je to důležité*: `EncodeTypes.MicroPdf417` říká knihovně, aby vytvořila kompaktní verzi PDF417, což je ideální pro malé štítky nebo mobilní obrazovky. Řetězec dat může obsahovat Unicode znaky; generátor automaticky vybere vhodný režim kódování.

## Krok 3: Nastavte X‑dimenzi (šířku modulu) v pixelech

X‑dimenze určuje, jak široký bude každý modul čárového kódu. Hodnota 2 pixely poskytuje čistý, čitelný obrázek a zároveň udržuje celkovou velikost malou.

```csharp
        // Step 3: Define the module width (X‑dimension) in pixels
        generator.Parameters.Barcode.XDimension.Pixels = 2;
```

**Tip**: Pokud potřebujete větší čárový kód pro tisk na plakát, zvyšte tuto hodnotu na 4 nebo 5 pixelů. Snížení pod 1 pixel může způsobit, že čárový kód bude nečitelný pro většinu skenerů.

## Krok 4: Zvolte počet sloupců

Micro PDF417 vám umožňuje určit, kolik sloupců má symbol mít. Čtyři sloupce poskytují dobrý kompromis mezi čitelností a kompaktností pro většinu případů použití.

```csharp
        // Step 4: Set the number of columns (4 is a common default)
        generator.Parameters.Barcode.Pdf417.Columns = 4;
```

**Hraniční případ**: Při kódování velmi dlouhých řetězců může knihovna automaticky zvýšit počet sloupců. Toto chování můžete přepsat také nastavením `Rows`, pokud potřebujete pevné rozložení.

## Krok 5: Uložte čárový kód jako PNG obrázek

Nakonec zapíšete čárový kód do souboru. PNG zachovává ostré hrany potřebné pro spolehlivé skenování.

```csharp
        // Step 5: Save the generated barcode as a PNG file
        string outputPath = Path.Combine(
            Environment.GetFolderPath(Environment.SpecialFolder.Desktop),
            "MicroPdf417.png");

        generator.Save(outputPath, BarCodeImageFormat.Png);
        Console.WriteLine($"Barcode saved to {outputPath}");
    }
}
```

Po spuštění programu najdete soubor `MicroPdf417.png` na ploše. Otevřením souboru uvidíte čistý Micro PDF417 symbol, který kóduje původní Unicode text.

## Kompletní spustitelný příklad

Spojením všech částí získáte kompletní zdrojový soubor, který můžete zkopírovat do nového konzolového projektu:

```csharp
using System;
using System.IO;
using Aspose.BarCode.Generation;
using Aspose.BarCode;

namespace BarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // Initialize generator with Micro PDF417 and sample data
            var generator = new BarcodeGenerator(EncodeTypes.MicroPdf417, "Åspóse.Barcóde©");

            // Configure visual properties
            generator.Parameters.Barcode.XDimension.Pixels = 2;   // module width
            generator.Parameters.Barcode.Pdf417.Columns = 4;    // column count

            // Determine output location (desktop for convenience)
            string outputPath = Path.Combine(
                Environment.GetFolderPath(Environment.SpecialFolder.Desktop),
                "MicroPdf417.png");

            // Save as PNG
            generator.Save(outputPath, BarCodeImageFormat.Png);

            Console.WriteLine($"Barcode saved to {outputPath}");
        }
    }
}
```

### Očekávaný výstup

Spuštění programu vypíše potvrzovací řádek:

```
Barcode saved to C:\Users\<YourUser>\Desktop\MicroPdf417.png
```

Otevřením PNG se zobrazí kompaktní Micro PDF417 čárový kód, který kóduje řetězec `Åspóse.Barcóde©`.

## Časté otázky a jak je řešit

| Otázka | Odpověď |
|----------|--------|
| **Mohu generovat jiné formáty obrázků?** | Ano. Nahraďte `BarCodeImageFormat.Png` hodnotou `Jpeg`, `Bmp` nebo `Gif` podle vašich downstream požadavků. |
| **Co když čárový kód vypadá na obrazovkách s vysokým DPI příliš malý?** | Zvyšte `XDimension.Pixels` nebo nastavte `generator.Parameters.Barcode.YDimension.Pixels` pro kontrolu vertikálního škálování. |
| **Musím ručně nastavit korekci chyb?** | Micro PDF417 používá vestavěnou korekci chyb; knihovna automaticky zvolí optimální úroveň na základě délky vašich dat. |
| **Jak vložit PNG do PDF zprávy?** | Použijte PDF knihovnu (např. iText7) a přidejte proud obrázku vrácený metodou `generator.GenerateBarCodeImage()` místo ukládání na disk. |
| **Je Unicode text bezpečný pro všechny skenery?** | Většina moderních skenerů podporuje UTF‑8 v PDF417. Pokud narazíte na kompatibilitní problémy, nahraďte speciální znaky jejich ASCII ekvivalenty před kódováním. |

## Pro tip: znovu použijte generátor pro dávkové zpracování

Pokud potřebujete vytvořit mnoho čárových kódů (např. pro katalog produktů), vytvořte jednou instanci `BarcodeGenerator`, měňte `generator.CodeText` pro každou položku a opakovaně volajte `Save`. Tím se vyhnete režii spojené s opakovaným vytvářením objektu a urychlíte dávkové úlohy.

```csharp
var generator = new BarcodeGenerator(EncodeTypes.MicroPdf417, string.Empty);
generator.Parameters.Barcode.XDimension.Pixels = 2;
generator.Parameters.Barcode.Pdf417.Columns = 4;

foreach (var product in productList)
{
    generator.CodeText = product.Sku;          // set new data
    string fileName = $"{product.Sku}.png";
    generator.Save(Path.Combine(outputFolder, fileName), BarCodeImageFormat.Png);
}
```

## Závěr

Nyní víte, jak **vytvořit mikro PDF417 čárový kód** v C# a **vytvořit obrázek čárového kódu v C#**, který je připraven k tisku, vložení nebo digitální distribuci. Příklad demonstruje základní kroky — inicializaci generátoru, konfiguraci X‑dimenze a sloupců a uložení PNG obrázku — a zároveň pokrývá běžné varianty, jako jsou různé formáty obrázků, škálování a dávkové zpracování.

### Co zkusit dál

* **Naskenujte čárový kód** pomocí mobilního SDK (např. ZXing.Net) a ověřte čitelnost.  
* **Generujte další 2‑D symboly** jako QR Code nebo Data Matrix pomocí stejné třídy `BarcodeGenerator`.  
* **Přizpůsobte barvy** nastavením `generator.Parameters.Barcode.ForeColor` a `BackColor`.  
* **Integrujte s ASP.NET Core** a poskytujte obrázky čárových kódů na vyžádání přes API endpoint.

Neváhejte experimentovat s nastaveními, nahradit ukázkový text a začlenit kód do vlastních projektů. Šťastné kódování!

## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto průvodci. Každý zdroj obsahuje kompletní funkční ukázky kódu s podrobnými vysvětleními, aby vám pomohl zvládnout další funkce API a prozkoumat alternativní implementační přístupy ve vašich projektech.

- [Jak vytvořit mikro PDF417 čárový kód a převést jej na PNG v C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-and-convert-it-to-png-in/)
- [Vytvořit PNG čárového kódu v C# – kompletní průvodce GS1 mikro PDF417](/barcode/english/net/gs1-barcode-encoding/create-barcode-png-in-c-full-guide-to-gs1-micro-pdf417/)
- [Jak vytvořit mikro PDF417 čárový kód v C# – krok‑za‑krokem průvodce](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-in-c-step-by-step-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}