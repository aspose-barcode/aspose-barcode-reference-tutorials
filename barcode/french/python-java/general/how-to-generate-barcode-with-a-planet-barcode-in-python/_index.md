---
category: general
date: 2026-12-22
description: Apprenez à générer des codes‑barres en Python en utilisant la symbologie
  Planet. Ce guide étape par étape montre également comment créer un code‑barres Planet
  avec des barres vides.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to generate barcode
- create planet barcode
- Python barcode library
- Planet symbology
- empty bar barcode
- barcode image format PNG
language: fr
lastmod: 2026-12-22
og_description: Comment générer un code-barres en Python en utilisant la symbologie
  Planet. Suivez ce guide pour créer un code-barres Planet avec des dimensions personnalisées
  et des barres vides.
og_image_alt: Python code generating a Planet barcode saved as PNG
og_title: Comment générer un code-barres avec un code-barres Planet en Python
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Learn how to generate barcode in Python using the Planet symbology.
    This step‑by‑step guide also shows how to create planet barcode with empty bars.
  headline: How to generate barcode with a Planet barcode in Python
  type: TechArticle
- description: Learn how to generate barcode in Python using the Planet symbology.
    This step‑by‑step guide also shows how to create planet barcode with empty bars.
  name: How to generate barcode with a Planet barcode in Python
  steps:
  - name: Install the Aspose.BarCode package
    text: '```bash pip install aspose-barcode ```'
  - name: Expected output
    text: Running the script creates a file similar to the one shown below (the image
      is a placeholder for illustration purposes).
  - name: Adjusting image size and background color
    text: '```python barcode_generator.parameters.image.width = 300 # width in pixels
      barcode_generator.parameters.image.height = 150 # height in pixels barcode_generator.parameters.image.background_color
      = System.Drawing.Color.LightGray ```'
  - name: Changing the foreground color
    text: '```python barcode_generator.parameters.barcode.bar_color = System.Drawing.Color.DarkBlue
      ```'
  - name: Exporting to other formats
    text: '```python barcode_generator.save("PlanetBarcode.jpg", BarCodeImageFormat.JPEG)
      barcode_generator.save("PlanetBarcode.tif", BarCodeImageFormat.TIFF) ```'
  - name: Handling non‑numeric data
    text: Planet barcodes only accept up to six numeric characters. Attempting to
      encode `"ABC123"` raises an `ArgumentException`. Validate your input before
      calling `generate_planet_barcode`.
  type: HowTo
tags:
- barcode
- Python
- Aspose.BarCode
- image generation
title: Comment générer un code-barres avec un code-barres Planet en Python
url: /fr/python-java/general/how-to-generate-barcode-with-a-planet-barcode-in-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Comment générer un code‑barres avec un code‑barres Planet en Python

Si vous devez savoir **comment générer un code‑barres** en Python, ce guide vous accompagne à travers l’ensemble du processus. Nous vous montrerons également comment **créer un code‑barres Planet** avec des dimensions personnalisables et des barres vides, puis enregistrer le résultat sous forme d’image PNG.

Générer des codes‑barres de façon programmatique élimine l’étape manuelle d’utilisation d’un éditeur graphique et garantit que chaque lecture est cohérente. À la fin de ce tutoriel, vous serez capable de :

* Installer la bibliothèque requise.  
* Initialiser un générateur de code‑barres Planet avec vos propres données.  
* Ajuster la X‑dimension pour plus de détails.  
* Rendre le code‑barres avec des barres vides (non remplies).  
* Enregistrer l’image sur le disque et vérifier le résultat.

L’exemple utilise la bibliothèque **Aspose.BarCode for Python via .NET**, qui prend en charge plus de 150 symbologies de code‑barres, y compris le format rarement utilisé Planet.

## Prérequis

Avant de commencer, assurez‑vous d’avoir :

| Prérequis | Raison |
|-------------|--------|
| Python 3.9 ou plus récent | La bibliothèque cible .NET 6+, qui est exposée à Python via `pythonnet`. |
| `pip` (gestionnaire de paquets Python) | Pour installer le package Aspose.BarCode. |
| Un répertoire accessible en écriture pour l’image de sortie | Le script enregistre un fichier PNG à cet emplacement. |

### Installer le package Aspose.BarCode

```bash
pip install aspose-barcode
```

Si vous rencontrez une `ImportError` indiquant l’absence du runtime .NET, installez le dernier SDK .NET 6 depuis le site de Microsoft et assurez‑vous que `dotnet` se trouve dans votre PATH.

## Comment générer un code‑barres – exemple complet en Python

Le script suivant est un exemple autonome, exécutable, qui **crée un code‑barres Planet**, configure des barres vides, et écrit l’image sous le nom `PlanetEmptyBars.png`.

```python
# barcode_planet_example.py
import os
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

