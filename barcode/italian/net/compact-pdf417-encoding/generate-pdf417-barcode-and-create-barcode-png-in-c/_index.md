---
category: barcode
date: 2026-12-22
description: Genera codice a barre PDF417 in C# e scopri come creare un'immagine PNG
  con layout personalizzato—guida rapida per la generazione di codici a barre.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- generate PDF417 barcode
- how to create pdf417
- create barcode png
- PDF417 C# example
- Aspose.BarCode tutorial
language: it
lastmod: 2026-12-22
og_description: Genera un codice a barre PDF417 in C# e impara a creare un'immagine
  PNG con layout personalizzato. Segui l'esempio completo per ottenere un file di
  codice a barre pronto all'uso.
og_image_alt: Generated PDF417 barcode saved as a PNG file
og_title: Genera codice a barre PDF417 e crea PNG del codice a barre in C# – guida
  passo‑passo
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Generate PDF417 barcode in C# and learn how to create a PNG image with
    custom layout—quick guide for barcode generation.
  headline: Generate PDF417 barcode and create barcode PNG in C#
  type: TechArticle
tags:
- PDF417
- barcode
- C#
title: Genera codice a barre PDF417 e crea PNG del codice a barre in C#
url: /it/net/compact-pdf417-encoding/generate-pdf417-barcode-and-create-barcode-png-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Generare codice a barre PDF417 e creare PNG del codice a barre in C#

Se hai bisogno di **generare codice a barre PDF417** per una carta d'imbarco, un biglietto o un'etichetta di inventario, questa guida ti mostra esattamente come farlo in C#. Nelle prime righe vedrai un esempio completo e eseguibile che crea un codice a barre PDF417 e lo salva come immagine PNG. Imparerai anche **come creare PDF417** con un layout personalizzato in modo che il codice a barre si adatti alle dimensioni esatte richieste.

Questo tutorial copre tutto ciò di cui hai bisogno:

* Il pacchetto NuGet richiesto e gli spazi dei nomi.  
* Codice passo‑per‑passo che inizializza il generatore, configura colonne, righe e correzione errori, e scrive il file PNG.  
* Suggerimenti per gestire stringhe di dati lunghe, regolare la risoluzione dell'immagine e incorporare il codice a barre in un documento PDF.

Non è necessaria alcuna esperienza pregressa con le librerie di codici a barre—basta un ambiente di sviluppo .NET di base.

## Prerequisiti

* .NET 6.0 SDK o successivo (il codice funziona anche con .NET Core 3.1+).  
* Visual Studio 2022, VS Code, o qualsiasi IDE compatibile con C#.  
* Il pacchetto NuGet **Aspose.BarCode for .NET** (o qualsiasi libreria che espone un `BarcodeGenerator` con `EncodeTypes.Pdf417`). Installalo con:

```bash
dotnet add package Aspose.BarCode
```

## Passo 1: Inizializzare il generatore di codice a barre PDF417

La prima riga crea un'istanza di `BarcodeGenerator`, indica alla libreria di utilizzare la simbologia PDF417 e fornisce i dati da codificare.

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

// ...

// Step 1: Initialize a PDF417 barcode generator with the desired data
BarcodeGenerator generator = new BarcodeGenerator(
    EncodeTypes.Pdf417,
    "https://example.com/flight/AB1234");
```

**Perché è importante** – `EncodeTypes.Pdf417` seleziona lo standard 2‑D PDF417, che può memorizzare fino a 1 800 caratteri. Il costruttore valida anche la lunghezza dei dati, così ottieni un'eccezione subito se la stringa è troppo lunga.

## Passo 2: Configurare un layout personalizzato (colonne, righe e correzione errori)

PDF417 ti consente di controllare il numero di colonne e righe, che influisce direttamente sulla larghezza e altezza del codice a barre. Regolare questi valori ti aiuta a far entrare il codice a barre in una dimensione di etichetta predefinita.

```csharp
// Step 2: Configure a custom layout by setting columns, rows, and error correction
generator.Parameters.Barcode.Pdf417.Columns = 4;          // Number of data columns
generator.Parameters.Barcode.Pdf417.Rows = 9;             // Number of rows (height)
generator.Parameters.Barcode.Pdf417.ErrorLevel = 5;      // Range 0‑8, higher = more redundancy
```

**Perché potresti modificare queste impostazioni**  

* **Columns** influiscono sulla dimensione orizzontale; meno colonne rendono il codice a barre più stretto.  
* **Rows** influiscono sulla dimensione verticale; più righe aumentano l'altezza ma migliorano la leggibilità su scanner a bassa risoluzione.  
* **ErrorLevel** aggiunge dati ridondanti, utile quando il codice a barre può essere danneggiato o stampato su supporti di bassa qualità.

## Passo 3: Salvare il codice a barre come immagine PNG

PNG è senza perdita, rendendolo ideale per la stampa e la visualizzazione su schermo. Il metodo `Save` scrive l'immagine generata su disco.

```csharp
using System;
using System.IO;

