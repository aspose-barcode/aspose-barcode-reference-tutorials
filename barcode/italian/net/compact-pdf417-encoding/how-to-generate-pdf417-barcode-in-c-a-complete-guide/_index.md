---
category: general
date: 2026-11-30
description: Scopri come generare codici a barre PDF417 in C# e ridurre le dimensioni
  del codice a barre. Questo tutorial passo‑passo mostra come impostare le dimensioni
  del codice a barre e salvare l'immagine.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- generate pdf417 barcode
- how to generate barcode image
- how to reduce barcode size
- how to set barcode size
language: it
lastmod: 2026-11-30
og_description: Genera rapidamente un codice a barre PDF417 in C#. Segui questa guida
  per imparare a creare l’immagine del codice a barre, ridurne le dimensioni e impostare
  la dimensione ottimale per risultati eccellenti.
og_image_alt: generate pdf417 barcode example showing a compact PNG image
og_title: Genera codice a barre PDF417 in C# – guida completa passo passo
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Learn how to generate PDF417 barcode in C# and reduce barcode size.
    This step‑by‑step tutorial shows how to set barcode size and save the image.
  headline: How to generate PDF417 barcode in C# – a complete guide
  type: TechArticle
tags:
- barcode
- PDF417
- C#
- image generation
title: Come generare il codice a barre PDF417 in C# – una guida completa
url: /it/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-a-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Come generare il codice a barre PDF417 in C# – una guida completa

Se hai bisogno di **generare un codice a barre PDF417** per un biglietto mobile, una tessera d'identità o un'etichetta di inventario, questo tutorial ti mostra esattamente come farlo. Vedrai come generare un'immagine del codice a barre, ridurne le dimensioni e impostare le dimensioni esatte del codice a barre con poche righe di codice C#.

Nelle sezioni successive imparerai a configurare il generatore di codici a barre, regolare le dimensioni dei moduli, scegliere il numero di colonne, abilitare la modalità compatta e, infine, salvare il risultato come file PNG. Non sono necessari strumenti esterni: basta la libreria Aspose.BarCode per .NET (o qualsiasi API compatibile) e un ambiente di sviluppo .NET.

---

## Cosa ti serve

Prima di iniziare, assicurati di avere:

* .NET 6.0 o successivo (il codice funziona con .NET Core e .NET Framework)
* Un riferimento al pacchetto NuGet **Aspose.BarCode per .NET** (`Aspose.BarCode`)
* Familiarità di base con la sintassi C# e Visual Studio (o il tuo IDE preferito)

Questi prerequisiti garantiscono che il codice si compili senza configurazioni aggiuntive.

---

## Generare il codice a barre PDF417 con C# (passo principale)

Il primo passo è creare un'istanza di `BarcodeGenerator` e specificare il tipo `EncodeTypes.Pdf417`. Questo indica alla libreria quale simbologia utilizzare.

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Step 1: Create a PDF417 barcode generator with the desired text
        BarcodeGenerator barcodeGenerator = new BarcodeGenerator(
            EncodeTypes.Pdf417,               // PDF417 symbology
            "Åspóse.Barcóde©");               // Data to encode (Unicode supported)

        // The rest of the configuration is handled in the next sections
    }
}
```

*Perché è importante*: istanziare il generatore con `EncodeTypes.Pdf417` seleziona automaticamente le regole di codifica corrette per PDF417, un codice a barre lineare impilato in grado di memorizzare grandi quantità di dati.

---

## Come impostare le dimensioni del codice a barre – regolazione delle dimensioni dei moduli

La dimensione visiva di un codice a barre è determinata dalla **dimensione del modulo (X)**, che definisce la larghezza dell'elemento più piccolo. Puoi controllarla in pixel:

```csharp
// Step 2: Define the module (X) dimension in pixels
barcodeGenerator.Parameters.Barcode.XDimension.Pixels = 2;
```

Impostare `XDimension.Pixels` a **2** produce un codice a barre compatto ma leggibile. Valori più alti aumentano la larghezza complessiva, mentre valori più bassi rendono il codice più stretto. Regola questo valore in base alla DPI della stampante o alla risoluzione dello schermo.

---

## Come generare l'immagine del codice a barre – scelta delle colonne e del formato

PDF417 consente di specificare il numero di colonne, che influisce sull'equilibrio tra altezza e larghezza del codice a barre. Meno colonne producono un codice più alto; più colonne lo rendono più largo.

```csharp
// Step 3: Set the number of columns for the PDF417 code
barcodeGenerator.Parameters.Barcode.Pdf417.Columns = 3;
```

Dopo aver configurato le colonne, puoi generare l'immagine in qualsiasi formato supportato (PNG, JPEG, BMP, ecc.). PNG è senza perdita e funziona bene nella maggior parte degli scenari UI.

---

## Come ridurre le dimensioni del codice a barre – abilitare la modalità compatta

Quando ti serve un ingombro minore, abilita la **modalità compatta** troncando il codice a barre. Questo rimuove i padding inutili e riduce la dimensione finale dell'immagine senza compromettere l'integrità dei dati.

```csharp
// Step 4: Enable compact mode by truncating the barcode (reduces size)
barcodeGenerator.Parameters.Barcode.Pdf417.Truncate = true;
```

*Consiglio*: la modalità compatta è particolarmente utile per le applicazioni mobili, dove lo spazio sullo schermo è limitato.

---

## Salvataggio del codice a barre generato – passo finale

Infine, scrivi il codice a barre su un file. Il metodo `Save` accetta un percorso file e un enum del formato immagine.

```csharp
// Step 5: Save the generated barcode as a PNG image
string outputPath = @"C:\Barcodes\CompactPdf417.png";
barcodeGenerator.Save(outputPath, BarCodeImageFormat.Png);
```

Quando esegui il programma, `CompactPdf417.png` conterrà un codice a barre PDF417 nitido che rispetta le impostazioni di dimensione da te definite.

---

## Esempio completo, eseguibile

Unendo tutti i pezzi ottieni un programma autonomo che puoi copiare, incollare ed eseguire:

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Create the generator with the desired text
        BarcodeGenerator barcodeGenerator = new BarcodeGenerator(
            EncodeTypes.Pdf417,
            "Åspóse.Barcóde©");

        // Set module size (how to set barcode size)
        barcodeGenerator.Parameters.Barcode.XDimension.Pixels = 2;

        // Choose column count (affects overall dimensions)
        barcodeGenerator.Parameters.Barcode.Pdf417.Columns = 3;

        // Reduce visual footprint (how to reduce barcode size)
        barcodeGenerator.Parameters.Barcode.Pdf417.Truncate = true;

        // Save as PNG (how to generate barcode image)
        string outputPath = @"C:\Barcodes\CompactPdf417.png";
        barcodeGenerator.Save(outputPath, BarCodeImageFormat.Png);

        Console.WriteLine($"Barcode saved to {outputPath}");
    }
}
```

