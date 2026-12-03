---
category: general
date: 2026-12-03
description: Aspose genereert QR-code met ECI-ondersteuning in Python – leer hoe je
  ECI toevoegt en een QR-barcode maakt vanuit een string met gemengde taaltekst.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- aspose generate qr
- how to add eci
- qr barcode from string
- qr code with eci
- mixed language qr
language: nl
lastmod: 2026-12-03
og_description: Aspose genereert QR-code met ECI in Python. Deze gids laat zien hoe
  je ECI toevoegt, een QR-barcode maakt vanuit een string en gemengde taalgegevens
  verwerkt.
og_image_alt: QR code generated with Aspose showing mixed language text and ECI
og_title: Aspose genereert QR – meertalige QR met ECI in Python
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
title: 'Aspose genereer QR: maak een meertalige QR-code met ECI in Python'
url: /nl/python/general/aspose-generate-qr-create-a-mixed-language-qr-code-with-eci/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose generate QR: maak een mixed‑language QR‑code met ECI in Python

Als je **aspose generate qr**‑afbeeldingen nodig hebt die meer dan één taal bevatten, laat deze gids je zien hoe je dat in slechts een paar regels Python kunt doen. Je leert hoe je ECI‑ (Extended Channel Identifier) segmenten toevoegt, gewone en gecodeerde tekst combineert, en uiteindelijk een QR‑streepjescode genereert vanuit een string die zowel Engelse als Russische tekens weergeeft.

Het genereren van QR‑codes met gemengde taaldatasets is een veelvoorkomende eis voor internationale verzendetiketten, meertalige marketingmaterialen, of elke toepassing die Unicode‑tekst in één symbool moet embedden. Aan het einde van deze tutorial heb je een volledig functioneel script dat een QR‑code met ECI‑ondersteuning maakt, en begrijp je waarom elke stap belangrijk is.

## Prerequisites

Voordat je begint, zorg dat je het volgende hebt:

- Python 3.8 of nieuwer geïnstalleerd.
- Een actieve **Aspose.BarCode for Python via .NET**‑licentie (de gratis evaluatie werkt voor leerdoeleinden).
- `pip install aspose.barcode` uitgevoerd in je virtuele omgeving.
- Basiskennis van QR‑code‑standaarden (optioneel maar nuttig).

> **Pro tip:** Houd je Aspose‑versie up‑to‑date; de nieuwste release (vanaf december 2026) bevat bugfixes voor ECI‑verwerking.

## Step 1: Import the required Aspose namespaces

Het eerste wat je doet wanneer je **aspose generate qr** uitvoert, is de barcode‑generatieklassen importeren. Alleen importeren wat je nodig hebt houdt het script lichtgewicht.

```python
import aspose.barcode as barcode
from aspose.barcode.generation import ExtCodetextBuilder
```

- `aspose.barcode` levert de `BarcodeGenerator`‑klasse die het symbool daadwerkelijk rendert.
- `ExtCodetextBuilder` laat je **qr code with eci**‑segmenten bouwen, wat essentieel is voor gemengde taaldatasets.

## Step 2: Build the extended codetext

Een **qr barcode from string** kan gewone tekst, ECI‑gecodeerde tekst, of een combinatie van beide bevatten. De `ExtCodetextBuilder` abstraheert de low‑level syntaxis die de QR‑specificatie vereist.

```python
# Create a builder instance
builder = ExtCodetextBuilder()

# Add a plain (un‑encoded) segment – the basic English data
builder.add_plain_codetext("HELLO")

# Add an ECI segment for UTF‑8 (ECI value 26) and the Russian greeting
builder.add_eci_codetext(26, " – Привет")
```

### Why use `add_eci_codetext`?

De **how to add eci**‑stap is cruciaal omdat QR‑codes standaard ISO‑8859‑1 codering gebruiken. Door ECI 26 te specificeren vertel je de decoder dat de volgende bytes UTF‑8 zijn, waardoor tekens zoals “Привет” correct worden geïnterpreteerd. Deze stap overslaan resulteert in onleesbare output op de meeste scanners.

## Step 3: Retrieve the combined extended codetext

Zodra de builder zowel de gewone als de ECI‑segmenten heeft, haal je een enkele string op die de generator kan gebruiken.

