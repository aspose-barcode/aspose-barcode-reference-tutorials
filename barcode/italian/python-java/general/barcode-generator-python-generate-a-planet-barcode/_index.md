---
category: general
date: 2026-12-30
description: Il tutorial del generatore di codici a barre in Python mostra come generare
  un codice a barre Planet, creare barre vuote e salvare l'immagine del codice a barre
  in formato PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- barcode generator python
- how to generate planet barcode
- create planet barcode
- barcode image save
- how to create empty barcode
language: it
lastmod: 2026-12-30
og_description: Il generatore di codici a barre Python ti consente di generare un
  codice a barre Planet, configurare barre vuote e salvare l'immagine del codice a
  barre. Segui questo tutorial passo‑passo per padroneggiare la creazione di codici
  a barre in Python.
og_image_alt: barcode generator python example output showing empty Planet barcode
  PNG
og_title: Generatore di codici a barre Python – guida completa per creare un codice
  a barre Planet
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Barcode generator python tutorial shows how to generate a Planet barcode,
    create empty bars, and save the barcode image as PNG.
  headline: 'Barcode generator python: generate a Planet barcode'
  type: TechArticle
tags:
- barcode
- python
- imaging
title: 'Generatore di codici a barre Python: genera un codice a barre Planet'
url: /it/python-java/general/barcode-generator-python-generate-a-planet-barcode/
---

# Generatore di codici a barre python: genera un codice a barre Planet

Se hai bisogno di **generare un codice a barre Planet** dal codice Python, **barcode generator python** lo rende semplice. Questo tutorial mostra esattamente **come generare un codice a barre planet** con barre vuote e come **barcode image save** il risultato in un file PNG.

Imparerai a:

* Installa la libreria Aspose.BarCode per Python.
* Crea un **planet barcode** usando il generatore.
* Regola la larghezza delle barre e passa a barre vuote (non riempite).
* Salva l'immagine del codice a barre con il metodo **barcode image save**.
* Estendi l'esempio per diverse dimensioni, formati o dati personalizzati.

La guida presuppone conoscenze di base di Python e un ambiente di sviluppo funzionante (consigliato Python 3.8+).

---

## Prerequisiti

| Requisito | Perché è importante |
|-----------|----------------------|
| Python 3.8 o più recente | Il pacchetto Aspose.BarCode per Python è destinato a Python 3.8+. |
| `pip` (gestore pacchetti Python) | Necessario per installare la libreria di codici a barre. |
| Permesso di scrittura su una cartella dove verrà salvato il PNG | Il passaggio **barcode image save** scrive un file su disco. |

Se soddisfi questi requisiti, sei pronto per iniziare.

---

## Passo 1 – installa la libreria di codici a barre

Il modo più affidabile per ottenere **barcode generator python** è tramite PyPI. Esegui il seguente comando nel terminale:

```bash
pip install aspose-barcode
```

Il pacchetto `aspose-barcode` include la classe `BarcodeGenerator` usata in tutto questo tutorial. Dopo l'installazione, puoi importare i simboli necessari:

```python
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat
```

> **Consiglio:** Usa un ambiente virtuale (`python -m venv venv`) per mantenere le dipendenze isolate da altri progetti.

---

## Passo 2 – crea un codice a barre planet con barcode generator python

Ora che la libreria è disponibile, istanzia il generatore con il formato **planet barcode** e i dati che desideri codificare:

```python
# Step 2: Initialise a Planet barcode with the data "123456"
barcode_generator = BarcodeGenerator(EncodeTypes.Planet, "123456")
```

*`EncodeTypes.Planet`* indica al generatore di utilizzare la simbologia Planet, comunemente usata per i servizi postali. Il secondo argomento è la stringa di dati grezzi; puoi sostituire `"123456"` con qualsiasi stringa numerica che rispetti le specifiche di Planet.

---

## Passo 3 – come creare un codice a barre vuoto – configura barre vuote (non riempite)

Un tipico codice a barre Planet stampa barre solide, ma molti sistemi postali richiedono **empty bars** (barre non riempite). La riga seguente attiva quel comportamento:

```python
# Step 3: Configure the barcode to use empty (unfilled) bars
barcode_generator.parameters.barcode.filled_bars = False
```

Impostare `filled_bars` a `False` indica al renderer di disegnare solo i contorni di ogni barra, lasciando l'interno trasparente. Questo è il fulcro di **how to create empty barcode** nel formato Planet.

---

## Passo 4 – imposta la larghezza della barra (pixel) per una migliore leggibilità

Puoi controllare il peso visivo di ogni barra usando la proprietà `x_dimension`. Un valore di `4` pixel funziona bene per la maggior parte dei display:

```python
# Step 4: Set the width of each bar (in pixels)
barcode_generator.parameters.barcode.x_dimension.pixels = 4
```

Se hai bisogno di un aspetto più fine o più grossolano, regola il valore intero di conseguenza. Numeri più grandi producono barre più spesse, utile quando si stampa su stampanti a bassa risoluzione.

