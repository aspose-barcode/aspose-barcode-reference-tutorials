---
category: general
date: 2026-12-22
description: Come generare un'immagine di codice a barre usando Aspose.BarCode per
  .NET. Impara a creare un codice a barre PDF417 con campi MacroPdf417 e salvarlo
  come PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to generate barcode image
- how to create pdf417 barcode
- Aspose.BarCode C#
- MacroPdf417 example
- barcode image PNG
language: it
lastmod: 2026-12-22
og_description: Come generare un'immagine di codice a barre e creare un PNG MacroPdf417
  utilizzando Aspose.BarCode per .NET. Segui questo tutorial completo, passo dopo
  passo.
og_image_alt: Screenshot of a generated MacroPdf417 barcode image produced by Aspose.BarCode
  in C#
og_title: Come generare un'immagine di codice a barre con Aspose.BarCode – Guida C#
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: How to generate barcode image using Aspose.BarCode for .NET. Learn
    to create a PDF417 barcode with MacroPdf417 fields and save it as PNG.
  headline: How to generate barcode image with Aspose.BarCode in C#
  type: TechArticle
tags:
- barcode
- C#
- Aspose
- PDF417
title: Come generare un'immagine di codice a barre con Aspose.BarCode in C#
url: /it/net/compact-pdf417-encoding/how-to-generate-barcode-image-with-aspose-barcode-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Come generare un'immagine di codice a barre con Aspose.BarCode in C#

Se hai bisogno di **come generare un'immagine di codice a barre** per un flusso di lavoro di automazione documentale, questa guida ti mostra i passaggi esatti. Imparerai anche **come creare un codice a barre pdf417** conforme alla specifica MacroPdf417, il tutto con un unico programma C# autonomo.

Generare un'immagine di codice a barre è una necessità comune quando si realizzano etichette di spedizione, sistemi di inventario o documenti sicuri. Alla fine di questo tutorial avrai un'applicazione console eseguibile che produce un file PNG contenente un simbolo MacroPdf417 completamente configurato.

## Prerequisiti

Prima di iniziare, assicurati di avere:

* .NET 6.0 SDK o versioni successive installate  
* Visual Studio 2022 (o qualsiasi IDE che supporti .NET)  
* Una licenza attiva per **Aspose.BarCode for .NET** (una prova gratuita è sufficiente per lo sviluppo)

Aggiungi il pacchetto NuGet Aspose.BarCode al tuo progetto:

```bash
dotnet add package Aspose.BarCode
```

Il pacchetto fornisce la classe `BarcodeGenerator` utilizzata in tutto il tutorial.

## Panoramica di MacroPdf417

MacroPdf417 è un’estensione del codice a barre 2‑D PDF417 standard. Consente di suddividere un carico utile di grandi dimensioni in più simboli di codice a barre e di ricomporli successivamente. I campi macro che imposti—file ID, segment ID, conteggio totale dei segmenti, ecc.—permettono a uno scanner di riconoscere la relazione tra i simboli.

Aspose.BarCode espone questi campi tramite il gruppo di proprietà `Parameters.Barcode.Pdf417`, quindi devi solo assegnare i valori; la libreria gestisce la codifica e il calcolo del checksum.

## Passo 1: Come generare un'immagine di codice a barre – creare il generatore

Il primo passo è creare un'istanza di `BarcodeGenerator` per la simbologia **MacroPdf417** e fornire il testo da codificare. Il testo può contenere caratteri Unicode, che la libreria supporta nativamente.

```csharp
using Aspose.BarCode.Generation;
using Aspose.BarCode;

// Create a generator for MacroPdf417 with Unicode text
using (BarcodeGenerator generator = new BarcodeGenerator(EncodeTypes.MacroPdf417, "Åspóse.Barcóde©"))
{
    // The generator is now ready for further configuration
```

> **Perché è importante:** Istanziare il generatore con il corretto `EncodeTypes` indica al motore di trattare i dati come un simbolo MacroPdf417. La stringa Unicode dimostra che la libreria può gestire caratteri non‑ASCII senza passaggi aggiuntivi.

## Passo 2: Come generare un'immagine di codice a barre – definire l'aspetto di base

Un codice a barre leggibile richiede una dimensione del modulo e un numero di colonne appropriati. La proprietà `XDimension` controlla la larghezza di un singolo modulo (la barra o lo spazio più piccolo). Modificare `Columns` influisce sulla forma complessiva e sulla capacità di dati.

