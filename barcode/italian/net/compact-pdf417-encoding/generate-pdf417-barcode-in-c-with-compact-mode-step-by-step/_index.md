---
category: barcode
date: 2026-12-30
description: Genera rapidamente un codice a barre PDF417 in C#. Scopri come abilitare
  la modalità compatta, impostare il numero di colonne e salvare il risultato come
  immagine PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- generate PDF417 barcode in C#
- PDF417 column count
- compact mode PDF417
- Aspose.BarCode C#
- barcode image format PNG
language: it
lastmod: 2026-12-30
og_description: Genera codice a barre PDF417 in C# usando Aspose.BarCode. Questa guida
  mostra come abilitare la modalità compatta, impostare le colonne e produrre un'immagine
  PNG.
og_image_alt: Compact PDF417 barcode rendered as a PNG image
og_title: Genera codice a barre PDF417 in C# – tutorial modalità compatta
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Generate PDF417 barcode in C# quickly. Learn how to enable compact
    mode, set column count, and save the result as a PNG image.
  headline: Generate PDF417 barcode in C# with compact mode – step‑by‑step guide
  type: TechArticle
- description: Generate PDF417 barcode in C# quickly. Learn how to enable compact
    mode, set column count, and save the result as a PNG image.
  name: Generate PDF417 barcode in C# with compact mode – step‑by‑step guide
  steps:
  - name: '**Unicode characters not rendering** – Ensure the source string is encoded
      as UTF‑8. The `BarcodeGenerator` constructor handles this automatically, but
      if you read the text from a file, open it with `Encoding.UTF8`.'
    text: '**Unicode characters not rendering** – Ensure the source string is encoded
      as UTF‑8. The `BarcodeGenerator` constructor handles this automatically, but
      if you read the text from a file, open it with `Encoding.UTF8`.'
  - name: '**X‑dimension too small** – Values below `1` pixel can produce blurry output
      on high‑resolution printers. Stick to `1` px or higher.'
    text: '**X‑dimension too small** – Values below `1` pixel can produce blurry output
      on high‑resolution printers. Stick to `1` px or higher.'
  - name: '**Scanner incompatibility with compact mode** – Test with the actual hardware.
      If a scanner fails, set `Truncate = false` as a fallback.'
    text: '**Scanner incompatibility with compact mode** – Test with the actual hardware.
      If a scanner fails, set `Truncate = false` as a fallback.'
  - name: '**File‑path issues** – Use an absolute path or `Path.Combine(Environment.CurrentDirectory,
      "output.png")` to avoid permission errors.'
    text: '**File‑path issues** – Use an absolute path or `Path.Combine(Environment.CurrentDirectory,
      "output.png")` to avoid permission errors.'
  type: HowTo
tags:
- PDF417
- C#
- barcode
- image generation
title: Genera codice a barre PDF417 in C# con modalità compatta – guida passo passo
url: /it/net/compact-pdf417-encoding/generate-pdf417-barcode-in-c-with-compact-mode-step-by-step/
---

# Genera codice a barre PDF417 in C# con modalità compatta – guida passo‑passo

Se hai bisogno di **generare codice a barre PDF417 in C#**, questa guida ti accompagna passo passo attraverso una soluzione completa, pronta‑all‑uso. Vedrai come la libreria Aspose.BarCode crea un simbolo PDF417 compatto, personalizza la dimensione del modulo e salva il risultato come file PNG.

Generare un codice a barre PDF417 è comune quando devi codificare grandi quantità di dati per biglietti, carte d'imbarco o etichette di inventario. Alla fine di questo tutorial avrai un programma console autonomo che produce un’immagine di codice a barre PDF417 compatto con poche righe di codice.

## Cosa copre questo tutorial

* Installazione del pacchetto **Aspose.BarCode** NuGet.  
* Configurazione della X‑dimension (dimensione del modulo) e del numero di colonne.  
* Attivazione della modalità compatta troncando il simbolo.  
* Salvataggio del codice a barre come immagine PNG e verifica dell’output.  

**Prerequisiti**: .NET 6+ SDK, un IDE compatibile C# (Visual Studio, VS Code, Rider) e una connessione internet per installare il pacchetto NuGet. Non è necessaria alcuna esperienza pregressa con i codici a barre.

## Passo 1: Installa la libreria Aspose.BarCode

Apri un terminale nella cartella del tuo progetto ed esegui:

```bash
dotnet add package Aspose.BarCode
```

Il pacchetto `Aspose.BarCode` fornisce `BarcodeGenerator`, `EncodeTypes` e l’enum `BarCodeImageFormat` usati nell’esempio.

## Passo 2: Crea lo scheletro di un’applicazione console

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

namespace Pdf417Demo
{
    class Program
    {
        static void Main(string[] args)
        {
            GeneratePdf417();
        }

        /// <summary>
        /// Generates a compact PDF417 barcode and saves it as a PNG file.
        /// </summary>
        private static void GeneratePdf417()
        {
            // -----------------------------------------------------------------
            // Step 3: Initialise the generator with PDF417 and the payload text
            // -----------------------------------------------------------------
            var generator = new BarcodeGenerator(EncodeTypes.Pdf417, "Åspóse.Barcóde©");

            // -----------------------------------------------------------------
            // Step 4: Set the module size (X‑dimension) in pixels
            // -----------------------------------------------------------------
            generator.Parameters.Barcode.XDimension.Pixels = 2;   // 2 px per module

            // -----------------------------------------------------------------
            // Step 5: Define the column count for the PDF417 symbol
            // -----------------------------------------------------------------
            generator.Parameters.Barcode.Pdf417.Columns = 3;      // fewer columns → narrower barcode

            // -----------------------------------------------------------------
            // Step 6: Activate compact mode by truncating empty rows
            // -----------------------------------------------------------------
            generator.Parameters.Barcode.Pdf417.Truncate = true;

            // -----------------------------------------------------------------
            // Step 7: Save the generated barcode as a PNG image
            // -----------------------------------------------------------------
            string outputPath = "CompactPdf417.png";
            generator.Save(outputPath, BarCodeImageFormat.Png);

            Console.WriteLine($"PDF417 barcode saved to {outputPath}");
        }
    }
}
```

