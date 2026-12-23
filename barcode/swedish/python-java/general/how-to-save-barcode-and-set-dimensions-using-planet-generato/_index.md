---
category: general
date: 2026-12-22
description: Lär dig hur du sparar streckkoden och hur du ställer in dimensionerna
  när du skapar en Planet‑streckkod med en enkel Python‑generator.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to save barcode
- how to set dimensions
- create planet barcode
- barcode generator usage
language: sv
lastmod: 2026-12-22
og_description: 'Hur du sparar streckkod snabbt: den här guiden visar hur du ställer
  in dimensioner och genererar en Planet‑streckkod med Python.'
og_image_alt: Screenshot showing a saved Planet barcode PNG created by the tutorial
og_title: Hur man sparar streckkod och ställer in dimensioner med Planet-generatorn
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
title: Hur man sparar streckkod och ställer in dimensioner med Planet‑generatorn
url: /sv/python-java/general/how-to-save-barcode-and-set-dimensions-using-planet-generato/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Så sparar du streckkod och ställer in dimensioner med Planet‑generatorn

**Hur man sparar streckkod** är en vanlig uppgift när du genererar streckkoder programmässigt. I den här handledningen lär du dig **hur man ställer in dimensioner** och **skapar Planet‑streckkod**‑bilder med Aspose.BarCode Python‑API, och sedan lagrar dem som PNG‑filer på disk.

Du går igenom varje steg – från installation av SDK till anpassning av X‑dimensionen och slutligen persistering av bilden. När du är klar har du ett komplett, körbart skript som kan placeras i vilket Python‑projekt som helst. Ingen extern dokumentation behövs; guiden är självständig och fungerar med Aspose.BarCode 22.9 (den senaste versionen vid skrivtillfället).

## Förutsättningar

Innan du börjar, se till att du har:

* Python 3.8 eller nyare installerat.  
* En giltig Aspose.BarCode för Python‑licens (eller så kan du använda 30‑dagars utvärderingsnyckeln).  
* Grundläggande kunskap om Python‑importer och objekt‑orienterad kod.

Om du behöver installera SDK:n, kör:

```bash
pip install aspose-barcode
```

> **Pro tip:** Använd en virtuell miljö (`python -m venv .venv`) för att hålla beroenden isolerade.

## Steg 1: Importera biblioteket och skapa en Planet‑streckkodsgenerator

Det första du gör när du vill **skapa Planet‑streckkod**‑bilder är att skapa ett `BarcodeGenerator`‑objekt. Konstruktorn tar två argument: streckkodstypen (`EncodeTypes.Planet`) och den data du vill koda.

```python
# Step 1: Create a Planet barcode generator with the data to encode
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

# The string "123456" is the payload that will be encoded in the Planet symbol
generator = BarcodeGenerator(EncodeTypes.Planet, "123456")
```

*Varför detta är viktigt:* `BarcodeGenerator` är kärnobjektet som innehåller alla streckkodinställningar. Genom att ange `EncodeTypes.Planet` talar du om för biblioteket att använda Planet‑symboliken, vilket är idealiskt för postapplikationer.

## Steg 2: Hur man ställer in dimensioner – justering av X‑dimensionen (modulbredd)

Planet‑streckkoder beräknar automatiskt höjden baserat på X‑dimensionen. Genom att sätta X‑dimensionen till ett specifikt pixelvärde kan du kontrollera den totala storleken utan att manuellt räkna ut höjden.

```python
# Step 2: Set the X‑dimension (module width) to 4 pixels for automatic height scaling
generator.parameters.barcode.x_dimension.pixels = 4
```

*Förklaring:*  
* `generator.parameters.barcode.x_dimension` är en egenskapsgrupp som styr bredden på en enskild streckkodmodul.  
* Att tilldela `4` pixlar betyder att varje stapel (eller mellanslag) blir 4 px bred. Biblioteket skalar sedan streckkodens höjd proportionellt och bevarar rätt bildförhållande för Planet‑symboler.

> **Vanlig fråga:** *Vad händer om jag behöver en större streckkod?*  
> Öka pixelvärdet (t.ex. `8` eller `12`). Höjden justeras automatiskt, så du behöver ingen separat höjdloggik.

## Steg 3: Hur man sparar streckkod – persistera bilden som PNG

Nu när generatorn är konfigurerad kan du **spara streckkoden** till en fil. `save`‑metoden accepterar en filsökväg och ett bildformat‑enum.

```python
# Step 3: Save the barcode as a PNG image
output_path = "YOUR_DIRECTORY/PostalPlanetAutoHeight.png"
generator.save(output_path, BarCodeImageFormat.Png)
print(f"Barcode saved to {output_path}")
```

