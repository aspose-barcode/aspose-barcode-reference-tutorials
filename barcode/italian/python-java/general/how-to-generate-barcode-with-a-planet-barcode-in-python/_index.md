---
category: general
date: 2026-12-22
description: Impara a generare codici a barre in Python usando la simbologia Planet.
  Questa guida passo passo mostra anche come creare un codice a barre Planet con barre
  vuote.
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
language: it
lastmod: 2026-12-22
og_description: Come generare un codice a barre in Python usando la simbologia Planet.
  Segui questa guida per creare un codice a barre Planet con dimensioni personalizzate
  e barre vuote.
og_image_alt: Python code generating a Planet barcode saved as PNG
og_title: Come generare un codice a barre di tipo Planet in Python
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
title: Come generare un codice a barre con un codice a barre Planet in Python
url: /it/python-java/general/how-to-generate-barcode-with-a-planet-barcode-in-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Come generare un codice a barre con un codice Planet in Python

Se hai bisogno di sapere **come generare un codice a barre** in Python, questa guida ti accompagna passo passo attraverso l’intero processo. Ti mostreremo anche come **creare un codice Planet** con dimensioni personalizzabili e barre vuote, quindi salvare il risultato come immagine PNG.

Generare codici a barre programmaticamente elimina la fase manuale di utilizzo di un editor grafico e garantisce che ogni scansione sia coerente. Alla fine di questo tutorial sarai in grado di:

* Installare la libreria necessaria.
* Inizializzare un generatore di codici Planet con i tuoi dati.
* Regolare la X‑dimension per maggior dettaglio.
* Renderizzare il codice a barre con barre vuote (non riempite).
* Salvare l’immagine su disco e verificare l’output.

L’esempio utilizza la libreria **Aspose.BarCode for Python via .NET**, che supporta più di 150 simbologie di codici a barre, incluso il formato Planet, raramente usato.

## Prerequisiti

Prima di iniziare, assicurati di avere:

| Requisito | Motivo |
|-------------|--------|
| Python 3.9 o superiore | La libreria è destinata a .NET 6+, che è esposto a Python tramite `pythonnet`. |
| `pip` (gestore pacchetti Python) | Per installare il pacchetto Aspose.BarCode. |
| Una directory scrivibile per l’immagine di output | Lo script salva un file PNG in questa posizione. |

### Installa il pacchetto Aspose.BarCode

```bash
pip install aspose-barcode
```

Se incontri un `ImportError` relativo al runtime .NET mancante, installa l’ultima .NET 6 SDK dal sito Microsoft e assicurati che `dotnet` sia nel tuo PATH.

## Come generare un codice a barre – esempio completo in Python

Lo script seguente è un esempio autonomo e eseguibile che **crea un codice Planet**, configura barre vuote e scrive l’immagine come `PlanetEmptyBars.png`.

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

**Perché ogni passaggio è importante**

1. **Creazione del generatore** – La classe `BarcodeGenerator` è il punto di ingresso per qualsiasi tipo di codice a barre. Passando `EncodeTypes.PLANET` indichi alla libreria di usare la simbologia Planet, ideale per i servizi postali in alcuni paesi.
2. **Impostazione della X‑dimension** – La proprietà `x_dimension.pixels` controlla la larghezza di un singolo modulo. Un valore di `4` produce un codice a barre ad alta risoluzione che rimane leggibile fornendo più dettagli visivi.
3. **Renderizzazione delle barre vuote** – Impostare `filled_bars` a `False` indica al renderer di disegnare solo i contorni delle barre. Questo è utile quando serve un aspetto “cavo” per motivi di branding o di design.
4. **Salvataggio come PNG** – `BarCodeImageFormat.PNG` genera un’immagine lossless, preservando i bordi nitidi necessari per una scansione affidabile.

### Output previsto

L’esecuzione dello script crea un file simile a quello mostrato sotto (l’immagine è un segnaposto a scopo illustrativo).

![Codice Planet con barre vuote generato da Python](/images/planet-empty-bars.png){: .align-center alt="Codice Python che genera un codice Planet salvato come PNG"}

Apri `output/PlanetEmptyBars.png` in qualsiasi visualizzatore di immagini; dovresti vedere un pattern rettangolare di barre non riempite che rappresenta la stringa numerica `123456`. Scansionando l’immagine con un lettore di codici a barre che supporta Planet otterrai i dati originali.

## Passaggi per creare un codice Planet con opzioni personalizzate

Se desideri affinare ulteriormente il codice a barre, l’API Aspose.BarCode offre molti parametri aggiuntivi. Di seguito le variazioni più comuni che potresti incontrare mentre **crei immagini di codici Planet**.