// Step 3: Save the generated barcode as a PNG image
string outputPath = Path.Combine(Directory.GetCurrentDirectory(), "CustomPdf417.png");
generator.Save(outputPath, BarCodeImageFormat.Png);
Console.WriteLine($"Barcode saved to {outputPath}");
```

**Cosa vedrai** – Un file chiamato `CustomPdf417.png` appare nella cartella del tuo progetto. Aprendolo vedrai un codice a barre PDF417 pulito che codifica l'URL fornito.

## Esempio completo e eseguibile

Crea un nuovo progetto console (`dotnet new console`), sostituisci il `Program.cs` generato con il codice qui sotto e eseguilo. Il programma crea il file PNG nella stessa cartella dell'eseguibile.

```csharp
using System;
using System.IO;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Initialize the generator with the data to encode
        BarcodeGenerator generator = new BarcodeGenerator(
            EncodeTypes.Pdf417,
            "https://example.com/flight/AB1234");

        // Configure layout: 4 columns, 9 rows, medium error correction
        generator.Parameters.Barcode.Pdf417.Columns = 4;
        generator.Parameters.Barcode.Pdf417.Rows = 9;
        generator.Parameters.Barcode.Pdf417.ErrorLevel = 5;

        // Optional: increase image resolution for high‑quality prints
        generator.Parameters.ImageResolution = 300; // DPI

        // Save as PNG
        string outputPath = Path.Combine(Directory.GetCurrentDirectory(), "CustomPdf417.png");
        generator.Save(outputPath, BarCodeImageFormat.Png);

        Console.WriteLine($"Barcode saved to {outputPath}");
    }
}
```

**Output della console previsto**

```
Barcode saved to C:\Path\To\Your\Project\CustomPdf417.png
```

Apri il file PNG con qualsiasi visualizzatore di immagini per verificare che il codice a barre sia stato generato correttamente.

## Gestione di stringhe di dati lunghe

PDF417 può codificare fino a 1 800 caratteri, ma le impostazioni predefinite di colonne/righe potrebbero non essere sufficienti per stringhe molto lunghe. Se ricevi un `ArgumentException` relativo a righe insufficienti, lascia che la libreria calcoli la dimensione ottimale:

```csharp
generator.Parameters.Barcode.Pdf417.AutoSize = true;
```

Impostare `AutoSize` su `true` consente ad Aspose di scegliere automaticamente la combinazione di colonne/righe che si adatta ai dati, eliminando la necessità di regolazioni manuali.

## Incorporare il codice a barre in un PDF (opzionale)

Se hai bisogno del codice a barre all'interno di un report PDF, puoi salvarlo in un `MemoryStream` e aggiungerlo a un documento Aspose.PDF senza scrivere un file intermedio:

```csharp
using System.IO;
using Aspose.Pdf;
using Aspose.Pdf.Text;

// ...

using (MemoryStream ms = new MemoryStream())
{
    // Write PNG data to the memory stream
    generator.Save(ms, BarCodeImageFormat.Png);
    ms.Position = 0; // reset stream for reading

    // Create a new PDF document
    Document pdfDoc = new Document();
    Page page = pdfDoc.Pages.Add();

    // Add the barcode image to the PDF page
    Image pdfImage = new Image
    {
        ImageStream = ms,
        Width = 200,
        Height = 100,
        HorizontalAlignment = HorizontalAlignment.Center
    };
    page.Paragraphs.Add(pdfImage);

    // Save the PDF
    string pdfPath = Path.Combine(Directory.GetCurrentDirectory(), "BarcodeReport.pdf");
    pdfDoc.Save(pdfPath);
    Console.WriteLine($"PDF with barcode saved to {pdfPath}");
}
```

Questo approccio mantiene tutto in memoria, il che è più veloce per i servizi web che generano PDF al volo.

## Problemi comuni e come evitarli

| Problema                            | Causa                                   | Soluzione |
|-------------------------------------|----------------------------------------|----------|
| Il codice a barre appare sfocato quando stampato | PNG salvato a bassa DPI                | Imposta `generator.Parameters.ImageResolution = 300;` prima di `Save`. |
| Lo scanner non riesce a leggere il codice a barre | Correzione errori insufficiente        | Aumenta `ErrorLevel` (0‑8). |
| Eccezione file non trovato          | Percorso di output non valido           | Usa `Path.Combine(Directory.GetCurrentDirectory(), ...)` o fornisci un percorso assoluto. |
| Dati troncati                       | I dati superano 1 800 caratteri         | Dividi i dati in più codici a barre o passa a una simbologia a capacità maggiore (es., QR). |

## Consiglio professionale: Aggiungere testo leggibile dall'uomo

Se vuoi che il valore codificato appaia sotto il codice a barre, abilita la didascalia:

```csharp
generator.Parameters.Barcode.CodeText = "Flight AB1234";
generator.Parameters.Barcode.ShowCodeText = true;
```

Il testo verrà renderizzato automaticamente quando salvi l'immagine.

## Conclusione

Ora sai come **generare codice a barre PDF417** in C# e **creare file PNG di codice a barre** con un layout personalizzato. L'esempio completo copre l'inizializzazione, la configurazione del layout, la regolazione della correzione errori, la risoluzione dell'immagine e il salvataggio del file. Sezioni opzionali

## Cosa dovresti imparare dopo?

I seguenti tutorial coprono argomenti strettamente correlati che si basano sulle tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi e funzionanti con spiegazioni passo‑passo per aiutarti a padroneggiare funzionalità API aggiuntive ed esplorare approcci di implementazione alternativi nei tuoi progetti.

- [Come generare codice a barre PDF417 con Aspose – Guida completa](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-with-aspose-complete-guide/)
- [Creare un codice a barre PDF417 con layout personalizzato in C# usando Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-with-custom-layout-in-c/)
- [Come generare codice a barre PDF417 in C# – esempio compatto](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-compact-example/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}