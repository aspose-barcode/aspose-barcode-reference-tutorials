---
category: general
date: 2026-12-30
description: Crea rapidamente un'immagine di codice a barre in Python—genera un codice
  a barre Databar Expanded Stacked con colonne personalizzate, aggiungi testo e scopri
  come salvare il codice a barre in formato PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create barcode image
- generate barcode with text
- how to configure columns
- barcode generator python
- how to save barcode
language: it
lastmod: 2026-12-30
og_description: Crea un'immagine di codice a barre in Python con questo tutorial.
  Impara a generare un codice a barre con testo, configurare le colonne e salvare
  il codice a barre come PNG.
og_image_alt: Python‑generated Databar Expanded Stacked barcode with 4 columns saved
  as PNG
og_title: Crea immagine di codice a barre in Python – guida passo‑passo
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
title: Come creare un'immagine di codice a barre in Python e configurare le colonne
url: /it/python-java/general/how-to-create-barcode-image-in-python-and-configure-columns/
---

# Come creare un'immagine di codice a barre in Python e configurare le colonne

Se hai bisogno di **creare immagini di codice a barre** da codice Python, questa guida ti mostra esattamente come fare. Genereremo un codice a barre Databar Expanded Stacked che include testo personalizzato, configureremo il numero di colonne e poi salveremo il risultato come file PNG.  

Molti sviluppatori si chiedono come **generare un codice a barre con testo** controllando anche dettagli di layout come il conteggio delle colonne. Questo tutorial risponde a quella domanda e fornisce un esempio pronto all'uso.

Seguirai ogni passo, dall'installazione della libreria necessaria alla personalizzazione dei parametri del codice a barre e, infine, alla scrittura dell'immagine su disco. Non è necessaria alcuna documentazione esterna—basta copiare il codice, eseguirlo e avrai un'immagine di codice a barre che potrai inserire in report, etichette o pagine web.

## Prerequisites

Before you start, make sure you have:

* Python 3.8+ installato.
* Accesso al pacchetto `python-barcode` o a qualsiasi SDK di codici a barre che espone una classe `BarcodeGenerator` (l'esempio utilizza un'API ipotetica in stile `aspose.barcode`, ma i concetti si applicano alla maggior parte delle librerie).
* Permessi di scrittura sulla directory in cui intendi salvare l'immagine.

If you haven’t installed the library yet, run:

```bash
pip install aspose-barcode
```

> **Suggerimento professionale:** Usa un ambiente virtuale (`python -m venv venv`) per mantenere le dipendenze isolate.

## Step 1: Import the barcode classes and create the generator

La prima cosa da fare per **creare immagini di codice a barre** è istanziare un oggetto generatore con la simbologia desiderata e il testo da codificare.

```python
# Step 1: Import required classes
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

# Initialize the generator for Databar Expanded Stacked with custom text
generator = BarcodeGenerator(
    EncodeTypes.DatabarExpandedStacked,      # symbology
    "Databar Expanded Stacked long"         # text to encode
)
```

*Perché questo passo è importante*: Il `BarcodeGenerator` unisce il tipo di codice a barre (`EncodeTypes.DatabarExpandedStacked`) e il testo leggibile dall'uomo. Se ometti l'argomento del testo, l'immagine generata sarà vuota o conterrà dati predefiniti, il che vanifica lo scopo di **generare un codice a barre con testo**.

## Step 2: How to configure columns for the barcode

Per impostazione predefinita il formato Databar Expanded Stacked utilizza una singola colonna. Per regolare la densità visiva, puoi impostare la proprietà `columns` sul gruppo di parametri `data_bar`.

```python
# Step 2: Configure the barcode to use 4 columns
generator.parameters.barcode.data_bar.columns = 4
```

### Understanding the column setting

* **Cosa fa:** Aumentare il numero di colonne distribuisce i dati codificati su più fette verticali, rendendo il codice a barre più largo ma più facile da leggere per gli scanner quando stampato in dimensioni maggiori.
* **Quando usarlo:** Se la tua etichetta ha ampio spazio orizzontale o hai bisogno di una maggiore affidabilità di scansione, è consigliato configurare le colonne.
* **Caso limite:** Impostare `columns` a un valore al di fuori dell'intervallo consentito (tipicamente 1‑4) genera un'eccezione. Convalida sempre il valore se proviene da input dell'utente.

## Step 3: How to save barcode as an image file

Ora che il generatore è completamente configurato, puoi **salvare il codice a barre** in un file PNG (o in qualsiasi formato supportato). Il metodo `save` accetta il percorso di destinazione e l'enumerazione del formato immagine.

