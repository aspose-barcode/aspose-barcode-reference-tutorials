---
category: general
date: 2026-12-30
description: Décodez le code‑barres macro PDF417 à l’aide d’un exemple de lecteur
  de code‑barres C# qui montre comment extraire tous les champs Macro PDF417 d’une
  image.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- decode macro PDF417 barcode
- c# barcode reader example
- macro pdf417 extended properties
- read barcode in C#
- barcode decoding tutorial
language: fr
lastmod: 2026-12-30
og_description: Décodez le code‑barres macro PDF417 avec un exemple de lecteur de
  code‑barres C#. Suivez le guide étape par étape pour lire toutes les métadonnées
  Macro PDF417 d’une image.
og_image_alt: Diagram showing decode macro PDF417 barcode process in C#
og_title: Décoder le code-barres macro PDF417 avec C# – exemple complet de lecteur
schemas:
- author: GroupDocs
  dateModified: '2026-12-30'
  description: Decode macro PDF417 barcode using a C# barcode reader example that
    shows how to extract all Macro PDF417 fields from an image.
  headline: Decode macro PDF417 barcode with C# barcode reader example
  type: TechArticle
tags:
- barcode
- C#
- PDF417
title: Décoder le code‑barres macro PDF417 avec un exemple de lecteur de code‑barres
  C#
url: /fr/net/compact-pdf417-encoding/decode-macro-pdf417-barcode-with-c-barcode-reader-example/
---

# Décoder le code‑barres macro PDF417 avec un exemple de lecteur de code‑barres C#

Si vous devez **décodeur un code‑barres macro PDF417** dans une application .NET, ce tutoriel vous montre un exemple complet et prêt à l’emploi en C#. Vous verrez comment configurer le lecteur, parcourir les symboles détectés et extraire chaque propriété étendue du Macro PDF417 telle que l’ID du fichier, l’ID du segment, la somme de contrôle et l’horodatage.

La lecture de données macro‑PDF417 est courante lors du scan d’étiquettes d’expédition, de cartes d’embarquement ou de tout document qui répartit une grande charge utile sur plusieurs symboles. Ce guide couvre l’ensemble du flux de travail afin que vous puissiez intégrer la solution dans un système de point de vente, une application mobile de numérisation ou un processeur batch en back‑office.

