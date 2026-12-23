---
category: general
date: 2026-12-22
description: Naučte se, jak generovat čárový kód v Pythonu pomocí symbologie Planet.
  Tento krok‑za‑krokem průvodce také ukazuje, jak vytvořit planetární čárový kód s
  prázdnými pruhy.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to generate barcode
- create planet barcode
- Python barcode library
- Planet symbology
- empty bar barcode
- barcode image format PNG
language: cs
lastmod: 2026-12-22
og_description: Jak generovat čárový kód v Pythonu pomocí symbologie Planet. Postupujte
  podle tohoto návodu a vytvořte planetární čárový kód s vlastními rozměry a prázdnými
  pruhy.
og_image_alt: Python code generating a Planet barcode saved as PNG
og_title: Jak vygenerovat čárový kód Planet v Pythonu
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Learn how to generate barcode in Python using the Planet symbology.
    This step‑by‑step guide also shows how to create planet barcode with empty bars.
  headline: How to generate barcode with a Planet barcode in Python
  type: TechArticle
- description: Learn how to generate barcode in Python using the Planet symbology.
    This step‑by‑step guide also shows how to create planet barcode with empty bars.
  name: How to generate barcode with a Planet barcode in Python
  steps:
  - name: Install the Aspose.BarCode package
    text: '```bash pip install aspose-barcode ```'
  - name: Expected output
    text: Running the script creates a file similar to the one shown below (the image
      is a placeholder for illustration purposes).
  - name: Adjusting image size and background color
    text: '```python barcode_generator.parameters.image.width = 300 # width in pixels
      barcode_generator.parameters.image.height = 150 # height in pixels barcode_generator.parameters.image.background_color
      = System.Drawing.Color.LightGray ```'
  - name: Changing the foreground color
    text: '```python barcode_generator.parameters.barcode.bar_color = System.Drawing.Color.DarkBlue
      ```'
  - name: Exporting to other formats
    text: '```python barcode_generator.save("PlanetBarcode.jpg", BarCodeImageFormat.JPEG)
      barcode_generator.save("PlanetBarcode.tif", BarCodeImageFormat.TIFF) ```'
  - name: Handling non‑numeric data
    text: Planet barcodes only accept up to six numeric characters. Attempting to
      encode `"ABC123"` raises an `ArgumentException`. Validate your input before
      calling `generate_planet_barcode`.
  type: HowTo
tags:
- barcode
- Python
- Aspose.BarCode
- image generation
title: Jak vygenerovat čárový kód Planet v Pythonu
url: /cs/python-java/general/how-to-generate-barcode-with-a-planet-barcode-in-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak vygenerovat čárový kód s Planet čárovým kódem v Pythonu

Pokud potřebujete vědět **jak vygenerovat čárový kód** v Pythonu, tento průvodce vás provede celým procesem. Také vám ukážeme, jak **vytvořit planet čárový kód** s přizpůsobitelnými rozměry a prázdnými pruhy a výsledek uložit jako PNG obrázek.

Programové generování čárových kódů odstraňuje ruční krok používání grafického editoru a zaručuje, že každý sken bude konzistentní. Na konci tohoto tutoriálu budete schopni:

* Nainstalovat požadovanou knihovnu.
* Inicializovat generátor Planet čárového kódu s vlastními daty.
* Upravit X‑dimenzi pro jemnější detail.
* Vykreslit čárový kód s prázdnými (nevyplněnými) pruhy.
* Uložit obrázek na disk a ověřit výstup.

Příklad používá knihovnu **Aspose.BarCode for Python via .NET**, která podporuje více než 150 symbologií čárových kódů, včetně zřídka používaného formátu Planet.

## Požadavky

Před zahájením se ujistěte, že máte:

| Požadavek | Důvod |
|-------------|--------|
| Python 3.9 nebo novější | Knihovna cílí na .NET 6+, který je v Pythonu zpřístupněn přes `pythonnet`. |
| `pip` (správce balíčků Pythonu) | Pro instalaci balíčku Aspose.BarCode. |
| Zapisovatelný adresář pro výstupní obrázek | Skript uloží PNG soubor do tohoto umístění. |

### Instalace balíčku Aspose.BarCode

```bash
pip install aspose-barcode
```

Pokud narazíte na `ImportError` týkající se chybějícího .NET runtime, nainstalujte nejnovější .NET 6 SDK z webu Microsoftu a ujistěte se, že `dotnet` je ve vaší PATH.

## Jak vygenerovat čárový kód – kompletní příklad v Pythonu

Následující skript je samostatný, spustitelný příklad, který **vytváří Planet čárový kód**, konfiguruje prázdné pruhy a zapisuje obrázek jako `PlanetEmptyBars.png`.

```python
# barcode_planet_example.py
import os
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

