---
category: barcode
date: 2026-12-22
description: Générez un code‑barres PDF417 en C# et apprenez à créer une image PNG
  avec une mise en page personnalisée — guide rapide pour la génération de codes‑barres.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- generate PDF417 barcode
- how to create pdf417
- create barcode png
- PDF417 C# example
- Aspose.BarCode tutorial
language: fr
lastmod: 2026-12-22
og_description: Générez un code‑barres PDF417 en C# et apprenez à créer une image
  PNG avec une mise en page personnalisée. Suivez l’exemple complet pour obtenir un
  fichier de code‑barres prêt à l’emploi.
og_image_alt: Generated PDF417 barcode saved as a PNG file
og_title: Générer un code‑barres PDF417 et créer un PNG de code‑barres en C# – guide
  étape par étape
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Generate PDF417 barcode in C# and learn how to create a PNG image with
    custom layout—quick guide for barcode generation.
  headline: Generate PDF417 barcode and create barcode PNG in C#
  type: TechArticle
tags:
- PDF417
- barcode
- C#
title: Générer un code‑barres PDF417 et créer un PNG de code‑barres en C#
url: /fr/net/compact-pdf417-encoding/generate-pdf417-barcode-and-create-barcode-png-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Générer un code‑barres PDF417 et créer un PNG de code‑barres en C#

Si vous devez **générer un code‑barres PDF417** pour une carte d'embarquement, un billet ou une étiquette d'inventaire, ce guide vous montre exactement comment le faire en C#. Dans les premières lignes, vous verrez un exemple complet et exécutable qui crée un code‑barres PDF417 et l'enregistre sous forme d'image PNG. Vous apprendrez également **comment créer un PDF417** avec une mise en page personnalisée afin que le code‑barres corresponde à la taille exacte requise.

Ce tutoriel couvre tout ce dont vous avez besoin :

* Le package NuGet requis et les espaces de noms.  
* Le code étape par étape qui initialise le générateur, configure les colonnes, les lignes et la correction d'erreurs, et écrit le fichier PNG.  
* Des astuces pour gérer de longues chaînes de données, ajuster la résolution de l'image et intégrer le code‑barres dans un document PDF.

Aucune expérience préalable avec les bibliothèques de codes‑barres n'est requise — juste un environnement de développement .NET de base.

## Prérequis

* .NET 6.0 SDK ou version ultérieure (le code fonctionne également avec .NET Core 3.1+).  
* Visual Studio 2022, VS Code, ou tout IDE compatible C#.  
* Le package NuGet **Aspose.BarCode for .NET** (ou toute bibliothèque exposant un `BarcodeGenerator` avec `EncodeTypes.Pdf417`). Installez-le avec :

```bash
dotnet add package Aspose.BarCode
```

## Étape 1 : Initialiser le générateur de code‑barres PDF417

La première ligne crée une instance de `BarcodeGenerator`, indique à la bibliothèque d'utiliser la symbologie PDF417, et fournit les données que vous souhaitez encoder.

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

// ...

// Step 1: Initialize a PDF417 barcode generator with the desired data
BarcodeGenerator generator = new BarcodeGenerator(
    EncodeTypes.Pdf417,
    "https://example.com/flight/AB1234");
```

**Pourquoi c'est important** – `EncodeTypes.Pdf417` sélectionne la norme 2‑D PDF417, qui peut stocker jusqu'à 1 800 caractères. Le constructeur valide également la longueur des données, vous obtenez ainsi une exception tôt si la chaîne est trop longue.

## Étape 2 : Configurer une mise en page personnalisée (colonnes, lignes et correction d'erreurs)

PDF417 vous permet de contrôler le nombre de colonnes et de lignes, ce qui influence directement la largeur et la hauteur du code‑barres. Ajuster ces valeurs vous aide à adapter le code‑barres à une taille d'étiquette prédéfinie.

```csharp
// Step 2: Configure a custom layout by setting columns, rows, and error correction
generator.Parameters.Barcode.Pdf417.Columns = 4;          // Number of data columns
generator.Parameters.Barcode.Pdf417.Rows = 9;             // Number of rows (height)
generator.Parameters.Barcode.Pdf417.ErrorLevel = 5;      // Range 0‑8, higher = more redundancy
```

**Pourquoi vous pourriez modifier ces paramètres**  

* **Columns** affecte la taille horizontale ; moins de colonnes rendent le code‑barres plus étroit.  
* **Rows** affecte la taille verticale ; plus de lignes augmentent la hauteur mais améliorent la lisibilité sur les scanners basse résolution.  
* **ErrorLevel** ajoute des données redondantes, utile lorsque le code‑barres peut être endommagé ou imprimé sur un support de mauvaise qualité.

## Étape 3 : Enregistrer le code‑barres en tant qu'image PNG

Le PNG est sans perte, ce qui le rend idéal pour l'impression et l'affichage à l'écran. La méthode `Save` écrit l'image générée sur le disque.

```csharp
using System;
using System.IO;

