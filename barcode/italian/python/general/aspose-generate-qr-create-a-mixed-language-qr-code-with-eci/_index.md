---
category: general
date: 2026-12-03
description: Aspose genera codici QR con supporto ECI in Python – scopri come aggiungere
  ECI e creare un codice a barre QR da una stringa contenente testo in più lingue.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- aspose generate qr
- how to add eci
- qr barcode from string
- qr code with eci
- mixed language qr
language: it
lastmod: 2026-12-03
og_description: Aspose genera codici QR con ECI in Python. Questa guida mostra come
  aggiungere ECI, creare un codice a barre QR da una stringa e gestire dati multilingue.
og_image_alt: QR code generated with Aspose showing mixed language text and ECI
og_title: Aspose genera QR – QR multilingua con ECI in Python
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
title: 'Aspose genera QR: crea un codice QR multilingua con ECI in Python'
url: /it/python/general/aspose-generate-qr-create-a-mixed-language-qr-code-with-eci/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose generate QR: crea un codice QR multilingua con ECI in Python

Se hai bisogno di **aspose generate qr** immagini che contengono più di una lingua, questa guida ti mostra come farlo in poche righe di Python. Imparerai come aggiungere segmenti ECI (Extended Channel Identifier), combinare testo semplice e codificato, e infine generare un QR barcode da stringa che visualizza sia caratteri inglesi che russi.

Generare codici QR con dati multilingua è una necessità comune per etichette di spedizione internazionali, materiale di marketing multilingue o qualsiasi applicazione che debba incorporare testo Unicode in un unico simbolo. Alla fine di questo tutorial avrai uno script completamente funzionante che crea un codice QR con supporto ECI, e comprenderai perché ogni passaggio è importante.

## Prerequisiti

