---
category: general
date: 2026-11-30
description: Il tutorial del generatore di codici a barre QR bytes mostra come codificare
  dati byte grezzi e personalizzare le dimensioni del codice QR usando Aspose.BarCode
  in C#. Impara passo passo.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- barcode generator qr bytes
- customize qr code size
language: it
lastmod: 2026-11-30
og_description: Il tutorial “barcode generator qr bytes” spiega come codificare byte
  grezzi e personalizzare le dimensioni del codice QR con Aspose.BarCode. Segui l’esempio
  completo in C#.
og_image_alt: barcode generator QR bytes example showing a generated QR code in C#
og_title: Generatore di codici a barre QR in C# – guida completa
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: barcode generator qr bytes tutorial shows how to encode raw byte data
    and customize QR code size using Aspose.BarCode in C#. Learn step‑by‑step.
  headline: How to use barcode generator QR bytes in C#
  type: TechArticle
- description: barcode generator qr bytes tutorial shows how to encode raw byte data
    and customize QR code size using Aspose.BarCode in C#. Learn step‑by‑step.
  name: How to use barcode generator QR bytes in C#
  steps:
  - name: '**Define raw bytes** – The `rawBytes` array contains the exact byte values
      you want the QR code to represent. Using the *bytes* mode ensures no character‑set
      conversion alters the data.'
    text: '**Define raw bytes** – The `rawBytes` array contains the exact byte values
      you want the QR code to represent. Using the *bytes* mode ensures no character‑set
      conversion alters the data.'
  - name: '**Convert to a string** – Aspose.BarCode expects a `string` input. The
      `StringBuilder` loop casts each byte to a `char` and builds the string without
      changing the underlying values.'
    text: '**Convert to a string** – Aspose.BarCode expects a `string` input. The
      `StringBuilder` loop casts each byte to a `char` and builds the string without
      changing the underlying values.'
  - name: '**Instantiate `BarcodeGenerator`** – The constructor receives `EncodeTypes.QR`
      to indicate a QR barcode and the `dataToEncode` string.'
    text: '**Instantiate `BarcodeGenerator`** – The constructor receives `EncodeTypes.QR`
      to indicate a QR barcode and the `dataToEncode` string.'
  - name: '**Customize QR code size** – `XDimension.Pixels` controls how many pixels
      each QR module occupies. Increasing this value makes the QR code larger and
      easier to scan on low‑resolution displays. The default is 2 pixels; setting
      it to 4 pixels doubles the overall size.'
    text: '**Customize QR code size** – `XDimension.Pixels` controls how many pixels
      each QR module occupies. Increasing this value makes the QR code larger and
      easier to scan on low‑resolution displays. The default is 2 pixels; setting
      it to 4 pixels doubles the overall size.'
  - name: '**Set encode mode to Bytes** – `QrEncodeMode.Bytes` tells the generator
      to treat the input as raw bytes rather than trying to interpret it as text or
      numeric data.'
    text: '**Set encode mode to Bytes** – `QrEncodeMode.Bytes` tells the generator
      to treat the input as raw bytes rather than trying to interpret it as text or
      numeric data.'
  - name: '**Add a label** – `TwoDDisplayText` places a human‑readable caption underneath
      the QR symbol, which can be useful for debugging or user interfaces.'
    text: '**Add a label** – `TwoDDisplayText` places a human‑readable caption underneath
      the QR symbol, which can be useful for debugging or user interfaces.'
  - name: '**Save as PNG** – The `Save` method writes the QR code to a file. You can
      change the format to `Jpeg`, `Bmp`, or `Svg` by using a different `BarCodeImageFormat`
      value.'
    text: '**Save as PNG** – The `Save` method writes the QR code to a file. You can
      change the format to `Jpeg`, `Bmp`, or `Svg` by using a different `BarCodeImageFormat`
      value.'
  type: HowTo
- questions:
  - answer: The generator will produce a QR code that encodes an empty string. Scanners
      return no data, which is a valid outcome. You may want to validate the input
      before creating the barcode.
    question: What if the byte array is empty?
  - answer: QR codes support mixed modes, but when you set `QrEncodeMode.Bytes`, the
      library treats the entire payload as raw bytes. To mix, keep the mode at `Auto`
      and let the library decide.
    question: Can I combine bytes with text?
  - answer: Use `qrGenerator.Parameters.Barcode.QR.ErrorLevel = QRCorrectionLevel.High;`
      (or `Medium`, `Quartile`, `Low`). Higher correction levels increase resilience
      to damage but reduce data capacity.
    question: How do I change the error‑correction level?
  - answer: No. Replace `BarCodeImageFormat.Png` with `Jpeg`, `Bmp`, or `Svg` depending
      on your downstream requirements.
    question: Is the PNG format mandatory?
  type: FAQPage
