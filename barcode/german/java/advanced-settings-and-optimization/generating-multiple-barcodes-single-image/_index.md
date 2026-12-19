---
date: 2026-12-19
description: Erfahren Sie, wie Sie QR code java erstellen und mehrere Barcodes auf
  einem einzelnen Bild mit Aspose.BarCode for Java generieren. Enthält Einrichtung,
  Code und Fehlersuche.
images:
- /java/advanced-settings-and-optimization/generating-multiple-barcodes-single-image/og-image.png
keywords:
- create qr code java
- java barcode library
- generate multiple barcodes
- aspose trial license
- how to create qr
lastmod: 2026-12-19
linktitle: Mehrere Barcodes auf einem einzelnen Bild generieren
og_description: QR code java erstellen und mehrere Barcode‑Typen zu einem einzigen
  Bild mit Aspose.BarCode for Java kombinieren. Diese Schritt‑für‑Schritt‑Anleitung
  zeigt Code‑Snippets, Konfigurationstipps und Fehlersuch‑Ratschläge für zuverlässige
  Barcode‑Generierung.
og_image_alt: Screenshot of a Java application generating a QR code and other barcodes
  on one combined image
og_title: QR code java erstellen – mehrere Barcodes auf Bild generieren
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: Learn how to create QR code java and generate multiple barcodes on
    a single image using Aspose.BarCode for Java. Includes setup, code, and troubleshooting.
  headline: Create QR code java – generate multiple barcodes on one image
  type: TechArticle
- questions:
  - answer: Yes. Use the `BarcodeGenerator` properties such as `setBarColor`, `setBackgroundColor`,
      and `setXDimension` to style each barcode independently before adding it to
      the canvas.
    question: Can I customize the appearance of individual barcodes in the generated
      image?
  - answer: Absolutely. The library supports 50+ symbologies, including CODE_39, DATA_MATRIX,
      QR, CODE_128, EAN_13, and AZTEC, as demonstrated in this tutorial.
    question: Is Aspose.BarCode compatible with different barcode symbologies?
  - answer: Download the JAR from the Aspose.BarCode for Java library download page,
      add it to your project’s classpath, and import the required namespaces as shown
      in the “Import namespaces” section.
    question: How do I integrate Aspose.BarCode into my Java project?
  - answer: Yes. Purchase a license from the Aspose.BarCode license purchase page
      to remove trial limitations and obtain full production support.
    question: Can I use Aspose.BarCode for commercial applications?
  - answer: Certainly. A free trial license is available from the Aspose.BarCode free
      trial download page, giving you full API access for evaluation.
    question: Are there trial options available for Aspose.BarCode?
  type: FAQPage
second_title: Aspose.BarCode Java API
tags:
- create qr code
- aspose barcode
- java barcode generation
- multiple barcodes image
title: QR code java erstellen – mehrere Barcodes auf einem Bild generieren
url: /de/java/advanced-settings-and-optimization/generating-multiple-barcodes-single-image/
weight: 19
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# QR-Code in Java erstellen – mehrere Barcodes auf einem Bild generieren

## Einleitung

In diesem Tutorial lernen Sie **how to create QR code java** und fügen mehrere verschiedene Barcode-Typen auf einer einzigen Leinwand mithilfe von **Aspose.BarCode for Java** zusammen. Egal, ob Sie ein kompaktes QR-Label, einen Produktbarcode oder eine Mischung aus 2‑D- und linearen Symbolen benötigen, führt Sie dieser Leitfaden durch jeden Schritt – von der Projektkonfiguration bis zum Speichern des endgültigen kombinierten Bildes – sodass Sie die Barcode-Generierung sofort in Ihre Java-Anwendungen integrieren können. Der Ansatz funktioniert unter Java 8 und neuer, und derselbe Code kann in Desktop-, Server- oder Android-Umgebungen wiederverwendet werden.

## Schnelle Antworten
- **Welche Bibliothek sollte ich verwenden?** Aspose.BarCode for Java bietet das vollständigste Set an Symbolen.  
- **Kann ich verschiedene Barcode-Typen zusammen generieren?** Ja, Sie können CODE_39, QR, AZTEC und weitere auf einer einzigen Leinwand mischen.  
- **Benötige ich eine Lizenz für die Entwicklung?** Eine kostenlose Testversion funktioniert für Tests; für die Produktion ist eine kommerzielle Lizenz erforderlich.  
- **Welche Java-Version wird unterstützt?** Java 8 und neuer sind vollständig kompatibel.  
- **Ist das Ausgabeformat konfigurierbar?** Sie können das kombinierte Bild als PNG, JPEG, BMP oder TIFF exportieren.

