---
category: general
date: 2026-12-22
description: Impara a leggere i codici a barre da un'immagine in C# usando un esempio
  completo di lettore di codici a barre che gestisce i campi Macro PDF417.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- read barcodes from image
- c# barcode reader example
- macro pdf417 decoding
- barcode processing C#
- Aspose.BarCode tutorial
language: it
lastmod: 2026-12-22
og_description: Leggi i codici a barre da un'immagine con C# usando un esempio completo
  di lettore di codici a barre. Segui la guida passo‑passo per decodificare Macro
  PDF417 e accedere ai campi estesi.
og_image_alt: Screenshot showing C# console output after reading barcodes from an
  image
og_title: Leggi i codici a barre da un'immagine in C# – esempio completo di lettore
  di codici a barre
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Learn how to read barcodes from image in C# using a complete barcode
    reader example that handles Macro PDF417 fields.
  headline: How to read barcodes from image with a C# barcode reader example
  type: TechArticle
tags:
- barcode
- C#
- image processing
title: Come leggere i codici a barre da un'immagine con un esempio di lettore di codici
  a barre in C#
url: /it/net/one-dimensional-barcode-types/how-to-read-barcodes-from-image-with-a-c-barcode-reader-exam/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Come leggere i codici a barre da un'immagine con un esempio di lettore di codici a barre C#

Se hai bisogno di **leggere i codici a barre da un'immagine** in un'applicazione .NET, questa guida ti mostra un esempio pronto all'uso di un lettore di codici a barre C#. Alla fine del tutorial avrai un programma console che decodifica un codice Macro PDF417, stampa i dati di base e estrae i campi estesi Macro PDF417.

La lettura di codici a barre da immagine è una necessità comune per sistemi di inventario, digitalizzazione di documenti e app di scansione mobile. L'approccio dimostrato qui funziona con qualsiasi file immagine supportato dalla libreria di codici a barre e può essere adattato ad altre simbologie di codici a barre.

## Prerequisiti

Prima di iniziare, assicurati di avere:

* .NET 6 SDK o versioni successive installate (il codice si compila anche con .NET Framework 4.7.2+)
* Un ambiente di sviluppo C# come Visual Studio 2022, Visual Studio Code o Rider
* Il pacchetto NuGet **Aspose.BarCode for .NET** (fornisce le classi `BarCodeReader`, `DecodeType` e `BarCodeResult`)
* Un file immagine che contenga un codice Macro PDF417 (ad es., `MacroPdf417.png`)

Aggiungi la libreria al tuo progetto con il seguente comando:

```bash
dotnet add package Aspose.BarCode
```

## Leggere i codici a barre da immagine – configurare il lettore

Crea un nuovo progetto console e aggiungi il riferimento alla libreria di codici a barre.

```bash
dotnet new console -n BarcodeReaderDemo
cd BarcodeReaderDemo
dotnet add package Aspose.BarCode
```

Apri `Program.cs` e aggiungi le direttive `using` necessarie:

```csharp
using System;
using Aspose.BarCode.BarCodeRecognition;
```

Questi namespace espongono le classi `BarCodeReader`, `DecodeType` e i risultati che utilizzerai.

## Passo 1: Inizializzare il lettore di codici a barre C# per un'immagine Macro PDF417

Crea un'istanza di `BarCodeReader` che punti al file immagine e indichi alla libreria quale simbologia cercare.

```csharp
// Path to the image that contains the Macro PDF417 barcode
const string imagePath = @"YOUR_DIRECTORY\MacroPdf417.png";

// Create a barcode reader configured for Macro PDF417
using (BarCodeReader macroReader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
{
    // The reader is ready – proceed to decode the image
}
```

*Perché questo è importante*: Specificare `DecodeType.MacroPdf417` limita la scansione al formato Macro PDF417, migliorando le prestazioni ed evitando falsi positivi da altri tipi di codici a barre.

## Passo 2: Decodificare tutti i codici a barre presenti nell'immagine

Un'immagine può contenere più simboli Macro PDF417. Itera sulla collezione restituita da `ReadBarCodes()` per gestire ciascuno di essi.

```csharp
// Decode every barcode found in the image
foreach (BarCodeResult barcode in macroReader.ReadBarCodes())
{
    // Process each barcode instance
}
```

