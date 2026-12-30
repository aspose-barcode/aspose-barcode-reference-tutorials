---
category: general
date: 2026-12-30
description: Créer rapidement une image de code‑barres en Python — générer un code‑barres
  Databar Expanded Stacked avec des colonnes personnalisées, ajouter du texte et apprendre
  comment enregistrer le code‑barres au format PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create barcode image
- generate barcode with text
- how to configure columns
- barcode generator python
- how to save barcode
language: fr
lastmod: 2026-12-30
og_description: Créez une image de code‑barres en Python avec ce tutoriel. Apprenez
  à générer un code‑barres avec du texte, à configurer les colonnes et à enregistrer
  le code‑barres au format PNG.
og_image_alt: Python‑generated Databar Expanded Stacked barcode with 4 columns saved
  as PNG
og_title: Créer une image de code-barres en Python – guide étape par étape
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Create barcode image in Python quickly—generate a Databar Expanded
    Stacked barcode with custom columns, add text, and learn how to save barcode as
    PNG.
  headline: How to create barcode image in Python and configure columns
  type: TechArticle
tags:
- barcode
- python
- image-generation
title: Comment créer une image de code-barres en Python et configurer les colonnes
url: /fr/python-java/general/how-to-create-barcode-image-in-python-and-configure-columns/
---

# Comment créer une image de code-barres en Python et configurer les colonnes

Si vous avez besoin de **créer des images de code-barres** à partir de code Python, ce guide vous montre exactement comment procéder. Nous générerons un code-barres Databar Expanded Stacked incluant du texte personnalisé, configurerons le nombre de colonnes, puis enregistrerons le résultat sous forme de fichier PNG.  

De nombreux développeurs se demandent comment **générer un code-barres avec texte** tout en contrôlant des détails de mise en page tels que le nombre de colonnes. Ce tutoriel répond à cette question et fournit un exemple prêt à l’emploi.

Vous parcourrez chaque étape, de l’installation de la bibliothèque requise à la personnalisation des paramètres du code-barres, jusqu’à l’écriture de l’image sur le disque. Aucune documentation externe n’est nécessaire — copiez simplement le code, exécutez-le, et vous obtiendrez une image de code-barres que vous pourrez intégrer dans des rapports, des étiquettes ou des pages web.

## Prérequis

* Python 3.8+ installé.  
* Accès au package `python-barcode` ou à tout SDK de code-barres exposant une classe `BarcodeGenerator` (l’exemple utilise une API hypothétique de type `aspose.barcode`, mais les concepts s’appliquent à la plupart des bibliothèques).  
* Permission d’écriture dans le répertoire où vous prévoyez d’enregistrer l’image.  

Si vous n’avez pas encore installé la bibliothèque, exécutez :

```bash
pip install aspose-barcode
```

> **Astuce :** Utilisez un environnement virtuel (`python -m venv venv`) pour isoler les dépendances.

## Étape 1 : Importer les classes de code-barres et créer le générateur

La première chose à faire pour **créer des images de code-barres** est d’instancier un objet générateur avec la symbologie souhaitée et le texte que vous voulez encoder.

```python
# Step 1: Import required classes
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

# Initialize the generator for Databar Expanded Stacked with custom text
generator = BarcodeGenerator(
    EncodeTypes.DatabarExpandedStacked,      # symbology
    "Databar Expanded Stacked long"         # text to encode
)
```

*Pourquoi cette étape est importante* : le `BarcodeGenerator` associe le type de code-barres (`EncodeTypes.DatabarExpandedStacked`) et le texte lisible par l’homme. Si vous omettez l’argument texte, l’image générée sera vide ou contiendra des données par défaut, ce qui annule le but de **générer un code-barres avec texte**.

## Étape 2 : Comment configurer les colonnes du code-barres

Par défaut, le format Databar Expanded Stacked utilise une seule colonne. Pour ajuster la densité visuelle, vous pouvez définir la propriété `columns` sur le groupe de paramètres `data_bar`.

```python
# Step 2: Configure the barcode to use 4 columns
generator.parameters.barcode.data_bar.columns = 4
```

### Comprendre le réglage des colonnes

* **Ce que cela fait** : augmenter le nombre de colonnes répartit les données encodées sur davantage de tranches verticales, rendant le code-barres plus large mais plus facile à lire pour les scanners lorsqu’il est imprimé en plus grande taille.  
* **Quand l’utiliser** : si votre étiquette dispose de suffisamment d’espace horizontal ou si vous avez besoin d’une fiabilité de lecture supérieure, il est recommandé de configurer les colonnes.  
* **Cas limite** : définir `columns` à une valeur hors de la plage autorisée (généralement 1‑4) déclenche une exception. Validez toujours la valeur si elle provient d’une entrée utilisateur.

## Étape 3 : Comment enregistrer le code-barres sous forme de fichier image

Maintenant que le générateur est entièrement configuré, vous pouvez **enregistrer le code-barres** dans un fichier PNG (ou tout autre format supporté). La méthode `save` prend le chemin cible et l’énumération du format d’image.

```python
# Step 3: Save the generated barcode as a PNG image
output_path = "YOUR_DIRECTORY/DatabarExpandedCols4.png"
generator.save(output_path, BarCodeImageFormat.PNG)
print(f"Barcode image saved to {output_path}")
```

