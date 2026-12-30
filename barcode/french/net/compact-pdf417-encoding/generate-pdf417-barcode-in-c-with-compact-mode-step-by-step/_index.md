---
category: barcode
date: 2026-12-30
description: Générez rapidement un code‑barres PDF417 en C#. Apprenez comment activer
  le mode compact, définir le nombre de colonnes et enregistrer le résultat sous forme
  d’image PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- generate PDF417 barcode in C#
- PDF417 column count
- compact mode PDF417
- Aspose.BarCode C#
- barcode image format PNG
language: fr
lastmod: 2026-12-30
og_description: Générez un code‑barres PDF417 en C# avec Aspose.BarCode. Ce guide
  montre comment activer le mode compact, définir les colonnes et produire une image
  PNG.
og_image_alt: Compact PDF417 barcode rendered as a PNG image
og_title: Générer un code‑barres PDF417 en C# – tutoriel du mode compact
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Generate PDF417 barcode in C# quickly. Learn how to enable compact
    mode, set column count, and save the result as a PNG image.
  headline: Generate PDF417 barcode in C# with compact mode – step‑by‑step guide
  type: TechArticle
- description: Generate PDF417 barcode in C# quickly. Learn how to enable compact
    mode, set column count, and save the result as a PNG image.
  name: Generate PDF417 barcode in C# with compact mode – step‑by‑step guide
  steps:
  - name: '**Unicode characters not rendering** – Ensure the source string is encoded
      as UTF‑8. The `BarcodeGenerator` constructor handles this automatically, but
      if you read the text from a file, open it with `Encoding.UTF8`.'
    text: '**Unicode characters not rendering** – Ensure the source string is encoded
      as UTF‑8. The `BarcodeGenerator` constructor handles this automatically, but
      if you read the text from a file, open it with `Encoding.UTF8`.'
  - name: '**X‑dimension too small** – Values below `1` pixel can produce blurry output
      on high‑resolution printers. Stick to `1` px or higher.'
    text: '**X‑dimension too small** – Values below `1` pixel can produce blurry output
      on high‑resolution printers. Stick to `1` px or higher.'
  - name: '**Scanner incompatibility with compact mode** – Test with the actual hardware.
      If a scanner fails, set `Truncate = false` as a fallback.'
    text: '**Scanner incompatibility with compact mode** – Test with the actual hardware.
      If a scanner fails, set `Truncate = false` as a fallback.'
  - name: '**File‑path issues** – Use an absolute path or `Path.Combine(Environment.CurrentDirectory,
      "output.png")` to avoid permission errors.'
    text: '**File‑path issues** – Use an absolute path or `Path.Combine(Environment.CurrentDirectory,
      "output.png")` to avoid permission errors.'
  type: HowTo
tags:
- PDF417
- C#
- barcode
- image generation
title: Générer un code‑barres PDF417 en C# avec le mode compact – guide étape par
  étape
url: /fr/net/compact-pdf417-encoding/generate-pdf417-barcode-in-c-with-compact-mode-step-by-step/
---

# Générer un code‑barres PDF417 en C# avec le mode compact – guide étape par étape

Si vous devez **générer un code‑barres PDF417 en C#**, ce guide vous accompagne pas à pas avec une solution complète prête à l’emploi. Vous verrez comment la bibliothèque Aspose.BarCode crée un symbole PDF417 compact, personnalise la taille du module et enregistre le résultat sous forme de fichier PNG.

Générer un code‑barres PDF417 est courant lorsqu’il faut encoder de grandes quantités de données pour des billets, des cartes d’embarquement ou des étiquettes d’inventaire. À la fin de ce tutoriel, vous disposerez d’un programme console autonome qui produit une image de code‑barres PDF417 compact en quelques lignes de code seulement.

## Ce que couvre ce tutoriel

* Installer le package NuGet **Aspose.BarCode**.  
* Configurer la X‑dimension (taille du module) et le nombre de colonnes.  
* Activer le mode compact en tronquant le symbole.  
* Enregistrer le code‑barres en tant qu’image PNG et vérifier le résultat.  

**Prérequis** : SDK .NET 6+ , un IDE compatible C# (Visual Studio, VS Code, Rider) et une connexion Internet pour installer le package NuGet. Aucune expérience préalable en codes‑barres n’est requise.

## Étape 1 : Installer la bibliothèque Aspose.BarCode

Ouvrez un terminal dans le dossier de votre projet et exécutez :

```bash
dotnet add package Aspose.BarCode
```

Le package `Aspose.BarCode` fournit `BarcodeGenerator`, `EncodeTypes` et l’énumération `BarCodeImageFormat` utilisées dans l’exemple.

## Étape 2 : Créer une structure d’application console

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

namespace Pdf417Demo
{
    class Program
    {
        static void Main(string[] args)
        {
            GeneratePdf417();
        }

        /// <summary>
        /// Generates a compact PDF417 barcode and saves it as a PNG file.
        /// </summary>
        private static void GeneratePdf417()
        {
            // -----------------------------------------------------------------
            // Step 3: Initialise the generator with PDF417 and the payload text
            // -----------------------------------------------------------------
            var generator = new BarcodeGenerator(EncodeTypes.Pdf417, "Åspóse.Barcóde©");

            // -----------------------------------------------------------------
            // Step 4: Set the module size (X‑dimension) in pixels
            // -----------------------------------------------------------------
            generator.Parameters.Barcode.XDimension.Pixels = 2;   // 2 px per module

            // -----------------------------------------------------------------
            // Step 5: Define the column count for the PDF417 symbol
            // -----------------------------------------------------------------
            generator.Parameters.Barcode.Pdf417.Columns = 3;      // fewer columns → narrower barcode

            // -----------------------------------------------------------------
            // Step 6: Activate compact mode by truncating empty rows
            // -----------------------------------------------------------------
            generator.Parameters.Barcode.Pdf417.Truncate = true;

            // -----------------------------------------------------------------
            // Step 7: Save the generated barcode as a PNG image
            // -----------------------------------------------------------------
            string outputPath = "CompactPdf417.png";
            generator.Save(outputPath, BarCodeImageFormat.Png);

            Console.WriteLine($"PDF417 barcode saved to {outputPath}");
        }
    }
}
```

