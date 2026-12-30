---
category: general
date: 2026-12-30
description: Maak snel een barcode‑afbeelding in Python — genereer een Databar Expanded
  Stacked‑barcode met aangepaste kolommen, voeg tekst toe en leer hoe je de barcode
  als PNG opslaat.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create barcode image
- generate barcode with text
- how to configure columns
- barcode generator python
- how to save barcode
language: nl
lastmod: 2026-12-30
og_description: Maak een barcode‑afbeelding in Python met deze tutorial. Leer hoe
  je een barcode met tekst genereert, kolommen configureert en de barcode opslaat
  als PNG.
og_image_alt: Python‑generated Databar Expanded Stacked barcode with 4 columns saved
  as PNG
og_title: Barcode‑afbeelding maken in Python – stap‑voor‑stap gids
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
title: Hoe een barcode‑afbeelding te maken in Python en kolommen te configureren
url: /nl/python-java/general/how-to-create-barcode-image-in-python-and-configure-columns/
---

# Hoe een barcode‑afbeelding maken in Python en kolommen configureren

Als je **barcode‑afbeeldingsbestanden** wilt maken vanuit Python‑code, laat deze gids je precies zien hoe. We genereren een Databar Expanded Stacked barcode die aangepaste tekst bevat, configureren het aantal kolommen en slaan het resultaat vervolgens op als een PNG‑bestand.  

Veel ontwikkelaars vragen zich af hoe ze **barcode met tekst** kunnen **genereren** terwijl ze ook lay‑outdetails zoals het aantal kolommen kunnen regelen. Deze tutorial beantwoordt die vraag en biedt een kant‑klaar voorbeeld.

Je doorloopt elke stap, van het installeren van de benodigde bibliotheek tot het aanpassen van de barcode‑parameters en uiteindelijk het schrijven van de afbeelding naar schijf. Geen externe documentatie nodig—kopieer gewoon de code, voer hem uit, en je hebt een barcode‑afbeelding die je kunt insluiten in rapporten, etiketten of webpagina’s.

## Vereisten

Voordat je begint, zorg dat je het volgende hebt:

* Python 3.8+ geïnstalleerd.
* Toegang tot het `python-barcode`‑pakket of een barcode‑SDK die een `BarcodeGenerator`‑klasse exposeert (het voorbeeld gebruikt een hypothetische `aspose.barcode`‑achtige API, maar de concepten gelden voor de meeste bibliotheken).
* Schrijfrechten in de map waar je de afbeelding wilt opslaan.

Als je de bibliotheek nog niet hebt geïnstalleerd, voer dan uit:

```bash
pip install aspose-barcode
```

> **Pro tip:** Gebruik een virtuele omgeving (`python -m venv venv`) om afhankelijkheden geïsoleerd te houden.

## Stap 1: Importeer de barcode‑klassen en maak de generator aan

Het eerste wat je moet doen om **barcode‑afbeeldingsbestanden** te **maken**, is een generatorobject instantiëren met de gewenste symbologie en de tekst die je wilt coderen.

```python
# Step 1: Import required classes
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

# Initialize the generator for Databar Expanded Stacked with custom text
generator = BarcodeGenerator(
    EncodeTypes.DatabarExpandedStacked,      # symbology
    "Databar Expanded Stacked long"         # text to encode
)
```

*Waarom deze stap belangrijk is*: De `BarcodeGenerator` koppelt het barcode‑type (`EncodeTypes.DatabarExpandedStacked`) aan de mens‑leesbare tekst. Als je het tekstargument weglaten, zal de gegenereerde afbeelding leeg zijn of standaardgegevens bevatten, waardoor het **genereren van barcode met tekst** zinloos wordt.

## Stap 2: Hoe kolommen voor de barcode te configureren

Standaard gebruikt het Databar Expanded Stacked‑formaat één kolom. Om de visuele dichtheid aan te passen, kun je de eigenschap `columns` instellen op de `data_bar`‑parametergroep.

```python
# Step 2: Configure the barcode to use 4 columns
generator.parameters.barcode.data_bar.columns = 4
```

### Het kolom‑instelling begrijpen

* **Wat het doet:** Het verhogen van het aantal kolommen verspreidt de gecodeerde data over meer verticale segmenten, waardoor de barcode breder wordt maar makkelijker leesbaar voor scanners bij grotere afdrukformaten.
* **Wanneer te gebruiken:** Als je label voldoende horizontale ruimte heeft of je hogere scanbetrouwbaarheid nodig hebt, wordt het configureren van kolommen aanbevolen.
* **Randgeval:** Het instellen van `columns` op een waarde buiten het toegestane bereik (meestal 1‑4) veroorzaakt een uitzondering. Valideer de waarde altijd als deze afkomstig is van gebruikersinvoer.

## Stap 3: Hoe barcode op te slaan als afbeeldingsbestand

Nu de generator volledig is geconfigureerd, kun je **barcode**‑output opslaan naar een PNG‑bestand (of een ander ondersteund formaat). De `save`‑methode neemt het doelpad en de afbeelding‑formaat‑enumeratie.

