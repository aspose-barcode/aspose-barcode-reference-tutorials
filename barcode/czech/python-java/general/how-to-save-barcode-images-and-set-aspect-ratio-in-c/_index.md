---
category: general
date: 2026-12-19
description: Naučte se, jak v C# ukládat obrázky čárových kódů a jak nastavit poměr
  stran pro DataBar Stacked Omnidirectional čárové kódy pomocí kompletního, spustitelného
  příkladu.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to save barcode
- how to set aspect ratio
- DataBar Stacked Omnidirectional barcode
- C# barcode generation
- barcode image format
language: cs
lastmod: 2026-12-19
og_description: Jak uložit obrázky čárových kódů v C# a jak nastavit poměr stran pro
  DataBar Stacked Omnidirectional čárové kódy – krok za krokem průvodce s kompletním
  kódem.
og_image_alt: Example showing how to save barcode image with aspect ratio 15
og_title: Jak uložit obrázky čárových kódů a nastavit poměr stran v C#
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: Learn how to save barcode images in C# and how to set aspect ratio
    for DataBar Stacked Omnidirectional barcodes with a complete, runnable example.
  headline: How to save barcode images and set aspect ratio in C#
  type: TechArticle
tags:
- barcode
- C#
- Aspose.BarCode
title: Jak uložit obrázky čárových kódů a nastavit poměr stran v C#
url: /cs/python-java/general/how-to-save-barcode-images-and-set-aspect-ratio-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak uložit obrázky čárových kódů a nastavit poměr stran v C#

Pokud potřebujete vědět **jak uložit čárový kód** obrázky v C#, tento průvodce vám ukáže přesné kroky. Také se podíváme na **jak nastavit poměr stran** pro DataBar Stacked Omnidirectional čárové kódy, abyste mohli řídit vizuální hustotu generovaných symbolů. Na konci tutoriálu budete mít dva PNG soubory—každý s jiným poměrem stran—uložené ve složce dle vašeho výběru.

Tento tutoriál předpokládá, že máte aktuální verzi knihovny Aspose.BarCode pro .NET a základní znalosti C#. Žádné externí služby nejsou potřeba; vše běží lokálně. Naučíte se:

* Bezpečně definovat výstupní adresář.
* Vygenerovat DataBar Stacked Omnidirectional čárový kód se vzorovými daty.
* Nastavit nejmenší šířku čáry (X‑Dimension) pro ostré vykreslení.
* Změnit **aspect ratio** symbolu DataBar.
* Uložit čárový kód jako PNG soubory pomocí správného formátu obrázku.

---

## Jak uložit obrázky čárových kódů v C#

Prvním krokem je připravit prostředí pro ukládání souborů. Níže uvedený kód vytvoří výstupní složku, pokud ještě neexistuje, a poté inicializuje generátor čárových kódů.

```csharp
using System;
using System.IO;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Step 1: Define the output folder and ensure it exists
        string outputFolder = Path.Combine(
            Environment.GetFolderPath(Environment.SpecialFolder.Desktop),
            "Barcodes");

        if (!Directory.Exists(outputFolder))
        {
            Directory.CreateDirectory(outputFolder);
        }

        // Step 2: Create a DataBar Stacked Omnidirectional barcode generator
        BarcodeGenerator barcode = new BarcodeGenerator(
            EncodeTypes.DatabarStackedOmniDirectional,
            "(01)12345678901231");

        // Step 3: Set the smallest bar width (X‑Dimension) to 2 pixels
        barcode.Parameters.Barcode.XDimension.Pixels = 2;

        // The remaining steps are explained in the next section.
    }
}
```

**Proč je to důležité:**  
*Vytváření složky programově* zabraňuje `FileNotFoundException` při volání `Save`. Nastavení `XDimension` řídí minimální šířku čáry, což přímo ovlivňuje čitelnost uloženého obrázku.

---

## Jak nastavit poměr stran pro DataBar čárové kódy

Symbologie DataBar vám umožňuje řídit poměr výšky k šířce pomocí vlastnosti **AspectRatio**. Změna této hodnoty mění, jak „vysoký“ čárový kód vypadá, aniž by to ovlivnilo kódovaná data.

```csharp
        // Step 4: Set aspect ratio to 15 and save the first image
        barcode.Parameters.Barcode.DataBar.AspectRatio = 15;
        string file15 = Path.Combine(outputFolder, "DatabarAspectRatio15.png");
        barcode.Save(file15, BarCodeImageFormat.Png);

        // Step 5: Change aspect ratio to 30 and save the second image
        barcode.Parameters.Barcode.DataBar.AspectRatio = 30;
        string file30 = Path.Combine(outputFolder, "DatabarAspectRatio30.png");
        barcode.Save(file30, BarCodeImageFormat.Png);

        Console.WriteLine($"Barcodes saved to: {outputFolder}");
    }
}
```

**Proč byste měli nastavit poměr stran:**  
Výchozí poměr stran může vytvořit čárový kód, který vypadá příliš stlačeně pro některé skenery nebo tiskové procesy. Úpravou poměru můžete:

