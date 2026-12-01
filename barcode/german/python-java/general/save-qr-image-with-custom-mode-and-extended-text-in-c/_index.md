---
category: general
date: 2026-11-30
description: QR‑Bild in C# speichern, indem der QR‑Modus festgelegt, der Barcode angepasst
  und ein erweiterter QR‑Code mit UTF‑8‑Text erstellt wird.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- save QR image
- how set QR mode
- how customize QR
- create extended QR code
- how to add UTF8
language: de
lastmod: 2026-11-30
og_description: QR-Bild in C# speichern, indem der QR‑Modus eingestellt, der Barcode
  angepasst und UTF‑8‑Text hinzugefügt wird, um einen erweiterten QR‑Code zu erstellen.
og_image_alt: Screenshot showing a saved QR image generated with custom mode and extended
  text
og_title: QR-Bild mit benutzerdefiniertem Modus in C# speichern
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Save QR image in C# by setting QR mode, customizing the barcode, and
    creating an extended QR code with UTF‑8 text.
  headline: Save QR image with custom mode and extended text in C#
  type: TechArticle
- description: Save QR image in C# by setting QR mode, customizing the barcode, and
    creating an extended QR code with UTF‑8 text.
  name: Save QR image with custom mode and extended text in C#
  steps:
  - name: Prerequisites
    text: '- .NET 6.0 or later (the sample targets .NET 6) - Aspose.BarCode for .NET
      NuGet package (`Install-Package Aspose.BarCode`) - An IDE or editor of your
      choice (Visual Studio, VS Code, Rider, etc.)'
  - name: Full source code
    text: '```csharp using System; using Aspose.BarCode.Generation; using Aspose.BarCode.Encoding;'
  - name: How to set QR mode for extended codetext
    text: 'The QR specification defines several encoding modes (Numeric, Alphanumeric,
      Byte, Kanji). When you need to mix character sets, you must enable the **ExtendedCodetext**
      mode:'
  - name: How to customize QR appearance
    text: 'Customizing a QR code is more than just changing its size. You can control:'
  - name: Create extended QR code with multiple encodings
    text: 'The `QrExtCodetextBuilder` abstracts the low‑level ECI syntax. Each call
      to `AddECICodetext` creates a segment:'
  - name: How to add UTF‑8 text to a QR code
    text: 'Adding UTF‑8 is a single line:'
  - name: Verify that the image was saved
    text: 'After running the program, you should see a file named `QrEncodeModeExtendedCodetext.png`
      in the execution directory. Opening the file reveals a QR symbol with three
      distinct text blocks encoded inside it. Scanning the code with a modern QR reader
      displays:'
  type: HowTo
tags:
- QR code
- C#
- Aspose.BarCode
- barcode generation
title: QR-Bild mit benutzerdefiniertem Modus und erweitertem Text in C# speichern
url: /de/python-java/general/save-qr-image-with-custom-mode-and-extended-text-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# QR‑Bild mit benutzerdefiniertem Modus und erweitertem Text in C# speichern

Wenn Sie **QR‑Bild speichern** möchten und dabei den Codierungsmodus steuern wollen, zeigt Ihnen diese Anleitung genau, wie das geht. Sie lernen, wie Sie den QR‑Modus festlegen, das Aussehen des Barcodes anpassen und einen erweiterten QR‑Code erstellen, der mehrere Zeichensätze – einschließlich UTF‑8‑Text – kombiniert.

Das Erzeugen eines QR‑Codes, der verschiedene Codierungen enthält, ist nützlich, wenn Sie mehrsprachige Daten in einem einzigen Symbol einbetten möchten. Das nachfolgende Beispiel verwendet die Aspose.BarCode for .NET‑Bibliothek, die Konzepte gelten jedoch für jede QR‑Generierungs‑API, die erweiterten Codetext unterstützt.

## QR‑Bild speichern – Schritt‑für‑Schritt‑Anleitung

Die folgenden Abschnitte führen Sie durch jede erforderliche Aktion. Jeder Code‑Snippet ist vollständig und sofort ausführbar.

### Voraussetzungen

- .NET 6.0 oder höher (das Beispiel zielt auf .NET 6 ab)
- Aspose.BarCode for .NET NuGet‑Paket (`Install-Package Aspose.BarCode`)
- Eine IDE oder ein Editor Ihrer Wahl (Visual Studio, VS Code, Rider usw.)

### Vollständiger Quellcode

