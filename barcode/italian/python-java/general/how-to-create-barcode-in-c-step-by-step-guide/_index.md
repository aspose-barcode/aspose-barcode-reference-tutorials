---
category: general
date: 2026-12-19
description: Come creare un codice a barre in C# con un tutorial sul generatore di
  codici a barre. Impara a generare codice a barre in C#, impostare un'altezza personalizzata
  del codice a barre e modificare l'altezza del codice a barre facilmente.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to create barcode
- generate barcode c#
- barcode generator tutorial
- custom barcode height
- change barcode height
language: it
lastmod: 2026-12-19
og_description: Come creare un codice a barre in C# usando un generatore semplice.
  Questa guida ti mostra come generare codice a barre in C#, impostare un'altezza
  personalizzata del codice a barre e modificare l'altezza del codice a barre in poche
  righe.
og_image_alt: Screenshot of a barcode created in C# showing custom height – how to
  create barcode
og_title: Come creare un codice a barre in C# – tutorial completo sul generatore di
  codici a barre
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: How to create barcode in C# with a barcode generator tutorial. Learn
    to generate barcode C# code, set custom barcode height, and change barcode height
    easily.
  headline: How to create barcode in C# – step‑by‑step guide
  type: TechArticle
tags:
- barcode
- C#
- coding tutorial
title: Come creare un codice a barre in C# – guida passo passo
url: /it/python-java/general/how-to-create-barcode-in-c-step-by-step-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Come creare un codice a barre in C# – guida passo‑passo

Se hai bisogno di **come creare un codice a barre** in un'applicazione .NET, questo tutorial ti mostra una soluzione concisa e pronta per la produzione. Imparerai a **generare barcode C#**, configurare un'**altezza personalizzata del barcode** e **modificare l'altezza del barcode** dinamicamente senza uscire dal tuo IDE.

Creare codici a barre non richiede una libreria pesante o una configurazione complessa. Alla fine di questa guida avrai uno snippet riutilizzabile che produce codici a barre DataBar Omnidirectional a qualsiasi altezza tu specifichi, pronto per essere salvato come file PNG.

## Prerequisiti