## Was ist create QR code java?

`create QR code java` ist der Prozess, einen Textstring in eine zweidimensionale Matrix zu konvertieren, die Smartphones oder Barcodeleser lesen können. In Java wird diese Matrix als Bilddatei gerendert, die angezeigt, gedruckt oder in andere Dokumente eingebettet werden kann. Aspose.BarCode for Java übernimmt die Kodierung, das Fehlerkorrektur‑Level und das Pixel‑Rendering, sodass Sie die Bildmanipulation auf niedriger Ebene nicht selbst verwalten müssen.

## Warum Aspose.BarCode Java für generate barcodes java verwenden?

Aspose.BarCode unterstützt über 50 Symbolarten – darunter QR, Data Matrix, Code 128, AZTEC und traditionelle lineare Codes – und ist damit eine vielseitige Java‑Barcode‑Bibliothek. Sie rendert anti‑aliased Bilder bis zu 1200 dpi und kann Rasterdateien bis zu 2000 × 2000 Pixel erzeugen. Die reine Java‑API läuft auf jeder JVM, von lokalen Servern bis zu Cloud‑Containern.

Zusätzliche Vorteile umfassen hochauflösende Ausgaben, umfangreiche Anpassungsoptionen und eine unkomplizierte API, die auf allen wichtigen Plattformen funktioniert.

## Voraussetzungen

- Ein solides Verständnis der Java‑Grundlagen.  
- JDK 8 oder neuer, installiert und in Ihrem `PATH` konfiguriert.  
- Die Aspose.BarCode for Java JAR (Download von der offiziellen Aspose.BarCode for Java Download‑Seite).  
- Eine IDE wie IntelliJ IDEA oder Eclipse zum Bearbeiten und Ausführen des Beispiels.  
- (Optional) Eine Testlizenzdatei, wenn Sie das vollständige Funktionsset ohne Einschränkungen evaluieren möchten.

## Namespaces importieren

Import‑Anweisungen bringen Aspose.BarCode‑Klassen in den Gültigkeitsbereich, sodass Sie sie ohne vollqualifizierte Namen referenzieren können.  

- `BarcodeGenerator` ist die Kernklasse, die Barcode‑Bilder aus Datenstrings erzeugt.  
- `EncodeTypes` ist ein Enum, das angibt, welche Barcode‑Symbolart erzeugt werden soll.  
- `BarCodeImageFormat` definiert das Ausgabe‑Bildformat für den erzeugten Barcode.

## Schritt 1: Ressourcenverzeichnis festlegen

Das **Ressourcenverzeichnis** ist der Ordner in Ihrem Dateisystem, in den alle erzeugten Barcode‑Bilder geschrieben werden. Durch einmaliges Festlegen bleibt Ihr Projekt organisiert und das Aufräumen alter Dateien wird erleichtert.

```java
import java.awt.Color;
import java.awt.Graphics;
import java.awt.image.BufferedImage;
import java.io.File;
import java.util.ArrayList;
import java.util.HashMap;

import javax.imageio.ImageIO;

import com.aspose.barcode.BaseEncodeType;
import com.aspose.barcode.EncodeTypes;


import com.aspose.barcode.generation.BarcodeGenerator;
```

## Schritt 2: Sammlung von Barcodes erstellen

Ein `HashMap<String, EncodeTypes>` speichert den Datenstring jedes Barcodes zusammen mit der zu verwendenden Symbolart. `HashMap` ist eine Java‑Collection, die Schlüssel auf Werte abbildet. Diese Sammlung steuert die nachfolgende Generierungsschleife.

```java
// The path to the resource directory.
String dataDir = Utils.getDataDir(GenerateMultipleBarcodesOnASingleImage.class)
        + "BarcodeReader/advanced_features/";
```

## Schritt 3: Barcode‑Bilder generieren

Die Generierungsschleife iteriert über das `HashMap`, erstellt für jeden Eintrag einen `BarcodeGenerator` und ruft `generateBarCodeImage()` auf, um ein `BufferedImage` zu erhalten.  