![Décoder le processus du code‑barres macro PDF417 en C#](placeholder.png "Décoder le processus du code‑barres macro PDF417 en C#")

## Prérequis

Avant de commencer, assurez‑vous d’avoir :

* .NET 6.0 SDK ou version ultérieure (le code fonctionne également avec .NET Framework 4.7+)
* Un IDE C# (Visual Studio, Rider ou VS Code avec l’extension C#)
* Le package NuGet **GroupDocs.Barcode**, qui fournit `BarCodeReader`, `DecodeType` et le groupe de propriétés `Extended.Pdf417`
* Un fichier image contenant un code‑barres Macro PDF417 (l’exemple utilise `ExtPDF417Meta.png`)

> **Astuce :** Si vous n’avez pas d’image d’exemple, générez‑en une avec un générateur gratuit en ligne de Macro PDF417 et enregistrez‑la au format PNG.

## Étape 1 : Installer la bibliothèque de code‑barres

Ouvrez un terminal dans le dossier du projet et exécutez :

```bash
dotnet add package GroupDocs.Barcode
```

Le package ajoute la classe `BarCodeReader`, l’énumération `DecodeType` et l’objet `BarCodeResult` qui expose les champs macro `Extended.Pdf417`.

## Étape 2 : Créer un nouveau projet console

```bash
dotnet new console -n MacroPdf417Demo
cd MacroPdf417Demo
```

Cela crée un fichier `Program.cs` où vous placerez le code de démonstration.

## Étape 3 : Ajouter le chemin de l’image et initialiser le lecteur

```csharp
using System;
using GroupDocs.Barcode;
using GroupDocs.Barcode.Enums;

class Program
{
    static void Main()
    {
        // Define the path to the image that contains a Macro PDF417 barcode
        string imagePath = "YOUR_DIRECTORY/ExtPDF417Meta.png";

        // Create a BarCodeReader for the image, specifying the MacroPdf417 decode type
        using (BarCodeReader reader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
        {
            // Iterate through all detected barcodes in the image
            foreach (BarCodeResult result in reader.ReadBarCodes())
            {
                // Basic barcode information
                Console.WriteLine($"Code type: {result.CodeTypeName}");
                Console.WriteLine($"Code text: {result.CodeText}");

                // Macro PDF417 specific extended properties
                Console.WriteLine($"Macro file ID: {result.Extended.Pdf417.MacroPdf417FileId}");
                Console.WriteLine($"Macro segment ID: {result.Extended.Pdf417.MacroPdf417SegmentId}");
                Console.WriteLine($"Macro segments count: {result.Extended.Pdf417.MacroPdf417SegmentsCount}");
                Console.WriteLine($"Macro file name: {result.Extended.Pdf417.MacroPdf417FileName}");
                Console.WriteLine($"Macro checksum: {result.Extended.Pdf417.MacroPdf417Checksum}");
                Console.WriteLine($"Macro file size: {result.Extended.Pdf417.MacroPdf417FileSize}");
                Console.WriteLine($"Macro timestamp: {result.Extended.Pdf417.MacroPdf417TimeStamp}");
                Console.WriteLine($"Macro addressee: {result.Extended.Pdf417.MacroPdf417Addressee}");
                Console.WriteLine($"Macro sender: {result.Extended.Pdf417.MacroPdf417Sender}");
                Console.WriteLine($"Macro terminator: {result.Extended.Pdf417.MacroPdf417Terminator}");
            }
        }
    }
}
```

### Pourquoi cela fonctionne

* **`DecodeType.MacroPdf417`** indique à la bibliothèque de rechercher la variante macro, qui contient des métadonnées supplémentaires au‑delà de la charge utile PDF417 standard.  
* **`result.Extended.Pdf417`** expose les champs additionnels définis par la norme ISO/IEC 15438 pour les symboles macro. Les accéder directement élimine le besoin d’un parsing manuel.

## Étape 4 : Compiler et exécuter l’exemple

```bash
dotnet run
```

Vous devriez voir une sortie similaire à la suivante (les valeurs dépendent de l’image source) :

```
Code type: MacroPdf417
Code text: https://example.com/track?id=12345
Macro file ID: 42
Macro segment ID: 1
Macro segments count: 3
Macro file name: shipment_data.pdf
Macro checksum: 0x1A2B
Macro file size: 204800
Macro timestamp: 2023-04-12T08:45:00Z
Macro addressee: Warehouse A
Macro sender: Logistics Co.
Macro terminator: True
```

La console affiche à la fois la charge utile lisible (`CodeText`) et chaque **propriété étendue du Macro PDF417**. Vous pouvez maintenant stocker ces valeurs dans une base de données, valider la somme de contrôle ou reconstituer les fichiers fragmentés.

## Exemple de lecteur de code‑barres C# : gestion de plusieurs symboles

Dans des scénarios réels, une même image peut contenir plusieurs symboles Macro PDF417 (par exemple, un document multipage). La boucle `foreach` traite déjà chaque symbole, mais vous pourriez vouloir les regrouper par `MacroPdf417FileId` afin de reconstruire les données originales.

```csharp
using System.Collections.Generic;
using System.Linq;

// Assume the reader has already been created as shown above
var segments = new SortedDictionary<int, BarCodeResult>();

foreach (BarCodeResult result in reader.ReadBarCodes())
{
    int fileId = result.Extended.Pdf417.MacroPdf417FileId;
    int segmentId = result.Extended.Pdf417.MacroPdf417SegmentId;
    // Store the result by its segment order
    segments[segmentId] = result;
}

// Reassemble the payload in correct order
string fullPayload = string.Concat(
    segments.OrderBy(kvp => kvp.Key)
            .Select(kvp => kvp.Value.CodeText));

Console.WriteLine($"Reassembled payload: {fullPayload}");
```

**Explication**

* Le dictionnaire utilise l’ID du segment comme clé, garantissant le bon ordre.  
* `OrderBy` assure que les segments sont concaténés dans la séquence définie par la spécification du code‑barres.  
* Ce modèle est la façon recommandée de reconstituer un message volumineux découpé en plusieurs symboles Macro PDF417.

## Problèmes courants et comment les éviter

| Problème | Pourquoi cela se produit | Solution |
|----------|--------------------------|----------|
| **Aucun résultat retourné** | L’image est trop floue ou le `DecodeType` est réglé sur `Pdf417` au lieu de `MacroPdf417`. | Assurez‑vous d’utiliser `DecodeType.MacroPdf417` et fournissez une image haute résolution (≥300 dpi). |
| **Les propriétés étendues sont nulles** | La version de la bibliothèque précède les extensions spécifiques aux macros. | Mettez à jour vers la dernière version du package GroupDocs.Barcode. |
| **Ordre des segments incorrect** | Vous vous fiez à l’ordre de `ReadBarCodes()` plutôt qu’à l’ID du segment. | Utilisez l’ID du segment (`MacroPdf417SegmentId`) pour trier, comme montré ci‑dessus. |
| **Mauvaise somme de contrôle** | Code‑barres corrompu ou niveau de correction d’erreur inadapté. | Validez `MacroPdf417Checksum` par rapport à une somme calculée ; en cas d’échec, demandez une nouvelle numérisation. |

## Extension de l’exemple

Vous pouvez combiner le lecteur macro avec d’autres types de décodage dans un appel unique :

```csharp
using (BarCodeReader reader = new BarCodeReader(
    imagePath,
    DecodeType.MacroPdf417 | DecodeType.QR | DecodeType.Code128))
{
    // The same loop now returns QR codes, Code128, and Macro PDF417 symbols.
}
```

C’est pratique lorsqu’une étiquette mélange un QR code pour un accès URL rapide et un bloc Macro PDF417 pour des données volumineuses. Cela montre également comment **lire un code‑barres en C#** à travers plusieurs symbologies sans créer de lecteurs séparés.

## Conclusion
## Que devez‑vous apprendre ensuite ?

Les tutoriels suivants abordent des sujets étroitement liés qui s’appuient sur les techniques présentées dans ce guide. Chaque ressource comprend des exemples de code complets avec des explications pas à pas pour vous aider à maîtriser d’autres fonctionnalités de l’API et explorer des approches d’implémentation alternatives dans vos propres projets.

- [c# barcode reader tutorial – read Macro PDF417 barcodes step by step using GroupDocs.Barcode](/barcode/english/net/compact-pdf417-encoding/c-barcode-reader-tutorial-read-macro-pdf417-barcodes-step-by/)
- [Generate barcode C# with Macro PDF417 – full example](/barcode/english/net/compact-pdf417-encoding/generate-barcode-c-with-macro-pdf417-full-example/)
- [How to read macro PDF417 barcode in C# with Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-read-macro-pdf417-barcode-in-c-with-aspose-barcode/)