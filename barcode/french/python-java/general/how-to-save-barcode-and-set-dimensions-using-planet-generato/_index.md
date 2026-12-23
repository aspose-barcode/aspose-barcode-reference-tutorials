---
category: general
date: 2026-12-22
description: Apprenez comment enregistrer le code‑barres et comment définir les dimensions
  lors de la création d’un code‑barres Planet avec un générateur Python simple.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to save barcode
- how to set dimensions
- create planet barcode
- barcode generator usage
language: fr
lastmod: 2026-12-22
og_description: 'Comment enregistrer rapidement un code-barres : ce guide vous montre
  comment définir les dimensions et générer un code-barres Planet avec Python.'
og_image_alt: Screenshot showing a saved Planet barcode PNG created by the tutorial
og_title: Comment enregistrer le code‑barres et définir les dimensions avec le générateur
  Planet
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Learn how to save barcode and how to set dimensions when creating a
    Planet barcode with a simple Python generator.
  headline: How to save barcode and set dimensions using Planet generator
  type: TechArticle
- description: Learn how to save barcode and how to set dimensions when creating a
    Planet barcode with a simple Python generator.
  name: How to save barcode and set dimensions using Planet generator
  steps:
  - name: Expected output
    text: Running the script creates a file named `PostalPlanetAutoHeight.png` inside
      `YOUR_DIRECTORY`. Opening the image shows a clean Planet barcode that encodes
      `123456`, with each module 4 px wide and the height automatically calculated.
  - name: Changing the image format
    text: 'If your workflow requires JPEG for web delivery, modify the `save` call:'
  - name: Adding a border or background color
    text: 'The generator’s `parameters` object offers many visual tweaks:'
  - name: Handling errors gracefully
    text: 'When writing production‑grade code, wrap the save operation in a try‑except
      block to catch I/O errors:'
  - name: Next steps
    text: '* Explore other `EncodeTypes` to generate QR codes or Code128 barcodes.
      * Experiment with `generator.parameters` to customize colors, margins, and text
      captions. * Integrate the generator into a Flask or Django web service for on‑demand
      barcode creation.'
  type: HowTo
tags:
- barcode
- Python
- Aspose
title: Comment enregistrer le code‑barres et définir les dimensions avec le générateur
  Planet
url: /fr/python-java/general/how-to-save-barcode-and-set-dimensions-using-planet-generato/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Comment enregistrer un code-barres et définir les dimensions avec le générateur Planet

**How to save barcode** est une tâche courante chaque fois que vous générez des codes-barres de manière programmatique. Dans ce tutoriel, vous apprendrez **comment définir les dimensions** et **créer des images de code-barres Planet** avec l'API Aspose.BarCode pour Python, puis les enregistrer en tant que fichiers PNG sur le disque.

Vous parcourrez chaque étape — de l’installation du SDK à la personnalisation de la X‑dimension, puis à la persistance de l’image. À la fin, vous disposerez d’un script complet et exécutable que vous pourrez intégrer à n’importe quel projet Python. Aucune documentation externe n’est requise ; le guide est autonome et fonctionne avec Aspose.BarCode 22.9 (la dernière version au moment de la rédaction).

## Prérequis

Avant de commencer, assurez‑vous d’avoir :

* Python 3.8 ou une version plus récente installé.
* Une licence valide d’Aspose.BarCode pour Python (ou vous pouvez utiliser la clé d’évaluation de 30 jours).
* Une connaissance de base des imports Python et du code orienté objet.

Si vous devez installer le SDK, exécutez :

```bash
pip install aspose-barcode
```

> **Astuce pro :** Utilisez un environnement virtuel (`python -m venv .venv`) pour isoler les dépendances.

## Étape 1 : Importer la bibliothèque et instancier un générateur de code‑barres Planet

La première chose à faire lorsque vous voulez **créer des images de code‑barres Planet** est de créer un objet `BarcodeGenerator`. Le constructeur prend deux arguments : le type de code‑barres (`EncodeTypes.Planet`) et les données que vous souhaitez encoder.

