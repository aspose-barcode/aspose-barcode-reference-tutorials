---
category: general
date: 2026-11-30
description: Impara a creare un codice a barre QR, generare l'immagine del codice
  QR e abilitare la codifica ECI in C#. Guida passo passo con codice sorgente completo.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create qr barcode
- generate qr code image
- how to generate qr
- how to export qr
- how to enable eci
language: it
lastmod: 2026-11-30
og_description: Crea un codice QR in C# con questo tutorial completo. Scopri come
  generare l'immagine del codice QR, abilitare la codifica ECI e esportare il risultato.
og_image_alt: Screenshot showing a generated QR barcode created with C# code
og_title: Crea codice QR in C# – guida completa per generare ed esportare immagini
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Learn how to create QR barcode, generate QR code image, and enable
    ECI encoding in C#. Step‑by‑step guide with full source code.
  headline: How to create QR barcode and export it as an image in C#
  type: TechArticle
tags:
- QR code
- C#
- BarcodeGenerator
title: Come creare un codice QR e esportarlo come immagine in C#
url: /it/python-java/general/how-to-create-qr-barcode-and-export-it-as-an-image-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Come creare un codice a barre QR ed esportarlo come immagine in C#

Se devi **creare un codice a barre QR** per una campagna di marketing, un sistema di inventario o un flusso di autenticazione, questa guida ti mostra esattamente come farlo. Ti accompagneremo nella generazione di un’immagine QR, nell’attivazione dell’ECI per caratteri UTF‑8 e nell’esportazione del risultato in un file PNG—tutto con la classe **BarcodeGenerator** della libreria Aspose.BarCode.

Al termine del tutorial avrai un programma C# pronto all’uso che produce un’immagine QR nitida da incorporare in una pagina web, stampare su un’etichetta o inviare via email. I passaggi includono anche **come abilitare ECI**, requisito comune quando il payload QR contiene testo non ASCII.

## Prerequisiti

Prima di iniziare, assicurati di avere:

* .NET 6.0 o versioni successive (il codice funziona anche con .NET Framework 4.7+)
* Visual Studio 2022 o qualsiasi IDE per C#
* Il pacchetto NuGet **Aspose.BarCode for .NET** (`Install-Package Aspose.BarCode`)

Non è necessaria alcuna configurazione aggiuntiva; la libreria gestisce la codifica QR subito pronto all’uso.

## Passo 1: Creare il generatore di codice a barre QR – il nucleo di **create qr barcode**

La prima operazione è istanziare `BarcodeGenerator` con il tipo `EncodeTypes.QR` e il testo da codificare.

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Step 1: Create a QR barcode generator with the desired text
        BarcodeGenerator generator = new BarcodeGenerator(EncodeTypes.QR, "Example text");
```

*Perché questo passaggio?*  
`BarcodeGenerator` è il punto di ingresso per tutte le attività di creazione di codici a barre. Specificando `EncodeTypes.QR`, indichi alla libreria di costruire una matrice QR, e il secondo argomento fornisce il payload. Questa è la parte essenziale di **create QR barcode**.

## Passo 2: Impostare la dimensione del modulo – migliora la leggibilità quando **generate QR code image**

Un codice QR è composto da piccoli quadrati chiamati moduli. Regolare la dimensione in pixel (`XDimension.Pixels`) controlla quanto grande appare ogni modulo nell’immagine finale.

```csharp
        // Step 2: Set the module size (pixel dimension) for better readability
        generator.Parameters.Barcode.XDimension.Pixels = 4;
```

Un valore di `4` pixel per modulo produce un’immagine di 200 × 200 pixel per un payload tipicamente breve, bilanciando dimensione del file e affidabilità della scansione. Puoi aumentare il valore per stampe più grandi o diminuirlo per una visualizzazione compatta su schermo.

## Passo 3: Abilitare la codifica ECI – la risposta a **how to enable eci**

ECI (Extended Channel Interpretation) indica allo scanner QR che i dati usano un set di caratteri specifico, ad esempio UTF‑8. Questo è fondamentale quando il tuo payload contiene caratteri accentati, emoji o qualsiasi simbolo non ASCII.

```csharp
        // Step 3: Enable ECI encoding mode and specify UTF‑8 as the character set
        generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ECIEncoding;
        generator.Parameters.Barcode.QR.QrECIEncoding = ECIEncodings.UTF8;
