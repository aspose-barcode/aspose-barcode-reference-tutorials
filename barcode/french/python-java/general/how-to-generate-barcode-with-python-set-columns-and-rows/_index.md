---
category: general
date: 2026-12-22
description: Apprenez à générer des codes‑barres en Python, à définir les colonnes,
  à définir les lignes et à enregistrer l’image à l’aide d’un générateur de codes‑barres.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to generate barcode
- how to set columns
- how to set rows
- barcode generator python
language: fr
lastmod: 2026-12-22
og_description: Comment générer un code‑barres en Python, configurer les colonnes
  et les lignes, et exporter en PNG avec un générateur de code‑barres.
og_image_alt: Python code generating a Databar Expanded Stacked barcode saved as PNG
og_title: Comment générer un code‑barres avec Python – définir les colonnes et les
  lignes
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Learn how to generate barcode in Python, set columns, set rows, and
    save the image using a barcode generator.
  headline: How to generate barcode with Python, set columns and rows
  type: TechArticle
- description: Learn how to generate barcode in Python, set columns, set rows, and
    save the image using a barcode generator.
  name: How to generate barcode with Python, set columns and rows
  steps:
  - name: '**Validate input** – never trust external data for `columns` and `rows`.
      Ensure they fall within the allowed range.'
    text: '**Validate input** – never trust external data for `columns` and `rows`.
      Ensure they fall within the allowed range.'
  - name: '**Cache generated images** – if the same barcode is requested repeatedly,
      store the PNG on disk or in memory to avoid recomputation.'
    text: '**Cache generated images** – if the same barcode is requested repeatedly,
      store the PNG on disk or in memory to avoid recomputation.'
  - name: '**Thread safety** – `BarcodeGenerator` instances are not thread‑safe. Create
      a new instance per request in a web service.'
    text: '**Thread safety** – `BarcodeGenerator` instances are not thread‑safe. Create
      a new instance per request in a web service.'
  - name: '**Performance** – Rendering a barcode takes ~10‑30 ms on a modern CPU.
      For batch processing, consider reusing a single generator and only updating
      the `text` property.'
    text: '**Performance** – Rendering a barcode takes ~10‑30 ms on a modern CPU.
      For batch processing, consider reusing a single generator and only updating
      the `text` property.'
  type: HowTo
tags:
- barcode
- python
- image generation
title: Comment générer un code-barres avec Python, définir les colonnes et les lignes
url: /fr/python-java/general/how-to-generate-barcode-with-python-set-columns-and-rows/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Comment générer un code-barres avec Python, définir les colonnes et les lignes

Si vous avez besoin de **comment générer un code-barres** dans une application Python, ce guide vous montre le flux de travail complet. Vous verrez comment définir les colonnes, comment définir les lignes, et comment exporter le résultat sous forme de fichier PNG en utilisant une bibliothèque populaire de génération de code-barres.

Créer des codes-barres de manière programmatique supprime les étapes manuelles d’utilisation d’un outil de bureau et vous permet d’intégrer les images directement dans les rapports, factures ou applications mobiles. L’exemple ci‑dessous utilise le package `aspose-barcode`, qui prend en charge le format Databar Expanded Stacked, mais les concepts s’appliquent à toute bibliothèque exposant une API de type `BarcodeGenerator`.

## Prérequis

* Python 3.8 ou une version plus récente installé.
* Un environnement compatible pip (virtualenv, conda ou l’interpréteur système).
* Accès à Internet pour installer le package `aspose-barcode` (ou tout autre générateur de code-barres suivant le même schéma).

```bash
pip install aspose-barcode
```

> **Astuce :** Si vous préférez une implémentation pure‑Python, le package `python-barcode` fonctionne également, mais il ne prend pas actuellement en charge la symbologie Databar Expanded Stacked utilisée dans ce tutoriel.

## Étape 1 : Importer la bibliothèque et créer un générateur (comment générer un code-barres)

La première étape consiste à importer les classes requises et à instancier un `BarcodeGenerator`. Le constructeur prend deux arguments : le type de code‑barres (`EncodeTypes.DatabarExpandedStacked`) et le texte que vous souhaitez encoder.