```python
# Step 1: Create a Planet barcode generator with the data to encode
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

# The string "123456" is the payload that will be encoded in the Planet symbol
generator = BarcodeGenerator(EncodeTypes.Planet, "123456")
```

*Pourquoi c’est important :* `BarcodeGenerator` est l’objet central qui contient tous les paramètres du code‑barres. En spécifiant `EncodeTypes.Planet`, vous indiquez à la bibliothèque d’utiliser la symbologie Planet, idéale pour les applications postales.

## Étape 2 : Comment définir les dimensions – ajuster la X‑dimension (largeur du module)

Les codes‑barres Planet calculent automatiquement la hauteur en fonction de la X‑dimension. Définir la X‑dimension à une valeur pixel précise vous permet de contrôler la taille globale sans calculer manuellement la hauteur.

```python
# Step 2: Set the X‑dimension (module width) to 4 pixels for automatic height scaling
generator.parameters.barcode.x_dimension.pixels = 4
```

*Explication :*  
* `generator.parameters.barcode.x_dimension` est un groupe de propriétés qui contrôle la largeur d’un seul module du code‑barres.  
* Attribuer la valeur `4` pixels signifie que chaque barre (ou espace) fera 4 px de large. La bibliothèque ajuste alors proportionnellement la hauteur du code‑barres, en conservant le bon ratio d’aspect pour les symboles Planet.

> **Question fréquente :** *Et si j’ai besoin d’un code‑barres plus grand ?*  
> Augmentez la valeur en pixels (par ex., `8` ou `12`). La hauteur s’ajustera automatiquement, vous n’avez donc pas besoin de logique séparée pour la hauteur.

## Étape 3 : Comment enregistrer le code‑barres – persister l’image au format PNG

Une fois le générateur configuré, vous pouvez **enregistrer le code‑barres** dans un fichier. La méthode `save` accepte un chemin de fichier et une énumération de format d’image.

```python
# Step 3: Save the barcode as a PNG image
output_path = "YOUR_DIRECTORY/PostalPlanetAutoHeight.png"
generator.save(output_path, BarCodeImageFormat.Png)
print(f"Barcode saved to {output_path}")
```

*Pourquoi vous en avez besoin :* Le PNG offre une compression sans perte, ce qui rend le code‑barres net pour l’impression ou l’affichage web. Si vous avez besoin d’un autre format (JPEG, BMP, TIFF), remplacez `BarCodeImageFormat.Png` par la valeur d’énumération correspondante.

### Sortie attendue

L’exécution du script crée un fichier nommé `PostalPlanetAutoHeight.png` dans `YOUR_DIRECTORY`. L’ouverture de l’image montre un code‑barres Planet propre qui encode `123456`, chaque module mesurant 4 px de large et la hauteur calculée automatiquement.

## Exemple complet et exécutable

Voici le programme complet que vous pouvez copier‑coller dans un fichier nommé `generate_planet_barcode.py` et exécuter :

```python
# generate_planet_barcode.py
# -------------------------------------------------
# Complete example: create, configure, and save a Planet barcode
# -------------------------------------------------

from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat
import os

def main():
    # Ensure the output directory exists
    output_dir = "output"
    os.makedirs(output_dir, exist_ok=True)

    # 1️⃣ Create the generator with the payload
    generator = BarcodeGenerator(EncodeTypes.Planet, "123456")

    # 2️⃣ Set the X‑dimension to control size (4 px = moderate size)
    generator.parameters.barcode.x_dimension.pixels = 4

    # 3️⃣ Save as PNG
    output_file = os.path.join(output_dir, "PostalPlanetAutoHeight.png")
    generator.save(output_file, BarCodeImageFormat.Png)

    print(f"✅ Barcode saved successfully: {output_file}")

if __name__ == "__main__":
    main()
```

L’exécution de `python generate_planet_barcode.py` affiche :

```
✅ Barcode saved successfully: output/PostalPlanetAutoHeight.png
```

