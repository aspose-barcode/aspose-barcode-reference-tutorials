---
category: general
date: 2026-12-30
description: Le tutoriel Python de génération de codes-barres montre comment générer
  un code-barres Planet, créer des barres vides et enregistrer l'image du code-barres
  au format PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- barcode generator python
- how to generate planet barcode
- create planet barcode
- barcode image save
- how to create empty barcode
language: fr
lastmod: 2026-12-30
og_description: Le générateur de codes‑barres Python vous permet de créer un code‑barres
  Planet, de configurer les barres vides et d’enregistrer l’image du code‑barres.
  Suivez ce tutoriel étape par étape pour maîtriser la création de codes‑barres en
  Python.
og_image_alt: barcode generator python example output showing empty Planet barcode
  PNG
og_title: Générateur de code-barres Python – guide complet pour créer un code-barres
  Planet
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Barcode generator python tutorial shows how to generate a Planet barcode,
    create empty bars, and save the barcode image as PNG.
  headline: 'Barcode generator python: generate a Planet barcode'
  type: TechArticle
tags:
- barcode
- python
- imaging
title: 'Générateur de code-barres Python : générer un code-barres Planet'
url: /fr/python-java/general/barcode-generator-python-generate-a-planet-barcode/
---

# Barcode generator python : générer un code-barres Planet

Si vous avez besoin de **générer un code-barres Planet** à partir de code Python, **barcode generator python** le rend simple. Ce tutoriel montre exactement **comment générer planet barcode** avec des barres vides et comment **barcode image save** le résultat sous forme de fichier PNG.

Vous apprendrez à :

* Installer la bibliothèque Aspose.BarCode pour Python.
* Créer un **planet barcode** à l'aide du générateur.
* Ajuster la largeur des barres et passer à des barres vides (non remplies).
* Enregistrer l'image du code-barres avec la méthode **barcode image save**.
* Étendre l'exemple pour différentes tailles, formats ou données personnalisées.

Le guide suppose des connaissances de base en Python et un environnement de développement fonctionnel (Python 3.8+ recommandé).

---

## Prérequis

| Requirement | Why it matters |
|-------------|----------------|
| Python 3.8 ou plus récent | Le package Aspose.BarCode pour Python cible Python 3.8+. |
| `pip` (Python package manager) | Nécessaire pour installer la bibliothèque de code-barres. |
| Permission d'écriture sur le dossier où le PNG sera stocké | L'étape **barcode image save** écrit un fichier sur le disque. |

Si vous remplissez ces prérequis, vous êtes prêt à commencer.

---

## Étape 1 – installer la bibliothèque de code-barres

La façon la plus fiable d'obtenir **barcode generator python** est via PyPI. Exécutez la commande suivante dans votre terminal :

```bash
pip install aspose-barcode
```

Le package `aspose-barcode` regroupe la classe `BarcodeGenerator` utilisée tout au long de ce tutoriel. Après l'installation, vous pouvez importer les symboles nécessaires :

```python
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat
```

> **Astuce :** Utilisez un environnement virtuel (`python -m venv venv`) pour garder les dépendances isolées des autres projets.

---

## Étape 2 – créer un planet barcode avec barcode generator python

Maintenant que la bibliothèque est disponible, créez une instance du générateur avec le format **planet barcode** et les données que vous souhaitez encoder :

```python
# Step 2: Initialise a Planet barcode with the data "123456"
barcode_generator = BarcodeGenerator(EncodeTypes.Planet, "123456")
```

*`EncodeTypes.Planet`* indique au générateur d'utiliser la symbologie Planet, couramment utilisée pour les services postaux. Le deuxième argument est la chaîne de données brute ; vous pouvez remplacer `"123456"` par n'importe quelle chaîne numérique conforme aux spécifications de Planet.

---

## Étape 3 – comment créer un code-barres vide – configurer des barres vides (non remplies)

Un code-barres Planet typique imprime des barres solides, mais de nombreux systèmes postaux exigent des **barres vides** (barres non remplies). La ligne suivante bascule ce comportement :

```python
# Step 3: Configure the barcode to use empty (unfilled) bars
barcode_generator.parameters.barcode.filled_bars = False
```

Définir `filled_bars` à `False` indique au rendu de ne tracer que les contours de chaque barre, laissant l'intérieur transparent. C’est le cœur de **how to create empty barcode** au format Planet.

---

## Étape 4 – définir la largeur des barres (pixels) pour une meilleure lisibilité

Vous pouvez contrôler le poids visuel de chaque barre à l'aide de la propriété `x_dimension`. Une valeur de `4` pixels convient à la plupart des écrans :

```python
# Step 4: Set the width of each bar (in pixels)
barcode_generator.parameters.barcode.x_dimension.pixels = 4
```

Si vous avez besoin d'un aspect plus fin ou plus épais, ajustez la valeur entière en conséquence. Des nombres plus grands produisent des barres plus épaisses, ce qui peut être utile lors de l'impression sur des imprimantes à basse résolution.

---

## Étape 5 – barcode image save – exporter le code-barres en PNG

Enfin, écrivez l'image générée sur le disque. La méthode **barcode image save** accepte le chemin cible et le format d'image souhaité :

