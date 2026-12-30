---
category: general
date: 2026-12-30
description: Apprenez à générer des PNG de codes‑barres en C# avec Aspose.BarCode.
  Ce tutoriel vous montre comment créer rapidement et de manière fiable une image
  de code‑barres en C#.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- generate barcode png
- create barcode image c#
- Aspose.BarCode C#
- MicroPdf417 barcode
- PNG barcode export
language: fr
lastmod: 2026-12-30
og_description: Générez un PNG de code‑barres en C# avec Aspose.BarCode. Suivez ce
  guide complet pour créer une image de code‑barres en C# en quelques minutes.
og_image_alt: Example of generate barcode PNG using C# code
og_title: Générer un PNG de code-barres en C# – guide complet étape par étape
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Learn how to generate barcode PNG in C# with Aspose.BarCode. This tutorial
    shows you how to create barcode image C# quickly and reliably.
  headline: How to generate barcode PNG in C# – step‑by‑step guide
  type: TechArticle
- description: Learn how to generate barcode PNG in C# with Aspose.BarCode. This tutorial
    shows you how to create barcode image C# quickly and reliably.
  name: How to generate barcode PNG in C# – step‑by‑step guide
  steps:
  - name: '**Cache the generator** – If you generate many barcodes with the same settings,
      reuse a single `BarcodeGenerator` instance to reduce memory allocation.'
    text: '**Cache the generator** – If you generate many barcodes with the same settings,
      reuse a single `BarcodeGenerator` instance to reduce memory allocation.'
  - name: '**Use async I/O** – Replace `Save` with `SaveAsync` (available in newer
      versions) to avoid blocking UI threads in desktop or web apps.'
    text: '**Use async I/O** – Replace `Save` with `SaveAsync` (available in newer
      versions) to avoid blocking UI threads in desktop or web apps.'
  - name: '**Compress PNG further** – Pass a `PngOptions` object with `CompressionLevel
      = 9` for smaller files without visual loss.'
    text: '**Compress PNG further** – Pass a `PngOptions` object with `CompressionLevel
      = 9` for smaller files without visual loss.'
  - name: '**Validate input length** – MicroPdf417 supports up to 1,500 characters.
      Trim or split longer strings before encoding.'
    text: '**Validate input length** – MicroPdf417 supports up to 1,500 characters.
      Trim or split longer strings before encoding.'
  type: HowTo
tags:
- barcode
- C#
- PNG
- Aspose
title: Comment générer un PNG de code‑barres en C# – guide étape par étape
url: /fr/net/one-dimensional-barcode-types/how-to-generate-barcode-png-in-c-step-by-step-guide/
---

# Comment générer un PNG de code-barres en C# – guide étape par étape

Si vous devez **générer des PNG de code-barres** à partir de code C#, ce guide vous présente une solution complète. Que vous construisiez un système d'étiquettes d'expédition ou un scanner d'inventaire, vous apprendrez comment **créer des images de code-barres C#** qui produisent un rendu PNG net avec seulement quelques lignes de code.

En ce tutoriel, vous allez :

* Installer le package NuGet requis.  
* Initialiser un `BarcodeGenerator` pour le format MicroPdf417.  
* Ajuster la taille, le nombre de colonnes et d'autres paramètres.  
* Enregistrer le résultat sous forme de fichier PNG.  
* Vérifier la sortie et gérer les cas limites courants.

Les étapes fonctionnent avec .NET 6+ et la bibliothèque gratuite Aspose.BarCode for .NET, mais les concepts s'appliquent à tout SDK de génération de code-barres qui prend en charge l'exportation PNG.

## Prérequis

Avant de commencer, assurez-vous d'avoir :

* Visual Studio 2022 (ou tout IDE supportant .NET 6+).  
* Le SDK .NET 6 installé.  
* Un accès Internet pour télécharger le package NuGet Aspose.BarCode.  
* Les permissions d'écriture sur le dossier où vous prévoyez d'enregistrer le fichier PNG.

Aucun fichier de configuration supplémentaire n'est requis – tout est configuré par programme.

## Étape 1 : Ajouter le package NuGet Aspose.BarCode

La première étape pour **générer des PNG de code-barres** consiste à référencer une bibliothèque capable de rendre les codes-barres. Aspose.BarCode est une option mature et complète.

```bash
dotnet add package Aspose.BarCode
```

La commande ajoute la dernière version stable (actuellement 23.12) à votre fichier de projet. Une fois la restauration terminée, vous pouvez accéder à l'espace de noms `Aspose.BarCode` dans vos fichiers source C#.

> **Astuce :** Si vous préférez une alternative gratuite, cherchez `ZXing.Net` ou `BarcodeLib`. L'API diffère, mais le flux général (initialiser → configurer → enregistrer) reste le même.

## Étape 2 : Initialiser le générateur pour un code-barres MicroPdf417

Vous pouvez maintenant créer une instance de `BarcodeGenerator` qui **créera une image de code-barres C#** pour vous. L'exemple ci-dessous utilise le texte `"Åspóse.Barcóde©"` pour démontrer la gestion Unicode.

```csharp
using Aspose.BarCode.Generation;

