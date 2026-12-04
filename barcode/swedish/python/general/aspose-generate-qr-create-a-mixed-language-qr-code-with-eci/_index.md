---
category: general
date: 2026-12-03
description: Aspose genererar QR‑kod med ECI‑stöd i Python – lär dig hur du lägger
  till ECI och bygger en QR‑streckkod från en sträng som innehåller blandad språktext.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- aspose generate qr
- how to add eci
- qr barcode from string
- qr code with eci
- mixed language qr
language: sv
lastmod: 2026-12-03
og_description: Aspose genererar QR‑kod med ECI i Python. Denna guide visar hur du
  lägger till ECI, skapar en QR‑streckkod från en sträng och hanterar blandad språkdata.
og_image_alt: QR code generated with Aspose showing mixed language text and ECI
og_title: Aspose genererar QR – flerspråkig QR med ECI i Python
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
title: 'Aspose generera QR: skapa en flerspråkig QR‑kod med ECI i Python'
url: /sv/python/general/aspose-generate-qr-create-a-mixed-language-qr-code-with-eci/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose generate QR: skapa en blandad‑språk QR‑kod med ECI i Python

Om du behöver **aspose generate qr**‑bilder som innehåller mer än ett språk, visar den här guiden hur du gör det med bara några rader Python. Du kommer att lära dig hur du lägger till ECI‑segment (Extended Channel Identifier), kombinerar vanlig och kodad text, och slutligen producerar en QR‑streckkod från en sträng som visar både engelska och ryska tecken.

Att generera QR‑koder med blandad språkdata är ett vanligt krav för internationella fraktsedlar, flerspråkigt marknadsföringsmaterial eller någon applikation som måste bädda in Unicode‑text i en enda symbol. I slutet av den här handledningen har du ett fullt fungerande skript som skapar en QR‑kod med ECI‑stöd, och du förstår varför varje steg är viktigt.

## Förutsättningar

Innan du börjar, se till att du har:

- Python 3.8 eller nyare installerat.
- En aktiv **Aspose.BarCode for Python via .NET**‑licens (den kostnadsfria utvärderingen fungerar för lärande).
- `pip install aspose.barcode` körd i din virtuella miljö.
- Grundläggande kunskap om QR‑kodstandarder (valfritt men hjälpsamt).

> **Pro tip:** Håll din Aspose‑version uppdaterad; den senaste releasen (från december 2026) innehåller buggfixar för ECI‑hantering.

## Steg 1: Importera de erforderliga Aspose‑namnutrymmena

Det första du gör när du **aspose generate qr** är att importera klasserna för streckkodsgenerering. Att bara importera det du behöver håller skriptet lättviktigt.

```python
import aspose.barcode as barcode
from aspose.barcode.generation import ExtCodetextBuilder
```

- `aspose.barcode` tillhandahåller klassen `BarcodeGenerator` som faktiskt renderar symbolen.
- `ExtCodetextBuilder` låter dig bygga **qr code with eci**‑segment, vilket är avgörande för blandad språkdata.

## Steg 2: Bygg den utökade kodtexten

En **qr barcode from string** kan innehålla vanlig text, ECI‑kodad text eller en kombination av båda. `ExtCodetextBuilder` abstraherar den lågnivå‑syntax som QR‑specifikationen kräver.

```python
# Create a builder instance
builder = ExtCodetextBuilder()

# Add a plain (un‑encoded) segment – the basic English data
builder.add_plain_codetext("HELLO")

# Add an ECI segment for UTF‑8 (ECI value 26) and the Russian greeting
builder.add_eci_codetext(26, " – Привет")
```

### Varför använda `add_eci_codetext`?

Steget **how to add eci** är avgörande eftersom QR‑koder som standard använder ISO‑8859‑1‑kodning. Genom att ange ECI 26 talar du om för avkodaren att de följande bytena är UTF‑8, vilket gör att tecken som “Привет” tolkas korrekt. Att hoppa över detta steg skulle leda till skräpigt resultat på de flesta skannrar.

## Steg 3: Hämta den kombinerade utökade kodtexten

När byggaren har både den vanliga och ECI‑segmenten extraherar du en enda sträng som generatorn kan konsumera.

