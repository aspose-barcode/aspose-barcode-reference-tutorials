---
category: general
date: 2026-11-30
description: QR‑Barcode in C# erstellen und als PNG‑Bild speichern. Erfahren Sie,
  wie Sie QR generieren, Micro‑QR generieren und ein QR‑Bild mit Aspose.BarCode erstellen.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create QR barcode
- how to generate QR
- generate micro QR
- create QR image
language: de
lastmod: 2026-11-30
og_description: Erstelle einen QR‑Barcode in C# und speichere ihn als PNG‑Bild. Befolge
  diese Schritt‑für‑Schritt‑Anleitung, um zu lernen, wie man QR generiert, Micro‑QR
  erzeugt und ein QR‑Bild erstellt.
og_image_alt: Screenshot of a generated QR barcode saved as a PNG file
og_title: Wie man einen QR-Code erstellt und als PNG‑Bild exportiert
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Create QR barcode in C# and save it as a PNG image. Learn how to generate
    QR, generate micro QR, and create QR image with Aspose.BarCode.
  headline: How to create QR barcode and export it as a PNG image
  type: TechArticle
- description: Create QR barcode in C# and save it as a PNG image. Learn how to generate
    QR, generate micro QR, and create QR image with Aspose.BarCode.
  name: How to create QR barcode and export it as a PNG image
  steps:
  - name: '**Validate input length** before assigning it to the generator. If the
      string exceeds the capacity of the chosen version, the library throws an exception.'
    text: '**Validate input length** before assigning it to the generator. If the
      string exceeds the capacity of the chosen version, the library throws an exception.'
  - name: '**Wrap the generation in a `try/catch` block** to surface meaningful errors
      (e.g., out‑of‑memory, invalid path).'
    text: '**Wrap the generation in a `try/catch` block** to surface meaningful errors
      (e.g., out‑of‑memory, invalid path).'
  - name: '**Cache the generator** if you need to produce many QR codes with the same
      settings; only the payload string needs to change.'
    text: '**Cache the generator** if you need to produce many QR codes with the same
      settings; only the payload string needs to change.'
  - name: '**Dispose of the generator** when done (it implements `IDisposable`) to
      free native resources:'
    text: '**Dispose of the generator** when done (it implements `IDisposable`) to
      free native resources:'
  type: HowTo
tags:
- QR code
- C#
- Aspose.BarCode
- barcode generation
title: Wie man einen QR‑Code erstellt und als PNG‑Bild exportiert
url: /de/python-java/general/how-to-create-qr-barcode-and-export-it-as-a-png-image/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Wie man einen QR-Barcode erstellt und als PNG-Bild exportiert

Wenn Sie einen **QR-Barcode** in einer .NET-Anwendung **erstellen** müssen, zeigt Ihnen diese Anleitung genau **wie man QR**-Codes generiert, eine **Micro QR**-Version konfiguriert und **QR‑Bild**‑Dateien erstellt, die in Berichten, mobilen Apps oder gedruckten Materialien verwendet werden können. Die Lösung funktioniert mit dem neuesten Aspose.BarCode für .NET (v23.9) und erfordert nur wenige Zeilen C#‑Code.

Sie schließen dieses Tutorial mit einer einsatzbereiten PNG‑Datei ab, die einen Micro QR (M4) enthält, der den Text „ASPOSE“ codiert. Der gleiche Ansatz funktioniert für jede Zeichenkette, jede QR‑Version und jedes unterstützte Bildformat.

## Voraussetzungen

| Anforderung | Grund |
|-------------|-------|
| .NET 6.0 SDK oder neuer | Stellt die Laufzeit für C#‑Projekte bereit. |
| Visual Studio 2022 (oder jede IDE, die .NET unterstützt) | Erleichtert die Projekterstellung und das Debugging. |
| Aspose.BarCode für .NET NuGet-Paket | Stellt die `BarcodeGenerator`‑Klasse bereit, die im Beispiel verwendet wird. |
| Schreibberechtigung für den Zielordner | Erforderlich, damit `qrGenerator.Save(...)` erfolgreich ist. |

