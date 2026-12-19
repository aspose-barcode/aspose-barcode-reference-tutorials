---
category: general
date: 2026-12-19
description: Apprenez à régler la hauteur du code‑barres avec un générateur de code‑barres
  C# et à générer des images de code‑barres Planet. Guide complet, étape par étape,
  avec le code complet.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- barcode generator C#
- generate planet barcode
- how to set barcode height
- C# barcode library
- Aspose.BarCode C#
language: fr
lastmod: 2026-12-19
og_description: Le générateur de codes-barres C# vous permet de créer des images de
  codes-barres Planet et de contrôler la hauteur des barres. Suivez ce guide pour
  définir des hauteurs précises et enregistrer des fichiers PNG.
og_image_alt: Sample output of barcode generator C# creating a Planet barcode with
  custom height
og_title: Générateur de codes-barres C# – créer des codes-barres Planet et RM4SCC
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: Learn how to set barcode height with a barcode generator C# and generate
    Planet barcode images. Complete step‑by‑step guide with full code.
  headline: How to use a barcode generator C# for Planet and RM4SCC barcodes
  type: TechArticle
- description: Learn how to set barcode height with a barcode generator C# and generate
    Planet barcode images. Complete step‑by‑step guide with full code.
  name: How to use a barcode generator C# for Planet and RM4SCC barcodes
  steps:
  - name: Expected output
    text: '| File name | Description | |-----------|-------------| | `PlanetAutoHeight.png`
      | Planet barcode with automatically calculated height. | | `RM4SCCAutoHeight.png`
      | RM4SCC barcode with automatic height. | | `PlanetHeight100.png` | Planet barcode
      forced to 100 px bar height. | | `RM4SCCHeight100.png`'
  - name: Changing DPI for high‑resolution printing
    text: 'If your final output is a print‑ready PDF, increase the image resolution
      before saving:'
  - name: Using other image formats
    text: The `BarCodeImageFormat` enum supports `Jpeg`, `Bmp`, `Gif`, and `Tiff`.
      Choose the format that matches your downstream workflow.
  - name: Handling invalid input
    text: The generator throws `ArgumentException` when the data string does not meet
      the symbology’s requirements. Wrap calls in `try / catch` to provide graceful
      error messages.
  type: HowTo
tags:
- barcode
- C#
- Aspose
title: Comment utiliser un générateur de code‑barres C# pour les codes‑barres Planet
  et RM4SCC
url: /fr/python-java/general/how-to-use-a-barcode-generator-c-for-planet-and-rm4scc-barco/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Comment utiliser un générateur de code‑barres C# pour les codes‑barres Planet et RM4SCC

Si vous avez besoin d’un **générateur de code‑barres C#** qui vous permette de créer des images de code‑barres Planet et de contrôler la hauteur exacte des barres, ce tutoriel vous montre exactement comment faire. Vous verrez à la fois les techniques de dimensionnement automatique et de hauteur fixe, ainsi que le raisonnement derrière chaque réglage.

Un générateur de code‑barres C# est utile pour les applications postales, les systèmes d’inventaire et tout scénario où vous devez intégrer des données lisibles par machine dans un document. À la fin de ce guide, vous pourrez :

* Générer des codes‑barres Planet et RM4SCC de manière programmatique.  
* Choisir entre le calcul automatique de la hauteur et une hauteur personnalisée de 100 px.  
* Enregistrer les résultats au format PNG, prêts pour l’impression ou le web.

Aucune documentation externe n’est requise — tout ce dont vous avez besoin est inclus dans les extraits de code ci‑dessous.

## Prérequis

