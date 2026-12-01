---
category: general
date: 2026-11-30
description: Apprenez à créer un code‑barres micro PDF417 en C# et à générer une image
  de code‑barres en C# avec un exemple complet et exécutable.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create micro PDF417 barcode
- create barcode image C#
- Micro PDF417 C# example
- barcode generator C#
- barcode X‑dimension pixels
language: fr
lastmod: 2026-11-30
og_description: Créez un code‑barres micro PDF417 en C# et générez une image de code‑barres
  en C# grâce à ce tutoriel complet incluant le code source complet et des conseils
  de bonnes pratiques.
og_image_alt: Screenshot of a generated micro PDF417 barcode saved as a PNG file
og_title: Créer un code‑barres micro PDF417 en C# – guide étape par étape
schemas:
- author: GroupDocs
  dateModified: '2026-11-30'
  description: Learn how to create micro PDF417 barcode in C# and create barcode image
    C# with a complete, runnable example.
  headline: How to create micro PDF417 barcode in C# and generate a barcode image
  type: TechArticle
tags:
- barcode
- C#
- PDF417
title: Comment créer un code‑barres micro PDF417 en C# et générer une image de code‑barres
url: /fr/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-in-c-and-generate-a-barco/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Comment créer un code‑barres micro PDF417 en C# et générer une image de code‑barres

Si vous devez **créer un code‑barres micro PDF417** dans une application .NET, ce guide vous montre exactement comment le faire et comment **créer des fichiers image de code‑barres C#** qui peuvent être utilisés dans des rapports, des étiquettes ou des applications mobiles. Vous verrez un exemple complet, prêt à l’exécution, comprendrez pourquoi chaque paramètre est important et apprendrez à adapter le code à différentes exigences.

Le tutoriel couvre :

* Configuration de la bibliothèque de génération de code‑barres  
* Configuration de la X‑dimension et du nombre de colonnes pour un symbole Micro PDF417  
* Enregistrement du résultat sous forme de fichier PNG  
* Astuces pour gérer les caractères Unicode et le redimensionnement de l’image  

Aucune documentation externe n’est requise — il suffit de copier le code, de l’exécuter, et vous obtiendrez une image de code‑barres sur le disque.

## Prérequis

Avant de commencer, assurez‑vous d’avoir :

* .NET 6.0 ou supérieur (le code fonctionne également avec .NET Framework 4.7+)  
* Une référence à une bibliothèque de génération de code‑barres qui prend en charge Micro PDF417, telle que **Aspose.BarCode for .NET** ou **GroupDocs.Barcode**. L’exemple utilise l’espace de noms Aspose, mais les appels d’API sont similaires dans d’autres bibliothèques.  
* Un IDE ou un éditeur avec lequel vous êtes à l’aise (Visual Studio, Rider ou VS Code)

## Étape 1 : Installer la bibliothèque de code‑barres

Ajoutez le package NuGet à votre projet :

```bash
dotnet add package Aspose.BarCode
```

Le package fournit la classe `BarcodeGenerator`, l’énumération `EncodeTypes` et l’énumération `BarCodeImageFormat` utilisées plus tard.

## Étape 2 : Initialiser le générateur et choisir le format Micro PDF417

Créer un **code‑barres Micro PDF417** commence avec le constructeur `BarcodeGenerator`. Vous transmettez la valeur d’énumération `EncodeTypes.MicroPdf417` et le texte que vous souhaitez encoder.

```csharp
using Aspose.BarCode.Generation;
using Aspose.BarCode;

class Program
{
    static void Main()
    {
        // Step 2: Initialize the generator with Micro PDF417 and the data string
        var generator = new BarcodeGenerator(EncodeTypes.MicroPdf417, "Åspóse.Barcóde©");
```

