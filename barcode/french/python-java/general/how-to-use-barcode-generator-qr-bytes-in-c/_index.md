---
category: general
date: 2026-11-30
description: Le tutoriel du générateur de code‑barres QR Bytes montre comment encoder
  des données brutes en octets et personnaliser la taille du code QR à l’aide d’Aspose.BarCode
  en C#. Apprenez pas à pas.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- barcode generator qr bytes
- customize qr code size
language: fr
lastmod: 2026-11-30
og_description: Le tutoriel « barcode generator qr bytes » explique l’encodage des
  octets bruts et la personnalisation de la taille du code QR avec Aspose.BarCode.
  Suivez l’exemple complet en C#.
og_image_alt: barcode generator QR bytes example showing a generated QR code in C#
og_title: Générateur de code-barres QR en octets en C# – guide complet
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: barcode generator qr bytes tutorial shows how to encode raw byte data
    and customize QR code size using Aspose.BarCode in C#. Learn step‑by‑step.
  headline: How to use barcode generator QR bytes in C#
  type: TechArticle
- description: barcode generator qr bytes tutorial shows how to encode raw byte data
    and customize QR code size using Aspose.BarCode in C#. Learn step‑by‑step.
  name: How to use barcode generator QR bytes in C#
  steps:
  - name: '**Define raw bytes** – The `rawBytes` array contains the exact byte values
      you want the QR code to represent. Using the *bytes* mode ensures no character‑set
      conversion alters the data.'
    text: '**Define raw bytes** – The `rawBytes` array contains the exact byte values
      you want the QR code to represent. Using the *bytes* mode ensures no character‑set
      conversion alters the data.'
  - name: '**Convert to a string** – Aspose.BarCode expects a `string` input. The
      `StringBuilder` loop casts each byte to a `char` and builds the string without
      changing the underlying values.'
    text: '**Convert to a string** – Aspose.BarCode expects a `string` input. The
      `StringBuilder` loop casts each byte to a `char` and builds the string without
      changing the underlying values.'
  - name: '**Instantiate `BarcodeGenerator`** – The constructor receives `EncodeTypes.QR`
      to indicate a QR barcode and the `dataToEncode` string.'
    text: '**Instantiate `BarcodeGenerator`** – The constructor receives `EncodeTypes.QR`
      to indicate a QR barcode and the `dataToEncode` string.'
  - name: '**Customize QR code size** – `XDimension.Pixels` controls how many pixels
      each QR module occupies. Increasing this value makes the QR code larger and
      easier to scan on low‑resolution displays. The default is 2 pixels; setting
      it to 4 pixels doubles the overall size.'
    text: '**Customize QR code size** – `XDimension.Pixels` controls how many pixels
      each QR module occupies. Increasing this value makes the QR code larger and
      easier to scan on low‑resolution displays. The default is 2 pixels; setting
      it to 4 pixels doubles the overall size.'
  - name: '**Set encode mode to Bytes** – `QrEncodeMode.Bytes` tells the generator
      to treat the input as raw bytes rather than trying to interpret it as text or
      numeric data.'
    text: '**Set encode mode to Bytes** – `QrEncodeMode.Bytes` tells the generator
      to treat the input as raw bytes rather than trying to interpret it as text or
      numeric data.'
  - name: '**Add a label** – `TwoDDisplayText` places a human‑readable caption underneath
      the QR symbol, which can be useful for debugging or user interfaces.'
    text: '**Add a label** – `TwoDDisplayText` places a human‑readable caption underneath
      the QR symbol, which can be useful for debugging or user interfaces.'
  - name: '**Save as PNG** – The `Save` method writes the QR code to a file. You can
      change the format to `Jpeg`, `Bmp`, or `Svg` by using a different `BarCodeImageFormat`
      value.'
    text: '**Save as PNG** – The `Save` method writes the QR code to a file. You can
      change the format to `Jpeg`, `Bmp`, or `Svg` by using a different `BarCodeImageFormat`
      value.'
  type: HowTo
- questions:
  - answer: The generator will produce a QR code that encodes an empty string. Scanners
      return no data, which is a valid outcome. You may want to validate the input
      before creating the barcode.
    question: What if the byte array is empty?
  - answer: QR codes support mixed modes, but when you set `QrEncodeMode.Bytes`, the
      library treats the entire payload as raw bytes. To mix, keep the mode at `Auto`
      and let the library decide.
    question: Can I combine bytes with text?
  - answer: Use `qrGenerator.Parameters.Barcode.QR.ErrorLevel = QRCorrectionLevel.High;`
      (or `Medium`, `Quartile`, `Low`). Higher correction levels increase resilience
      to damage but reduce data capacity.
    question: How do I change the error‑correction level?
  - answer: No. Replace `BarCodeImageFormat.Png` with `Jpeg`, `Bmp`, or `Svg` depending
      on your downstream requirements.
    question: Is the PNG format mandatory?
  type: FAQPage
