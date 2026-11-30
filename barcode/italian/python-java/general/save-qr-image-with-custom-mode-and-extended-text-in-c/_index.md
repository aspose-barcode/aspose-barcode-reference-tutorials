---
category: general
date: 2026-11-30
description: Salva l'immagine QR in C# impostando la modalità QR, personalizzando
  il codice a barre e creando un QR code esteso con testo UTF‑8.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- save QR image
- how set QR mode
- how customize QR
- create extended QR code
- how to add UTF8
language: it
lastmod: 2026-11-30
og_description: Salva l'immagine QR in C# impostando la modalità QR, personalizzando
  il codice a barre e aggiungendo testo UTF‑8 per creare un QR code esteso.
og_image_alt: Screenshot showing a saved QR image generated with custom mode and extended
  text
og_title: Salva immagine QR con modalità personalizzata in C#
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Save QR image in C# by setting QR mode, customizing the barcode, and
    creating an extended QR code with UTF‑8 text.
  headline: Save QR image with custom mode and extended text in C#
  type: TechArticle
- description: Save QR image in C# by setting QR mode, customizing the barcode, and
    creating an extended QR code with UTF‑8 text.
  name: Save QR image with custom mode and extended text in C#
  steps:
  - name: Prerequisites
    text: '- .NET 6.0 or later (the sample targets .NET 6) - Aspose.BarCode for .NET
      NuGet package (`Install-Package Aspose.BarCode`) - An IDE or editor of your
      choice (Visual Studio, VS Code, Rider, etc.)'
  - name: Full source code
    text: '```csharp using System; using Aspose.BarCode.Generation; using Aspose.BarCode.Encoding;'
  - name: How to set QR mode for extended codetext
    text: 'The QR specification defines several encoding modes (Numeric, Alphanumeric,
      Byte, Kanji). When you need to mix character sets, you must enable the **ExtendedCodetext**
      mode:'
  - name: How to customize QR appearance
    text: 'Customizing a QR code is more than just changing its size. You can control:'
  - name: Create extended QR code with multiple encodings
    text: 'The `QrExtCodetextBuilder` abstracts the low‑level ECI syntax. Each call
      to `AddECICodetext` creates a segment:'
  - name: How to add UTF‑8 text to a QR code
    text: 'Adding UTF‑8 is a single line:'
  - name: Verify that the image was saved
    text: 'After running the program, you should see a file named `QrEncodeModeExtendedCodetext.png`
      in the execution directory. Opening the file reveals a QR symbol with three
      distinct text blocks encoded inside it. Scanning the code with a modern QR reader
      displays:'
  type: HowTo
tags:
- QR code
- C#
- Aspose.BarCode
- barcode generation
title: Salva immagine QR con modalità personalizzata e testo esteso in C#
url: /it/python-java/general/save-qr-image-with-custom-mode-and-extended-text-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Salva immagine QR con modalità personalizzata e testo esteso in C#

Se hai bisogno di **salvare l'immagine QR** controllando la modalità di codifica, questa guida ti mostra esattamente come farlo. Imparerai a impostare la modalità QR, personalizzare l'aspetto del codice a barre e creare un codice QR esteso che mescola diversi set di caratteri, incluso il testo UTF‑8.

Generare un codice QR che contiene diverse codifiche è utile quando vuoi incorporare dati multilingue in un unico simbolo. L'esempio seguente utilizza la libreria Aspose.BarCode per .NET, ma i concetti si applicano a qualsiasi API di generazione QR che supporta il codetext esteso.

## Salva immagine QR – guida passo‑passo

Le sezioni seguenti ti guidano attraverso ogni azione necessaria. Ogni frammento di codice è completo e pronto per l'esecuzione.

### Prerequisiti

