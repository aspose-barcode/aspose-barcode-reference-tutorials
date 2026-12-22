---
category: general
date: 2026-12-22
description: Comment générer une image de code‑barres avec Aspose.BarCode pour .NET.
  Apprenez à créer un code‑barres PDF417 avec des champs MacroPdf417 et à l’enregistrer
  au format PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to generate barcode image
- how to create pdf417 barcode
- Aspose.BarCode C#
- MacroPdf417 example
- barcode image PNG
language: fr
lastmod: 2026-12-22
og_description: Comment générer une image de code‑barres et créer un PNG MacroPdf417
  avec Aspose.BarCode pour .NET. Suivez ce tutoriel complet, étape par étape.
og_image_alt: Screenshot of a generated MacroPdf417 barcode image produced by Aspose.BarCode
  in C#
og_title: Comment générer une image de code-barres avec Aspose.BarCode – Guide C#
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: How to generate barcode image using Aspose.BarCode for .NET. Learn
    to create a PDF417 barcode with MacroPdf417 fields and save it as PNG.
  headline: How to generate barcode image with Aspose.BarCode in C#
  type: TechArticle
tags:
- barcode
- C#
- Aspose
- PDF417
title: Comment générer une image de code-barres avec Aspose.BarCode en C#
url: /fr/net/compact-pdf417-encoding/how-to-generate-barcode-image-with-aspose-barcode-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Comment générer une image de code‑barres avec Aspose.BarCode en C#

Si vous devez **générer une image de code‑barres** pour un flux de travail d'automatisation de documents, ce guide vous montre les étapes exactes. Vous apprendrez également **à créer des données de code‑barres pdf417** conformes à la spécification MacroPdf417, le tout avec un seul programme C# autonome.

Générer une image de code‑barres est une exigence courante lorsque vous créez des étiquettes d'expédition, des systèmes d'inventaire ou des documents sécurisés. À la fin de ce tutoriel, vous disposerez d’une application console exécutable qui produit un fichier PNG contenant un symbole MacroPdf417 entièrement configuré.

## Prérequis

Avant de commencer, assurez‑vous d’avoir :

* .NET 6.0 SDK ou version ultérieure installé  
* Visual Studio 2022 (ou tout IDE prenant en charge .NET)  
* Une licence active pour **Aspose.BarCode for .NET** (un essai gratuit suffit pour le développement)

Ajoutez le package NuGet Aspose.BarCode à votre projet :

```bash
dotnet add package Aspose.BarCode
```

Le package fournit la classe `BarcodeGenerator` utilisée tout au long de ce tutoriel.

## Aperçu de MacroPdf417

MacroPdf417 est une extension du code‑barres 2‑D PDF417 standard. Il vous permet de répartir une charge utile importante sur plusieurs symboles de code‑barres, puis de les réassembler ultérieurement. Les champs macro que vous définissez — identifiant de fichier, identifiant de segment, nombre total de segments, etc. — permettent à un lecteur de reconnaître la relation entre les symboles.

Aspose.BarCode expose ces champs via le groupe de propriétés `Parameters.Barcode.Pdf417`, de sorte que vous n’avez qu’à attribuer des valeurs ; la bibliothèque gère l’encodage et le calcul du checksum.

## Étape 1 : Comment générer une image de code‑barres – créer le générateur

La première étape consiste à créer une instance de `BarcodeGenerator` pour la symbologie **MacroPdf417** et à fournir le texte que vous souhaitez encoder. Le texte peut contenir des caractères Unicode, que la bibliothèque prend en charge nativement.

```csharp
using Aspose.BarCode.Generation;
using Aspose.BarCode;

// Create a generator for MacroPdf417 with Unicode text
using (BarcodeGenerator generator = new BarcodeGenerator(EncodeTypes.MacroPdf417, "Åspóse.Barcóde©"))
{
    // The generator is now ready for further configuration
```

> **Pourquoi c’est important :** Instancier le générateur avec le bon `EncodeTypes` indique au moteur de traiter les données comme un symbole MacroPdf417. La chaîne Unicode montre que la bibliothèque peut gérer des caractères non‑ASCII sans étapes supplémentaires.

## Étape 2 : Comment générer une image de code‑barres – définir l’apparence de base

Un code‑barres lisible nécessite une taille de module et un nombre de colonnes appropriés. La propriété `XDimension` contrôle la largeur d’un seul module (la plus petite barre ou espace). Ajuster `Columns` influence la forme globale et la capacité de données.