*Varför du vill göra detta:* PNG erbjuder förlustfri komprimering, vilket gör streckkoden skarp för utskrift eller webbvisning. Om du behöver ett annat format (JPEG, BMP, TIFF) ersätter du `BarCodeImageFormat.Png` med motsvarande enum‑värde.

### Förväntad utdata

När skriptet körs skapas en fil med namnet `PostalPlanetAutoHeight.png` i `YOUR_DIRECTORY`. När du öppnar bilden ser du en ren Planet‑streckkod som kodar `123456`, med varje modul 4 px bred och höjden beräknad automatiskt.

## Fullt, körbart exempel

Nedan är hela programmet som du kan kopiera‑klistra in i en fil med namnet `generate_planet_barcode.py` och köra:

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

Att köra `python generate_planet_barcode.py` skriver ut:

```
✅ Barcode saved successfully: output/PostalPlanetAutoHeight.png
```

Bilden kan nu användas i postetiketter, logistikprogramvara eller något system som accepterar Planet‑streckkoder.

## Avancerad användning (valfritt)

### Ändra bildformatet

Om ditt arbetsflöde kräver JPEG för webbleverans, ändra `save`‑anropet:

```python
generator.save(output_file.replace(".png", ".jpg"), BarCodeImageFormat.Jpeg)
```

### Lägg till en ram eller bakgrundsfärg

Generatorns `parameters`‑objekt erbjuder många visuella justeringar:

```python
# Add a light gray background
generator.parameters.barcode.back_color = (220, 220, 220)  # RGB tuple

# Add a thin black border
generator.parameters.barcode.border_width = 1
generator.parameters.barcode.border_color = (0, 0, 0)
```

Dessa inställningar är användbara när streckkoden måste visas på färgade formulär.

### Hantera fel på ett elegant sätt

När du skriver produktionskod, omslut sparoperationen med ett `try‑except`‑block för att fånga I/O‑fel:

```python
try:
    generator.save(output_path, BarCodeImageFormat.Png)
except Exception as e:
    print(f"❌ Failed to save barcode: {e}")
```

## Vanliga frågor

| Fråga | Svar |
|----------|--------|
| **Måste jag ange höjden manuellt?** | Nej. För Planet‑streckkoder härleds höjden från X‑dimensionen, så att sätta `x_dimension.pixels` räcker. |
| **Kan jag koda längre strängar?** | Planet‑symboliken stödjer upp till 12 numeriska tecken. Att överskrida detta ger ett `ArgumentException`. |
| **Är den genererade PNG‑filen lämplig för skrivare?** | Ja. PNG är förlustfri, och upplösningen bestäms av X‑dimensionen. Öka pixelvärdet för högre DPI‑utdata. |
| **Vilka andra streckkodstyper kan jag generera?** | Samma `BarcodeGenerator`‑klass stödjer QR, Code128, DataMatrix och många fler – byt bara `EncodeTypes.Planet` till ett annat enum‑värde. |

## Slutsats

Du vet nu **hur man sparar streckkod**‑bilder, **hur man ställer in dimensioner**, och hur man **skapar Planet‑streckkod**‑symboler med Aspose.BarCode Python‑biblioteket. Det kompletta skriptet demonstrerar **användning av barcode‑generatorn** från början till slut, och du kan utöka det till andra format, färger eller felhanteringsscenarier efter behov.

### Nästa steg

* Utforska andra `EncodeTypes` för att generera QR‑koder eller Code128‑streckkoder.  
* Experimentera med `generator.parameters` för att anpassa färger, marginaler och textbeskrivningar.  
* Integrera generatorn i en Flask‑ eller Django‑webbtjänst för on‑demand‑streckkodsgenerering.

Lycka till med kodningen, och njut av de skarpa, utskrivbara streckkoderna du nu kan skapa med bara några rader Python!

## Vad bör du lära dig härnäst?

De följande handledningarna täcker närbesläktade ämnen som bygger vidare på teknikerna som demonstrerats i denna guide. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationssätt i dina egna projekt.

- [How to save PNG from a barcode generator example in Python](/barcode/english/python-java/general/how-to-save-png-from-a-barcode-generator-example-in-python/)
- [How to create planet barcode PNG with Python](/barcode/english/python-java/general/how-to-create-planet-barcode-png-with-python/)
- [How to create barcode with text using the Planet format in Python](/barcode/english/python-java/general/how-to-create-barcode-with-text-using-the-planet-format-in-p/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}