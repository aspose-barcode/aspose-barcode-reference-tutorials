---
category: general
date: 2026-11-30
description: Apprenez à créer un code‑barres QR, générer une image de code QR et activer
  l’encodage ECI en C#. Guide étape par étape avec le code source complet.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create qr barcode
- generate qr code image
- how to generate qr
- how to export qr
- how to enable eci
language: fr
lastmod: 2026-11-30
og_description: Créez un code‑QR en C# avec ce tutoriel complet. Apprenez à générer
  une image de code QR, activer l’encodage ECI et exporter le résultat.
og_image_alt: Screenshot showing a generated QR barcode created with C# code
og_title: Créer un code-barres QR en C# – guide complet pour générer et exporter des
  images
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Learn how to create QR barcode, generate QR code image, and enable
    ECI encoding in C#. Step‑by‑step guide with full source code.
  headline: How to create QR barcode and export it as an image in C#
  type: TechArticle
tags:
- QR code
- C#
- BarcodeGenerator
title: Comment créer un code‑barres QR et l’exporter en tant qu’image en C#
url: /fr/python-java/general/how-to-create-qr-barcode-and-export-it-as-an-image-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Comment créer un code‑barres QR et l’exporter en tant qu’image en C#

Si vous devez **créer un code‑barres QR** pour une campagne marketing, un système d'inventaire ou un flux d'authentification, ce guide vous montre exactement comment le faire. Nous parcourrons la génération d'une image de code QR, l'activation de l'ECI pour les caractères UTF‑8, et l'exportation du résultat vers un fichier PNG — le tout avec la classe **BarcodeGenerator** de la bibliothèque Aspose.BarCode.

Vous terminerez le tutoriel avec un programme C# prêt à l'exécution qui produit une image QR nette que vous pouvez intégrer à une page web, imprimer sur une étiquette ou envoyer par e‑mail. Les étapes couvrent également **how to enable ECI**, une exigence courante lorsque la charge utile du QR contient du texte non‑ASCII.

## Prérequis

* .NET 6.0 ou ultérieur (le code fonctionne également avec .NET Framework 4.7+)
* Visual Studio 2022 ou tout IDE C#
* Le package NuGet **Aspose.BarCode for .NET** (`Install-Package Aspose.BarCode`)

Aucune configuration supplémentaire n'est requise ; la bibliothèque gère l'encodage QR prête à l'emploi.

## Étape 1 : Créer le générateur de code‑barres QR – le cœur de **create qr barcode**

La première opération consiste à instancier `BarcodeGenerator` avec le type `EncodeTypes.QR` et le texte que vous souhaitez encoder.

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Step 1: Create a QR barcode generator with the desired text
        BarcodeGenerator generator = new BarcodeGenerator(EncodeTypes.QR, "Example text");
```

*Pourquoi cette étape ?*  
`BarcodeGenerator` est le point d'entrée pour toutes les tâches de création de code‑barres. En passant `EncodeTypes.QR`, vous indiquez à la bibliothèque de construire une matrice QR, et le deuxième argument fournit la charge utile. C’est la partie essentielle de **create QR barcode**.

## Étape 2 : Définir la taille du module – améliore la lisibilité lorsque vous **generate QR code image**

Un code QR est composé de petits carrés appelés modules. Ajuster la dimension en pixels (`XDimension.Pixels`) contrôle la taille de chaque module dans l'image finale.

```csharp
        // Step 2: Set the module size (pixel dimension) for better readability
        generator.Parameters.Barcode.XDimension.Pixels = 4;
```

Une valeur de `4` pixels par module donne une image de 200 × 200 pixels pour une charge utile courte typique, ce qui équilibre la taille du fichier et la fiabilité du scan. Vous pouvez augmenter la valeur pour des impressions plus grandes ou la diminuer pour un affichage compact à l'écran.

## Étape 3 : Activer l'encodage ECI – la réponse à **how to enable eci**

ECI (Extended Channel Interpretation) indique à un lecteur QR que les données utilisent un jeu de caractères spécifique, tel que UTF‑8. C’est crucial lorsque votre charge utile comprend des caractères accentués, des emojis ou tout symbole non‑ASCII.

```csharp
        // Step 3: Enable ECI encoding mode and specify UTF‑8 as the character set
        generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ECIEncoding;
        generator.Parameters.Barcode.QR.QrECIEncoding = ECIEncodings.UTF8;
