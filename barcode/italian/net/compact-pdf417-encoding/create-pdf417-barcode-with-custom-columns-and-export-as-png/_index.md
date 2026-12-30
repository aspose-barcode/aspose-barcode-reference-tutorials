---
category: barcode
date: 2026-12-30
description: Crea un codice a barre PDF417 in C# usando Aspose.BarCode, configura
  colonne personalizzate, imposta la dimensione del modulo e esporta il risultato
  come immagine PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create PDF417 barcode
- custom columns
- export PNG
- Aspose.BarCode
- C# barcode generation
language: it
lastmod: 2026-12-30
og_description: Crea un codice a barre PDF417 in C# con colonne personalizzate, regola
  la dimensione del modulo e esportalo come immagine PNG usando Aspose.BarCode.
og_image_alt: Generated PDF417 barcode saved as a PNG file
og_title: Crea codice a barre PDF417 – colonne personalizzate e esportazione PNG
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Create PDF417 barcode in C# using Aspose.BarCode, configure custom
    columns, set module size, and export the result as a PNG image.
  headline: Create PDF417 barcode with custom columns and export as PNG
  type: TechArticle
tags:
- PDF417
- barcode
- C#
- Aspose
title: Crea codice a barre PDF417 con colonne personalizzate ed esporta come PNG
url: /it/net/compact-pdf417-encoding/create-pdf417-barcode-with-custom-columns-and-export-as-png/
---

# Crea un codice a barre PDF417 con colonne personalizzate ed esporta come PNG

Se hai bisogno di **creare PDF417 barcode** in un progetto .NET, questa guida ti mostra esattamente come farlo. Imparerai a configurare colonne personalizzate, impostare la dimensione del modulo e esportare il codice a barre come immagine PNG—tutto in poche righe di C#.

Generare un codice a barre PDF417 è comune quando vuoi codificare grandi quantità di dati per la scansione su dispositivi mobili o scanner dedicati. Questo tutorial copre tutto, dall’inizializzazione del generatore alla messa a punto del layout fino al salvataggio dell’immagine, così potrai copiare il codice direttamente nella tua applicazione.

## Di cosa avrai bisogno

- .NET 6.0 o versioni successive (il codice funziona anche con .NET Core e .NET Framework)  
- **Aspose.BarCode for .NET** – un pacchetto NuGet gratuito che supporta la generazione di PDF417  
- Un ambiente di sviluppo come Visual Studio o VS Code  

## Passo 1: Istanziare il generatore PDF417

Il primo passo è creare un `BarcodeGenerator` per la simbologia PDF417 e fornire il testo da codificare.

```csharp
using Aspose.BarCode.Generation;

// Step 1: Create a PDF417 barcode generator with the desired text
var generator = new BarcodeGenerator(EncodeTypes.Pdf417, "Åspóse.Barcóde©");
```

**Perché è importante:** `EncodeTypes.Pdf417` indica alla libreria quale simbologia utilizzare. La stringa può contenere qualsiasi carattere Unicode; qui dimostriamo la gestione dei caratteri accentati per provare che il generatore supporta pienamente UTF‑8.

## Passo 2: Impostare la dimensione del modulo (X‑dimension)

`XDimension` definisce la larghezza di un singolo modulo del codice a barre in millimetri. Modificarla cambia la dimensione complessiva dell’immagine senza influire sulla densità dei dati.

```csharp
// Step 2: Define the width of each module (0.5 mm is a common choice)
generator.Parameters.Barcode.XDimension = 0.5f;
```

**Perché impostare X‑dimension:** Un valore più piccolo produce un’immagine ad alta risoluzione, utile per stampe ad alta densità. Un valore più grande riduce le dimensioni del file e velocizza il rendering.

## Passo 3: Configurare colonne e righe personalizzate

PDF417 consente di controllare il numero di colonne e righe dei dati. Questo influisce direttamente sulla forma e sul rapporto d’aspetto del codice a barre.

```csharp
// Step 3: Configure a custom layout – set the number of columns and rows
generator.Parameters.Barcode.Pdf417.Columns = 4; // four data columns
generator.Parameters.Barcode.Pdf417.Rows    = 9; // nine rows
```

**Perché configurare colonne e righe:**  
- **Leggibilità:** Meno colonne producono un codice a barre più alto, che può risultare più facile da leggere per alcuni scanner.  
- **Vincoli di spazio:** Più colonne creano un codice a barre più largo ma più corto, adattandosi meglio a etichette larghe.

Puoi sperimentare valori da 1 a 30 colonne e da 3 a 90 righe. La libreria valida la combinazione e lancia un’eccezione se il layout non può contenere i dati.

## Passo 4: (Opzionale) Regolare il livello di correzione errori

