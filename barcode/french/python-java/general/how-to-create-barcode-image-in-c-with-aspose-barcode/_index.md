---
category: general
date: 2026-12-19
description: Apprenez à créer une image de code‑barres en C# — générez un code‑barres,
  définissez les colonnes, définissez les lignes et enregistrez des fichiers PNG à
  l’aide d’Aspose.BarCode.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create barcode image
- how to generate barcode
- how to set columns
- how to set rows
- barcode generator c#
language: fr
lastmod: 2026-12-19
og_description: Créez rapidement une image de code-barres en C#. Ce tutoriel montre
  comment générer un code-barres, définir les colonnes, définir les lignes et enregistrer
  des fichiers PNG avec Aspose.BarCode.
og_image_alt: C# code generating a barcode image with custom column and row settings
og_title: Créer une image de code‑barres en C# – guide étape par étape
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: Learn how to create barcode image in C#—generate a barcode, set columns,
    set rows, and save PNG files using Aspose.BarCode.
  headline: How to create barcode image in C# with Aspose.BarCode
  type: TechArticle
tags:
- barcode
- C#
- Aspose.BarCode
title: Comment créer une image de code-barres en C# avec Aspose.BarCode
url: /fr/python-java/general/how-to-create-barcode-image-in-c-with-aspose-barcode/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Comment créer une image de code-barres en C# avec Aspose.BarCode

Si vous devez **créer une image de code-barres** dans une application .NET, ce guide vous montre une solution complète, prête à l’emploi. Vous verrez comment **générer un code-barres**, ajuster le nombre de colonnes, modifier le nombre de lignes et enregistrer les résultats sous forme de fichiers PNG — le tout avec la bibliothèque Aspose.BarCode pour C#.

La génération de codes-barres est une exigence courante pour les systèmes d’inventaire, les plateformes de billetterie et les terminaux de point de vente. À la fin de ce tutoriel, vous disposerez de deux fichiers PNG (`DatabarCols4.png` et `DatabarRows3.png`) qui illustrent comment contrôler la disposition d’un code-barres DataBar Expanded Stacked.

## Prérequis

* SDK .NET 6.0 ou ultérieur (le code fonctionne également avec .NET Framework 4.6+)
* Visual Studio 2022 ou tout IDE compatible C#
* Une référence NuGet à **Aspose.BarCode** (l’essai gratuit fonctionne pour le développement)

Vous pouvez ajouter le package depuis la ligne de commande :

```bash
dotnet add package Aspose.BarCode
```

> **Conseil pro :** Si vous prévoyez de générer de nombreux codes-barres en lot, réutilisez une seule instance de `BarcodeGenerator` et ne modifiez que les paramètres qui diffèrent. Cela réduit les allocations de mémoire.

## Étape 1 : Configurer le dossier de sortie

Tout d’abord, décidez où les fichiers PNG seront écrits. Le code ci‑dessous crée le répertoire s’il n’existe pas.

```csharp
using System;
using System.IO;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

string outputDir = Path.Combine(Environment.CurrentDirectory, "Barcodes");

// Ensure the folder exists
Directory.CreateDirectory(outputDir);
Console.WriteLine($"Output directory: {outputDir}");
```

## Étape 2 : Créer un générateur de code-barres et générer le code-barres de base

L’étape **comment générer un code-barres** utilise `EncodeTypes.DatabarExpandedStacked`. Ce type prend en charge la configuration des colonnes et des lignes, que nous modifierons plus tard.

```csharp
// Step 2: Create a DataBar Expanded Stacked barcode generator
var barcodeGenerator = new BarcodeGenerator(
    EncodeTypes.DatabarExpandedStacked,
    "Databar Expanded Stacked long");

// The generator now holds a barcode object ready for customization
Console.WriteLine("Barcode generator instantiated.");
```

## Étape 3 : Comment définir les colonnes – configurer 4 colonnes

Un code-barres DataBar peut être divisé en plusieurs colonnes. La valeur par défaut est 1 colonne, mais vous pouvez la modifier avec la propriété `Columns`.

```csharp
// Step 3: Set the number of columns (default rows remain unchanged)
barcodeGenerator.Parameters.Barcode.DataBar.Columns = 4;

// Save the image that reflects the column change
string colsPath = Path.Combine(outputDir, "DatabarCols4.png");
barcodeGenerator.Save(colsPath, BarCodeImageFormat.Png);
Console.WriteLine($"Barcode with 4 columns saved to {colsPath}");
```

**Pourquoi les colonnes sont importantes :** Plus de colonnes répartissent les données horizontalement, ce qui peut être utile lorsque le code-barres doit s’adapter à une étiquette large ou lorsque les appareils de lecture attendent une disposition spécifique.

## Étape 4 : Comment définir les lignes – configurer 3 lignes

Après avoir enregistré l’image ajustée en colonnes, vous pouvez modifier le nombre de lignes. L’étape **comment définir les lignes** montre cela.

```csharp
// Step 4: Change the barcode to use a specific number of rows
barcodeGenerator.Parameters.Barcode.DataBar.Rows = 3;

// Save the image that reflects the row change
string rowsPath = Path.Combine(outputDir, "DatabarRows3.png");
barcodeGenerator.Save(rowsPath, BarCodeImageFormat.Png);
Console.WriteLine($"Barcode with 3 rows saved to {rowsPath}");
```

**Pourquoi les lignes sont importantes :** Ajouter des lignes empile le code-barres verticalement, ce qui peut réduire la largeur globale de l’image et améliorer la lisibilité sur des surfaces étroites.

## Étape 5 : Code source complet pour copier‑coller rapidement

