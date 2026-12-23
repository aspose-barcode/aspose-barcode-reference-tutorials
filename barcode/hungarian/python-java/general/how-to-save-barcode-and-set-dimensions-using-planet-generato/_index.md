---
category: general
date: 2026-12-22
description: Tanulja meg, hogyan mentse el a vonalkódot, és hogyan állítsa be a méreteket
  egy egyszerű Python generátorral készített Planet vonalkód létrehozásakor.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to save barcode
- how to set dimensions
- create planet barcode
- barcode generator usage
language: hu
lastmod: 2026-12-22
og_description: 'Hogyan mentheted gyorsan a vonalkódot: ez az útmutató megmutatja,
  hogyan állíthatod be a méreteket, és generálhatsz Planet vonalkódot Python segítségével.'
og_image_alt: Screenshot showing a saved Planet barcode PNG created by the tutorial
og_title: Hogyan mentse el a vonalkódot és állítsa be a méreteket a Planet generátorral
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Learn how to save barcode and how to set dimensions when creating a
    Planet barcode with a simple Python generator.
  headline: How to save barcode and set dimensions using Planet generator
  type: TechArticle
- description: Learn how to save barcode and how to set dimensions when creating a
    Planet barcode with a simple Python generator.
  name: How to save barcode and set dimensions using Planet generator
  steps:
  - name: Expected output
    text: Running the script creates a file named `PostalPlanetAutoHeight.png` inside
      `YOUR_DIRECTORY`. Opening the image shows a clean Planet barcode that encodes
      `123456`, with each module 4 px wide and the height automatically calculated.
  - name: Changing the image format
    text: 'If your workflow requires JPEG for web delivery, modify the `save` call:'
  - name: Adding a border or background color
    text: 'The generator’s `parameters` object offers many visual tweaks:'
  - name: Handling errors gracefully
    text: 'When writing production‑grade code, wrap the save operation in a try‑except
      block to catch I/O errors:'
  - name: Next steps
    text: '* Explore other `EncodeTypes` to generate QR codes or Code128 barcodes.
      * Experiment with `generator.parameters` to customize colors, margins, and text
      captions. * Integrate the generator into a Flask or Django web service for on‑demand
      barcode creation.'
  type: HowTo
tags:
- barcode
- Python
- Aspose
title: Hogyan mentse el a vonalkódot és állítsa be a méreteket a Planet generátorral
url: /hu/python-java/general/how-to-save-barcode-and-set-dimensions-using-planet-generato/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hogyan mentse el a vonalkódot és állítsa be a méreteket a Planet generátorral

**How to save barcode** gyakori feladat, amikor programozottan generál vonalkódokat. Ebben az útmutatóban megtanulja, **hogyan állítsa be a méreteket** és **hogyan hozza létre a Planet vonalkód** képeket az Aspose.BarCode Python API-val, majd hogyan tárolja őket PNG fájlokként a lemezen.

Minden lépésen végigvezetjük – a SDK telepítésétől az X‑dimenzió testreszabásáig, egészen a kép mentéséig. A végére egy teljes, futtatható szkriptet kap, amely bármely Python projektbe beilleszthető. Külső dokumentációra nincs szükség; a útmutató önálló, és az Aspose.BarCode 22.9 (a cikk írásakor elérhető legújabb verzió) verzióval működik.

## Előfeltételek

Mielőtt elkezdené, győződjön meg róla, hogy rendelkezik:

* Python 3.8 vagy újabb verzióval telepítve.
* Érvényes Aspose.BarCode for Python licenccel (vagy a 30‑napos értékelő kulccsal).
* Alapvető ismeretekkel a Python importálásáról és az objektum‑orientált kódról.

Ha telepítenie kell a SDK‑t, futtassa:

```bash
pip install aspose-barcode
```

> **Pro tipp:** Használjon virtuális környezetet (`python -m venv .venv`) a függőségek elszigeteléséhez.

## 1. lépés: Könyvtár importálása és Planet vonalkód generátor példányosítása

Az első dolog, amit meg kell tennie, ha **Planet vonalkód** képeket szeretne **létrehozni**, egy `BarcodeGenerator` objektum létrehozása. A konstruktor két argumentumot vár: a vonalkód típusát (`EncodeTypes.Planet`) és a kódolni kívánt adatot.