`BarcodeGenerator` ist die Kernklasse in Aspose.BarCode for Java, die Barcode‑Bilder aus Datenstrings erstellt.  

`BufferedImage` ist eine Java‑Klasse, die ein Bild im Speicher repräsentiert, das Sie später auf eine andere Leinwand zeichnen können. Alle Bilder werden zu einem `ArrayList<BufferedImage>` für die spätere Zusammensetzung hinzugefügt. `ArrayList` ist eine in Java implementierte vergrößerbare Listenstruktur.

```java
HashMap<String, EncodeTypes> collection = new HashMap<>();
collection.put("ONE123", EncodeTypes.CODE_39_STANDARD);
collection.put("Process Collection", EncodeTypes.DATA_MATRIX);
collection.put("Dictionary Collection", EncodeTypes.QR);
collection.put("X06712AT", EncodeTypes.CODE_128);
collection.put("979026000043", EncodeTypes.EAN_13);
collection.put("Aztec BarCode", EncodeTypes.AZTEC);
```

## Schritt 4: Kombiniertes Bild erstellen

Zuerst berechnet der Algorithmus die **maximale Breite** aller Barcode‑Bilder und die **gesamte Höhe**, die benötigt wird, um sie vertikal mit optionalem Abstand zu stapeln. Anschließend wird ein `BufferedImage` dieser Größe erstellt und jeder Barcode mit einem `Graphics2D`‑Objekt auf die Leinwand gezeichnet.  

`Graphics2D` ist eine Java‑Klasse, die 2D‑Rendering‑Funktionen zum Zeichnen von Formen und Bildern bereitstellt. Durch die Wiederverwendung einer einzigen `Graphics2D`‑Instanz minimieren Sie den Overhead bei Objektallokationen und verbessern die Leistung beim Verarbeiten von Dutzenden Barcodes.

```java
ArrayList<BufferedImage> images = new ArrayList<>();
for (Object key : collection.keySet()) {
    BarcodeGenerator bb = new BarcodeGenerator((BaseEncodeType) collection.get(key));
    bb.setCodeText((String) key);
    images.add(bb.generateBarCodeImage());
}
```

## Schritt 5: Ergebnis speichern

Schließlich wird das zusammengesetzte Bild mit `ImageIO.write` auf die Festplatte geschrieben, wobei das von Ihnen angegebene Format (PNG, JPEG, BMP oder TIFF) verwendet wird. `ImageIO.write` schreibt ein `BufferedImage` in eine Datei im gewählten Format. Der Dateipfad ist relativ zum zuvor definierten Ressourcenverzeichnis, sodass Sie die Ausgabe leicht in Ihrer Entwicklungsumgebung finden können.

```java
int maxWidth = 0;
int sumHeight = 0;
for (BufferedImage bmp : images) {
    sumHeight += bmp.getHeight();
    if (maxWidth < bmp.getWidth())
        maxWidth = bmp.getWidth();
}

int offset = 10;
BufferedImage resultBitmap = new BufferedImage(maxWidth + offset * 2, sumHeight + offset * images.size(),
        BufferedImage.TYPE_INT_ARGB);
Graphics g = resultBitmap.getGraphics();
g.setColor(Color.white);
g.fillRect(0, 0, resultBitmap.getWidth(), resultBitmap.getHeight());

int yPosition = offset;
for (int i = 0; i < images.size(); ++i) {
    BufferedImage currentBitmap = images.get(i);
    g.drawImage(currentBitmap, offset, yPosition, null);
    yPosition += currentBitmap.getHeight() + offset;
}
```

## Häufige Anwendungsfälle für die Erzeugung mehrerer Barcodes

- **Verpackungsetiketten** – Produkt-, Chargen- und Versandcodes auf einem einzigen Etikett kombinieren, um Druckkosten zu senken.  
- **Event‑Tickets** – QR, Data Matrix und Code 128‑Identifikatoren für verschiedene Scan‑Stationen an einem Veranstaltungsort einbetten.  
- **Inventarverwaltung** – SKU, RFID‑Tag‑Daten und Seriennummern zusammen anzeigen für schnelle Prüfung und Rückverfolgbarkeit.  
- **Einzelhandelspreisetiketten** – einen UPC‑Barcode neben einem QR‑Code anzeigen, der zu Online‑Produktdetails verlinkt, alles auf einem druckbaren Blatt.