tags:
- QR code
- barcode
- C#
title: Comment utiliser les octets QR du générateur de codes-barres en C#
url: /fr/python-java/general/how-to-use-barcode-generator-qr-bytes-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Comment utiliser le générateur de code-barres QR bytes en C#

Si vous devez travailler avec des données brutes sous forme d’octets dans un code‑QR, l’approche **barcode generator QR bytes** vous permet d’encoder exactement ce que vous fournissez. Ce tutoriel vous guide pas à pas pour créer un code QR à partir d’un tableau d’octets et **personnaliser la taille du code QR** en C#.

Vous apprendrez à préparer la charge d’octets, configurer le générateur, ajuster les dimensions des modules et enregistrer le résultat sous forme d’image. Le guide suppose que vous avez installé la bibliothèque Aspose.BarCode pour .NET et que vous avez une compréhension de base de la syntaxe C#.

## Ce dont vous aurez besoin

- .NET 6.0 ou supérieur (le code fonctionne également avec .NET Framework 4.6+)
- Aspose.BarCode pour .NET (package NuGet `Aspose.BarCode`)
- Un IDE supportant le C# (Visual Studio, Rider, VS Code, etc.)

Disposer de ces prérequis garantit que l’exemple se compile sans configuration supplémentaire.

## Comment utiliser le générateur de code‑barres QR bytes en C#

Voici un programme complet et exécutable qui illustre le flux de travail **barcode generator QR bytes** et montre comment **personnaliser la taille du code QR**.

```csharp
using System;
using System.Text;
using Aspose.BarCode.Generation;

namespace QrBytesExample
{
    class Program
    {
        static void Main()
        {
            // Step 1: Define the raw data to encode (bytes mode)
            byte[] rawBytes = { 0xFF, 0xFE, 0xFD, 0xFC, 0xFB, 0xFA, 0xF9 };

            // Step 2: Convert the byte array to a string that the generator can consume
            StringBuilder sb = new StringBuilder();
            foreach (byte b in rawBytes)
                sb.Append((char)b);
            string dataToEncode = sb.ToString();

            // Step 3: Create a QR barcode generator with the prepared data
            BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, dataToEncode);

            // Step 4: Adjust the size of the QR modules (pixels per module)
            // This is where we **customize QR code size**.
            qrGenerator.Parameters.Barcode.XDimension.Pixels = 4; // 4 pixels per module

            // Step 5: Set the encoding mode to Bytes so the raw byte values are used directly
            qrGenerator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.Bytes;

            // Step 6: Provide a human‑readable label that will appear below the QR code
            qrGenerator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "Bytes mode";

            // Step 7: Save the generated QR code as a PNG image
            qrGenerator.Save("QrEncodeModeBytes.png", BarCodeImageFormat.Png);

            Console.WriteLine("QR code generated successfully: QrEncodeModeBytes.png");
        }
    }
}
```

### Explication de chaque étape

1. **Définir les octets bruts** – Le tableau `rawBytes` contient les valeurs d’octet exactes que vous voulez que le code QR représente. Utiliser le mode *bytes* garantit qu’aucune conversion de jeu de caractères ne modifie les données.

2. **Convertir en chaîne** – Aspose.BarCode attend une entrée de type `string`. La boucle `StringBuilder` cast chaque octet en `char` et construit la chaîne sans changer les valeurs sous‑jacentes.

3. **Instancier `BarcodeGenerator`** – Le constructeur reçoit `EncodeTypes.QR` pour indiquer un code‑QR et la chaîne `dataToEncode`.

4. **Personnaliser la taille du code QR** – `XDimension.Pixels` contrôle le nombre de pixels occupés par chaque module QR. Augmenter cette valeur rend le code QR plus grand et plus facile à scanner sur des écrans basse résolution. La valeur par défaut est de 2 pixels ; la définir à 4 pixels double la taille globale.

5. **Définir le mode d’encodage sur Bytes** – `QrEncodeMode.Bytes` indique au générateur de traiter l’entrée comme des octets bruts plutôt que d’essayer de l’interpréter comme du texte ou des données numériques.

6. **Ajouter une étiquette** – `TwoDDisplayText` place une légende lisible par l’homme sous le symbole QR, ce qui peut être utile pour le débogage ou les interfaces utilisateur.

7. **Enregistrer en PNG** – La méthode `Save` écrit le code QR dans un fichier. Vous pouvez changer le format en `Jpeg`, `Bmp` ou `Svg` en utilisant une autre valeur de `BarCodeImageFormat`.

#### Résultat attendu

L’exécution du programme crée un fichier nommé **QrEncodeModeBytes.png** dans le répertoire de sortie du projet. L’image contient un code QR qui, lorsqu’il est scanné, restitue la séquence d’octets d’origine. La légende « Bytes mode » apparaît sous le symbole.

