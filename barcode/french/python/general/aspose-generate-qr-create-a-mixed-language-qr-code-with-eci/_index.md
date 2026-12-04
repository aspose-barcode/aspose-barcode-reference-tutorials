---
category: general
date: 2026-12-03
description: Aspose génère un code QR avec prise en charge ECI en Python – apprenez
  comment ajouter l’ECI et créer un code‑QR à partir d’une chaîne contenant du texte
  multilingue.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- aspose generate qr
- how to add eci
- qr barcode from string
- qr code with eci
- mixed language qr
language: fr
lastmod: 2026-12-03
og_description: Aspose génère un code QR avec ECI en Python. Ce guide montre comment
  ajouter l'ECI, créer un code‑barres QR à partir d’une chaîne et gérer des données
  multilingues.
og_image_alt: QR code generated with Aspose showing mixed language text and ECI
og_title: Aspose génère QR – QR multilingue avec ECI en Python
schemas:
- author: Aspose
  dateModified: '2026-12-03'
  description: Aspose generate QR code with ECI support in Python – learn how to add
    ECI and build a QR barcode from string containing mixed language text.
  headline: 'Aspose generate QR: create a mixed‑language QR code with ECI in Python'
  type: TechArticle
tags:
- Aspose
- QR code
- Python
- Barcode generation
title: 'Aspose générer QR : créer un code QR multilingue avec ECI en Python'
url: /fr/python/general/aspose-generate-qr-create-a-mixed-language-qr-code-with-eci/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose generate QR : créer un code QR multilingue avec ECI en Python

Si vous avez besoin de **aspose generate qr** images contenant plus d'une langue, ce guide vous montre comment le faire en quelques lignes de Python. Vous apprendrez comment ajouter des segments ECI (Extended Channel Identifier), combiner du texte brut et encodé, et enfin produire un code‑barcode QR à partir d’une chaîne qui affiche à la fois des caractères anglais et russes.

La génération de codes QR avec des données multilingues est une exigence courante pour les étiquettes d’expédition internationales, le matériel marketing multilingue, ou toute application qui doit intégrer du texte Unicode dans un seul symbole. À la fin de ce tutoriel, vous disposerez d’un script entièrement fonctionnel qui crée un code QR avec prise en charge ECI, et vous comprendrez pourquoi chaque étape est importante.

## Prérequis

- Python 3.8 ou une version plus récente installé.
- Une licence active de **Aspose.BarCode for Python via .NET** (l'évaluation gratuite fonctionne pour l'apprentissage).
- `pip install aspose.barcode` exécuté dans votre environnement virtuel.
- Familiarité de base avec les normes des codes QR (optionnelle mais utile).

> **Conseil pro :** Gardez votre version d'Aspose à jour ; la dernière version (en date de décembre 2026) inclut des corrections de bugs pour la gestion d'ECI.

## Étape 1 : Importer les espaces de noms Aspose requis

La première chose que vous faites lorsque vous **aspose generate qr** est d’importer les classes de génération de code‑barcode. N’importer que ce dont vous avez besoin garde le script léger.

```python
import aspose.barcode as barcode
from aspose.barcode.generation import ExtCodetextBuilder
```

- `aspose.barcode` fournit la classe `BarcodeGenerator` qui rend réellement le symbole.
- `ExtCodetextBuilder` vous permet de créer des segments **qr code with eci**, ce qui est essentiel pour les données multilingues.

## Étape 2 : Construire le codetext étendu

Un **qr barcode from string** peut contenir du texte brut, du texte encodé ECI, ou une combinaison des deux. Le `ExtCodetextBuilder` abstrait la syntaxe de bas niveau requise par la spécification QR.

```python
# Create a builder instance
builder = ExtCodetextBuilder()

# Add a plain (un‑encoded) segment – the basic English data
builder.add_plain_codetext("HELLO")

# Add an ECI segment for UTF‑8 (ECI value 26) and the Russian greeting
builder.add_eci_codetext(26, " – Привет")
```

### Pourquoi utiliser `add_eci_codetext` ?

L’étape **how to add eci** est cruciale car les codes QR utilisent par défaut l’encodage ISO‑8859‑1. En spécifiant ECI 26, vous indiquez au décodeur que les octets suivants sont en UTF‑8, permettant ainsi l’interprétation correcte de caractères comme « Привет ». Ignorer cette étape entraînerait un affichage corrompu sur la plupart des scanners.

## Étape 3 : Récupérer le codetext étendu combiné

Une fois que le constructeur possède les segments brut et ECI, vous extrayez une chaîne unique que le générateur peut consommer.

```python
extended_text = builder.get_extended_codetext()
print("Extended codetext:", extended_text)
```

La valeur imprimée ressemble à :

```
Extended codetext: HELLO[ECI26] – Привет
```

La partie entre crochets est la représentation interne du segment ECI ; vous n’aurez plus jamais besoin de la manipuler manuellement.

## Étape 4 : Générer le code‑barcode QR avec Aspose

Maintenant que vous avez le **qr barcode from string**, transmettez‑le à `BarcodeGenerator`. Vous spécifiez également le type d’encodage (`QR`) et, éventuellement, les dimensions de l’image ou le niveau de correction d’erreur.

