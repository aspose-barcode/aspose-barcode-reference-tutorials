---
category: general
date: 2026-12-30
description: Crea rapidamente un'immagine di codice a barre in Python. Scopri come
  generare un codice a barre con un generatore di codici a barre Python e salvarlo
  come PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create barcode image
- how to generate barcode
- python barcode generator
- Databar Expanded Stacked Python
- barcode layout rows columns
language: it
lastmod: 2026-12-30
og_description: Crea un'immagine di codice a barre in Python con questo tutorial completo.
  Impara come generare il codice a barre, configurare righe e colonne e salvare un
  PNG.
og_image_alt: Generated Databar Expanded Stacked barcode saved as a PNG image
og_title: Crea immagine di codice a barre in Python – guida passo passo
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Create barcode image in Python quickly. Learn how to generate barcode
    with a Python barcode generator and save it as PNG.
  headline: Create barcode image in Python using a barcode generator
  type: TechArticle
tags:
- barcode
- python
- image generation
title: Crea un'immagine di codice a barre in Python usando un generatore di codici
  a barre
url: /it/python-java/general/create-barcode-image-in-python-using-a-barcode-generator/
---

# Crea un'immagine di codice a barre in Python usando un generatore di barcode

Se hai bisogno di **creare un'immagine di codice a barre** in Python, questa guida ti mostra i passaggi esatti. Vedrai come **generare un barcode** con un generatore di barcode Python, configurare il layout e scrivere il risultato in un file PNG.

Generare codici a barre è comune quando si costruiscono sistemi di inventario, piattaforme di ticketing o qualsiasi applicazione che richieda identificatori leggibili da macchine. In questo tutorial imparerai a:

* Installare la libreria necessaria.  
* Inizializzare un generatore di barcode per la simbologia Databar Expanded Stacked.  
* Impostare un layout personalizzato di 3 righe × 5 colonne.  
* Salvare l'**immagine di barcode** finale come file PNG.

Non è richiesta alcuna esperienza pregressa con la libreria—basta avere Python 3 installato e funzionante.

## Installa e importa le librerie richieste

Prima di scrivere qualsiasi codice, aggiungi la libreria che fornisce `BarcodeGenerator`. La scelta più popolare è **Aspose.BarCode for Python via .NET** (gli esempi qui sotto usano il pacchetto `aspose.barcode`). Installala con `pip`:

```bash
pip install aspose-barcode
```

Ora importa i simboli di cui avrai bisogno:

```python
# Import the core classes from the Aspose.BarCode package
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat
```

*Perché questa importazione è importante*: `BarcodeGenerator` crea l'oggetto barcode, `EncodeTypes` seleziona la simbologia e `BarCodeImageFormat` indica alla libreria quale formato immagine scrivere.

## Crea un'immagine di barcode con il generatore di barcode Python

Il primo passo funzionale è istanziare il generatore con la simbologia desiderata e il testo che vuoi codificare. In questo esempio usiamo il tipo **Databar Expanded Stacked**, che funziona bene per stringhe numeriche lunghe.

```python
# Step 1: Create a barcode generator for the Databar Expanded Stacked symbology
barcode_generator = BarcodeGenerator(
    EncodeTypes.DatabarExpandedStacked,
    "Databar Expanded Stacked long"
)
```

La costante `EncodeTypes.DatabarExpandedStacked` indica al motore di produrre un barcode stacked che può contenere più dati rispetto a una versione lineare semplice. Il secondo argomento è il testo leggibile dall'uomo che verrà codificato.

## Regola righe e colonne per il layout del barcode

Un barcode stacked può essere disposto in una griglia. Controllare righe e colonne ti permette di adattare l'immagine a uno spazio specifico su un'etichetta o su un componente UI.

```python
# Step 2: Configure the barcode layout – 3 rows and 5 columns
barcode_generator.parameters.barcode.data_bar.rows = 3
barcode_generator.parameters.barcode.data_bar.columns = 5
```

Impostare `rows = 3` e `columns = 5` crea una matrice 3 × 5 di sotto‑barcode. Se ti serve una forma diversa, basta modificare queste due proprietà. La libreria valida la combinazione, quindi otterrai un'eccezione informativa se il layout non è supportato.

## Salva il barcode come immagine PNG

Infine, scrivi l'immagine generata su disco. PNG è loss‑less e ampiamente supportato, rendendolo ideale per ulteriori elaborazioni (ad esempio, incorporarlo in PDF o inviarlo via HTTP).

