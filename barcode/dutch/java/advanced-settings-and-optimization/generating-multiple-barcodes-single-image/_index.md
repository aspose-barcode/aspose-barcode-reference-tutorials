---
date: 2026-12-19
description: Leer hoe u QR code java kunt maken en meerdere barcodes op één afbeelding
  kunt genereren met Aspose.BarCode for Java. Inclusief installatie, code en probleemoplossing.
images:
- /java/advanced-settings-and-optimization/generating-multiple-barcodes-single-image/og-image.png
keywords:
- create qr code java
- java barcode library
- generate multiple barcodes
- aspose trial license
- how to create qr
lastmod: 2026-12-19
linktitle: Meerdere barcodes op één afbeelding genereren
og_description: Maak QR code java en combineer verschillende barcode‑typen in één
  afbeelding met Aspose.BarCode for Java. Deze stapsgewijze gids toont code‑fragmenten,
  configuratietips en advies voor probleemoplossing voor betrouwbare barcode‑generatie.
og_image_alt: Screenshot of a Java application generating a QR code and other barcodes
  on one combined image
og_title: QR code java maken – meerdere barcodes op afbeelding genereren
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
title: QR code java maken – genereer meerdere barcodes op één afbeelding
url: /nl/java/advanced-settings-and-optimization/generating-multiple-barcodes-single-image/
weight: 19
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Maak QR-code java – genereer meerdere barcodes op één afbeelding

## Inleiding

In deze tutorial leer je **hoe je QR-code java maakt** en verschillende barcode‑typen samenvoegt op één canvas met behulp van **Aspose.BarCode for Java**. Of je nu een compact QR‑label, een productbarcode of een mix van 2‑D‑ en lineaire symbologieën nodig hebt, deze gids leidt je stap voor stap—van projectconfiguratie tot het opslaan van de uiteindelijke gecombineerde afbeelding—zodat je direct barcode‑generatie in je Java‑applicaties kunt integreren. De aanpak werkt op Java 8 en hoger, en dezelfde code kan hergebruikt worden in desktop‑, server‑ of Android‑omgevingen.

## Snelle antwoorden
- **Welke bibliotheek moet ik gebruiken?** Aspose.BarCode for Java provides the most complete set of symbologies.  
- **Kan ik verschillende barcode‑typen samen genereren?** Yes, you can mix CODE_39, QR, AZTEC, and more on a single canvas.  
- **Heb ik een licentie nodig voor ontwikkeling?** A free trial works for testing; a commercial license is required for production.  
- **Welke Java‑versie wordt ondersteund?** Java 8 and newer are fully compatible.  
- **Is het uitvoerformaat configureerbaar?** You can export the combined image as PNG, JPEG, BMP, or TIFF.

## Wat is create QR code java?

`create QR code java` is the process of converting a text string into a two‑dimensional matrix that smartphones or barcode scanners can read. In Java, this matrix is rendered as an image file that can be displayed, printed, or embedded in other documents. Aspose.BarCode for Java handles the encoding, error‑correction level, and pixel rendering, so you do not need to manage low‑level image manipulation yourself.

## Waarom Aspose.BarCode Java gebruiken voor generate barcodes java?

Aspose.BarCode supports over 50 symbologies—including QR, Data Matrix, Code 128, AZTEC, and traditional linear codes—making it a versatile Java barcode library. It renders anti‑aliased images up to 1200 dpi and can generate raster files up to 2000 × 2000 pixels. The pure‑Java API runs on any JVM, from on‑premise servers to cloud containers.

Additional benefits include high‑resolution output, extensive customization options, and a straightforward API that works across all major platforms.

## Prerequisites

Before you begin, make sure you have:

- A solid grasp of Java fundamentals.  
- JDK 8 or newer installed and configured in your `PATH`.  
- The Aspose.BarCode for Java JAR (download from the official Aspose.BarCode for Java download page).  
- An IDE such as IntelliJ IDEA or Eclipse for editing and running the sample.  
- (Optional) A trial license file if you want to evaluate the full feature set without restrictions.

## Import namespaces

Import statements bring Aspose.BarCode classes into scope, allowing you to reference them without fully‑qualified names.  

- `BarcodeGenerator` is the core class that creates barcode images from data strings.  
- `EncodeTypes` is an enum that specifies which barcode symbology to generate.  
- `BarCodeImageFormat` defines the output image format for the generated barcode.

## Step 1: set the resource directory

The **resource directory** is the folder on your file system where all generated barcode images will be written. Defining it once keeps your project organized and makes it easy to clean up old files.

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

## Step 2: create a collection of barcodes

A `HashMap<String, EncodeTypes>` stores each barcode’s data string together with the symbology you want to use. `HashMap` is a Java collection that maps keys to values. This collection drives the generation loop that follows.

```java
// The path to the resource directory.
String dataDir = Utils.getDataDir(GenerateMultipleBarcodesOnASingleImage.class)
        + "BarcodeReader/advanced_features/";
```

## Step 3: generate barcode images

The generation loop iterates over the `HashMap`, creates a `BarcodeGenerator` for each entry, and calls `generateBarCodeImage()` to obtain a `BufferedImage`.  