*Pourquoi c’est important* : l’opération `save` écrit la représentation raster sur le disque, vous permettant d’intégrer le fichier dans des PDF, des pages HTML, ou de l’imprimer directement. Utiliser `BarCodeImageFormat.PNG` garantit une compression sans perte et une large compatibilité.

### Résultat attendu

L’exécution des trois étapes ci‑dessus produit un fichier nommé `DatabarExpandedCols4.png`. L’ouverture du fichier montre une **image de code-barres** similaire à l’illustration ci‑dessous :

![Databar Expanded Stacked barcode with 4 columns](databar_expanded_cols4.png){alt="Code-barres Databar Expanded Stacked généré par Python avec 4 colonnes enregistré au format PNG"}

L’image contient le texte encodé « Databar Expanded Stacked long » sous les barres, confirmant que nous avons bien **généré un code-barres avec texte**.

## Exemple complet, exécutable

En réunissant tous les éléments, voici un script autonome que vous pouvez copier‑coller dans `create_barcode.py` et exécuter :

```python
"""
Full example: create barcode image in Python,
configure columns, and save as PNG.
"""

from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

def create_databar_expanded_stacked(output_dir: str, filename: str = "DatabarExpandedCols4.png"):
    # Initialize generator with desired text
    generator = BarcodeGenerator(
        EncodeTypes.DatabarExpandedStacked,
        "Databar Expanded Stacked long"
    )

    # Configure to use 4 columns
    generator.parameters.barcode.data_bar.columns = 4

    # Build full output path
    output_path = f"{output_dir}/{filename}"

    # Save as PNG
    generator.save(output_path, BarCodeImageFormat.PNG)
    print(f"Barcode image saved to {output_path}")

if __name__ == "__main__":
    # Replace with your actual directory
    create_databar_expanded_stacked("YOUR_DIRECTORY")
```

L’exécution de ce script produit le même fichier PNG décrit précédemment. N’hésitez pas à modifier la valeur `columns`, l’énumération `EncodeTypes` ou la chaîne de texte pour l’adapter à votre cas d’utilisation.

## Questions fréquentes et dépannage

| Question | Réponse |
|----------|--------|
| **Puis-je générer d’autres types de code-barres ?** | Oui. Remplacez `EncodeTypes.DatabarExpandedStacked` par n’importe quelle valeur d’énumération prise en charge, comme `EncodeTypes.Code128` ou `EncodeTypes.QR`. |
| **Que se passe-t-il si le répertoire n’existe pas ?** | La méthode `save` lève une `FileNotFoundError`. Créez d’abord le répertoire (`os.makedirs(output_dir, exist_ok=True)`). |
| **Comment changer le format de l’image ?** | Passez une valeur différente de `BarCodeImageFormat`, par ex. `BarCodeImageFormat.JPEG` ou `BarCodeImageFormat.BMP`. |
| **Existe‑t‑il un moyen de définir la résolution de l’image ?** | Oui. Ajustez `generator.parameters.image.resolution` avant d’appeler `save`. |
| **Que faire si je dois intégrer le code-barres dans un PDF ?** | Générez d’abord le PNG, puis utilisez une bibliothèque PDF (comme `reportlab`) pour insérer l’image. |

## Conseils pour la mise en production

* **Valider les entrées** – désinfectez toujours le texte que vous transmettez au générateur afin d’éviter les attaques d’injection si la source est contrôlée par l’utilisateur.  
* **Mettre en cache les images générées** – si le même code-barres est demandé à plusieurs reprises, stockez le PNG et servez‑le depuis le disque ou un CDN.  
* **Traitement par lots** – encapsulez la logique de création dans une boucle pour générer plusieurs codes-barres en une seule exécution, en réutilisant une même instance de `BarcodeGenerator` pour des performances optimisées.  

## Conclusion

Vous savez maintenant comment **créer des images de code-barres** en Python, **générer un code-barres avec texte**, **configurer les colonnes**, et **enregistrer le code-barres** au format PNG. En suivant le processus en trois étapes — initialiser le générateur, ajuster le nombre de colonnes, et écrire l’image — vous pouvez intégrer des codes-barres dans n’importe quel flux de travail piloté par Python, des systèmes d’inventaire à la génération automatisée de rapports.

Prêt à aller plus loin ? Essayez de générer des QR codes, d’ajuster les couleurs, ou d’intégrer directement la sortie dans un PDF à l’aide de `reportlab`. Chacune de ces extensions repose sur les mêmes fondamentaux présentés ici, garantissant une courbe d’apprentissage fluide.

Bon codage!

## Que devriez‑vous apprendre ensuite ?

Les tutoriels suivants couvrent des sujets étroitement liés qui s’appuient sur les techniques démontrées dans ce guide. Chaque ressource comprend des exemples de code complets et fonctionnels avec des explications étape par étape pour vous aider à maîtriser des fonctionnalités supplémentaires de l’API et à explorer des approches d’implémentation alternatives dans vos propres projets.

- [Comment créer une image de code-barres en Python avec Aspose.BarCode](/barcode/english/python-java/general/how-to-create-barcode-image-in-python-with-aspose-barcode/)
- [Comment créer un code QR et l’exporter en image PNG](/barcode/english/python-java/general/how-to-create-qr-barcode-and-export-it-as-a-png-image/)
- [Comment créer une image de code-barres postal avec Python](/barcode/english/python-java/general/how-to-create-postal-barcode-image-with-python/)