### Pourquoi chaque ligne est importante

* **Initialiser le générateur** – `EncodeTypes.Pdf417` sélectionne la symbologie PDF417. Le texte d’exemple montre la prise en charge Unicode ; PDF417 peut encoder n’importe quel jeu de caractères 8 bits.  
* **X‑dimension** – Contrôle la taille physique de chaque module (le plus petit carré noir ou blanc). Une valeur de `2` pixels donne une image nette adaptée à la plupart des écrans.  
* **Colonnes** – Ajuste la largeur du code‑barres. Moins de colonnes rendent le symbole plus étroit mais augmentent le nombre de rangées.  
* **Mode compact** – Le paramètre `Truncate = true` supprime les rangées de remplissage inutiles, produisant un symbole plus compact.  
* **Enregistrement** – La méthode `Save` écrit l’image sur le disque. `BarCodeImageFormat.Png` offre une compression sans perte, idéale pour un traitement ultérieur ou l’impression.

## Paramètres PDF417 supplémentaires qui peuvent être utiles

| Paramètre | Description | Valeur typique |
|-----------|-------------|----------------|
| `generator.Parameters.Barcode.Pdf417.Rows` | Nombre maximal de rangées ; `0` laisse la bibliothèque calculer automatiquement. | `0` |
| `generator.Parameters.Barcode.Pdf417.ErrorLevel` | Niveau de correction d’erreurs (0‑8). Des valeurs plus élevées augmentent la redondance. | `2` |
| `generator.Parameters.Barcode.Pdf417.SecurityLevel` | Nombre de mots de code de correction d’erreurs. | `2` |
| `generator.Parameters.Barcode.Pdf417.Margin` | Marge blanche autour du code‑barres (pixels). | `10` |

