---
category: general
date: 2026-12-19
description: Apprenez à enregistrer des images de codes‑barres en C# et à définir
  le rapport d’aspect des codes‑barres DataBar Stacked Omnidirectional avec un exemple
  complet et exécutable.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to save barcode
- how to set aspect ratio
- DataBar Stacked Omnidirectional barcode
- C# barcode generation
- barcode image format
language: fr
lastmod: 2026-12-19
og_description: Comment enregistrer des images de codes‑barres en C# et définir le
  rapport d’aspect des codes‑barres DataBar Stacked Omnidirectional – un guide étape
  par étape avec le code complet.
og_image_alt: Example showing how to save barcode image with aspect ratio 15
og_title: Comment enregistrer des images de code‑barres et définir le rapport d’aspect
  en C#
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: Learn how to save barcode images in C# and how to set aspect ratio
    for DataBar Stacked Omnidirectional barcodes with a complete, runnable example.
  headline: How to save barcode images and set aspect ratio in C#
  type: TechArticle
tags:
- barcode
- C#
- Aspose.BarCode
title: Comment enregistrer des images de code-barres et définir le rapport d’aspect
  en C#
url: /fr/python-java/general/how-to-save-barcode-images-and-set-aspect-ratio-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Comment enregistrer des images de code‑barres et définir le ratio d’aspect en C#

Si vous devez savoir **comment enregistrer des images de code‑barres** en C#, ce guide vous montre les étapes exactes. Nous aborderons également **comment définir le ratio d’aspect** pour les codes‑barres DataBar Stacked Omnidirectional, afin que vous puissiez contrôler la densité visuelle des symboles générés. À la fin du tutoriel, vous disposerez de deux fichiers PNG — chacun avec un ratio d’aspect différent — enregistrés dans le dossier de votre choix.

Ce tutoriel suppose que vous disposez d’une version récente de la bibliothèque Aspose.BarCode pour .NET et d’une compréhension de base du C#. Aucun service externe n’est requis ; tout s’exécute localement. Vous apprendrez à :

* Définir un répertoire de sortie de façon sécurisée.  
* Générer un code‑barres DataBar Stacked Omnidirectional avec des données d’exemple.  
* Ajuster la largeur de barre minimale (X‑Dimension) pour un rendu net.  
* Modifier le **ratio d’aspect** du symbole DataBar.  
* Enregistrer le code‑barres au format PNG en utilisant le format d’image approprié.

---

## Comment enregistrer des images de code‑barres en C#

La première étape consiste à préparer l’environnement pour l’enregistrement des fichiers. Le code ci‑dessous crée le dossier de sortie s’il n’existe pas déjà, puis initialise le générateur de code‑barres.

```csharp
using System;
using System.IO;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Step 1: Define the output folder and ensure it exists
        string outputFolder = Path.Combine(
            Environment.GetFolderPath(Environment.SpecialFolder.Desktop),
            "Barcodes");

        if (!Directory.Exists(outputFolder))
        {
            Directory.CreateDirectory(outputFolder);
        }

        // Step 2: Create a DataBar Stacked Omnidirectional barcode generator
        BarcodeGenerator barcode = new BarcodeGenerator(
            EncodeTypes.DatabarStackedOmniDirectional,
            "(01)12345678901231");

        // Step 3: Set the smallest bar width (X‑Dimension) to 2 pixels
        barcode.Parameters.Barcode.XDimension.Pixels = 2;

        // The remaining steps are explained in the next section.
    }
}
```

**Pourquoi c’est important :**  
*Créer le dossier programmatique* évite le `FileNotFoundException` lorsque vous appelez `Save`. Le paramètre `XDimension` contrôle la largeur minimale de la barre, ce qui influence directement la lisibilité de l’image enregistrée.

---

## Comment définir le ratio d’aspect pour les codes‑barres DataBar

La symbologie DataBar vous permet de contrôler la relation hauteur‑largeur via la propriété **AspectRatio**. Modifier cette valeur change l’aspect « vertical » du code‑barres sans affecter les données encodées.

```csharp
        // Step 4: Set aspect ratio to 15 and save the first image
        barcode.Parameters.Barcode.DataBar.AspectRatio = 15;
        string file15 = Path.Combine(outputFolder, "DatabarAspectRatio15.png");
        barcode.Save(file15, BarCodeImageFormat.Png);

        // Step 5: Change aspect ratio to 30 and save the second image
        barcode.Parameters.Barcode.DataBar.AspectRatio = 30;
        string file30 = Path.Combine(outputFolder, "DatabarAspectRatio30.png");
        barcode.Save(file30, BarCodeImageFormat.Png);

        Console.WriteLine($"Barcodes saved to: {outputFolder}");
    }
}
```

**Pourquoi vous devriez définir le ratio d’aspect :**  
Le ratio d’aspect par défaut peut produire un code‑barres trop compressé pour certains lecteurs ou procédés d’impression. En ajustant le ratio, vous pouvez :

* Augmenter l’espace vertical pour une meilleure tolérance du lecteur (`AspectRatio = 30`).  
* Réduire l’espace vertical lorsque vous avez besoin d’une étiquette compacte (`AspectRatio = 15`).

