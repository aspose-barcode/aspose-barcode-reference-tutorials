---
category: general
date: 2026-11-30
description: Scopri come creare un codice a barre micro PDF417 in C# e generare l'immagine
  del codice a barre in C# con un esempio completo e funzionante.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create micro PDF417 barcode
- create barcode image C#
- Micro PDF417 C# example
- barcode generator C#
- barcode X‑dimension pixels
language: it
lastmod: 2026-11-30
og_description: Crea un codice a barre micro PDF417 in C# e genera l'immagine del
  codice a barre in C# con questo tutorial completo che include il codice sorgente
  completo e consigli sulle migliori pratiche.
og_image_alt: Screenshot of a generated micro PDF417 barcode saved as a PNG file
og_title: Crea codice a barre micro PDF417 in C# – guida passo‑a‑passo
schemas:
- author: GroupDocs
  dateModified: '2026-11-30'
  description: Learn how to create micro PDF417 barcode in C# and create barcode image
    C# with a complete, runnable example.
  headline: How to create micro PDF417 barcode in C# and generate a barcode image
  type: TechArticle
tags:
- barcode
- C#
- PDF417
title: Come creare un codice a barre micro PDF417 in C# e generare un'immagine del
  codice a barre
url: /it/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-in-c-and-generate-a-barco/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Come creare un codice a barre micro PDF417 in C# e generare un'immagine del codice a barre

Se hai bisogno di **creare un codice a barre micro PDF417** in un'applicazione .NET, questa guida ti mostra esattamente come farlo e come **creare un'immagine di codice a barre C#** che può essere usata in report, etichette o app mobili. Vedrai un esempio completo, pronto per l'esecuzione, comprenderai perché ogni impostazione è importante e imparerai a adattare il codice a diversi requisiti.

Il tutorial copre:

* Configurare la libreria di generazione di codici a barre  
* Configurare la X‑dimension e il conteggio delle colonne per un simbolo Micro PDF417  
* Salvare il risultato come file PNG  
* Suggerimenti per gestire i caratteri Unicode e scalare l'immagine  

Non è necessaria alcuna documentazione esterna—basta copiare il codice, eseguirlo e avrai un'immagine del codice a barre sul disco.

## Prerequisiti

Prima di iniziare, assicurati di avere:

* .NET 6.0 o successivo (il codice funziona anche con .NET Framework 4.7+)  
* Un riferimento a una libreria di generazione di codici a barre che supporti Micro PDF417, come **Aspose.BarCode for .NET** o **GroupDocs.Barcode**. L'esempio utilizza lo spazio dei nomi Aspose, ma le chiamate API sono simili in altre librerie.  
* Un IDE o editor con cui ti trovi a tuo agio (Visual Studio, Rider o VS Code)

## Passo 1: Installa la libreria di codici a barre

Aggiungi il pacchetto NuGet al tuo progetto:

```bash
dotnet add package Aspose.BarCode
```

Il pacchetto fornisce la classe `BarcodeGenerator`, l'enumerazione `EncodeTypes` e l'enum `BarCodeImageFormat` utilizzati più avanti.

## Passo 2: Inizializza il generatore e scegli il formato Micro PDF417

Creare un **Micro PDF417 barcode** inizia con il costruttore `BarcodeGenerator`. Si passa il valore enum `EncodeTypes.MicroPdf417` e il testo da codificare.

```csharp
using Aspose.BarCode.Generation;
using Aspose.BarCode;

class Program
{
    static void Main()
    {
        // Step 2: Initialize the generator with Micro PDF417 and the data string
        var generator = new BarcodeGenerator(EncodeTypes.MicroPdf417, "Åspóse.Barcóde©");
```

*Perché è importante*: `EncodeTypes.MicroPdf417` indica alla libreria di produrre la versione compatta di PDF417, ideale per etichette piccole o schermi mobili. La stringa di dati può contenere caratteri Unicode; il generatore seleziona automaticamente la modalità di codifica appropriata.

## Passo 3: Imposta la X‑dimension (larghezza del modulo) in pixel

La X‑dimension controlla la larghezza di ciascun modulo del codice a barre. Un valore di 2 pixel produce un'immagine chiara e leggibile mantenendo le dimensioni complessive ridotte.

```csharp
        // Step 3: Define the module width (X‑dimension) in pixels
        generator.Parameters.Barcode.XDimension.Pixels = 2;
```

**Suggerimento**: Se ti serve un codice a barre più grande per la stampa su un poster, aumenta questo valore a 4 o 5 pixel. Ridurlo al di sotto di 1 pixel può rendere il codice a barre illeggibile per la maggior parte degli scanner.

## Passo 4: Scegli il numero di colonne

Micro PDF417 consente di specificare quante colonne deve avere il simbolo. Quattro colonne offrono un buon equilibrio tra leggibilità e compattezza per la maggior parte dei casi d'uso.

```csharp
        // Step 4: Set the number of columns (4 is a common default)
        generator.Parameters.Barcode.Pdf417.Columns = 4;
```

**Caso limite**: Quando si codificano stringhe molto lunghe, la libreria può aumentare automaticamente il conteggio delle colonne. È possibile sovrascrivere questo comportamento impostando anche `Rows` se è necessario un layout fisso.

## Passo 5: Salva il codice a barre come immagine PNG

Infine, scrivi il codice a barre su un file. PNG preserva i bordi nitidi necessari per una scansione affidabile.