![barcode generator QR bytes example](images/qr-example.png){: .align-center alt="exemple de barcode generator QR bytes"}

## Personnaliser la taille du code QR avec XDimension

La taille d’un code QR est déterminée par deux facteurs :

| Facteur                         | Comment ajuster                                 |
|--------------------------------|-------------------------------------------------|
| **Taille du pixel du module**  | `qrGenerator.Parameters.Barcode.XDimension.Pixels = <int>` |
| **Dimensions globales de l’image** | Utilisez `qrGenerator.Save(..., BarCodeImageFormat.Png, new Size(width, height))` (optionnel) |

Augmenter `Pixels` de la valeur par défaut **2** à **4** (comme montré dans l’exemple) double la largeur et la hauteur de la matrice QR. Si vous avez besoin d’un code QR qui s’ajuste à une zone d’impression spécifique, expérimentez avec des valeurs entre **2** et **10**. Des valeurs plus élevées améliorent la lisibilité sur les écrans mais augmentent la taille du fichier.

**Astuce :** Lorsque vous prévoyez d’intégrer le code QR dans un PDF ou de l’imprimer sur une étiquette, définissez `Pixels` à une valeur correspondant au DPI cible. Pour une impression à 300 DPI, une taille de pixel de **6** ou **8** donne généralement des résultats nets.

## Gérer les cas limites et les questions fréquentes

- **Et si le tableau d’octets est vide ?**  
  Le générateur produira un code QR qui encode une chaîne vide. Les scanners ne renvoient aucune donnée, ce qui est un résultat valide. Vous pouvez valider l’entrée avant de créer le code‑barres.

- **Puis‑je combiner des octets avec du texte ?**  
  Les codes QR supportent les modes mixtes, mais lorsque vous définissez `QrEncodeMode.Bytes`, la bibliothèque traite l’ensemble du payload comme des octets bruts. Pour mélanger, laissez le mode sur `Auto` et laissez la bibliothèque décider.

- **Comment changer le niveau de correction d’erreur ?**  
  Utilisez `qrGenerator.Parameters.Barcode.QR.ErrorLevel = QRCorrectionLevel.High;` (ou `Medium`, `Quartile`, `Low`). Des niveaux de correction plus élevés augmentent la résilience aux dommages mais réduisent la capacité de données.

- **Le format PNG est‑il obligatoire ?**  
  Non. Remplacez `BarCodeImageFormat.Png` par `Jpeg`, `Bmp` ou `Svg` selon vos besoins en aval.

## Listing complet du code source

Pour plus de commodité, voici le programme entier en un seul bloc. Copiez‑le dans un nouveau projet console, ajoutez le package NuGet Aspose.BarCode, puis exécutez.

```csharp
using System;
using System.Text;
using Aspose.BarCode.Generation;

namespace QrBytesExample
{
    class Program
    {
        static void Main()
        {
            byte[] rawBytes = { 0xFF, 0xFE, 0xFD, 0xFC, 0xFB, 0xFA, 0xF9 };
            StringBuilder sb = new StringBuilder();
            foreach (byte b in rawBytes)
                sb.Append((char)b);
            string dataToEncode = sb.ToString();

            BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, dataToEncode);
            qrGenerator.Parameters.Barcode.XDimension.Pixels = 4;
            qrGenerator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.Bytes;
            qrGenerator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "Bytes mode";
            qrGenerator.Save("QrEncodeModeBytes.png", BarCodeImageFormat.Png);

            Console.WriteLine("QR code generated successfully: QrEncodeModeBytes.png");
        }
    }
}
```

## Conclusion

Vous disposez maintenant d’une solution complète **barcode generator QR bytes** qui encode des données d’octets brutes et vous permet de **personnaliser la taille du code QR** via la propriété `XDimension.Pixels`. En ajustant la taille des pixels et éventuellement le niveau de correction d’erreur, vous pouvez générer des codes QR qui répondent aux exigences visuelles et

## Que devez‑vous apprendre ensuite ?


Les tutoriels suivants couvrent des sujets étroitement liés qui s’appuient sur les techniques démontrées dans ce guide. Chaque ressource inclut des exemples de code complets avec des explications pas à pas pour vous aider à maîtriser d’autres fonctionnalités de l’API et explorer des approches d’implémentation alternatives dans vos propres projets.

- [How to Encode Aztec Bytes Using Barcode Generator .NET](/barcode/english/net/aztec-barcode-encoding/aztec-bytes-encoding/)
- [How to use Aspose barcode generation to customize barcode size in C#](/barcode/english/python-java/general/how-to-use-aspose-barcode-generation-to-customize-barcode-si/)
- [Barcode generator tutorial: create and customize barcodes](/barcode/english/python-java/general/barcode-generator-tutorial-create-and-customize-barcodes/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}