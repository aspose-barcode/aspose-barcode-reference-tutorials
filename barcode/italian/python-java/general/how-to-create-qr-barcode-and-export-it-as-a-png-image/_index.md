---
category: general
date: 2026-11-30
description: Crea un codice a barre QR in C# e salvalo come immagine PNG. Scopri come
  generare QR, generare micro QR e creare un'immagine QR con Aspose.BarCode.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create QR barcode
- how to generate QR
- generate micro QR
- create QR image
language: it
lastmod: 2026-11-30
og_description: Crea un codice QR in C# e salvalo come immagine PNG. Segui questa
  guida passo passo per imparare a generare QR, generare micro QR e creare un'immagine
  QR.
og_image_alt: Screenshot of a generated QR barcode saved as a PNG file
og_title: Come creare un codice QR e esportarlo come immagine PNG
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Create QR barcode in C# and save it as a PNG image. Learn how to generate
    QR, generate micro QR, and create QR image with Aspose.BarCode.
  headline: How to create QR barcode and export it as a PNG image
  type: TechArticle
- description: Create QR barcode in C# and save it as a PNG image. Learn how to generate
    QR, generate micro QR, and create QR image with Aspose.BarCode.
  name: How to create QR barcode and export it as a PNG image
  steps:
  - name: '**Validate input length** before assigning it to the generator. If the
      string exceeds the capacity of the chosen version, the library throws an exception.'
    text: '**Validate input length** before assigning it to the generator. If the
      string exceeds the capacity of the chosen version, the library throws an exception.'
  - name: '**Wrap the generation in a `try/catch` block** to surface meaningful errors
      (e.g., out‑of‑memory, invalid path).'
    text: '**Wrap the generation in a `try/catch` block** to surface meaningful errors
      (e.g., out‑of‑memory, invalid path).'
  - name: '**Cache the generator** if you need to produce many QR codes with the same
      settings; only the payload string needs to change.'
    text: '**Cache the generator** if you need to produce many QR codes with the same
      settings; only the payload string needs to change.'
  - name: '**Dispose of the generator** when done (it implements `IDisposable`) to
      free native resources:'
    text: '**Dispose of the generator** when done (it implements `IDisposable`) to
      free native resources:'
  type: HowTo
tags:
- QR code
- C#
- Aspose.BarCode
- barcode generation
title: Come creare un codice QR e esportarlo come immagine PNG
url: /it/python-java/general/how-to-create-qr-barcode-and-export-it-as-a-png-image/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Come creare un codice a barre QR ed esportarlo come immagine PNG

Se hai bisogno di **creare un codice a barre QR** in un'applicazione .NET, questa guida ti mostra esattamente **come generare codici QR**, configurare una versione **Micro QR** e **creare file immagine QR** che possono essere usati in report, app mobile o materiale stampato. La soluzione funziona con l'ultima versione di Aspose.BarCode per .NET (v23.9) e richiede solo poche righe di codice C#.

Al termine di questo tutorial avrai un file PNG pronto all'uso che contiene un Micro QR (M4) che codifica il testo “ASPOSE”. Lo stesso approccio funziona per qualsiasi stringa, qualsiasi versione QR e qualsiasi formato immagine supportato.

## Prerequisiti

Prima di scrivere il codice, assicurati di avere:

| Requisito | Motivo |
|-------------|--------|
| .NET 6.0 SDK o successivo | Fornisce l'ambiente di runtime per i progetti C#. |
| Visual Studio 2022 (o qualsiasi IDE che supporti .NET) | Facilita la creazione del progetto e il debug. |
| Pacchetto NuGet Aspose.BarCode per .NET | Fornisce la classe `BarcodeGenerator` usata nell'esempio. |
| Permesso di scrittura nella cartella di destinazione | Necessario perché `qrGenerator.Save(...)` abbia successo. |

Puoi aggiungere il pacchetto NuGet con il seguente comando CLI:

```bash
dotnet add package Aspose.BarCode
```

> **Suggerimento professionale:** Se lavori in una pipeline CI/CD, fissa la versione del pacchetto per evitare modifiche inattese che potrebbero rompere il codice.

## Passo 1: Inizializzare il generatore di codici a barre QR

La prima riga crea un'istanza di `BarcodeGenerator` che sa di dover produrre un codice QR (`EncodeTypes.QR`) e che il payload codificato è la stringa `"ASPOSE"`.

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