```csharp
using System;
using Aspose.BarCode.Generation;
using Aspose.BarCode.Encoding;

namespace QRCodeDemo
{
    class Program
    {
        static void Main()
        {
            // Step 1: Build an extended codetext that mixes several encodings
            QrExtCodetextBuilder qrBuilder = new QrExtCodetextBuilder();

            // Add an ECI segment for Windows‑1251 (Cyrillic) text
            qrBuilder.AddECICodetext(ECIEncodings.Win1251, "Aspose");

            // Add an ECI segment for UTF‑8 text – this answers the “how to add UTF8” question
            qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");

            // Add an ECI segment for UTF‑16BE text
            qrBuilder.AddECICodetext(ECIEncodings.UTF16BE, "を行く");

            // Append plain (non‑ECI) text at the end of the QR code
            qrBuilder.AddPlainCodetext("!!!");

            // Step 2: Create a QR barcode generator using the extended codetext
            BarcodeGenerator generator = new BarcodeGenerator(
                EncodeTypes.QR,
                qrBuilder.GetExtendedCodetext()
            );

            // Step 3: Configure the QR mode – this shows “how set QR mode”
            generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ExtendedCodetext;

            // Step 4: Customize visual appearance – this demonstrates “how customize QR”
            generator.Parameters.Barcode.XDimension.Pixels = 4; // size of a single module
            generator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "ExtendedCodetext mode";

            // Step 5: Save the generated QR code image – the core “save QR image” operation
            string outputPath = "QrEncodeModeExtendedCodetext.png";
            generator.Save(outputPath, BarCodeImageFormat.Png);

            Console.WriteLine($"QR code saved to {outputPath}");
        }
    }
}
```

**Was das Programm macht**

1. **Erstellt einen Builder für erweiterten QR‑Codetext** – der `QrExtCodetextBuilder` ermöglicht das Verketten mehrerer ECI‑Segmente (Extended Channel Interpretations).
2. **Fügt ECIs** für Windows‑1251, UTF‑8 und UTF‑16BE hinzu und zeigt damit exakt **wie UTF8‑Text** neben anderen Codierungen eingefügt wird.
3. **Hängt Klartext** (`"!!!"`) an, der keinen ECI‑Marker benötigt.
4. **Instanziiert `BarcodeGenerator`** mit `EncodeTypes.QR` und dem kombinierten Codetext.
5. **Setzt den QR‑Codierungsmodus** auf `ExtendedCodetext` und beantwortet damit **wie QR‑Modus gesetzt wird**.
6. **Passt den Barcode an** – Pixelgröße und menschenlesbarer Anzeigetext illustrieren **wie QR angepasst wird**.
7. **Speichert das QR‑Bild** als PNG‑Datei und erfüllt damit das Hauptziel **QR‑Bild speichern**.

### Wie man den QR‑Modus für erweiterten Codetext festlegt

Die QR‑Spezifikation definiert mehrere Codierungsmodi (Numeric, Alphanumeric, Byte, Kanji). Wenn Sie Zeichensätze mischen müssen, aktivieren Sie den **ExtendedCodetext**‑Modus:

```csharp
generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ExtendedCodetext;
```

Durch das Setzen dieser Eigenschaft wird dem Generator mitgeteilt, die von `QrExtCodetextBuilder` hinzugefügten ECI‑Marker zu berücksichtigen. Ohne diesen Modus würde die Bibliothek die gesamte Zeichenkette als eine einzige Byte‑Sequenz behandeln und das beabsichtigte mehrsprachige Layout verlieren.

### Wie man das Aussehen des QR‑Codes anpasst

Die Anpassung eines QR‑Codes geht über die reine Größenänderung hinaus. Sie können steuern:

| Eigenschaft                              | Wirkung |
|------------------------------------------|---------|
| `XDimension.Pixels`                      | Breite eines einzelnen QR‑Moduls (Pixel) |
| `CodeTextParameters.TwoDDisplayText`    | Text, der unter dem QR‑Symbol angezeigt wird |
| `BarCodeColor` (optional)                | Vordergrundfarbe der Balken |
| `BackgroundColor` (optional)             | Hintergrundfarbe |

Beispiel aus dem Code:

```csharp
generator.Parameters.Barcode.XDimension.Pixels = 4;
generator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "ExtendedCodetext mode";
```

Diese Einstellungen erzeugen einen QR‑Code, der sowohl scanbar als auch optisch an Ihre Benutzeroberfläche angepasst ist.

### Erstellen eines erweiterten QR‑Codes mit mehreren Codierungen

Der `QrExtCodetextBuilder` abstrahiert die Low‑Level‑ECI‑Syntax. Jeder Aufruf von `AddECICodetext` erzeugt ein Segment:

```csharp
qrBuilder.AddECICodetext(ECIEncodings.Win1251, "Aspose");
qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");
qrBuilder.AddECICodetext(ECIEncodings.UTF16BE, "を行く");
```

- **Win1251** – nützlich für kyrillische Schriften.
- **UTF‑8** – deckt die meisten modernen Sprachen ab, weshalb häufig nach **wie UTF8 hinzugefügt wird** gefragt wird.
- **UTF‑16BE** – erforderlich für bestimmte ostasiatische Zeichen.

Wenn `GetExtendedCodetext()` aufgerufen wird, liefert der Builder einen einzelnen String, der die passenden ECI‑Marker enthält. Der QR‑Generator bettet dann jedes Segment exakt so ein, wie Sie es definiert haben.

### Wie man UTF‑8‑Text zu einem QR‑Code hinzufügt

UTF‑8 wird mit einer einzigen Zeile hinzugefügt:

```csharp
qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");
```

Da der QR‑Generator bereits im **ExtendedCodetext**‑Modus arbeitet, wird das UTF‑8‑Segment mit dem korrekten ECI‑Identifier (26) codiert. Das stellt sicher, dass Scanner, die ECIs verstehen, den Text korrekt dekodieren.

### Überprüfen, ob das Bild gespeichert wurde

Nach dem Ausführen des Programms sollten Sie eine Datei namens `QrEncodeModeExtendedCodetext.png` im Ausführungsverzeichnis sehen. Öffnet man die Datei, erscheint ein QR‑Symbol mit drei unterschiedlichen Textblöcken, die darin codiert sind. Scannt man den Code mit einem modernen QR‑Reader, wird angezeigt:

```
Aspose
常に先
を行く!!!
```

Fehlt die Datei, prüfen Sie, ob die Anwendung Schreibrechte für das Zielverzeichnis hat.

## Häufige Stolperfallen und Profi‑Tipps

- **Vergessen Sie nicht, `QrEncodeMode` zu setzen** – ohne diese Einstellung werden die ECI‑Marker ignoriert und der QR wird zu einem reinen Byte‑Stream.
- **Pixelgröße ist entscheidend** – ein Wert unter 2 px kann das Symbol auf niedrigauflösenden Displays unlesbar machen.
- **UTF‑8 vs. UTF‑16** – wählen Sie UTF‑8, es sei denn, Sie haben einen konkreten Bedarf für UTF‑16, da UTF‑8 ein kleineres QR‑Symbol erzeugt.
- **Testen** – prüfen Sie den erzeugten QR‑Code stets mit mindestens zwei verschiedenen Scanner‑Apps (z. B. Android‑Kamera, ZXing), um sicherzustellen, dass alle ECI‑Segmente korrekt interpretiert werden.

## Fazit

Sie wissen jetzt, wie Sie **QR‑Bild speichern** können, während Sie den QR‑Modus steuern, visuelle Eigenschaften anpassen und einen **erweiterten QR‑Code** bauen, der mehrere Zeichenkodierungen kombiniert – einschließlich **wie UTF8‑Text** hinzugefügt wird. Das vollständige Beispiel demonstriert jeden Schritt vom Aufbau des erweiterten Codetextes bis zum Persistieren der finalen PNG‑Datei.

Ab hier können Sie weiter erkunden:

- Hinzufügen von Fehlerkorrektur‑Leveln (`generator.Parameters.Barcode.QR.ErrorLevel`)
- Einbetten von Logos oder Bildern in das QR‑Symbol
- Generieren anderer 2‑D‑Barcodes (DataMatrix, Aztec) mit ähnlichen erweiterten Text‑Techniken

Experimentieren Sie gern mit verschiedenen ECIs, Modulgrößen und Farben, um das Branding Ihrer Anwendung zu treffen. Viel Spaß beim Coden!

## Was sollten Sie als Nächstes lernen?

Die folgenden Tutorials behandeln eng verwandte Themen, die auf den in diesem Leitfaden gezeigten Techniken aufbauen. Jede Ressource enthält vollständige, funktionierende Code‑Beispiele mit Schritt‑für‑Schritt‑Erklärungen, damit Sie weitere API‑Funktionen meistern und alternative Implementierungsansätze in Ihren Projekten erkunden können.

- [How to save barcode as an image – complete C# guide](/barcode/english/net/compact-pdf417-encoding/how-to-save-barcode-as-an-image-complete-c-guide/)
- [Create barcode image and save PNG format in C# with Aspose.BarCode](/barcode/english/net/one-dimensional-barcode-types/create-barcode-image-and-save-png-format-in-c/)
- [How to Generate QR Code Image in Python with Aspose.Barcode – Full Guide](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}