tags:
- QR code
- barcode
- C#
title: Come usare i byte QR del generatore di codici a barre in C#
url: /it/python-java/general/how-to-use-barcode-generator-qr-bytes-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Come utilizzare barcode generator QR bytes in C#

Se hai bisogno di lavorare con dati byte grezzi in un codice QR, l'approccio **barcode generator QR bytes** ti consente di codificare esattamente ciò che fornisci. Questo tutorial ti guida nella creazione di un codice QR da un array di byte e nella **personalizzazione delle dimensioni del codice QR** in C#.

Imparerai come preparare il payload di byte, configurare il generatore, regolare le dimensioni dei moduli e salvare il risultato come immagine. La guida presuppone che tu abbia la libreria Aspose.BarCode per .NET installata e una conoscenza di base della sintassi C#.

## Cosa ti servirà

- .NET 6.0 o successivo (il codice funziona anche con .NET Framework 4.6+)
- Aspose.BarCode per .NET (pacchetto NuGet `Aspose.BarCode`)
- Qualsiasi IDE che supporti C# (Visual Studio, Rider, VS Code, ecc.)

Avere questi prerequisiti garantisce che l'esempio venga compilato senza configurazioni aggiuntive.

## Come utilizzare barcode generator QR bytes in C#

Di seguito trovi un programma completo e eseguibile che dimostra il flusso di lavoro **barcode generator QR bytes** e mostra come **personalizzare le dimensioni del codice QR**.

```csharp
using System;
using System.Text;
using Aspose.BarCode.Generation;

namespace QrBytesExample
{
    class Program
    {
        static void Main()
        {
            // Step 1: Define the raw data to encode (bytes mode)
            byte[] rawBytes = { 0xFF, 0xFE, 0xFD, 0xFC, 0xFB, 0xFA, 0xF9 };

            // Step 2: Convert the byte array to a string that the generator can consume
            StringBuilder sb = new StringBuilder();
            foreach (byte b in rawBytes)
                sb.Append((char)b);
            string dataToEncode = sb.ToString();

            // Step 3: Create a QR barcode generator with the prepared data
            BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, dataToEncode);

            // Step 4: Adjust the size of the QR modules (pixels per module)
            // This is where we **customize QR code size**.
            qrGenerator.Parameters.Barcode.XDimension.Pixels = 4; // 4 pixels per module

            // Step 5: Set the encoding mode to Bytes so the raw byte values are used directly
            qrGenerator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.Bytes;

            // Step 6: Provide a human‑readable label that will appear below the QR code
            qrGenerator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "Bytes mode";

            // Step 7: Save the generated QR code as a PNG image
            qrGenerator.Save("QrEncodeModeBytes.png", BarCodeImageFormat.Png);

            Console.WriteLine("QR code generated successfully: QrEncodeModeBytes.png");
        }
    }
}
```

### Spiegazione di ogni passaggio

1. **Definisci i byte grezzi** – L'array `rawBytes` contiene i valori byte esatti che desideri che il codice QR rappresenti. L'uso della modalità *bytes* garantisce che nessuna conversione di set di caratteri alteri i dati.

2. **Converti in una stringa** – Aspose.BarCode si aspetta un input di tipo `string`. Il ciclo `StringBuilder` converte ogni byte in un `char` e costruisce la stringa senza modificare i valori sottostanti.

3. **Istanzia `BarcodeGenerator`** – Il costruttore riceve `EncodeTypes.QR` per indicare un codice QR e la stringa `dataToEncode`.

4. **Personalizza le dimensioni del codice QR** – `XDimension.Pixels` controlla quanti pixel occupa ogni modulo QR. Aumentare questo valore rende il codice QR più grande e più facile da scansionare su display a bassa risoluzione. Il valore predefinito è 2 pixel; impostarlo a 4 pixel raddoppia le dimensioni complessive.

5. **Imposta la modalità di codifica su Bytes** – `QrEncodeMode.Bytes` indica al generatore di trattare l'input come byte grezzi anziché cercare di interpretarlo come testo o dati numerici.

6. **Aggiungi un'etichetta** – `TwoDDisplayText` posiziona una didascalia leggibile dall'uomo sotto il simbolo QR, utile per il debug o le interfacce utente.

7. **Salva come PNG** – Il metodo `Save` scrive il codice QR su un file. Puoi cambiare il formato in `Jpeg`, `Bmp` o `Svg` utilizzando un valore diverso di `BarCodeImageFormat`.

#### Output previsto

Eseguendo il programma viene creato un file chiamato **QrEncodeModeBytes.png** nella cartella di output del progetto. L'immagine contiene un codice QR che, una volta scansionato, restituisce la sequenza di byte originale. La didascalia “Bytes mode” appare sotto il simbolo.

