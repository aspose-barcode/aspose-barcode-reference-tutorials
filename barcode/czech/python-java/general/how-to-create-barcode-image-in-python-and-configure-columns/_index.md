---
category: general
date: 2026-12-30
description: Rychle vytvořte obrázek čárového kódu v Pythonu – generujte čárový kód
  Databar Expanded Stacked s vlastními sloupci, přidejte text a naučte se, jak uložit
  čárový kód jako PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create barcode image
- generate barcode with text
- how to configure columns
- barcode generator python
- how to save barcode
language: cs
lastmod: 2026-12-30
og_description: Vytvořte obrázek čárového kódu v Pythonu pomocí tohoto tutoriálu.
  Naučte se generovat čárový kód s textem, nastavit sloupce a uložit čárový kód jako
  PNG.
og_image_alt: Python‑generated Databar Expanded Stacked barcode with 4 columns saved
  as PNG
og_title: Vytvořte obrázek čárového kódu v Pythonu – krok za krokem
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Create barcode image in Python quickly—generate a Databar Expanded
    Stacked barcode with custom columns, add text, and learn how to save barcode as
    PNG.
  headline: How to create barcode image in Python and configure columns
  type: TechArticle
tags:
- barcode
- python
- image-generation
title: Jak vytvořit obrázek čárového kódu v Pythonu a nastavit sloupce
url: /cs/python-java/general/how-to-create-barcode-image-in-python-and-configure-columns/
---

# Jak vytvořit obrázek čárového kódu v Pythonu a nastavit sloupce

Pokud potřebujete **vytvořit obrázek čárového kódu** z Python kódu, tento návod vám přesně ukáže, jak na to. Vygenerujeme čárový kód Databar Expanded Stacked, který obsahuje vlastní text, nastavíme počet sloupců a výsledek uložíme jako soubor PNG.  

Mnoho vývojářů se ptá, jak **generovat čárový kód s textem** a zároveň řídit detaily rozvržení, jako je počet sloupců. Tento tutoriál na tuto otázku odpovídá a poskytuje připravený příklad ke spuštění.

Projdete každý krok, od instalace potřebné knihovny po přizpůsobení parametrů čárového kódu a nakonec zápis obrázku na disk. Nepotřebujete žádnou externí dokumentaci – stačí zkopírovat kód, spustit jej a získáte obrázek čárového kódu, který můžete vložit do zpráv, štítků nebo webových stránek.

## Požadavky

* Nainstalovaný Python 3.8+.
* Přístup k balíčku `python-barcode` nebo jakémukoli SDK čárových kódů, které poskytuje třídu `BarcodeGenerator` (příklad používá hypotetické API ve stylu `aspose.barcode`, ale koncepty platí pro většinu knihoven).
* Oprávnění k zápisu do adresáře, kam chcete obrázek uložit.

Pokud knihovnu ještě nemáte nainstalovanou, spusťte:

```bash
pip install aspose-barcode
```

> **Tip:** Použijte virtuální prostředí (`python -m venv venv`), aby byly závislosti izolovány.

## Krok 1: Naimportujte třídy čárového kódu a vytvořte generátor

Prvním krokem, který musíte provést pro **vytvoření obrázku čárového kódu**, je vytvořit instanci objektu generátoru s požadovanou symbologií a textem, který chcete zakódovat.

```python
# Step 1: Import required classes
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

# Initialize the generator for Databar Expanded Stacked with custom text
generator = BarcodeGenerator(
    EncodeTypes.DatabarExpandedStacked,      # symbology
    "Databar Expanded Stacked long"         # text to encode
)
```

*Proč je tento krok důležitý*: `BarcodeGenerator` spojuje typ čárového kódu (`EncodeTypes.DatabarExpandedStacked`) a lidsky čitelný text. Pokud argument textu vynecháte, vygenerovaný obrázek bude prázdný nebo bude obsahovat výchozí data, což podkopává účel **generování čárového kódu s textem**.

## Krok 2: Jak nastavit sloupce pro čárový kód

Ve výchozím nastavení formát Databar Expanded Stacked používá jeden sloupec. Pro úpravu vizuální hustoty můžete nastavit vlastnost `columns` ve skupině parametrů `data_bar`.

```python
# Step 2: Configure the barcode to use 4 columns
generator.parameters.barcode.data_bar.columns = 4
```

### Pochopení nastavení sloupců

* **Co to dělá:** Zvýšením počtu sloupců se zakódovaná data rozprostřou na více vertikálních částí, čímž se čárový kód rozšíří, ale bude snazší pro skenery jej přečíst při tisku ve větších rozměrech.
* **Kdy to použít:** Pokud má váš štítek dostatek vodorovného prostoru nebo potřebujete vyšší spolehlivost skenování, doporučuje se nastavení sloupců.
* **Hraniční případ:** Nastavení `columns` na hodnotu mimo povolený rozsah (obvykle 1‑4) vyvolá výjimku. Vždy ověřujte hodnotu, pokud pochází od uživatele.

## Krok 3: Jak uložit čárový kód jako soubor obrázku

Nyní, když je generátor plně nakonfigurován, můžete **uložit čárový kód** do souboru PNG (nebo jakéhokoli podporovaného formátu). Metoda `save` přijímá cílovou cestu a výčet formátu obrázku.

```python
# Step 3: Save the generated barcode as a PNG image
output_path = "YOUR_DIRECTORY/DatabarExpandedCols4.png"
generator.save(output_path, BarCodeImageFormat.PNG)
print(f"Barcode image saved to {output_path}")
```

