---
category: general
date: 2026-12-19
description: Scopri come creare un'immagine di codice a barre in C#—generare un codice
  a barre, impostare le colonne, impostare le righe e salvare file PNG utilizzando
  Aspose.BarCode.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create barcode image
- how to generate barcode
- how to set columns
- how to set rows
- barcode generator c#
language: it
lastmod: 2026-12-19
og_description: Crea un'immagine di codice a barre in C# rapidamente. Questo tutorial
  mostra come generare un codice a barre, impostare le colonne, impostare le righe
  e salvare file PNG con Aspose.BarCode.
og_image_alt: C# code generating a barcode image with custom column and row settings
og_title: Crea immagine di codice a barre in C# – guida passo‑a‑passo
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: Learn how to create barcode image in C#—generate a barcode, set columns,
    set rows, and save PNG files using Aspose.BarCode.
  headline: How to create barcode image in C# with Aspose.BarCode
  type: TechArticle
tags:
- barcode
- C#
- Aspose.BarCode
title: Come creare un'immagine di codice a barre in C# con Aspose.BarCode
url: /it/python-java/general/how-to-create-barcode-image-in-c-with-aspose-barcode/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Come creare un'immagine di codice a barre in C# con Aspose.BarCode

Se hai bisogno di **creare un'immagine di codice a barre** in un'applicazione .NET, questa guida ti mostra una soluzione completa, pronta all'uso. Vedrai come **generare un codice a barre**, regolare il conteggio delle colonne, modificare il conteggio delle righe e salvare i risultati come file PNG — tutto con la libreria Aspose.BarCode per C#.

Generare codici a barre è una necessità comune per i sistemi di inventario, le piattaforme di biglietteria e i terminali point‑of‑sale. Alla fine di questo tutorial avrai due file PNG (`DatabarCols4.png` e `DatabarRows3.png`) che illustrano come controllare il layout di un codice a barre DataBar Expanded Stacked.

## Prerequisiti

* .NET 6.0 SDK o versioni successive (il codice funziona anche con .NET Framework 4.6+)
* Visual Studio 2022 o qualsiasi IDE compatibile con C#
* Un riferimento NuGet a **Aspose.BarCode** (la versione di prova gratuita è valida per lo sviluppo)

Puoi aggiungere il pacchetto dalla riga di comando:

```bash
dotnet add package Aspose.BarCode
```

> **Consiglio:** Se prevedi di generare molti codici a barre in batch, riutilizza una singola istanza di `BarcodeGenerator` e modifica solo i parametri che differiscono. Questo riduce le allocazioni di memoria.

## Passo 1: Configurare la cartella di output

Prima, decidi dove verranno scritti i file PNG. Il codice qui sotto crea la directory se non esiste.

```csharp
using System;
using System.IO;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

string outputDir = Path.Combine(Environment.CurrentDirectory, "Barcodes");

// Ensure the folder exists
Directory.CreateDirectory(outputDir);
Console.WriteLine($"Output directory: {outputDir}");
```

## Passo 2: Creare un generatore di codice a barre e generare il codice a barre di base

Il passo **come generare un codice a barre** utilizza `EncodeTypes.DatabarExpandedStacked`. Questo tipo supporta la configurazione di colonne e righe, che modificheremo più tardi.

```csharp
// Step 2: Create a DataBar Expanded Stacked barcode generator
var barcodeGenerator = new BarcodeGenerator(
    EncodeTypes.DatabarExpandedStacked,
    "Databar Expanded Stacked long");

// The generator now holds a barcode object ready for customization
Console.WriteLine("Barcode generator instantiated.");
```

## Passo 3: Come impostare le colonne – configurare 4 colonne

Un codice a barre DataBar può essere suddiviso in più colonne. Il valore predefinito è 1 colonna, ma è possibile cambiarlo con la proprietà `Columns`.

```csharp
// Step 3: Set the number of columns (default rows remain unchanged)
barcodeGenerator.Parameters.Barcode.DataBar.Columns = 4;

// Save the image that reflects the column change
string colsPath = Path.Combine(outputDir, "DatabarCols4.png");
barcodeGenerator.Save(colsPath, BarCodeImageFormat.Png);
Console.WriteLine($"Barcode with 4 columns saved to {colsPath}");
```

**Perché le colonne sono importanti:** Più colonne distribuiscono i dati orizzontalmente, il che può essere utile quando il codice a barre deve adattarsi a un'etichetta larga o quando i dispositivi di scansione si aspettano un layout specifico.

## Passo 4: Come impostare le righe – configurare 3 righe

Dopo aver salvato l'immagine con le colonne regolate, puoi modificare il conteggio delle righe. Il passo **come impostare le righe** lo dimostra.

```csharp
// Step 4: Change the barcode to use a specific number of rows
barcodeGenerator.Parameters.Barcode.DataBar.Rows = 3;

// Save the image that reflects the row change
string rowsPath = Path.Combine(outputDir, "DatabarRows3.png");
barcodeGenerator.Save(rowsPath, BarCodeImageFormat.Png);
Console.WriteLine($"Barcode with 3 rows saved to {rowsPath}");
```

**Perché le righe sono importanti:** Aggiungere righe impila il codice a barre verticalmente, il che può ridurre la larghezza complessiva dell'immagine e migliorare la leggibilità su superfici strette.

## Passo 5: Codice sorgente completo per copia‑incolla veloce

