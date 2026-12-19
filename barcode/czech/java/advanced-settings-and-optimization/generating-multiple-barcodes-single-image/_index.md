---
date: 2026-12-19
description: Naučte se, jak vytvořit QR code java a generovat více barcode na jediném
  obrázku pomocí Aspose.BarCode for Java. Obsahuje nastavení, kód a řešení problémů.
images:
- /java/advanced-settings-and-optimization/generating-multiple-barcodes-single-image/og-image.png
keywords:
- create qr code java
- java barcode library
- generate multiple barcodes
- aspose trial license
- how to create qr
lastmod: 2026-12-19
linktitle: Generování více barcode na jediném obrázku
og_description: Vytvořte QR code java a spojte několik typů barcode do jednoho obrázku
  pomocí Aspose.BarCode for Java. Tento krok‑za‑krokem průvodce ukazuje úryvky kódu,
  tipy na konfiguraci a rady pro řešení problémů pro spolehlivé generování barcode.
og_image_alt: Screenshot of a Java application generating a QR code and other barcodes
  on one combined image
og_title: Vytvoření QR code java – generování více barcode na obrázku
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
title: Vytvoření QR code java – generování více barcode na jednom obrázku
url: /cs/java/advanced-settings-and-optimization/generating-multiple-barcodes-single-image/
weight: 19
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Vytvoření QR kódu v Javě – generování více čárových kódů na jednom obrázku

## Úvod

In this tutorial you’ll learn **jak vytvořit QR kód v Javě** and merge several different barcode types onto a single canvas using **Aspose.BarCode for Java**. Whether you need a compact QR label, a product barcode, or a mix of 2‑D and linear symbologies, this guide walks you through every step—from project setup to saving the final combined image—so you can start integrating barcode generation into your Java applications right away. The approach works on Java 8 and newer, and the same code can be reused in desktop, server, or Android environments.

## Rychlé odpovědi
- **What library should I use?** Aspose.BarCode for Java provides the most complete set of symbologies.  
- **Can I generate different barcode types together?** Yes, you can mix CODE_39, QR, AZTEC, and more on a single canvas.  
- **Do I need a license for development?** A free trial works for testing; a commercial license is required for production.  
- **Which Java version is supported?** Java 8 and newer are fully compatible.  
- **Is the output format configurable?** You can export the combined image as PNG, JPEG, BMP, or TIFF.

## Co je vytvoření QR kódu v Javě?

`create QR code java` is the process of converting a text string into a two‑dimensional matrix that smartphones or barcode scanners can read. In Java, this matrix is rendered as an image file that can be displayed, printed, or embedded in other documents. Aspose.BarCode for Java handles the encoding, error‑correction level, and pixel rendering, so you do not need to manage low‑level image manipulation yourself.

## Proč použít Aspose.BarCode Java pro generování čárových kódů v Javě?

Aspose.BarCode supports over 50 symbologies—including QR, Data Matrix, Code 128, AZTEC, and traditional linear codes—making it a versatile Java barcode library. It renders anti‑aliased images up to 1200 dpi and can generate raster files up to 2000 × 2000 pixels. The pure‑Java API runs on any JVM, from on‑premise servers to cloud containers.

Additional benefits include high‑resolution output, extensive customization options, and a straightforward API that works across all major platforms.

## Požadavky

Before you begin, make sure you have:

- Dobré znalosti základů Javy.  
- JDK 8 nebo novější nainstalovaný a nakonfigurovaný ve vašem `PATH`.  
- The Aspose.BarCode for Java JAR (download from the official Aspose.BarCode for Java download page).  
- An IDE such as IntelliJ IDEA or Eclipse for editing and running the sample.  
- (Optional) A trial license file if you want to evaluate the full feature set without restrictions.

## Importování jmenných prostorů

Import statements bring Aspose.BarCode classes into scope, allowing you to reference them without fully‑qualified names.  

- `BarcodeGenerator` is the core class that creates barcode images from data strings.  
- `EncodeTypes` is an enum that specifies which barcode symbology to generate.  
- `BarCodeImageFormat` defines the output image format for the generated barcode.

