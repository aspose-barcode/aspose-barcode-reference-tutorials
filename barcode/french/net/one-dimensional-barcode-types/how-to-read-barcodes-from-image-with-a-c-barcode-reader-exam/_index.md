---
category: general
date: 2026-12-22
description: Apprenez à lire les codes-barres à partir d’une image en C# en utilisant
  un exemple complet de lecteur de codes‑barres qui gère les champs Macro PDF417.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- read barcodes from image
- c# barcode reader example
- macro pdf417 decoding
- barcode processing C#
- Aspose.BarCode tutorial
language: fr
lastmod: 2026-12-22
og_description: Lire les codes‑barres à partir d’une image avec C# en utilisant un
  exemple complet de lecteur de codes‑barres. Suivez le guide étape par étape pour
  décoder le Macro PDF417 et accéder aux champs étendus.
og_image_alt: Screenshot showing C# console output after reading barcodes from an
  image
og_title: Lire les codes-barres à partir d’une image en C# – exemple complet de lecteur
  de codes-barres
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Learn how to read barcodes from image in C# using a complete barcode
    reader example that handles Macro PDF417 fields.
  headline: How to read barcodes from image with a C# barcode reader example
  type: TechArticle
tags:
- barcode
- C#
- image processing
title: Comment lire les codes‑barres à partir d’une image avec un exemple de lecteur
  de codes‑barres en C#
url: /fr/net/one-dimensional-barcode-types/how-to-read-barcodes-from-image-with-a-c-barcode-reader-exam/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# How to read barcodes from image with a C# barcode reader example

Si vous devez **lire des codes-barres à partir d’une image** dans une application .NET, ce guide vous présente un exemple de lecteur de codes-barres C# prêt à l’emploi. À la fin du tutoriel, vous disposerez d’un programme console qui décode un code‑barres Macro PDF417, affiche les données de base et extrait les champs étendus du Macro PDF417.

Lire des codes‑barres à partir d’une image est une exigence courante pour les systèmes d’inventaire, la numérisation de documents et les applications de scan mobile. L’approche présentée ici fonctionne avec tout fichier image pris en charge par la bibliothèque de codes‑barres et peut être adaptée à d’autres symbologies.

## Prérequis

Avant de commencer, assurez‑vous d’avoir :

* .NET 6 SDK ou version ultérieure installé (le code se compile également avec .NET Framework 4.7.2+)
* Un environnement de développement C# tel que Visual Studio 2022, Visual Studio Code ou Rider
* Le package NuGet **Aspose.BarCode for .NET** (fournit les classes `BarCodeReader`, `DecodeType` et `BarCodeResult`)
* Un fichier image contenant un code‑barres Macro PDF417 (par ex., `MacroPdf417.png`)

Ajoutez la bibliothèque à votre projet avec la commande suivante :

```bash
dotnet add package Aspose.BarCode
```

## Lire des codes‑barres à partir d’une image – configurer le lecteur

Créez un nouveau projet console et référencez la bibliothèque de codes‑barres.

```bash
dotnet new console -n BarcodeReaderDemo
cd BarcodeReaderDemo
dotnet add package Aspose.BarCode
```

Ouvrez `Program.cs` et ajoutez les directives `using` requises :

```csharp
using System;
using Aspose.BarCode.BarCodeRecognition;
```

Ces espaces de noms exposent les classes `BarCodeReader`, `DecodeType` et les classes de résultat que vous utiliserez.

## Étape 1 : Initialiser le lecteur de codes‑barres C# pour une image Macro PDF417

Créez une instance de `BarCodeReader` qui pointe vers le fichier image et indique à la bibliothèque quelle symbologie rechercher.

```csharp
// Path to the image that contains the Macro PDF417 barcode
const string imagePath = @"YOUR_DIRECTORY\MacroPdf417.png";

// Create a barcode reader configured for Macro PDF417
using (BarCodeReader macroReader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
{
    // The reader is ready – proceed to decode the image
}
```

*Pourquoi c’est important* : Spécifier `DecodeType.MacroPdf417` limite l’analyse au format Macro PDF417, ce qui améliore les performances et évite les faux positifs provenant d’autres types de codes‑barres.

## Étape 2 : Décoder tous les codes‑barres présents dans l’image

Une seule image peut contenir plusieurs symboles Macro PDF417. Parcourez la collection renvoyée par `ReadBarCodes()` pour traiter chacun d’eux.

