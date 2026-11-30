---
category: general
date: 2026-11-30
description: Créer une image de code‑barres à l’aide d’Aspose.BarCode PDF417 en C#.
  Suivez ce tutoriel de génération de code‑barres pour obtenir des résultats rapides.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create barcode image
- barcode generator tutorial
- aspose barcode pdf417
language: fr
lastmod: 2026-11-30
og_description: Créer une image de code‑barres avec Aspose.BarCode PDF417 en C#. Ce
  tutoriel de génération de code‑barres vous montre étape par étape.
og_image_alt: Screenshot showing a generated barcode image created with Aspose Barcode
  PDF417
og_title: Comment créer une image de code-barres avec Aspose Barcode PDF417
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Create barcode image using Aspose.BarCode PDF417 in C#. Follow this
    barcode generator tutorial for quick results.
  headline: How to create barcode image with Aspose Barcode PDF417
  type: TechArticle
- description: Create barcode image using Aspose.BarCode PDF417 in C#. Follow this
    barcode generator tutorial for quick results.
  name: How to create barcode image with Aspose Barcode PDF417
  steps:
  - name: Initialise the barcode generator
    text: Create a `BarcodeGenerator` instance for the `MacroPdf417` symbology and
      supply the text you want to encode. The constructor automatically configures
      the generator for PDF417‑type barcodes.
  - name: Set basic appearance parameters
    text: Adjust the visual size of the barcode. `XDimension.Pixels` controls the
      width of a single module, while `Pdf417.Columns` sets how many columns appear
      in each row.
  - name: Define Macro PDF417 metadata (file segmentation)
    text: Macro PDF417 lets you embed information such as file ID, segment number,
      total segments, and a checksum. These fields are optional but essential when
      you need to split a large file across multiple barcodes.
  - name: Save the barcode as a PNG image
    text: Finally, write the generated barcode to disk. The `BarCodeImageFormat.Png`
      option produces a lossless image that retains sharp edges.
  type: HowTo
tags:
- barcode
- Aspose
- PDF417
title: Comment créer une image de code-barres avec Aspose Barcode PDF417
url: /fr/net/compact-pdf417-encoding/how-to-create-barcode-image-with-aspose-barcode-pdf417/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Comment créer une image de code-barres avec Aspose Barcode PDF417

Si vous devez **créer une image de code-barres** dans une application .NET, Aspose.BarCode rend la tâche simple. Ce guide vous accompagne à travers un **tutoriel complet de générateur de code-barres** qui produit un code-barres Macro PDF417, le sauvegarde en PNG, et vous permet d’ajuster toutes les métadonnées pertinentes.

Vous apprendrez comment installer la bibliothèque, configurer les paramètres Macro PDF417, et vérifier le résultat. Aucun outil externe n’est requis—seulement un runtime .NET récent et le package NuGet Aspose.BarCode.

## Prérequis

Avant de commencer, assurez-vous d’avoir :

