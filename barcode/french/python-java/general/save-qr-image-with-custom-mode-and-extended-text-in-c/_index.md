---
category: general
date: 2026-11-30
description: Enregistrer l'image QR en C# en définissant le mode QR, en personnalisant
  le code‑barres et en créant un QR code étendu avec du texte UTF‑8.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- save QR image
- how set QR mode
- how customize QR
- create extended QR code
- how to add UTF8
language: fr
lastmod: 2026-11-30
og_description: Enregistrez l'image QR en C# en définissant le mode QR, en personnalisant
  le code‑barres et en ajoutant du texte UTF‑8 pour créer un code QR étendu.
og_image_alt: Screenshot showing a saved QR image generated with custom mode and extended
  text
og_title: Enregistrer l'image QR avec un mode personnalisé en C#
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Save QR image in C# by setting QR mode, customizing the barcode, and
    creating an extended QR code with UTF‑8 text.
  headline: Save QR image with custom mode and extended text in C#
  type: TechArticle
- description: Save QR image in C# by setting QR mode, customizing the barcode, and
    creating an extended QR code with UTF‑8 text.
  name: Save QR image with custom mode and extended text in C#
  steps:
  - name: Prerequisites
    text: '- .NET 6.0 or later (the sample targets .NET 6) - Aspose.BarCode for .NET
      NuGet package (`Install-Package Aspose.BarCode`) - An IDE or editor of your
      choice (Visual Studio, VS Code, Rider, etc.)'
  - name: Full source code
    text: '```csharp using System; using Aspose.BarCode.Generation; using Aspose.BarCode.Encoding;'
  - name: How to set QR mode for extended codetext
    text: 'The QR specification defines several encoding modes (Numeric, Alphanumeric,
      Byte, Kanji). When you need to mix character sets, you must enable the **ExtendedCodetext**
      mode:'
  - name: How to customize QR appearance
    text: 'Customizing a QR code is more than just changing its size. You can control:'
  - name: Create extended QR code with multiple encodings
    text: 'The `QrExtCodetextBuilder` abstracts the low‑level ECI syntax. Each call
      to `AddECICodetext` creates a segment:'
  - name: How to add UTF‑8 text to a QR code
    text: 'Adding UTF‑8 is a single line:'
  - name: Verify that the image was saved
    text: 'After running the program, you should see a file named `QrEncodeModeExtendedCodetext.png`
      in the execution directory. Opening the file reveals a QR symbol with three
      distinct text blocks encoded inside it. Scanning the code with a modern QR reader
      displays:'
  type: HowTo
tags:
- QR code
- C#
- Aspose.BarCode
- barcode generation
title: Enregistrer l'image QR avec un mode personnalisé et du texte étendu en C#
url: /fr/python-java/general/save-qr-image-with-custom-mode-and-extended-text-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Enregistrer une image QR avec mode personnalisé et texte étendu en C#

Si vous devez **enregistrer une image QR** tout en contrôlant le mode d’encodage, ce guide vous montre exactement comment procéder. Vous apprendrez à définir le mode QR, à personnaliser l’apparence du code‑barres et à créer un QR étendu qui mélange plusieurs jeux de caractères — y compris du texte UTF‑8.

Générer un code QR contenant différents encodages est utile lorsque vous souhaitez intégrer des données multilingues dans un seul symbole. L’exemple ci‑dessous utilise la bibliothèque Aspose.BarCode for .NET, mais les concepts s’appliquent à toute API de génération QR qui prend en charge le texte de code étendu.

## Enregistrer une image QR – guide étape par étape

Les sections suivantes vous guident à travers chaque action requise. Chaque extrait de code est complet et prêt à être exécuté.

### Prérequis

- .NET 6.0 ou ultérieur (l’exemple cible .NET 6)
- Package NuGet Aspose.BarCode for .NET (`Install-Package Aspose.BarCode`)
- Un IDE ou éditeur de votre choix (Visual Studio, VS Code, Rider, etc.)

### Code source complet