`BarcodeGenerator` is the core class in Aspose.BarCode for Java that creates barcode images from data strings.  

`BufferedImage` is a Java class representing an image in memory, which you can later draw onto another canvas. All images are added to an `ArrayList<BufferedImage>` for later compositing. `ArrayList` is a resizable list implementation in Java.

```java
HashMap<String, EncodeTypes> collection = new HashMap<>();
collection.put("ONE123", EncodeTypes.CODE_39_STANDARD);
collection.put("Process Collection", EncodeTypes.DATA_MATRIX);
collection.put("Dictionary Collection", EncodeTypes.QR);
collection.put("X06712AT", EncodeTypes.CODE_128);
collection.put("979026000043", EncodeTypes.EAN_13);
collection.put("Aztec BarCode", EncodeTypes.AZTEC);
```

## Step 4: create a combined image

First, the algorithm calculates the **maximum width** among all barcode images and the **total height** required to stack them vertically with optional spacing. Then it creates a `BufferedImage` of that size and draws each barcode onto the canvas using a `Graphics2D` object.  

`Graphics2D` is a Java class that provides 2D rendering capabilities for drawing shapes and images. By reusing a single `Graphics2D` instance you minimise object allocation overhead and improve performance when processing dozens of barcodes.

```java
ArrayList<BufferedImage> images = new ArrayList<>();
for (Object key : collection.keySet()) {
    BarcodeGenerator bb = new BarcodeGenerator((BaseEncodeType) collection.get(key));
    bb.setCodeText((String) key);
    images.add(bb.generateBarCodeImage());
}
```

## Step 5: save the result

Finally, the composite image is written to disk with `ImageIO.write`, using the format you specified (PNG, JPEG, BMP, or TIFF). `ImageIO.write` writes a `BufferedImage` to a file in the chosen format. The file path is relative to the resource directory defined earlier, making it easy to locate the output from your development environment.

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

## Common use cases for generating multiple barcodes

- **Packaging labels** – combine product, batch, and shipping codes on a single label to reduce printing costs.  
- **Event tickets** – embed QR, Data Matrix, and Code 128 identifiers for different scanning stations at a venue.  
- **Inventory management** – display SKU, RFID tag data, and serial numbers together for quick audit and traceability.  
- **Retail price tags** – show a UPC barcode alongside a QR code that links to online product details, all on one printable sheet.

## Troubleshooting & tips

- **Image size issues** – adjust the `offset` variable to increase or decrease spacing between barcodes.  
- **Unsupported symbology** – verify that your Aspose.BarCode version supports the desired barcode type; newer releases add additional 2‑D codes.  
- **Performance** – reuse a single `Graphics2D` object when generating many images in a loop to minimise object allocation overhead.  
- **Memory consumption** – for very large batches, consider writing each barcode to a temporary file and compositing using streaming APIs to avoid keeping all `BufferedImage` objects in memory at once.

## Frequently asked questions

**Q: Can I customize the appearance of individual barcodes in the generated image?**  
A: Yes. Use the `BarcodeGenerator` properties such as `setBarColor`, `setBackgroundColor`, and `setXDimension` to style each barcode independently before adding it to the canvas.

**Q: Is Aspose.BarCode compatible with different barcode symbologies?**  
A: Absolutely. The library supports 50+ symbologies, including CODE_39, DATA_MATRIX, QR, CODE_128, EAN_13, and AZTEC, as demonstrated in this tutorial.

**Q: How do I integrate Aspose.BarCode into my Java project?**  
A: Download the JAR from the Aspose.BarCode for Java library download page, add it to your project’s classpath, and import the required namespaces as shown in the “Import namespaces” section.

**Q: Can I use Aspose.BarCode for commercial applications?**  
A: Yes. Purchase a license from the Aspose.BarCode license purchase page to remove trial limitations and obtain full production support.

**Q: Are there trial options available for Aspose.BarCode?**  
A: Certainly. A free trial license is available from the Aspose.BarCode free trial download page, giving you full API access for evaluation.

**Q: How do I generate a high‑resolution QR code for printing?**  
A: Set the `setResolutionDpi` property on the `BarcodeGenerator` before calling `generateBarCodeImage()`, then save the result in a lossless format such as PNG.

**Q: What should I do if the combined image appears truncated?**  
A: Verify that the `offset` and canvas size calculations correctly account for all barcode heights; increasing the canvas height or reducing individual barcode sizes resolves most truncation issues.

## Related articles

- [Hoe barcode‑afbeelding maken in Java – Rand toevoegen met Aspose](/barcode/java/image-manipulation/adding-borders-barcode-image/)
- [Hoe barcode genereren in Java: opslaan naar streams met Aspose.BarCode](/barcode/java/advanced-settings-and-optimization/saving-barcode-image-streams/)
- [Hoe barcode genereren in Java en barcode afdrukken met Aspose](/barcode/java/barcode-rendering-techniques/rendering-barcode-printer/)

**Laatst bijgewerkt:** 2026-12-19  
**Getest met:** Aspose.BarCode for Java 24.11  
**Auteur:** Aspose

```java
File outputfile = new File(dataDir + "output.png");
ImageIO.write(resultBitmap, "png", outputfile);
```

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}