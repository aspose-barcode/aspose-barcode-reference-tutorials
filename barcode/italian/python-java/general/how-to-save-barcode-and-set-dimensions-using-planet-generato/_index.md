---
category: general
date: 2026-12-22
description: Scopri come salvare il codice a barre e come impostare le dimensioni
  quando crei un codice a barre Planet con un semplice generatore Python.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to save barcode
- how to set dimensions
- create planet barcode
- barcode generator usage
language: it
lastmod: 2026-12-22
og_description: 'Come salvare rapidamente il codice a barre: questa guida ti mostra
  come impostare le dimensioni e generare un codice a barre Planet con Python.'
og_image_alt: Screenshot showing a saved Planet barcode PNG created by the tutorial
og_title: Come salvare il codice a barre e impostare le dimensioni con il generatore
  Planet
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
title: Come salvare il codice a barre e impostare le dimensioni usando il generatore
  Planet
url: /it/python-java/general/how-to-save-barcode-and-set-dimensions-using-planet-generato/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Come salvare il codice a barre e impostare le dimensioni usando il generatore Planet

**Come salvare il codice a barre** è un compito comune ogni volta che si generano codici a barre programmaticamente. In questo tutorial imparerai **come impostare le dimensioni** e **creare immagini di codice a barre Planet** con l'Aspose.BarCode Python API, quindi salvarle come file PNG su disco.

Seguirai ogni passaggio—dall'installazione dell'SDK alla personalizzazione della X‑dimension e, infine, alla persistenza dell'immagine. Alla fine avrai uno script completo e eseguibile che potrà essere inserito in qualsiasi progetto Python. Nessuna documentazione esterna è necessaria; la guida è autonoma e funziona con Aspose.BarCode 22.9 (l'ultima versione al momento della stesura).

## Prerequisiti

Prima di iniziare, assicurati di avere:

* Python 3.8 o versioni successive installate.
* Una licenza valida di Aspose.BarCode per Python (oppure puoi usare la chiave di valutazione di 30 giorni).
* Familiarità di base con le importazioni Python e il codice orientato agli oggetti.

Se devi installare l'SDK, esegui:

```bash
pip install aspose-barcode
```

> **Consiglio professionale:** Usa un ambiente virtuale (`python -m venv .venv`) per mantenere le dipendenze isolate.

## Passo 1: Importare la libreria e istanziare un generatore di codice a barre Planet

La prima cosa da fare quando vuoi **creare immagini di codice a barre Planet** è creare un oggetto `BarcodeGenerator`. Il costruttore accetta due argomenti: il tipo di codice a barre (`EncodeTypes.Planet`) e i dati da codificare.

```python
# Step 1: Create a Planet barcode generator with the data to encode
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

# The string "123456" is the payload that will be encoded in the Planet symbol
generator = BarcodeGenerator(EncodeTypes.Planet, "123456")
```

*Perché è importante:* `BarcodeGenerator` è l'oggetto principale che contiene tutte le impostazioni del codice a barre. Specificando `EncodeTypes.Planet` indichi alla libreria di usare la simbologia Planet, ideale per applicazioni postali.

## Passo 2: Come impostare le dimensioni – regolazione della X‑dimension (larghezza del modulo)

I codici a barre Planet calcolano automaticamente l'altezza in base alla X‑dimension. Impostare la X‑dimension a un valore pixel specifico ti consente di controllare le dimensioni complessive senza calcolare manualmente l'altezza.

```python
# Step 2: Set the X‑dimension (module width) to 4 pixels for automatic height scaling
generator.parameters.barcode.x_dimension.pixels = 4
```

*Spiegazione:*  
* `generator.parameters.barcode.x_dimension` è un gruppo di proprietà che controlla la larghezza di un singolo modulo del codice a barre.  
* Assegnare `4` pixel significa che ogni barra (o spazio) sarà larga 4 px. La libreria scala quindi l'altezza del codice a barre proporzionalmente, mantenendo il corretto rapporto d'aspetto per i simboli Planet.

> **Domanda comune:** *E se avessi bisogno di un codice a barre più grande?*  
> Aumenta il valore pixel (ad esempio `8` o `12`). L'altezza si adatterà automaticamente, quindi non è necessaria una logica separata per l'altezza.

## Passo 3: Come salvare il codice a barre – persistere l'immagine come PNG

Ora che il generatore è configurato, puoi **salvare il codice a barre** in un file. Il metodo `save` accetta un percorso file e un enum del formato immagine.

```python
# Step 3: Save the barcode as a PNG image
output_path = "YOUR_DIRECTORY/PostalPlanetAutoHeight.png"
generator.save(output_path, BarCodeImageFormat.Png)
print(f"Barcode saved to {output_path}")
```