```python
# Step 1: Create a Planet barcode generator with the data to encode
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

# The string "123456" is the payload that will be encoded in the Planet symbol
generator = BarcodeGenerator(EncodeTypes.Planet, "123456")
```

*Miért fontos:* A `BarcodeGenerator` a központi objektum, amely minden vonalkód beállítást tartalmaz. Az `EncodeTypes.Planet` megadása azt jelzi a könyvtárnak, hogy a Planet szimbólumkészletet használja, amely ideális postai alkalmazásokhoz.

## 2. lépés: Méretek beállítása – az X‑dimenzió (modul szélesség) módosítása

A Planet vonalkódok automatikusan számítják ki a magasságot az X‑dimenzió alapján. Az X‑dimenzió konkrét pixelértékre állítása lehetővé teszi a teljes méret szabályozását anélkül, hogy manuálisan kellene számolni a magasságot.

```python
# Step 2: Set the X‑dimension (module width) to 4 pixels for automatic height scaling
generator.parameters.barcode.x_dimension.pixels = 4
```

*Magyarázat:*  
* `generator.parameters.barcode.x_dimension` egy tulajdonságcsoport, amely egyetlen vonalkód modul szélességét szabályozza.  
* A `4` pixel érték hozzárendelése azt jelenti, hogy minden vonal (vagy szóköz) 4 px széles lesz. A könyvtár ezután arányosan méretezi a vonalkód magasságát, megőrizve a helyes képarányt a Planet szimbólumoknál.

> **Gyakori kérdés:** *Mi van, ha nagyobb vonalkódra van szükségem?*  
> Növelje a pixelértéket (például `8` vagy `12`). A magasság automatikusan igazodik, így nincs szükség külön magasság‑logikára.

## 3. lépés: Vonalkód mentése – a kép PNG‑ként való tárolása

Miután a generátor be van állítva, **mentheti a vonalkódot** egy fájlba. A `save` metódus egy fájlútvonalat és egy képformátum‑enumot vár.

```python
# Step 3: Save the barcode as a PNG image
output_path = "YOUR_DIRECTORY/PostalPlanetAutoHeight.png"
generator.save(output_path, BarCodeImageFormat.Png)
print(f"Barcode saved to {output_path}")
```

*Miért érdemes:* A PNG veszteségmentes tömörítést biztosít, így a vonalkód éles marad nyomtatás vagy webes megjelenítés esetén. Ha más formátumra van szüksége (JPEG, BMP, TIFF), cserélje a `BarCodeImageFormat.Png` értéket a megfelelő enumra.

### Várható kimenet

A szkript futtatása egy `PostalPlanetAutoHeight.png` nevű fájlt hoz létre a `YOUR_DIRECTORY` könyvtárban. A kép megnyitása egy tiszta Planet vonalkódot mutat, amely a `123456` adatot kódolja, minden modul 4 px széles, a magasság pedig automatikusan számított.

## Teljes, futtatható példa

Az alábbiakban a teljes program látható, amelyet bemásolhat egy `generate_planet_barcode.py` nevű fájlba, majd futtathat:

```python
# generate_planet_barcode.py
# -------------------------------------------------
# Complete example: create, configure, and save a Planet barcode
# -------------------------------------------------

from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat
import os

def main():
    # Ensure the output directory exists
    output_dir = "output"
    os.makedirs(output_dir, exist_ok=True)

    # 1️⃣ Create the generator with the payload
    generator = BarcodeGenerator(EncodeTypes.Planet, "123456")

    # 2️⃣ Set the X‑dimension to control size (4 px = moderate size)
    generator.parameters.barcode.x_dimension.pixels = 4

    # 3️⃣ Save as PNG
    output_file = os.path.join(output_dir, "PostalPlanetAutoHeight.png")
    generator.save(output_file, BarCodeImageFormat.Png)

    print(f"✅ Barcode saved successfully: {output_file}")

if __name__ == "__main__":
    main()
```

A `python generate_planet_barcode.py` parancs futtatása a következőt írja ki:

```
✅ Barcode saved successfully: output/PostalPlanetAutoHeight.png
```