Expérimentez avec ces valeurs pour répondre à des exigences spécifiques de scanner ou à des contraintes visuelles.

## Fonctionnement du mode compact – plongée approfondie

Le mode compact fonctionne en **tronquant** le symbole après la dernière rangée de données. La bibliothèque détermine le nombre minimal de rangées nécessaires pour stocker votre charge utile et élimine les rangées de remplissage vides. Cela réduit la hauteur totale, ce qui est particulièrement utile pour la billetterie mobile où l’espace d’écran est limité.

> **Astuce :** Lorsque vous activez `Truncate`, testez toujours le code‑barres avec le scanner cible. Certains scanners anciens attendent le symbole en taille pleine et peuvent rejeter les versions tronquées. Les scanners modernes, en revanche, gèrent le PDF417 compact sans problème.

## Calcul dynamique du nombre de colonnes

Si vous avez besoin d’un code‑barres qui s’adapte à une largeur spécifique, calculez le nombre de colonnes en fonction de la taille de module souhaitée :

```csharp
int targetWidthInPixels = 300; // Approx. 2 inches at 150 dpi
int moduleSize = 2;            // Must match XDimension.Pixels
int columns = targetWidthInPixels / moduleSize;
generator.Parameters.Barcode.Pdf417.Columns = Math.Max(1, columns);
```

Ajuster le nombre de colonnes à l’exécution vous permet de générer des codes‑barres qui s’adaptent à différentes tailles d’étiquettes ou composants d’interface utilisateur.

## Résultat attendu

L’exécution du programme crée un fichier nommé **CompactPdf417.png** dans le dossier du projet. L’image ressemble à l’illustration ci‑dessous :

![Compact PDF417 barcode rendered as a PNG image](https://example.com/placeholder.png){: .center-image alt="Code‑barres PDF417 compact rendu en image PNG"}

Le code‑barres contient la chaîne Unicode `"Åspóse.Barcóde©"` et est rendu en mode compact, ce qui occupe moins de rangées qu’un symbole PDF417 standard.

## Pièges courants et comment les éviter

1. **Caractères Unicode non affichés** – Assurez‑vous que la chaîne source est encodée en UTF‑8. Le constructeur `BarcodeGenerator` gère cela automatiquement, mais si vous lisez le texte depuis un fichier, ouvrez‑le avec `Encoding.UTF8`.  
2. **X‑dimension trop petite** – Des valeurs inférieures à `1` pixel peuvent produire un rendu flou sur les imprimantes haute résolution. Restez à `1` px ou plus.  
3. **Incompatibilité du scanner avec le mode compact** – Testez avec le matériel réel. Si un scanner échoue, définissez `Truncate = false` comme solution de secours.  
4. **Problèmes de chemin de fichier** – Utilisez un chemin absolu ou `Path.Combine(Environment.CurrentDirectory, "output.png")` pour éviter les erreurs de permission.

## Récapitulatif du code source complet



## Que devriez‑vous apprendre ensuite ?

Les tutoriels suivants couvrent des sujets étroitement liés qui s’appuient sur les techniques présentées dans ce guide. Chaque ressource comprend des exemples de code complets et fonctionnels avec des explications étape par étape pour vous aider à maîtriser des fonctionnalités API supplémentaires et explorer des approches d’implémentation alternatives dans vos propres projets.

- [Générer des codes‑barres PDF417 avec Aspose.BarCode pour .NET – Encodage PDF417 compact](/barcode/english/net/compact-pdf417-encoding/)
- [Générer un code‑barres PDF417 en PNG en C# – guide étape par étape](/barcode/english/net/compact-pdf417-encoding/generate-pdf417-barcode-as-png-in-c-step-by-step-guide/)
- [Comment générer un code‑barres micro PDF417 en C# – guide étape par étape](/barcode/english/net/compact-pdf417-encoding/how-to-generate-micro-pdf417-barcode-in-c-step-by-step-guide/)