---
category: barcode
date: 2026-12-30
description: Créer un code‑barres PDF417 en C# avec Aspose.BarCode, configurer des
  colonnes personnalisées, définir la taille du module et exporter le résultat en
  image PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create PDF417 barcode
- custom columns
- export PNG
- Aspose.BarCode
- C# barcode generation
language: fr
lastmod: 2026-12-30
og_description: Créer un code‑barres PDF417 en C# avec des colonnes personnalisées,
  ajuster la taille du module et l’exporter en image PNG à l’aide d’Aspose.BarCode.
og_image_alt: Generated PDF417 barcode saved as a PNG file
og_title: Créer un code‑barres PDF417 – colonnes personnalisées et exportation PNG
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Create PDF417 barcode in C# using Aspose.BarCode, configure custom
    columns, set module size, and export the result as a PNG image.
  headline: Create PDF417 barcode with custom columns and export as PNG
  type: TechArticle
tags:
- PDF417
- barcode
- C#
- Aspose
title: Créer un code‑barres PDF417 avec des colonnes personnalisées et l’exporter
  au format PNG
url: /fr/net/compact-pdf417-encoding/create-pdf417-barcode-with-custom-columns-and-export-as-png/
---

# Créer un code-barres PDF417 avec colonnes personnalisées et l'exporter en PNG

Si vous devez **créer un code-barres PDF417** dans un projet .NET, ce guide vous montre exactement comment procéder. Vous apprendrez à configurer des colonnes personnalisées, à définir la taille du module et à exporter le code-barres en image PNG—le tout en quelques lignes de C#.

Générer un code-barres PDF417 est courant lorsque vous souhaitez encoder de grandes quantités de données pour les scanner sur des appareils mobiles ou des lecteurs dédiés. Ce tutoriel couvre tout, de l'initialisation du générateur à l'ajustement de la mise en page, puis à l'enregistrement de l'image, afin que vous puissiez copier le code directement dans votre propre application.

## Ce dont vous avez besoin

- .NET 6.0 ou ultérieur (le code fonctionne également avec .NET Core et .NET Framework)  
- **Aspose.BarCode for .NET** – un package NuGet gratuit qui prend en charge la génération PDF417  
- Un environnement de développement tel que Visual Studio ou VS Code  

## Étape 1 : Instancier le générateur PDF417

La première étape consiste à créer un `BarcodeGenerator` pour la symbologie PDF417 et à fournir le texte que vous souhaitez encoder.

```csharp
using Aspose.BarCode.Generation;

// Step 1: Create a PDF417 barcode generator with the desired text
var generator = new BarcodeGenerator(EncodeTypes.Pdf417, "Åspóse.Barcóde©");
```

**Pourquoi c'est important :** `EncodeTypes.Pdf417` indique à la bibliothèque quelle symbologie utiliser. La chaîne peut contenir n'importe quels caractères Unicode ; ici nous démontrons la prise en charge des caractères accentués pour prouver que le générateur supporte le UTF‑8 complet.

## Étape 2 : Définir la taille du module (dimension X)

`XDimension` définit la largeur d'un seul module du code-barres en millimètres. Le modifier change la taille globale de l'image sans affecter la densité des données.

```csharp
// Step 2: Define the width of each module (0.5 mm is a common choice)
generator.Parameters.Barcode.XDimension = 0.5f;
```

**Pourquoi définir la dimension X :** Une valeur plus petite produit une image à plus haute résolution, ce qui est utile pour l'impression à haute densité. Une valeur plus grande réduit la taille du fichier et accélère le rendu.

## Étape 3 : Configurer les colonnes et lignes personnalisées

PDF417 vous permet de contrôler le nombre de colonnes et de lignes de données. Cela influence directement la forme et le ratio d'aspect du code-barres.

```csharp
// Step 3: Configure a custom layout – set the number of columns and rows
generator.Parameters.Barcode.Pdf417.Columns = 4; // four data columns
generator.Parameters.Barcode.Pdf417.Rows    = 9; // nine rows
```

**Pourquoi configurer les colonnes et les lignes :**  
- **Lisibilité :** Moins de colonnes produisent un code-barres plus haut, ce qui peut être plus facile pour certains lecteurs.  
- **Contraintes d'espace :** Plus de colonnes créent un code-barres plus large mais plus court, s'adaptant mieux aux étiquettes larges.

Vous pouvez expérimenter avec des valeurs de 1 à 30 colonnes et de 3 à 90 lignes. La bibliothèque valide la combinaison et lève une exception si la mise en page ne peut pas contenir les données.

## Étape 4 : (Facultatif) Ajuster le niveau de correction d'erreurs

PDF417 prend en charge les niveaux de correction d'erreurs de 0 à 8. Un niveau plus élevé augmente la robustesse au prix d'une taille de code-barres plus grande.

