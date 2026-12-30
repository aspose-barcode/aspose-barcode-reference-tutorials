---
category: general
date: 2026-12-30
description: Skapa streckkodbild i Python snabbt—generera en Databar Expanded Stacked‑streckkod
  med anpassade kolumner, lägg till text och lär dig hur du sparar streckkoden som
  PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create barcode image
- generate barcode with text
- how to configure columns
- barcode generator python
- how to save barcode
language: sv
lastmod: 2026-12-30
og_description: Skapa streckkodbild i Python med den här handledningen. Lär dig att
  generera streckkod med text, konfigurera kolumner och spara streckkoden som PNG.
og_image_alt: Python‑generated Databar Expanded Stacked barcode with 4 columns saved
  as PNG
og_title: Skapa streckkodsbild i Python – steg‑för‑steg‑guide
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
title: Hur man skapar en streckkodbild i Python och konfigurerar kolumner
url: /sv/python-java/general/how-to-create-barcode-image-in-python-and-configure-columns/
---

# Så skapar du streckkodsbilder i Python och konfigurerar kolumner

Om du behöver **create barcode image**-filer från Python‑kod visar den här guiden exakt hur du gör. Vi kommer att generera en Databar Expanded Stacked‑streckkod som innehåller anpassad text, konfigurera antalet kolumner och sedan spara resultatet som en PNG‑fil.  

Många utvecklare undrar hur man **generate barcode with text** samtidigt som man styr layoutdetaljer som kolumnantal. Denna handledning svarar på den frågan och ger ett färdigt exempel att köra.

Du går igenom varje steg, från att installera det nödvändiga biblioteket till att anpassa streckkodens parametrar och slutligen skriva bilden till disk. Ingen extern dokumentation behövs—kopiera bara koden, kör den, så har du en streckkodsbild som du kan bädda in i rapporter, etiketter eller webbsidor.

## Förutsättningar

* Python 3.8+ installerat.
* Tillgång till paketet `python-barcode` eller något barcode‑SDK som exponerar en `BarcodeGenerator`‑klass (exemplet använder ett hypotetiskt `aspose.barcode`‑likt API, men koncepten gäller för de flesta bibliotek).
* Skrivbehörighet till den katalog där du avser att spara bilden.

Om du ännu inte har installerat biblioteket, kör:

```bash
pip install aspose-barcode
```

> **Pro tip:** Använd en virtuell miljö (`python -m venv venv`) för att hålla beroenden isolerade.

## Steg 1: Importera streckkodsklasserna och skapa generatorn

Det första du måste göra för att **create barcode image**‑filer är att instansiera ett generator‑objekt med önskad symbolik och den text du vill koda.

```python
# Step 1: Import required classes
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

# Initialize the generator for Databar Expanded Stacked with custom text
generator = BarcodeGenerator(
    EncodeTypes.DatabarExpandedStacked,      # symbology
    "Databar Expanded Stacked long"         # text to encode
)
```

*Varför detta steg är viktigt*: `BarcodeGenerator` binder ihop streckkodstypen (`EncodeTypes.DatabarExpandedStacked`) och den mänskligt läsbara texten. Om du hoppar över textargumentet blir den genererade bilden tom eller innehåller standarddata, vilket undergräver syftet med **generate barcode with text**.

## Steg 2: Hur man konfigurerar kolumner för streckkoden

Som standard använder Databar Expanded Stacked‑formatet en enda kolumn. För att justera den visuella densiteten kan du sätta `columns`‑egenskapen på `data_bar`‑parametergruppen.

```python
# Step 2: Configure the barcode to use 4 columns
generator.parameters.barcode.data_bar.columns = 4
```

### Förstå kolumninställningen

* **What it does:** Att öka kolumnantalet sprider den kodade datan över fler vertikala segment, vilket gör streckkoden bredare men lättare för skannrar att läsa när den skrivs ut i större storlek.
* **When to use it:** Om din etikett har gott om horisontellt utrymme eller du behöver högre skanningspålitlighet rekommenderas att konfigurera kolumner.
* **Edge case:** Att sätta `columns` till ett värde utanför det tillåtna intervallet (vanligtvis 1‑4) kastar ett undantag. Validera alltid värdet om det kommer från användarinmatning.

## Steg 3: Hur man sparar streckkoden som en bildfil

Nu när generatorn är fullt konfigurerad kan du **save barcode**‑utdata till en PNG‑fil (eller något annat stödd format). `save`‑metoden tar målvägen och bildformat‑enumerationen.

