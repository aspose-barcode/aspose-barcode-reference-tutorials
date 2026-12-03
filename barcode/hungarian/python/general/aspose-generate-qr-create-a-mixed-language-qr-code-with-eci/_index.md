---
category: general
date: 2026-12-03
description: Aspose QR-kód generálása ECI támogatással Pythonban – tanulja meg, hogyan
  adhat hozzá ECI-t, és hogyan hozhat létre QR vonalkódot vegyes nyelvű szöveget tartalmazó
  karakterláncból.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- aspose generate qr
- how to add eci
- qr barcode from string
- qr code with eci
- mixed language qr
language: hu
lastmod: 2026-12-03
og_description: Az Aspose QR-kódot generál ECI-vel Pythonban. Ez az útmutató bemutatja,
  hogyan adhatunk hozzá ECI-t, hogyan hozhatunk létre QR vonalkódot karakterláncból,
  és hogyan kezelhetünk vegyes nyelvű adatokat.
og_image_alt: QR code generated with Aspose showing mixed language text and ECI
og_title: Aspose QR generálása – vegyes nyelvű QR ECI-vel Pythonban
schemas:
- author: Aspose
  dateModified: '2026-12-03'
  description: Aspose generate QR code with ECI support in Python – learn how to add
    ECI and build a QR barcode from string containing mixed language text.
  headline: 'Aspose generate QR: create a mixed‑language QR code with ECI in Python'
  type: TechArticle
tags:
- Aspose
- QR code
- Python
- Barcode generation
title: 'Aspose QR generálás: vegyes nyelvű QR kód létrehozása ECI-vel Pythonban'
url: /hu/python/general/aspose-generate-qr-create-a-mixed-language-qr-code-with-eci/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose generate QR: keverék nyelvű QR kód létrehozása ECI-vel Pythonban

Ha **aspose generate qr** képekre van szüksége, amelyek több nyelvet tartalmaznak, ez az útmutató megmutatja, hogyan lehet ezt néhány Python sorral megvalósítani. Megtanulja, hogyan adjon hozzá ECI (Extended Channel Identifier) szegmenseket, kombinálja a sima és a kódolt szöveget, és végül egy QR vonalkódot generáljon karakterláncból, amely mind angol, mind orosz karaktereket jelenít meg.

A kevert nyelvi adatokkal rendelkező QR kódok generálása gyakori igény a nemzetközi szállítási címkék, a többnyelvű marketing anyagok vagy bármely olyan alkalmazás számára, amelynek egyetlen szimbólumban kell Unicode szöveget beágyaznia. A tutorial végére egy teljesen működő szkriptet kap, amely ECI támogatással hoz létre QR kódot, és megérti, miért fontos minden egyes lépés.

## Előfeltételek

- Python 3.8 vagy újabb telepítve.
- Aktív **Aspose.BarCode for Python via .NET** licenc (az ingyenes értékelés tanuláshoz is működik).
- `pip install aspose.barcode` végrehajtva a virtuális környezetben.
- Alapvető ismeretek a QR kód szabványokkal (opcionális, de hasznos).

> **Pro tipp:** Tartsa naprakészen az Aspose verzióját; a legújabb kiadás (2026 decemberétől) tartalmaz hibajavításokat az ECI kezeléshez.

## 1. lépés: A szükséges Aspose névterek importálása

Az első dolog, amit **aspose generate qr** esetén csinál, az a vonalkódgeneráló osztályok importálása. Csak a szükséges elemek importálása könnyűvé teszi a szkriptet.

```python
import aspose.barcode as barcode
from aspose.barcode.generation import ExtCodetextBuilder
```

- `aspose.barcode` biztosítja a `BarcodeGenerator` osztályt, amely ténylegesen megjeleníti a szimbólumot.
- `ExtCodetextBuilder` lehetővé teszi **qr code with eci** szegmensek felépítését, ami elengedhetetlen a kevert nyelvi adatokhoz.

## 2. lépés: A kiterjesztett kódszöveg felépítése

Egy **qr barcode from string** tartalmazhat egyszerű szöveget, ECI‑kódolt szöveget vagy mindkettő kombinációját. Az `ExtCodetextBuilder` elrejti a QR specifikáció által megkövetelt alacsony szintű szintaxist.

```python
# Create a builder instance
builder = ExtCodetextBuilder()

# Add a plain (un‑encoded) segment – the basic English data
builder.add_plain_codetext("HELLO")

# Add an ECI segment for UTF‑8 (ECI value 26) and the Russian greeting
builder.add_eci_codetext(26, " – Привет")
```

### Miért használja a `add_eci_codetext`-ot?

A **how to add eci** lépés kulcsfontosságú, mert a QR kódok alapértelmezés szerint ISO‑8859‑1 kódolást használnak. Az ECI 26 megadásával azt mondja a dekódernek, hogy a következő bájtok UTF‑8-asak, ezáltal a „Привет” karakterek helyesen értelmezhetők. Ennek a lépésnek a kihagyása torz kimenetet eredményez a legtöbb szkennerben.

## 3. lépés: A kombinált kiterjesztett kódszöveg lekérése

Miután a builder mind a sima, mind az ECI szegmenseket tartalmazza, egyetlen karakterláncot nyerünk ki, amelyet a generátor felhasználhat.

```python
extended_text = builder.get_extended_codetext()
print("Extended codetext:", extended_text)
```

A kiírt érték nagyjából így néz ki:

```
Extended codetext: HELLO[ECI26] – Привет
```

A szögletes zárójelek közötti rész az ECI szegmens belső reprezentációja; ezt már soha nem kell manuálisan módosítania.