```csharp
// Optional: increase error‑correction level for noisy environments
generator.Parameters.Barcode.Pdf417.ErrorLevel = 2;
```

## Étape 5 : Exporter le code-barres en image PNG

Une fois la mise en page définie, générez le code-barres dans un fichier PNG. Le PNG conserve une qualité sans perte, ce qui le rend idéal pour un traitement ou une impression ultérieurs.

```csharp
// Step 5: Save the generated barcode as a PNG image
string outputPath = @"C:\Barcodes\CustomLayout.png";
generator.Save(outputPath, BarCodeImageFormat.Png);
Console.WriteLine($"PDF417 barcode saved successfully to {outputPath}");
```

**Pourquoi exporter en PNG :** Le PNG prend en charge la transparence et n'introduit pas d'artefacts de compression, garantissant que le code-barres reste net pour les scanners haute résolution.

### Résultat attendu

L'exécution du programme crée `CustomLayout.png` à l'emplacement spécifié. L'ouverture du fichier montre un code-barres PDF417 propre avec quatre colonnes et neuf lignes, prêt à être scanné.

![Exemple de création de code-barres PDF417](https://example.com/images/pdf417-sample.png "Exemple de création de code-barres PDF417")

*L'image ci‑dessus (texte alternatif : *Create PDF417 barcode example*) montre le rendu PNG final.*

## Fichier source complet

Ci‑dessous se trouve une application console complète et autonome que vous pouvez copier‑coller dans un nouveau projet. Elle inclut la gestion des erreurs et des commentaires expliquant chaque étape de configuration.

```csharp
using System;
using Aspose.BarCode.Generation;

namespace Pdf417Demo
{
    class Program
    {
        static void Main()
        {
            try
            {
                // 1️⃣ Initialize the generator with the PDF417 symbology
                var generator = new BarcodeGenerator(
                    EncodeTypes.Pdf417,
                    "Åspóse.Barcóde©"); // Unicode text works out‑of‑the‑box

                // 2️⃣ Set the module width (X‑dimension) in millimetres
                generator.Parameters.Barcode.XDimension = 0.5f;

                // 3️⃣ Configure layout – custom columns and rows
                generator.Parameters.Barcode.Pdf417.Columns = 4; // custom columns
                generator.Parameters.Barcode.Pdf417.Rows    = 9; // custom rows

                // 4️⃣ (Optional) Increase error‑correction level for noisy scans
                generator.Parameters.Barcode.Pdf417.ErrorLevel = 2;

                // 5️⃣ Export the barcode as a PNG file
                string outputFile = @"C:\Barcodes\CustomLayout.png";
                generator.Save(outputFile, BarCodeImageFormat.Png);

                Console.WriteLine($"PDF417 barcode saved successfully to {outputFile}");
            }
            catch (Exception ex)
            {
                Console.Error.WriteLine($"Error generating PDF417 barcode: {ex.Message}");
            }
        }
    }
}
```

**Points clés dans l'exemple complet**

- Le bloc `try/catch` signale les erreurs de configuration (par exemple, un nombre de colonnes invalide).  
- Les quatre mots‑clés principaux apparaissent naturellement : *create PDF417 barcode*, *custom columns*, *export PNG* et *C# barcode generation*.  
- Le code est prêt à être exécuté après l'ajout du package NuGet `Aspose.BarCode` (`dotnet add package Aspose.BarCode`).

## Variantes courantes et cas limites

| Situation                              | Ajustement recommandé |
|----------------------------------------|-----------------------|
| **Large data payload** ( > 1 KB )      | Omettre les `Columns`/`Rows` explicites et laisser Aspose calculer automatiquement la mise en page optimale. |
| **Transparent background needed**      | `generator.Parameters.Barcode.BackgroundColor = System.Drawing.Color.Transparent;` |

## Que devriez‑vous apprendre ensuite ?

Les tutoriels suivants couvrent des sujets étroitement liés qui s'appuient sur les techniques démontrées dans ce guide. Chaque ressource comprend des exemples de code complets et fonctionnels avec des explications étape par étape pour vous aider à maîtriser des fonctionnalités supplémentaires de l'API et à explorer des approches d'implémentation alternatives dans vos propres projets.

- [Créer un code-barres PDF417 avec mise en page personnalisée en C# en utilisant Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-with-custom-layout-in-c/)
- [Comment créer un code-barres PDF417 et l'exporter en PNG en C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-and-export-png-in-c/)
- [Créer un code-barres PDF417 en C# avec Aspose.BarCode – guide étape par étape](/barcode/english/net/compact-pdf417-encoding/create-pdf417-barcode-in-c-using-aspose-barcode-step-by-step/)