---
category: general
date: 2026-12-22
description: Lär dig hur du genererar streckkod i Python med Planet‑symbologi. Denna
  steg‑för‑steg‑guide visar också hur du skapar en Planet‑streckkod med tomma streck.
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
language: sv
lastmod: 2026-12-22
og_description: Hur man genererar streckkod i Python med Planet‑symbologi. Följ den
  här guiden för att skapa en planetstreckkod med anpassade dimensioner och tomma
  staplar.
og_image_alt: Python code generating a Planet barcode saved as PNG
og_title: Hur man genererar streckkod med en Planet-streckkod i Python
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
title: Hur man genererar en streckkod med en Planet‑streckkod i Python
url: /sv/python-java/general/how-to-generate-barcode-with-a-planet-barcode-in-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hur man genererar streckkod med en Planet‑streckkod i Python

Om du behöver veta **how to generate barcode** i Python, guidar den här guiden dig genom hela processen. Vi visar också hur du **create planet barcode** med anpassningsbara dimensioner och tomma staplar, och sedan sparar resultatet som en PNG‑bild.

Att generera streckkoder programatiskt tar bort det manuella steget att använda en grafisk editor och garanterar att varje skanning är konsekvent. I slutet av den här tutorialen kommer du att kunna:

* Installera det erforderliga biblioteket.
* Initiera en Planet‑streckkodsgenerator med dina egna data.
* Justera X‑dimensionen för finare detalj.
* Rendera streckkoden med tomma (oifyllda) staplar.
* Spara bilden till disk och verifiera resultatet.

Exemplet använder biblioteket **Aspose.BarCode for Python via .NET**, som stödjer mer än 150 streckkodssymbologier, inklusive det sällan använda Planet‑formatet.

## Förutsättningar

| Requirement | Reason |
|-------------|--------|
| Python 3.9 eller nyare | Biblioteket riktar sig mot .NET 6+, som exponeras för Python via `pythonnet`. |
| `pip` (Python paket‑hanterare) | För att installera Aspose.BarCode‑paketet. |
| En skrivbar katalog för utdata‑bilden | Skriptet sparar en PNG‑fil till den här platsen. |

### Installera Aspose.BarCode‑paketet

```bash
pip install aspose-barcode
```

Om du får ett `ImportError` om saknad .NET‑runtime, installera den senaste .NET 6‑SDK:n från Microsofts webbplats och säkerställ att `dotnet` finns i din PATH.

## Så genererar du streckkod – komplett Python‑exempel

Följande skript är ett självständigt, körbart exempel som **creates a Planet barcode**, konfigurerar tomma staplar och skriver bilden som `PlanetEmptyBars.png`.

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

**Varför varje steg är viktigt**

1. **Creating the generator** – `BarcodeGenerator`‑klassen är startpunkten för alla streckkodstyper. Genom att skicka `EncodeTypes.PLANET` talar du om för biblioteket att använda Planet‑symbologin, vilket är idealiskt för posttjänster i vissa länder.
2. **Setting the X‑dimension** – `x_dimension.pixels`‑egenskapen styr bredden på en enskild modul. Ett värde på `4` ger en högupplöst streckkod som förblir läsbar samtidigt som den ger mer visuell detalj.
3. **Empty bar rendering** – Genom att sätta `filled_bars` till `False` instruerar du renderaren att bara rita konturerna av staplarna. Detta är användbart när du behöver ett “håligt” utseende för varumärkes- eller designbegränsningar.
4. **Saving as PNG** – `BarCodeImageFormat.PNG` skapar en förlustfri bild, vilket bevarar de skarpa kanterna som krävs för pålitlig skanning.

### Förväntat resultat

När skriptet körs skapas en fil som liknar den som visas nedan (bilden är en platshållare för illustration).

![Planet‑streckkod med tomma staplar genererad av Python](/images/planet-empty-bars.png){: .align-center alt="Python‑kod som genererar en Planet‑streckkod sparad som PNG"}

Öppna `output/PlanetEmptyBars.png` i någon bildvisare; du bör se ett rektangulärt mönster av ofyllda staplar som representerar den numeriska strängen `123456`. Att skanna bilden med en streckkodsläsare som stödjer Planet kommer att returnera den ursprungliga datan.

## Steg för att skapa planet‑streckkod med anpassade alternativ

Om du behöver finjustera streckkoden ytterligare erbjuder Aspose.BarCode‑API:n många extra parametrar. Nedan följer vanliga variationer du kan stöta på när du **creating planet barcode** bilder.

