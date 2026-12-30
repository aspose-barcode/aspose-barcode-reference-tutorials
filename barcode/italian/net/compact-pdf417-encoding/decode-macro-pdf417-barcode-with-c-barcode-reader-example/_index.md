---
category: general
date: 2026-12-30
description: Decodifica il codice a barre macro PDF417 utilizzando un esempio di lettore
  di codici a barre in C# che mostra come estrarre tutti i campi macro PDF417 da un'immagine.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- decode macro PDF417 barcode
- c# barcode reader example
- macro pdf417 extended properties
- read barcode in C#
- barcode decoding tutorial
language: it
lastmod: 2026-12-30
og_description: Decodifica il codice a barre macro PDF417 con un esempio di lettore
  di codici a barre in C#. Segui la guida passo‑passo per leggere tutti i metadati
  macro PDF417 da un’immagine.
og_image_alt: Diagram showing decode macro PDF417 barcode process in C#
og_title: Decodifica il codice a barre macro PDF417 con C# – esempio completo di lettore
schemas:
- author: GroupDocs
  dateModified: '2026-12-30'
  description: Decode macro PDF417 barcode using a C# barcode reader example that
    shows how to extract all Macro PDF417 fields from an image.
  headline: Decode macro PDF417 barcode with C# barcode reader example
  type: TechArticle
tags:
- barcode
- C#
- PDF417
title: Decodifica il codice a barre macro PDF417 con esempio di lettore di codici
  a barre C#
url: /it/net/compact-pdf417-encoding/decode-macro-pdf417-barcode-with-c-barcode-reader-example/
---

# Decodifica il codice a barre macro PDF417 con esempio di lettore di codici a barre C#

Se hai bisogno di **decodificare il codice a barre macro PDF417** in un'applicazione .NET, questo tutorial ti mostra un esempio completo e pronto all'uso di lettore di codici a barre C#. Vedrai come configurare il lettore, iterare sui simboli rilevati e recuperare ogni proprietà estesa di Macro PDF417 come ID file, ID segmento, checksum e timestamp.

La lettura dei dati macro‑PDF417 è comune quando si scansionano etichette di spedizione, carte d'imbarco o qualsiasi documento che suddivide un carico utile grande in più simboli. Questa guida copre l'intero flusso di lavoro così potrai integrare la soluzione in un sistema point‑of‑sale, un'app di scansione mobile o un elaboratore batch back‑office.