*Pourquoi c’est important* : `EncodeTypes.MicroPdf417` indique à la bibliothèque de produire la version compacte de PDF417, idéale pour les petites étiquettes ou les écrans mobiles. La chaîne de données peut contenir des caractères Unicode ; le générateur sélectionne automatiquement le mode d’encodage approprié.

## Étape 3 : Définir la X‑dimension (largeur du module) en pixels

La X‑dimension contrôle la largeur de chaque module du code‑barres. Une valeur de 2 pixels donne une image claire et lisible tout en conservant une taille globale réduite.

```csharp
        // Step 3: Define the module width (X‑dimension) in pixels
        generator.Parameters.Barcode.XDimension.Pixels = 2;
```

**Astuce** : Si vous avez besoin d’un code‑barres plus grand pour une impression sur affiche, augmentez cette valeur à 4 ou 5 pixels. La diminuer en dessous de 1 pixel peut rendre le code‑barres illisible pour la plupart des scanners.

## Étape 4 : Choisir le nombre de colonnes

Micro PDF417 vous permet de spécifier le nombre de colonnes que le symbole doit comporter. Quatre colonnes offrent un bon équilibre entre lisibilité et compacité pour la plupart des cas d’utilisation.

```csharp
        // Step 4: Set the number of columns (4 is a common default)
        generator.Parameters.Barcode.Pdf417.Columns = 4;
```

**Cas particulier** : Lors de l’encodage de chaînes très longues, la bibliothèque peut augmenter automatiquement le nombre de colonnes. Vous pouvez remplacer ce comportement en définissant également `Rows` si vous avez besoin d’une mise en page fixe.

## Étape 5 : Enregistrer le code‑barres en image PNG

Enfin, écrivez le code‑barres dans un fichier. Le PNG préserve les bords nets nécessaires à un scan fiable.

```csharp
        // Step 5: Save the generated barcode as a PNG file
        string outputPath = Path.Combine(
            Environment.GetFolderPath(Environment.SpecialFolder.Desktop),
            "MicroPdf417.png");

        generator.Save(outputPath, BarCodeImageFormat.Png);
        Console.WriteLine($"Barcode saved to {outputPath}");
    }
}
```

Après l’exécution du programme, vous trouverez `MicroPdf417.png` sur votre bureau. L’ouverture du fichier montre un symbole Micro PDF417 propre qui encode le texte Unicode d’origine.

## Exemple complet, exécutable

En assemblant tous les éléments, voici le fichier source complet que vous pouvez copier dans un nouveau projet console :

```csharp
using System;
using System.IO;
using Aspose.BarCode.Generation;
using Aspose.BarCode;

namespace BarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // Initialize generator with Micro PDF417 and sample data
            var generator = new BarcodeGenerator(EncodeTypes.MicroPdf417, "Åspóse.Barcóde©");

            // Configure visual properties
            generator.Parameters.Barcode.XDimension.Pixels = 2;   // module width
            generator.Parameters.Barcode.Pdf417.Columns = 4;    // column count

            // Determine output location (desktop for convenience)
            string outputPath = Path.Combine(
                Environment.GetFolderPath(Environment.SpecialFolder.Desktop),
                "MicroPdf417.png");

            // Save as PNG
            generator.Save(outputPath, BarCodeImageFormat.Png);

            Console.WriteLine($"Barcode saved to {outputPath}");
        }
    }
}
```

### Sortie attendue

L’exécution du programme affiche une ligne de confirmation :

```
Barcode saved to C:\Users\<YourUser>\Desktop\MicroPdf417.png
```

L’ouverture du PNG montre un code‑barres Micro PDF417 compact qui encode la chaîne `Åspóse.Barcóde©`.

## Questions fréquentes et comment les gérer