*Proč je to důležité*: Operace `save` zapíše rastrovou reprezentaci na disk, což vám umožní vložit soubor do PDF, HTML stránek nebo jej přímo vytisknout. Použití `BarCodeImageFormat.PNG` zajišťuje bezztrátovou kompresi a širokou kompatibilitu.

### Očekávaný výstup

Spuštěním výše uvedených tří kroků vznikne soubor s názvem `DatabarExpandedCols4.png`. Otevřením souboru se zobrazí **obrázek čárového kódu**, který vypadá podobně jako ilustrace níže:

![Čárový kód Databar Expanded Stacked se 4 sloupci](databar_expanded_cols4.png){alt="Pythonem vygenerovaný čárový kód Databar Expanded Stacked se 4 sloupci uložený jako PNG"}

Obrázek obsahuje zakódovaný text “Databar Expanded Stacked long” pod čarami, což potvrzuje, že jsme úspěšně **vygenerovali čárový kód s textem**.

## Kompletní, spustitelný příklad

Spojením všech částí zde máte samostatný skript, který můžete zkopírovat do souboru `create_barcode.py` a spustit:

```python
"""
Full example: create barcode image in Python,
configure columns, and save as PNG.
"""

from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

def create_databar_expanded_stacked(output_dir: str, filename: str = "DatabarExpandedCols4.png"):
    # Initialize generator with desired text
    generator = BarcodeGenerator(
        EncodeTypes.DatabarExpandedStacked,
        "Databar Expanded Stacked long"
    )

    # Configure to use 4 columns
    generator.parameters.barcode.data_bar.columns = 4

    # Build full output path
    output_path = f"{output_dir}/{filename}"

    # Save as PNG
    generator.save(output_path, BarCodeImageFormat.PNG)
    print(f"Barcode image saved to {output_path}")

if __name__ == "__main__":
    # Replace with your actual directory
    create_databar_expanded_stacked("YOUR_DIRECTORY")
```

Spuštěním tohoto skriptu se vytvoří stejný PNG soubor, jak byl popsán dříve. Klidně změňte hodnotu `columns`, výčet `EncodeTypes` nebo řetězec textu podle vašich potřeb.

## Často kladené otázky a řešení problémů

| Otázka | Odpověď |
|----------|--------|
| **Mohu generovat jiné typy čárových kódů?** | Ano. Nahraďte `EncodeTypes.DatabarExpandedStacked` libovolnou podporovanou hodnotou výčtu, například `EncodeTypes.Code128` nebo `EncodeTypes.QR`. |
| **Co když adresář neexistuje?** | Metoda `save` vyhodí `FileNotFoundError`. Nejprve vytvořte adresář (`os.makedirs(output_dir, exist_ok=True)`). |
| **Jak změním formát obrázku?** | Předáte jinou hodnotu `BarCodeImageFormat`, např. `BarCodeImageFormat.JPEG` nebo `BarCodeImageFormat.BMP`. |
| **Je možné nastavit rozlišení obrázku?** | Ano. Před voláním `save` upravte `generator.parameters.image.resolution`. |
| **Co když potřebuji vložit čárový kód do PDF?** | Nejprve vygenerujte PNG, poté použijte PDF knihovnu (např. `reportlab`) k vložení obrázku. |

## Tipy pro produkční použití

* **Validujte vstup** – vždy očistěte text, který předáváte generátoru, aby nedošlo k útokům typu injection, pokud je zdroj řízen uživatelem.
* **Ukládejte vygenerované obrázky do cache** – pokud je stejný čárový kód požadován opakovaně, uložte PNG a podávejte jej z disku nebo CDN.
* **Dávkové zpracování** – obalte logiku tvorby do smyčky pro generování více čárových kódů v jednom běhu, přičemž pro výkon znovu použijete jedinou instanci `BarcodeGenerator`.

## Závěr

Nyní víte, jak v Pythonu **vytvořit soubory s obrázkem čárového kódu**, **generovat čárový kód s textem**, **nastavit sloupce** a **uložit čárový kód** jako PNG. Dodržením tříkrokového postupu – inicializace generátoru, úprava počtu sloupců a zápis obrázku – můžete vkládat čárové kódy do jakéhokoli workflow řízeného Pythonem, od inventárních systémů po automatizovanou tvorbu zpráv.

Jste připraveni na další kroky? Zkuste generovat QR kódy, upravit barvy nebo integrovat výstup přímo do PDF pomocí `reportlab`. Každé z těchto rozšíření staví na stejných základech, které jsou zde popsány, a zajišťuje tak plynulý učební proces.

Šťastné programování!

## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto návodu. Každý zdroj obsahuje kompletní funkční ukázky kódu s podrobnými vysvětleními, které vám pomohou zvládnout další funkce API a prozkoumat alternativní přístupy k implementaci ve vašich projektech.

- [Jak vytvořit obrázek čárového kódu v Pythonu s Aspose.BarCode](/barcode/english/python-java/general/how-to-create-barcode-image-in-python-with-aspose-barcode/)
- [Jak vytvořit QR čárový kód a exportovat jej jako PNG obrázek](/barcode/english/python-java/general/how-to-create-qr-barcode-and-export-it-as-a-png-image/)
- [Jak vytvořit obrázek poštovního čárového kódu s Pythonem](/barcode/english/python-java/general/how-to-create-postal-barcode-image-with-python/)