```csharp
    // Define basic appearance
    generator.Parameters.Barcode.XDimension = 2.0;   // width of a single module in points
    generator.Parameters.Barcode.Pdf417.Columns = 5; // number of columns in the symbol
```

> **Astuce :** Une `XDimension` de 2 points fonctionne bien pour des PNG affichés à l’écran. Augmentez la valeur pour une sortie d’impression haute résolution.

## Étape 3 : Comment créer un code‑barres pdf417 – définir les champs spécifiques à MacroPdf417

MacroPdf417 requiert plusieurs champs auxiliaires. Ces champs sont optionnels dans un PDF417 ordinaire mais obligatoires pour un symbole activé en macro lorsque vous prévoyez de répartir les données sur plusieurs codes‑barres.

```csharp
    // MacroPdf417 fields
    generator.Parameters.Barcode.Pdf417.MacroPdf417FileID = 12345678;               // unique file identifier
    generator.Parameters.Barcode.Pdf417.MacroPdf417SegmentID = 12;                  // this segment's index (0‑based)
    generator.Parameters.Barcode.Pdf417.MacroPdf417SegmentsCount = 20;             // total number of segments
    generator.Parameters.Barcode.Pdf417.MacroPdf417FileName = "file01";             // logical file name
    generator.Parameters.Barcode.Pdf417.MacroPdf417Checksum = 1234;                // optional CCITT‑16 checksum
    generator.Parameters.Barcode.Pdf417.MacroPdf417FileSize = 400_000;              // file size in bytes
    generator.Parameters.Barcode.Pdf417.MacroPdf417TimeStamp = new DateTime(2019, 11, 1);
    generator.Parameters.Barcode.Pdf417.MacroPdf417Addressee = "street";
    generator.Parameters.Barcode.Pdf417.MacroPdf417Sender = "aspose";
    generator.Parameters.Barcode.Pdf417.MacroPdf417Terminator = Pdf417MacroTerminator.Set;
```

> **Pourquoi chaque champ est important :**  
> * `MacroPdf417FileID` identifie de façon unique l’ensemble complet de données à travers tous les segments.  
> * `MacroPdf417SegmentID` indique au décodeur quelle partie de la séquence ce symbole représente.  
> * `MacroPdf417SegmentsCount` informe le lecteur lorsqu’il a collecté l’ensemble complet.  
> * `MacroPdf417Checksum` ajoute une capacité de détection d’erreurs, particulièrement utile pour les gros fichiers.  

Si vous omettez l’un de ces champs, le code‑barres généré restera un PDF417 valide, mais il ne sera pas reconnu comme un symbole macro par les lecteurs compatibles.

## Étape 4 : Comment générer une image de code‑barres – enregistrer le fichier PNG

Enfin, écrivez le code‑barres dans un fichier image. Aspose.BarCode prend en charge PNG, JPEG, BMP, GIF et TIFF. Le PNG est sans perte et idéal pour un traitement ultérieur.

```csharp
    // Save the barcode as PNG
    generator.Save("MacroPdf417.png", BarCodeImageFormat.Png);
}
```

Le fichier résultant, **MacroPdf417.png**, contient un symbole MacroPdf417 clair et à contraste élevé, prêt à être imprimé ou intégré dans des PDF.

## Exemple complet, exécutable

Copiez le code ci‑dessous dans un nouveau projet console (`dotnet new console`) et exécutez‑le. Le programme crée le PNG dans le dossier de sortie du projet.



## Que devez‑vous apprendre ensuite ?

Les tutoriels suivants couvrent des sujets étroitement liés qui s’appuient sur les techniques démontrées dans ce guide. Chaque ressource comprend des exemples de code complets avec des explications étape par étape pour vous aider à maîtriser d’autres fonctionnalités de l’API et à explorer des approches d’implémentation alternatives dans vos propres projets.

- [Comment générer une image de code‑barres PDF417 avec Aspose.BarCode en .NET](/barcode/english/net/compact-pdf417-encoding/how-to-create-barcode-image-with-aspose-barcode-pdf417/)
- [Comment générer une image de code‑barres avec MacroPdf417 en C#](/barcode/english/net/compact-pdf417-encoding/how-to-generate-barcode-image-with-macropdf417-in-c/)
- [Comment créer un code‑barres micro pdf417 et générer un PNG en C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-and-generate-png-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}