### Regolazione della dimensione dell’immagine e del colore di sfondo

```python
barcode_generator.parameters.image.width = 300   # width in pixels
barcode_generator.parameters.image.height = 150  # height in pixels
barcode_generator.parameters.image.background_color = System.Drawing.Color.LightGray
```

### Modifica del colore di primo piano

```python
barcode_generator.parameters.barcode.bar_color = System.Drawing.Color.DarkBlue
```

### Esportazione in altri formati

```python
barcode_generator.save("PlanetBarcode.jpg", BarCodeImageFormat.JPEG)
barcode_generator.save("PlanetBarcode.tif", BarCodeImageFormat.TIFF)
```

### Gestione di dati non numerici

I codici Planet accettano solo fino a sei caratteri numerici. Tentare di codificare `"ABC123"` genera un `ArgumentException`. Convalida il tuo input prima di chiamare `generate_planet_barcode`.

```python
if not data.isdigit() or len(data) > 6:
    raise ValueError("Planet barcode requires 1‑6 numeric characters.")
```

## Problemi comuni e consigli professionali

| Problema | Come evitarlo |
|---------|-----------------|
| **Runtime .NET mancante** | Installa l’ultima .NET 6 SDK e verifica che `dotnet --info` venga eseguito senza errori. |
| **Lunghezza dati errata** | I codici Planet accettano un massimo di sei cifre; tronca o aggiungi padding alla stringa secondo necessità. |
| **Errori di permessi sul file** | Assicurati che la directory di destinazione esista e che tu abbia i permessi di scrittura. Usa `os.makedirs(..., exist_ok=True)` come mostrato. |
| **Dimensione immagine inattesa** | La dimensione predefinita dell’immagine può essere troppo piccola per la stampa; imposta esplicitamente `image.width` e `image.height`. |
| **Flag `filled_bars` confuso** | `True` rende le barre solide; `False` rende solo i contorni. Verifica il flag per lo stile visivo desiderato. |

**Consiglio pro:** Quando generi molti codici a barre in batch, riutilizza una singola istanza di `BarcodeGenerator` e aggiorna solo la proprietà `code_text`. Questo riduce l’overhead di creazione degli oggetti e velocizza l’elaborazione.

## Verifica che il codice a barre funzioni

Dopo aver salvato il PNG, puoi usare qualsiasi app gratuita di scanner di codici a barre (ad es., ZXing Companion) per confermare i dati:

1. Apri l’app scanner sul tuo dispositivo mobile.
2. Inquadra con la fotocamera `PlanetEmptyBars.png` visualizzato sul monitor.
3. L’app dovrebbe mostrare `123456` (o i dati che hai codificato).

Se lo scanner segnala un errore, controlla che:

* L’immagine non sia compressa (usa PNG per qualità lossless).
* La X‑dimension non sia impostata troppo bassa (valori < 2 pixel possono diventare illeggibili).
* I dati del codice a barre rispettino la regola numerica di Planet.

## Conclusione

In questo tutorial hai imparato **come generare un codice a barre** in Python e, nello specifico, **come creare un codice Planet** con barre vuote, dimensione del modulo personalizzata e output PNG. L’esempio completo e eseguibile dimostra ogni passaggio necessario — dall’installazione del pacchetto Aspose.BarCode alla verifica dell’immagine finale.

Ora puoi estendere questa base per:

* Generare altre simbologie (QR, Code128, DataMatrix) sostituendo `EncodeTypes.PLANET`.
* Integrare la generazione di codici a barre in un servizio web o in una pipeline di elaborazione batch.
* Personalizzare colori, dimensioni e formati immagine per allinearsi alle linee guida del tuo brand.

Buon coding, e che le tue scansioni siano sempre perfette!

## Cosa dovresti imparare dopo?

I seguenti tutorial coprono argomenti strettamente correlati che si basano sulle tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi e funzionanti con spiegazioni passo‑passo per aiutarti a padroneggiare ulteriori funzionalità dell’API e a esplorare approcci di implementazione alternativi nei tuoi progetti.

- [Come creare un PNG di codice Planet con Python](/barcode/english/python-java/general/how-to-create-planet-barcode-png-with-python/)
- [Come creare un codice a barre con testo usando il formato Planet in Python](/barcode/english/python-java/general/how-to-create-barcode-with-text-using-the-planet-format-in-p/)
- [Come creare un codice Planet con barre riempite e vuote](/barcode/english/python-java/general/how-to-create-planet-barcode-with-filled-and-empty-bars/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}