A kép most már használható postai címkékben, logisztikai szoftverekben vagy bármely olyan rendszerben, amely támogatja a Planet vonalkódokat.

## Haladó használat (opcionális)

### Képformátum módosítása

Ha a munkafolyamat JPEG‑et igényel webes szállításhoz, módosítsa a `save` hívást:

```python
generator.save(output_file.replace(".png", ".jpg"), BarCodeImageFormat.Jpeg)
```

### Szegély vagy háttérszín hozzáadása

A generátor `parameters` objektuma számos vizuális finomhangolást kínál:

```python
# Add a light gray background
generator.parameters.barcode.back_color = (220, 220, 220)  # RGB tuple

# Add a thin black border
generator.parameters.barcode.border_width = 1
generator.parameters.barcode.border_color = (0, 0, 0)
```

Ezek a beállítások akkor hasznosak, ha a vonalkódot színes űrlapokon kell megjeleníteni.

### Hibák kezelése elegánsan

Produkciós szintű kód írásakor csomagolja a mentési műveletet egy try‑except blokkba, hogy elkapja az I/O hibákat:

```python
try:
    generator.save(output_path, BarCodeImageFormat.Png)
except Exception as e:
    print(f"❌ Failed to save barcode: {e}")
```

## Gyakran feltett kérdések

| Kérdés | Válasz |
|----------|--------|
| **Kell-e manuálisan megadni a magasságot?** | Nem. A Planet vonalkódok esetén a magasság az X‑dimenzióból származik, így a `x_dimension.pixels` beállítása elegendő. |
| **Kódolhatok‑e hosszabb karakterláncokat?** | A Planet szimbólumkészlet legfeljebb 12 numerikus karaktert támogat. Ennek túllépése `ArgumentException`‑t eredményez. |
| **Alkalmas‑e a generált PNG a nyomtatókhoz?** | Igen. A PNG veszteségmentes, a felbontást az X‑dimenzió határozza meg. Magasabb DPI‑hoz növelje a pixelértéket. |
| **Milyen egyéb vonalkód típusokat generálhatok?** | Ugyanaz a `BarcodeGenerator` osztály támogatja a QR, Code128, DataMatrix és még sok más típust – egyszerűen cserélje az `EncodeTypes.Planet` értéket egy másik enumra. |

## Összegzés

Most már tudja, **hogyan mentse el a vonalkód képeket**, **hogyan állítsa be a méreteket**, és **hogyan hozza létre a Planet vonalkód** szimbólumokat az Aspose.BarCode Python könyvtár segítségével. A teljes szkript bemutatja a **vonalkód generátor használatát** az elejétől a végéig, és könnyen kiterjeszthető más formátumokra, színekre vagy hibakezelési scenáriókra.

### Következő lépések

* Fedezze fel a többi `EncodeTypes` értéket QR kódok vagy Code128 vonalkódok generálásához.  
* Kísérletezzen a `generator.parameters` beállításaival színek, margók és szövegcímkék testreszabásához.  
* Integrálja a generátort egy Flask vagy Django webszolgáltatásba, hogy igény szerint hozhasson létre vonalkódokat.

Jó kódolást, és élvezze a tiszta, nyomtatható vonalkódokat, amelyeket most már néhány Python sorral előállíthat!


## Mit kellene legközelebb megtanulnia?


Az alábbi oktatóanyagok szorosan kapcsolódó témákat fednek le, amelyek a jelen útmutatóban bemutatott technikákra épülnek. Minden forrás komplett, működő kódrészletet tartalmaz lépés‑ről‑lépésre magyarázatokkal, hogy segítsen elsajátítani további API funkciókat és alternatív megvalósítási megközelítéseket saját projektjeiben.

- [How to save PNG from a barcode generator example in Python](/barcode/english/python-java/general/how-to-save-png-from-a-barcode-generator-example-in-python/)
- [How to create planet barcode PNG with Python](/barcode/english/python-java/general/how-to-create-planet-barcode-png-with-python/)
- [How to create barcode with text using the Planet format in Python](/barcode/english/python-java/general/how-to-create-barcode-with-text-using-the-planet-format-in-p/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}