---

## Passo 5 – barcode image save – esporta il codice a barre in PNG

Infine, scrivi l'immagine generata su disco. Il metodo **barcode image save** accetta il percorso di destinazione e il formato immagine desiderato:

```python
# Step 5: Save the barcode image as a PNG file
output_path = "output/PostalPlanetEmptyBars.png"
barcode_generator.save(output_path, BarCodeImageFormat.PNG)
print(f"Barcode saved to {output_path}")
```

Assicurati che la directory `output` esista prima di eseguire lo script, altrimenti Python solleverà un `FileNotFoundError`. Puoi creare la cartella programmaticamente:

```python
import os
os.makedirs(os.path.dirname(output_path), exist_ok=True)
```

![esempio di output di barcode generator python che mostra un codice a barre Planet vuoto PNG](https://example.com/planet-empty.png "Codice a barre Planet vuoto generato da barcode generator python")

*Testo alternativo: esempio di output di barcode generator python che mostra un codice a barre Planet vuoto PNG.*

---

## Esempio completo funzionante

Mettendo tutto insieme, ecco uno script completo e eseguibile che dimostra **how to generate planet barcode**, **create planet barcode** con barre vuote e **barcode image save** il risultato:

```python
# full_example.py
import os
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

def generate_planet_barcode(data: str, output_file: str, bar_width: int = 4,
                            filled: bool = False) -> None:
    """
    Generates a Planet barcode with the given data and saves it as a PNG.

    Args:
        data: Numeric string to encode (e.g., "123456").
        output_file: Full path where the PNG will be stored.
        bar_width: Width of each bar in pixels (default 4).
        filled: When False, creates an empty (unfilled) barcode.
    """
    # Initialise the generator with Planet symbology
    generator = BarcodeGenerator(EncodeTypes.Planet, data)

    # Configure bar width
    generator.parameters.barcode.x_dimension.pixels = bar_width

    # Choose filled or empty bars
    generator.parameters.barcode.filled_bars = filled

    # Ensure the output directory exists
    os.makedirs(os.path.dirname(output_file), exist_ok=True)

    # Save the image as PNG
    generator.save(output_file, BarCodeImageFormat.PNG)
    print(f"Barcode saved to {output_file}")

if __name__ == "__main__":
    # Example usage
    generate_planet_barcode(
        data="123456",
        output_file="output/PostalPlanetEmptyBars.png",
        bar_width=4,
        filled=False  # This creates an empty barcode
    )
```

Eseguendo `python full_example.py` si crea `output/PostalPlanetEmptyBars.png`. Apri il file con qualsiasi visualizzatore di immagini per verificare che il codice a barre sia renderizzato correttamente.

---

## Domande comuni e gestione dei casi limite

| Domanda | Risposta |
|----------|----------|
| **Posso generare un codice a barre Planet pieno?** | Imposta `filled=True` (o ometti la riga) per usare barre solide. |
| **Quali formati sono supportati per `barcode image save`?** | Aspose.BarCode supporta PNG, JPEG, BMP, GIF, TIFF e SVG. Cambia `BarCodeImageFormat.PNG` con un altro valore enum. |
| **Cosa succede se i miei dati contengono caratteri non numerici?** | Il codice a barre Planet accetta solo dati numerici. L'inserimento di lettere genererà un errore di validazione. |
| **Come modifico la dimensione dell'immagine senza influire sulla larghezza della barra?** | Regola le proprietà `generator.parameters.image.width` e `height`; le barre si scaleranno proporzionalmente. |
| **C'è un modo per aggiungere una didascalia leggibile dall'uomo?** | Usa `generator.parameters.caption.visible = True` e imposta `generator.parameters.caption.text = "Your text"` prima di salvare. |

---

## Consigli per l'uso in produzione

* **Cache the generator** se hai bisogno di creare molti codici a barre con le stesse impostazioni; riutilizzare l'istanza riduce l'overhead.
* **Validate input** prima di chiamare `generate_planet_barcode` per evitare eccezioni a runtime.
* **Batch processing**: cicla su una lista di stringhe di dati e scrivi ogni PNG in un file con nome univoco.
* **Performance**: For large batches, consider

## Cosa dovresti imparare dopo?

I seguenti tutorial coprono argomenti strettamente correlati che si basano sulle tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi e funzionanti con spiegazioni passo passo per aiutarti a padroneggiare ulteriori funzionalità dell'API ed esplorare approcci di implementazione alternativi nei tuoi progetti.

- [Tutorial completo del generatore di codici a barre per creare un codice a barre Planet in Python](/barcode/english/python-java/general/complete-barcode-generator-tutorial-for-creating-a-planet-ba/)
- [Come salvare PNG da un esempio di generatore di codici a barre in Python](/barcode/english/python-java/general/how-to-save-png-from-a-barcode-generator-example-in-python/)
- [Come creare un codice a barre con testo usando il formato Planet in Python](/barcode/english/python-java/general/how-to-create-barcode-with-text-using-the-planet-format-in-p/)