// Step 2: Initialize the generator for a MicroPdf417 barcode with the desired text
var barcodeGenerator = new BarcodeGenerator(
    EncodeTypes.MicroPdf417,
    "Åspóse.Barcóde©");
```

*Pourquoi c'est important :* L'énumération `EncodeTypes.MicroPdf417` indique à la bibliothèque d'utiliser la variante compacte PDF417, idéale pour les petites étiquettes. Le constructeur accepte également les données que vous souhaitez encoder, en gérant automatiquement l'UTF‑8.

## Étape 3 : Définir la X‑dimension (largeur du module)

La X‑dimension contrôle la largeur d'un seul module de code-barres (la plus petite barre). Une valeur de 2 pixels donne une image lisible sans taille de fichier excessive.

```csharp
// Step 3: Set the X‑dimension (module width) to 2 pixels
barcodeGenerator.Parameters.Barcode.XDimension.Pixels = 2;
```

Augmenter le nombre de pixels rend le code-barres plus grand et plus facile à scanner sur des écrans à basse résolution, tandis que le diminuer économise de l'espace. Expérimentez avec des valeurs entre 1 et 4 pour correspondre au DPI de votre imprimante.

## Étape 4 : Choisir le nombre de colonnes pour la disposition PDF417

MicroPdf417 peut être rendu en 1 à 4 colonnes. Plus de colonnes produisent un code-barres plus carré, ce qui peut mieux s'adapter à une étiquette carrée.

```csharp
// Step 4: Choose the number of columns (1‑4) for the PDF417 layout
barcodeGenerator.Parameters.Barcode.Pdf417.Columns = 4;
```

Si vous avez besoin d'un code-barres plus haut, réduisez le nombre de colonnes. La bibliothèque équilibre automatiquement les lignes pour accueillir les données encodées.

## Générer un PNG de code-barres avec Aspose.BarCode

La dernière étape consiste à exporter le code-barres vers un fichier PNG. Le PNG préserve les bords nets et prend en charge la transparence, ce qui en fait le format préféré pour le web et l'impression.

```csharp
using System.IO;

// Define output directory and file name
string outputDir = Path.Combine(Directory.GetCurrentDirectory(), "Barcodes");
Directory.CreateDirectory(outputDir);               // Ensure the folder exists
string outputPath = Path.Combine(outputDir, "MicroPdf417.png");

// Step 5: Save the generated barcode as a PNG image
barcodeGenerator.Save(outputPath, BarCodeImageFormat.Png);
Console.WriteLine($"Barcode saved to: {outputPath}");
```

L'énumération `BarCodeImageFormat.Png` garantit une compression sans perte, essentielle pour un scan fiable.

### Résultat attendu

Après avoir exécuté le programme, vous devriez voir un fichier nommé `MicroPdf417.png` qui ressemble à l'espace réservé ci‑dessous :

![Generate barcode PNG example](placeholder.png){alt="Exemple de génération de PNG de code-barres à l'aide de code C#"}

Ouvrez le fichier dans n'importe quel visualiseur d'images pour confirmer que le code-barres est net et que le texte encodé correspond à `"Åspóse.Barcóde©"`.

## Étape 6 : Vérifier le code-barres programmatiquement (optionnel)

Si vous souhaitez confirmer automatiquement que le PNG enregistré peut être décodé, vous pouvez utiliser le `BarcodeReader` de la même bibliothèque :

```csharp
using Aspose.BarCode.BarCodeRecognition;

