---
category: general
date: 2026-12-30
description: Barcode‑generator Python‑handledning visar hur man genererar en Planet‑streckkod,
  skapar tomma staplar och sparar streckkodsbilden som PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- barcode generator python
- how to generate planet barcode
- create planet barcode
- barcode image save
- how to create empty barcode
language: sv
lastmod: 2026-12-30
og_description: Barcode generator python låter dig skapa en Planet‑streckkod, konfigurera
  tomma staplar och spara streckkodens bild. Följ den här steg‑för‑steg‑handledningen
  för att bemästra streckkodsskapande i Python.
og_image_alt: barcode generator python example output showing empty Planet barcode
  PNG
og_title: Python-barkodgenerator – fullständig guide för att skapa en Planet-barkod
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
title: 'Streckkodsgenerator python: generera en Planet‑streckkod'
url: /sv/python-java/general/barcode-generator-python-generate-a-planet-barcode/
---

# Barcode generator python: generera en Planet-streckkod

Om du behöver **generera en Planet-streckkod** från Python‑kod, gör **barcode generator python** det enkelt. Denna handledning visar exakt **hur man genererar planet barcode** med tomma staplar och hur man **barcode image save** resultatet som en PNG‑fil.

Du kommer att lära dig hur du:

* Installera Aspose.BarCode‑biblioteket för Python.
* Skapa en **planet barcode** med hjälp av generatorn.
* Justera stapelbredden och växla till tomma (oifyllda) staplar.
* Spara streckkodsbilden med **barcode image save**‑metoden.
* Utöka exemplet för olika storlekar, format eller anpassade data.

Guiden förutsätter grundläggande kunskaper i Python och en fungerande utvecklingsmiljö (Python 3.8+ rekommenderas).

---

## Prerequisites

| Krav | Varför det är viktigt |
|------|------------------------|
| Python 3.8 eller nyare | Aspose.BarCode‑paketet för Python riktar sig mot Python 3.8+. |
| `pip` (Python package manager) | Behövs för att installera streckkodsbiblioteket. |
| Skrivbehörighet till en mapp där PNG‑filen kommer att lagras | Steget **barcode image save** skriver en fil till disk. |

Om du uppfyller dessa förutsättningar är du redo att börja.

---

## Step 1 – install the barcode library

Det mest pålitliga sättet att få **barcode generator python** är via PyPI. Kör följande kommando i din terminal:

```bash
pip install aspose-barcode
```

Paketet `aspose-barcode` innehåller `BarcodeGenerator`‑klassen som används genom hela handledningen. Efter installationen kan du importera de nödvändiga symbolerna:

```python
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat
```

> **Proffstips:** Använd en virtuell miljö (`python -m venv venv`) för att hålla beroenden isolerade från andra projekt.

---

## Step 2 – create planet barcode with barcode generator python

Nu när biblioteket är tillgängligt, skapa en instans av generatorn med **planet barcode**‑formatet och den data du vill koda:

```python
# Step 2: Initialise a Planet barcode with the data "123456"
barcode_generator = BarcodeGenerator(EncodeTypes.Planet, "123456")
```

*`EncodeTypes.Planet`* talar om för generatorn att använda Planet‑symbologi, som vanligtvis används för posttjänster. Det andra argumentet är den råa datasträngen; du kan ersätta `"123456"` med vilken numerisk sträng som helst som uppfyller Planets specifikationer.

---

## Step 3 – how to create empty barcode – configure empty (unfilled) bars

En typisk Planet‑streckkod skriver ut solida staplar, men många postsystem kräver **tomma staplar** (staplar som inte är fyllda). Följande rad växlar detta beteende:

```python
# Step 3: Configure the barcode to use empty (unfilled) bars
barcode_generator.parameters.barcode.filled_bars = False
```

Genom att sätta `filled_bars` till `False` instrueras renderaren att bara rita konturerna för varje stapel, så att insidan blir transparent. Detta är kärnan i **how to create empty barcode** i Planet‑formatet.

---

## Step 4 – set bar width (pixels) for better readability