| Question | Réponse |
|----------|--------|
| **Puis‑je générer d’autres formats d’image ?** | Oui. Remplacez `BarCodeImageFormat.Png` par `Jpeg`, `Bmp` ou `Gif` selon vos exigences en aval. |
| **Que faire si le code‑barres apparaît trop petit sur des écrans haute‑DPI ?** | Augmentez `XDimension.Pixels` ou définissez `generator.Parameters.Barcode.YDimension.Pixels` pour contrôler le redimensionnement vertical. |
| **Dois‑je définir la correction d’erreurs manuellement ?** | Micro PDF417 utilise une correction d’erreurs intégrée ; la bibliothèque choisit automatiquement le niveau optimal en fonction de la longueur de vos données. |
| **Comment intégrer le PNG dans un rapport PDF ?** | Utilisez une bibliothèque PDF (par ex., iText7) pour ajouter le flux d’image retourné par `generator.GenerateBarCodeImage()` au lieu de l’enregistrer d’abord sur le disque. |
| **Le texte Unicode est‑il sûr pour tous les scanners ?** | La plupart des scanners modernes prennent en charge UTF‑8 dans PDF417. Si vous rencontrez des problèmes de compatibilité, remplacez les caractères spéciaux par leurs équivalents ASCII avant l’encodage. |

## Astuce pro : réutiliser le générateur pour le traitement par lots

Si vous devez créer de nombreux codes‑barres (par ex., pour un catalogue de produits), instanciez le `BarcodeGenerator` une seule fois, modifiez `generator.CodeText` pour chaque élément, et appelez `Save` de façon répétée. Cela évite le surcoût de recréation de l’objet et accélère les traitements par lots.

```csharp
var generator = new BarcodeGenerator(EncodeTypes.MicroPdf417, string.Empty);
generator.Parameters.Barcode.XDimension.Pixels = 2;
generator.Parameters.Barcode.Pdf417.Columns = 4;

foreach (var product in productList)
{
    generator.CodeText = product.Sku;          // set new data
    string fileName = $"{product.Sku}.png";
    generator.Save(Path.Combine(outputFolder, fileName), BarCodeImageFormat.Png);
}
```

## Conclusion

Vous savez maintenant comment **créer un code‑barres micro PDF417** en C# et **créer des fichiers image de code‑barres C#** prêts pour l’impression, l’intégration ou la distribution numérique. L’exemple montre les étapes essentielles — initialisation du générateur, configuration de la X‑dimension et des colonnes, et enregistrement d’une image PNG — tout en couvrant les variantes courantes telles que les différents formats d’image, le redimensionnement et le traitement par lots.

### Que explorer ensuite

* **Scannez le code‑barres** avec un SDK mobile (par ex., ZXing.Net) pour vérifier la lisibilité.  
* **Générez d’autres symboles 2‑D** comme QR Code ou Data Matrix en utilisant la même classe `BarcodeGenerator`.  
* **Personnalisez les couleurs** en définissant `generator.Parameters.Barcode.ForeColor` et `BackColor`.  
* **Intégrez avec ASP.NET Core** pour servir les images de code‑barres à la demande via un point d’accès API.

N’hésitez pas à expérimenter avec les paramètres, à remplacer le texte d’exemple et à incorporer le code dans vos propres projets. Bon codage !

## Que devriez‑vous apprendre ensuite ?

Les tutoriels suivants couvrent des sujets étroitement liés qui s’appuient sur les techniques démontrées dans ce guide. Chaque ressource comprend des exemples de code complets et fonctionnels avec des explications étape par étape pour vous aider à maîtriser des fonctionnalités API supplémentaires et à explorer des approches d’implémentation alternatives dans vos propres projets.

- [Comment créer un code‑barres micro PDF417 et le convertir en PNG en C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-and-convert-it-to-png-in/)
- [Créer un PNG de code‑barres en C# – guide complet du GS1 Micro PDF417](/barcode/english/net/gs1-barcode-encoding/create-barcode-png-in-c-full-guide-to-gs1-micro-pdf417/)
- [Comment créer un code‑barres micro PDF417 en C# – guide pas à pas](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-in-c-step-by-step-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}