```python
# Step 3: Save the generated barcode as a PNG image
output_path = "YOUR_DIRECTORY/DatabarExpandedCols4.png"
generator.save(output_path, BarCodeImageFormat.PNG)
print(f"Barcode image saved to {output_path}")
```

*Perché è importante*: L'operazione `save` scrive la rappresentazione raster su disco, permettendoti di inserire il file in PDF, pagine HTML o stamparlo direttamente. Usare `BarCodeImageFormat.PNG` garantisce compressione senza perdita e ampia compatibilità.

### Expected output

Eseguendo i tre passaggi sopra si ottiene un file chiamato `DatabarExpandedCols4.png`. Aprendo il file si visualizza una **immagine di codice a barre** simile all'illustrazione seguente:

![Databar Expanded Stacked barcode with 4 columns](databar_expanded_cols4.png){alt="Codice a barre Databar Expanded Stacked generato con Python con 4 colonne salvato come PNG"}

L'immagine contiene il testo codificato “Databar Expanded Stacked long” sotto le barre, confermando che abbiamo generato con successo **un codice a barre con testo**.

## Full, runnable example

Mettiamo tutto insieme, ecco uno script autonomo che puoi copiare‑incollare in `create_barcode.py` ed eseguire:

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

Eseguendo questo script si ottiene lo stesso file PNG descritto in precedenza. Sentiti libero di modificare il valore `columns`, l'enumerazione `EncodeTypes` o la stringa di testo per adattarlo al tuo caso d'uso.

## Common questions and troubleshooting

| Domanda | Risposta |
|----------|--------|
| **Posso generare altri tipi di codice a barre?** | Sì. Sostituisci `EncodeTypes.DatabarExpandedStacked` con qualsiasi valore enum supportato, ad esempio `EncodeTypes.Code128` o `EncodeTypes.QR`. |
| **Cosa succede se la directory non esiste?** | Il metodo `save` genera un `FileNotFoundError`. Crea prima la directory (`os.makedirs(output_dir, exist_ok=True)`). |
| **Come cambio il formato dell'immagine?** | Passa un valore diverso di `BarCodeImageFormat`, ad esempio `BarCodeImageFormat.JPEG` o `BarCodeImageFormat.BMP`. |
| **C'è un modo per impostare la risoluzione dell'immagine?** | Sì. Regola `generator.parameters.image.resolution` prima di chiamare `save`. |
| **Cosa fare se devo inserire il codice a barre in un PDF?** | Genera prima il PNG, poi usa una libreria PDF (come `reportlab`) per inserire l'immagine. |

## Tips for production use

* **Convalida l'input** – sanitizza sempre il testo che passi al generatore per evitare attacchi di injection se la sorgente è controllata dall'utente.
* **Cache le immagini generate** – se lo stesso codice a barre viene richiesto più volte, memorizza il PNG e servilo da disco o da una CDN.
* **Elaborazione batch** – avvolgi la logica di creazione in un ciclo per generare più codici a barre in un'unica esecuzione, riutilizzando una singola istanza `BarcodeGenerator` per le prestazioni.

## Conclusion

Ora sai come **creare immagini di codice a barre** in Python, **generare un codice a barre con testo**, **configurare le colonne** e **salvare il codice a barre** come PNG. Seguendo il processo in tre passaggi—inizializzare il generatore, regolare il conteggio delle colonne e scrivere l'immagine—puoi inserire codici a barre in qualsiasi flusso di lavoro basato su Python, dai sistemi di inventario alla generazione automatica di report.

Pronto per approfondire? Prova a generare codici QR, a regolare i colori o a integrare l'output direttamente in un PDF usando `reportlab`. Ognuna di queste estensioni si basa sugli stessi fondamenti trattati qui, garantendo una curva di apprendimento fluida.

Buona programmazione!

## What Should You Learn Next?

I seguenti tutorial coprono argomenti strettamente correlati che si basano sulle tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi e funzionanti con spiegazioni passo passo per aiutarti a padroneggiare funzionalità API aggiuntive ed esplorare approcci di implementazione alternativi nei tuoi progetti.

- [Come creare un'immagine di codice a barre in Python con Aspose.BarCode](/barcode/english/python-java/general/how-to-create-barcode-image-in-python-with-aspose-barcode/)
- [Come creare un codice QR e esportarlo come immagine PNG](/barcode/english/python-java/general/how-to-create-qr-barcode-and-export-it-as-a-png-image/)
- [Come creare un'immagine di codice a barre postale con Python](/barcode/english/python-java/general/how-to-create-postal-barcode-image-with-python/)