```

*Perché abilitare ECI?*  
Senza ECI, il lettore QR assume ISO‑8859‑1, il che può corrompere il testo multilingue. Impostare `QrEncodeMode` su `ECIEncoding` e selezionare `UTF8` garantisce che i byte codificati corrispondano alla stringa originale.

## Passo 4: Salvare l’immagine del codice QR – l’ultimo pezzo per **how to export qr**

Dopo aver configurato il generatore, basta chiamare `Save`. Il metodo accetta un percorso file e un enum del formato immagine.

```csharp
        // Step 4: Save the generated QR code image to a file
        generator.Save("QrEncodeModeECIEncoding.png", BarCodeImageFormat.Png);
    }
}
```

Il formato PNG preserva i bordi nitidi, preferito dagli scanner. Il file `QrEncodeModeECIEncoding.png` apparirà nella cartella di output del progetto (di solito `bin\Debug\net6.0`).

## Esempio completo – da **create qr barcode** a un’immagine pronta all’uso

Riunendo tutti i pezzi, ecco il programma completo e autonomo:

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Create a QR barcode generator with the desired text
        BarcodeGenerator generator = new BarcodeGenerator(EncodeTypes.QR, "Пример текста с Unicode 🚀");

        // Adjust module size for clearer rendering
        generator.Parameters.Barcode.XDimension.Pixels = 5;

        // Enable ECI encoding (UTF‑8) to support Unicode characters
        generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ECIEncoding;
        generator.Parameters.Barcode.QR.QrECIEncoding = ECIEncodings.UTF8;

        // Export the QR code as a PNG image
        generator.Save("UnicodeQr.png", BarCodeImageFormat.Png);
    }
}
```

### Output previsto

L’esecuzione del programma crea `UnicodeQr.png`. Aprendo il file si vede una matrice QR standard che, scansionata con uno smartphone, decodifica in:

```
Пример текста с Unicode 🚀
```

Poiché abbiamo **abilitato ECI**, lo scanner visualizza correttamente i caratteri cirillici e l’emoji del razzo.

## Come generare l’immagine QR in formati diversi

Se ti serve un JPEG, BMP o SVG invece di PNG, basta cambiare l’argomento `BarCodeImageFormat`:

```csharp
generator.Save("QrCode.jpg", BarCodeImageFormat.Jpeg);
generator.Save("QrCode.svg", BarCodeImageFormat.Svg);
```

Tutti i formati mantengono le stesse impostazioni di codifica, così **how to generate QR** rimane coerente tra i vari tipi di immagine.

## Come esportare QR per applicazioni web

Le API web spesso restituiscono l’immagine QR come array di byte. Puoi adattare il codice precedente così:

```csharp
using System.IO;

// Generate the image in memory
using (MemoryStream ms = new MemoryStream())
{
    generator.Save(ms, BarCodeImageFormat.Png);
    byte[] qrBytes = ms.ToArray();

    // Example: write the bytes to an ASP.NET Core response
    // context.Response.ContentType = "image/png";
    // await context.Response.Body.WriteAsync(qrBytes);
}
```

Questo frammento risponde a **how to export QR** da un endpoint lato server senza toccare il file system.

## Problemi comuni e migliori pratiche

| Problema | Perché accade | Soluzione |
|----------|---------------|-----------|
| Gli scanner restituiscono testo illeggibile | ECI non abilitato quando il payload contiene Unicode | Impostare `QrEncodeMode = ECIEncoding` e `QrECIEncoding = UTF8` |
| L’immagine appare sfocata dopo lo scaling | Valore `XDimension.Pixels` troppo basso | Aumentare la dimensione in pixel (es. `6` o `8`) prima di salvare |
| Il percorso file genera `UnauthorizedAccessException` | Tentativo di scrivere fuori dalla directory scrivibile dell’app | Usare un percorso relativo o la cartella `%TEMP%` |
| La dimensione del file PNG è elevata | Modulo grande + nessuna compressione | Usare `BarCodeImageFormat.Jpeg` per compressione con perdita, oppure ridurre `XDimension` |

### Consiglio professionale

Quando **crei un codice a barre QR** per la stampa su supporti fisici, genera un formato vettoriale (`Svg`) e lascia che la stampante gestisca la rasterizzazione. Le immagini vettoriali si scalano senza perdere nitidezza, garantendo che il QR rimanga scansionabile a qualsiasi dimensione.

## Prossimi passi

* **Genera immagine QR** con colori personalizzati (`generator.Parameters.Barcode.ForeColor = Color.Blue;`).
* Aggiungi un logo al centro del QR usando `generator.Parameters.Barcode.QR.QrLogo`.
* Esplora altri tipi di codici a barre (DataMatrix, PDF417) usando la stessa classe `BarcodeGenerator`.

Padroneggiando **create QR barcode**, **generate QR code image**, **how to enable ECI** e **how to export QR**, potrai incorporare codici QR robusti e multilingue in qualsiasi applicazione .NET.

---


## Cosa dovresti imparare dopo?


I tutorial seguenti trattano argomenti strettamente correlati che si basano sulle tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi e funzionanti con spiegazioni passo‑passo per aiutarti a padroneggiare funzionalità aggiuntive dell’API ed esplorare approcci di implementazione alternativi nei tuoi progetti.

- [How to Generate QR Code Image in Python with Aspose.Barcode – Full Guide](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)
- [How to generate QR code java using Aspose.BarCode library](/barcode/english/java/barcode-rendering-techniques/)
- [How to create PDF417 barcode image in C# – complete guide](/barcode/english/net/compact-pdf417-encoding/generate-pdf417-barcode-in-c-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}