![esempio di barcode generator QR bytes](images/qr-example.png){: .align-center alt="esempio di barcode generator QR bytes"}

## Personalizza le dimensioni del codice QR con XDimension

Le dimensioni di un codice QR sono determinate da due fattori:

| Fattore                         | Come regolare                                 |
|--------------------------------|-----------------------------------------------|
| **Dimensione pixel del modulo**          | `qrGenerator.Parameters.Barcode.XDimension.Pixels = <int>` |
| **Dimensioni complessive dell'immagine**  | Usa `qrGenerator.Save(..., BarCodeImageFormat.Png, new Size(width, height))` (opzionale) |

Aumentare `Pixels` dal valore predefinito **2** a **4** (come mostrato nell'esempio) raddoppia la larghezza e l'altezza della matrice QR. Se ti serve un codice QR che si adatti a un'area di stampa specifica, sperimenta valori tra **2** e **10**. Valori più alti migliorano la leggibilità sugli schermi ma aumentano la dimensione del file.

**Consiglio professionale:** Quando prevedi di incorporare il codice QR in un PDF o stamparlo su un'etichetta, imposta `Pixels` a un valore che corrisponda al DPI di destinazione. Per la stampa a 300 DPI, una dimensione pixel di **6** o **8** solitamente produce risultati nitidi.

## Gestisci casi limite e domande comuni

- **Cosa succede se l'array di byte è vuoto?**  
  Il generatore produrrà un codice QR che codifica una stringa vuota. Gli scanner non restituiscono dati, il che è un risultato valido. Potresti voler convalidare l'input prima di creare il codice a barre.

- **Posso combinare byte con testo?**  
  I codici QR supportano modalità miste, ma quando imposti `QrEncodeMode.Bytes`, la libreria tratta l'intero payload come byte grezzi. Per mescolare, mantieni la modalità su `Auto` e lascia che la libreria decida.

- **Come modifico il livello di correzione degli errori?**  
  Usa `qrGenerator.Parameters.Barcode.QR.ErrorLevel = QRCorrectionLevel.High;` (o `Medium`, `Quartile`, `Low`). Livelli di correzione più alti aumentano la resilienza ai danni ma riducono la capacità di dati.

- **Il formato PNG è obbligatorio?**  
  No. Sostituisci `BarCodeImageFormat.Png` con `Jpeg`, `Bmp` o `Svg` a seconda dei requisiti successivi.

## Elenco completo del codice sorgente

Per comodità, ecco l'intero programma in un unico blocco. Copialo in un nuovo progetto console, aggiungi il pacchetto NuGet Aspose.BarCode e esegui.

```csharp
using System;
using System.Text;
using Aspose.BarCode.Generation;

namespace QrBytesExample
{
    class Program
    {
        static void Main()
        {
            byte[] rawBytes = { 0xFF, 0xFE, 0xFD, 0xFC, 0xFB, 0xFA, 0xF9 };
            StringBuilder sb = new StringBuilder();
            foreach (byte b in rawBytes)
                sb.Append((char)b);
            string dataToEncode = sb.ToString();

            BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, dataToEncode);
            qrGenerator.Parameters.Barcode.XDimension.Pixels = 4;
            qrGenerator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.Bytes;
            qrGenerator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "Bytes mode";
            qrGenerator.Save("QrEncodeModeBytes.png", BarCodeImageFormat.Png);

            Console.WriteLine("QR code generated successfully: QrEncodeModeBytes.png");
        }
    }
}
```

## Conclusione

Ora disponi di una soluzione completa **barcode generator QR bytes** che codifica dati byte grezzi e ti permette di **personalizzare le dimensioni del codice QR** tramite la proprietà `XDimension.Pixels`. Regolando la dimensione dei pixel e, facoltativamente, il livello di correzione degli errori, puoi generare codici QR che soddisfano le esigenze visive e

## Cosa dovresti imparare dopo?

I tutorial seguenti coprono argomenti strettamente correlati che si basano sulle tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi e funzionanti con spiegazioni passo passo per aiutarti a padroneggiare funzionalità API aggiuntive ed esplorare approcci di implementazione alternativi nei tuoi progetti.

- [Come codificare byte Aztec usando Barcode Generator .NET](/barcode/english/net/aztec-barcode-encoding/aztec-bytes-encoding/)
- [Come utilizzare la generazione di barcode Aspose per personalizzare le dimensioni del barcode in C#](/barcode/english/python-java/general/how-to-use-aspose-barcode-generation-to-customize-barcode-si/)
- [Tutorial di Barcode Generator: creare e personalizzare i barcode](/barcode/english/python-java/general/barcode-generator-tutorial-create-and-customize-barcodes/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}