L’image peut maintenant être utilisée dans des étiquettes postales, des logiciels logistiques ou tout système acceptant les codes‑barres Planet.

## Utilisation avancée (facultatif)

### Modifier le format d’image

Si votre flux de travail nécessite le JPEG pour la diffusion web, modifiez l’appel `save` :

```python
generator.save(output_file.replace(".png", ".jpg"), BarCodeImageFormat.Jpeg)
```

### Ajouter une bordure ou une couleur d’arrière‑plan

L’objet `parameters` du générateur propose de nombreux ajustements visuels :

```python
# Add a light gray background
generator.parameters.barcode.back_color = (220, 220, 220)  # RGB tuple

# Add a thin black border
generator.parameters.barcode.border_width = 1
generator.parameters.barcode.border_color = (0, 0, 0)
```

Ces réglages sont utiles lorsque le code‑barres doit être affiché sur des formulaires colorés.

### Gérer les erreurs de manière élégante

Lorsque vous écrivez du code de niveau production, encapsulez l’opération d’enregistrement dans un bloc try‑except afin de capturer les erreurs d’E/S :

```python
try:
    generator.save(output_path, BarCodeImageFormat.Png)
except Exception as e:
    print(f"❌ Failed to save barcode: {e}")
```

## Questions fréquemment posées

| Question | Réponse |
|----------|--------|
| **Dois‑je spécifier la hauteur manuellement ?** | Non. Pour les codes‑barres Planet, la hauteur est dérivée de la X‑dimension, donc définir `x_dimension.pixels` suffit. |
| **Puis‑je encoder des chaînes plus longues ?** | La symbologie Planet accepte jusqu’à 12 caractères numériques. Dépasser cette limite déclenche une `ArgumentException`. |
| **Le PNG généré convient‑il aux imprimantes ?** | Oui. Le PNG est sans perte, et la résolution dépend de la X‑dimension. Augmentez la valeur en pixels pour une sortie à DPI plus élevé. |
| **Quels autres types de code‑barres puis‑je générer ?** | La même classe `BarcodeGenerator` prend en charge QR, Code128, DataMatrix, et bien d’autres — il suffit de changer `EncodeTypes.Planet` pour une autre valeur d’énumération. |

## Conclusion

Vous savez maintenant **comment enregistrer des images de code‑barres**, **comment définir les dimensions**, et **comment créer des symboles Planet** en utilisant la bibliothèque Aspose.BarCode pour Python. Le script complet montre **l’utilisation du générateur de code‑barres** du début à la fin, et vous pouvez l’étendre à d’autres formats, couleurs ou scénarios de gestion d’erreurs selon vos besoins.

### Étapes suivantes

* Explorez d’autres `EncodeTypes` pour générer des QR codes ou des codes‑barres Code128.  
* Expérimentez avec `generator.parameters` pour personnaliser les couleurs, les marges et les légendes textuelles.  
* Intégrez le générateur dans un service web Flask ou Django pour créer des code‑barres à la demande.

Bon codage, et profitez des code‑barres nets et imprimables que vous pouvez désormais générer en quelques lignes de Python !

## Que devriez‑vous apprendre ensuite ?

Les tutoriels suivants couvrent des sujets étroitement liés qui s’appuient sur les techniques démontrées dans ce guide. Chaque ressource comprend des exemples de code complets et fonctionnels avec des explications pas à pas pour vous aider à maîtriser des fonctionnalités supplémentaires de l’API et à explorer des approches d’implémentation alternatives dans vos propres projets.

- [Comment enregistrer un PNG à partir d'un exemple de générateur de code‑barres en Python](/barcode/english/python-java/general/how-to-save-png-from-a-barcode-generator-example-in-python/)
- [Comment créer un PNG de code‑barres Planet avec Python](/barcode/english/python-java/general/how-to-create-planet-barcode-png-with-python/)
- [Comment créer un code‑barres avec texte en utilisant le format Planet en Python](/barcode/english/python-java/general/how-to-create-barcode-with-text-using-the-planet-format-in-p/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}