```python
# Step 3: Save the generated barcode as a PNG image
output_path = "YOUR_DIRECTORY/DatabarExpandedCols4.png"
generator.save(output_path, BarCodeImageFormat.PNG)
print(f"Barcode image saved to {output_path}")
```

*Varför detta är viktigt*: `save`‑operationen skriver rasterrepresentationen till disk, vilket låter dig bädda in filen i PDF‑filer, HTML‑sidor eller skriva ut den direkt. Att använda `BarCodeImageFormat.PNG` säkerställer förlustfri kompression och bred kompatibilitet.

### Förväntad output

Att köra de tre stegen ovan producerar en fil med namnet `DatabarExpandedCols4.png`. När du öppnar filen visas en **barcode image** som liknar illustrationen nedan:

![Databar Expanded Stacked streckkod med 4 kolumner](databar_expanded_cols4.png){alt="Python-genererad Databar Expanded Stacked streckkod med 4 kolumner sparad som PNG"}

Bilden innehåller den kodade texten “Databar Expanded Stacked long” under staplarna, vilket bekräftar att vi framgångsrikt **generated barcode with text**.

## Fullt, körbart exempel

När allt sätts ihop, här är ett fristående skript som du kan kopiera‑klistra in i `create_barcode.py` och köra:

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

Att köra detta skript producerar samma PNG‑fil som beskrivits tidigare. Känn dig fri att ändra `columns`‑värdet, `EncodeTypes`‑enumet eller textsträngen för att passa ditt eget användningsfall.

## Vanliga frågor och felsökning

| Question | Answer |
|----------|--------|
| **Kan jag generera andra streckkodstyper?** | Ja. Ersätt `EncodeTypes.DatabarExpandedStacked` med vilket som helst stödjt enum‑värde, till exempel `EncodeTypes.Code128` eller `EncodeTypes.QR`. |
| **Vad händer om katalogen inte finns?** | `save`‑metoden kastar ett `FileNotFoundError`. Skapa katalogen först (`os.makedirs(output_dir, exist_ok=True)`). |
| **Hur ändrar jag bildformatet?** | Skicka ett annat `BarCodeImageFormat`‑värde, t.ex. `BarCodeImageFormat.JPEG` eller `BarCodeImageFormat.BMP`. |
| **Finns det ett sätt att sätta bildens upplösning?** | Ja. Justera `generator.parameters.image.resolution` innan du anropar `save`. |
| **Vad om jag behöver bädda in streckkoden i en PDF?** | Generera PNG‑filen först, använd sedan ett PDF‑bibliotek (som `reportlab`) för att infoga bilden. |

## Tips för produktionsanvändning

* **Validate input** – sanera alltid texten du skickar till generatorn för att undvika injektionsattacker om källan är användarstyrd.
* **Cache generated images** – om samma streckkod begärs upprepade gånger, lagra PNG‑filen och servera den från disk eller en CDN.
* **Batch processing** – omslut skaplogiken i en loop för att generera flera streckkoder i ett körningstillfälle, återanvänd en enda `BarcodeGenerator`‑instans för prestanda.

## Slutsats

Du vet nu hur man **create barcode image**‑filer i Python, **generate barcode with text**, **configure columns**, och **save barcode** som en PNG. Genom att följa den trestegsprocessen—initiera generatorn, justera kolumnantalet och skriva bilden—kan du bädda in streckkoder i vilket Python‑drivet arbetsflöde som helst, från lagersystem till automatiserad rapportgenerering.

Redo att utforska vidare? Prova att generera QR‑koder, justera färger eller integrera resultatet direkt i en PDF med `reportlab`. Var och en av dessa utökningar bygger på samma grunder som behandlats här, vilket säkerställer en smidig inlärningskurva.

Lycka till med kodandet!
## Vad bör du lära dig härnäst?

Följande handledningar täcker närbesläktade ämnen som bygger på teknikerna som demonstrerats i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationsmetoder i dina egna projekt.

- [Hur man skapar streckkodsbilder i Python med Aspose.BarCode](/barcode/english/python-java/general/how-to-create-barcode-image-in-python-with-aspose-barcode/)
- [Hur man skapar QR‑streckkod och exporterar den som en PNG‑bild](/barcode/english/python-java/general/how-to-create-qr-barcode-and-export-it-as-a-png-image/)
- [Hur man skapar poststreckkodsbilder med Python](/barcode/english/python-java/general/how-to-create-postal-barcode-image-with-python/)