## Krok 1: nastavení adresáře zdrojů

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

## Krok 2: vytvoření kolekce čárových kódů

A `HashMap<String, EncodeTypes>` stores each barcode’s data string together with the symbology you want to use. `HashMap` is a Java collection that maps keys to values. This collection drives the generation loop that follows.

```java
// The path to the resource directory.
String dataDir = Utils.getDataDir(GenerateMultipleBarcodesOnASingleImage.class)
        + "BarcodeReader/advanced_features/";
```

## Krok 3: generování obrázků čárových kódů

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

## Krok 4: vytvoření kombinovaného obrázku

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

## Krok 5: uložení výsledku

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

## Běžné případy použití pro generování více čárových kódů

- **Packaging labels** – combine product, batch, and shipping codes on a single label to reduce printing costs. → **Balení štítků** – kombinovat produktové, šaržové a přepravní kódy na jednom štítku pro snížení nákladů na tisk.  
- **Event tickets** – embed QR, Data Matrix, and Code 128 identifiers for different scanning stations at a venue. → **Vstupenky na akce** – vložit QR, Data Matrix a identifikátory Code 128 pro různé skenovací stanice na místě.  
- **Inventory management** – display SKU, RFID tag data, and serial numbers together for quick audit and traceability. → **Správa zásob** – zobrazit SKU, data RFID tagu a sériová čísla společně pro rychlý audit a sledovatelnost.  
- **Retail price tags** – show a UPC barcode alongside a QR code that links to online product details, all on one printable sheet. → **Maloobchodní cenovky** – zobrazit UPC čárový kód vedle QR kódu, který odkazuje na online podrobnosti o produktu, vše na jednom tisknutelném listu.

## Řešení problémů a tipy

- **Image size issues** – adjust the `offset` variable to increase or decrease spacing between barcodes. → **Problémy s velikostí obrázku** – upravte proměnnou `offset` pro zvýšení nebo snížení mezery mezi čárovými kódy.  
- **Unsupported symbology** – verify that your Aspose.BarCode version supports the desired barcode type; newer releases add additional 2‑D codes. → **Není podporována symbologie** – ověřte, že vaše verze Aspose.BarCode podporuje požadovaný typ čárového kódu; novější verze přidávají další 2‑D kódy.  
- **Performance** – reuse a single `Graphics2D` object when generating many images in a loop to minimise object allocation overhead. → **Výkon** – znovu použijte jediný objekt `Graphics2D` při generování mnoha obrázků ve smyčce, abyste minimalizovali režii alokace objektů.  
- **Memory consumption** – for very large batches, consider writing each barcode to a temporary file and compositing using streaming APIs to avoid keeping all `BufferedImage` objects in memory at once. → **Spotřeba paměti** – pro velmi velké dávky zvažte zápis každého čárového kódu do dočasného souboru a skládání pomocí streamovacích API, aby se předešlo udržování všech objektů `BufferedImage` v paměti najednou.

## Často kladené otázky

**Q: Can I customize the appearance of individual barcodes in the generated image?**  
A: Yes. Use the `BarcodeGenerator` properties such such as `setBarColor`, `setBackgroundColor`, and `setXDimension` to style each barcode independently before adding it to the canvas.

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

## Související články

- [Jak vytvořit obrázek čárového kódu v Javě – přidat okraj s Aspose](/barcode/java/image-manipulation/adding-borders-barcode-image/)
- [Jak generovat čárový kód v Javě: uložit do streamů s Aspose.BarCode](/barcode/java/advanced-settings-and-optimization/saving-barcode-image-streams/)
- [Jak generovat čárový kód v Javě a tisknout čárový kód s Aspose](/barcode/java/barcode-rendering-techniques/rendering-barcode-printer/)

**Poslední aktualizace:** 2026-12-19  
**Testováno s:** Aspose.BarCode for Java 24.11  
**Autor:** Aspose

```java
File outputfile = new File(dataDir + "output.png");
ImageIO.write(resultBitmap, "png", outputfile);
```

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}