```python
extended_text = builder.get_extended_codetext()
print("Extended codetext:", extended_text)
```

De afgedrukte waarde ziet er ongeveer zo uit:

```
Extended codetext: HELLO[ECI26] – Привет
```

Het gedeelte tussen haakjes is de interne representatie van het ECI‑segment; je hoeft dit nooit meer handmatig te manipuleren.

## Step 4: Generate the QR barcode using Aspose

Nu je de **qr barcode from string** hebt, geef je deze door aan `BarcodeGenerator`. Je specificeert ook het encode‑type (`QR`) en stelt eventueel afbeeldingsafmetingen of foutcorrectieniveau in.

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

### What the code does

- `EncodeTypes.QR` vertelt Aspose om de QR‑symbologie te gebruiken.
- `error_correction = H` maximaliseert redundantie, wat handig is wanneer de QR‑code meertalige data bevat.
- De `save`‑methode schrijft een PNG‑bestand dat je in elke afbeeldingsviewer kunt openen.

## Step 5: Verify the result

Open `qr_extended.png` met een smartphone‑scanner of een online QR‑decoder die ECI ondersteunt (bijv. de online demo van ZXing). Je zou moeten zien:

```
HELLO – Привет
```

Zowel het Engelse woord **HELLO** als de Russische groet **Привет** verschijnen correct, wat bevestigt dat de **qr code with eci** succesvol is gegenereerd.

## Common pitfalls and how to avoid them

| Issue | Cause | Fix |
|-------|-------|-----|
| Garbled Russian text | Missing or wrong ECI value | Use `add_eci_codetext(26, ...)` for UTF‑8 |
| Scanner cannot read the code | Low error correction level | Set `error_correction` to `Q` or `H` |
| File not saved | Directory does not exist | Create the target folder (`os.makedirs("output", exist_ok=True)`) before saving |
| Aspose import error | Incorrect package version | Upgrade with `pip install --upgrade aspose.barcode` |

## Extending the example

Je kunt meer taalsegmenten toevoegen door `add_eci_codetext` herhaaldelijk aan te roepen:

```python
builder.add_eci_codetext(26, " – こんにちは")   # Japanese Hiragana
builder.add_eci_codetext(26, " – 你好")        # Chinese Simplified
```

Elke aanroep voegt een nieuw ECI‑segment toe, waardoor je een echte **mixed language qr** kunt maken die Engels, Russisch, Japans en Chinees in één symbool bevat.

## Full script for quick copy‑paste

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

Voer het script uit met `python generate_qr.py`. Het output‑beeldbestand wordt opgeslagen in de map `output`.

## Conclusion

Je weet nu hoe je **aspose generate qr**‑codes maakt die gewone en ECI‑gecodeerde segmenten combineren, waardoor een **qr barcode from string** ontstaat die gemengde taalinhoud bevat. Door `ExtCodetextBuilder` en de `add_eci_codetext`‑methode te gebruiken, kun je betrouwbaar een **qr code with eci** genereren voor elke Unicode‑tekst die je nodig hebt.

Verken vervolgens andere Aspose‑functies zoals aangepaste kleuren, logo‑integratie, of batch‑generatie van QR‑codes vanuit CSV‑data. Deze onderwerpen breiden de hier behandelde concepten natuurlijk uit en stellen je in staat robuuste, meertalige barcode‑oplossingen voor productieomgevingen te bouwen.

---


## What Should You Learn Next?


De volgende tutorials behandelen nauw verwante onderwerpen die voortbouwen op de technieken die in deze gids worden gedemonstreerd. Elke bron bevat volledige werkende code‑voorbeelden met stap‑voor‑stap uitleg om je te helpen extra API‑functies onder de knie te krijgen en alternatieve implementatie‑benaderingen in je eigen projecten te verkennen.

- [How to Generate QR Code Image in Python with Aspose.Barcode – Full Guide](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)
- [use extcodetextbuilder aspose: Generate QR Codes with Mixed ECI Text](/barcode/english/python/general/use-extcodetextbuilder-aspose-generate-qr-codes-with-mixed-e/)
- [How to generate barcode with ECI using Aspose.Barcode Python](/barcode/english/python/general/how-to-generate-barcode-with-eci-using-aspose-barcode-python/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}