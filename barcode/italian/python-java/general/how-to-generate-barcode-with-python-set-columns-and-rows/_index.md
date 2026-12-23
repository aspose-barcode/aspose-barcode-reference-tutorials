---
category: general
date: 2026-12-22
description: Impara a generare codici a barre in Python, impostare le colonne, impostare
  le righe e salvare l'immagine con un generatore di codici a barre.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to generate barcode
- how to set columns
- how to set rows
- barcode generator python
language: it
lastmod: 2026-12-22
og_description: Come generare un codice a barre in Python, configurare colonne e righe
  e esportare come PNG con un generatore di codici a barre.
og_image_alt: Python code generating a Databar Expanded Stacked barcode saved as PNG
og_title: Come generare un codice a barre con Python – impostare colonne e righe
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Learn how to generate barcode in Python, set columns, set rows, and
    save the image using a barcode generator.
  headline: How to generate barcode with Python, set columns and rows
  type: TechArticle
- description: Learn how to generate barcode in Python, set columns, set rows, and
    save the image using a barcode generator.
  name: How to generate barcode with Python, set columns and rows
  steps:
  - name: '**Validate input** – never trust external data for `columns` and `rows`.
      Ensure they fall within the allowed range.'
    text: '**Validate input** – never trust external data for `columns` and `rows`.
      Ensure they fall within the allowed range.'
  - name: '**Cache generated images** – if the same barcode is requested repeatedly,
      store the PNG on disk or in memory to avoid recomputation.'
    text: '**Cache generated images** – if the same barcode is requested repeatedly,
      store the PNG on disk or in memory to avoid recomputation.'
  - name: '**Thread safety** – `BarcodeGenerator` instances are not thread‑safe. Create
      a new instance per request in a web service.'
    text: '**Thread safety** – `BarcodeGenerator` instances are not thread‑safe. Create
      a new instance per request in a web service.'
  - name: '**Performance** – Rendering a barcode takes ~10‑30 ms on a modern CPU.
      For batch processing, consider reusing a single generator and only updating
      the `text` property.'
    text: '**Performance** – Rendering a barcode takes ~10‑30 ms on a modern CPU.
      For batch processing, consider reusing a single generator and only updating
      the `text` property.'
  type: HowTo
tags:
- barcode
- python
- image generation
title: Come generare un codice a barre con Python, impostare colonne e righe
url: /it/python-java/general/how-to-generate-barcode-with-python-set-columns-and-rows/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Come generare un codice a barre con Python, impostare colonne e righe

Se hai bisogno di **come generare un codice a barre** in un'applicazione Python, questa guida ti mostra l'intero flusso di lavoro. Vedrai come impostare le colonne, come impostare le righe e come esportare il risultato come file PNG utilizzando una popolare libreria barcode‑generator.

Creare codici a barre in modo programmatico elimina i passaggi manuali dell'uso di uno strumento desktop e ti consente di incorporare le immagini direttamente in report, fatture o app mobili. L'esempio qui sotto utilizza il pacchetto `aspose-barcode`, che supporta il formato Databar Expanded Stacked, ma i concetti si applicano a qualsiasi libreria che espone un'API in stile `BarcodeGenerator`.

## Prerequisiti

