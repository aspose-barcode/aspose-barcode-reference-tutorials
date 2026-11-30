---
category: general
date: 2026-11-30
description: Naučte se, jak vytvořit poštovní čárový kód v C# pomocí BarcodeGenerator,
  nastavit výšku čáry a efektivně ukládat obrázky čárových kódů.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create postal barcode
- set bar height
- how to generate barcode
- how to save barcode
- c# barcode generator
language: cs
lastmod: 2026-11-30
og_description: Rychle vytvořte poštovní čárový kód v C#. Tento tutoriál ukazuje,
  jak generovat čárový kód, nastavit výšku čáry a uložit soubory čárových kódů pomocí
  generátoru čárových kódů v C#.
og_image_alt: Screenshot of a postal barcode created with C# barcode generator
og_title: Vytvořte poštovní čárový kód v C# – krok za krokem průvodce
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Learn how to create postal barcode in C# using the BarcodeGenerator,
    set bar height, and save barcode images efficiently.
  headline: How to create postal barcode in C# with a barcode generator
  type: TechArticle
tags:
- barcode
- C#
- imaging
title: Jak vytvořit poštovní čárový kód v C# pomocí generátoru čárových kódů
url: /cs/python-java/general/how-to-create-postal-barcode-in-c-with-a-barcode-generator/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak vytvořit poštovní čárový kód v C# pomocí generátoru čárových kódů

Pokud potřebujete **vytvořit poštovní čárový kód** pro poštovní systém, tento návod ukazuje kompletní pracovní postup. Uvidíte, jak vygenerovat čárový kód, nastavit výšku čáry a uložit výsledné PNG soubory pomocí generátoru čárových kódů v C#.

Vytvoření poštovního čárového kódu nevyžaduje složitou službu třetí strany. Na konci tohoto tutoriálu budete mít dva obrázky čárových kódů — jeden s výškou krátké čáry 10 pixelů a druhý s výškou 30 pixelů — připravené k tisku na obálky. Jedinou předpokladem je vývojové prostředí .NET a knihovna `BarcodeGenerator`.

## Požadavky

Než začnete, ujistěte se, že máte:

* .NET 6.0 SDK nebo novější nainstalovaný  
* IDE pro C# jako Visual Studio 2022 (nebo jakýkoli editor podporující .NET)  
* NuGet balíček `BarcodeGenerator` (např. `Aspose.Barcode` nebo ekvivalent)  

Balíček můžete nainstalovat následujícím příkazem:

```bash
dotnet add package Aspose.Barcode
```

> **Tip:** Udržujte verzi balíčku aktuální; poslední vydání přidává podporu pro novější poštovní standardy.

## Krok 1: Inicializace generátoru čárových kódů a výběr formátu Planet

Prvním krokem je vytvořit instanci `BarcodeGenerator`, která kóduje data pomocí poštovní symbologie **Planet**. Planet je běžný formát pro americké ZIP‑plus‑4 čárové kódy.

```csharp
using Aspose.BarCode.Generation;

// Create a Planet barcode generator with the data to encode
BarcodeGenerator barcodeGenerator = new BarcodeGenerator(EncodeTypes.Planet, "123456");
```

Výčet `EncodeTypes.Planet` říká knihovně, aby použila správná pravidla kódování pro poštovní čárové kódy. Řetězec `"123456"` představuje ZIP kód, který chcete zakódovat.

## Krok 2: Nastavení výšky čáry a dalších běžných rozměrů

Poštovní čárový kód se skládá z vysokých a krátkých čar. Úprava výšky krátké čáry vám umožní splnit konkrétní požadavky na tisk. Tento krok také nastavuje šířku modulu a celkovou výšku čárového kódu.

```csharp
// Set the width of a single module (the smallest bar unit)
barcodeGenerator.Parameters.Barcode.XDimension.Pixels = 4;

// Set the overall height of the barcode (tall bars)
barcodeGenerator.Parameters.Barcode.BarHeight.Pixels = 50;

// Set the short‑bar height for the postal barcode
barcodeGenerator.Parameters.Barcode.Postal.PostalShortBarHeight.Pixels = 10;
```

* `XDimension.Pixels` určuje šířku každé svislé čáry.  
* `BarHeight.Pixels` definuje výšku vysokých čar.  
* `PostalShortBarHeight.Pixels` určuje, jak krátké budou krátké čáry.  

Tyto nastavení splňují požadavek **nastavit výšku čáry** pro většinu poštovních zařízení.

## Krok 3: Uložení čárového kódu — první obrázek s výškou krátké čáry 10 pixelů

Nyní můžete vygenerovat soubor s obrázkem. Metoda `Save` zapíše čárový kód do souborového systému ve zvoleném formátu.

```csharp
barcodeGenerator.Save(@"C:\Barcodes\PostalPlanetShortBarHeight10Pixels.png",
                      BarCodeImageFormat.Png);
```

Soubor `PostalPlanetShortBarHeight10Pixels.png` obsahuje poštovní čárový kód, kde jsou krátké čáry vysoké 10 pixelů. PNG můžete otevřít v libovolném prohlížeči obrázků a ověřit rozměry.

## Krok 4: Změna výšky krátké čáry pro jiný tiskový scénář

Pokud váš tiskárna vyžaduje větší vizuální kontrast, zvýšte výšku krátké čáry. Změna vlastnosti po prvním uložení **neovlivní** již uložený obrázek.

```csharp
// Update the short‑bar height to 30 pixels
barcodeGenerator.Parameters.Barcode.Postal.PostalShortBarHeight.Pixels = 30;
```