def generate_planet_barcode(data: str, output_path: str, x_pixels: int = 4, filled: bool = False):
    """
    Generates a Planet barcode with the given data.

    Args:
        data: The string to encode (Planet supports numeric data up to 6 digits).
        output_path: Full file path where the PNG image will be saved.
        x_pixels: Width of a single module (X‑dimension) in pixels. Default is 4 for finer detail.
        filled: When False the bars are rendered empty (unfilled). When True they are solid.
    """
    # Step 1: Create a Planet barcode generator with the desired data
    barcode_generator = BarcodeGenerator(EncodeTypes.PLANET, data)

    # Step 2: Set the module (X) dimension to the requested pixel size
    barcode_generator.parameters.barcode.x_dimension.pixels = x_pixels

    # Step 3: Configure the barcode to render empty (unfilled) bars
    barcode_generator.parameters.barcode.filled_bars = filled

    # Ensure the output directory exists
    os.makedirs(os.path.dirname(output_path), exist_ok=True)

    # Step 4: Save the generated barcode as a PNG image
    barcode_generator.save(output_path, BarCodeImageFormat.PNG)

    print(f"Barcode saved to {output_path}")

if __name__ == "__main__":
    # Example usage – change the values as needed
    data_to_encode = "123456"                     # Planet accepts up to 6 numeric characters
    output_file = "output/PlanetEmptyBars.png"   # Adjust the directory to your preference

    generate_planet_barcode(
        data=data_to_encode,
        output_path=output_file,
        x_pixels=4,        # finer detail than the default 2‑pixel module
        filled=False      # render empty bars (the core of this tutorial)
    )
```

**Proč je každý krok důležitý**

1. **Vytvoření generátoru** – Třída `BarcodeGenerator` je vstupním bodem pro jakýkoli typ čárového kódu. Přenesením `EncodeTypes.PLANET` říkáte knihovně, aby použila symbologii Planet, která je ideální pro poštovní služby v některých zemích.
2. **Nastavení X‑dimenze** – Vlastnost `x_dimension.pixels` řídí šířku jednoho modulu. Hodnota `4` poskytuje vyšší rozlišení čárového kódu, který zůstává čitelný a zároveň nabízí více vizuálního detailu.
3. **Vykreslování prázdných pruhů** – Nastavením `filled_bars` na `False` řeknete rendereru, aby kreslil jen obrysy pruhů. To je užitečné, když potřebujete „prázdný“ vzhled pro branding nebo designová omezení.
4. **Ukládání jako PNG** – `BarCodeImageFormat.PNG` vytváří bezztrátový obrázek, který zachovává ostré hrany potřebné pro spolehlivé skenování.

### Očekávaný výstup

Spuštěním skriptu vznikne soubor podobný tomu, který je zobrazen níže (obrázek je jen ilustrativní ukázka).

![Planet čárový kód s prázdnými pruhy vygenerovaný v Pythonu](/images/planet-empty-bars.png){: .align-center alt="Python kód generující Planet čárový kód uložený jako PNG"}

Otevřete `output/PlanetEmptyBars.png` v libovolném prohlížeči obrázků; měli byste vidět obdélníkový vzor nevyplněných pruhů představujících číselný řetězec `123456`. Skenováním obrázku čtečkou čárových kódů, která podporuje Planet, získáte původní data.

## Kroky k vytvoření planet čárového kódu s vlastními možnostmi

Pokud potřebujete čárový kód dále upravit, API Aspose.BarCode nabízí mnoho dalších parametrů. Níže jsou běžné varianty, se kterými se můžete setkat při **vytváření planet čárových kódů**.

### Úprava velikosti obrázku a barvy pozadí

```python
barcode_generator.parameters.image.width = 300   # width in pixels
barcode_generator.parameters.image.height = 150  # height in pixels
barcode_generator.parameters.image.background_color = System.Drawing.Color.LightGray
```

### Změna barvy popředí

```python
barcode_generator.parameters.barcode.bar_color = System.Drawing.Color.DarkBlue
```

### Export do jiných formátů

```python
barcode_generator.save("PlanetBarcode.jpg", BarCodeImageFormat.JPEG)
barcode_generator.save("PlanetBarcode.tif", BarCodeImageFormat.TIFF)
```

### Zpracování nečíselných dat

Planet čárové kódy přijímají maximálně šest číselných znaků. Pokus o zakódování `"ABC123"` vyvolá `ArgumentException`. Ověřte vstup před voláním `generate_planet_barcode`.

```python
if not data.isdigit() or len(data) > 6:
    raise ValueError("Planet barcode requires 1‑6 numeric characters.")