```python
# Step 5: Save the barcode image as a PNG file
output_path = "output/PostalPlanetEmptyBars.png"
barcode_generator.save(output_path, BarCodeImageFormat.PNG)
print(f"Barcode saved to {output_path}")
```

Assurez-vous que le répertoire `output` existe avant d'exécuter le script, sinon Python lèvera une `FileNotFoundError`. Vous pouvez créer le dossier programmaticalement :

```python
import os
os.makedirs(os.path.dirname(output_path), exist_ok=True)
```

Le fichier PNG résultant contient un code-barres Planet à barres vides qui ressemble à ceci (à titre d'illustration uniquement) :

![exemple de sortie du générateur de code-barres python montrant le PNG du code-barres Planet vide](https://example.com/planet-empty.png "Code-barres Planet vide généré par barcode generator python")

*Texte alternatif : exemple de sortie du générateur de code-barres python montrant le PNG du code-barres Planet vide.*

---

## Exemple complet fonctionnel

En rassemblant tous les éléments, voici un script complet et exécutable qui montre **how to generate planet barcode**, **create planet barcode** avec des barres vides, et **barcode image save** le résultat :

```python
# full_example.py
import os
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

def generate_planet_barcode(data: str, output_file: str, bar_width: int = 4,
                            filled: bool = False) -> None:
    """
    Generates a Planet barcode with the given data and saves it as a PNG.

    Args:
        data: Numeric string to encode (e.g., "123456").
        output_file: Full path where the PNG will be stored.
        bar_width: Width of each bar in pixels (default 4).
        filled: When False, creates an empty (unfilled) barcode.
    """
    # Initialise the generator with Planet symbology
    generator = BarcodeGenerator(EncodeTypes.Planet, data)

    # Configure bar width
    generator.parameters.barcode.x_dimension.pixels = bar_width

    # Choose filled or empty bars
    generator.parameters.barcode.filled_bars = filled

    # Ensure the output directory exists
    os.makedirs(os.path.dirname(output_file), exist_ok=True)

    # Save the image as PNG
    generator.save(output_file, BarCodeImageFormat.PNG)
    print(f"Barcode saved to {output_file}")

if __name__ == "__main__":
    # Example usage
    generate_planet_barcode(
        data="123456",
        output_file="output/PostalPlanetEmptyBars.png",
        bar_width=4,
        filled=False  # This creates an empty barcode
    )
```

L'exécution de `python full_example.py` crée `output/PostalPlanetEmptyBars.png`. Ouvrez le fichier avec n'importe quel visualiseur d'images pour vérifier que le code-barres est correctement rendu.

---

## Questions fréquentes & gestion des cas limites

| Question | Answer |
|----------|--------|
| **Puis-je générer un code-barres Planet rempli ?** | Définissez `filled=True` (ou omettez la ligne) pour utiliser des barres solides. |
| **Quels formats sont pris en charge par `barcode image save` ?** | Aspose.BarCode prend en charge PNG, JPEG, BMP, GIF, TIFF et SVG. Changez `BarCodeImageFormat.PNG` pour une autre valeur d'énumération. |
| **Que se passe-t-il si mes données contiennent des caractères non numériques ?** | Le code-barres Planet n'accepte que des données numériques. Fournir des lettres déclenchera une erreur de validation. |
| **Comment modifier la taille de l'image sans affecter la largeur des barres ?** | Ajustez les propriétés `generator.parameters.image.width` et `height` ; les barres seront redimensionnées proportionnellement. |
| **Existe-t-il un moyen d'ajouter une légende lisible par l'homme ?** | Utilisez `generator.parameters.caption.visible = True` et définissez `generator.parameters.caption.text = "Your text"` avant d'enregistrer. |

---

## Conseils pour une utilisation en production

* **Mettez en cache le générateur** si vous devez créer de nombreux codes-barres avec les mêmes paramètres ; réutiliser l'instance réduit la surcharge.
* **Validez les entrées** avant d'appeler `generate_planet_barcode` pour éviter les exceptions d'exécution.
* **Traitement par lots** : parcourez une liste de chaînes de données et écrivez chaque PNG dans un fichier nommé de manière unique.
* **Performance** : pour de grands lots, envisagez

---

## Que devriez‑vous apprendre ensuite ?

Les tutoriels suivants couvrent des sujets étroitement liés qui s'appuient sur les techniques démontrées dans ce guide. Chaque ressource comprend des exemples de code complets et fonctionnels avec des explications étape par étape pour vous aider à maîtriser des fonctionnalités d'API supplémentaires et explorer des approches d'implémentation alternatives dans vos propres projets.

- [Tutoriel complet du générateur de code-barres pour créer un code-barres Planet en Python](/barcode/english/python-java/general/complete-barcode-generator-tutorial-for-creating-a-planet-ba/)
- [Comment enregistrer un PNG à partir d'un exemple de générateur de code-barres en Python](/barcode/english/python-java/general/how-to-save-png-from-a-barcode-generator-example-in-python/)
- [Comment créer un code-barres avec texte en utilisant le format Planet en Python](/barcode/english/python-java/general/how-to-create-barcode-with-text-using-the-planet-format-in-p/)