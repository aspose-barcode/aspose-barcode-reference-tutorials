---
category: general
date: 2026-12-22
description: Leer hoe je een barcode genereert in Python met de Planet‑symbologie.
  Deze stap‑voor‑stap gids laat ook zien hoe je een Planet‑barcode maakt met lege
  staven.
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
language: nl
lastmod: 2026-12-22
og_description: Hoe een barcode te genereren in Python met Planet‑symbologie. Volg
  deze gids om een Planet‑barcode te maken met aangepaste afmetingen en lege staven.
og_image_alt: Python code generating a Planet barcode saved as PNG
og_title: Hoe een barcode genereren met een Planet‑barcode in Python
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
title: Hoe een barcode genereren met een Planet‑barcode in Python
url: /nl/python-java/general/how-to-generate-barcode-with-a-planet-barcode-in-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hoe een barcode genereren met een Planet-barcode in Python

Als je wilt weten **hoe je een barcode kunt genereren** in Python, leidt deze gids je door het volledige proces. We laten je ook zien hoe je **een planet-barcode kunt maken** met aanpasbare afmetingen en lege balken, en vervolgens het resultaat opslaat als een PNG‑afbeelding.

Het programmatisch genereren van barcodes verwijdert de handmatige stap van het gebruik van een grafische editor en garandeert dat elke scan consistent is. Aan het einde van deze tutorial kun je:

* Installeer de vereiste bibliotheek.
* Initialise een Planet-barcodegenerator met je eigen gegevens.
* Pas de X‑dimensie aan voor fijnere details.
* Render de barcode met lege (ongevulde) balken.
* Sla de afbeelding op schijf op en verifieer de output.

Het voorbeeld maakt gebruik van de **Aspose.BarCode for Python via .NET**‑bibliotheek, die meer dan 150 barcode‑symbologieën ondersteunt, inclusief het zelden gebruikte Planet‑formaat.

## Vereisten

Zorg ervoor dat je het volgende hebt voordat je begint:

| Vereiste | Reden |
|----------|-------|
| Python 3.9 of nieuwer | De bibliotheek richt zich op .NET 6+, die via `pythonnet` aan Python wordt blootgesteld. |
| `pip` (Python pakketbeheerder) | Om het Aspose.BarCode‑pakket te installeren. |
| Een beschrijfbare map voor de uitvoerafbeelding | Het script slaat een PNG‑bestand op op deze locatie. |

### Installeer het Aspose.BarCode‑pakket

```bash
pip install aspose-barcode
```

Als je een `ImportError` tegenkomt over een ontbrekende .NET‑runtime, installeer dan de nieuwste .NET 6 SDK van de Microsoft‑site en zorg ervoor dat `dotnet` in je PATH staat.

## Hoe een barcode te genereren – compleet Python‑voorbeeld

Het volgende script is een zelfstandige, uitvoerbare voorbeeldcode die **een Planet‑barcode maakt**, lege balken configureert en de afbeelding opslaat als `PlanetEmptyBars.png`.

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

**Waarom elke stap belangrijk is**

1. **De generator maken** – De `BarcodeGenerator`‑klasse is het toegangspunt voor elk barcode‑type. Door `EncodeTypes.PLANET` door te geven, vertel je de bibliotheek de Planet‑symbologie te gebruiken, wat ideaal is voor postdiensten in sommige landen.
2. **De X‑dimensie instellen** – De eigenschap `x_dimension.pixels` bepaalt de breedte van één module. Een waarde van `4` levert een barcode met hogere resolutie op die scanbaar blijft en meer visuele details biedt.
3. **Lege balken renderen** – Door `filled_bars` op `False` te zetten, wordt de renderer geïnstrueerd alleen de omtrek van de balken te tekenen. Dit is handig wanneer je een “holle” uitstraling nodig hebt voor branding of ontwerpbeperkingen.
4. **Opslaan als PNG** – `BarCodeImageFormat.PNG` produceert een verliesvrije afbeelding, waardoor de scherpe randen behouden blijven die nodig zijn voor betrouwbaar scannen.

### Verwachte output

Het uitvoeren van het script maakt een bestand aan dat lijkt op het onderstaande (de afbeelding is een placeholder voor illustratiedoeleinden).

![Planet-barcode met lege balken gegenereerd door Python](/images/planet-empty-bars.png){: .align-center alt="Python‑code die een Planet‑barcode genereert en opslaat als PNG"}

Open `output/PlanetEmptyBars.png` in een willekeurige afbeeldingsviewer; je zou een rechthoekig patroon van ongevulde balken moeten zien dat de numerieke string `123456` weergeeft. Het scannen van de afbeelding met een barcode‑lezer die Planet ondersteunt, zal de oorspronkelijke data teruggeven.

## Stappen om een planet‑barcode te maken met aangepaste opties

Als je de barcode verder wilt aanpassen, biedt de Aspose.BarCode‑API veel extra parameters. Hieronder staan veelvoorkomende variaties die je kunt tegenkomen bij het **maken van planet‑barcode**‑afbeeldingen.