// Step 1 – create the QR barcode generator with the desired text
BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, "ASPOSE");
```

**Perché è importante:**  
`EncodeTypes.QR` indica alla libreria di utilizzare la simbologia QR. Se ometti questo argomento, il generatore tornerà al valore predefinito (Code128) e l'immagine risultante non sarà leggibile come codice QR.

## Passo 2: Definire la dimensione del modulo (dimensione in pixel)

Un codice QR è composto da moduli quadrati. La proprietà `XDimension` controlla quanti pixel occupa ciascun modulo. Impostandola a `4` ottieni un modulo di 4 × 4 pixel, che bilancia leggibilità sullo schermo e dimensione del file.

```csharp
// Step 2 – adjust the size of each QR module (pixel dimension)
qrGenerator.Parameters.Barcode.XDimension.Pixels = 4;
```

**Perché è importante:**  
Se la dimensione del modulo è troppo piccola (ad esempio 1 pixel), il codice può diventare illeggibile su display a bassa risoluzione. Al contrario, un modulo molto grande (ad esempio 10 pixel) ingrandisce inutilmente l'immagine senza apportare benefici pratici.

## Passo 3: Scegliere la versione Micro QR necessaria

I codici Micro QR esistono in quattro versioni (M1‑M4). La versione M4 può memorizzare fino a 35 caratteri numerici o 21 caratteri alfanumerici, rendendola ideale per identificatori brevi. La riga seguente forza il generatore a utilizzare **la versione Micro QR M4**.

```csharp
// Step 3 – select the specific Micro QR version (M4) to control data capacity
qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.VersionM4;
```

**Perché è importante:**  
Senza impostare esplicitamente la versione, la libreria sceglie la versione più piccola che contiene i dati. Per layout deterministici—soprattutto quando è necessario un conteggio di moduli noto per allinearlo ad altri elementi grafici—specificare `VersionM4` garantisce le stesse dimensioni ogni volta.

## Passo 4: Salvare il codice a barre come immagine PNG

L'ultimo passo scrive il codice QR generato su disco. PNG è loss‑less, il che preserva i bordi nitidi richiesti per una scansione affidabile.

```csharp
// Step 4 – save the generated QR code as a PNG image
qrGenerator.Save("YOUR_DIRECTORY/QRVersionM4.png", BarCodeImageFormat.Png);
```

> **Importante:** Sostituisci `YOUR_DIRECTORY` con un percorso assoluto o relativo che esista sulla macchina che esegue il codice. Il metodo `Save` lancerà una `DirectoryNotFoundException` se la cartella non esiste.

### Output previsto

Dopo l'esecuzione del programma, troverai un file chiamato **QRVersionM4.png** nella cartella di destinazione. Aprendolo con qualsiasi visualizzatore di immagini vedrai un Micro QR (M4) pulito che codifica la parola “ASPOSE”. Scansionando l'immagine con un lettore QR per smartphone otterrai lo stesso testo.

![QR code generated by Aspose.BarCode showing the text “ASPOSE”. The image is saved as a PNG file.](/images/qr-version-m4.png){: .center width="250"}

*Testo alternativo dell'immagine (per SEO e accessibilità):* **Codice a barre QR generato con Aspose.BarCode che mostra come creare un codice a barre QR e salvarlo come immagine PNG**.

## Esempio completo, eseguibile

Di seguito trovi un'applicazione console autonoma che combina tutti e quattro i passaggi. Copia il codice in un nuovo file `Program.cs`, ripristina i pacchetti NuGet e avvialo.

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

namespace QrBarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // 1️⃣ Create the QR barcode generator with the desired text
            BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, "ASPOSE");

            // 2️⃣ Adjust the size of each QR module (pixel dimension)
            qrGenerator.Parameters.Barcode.XDimension.Pixels = 4;

            // 3️⃣ Select the specific Micro QR version (M4) to control data capacity
            qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.VersionM4;

            // 4️⃣ Save the generated QR code as a PNG image
            string outputPath = "QRVersionM4.png";
            qrGenerator.Save(outputPath, BarCodeImageFormat.Png);

            Console.WriteLine($"QR barcode saved to {outputPath}");
        }
    }
}
```

**Spiegazione dell'esempio completo**

* Le istruzioni `using` importano lo spazio dei nomi Aspose.BarCode.  
* Tutta la configurazione avviene tramite la proprietà `Parameters`, che raggruppa le impostazioni specifiche del codice a barre.  
* Il metodo `Save` riceve due argomenti: il nome del file (incluso il percorso) e il formato immagine desiderato (`BarCodeImageFormat.Png`).