```csharp
// Decode every barcode found in the image
foreach (BarCodeResult barcode in macroReader.ReadBarCodes())
{
    // Process each barcode instance
}
```

`ReadBarCodes()` renvoie un `IEnumerable<BarCodeResult>` que vous pouvez énumérer en toute sécurité à l’intérieur du bloc `using`.

## Étape 3 : Afficher les informations de base du code‑barres

À l’intérieur de la boucle, affichez les champs les plus courants : le nom du type et le texte décodé.

```csharp
Console.WriteLine($"CodeType: {barcode.CodeTypeName}");
Console.WriteLine($"CodeText: {barcode.CodeText}");
```

`CodeTypeName` indique la symbologie exacte (par ex., “MacroPdf417”), tandis que `CodeText` contient les données brutes encodées dans le code‑barres.

## Étape 4 : Accéder aux champs étendus spécifiques du Macro PDF417

Macro PDF417 ajoute des métadonnées qui aident à reconstruire des documents multi‑segments. Le SDK Aspose.BarCode expose ces champs via la propriété `Extended.Pdf417`.

```csharp
Console.WriteLine($"MacroPdf417FileID: {barcode.Extended.Pdf417.MacroPdf417FileID}");
Console.WriteLine($"MacroPdf417SegmentID: {barcode.Extended.Pdf417.MacroPdf417SegmentID}");
Console.WriteLine($"MacroPdf417SegmentCount: {barcode.Extended.Pdf417.MacroPdf417SegmentCount}");
Console.WriteLine($"MacroPdf417FileName: {barcode.Extended.Pdf417.MacroPdf417FileName}");
```

*Pourquoi ces champs sont utiles*  

* **MacroPdf417FileID** identifie de façon unique le fichier logique à travers tous les segments.  
* **MacroPdf417SegmentID** indique le numéro de séquence du segment actuel.  
* **MacroPdf417SegmentCount** indique le nombre de segments appartenant au fichier.  
* **MacroPdf417FileName** stocke le nom de fichier original, qui peut être utilisé pour la reconstruction.

## Exemple complet exécutable

Below is the full `Program.cs` file that combines all steps. Replace `YOUR_DIRECTORY` with the actual path to your image.

```csharp
using System;
using Aspose.BarCode.BarCodeRecognition;

namespace BarcodeReaderDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // Path to the image that contains the Macro PDF417 barcode
            const string imagePath = @"YOUR_DIRECTORY\MacroPdf417.png";

            // Create a barcode reader configured for Macro PDF417
            using (BarCodeReader macroReader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
            {
                // Decode every barcode found in the image
                foreach (BarCodeResult barcode in macroReader.ReadBarCodes())
                {
                    // Basic information
                    Console.WriteLine($"CodeType: {barcode.CodeTypeName}");
                    Console.WriteLine($"CodeText: {barcode.CodeText}");

                    // Extended Macro PDF417 fields
                    Console.WriteLine($"MacroPdf417FileID: {barcode.Extended.Pdf417.MacroPdf417FileID}");
                    Console.WriteLine($"MacroPdf417SegmentID: {barcode.Extended.Pdf417.MacroPdf417SegmentID}");
                    Console.WriteLine($"MacroPdf417SegmentCount: {barcode.Extended.Pdf417.MacroPdf417SegmentCount}");
                    Console.WriteLine($"MacroPdf417FileName: {barcode.Extended.Pdf417.MacroPdf417FileName}");


## Que devez‑vous apprendre ensuite ?

Les tutoriels suivants couvrent des sujets étroitement liés qui s’appuient sur les techniques démontrées dans ce guide. Chaque ressource comprend des exemples de code complets et fonctionnels avec des explications étape par étape pour vous aider à maîtriser des fonctionnalités supplémentaires de l’API et à explorer des approches d’implémentation alternatives dans vos propres projets.

- [Tutoriel lecteur de codes‑barres C# – lire les codes‑barres Macro PDF417 étape par étape avec GroupDocs.Barcode](/barcode/english/net/compact-pdf417-encoding/c-barcode-reader-tutorial-read-macro-pdf417-barcodes-step-by/)
- [Comment lire un code‑barres macro PDF417 en C# avec Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-read-macro-pdf417-barcode-in-c-with-aspose-barcode/)
- [Comment décoder les codes‑barres PDF417 en C# et lire une image de code‑barres C#](/barcode/english/net/compact-pdf417-encoding/how-to-decode-pdf417-barcodes-in-c-and-read-barcode-image-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}