`ReadBarCodes()` restituisce un `IEnumerable<BarCodeResult>` che puoi enumerare in sicurezza all'interno del blocco `using`.

## Passo 3: Stampare le informazioni di base del codice a barre

All'interno del ciclo, stampa i campi più comuni: il nome del tipo e il testo decodificato.

```csharp
Console.WriteLine($"CodeType: {barcode.CodeTypeName}");
Console.WriteLine($"CodeText: {barcode.CodeText}");
```

`CodeTypeName` indica la simbologia esatta (ad es., “MacroPdf417”), mentre `CodeText` contiene i dati grezzi codificati nel codice a barre.

## Passo 4: Accedere ai campi estesi specifici di Macro PDF417

Macro PDF417 aggiunge metadati che aiutano a ricostruire documenti multi‑segmento. L'SDK Aspose.BarCode espone questi campi tramite la proprietà `Extended.Pdf417`.

```csharp
Console.WriteLine($"MacroPdf417FileID: {barcode.Extended.Pdf417.MacroPdf417FileID}");
Console.WriteLine($"MacroPdf417SegmentID: {barcode.Extended.Pdf417.MacroPdf417SegmentID}");
Console.WriteLine($"MacroPdf417SegmentCount: {barcode.Extended.Pdf417.MacroPdf417SegmentCount}");
Console.WriteLine($"MacroPdf417FileName: {barcode.Extended.Pdf417.MacroPdf417FileName}");
```

*Perché questi campi sono utili*  

* **MacroPdf417FileID** identifica in modo univoco il file logico tra tutti i segmenti.  
* **MacroPdf417SegmentID** indica il numero di sequenza del segmento corrente.  
* **MacroPdf417SegmentCount** rivela quanti segmenti appartengono al file.  
* **MacroPdf417FileName** memorizza il nome file originale, che può essere usato per la ricostruzione.

## Esempio completo eseguibile

Di seguito il file `Program.cs` completo che combina tutti i passaggi. Sostituisci `YOUR_DIRECTORY` con il percorso reale della tua immagine.

```csharp
using System;
using Aspose.BarCode.BarCodeRecognition;

namespace BarcodeReaderDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // Path to the image that contains the Macro PDF417 barcode
            const string imagePath = @"YOUR_DIRECTORY\MacroPdf417.png";

            // Create a barcode reader configured for Macro PDF417
            using (BarCodeReader macroReader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
            {
                // Decode every barcode found in the image
                foreach (BarCodeResult barcode in macroReader.ReadBarCodes())
                {
                    // Basic information
                    Console.WriteLine($"CodeType: {barcode.CodeTypeName}");
                    Console.WriteLine($"CodeText: {barcode.CodeText}");

                    // Extended Macro PDF417 fields
                    Console.WriteLine($"MacroPdf417FileID: {barcode.Extended.Pdf417.MacroPdf417FileID}");
                    Console.WriteLine($"MacroPdf417SegmentID: {barcode.Extended.Pdf417.MacroPdf417SegmentID}");
                    Console.WriteLine($"MacroPdf417SegmentCount: {barcode.Extended.Pdf417.MacroPdf417SegmentCount}");
                    Console.WriteLine($"MacroPdf417FileName: {barcode.Extended.Pdf417.MacroPdf417FileName}");


## Cosa dovresti imparare dopo?

I tutorial seguenti trattano argomenti strettamente correlati che si basano sulle tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi e funzionanti con spiegazioni passo passo per aiutarti a padroneggiare funzionalità aggiuntive dell'API ed esplorare approcci di implementazione alternativi nei tuoi progetti.

- [tutorial lettore di codici a barre c# – leggi codici a barre Macro PDF417 passo passo usando GroupDocs.Barcode](/barcode/english/net/compact-pdf417-encoding/c-barcode-reader-tutorial-read-macro-pdf417-barcodes-step-by/)
- [Come leggere un codice macro PDF417 in C# con Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-read-macro-pdf417-barcode-in-c-with-aspose-barcode/)
- [Come decodificare codici PDF417 in C# e leggere l'immagine del codice a barre C#](/barcode/english/net/compact-pdf417-encoding/how-to-decode-pdf417-barcodes-in-c-and-read-barcode-image-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}