---
category: general
date: 2026-12-30
description: Tutoriál generátoru čárových kódů v Pythonu ukazuje, jak vygenerovat
  čárový kód Planet, vytvořit prázdné pruhy a uložit obrázek čárového kódu jako PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- barcode generator python
- how to generate planet barcode
- create planet barcode
- barcode image save
- how to create empty barcode
language: cs
lastmod: 2026-12-30
og_description: Generátor čárových kódů v Pythonu vám umožní vytvořit Planet čárový
  kód, nastavit prázdné pruhy a uložit obrázek čárového kódu. Postupujte podle tohoto
  krok‑za‑krokem tutoriálu a ovládněte tvorbu čárových kódů v Pythonu.
og_image_alt: barcode generator python example output showing empty Planet barcode
  PNG
og_title: Generátor čárových kódů v Pythonu – kompletní průvodce tvorbou Planet čárového
  kódu
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Barcode generator python tutorial shows how to generate a Planet barcode,
    create empty bars, and save the barcode image as PNG.
  headline: 'Barcode generator python: generate a Planet barcode'
  type: TechArticle
tags:
- barcode
- python
- imaging
title: 'Generátor čárových kódů v Pythonu: vytvořit Planet čárový kód'
url: /cs/python-java/general/barcode-generator-python-generate-a-planet-barcode/
---

# Barcode generator python: generování Planet čárového kódu

Pokud potřebujete **generovat Planet čárový kód** z Python kódu, **barcode generator python** to usnadňuje. Tento tutoriál ukazuje přesně **jak generovat planet čárový kód** s prázdnými pruhy a jak **barcode image save** výsledek uložit jako PNG soubor.

Dozvíte se, jak:

* Nainstalovat knihovnu Aspose.BarCode pro Python.
* Vytvořit **planet čárový kód** pomocí generátoru.
* Upravit šířku pruhu a přepnout na prázdné (nevyplněné) pruhy.
* Uložit obrázek čárového kódu pomocí metody **barcode image save**.
* Rozšířit příklad pro různé velikosti, formáty nebo vlastní data.

Průvodce předpokládá základní znalosti Pythonu a funkční vývojové prostředí (doporučeno Python 3.8+).

---

## Prerequisites

| Požadavek | Proč je důležitý |
|-------------|----------------|
| Python 3.8 nebo novější | Balíček Aspose.BarCode pro Python cílí na Python 3.8+. |
| `pip` (Python package manager) | Potřebný k instalaci knihovny čárových kódů. |
| Oprávnění k zápisu do složky, kde bude PNG uložen | Krok **barcode image save** zapisuje soubor na disk. |

Pokud splňujete tyto požadavky, můžete začít.

---

## Krok 1 – instalace knihovny čárových kódů

Nejspolehlivější způsob, jak získat **barcode generator python**, je přes PyPI. Spusťte následující příkaz ve vašem terminálu:

```bash
pip install aspose-barcode
```

Balíček `aspose-barcode` obsahuje třídu `BarcodeGenerator`, která je používána v celém tutoriálu. Po instalaci můžete importovat potřebné symboly:

```python
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat
```

> **Tip:** Použijte virtuální prostředí (`python -m venv venv`), aby byly závislosti izolovány od ostatních projektů.

---

## Krok 2 – vytvoření planet čárového kódu pomocí barcode generator python

Nyní, když je knihovna k dispozici, vytvořte instanci generátoru s formátem **planet čárový kód** a daty, která chcete zakódovat:

```python
# Step 2: Initialise a Planet barcode with the data "123456"
barcode_generator = BarcodeGenerator(EncodeTypes.Planet, "123456")
```

*`EncodeTypes.Planet`* říká generátoru, aby použil symbologii Planet, která se běžně používá pro poštovní služby. Druhý argument je řetězec surových dat; můžete nahradit `"123456"` libovolným číselným řetězcem, který odpovídá specifikacím Planet.

---

## Krok 3 – jak vytvořit prázdný čárový kód – nastavení prázdných (nevyplněných) pruhů

Typický Planet čárový kód tiskne plné pruhy, ale mnoho poštovních systémů vyžaduje **prázdné pruhy** (pruhy, které nejsou vyplněny). Následující řádek přepíná toto chování:

```python
# Step 3: Configure the barcode to use empty (unfilled) bars
barcode_generator.parameters.barcode.filled_bars = False
```

Nastavení `filled_bars` na `False` instruuje vykreslovací komponentu, aby kreslila pouze obrysy každého pruhu, přičemž vnitřek zůstane průhledný. Toto je jádro **jak vytvořit prázdný čárový kód** ve formátu Planet.

---

## Krok 4 – nastavení šířky pruhu (pixely) pro lepší čitelnost

Můžete řídit vizuální váhu každého pruhu pomocí vlastnosti `x_dimension`. Hodnota `4` pixely funguje dobře pro většinu displejů:

```python
# Step 4: Set the width of each bar (in pixels)
barcode_generator.parameters.barcode.x_dimension.pixels = 4
```

Pokud potřebujete jemnější nebo hrubší vzhled, upravte celočíselnou hodnotu podle potřeby. Větší čísla vytvářejí silnější pruhy, což může být užitečné při tisku na nízkém rozlišení tiskáren.