```

*Pourquoi activer l'ECI ?*  
Sans ECI, le lecteur QR suppose ISO‑8859‑1, ce qui peut corrompre le texte multilingue. Définir `QrEncodeMode` sur `ECIEncoding` et sélectionner `UTF8` garantit que les octets encodés correspondent à la chaîne originale.

## Étape 4 : Enregistrer l'image du code QR – la pièce finale pour **how to export qr**

Après avoir configuré le générateur, il suffit d'appeler `Save`. La méthode accepte un chemin de fichier et une énumération de format d'image.

```csharp
        // Step 4: Save the generated QR code image to a file
        generator.Save("QrEncodeModeECIEncoding.png", BarCodeImageFormat.Png);
    }
}
```

Le format PNG préserve les bords nets, ce que les lecteurs préfèrent. Le fichier `QrEncodeModeECIEncoding.png` apparaîtra dans le dossier de sortie du projet (généralement `bin\Debug\net6.0`).

## Exemple complet – de **create qr barcode** à une image prête à l'emploi

En assemblant toutes les pièces, voici le programme complet et autonome :

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Create a QR barcode generator with the desired text
        BarcodeGenerator generator = new BarcodeGenerator(EncodeTypes.QR, "Пример текста с Unicode 🚀");

        // Adjust module size for clearer rendering
        generator.Parameters.Barcode.XDimension.Pixels = 5;

        // Enable ECI encoding (UTF‑8) to support Unicode characters
        generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ECIEncoding;
        generator.Parameters.Barcode.QR.QrECIEncoding = ECIEncodings.UTF8;

        // Export the QR code as a PNG image
        generator.Save("UnicodeQr.png", BarCodeImageFormat.Png);
    }
}
```

### Résultat attendu

L'exécution du programme crée `UnicodeQr.png`. L'ouverture du fichier montre une matrice QR standard qui, lorsqu'elle est scannée avec un smartphone, se décode en :

```
Пример текста с Unicode 🚀
```

Parce que nous avons **enabled ECI**, le lecteur affiche correctement les caractères cyrilliques et l'emoji fusée.

## Comment générer une image de code QR dans différents formats

Si vous avez besoin d'un JPEG, BMP ou SVG à la place du PNG, il suffit de modifier l'argument `BarCodeImageFormat` :

```csharp
generator.Save("QrCode.jpg", BarCodeImageFormat.Jpeg);
generator.Save("QrCode.svg", BarCodeImageFormat.Svg);
```

Tous les formats conservent les mêmes paramètres d'encodage, ainsi **how to generate QR** reste cohérent quel que soit le type d'image.

## Comment exporter le QR pour les applications web

Les API Web renvoient souvent l'image QR sous forme de tableau d'octets. Vous pouvez adapter le code précédent comme suit :

```csharp
using System.IO;

// Generate the image in memory
using (MemoryStream ms = new MemoryStream())
{
    generator.Save(ms, BarCodeImageFormat.Png);
    byte[] qrBytes = ms.ToArray();

    // Example: write the bytes to an ASP.NET Core response
    // context.Response.ContentType = "image/png";
    // await context.Response.Body.WriteAsync(qrBytes);
}
```

Cet extrait répond à **how to export QR** depuis un point de terminaison côté serveur sans toucher au système de fichiers.

## Pièges courants et meilleures pratiques

| Problème | Pourquoi cela se produit | Solution |
|----------|--------------------------|----------|
| Les lecteurs renvoient du texte illisible | ECI non activé lorsque la charge utile contient du Unicode | Définir `QrEncodeMode = ECIEncoding` et `QrECIEncoding = UTF8` |
| L'image apparaît floue après mise à l'échelle | Valeur `XDimension.Pixels` trop basse | Augmenter la dimension en pixels (par ex., `6` ou `8`) avant l'enregistrement |
| Le chemin de fichier lève `UnauthorizedAccessException` | Tentative d'écriture en dehors du répertoire accessible de l'application | Utiliser un chemin relatif ou le dossier `%TEMP%` |
| La taille du fichier PNG est grande | Taille de module élevée + aucune compression | Utiliser `BarCodeImageFormat.Jpeg` pour une compression avec perte, ou réduire `XDimension` |

### Astuce pro

Lorsque vous **create QR barcode** pour l'impression sur des supports physiques, générez un format vectoriel (`Svg`) et laissez l'imprimante gérer la rasterisation. Les images vectorielles s'adaptent sans perdre de netteté, garantissant que le QR reste scannable à n'importe quelle taille.

## Prochaines étapes

* **Generate QR code image** avec des couleurs personnalisées (`generator.Parameters.Barcode.ForeColor = Color.Blue;`).
* Ajoutez un logo au centre du QR en utilisant `generator.Parameters.Barcode.QR.QrLogo`.
* Explorez d'autres types de code‑barres (DataMatrix, PDF417) en utilisant la même classe `BarcodeGenerator`.

En maîtrisant **create QR barcode**, **generate QR code image**, **how to enable ECI**, et **how to export QR**, vous pouvez intégrer des codes QR robustes et multilingues dans n'importe quelle application .NET.

---

## Que devriez‑vous apprendre ensuite ?

Les tutoriels suivants couvrent des sujets étroitement liés qui s'appuient sur les techniques démontrées dans ce guide. Chaque ressource comprend des exemples de code complets et fonctionnels avec des explications étape par étape pour vous aider à maîtriser des fonctionnalités API supplémentaires et explorer des approches d'implémentation alternatives dans vos propres projets.

- [How to Generate QR Code Image in Python with Aspose.Barcode – Full Guide](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)
- [How to generate QR code java using Aspose.BarCode library](/barcode/english/java/barcode-rendering-techniques/)
- [How to create PDF417 barcode image in C# – complete guide](/barcode/english/net/compact-pdf417-encoding/generate-pdf417-barcode-in-c-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}