```python
# Initialize the generator with QR type and the extended text
generator = barcode.BarcodeGenerator(barcode.EncodeTypes.QR, extended_text)

# Optional: increase error correction to level H for better resilience
generator.parameters.get_barcode().get_qr().error_correction = barcode.QRErrorCorrectionLevel.H

# Save the QR image to disk
output_path = "output/qr_extended.png"
generator.save(output_path)
print(f"QR code saved to {output_path}")
```

### Ce que fait le code

- `EncodeTypes.QR` indique à Aspose d’utiliser la symbologie QR.
- `error_correction = H` maximise la redondance, ce qui est utile lorsque le QR contient des données multilingues.
- La méthode `save` écrit un fichier PNG que vous pouvez ouvrir avec n’importe quel visualiseur d’images.

## Étape 5 : Vérifier le résultat

Ouvrez `qr_extended.png` avec un scanner de smartphone ou un décodeur QR en ligne qui prend en charge ECI (par ex., la démo en ligne de ZXing). Vous devriez voir :

```
HELLO – Привет
```

Le mot anglais **HELLO** et la salutation russe **Привет** apparaissent correctement, confirmant que le **qr code with eci** a été généré avec succès.

## Problèmes courants et comment les éviter

| Problème | Cause | Solution |
|----------|-------|----------|
| Texte russe illisible | Valeur ECI manquante ou incorrecte | Utilisez `add_eci_codetext(26, ...)` pour UTF‑8 |
| Le scanner ne peut pas lire le code | Niveau de correction d’erreur trop faible | Définissez `error_correction` à `Q` ou `H` |
| Fichier non enregistré | Le répertoire n'existe pas | Créez le dossier cible (`os.makedirs("output", exist_ok=True)`) avant d'enregistrer |
| Erreur d'importation Aspose | Version du package incorrecte | Mettez à jour avec `pip install --upgrade aspose.barcode` |

## Étendre l’exemple

Vous pouvez ajouter d’autres segments de langue en appelant `add_eci_codetext` plusieurs fois :

```python
builder.add_eci_codetext(26, " – こんにちは")   # Japanese Hiragana
builder.add_eci_codetext(26, " – 你好")        # Chinese Simplified
```

Chaque appel ajoute un autre segment ECI, vous permettant de créer un véritable **mixed language qr** qui contient l’anglais, le russe, le japonais et le chinois dans un seul symbole.

## Script complet pour copier‑coller rapidement

```python
import os
import aspose.barcode as barcode
from aspose.barcode.generation import ExtCodetextBuilder

# Ensure output directory exists
os.makedirs("output", exist_ok=True)

# 1️⃣ Build extended codetext
builder = ExtCodetextBuilder()
builder.add_plain_codetext("HELLO")
builder.add_eci_codetext(26, " – Привет")   # Russian text using UTF‑8 ECI

# 2️⃣ Retrieve combined text
extended_text = builder.get_extended_codetext()
print("Extended codetext:", extended_text)

# 3️⃣ Generate QR with Aspose
generator = barcode.BarcodeGenerator(barcode.EncodeTypes.QR, extended_text)
generator.parameters.get_barcode().get_qr().error_correction = barcode.QRErrorCorrectionLevel.H

# 4️⃣ Save image
output_file = "output/qr_extended.png"
generator.save(output_file)
print(f"QR code saved to {output_file}")
```

Exécutez le script avec `python generate_qr.py`. L’image de sortie sera placée dans le dossier `output`.

## Conclusion

Vous savez maintenant comment **aspose generate qr** des codes qui combinent des segments bruts et encodés ECI, permettant un **qr barcode from string** contenant du contenu multilingue. En utilisant `ExtCodetextBuilder` et la méthode `add_eci_codetext`, vous pouvez créer de façon fiable un **qr code with eci** pour tout texte Unicode dont vous avez besoin.

Ensuite, explorez d’autres fonctionnalités Aspose telles que les couleurs personnalisées, l’intégration de logo, ou la génération en lot de codes QR à partir de données CSV. Ces sujets prolongent naturellement les concepts abordés ici et vous permettent de construire des solutions de code‑barcode multilingues robustes pour des environnements de production.

---


## Que devriez‑vous apprendre ensuite ?

Les tutoriels suivants couvrent des sujets étroitement liés qui s’appuient sur les techniques démontrées dans ce guide. Chaque ressource comprend des exemples de code complets et fonctionnels avec des explications étape par étape pour vous aider à maîtriser des fonctionnalités API supplémentaires et explorer des approches d’implémentation alternatives dans vos propres projets.

- [Comment générer une image de code QR en Python avec Aspose.Barcode – Guide complet](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)
- [utiliser extcodetextbuilder aspose : générer des codes QR avec texte ECI mixte](/barcode/english/python/general/use-extcodetextbuilder-aspose-generate-qr-codes-with-mixed-e/)
- [Comment générer un code‑barcode avec ECI en utilisant Aspose.Barcode Python](/barcode/english/python/general/how-to-generate-barcode-with-eci-using-aspose-barcode-python/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}