def generate_planet_barcode(data: str, output_path: str, x_pixels: int = 4, filled: bool = False):
    """
    Generates a Planet barcode with the given data.

    Args:
        data: The string to encode (Planet supports numeric data up to 6 digits).
        output_path: Full file path where the PNG image will be saved.
        x_pixels: Width of a single module (X‑dimension) in pixels. Default is 4 for finer detail.
        filled: When False the bars are rendered empty (unfilled). When True they are solid.
    """
    # Step 1: Create a Planet barcode generator with the desired data
    barcode_generator = BarcodeGenerator(EncodeTypes.PLANET, data)

    # Step 2: Set the module (X) dimension to the requested pixel size
    barcode_generator.parameters.barcode.x_dimension.pixels = x_pixels

    # Step 3: Configure the barcode to render empty (unfilled) bars
    barcode_generator.parameters.barcode.filled_bars = filled

    # Ensure the output directory exists
    os.makedirs(os.path.dirname(output_path), exist_ok=True)

    # Step 4: Save the generated barcode as a PNG image
    barcode_generator.save(output_path, BarCodeImageFormat.PNG)

    print(f"Barcode saved to {output_path}")

if __name__ == "__main__":
    # Example usage – change the values as needed
    data_to_encode = "123456"                     # Planet accepts up to 6 numeric characters
    output_file = "output/PlanetEmptyBars.png"   # Adjust the directory to your preference

    generate_planet_barcode(
        data=data_to_encode,
        output_path=output_file,
        x_pixels=4,        # finer detail than the default 2‑pixel module
        filled=False      # render empty bars (the core of this tutorial)
    )
```

**Pourquoi chaque étape est importante**

1. **Création du générateur** – La classe `BarcodeGenerator` est le point d’entrée pour tout type de code‑barres. En passant `EncodeTypes.PLANET`, vous indiquez à la bibliothèque d’utiliser la symbologie Planet, idéale pour les services postaux de certains pays.  
2. **Définition de la X‑dimension** – La propriété `x_dimension.pixels` contrôle la largeur d’un module unique. Une valeur de `4` produit un code‑barres à plus haute résolution qui reste lisible tout en offrant plus de détails visuels.  
3. **Rendu des barres vides** – Mettre `filled_bars` à `False` indique au rendu de ne dessiner que les contours des barres. Cela est utile lorsque vous avez besoin d’un aspect « creux » pour le branding ou des contraintes de design.  
4. **Enregistrement au format PNG** – `BarCodeImageFormat.PNG` produit une image sans perte, préservant les bords nets nécessaires à une lecture fiable.

### Résultat attendu

L’exécution du script crée un fichier similaire à celui illustré ci‑dessous (l’image est un simple espace réservé à des fins d’illustration).

![Planet barcode with empty bars generated by Python](/images/planet-empty-bars.png){: .align-center alt="Code Python générant un code‑barres Planet enregistré au format PNG"}

Ouvrez `output/PlanetEmptyBars.png` avec n’importe quel visualiseur d’images ; vous devriez voir un motif rectangulaire de barres non remplies représentant la chaîne numérique `123456`. Scanner l’image avec un lecteur de code‑barres compatible Planet renverra les données d’origine.

## Étapes pour créer un code‑barres Planet avec des options personnalisées

Si vous devez affiner davantage le code‑barres, l’API Aspose.BarCode propose de nombreux paramètres supplémentaires. Voici quelques variantes courantes que vous pourriez rencontrer lors de la **création de code‑barres Planet**.

### Ajuster la taille de l’image et la couleur d’arrière‑plan

```python
barcode_generator.parameters.image.width = 300   # width in pixels
barcode_generator.parameters.image.height = 150  # height in pixels
barcode_generator.parameters.image.background_color = System.Drawing.Color.LightGray
```

### Modifier la couleur de premier plan

```python
barcode_generator.parameters.barcode.bar_color = System.Drawing.Color.DarkBlue
```

### Exporter vers d’autres formats

```python
barcode_generator.save("PlanetBarcode.jpg", BarCodeImageFormat.JPEG)
barcode_generator.save("PlanetBarcode.tif", BarCodeImageFormat.TIFF)
```

### Gérer des données non numériques

Les codes‑barres Planet n’acceptent que jusqu’à six caractères numériques. Tenter d’encoder `"ABC123"` déclenche une `ArgumentException`. Validez votre entrée avant d’appeler `generate_planet_barcode`.

```python
if not data.isdigit() or len(data) > 6:
    raise ValueError("Planet barcode requires 1‑6 numeric characters.")