```

## Časté úskalí a tipy pro profesionály

| Úskalí | Jak se mu vyhnout |
|---------|-----------------|
| **Chybějící .NET runtime** | Nainstalujte nejnovější .NET 6 SDK a ověřte, že `dotnet --info` běží bez chyby. |
| **Nesprávná délka dat** | Planet čárové kódy akceptují maximálně šest číslic; řetězec ořízněte nebo doplňte podle potřeby. |
| **Chyby oprávnění souboru** | Ujistěte se, že adresář, do kterého zapisujete, existuje a máte oprávnění k zápisu. Použijte `os.makedirs(..., exist_ok=True)` podle ukázky. |
| **Neočekávaná velikost obrázku** | Výchozí velikost obrázku může být příliš malá pro tisk; explicitně nastavte `image.width` a `image.height`. |
| **Zaměňování příznaku `filled_bars`** | `True` vykresluje plné pruhy; `False` vykresluje obrysy. Dvakrát zkontrolujte příznak pro požadovaný vizuální styl. |

**Tip pro profesionály:** Při generování mnoha čárových kódů ve šarži znovu použijte jedinou instanci `BarcodeGenerator` a pouze aktualizujte vlastnost `code_text`. Tím snížíte režii vytváření objektů a urychlíte zpracování.

## Ověření funkčnosti čárového kódu

Po uložení PNG můžete použít libovolnou bezplatnou aplikaci pro skenování čárových kódů (např. ZXing Companion) a potvrdit data:

1. Otevřete aplikaci skeneru na svém mobilním zařízení.
2. Naměřte kamerou `PlanetEmptyBars.png` zobrazený na vašem monitoru.
3. Aplikace by měla zobrazit `123456` (nebo jakákoliv data, která jste zakódovali).

Pokud skener hlásí chybu, zkontrolujte, že:

* Obrázek není komprimován (použijte PNG pro bezztrátovou kvalitu).
* X‑dimenze není nastavena příliš nízko (hodnoty < 2 pixelů mohou být nečitelné).
* Data čárového kódu splňují pravidlo Planet, že jsou jen číselná.

## Závěr

V tomto tutoriálu jste se naučili **jak vygenerovat čárový kód** v Pythonu a konkrétně **jak vytvořit planet čárový kód** s prázdnými pruhy, vlastním modulem a výstupem PNG. Kompletní, spustitelný příklad demonstruje každý potřebný krok – od instalace balíčku Aspose.BarCode až po ověření finálního obrázku.

Nyní můžete tuto základnu rozšířit na:

* Generování dalších symbologií (QR, Code128, DataMatrix) změnou `EncodeTypes.PLANET`.
* Integraci generování čárových kódů do webové služby nebo šaržového zpracování.
* Přizpůsobení barev, velikostí a formátů obrázků podle vašich brandových směrnic.

Šťastné programování a ať jsou vaše skeny vždy přesné!

## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto průvodci. Každý zdroj obsahuje kompletní funkční ukázky kódu s podrobnými vysvětleními, aby vám pomohl zvládnout další funkce API a prozkoumat alternativní implementační přístupy ve vašich projektech.

- [Jak vytvořit Planet čárový kód PNG v Pythonu](/barcode/english/python-java/general/how-to-create-planet-barcode-png-with-python/)
- [Jak vytvořit čárový kód s textem pomocí formátu Planet v Pythonu](/barcode/english/python-java/general/how-to-create-barcode-with-text-using-the-planet-format-in-p/)
- [Jak vytvořit Planet čárový kód s vyplněnými a prázdnými pruhy](/barcode/english/python-java/general/how-to-create-planet-barcode-with-filled-and-empty-bars/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}