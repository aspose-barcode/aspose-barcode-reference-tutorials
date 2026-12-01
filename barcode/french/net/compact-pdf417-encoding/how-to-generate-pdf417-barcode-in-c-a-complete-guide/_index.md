---
category: general
date: 2026-11-30
description: Apprenez à générer un code‑barres PDF417 en C# et à réduire sa taille.
  Ce tutoriel étape par étape montre comment définir la taille du code‑barres et enregistrer
  l’image.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- generate pdf417 barcode
- how to generate barcode image
- how to reduce barcode size
- how to set barcode size
language: fr
lastmod: 2026-11-30
og_description: Générez rapidement un code‑barres PDF417 en C#. Suivez ce guide pour
  apprendre à créer une image de code‑barres, réduire sa taille et définir la taille
  du code‑barres pour des résultats optimaux.
og_image_alt: generate pdf417 barcode example showing a compact PNG image
og_title: Générer un code‑barres PDF417 en C# – guide complet étape par étape
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Learn how to generate PDF417 barcode in C# and reduce barcode size.
    This step‑by‑step tutorial shows how to set barcode size and save the image.
  headline: How to generate PDF417 barcode in C# – a complete guide
  type: TechArticle
tags:
- barcode
- PDF417
- C#
- image generation
title: Comment générer un code‑barres PDF417 en C# – guide complet
url: /fr/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-a-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Comment générer un code-barres PDF417 en C# – guide complet

Si vous devez **générer un code-barres PDF417** pour un ticket mobile, une carte d'identité ou une étiquette d'inventaire, ce tutoriel vous montre exactement comment le faire. Vous verrez comment générer une image de code-barres, réduire sa taille et définir les dimensions exactes du code-barres avec seulement quelques lignes de code C#.

Dans les sections suivantes, vous apprendrez comment configurer le générateur de code-barres, ajuster les dimensions des modules, choisir le nombre de colonnes, activer le mode compact, et enfin enregistrer le résultat sous forme de fichier PNG. Aucun outil externe n'est requis — uniquement la bibliothèque Aspose.BarCode for .NET (ou toute API compatible) et un environnement de développement .NET.

---

## Ce dont vous aurez besoin

* .NET 6.0 ou ultérieur (le code fonctionne avec .NET Core et .NET Framework)
* Une référence au package NuGet **Aspose.BarCode for .NET** (`Aspose.BarCode`)
* Une connaissance de base de la syntaxe C# et de Visual Studio (ou votre IDE préféré)

Ces prérequis garantissent que le code se compile sans configuration supplémentaire.

---

## Générer un code-barres PDF417 avec C# (étape principale)

La première étape consiste à créer une instance de `BarcodeGenerator` et à spécifier le type `EncodeTypes.Pdf417`. Cela indique à la bibliothèque quelle symbologie utiliser.

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Step 1: Create a PDF417 barcode generator with the desired text
        BarcodeGenerator barcodeGenerator = new BarcodeGenerator(
            EncodeTypes.Pdf417,               // PDF417 symbology
            "Åspóse.Barcóde©");               // Data to encode (Unicode supported)

        // The rest of the configuration is handled in the next sections
    }
}
```

*Pourquoi c'est important* : Instancier le générateur avec `EncodeTypes.Pdf417` sélectionne automatiquement les règles d'encodage correctes pour PDF417, qui est un code-barres linéaire empilé capable de stocker de grandes quantités de données.

---

## Comment définir la taille du code-barres – ajustement des dimensions du module

La taille visuelle d'un code-barres est déterminée par la **dimension du module (X)**, qui définit la largeur de l'élément le plus petit. Vous pouvez la contrôler en pixels :

```csharp
// Step 2: Define the module (X) dimension in pixels
barcodeGenerator.Parameters.Barcode.XDimension.Pixels = 2;
```

Définir `XDimension.Pixels` à **2** produit un code-barres compact mais lisible. Des valeurs plus élevées augmentent la largeur globale, tandis que des valeurs plus faibles le rendent plus serré. Ajustez cette valeur pour correspondre au DPI de l'imprimante ou à la résolution de l'écran.

---

## Comment générer l'image du code-barres – choisir les colonnes et le format

PDF417 vous permet de spécifier le nombre de colonnes, ce qui influence l'équilibre entre la hauteur et la largeur du code-barres. Moins de colonnes produisent un code-barres plus haut ; plus de colonnes le rendent plus large.

```csharp
// Step 3: Set the number of columns for the PDF417 code
barcodeGenerator.Parameters.Barcode.Pdf417.Columns = 3;
```

Après avoir configuré les colonnes, vous pouvez générer l'image dans n'importe quel format pris en charge (PNG, JPEG, BMP, etc.). PNG est sans perte et fonctionne bien pour la plupart des scénarios d'interface utilisateur.

---

## Comment réduire la taille du code-barres – activer le mode compact

Lorsque vous avez besoin d'une empreinte plus petite, activez le **mode compact** en tronquant le code-barres. Cela supprime les marges inutiles et réduit la taille finale de l'image sans compromettre l'intégrité des données.

```csharp
// Step 4: Enable compact mode by truncating the barcode (reduces size)
barcodeGenerator.Parameters.Barcode.Pdf417.Truncate = true;
```

*Astuce* : Le mode compact est particulièrement utile pour les applications mobiles où l'espace d'écran est limité.

---

## Enregistrement du code-barres généré – étape finale

Enfin, écrivez le code-barres dans un fichier. La méthode `Save` accepte un chemin de fichier et une énumération de format d'image.

```csharp
// Step 5: Save the generated barcode as a PNG image
string outputPath = @"C:\Barcodes\CompactPdf417.png";
barcodeGenerator.Save(outputPath, BarCodeImageFormat.Png);
```

Lorsque vous exécutez le programme, `CompactPdf417.png` contiendra un code-barres PDF417 net qui respecte les paramètres de taille que vous avez définis.

---

## Exemple complet, exécutable

Assembler toutes les pièces donne un programme autonome que vous pouvez copier, coller et exécuter :

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Create the generator with the desired text
        BarcodeGenerator barcodeGenerator = new BarcodeGenerator(
            EncodeTypes.Pdf417,
            "Åspóse.Barcóde©");

        // Set module size (how to set barcode size)
        barcodeGenerator.Parameters.Barcode.XDimension.Pixels = 2;

        // Choose column count (affects overall dimensions)
        barcodeGenerator.Parameters.Barcode.Pdf417.Columns = 3;

        // Reduce visual footprint (how to reduce barcode size)
        barcodeGenerator.Parameters.Barcode.Pdf417.Truncate = true;

        // Save as PNG (how to generate barcode image)
        string outputPath = @"C:\Barcodes\CompactPdf417.png";
        barcodeGenerator.Save(outputPath, BarCodeImageFormat.Png);

        Console.WriteLine($"Barcode saved to {outputPath}");
    }
}
```

