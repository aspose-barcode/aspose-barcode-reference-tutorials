---
category: general
date: 2026-11-30
description: Scopri come decodificare i codici a barre PDF417 in C# con Aspose.BarCode.
  Questa guida passo‑passo mostra anche come leggere le immagini dei codici a barre
  e leggere più codici a barre in modo efficiente.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to decode pdf417
- how to read barcode
- read multiple barcodes
language: it
lastmod: 2026-11-30
og_description: Come decodificare i codici a barre PDF417 in C# usando Aspose.BarCode.
  Segui questa guida per imparare a leggere le immagini dei codici a barre e a leggere
  più codici a barre in un unico passaggio.
og_image_alt: Screenshot showing how to decode PDF417 barcodes in C#
og_title: Come decodificare i codici a barre PDF417 in C# – guida rapida e completa
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Learn how to decode PDF417 barcodes in C# with Aspose.BarCode. This
    step‑by‑step guide also shows how to read barcode images and read multiple barcodes
    efficiently.
  headline: How to decode PDF417 barcodes in C# – complete guide
  type: TechArticle
- description: Learn how to decode PDF417 barcodes in C# with Aspose.BarCode. This
    step‑by‑step guide also shows how to read barcode images and read multiple barcodes
    efficiently.
  name: How to decode PDF417 barcodes in C# – complete guide
  steps:
  - name: Create a `BarCodeReader` for a Macro PDF417 image
    text: '```csharp using Aspose.BarCode; using Aspose.BarCode.ReadEngine;'
  - name: Read all barcodes found in the image
    text: Macro PDF417 can embed several segments into a single image, so you must
      iterate over the results.
  - name: Output basic information and Macro PDF417 metadata
    text: '```csharp foreach (BarCodeResult barcodeResult in barcodeReader.ReadBarCodes())
      { Console.WriteLine($"CodeType: {barcodeResult.CodeTypeName}"); Console.WriteLine($"CodeText:
      {barcodeResult.CodeText}");'
  - name: Handle edge cases and common pitfalls
    text: '| Situation | What to watch for | Recommended fix | |-----------|-------------------|-----------------|
      | **No barcode found** | `ReadBarCodes()` returns an empty collection. | Check
      `if (!barcodeReader.ReadBarCodes().Any())` and log a friendly message. | | **Corrupted
      segment** | Some fields (e.g.,'
  - name: Assemble the full program
    text: Below is the complete, self‑contained console application. Copy it into
      a new `.csproj` and run it; it will decode the PDF417 image and print every
      piece of metadata.
  - name: Example filter for
    text: ' ## What Should You Learn Next?


      The following tutorials cover closely related topics that build on the techniques
      demonstrated in this guide. Each resource includes complete working code examples
      with step-by-step explanations to help you master additional API features and
      explore alternative implementation approaches in your own projects.

      - [How to decode PDF417 and read multiple barcodes in C#](/barcode/english/net/compact-pdf417-encoding/read-multiple-barcodes-c-complete-guide-with-pdf417/)
      - [How to generate PDF417 barcodes in C# with Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcodes-in-c-with-aspose-barcode/)
      - [How to read macro PDF417 barcode in C# with Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-read-macro-pdf417-barcode-in-c-with-aspose-barcode/)

      {{< /blocks/products/pf/tutorial-page-section >}} {{< /blocks/products/pf/main-container
      >}} {{< /blocks/products/pf/main-wrap-class >}} {{< blocks/products/products-backtop-button
      >}}'
  type: HowTo
tags:
- barcode decoding
- PDF417
- C#
title: Come decodificare i codici a barre PDF417 in C# – guida completa
url: /it/net/compact-pdf417-encoding/how-to-decode-pdf417-barcodes-in-c-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Come decodificare i codici a barre PDF417 in C# – guida completa

Se devi sapere **come decodificare i codici a barre PDF417** in un'applicazione .NET, questo tutorial ti fornisce una soluzione pronta all'uso. Vedrai esattamente come leggere le immagini dei codici a barre, estrarre i metadati estesi Macro PDF417 e **leggere più codici a barre** dalla stessa immagine.

L'esempio utilizza la libreria Aspose.BarCode .NET, che supporta l'intera specifica PDF417, incluse le estensioni Macro PDF417 che trasportano informazioni a livello di file. Alla fine di questa guida potrai inserire il codice in qualsiasi progetto C# e iniziare a decodificare i codici PDF417 immediatamente.

## Prerequisiti

Prima di iniziare, assicurati di avere:

* .NET 6.0 o successivo (il codice funziona anche con .NET Framework 4.7+)
* Una versione recente del pacchetto NuGet **Aspose.BarCode for .NET**  
  ```bash
  dotnet add package Aspose.BarCode
  ```
* Un file immagine che contenga un codice a barre Macro PDF417 (ad esempio `ExtPDF417Meta.png`)
* Familiarità di base con le applicazioni console C#

Non sono richiesti SDK aggiuntivi né strumenti esterni.

## Come decodificare i codici a barre PDF417 – passo‑passo

Le sezioni seguenti illustrano ogni parte del processo. La parola chiave principale appare nel titolo per soddisfare la SEO, mentre le parole chiave secondarie sono integrate naturalmente nel testo.

### Passo 1: Creare un `BarCodeReader` per un'immagine Macro PDF417

```csharp
using Aspose.BarCode;
using Aspose.BarCode.ReadEngine;

// Specify the path to your barcode image and the decode type.
using (BarCodeReader barcodeReader = new BarCodeReader(
           "YOUR_DIRECTORY/ExtPDF417Meta.png",
           DecodeType.MacroPdf417))
{
    // The reader is now ready to scan the image.
}
```

**Perché questo passo è importante** – La classe `BarCodeReader` è il punto di ingresso per **come leggere i dati del codice a barre**. Passando `DecodeType.MacroPdf417` si indica al motore di cercare il formato PDF417 **e** le sue estensioni Macro, che trasportano metadati a livello di file come ID segmento e timestamp.

### Passo 2: Leggere tutti i codici a barre trovati nell'immagine

Macro PDF417 può incorporare diversi segmenti in una singola immagine, quindi è necessario iterare sui risultati.

```csharp
// Step 2: Read all barcodes found in the image
foreach (BarCodeResult barcodeResult in barcodeReader.ReadBarCodes())
{
    // Process each barcodeResult inside the loop.
}
```

**Come questo risponde a “leggere più codici a barre”** – `ReadBarCodes()` restituisce una collezione, non solo un risultato singolo. Questo è il modo consigliato per **leggere più codici a barre** quando appaiono insieme (ad esempio simboli PDF417 impilati).

### Passo 3: Stampare le informazioni di base e i metadati Macro PDF417

```csharp
foreach (BarCodeResult barcodeResult in barcodeReader.ReadBarCodes())
{
    Console.WriteLine($"CodeType: {barcodeResult.CodeTypeName}");
    Console.WriteLine($"CodeText: {barcodeResult.CodeText}");

    // Macro PDF417 specific fields
    Console.WriteLine($"MacroPdf417FileID: {barcodeResult.Extended.Pdf417.MacroPdf417FileID}");
    Console.WriteLine($"MacroPdf417SegmentID: {barcodeResult.Extended.Pdf417.MacroPdf417SegmentID}");
    Console.WriteLine($"MacroPdf417SegmentsCount: {barcodeResult.Extended.Pdf417.MacroPdf417SegmentsCount}");
    Console.WriteLine($"MacroPdf417FileName: {barcodeResult.Extended.Pdf417.MacroPdf417FileName}");
    Console.WriteLine($"MacroPdf417Checksum: {barcodeResult.Extended.Pdf417.MacroPdf417Checksum}");
    Console.WriteLine($"MacroPdf417FileSize: {barcodeResult.Extended.Pdf417.MacroPdf417FileSize}");
    Console.WriteLine($"MacroPdf417TimeStamp: {barcodeResult.Extended.Pdf417.MacroPdf417TimeStamp}");
    Console.WriteLine($"MacroPdf417Addressee: {barcodeResult.Extended.Pdf417.MacroPdf417Addressee}");
    Console.WriteLine($"MacroPdf417Sender: {barcodeResult.Extended.Pdf417.MacroPdf417Sender}");
    Console.WriteLine($"MacroPdf417Terminator: {barcodeResult.Extended.Pdf417.MacroPdf417Terminator}");
}
```

**Spiegazione** – Ogni `BarCodeResult` contiene i campi generici (`CodeTypeName`, `CodeText`) più un oggetto `Extended.Pdf417` che memorizza i metadati Macro PDF417. Queste proprietà ti permettono di ricostruire il file originale suddiviso in diversi segmenti PDF417.

#### Output console previsto

```
CodeType: MacroPdf417
CodeText: https://example.com/document.pdf
MacroPdf417FileID: 12345
MacroPdf417SegmentID: 1
MacroPdf417SegmentsCount: 3
MacroPdf417FileName: document.pdf
MacroPdf417Checksum: 0x1A2B
MacroPdf417FileSize: 254321
MacroPdf417TimeStamp: 2023-04-01T12:34:56Z
MacroPdf417Addressee: John Doe
MacroPdf417Sender: Acme Corp
MacroPdf417Terminator: True
```

Se l'immagine contiene tre segmenti, il ciclo stamperà tre blocchi simili, ognuno con un diverso `MacroPdf417SegmentID`.

### Passo 4: Gestire casi limite e problemi comuni

| Situazione | Cosa controllare | Correzione consigliata |
|------------|------------------|------------------------|
| **Nessun codice a barre trovato** | `ReadBarCodes()` restituisce una collezione vuota. | Verifica `if (!barcodeReader.ReadBarCodes().Any())` e registra un messaggio amichevole. |
| **Segmento corrotto** | Alcuni campi (es. `MacroPdf417Checksum`) possono essere `null`. | Proteggi ogni proprietà con l'operatore di coalescenza null (`?? "N/A"`). |
| **Immagini di grandi dimensioni** | La decodifica può essere più lenta su PNG ad alta risoluzione. | Ridimensiona l'immagine a una larghezza massima di 1500 px prima di passarla al lettore. |
| **Tipi di codice a barre multipli** | L'immagine potrebbe contenere anche codici QR. | Inizializza il lettore con `DecodeType.AllSupported` e filtra i risultati per `CodeTypeName`. |

Questi suggerimenti migliorano l'affidabilità quando implementi la logica **come leggere i codici a barre** in sistemi di produzione.

### Passo 5: Assemblare il programma completo

Di seguito trovi l'applicazione console completa e autonoma. Copiala in un nuovo `.csproj` ed eseguila; decodificherà l'immagine PDF417 e stamperà tutti i metadati.

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.ReadEngine;

class Program
{
    static void Main()
    {
        // Path to the image that contains one or more Macro PDF417 barcodes.
        const string imagePath = "YOUR_DIRECTORY/ExtPDF417Meta.png";

        // Initialise the reader for MacroPdf417.
        using (BarCodeReader barcodeReader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
        {
            var results = barcodeReader.ReadBarCodes();

            if (results.Count == 0)
            {
                Console.WriteLine("No PDF417 barcodes were detected in the image.");
                return;
            }

            // Iterate over each detected barcode – this is how you read multiple barcodes.
            foreach (BarCodeResult result in results)
            {
                Console.WriteLine($"CodeType: {result.CodeTypeName}");
                Console.WriteLine($"CodeText: {result.CodeText}");

                // Macro PDF417 metadata – may be null if the image lacks extensions.
                var pdf417 = result.Extended?.Pdf417;
                if (pdf417 != null)
                {
                    Console.WriteLine($"MacroPdf417FileID: {pdf417.MacroPdf417FileID ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417SegmentID: {pdf417.MacroPdf417SegmentID ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417SegmentsCount: {pdf417.MacroPdf417SegmentsCount ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417FileName: {pdf417.MacroPdf417FileName ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417Checksum: {pdf417.MacroPdf417Checksum ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417FileSize: {pdf417.MacroPdf417FileSize ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417TimeStamp: {pdf417.MacroPdf417TimeStamp ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417Addressee: {pdf417.MacroPdf417Addressee ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417Sender: {pdf417.MacroPdf417Sender ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417Terminator: {pdf417.MacroPdf417Terminator ?? "N/A"}");
                }
                else
                {
                    Console.WriteLine("Macro PDF417 metadata not available.");
                }

                Console.WriteLine(new string('-', 40));
            }
        }
    }
}
```

**Perché questo è l'approccio consigliato** – Il programma segue la sequenza esatta necessaria per **come decodificare PDF417**: crea il lettore, chiama `ReadBarCodes()`, itera sui risultati e accede in modo sicuro ai campi estesi. Tutte le direttive `using` richieste sono presenti e il codice si compila con un'unica dipendenza NuGet.

## Come leggere le immagini dei codici a barre in modo efficiente

Quando devi rilevare un solo tipo di codice a barre, sostituisci `DecodeType.MacroPdf417` con `DecodeType.Pdf417`. Se desideri uno scanner universale che scelga automaticamente il miglior algoritmo, usa `DecodeType.AllSupported`. Questa flessibilità ti consente di rispondere alla domanda più ampia **come leggere i codici a barre** in molti scenari senza modificare la logica di base.

## Leggere più codici a barre da una singola immagine

Il metodo `ReadBarCodes()` restituisce un `BarCodeResultCollection`. Anche se l'immagine contiene un solo simbolo PDF417, la collezione funziona comunque, il che significa che puoi sempre scrivere codice che **legge più codici a barre** senza condizioni aggiuntive. Per immagini che combinano simbologie diverse (es. PDF417 + QR), lo stesso ciclo restituirà ciascuna, e potrai filtrare per `result.CodeTypeName`.

### Esempio di filtro per

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}