```csharp
        // Step 5: Save the generated barcode as a PNG file
        string outputPath = Path.Combine(
            Environment.GetFolderPath(Environment.SpecialFolder.Desktop),
            "MicroPdf417.png");

        generator.Save(outputPath, BarCodeImageFormat.Png);
        Console.WriteLine($"Barcode saved to {outputPath}");
    }
}
```

Dopo aver eseguito il programma, troverai `MicroPdf417.png` sul desktop. Aprendo il file vedrai un simbolo Micro PDF417 pulito che codifica il testo Unicode originale.

## Esempio completo, eseguibile

Unendo tutti i pezzi, ecco il file sorgente completo che puoi copiare in un nuovo progetto console:

```csharp
using System;
using System.IO;
using Aspose.BarCode.Generation;
using Aspose.BarCode;

namespace BarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // Initialize generator with Micro PDF417 and sample data
            var generator = new BarcodeGenerator(EncodeTypes.MicroPdf417, "Åspóse.Barcóde©");

            // Configure visual properties
            generator.Parameters.Barcode.XDimension.Pixels = 2;   // module width
            generator.Parameters.Barcode.Pdf417.Columns = 4;    // column count

            // Determine output location (desktop for convenience)
            string outputPath = Path.Combine(
                Environment.GetFolderPath(Environment.SpecialFolder.Desktop),
                "MicroPdf417.png");

            // Save as PNG
            generator.Save(outputPath, BarCodeImageFormat.Png);

            Console.WriteLine($"Barcode saved to {outputPath}");
        }
    }
}
```

### Output previsto

Eseguendo il programma stampa una riga di conferma:

```
Barcode saved to C:\Users\<YourUser>\Desktop\MicroPdf417.png
```

Aprendo il PNG viene visualizzato un codice a barre Micro PDF417 compatto che codifica la stringa `Åspóse.Barcóde©`.

## Domande comuni e come gestirle

| Domanda | Risposta |
|----------|--------|
| **Posso generare altri formati immagine?** | Sì. Sostituisci `BarCodeImageFormat.Png` con `Jpeg`, `Bmp` o `Gif` a seconda dei requisiti successivi. |
| **Cosa succede se il codice a barre appare troppo piccolo su schermi ad alta DPI?** | Aumenta `XDimension.Pixels` o imposta `generator.Parameters.Barcode.YDimension.Pixels` per controllare la scala verticale. |
| **Devo impostare manualmente la correzione d'errore?** | Micro PDF417 utilizza la correzione d'errore integrata; la libreria sceglie automaticamente il livello ottimale in base alla lunghezza dei dati. |
| **Come inserisco il PNG in un report PDF?** | Usa una libreria PDF (ad esempio iText7) per aggiungere lo stream dell'immagine restituito da `generator.GenerateBarCodeImage()` invece di salvarlo su disco prima. |
| **Il testo Unicode è sicuro per tutti gli scanner?** | La maggior parte degli scanner moderni supporta UTF‑8 in PDF417. Se incontri problemi di compatibilità, sostituisci i caratteri speciali con le loro equivalenti ASCII prima della codifica. |

## Consiglio professionale: riutilizza il generatore per l'elaborazione batch

Se devi creare molti codici a barre (ad esempio per un catalogo prodotti), istanzia una volta il `BarcodeGenerator`, modifica `generator.CodeText` per ogni elemento e chiama `Save` ripetutamente. Questo evita l'overhead di ricreare l'oggetto e velocizza i lavori batch.

```csharp
var generator = new BarcodeGenerator(EncodeTypes.MicroPdf417, string.Empty);
generator.Parameters.Barcode.XDimension.Pixels = 2;
generator.Parameters.Barcode.Pdf417.Columns = 4;

foreach (var product in productList)
{
    generator.CodeText = product.Sku;          // set new data
    string fileName = $"{product.Sku}.png";
    generator.Save(Path.Combine(outputFolder, fileName), BarCodeImageFormat.Png);
}
```

## Conclusione

Ora sai come **creare un codice a barre micro PDF417** in C# e **creare immagini di codici a barre C#** pronte per la stampa, l'integrazione o la distribuzione digitale. L'esempio dimostra i passaggi essenziali—inizializzare il generatore, configurare X‑dimension e colonne, e salvare un'immagine PNG—coprendo anche variazioni comuni come formati immagine diversi, scaling e elaborazione batch.

### Cosa esplorare dopo

* **Scansiona il codice a barre** con un SDK mobile (ad esempio ZXing.Net) per verificare la leggibilità.  
* **Genera altri simboli 2‑D** come QR Code o Data Matrix usando la stessa classe `BarcodeGenerator`.  
* **Personalizza i colori** impostando `generator.Parameters.Barcode.ForeColor` e `BackColor`.  
* **Integra con ASP.NET Core** per servire immagini di codici a barre su richiesta tramite un endpoint API.  

Sentiti libero di sperimentare con le impostazioni, sostituire il testo di esempio e incorporare il codice nei tuoi progetti. Buon coding!

## Cosa dovresti imparare dopo?

I seguenti tutorial coprono argomenti strettamente correlati che si basano sulle tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi e funzionanti con spiegazioni passo‑passo per aiutarti a padroneggiare funzionalità API aggiuntive ed esplorare approcci di implementazione alternativi nei tuoi progetti.

- [How to create micro PDF417 barcode and convert it to PNG in C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-and-convert-it-to-png-in/)
- [Create barcode PNG in C# – full guide to GS1 Micro PDF417](/barcode/english/net/gs1-barcode-encoding/create-barcode-png-in-c-full-guide-to-gs1-micro-pdf417/)
- [How to create micro PDF417 barcode in C# – step‑by‑step guide](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-in-c-step-by-step-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}