**Output previsto**: la console stampa il percorso del file e l'immagine PNG mostra un codice a barre PDF417 compatto che codifica la stringa `"Åspóse.Barcóde©"`.

---

## Domande frequenti e gestione dei casi limite

| Domanda | Risposta |
|----------|----------|
| *Cosa succede se i dati contengono più caratteri di quanti ne possa contenere un singolo simbolo PDF417?* | PDF417 suddivide automaticamente i dati in più righe. Puoi aumentare `Columns` o lasciare che la libreria gestisca l'overflow delle righe. |
| *Posso modificare il livello di correzione degli errori?* | Sì. Usa `barcodeGenerator.Parameters.Barcode.Pdf417.ErrorLevel = Pdf417ErrorLevel.Level3;` (Level0–Level8). Livelli più alti aumentano la ridondanza ma anche le dimensioni. |
| *Come genero un codice a barre con sfondo trasparente?* | Imposta `barcodeGenerator.Parameters.Barcode.BackgroundColor = System.Drawing.Color.Transparent;` prima di chiamare `Save`. |
| *Unicode è supportato?* | Assolutamente. L'esempio utilizza caratteri come `Å` e `©`. La libreria li codifica internamente in UTF‑8. |
| *Cosa fare se ho bisogno di un JPEG invece di un PNG?* | Sostituisci `BarCodeImageFormat.Png` con `BarCodeImageFormat.Jpeg`. Regola la qualità tramite `barcodeGenerator.Parameters.Image.JpegQuality`. |

Queste risposte anticipano gli scenari “cosa succede se…” che gli sviluppatori incontrano spesso quando lavorano con la generazione di codici a barre.

---

## Best practice e consigli sulle prestazioni

* **Riutilizza il generatore** se devi creare molti codici a barre in un ciclo—modifica solo la proprietà `CodeText` invece di ricreare l'oggetto.
* **Cache i valori di XDimension** quando generi codici a barre per la stessa DPI della stampante, così da evitare ricalcoli inutili.
* **Convalida i dati di input** prima della codifica; PDF417 lancia un'eccezione per stringhe nulle o vuote.
* **Rilascia gli oggetti** al termine (ad esempio, avvolgi il generatore in un blocco `using`) per liberare rapidamente le risorse native.

---

## Prossimi passi

Ora che sai **come generare l'immagine del codice a barre**, **come ridurre le dimensioni del codice a barre** e **come impostare le dimensioni del codice a barre**, puoi approfondire argomenti correlati:

* **Incorporare il codice a barre in un PDF** – usa Aspose.PDF per posizionare il PNG direttamente su una pagina del documento.
* **Scansionare codici a barre PDF417** – integra `BarcodeReader` di Aspose.BarCode per decodificare l'immagine appena creata.
* **Generazione dinamica di codici a barre in ASP.NET Core** – restituisci il PNG come risposta HTTP per una resa on‑the‑fly.

Ognuna di queste estensioni si basa sui concetti trattati in questa guida e amplia l'utilità del tuo flusso di lavoro con i codici a barre.

---

## Conclusione

Ora disponi di un metodo completo e pronto per la produzione per **generare codici a barre PDF417 in C#**. Configurando le dimensioni dei moduli, il numero di colonne e la modalità compatta controlli **come impostare le dimensioni del codice a barre** e **come ridurre le dimensioni del codice a barre**, mentre la chiamata `Save` mostra **come generare l'immagine del codice a barre** in formato PNG. Sperimenta con impostazioni diverse, integra il codice nei tuoi servizi e goditi una generazione affidabile di codici a barre senza strumenti esterni.

## Cosa dovresti imparare dopo?

I tutorial seguenti trattano argomenti strettamente correlati che si basano sulle tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi e funzionanti con spiegazioni passo‑passo per aiutarti a padroneggiare ulteriori funzionalità dell'API e a esplorare approcci alternativi di implementazione nei tuoi progetti.

- [Come generare il codice a barre PDF417 in C# e impostare la dimensione del codice a barre](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-and-set-barcode-size/)
- [Come generare il codice a barre PDF417 in C# – guida passo‑passo](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-step-by-step-guide/)
- [Come generare il micro PDF417 in C# – guida passo‑passo](/barcode/english/net/compact-pdf417-encoding/how-to-generate-micro-pdf417-barcode-in-c-step-by-step-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}