### Perché ogni riga è importante

* **Inizializza il generatore** – `EncodeTypes.Pdf417` seleziona la simbologia PDF417. Il testo di esempio dimostra il supporto Unicode; PDF417 può codificare qualsiasi set di caratteri a 8 bit.  
* **X‑dimension** – Controlla la dimensione fisica di ogni modulo (il più piccolo quadrato nero o bianco). Un valore di `2` pixel produce un’immagine nitida adatta alla maggior parte degli schermi.  
* **Columns** – Regola la larghezza del codice a barre. Meno colonne rendono il simbolo più stretto ma aumentano il numero di righe.  
* **Modalità compatta** – Impostare `Truncate = true` rimuove le righe di riempimento inutili, producendo un simbolo più compatto.  
* **Save** – Il metodo `Save` scrive l’immagine su disco. `BarCodeImageFormat.Png` fornisce compressione lossless, ideale per ulteriori elaborazioni o stampe.

## Impostazioni PDF417 aggiuntive che potresti trovare utili

| Impostazione | Descrizione | Valore tipico |
|--------------|-------------|---------------|
| `generator.Parameters.Barcode.Pdf417.Rows` | Numero massimo di righe; `0` lascia che la libreria calcoli automaticamente. | `0` |
| `generator.Parameters.Barcode.Pdf417.ErrorLevel` | Livello di correzione errori (0‑8). Valori più alti aumentano la ridondanza. | `2` |
| `generator.Parameters.Barcode.Pdf417.SecurityLevel` | Numero di parole di correzione errori. | `2` |
| `generator.Parameters.Barcode.Pdf417.Margin` | Margine bianco attorno al codice a barre (pixel). | `10` |

