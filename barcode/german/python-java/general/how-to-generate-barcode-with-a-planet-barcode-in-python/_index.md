---
category: general
date: 2026-12-22
description: Erfahren Sie, wie Sie in Python Barcodes mit der Planet‑Symbologie erzeugen.
  Diese Schritt‑für‑Schritt‑Anleitung zeigt außerdem, wie man einen Planet‑Barcode
  mit leeren Balken erstellt.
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
language: de
lastmod: 2026-12-22
og_description: Wie man in Python Barcodes mit Planet‑Symbologie erzeugt. Folgen Sie
  dieser Anleitung, um einen Planet‑Barcode mit benutzerdefinierten Abmessungen und
  leeren Balken zu erstellen.
og_image_alt: Python code generating a Planet barcode saved as PNG
og_title: Wie man in Python einen Barcode mit einem Planet-Barcode erzeugt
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
title: Wie man in Python einen Barcode mit einem Planet‑Barcode erzeugt
url: /de/python-java/general/how-to-generate-barcode-with-a-planet-barcode-in-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Wie man einen Barcode mit einem Planet-Barcode in Python erzeugt

Wenn Sie wissen möchten, **wie man Barcodes** in Python erzeugt, führt Sie diese Anleitung durch den gesamten Prozess. Wir zeigen Ihnen außerdem, wie Sie **einen Planet-Barcode** mit anpassbaren Abmessungen und leeren Balken erstellen und das Ergebnis als PNG‑Bild speichern.

Das programmgesteuerte Erzeugen von Barcodes eliminiert den manuellen Schritt der Verwendung eines Grafikeditors und garantiert, dass jeder Scan konsistent ist. Am Ende dieses Tutorials können Sie:

* Die erforderliche Bibliothek installieren.
* Einen Planet-Barcode‑Generator mit Ihren eigenen Daten initialisieren.
* Die X‑Dimension für feinere Details anpassen.
* Den Barcode mit leeren (nicht ausgefüllten) Balken rendern.
* Das Bild auf die Festplatte speichern und die Ausgabe überprüfen.

Das Beispiel verwendet die Bibliothek **Aspose.BarCode for Python via .NET**, die mehr als 150 Barcode‑Symbologien unterstützt, einschließlich des selten genutzten Planet‑Formats.

## Voraussetzungen

Bevor Sie beginnen, stellen Sie sicher, dass Sie Folgendes haben:

| Anforderung | Grund |
|-------------|--------|
| Python 3.9 oder neuer | Die Bibliothek zielt auf .NET 6+ ab, das über `pythonnet` in Python bereitgestellt wird. |
| `pip` (Python-Paketmanager) | Zum Installieren des Aspose.BarCode‑Pakets. |
| Ein beschreibbares Verzeichnis für das Ausgabebild | Das Skript speichert dort eine PNG‑Datei. |

### Installieren des Aspose.BarCode‑Pakets

```bash
pip install aspose-barcode
```

Falls Sie einen `ImportError` wegen fehlender .NET‑Runtime erhalten, installieren Sie das neueste .NET 6 SDK von der Microsoft‑Website und stellen Sie sicher, dass `dotnet` in Ihrem PATH ist.

## Wie man einen Barcode erzeugt – vollständiges Python‑Beispiel

Das folgende Skript ist ein eigenständiges, ausführbares Beispiel, das **einen Planet‑Barcode** erstellt, leere Balken konfiguriert und das Bild als `PlanetEmptyBars.png` schreibt.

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

**Warum jeder Schritt wichtig ist**

1. **Erstellen des Generators** – Die Klasse `BarcodeGenerator` ist der Einstiegspunkt für jede Barcode‑Art. Durch das Übergeben von `EncodeTypes.PLANET` teilen Sie der Bibliothek mit, die Planet‑Symbologie zu verwenden, die für Postdienste in einigen Ländern ideal ist.
2. **Festlegen der X‑Dimension** – Die Eigenschaft `x_dimension.pixels` steuert die Breite eines einzelnen Moduls. Ein Wert von `4` erzeugt einen hochauflösenden Barcode, der scanbar bleibt und mehr visuelle Details bietet.
3. **Rendern leerer Balken** – Das Setzen von `filled_bars` auf `False` veranlasst den Renderer, nur die Umrisse der Balken zu zeichnen. Das ist nützlich, wenn Sie ein „hohles“ Aussehen für Branding‑ oder Design‑Beschränkungen benötigen.
4. **Speichern als PNG** – `BarCodeImageFormat.PNG` erzeugt ein verlustfreies Bild, das die scharfen Kanten bewahrt, die für zuverlässiges Scannen erforderlich sind.

### Erwartete Ausgabe

Das Ausführen des Skripts erzeugt eine Datei, die der unten gezeigten ähnelt (das Bild ist ein Platzhalter zu Illustrationszwecken).

![Planet-Barcode mit leeren Balken, erzeugt mit Python](/images/planet-empty-bars.png){: .align-center alt="Python‑Code, der einen Planet‑Barcode erzeugt und als PNG speichert"}

Öffnen Sie `output/PlanetEmptyBars.png` in einem beliebigen Bildbetrachter; Sie sollten ein rechteckiges Muster aus nicht ausgefüllten Balken sehen, das die numerische Zeichenkette `123456` darstellt. Das Scannen des Bildes mit einem Barcode‑Leser, der Planet unterstützt, liefert die ursprünglichen Daten zurück.

## Schritte zur Erstellung eines Planet‑Barcodes mit benutzerdefinierten Optionen

