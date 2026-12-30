---
category: general
date: 2026-12-30
description: Apprenez à créer un code‑barres avec somme de contrôle en C# en générant
  un code‑barres Macro PDF417 qui inclut des métadonnées au niveau du fichier et une
  somme de contrôle CCITT‑16.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create barcode with checksum
- macro PDF417 barcode
- Aspose.BarCode C#
- barcode metadata in C#
- barcode checksum example
language: fr
lastmod: 2026-12-30
og_description: Créer un code‑barres avec somme de contrôle en C# à l’aide d’Aspose.BarCode.
  Ce tutoriel montre comment configurer un code‑barres Macro PDF417, définir les métadonnées
  et ajouter une somme de contrôle CCITT‑16.
og_image_alt: Macro PDF417 barcode generated in C# that includes a CCITT‑16 checksum
og_title: Créer un code‑barres avec somme de contrôle en C# – guide étape par étape
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Learn how to create barcode with checksum in C# by generating a Macro
    PDF417 barcode that includes file‑level metadata and a CCITT‑16 checksum.
  headline: How to create barcode with checksum using Aspose.BarCode for C#
  type: TechArticle
tags:
- barcode
- C#
- Aspose
title: Comment créer un code‑barres avec somme de contrôle en utilisant Aspose.BarCode
  pour C#
url: /fr/net/compact-pdf417-encoding/how-to-create-barcode-with-checksum-using-aspose-barcode-for/
---

# Comment créer un code-barres avec somme de contrôle en utilisant Aspose.BarCode pour C#

Si vous devez **créer un code-barres avec somme de contrôle** dans une application .NET, ce guide vous accompagne à travers le processus complet. Vous générerez un Macro PDF417 barcode, ajouterez des métadonnées au niveau du fichier, et intégrerez une somme de contrôle CCITT‑16 — le tout avec Aspose.BarCode pour C#.

Générer un code-barres contenant une somme de contrôle garantit l'intégrité des données lorsqu'il est scanné par les systèmes en aval. Ce tutoriel couvre tout, de la configuration du projet à l'image PNG finale, afin que vous puissiez copier le code directement dans votre propre projet.

## Ce que vous apprendrez

* Comment installer et référencer la bibliothèque Aspose.BarCode.  
* Comment configurer un **Macro PDF417 barcode** avec du texte personnalisé.  
* Comment définir l'apparence du code-barres, comme la largeur du module et le nombre de colonnes.  
* Comment ajouter des métadonnées au niveau du fichier (file ID, segment ID, file name, etc.).  
* Comment intégrer une **barcode checksum** en utilisant l'algorithme CCITT‑16.  
* Comment enregistrer le code-barres en tant qu'image PNG.

## Prérequis

* .NET 6.0 ou supérieur (le code fonctionne également avec .NET Framework 4.6+).  
* Visual Studio 2022 (ou tout IDE supportant C#).  
* Une licence NuGet active pour **Aspose.BarCode** ou une clé d'évaluation gratuite.  
* Familiarité de base avec la syntaxe C#.

## Étape 1 : Installer Aspose.BarCode via NuGet

Ouvrez la console du gestionnaire de packages et exécutez :

```powershell
Install-Package Aspose.BarCode
```

Le package ajoute l'espace de noms `Aspose.BarCode.Generation`, qui contient la classe `BarcodeGenerator` utilisée tout au long de ce tutoriel.

## Étape 2 : Créer un générateur de code-barres pour Macro PDF417

Le premier bloc de code crée une instance `BarcodeGenerator` qui produit un **Macro PDF417 barcode**. L'énumération `EncodeTypes.MacroPdf417` indique à la bibliothèque quelle symbologie utiliser, et le deuxième argument fournit le texte lisible par l'homme.

```csharp
using Aspose.BarCode.Generation;
using System;

class Program
{
    static void Main()
    {
        // Step 2: Create a barcode generator for Macro PDF417 with the desired text
        using (BarcodeGenerator barcodeGenerator =
               new BarcodeGenerator(EncodeTypes.MacroPdf417, "Åspóse.Barcóde©"))
        {
            // Subsequent steps are performed inside this using block
```

**Pourquoi c'est important :** Initialiser le générateur à l'intérieur d'une instruction `using` garantit que les ressources non gérées (comme les tampons d'image) sont libérées automatiquement.

