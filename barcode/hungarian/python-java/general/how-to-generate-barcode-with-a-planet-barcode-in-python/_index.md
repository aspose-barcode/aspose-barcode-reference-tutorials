---
category: general
date: 2026-12-22
description: Tanulja meg, hogyan generáljon vonalkódot Pythonban a Planet szimbólumkészlet
  használatával. Ez a lépésről‑lépésre útmutató azt is bemutatja, hogyan készíthet
  Planet vonalkódot üres sávokkal.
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
language: hu
lastmod: 2026-12-22
og_description: Hogyan generáljunk vonalkódot Pythonban a Planet szimbólumrendszerrel.
  Kövesse ezt az útmutatót, hogy egyedi méretekkel és üres vonalakkal rendelkező planet
  vonalkódot hozzon létre.
og_image_alt: Python code generating a Planet barcode saved as PNG
og_title: Hogyan generáljunk vonalkódot egy Planet vonalkóddal Pythonban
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
title: Hogyan generáljunk vonalkódot Planet vonalkóddal Pythonban
url: /hu/python-java/general/how-to-generate-barcode-with-a-planet-barcode-in-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hogyan generáljunk vonalkódot Planet vonalkóddal Pythonban

Ha szeretnéd megtudni, **hogyan generálj vonalkódot** Pythonban, ez az útmutató végigvezet a teljes folyamaton. Megmutatjuk, hogyan **hozhatsz létre Planet vonalkódot** testreszabható méretekkel és üres vonalakkal, majd hogyan mentheted el az eredményt PNG képként.

A vonalkódok programozott generálása kiküszöböli a grafikus szerkesztő kézi használatát, és garantálja, hogy minden leolvasás konzisztens legyen. A tutorial végére képes leszel:

* Telepíteni a szükséges könyvtárat.
* Inicializálni egy Planet vonalkód-generátort a saját adataiddal.
* Az X‑dimenziót finomabb részletekhez beállítani.
* Üres (kitöltetlen) vonalakkal megjeleníteni a vonalkódot.
* A képet lemezre menteni és ellenőrizni a kimenetet.

A példa a **Aspose.BarCode for Python via .NET** könyvtárat használja, amely több mint 150 vonalkód-szimbólumot támogat, köztük a ritkán használt Planet formátumot.

## Prerequisites

Mielőtt elkezdenéd, győződj meg róla, hogy rendelkezel a következőkkel:

| Követelmény | Indoklás |
|-------------|----------|
| Python 3.9 vagy újabb | A könyvtár a .NET 6+ célplatformra épül, amely a `pythonnet`‑en keresztül érhető el Pythonból. |
| `pip` (Python csomagkezelő) | Az Aspose.BarCode csomag telepítéséhez. |
| Írási jogosultsággal rendelkező könyvtár a kimeneti képhez | A szkript PNG fájlt ment ebbe a helyre. |

### Install the Aspose.BarCode package

```bash
pip install aspose-barcode
```

Ha `ImportError`‑t kapsz a hiányzó .NET futtatókörnyezet miatt, telepítsd a legújabb .NET 6 SDK‑t a Microsoft oldaláról, és győződj meg róla, hogy a `dotnet` elérhető a PATH‑ban.

## How to generate barcode – complete Python example

Az alábbi szkript egy önálló, futtatható példa, amely **létrehozza a Planet vonalkódot**, beállítja az üres vonalakat, és `PlanetEmptyBars.png` néven menti a képet.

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

**Miért fontos minden egyes lépés**

1. **A generátor létrehozása** – A `BarcodeGenerator` osztály a belépési pont minden vonalkódtípushoz. Az `EncodeTypes.PLANET` megadásával a könyvtár a Planet szimbólumot használja, amely egyes országok postai szolgáltatásai számára ideális.
2. **Az X‑dimenzió beállítása** – A `x_dimension.pixels` tulajdonság szabályozza egyetlen modul szélességét. A `4` érték magasabb felbontású vonalkódot eredményez, amely még olvasható marad, miközben több vizuális részletet biztosít.
3. **Üres vonalak megjelenítése** – A `filled_bars` `False` értékre állítása azt mondja a renderelőnek, hogy csak a vonalak körvonalait rajzolja. Ez akkor hasznos, ha “üreges” megjelenést szeretnél a márka vagy a tervezési korlátozások miatt.
4. **PNG‑ként mentés** – A `BarCodeImageFormat.PNG` veszteségmentes képet hoz létre, megőrizve a tiszta éleket, amelyek a megbízható leolvasáshoz szükségesek.

### Expected output

A szkript futtatása egy az alábbihoz hasonló fájlt hoz létre (a kép csak illusztrációs helyőrző).

![Planet barcode with empty bars generated by Python](/images/planet-empty-bars.png){: .align-center alt="Python kód, amely Planet vonalkódot generál és PNG‑ként ment"}

Nyisd meg a `output/PlanetEmptyBars.png` fájlt bármely képmegjelenítőben; egy téglalap alakú, kitöltetlen vonalakból álló mintát kell látnod, amely a `123456` numerikus karakterláncot ábrázolja. A képet Planet‑t támogató vonalkódolvasóval beolvasva az eredeti adatot kapod vissza.

## Steps to create planet barcode with custom options