## Krok 5: Uložení čárového kódu — druhý obrázek s výškou krátké čáry 30 pixelů

Uložte čárový kód znovu a vytvořte druhý obrázek, který odráží novou výšku krátké čáry.

```csharp
barcodeGenerator.Save(@"C:\Barcodes\PostalPlanetShortBarHeight30Pixels.png",
                      BarCodeImageFormat.Png);
```

Nyní máte dva PNG soubory, každý demonstruje jinou konfiguraci výšky krátké čáry. Oba obrázky jsou připraveny k zařazení do poštovních štítků nebo hromadných tiskových úloh.

![Poštovní čárový kód vytvořený pomocí generátoru čárových kódů v C#](postal-barcode-example.png "Vytvoření poštovního čárového kódu v C# – ukázkový výstup")

*Ukázka výše zobrazuje čárový kód vygenerovaný v kroku 3.*

## Proč je každé nastavení důležité

* **Šířka modulu (`XDimension`)** — Určuje celkovou šířku čárového kódu. Příliš úzké moduly nemusí být spolehlivě čitelné; příliš široké moduly zvětšují velikost štítku.  
* **Výška vysokých čar (`BarHeight`)** — Řídí maximální výšku. Většina poštovních standardů vyžaduje alespoň 0,5 palce pro vysoké čáry.  
* **Výška krátkých čar (`PostalShortBarHeight`)** — Kontrast mezi vysokými a krátkými čarami je kritický pro optické skenery. Nastavte tuto hodnotu podle DPI vaší tiskárny.  

Porozumění těmto parametrům vám pomůže splnit specifikace USPS nebo jiných poštovních úřadů bez dodatečného post‑processingu.

## Okrajové případy a běžné varianty

| Situace | Úprava |
|-----------|------------|
| **Jiná poštovní symbologie** (např. **POSTNET**) | Nahraďte `EncodeTypes.Planet` za `EncodeTypes.Postnet`. |
| **Vyšší rozlišení výstupu** | Zvyšte `XDimension.Pixels` a `BarHeight.Pixels` proporcionálně. |
| **Ukládání jako SVG pro vektorové škálování** | Použijte `BarCodeImageFormat.Svg` v metodě `Save`. |
| **Generování více čárových kódů ve smyčce** | Znovu použijte stejnou instanci `BarcodeGenerator` a před každým `Save` změňte pouze vlastnost `CodeText`. |

Tyto varianty ukazují, jak může **c# barcode generator** sloužit mnoha poštovním pracovním postupům.

## Kompletní, spustitelný příklad

Zkopírujte následující program do nového konzolového projektu a podívejte se na celý proces v akci.

```csharp
using System;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // 1️⃣ Initialize generator for Planet format
        BarcodeGenerator generator = new BarcodeGenerator(EncodeTypes.Planet, "123456");

        // 2️⃣ Configure dimensions
        generator.Parameters.Barcode.XDimension.Pixels = 4;          // Module width
        generator.Parameters.Barcode.BarHeight.Pixels = 50;        // Tall bar height
        generator.Parameters.Barcode.Postal.PostalShortBarHeight.Pixels = 10; // Short bar = 10px

        // 3️⃣ Save first image (short‑bar height 10 px)
        generator.Save(@"C:\Barcodes\PostalPlanetShortBarHeight10Pixels.png",
                       BarCodeImageFormat.Png);
        Console.WriteLine("Saved barcode with short‑bar height 10 px.");

        // 4️⃣ Change short‑bar height
        generator.Parameters.Barcode.Postal.PostalShortBarHeight.Pixels = 30;

        // 5️⃣ Save second image (short‑bar height 30 px)
        generator.Save(@"C:\Barcodes\PostalPlanetShortBarHeight30Pixels.png",
                       BarCodeImageFormat.Png);
        Console.WriteLine("Saved barcode with short‑bar height 30 px.");
    }
}
```

Spuštěním tohoto programu vzniknou dva PNG soubory zobrazené výše. Žádná další konfigurace není potřeba.

## Závěr

Nyní víte, jak **vytvořit poštovní čárový kód** v C# pomocí generátoru čárových kódů, **nastavit výšku čáry** a **uložit** obrázky čárových kódů ve formátu PNG. Příklad pokrývá základní parametry, ukazuje dvě různé výšky krátkých čar a zdůrazňuje, jak přizpůsobit kód pro jiné poštovní standardy nebo výstupní formáty.

Další kroky, které můžete prozkoumat:

* Integrace vygenerovaných čárových kódů do automatizovaného poštovního workflow  
* Použití `BarCodeImageFormat.Svg` pro škálovatelné vektorové grafiky  
* Přidání logiky pro zpracování chyb při neplatných ZIP kódech  

Experimentujte s nastaveními, aby odpovídala DPI vaší tiskárny a specifikacím poštovní služby. Šťastné programování!

## Co se naučíte dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto průvodci. Každý zdroj obsahuje kompletní funkční ukázky kódu s podrobnými vysvětleními, aby vám pomohl zvládnout další funkce API a prozkoumat alternativní implementační přístupy ve vašich projektech.

- [How to create postal barcode images in C# using Aspose.BarCode](/barcode/english/python-java/general/how-to-create-postal-barcode-images-in-c-using-aspose-barcod/)
- [How to create postal barcode in C# with custom size and PNG output](/barcode/english/python-java/general/how-to-create-postal-barcode-in-c-with-custom-size-and-png-o/)
- [Create Postal Barcode Images – Change Barcode Height Easily](/barcode/english/python-java/general/create-postal-barcode-images-change-barcode-height-easily/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}