```python
from aspose.barcode import BarCodeGenerator, EncodeTypes, BarCodeImageFormat

# Create a generator for a Databar Expanded Stacked barcode with the desired text
generator = BarCodeGenerator(
    EncodeTypes.DatabarExpandedStacked,
    "Databar Expanded Stacked long"
)
```

*Pourquoi c’est important :* Instancier le générateur alloue le moteur de rendu interne et le prépare à accepter les paramètres de mise en page. Sans cet objet, vous ne pouvez pas modifier les colonnes ou les lignes.

## Étape 2 : Configurer la mise en page du code‑barres – définir 4 colonnes et 3 lignes (comment définir les colonnes, comment définir les lignes)

La plupart des codes‑barres 2‑D exposent des propriétés de mise en page telles que le nombre de colonnes et de lignes. Dans l’API Aspose, celles‑ci sont accessibles via `generator.parameters.barcode.data_bar`.

```python
# Set 4 columns
generator.parameters.barcode.data_bar.columns = 4

# Set 3 rows
generator.parameters.barcode.data_bar.rows = 3
```

*Pourquoi vous devez définir les colonnes et les lignes :* Le format Databar Expanded Stacked peut encoder davantage de données lorsque vous augmentez la taille de sa matrice. Ajuster les colonnes et les lignes vous permet d’équilibrer la lisibilité avec la quantité d’informations stockées.

### Comprendre les limites de colonnes et de lignes

* **Colonnes maximales :** 9 (dépend de la version de la symbologie).
* **Lignes maximales :** 9.
* **Valeurs minimales :** 1 colonne et 1 ligne.

Si vous demandez une valeur en dehors de ces plages, la bibliothèque lève une `ValueError`. Validez toujours les entrées utilisateur avant de les appliquer.

## Étape 3 : Enregistrer le code‑barres généré en tant qu’image PNG (barcode generator python)

Après avoir configuré la mise en page, vous pouvez rendre le code‑barres dans un fichier image. La méthode `save` prend le chemin cible et le format d’image souhaité.

```python
# Save the generated barcode as a PNG image
output_path = "output/DatabarExpandedStacked_4x3.png"
generator.save(output_path, BarCodeImageFormat.Png)
print(f"Barcode saved to {output_path}")
```

*Pourquoi PNG :* PNG conserve une qualité sans perte, ce qui est essentiel pour les scanners qui dépendent de bords nets. Si vous avez besoin d’un fichier plus petit, vous pouvez passer à `BarCodeImageFormat.Jpeg`, mais soyez conscient des artefacts de compression.

### Résultat attendu

L’ouverture de `DatabarExpandedStacked_4x3.png` affichera un code‑barres noir‑sur‑blanc à fort contraste avec une matrice 4 × 3. Scanner l’image avec un lecteur de code‑barres standard devrait renvoyer le texte original `"Databar Expanded Stacked long"`.