Sie können das NuGet‑Paket mit dem folgenden CLI‑Befehl hinzufügen:

```bash
dotnet add package Aspose.BarCode
```

> **Profi‑Tipp:** Wenn Sie in einer CI/CD‑Pipeline arbeiten, fixieren Sie die Paketversion, um unerwartete Breaking Changes zu vermeiden.

## Schritt 1: Initialisieren des QR‑Barcode‑Generators

Die erste Zeile erstellt eine `BarcodeGenerator`‑Instanz, die weiß, dass sie einen QR‑Code (`EncodeTypes.QR`) erzeugen muss und dass die zu codierende Nutzlast die Zeichenkette `"ASPOSE"` ist.

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

// Step 1 – create the QR barcode generator with the desired text
BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, "ASPOSE");
```

**Warum das wichtig ist:**  
`EncodeTypes.QR` weist die Bibliothek an, die QR‑Symbologie zu verwenden. Wenn Sie dieses Argument weglassen, würde der Generator auf den Standard (Code128) zurückgreifen, und das resultierende Bild wäre nicht als QR‑Code scanbar.

## Schritt 2: Definieren der Modulgröße (Pixel‑Dimension)

Ein QR‑Code besteht aus quadratischen Modulen. Die Eigenschaft `XDimension` steuert, wie viele Pixel jedes Modul einnimmt. Wird sie auf `4` gesetzt, ergibt das ein 4 × 4‑Pixel‑Modul, das die Lesbarkeit auf dem Bildschirm und die Dateigröße ausbalanciert.

```csharp
// Step 2 – adjust the size of each QR module (pixel dimension)
qrGenerator.Parameters.Barcode.XDimension.Pixels = 4;
```

**Warum das wichtig ist:**  
Ist die Modulgröße zu klein (z. B. 1 Pixel), kann der Code auf niedrigauflösenden Anzeigen unlesbar werden. Umgekehrt vergrößert ein sehr großes Modul (z. B. 10 Pixel) die Bildgröße, ohne praktischen Nutzen zu bringen.

## Schritt 3: Wählen Sie die benötigte Micro‑QR‑Version

Micro‑QR‑Codes gibt es in vier Versionen (M1‑M4). Version M4 kann bis zu 35 numerische Zeichen oder 21 alphanumerische Zeichen speichern und ist damit ideal für kurze Kennungen. Die folgende Zeile zwingt den Generator, **Micro‑QR‑Version M4** zu verwenden.

```csharp
// Step 3 – select the specific Micro QR version (M4) to control data capacity
qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.VersionM4;
```

**Warum das wichtig ist:**  
Ohne die explizite Angabe der Version wählt die Bibliothek die kleinste Version, die in die Daten passt. Für deterministische Layouts – insbesondere wenn Sie eine bekannte Modulanzahl für die Ausrichtung mit anderen Grafiken benötigen – garantiert die Angabe von `VersionM4` jedes Mal dieselben Abmessungen.

## Schritt 4: Speichern des Barcodes als PNG‑Bild

Der letzte Schritt schreibt den erzeugten QR‑Code auf die Festplatte. PNG ist verlustfrei und bewahrt die scharfen Kanten, die für zuverlässiges Scannen erforderlich sind.

```csharp
// Step 4 – save the generated QR code as a PNG image
qrGenerator.Save("YOUR_DIRECTORY/QRVersionM4.png", BarCodeImageFormat.Png);
```

> **Wichtig:** Ersetzen Sie `YOUR_DIRECTORY` durch einen absoluten oder relativen Pfad, der auf dem Rechner, auf dem der Code ausgeführt wird, existiert. Die Methode `Save` wirft eine `DirectoryNotFoundException`, wenn der Ordner nicht existiert.

### Erwartete Ausgabe

Nachdem das Programm ausgeführt wurde, finden Sie eine Datei namens **QRVersionM4.png** im Zielordner. Öffnet man sie in einem Bildbetrachter, wird ein sauberer Micro‑QR (M4) angezeigt, der das Wort „ASPOSE“ codiert. Das Scannen des Bildes mit einem Smartphone‑QR‑Reader liefert denselben Text.

![QR‑Code, der von Aspose.BarCode erzeugt wurde und den Text „ASPOSE“ zeigt. Das Bild ist als PNG‑Datei gespeichert.](/images/qr-version-m4.png){: .center width="250"}

*Bild‑Alt‑Text (für SEO & Barrierefreiheit):* **QR‑Barcode, der mit Aspose.BarCode erzeugt wurde und zeigt, wie man einen QR‑Barcode erstellt und als PNG‑Bild speichert**.

## Vollständiges, ausführbares Beispiel

Unten finden Sie eine eigenständige Konsolenanwendung, die alle vier Schritte kombiniert. Kopieren Sie den Code in eine neue `Program.cs`‑Datei, stellen Sie die NuGet‑Pakete wieder her und führen Sie sie aus.

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

namespace QrBarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // 1️⃣ Create the QR barcode generator with the desired text
            BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, "ASPOSE");

            // 2️⃣ Adjust the size of each QR module (pixel dimension)
            qrGenerator.Parameters.Barcode.XDimension.Pixels = 4;

            // 3️⃣ Select the specific Micro QR version (M4) to control data capacity
            qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.VersionM4;

            // 4️⃣ Save the generated QR code as a PNG image
            string outputPath = "QRVersionM4.png";
            qrGenerator.Save(outputPath, BarCodeImageFormat.Png);

            Console.WriteLine($"QR barcode saved to {outputPath}");
        }
    }
}
```