// Step 3: Save the generated barcode as a PNG image
string outputPath = Path.Combine(Directory.GetCurrentDirectory(), "CustomPdf417.png");
generator.Save(outputPath, BarCodeImageFormat.Png);
Console.WriteLine($"Barcode saved to {outputPath}");
```

**Ce que vous verrez** – Un fichier nommé `CustomPdf417.png` apparaît dans le dossier de votre projet. L'ouvrir affiche un code‑barres PDF417 propre qui encode l'URL que vous avez fournie.

## Exemple complet et exécutable

Créez un nouveau projet console (`dotnet new console`), remplacez le `Program.cs` généré par le code ci‑dessous, et exécutez-le. Le programme crée le fichier PNG dans le même dossier que l'exécutable.

```csharp
using System;
using System.IO;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Initialize the generator with the data to encode
        BarcodeGenerator generator = new BarcodeGenerator(
            EncodeTypes.Pdf417,
            "https://example.com/flight/AB1234");

        // Configure layout: 4 columns, 9 rows, medium error correction
        generator.Parameters.Barcode.Pdf417.Columns = 4;
        generator.Parameters.Barcode.Pdf417.Rows = 9;
        generator.Parameters.Barcode.Pdf417.ErrorLevel = 5;

        // Optional: increase image resolution for high‑quality prints
        generator.Parameters.ImageResolution = 300; // DPI

        // Save as PNG
        string outputPath = Path.Combine(Directory.GetCurrentDirectory(), "CustomPdf417.png");
        generator.Save(outputPath, BarCodeImageFormat.Png);

        Console.WriteLine($"Barcode saved to {outputPath}");
    }
}
```

**Sortie console attendue**

```
Barcode saved to C:\Path\To\Your\Project\CustomPdf417.png
```

Ouvrez le fichier PNG avec n'importe quel visualiseur d'images pour vérifier que le code‑barres a été généré correctement.

## Gestion de longues chaînes de données

PDF417 peut encoder jusqu'à 1 800 caractères, mais les paramètres de colonnes/lignes par défaut peuvent ne pas suffire pour des chaînes très longues. Si vous recevez une `ArgumentException` concernant un nombre insuffisant de lignes, laissez la bibliothèque calculer la taille optimale :

```csharp
generator.Parameters.Barcode.Pdf417.AutoSize = true;
```

Définir `AutoSize` à `true` permet à Aspose de choisir automatiquement la combinaison colonne/ligne qui correspond aux données, éliminant ainsi le besoin d'ajustement manuel.

## Intégrer le code‑barres dans un PDF (optionnel)

Si vous avez besoin du code‑barres dans un rapport PDF, vous pouvez l'enregistrer dans un `MemoryStream` et l'ajouter à un document Aspose.PDF sans écrire de fichier intermédiaire :

```csharp
using System.IO;
using Aspose.Pdf;
using Aspose.Pdf.Text;

// ...

using (MemoryStream ms = new MemoryStream())
{
    // Write PNG data to the memory stream
    generator.Save(ms, BarCodeImageFormat.Png);
    ms.Position = 0; // reset stream for reading

    // Create a new PDF document
    Document pdfDoc = new Document();
    Page page = pdfDoc.Pages.Add();

    // Add the barcode image to the PDF page
    Image pdfImage = new Image
    {
        ImageStream = ms,
        Width = 200,
        Height = 100,
        HorizontalAlignment = HorizontalAlignment.Center
    };
    page.Paragraphs.Add(pdfImage);

    // Save the PDF
    string pdfPath = Path.Combine(Directory.GetCurrentDirectory(), "BarcodeReport.pdf");
    pdfDoc.Save(pdfPath);
    Console.WriteLine($"PDF with barcode saved to {pdfPath}");
}
```

Cette approche garde tout en mémoire, ce qui est plus rapide pour les services web qui génèrent des PDF à la volée.

## Pièges courants et comment les éviter

| Problème                            | Cause                                   | Solution |
|-------------------------------------|----------------------------------------|----------|
| Le code‑barres apparaît flou à l'impression | PNG enregistré à faible DPI            | Définir `generator.Parameters.ImageResolution = 300;` avant `Save`. |
| Le scanner ne peut pas lire le code‑barres | Correction d'erreurs insuffisante      | Augmenter `ErrorLevel` (0‑8). |
| Exception fichier introuvable       | Chemin de sortie invalide               | Utiliser `Path.Combine(Directory.GetCurrentDirectory(), ...)` ou fournir un chemin absolu. |
| Données tronquées                   | Les données dépassent 1 800 caractères  | Diviser les données en plusieurs codes‑barres ou passer à une symbologie à plus grande capacité (p. ex., QR). |

## Astuce pro : Ajouter du texte lisible par l'homme

Si vous souhaitez que la valeur encodée apparaisse sous le code‑barres, activez la légende :

```csharp
generator.Parameters.Barcode.CodeText = "Flight AB1234";
generator.Parameters.Barcode.ShowCodeText = true;
```

Le texte sera rendu automatiquement lors de l'enregistrement de l'image.

## Conclusion

Vous savez maintenant comment **générer un code‑barres PDF417** en C# et **créer des fichiers PNG de code‑barres** avec une mise en page personnalisée. L'exemple complet couvre l'initialisation, la configuration de la mise en page, le réglage de la correction d'erreurs, la résolution d'image et l'enregistrement du fichier. Sections optionnelles

## Que devriez‑vous apprendre ensuite ?

Les tutoriels suivants couvrent des sujets étroitement liés qui s'appuient sur les techniques démontrées dans ce guide. Chaque ressource comprend des exemples de code complets et fonctionnels avec des explications étape par étape pour vous aider à maîtriser des fonctionnalités API supplémentaires et explorer des approches d'implémentation alternatives dans vos propres projets.

- [Comment générer un code‑barres PDF417 avec Aspose – Guide complet](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-with-aspose-complete-guide/)
- [Créer un code‑barres PDF417 avec mise en page personnalisée en C# en utilisant Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-with-custom-layout-in-c/)
- [Comment générer un code‑barres PDF417 en C# – exemple compact](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-compact-example/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}