Ha tovább szeretnéd finomhangolni a vonalkódot, az Aspose.BarCode API számos további paramétert kínál. Az alábbiakban a gyakori variációkat mutatjuk be, amelyekkel **Planet vonalkód** képek létrehozása során találkozhatsz.

### Adjusting image size and background color

```python
barcode_generator.parameters.image.width = 300   # width in pixels
barcode_generator.parameters.image.height = 150  # height in pixels
barcode_generator.parameters.image.background_color = System.Drawing.Color.LightGray
```

### Changing the foreground color

```python
barcode_generator.parameters.barcode.bar_color = System.Drawing.Color.DarkBlue
```

### Exporting to other formats

```python
barcode_generator.save("PlanetBarcode.jpg", BarCodeImageFormat.JPEG)
barcode_generator.save("PlanetBarcode.tif", BarCodeImageFormat.TIFF)
```

### Handling non‑numeric data

A Planet vonalkódok csak legfeljebb hat numerikus karaktert fogadnak el. A `"ABC123"` kódolására `ArgumentException` keletkezik. Ellenőrizd a bemenetet, mielőtt meghívnád a `generate_planet_barcode` függvényt.

```python
if not data.isdigit() or len(data) > 6:
    raise ValueError("Planet barcode requires 1‑6 numeric characters.")
```

## Common pitfalls and pro tips

| Probléma | Hogyan kerüld el |
|----------|-------------------|
| **Hiányzó .NET futtatókörnyezet** | Telepítsd a legújabb .NET 6 SDK‑t, és ellenőrizd, hogy a `dotnet --info` hiba nélkül fut. |
| **Helytelen adathossz** | A Planet vonalkódok legfeljebb hat számjegyet fogadnak; szükség esetén vágd le vagy töltsd fel a karakterláncot. |
| **Fájlengedélyi hibák** | Győződj meg róla, hogy a célkönyvtár létezik, és írási jogosultsággal rendelkezel. Használd a `os.makedirs(..., exist_ok=True)` megoldást, ahogy a példában látható. |
| **Váratlan képméret** | Az alapértelmezett képméret lehet túl kicsi nyomtatáshoz; állítsd be explicit módon az `image.width` és `image.height` értékeket. |
| **Zavaró `filled_bars` jelző** | A `True` szilárd vonalakat rajzol, a `False` csak a körvonalakat. Ellenőrizd a jelzőt a kívánt vizuális stílushoz. |

**Pro tipp:** Több vonalkód tömeges generálásakor használd ugyanazt a `BarcodeGenerator` példányt, és csak a `code_text` tulajdonságot frissítsd. Ez csökkenti az objektum‑létrehozási költséget és felgyorsítja a feldolgozást.

## Verify the barcode works

A PNG mentése után bármely ingyenes vonalkódolvasó alkalmazást (pl. ZXing Companion) használhatsz az adat ellenőrzésére:

1. Nyisd meg a leolvasó alkalmazást a mobil eszközödön.
2. Irányítsd a kamerát a monitoron megjelenő `PlanetEmptyBars.png` képre.
3. Az alkalmazásnak a `123456` (vagy a kódolt adat) értéket kell mutatnia.

Ha a leolvasó hibát jelez, ellenőrizd, hogy:

* A kép nincs tömörítve (használj PNG‑t a veszteségmentes minőségért).
* Az X‑dimenzió nincs túl alacsonyra állítva (a < 2 pixel értékek olvashatatlanná válhatnak).
* A vonalkód adatai megfelelnek a Planet numerikus szabályának.

## Conclusion

Ebben a tutorialban megtanultad, **hogyan generálj vonalkódot** Pythonban, és különösen, **hogyan hozz létre Planet vonalkódot** üres vonalakkal, egyedi modulmérettel és PNG kimenettel. A teljes, futtatható példa bemutatja a szükséges lépéseket – a Aspose.BarCode csomag telepítésétől a végső kép ellenőrzéséig.

Most már bővítheted ezt az alapot:

* Más szimbólumok generálása (QR, Code128, DataMatrix) az `EncodeTypes.PLANET` kicserélésével.
* Vonalkódgenerálás integrálása webszolgáltatásba vagy kötegelt feldolgozási csővezetékbe.
* Színek, méretek és kéformátumok testreszabása a márka irányelveidnek megfelelően.

Boldog kódolást, és legyenek a leolvasások mindig pontosak!

## What Should You Learn Next?

A következő tutorialok szorosan kapcsolódó témákat fednek le, amelyek a jelen útmutatóban bemutatott technikákra épülnek. Minden erőforrás teljes, működő kódrészleteket tartalmaz lépésről‑lépésre magyarázatokkal, hogy segítsenek elsajátítani további API funkciókat és alternatív megvalósítási megközelítéseket a saját projektjeidben.

- [Hogyan hozzunk létre Planet vonalkód PNG‑t Pythonban](/barcode/english/python-java/general/how-to-create-planet-barcode-png-with-python/)
- [Hogyan hozzunk létre szöveges vonalkódot a Planet formátummal Pythonban](/barcode/english/python-java/general/how-to-create-barcode-with-text-using-the-planet-format-in-p/)
- [Hogyan hozzunk létre Planet vonalkódot kitöltött és üres vonalakkal](/barcode/english/python-java/general/how-to-create-planet-barcode-with-filled-and-empty-bars/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}