Di seguito trovi il programma completo e autonomo. Copialo in un nuovo progetto console (`dotnet new console`) ed eseguilo. I due file PNG appariranno nella cartella `Barcodes`.

```csharp
using System;
using System.IO;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

namespace BarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // -----------------------------------------------------------------
            // 1️⃣ Set up output directory
            // -----------------------------------------------------------------
            string outputDir = Path.Combine(Environment.CurrentDirectory, "Barcodes");
            Directory.CreateDirectory(outputDir);
            Console.WriteLine($"Output directory: {outputDir}");

            // -----------------------------------------------------------------
            // 2️⃣ Create the generator (how to generate barcode)
            // -----------------------------------------------------------------
            var barcodeGenerator = new BarcodeGenerator(
                EncodeTypes.DatabarExpandedStacked,
                "Databar Expanded Stacked long");

            // -----------------------------------------------------------------
            // 3️⃣ Set columns (how to set columns)
            // -----------------------------------------------------------------
            barcodeGenerator.Parameters.Barcode.DataBar.Columns = 4;
            string colsPath = Path.Combine(outputDir, "DatabarCols4.png");
            barcodeGenerator.Save(colsPath, BarCodeImageFormat.Png);
            Console.WriteLine($"Saved barcode with 4 columns → {colsPath}");

            // -----------------------------------------------------------------
            // 4️⃣ Set rows (how to set rows)
            // -----------------------------------------------------------------
            barcodeGenerator.Parameters.Barcode.DataBar.Rows = 3;
            string rowsPath = Path.Combine(outputDir, "DatabarRows3.png");
            barcodeGenerator.Save(rowsPath, BarCodeImageFormat.Png);
            Console.WriteLine($"Saved barcode with 3 rows → {rowsPath}");

            // -----------------------------------------------------------------
            // 5️⃣ Finish
            // -----------------------------------------------------------------
            Console.WriteLine("Barcode image creation complete.");
        }
    }
}
```

### Output previsto

Eseguendo il programma vengono stampati messaggi sulla console simili a:

```
Output directory: C:\Projects\BarcodeDemo\Barcodes
Barcode generator instantiated.
Saved barcode with 4 columns → C:\Projects\BarcodeDemo\Barcodes\DatabarCols4.png
Saved barcode with 3 rows → C:\Projects\BarcodeDemo\Barcodes\DatabarRows3.png
Barcode image creation complete.
```

Apri i due file PNG per vedere la differenza visiva:

* **DatabarCols4.png** – una singola riga suddivisa in quattro colonne orizzontali.  
* **DatabarRows3.png** – gli stessi dati impilati in tre righe verticali.

Entrambe le immagini sono **immagini di codice a barre** valide che possono essere lette da qualsiasi lettore DataBar standard.

## Domande comuni e casi particolari

| Question | Answer |
|----------|--------|
| *Posso usare un tipo di codice a barre diverso?* | Sì. Sostituisci `EncodeTypes.DatabarExpandedStacked` con qualsiasi tipo supportato (ad es., `EncodeTypes.Code128`). Le impostazioni di colonna/riga si applicano solo alle famiglie DataBar. |
| *E se ho bisogno di un formato immagine diverso?* | Cambia `BarCodeImageFormat.Png` in `Jpeg`, `Bmp` o `Gif`. Il metodo `Save` gestisce automaticamente la conversione. |
| *Devo liberare (dispose) il generatore?* | `BarcodeGenerator` implementa `IDisposable`. In un servizio a lungo termine, avvolgilo in un blocco `using` o chiama `Dispose()` al termine. |
| *Come impostare le dimensioni dell'immagine?* | Usa `barcodeGenerator.Parameters.Image.Width` e `Height` prima di chiamare `Save`. |
| *La versione di prova gratuita è sufficiente per la produzione?* | La versione di prova rimuove la filigrana ed è adeguata per lo sviluppo. Acquista una licenza per l'uso in produzione. |

## Conclusione

Ora sai come **creare file di immagine di codice a barre** in C# usando Aspose.BarCode, come **generare un codice a barre**, come **impostare le colonne** e come **impostare le righe**. L'esempio completo dimostra l'intero flusso di lavoro dalla configurazione del progetto al salvataggio dei file PNG.

Successivamente, potresti esplorare:

* Aggiungere **colori personalizzati per il codice a barre** (`Parameters.Barcode.ForeColor` / `BackColor`)
* Incorporare il codice a barre in un PDF con Aspose.PDF
* Generare più codici a barre in un ciclo per l'etichettatura di inventario di massa

Buon coding e sentiti libero di sperimentare altre simbologie di codici a barre e impostazioni di immagine!

## Cosa dovresti imparare dopo?

I seguenti tutorial coprono argomenti strettamente correlati che si basano sulle tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi e funzionanti con spiegazioni passo‑passo per aiutarti a padroneggiare funzionalità aggiuntive dell'API ed esplorare approcci di implementazione alternativi nei tuoi progetti.

- [Come impostare colonne e righe del codice a barre con C# BarcodeGenerator](/barcode/english/python-java/general/how-to-set-barcode-columns-and-rows-with-c-barcodegenerator/)
- [Come generare un codice a barre con dimensione personalizzata e salvare l'immagine in C#](/barcode/english/python-java/general/how-to-generate-barcode-set-custom-size-and-save-image-in-c/)
- [Come creare un'immagine di codice a barre con Aspose.Barcode in C#](/barcode/english/python-java/general/how-to-create-barcode-image-with-aspose-barcode-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}