- .NET 6.0 o successivo (l'esempio è destinato a .NET 6)
- Pacchetto NuGet Aspose.BarCode per .NET (`Install-Package Aspose.BarCode`)
- Un IDE o editor a tua scelta (Visual Studio, VS Code, Rider, ecc.)

### Codice sorgente completo

```csharp
using System;
using Aspose.BarCode.Generation;
using Aspose.BarCode.Encoding;

namespace QRCodeDemo
{
    class Program
    {
        static void Main()
        {
            // Step 1: Build an extended codetext that mixes several encodings
            QrExtCodetextBuilder qrBuilder = new QrExtCodetextBuilder();

            // Add an ECI segment for Windows‑1251 (Cyrillic) text
            qrBuilder.AddECICodetext(ECIEncodings.Win1251, "Aspose");

            // Add an ECI segment for UTF‑8 text – this answers the “how to add UTF8” question
            qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");

            // Add an ECI segment for UTF‑16BE text
            qrBuilder.AddECICodetext(ECIEncodings.UTF16BE, "を行く");

            // Append plain (non‑ECI) text at the end of the QR code
            qrBuilder.AddPlainCodetext("!!!");

            // Step 2: Create a QR barcode generator using the extended codetext
            BarcodeGenerator generator = new BarcodeGenerator(
                EncodeTypes.QR,
                qrBuilder.GetExtendedCodetext()
            );

            // Step 3: Configure the QR mode – this shows “how set QR mode”
            generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ExtendedCodetext;

            // Step 4: Customize visual appearance – this demonstrates “how customize QR”
            generator.Parameters.Barcode.XDimension.Pixels = 4; // size of a single module
            generator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "ExtendedCodetext mode";

            // Step 5: Save the generated QR code image – the core “save QR image” operation
            string outputPath = "QrEncodeModeExtendedCodetext.png";
            generator.Save(outputPath, BarCodeImageFormat.Png);

            Console.WriteLine($"QR code saved to {outputPath}");
        }
    }
}
```

**Cosa fa il programma**

1. **Crea un builder per il testo del codice QR esteso** – il `QrExtCodetextBuilder` ti consente di concatenare più segmenti ECI (Extended Channel Interpretations).
2. **Aggiungi ECIs** per Windows‑1251, UTF‑8 e UTF‑16BE, mostrando esattamente **come aggiungere testo UTF8** accanto ad altre codifiche.
3. **Aggiungi testo semplice** (`"!!!"`) che non richiede un marcatore ECI.
4. **Istanzia `BarcodeGenerator`** con `EncodeTypes.QR` e il codetext combinato.
5. **Imposta la modalità di codifica QR** su `ExtendedCodetext`, rispondendo a **come impostare la modalità QR**.
6. **Personalizza il codice a barre** – dimensione dei pixel e testo visualizzato leggibile dall'uomo illustrano **come personalizzare QR**.
7. **Salva l'immagine QR** come file PNG, soddisfacendo l'obiettivo principale di **salvare l'immagine QR**.

### Come impostare la modalità QR per codetext esteso

La specifica QR definisce diverse modalità di codifica (Numeric, Alphanumeric, Byte, Kanji). Quando è necessario mescolare set di caratteri, devi abilitare la modalità **ExtendedCodetext**:

```csharp
generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ExtendedCodetext;
```

Impostare questa proprietà indica al generatore di rispettare i marcatori ECI aggiunti con `QrExtCodetextBuilder`. Senza questa modalità, la libreria tratterebbe l'intera stringa come una singola sequenza di byte, perdendo il layout multilingue previsto.

### Come personalizzare l'aspetto del QR

Personalizzare un codice QR è più che cambiare la sua dimensione. Puoi controllare:

| Proprietà                              | Effetto |
|----------------------------------------|---------|
| `XDimension.Pixels`                    | Larghezza di un singolo modulo QR (pixel) |
| `CodeTextParameters.TwoDDisplayText`  | Testo mostrato sotto il simbolo QR |
| `BarCodeColor` (optional)             | Colore di primo piano delle barre |
| `BackgroundColor` (optional)          | Colore di riempimento dello sfondo |

Esempio dal codice:

```csharp
generator.Parameters.Barcode.XDimension.Pixels = 4;
generator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "ExtendedCodetext mode";
```

Queste impostazioni ti forniscono un codice QR sia leggibile che esteticamente allineato con la tua interfaccia utente.

### Crea un codice QR esteso con più codifiche

`QrExtCodetextBuilder` astrae la sintassi ECI di basso livello. Ogni chiamata a `AddECICodetext` crea un segmento:

```csharp
qrBuilder.AddECICodetext(ECIEncodings.Win1251, "Aspose");
qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");
qrBuilder.AddECICodetext(ECIEncodings.UTF16BE, "を行く");
```

- **Win1251** – utile per script cirillici.  
- **UTF‑8** – copre la maggior parte delle lingue moderne, ed è per questo che spesso chiedi **come aggiungere UTF8**.  
- **UTF‑16BE** – richiesto per alcuni caratteri dell'Est asiatico.

Quando viene chiamato `GetExtendedCodetext()`, il builder restituisce una singola stringa che contiene i marcatori ECI appropriati. Il generatore QR quindi incorpora ogni segmento esattamente come lo hai definito.

### Come aggiungere testo UTF‑8 a un codice QR

Aggiungere UTF‑8 è una singola riga:

```csharp
qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");
```

Poiché il generatore QR è già in modalità **ExtendedCodetext**, il segmento UTF‑8 viene codificato usando l'identificatore ECI corretto (26). Questo garantisce che gli scanner che comprendono gli ECIs decodifichino correttamente il testo.

### Verifica che l'immagine sia stata salvata

Dopo aver eseguito il programma, dovresti vedere un file chiamato `QrEncodeModeExtendedCodetext.png` nella directory di esecuzione. Aprire il file rivela un simbolo QR con tre blocchi di testo distinti codificati al suo interno. Scansionare il codice con un lettore QR moderno mostra:

```
Aspose
常に先
を行く!!!
```

Se il file manca, verifica nuovamente che l'applicazione abbia i permessi di scrittura sulla cartella di destinazione.

## Problemi comuni e consigli professionali

- **Non dimenticare di impostare `QrEncodeMode`** – senza questo, i marcatori ECI vengono ignorati e il QR diventa un semplice flusso di byte.
- **La dimensione dei pixel è importante** – un valore inferiore a 2 px può rendere il simbolo illeggibile su display a bassa risoluzione.
- **UTF‑8 vs UTF‑16** – scegli UTF‑8 a meno che non abbia un requisito specifico per UTF‑16, poiché UTF‑8 produce un simbolo QR più piccolo.
- **Test** – testa sempre il codice QR generato con almeno due diverse app di scansione (ad esempio, Android Camera, ZXing) per confermare che tutti i segmenti ECI siano interpretati correttamente.

## Conclusione

Ora sai come **salvare l'immagine QR** controllando la modalità QR, personalizzando le proprietà visive e creando un **codice QR esteso** che mescola diverse codifiche di caratteri, incluso **come aggiungere testo UTF8**. L'esempio completo dimostra ogni passo, dalla costruzione del codetext esteso alla persistenza del file PNG finale.

Da qui puoi esplorare:

- Aggiungere livelli di correzione errori (`generator.Parameters.Barcode.QR.ErrorLevel`)
- Incorporare loghi o immagini all'interno del simbolo QR
- Generare altri codici a barre 2‑D (DataMatrix, Aztec) con tecniche di testo esteso simili

Sentiti libero di sperimentare con diversi ECIs, dimensioni dei moduli e colori per adattarli al branding della tua applicazione. Buon coding!

## Cosa dovresti imparare dopo?

I seguenti tutorial coprono argomenti strettamente correlati che si basano sulle tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi e funzionanti con spiegazioni passo‑passo per aiutarti a padroneggiare funzionalità API aggiuntive ed esplorare approcci di implementazione alternativi nei tuoi progetti.

- [Come salvare il codice a barre come immagine – guida completa C#](/barcode/english/net/compact-pdf417-encoding/how-to-save-barcode-as-an-image-complete-c-guide/)
- [Crea immagine di codice a barre e salva in formato PNG in C# con Aspose.BarCode](/barcode/english/net/one-dimensional-barcode-types/create-barcode-image-and-save-png-format-in-c/)
- [Come generare immagine QR Code in Python con Aspose.Barcode – Guida completa](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}