```csharp
using System;
using Aspose.BarCode.Generation;
using Aspose.BarCode.Encoding;

namespace QRCodeDemo
{
    class Program
    {
        static void Main()
        {
            // Step 1: Build an extended codetext that mixes several encodings
            QrExtCodetextBuilder qrBuilder = new QrExtCodetextBuilder();

            // Add an ECI segment for Windows‑1251 (Cyrillic) text
            qrBuilder.AddECICodetext(ECIEncodings.Win1251, "Aspose");

            // Add an ECI segment for UTF‑8 text – this answers the “how to add UTF8” question
            qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");

            // Add an ECI segment for UTF‑16BE text
            qrBuilder.AddECICodetext(ECIEncodings.UTF16BE, "を行く");

            // Append plain (non‑ECI) text at the end of the QR code
            qrBuilder.AddPlainCodetext("!!!");

            // Step 2: Create a QR barcode generator using the extended codetext
            BarcodeGenerator generator = new BarcodeGenerator(
                EncodeTypes.QR,
                qrBuilder.GetExtendedCodetext()
            );

            // Step 3: Configure the QR mode – this shows “how set QR mode”
            generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ExtendedCodetext;

            // Step 4: Customize visual appearance – this demonstrates “how customize QR”
            generator.Parameters.Barcode.XDimension.Pixels = 4; // size of a single module
            generator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "ExtendedCodetext mode";

            // Step 5: Save the generated QR code image – the core “save QR image” operation
            string outputPath = "QrEncodeModeExtendedCodetext.png";
            generator.Save(outputPath, BarCodeImageFormat.Png);

            Console.WriteLine($"QR code saved to {outputPath}");
        }
    }
}
```

**Ce que fait le programme**

1. **Créer un constructeur pour le texte de QR étendu** – le `QrExtCodetextBuilder` vous permet de concaténer plusieurs segments ECI (Extended Channel Interpretations).
2. **Ajouter des ECIs** pour Windows‑1251, UTF‑8 et UTF‑16BE, montrant exactement **comment ajouter du texte UTF8** à côté d’autres encodages.
3. **Ajouter du texte brut** (`"!!!"`) qui ne nécessite pas de marqueur ECI.
4. **Instancier `BarcodeGenerator`** avec `EncodeTypes.QR` et le texte de code combiné.
5. **Définir le mode d’encodage QR** sur `ExtendedCodetext`, répondant à **comment définir le mode QR**.
6. **Personnaliser le code‑barres** – la taille des pixels et le texte affiché illustrent **comment personnaliser le QR**.
7. **Enregistrer l’image QR** au format PNG, remplissant l’objectif principal de **save QR image**.

### Comment définir le mode QR pour un texte de code étendu

La spécification QR définit plusieurs modes d’encodage (Numérique, Alphanumérique, Octet, Kanji). Lorsque vous devez mélanger des jeux de caractères, vous devez activer le mode **ExtendedCodetext** :

```csharp
generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ExtendedCodetext;
```

Définir cette propriété indique au générateur de respecter les marqueurs ECI que vous avez ajoutés avec `QrExtCodetextBuilder`. Sans ce mode, la bibliothèque traiterait toute la chaîne comme une séquence d’octets unique, perdant ainsi la mise en page multilingue prévue.

### Comment personnaliser l’apparence du QR

Personnaliser un code QR, c’est plus que simplement changer sa taille. Vous pouvez contrôler :

| Property                              | Effect |
|---------------------------------------|--------|
| `XDimension.Pixels`                   | Largeur d’un module QR unique (pixel) |
| `CodeTextParameters.TwoDDisplayText` | Texte affiché sous le symbole QR |
| `BarCodeColor` (optional)            | Couleur du premier plan des barres |
| `BackgroundColor` (optional)         | Couleur de remplissage du fond |

Exemple tiré du code :

```csharp
generator.Parameters.Barcode.XDimension.Pixels = 4;
generator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "ExtendedCodetext mode";
```

Ces réglages vous donnent un QR qui reste lisible tout en étant esthétiquement cohérent avec votre interface utilisateur.

### Créer un QR étendu avec plusieurs encodages

