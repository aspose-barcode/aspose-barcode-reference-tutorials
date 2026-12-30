---
category: general
date: 2026-12-30
description: Créez rapidement une image de code‑barres en Python. Apprenez comment
  générer un code‑barres avec un générateur de code‑barres Python et l’enregistrer
  au format PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create barcode image
- how to generate barcode
- python barcode generator
- Databar Expanded Stacked Python
- barcode layout rows columns
language: fr
lastmod: 2026-12-30
og_description: Créez une image de code‑barres en Python avec ce tutoriel complet.
  Apprenez à générer un code‑barres, à configurer les lignes et les colonnes, et à
  enregistrer un PNG.
og_image_alt: Generated Databar Expanded Stacked barcode saved as a PNG image
og_title: Créer une image de code-barres en Python – guide étape par étape
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Create barcode image in Python quickly. Learn how to generate barcode
    with a Python barcode generator and save it as PNG.
  headline: Create barcode image in Python using a barcode generator
  type: TechArticle
tags:
- barcode
- python
- image generation
title: Créer une image de code‑barres en Python à l’aide d’un générateur de code‑barres
url: /fr/python-java/general/create-barcode-image-in-python-using-a-barcode-generator/
---

# Créer une image de code-barres en Python avec un générateur de code-barres

Si vous devez **créer une image de code-barres** en Python, ce guide vous montre les étapes exactes. Vous verrez comment **générer un code-barres** avec un générateur de code-barres Python, configurer la mise en page et écrire le résultat dans un fichier PNG.

La génération de codes-barres est courante lorsque vous construisez des systèmes d'inventaire, des plateformes de billetterie ou toute application nécessitant des identifiants lisibles par machine. Dans ce tutoriel, vous apprendrez à :

* Installer la bibliothèque requise.
* Initialiser un générateur de code-barres pour la symbologie Databar Expanded Stacked.
* Définir une mise en page personnalisée de 3 lignes × 5 colonnes.
* Enregistrer l'**image de code-barres** finale dans un fichier PNG.

Aucune expérience préalable avec la bibliothèque n'est requise — il suffit d'une installation fonctionnelle de Python 3.

## Installer et importer les bibliothèques requises

Avant d'écrire du code, ajoutez la bibliothèque qui fournit `BarcodeGenerator`. Le choix le plus populaire est **Aspose.BarCode for Python via .NET** (les exemples ci‑dessous utilisent le package `aspose.barcode`). Installez‑la avec `pip` :

```bash
pip install aspose-barcode
```

Importez maintenant les symboles dont vous aurez besoin :

```python
# Import the core classes from the Aspose.BarCode package
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat
```

*Pourquoi cet import est important* : `BarcodeGenerator` crée l'objet code‑barres, `EncodeTypes` sélectionne la symbologie, et `BarCodeImageFormat` indique à la bibliothèque quel format d'image écrire.

## Créer une image de code-barres avec le générateur de code-barres Python

La première étape fonctionnelle consiste à instancier le générateur avec la symbologie souhaitée et le texte que vous voulez encoder. Dans cet exemple, nous utilisons le type **Databar Expanded Stacked**, qui fonctionne bien pour les longues chaînes numériques.

```python
# Step 1: Create a barcode generator for the Databar Expanded Stacked symbology
barcode_generator = BarcodeGenerator(
    EncodeTypes.DatabarExpandedStacked,
    "Databar Expanded Stacked long"
)
```

La constante `EncodeTypes.DatabarExpandedStacked` indique au moteur de produire un code‑barres empilé qui peut contenir plus de données qu'une version linéaire simple. Le deuxième argument est le texte lisible par l'homme qui sera encodé.

## Ajuster les lignes et colonnes pour la mise en page du code-barres

Un code‑barres empilé peut être disposé en grille. Contrôler les lignes et colonnes vous permet d'adapter l'image à un espace spécifique sur une étiquette ou un composant UI.

```python
# Step 2: Configure the barcode layout – 3 rows and 5 columns
barcode_generator.parameters.barcode.data_bar.rows = 3
barcode_generator.parameters.barcode.data_bar.columns = 5
```

Définir `rows = 3` et `columns = 5` crée une matrice 3 × 5 de sous‑barres. Si vous avez besoin d'une forme différente, modifiez simplement ces deux propriétés. La bibliothèque valide la combinaison, vous recevrez donc une exception informative si la mise en page n'est pas prise en charge.

## Enregistrer le code-barres en tant qu'image PNG

Enfin, écrivez l'image générée sur le disque. PNG est sans perte et largement supporté, ce qui le rend idéal pour un traitement ultérieur (par ex., insertion dans des PDF ou envoi via HTTP).