Sperimenta con questi valori per soddisfare requisiti specifici di scanner o vincoli visivi.

## Come funziona la modalità compatta – approfondimento

La modalità compatta funziona **troncando** il simbolo dopo l’ultima riga di dati. La libreria determina il numero minimo di righe necessario per memorizzare il tuo payload e scarta le righe di riempimento vuote. Questo riduce l’altezza complessiva, utile soprattutto per il ticketing mobile dove lo spazio sullo schermo è limitato.

> **Consiglio professionale:** Quando abiliti `Truncate`, testa sempre il codice a barre con lo scanner di destinazione. Alcuni scanner legacy si aspettano il simbolo a dimensione piena e potrebbero rifiutare le versioni troncate. Gli scanner moderni, invece, gestiscono PDF417 compatto senza problemi.

## Calcolo dinamico del numero di colonne

Se ti serve un codice a barre che si adatti a una larghezza specifica, calcola il numero di colonne in base alla dimensione del modulo desiderata:

```csharp
int targetWidthInPixels = 300; // Approx. 2 inches at 150 dpi
int moduleSize = 2;            // Must match XDimension.Pixels
int columns = targetWidthInPixels / moduleSize;
generator.Parameters.Barcode.Pdf417.Columns = Math.Max(1, columns);
```

Regolare il numero di colonne a runtime ti consente di generare codici a barre che si adattano a diverse dimensioni di etichette o componenti UI.

## Output previsto

L’esecuzione del programma crea un file chiamato **CompactPdf417.png** nella cartella del progetto. L’immagine è simile all’illustrazione qui sotto:

![Compact PDF417 barcode rendered as a PNG image](https://example.com/placeholder.png){: .center-image alt="Codice a barre PDF417 compatto renderizzato come immagine PNG"}

Il codice a barre contiene la stringa Unicode `"Åspóse.Barcóde©"` ed è renderizzato in modalità compatta, quindi occupa meno righe rispetto a un simbolo PDF417 standard.

## Problemi comuni e come evitarli

1. **Caratteri Unicode non visualizzati** – Assicurati che la stringa di origine sia codificata in UTF‑8. Il costruttore `BarcodeGenerator` gestisce questo automaticamente, ma se leggi il testo da un file, aprilo con `Encoding.UTF8`.  
2. **X‑dimension troppo piccola** – Valori inferiori a `1` pixel possono produrre output sfocato su stampanti ad alta risoluzione. Mantieni `1` px o più.  
3. **Incompatibilità dello scanner con la modalità compatta** – Testa con l’hardware reale. Se uno scanner fallisce, imposta `Truncate = false` come fallback.  
4. **Problemi di percorso file** – Usa un percorso assoluto o `Path.Combine(Environment.CurrentDirectory, "output.png")` per evitare errori di permessi.

## Riepilogo del codice sorgente completo



## Cosa dovresti imparare dopo?

I tutorial seguenti trattano argomenti strettamente correlati che approfondiscono le tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi con spiegazioni passo‑passo per aiutarti a padroneggiare funzionalità API aggiuntive ed esplorare approcci di implementazione alternativi nei tuoi progetti.

- [Generate PDF417 Barcodes with Aspose.BarCode for .NET – Compact PDF417 Encoding](/barcode/english/net/compact-pdf417-encoding/)
- [Generate PDF417 barcode as PNG in C# – step‑by‑step guide](/barcode/english/net/compact-pdf417-encoding/generate-pdf417-barcode-as-png-in-c-step-by-step-guide/)
- [How to generate micro pdf417 barcode in C# – step‑by‑step guide](/barcode/english/net/compact-pdf417-encoding/how-to-generate-micro-pdf417-barcode-in-c-step-by-step-guide/)