```csharp
    // Define basic appearance
    generator.Parameters.Barcode.XDimension = 2.0;   // width of a single module in points
    generator.Parameters.Barcode.Pdf417.Columns = 5; // number of columns in the symbol
```

> **Consiglio professionale:** Un `XDimension` di 2 punti funziona bene per PNG visualizzati su schermo. Aumenta il valore per uscite di stampa ad alta risoluzione.

## Passo 3: Come creare un codice a barre pdf417 – impostare i campi specifici di MacroPdf417

MacroPdf417 richiede diversi campi ausiliari. Questi campi sono opzionali in un PDF417 normale ma obbligatori per un simbolo abilitato alle macro quando si intende suddividere i dati in più codici a barre.

```csharp
    // MacroPdf417 fields
    generator.Parameters.Barcode.Pdf417.MacroPdf417FileID = 12345678;               // unique file identifier
    generator.Parameters.Barcode.Pdf417.MacroPdf417SegmentID = 12;                  // this segment's index (0‑based)
    generator.Parameters.Barcode.Pdf417.MacroPdf417SegmentsCount = 20;             // total number of segments
    generator.Parameters.Barcode.Pdf417.MacroPdf417FileName = "file01";             // logical file name
    generator.Parameters.Barcode.Pdf417.MacroPdf417Checksum = 1234;                // optional CCITT‑16 checksum
    generator.Parameters.Barcode.Pdf417.MacroPdf417FileSize = 400_000;              // file size in bytes
    generator.Parameters.Barcode.Pdf417.MacroPdf417TimeStamp = new DateTime(2019, 11, 1);
    generator.Parameters.Barcode.Pdf417.MacroPdf417Addressee = "street";
    generator.Parameters.Barcode.Pdf417.MacroPdf417Sender = "aspose";
    generator.Parameters.Barcode.Pdf417.MacroPdf417Terminator = Pdf417MacroTerminator.Set;
```

> **Perché ogni campo è importante:**  
> * `MacroPdf417FileID` identifica in modo univoco l’intero set di dati tra tutti i segmenti.  
> * `MacroPdf417SegmentID` indica al decodificatore quale parte della sequenza rappresenta questo simbolo.  
> * `MacroPdf417SegmentsCount` consente allo scanner di sapere quando ha raccolto l’intero set.  
> * `MacroPdf417Checksum` aggiunge capacità di rilevamento errori, particolarmente utile per file di grandi dimensioni.

Se ometti uno di questi campi, il codice a barre generato sarà comunque un PDF417 valido, ma non verrà riconosciuto come simbolo macro da lettori conformi.

## Passo 4: Come generare un'immagine di codice a barre – salvare il file PNG

Infine, scrivi il codice a barre in un file immagine. Aspose.BarCode supporta PNG, JPEG, BMP, GIF e TIFF. PNG è senza perdita e ideale per ulteriori elaborazioni.

```csharp
    // Save the barcode as PNG
    generator.Save("MacroPdf417.png", BarCodeImageFormat.Png);
}
```

Il file risultante, **MacroPdf417.png**, contiene un simbolo MacroPdf417 chiaro e ad alto contrasto, pronto per la stampa o per l’inserimento in PDF.

## Esempio completo, eseguibile

Copia il codice qui sotto in un nuovo progetto console (`dotnet new console`) ed eseguilo. Il programma crea il PNG nella cartella di output del progetto.



## Cosa dovresti imparare dopo?

I tutorial seguenti trattano argomenti strettamente correlati che si basano sulle tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi e funzionanti con spiegazioni passo‑passo per aiutarti a padroneggiare ulteriori funzionalità dell’API e a esplorare approcci di implementazione alternativi nei tuoi progetti.

- [Come generare un'immagine di codice a barre PDF417 con Aspose.BarCode in .NET](/barcode/english/net/compact-pdf417-encoding/how-to-create-barcode-image-with-aspose-barcode-pdf417/)
- [Come generare un'immagine di codice a barre con MacroPdf417 in C#](/barcode/english/net/compact-pdf417-encoding/how-to-generate-barcode-image-with-macropdf417-in-c/)
- [Come creare un codice a barre micro pdf417 e generare PNG in C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-and-generate-png-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}