### Justera bildstorlek och bakgrundsfärg

```python
barcode_generator.parameters.image.width = 300   # width in pixels
barcode_generator.parameters.image.height = 150  # height in pixels
barcode_generator.parameters.image.background_color = System.Drawing.Color.LightGray
```

### Ändra förgrundsfärg

```python
barcode_generator.parameters.barcode.bar_color = System.Drawing.Color.DarkBlue
```

### Exportera till andra format

```python
barcode_generator.save("PlanetBarcode.jpg", BarCodeImageFormat.JPEG)
barcode_generator.save("PlanetBarcode.tif", BarCodeImageFormat.TIFF)
```

### Hantera icke‑numerisk data

Planet‑streckkoder accepterar endast upp till sex numeriska tecken. Att försöka koda `"ABC123"` kastar ett `ArgumentException`. Validera ditt indata innan du anropar `generate_planet_barcode`.

```python
if not data.isdigit() or len(data) > 6:
    raise ValueError("Planet barcode requires 1‑6 numeric characters.")
```

## Vanliga fallgropar och pro‑tips

| Pitfall | How to avoid it |
|---------|-----------------|
| **Missing .NET runtime** | Installera den senaste .NET 6‑SDK:n och verifiera att `dotnet --info` körs utan fel. |
| **Incorrect data length** | Planet‑streckkoder accepterar högst sex siffror; trunkera eller fyll på strängen vid behov. |
| **File permission errors** | Säkerställ att katalogen du skriver till finns och att du har skrivbehörighet. Använd `os.makedirs(..., exist_ok=True)` som visas. |
| **Unexpected image size** | Standardbildstorleken kan vara för liten för utskrift; ange explicit `image.width` och `image.height`. |
| **Confusing `filled_bars` flag** | `True` renderar solida staplar; `False` renderar konturer. Dubbelkolla flaggan för den visuella stil du behöver. |

**Pro tip:** När du genererar många streckkoder i ett batch‑läge, återanvänd en enda `BarcodeGenerator`‑instans och uppdatera bara `code_text`‑egenskapen. Detta minskar overhead för objekt‑skapande och snabbar upp bearbetningen.

## Verifiera att streckkoden fungerar

Efter att ha sparat PNG‑filen kan du använda någon gratis streckkodsläsarapp (t.ex. ZXing Companion) för att bekräfta datan:

1. Öppna skanner‑appen på din mobila enhet.
2. Rikta kameran mot `PlanetEmptyBars.png` som visas på din monitor.
3. Appen bör visa `123456` (eller vilken data du än kodade).

Om skannern rapporterar ett fel, kontrollera att:

* Bilden är inte komprimerad (använd PNG för förlustfri kvalitet).
* X‑dimensionen är inte satt för lågt (värden < 2 pixlar kan bli oläsbara).
* Streckkodsdatan följer Planets regel om enbart numeriska tecken.

## Slutsats

I den här tutorialen lärde du dig **how to generate barcode** i Python och, specifikt, hur man **create planet barcode** med tomma staplar, anpassad modulstorlek och PNG‑utdata. Det kompletta, körbara exemplet demonstrerar varje nödvändigt steg – från installation av Aspose.BarCode‑paketet till verifiering av den slutgiltiga bilden.

Du kan nu bygga vidare på detta grundläggande exempel för att:

* Generera andra symbologier (QR, Code128, DataMatrix) genom att byta ut `EncodeTypes.PLANET`.
* Integrera streckkodsgenerering i en webbtjänst eller batch‑bearbetningspipeline.
* Anpassa färger, storlekar och bildformat för att matcha dina varumärkesriktlinjer.

Lycka till med kodningen, och må dina skanningar alltid vara prick‑exakta!

## Vad bör du lära dig härnäst?

Följande handledningar täcker närliggande ämnen som bygger på teknikerna som demonstreras i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationsmetoder i dina egna projekt.

- [Hur man skapar Planet‑streckkod PNG med Python](/barcode/english/python-java/general/how-to-create-planet-barcode-png-with-python/)
- [Hur man skapar streckkod med text med Planet‑formatet i Python](/barcode/english/python-java/general/how-to-create-barcode-with-text-using-the-planet-format-in-p/)
- [Hur man skapar Planet‑streckkod med fyllda och tomma staplar](/barcode/english/python-java/general/how-to-create-planet-barcode-with-filled-and-empty-bars/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}