L'esecuzione del programma stampa:

```
QR barcode saved to QRVersionM4.png
```

e crea il file immagine nella stessa cartella dell'eseguibile.

## Gestione delle variazioni comuni

| Situazione | Cosa modificare | Motivo |
|-----------|----------------|--------|
| **Payload diverso** | Sostituisci `"ASPOSE"` con qualsiasi stringa UTF‑8 (ad es. `"https://example.com"`). | I codici QR possono codificare URL, informazioni di contatto o qualsiasi testo breve. |
| **Versione QR più grande** | Imposta `qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.Version7;` (o qualsiasi versione non‑Micro). | Necessario quando i dati superano la capacità del Micro QR. |
| **Risoluzione più alta** | Aumenta `XDimension.Pixels` a `6` o `8`. | Utile per stampe su superfici grandi dove ogni modulo deve essere chiaramente visibile. |
| **Formato immagine diverso** | Usa `BarCodeImageFormat.Jpeg` o `BarCodeImageFormat.Bmp`. | JPEG riduce la dimensione del file per uso web, BMP può essere richiesto da sistemi legacy. |
| **Sfondo trasparente** | Imposta `qrGenerator.Parameters.Barcode.BackgroundColor = Color.Transparent;`. | Consente di posizionare il codice QR su elementi UI colorati senza una casella bianca. |

### Considerazioni per casi limite

* **Permessi di cartella:** Se l'applicazione viene eseguita sotto un account di servizio con privilegi limitati, assicurati che la cartella di destinazione conceda i permessi di scrittura.  
* **Caratteri Unicode:** Aspose.BarCode supporta UTF‑8, ma alcuni scanner più vecchi potrebbero non gestire correttamente determinati script. Testa con l'hardware di scansione previsto.  
* **Selezione automatica della versione:** Quando ometti l'impostazione `QrVersion`, la libreria sceglie la versione più piccola adatta. Questo è comodo per dati dinamici ma rende la dimensione finale dell'immagine imprevedibile.

## Best practice per il codice di produzione

1. **Convalida la lunghezza dell'input** prima di assegnarlo al generatore. Se la stringa supera la capacità della versione scelta, la libreria lancia un'eccezione.  
2. **Avvolgi la generazione in un blocco `try/catch`** per restituire errori significativi (ad es. out‑of‑memory, percorso non valido).  
3. **Cachea il generatore** se devi produrre molti codici QR con le stesse impostazioni; solo la stringa del payload deve cambiare.  
4. **Rilascia il generatore** al termine (implementa `IDisposable`) per liberare le risorse native:

   ```csharp
   using (BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, data))
   {
       // configuration and Save calls
   }
   ```

## Conclusione

Ora sai come **creare un codice a barre QR**, controllarne le dimensioni, selezionare una versione **Micro QR** e **creare file immagine QR** in C#. Seguendo i quattro passaggi—inizializzazione, dimensionamento dei moduli, selezione della versione e salvataggio—puoi inserire codici QR ovunque la tua applicazione ne abbia bisogno, da allegati email a sovrapposizioni su schermo.

Successivamente, esplora argomenti correlati come **come generare codici QR** con diversi livelli di correzione degli errori, inserire loghi all'interno dei simboli QR o generare in batch immagini QR da un elenco CSV. Ognuno di questi si basa sui fondamenti trattati qui e può essere implementato con la stessa API Aspose.BarCode.

Sentiti libero di sperimentare con moduli più grandi, formati alternativi o sorgenti dati dinamiche. Se incontri domande, la documentazione di Aspose.BarCode e i forum della community offrono esempi dettagliati e suggerimenti per la risoluzione dei problemi. Buona programmazione!

## Cosa dovresti imparare dopo?

I tutorial seguenti coprono argomenti strettamente correlati che si basano sulle tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi e funzionanti con spiegazioni passo‑passo per aiutarti a padroneggiare funzionalità aggiuntive dell'API e a esplorare approcci alternativi nei tuoi progetti.

- [How to create barcode image with Aspose.Barcode – step‑by‑step guide](/barcode/english/python-java/general/how-to-create-barcode-image-with-aspose-barcode-step-by-step/)
- [Create barcode image and save PNG format in C# with Aspose.BarCode](/barcode/english/net/one-dimensional-barcode-types/create-barcode-image-and-save-png-format-in-c/)
- [How to create micro pdf417 barcode and generate PNG in C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-and-generate-png-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}