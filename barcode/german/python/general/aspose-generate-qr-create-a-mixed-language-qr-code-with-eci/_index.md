---
category: general
date: 2026-12-03
description: Aspose erzeugt QR‑Code mit ECI‑Unterstützung in Python – erfahren Sie,
  wie Sie ECI hinzufügen und einen QR‑Barcode aus einem String mit gemischtem Sprachtext
  erstellen.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- aspose generate qr
- how to add eci
- qr barcode from string
- qr code with eci
- mixed language qr
language: de
lastmod: 2026-12-03
og_description: Aspose generiert QR-Code mit ECI in Python. Dieser Leitfaden zeigt,
  wie man ECI hinzufügt, einen QR-Barcode aus einem String erstellt und gemischte
  Sprachdaten verarbeitet.
og_image_alt: QR code generated with Aspose showing mixed language text and ECI
og_title: Aspose QR generieren – mehrsprachiger QR mit ECI in Python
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
title: 'Aspose QR generieren: Erstellen Sie einen mehrsprachigen QR‑Code mit ECI in
  Python'
url: /de/python/general/aspose-generate-qr-create-a-mixed-language-qr-code-with-eci/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose generate QR: Erstellen Sie einen mehrsprachigen QR-Code mit ECI in Python

Wenn Sie **aspose generate qr** Bilder benötigen, die mehr als eine Sprache enthalten, zeigt Ihnen diese Anleitung, wie Sie dies in nur wenigen Zeilen Python erledigen können. Sie lernen, wie Sie ECI (Extended Channel Identifier)-Segmente hinzufügen, Klartext und codierten Text kombinieren und schließlich einen QR-Barcode aus einem String erzeugen, der sowohl englische als auch russische Zeichen anzeigt.

Das Erzeugen von QR-Codes mit gemischten Sprachdaten ist eine häufige Anforderung für internationale Versandetiketten, mehrsprachiges Marketingmaterial oder jede Anwendung, die Unicode-Text in einem einzigen Symbol einbetten muss. Am Ende dieses Tutorials verfügen Sie über ein voll funktionsfähiges Skript, das einen QR-Code mit ECI-Unterstützung erstellt, und Sie verstehen, warum jeder Schritt wichtig ist.

## Voraussetzungen

- Python 3.8 oder neuer installiert.
- Eine aktive **Aspose.BarCode for Python via .NET** Lizenz (die kostenlose Evaluation funktioniert zum Lernen).
- `pip install aspose.barcode` in Ihrer virtuellen Umgebung ausgeführt.
- Grundlegende Kenntnisse der QR-Code-Standards (optional, aber hilfreich).

> **Profi‑Tipp:** Halten Sie Ihre Aspose-Version auf dem neuesten Stand; die aktuelle Version (Stand Dezember 2026) enthält Fehlerbehebungen für die ECI-Verarbeitung.

## Schritt 1: Importieren der erforderlichen Aspose‑Namespaces

Das Erste, was Sie tun, wenn Sie **aspose generate qr** ausführen, ist das Importieren der Barcode‑Generierungsklassen. Das Importieren nur der benötigten Klassen hält das Skript leichtgewichtig.

```python
import aspose.barcode as barcode
from aspose.barcode.generation import ExtCodetextBuilder
```

- `aspose.barcode` stellt die Klasse `BarcodeGenerator` bereit, die das Symbol tatsächlich rendert.
- `ExtCodetextBuilder` ermöglicht das Erstellen von **qr code with eci** Segmenten, was für gemischte Sprachdaten unerlässlich ist.

## Schritt 2: Erstellen des erweiterten Codetextes

Ein **qr barcode from string** kann Klartext, ECI‑kodierten Text oder eine Kombination aus beidem enthalten. Der `ExtCodetextBuilder` abstrahiert die Low‑Level‑Syntax, die von der QR‑Spezifikation verlangt wird.

```python
# Create a builder instance
builder = ExtCodetextBuilder()

# Add a plain (un‑encoded) segment – the basic English data
builder.add_plain_codetext("HELLO")

# Add an ECI segment for UTF‑8 (ECI value 26) and the Russian greeting
builder.add_eci_codetext(26, " – Привет")
```

### Warum `add_eci_codetext` verwenden?

Der **how to add eci** Schritt ist entscheidend, weil QR-Codes standardmäßig ISO‑8859‑1 kodieren. Durch Angabe von ECI 26 teilen Sie dem Decoder mit, dass die folgenden Bytes UTF‑8 sind, wodurch Zeichen wie „Привет“ korrekt interpretiert werden können. Das Überspringen dieses Schrittes führt bei den meisten Scannern zu fehlerhaften Ausgaben.

## Schritt 3: Abrufen des kombinierten erweiterten Codetextes

Sobald der Builder sowohl den Klartext‑ als auch den ECI‑Segment enthält, extrahieren Sie einen einzelnen String, den der Generator verwenden kann.