```

## Pièges courants et astuces professionnelles

| Piège | Comment l’éviter |
|---------|-----------------|
| **Runtime .NET manquant** | Installez le dernier SDK .NET 6 et vérifiez que `dotnet --info` s’exécute sans erreur. |
| **Longueur de données incorrecte** | Les codes‑barres Planet acceptent un maximum de six chiffres ; tronquez ou remplissez la chaîne selon les besoins. |
| **Erreurs de permission de fichier** | Assurez‑vous que le répertoire cible existe et que vous avez les droits d’écriture. Utilisez `os.makedirs(..., exist_ok=True)` comme indiqué. |
| **Taille d’image inattendue** | La taille d’image par défaut peut être trop petite pour l’impression ; définissez explicitement `image.width` et `image.height`. |
| **Confusion autour du drapeau `filled_bars`** | `True` rend les barres pleines ; `False` rend les contours. Vérifiez le drapeau selon le style visuel souhaité. |

**Astuce pro :** Lors de la génération de nombreux codes‑barres en lot, réutilisez une seule instance de `BarcodeGenerator` et ne mettez à jour que la propriété `code_text`. Cela réduit le sur‑coût de création d’objets et accélère le traitement.

## Vérifier que le code‑barres fonctionne

Après avoir enregistré le PNG, vous pouvez utiliser n’importe quelle application gratuite de lecture de code‑barres (par ex., ZXing Companion) pour confirmer les données :

1. Ouvrez l’application de lecture sur votre appareil mobile.  
2. Pointez la caméra vers `PlanetEmptyBars.png` affiché sur votre écran.  
3. L’application doit afficher `123456` (ou les données que vous avez encodées).

Si le lecteur signale une erreur, vérifiez que :

* L’image n’est pas compressée (utilisez PNG pour une qualité sans perte).  
* La X‑dimension n’est pas réglée trop bas (des valeurs < 2 pixels peuvent devenir illisibles).  
* Les données du code‑barres respectent la règle numérique exclusive de Planet.

## Conclusion

Dans ce tutoriel, vous avez appris **comment générer un code‑barres** en Python et, plus spécifiquement, **comment créer un code‑barres Planet** avec des barres vides, une taille de module personnalisée et une sortie PNG. L’exemple complet et exécutable montre chaque étape requise — de l’installation du package Aspose.BarCode à la vérification de l’image finale.

Vous pouvez maintenant étendre cette base pour :

* Générer d’autres symbologies (QR, Code128, DataMatrix) en remplaçant `EncodeTypes.PLANET`.  
* Intégrer la génération de code‑barres dans un service web ou un pipeline de traitement par lots.  
* Personnaliser les couleurs, tailles et formats d’image pour correspondre à vos directives de marque.

Bon codage, et que vos scans soient toujours impeccables !

## Que devriez‑vous apprendre ensuite ?

Les tutoriels suivants couvrent des sujets étroitement liés qui s’appuient sur les techniques démontrées dans ce guide. Chaque ressource inclut des exemples de code complets avec des explications pas à pas pour vous aider à maîtriser d’autres fonctionnalités de l’API et explorer des approches d’implémentation alternatives dans vos propres projets.

- [How to create planet barcode PNG with Python](/barcode/english/python-java/general/how-to-create-planet-barcode-png-with-python/)
- [How to create barcode with text using the Planet format in Python](/barcode/english/python-java/general/how-to-create-barcode-with-text-using-the-planet-format-in-p/)
- [How to create planet barcode with filled and empty bars](/barcode/english/python-java/general/how-to-create-planet-barcode-with-filled-and-empty-bars/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}