![Processo di decodifica del codice a barre macro PDF417 in C#](placeholder.png "Processo di decodifica del codice a barre macro PDF417 in C#")

## Prerequisiti

* .NET 6.0 SDK o successivo (il codice funziona anche con .NET Framework 4.7+)
* Un IDE C# (Visual Studio, Rider o VS Code con l'estensione C#)
* Il pacchetto NuGet **GroupDocs.Barcode**, che fornisce `BarCodeReader`, `DecodeType` e il gruppo di proprietà `Extended.Pdf417`
* Un file immagine che contiene un codice a barre Macro PDF417 (l'esempio utilizza `ExtPDF417Meta.png`)

> **Consiglio professionale:** Se non hai un'immagine di esempio, generane una con un generatore online gratuito di Macro PDF417 e salvala come PNG.

## Passo 1: Installa la libreria di codici a barre

Apri un terminale nella cartella del progetto ed esegui:

```bash
dotnet add package GroupDocs.Barcode
```

## Passo 2: Crea un nuovo progetto console

```bash
dotnet new console -n MacroPdf417Demo
cd MacroPdf417Demo
```

## Passo 3: Aggiungi il percorso dell'immagine e inizializza il lettore

```csharp
using System;
using GroupDocs.Barcode;
using GroupDocs.Barcode.Enums;

class Program
{
    static void Main()
    {
        // Define the path to the image that contains a Macro PDF417 barcode
        string imagePath = "YOUR_DIRECTORY/ExtPDF417Meta.png";

        // Create a BarCodeReader for the image, specifying the MacroPdf417 decode type
        using (BarCodeReader reader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
        {
            // Iterate through all detected barcodes in the image
            foreach (BarCodeResult result in reader.ReadBarCodes())
            {
                // Basic barcode information
                Console.WriteLine($"Code type: {result.CodeTypeName}");
                Console.WriteLine($"Code text: {result.CodeText}");

                // Macro PDF417 specific extended properties
                Console.WriteLine($"Macro file ID: {result.Extended.Pdf417.MacroPdf417FileId}");
                Console.WriteLine($"Macro segment ID: {result.Extended.Pdf417.MacroPdf417SegmentId}");
                Console.WriteLine($"Macro segments count: {result.Extended.Pdf417.MacroPdf417SegmentsCount}");
                Console.WriteLine($"Macro file name: {result.Extended.Pdf417.MacroPdf417FileName}");
                Console.WriteLine($"Macro checksum: {result.Extended.Pdf417.MacroPdf417Checksum}");
                Console.WriteLine($"Macro file size: {result.Extended.Pdf417.MacroPdf417FileSize}");
                Console.WriteLine($"Macro timestamp: {result.Extended.Pdf417.MacroPdf417TimeStamp}");
                Console.WriteLine($"Macro addressee: {result.Extended.Pdf417.MacroPdf417Addressee}");
                Console.WriteLine($"Macro sender: {result.Extended.Pdf417.MacroPdf417Sender}");
                Console.WriteLine($"Macro terminator: {result.Extended.Pdf417.MacroPdf417Terminator}");
            }
        }
    }
}
```

### Perché funziona

* **`DecodeType.MacroPdf417`** indica alla libreria di cercare la variante macro, che contiene metadati aggiuntivi oltre al payload PDF417 standard.  
* **`result.Extended.Pdf417`** espone i campi aggiuntivi definiti dallo standard ISO/IEC 15438 per i simboli macro. Accedervi direttamente elimina la necessità di parsing manuale.

## Passo 4: Compila ed esegui l'esempio

```bash
dotnet run
```

Dovresti vedere un output simile al seguente (i valori dipendono dall'immagine di origine):

```
Code type: MacroPdf417
Code text: https://example.com/track?id=12345
Macro file ID: 42
Macro segment ID: 1
Macro segments count: 3
Macro file name: shipment_data.pdf
Macro checksum: 0x1A2B
Macro file size: 204800
Macro timestamp: 2023-04-12T08:45:00Z
Macro addressee: Warehouse A
Macro sender: Logistics Co.
Macro terminator: True
```

La console stampa sia il payload leggibile dall'uomo (`CodeText`) sia ogni **proprietà estesa Macro PDF417**. Ora puoi memorizzare questi valori in un database, convalidare il checksum o ricomporre i file divisi.

## Esempio di lettore di codici a barre C#: gestione di più simboli

In scenari reali un'unica immagine può contenere diversi simboli Macro PDF417 (ad esempio, un documento multipagina). Lo stesso ciclo `foreach` elabora già ogni simbolo, ma potresti volerli raggruppare per `MacroPdf417FileId` per ricostruire i dati originali.

```csharp
using System.Collections.Generic;
using System.Linq;

// Assume the reader has already been created as shown above
var segments = new SortedDictionary<int, BarCodeResult>();

foreach (BarCodeResult result in reader.ReadBarCodes())
{
    int fileId = result.Extended.Pdf417.MacroPdf417FileId;
    int segmentId = result.Extended.Pdf417.MacroPdf417SegmentId;
    // Store the result by its segment order
    segments[segmentId] = result;
}

// Reassemble the payload in correct order
string fullPayload = string.Concat(
    segments.OrderBy(kvp => kvp.Key)
            .Select(kvp => kvp.Value.CodeText));

Console.WriteLine($"Reassembled payload: {fullPayload}");
```

**Spiegazione**

* Il dizionario utilizza l'ID segmento come chiave, garantendo l'ordinamento corretto.  
* `OrderBy` assicura che i segmenti siano concatenati nella sequenza definita dalla specifica del codice a barre.  
* Questo modello è il modo consigliato per ricostruire un messaggio grande suddiviso su più simboli Macro PDF417.

## Problemi comuni e come evitarli

| Issue | Why it happens | Fix |
|-------|----------------|-----|
| **Nessun risultato restituito** | L'immagine è troppo sfocata o il `DecodeType` è impostato su `Pdf417` anziché `MacroPdf417`. | Assicurati di passare `DecodeType.MacroPdf417` e fornire un'immagine ad alta risoluzione (≥300 dpi). |
| **Le proprietà estese sono null** | La versione della libreria precede le estensioni specifiche per macro. | Aggiorna al pacchetto GroupDocs.Barcode più recente. |
| **Ordine dei segmenti errato** | Affidarsi all'ordine di `ReadBarCodes()` invece che all'ID segmento. | Usa l'ID segmento (`MacroPdf417SegmentId`) per ordinare, come mostrato sopra. |
| **Checksum non corrisponde** | Codice a barre corrotto o livello di correzione errori non corrispondente. | Convalida `MacroPdf417Checksum` rispetto a un checksum calcolato; se fallisce, richiedi un'immagine riscansionata. |

## Estendere l'esempio

Puoi combinare il lettore macro con altri tipi di decodifica in una singola chiamata:

```csharp
using (BarCodeReader reader = new BarCodeReader(
    imagePath,
    DecodeType.MacroPdf417 | DecodeType.QR | DecodeType.Code128))
{
    // The same loop now returns QR codes, Code128, and Macro PDF417 symbols.
}
```

Questo è utile quando un'etichetta combina un QR code per un rapido accesso URL e un blocco Macro PDF417 per dati di massa. Dimostra anche come puoi **leggere codici a barre in C#** su più simbologie senza creare lettori separati.

## Conclusione

## Cosa dovresti imparare dopo?

I seguenti tutorial coprono argomenti strettamente correlati che si basano sulle tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi e funzionanti con spiegazioni passo‑passo per aiutarti a padroneggiare ulteriori funzionalità dell'API ed esplorare approcci di implementazione alternativi nei tuoi progetti.

- [tutorial lettore di codici a barre c# – leggere codici Macro PDF417 passo passo usando GroupDocs.Barcode](/barcode/english/net/compact-pdf417-encoding/c-barcode-reader-tutorial-read-macro-pdf417-barcodes-step-by/)
- [Genera codice a barre C# con Macro PDF417 – esempio completo](/barcode/english/net/compact-pdf417-encoding/generate-barcode-c-with-macro-pdf417-full-example/)
- [Come leggere il codice a barre macro PDF417 in C# con Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-read-macro-pdf417-barcode-in-c-with-aspose-barcode/)