```python
# Step 3: Save the generated barcode as a PNG image
output_path = "YOUR_DIRECTORY/DatabarExpandedRows3Cols5.png"
barcode_generator.save(output_path, BarCodeImageFormat.PNG)
print(f"Barcode image saved to {output_path}")
```

Après l'exécution du script, vous trouverez un fichier nommé `DatabarExpandedRows3Cols5.png` dans le dossier que vous avez spécifié. L'ouverture du fichier montre un code‑barres net, à fort contraste, prêt à être scanné.

### Résultat attendu

L'exécution du script complet produit une ligne de console similaire à :

```
Barcode image saved to YOUR_DIRECTORY/DatabarExpandedRows3Cols5.png
```

Et le fichier PNG ressemble à ceci (illustration conceptuelle) :

```
+---------------------------------------------------+
| █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ |
| █           Databar Expanded Stacked long       █ |
+---------------------------------------------------+
```

Les dimensions exactes en pixels dépendent du DPI par défaut de la bibliothèque (généralement 300 dpi). Vous pouvez modifier le DPI via `barcode_generator.save(..., resolution=200)` si vous avez besoin d'un fichier plus petit.

## Comment générer un code-barres avec des symbologies alternatives

Le même modèle fonctionne pour toute symbologie prise en charge par Aspose.BarCode. Remplacez `EncodeTypes.DatabarExpandedStacked` par une autre constante, telle que `EncodeTypes.QR` pour les QR codes ou `EncodeTypes.Code128` pour les codes-barres linéaires classiques.

```python
# Example: generate a QR code instead
qr_generator = BarcodeGenerator(EncodeTypes.QR, "https://example.com")
qr_generator.save("qr_example.png", BarCodeImageFormat.PNG)
```

**Astuce** : Lorsque vous changez de symbologie, les propriétés de mise en page (`rows`, `columns`) peuvent ne pas s'appliquer. Consultez toujours la documentation de l'API pour le type spécifique que vous choisissez.

## Problèmes courants et dépannage

| Symptôme | Cause probable | Solution |
|----------|----------------|----------|
| `AttributeError: 'BarcodeGenerator' object has no attribute 'parameters'` | Utilisation d'une version obsolète de `aspose-barcode`. | Mettre à jour avec `pip install --upgrade aspose-barcode`. |
| L'image enregistrée est vide ou toute blanche | La chaîne de texte dépasse la capacité de la symbologie choisie. | Raccourcir les données ou choisir une symbologie avec une capacité de données plus élevée (par ex., `DatabarExpandedStacked`). |
| La taille du PNG est énorme | Le DPI par défaut est 300. | Passer un argument `resolution` plus faible à `save()` (par ex., `resolution=150`). |
| Le scanner ne peut pas lire le code‑barres | Le contraste est trop faible pour le dispositif de lecture. | Assurez‑vous que le fond est blanc et le premier plan noir ; évitez les réglages d'anti‑aliasing. |

Résoudre ces problèmes dès le départ permet d'économiser du temps lorsque vous intégrez la création de codes‑barres dans des flux de travail plus importants.

## Prochaines étapes et sujets associés

Maintenant que vous pouvez **créer une image de code‑barres** programmatiquement, vous pourriez vouloir :

* **Intégrer le PNG dans un rapport PDF** – voir notre guide « How to add images to PDF with Python ».
* **Générer des codes‑barres à la volée dans une API Flask** – apprendre à renvoyer le PNG comme réponse HTTP.
* **Traiter par lots une liste CSV de codes produit** – parcourir les lignes et appeler le même générateur pour chaque entrée.

Toutes ces extensions utilisent le même modèle de base que vous venez d'apprendre : instancier un générateur, le configurer et enregistrer le résultat.

--- 

*Vous savez maintenant comment **générer des images de code‑barres** en Python en utilisant un générateur de code‑barres dédié. Expérimentez avec différents réglages de lignes/colonnes, essayez d'autres symbologies et intégrez le code dans vos propres applications.*

## Que devriez‑vous apprendre ensuite ?

Les tutoriels suivants couvrent des sujets étroitement liés qui s'appuient sur les techniques démontrées dans ce guide. Chaque ressource comprend des exemples de code complets et fonctionnels avec des explications étape par étape pour vous aider à maîtriser des fonctionnalités API supplémentaires et explorer des approches d'implémentation alternatives dans vos propres projets.

- [Comment enregistrer un PNG à partir d'un exemple de générateur de code‑barres en Python](/barcode/english/python-java/general/how-to-save-png-from-a-barcode-generator-example-in-python/)
- [Générer un code‑QR et enregistrer l'image avec Python](/barcode/english/python/general/generate-qr-barcode-and-save-image-with-python/)
- [Comment générer un code‑barres avec Python, définir les colonnes et les lignes](/barcode/english/python-java/general/how-to-generate-barcode-with-python-set-columns-and-rows/)