```python
extended_text = builder.get_extended_codetext()
print("Extended codetext:", extended_text)
```

Det utskrivna värdet ser ungefär ut så här:

```
Extended codetext: HELLO[ECI26] – Привет
```

Den hakparentes‑omslutna delen är den interna representationen av ECI‑segmentet; du behöver aldrig manipulera den manuellt igen.

## Steg 4: Generera QR‑streckkoden med Aspose

Nu när du har **qr barcode from string**, skickar du den till `BarcodeGenerator`. Du specificerar också kodningstypen (`QR`) och kan valfritt ange bilddimensioner eller felkorrigeringsnivå.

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

### Vad koden gör

- `EncodeTypes.QR` talar om för Aspose att använda QR‑symbolen.
- `error_correction = H` maximerar redundans, vilket är hjälpsamt när QR‑koden innehåller flerspråkig data.
- `save`‑metoden skriver en PNG‑fil som du kan öppna i vilken bildvisare som helst.

## Steg 5: Verifiera resultatet

Öppna `qr_extended.png` med en smartphonesskanner eller en online‑QR‑avkodare som stödjer ECI (t.ex. ZXings online‑demo). Du bör se:

```
HELLO – Привет
```

Både det engelska ordet **HELLO** och den ryska hälsningen **Привет** visas korrekt, vilket bekräftar att **qr code with eci** genererades framgångsrikt.

## Vanliga fallgropar och hur du undviker dem

| Problem | Orsak | Lösning |
|---------|-------|---------|
| Skräpig rysk text | Saknad eller felaktig ECI‑värde | Använd `add_eci_codetext(26, ...)` för UTF‑8 |
| Skannern kan inte läsa koden | Lågt felkorrigeringsnivå | Sätt `error_correction` till `Q` eller `H` |
| Filen sparas inte | Katalogen finns inte | Skapa målmappen (`os.makedirs("output", exist_ok=True)`) innan du sparar |
| Aspose‑importfel | Fel paketversion | Uppgradera med `pip install --upgrade aspose.barcode` |

## Utöka exemplet

Du kan lägga till fler språksegment genom att anropa `add_eci_codetext` upprepade gånger:

```python
builder.add_eci_codetext(26, " – こんにちは")   # Japanese Hiragana
builder.add_eci_codetext(26, " – 你好")        # Chinese Simplified
```

Varje anrop lägger till ett ytterligare ECI‑segment, vilket gör att du kan skapa en verkligt **mixed language qr** som innehåller engelska, ryska, japanska och kinesiska i en enda symbol.

## Fullt skript för snabb kopiera‑och‑klistra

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

Kör skriptet med `python generate_qr.py`. Utdata‑bilden kommer att ligga i mappen `output`.

## Slutsats

Du vet nu hur du **aspose generate qr**‑koder som kombinerar vanlig och ECI‑kodad text, vilket möjliggör en **qr barcode from string** som innehåller blandat språk. Genom att använda `ExtCodetextBuilder` och metoden `add_eci_codetext` kan du på ett pålitligt sätt skapa en **qr code with eci** för vilken Unicode‑text du än behöver.

Nästa steg är att utforska andra Aspose‑funktioner såsom anpassade färger, inbäddning av logotyp eller batch‑generering av QR‑koder från CSV‑data. Dessa ämnen bygger naturligt vidare på koncepten som behandlats här och låter dig bygga robusta, flerspråkiga streckkodslösningar för produktionsmiljöer.

---

## Vad bör du lära dig härnäst?

Följande handledningar täcker närbesläktade ämnen som bygger på teknikerna som demonstrerats i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationsmetoder i dina egna projekt.

- [How to Generate QR Code Image in Python with Aspose.Barcode – Full Guide](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)
- [use extcodetextbuilder aspose: Generate QR Codes with Mixed ECI Text](/barcode/english/python/general/use-extcodetextbuilder-aspose-generate-qr-codes-with-mixed-e/)
- [How to generate barcode with ECI using Aspose.Barcode Python](/barcode/english/python/general/how-to-generate-barcode-with-eci-using-aspose-barcode-python/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}