**Erklärung des vollständigen Beispiels**

* Die `using`‑Anweisungen importieren den Aspose.BarCode‑Namensraum.
* Alle Konfiguration erfolgt über die Eigenschaft `Parameters`, die barcode‑spezifische Einstellungen gruppiert.
* Die Methode `Save` erhält zwei Argumente: den Dateinamen (inklusive Pfad) und das gewünschte Bildformat (`BarCodeImageFormat.Png`).

Running the program prints:

```
QR barcode saved to QRVersionM4.png
```

und erstellt die Bilddatei im selben Ordner wie die ausführbare Datei.

## Umgang mit gängigen Variationen

| Situation | Was zu ändern ist | Grund |
|-----------|-------------------|-------|
| **Andere Nutzlast** | Ersetzen Sie `"ASPOSE"` durch eine beliebige UTF‑8‑Zeichenkette (z. B. `"https://example.com"`). | QR‑Codes können URLs, Kontaktinformationen oder beliebigen kurzen Text codieren. |
| **Größere QR‑Version** | Setzen Sie `qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.Version7;` (oder eine andere Nicht‑Micro‑Version). | Erforderlich, wenn die Daten die Kapazität von Micro QR überschreiten. |
| **Höhere Auflösung** | Erhöhen Sie `XDimension.Pixels` auf `6` oder `8`. | Nützlich für den Druck auf großen Flächen, bei denen jedes Modul deutlich sichtbar sein muss. |
| **Anderes Bildformat** | Verwenden Sie `BarCodeImageFormat.Jpeg` oder `BarCodeImageFormat.Bmp`. | JPEG reduziert die Dateigröße für die Web‑Nutzung, BMP kann von Altsystemen benötigt werden. |
| **Transparenter Hintergrund** | Setzen Sie `qrGenerator.Parameters.Barcode.BackgroundColor = Color.Transparent;`. | Ermöglicht das Platzieren des QR‑Codes über farbigen UI‑Elementen ohne weißen Kasten. |

### Randfall‑Überlegungen