## Étape 3 : Définir l'apparence de base du code-barres

Ajuster la largeur du module (`XDimension`) et le nombre de colonnes détermine la taille globale et la densité du code-barres. Ces paramètres sont essentiels lorsque le code-barres doit s'adapter à une taille d'étiquette spécifique.

```csharp
            // Step 3: Set the basic barcode appearance
            barcodeGenerator.Parameters.Barcode.XDimension.Pixels = 2;   // module width
            barcodeGenerator.Parameters.Barcode.Pdf417.Columns = 5;    // number of columns
```

**Pourquoi c'est important :** Un `XDimension` plus petit produit un code-barres plus compact, tandis que davantage de colonnes augmentent l'espace horizontal requis. Choisissez des valeurs qui correspondent à votre matériel d'impression.

## Étape 4 : Définir les métadonnées au niveau du fichier pour Macro PDF417

Macro PDF417 vous permet de diviser un grand ensemble de données en plusieurs symboles de code-barres. Les champs de métadonnées (FileId, SegmentId, etc.) permettent à un scanner de reconstruire le fichier original.

```csharp
            // Step 4: Define Macro PDF417 file‑level metadata
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417FileId = 12345678;
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417SegmentId = 12;
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417SegmentsCount = 20;
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417FileName = "file01";
```

**Pourquoi c'est important :** Sans métadonnées appropriées, un scanner ne peut pas déterminer l'ordre des symboles segmentés, ce qui entraîne une perte de données.

## Étape 5 : Ajouter une somme de contrôle et des informations macro supplémentaires

Une somme de contrôle valide l'intégrité des données encodées. Pour Macro PDF417, l'algorithme par défaut est CCITT‑16, que vous pouvez définir explicitement via la propriété `MacroPdf417Checksum`.

```csharp
            // Step 5: Add additional macro information (checksum, size, timestamp, etc.)
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417Checksum = 1234; // CCITT‑16 example
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417FileSize = 400_000; // bytes
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417TimeStamp = new DateTime(2019, 11, 1);
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417Addressee = "street";
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417Sender = "aspose";
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417Terminator = Pdf417MacroTerminator.Set;
```

**Pourquoi c'est important :** La somme de contrôle (`MacroPdf417Checksum`) permet au scanner de détecter les erreurs de transmission. Les autres champs (taille du fichier, horodatage, expéditeur, etc.) sont optionnels mais souvent requis dans les systèmes logistiques ou de gestion de documents.

## Étape 6 : Enregistrer le code-barres en tant qu'image PNG

Enfin, exportez le code-barres généré vers un fichier PNG. Vous pouvez changer le format en JPEG, BMP ou TIFF en remplaçant `BarCodeImageFormat.Png`.

```csharp
            // Step 6: Save the generated barcode as a PNG image
            barcodeGenerator.Save("ExtPDF417Meta.png", BarCodeImageFormat.Png);
        } // End of using block – resources are released here
    }
}
```

### Résultat attendu


## Que devriez‑vous apprendre ensuite ?

Les tutoriels suivants couvrent des sujets étroitement liés qui s'appuient sur les techniques démontrées dans ce guide. Chaque ressource comprend des exemples de code complets avec des explications étape par étape pour vous aider à maîtriser des fonctionnalités API supplémentaires et explorer des approches d'implémentation alternatives dans vos propres projets.

- [Comment créer un code-barres macro PDF417 en C# avec Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-create-macro-pdf417-barcode-in-c-using-aspose-barcode/)
- [Comment créer une image de code-barres PDF417 en C# avec les options Macro PDF417](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-image-in-c-with-macro-pdf417-op/)
- [Comment créer un code-barres PDF417 avec Aspose – Guide complet étape par étape](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-with-aspose-complete-step-by-st/)