Du kan kontrollera den visuella vikten på varje stapel med egenskapen `x_dimension`. Ett värde på `4` pixlar fungerar bra för de flesta skärmvisningar:

```python
# Step 4: Set the width of each bar (in pixels)
barcode_generator.parameters.barcode.x_dimension.pixels = 4
```

Om du behöver ett finare eller grövre utseende, justera heltalsvärdet därefter. Större tal ger tjockare staplar, vilket kan vara hjälpsamt vid utskrift på lågupplösta skrivare.

---

## Step 5 – barcode image save – export the barcode to PNG

Slutligen, skriv den genererade bilden till disk. Metoden **barcode image save** accepterar målvägen och det önskade bildformatet:

```python
# Step 5: Save the barcode image as a PNG file
output_path = "output/PostalPlanetEmptyBars.png"
barcode_generator.save(output_path, BarCodeImageFormat.PNG)
print(f"Barcode saved to {output_path}")
```

Se till att katalogen `output` finns innan du kör skriptet, annars kommer Python att kasta ett `FileNotFoundError`. Du kan skapa mappen programatiskt:

```python
import os
os.makedirs(os.path.dirname(output_path), exist_ok=True)
```

Den resulterande PNG‑filen innehåller en Planet‑streckkod med tomma staplar som ser ut så här (endast illustrativt):

![barcode generator python example output showing empty Planet barcode PNG](https://example.com/planet-empty.png "Empty Planet barcode generated by barcode generator python")

*Alt text: barcode generator python exempelutdata som visar en tom Planet‑streckkod PNG.*

---

## Full working example

När allt har satts ihop, här är ett komplett, körbart skript som demonstrerar **how to generate planet barcode**, **create planet barcode** med tomma staplar, och **barcode image save** resultatet:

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

Att köra `python full_example.py` skapar `output/PostalPlanetEmptyBars.png`. Öppna filen med en bildvisare för att verifiera att streckkoden renderas korrekt.

---

## Common questions & edge‑case handling

| Fråga | Svar |
|-------|------|
| **Kan jag generera en fylld Planet‑streckkod?** | Sätt `filled=True` (eller utelämna raden) för att använda solida staplar. |
| **Vilka format stöds för `barcode image save`?** | Aspose.BarCode stöder PNG, JPEG, BMP, GIF, TIFF och SVG. Ändra `BarCodeImageFormat.PNG` till ett annat enum‑värde. |
| **Vad händer om min data innehåller icke‑numeriska tecken?** | Planet‑streckkod accepterar endast numerisk data. Att ange bokstäver kommer att ge ett valideringsfel. |
| **Hur ändrar jag bildstorleken utan att påverka stapelbredden?** | Justera egenskaperna `generator.parameters.image.width` och `height`; staplarna skalas proportionellt. |
| **Finns det ett sätt att lägga till en mänskligt läsbar bildtext?** | Använd `generator.parameters.caption.visible = True` och sätt `generator.parameters.caption.text = "Your text"` innan du sparar. |

---

## Tips for production use

* **Cacha generatorn** om du behöver skapa många streckkoder med samma inställningar; återanvändning av instansen minskar overhead.
* **Validera indata** innan du anropar `generate_planet_barcode` för att undvika körningsfel.
* **Batch‑behandling**: Loopa över en lista med datasträngar och skriv varje PNG till en unikt namngiven fil.
* **Performance**: For large batches, consider

## What Should You Learn Next?

De följande handledningarna täcker närbesläktade ämnen som bygger vidare på teknikerna som demonstreras i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationsmetoder i dina egna projekt.

- [Fullständig barcode generator-handledning för att skapa en Planet‑streckkod i Python](/barcode/english/python-java/general/complete-barcode-generator-tutorial-for-creating-a-planet-ba/)
- [Hur man sparar PNG från ett barcode generator‑exempel i Python](/barcode/english/python-java/general/how-to-save-png-from-a-barcode-generator-example-in-python/)
- [Hur man skapar streckkod med text med Planet‑formatet i Python](/barcode/english/python-java/general/how-to-create-barcode-with-text-using-the-planet-format-in-p/)