- .NET 6.0 o versioni successive (l'esempio funziona anche con .NET Framework 4.7+)  
- Un riferimento al pacchetto NuGet **Aspose.BarCode for .NET** (o a qualsiasi libreria compatibile che espone `BarcodeGenerator`, `EncodeTypes` e `BarCodeImageFormat`).  
- Familiarità di base con la sintassi C# e Visual Studio (o il tuo IDE preferito).

> **Consiglio professionale:** Se stai usando un SDK per barcode diverso, i nomi delle proprietà (`XDimension`, `BarHeight`) sono solitamente simili; basta mapparle all'API corrispondente.

## Passo 1: Creare un generatore di barcode – basi per creare un barcode

Per prima cosa, istanzia il `BarcodeGenerator` con la simbologia e la stringa di dati desiderate. In questo esempio utilizziamo il tipo **DataBar Omnidirectional**, ideale per applicazioni retail e GS1‑128.

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

// Step 1: Create a DataBar Omnidirectional barcode generator with the desired data
BarcodeGenerator barcodeGenerator = new BarcodeGenerator(
    EncodeTypes.DatabarOmniDirectional, "(01)12345678901231");
```

**Perché questo passo è importante:**  
L'enum `EncodeTypes` indica alla libreria quale standard di barcode seguire, mentre la stringa di dati `"(01)12345678901231"` codifica un identificatore di prodotto GTIN‑14. Modificando la simbologia o la stringa di dati è possibile riutilizzare lo stesso codice per QR code, Code 128, ecc.

## Passo 2: Impostare la X‑dimension – una parte chiave del tutorial sul generatore di barcode

La X‑dimension (larghezza del modulo) controlla la dimensione della barra sottile. Un valore di **2 px** funziona bene per la maggior parte degli scenari di visualizzazione su schermo.

```csharp
// Step 2: Set the X‑dimension (module width) to 2 px
barcodeGenerator.Parameters.Barcode.XDimension.Pixels = 2;
```

**Perché dovresti impostarla:**  
Una X‑dimension coerente garantisce che il barcode venga letto correttamente su diverse stampanti e scanner. Se hai bisogno di una risoluzione più alta, aumenta il valore in pixel proporzionalmente.

## Passo 3: Generare la prima immagine con un'altezza personalizzata del barcode

Ora applichiamo un'**altezza personalizzata del barcode** di 30 px e salviamo l'immagine. Questo dimostra la parte “generare barcode C#” del tutorial.

```csharp
// Step 3: Configure the bar height to 30 px and save the image
barcodeGenerator.Parameters.Barcode.BarHeight.Pixels = 30;
barcodeGenerator.Save("YOUR_DIRECTORY/DatabarBarHeight30Pixels.png", BarCodeImageFormat.Png);
```

**Spiegazione:**  
- `BarHeight.Pixels` definisce la dimensione verticale delle barre.  
- `Save` scrive il file PNG nella cartella specificata.  
- L'immagine risultante appare così:

![Codice a barre generato con altezza personalizzata – come creare un codice a barre](barcode-example-30px.png "Codice a barre generato con altezza personalizzata – come creare un codice a barre")

> **Nota:** Sostituisci `YOUR_DIRECTORY` con un percorso assoluto o relativo a cui la tua applicazione può scrivere.

## Passo 4: Modificare l'altezza del barcode – dimostrare la tecnica per cambiare l'altezza del barcode

Per illustrare **modificare l'altezza del barcode**, assegniamo semplicemente un nuovo valore alla stessa proprietà e chiamiamo nuovamente `Save`. Non è necessario ricreare il generatore.

```csharp
// Step 4: Change the bar height to 60 px and save the new image
barcodeGenerator.Parameters.Barcode.BarHeight.Pixels = 60;
barcodeGenerator.Save("YOUR_DIRECTORY/DatabarBarHeight60Pixels.png", BarCodeImageFormat.Png);
```

**Perché questo funziona:**  
L'istanza `BarcodeGenerator` conserva tutte le altre impostazioni (simbologia, dati, X‑dimension). Aggiornare solo l'altezza è veloce ed efficiente in termini di memoria, utile quando hai bisogno di più dimensioni per lo stesso codice prodotto.

La seconda immagine apparirà più alta mantenendo la stessa larghezza e gli stessi dati:

![Codice a barre con altezza aumentata – come creare un codice a barre](barcode-example-60px.png "Codice a barre con altezza aumentata – come creare un codice a barre")

## Passo 5: Incapsulare la logica in un metodo riutilizzabile (opzionale)

Se prevedi di generare barcode con altezze variabili in tutto il progetto, incapsula i passaggi in un metodo di supporto:

```csharp
/// <summary>
/// Generates a DataBar Omnidirectional barcode image with a custom height.
/// </summary>
/// <param name="data">The data string to encode (e.g., GTIN).</param>
/// <param name="heightPx">Desired bar height in pixels.</param>
/// <param name="outputPath">Full file path for the PNG image.</param>
public static void GenerateDatabar(string data, int heightPx, string outputPath)
{
    var generator = new BarcodeGenerator(EncodeTypes.DatabarOmniDirectional, data);
    generator.Parameters.Barcode.XDimension.Pixels = 2;      // fixed X‑dimension
    generator.Parameters.Barcode.BarHeight.Pixels = heightPx;
    generator.Save(outputPath, BarCodeImageFormat.Png);
}
```

Ora puoi chiamare:

```csharp
GenerateDatabar("(01)12345678901231", 30, "Bar30.png");
GenerateDatabar("(01)12345678901231", 60, "Bar60.png");
```

**Vantaggi:**  
- Centralizza la configurazione, riducendo il codice duplicato.  
- Rende banale **generare barcode C#** immagini con qualsiasi altezza.  
- Si allinea ai principi del clean‑code insegnati in molte risorse **barcode generator tutorial**.

## Domande comuni e casi particolari

| Domanda | Risposta |
|----------|--------|
| *Posso usare altri formati immagine?* | Sì. Sostituisci `BarCodeImageFormat.Png` con `Jpeg`, `Bmp` o `Gif` come supportato dall'SDK. |
| *E se ho bisogno di una X‑dimension più grande?* | Regola `XDimension.Pixels` prima di chiamare `Save`. Valori più grandi aumentano le dimensioni complessive del barcode, il che può essere necessario per stampanti a bassa risoluzione. |
| *L'altezza della barra è limitata?* | L'SDK tipicamente consente qualsiasi intero positivo. Valori estremamente alti possono superare la tela dell'immagine; è anche possibile impostare manualmente `ImageHeight` se necessario. |
| *Come inserisco il barcode in un PDF?* | Usa una libreria PDF (ad es., Aspose.PDF) per caricare il PNG e inserirlo in una pagina PDF. Lo stesso `BarcodeGenerator` può esportare direttamente in formato `Pdf` se l'SDK lo supporta. |
| *Posso generare più barcode in un ciclo?* | Assolutamente. Crea un nuovo `BarcodeGenerator` per iterazione o riutilizzane uno e cambia la proprietà `EncodeText`. |

## Conclusione

Ora sai **come creare barcode** immagini in C# usando un modello di generatore conciso. Il tutorial ha coperto:

- Instanziare un **barcode generator** per la simbologia DataBar Omnidirectional.  
- Impostare un'**altezza personalizzata del barcode** (30 px, 60 px) e **modificare l'altezza del barcode** al volo.  
- Salvare l'output come file PNG, e opzionalmente incapsulare la logica in un metodo riutilizzabile.

Da qui puoi esplorare altre simbologie, integrare le immagini nei report o generare PDF direttamente. Gli stessi principi si applicano a qualsiasi scenario **generate barcode C#**, rendendo questa una solida base per tutti i tuoi progetti legati ai barcode.

---

*Pronto a fare il salto di livello? Prova a generare QR code, aggiungere filtri colore o incorporare il barcode in una vista ASP.NET Core MVC. Buon coding!*

## Cosa dovresti imparare dopo?

I seguenti tutorial coprono argomenti strettamente correlati che si basano sulle tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi e funzionanti con spiegazioni passo‑passo per aiutarti a padroneggiare funzionalità API aggiuntive ed esplorare approcci di implementazione alternativi nei tuoi progetti.

- [Come creare un'immagine di barcode in C# con altezza regolabile](/barcode/english/python-java/general/how-to-create-barcode-image-in-c-with-adjustable-height/)
- [Come cambiare l'altezza del barcode in C# – Guida completa](/barcode/english/python-java/general/how-to-change-barcode-height-in-c-complete-guide/)
- [Come creare un barcode PDF417 in C# con un generatore di barcode](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-in-c-with-a-barcode-generator/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}