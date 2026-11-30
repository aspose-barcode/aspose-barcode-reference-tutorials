---
category: general
date: 2026-11-30
description: Créer un code‑barres QR en C# et l’enregistrer au format PNG. Apprenez
  à générer un QR, à générer un micro QR et à créer une image QR avec Aspose.BarCode.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create QR barcode
- how to generate QR
- generate micro QR
- create QR image
language: fr
lastmod: 2026-11-30
og_description: Créer un code‑QR en C# et l’enregistrer au format PNG. Suivez ce guide
  étape par étape pour apprendre à générer un QR, générer un micro‑QR et créer une
  image QR.
og_image_alt: Screenshot of a generated QR barcode saved as a PNG file
og_title: Comment créer un code QR et l’exporter en image PNG
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Create QR barcode in C# and save it as a PNG image. Learn how to generate
    QR, generate micro QR, and create QR image with Aspose.BarCode.
  headline: How to create QR barcode and export it as a PNG image
  type: TechArticle
- description: Create QR barcode in C# and save it as a PNG image. Learn how to generate
    QR, generate micro QR, and create QR image with Aspose.BarCode.
  name: How to create QR barcode and export it as a PNG image
  steps:
  - name: '**Validate input length** before assigning it to the generator. If the
      string exceeds the capacity of the chosen version, the library throws an exception.'
    text: '**Validate input length** before assigning it to the generator. If the
      string exceeds the capacity of the chosen version, the library throws an exception.'
  - name: '**Wrap the generation in a `try/catch` block** to surface meaningful errors
      (e.g., out‑of‑memory, invalid path).'
    text: '**Wrap the generation in a `try/catch` block** to surface meaningful errors
      (e.g., out‑of‑memory, invalid path).'
  - name: '**Cache the generator** if you need to produce many QR codes with the same
      settings; only the payload string needs to change.'
    text: '**Cache the generator** if you need to produce many QR codes with the same
      settings; only the payload string needs to change.'
  - name: '**Dispose of the generator** when done (it implements `IDisposable`) to
      free native resources:'
    text: '**Dispose of the generator** when done (it implements `IDisposable`) to
      free native resources:'
  type: HowTo
tags:
- QR code
- C#
- Aspose.BarCode
- barcode generation
title: Comment créer un code QR et l’exporter en image PNG
url: /fr/python-java/general/how-to-create-qr-barcode-and-export-it-as-a-png-image/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Comment créer un code-barres QR et l'exporter en image PNG

Si vous devez **créer un code-barres QR** dans une application .NET, ce guide vous montre exactement **comment générer des QR** codes, configurer une version **Micro QR**, et **créer des images QR** qui peuvent être utilisées dans des rapports, des applications mobiles ou du matériel imprimé. La solution fonctionne avec la dernière version d'Aspose.BarCode pour .NET (v23.9) et ne nécessite que quelques lignes de code C#.

Vous terminerez ce tutoriel avec un fichier PNG prêt à l'emploi contenant un Micro QR (M4) encodant le texte « ASPOSE ». La même approche fonctionne pour n'importe quelle chaîne, n'importe quelle version QR et tout format d'image pris en charge.

## Prérequis

| Exigence | Raison |
|----------|--------|
| .NET 6.0 SDK ou version ultérieure | Fournit le runtime pour les projets C#. |
| Visual Studio 2022 (ou tout IDE supportant .NET) | Facilite la création de projets et le débogage. |
| Aspose.BarCode for .NET package NuGet | Fournit la classe `BarcodeGenerator` utilisée dans l'exemple. |
| Permission d'écriture sur le dossier cible | Nécessaire pour que `qrGenerator.Save(...)` réussisse. |

Vous pouvez ajouter le package NuGet avec la commande CLI suivante :

```bash
dotnet add package Aspose.BarCode
```

> **Conseil pro :** Si vous travaillez dans un pipeline CI/CD, épinglez la version du package pour éviter des changements incompatibles inattendus.

## Étape 1 : Initialiser le générateur de code-barres QR

La première ligne crée une instance de `BarcodeGenerator` qui sait qu'elle doit produire un code QR (`EncodeTypes.QR`) et que la charge utile encodée est la chaîne « ASPOSE ».

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