**Sortie attendue** : La console affiche le chemin du fichier, et l'image PNG montre un code-barres PDF417 compact qui encode la chaîne `"Åspóse.Barcóde©"`.

---

## Questions fréquentes et gestion des cas limites

| Question | Réponse |
|----------|--------|
| *Que faire si les données contiennent plus de caractères qu'un seul symbole PDF417 ne peut contenir ?* | PDF417 divise automatiquement les données en plusieurs lignes. Vous pouvez augmenter `Columns` ou laisser la bibliothèque gérer le dépassement de lignes. |
| *Puis-je modifier le niveau de correction d'erreur ?* | Oui. Utilisez `barcodeGenerator.Parameters.Barcode.Pdf417.ErrorLevel = Pdf417ErrorLevel.Level3;` (Level0–Level8). Des niveaux plus élevés augmentent la redondance mais aussi la taille. |
| *Comment générer un code-barres avec un arrière-plan transparent ?* | Définissez `barcodeGenerator.Parameters.Barcode.BackgroundColor = System.Drawing.Color.Transparent;` avant d'appeler `Save`. |
| *Unicode est‑il pris en charge ?* | Absolument. L'exemple utilise des caractères comme `Å` et `©`. La bibliothèque les encode en interne en UTF‑8. |
| *Que faire si j'ai besoin d'un JPEG au lieu d'un PNG ?* | Remplacez `BarCodeImageFormat.Png` par `BarCodeImageFormat.Jpeg`. Ajustez la qualité via `barcodeGenerator.Parameters.Image.JpegQuality`. |

Ces réponses anticipent les scénarios « et si » que les développeurs rencontrent souvent lorsqu'ils travaillent avec la génération de code-barres.

---

## Bonnes pratiques et conseils de performance

* **Réutilisez le générateur** si vous devez créer de nombreux codes-barres dans une boucle — modifiez uniquement la propriété `CodeText` au lieu de recréer l'objet.
* **Mettez en cache les valeurs XDimension** lors de la génération de codes-barres pour le même DPI d'imprimante afin d'éviter de recalculer la taille.
* **Validez les données d'entrée** avant l'encodage ; PDF417 lève une exception pour les chaînes nulles ou vides.
* **Libérez les objets** une fois terminé (par ex., encapsulez le générateur dans un bloc `using`) pour libérer rapidement les ressources natives.

---

## Prochaines étapes

Maintenant que vous savez **comment générer l'image du code-barres**, **comment réduire la taille du code-barres**, et **comment définir la taille du code-barres**, vous pouvez explorer des sujets connexes :

* **Intégrer le code-barres dans un PDF** – utilisez Aspose.PDF pour placer le PNG directement sur une page de document.
* **Scanner les codes-barres PDF417** – intégrez le `BarcodeReader` d'Aspose.BarCode pour décoder l'image que vous venez de créer.
* **Génération dynamique de code-barres dans ASP.NET Core** – renvoyez le PNG comme réponse HTTP pour un rendu à la volée.

Chaque extension s'appuie sur les concepts abordés dans ce guide et étend l'utilité de votre flux de travail de code-barres.

---

## Conclusion

Vous disposez maintenant d'une méthode complète, prête pour la production, pour **générer un code-barres PDF417** en C#. En configurant les dimensions du module, le nombre de colonnes et le mode compact, vous contrôlez **comment définir la taille du code-barres** et **comment réduire la taille du code-barres**, tandis que l'appel `Save` montre **comment générer l'image du code-barres** au format PNG. Expérimentez avec différents paramètres, intégrez le code dans vos propres services, et profitez d'une génération fiable de code-barres sans outils externes.

## Que devriez‑vous apprendre ensuite ?

Les tutoriels suivants couvrent des sujets étroitement liés qui s'appuient sur les techniques démontrées dans ce guide. Chaque ressource comprend des exemples de code complets et fonctionnels avec des explications étape par étape pour vous aider à maîtriser des fonctionnalités API supplémentaires et explorer des approches d'implémentation alternatives dans vos propres projets.

- [Comment générer un code-barres PDF417 en C# et définir la taille du code-barres](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-and-set-barcode-size/)
- [Comment générer un code-barres PDF417 en C# – guide étape par étape](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-step-by-step-guide/)
- [Comment générer un code-barres micro PDF417 en C# – guide étape par étape](/barcode/english/net/compact-pdf417-encoding/how-to-generate-micro-pdf417-barcode-in-c-step-by-step-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}