* **Verzeichnisberechtigungen:** Wenn die Anwendung unter einem eingeschränkten Dienstkonto läuft, stellen Sie sicher, dass der Zielordner Schreibzugriff gewährt.
* **Unicode‑Zeichen:** Aspose.BarCode unterstützt UTF‑8, aber einige ältere Scanner können bestimmte Skripte nicht verarbeiten. Testen Sie mit der vorgesehenen Scanner‑Hardware.
* **Automatische Versionsauswahl:** Wenn Sie die Einstellung `QrVersion` weglassen, wählt die Bibliothek die kleinste passende Version. Das ist praktisch für dynamische Daten, führt jedoch zu einer unvorhersehbaren Bildgröße.

## Best Practices für Produktionscode

1. **Eingabelänge validieren** bevor Sie sie dem Generator zuweisen. Überschreitet die Zeichenkette die Kapazität der gewählten Version, wirft die Bibliothek eine Ausnahme.
2. **Den Vorgang in einem `try/catch`‑Block einbetten**, um aussagekräftige Fehlermeldungen (z. B. Out‑of‑Memory, ungültiger Pfad) zu erhalten.
3. **Den Generator cachen**, wenn Sie viele QR‑Codes mit denselben Einstellungen erzeugen müssen; nur die Nutzlast‑Zeichenkette muss geändert werden.
4. **Den Generator freigeben**, wenn er nicht mehr benötigt wird (er implementiert `IDisposable`), um native Ressourcen freizugeben:

   ```csharp
   using (BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, data))
   {
       // configuration and Save calls
   }
   ```

## Fazit

Sie wissen jetzt, wie man **QR‑Barcode** erstellt, seine Größe steuert, eine **Micro‑QR**‑Version auswählt und **QR‑Bild**‑Dateien in C# erzeugt. Durch Befolgen der vier Schritte – Initialisierung, Modulgröße, Versionsauswahl und Speichern – können Sie QR‑Codes überall einbetten, wo Ihre Anwendung sie benötigt, von E‑Mail‑Anhängen bis zu Bildschirmeinblendungen.

Als Nächstes können Sie verwandte Themen erkunden, wie **wie man QR**‑Codes mit unterschiedlichen Fehlerkorrektur‑Stufen generiert, Logos in QR‑Symbole einbettet oder QR‑Bilder stapelweise aus einer CSV‑Liste erzeugt. Jeder dieser Punkte baut auf den hier behandelten Grundlagen auf und kann mit derselben Aspose.BarCode‑API implementiert werden.

Experimentieren Sie gern mit größeren Modulen, alternativen Formaten oder dynamischen Datenquellen. Wenn Sie Fragen haben, bieten die Aspose.BarCode‑Dokumentation und die Community‑Foren detaillierte Beispiele und Tipps zur Fehlersuche. Viel Spaß beim Coden!

## Was sollten Sie als Nächstes lernen?

Die folgenden Tutorials behandeln eng verwandte Themen, die auf den in diesem Leitfaden gezeigten Techniken aufbauen. Jede Ressource enthält vollständige funktionierende Code‑Beispiele mit Schritt‑für‑Schritt‑Erklärungen, um Ihnen zu helfen, zusätzliche API‑Funktionen zu meistern und alternative Implementierungsansätze in Ihren eigenen Projekten zu erkunden.

- [Wie man ein Barcode‑Bild mit Aspose.Barcode erstellt – Schritt‑für‑Schritt‑Anleitung](/barcode/english/python-java/general/how-to-create-barcode-image-with-aspose-barcode-step-by-step/)
- [Barcode‑Bild erstellen und im PNG‑Format in C# mit Aspose.BarCode speichern](/barcode/english/net/one-dimensional-barcode-types/create-barcode-image-and-save-png-format-in-c/)
- [Wie man einen Micro‑PDF417‑Barcode erstellt und PNG in C# generiert](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-and-generate-png-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}