```python
# Step 3: Save the generated barcode as a PNG image
output_path = "YOUR_DIRECTORY/DatabarExpandedRows3Cols5.png"
barcode_generator.save(output_path, BarCodeImageFormat.PNG)
print(f"Barcode image saved to {output_path}")
```

Al termine dell'esecuzione, troverai un file chiamato `DatabarExpandedRows3Cols5.png` nella cartella specificata. Aprendo il file vedrai un barcode nitido, ad alto contrasto, pronto per la scansione.

### Output previsto

Eseguendo lo script completo si ottiene una riga di console simile a:

```
Barcode image saved to YOUR_DIRECTORY/DatabarExpandedRows3Cols5.png
```

E il file PNG appare così (illustrazione concettuale):

```
+---------------------------------------------------+
| █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ |
| █           Databar Expanded Stacked long       █ |
+---------------------------------------------------+
```

Le dimensioni esatte in pixel dipendono dal DPI predefinito della libreria (solitamente 300 dpi). Puoi cambiare il DPI con `barcode_generator.save(..., resolution=200)` se ti serve un file più piccolo.

## Come generare barcode con simbologie alternative

Lo stesso schema funziona per qualsiasi simbologia supportata da Aspose.BarCode. Sostituisci `EncodeTypes.DatabarExpandedStacked` con un'altra costante, ad esempio `EncodeTypes.QR` per i QR code o `EncodeTypes.Code128` per i classici barcode lineari.

```python
# Example: generate a QR code instead
qr_generator = BarcodeGenerator(EncodeTypes.QR, "https://example.com")
qr_generator.save("qr_example.png", BarCodeImageFormat.PNG)
```

**Suggerimento**: Quando cambi simbologia, le proprietà di layout (`rows`, `columns`) potrebbero non essere applicabili. Consulta sempre la documentazione API per il tipo specifico che scegli.

## Problemi comuni e risoluzione

| Sintomo | Probabile causa | Soluzione |
|--------|--------------|-----|
| `AttributeError: 'BarcodeGenerator' object has no attribute 'parameters'` | Uso di una versione obsoleta di `aspose-barcode`. | Aggiorna con `pip install --upgrade aspose-barcode`. |
| L'immagine salvata è vuota o tutta bianca | La stringa di testo supera la capacità della simbologia scelta. | Accorcia i dati o scegli una simbologia con capacità maggiore (ad es., `DatabarExpandedStacked`). |
| La dimensione del PNG è enorme | DPI predefinito è 300. | Passa un valore più basso per l'argomento `resolution` in `save()` (ad es., `resolution=150`). |
| Lo scanner non legge il barcode | Contrasto troppo basso per il dispositivo di scansione. | Assicurati che lo sfondo sia bianco e il primo piano nero; evita impostazioni di anti‑aliasing. |

Affrontare questi problemi fin da subito fa risparmiare tempo quando integri la creazione di barcode in flussi di lavoro più complessi.

## Prossimi passi e argomenti correlati

Ora che puoi **creare un'immagine di barcode** programmaticamente, potresti voler:

* **Incorporare il PNG in un report PDF** – vedi la nostra guida su “How to add images to PDF with Python”.  
* **Generare barcode al volo in un'API Flask** – impara a restituire il PNG come risposta HTTP.  
* **Elaborare in batch un elenco CSV di codici prodotto** – itera sulle righe e chiama lo stesso generatore per ogni voce.

Tutte queste estensioni usano lo stesso schema di base che hai appena appreso: istanziare un generatore, configurarlo e salvare il risultato.

--- 

*Ora sai **come generare immagini di barcode** in Python usando un generatore di barcode dedicato. Sperimenta con diverse impostazioni di righe/colonne, prova altre simbologie e integra il codice nelle tue applicazioni.*

## Cosa dovresti imparare dopo?

I tutorial seguenti coprono argomenti strettamente correlati che si basano sulle tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi e funzionanti con spiegazioni passo‑passo per aiutarti a padroneggiare funzionalità aggiuntive dell'API e a esplorare approcci di implementazione alternativi nei tuoi progetti.

- [How to save PNG from a barcode generator example in Python](/barcode/english/python-java/general/how-to-save-png-from-a-barcode-generator-example-in-python/)
- [Generate QR barcode and save image with Python](/barcode/english/python/general/generate-qr-barcode-and-save-image-with-python/)
- [How to generate barcode with Python, set columns and rows](/barcode/english/python-java/general/how-to-generate-barcode-with-python-set-columns-and-rows/)