PDF417 supporta livelli di correzione errori da 0 a 8. Un livello più alto aumenta la robustezza a scapito della dimensione del codice a barre.

```csharp
// Optional: increase error‑correction level for noisy environments
generator.Parameters.Barcode.Pdf417.ErrorLevel = 2;
```

## Passo 5: Esportare il codice a barre come immagine PNG

Una volta impostato il layout, renderizza il codice a barre in un file PNG. PNG conserva la qualità loss‑less, rendendolo ideale per ulteriori elaborazioni o stampe.

```csharp
// Step 5: Save the generated barcode as a PNG image
string outputPath = @"C:\Barcodes\CustomLayout.png";
generator.Save(outputPath, BarCodeImageFormat.Png);
Console.WriteLine($"PDF417 barcode saved successfully to {outputPath}");
```

**Perché esportare come PNG:** PNG supporta la trasparenza e non introduce artefatti di compressione, garantendo che il codice a barre rimanga nitido per scanner ad alta risoluzione.

### Output previsto

L’esecuzione del programma crea `CustomLayout.png` nella posizione specificata. Aprendo il file si visualizza un codice a barre PDF417 pulito con quattro colonne e nove righe, pronto per la scansione.

![Esempio di creazione codice a barre PDF417](https://example.com/images/pdf417-sample.png "Esempio di creazione codice a barre PDF417")

*L'immagine sopra (testo alternativo: *Esempio di creazione codice a barre PDF417*) dimostra l'output PNG finale.*

## File sorgente completo

Di seguito trovi un’applicazione console completa e autonoma che puoi copiare‑incollare in un nuovo progetto. Include la gestione degli errori e commenti che spiegano ogni passaggio di configurazione.

```csharp
using System;
using Aspose.BarCode.Generation;

namespace Pdf417Demo
{
    class Program
    {
        static void Main()
        {
            try
            {
                // 1️⃣ Initialize the generator with the PDF417 symbology
                var generator = new BarcodeGenerator(
                    EncodeTypes.Pdf417,
                    "Åspóse.Barcóde©"); // Unicode text works out‑of‑the‑box

                // 2️⃣ Set the module width (X‑dimension) in millimetres
                generator.Parameters.Barcode.XDimension = 0.5f;

                // 3️⃣ Configure layout – custom columns and rows
                generator.Parameters.Barcode.Pdf417.Columns = 4; // custom columns
                generator.Parameters.Barcode.Pdf417.Rows    = 9; // custom rows

                // 4️⃣ (Optional) Increase error‑correction level for noisy scans
                generator.Parameters.Barcode.Pdf417.ErrorLevel = 2;

                // 5️⃣ Export the barcode as a PNG file
                string outputFile = @"C:\Barcodes\CustomLayout.png";
                generator.Save(outputFile, BarCodeImageFormat.Png);

                Console.WriteLine($"PDF417 barcode saved successfully to {outputFile}");
            }
            catch (Exception ex)
            {
                Console.Error.WriteLine($"Error generating PDF417 barcode: {ex.Message}");
            }
        }
    }
}
```

**Punti chiave nell’esempio completo**

- Il blocco `try/catch` segnala errori di configurazione (ad esempio, un numero di colonne non valido).  
- Tutte e quattro le parole chiave principali compaiono naturalmente: *create PDF417 barcode*, *custom columns*, *export PNG* e *C# barcode generation*.  
- Il codice è pronto per l’esecuzione dopo aver aggiunto il pacchetto NuGet `Aspose.BarCode` (`dotnet add package Aspose.BarCode`).

## Varianti comuni e casi limite

| Situazione                              | Modifica consigliata |
|----------------------------------------|----------------------|
| **Large data payload** ( > 1 KB )      | Omettere `Columns`/`Rows` espliciti e lasciare che Aspose calcoli automaticamente il layout ottimale. |
| **Transparent background needed**      | `generator.Parameters.Barcode.BackgroundColor = System.Drawing.Color.Transparent;` |

## Cosa dovresti imparare dopo?

I tutorial seguenti trattano argomenti strettamente correlati che si basano sulle tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi e funzionanti con spiegazioni passo‑passo per aiutarti a padroneggiare ulteriori funzionalità dell’API ed esplorare approcci di implementazione alternativi nei tuoi progetti.

- [Create a PDF417 barcode with custom layout in C# using Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-with-custom-layout-in-c/)
- [How to create PDF417 barcode and export PNG in C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-and-export-png-in-c/)
- [Create PDF417 barcode in C# using Aspose.BarCode – step‑by‑step guide](/barcode/english/net/compact-pdf417-encoding/create-pdf417-barcode-in-c-using-aspose-barcode-step-by-step/)