// Step 1 – create the QR barcode generator with the desired text
BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, "ASPOSE");
```

**Pourquoi c'est important :**  
`EncodeTypes.QR` indique à la bibliothèque d'utiliser la symbologie QR. Si vous omettez cet argument, le générateur reviendra à la valeur par défaut (Code128), et l'image résultante ne serait pas lisible comme un code QR.

## Étape 2 : Définir la taille du module (dimension en pixels)

Un code QR est composé de modules carrés. La propriété `XDimension` contrôle le nombre de pixels occupés par chaque module. La définir à `4` donne un module de 4 × 4 pixels, ce qui équilibre la lisibilité à l'écran et la taille du fichier.

```csharp
// Step 2 – adjust the size of each QR module (pixel dimension)
qrGenerator.Parameters.Barcode.XDimension.Pixels = 4;
```

**Pourquoi c'est important :**  
Si la taille du module est trop petite (par ex., 1 pixel), le code peut devenir illisible sur des écrans à basse résolution. À l'inverse, un module très grand (par ex., 10 pixels) augmente la taille de l'image sans apporter d'avantage pratique.

## Étape 3 : Choisir la version Micro QR dont vous avez besoin

Les codes Micro QR existent en quatre versions (M1‑M4). La version M4 peut stocker jusqu'à 35 caractères numériques ou 21 caractères alphanumériques, ce qui la rend idéale pour de courts identifiants. La ligne suivante force le générateur à utiliser la **version Micro QR M4**.

```csharp
// Step 3 – select the specific Micro QR version (M4) to control data capacity
qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.VersionM4;
```

**Pourquoi c'est important :**  
Sans définir explicitement la version, la bibliothèque choisit la plus petite version qui convient aux données. Pour des mises en page déterministes—surtout lorsque vous avez besoin d'un nombre de modules connu pour l'alignement avec d'autres graphiques—spécifier `VersionM4` garantit les mêmes dimensions à chaque fois.

## Étape 4 : Enregistrer le code-barres en image PNG

L'étape finale écrit le code QR généré sur le disque. Le PNG est sans perte, ce qui préserve les bords nets nécessaires à une lecture fiable.

```csharp
// Step 4 – save the generated QR code as a PNG image
qrGenerator.Save("YOUR_DIRECTORY/QRVersionM4.png", BarCodeImageFormat.Png);
```

> **Important :** Remplacez `YOUR_DIRECTORY` par un chemin absolu ou relatif qui existe sur la machine exécutant le code. La méthode `Save` lèvera une `DirectoryNotFoundException` si le dossier n'existe pas.

### Résultat attendu

Après l'exécution du programme, vous trouverez un fichier nommé **QRVersionM4.png** dans le dossier cible. L'ouvrir avec n'importe quel visualiseur d'images montre un Micro QR (M4) propre encodant le mot « ASPOSE ». Scanner l'image avec un lecteur QR de smartphone renvoie le même texte.

![Code QR généré par Aspose.BarCode affichant le texte « ASPOSE ». L'image est enregistrée au format PNG.](/images/qr-version-m4.png){: .center width="250"}

*Texte alternatif de l'image (pour le SEO & l'accessibilité) :* **Code-barres QR généré avec Aspose.BarCode montrant comment créer un code-barres QR et l'enregistrer en image PNG**.

## Exemple complet, exécutable

Voici une application console autonome qui regroupe les quatre étapes. Copiez le code dans un nouveau fichier `Program.cs`, restaurez les packages NuGet, puis exécutez-le.

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

namespace QrBarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // 1️⃣ Create the QR barcode generator with the desired text
            BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, "ASPOSE");

            // 2️⃣ Adjust the size of each QR module (pixel dimension)
            qrGenerator.Parameters.Barcode.XDimension.Pixels = 4;

            // 3️⃣ Select the specific Micro QR version (M4) to control data capacity
            qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.VersionM4;

            // 4️⃣ Save the generated QR code as a PNG image
            string outputPath = "QRVersionM4.png";
            qrGenerator.Save(outputPath, BarCodeImageFormat.Png);

            Console.WriteLine($"QR barcode saved to {outputPath}");
        }
    }
}
```

**Explication de l'exemple complet**

* Les instructions `using` importent l'espace de noms Aspose.BarCode.
* Toute la configuration est effectuée via la propriété `Parameters`, qui regroupe les paramètres spécifiques aux codes-barres.
* La méthode `Save` reçoit deux arguments : le nom du fichier (avec le chemin) et le format d'image souhaité (`BarCodeImageFormat.Png`).

L'exécution du programme affiche :

```
QR barcode saved to QRVersionM4.png
```

et crée le fichier image dans le même dossier que l'exécutable.