// Load the saved PNG and attempt to decode
using var reader = new BarcodeReader(outputPath, DecodeType.MicroPdf417);
if (reader.Read())
{
    Console.WriteLine($"Decoded text: {reader.GetCodeText()}");
}
else
{
    Console.WriteLine("Failed to decode the barcode.");
}
```

L'exécution de cet extrait devrait afficher le texte original, prouvant que le processus **générer un PNG de code-barres** a réussi de bout en bout.

## Gestion des cas limites courants

| Situation                              | Points d'attention                                          | Solution recommandée |
|----------------------------------------|------------------------------------------------------------|----------------------|
| Les caractères Unicode sont corrompus  | L'entrée contient des caractères en dehors du BMP (par ex., emojis). | Assurez‑vous que le fichier source est enregistré en UTF‑8 et définissez `barcodeGenerator.Parameters.Barcode.CodeTextEncoding = Encoding.UTF8;`. |
| Le fichier PNG est vide ou corrompu    | Le dossier de destination n'existe pas ou vous n'avez pas les permissions d'écriture. | Appelez `Directory.CreateDirectory(Path.GetDirectoryName(outputPath));` avant `Save`. |
| Le code-barres est trop petit pour être scanné | X‑dimension réglée à 1 pixel sur une imprimante à basse résolution. | Augmentez `XDimension.Pixels` à 3 ou 4, ou passez à un format à plus haute résolution comme TIFF. |
| Trop de colonnes provoquent « Data exceeds capacity » | Vous avez sélectionné 4 colonnes pour une chaîne de données très longue. | Réduisez le nombre de colonnes ou divisez les données sur plusieurs codes-barres. |

En anticipant ces scénarios, vous pouvez rendre votre solution **créer une image de code-barres C#** robuste dans des environnements de production.

## Astuces pro pour une implémentation prête pour la production

1. **Mettre en cache le générateur** – Si vous générez de nombreux codes-barres avec les mêmes paramètres, réutilisez une seule instance de `BarcodeGenerator` pour réduire l'allocation mémoire.  
2. **Utiliser I/O asynchrone** – Remplacez `Save` par `SaveAsync` (disponible dans les versions récentes) pour éviter de bloquer les threads UI dans les applications de bureau ou web.  
3. **Compresser davantage le PNG** – Passez un objet `PngOptions` avec `CompressionLevel = 9` pour obtenir des fichiers plus petits sans perte visuelle.  
4. **Valider la longueur de l'entrée** – MicroPdf417 prend en charge jusqu'à 1 500 caractères. Coupez ou divisez les chaînes plus longues avant l'encodage.

## Exemple complet fonctionnel

Voici une application console autonome qui regroupe toutes les étapes. Copiez le code dans un nouveau `.csproj` et exécutez‑le ; il générera `MicroPdf417.png` dans le dossier `Barcodes` de votre projet.

```csharp
using System;
using System.IO;
using System.Text;
using Aspose.BarCode.Generation;
using Aspose.BarCode.BarCodeRecognition;

class Program
{
    static void Main()
    {
        // 1️⃣ Define output path and ensure the directory exists
        string outputDir = Path.Combine(Directory.GetCurrentDirectory(), "Barcodes");
        Directory.CreateDirectory(outputDir);
        string outputPath = Path.Combine(outputDir, "MicroPdf417.png");

        // 2️⃣ Initialize generator with Unicode text
        var generator = new BarcodeGenerator(EncodeTypes.MicroPdf417, "Åspóse.Barcóde©");
        generator.Parameters.Barcode.CodeTextEncoding = Encoding.UTF8; // guarantee proper encoding

        // 3️⃣ Configure size and layout
        generator.Parameters.Barcode.XDimension.Pixels = 2;   // module width
        generator.Parameters.Barcode.Pdf417.Columns = 4;    // column count

        // 4️⃣ Save as PNG
        generator.Save(outputPath, BarCodeImageFormat.Png);
        Console.WriteLine($"Barcode saved to: {outputPath}");

        // 5️⃣ Optional verification
        using var reader = new BarcodeReader(outputPath, DecodeType.MicroPdf417);
        if (reader.Read())
        {
            Console.WriteLine($"Decoded text: {reader.GetCodeText()}");
        }
        else
        {
            Console.WriteLine("Failed to decode the generated barcode.");
        }
    }
}
```

L'exécution du programme produit le fichier PNG et affiche le texte décodé, confirmant que le flux de travail **générer un PNG de code-barres** fonctionne parfaitement.

## Conclusion

Vous savez maintenant comment **générer des PNG de code-barres** en C# et comment **créer des images de code-barres C#** qui sont fiables, configurables et prêtes pour la production. En installant Aspose.BarCode, en initialisant le générateur, en ajustant les dimensions, en sélectionnant la disposition des colonnes et en enregistrant au format PNG, vous obtenez un code-barres de haute qualité avec un minimum de code.

**Prochaines étapes que vous pourriez explorer**

* Créer une image de code-barres C# pour d'autres symbologies telles que QR, Code128 ou DataMatrix.  
* Intégrer la génération de PNG dans un ASP.NET

## Que devriez‑vous apprendre ensuite ?

Les tutoriels suivants couvrent des sujets étroitement liés qui s'appuient sur les techniques démontrées dans ce guide. Chaque ressource comprend des exemples de code complets avec des explications étape par étape pour vous aider à maîtriser des fonctionnalités API supplémentaires et explorer des approches d'implémentation alternatives dans vos propres projets.

- [Comment créer un code-barres micro pdf417 et générer un PNG en C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-and-generate-png-in-c/)
- [Générer un code-barres PDF417 en PNG en C# – guide étape par étape](/barcode/english/net/compact-pdf417-encoding/generate-pdf417-barcode-as-png-in-c-step-by-step-guide/)
- [Créer une image de code-barres et enregistrer au format PNG en C# avec Aspose.BarCode](/barcode/english/net/one-dimensional-barcode-types/create-barcode-image-and-save-png-format-in-c/)