*Perché potresti volerlo:* PNG fornisce compressione lossless, rendendo il codice a barre nitido per stampa o visualizzazione web. Se ti serve un formato diverso (JPEG, BMP, TIFF), sostituisci `BarCodeImageFormat.Png` con il valore enum appropriato.

### Output previsto

Eseguendo lo script viene creato un file chiamato `PostalPlanetAutoHeight.png` all'interno di `YOUR_DIRECTORY`. Aprendo l'immagine si vede un codice a barre Planet pulito che codifica `123456`, con ogni modulo largo 4 px e l'altezza calcolata automaticamente.

## Esempio completo e eseguibile

Di seguito trovi il programma completo che puoi copiare‑incollare in un file chiamato `generate_planet_barcode.py` ed eseguire:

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

Eseguendo `python generate_planet_barcode.py` stampa:

```
✅ Barcode saved successfully: output/PostalPlanetAutoHeight.png
```

L'immagine può ora essere usata in etichette postali, software logistico o qualsiasi sistema che accetti codici a barre Planet.

## Utilizzo avanzato (opzionale)

### Modifica del formato immagine

Se il tuo flusso di lavoro richiede JPEG per la consegna web, modifica la chiamata `save`:

```python
generator.save(output_file.replace(".png", ".jpg"), BarCodeImageFormat.Jpeg)
```

### Aggiunta di un bordo o colore di sfondo

L'oggetto `parameters` del generatore offre molte regolazioni visive:

```python
# Add a light gray background
generator.parameters.barcode.back_color = (220, 220, 220)  # RGB tuple

# Add a thin black border
generator.parameters.barcode.border_width = 1
generator.parameters.barcode.border_color = (0, 0, 0)
```

Queste impostazioni sono utili quando il codice a barre deve essere visualizzato su moduli colorati.

### Gestione degli errori in modo elegante

Quando scrivi codice di livello produzione, avvolgi l'operazione di salvataggio in un blocco try‑except per catturare errori I/O:

```python
try:
    generator.save(output_path, BarCodeImageFormat.Png)
except Exception as e:
    print(f"❌ Failed to save barcode: {e}")
```

## Domande frequenti

| Domanda | Risposta |
|----------|----------|
| **Devo specificare manualmente l'altezza?** | No. Per i codici a barre Planet l'altezza è derivata dalla X‑dimension, quindi impostare `x_dimension.pixels` è sufficiente. |
| **Posso codificare stringhe più lunghe?** | La simbologia Planet supporta fino a 12 caratteri numerici. Superare questo limite genera un `ArgumentException`. |
| **Il PNG generato è adatto per le stampanti?** | Sì. PNG è lossless, e la risoluzione è determinata dalla X‑dimension. Aumenta il valore pixel per un output a DPI più elevato. |
| **Quali altri tipi di codice a barre posso generare?** | La stessa classe `BarcodeGenerator` supporta QR, Code128, DataMatrix e molti altri—basta cambiare `EncodeTypes.Planet` con un altro valore enum. |

## Conclusione

Ora sai **come salvare le immagini di codice a barre**, **come impostare le dimensioni** e **come creare simboli di codice a barre Planet** usando la libreria Aspose.BarCode per Python. Lo script completo dimostra **l'uso del generatore di codici a barre** dall'inizio alla fine, e puoi estenderlo ad altri formati, colori o scenari di gestione degli errori secondo le tue necessità.

### Passaggi successivi

* Esplora altri `EncodeTypes` per generare codici QR o Code128.  
* Sperimenta con `generator.parameters` per personalizzare colori, margini e didascalie di testo.  
* Integra il generatore in un servizio web Flask o Django per la creazione on‑demand di codici a barre.

Buon coding, e goditi i codici a barre nitidi e stampabili che ora puoi generare con poche righe di Python!

## Cosa dovresti imparare dopo?

I tutorial seguenti coprono argomenti strettamente correlati che si basano sulle tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi e funzionanti con spiegazioni passo‑passo per aiutarti a padroneggiare ulteriori funzionalità dell'API ed esplorare approcci di implementazione alternativi nei tuoi progetti.

- [Come salvare PNG da un esempio di generatore di codici a barre in Python](/barcode/english/python-java/general/how-to-save-png-from-a-barcode-generator-example-in-python/)
- [Come creare PNG di codice a barre Planet con Python](/barcode/english/python-java/general/how-to-create-planet-barcode-png-with-python/)
- [Come creare codice a barre con testo usando il formato Planet in Python](/barcode/english/python-java/general/how-to-create-barcode-with-text-using-the-planet-format-in-p/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}