## 4. lépés: QR vonalkód generálása Aspose használatával

Most, hogy megvan a **qr barcode from string**, adja át a `BarcodeGenerator`-nek. Megadhatja a kódolás típusát (`QR`) és opcionálisan beállíthatja a kép méretét vagy a hibajavítási szintet.

```python
# Initialize the generator with QR type and the extended text
generator = barcode.BarcodeGenerator(barcode.EncodeTypes.QR, extended_text)

# Optional: increase error correction to level H for better resilience
generator.parameters.get_barcode().get_qr().error_correction = barcode.QRErrorCorrectionLevel.H

# Save the QR image to disk
output_path = "output/qr_extended.png"
generator.save(output_path)
print(f"QR code saved to {output_path}")
```

### Mit csinál a kód

- `EncodeTypes.QR` azt mondja az Aspose-nak, hogy a QR szimbólumot használja.
- `error_correction = H` a redundanciát maximalizálja, ami hasznos, ha a QR többnyelvű adatot tartalmaz.
- A `save` metódus PNG fájlt ír ki, amelyet bármely képnézőben megnyithat.

## 5. lépés: Az eredmény ellenőrzése

Nyissa meg a `qr_extended.png` fájlt egy okostelefonos szkennerrel vagy egy online QR dekóderrel, amely támogatja az ECI-t (pl. a ZXing online demója). A következőt kell látnia:

```
HELLO – Привет
```

Mind az angol **HELLO**, mind az orosz **Привет** helyesen jelenik meg, ami megerősíti, hogy a **qr code with eci** sikeresen létrejött.

## Gyakori buktatók és elkerülésük módjai

| Probléma | Ok | Megoldás |
|----------|----|----------|
| Torz orosz szöveg | Hiányzó vagy helytelen ECI érték | Használja a `add_eci_codetext(26, ...)`-t UTF‑8-hoz |
| A szkenner nem olvassa a kódot | Alacsony hibajavítási szint | Állítsa be az `error_correction`-t `Q` vagy `H` értékre |
| A fájl nem mentődik | A könyvtár nem létezik | Hozza létre a célmappát (`os.makedirs("output", exist_ok=True)`) a mentés előtt |
| Aspose import hiba | Hibás csomagverzió | Frissítse a `pip install --upgrade aspose.barcode` paranccsal |

## Példa bővítése

További nyelvi szegmenseket adhat hozzá a `add_eci_codetext` többszöri meghívásával:

```python
builder.add_eci_codetext(26, " – こんにちは")   # Japanese Hiragana
builder.add_eci_codetext(26, " – 你好")        # Chinese Simplified
```

Minden hívás egy újabb ECI szegmenst fűz hozzá, lehetővé téve egy valóban **mixed language qr** létrehozását, amely angolt, oroszt, japánt és kínait tartalmaz egyetlen szimbólumban.

## Teljes szkript gyors másoláshoz

```python
import os
import aspose.barcode as barcode
from aspose.barcode.generation import ExtCodetextBuilder

# Ensure output directory exists
os.makedirs("output", exist_ok=True)

# 1️⃣ Build extended codetext
builder = ExtCodetextBuilder()
builder.add_plain_codetext("HELLO")
builder.add_eci_codetext(26, " – Привет")   # Russian text using UTF‑8 ECI

# 2️⃣ Retrieve combined text
extended_text = builder.get_extended_codetext()
print("Extended codetext:", extended_text)

# 3️⃣ Generate QR with Aspose
generator = barcode.BarcodeGenerator(barcode.EncodeTypes.QR, extended_text)
generator.parameters.get_barcode().get_qr().error_correction = barcode.QRErrorCorrectionLevel.H

# 4️⃣ Save image
output_file = "output/qr_extended.png"
generator.save(output_file)
print(f"QR code saved to {output_file}")
```

Futtassa a szkriptet a `python generate_qr.py` paranccsal. A kimeneti kép a `output` mappában lesz elhelyezve.

## Következtetés

Most már tudja, hogyan kell **aspose generate qr** kódokat létrehozni, amelyek egyszerű és ECI‑kódolt szegmenseket kombinálnak, lehetővé téve egy **qr barcode from string** generálását kevert nyelvi tartalommal. Az `ExtCodetextBuilder` és a `add_eci_codetext` metódus használatával megbízhatóan létrehozhat egy **qr code with eci**-t bármely szükséges Unicode szöveghez.

Ezután fedezze fel az Aspose egyéb funkcióit, például az egyedi színeket, logó beágyazást vagy a QR kódok CSV adatokból történő kötegelt generálását. Ezek a témák természetesen kibővítik az itt bemutatott koncepciókat, és lehetővé teszik robusztus, többnyelvű vonalkód‑megoldások építését termelési környezetben.

---

## Mit érdemes még megtanulni?

Az alábbi tutorialok szorosan kapcsolódó témákat fednek le, amelyek a bemutatott technikákra épülnek. Minden forrás teljes, működő kódpéldákat tartalmaz lépésről‑lépésre magyarázatokkal, hogy segítsenek elsajátítani további API funkciókat és alternatív megvalósítási megközelítéseket saját projektjeiben.

- [Hogyan generáljunk QR kód képet Pythonban az Aspose.Barcode segítségével – Teljes útmutató](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)
- [extcodetextbuilder aspose használata: QR kódok generálása kevert ECI szöveggel](/barcode/english/python/general/use-extcodetextbuilder-aspose-generate-qr-codes-with-mixed-e/)
- [Hogyan generáljunk vonalkódot ECI-vel az Aspose.Barcode Python segítségével](/barcode/english/python/general/how-to-generate-barcode-with-eci-using-aspose-barcode-python/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}