* .NET 6.0 ou version ultérieure (l’exemple fonctionne également avec .NET Framework 4.7+).  
* Visual Studio 2022 ou tout IDE C# de votre choix.  
* Le package NuGet **Aspose.BarCode for .NET** (la bibliothèque de génération de code‑barres C# la plus répandue).  

```bash
dotnet add package Aspose.BarCode
```

> **Astuce :** Utilisez la dernière version stable d’Aspose.BarCode pour bénéficier des corrections de bugs et des nouvelles symbologies de code‑barres.

## Étape 1 : Configurer le projet et importer les espaces de noms

Créez une nouvelle application console et ajoutez les directives `using` requises. Cette étape établit l’environnement pour le **générateur de code‑barres C#**.

```csharp
using System;
using Aspose.BarCode.Generation;
using Aspose.BarCode;
using Aspose.BarCode.Image;

namespace BarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // Define a folder where PNG files will be saved.
            string outputFolder = @"C:\Barcodes";
            // Ensure the folder exists.
            System.IO.Directory.CreateDirectory(outputFolder);
```

L’espace de noms `Aspose.BarCode.Generation` contient la classe `BarcodeGenerator`, le cœur de l’API du **générateur de code‑barres C#**.

## Étape 2 : Générer un code‑barres Planet avec hauteur automatique

Lorsque vous ne spécifiez pas de hauteur, la bibliothèque calcule une taille optimale en fonction de la dimension X. C’est la façon la plus rapide de **générer des images de code‑barres Planet**.

```csharp
            // Step 2‑a: Create a Planet barcode generator.
            BarcodeGenerator planetAuto = new BarcodeGenerator(EncodeTypes.Planet, "123456");
            // Set the narrow bar width (X‑dimension) to 4 px.
            planetAuto.Parameters.Barcode.XDimension.Pixels = 4;
            // Save as PNG; height is automatically determined.
            planetAuto.Save($"{outputFolder}\\PlanetAutoHeight.png", BarCodeImageFormat.Png);
```

**Pourquoi cela fonctionne :** La propriété `BarHeight` reste à sa valeur par défaut (`-1`), ce qui indique au moteur de calculer la hauteur qui convient le mieux à la symbologie et à la dimension X choisies.

## Étape 3 : Générer un code‑barres RM4SCC avec hauteur automatique

RM4SCC est le code‑barres postal finlandais. La même approche de hauteur automatique s’applique.

```csharp
            // Step 3‑a: Create an RM4SCC barcode generator.
            BarcodeGenerator rm4sccAuto = new BarcodeGenerator(EncodeTypes.RM4SCC, "123456");
            rm4sccAuto.Parameters.Barcode.XDimension.Pixels = 4;
            rm4sccAuto.Save($"{outputFolder}\\RM4SCCAutoHeight.png", BarCodeImageFormat.Png);
```

Vous disposez maintenant de deux fichiers PNG où la bibliothèque a choisi la meilleure hauteur de barre pour chaque symbologie.

## Étape 4 : Comment définir la hauteur du code‑barres – 100 px fixes pour Planet

Si vous avez besoin d’une mise en page visuelle précise, vous devez répondre à la question **comment définir la hauteur du code‑barres**. La propriété `BarHeight.Pixels` vous permet de verrouiller la hauteur.

```csharp
            // Step 4‑a: Planet barcode with a fixed height of 100 px.
            BarcodeGenerator planetFixed = new BarcodeGenerator(EncodeTypes.Planet, "123456");
            planetFixed.Parameters.Barcode.XDimension.Pixels = 4;
            planetFixed.Parameters.Barcode.BarHeight.Pixels = 100; // <-- fixed height
            planetFixed.Save($"{outputFolder}\\PlanetHeight100.png", BarCodeImageFormat.Png);
```

Définir `BarHeight.Pixels` remplace le calcul automatique, garantissant que les barres rendues mesurent exactement 100 px de haut, quelle que soit la dimension X.

## Étape 5 : Comment définir la hauteur du code‑barres – 100 px fixes pour RM4SCC

La même propriété fonctionne pour RM4SCC. Cela montre que **comment définir la hauteur du code‑barres** est cohérent d’une symbologie à l’autre.

```csharp
            // Step 5‑a: RM4SCC barcode with a fixed height of 100 px.
            BarcodeGenerator rm4sccFixed = new BarcodeGenerator(EncodeTypes.RM4SCC, "123456");
            rm4sccFixed.Parameters.Barcode.XDimension.Pixels = 4;
            rm4sccFixed.Parameters.Barcode.BarHeight.Pixels = 100; // <-- fixed height
            rm4sccFixed.Save($"{outputFolder}\\RM4SCCHeight100.png", BarCodeImageFormat.Png);
        }
    }
}
```

### Résultat attendu

| Nom du fichier | Description |
|----------------|-------------|
| `PlanetAutoHeight.png` | Code‑barres Planet avec hauteur calculée automatiquement. |
| `RM4SCCAutoHeight.png` | Code‑barres RM4SCC avec hauteur automatique. |
| `PlanetHeight100.png` | Code‑barres Planet forcé à une hauteur de barre de 100 px. |
| `RM4SCCHeight100.png` | Code‑barres RM4SCC forcé à une hauteur de barre de 100 px. |

Ouvrez n’importe lequel des fichiers PNG dans un visualiseur d’images ; vous verrez que les images à hauteur fixe ont des barres plus hautes tandis que les versions automatiques conservent les proportions par défaut.

## Étape 6 : Variations courantes et cas limites

### Modification du DPI pour l’impression haute résolution
Si votre sortie finale est un PDF prêt à imprimer, augmentez la résolution de l’image avant de l’enregistrer :

```csharp
planetFixed.Parameters.ImageResolution = 300; // DPI
planetFixed.Save($"{outputFolder}\\PlanetHeight100_300dpi.png", BarCodeImageFormat.Png);
```

### Utilisation d’autres formats d’image
L’énumération `BarCodeImageFormat` prend en charge `Jpeg`, `Bmp`, `Gif` et `Tiff`. Choisissez le format qui correspond à votre flux de travail en aval.

### Gestion des entrées invalides
Le générateur lève une `ArgumentException` lorsque la chaîne de données ne satisfait pas les exigences de la symbologie. Enveloppez les appels dans un `try / catch` pour fournir des messages d’erreur plus conviviaux.

```csharp
try
{
    // generation code here
}
catch (ArgumentException ex)
{
    Console.WriteLine($"Invalid barcode data: {ex.Message}");
}
```

## Étape 7 : Astuces pour une implémentation robuste du générateur de code‑barres C#

* **Dimension X cohérente :** Conservez la même valeur `XDimension.Pixels` pour tous les codes‑barres d’un même document afin d’éviter les variations visuelles.  
* **Personnalisation des couleurs :** Utilisez `ForegroundColor` et `BackgroundColor` si vous avez besoin de barres non noires.  
* **Génération en lot :** Parcourez une collection de chaînes de données pour créer un lot de fichiers PNG — idéal pour les étiquettes postales.

```csharp
string[] values = { "123456", "654321", "112233" };
foreach (var val in values)
{
    var gen = new BarcodeGenerator(EncodeTypes.Planet, val);
    gen.Parameters.Barcode.XDimension.Pixels = 4;
    gen.Parameters.Barcode.BarHeight.Pixels = 100;
    gen.Save($"{outputFolder}\\Planet_{val}.png", BarCodeImageFormat.Png);
}
```

## Conclusion

Vous disposez maintenant d’un exemple complet de **générateur de code‑barres C#** montrant à la fois comment **générer des images de code‑barres Planet** et **comment définir la hauteur du code‑barres** pour un contrôle précis de la mise en page. En ajustant `BarHeight.Pixels`, vous pouvez basculer entre le dimensionnement automatique et une hauteur fixe de 100 px pour n’importe quelle symbologie prise en charge.

Ensuite, explorez d’autres fonctionnalités d’Aspose.BarCode telles que :

* Ajouter du texte lisible par l’homme sous le code‑barres.  
* Exporter directement vers PDF pour des étiquettes d’expédition imprimables.  
* Utiliser l’énumération `EncodeTypes` pour générer des QR codes, Code‑128, DataMatrix, etc.

Expérimentez avec différentes dimensions X, couleurs et formats de sortie afin d’adapter le **générateur de code‑barres C#** aux exigences exactes de votre projet. Bon codage !


## Que devriez‑vous apprendre ensuite ?


Les tutoriels suivants couvrent des sujets étroitement liés qui s’appuient sur les techniques démontrées dans ce guide. Chaque ressource inclut des exemples de code complets avec des explications pas à pas pour vous aider à maîtriser des fonctionnalités supplémentaires de l’API et à explorer des approches d’implémentation alternatives dans vos propres projets.

- [Comment définir la largeur et générer un code‑barres Planet en C#](/barcode/english/python-java/general/how-to-set-width-and-generate-a-planet-barcode-in-c/)
- [Exemple de générateur de code‑barres en C# – définir largeur et hauteur](/barcode/english/python-java/general/barcode-generator-example-in-c-set-width-and-height/)
- [Comment enregistrer des images de code‑barres avec Barcode Generator C# – guide pas à pas](/barcode/english/python-java/general/how-to-save-barcode-images-with-barcode-generator-c-step-by/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}