Ci‑dessous se trouve le programme complet et autonome. Copiez‑le dans un nouveau projet console (`dotnet new console`) et exécutez‑le. Les deux fichiers PNG apparaîtront dans le dossier `Barcodes`.

```csharp
using System;
using System.IO;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

namespace BarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // -----------------------------------------------------------------
            // 1️⃣ Set up output directory
            // -----------------------------------------------------------------
            string outputDir = Path.Combine(Environment.CurrentDirectory, "Barcodes");
            Directory.CreateDirectory(outputDir);
            Console.WriteLine($"Output directory: {outputDir}");

            // -----------------------------------------------------------------
            // 2️⃣ Create the generator (how to generate barcode)
            // -----------------------------------------------------------------
            var barcodeGenerator = new BarcodeGenerator(
                EncodeTypes.DatabarExpandedStacked,
                "Databar Expanded Stacked long");

            // -----------------------------------------------------------------
            // 3️⃣ Set columns (how to set columns)
            // -----------------------------------------------------------------
            barcodeGenerator.Parameters.Barcode.DataBar.Columns = 4;
            string colsPath = Path.Combine(outputDir, "DatabarCols4.png");
            barcodeGenerator.Save(colsPath, BarCodeImageFormat.Png);
            Console.WriteLine($"Saved barcode with 4 columns → {colsPath}");

            // -----------------------------------------------------------------
            // 4️⃣ Set rows (how to set rows)
            // -----------------------------------------------------------------
            barcodeGenerator.Parameters.Barcode.DataBar.Rows = 3;
            string rowsPath = Path.Combine(outputDir, "DatabarRows3.png");
            barcodeGenerator.Save(rowsPath, BarCodeImageFormat.Png);
            Console.WriteLine($"Saved barcode with 3 rows → {rowsPath}");

            // -----------------------------------------------------------------
            // 5️⃣ Finish
            // -----------------------------------------------------------------
            Console.WriteLine("Barcode image creation complete.");
        }
    }
}
```

### Résultat attendu

L’exécution du programme affiche des messages console similaires à :

```
Output directory: C:\Projects\BarcodeDemo\Barcodes
Barcode generator instantiated.
Saved barcode with 4 columns → C:\Projects\BarcodeDemo\Barcodes\DatabarCols4.png
Saved barcode with 3 rows → C:\Projects\BarcodeDemo\Barcodes\DatabarRows3.png
Barcode image creation complete.
```

Ouvrez les deux fichiers PNG pour voir la différence visuelle :

* **DatabarCols4.png** – une seule ligne divisée en quatre colonnes horizontales.  
* **DatabarRows3.png** – les mêmes données empilées en trois lignes verticales.

Les deux images sont des **images de code-barres** valides qui peuvent être scannées par n’importe quel lecteur DataBar standard.

## Questions fréquentes & cas particuliers

| Question | Réponse |
|----------|--------|
| *Puis-je utiliser un autre type de code-barres ?* | Oui. Remplacez `EncodeTypes.DatabarExpandedStacked` par n’importe quel type pris en charge (par ex., `EncodeTypes.Code128`). Les paramètres de colonnes/lignes ne s’appliquent qu’aux familles DataBar. |
| *Et si j’ai besoin d’un autre format d’image ?* | Modifiez `BarCodeImageFormat.Png` en `Jpeg`, `Bmp` ou `Gif`. La méthode `Save` gère automatiquement la conversion. |
| *Dois‑je libérer le générateur ?* | `BarcodeGenerator` implémente `IDisposable`. Dans un service de longue durée, encapsulez‑le dans un bloc `using` ou appelez `Dispose()` une fois terminé. |
| *Comment définir la taille de l’image ?* | Utilisez `barcodeGenerator.Parameters.Image.Width` et `Height` avant d’appeler `Save`. |
| *L’essai gratuit suffit‑il pour la production ?* | L’essai désactive le filigrane et convient au développement. Achetez une licence pour une utilisation en production. |

## Conclusion

Vous savez maintenant comment **créer des fichiers image de code-barres** en C# avec Aspose.BarCode, comment **générer un code-barres**, comment **définir les colonnes** et comment **définir les lignes**. L’exemple complet montre l’ensemble du flux de travail, de la configuration du projet à l’enregistrement des fichiers PNG.

Ensuite, vous pourriez explorer :

* Ajouter des **couleurs de code-barres** personnalisées (`Parameters.Barcode.ForeColor` / `BackColor`)
* Intégrer le code-barres dans un PDF avec Aspose.PDF
* Générer plusieurs codes-barres dans une boucle pour un étiquetage d’inventaire en masse

Bon codage, et n’hésitez pas à expérimenter d’autres symbologies de code-barres et paramètres d’image !

## Que devriez‑vous apprendre ensuite ?

Les tutoriels suivants couvrent des sujets étroitement liés qui s’appuient sur les techniques démontrées dans ce guide. Chaque ressource inclut des exemples de code complets et fonctionnels avec des explications étape par étape pour vous aider à maîtriser des fonctionnalités supplémentaires de l’API et à explorer des approches d’implémentation alternatives dans vos propres projets.

- [Comment définir les colonnes et les lignes d’un code-barres avec C# BarcodeGenerator](/barcode/english/python-java/general/how-to-set-barcode-columns-and-rows-with-c-barcodegenerator/)
- [Comment générer un code-barres, définir une taille personnalisée et enregistrer l’image en C#](/barcode/english/python-java/general/how-to-generate-barcode-set-custom-size-and-save-image-in-c/)
- [Comment créer une image de code-barres avec Aspose.Barcode en C#](/barcode/english/python-java/general/how-to-create-barcode-image-with-aspose-barcode-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}