- Python 3.8 o versioni successive installato.
- Una licenza attiva di **Aspose.BarCode for Python via .NET** (la valutazione gratuita è sufficiente per l'apprendimento).
- `pip install aspose.barcode` eseguito nel tuo ambiente virtuale.
- Familiarità di base con gli standard dei codici QR (opzionale ma utile).

> **Consiglio professionale:** Mantieni la tua versione di Aspose aggiornata; l'ultima release (a dicembre 2026) include correzioni di bug per la gestione di ECI.

## Passo 1: Importa gli spazi dei nomi Aspose richiesti

La prima cosa da fare quando **aspose generate qr** è importare le classi per la generazione di barcode. Importare solo ciò di cui hai bisogno mantiene lo script leggero.

```python
import aspose.barcode as barcode
from aspose.barcode.generation import ExtCodetextBuilder
```

- `aspose.barcode` fornisce la classe `BarcodeGenerator` che effettivamente rende il simbolo.
- `ExtCodetextBuilder` ti consente di costruire segmenti **qr code with eci**, essenziali per dati multilingua.

## Passo 2: Costruisci il codetext esteso

Un **qr barcode from string** può contenere testo semplice, testo codificato ECI, o una combinazione di entrambi. `ExtCodetextBuilder` astrae la sintassi di basso livello richiesta dalla specifica QR.

```python
# Create a builder instance
builder = ExtCodetextBuilder()

# Add a plain (un‑encoded) segment – the basic English data
builder.add_plain_codetext("HELLO")

# Add an ECI segment for UTF‑8 (ECI value 26) and the Russian greeting
builder.add_eci_codetext(26, " – Привет")
```

### Perché usare `add_eci_codetext`?

Il passaggio **how to add eci** è cruciale perché i codici QR usano di default la codifica ISO‑8859‑1. Specificando ECI 26 indichi al decoder che i byte successivi sono UTF‑8, permettendo a caratteri come “Привет” di essere interpretati correttamente. Saltare questo passaggio produrrebbe output illeggibile sulla maggior parte degli scanner.

## Passo 3: Recupera il codetext esteso combinato

Una volta che il builder ha sia il segmento semplice che quello ECI, estrai una singola stringa che il generatore può consumare.

```python
extended_text = builder.get_extended_codetext()
print("Extended codetext:", extended_text)
```

Il valore stampato appare simile a:

```
Extended codetext: HELLO[ECI26] – Привет
```

La parte tra parentesi quadre è la rappresentazione interna del segmento ECI; non dovrai più manipolarla manualmente.

## Passo 4: Genera il QR barcode usando Aspose

Ora che hai il **qr barcode from string**, passalo a `BarcodeGenerator`. Specifica anche il tipo di codifica (`QR`) e opzionalmente imposta le dimensioni dell'immagine o il livello di correzione degli errori.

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

### Cosa fa il codice

- `EncodeTypes.QR` indica ad Aspose di usare la simbologia QR.
- `error_correction = H` massimizza la ridondanza, utile quando il QR contiene dati multilingua.
- Il metodo `save` scrive un file PNG che puoi aprire con qualsiasi visualizzatore di immagini.

## Passo 5: Verifica il risultato

Apri `qr_extended.png` con uno scanner per smartphone o un decoder QR online che supporta ECI (ad esempio la demo online di ZXing). Dovresti vedere:

```
HELLO – Привет
```

Sia la parola inglese **HELLO** sia il saluto russo **Привет** appaiono correttamente, confermando che il **qr code with eci** è stato generato con successo.

## Problemi comuni e come evitarli

| Problema | Causa | Soluzione |
|----------|-------|-----------|
| Testo russo illeggibile | Valore ECI mancante o errato | Usa `add_eci_codetext(26, ...)` per UTF‑8 |
| Lo scanner non legge il codice | Livello di correzione errori troppo basso | Imposta `error_correction` a `Q` o `H` |
| File non salvato | La directory non esiste | Crea la cartella di destinazione (`os.makedirs("output", exist_ok=True)`) prima di salvare |
| Errore di importazione Aspose | Versione del pacchetto errata | Aggiorna con `pip install --upgrade aspose.barcode` |

## Estendere l'esempio

Puoi aggiungere altri segmenti linguistici chiamando ripetutamente `add_eci_codetext`:

```python
builder.add_eci_codetext(26, " – こんにちは")   # Japanese Hiragana
builder.add_eci_codetext(26, " – 你好")        # Chinese Simplified
```

Ogni chiamata aggiunge un altro segmento ECI, permettendoti di creare un vero **mixed language qr** che contiene inglese, russo, giapponese e cinese in un unico simbolo.

## Script completo per copia‑incolla veloce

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

Esegui lo script con `python generate_qr.py`. L'immagine di output sarà nella cartella `output`.

## Conclusione

Ora sai come **aspose generate qr** codici che combinano segmenti semplici e codificati ECI, consentendo un **qr barcode from string** che contiene contenuti multilingua. Usando `ExtCodetextBuilder` e il metodo `add_eci_codetext`, puoi creare in modo affidabile un **qr code with eci** per qualsiasi testo Unicode necessario.

Successivamente, esplora altre funzionalità di Aspose come colori personalizzati, inserimento di loghi o generazione batch di codici QR da dati CSV. Questi argomenti estendono naturalmente i concetti trattati qui e ti permettono di costruire soluzioni barcode robuste e multilingue per ambienti di produzione.

---

## Cosa dovresti imparare dopo?

I tutorial seguenti coprono argomenti strettamente correlati che si basano sulle tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi e funzionanti con spiegazioni passo‑passo per aiutarti a padroneggiare funzionalità API aggiuntive ed esplorare approcci di implementazione alternativi nei tuoi progetti.

- [Come generare un'immagine di codice QR in Python con Aspose.Barcode – Guida completa](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)
- [use extcodetextbuilder aspose: Genera codici QR con testo ECI misto](/barcode/english/python/general/use-extcodetextbuilder-aspose-generate-qr-codes-with-mixed-e/)
- [Come generare un barcode con ECI usando Aspose.Barcode Python](/barcode/english/python/general/how-to-generate-barcode-with-eci-using-aspose-barcode-python/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}