* SDK .NET 6.0 ou version ultérieure installé (le code fonctionne également avec .NET Framework 4.6+).  
* Visual Studio 2022 (ou tout IDE supportant C#).  
* Accès Internet pour télécharger le package NuGet **Aspose.BarCode**.

Si l’un de ces éléments manque, installez-le d’abord ; le reste du tutoriel suppose un environnement de développement fonctionnel.

## Tutoriel du générateur de code-barres : installer Aspose.BarCode

1. Ouvrez votre solution dans Visual Studio.  
2. Faites un clic droit sur le projet → **Manage NuGet Packages…**.  
3. Recherchez `Aspose.BarCode` et cliquez sur **Install**.  
4. Après la restauration du package, ajoutez les directives `using` requises en haut de votre fichier :

```csharp
using System;
using Aspose.BarCode.Generation;
using Aspose.BarCode;
```

> **Astuce :** Ciblez `net6.0` ou une version supérieure pour profiter des dernières améliorations de performance d’Aspose.BarCode.

## Comment créer une image de code-barres avec Aspose Barcode PDF417

Le cœur du tutoriel est un processus en quatre étapes qui reflète l’extrait de code original tout en ajoutant du contexte, de la gestion des erreurs et des commentaires.

### Étape 1 : Initialiser le générateur de code-barres

Créez une instance `BarcodeGenerator` pour la symbologie `MacroPdf417` et fournissez le texte que vous souhaitez encoder. Le constructeur configure automatiquement le générateur pour les codes-barres de type PDF417.

```csharp
// Initialise the generator with Macro PDF417 and the payload text
using (BarcodeGenerator generator = new BarcodeGenerator(
           EncodeTypes.MacroPdf417,
           "Åspóse.Barcóde©"))
{
    // All further configuration occurs inside this using block
```

*Pourquoi c’est important :* L’enumération `EncodeTypes.MacroPdf417` indique à Aspose d’utiliser le format Macro PDF417, qui prend en charge les métadonnées de segmentation de fichier utiles pour les documents volumineux.

### Étape 2 : Définir les paramètres d’apparence de base

Ajustez la taille visuelle du code-barres. `XDimension.Pixels` contrôle la largeur d’un module unique, tandis que `Pdf417.Columns` définit le nombre de colonnes apparaissant dans chaque ligne.

```csharp
    // Visual appearance
    generator.Parameters.Barcode.XDimension.Pixels = 2;   // module width
    generator.Parameters.Barcode.Pdf417.Columns = 5;    // columns per row
```

*Pourquoi c’est important :* Un `XDimension` plus petit produit une image à plus haute résolution, mais des valeurs très faibles peuvent rendre le code-barres illisible sur des scanners à faible DPI.

### Étape 3 : Définir les métadonnées Macro PDF417 (segmentation de fichier)

Macro PDF417 vous permet d’intégrer des informations telles que l’ID du fichier, le numéro de segment, le nombre total de segments et une somme de contrôle. Ces champs sont optionnels mais essentiels lorsque vous devez diviser un gros fichier en plusieurs codes-barres.

```csharp
    // Macro PDF417 metadata
    generator.Parameters.Barcode.Pdf417.MacroPdf417FileID = 12345678;
    generator.Parameters.Barcode.Pdf417.MacroPdf417SegmentID = 12;
    generator.Parameters.Barcode.Pdf417.MacroPdf417SegmentsCount = 20;
    generator.Parameters.Barcode.Pdf417.MacroPdf417FileName = "file01";
    generator.Parameters.Barcode.Pdf417.MacroPdf417Checksum = 1234; // CCITT‑16 example
    generator.Parameters.Barcode.Pdf417.MacroPdf417FileSize = 400_000; // bytes
    generator.Parameters.Barcode.Pdf417.MacroPdf417TimeStamp = new DateTime(2019, 11, 1);
    generator.Parameters.Barcode.Pdf417.MacroPdf417Addressee = "street";
    generator.Parameters.Barcode.Pdf417.MacroPdf417Sender = "aspose";
    generator.Parameters.Barcode.Pdf417.MacroPdf417Terminator = Pdf417MacroTerminator.Set;
```

*Pourquoi c’est important :* Chaque propriété correspond directement à un segment du bloc de contrôle Macro PDF417. Lorsqu’un scanner lit le code-barres, il peut reconstruire le fichier original en utilisant ces valeurs.

### Étape 4 : Enregistrer le code-barres en tant qu’image PNG

Enfin, écrivez le code-barres généré sur le disque. L’option `BarCodeImageFormat.Png` produit une image sans perte qui conserve des bords nets.

```csharp
    // Persist the barcode as PNG
    string outputPath = @"YOUR_DIRECTORY\ExtPDF417Meta.png";
    generator.Save(outputPath, BarCodeImageFormat.Png);
}
```

> **Résultat :** Après l’exécution du programme, `ExtPDF417Meta.png` apparaît dans le dossier spécifié. L’ouverture du fichier montre un code-barres Macro PDF417 à contraste élevé qui encode à la fois le texte de la charge utile et les métadonnées que vous avez définies.

## aspose barcode pdf417 : vérifier le résultat

Vous pouvez confirmer que le code-barres contient les données attendues en utilisant n’importe quelle application de scanner PDF417 (de nombreuses applications mobiles gratuites existent). Scannez le PNG et vérifiez que :

* Le texte lisible par l’homme correspond à **Åspóse.Barcóde©**.  
* Les champs de métadonnées (File ID, Segment ID, etc.) apparaissent dans la vue détaillée du scanner.

Si le scanner signale des erreurs, revérifiez les points suivants :

* `XDimension` n’est pas réglé en dessous de 1 pixel.  
* Toutes les valeurs numériques des métadonnées sont dans les plages définies par la spécification PDF417 (par ex., File ID ≤ 2³²‑1).  
* Le chemin du fichier est accessible en écriture ; sinon une `UnauthorizedAccessException` sera levée.

## Variations courantes et cas limites

| Situation | Ajustement |
|-----------|------------|
| **Les caractères Unicode provoquent des problèmes d’encodage** | Assurez-vous que le fichier source est enregistré avec l’encodage UTF‑8 et passez `EncodeTypes.MacroPdf417` (qui prend en charge Unicode). |
| **Les gros fichiers nécessitent plus de 20 segments** | Augmentez `MacroPdf417SegmentsCount` en conséquence ; la valeur maximale prise en charge est 999. |
| **Une résolution plus élevée est nécessaire pour l’impression** | Augmentez `XDimension.Pixels` à 4 ou 5 et exportez en `BarCodeImageFormat.Tiff` pour une sortie compatible CMYK. |
| **Exécution sur .NET Framework 4.6** | Le même code fonctionne ; il suffit de référencer la version appropriée du DLL Aspose.BarCode. |

## Exemple complet et exécutable

Copiez le bloc ci‑dessus dans un nouveau projet console (`dotnet new console`) et remplacez `YOUR_DIRECTORY` par un chemin de dossier valide sur votre machine.

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

namespace BarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // Initialise the generator for Macro PDF417
            using (BarcodeGenerator generator = new BarcodeGenerator(
                       EncodeTypes.MacroPdf417,
                       "Åspóse.Barcóde©"))
            {
                // Appearance settings
                generator.Parameters.Barcode.XDimension.Pixels = 2;
                generator.Parameters.Barcode.Pdf417.Columns = 5;

                // Macro PDF417 metadata
                generator.Parameters.Barcode.Pdf417.MacroPdf417FileID = 12345678;
                generator.Parameters.Barcode.Pdf417.MacroPdf417SegmentID = 12;
                generator.Parameters.Barcode.Pdf417.MacroPdf417SegmentsCount = 20;
                generator.Parameters.Barcode.Pdf417.MacroPdf417FileName = "file01";
                generator.Parameters.Barcode.Pdf417.MacroPdf417Checksum = 1234;
                generator.Parameters.Barcode.Pdf417.MacroPdf417FileSize = 400_000;
                generator.Parameters.Barcode.Pdf417.MacroPdf417TimeStamp = new DateTime(2019, 11, 1);
                generator.Parameters.Barcode.Pdf417.MacroPdf417Addressee = "street";
                generator.Parameters.Barcode.Pdf417.MacroPdf417Sender = "aspose";
                generator.Parameters.Barcode.Pdf417.MacroPdf417Terminator = Pdf417MacroTerminator.Set;

                // Save as PNG
                string outputPath = @"YOUR_DIRECTORY\ExtPDF417Meta.png";
                generator.Save(outputPath, BarCodeImageFormat.Png);
                Console.WriteLine($"Barcode image saved to: {outputPath}");
            }
        }
    }
}
```

L’exécution du programme affiche une ligne de confirmation et crée le fichier PNG. Ouvrez l’image avec n’importe quel visualiseur d’images pour voir le code-barres généré.

## Conclusion

Ce tutoriel vous a montré comment **créer une image de code-barres** en utilisant l’implémentation **Macro PDF417** d’Aspose.BarCode. Vous avez installé la bibliothèque, configuré l’apparence et les métadonnées, enregistré le résultat et vérifié la sortie.  À partir d’ici, vous pouvez explorer d’autres **tutoriels de générateur de code-barres**


## Que devriez‑vous apprendre ensuite ?

Les tutoriels suivants couvrent des sujets étroitement liés qui s’appuient sur les techniques démontrées dans ce guide. Chaque ressource comprend des exemples de code complets et fonctionnels avec des explications étape par étape pour vous aider à maîtriser des fonctionnalités d’API supplémentaires et à explorer des approches d’implémentation alternatives dans vos propres projets.

- [Créer un code-barres PDF417 en C# avec Aspose.BarCode – guide pas à pas](/barcode/english/net/compact-pdf417-encoding/create-pdf417-barcode-in-c-using-aspose-barcode-step-by-step/)
- [Comment créer une image de code-barres PDF417 en C# avec les options Macro PDF417](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-image-in-c-with-macro-pdf417-op/)
- [Comment lire des codes-barres à partir d’une image en C# avec Aspose.BarCode – guide pas à pas](/barcode/english/net/one-dimensional-barcode-types/how-to-read-barcodes-from-image-using-c-step-by-step-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}