## Fehlersuche & Tipps

- **Probleme mit Bildgröße** – passen Sie die Variable `offset` an, um den Abstand zwischen den Barcodes zu vergrößern oder zu verkleinern.  
- **Nicht unterstützte Symbolart** – prüfen Sie, ob Ihre Aspose.BarCode‑Version den gewünschten Barcode‑Typ unterstützt; neuere Versionen fügen zusätzliche 2‑D‑Codes hinzu.  
- **Leistung** – verwenden Sie ein einzelnes `Graphics2D`‑Objekt wiederholt, wenn Sie viele Bilder in einer Schleife erzeugen, um den Overhead bei Objektallokationen zu minimieren.  
- **Speicherauslastung** – bei sehr großen Stapeln sollten Sie erwägen, jeden Barcode in eine temporäre Datei zu schreiben und die Zusammensetzung über Streaming‑APIs vorzunehmen, um zu vermeiden, dass alle `BufferedImage`‑Objekte gleichzeitig im Speicher gehalten werden.

## Häufig gestellte Fragen

**Q: Kann ich das Aussehen einzelner Barcodes im erzeugten Bild anpassen?**  
A: Ja. Verwenden Sie die Eigenschaften des `BarcodeGenerator` wie `setBarColor`, `setBackgroundColor` und `setXDimension`, um jeden Barcode unabhängig zu stylen, bevor Sie ihn zur Leinwand hinzufügen.

**Q: Ist Aspose.BarCode mit verschiedenen Barcode‑Symbolarten kompatibel?**  
A: Absolut. Die Bibliothek unterstützt über 50 Symbolarten, darunter CODE_39, DATA_MATRIX, QR, CODE_128, EAN_13 und AZTEC, wie in diesem Tutorial gezeigt.

**Q: Wie integriere ich Aspose.BarCode in mein Java‑Projekt?**  
A: Laden Sie die JAR von der Aspose.BarCode for Java Bibliothek‑Download‑Seite herunter, fügen Sie sie dem Klassenpfad Ihres Projekts hinzu und importieren Sie die erforderlichen Namespaces wie im Abschnitt „Namespaces importieren“ gezeigt.

**Q: Kann ich Aspose.BarCode für kommerzielle Anwendungen nutzen?**  
A: Ja. Kaufen Sie eine Lizenz auf der Aspose.BarCode Lizenz‑Kaufseite, um Testbeschränkungen zu entfernen und vollen Produktionssupport zu erhalten.

**Q: Gibt es Testoptionen für Aspose.BarCode?**  
A: Sicherlich. Eine kostenlose Testlizenz ist auf der Aspose.BarCode Free‑Trial‑Download‑Seite verfügbar und bietet vollen API‑Zugriff für die Evaluierung.

**Q: Wie generiere ich einen hochauflösenden QR‑Code für den Druck?**  
A: Setzen Sie die Eigenschaft `setResolutionDpi` im `BarcodeGenerator`, bevor Sie `generateBarCodeImage()` aufrufen, und speichern Sie das Ergebnis in einem verlustfreien Format wie PNG.

**Q: Was soll ich tun, wenn das kombinierte Bild abgeschnitten erscheint?**  
A: Stellen Sie sicher, dass die Berechnungen für `offset` und die Leinwandgröße alle Barcode‑Höhen korrekt berücksichtigen; das Erhöhen der Leinwandhöhe oder das Verringern einzelner Barcode‑Größen behebt die meisten Abschneideprobleme.

## Verwandte Artikel

- [Wie man Barcode‑Bild in Java erstellt – Rand mit Aspose hinzufügen](/barcode/java/image-manipulation/adding-borders-barcode-image/)
- [Wie man Barcode in Java generiert: In Streams speichern mit Aspose.BarCode](/barcode/java/advanced-settings-and-optimization/saving-barcode-image-streams/)
- [Wie man Barcode in Java generiert und Barcode mit Aspose druckt](/barcode/java/barcode-rendering-techniques/rendering-barcode-printer/)

**Zuletzt aktualisiert:** 2026-12-19  
**Getestet mit:** Aspose.BarCode for Java 24.11  
**Autor:** Aspose

```java
File outputfile = new File(dataDir + "output.png");
ImageIO.write(resultBitmap, "png", outputfile);
```

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}