**Astuce cas limite :** Des valeurs en dehors de la plage 10–40 peuvent entraîner des distorsions ou des erreurs de rendu. Testez toujours l’image générée avec votre lecteur cible.

---

## Exemple complet, exécutable

Voici le programme complet que vous pouvez copier, coller et exécuter. Il inclut toutes les directives `using` nécessaires, la gestion du dossier, la configuration du code‑barres et la logique d’enregistrement.

```csharp
using System;
using System.IO;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Define and create the output folder
        string outputFolder = Path.Combine(
            Environment.GetFolderPath(Environment.SpecialFolder.Desktop),
            "Barcodes");

        if (!Directory.Exists(outputFolder))
        {
            Directory.CreateDirectory(outputFolder);
        }

        // Initialize the barcode generator with sample GTIN data
        BarcodeGenerator barcode = new BarcodeGenerator(
            EncodeTypes.DatabarStackedOmniDirectional,
            "(01)12345678901231");

        // Set the smallest bar width to 2 pixels for crisp edges
        barcode.Parameters.Barcode.XDimension.Pixels = 2;

        // First image – aspect ratio 15
        barcode.Parameters.Barcode.DataBar.AspectRatio = 15;
        string file15 = Path.Combine(outputFolder, "DatabarAspectRatio15.png");
        barcode.Save(file15, BarCodeImageFormat.Png);

        // Second image – aspect ratio 30
        barcode.Parameters.Barcode.DataBar.AspectRatio = 30;
        string file30 = Path.Combine(outputFolder, "DatabarAspectRatio30.png");
        barcode.Save(file30, BarCodeImageFormat.Png);

        Console.WriteLine($"Barcodes saved to: {outputFolder}");
    }
}
```

**Résultat attendu**

L’exécution du programme crée deux fichiers PNG dans `~/Desktop/Barcodes` :

* `DatabarAspectRatio15.png` – un code‑barres relativement compact.  
* `DatabarAspectRatio30.png` – un code‑barres plus haut avec davantage de marge verticale.

Les deux fichiers contiennent les mêmes données encodées `(01)12345678901231` et peuvent être lus par n’importe quel lecteur compatible DataBar.

---

## Pièges courants et conseils pratiques

| Problème | Comment éviter / corriger |
|----------|---------------------------|
| **Le dossier de sortie n’existe pas** | Utilisez `Directory.CreateDirectory` comme indiqué ; c’est idempotent. |
| **Permissions d’écriture insuffisantes** | Enregistrez dans un emplacement accessible à l’utilisateur (par ex., le Bureau ou `Environment.SpecialFolder.MyDocuments`). |
| **Format d’image incorrect** | `BarCodeImageFormat.Png` produit des images sans perte ; passez à `Jpeg` uniquement si la taille du fichier pose problème. |
| **Ratio d’aspect hors plage** | Conservez la valeur entre 10 et 40 ; testez avec votre lecteur pour trouver le ratio optimal. |
| **Le code‑barres apparaît flou** | Augmentez `XDimension.Pixels` (par ex., à 3 ou 4) pour une résolution supérieure, surtout pour les supports imprimés. |

---

## Conclusion

Vous savez maintenant **comment enregistrer des images de code‑barres** en C# et **comment définir le ratio d’aspect** pour les symboles DataBar Stacked Omnidirectional. L’exemple complet montre la préparation du dossier, la création du code‑barres, la manipulation du ratio d’aspect et l’enregistrement du fichier — le tout dans un programme autonome.

À partir d’ici, vous pouvez explorer :

* Générer d’autres types de code‑barres (`EncodeTypes.QR`, `EncodeTypes.Code128`, etc.).  
* Exporter vers des formats supplémentaires (`BarCodeImageFormat.Jpeg`, `BarCodeImageFormat.Svg`).  
* Ajuster dynamiquement `XDimension` en fonction de la résolution de sortie.  
* Intégrer les images générées dans des PDF ou des rapports.

N’hésitez pas à expérimenter différents ratios d’aspect et formats d’image pour répondre aux exigences de numérisation de votre projet. Bon codage !

## Que devriez‑vous apprendre ensuite ?

Les tutoriels suivants couvrent des sujets étroitement liés qui s’appuient sur les techniques démontrées dans ce guide. Chaque ressource inclut des exemples de code complets avec des explications pas à pas pour vous aider à maîtriser d’autres fonctionnalités de l’API et à explorer des approches d’implémentation alternatives dans vos propres projets.

- [How to generate barcode image in C# with DataBar Stacked Omni‑Directional](/barcode/english/python-java/general/how-to-generate-barcode-image-in-c-with-databar-stacked-omni/)
- [How to create barcode image and adjust its aspect ratio in C#](/barcode/english/python-java/general/how-to-create-barcode-image-and-adjust-its-aspect-ratio-in-c/)
- [How to save barcode images in C# using the BarcodeGenerator API](/barcode/english/python-java/general/how-to-save-barcode-images-in-c-using-the-barcodegenerator-a/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}