## Gestion des variations courantes

| Situation | Ce qu'il faut changer | Raison |
|-----------|-----------------------|--------|
| **Charge utile différente** | Remplacez `"ASPOSE"` par n'importe quelle chaîne UTF‑8 (par ex., `"https://example.com"`). | Les codes QR peuvent encoder des URL, des informations de contact ou tout texte court. |
| **Version QR plus grande** | Définissez `qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.Version7;` (ou toute version non‑Micro). | Nécessaire lorsque les données dépassent la capacité du Micro QR. |
| **Résolution plus élevée** | Augmentez `XDimension.Pixels` à `6` ou `8`. | Utile pour l'impression sur de grandes surfaces où chaque module doit être clairement visible. |
| **Format d'image différent** | Utilisez `BarCodeImageFormat.Jpeg` ou `BarCodeImageFormat.Bmp`. | JPEG réduit la taille du fichier pour le web, BMP peut être requis par des systèmes hérités. |
| **Fond transparent** | Définissez `qrGenerator.Parameters.Barcode.BackgroundColor = Color.Transparent;`. | Permet de placer le code QR sur des éléments UI colorés sans boîte blanche. |

### Considérations de cas limites

* **Permissions du répertoire :** Si l'application s'exécute sous un compte de service restreint, assurez‑vous que le dossier cible accorde les droits d'écriture.
* **Caractères Unicode :** Aspose.BarCode prend en charge UTF‑8, mais certains lecteurs plus anciens peuvent ne pas gérer certains scripts. Testez avec le matériel de lecture prévu.
* **Sélection automatique de la version :** Lorsque vous omettez le paramètre `QrVersion`, la bibliothèque choisit la plus petite version adaptée. Cela est pratique pour des données dynamiques mais rend la taille finale de l'image imprévisible.

## Bonnes pratiques pour le code en production

1. **Valider la longueur de l'entrée** avant de l'assigner au générateur. Si la chaîne dépasse la capacité de la version choisie, la bibliothèque lève une exception.
2. **Envelopper la génération dans un bloc `try/catch`** pour exposer des erreurs significatives (par ex., out‑of‑memory, chemin invalide).
3. **Mettre en cache le générateur** si vous devez produire de nombreux codes QR avec les mêmes paramètres ; seule la chaîne de charge utile doit changer.
4. **Libérer le générateur** une fois terminé (il implémente `IDisposable`) pour libérer les ressources natives :

   ```csharp
   using (BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, data))
   {
       // configuration and Save calls
   }
   ```

## Conclusion

Vous savez maintenant comment **créer un code-barres QR**, contrôler sa taille, sélectionner une version **Micro QR**, et **créer des images QR** en C#. En suivant les quatre étapes—initialisation, dimensionnement des modules, sélection de la version et enregistrement—vous pouvez intégrer des codes QR partout où votre application en a besoin, des pièces jointes d'e‑mail aux superpositions à l'écran.

Ensuite, explorez des sujets connexes tels que **comment générer des QR** codes avec différents niveaux de correction d'erreur, l'intégration de logos à l'intérieur des symboles QR, ou la génération en lot d'images QR à partir d'une liste CSV. Chacun de ces sujets s'appuie sur les fondamentaux présentés ici et peut être implémenté avec la même API Aspose.BarCode.

N'hésitez pas à expérimenter avec des modules plus grands, des formats alternatifs ou des sources de données dynamiques. Si vous avez des questions, la documentation Aspose.BarCode et les forums communautaires offrent des exemples détaillés et des conseils de dépannage. Bon codage !

## Que devriez‑vous apprendre ensuite ?

Les tutoriels suivants couvrent des sujets étroitement liés qui s'appuient sur les techniques présentées dans ce guide. Chaque ressource comprend des exemples de code complets et fonctionnels avec des explications étape par étape pour vous aider à maîtriser des fonctionnalités API supplémentaires et explorer des approches d'implémentation alternatives dans vos propres projets.

- [Comment créer une image de code-barres avec Aspose.Barcode – guide étape par étape](/barcode/english/python-java/general/how-to-create-barcode-image-with-aspose-barcode-step-by-step/)
- [Créer une image de code-barres et enregistrer au format PNG en C# avec Aspose.BarCode](/barcode/english/net/one-dimensional-barcode-types/create-barcode-image-and-save-png-format-in-c/)
- [Comment créer un code-barres micro PDF417 et générer un PNG en C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-and-generate-png-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}