Falls Sie den Barcode weiter anpassen müssen, bietet die Aspose.BarCode‑API viele zusätzliche Parameter. Nachfolgend finden Sie gängige Varianten, denen Sie beim **Erstellen von Planet‑Barcode**‑Bildern begegnen können.

### Anpassen der Bildgröße und Hintergrundfarbe

```python
barcode_generator.parameters.image.width = 300   # width in pixels
barcode_generator.parameters.image.height = 150  # height in pixels
barcode_generator.parameters.image.background_color = System.Drawing.Color.LightGray
```

### Ändern der Vordergrundfarbe

```python
barcode_generator.parameters.barcode.bar_color = System.Drawing.Color.DarkBlue
```

### Exportieren in andere Formate

```python
barcode_generator.save("PlanetBarcode.jpg", BarCodeImageFormat.JPEG)
barcode_generator.save("PlanetBarcode.tif", BarCodeImageFormat.TIFF)
```

### Umgang mit nicht‑numerischen Daten

Planet‑Barcodes akzeptieren nur bis zu sechs numerische Zeichen. Der Versuch, `"ABC123"` zu kodieren, löst eine `ArgumentException` aus. Validieren Sie Ihre Eingabe, bevor Sie `generate_planet_barcode` aufrufen.

```python
if not data.isdigit() or len(data) > 6:
    raise ValueError("Planet barcode requires 1‑6 numeric characters.")
```

## Häufige Fallstricke und Profi‑Tipps

| Fallstrick | Wie man ihn vermeidet |
|-----------|-----------------------|
| **Fehlende .NET‑Runtime** | Installieren Sie das neueste .NET 6 SDK und prüfen Sie, dass `dotnet --info` ohne Fehler läuft. |
| **Falsche Datenlänge** | Planet‑Barcodes akzeptieren maximal sechs Ziffern; kürzen oder füllen Sie die Zeichenkette bei Bedarf. |
| **Dateiberechtigungs‑Fehler** | Stellen Sie sicher, dass das Verzeichnis, in das Sie schreiben, existiert und Sie Schreibrechte haben. Verwenden Sie `os.makedirs(..., exist_ok=True)` wie gezeigt. |
| **Unerwartete Bildgröße** | Die Standard‑Bildgröße kann für den Druck zu klein sein; setzen Sie `image.width` und `image.height` explizit. |
| **Verwirrende `filled_bars`‑Flag** | `True` rendert solide Balken; `False` rendert Umrisse. Überprüfen Sie das Flag für den gewünschten visuellen Stil. |

**Pro‑Tipp:** Beim Erzeugen vieler Barcodes in einem Batch sollten Sie eine einzelne `BarcodeGenerator`‑Instanz wiederverwenden und nur die Eigenschaft `code_text` aktualisieren. Das reduziert den Overhead bei der Objekterstellung und beschleunigt die Verarbeitung.

## Überprüfen, ob der Barcode funktioniert

Nachdem Sie das PNG gespeichert haben, können Sie jede kostenlose Barcode‑Scanner‑App (z. B. ZXing Companion) verwenden, um die Daten zu bestätigen:

1. Öffnen Sie die Scanner‑App auf Ihrem Mobilgerät.
2. Richten Sie die Kamera auf `PlanetEmptyBars.png`, das auf Ihrem Monitor angezeigt wird.
3. Die App sollte `123456` (oder die von Ihnen kodierten Daten) anzeigen.

Falls der Scanner einen Fehler meldet, prüfen Sie Folgendes:

* Das Bild ist nicht komprimiert (verwenden Sie PNG für verlustfreie Qualität).
* Die X‑Dimension ist nicht zu niedrig eingestellt (Werte < 2 Pixel können unlesbar werden).
* Die Barcode‑Daten entsprechen der ausschließlich numerischen Regel von Planet.

## Fazit

In diesem Tutorial haben Sie **wie man Barcodes** in Python erzeugt und speziell, wie man **einen Planet‑Barcode** mit leeren Balken, benutzerdefinierter Modulgöße und PNG‑Ausgabe erstellt. Das vollständige, ausführbare Beispiel demonstriert jeden erforderlichen Schritt – von der Installation des Aspose.BarCode‑Pakets bis zur Überprüfung des finalen Bildes.

Sie können nun diese Grundlage erweitern, um:

* Andere Symbologien (QR, Code128, DataMatrix) zu erzeugen, indem Sie `EncodeTypes.PLANET` austauschen.
* Die Barcode‑Erzeugung in einen Webservice oder eine Batch‑Verarbeitungspipeline zu integrieren.
* Farben, Größen und Bildformate anzupassen, um Ihren Markenrichtlinien zu entsprechen.

Viel Spaß beim Programmieren, und möge jeder Scan stets perfekt sein!

## Was sollten Sie als Nächstes lernen?

Die folgenden Tutorials behandeln eng verwandte Themen, die auf den in diesem Leitfaden gezeigten Techniken aufbauen. Jede Ressource enthält vollständige funktionierende Code‑Beispiele mit Schritt‑für‑Schritt‑Erklärungen, um Ihnen zu helfen, weitere API‑Funktionen zu meistern und alternative Implementierungsansätze in Ihren eigenen Projekten zu erkunden.

- [Wie man einen Planet‑Barcode‑PNG mit Python erstellt](/barcode/english/python-java/general/how-to-create-planet-barcode-png-with-python/)
- [Wie man einen Barcode mit Text im Planet‑Format in Python erstellt](/barcode/english/python-java/general/how-to-create-barcode-with-text-using-the-planet-format-in-p/)
- [Wie man einen Planet‑Barcode mit gefüllten und leeren Balken erstellt](/barcode/english/python-java/general/how-to-create-planet-barcode-with-filled-and-empty-bars/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}