```python
extended_text = builder.get_extended_codetext()
print("Extended codetext:", extended_text)
```

Der ausgegebene Wert sieht etwa so aus:

```
Extended codetext: HELLO[ECI26] – Привет
```

Der in Klammern stehende Teil ist die interne Darstellung des ECI‑Segments; Sie müssen ihn nie wieder manuell bearbeiten.

## Schritt 4: QR-Barcode mit Aspose generieren

Jetzt, da Sie den **qr barcode from string** haben, übergeben Sie ihn an `BarcodeGenerator`. Sie geben außerdem den Kodierungstyp (`QR`) an und können optional Bildabmessungen oder das Fehlerkorrektur‑Level festlegen.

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

### Was der Code macht

- `EncodeTypes.QR` weist Aspose an, die QR‑Symbolik zu verwenden.
- `error_correction = H` maximiert die Redundanz, was hilfreich ist, wenn der QR mehrsprachige Daten enthält.
- Die Methode `save` schreibt eine PNG‑Datei, die Sie mit jedem Bildbetrachter öffnen können.

## Schritt 5: Ergebnis überprüfen

Öffnen Sie `qr_extended.png` mit einem Smartphone‑Scanner oder einem Online‑QR‑Decoder, der ECI unterstützt (z. B. die Online‑Demo von ZXing). Sie sollten sehen:

```
HELLO – Привет
```

Sowohl das englische Wort **HELLO** als auch die russische Begrüßung **Привет** erscheinen korrekt, was bestätigt, dass der **qr code with eci** erfolgreich erzeugt wurde.

## Häufige Fallstricke und wie man sie vermeidet

| Problem | Ursache | Lösung |
|---------|---------|--------|
| Verzerrter russischer Text | Fehlender oder falscher ECI‑Wert | Verwenden Sie `add_eci_codetext(26, ...)` für UTF‑8 |
| Scanner kann den Code nicht lesen | Niedriges Fehlerkorrektur‑Level | Setzen Sie `error_correction` auf `Q` oder `H` |
| Datei nicht gespeichert | Verzeichnis existiert nicht | Erstellen Sie den Zielordner (`os.makedirs("output", exist_ok=True)`) vor dem Speichern |
| Aspose‑Import‑Fehler | Falsche Paketversion | Aktualisieren Sie mit `pip install --upgrade aspose.barcode` |

## Beispiel erweitern

Sie können weitere Sprachsegmente hinzufügen, indem Sie `add_eci_codetext` wiederholt aufrufen:

```python
builder.add_eci_codetext(26, " – こんにちは")   # Japanese Hiragana
builder.add_eci_codetext(26, " – 你好")        # Chinese Simplified
```

Jeder Aufruf fügt ein weiteres ECI‑Segment hinzu, sodass Sie einen echten **mixed language qr** erstellen können, der Englisch, Russisch, Japanisch und Chinesisch in einem einzigen Symbol enthält.

## Vollständiges Skript für schnelles Kopieren‑Einfügen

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

Führen Sie das Skript mit `python generate_qr.py` aus. Das Ausgabebild wird im Ordner `output` abgelegt.

## Fazit

Sie wissen jetzt, wie Sie **aspose generate qr**‑Codes erstellen, die Klartext‑ und ECI‑kodierte Segmente kombinieren, wodurch ein **qr barcode from string** entsteht, der gemischte Sprachinhalte enthält. Durch die Verwendung von `ExtCodetextBuilder` und der Methode `add_eci_codetext` können Sie zuverlässig einen **qr code with eci** für beliebigen Unicode‑Text erzeugen.

Als Nächstes erkunden Sie weitere Aspose‑Funktionen wie benutzerdefinierte Farben, Logo‑Einbettung oder die Stapelgenerierung von QR‑Codes aus CSV‑Daten. Diese Themen erweitern die hier behandelten Konzepte natürlich und ermöglichen Ihnen, robuste, mehrsprachige Barcode‑Lösungen für Produktionsumgebungen zu erstellen.

---

## Was sollten Sie als Nächstes lernen?

Die folgenden Tutorials behandeln eng verwandte Themen, die auf den in diesem Leitfaden gezeigten Techniken aufbauen. Jede Ressource enthält vollständige funktionierende Code‑Beispiele mit Schritt‑für‑Schritt‑Erklärungen, um Ihnen zu helfen, zusätzliche API‑Funktionen zu beherrschen und alternative Implementierungsansätze in Ihren eigenen Projekten zu erkunden.

- [How to Generate QR Code Image in Python with Aspose.Barcode – Full Guide](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)
- [use extcodetextbuilder aspose: Generate QR Codes with Mixed ECI Text](/barcode/english/python/general/use-extcodetextbuilder-aspose-generate-qr-codes-with-mixed-e/)
- [How to generate barcode with ECI using Aspose.Barcode Python](/barcode/english/python/general/how-to-generate-barcode-with-eci-using-aspose-barcode-python/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}