---

## Krok 5 – barcode image save – export čárového kódu do PNG

Nakonec zapište vygenerovaný obrázek na disk. Metoda **barcode image save** přijímá cílovou cestu a požadovaný formát obrázku:

```python
# Step 5: Save the barcode image as a PNG file
output_path = "output/PostalPlanetEmptyBars.png"
barcode_generator.save(output_path, BarCodeImageFormat.PNG)
print(f"Barcode saved to {output_path}")
```

Ujistěte se, že adresář `output` existuje před spuštěním skriptu, jinak Python vyvolá `FileNotFoundError`. Složku můžete vytvořit programově:

```python
import os
os.makedirs(os.path.dirname(output_path), exist_ok=True)
```

Výsledný PNG soubor obsahuje prázdný Planet čárový kód, který vypadá takto (ilustrační):

![příklad výstupu barcode generator python zobrazující prázdný Planet čárový kód PNG](https://example.com/planet-empty.png "Prázdný Planet čárový kód vygenerovaný pomocí barcode generator python")

*Alt text: příklad výstupu barcode generator python zobrazující prázdný Planet čárový kód PNG.*

---

## Kompletní funkční příklad

Spojením všech částí získáte kompletní, spustitelný skript, který demonstruje **jak generovat planet čárový kód**, **vytvořit planet čárový kód** s prázdnými pruhy a **barcode image save** výsledek:

```python
# full_example.py
import os
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

def generate_planet_barcode(data: str, output_file: str, bar_width: int = 4,
                            filled: bool = False) -> None:
    """
    Generates a Planet barcode with the given data and saves it as a PNG.

    Args:
        data: Numeric string to encode (e.g., "123456").
        output_file: Full path where the PNG will be stored.
        bar_width: Width of each bar in pixels (default 4).
        filled: When False, creates an empty (unfilled) barcode.
    """
    # Initialise the generator with Planet symbology
    generator = BarcodeGenerator(EncodeTypes.Planet, data)

    # Configure bar width
    generator.parameters.barcode.x_dimension.pixels = bar_width

    # Choose filled or empty bars
    generator.parameters.barcode.filled_bars = filled

    # Ensure the output directory exists
    os.makedirs(os.path.dirname(output_file), exist_ok=True)

    # Save the image as PNG
    generator.save(output_file, BarCodeImageFormat.PNG)
    print(f"Barcode saved to {output_file}")

if __name__ == "__main__":
    # Example usage
    generate_planet_barcode(
        data="123456",
        output_file="output/PostalPlanetEmptyBars.png",
        bar_width=4,
        filled=False  # This creates an empty barcode
    )
```

Spuštěním `python full_example.py` se vytvoří `output/PostalPlanetEmptyBars.png`. Otevřete soubor v libovolném prohlížeči obrázků a ověřte, že čárový kód byl vykreslen správně.

---

## Časté otázky a řešení okrajových případů

| Otázka | Odpověď |
|----------|--------|
| **Mohu vygenerovat vyplněný Planet čárový kód?** | Nastavte `filled=True` (nebo řádek vynechejte) pro použití plných pruhů. |
| **Jaké formáty jsou podporovány pro `barcode image save`?** | Aspose.BarCode podporuje PNG, JPEG, BMP, GIF, TIFF a SVG. Změňte `BarCodeImageFormat.PNG` na jinou hodnotu výčtu. |
| **Co když moje data obsahují ne‑číselné znaky?** | Planet čárový kód přijímá pouze číselná data. Zadání písmen vyvolá validační chybu. |
| **Jak změním velikost obrázku, aniž by to ovlivnilo šířku pruhu?** | Upravte vlastnosti `generator.parameters.image.width` a `height`; pruhy se škálují proporcionálně. |
| **Je možné přidat čitelný popisek?** | Použijte `generator.parameters.caption.visible = True` a nastavte `generator.parameters.caption.text = "Your text"` před uložením. |

---

## Tipy pro produkční použití

* **Ukládejte generátor do cache** pokud potřebujete vytvořit mnoho čárových kódů se stejným nastavením; opětovné použití instance snižuje režii.
* **Validujte vstup** před voláním `generate_planet_barcode`, aby se předešlo výjimkám za běhu.
* **Dávkové zpracování**: Procházejte seznam řetězců dat a zapisujte každý PNG do unikátně pojmenovaného souboru.
* **Performance**: For large batches, consider

## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto průvodci. Každý zdroj obsahuje kompletní funkční ukázky kódu s podrobnými vysvětleními, která vám pomohou zvládnout další funkce API a prozkoumat alternativní přístupy k implementaci ve vlastních projektech.

- [Kompletní tutoriál barcode generator pro vytvoření Planet čárového kódu v Pythonu](/barcode/english/python-java/general/complete-barcode-generator-tutorial-for-creating-a-planet-ba/)
- [Jak uložit PNG z příkladu barcode generator v Pythonu](/barcode/english/python-java/general/how-to-save-png-from-a-barcode-generator-example-in-python/)
- [Jak vytvořit čárový kód s textem pomocí formátu Planet v Pythonu](/barcode/english/python-java/general/how-to-create-barcode-with-text-using-the-planet-format-in-p/)