```python
# Step 3: Save the generated barcode as a PNG image
output_path = "YOUR_DIRECTORY/DatabarExpandedCols4.png"
generator.save(output_path, BarCodeImageFormat.PNG)
print(f"Barcode image saved to {output_path}")
```

*Waarom dit belangrijk is*: De `save`‑operatie schrijft de rasterrepresentatie naar schijf, zodat je het bestand kunt insluiten in PDF‑s, HTML‑pagina’s of direct kunt afdrukken. Het gebruik van `BarCodeImageFormat.PNG` zorgt voor verliesvrije compressie en brede compatibiliteit.

### Verwachte output

Het uitvoeren van de drie bovenstaande stappen produceert een bestand genaamd `DatabarExpandedCols4.png`. Het openen van het bestand toont een **barcode‑afbeelding** die lijkt op de illustratie hieronder:

![Databar Expanded Stacked barcode with 4 columns](databar_expanded_cols4.png){alt="Door Python gegenereerde Databar Expanded Stacked barcode met 4 kolommen, opgeslagen als PNG"}

De afbeelding bevat de gecodeerde tekst “Databar Expanded Stacked long” onder de staven, wat bevestigt dat we succesvol **barcode met tekst hebben gegenereerd**.

## Volledig, uitvoerbaar voorbeeld

Alles bij elkaar genomen, hier een zelfstandige script dat je kunt kopiëren‑plakken in `create_barcode.py` en uitvoeren:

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

Het uitvoeren van dit script produceert hetzelfde PNG‑bestand als eerder beschreven. Voel je vrij om de waarde van `columns`, de `EncodeTypes`‑enum of de tekst‑string aan te passen aan jouw eigen use‑case.

## Veelgestelde vragen en probleemoplossing

| Vraag | Antwoord |
|----------|--------|
| **Kan ik andere barcode‑typen genereren?** | Ja. Vervang `EncodeTypes.DatabarExpandedStacked` door een andere ondersteunde enum‑waarde, zoals `EncodeTypes.Code128` of `EncodeTypes.QR`. |
| **Wat als de map niet bestaat?** | De `save`‑methode gooit een `FileNotFoundError`. Maak de map eerst aan (`os.makedirs(output_dir, exist_ok=True)`). |
| **Hoe wijzig ik het afbeeldingsformaat?** | Geef een andere `BarCodeImageFormat`‑waarde door, bijv. `BarCodeImageFormat.JPEG` of `BarCodeImageFormat.BMP`. |
| **Is er een manier om de afbeeldingsresolutie in te stellen?** | Ja. Pas `generator.parameters.image.resolution` aan vóór het aanroepen van `save`. |
| **Wat als ik de barcode in een PDF moet insluiten?** | Genereer eerst de PNG, gebruik daarna een PDF‑bibliotheek (zoals `reportlab`) om de afbeelding in te voegen. |

## Tips voor productiegebruik

* **Valideer invoer** – reinig altijd de tekst die je aan de generator doorgeeft om injectie‑aanvallen te voorkomen wanneer de bron door een gebruiker wordt bepaald.
* **Cache gegenereerde afbeeldingen** – als dezelfde barcode herhaaldelijk wordt opgevraagd, sla de PNG dan op en serveer deze vanaf schijf of een CDN.
* **Batchverwerking** – plaats de creatielogica in een lus om meerdere barcodes in één run te genereren, en hergebruik een enkele `BarcodeGenerator`‑instantie voor betere prestaties.

## Conclusie

Je weet nu hoe je **barcode‑afbeeldingsbestanden** in Python kunt **maken**, **barcode met tekst** kunt **genereren**, **kolommen** kunt **configureren** en **barcode** kunt **opslaan** als PNG. Door het drie‑stappen‑proces te volgen—de generator initialiseren, het kolomaantal aanpassen en de afbeelding schrijven—kun je barcodes integreren in elke Python‑gedreven workflow, van voorraadsystemen tot geautomatiseerde rapportgeneratie.

Klaar om verder te verkennen? Probeer QR‑codes te genereren, kleuren aan te passen, of de output direct in een PDF te integreren met `reportlab`. Elk van deze uitbreidingen bouwt voort op dezelfde basisprincipes die hier behandeld zijn, waardoor de leercurve soepel blijft.

Veel programmeerplezier!
## Wat moet je hierna leren?


De volgende tutorials behandelen nauw verwante onderwerpen die voortbouwen op de technieken die in deze gids worden getoond. Elke bron bevat volledige werkende code‑voorbeelden met stap‑voor‑stap‑uitleg om je te helpen extra API‑functies onder de knie te krijgen en alternatieve implementatie‑benaderingen in je eigen projecten te verkennen.

- [How to create barcode image in Python with Aspose.BarCode](/barcode/english/python-java/general/how-to-create-barcode-image-in-python-with-aspose-barcode/)
- [How to create QR barcode and export it as a PNG image](/barcode/english/python-java/general/how-to-create-qr-barcode-and-export-it-as-a-png-image/)
- [How to create postal barcode image with Python](/barcode/english/python-java/general/how-to-create-postal-barcode-image-with-python/)