* Zvýšit vertikální prostor pro lepší toleranci skeneru (`AspectRatio = 30`).
* Snížit vertikální prostor, když potřebujete kompaktní štítek (`AspectRatio = 15`).

**Tip pro okrajové případy:** Hodnoty mimo rozsah 10–40 mohou způsobit zkreslení nebo chyby při vykreslování. Vždy testujte vygenerovaný obrázek s vaším cílovým skenerem.

---

## Kompletní, spustitelný příklad

Níže je kompletní program, který můžete zkopírovat, vložit a spustit. Obsahuje všechny potřebné `using` direktivy, manipulaci se složkami, konfiguraci čárového kódu a logiku ukládání.

```csharp
using System;
using System.IO;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Define and create the output folder
        string outputFolder = Path.Combine(
            Environment.GetFolderPath(Environment.SpecialFolder.Desktop),
            "Barcodes");

        if (!Directory.Exists(outputFolder))
        {
            Directory.CreateDirectory(outputFolder);
        }

        // Initialize the barcode generator with sample GTIN data
        BarcodeGenerator barcode = new BarcodeGenerator(
            EncodeTypes.DatabarStackedOmniDirectional,
            "(01)12345678901231");

        // Set the smallest bar width to 2 pixels for crisp edges
        barcode.Parameters.Barcode.XDimension.Pixels = 2;

        // First image – aspect ratio 15
        barcode.Parameters.Barcode.DataBar.AspectRatio = 15;
        string file15 = Path.Combine(outputFolder, "DatabarAspectRatio15.png");
        barcode.Save(file15, BarCodeImageFormat.Png);

        // Second image – aspect ratio 30
        barcode.Parameters.Barcode.DataBar.AspectRatio = 30;
        string file30 = Path.Combine(outputFolder, "DatabarAspectRatio30.png");
        barcode.Save(file30, BarCodeImageFormat.Png);

        Console.WriteLine($"Barcodes saved to: {outputFolder}");
    }
}
```

**Očekávaný výstup**  

Spuštěním programu se vytvoří dva PNG soubory v `~/Desktop/Barcodes`:

* `DatabarAspectRatio15.png` – relativně kompaktní čárový kód.
* `DatabarAspectRatio30.png` – vyšší čárový kód s větším vertikálním odsazením.

Oba soubory obsahují stejná kódovaná data `(01)12345678901231` a mohou být načteny libovolným čtečkou kompatibilní s DataBar.

---

## Časté úskalí a praktické tipy

| **Výstupní složka neexistuje** | Použijte `Directory.CreateDirectory` jak je ukázáno; je idempotentní. |
| **Nedostatečná oprávnění k zápisu** | Uložte do umístění, kam uživatel může zapisovat (např. Desktop nebo `Environment.SpecialFolder.MyDocuments`). |
| **Nesprávný formát obrázku** | `BarCodeImageFormat.Png` vytváří bezztrátové obrázky; přepněte na `Jpeg` jen pokud je velikost souboru problém. |
| **Poměr stran mimo rozsah** | Udržujte hodnotu mezi 10 a 40; otestujte s vaším skenerem, abyste našli optimální poměr. |
| **Čárový kód je rozmazaný** | Zvyšte `XDimension.Pixels` (např. na 3 nebo 4) pro vyšší rozlišení, zejména pro tištěná média. |

---

## Závěr

Nyní víte **jak uložit čárový kód** obrázky v C# a **jak nastavit poměr stran** pro DataBar Stacked Omnidirectional symboly. Kompletní příklad ukazuje přípravu složky, vytvoření čárového kódu, manipulaci s poměrem stran a ukládání souborů—vše v jednom samostatném programu.

Odtud můžete zkoumat:

* Generování dalších typů čárových kódů (`EncodeTypes.QR`, `EncodeTypes.Code128`, atd.).
* Export do dalších formátů (`BarCodeImageFormat.Jpeg`, `BarCodeImageFormat.Svg`).
* Dynamické nastavení `XDimension` na základě výstupního rozlišení.
* Integraci vygenerovaných obrázků do PDF nebo reportů.

Neváhejte experimentovat s různými poměry stran a formáty obrázků, aby vyhovovaly požadavkům vašeho projektu na skenování. Šťastné kódování!

## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto průvodci. Každý zdroj obsahuje kompletní funkční ukázky kódu s podrobnými vysvětleními, které vám pomohou zvládnout další funkce API a prozkoumat alternativní přístupy k implementaci ve vašich projektech.

- [Jak generovat obrázek čárového kódu v C# s DataBar Stacked Omni‑Directional](/barcode/english/python-java/general/how-to-generate-barcode-image-in-c-with-databar-stacked-omni/)
- [Jak vytvořit obrázek čárového kódu a upravit jeho poměr stran v C#](/barcode/english/python-java/general/how-to-create-barcode-image-and-adjust-its-aspect-ratio-in-c/)
- [Jak uložit obrázky čárových kódů v C# pomocí BarcodeGenerator API](/barcode/english/python-java/general/how-to-save-barcode-images-in-c-using-the-barcodegenerator-a/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}