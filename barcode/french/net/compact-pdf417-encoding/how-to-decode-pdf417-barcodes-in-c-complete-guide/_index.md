---
category: general
date: 2026-11-30
description: Apprenez à décoder les codes‑barres PDF417 en C# avec Aspose.BarCode.
  Ce guide étape par étape montre également comment lire les images de codes‑barres
  et lire plusieurs codes‑barres efficacement.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to decode pdf417
- how to read barcode
- read multiple barcodes
language: fr
lastmod: 2026-11-30
og_description: Comment décoder les codes-barres PDF417 en C# avec Aspose.BarCode.
  Suivez ce guide pour apprendre à lire les images de codes-barres et à lire plusieurs
  codes-barres en une seule étape.
og_image_alt: Screenshot showing how to decode PDF417 barcodes in C#
og_title: Comment décoder les codes-barres PDF417 en C# – guide rapide et complet
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Learn how to decode PDF417 barcodes in C# with Aspose.BarCode. This
    step‑by‑step guide also shows how to read barcode images and read multiple barcodes
    efficiently.
  headline: How to decode PDF417 barcodes in C# – complete guide
  type: TechArticle
- description: Learn how to decode PDF417 barcodes in C# with Aspose.BarCode. This
    step‑by‑step guide also shows how to read barcode images and read multiple barcodes
    efficiently.
  name: How to decode PDF417 barcodes in C# – complete guide
  steps:
  - name: Create a `BarCodeReader` for a Macro PDF417 image
    text: '```csharp using Aspose.BarCode; using Aspose.BarCode.ReadEngine;'
  - name: Read all barcodes found in the image
    text: Macro PDF417 can embed several segments into a single image, so you must
      iterate over the results.
  - name: Output basic information and Macro PDF417 metadata
    text: '```csharp foreach (BarCodeResult barcodeResult in barcodeReader.ReadBarCodes())
      { Console.WriteLine($"CodeType: {barcodeResult.CodeTypeName}"); Console.WriteLine($"CodeText:
      {barcodeResult.CodeText}");'
  - name: Handle edge cases and common pitfalls
    text: '| Situation | What to watch for | Recommended fix | |-----------|-------------------|-----------------|
      | **No barcode found** | `ReadBarCodes()` returns an empty collection. | Check
      `if (!barcodeReader.ReadBarCodes().Any())` and log a friendly message. | | **Corrupted
      segment** | Some fields (e.g.,'
  - name: Assemble the full program
    text: Below is the complete, self‑contained console application. Copy it into
      a new `.csproj` and run it; it will decode the PDF417 image and print every
      piece of metadata.
  - name: Example filter for
    text: ' ## What Should You Learn Next?


      The following tutorials cover closely related topics that build on the techniques
      demonstrated in this guide. Each resource includes complete working code examples
      with step-by-step explanations to help you master additional API features and
      explore alternative implementation approaches in your own projects.

      - [How to decode PDF417 and read multiple barcodes in C#](/barcode/english/net/compact-pdf417-encoding/read-multiple-barcodes-c-complete-guide-with-pdf417/)
      - [How to generate PDF417 barcodes in C# with Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcodes-in-c-with-aspose-barcode/)
      - [How to read macro PDF417 barcode in C# with Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-read-macro-pdf417-barcode-in-c-with-aspose-barcode/)

      {{< /blocks/products/pf/tutorial-page-section >}} {{< /blocks/products/pf/main-container
      >}} {{< /blocks/products/pf/main-wrap-class >}} {{< blocks/products/products-backtop-button
      >}}'
  type: HowTo
tags:
- barcode decoding
- PDF417
- C#
title: Comment décoder les codes-barres PDF417 en C# – guide complet
url: /fr/net/compact-pdf417-encoding/how-to-decode-pdf417-barcodes-in-c-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Comment décoder les codes-barres PDF417 en C# – guide complet

Si vous devez savoir **comment décoder les PDF417** dans une application .NET, ce tutoriel vous fournit une solution prête à l’emploi. Vous verrez exactement comment lire les images de codes-barres, extraire les métadonnées étendues Macro PDF417, et **lire plusieurs codes-barres** à partir de la même image.

L’exemple utilise la bibliothèque Aspose.BarCode .NET, qui prend en charge la spécification complète PDF417, y compris les extensions Macro PDF417 qui transportent des informations au niveau du fichier. À la fin de ce guide, vous pourrez intégrer le code dans n’importe quel projet C# et commencer à décoder les codes PDF417 immédiatement.

## Prérequis

Avant de commencer, assurez-vous d’avoir :

* .NET 6.0 ou ultérieur (le code fonctionne également avec .NET Framework 4.7+)
* Une version récente du package NuGet **Aspose.BarCode for .NET**  
  ```bash
  dotnet add package Aspose.BarCode
  ```
* Un fichier image contenant un code-barres Macro PDF417 (par exemple `ExtPDF417Meta.png`)
* Une connaissance de base des applications console C#

Aucun SDK supplémentaire ou outil externe n’est requis.

## Comment décoder les codes-barres PDF417 – étape par étape

Les sections suivantes parcourent chaque partie du processus. Le mot‑clé principal apparaît dans le titre pour répondre au SEO, tandis que les mots‑clés secondaires sont intégrés naturellement dans le texte.

### Étape 1 : Créer un `BarCodeReader` pour une image Macro PDF417

```csharp
using Aspose.BarCode;
using Aspose.BarCode.ReadEngine;

// Specify the path to your barcode image and the decode type.
using (BarCodeReader barcodeReader = new BarCodeReader(
           "YOUR_DIRECTORY/ExtPDF417Meta.png",
           DecodeType.MacroPdf417))
{
    // The reader is now ready to scan the image.
}
```

**Pourquoi cette étape est importante** – La classe `BarCodeReader` est le point d’entrée pour **comment lire les codes-barres**. En passant `DecodeType.MacroPdf417`, vous indiquez au moteur de rechercher le format PDF417 **et** ses extensions Macro, qui transportent des métadonnées au niveau du fichier telles que les identifiants de segment et les horodatages.

### Étape 2 : Lire tous les codes-barres trouvés dans l’image

```csharp
// Step 2: Read all barcodes found in the image
foreach (BarCodeResult barcodeResult in barcodeReader.ReadBarCodes())
{
    // Process each barcodeResult inside the loop.
}
```

**Comment cela répond à « lire plusieurs codes-barres »** – `ReadBarCodes()` renvoie une collection, pas seulement un résultat unique. C’est la méthode recommandée pour **lire plusieurs codes-barres** lorsqu’ils apparaissent ensemble (par ex., symboles PDF417 empilés).

### Étape 3 : Afficher les informations de base et les métadonnées Macro PDF417

```csharp
foreach (BarCodeResult barcodeResult in barcodeReader.ReadBarCodes())
{
    Console.WriteLine($"CodeType: {barcodeResult.CodeTypeName}");
    Console.WriteLine($"CodeText: {barcodeResult.CodeText}");

    // Macro PDF417 specific fields
    Console.WriteLine($"MacroPdf417FileID: {barcodeResult.Extended.Pdf417.MacroPdf417FileID}");
    Console.WriteLine($"MacroPdf417SegmentID: {barcodeResult.Extended.Pdf417.MacroPdf417SegmentID}");
    Console.WriteLine($"MacroPdf417SegmentsCount: {barcodeResult.Extended.Pdf417.MacroPdf417SegmentsCount}");
    Console.WriteLine($"MacroPdf417FileName: {barcodeResult.Extended.Pdf417.MacroPdf417FileName}");
    Console.WriteLine($"MacroPdf417Checksum: {barcodeResult.Extended.Pdf417.MacroPdf417Checksum}");
    Console.WriteLine($"MacroPdf417FileSize: {barcodeResult.Extended.Pdf417.MacroPdf417FileSize}");
    Console.WriteLine($"MacroPdf417TimeStamp: {barcodeResult.Extended.Pdf417.MacroPdf417TimeStamp}");
    Console.WriteLine($"MacroPdf417Addressee: {barcodeResult.Extended.Pdf417.MacroPdf417Addressee}");
    Console.WriteLine($"MacroPdf417Sender: {barcodeResult.Extended.Pdf417.MacroPdf417Sender}");
    Console.WriteLine($"MacroPdf417Terminator: {barcodeResult.Extended.Pdf417.MacroPdf417Terminator}");
}
```

**Explication** – Chaque `BarCodeResult` contient les champs génériques (`CodeTypeName`, `CodeText`) ainsi qu’un objet `Extended.Pdf417` qui stocke les métadonnées Macro PDF417. Ces propriétés vous permettent de reconstruire le fichier original qui a été découpé en plusieurs segments PDF417.

#### Sortie console attendue

```
CodeType: MacroPdf417
CodeText: https://example.com/document.pdf
MacroPdf417FileID: 12345
MacroPdf417SegmentID: 1
MacroPdf417SegmentsCount: 3
MacroPdf417FileName: document.pdf
MacroPdf417Checksum: 0x1A2B
MacroPdf417FileSize: 254321
MacroPdf417TimeStamp: 2023-04-01T12:34:56Z
MacroPdf417Addressee: John Doe
MacroPdf417Sender: Acme Corp
MacroPdf417Terminator: True
```

Si l’image contient trois segments, la boucle affichera trois blocs similaires, chacun avec un `MacroPdf417SegmentID` différent.

### Étape 4 : Gérer les cas limites et les pièges courants

| Situation | À surveiller | Correction recommandée |
|-----------|--------------|------------------------|
| **Aucun code-barres trouvé** | `ReadBarCodes()` renvoie une collection vide. | Vérifiez `if (!barcodeReader.ReadBarCodes().Any())` et consignez un message convivial. |
| **Segment corrompu** | Certains champs (par ex., `MacroPdf417Checksum`) peuvent être `null`. | Protégez chaque propriété avec l’opérateur de coalescence nulle (`?? "N/A"`). |
| **Images volumineuses** | Le décodage peut être plus lent sur des PNG haute résolution. | Redimensionnez l’image à une largeur maximale de 1500 px avant de la transmettre au lecteur. |
| **Types de codes-barres multiples** | L’image peut également contenir des QR codes. | Initialisez le lecteur avec `DecodeType.AllSupported` et filtrez les résultats par `CodeTypeName`. |

Ces conseils améliorent la fiabilité lorsque vous implémentez la logique **comment lire les codes-barres** dans des systèmes de production.

### Étape 5 : Assembler le programme complet

Ci‑dessous se trouve l’application console complète et autonome. Copiez‑la dans un nouveau `.csproj` et exécutez‑la ; elle décodera l’image PDF417 et affichera chaque morceau de métadonnées.

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.ReadEngine;

class Program
{
    static void Main()
    {
        // Path to the image that contains one or more Macro PDF417 barcodes.
        const string imagePath = "YOUR_DIRECTORY/ExtPDF417Meta.png";

        // Initialise the reader for MacroPdf417.
        using (BarCodeReader barcodeReader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
        {
            var results = barcodeReader.ReadBarCodes();

            if (results.Count == 0)
            {
                Console.WriteLine("No PDF417 barcodes were detected in the image.");
                return;
            }

            // Iterate over each detected barcode – this is how you read multiple barcodes.
            foreach (BarCodeResult result in results)
            {
                Console.WriteLine($"CodeType: {result.CodeTypeName}");
                Console.WriteLine($"CodeText: {result.CodeText}");

                // Macro PDF417 metadata – may be null if the image lacks extensions.
                var pdf417 = result.Extended?.Pdf417;
                if (pdf417 != null)
                {
                    Console.WriteLine($"MacroPdf417FileID: {pdf417.MacroPdf417FileID ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417SegmentID: {pdf417.MacroPdf417SegmentID ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417SegmentsCount: {pdf417.MacroPdf417SegmentsCount ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417FileName: {pdf417.MacroPdf417FileName ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417Checksum: {pdf417.MacroPdf417Checksum ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417FileSize: {pdf417.MacroPdf417FileSize ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417TimeStamp: {pdf417.MacroPdf417TimeStamp ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417Addressee: {pdf417.MacroPdf417Addressee ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417Sender: {pdf417.MacroPdf417Sender ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417Terminator: {pdf417.MacroPdf417Terminator ?? "N/A"}");
                }
                else
                {
                    Console.WriteLine("Macro PDF417 metadata not available.");
                }

                Console.WriteLine(new string('-', 40));
            }
        }
    }
}
```

**Pourquoi c’est l’approche recommandée** – Le programme suit la séquence exacte nécessaire pour **comment décoder les PDF417** : créer le lecteur, appeler `ReadBarCodes()`, parcourir les résultats, et accéder en toute sécurité aux champs étendus. Toutes les directives `using` requises sont présentes, et le code se compile avec une seule référence NuGet.

## Comment lire les images de codes-barres efficacement

Lorsque vous n’avez besoin de détecter qu’un seul type de code-barres, remplacez `DecodeType.MacroPdf417` par `DecodeType.Pdf417`. Si vous souhaitez un scanner universel qui choisit automatiquement le meilleur algorithme, utilisez `DecodeType.AllSupported`. Cette flexibilité vous permet de répondre à la question plus large **comment lire les codes-barres** dans de nombreux scénarios sans modifier la logique principale.

## Lire plusieurs codes-barres à partir d’une seule image

La méthode `ReadBarCodes()` renvoie un `BarCodeResultCollection`. Même si l’image ne contient qu’un seul symbole PDF417, la collection fonctionne toujours, ce qui signifie que vous pouvez toujours écrire du code qui **lit plusieurs codes-barres** sans conditions supplémentaires. Pour les images combinant différentes symbologies (par ex., PDF417 + QR), la même boucle affichera chaque symbole, et vous pourrez filtrer par `result.CodeTypeName`.

### Exemple de filtre pour

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}