### Afbeeldingsgrootte en achtergrondkleur aanpassen

```python
barcode_generator.parameters.image.width = 300   # width in pixels
barcode_generator.parameters.image.height = 150  # height in pixels
barcode_generator.parameters.image.background_color = System.Drawing.Color.LightGray
```

### Voorgrondkleur wijzigen

```python
barcode_generator.parameters.barcode.bar_color = System.Drawing.Color.DarkBlue
```

### Exporteren naar andere formaten

```python
barcode_generator.save("PlanetBarcode.jpg", BarCodeImageFormat.JPEG)
barcode_generator.save("PlanetBarcode.tif", BarCodeImageFormat.TIFF)
```

### Niet‑numerieke gegevens verwerken

Planet‑barcodes accepteren alleen maximaal zes numerieke tekens. Het proberen te coderen van `"ABC123"` veroorzaakt een `ArgumentException`. Valideer je invoer voordat je `generate_planet_barcode` aanroept.

```python
if not data.isdigit() or len(data) > 6:
    raise ValueError("Planet barcode requires 1‑6 numeric characters.")
```

## Veelvoorkomende valkuilen en pro‑tips

| Valkuil | Hoe te vermijden |
|---------|------------------|
| **Ontbrekende .NET-runtime** | Installeer de nieuwste .NET 6 SDK en controleer dat `dotnet --info` zonder fout wordt uitgevoerd. |
| **Onjuiste datalengte** | Planet‑barcodes accepteren maximaal zes cijfers; knip de string bij of vul deze aan indien nodig. |
| **Bestandsmachtigingsfouten** | Zorg ervoor dat de map waarin je schrijft bestaat en dat je schrijfrechten hebt. Gebruik `os.makedirs(..., exist_ok=True)` zoals getoond. |
| **Onverwachte afbeeldingsgrootte** | De standaard afbeeldingsgrootte kan te klein zijn voor afdrukken; stel `image.width` en `image.height` expliciet in. |
| **Verwarrende `filled_bars`‑vlag** | `True` rendert solide balken; `False` rendert omtrekken. Controleer de vlag voor de gewenste visuele stijl. |

**Pro‑tip:** Wanneer je veel barcodes in één batch genereert, hergebruik dan één `BarcodeGenerator`‑instantie en werk alleen de `code_text`‑eigenschap bij. Dit vermindert de overhead van objectcreatie en versnelt de verwerking.

## Verifieer dat de barcode werkt

Na het opslaan van de PNG kun je elke gratis barcode‑scanner‑app gebruiken (bijv. ZXing Companion) om de gegevens te bevestigen:

1. Open de scanner‑app op je mobiele apparaat.
2. Richt de camera op `PlanetEmptyBars.png` die op je monitor wordt weergegeven.
3. De app zou `123456` (of welke gegevens je ook hebt gecodeerd) moeten tonen.

Als de scanner een fout meldt, controleer dan het volgende:

* De afbeelding is niet gecomprimeerd (gebruik PNG voor verliesvrije kwaliteit).
* De X‑dimensie is niet te laag ingesteld (waarden < 2 pixels kunnen onleesbaar worden).
* De barcode‑data voldoet aan de alleen‑numerieke regel van Planet.

## Conclusie

In deze tutorial heb je geleerd **hoe je een barcode kunt genereren** in Python en, specifiek, hoe je **een planet‑barcode kunt maken** met lege balken, aangepaste module‑grootte en PNG‑output. Het volledige, uitvoerbare voorbeeld toont elke benodigde stap — van het installeren van het Aspose.BarCode‑pakket tot het verifiëren van de uiteindelijke afbeelding.

Je kunt deze basis nu uitbreiden naar:

* Andere symbologieën genereren (QR, Code128, DataMatrix) door `EncodeTypes.PLANET` te vervangen.
* Barcode‑generatie integreren in een webservice of batch‑verwerkingspipeline.
* Kleuren, groottes en afbeeldingsformaten aanpassen om aan je merkrichtlijnen te voldoen.

Veel programmeerplezier, en moge je scans altijd perfect zijn!

## Wat moet je hierna leren?

De volgende tutorials behandelen nauw verwante onderwerpen die voortbouwen op de technieken die in deze gids worden getoond. Elke bron bevat volledige werkende code‑voorbeelden met stapsgewijze uitleg om je te helpen extra API‑functies onder de knie te krijgen en alternatieve implementatie‑benaderingen in je eigen projecten te verkennen.

- [Hoe een planet‑barcode PNG te maken met Python](/barcode/english/python-java/general/how-to-create-planet-barcode-png-with-python/)
- [Hoe een barcode met tekst te maken met het Planet‑formaat in Python](/barcode/english/python-java/general/how-to-create-barcode-with-text-using-the-planet-format-in-p/)
- [Hoe een planet‑barcode te maken met gevulde en lege balken](/barcode/english/python-java/general/how-to-create-planet-barcode-with-filled-and-empty-bars/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}