* Python 3.8 o versioni successive installato.
* Un ambiente compatibile con pip (virtualenv, conda o l'interprete di sistema).
* Accesso a Internet per installare il pacchetto `aspose-barcode` (o qualsiasi altro generatore di codici a barre che segua lo stesso schema).

```bash
pip install aspose-barcode
```

> **Consiglio:** Se preferisci un'implementazione pure‑Python, il pacchetto `python-barcode` funziona comunque, ma attualmente non supporta la simbologia Databar Expanded Stacked usata in questo tutorial.

## Passo 1: Importare la libreria e creare un generatore (come generare un codice a barre)

Il primo passo è importare le classi necessarie e istanziare un `BarcodeGenerator`. Il costruttore accetta due argomenti: il tipo di codice a barre (`EncodeTypes.DatabarExpandedStacked`) e il testo che desideri codificare.

```python
from aspose.barcode import BarCodeGenerator, EncodeTypes, BarCodeImageFormat

# Create a generator for a Databar Expanded Stacked barcode with the desired text
generator = BarCodeGenerator(
    EncodeTypes.DatabarExpandedStacked,
    "Databar Expanded Stacked long"
)
```

*Perché è importante:* L'istanziazione del generatore alloca il motore di rendering interno e lo prepara ad accettare parametri di layout. Senza questo oggetto non è possibile modificare colonne o righe.

## Passo 2: Configurare il layout del codice a barre – impostare 4 colonne e 3 righe (come impostare colonne, come impostare righe)

La maggior parte dei codici a barre 2‑D espone proprietà di layout come il numero di colonne e righe. Nell'API Aspose queste sono accessibili tramite `generator.parameters.barcode.data_bar`.

```python
# Set 4 columns
generator.parameters.barcode.data_bar.columns = 4

# Set 3 rows
generator.parameters.barcode.data_bar.rows = 3
```

*Perché dovresti impostare colonne e righe:* Il formato Databar Expanded Stacked può codificare più dati quando aumenti la dimensione della sua matrice. Regolare colonne e righe ti permette di bilanciare la leggibilità rispetto alla quantità di informazioni memorizzate.

### Comprendere i limiti di colonne e righe

* **Colonne massime:** 9 (dipende dalla versione della simbologia).
* **Righe massime:** 9.
* **Valori minimi:** 1 colonna e 1 riga.

Se richiedi un valore al di fuori di questi intervalli, la libreria solleva un `ValueError`. Valida sempre l'input dell'utente prima di applicarlo.

## Passo 3: Salvare il codice a barre generato come immagine PNG (barcode generator python)

Dopo aver configurato il layout, puoi renderizzare il codice a barre in un file immagine. Il metodo `save` accetta il percorso di destinazione e il formato immagine desiderato.

```python
# Save the generated barcode as a PNG image
output_path = "output/DatabarExpandedStacked_4x3.png"
generator.save(output_path, BarCodeImageFormat.Png)
print(f"Barcode saved to {output_path}")
```

*Perché PNG:* PNG conserva una qualità lossless, essenziale per gli scanner che si basano su bordi nitidi. Se ti serve un file più piccolo, puoi passare a `BarCodeImageFormat.Jpeg`, ma tieni presente gli artefatti di compressione.

### Output previsto

Aprendo `DatabarExpandedStacked_4x3.png` vedrai un codice a barre ad alto contrasto bianco‑su‑nero con una matrice 4 × 3. La scansione dell'immagine con un lettore di codici a barre standard dovrebbe restituire il testo originale `"Databar Expanded Stacked long"`.

![Output del generatore di codici a barre Python che mostra il codice a barre Databar Expanded Stacked](https://example.com/images/databar-expanded-stacked.png){.align-center alt="Output del generatore di codici a barre Python che mostra il codice a barre Databar Expanded Stacked"}

## Script completo, eseguibile

Unendo tutti i pezzi ottieni un unico script che puoi copiare, incollare ed eseguire:

```python
# -*- coding: utf-8 -*-
"""
How to generate barcode in Python, set columns and rows,
and save as PNG using Aspose.BarCode.
"""

from aspose.barcode import BarCodeGenerator, EncodeTypes, BarCodeImageFormat
import os

def main():
    # Ensure the output directory exists
    out_dir = "output"
    os.makedirs(out_dir, exist_ok=True)

    # Step 1: create the generator (how to generate barcode)
    generator = BarCodeGenerator(
        EncodeTypes.DatabarExpandedStacked,
        "Databar Expanded Stacked long"
    )

    # Step 2: configure layout (how to set columns, how to set rows)
    generator.parameters.barcode.data_bar.columns = 4  # set 4 columns
    generator.parameters.barcode.data_bar.rows = 3     # set 3 rows

    # Step 3: save as PNG (barcode generator python)
    output_file = os.path.join(out_dir, "DatabarExpandedStacked_4x3.png")
    generator.save(output_file, BarCodeImageFormat.Png)

    print(f"Barcode generated and saved to: {output_file}")

if __name__ == "__main__":
    main()
```

Eseguendo lo script si genera il file PNG descritto in precedenza. Puoi modificare i valori `columns` e `rows` per sperimentare diverse dimensioni della matrice.

## Varianti comuni e casi limite

| Situazione | Cosa cambiare | Perché |
|------------|----------------|--------|
| **Simboli diversi** | Sostituire `EncodeTypes.DatabarExpandedStacked` con `EncodeTypes.QR` o `EncodeTypes.Code128`. | Consente di generare codici QR, Code‑128, ecc., usando lo stesso modello di generatore. |
| **Testo dinamico** | Passare una variabile invece della stringa codificata. | Utile quando si codificano numeri d'ordine, URL o ID utente. |
| **Colori personalizzati** | Usare `generator.parameters.barcode.back_color = Color.White` e `generator.parameters.barcode.fore_color = Color.Blue`. | Migliora l'integrazione visiva con le linee guida del brand. |
| **Gestione degli errori** | Avvolgere il blocco di generazione in `try/except` per catturare `ValueError` per numeri di colonna/riga non validi. | Previene crash quando l'input dell'utente è fuori intervallo. |

## Consigli per l'uso in produzione

1. **Convalida l'input** – non fidarti mai dei dati esterni per `columns` e `rows`. Assicurati che rientrino nell'intervallo consentito.  
2. **Cache delle immagini generate** – se lo stesso codice a barre viene richiesto più volte, memorizza il PNG su disco o in memoria per evitare ricalcoli.  
3. **Sicurezza dei thread** – le istanze di `BarcodeGenerator` non sono thread‑safe. Crea una nuova istanza per ogni richiesta in un servizio web.  
4. **Prestazioni** – il rendering di un codice a barre richiede ~10‑30 ms su una CPU moderna. Per l'elaborazione batch, considera di riutilizzare un singolo generatore e aggiornare solo la proprietà `text`.  

## Conclusione

Ora sai **come generare un codice a barre** in Python, come **impostare le colonne**, come **impostare le righe** e come salvare il risultato con una libreria **barcode generator python**. Lo script completo dimostra il flusso end‑to‑end—dall'installazione del pacchetto alla produzione di un file PNG pronto per la scansione.

Successivamente, esplora argomenti correlati come **come generare codici QR in Python**, **come incorporare codici a barre in report PDF**, o **come creare codici a barre al volo in un'API Flask**. Ognuno di questi si basa sugli stessi passaggi fondamentali trattati qui, così potrai estendere la soluzione con sicurezza.

Buon coding, e che le tue scansioni siano sempre prive di errori!

## Cosa dovresti imparare dopo?

I seguenti tutorial coprono argomenti strettamente correlati che si basano sulle tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi e funzionanti con spiegazioni passo‑passo per aiutarti a padroneggiare funzionalità API aggiuntive ed esplorare approcci di implementazione alternativi nei tuoi progetti.

- [Come generare immagini di codici a barre in Python usando Aspose.BarCode](/barcode/english/python-java/general/how-to-generate-barcode-images-in-python-using-aspose-barcod/)
- [Come salvare PNG da un esempio di generatore di codici a barre in Python](/barcode/english/python-java/general/how-to-save-png-from-a-barcode-generator-example-in-python/)
- [Come generare un'immagine QR Code in Python con Aspose.Barcode – Guida completa](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}