![Sortie du générateur de code‑barres Python montrant le code‑barres Databar Expanded Stacked](https://example.com/images/databar-expanded-stacked.png){.align-center alt="Sortie du générateur de code‑barres Python montrant le code‑barres Databar Expanded Stacked"}

## Script complet et exécutable

Assembler toutes les pièces vous donne un script unique que vous pouvez copier, coller et exécuter :

```python
# -*- coding: utf-8 -*-
"""
How to generate barcode in Python, set columns and rows,
and save as PNG using Aspose.BarCode.
"""

from aspose.barcode import BarCodeGenerator, EncodeTypes, BarCodeImageFormat
import os

def main():
    # Ensure the output directory exists
    out_dir = "output"
    os.makedirs(out_dir, exist_ok=True)

    # Step 1: create the generator (how to generate barcode)
    generator = BarCodeGenerator(
        EncodeTypes.DatabarExpandedStacked,
        "Databar Expanded Stacked long"
    )

    # Step 2: configure layout (how to set columns, how to set rows)
    generator.parameters.barcode.data_bar.columns = 4  # set 4 columns
    generator.parameters.barcode.data_bar.rows = 3     # set 3 rows

    # Step 3: save as PNG (barcode generator python)
    output_file = os.path.join(out_dir, "DatabarExpandedStacked_4x3.png")
    generator.save(output_file, BarCodeImageFormat.Png)

    print(f"Barcode generated and saved to: {output_file}")

if __name__ == "__main__":
    main()
```

L’exécution du script produit le fichier PNG décrit précédemment. Vous pouvez modifier les valeurs `columns` et `rows` pour expérimenter différentes tailles de matrice.

## Variations courantes et cas limites

| Situation | Ce qu’il faut changer | Pourquoi |
|-----------|-----------------------|----------|
| **Symbologie différente** | Remplacez `EncodeTypes.DatabarExpandedStacked` par `EncodeTypes.QR` ou `EncodeTypes.Code128`. | Vous permet de générer des QR codes, Code‑128, etc., en utilisant le même modèle de générateur. |
| **Texte dynamique** | Passez une variable au lieu de la chaîne codée en dur. | Utile lors de l’encodage de numéros de commande, d’URL ou d’identifiants d’utilisateur. |
| **Couleurs personnalisées** | Utilisez `generator.parameters.barcode.back_color = Color.White` et `generator.parameters.barcode.fore_color = Color.Blue`. | Améliore l’intégration visuelle avec les directives de la marque. |
| **Gestion des erreurs** | Enveloppez le bloc de génération dans `try/except` pour intercepter `ValueError` en cas de nombres de colonnes/ligne invalides. | Empêche les plantages lorsque les entrées utilisateur sont hors limites. |

## Conseils pour l’utilisation en production

1. **Valider les entrées** – ne jamais faire confiance aux données externes pour `columns` et `rows`. Assurez‑vous qu’elles sont dans la plage autorisée.
2. **Mettre en cache les images générées** – si le même code‑barres est demandé à plusieurs reprises, stockez le PNG sur le disque ou en mémoire pour éviter la recomputation.
3. **Sécurité des threads** – les instances de `BarcodeGenerator` ne sont pas thread‑safe. Créez une nouvelle instance par requête dans un service web.
4. **Performance** – Le rendu d’un code‑barres prend ~10‑30 ms sur un CPU moderne. Pour le traitement par lots, envisagez de réutiliser un seul générateur et de ne mettre à jour que la propriété `text`.

## Conclusion

Vous savez maintenant **comment générer un code‑barres** en Python, comment **définir les colonnes**, comment **définir les lignes**, et comment enregistrer le résultat avec une bibliothèque **barcode generator python**. Le script complet montre le flux de bout en bout — de l’installation du package à la production d’un fichier PNG prêt à être scanné.

Ensuite, explorez des sujets connexes tels que **comment générer des QR codes en Python**, **comment intégrer des codes‑barres dans des rapports PDF**, ou **comment créer des codes‑barres à la volée dans une API Flask**. Chacun de ces sujets s’appuie sur les mêmes étapes fondamentales présentées ici, vous permettant d’étendre la solution en toute confiance.

Bon codage, et que vos scans soient toujours sans erreur !

## Que devriez‑vous apprendre ensuite ?

Les tutoriels suivants couvrent des sujets étroitement liés qui s’appuient sur les techniques démontrées dans ce guide. Chaque ressource comprend des exemples de code complets et fonctionnels avec des explications pas à pas pour vous aider à maîtriser des fonctionnalités d’API supplémentaires et à explorer des approches d’implémentation alternatives dans vos propres projets.

- [Comment générer des images de code‑barres en Python avec Aspose.BarCode](/barcode/english/python-java/general/how-to-generate-barcode-images-in-python-using-aspose-barcod/)
- [Comment enregistrer un PNG à partir d’un exemple de générateur de code‑barres en Python](/barcode/english/python-java/general/how-to-save-png-from-a-barcode-generator-example-in-python/)
- [Comment générer une image de QR Code en Python avec Aspose.Barcode – Guide complet](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}