Le `QrExtCodetextBuilder` abstrait la syntaxe ECI de bas niveau. Chaque appel à `AddECICodetext` crée un segment :

```csharp
qrBuilder.AddECICodetext(ECIEncodings.Win1251, "Aspose");
qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");
qrBuilder.AddECICodetext(ECIEncodings.UTF16BE, "を行く");
```

- **Win1251** – utile pour les scripts cyrilliques.
- **UTF‑8** – couvre la plupart des langues modernes, c’est pourquoi on vous demande souvent **how to add UTF8**.
- **UTF‑16BE** – requis pour certains caractères d’Asie de l’Est.

Lorsque `GetExtendedCodetext()` est appelé, le constructeur renvoie une chaîne unique contenant les marqueurs ECI appropriés. Le générateur QR intègre alors chaque segment exactement comme vous l’avez défini.

### Comment ajouter du texte UTF‑8 à un QR code

Ajouter du UTF‑8 se fait en une seule ligne :

```csharp
qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");
```

Comme le générateur QR est déjà en mode **ExtendedCodetext**, le segment UTF‑8 est encodé avec le bon identifiant ECI (26). Cela garantit que les lecteurs capables de gérer les ECIs décoderont correctement le texte.

### Vérifier que l’image a été enregistrée

Après l’exécution du programme, vous devez voir un fichier nommé `QrEncodeModeExtendedCodetext.png` dans le répertoire d’exécution. L’ouverture du fichier révèle un symbole QR contenant trois blocs de texte distincts encodés à l’intérieur. En scannant le code avec un lecteur QR moderne, vous obtenez :

```
Aspose
常に先
を行く!!!
```

Si le fichier est absent, vérifiez que l’application possède les droits d’écriture sur le dossier cible.

## Pièges courants et astuces professionnelles

- **N’oubliez pas de définir `QrEncodeMode`** – sans cela, les marqueurs ECI sont ignorés et le QR devient un simple flux d’octets.
- **La taille des pixels compte** – une valeur inférieure à 2 px peut rendre le symbole illisible sur des écrans à basse résolution.
- **UTF‑8 vs UTF‑16** – choisissez UTF‑8 sauf besoin spécifique de UTF‑16, car UTF‑8 produit un QR plus petit.
- **Tests** – testez toujours le QR généré avec au moins deux applications de lecture différentes (par ex., Android Camera, ZXing) pour confirmer que tous les segments ECI sont interprétés correctement.

## Conclusion

Vous savez maintenant comment **save QR image** tout en contrôlant le mode QR, en personnalisant les propriétés visuelles et en construisant un **extended QR code** qui mélange plusieurs encodages de caractères — y compris **how to add UTF8**. L’exemple complet montre chaque étape, de la construction du texte de code étendu à la persistance du fichier PNG final.

À partir d’ici, vous pouvez explorer :

- Ajout de niveaux de correction d’erreurs (`generator.Parameters.Barcode.QR.ErrorLevel`)
- Insertion de logos ou d’images à l’intérieur du symbole QR
- Génération d’autres codes 2‑D (DataMatrix, Aztec) avec des techniques de texte étendu similaires

N’hésitez pas à expérimenter avec différents ECIs, tailles de modules et couleurs pour correspondre à l’identité visuelle de votre application. Bon codage !

## Que devriez‑vous apprendre ensuite ?

Les tutoriels suivants couvrent des sujets étroitement liés qui s’appuient sur les techniques démontrées dans ce guide. Chaque ressource comprend des exemples de code complets avec des explications pas à pas pour vous aider à maîtriser d’autres fonctionnalités de l’API et explorer des approches d’implémentation alternatives dans vos projets.

- [Comment enregistrer un code‑barres en image – guide complet C#](/barcode/english/net/compact-pdf417-encoding/how-to-save-barcode-as-an-image-complete-c-guide/)
- [Créer une image de code‑barres et enregistrer au format PNG en C# avec Aspose.BarCode](/barcode/english/net/one-dimensional-barcode-types/create-barcode-image-and-save-png-format-in-c/)
- [Comment générer une image de code QR en Python avec Aspose.Barcode – Guide complet](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}