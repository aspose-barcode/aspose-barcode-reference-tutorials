---
date: 2026-12-19
description: Aspose.BarCode for Java を使用して、QR code java を作成し、単一の画像に複数のバーコードを生成する方法を学びます。setup、code、troubleshooting
  を含みます。
images:
- /java/advanced-settings-and-optimization/generating-multiple-barcodes-single-image/og-image.png
keywords:
- create qr code java
- java barcode library
- generate multiple barcodes
- aspose trial license
- how to create qr
lastmod: 2026-12-19
linktitle: 単一の画像に複数のバーコードを生成
og_description: Aspose.BarCode for Java を使用して、QR code java を作成し、複数のバーコードタイプを単一の画像に結合します。このstep‑by‑stepガイドでは、code
  snippets、configuration tips、troubleshooting のアドバイスを示し、信頼性の高いバーコード生成を支援します。
og_image_alt: Screenshot of a Java application generating a QR code and other barcodes
  on one combined image
og_title: Create QR code java – 画像上に複数のバーコードを生成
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
title: Create QR code java – 1つの画像に複数のバーコードを生成
url: /ja/java/advanced-settings-and-optimization/generating-multiple-barcodes-single-image/
weight: 19
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# QRコード Java の作成 – 1つの画像に複数のバーコードを生成

## はじめに

In this tutorial you’ll learn **how to create QR code java** and merge several different barcode types onto a single canvas using **Aspose.BarCode for Java**. Whether you need a compact QR label, a product barcode, or a mix of 2‑D and linear symbologies, this guide walks you through every step—from project setup to saving the final combined image—so you can start integrating barcode generation into your Java applications right away. The approach works on Java 8 and newer, and the same code can be reused in desktop, server, or Android environments.

## クイック回答
- **どのライブラリを使用すべきですか？** Aspose.BarCode for Java は、最も完全なシンボルセットを提供します。  
- **異なるバーコードタイプを一緒に生成できますか？** はい、CODE_39、QR、AZTEC などを単一のキャンバス上で混在させることができます。  
- **開発にライセンスは必要ですか？** 無料トライアルはテストに利用できますが、商用利用には商用ライセンスが必要です。  
- **サポートされている Java バージョンはどれですか？** Java 8 以降は完全に対応しています。  
- **出力形式は設定可能ですか？** 結合された画像は PNG、JPEG、BMP、または TIFF としてエクスポートできます。

## create QR code java とは何ですか？

`create QR code java` is the process of converting a text string into a two‑dimensional matrix that smartphones or barcode scanners can read. In Java, this matrix is rendered as an image file that can be displayed, printed, or embedded in other documents. Aspose.BarCode for Java handles the encoding, error‑correction level, and pixel rendering, so you do not need to manage low‑level image manipulation yourself.

## なぜ Aspose.BarCode Java を使用してバーコードを生成するのですか？

Aspose.BarCode supports over 50 symbologies—including QR, Data Matrix, Code 128, AZTEC, and traditional linear codes—making it a versatile Java barcode library. It renders anti‑aliased images up to 1200 dpi and can generate raster files up to 2000 × 2000 pixels. The pure‑Java API runs on any JVM, from on‑premise servers to cloud containers.

Additional benefits include high‑resolution output, extensive customization options, and a straightforward API that works across all major platforms.

## 前提条件

Before you begin, make sure you have:

- Java の基礎をしっかりと理解していること。  
- JDK 8 以降がインストールされ、`PATH` に設定されていること。  
- Aspose.BarCode for Java の JAR（公式 Aspose.BarCode for Java ダウンロードページからダウンロード）。  
- IntelliJ IDEA や Eclipse などの IDE がサンプルの編集と実行に使用できること。  
- （オプション）制限なしでフル機能を評価したい場合のトライアル ライセンス ファイル。

## 名前空間のインポート

Import statements bring Aspose.BarCode classes into scope, allowing you to reference them without fully‑qualified names.  

- `BarcodeGenerator` is the core class that creates barcode images from data strings.  
- `EncodeTypes` is an enum that specifies which barcode symbology to generate.  
- `BarCodeImageFormat` defines the output image format for the generated barcode.

## ステップ 1: リソース ディレクトリの設定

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

## ステップ 2: バーコードのコレクションを作成

A `HashMap<String, EncodeTypes>` stores each barcode’s data string together with the symbology you want to use. `HashMap` is a Java collection that maps keys to values. This collection drives the generation loop that follows.

```java
// The path to the resource directory.
String dataDir = Utils.getDataDir(GenerateMultipleBarcodesOnASingleImage.class)
        + "BarcodeReader/advanced_features/";
```

## ステップ 3: バーコード画像を生成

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

## ステップ 4: 結合画像を作成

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

## ステップ 5: 結果を保存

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

## 複数のバーコード生成の一般的なユースケース

- **パッケージラベル** – 製品、ロット、出荷コードを単一ラベルに組み合わせ、印刷コストを削減します。  
- **イベントチケット** – 会場の異なるスキャンステーション用に QR、Data Matrix、Code 128 識別子を埋め込みます。  
- **在庫管理** – SKU、RFID タグデータ、シリアル番号を一緒に表示し、迅速な監査とトレーサビリティを実現します。  
- **小売価格タグ** – UPC バーコードとオンライン製品詳細へのリンクを持つ QR コードを同時に表示し、1枚の印刷用シートにまとめます。

## トラブルシューティングとヒント

- **画像サイズの問題** – `offset` 変数を調整してバーコード間の間隔を増減します。  
- **サポートされていないシンボロジー** – 使用している Aspose.BarCode のバージョンが目的のバーコードタイプをサポートしているか確認してください。新しいリリースでは追加の 2‑D コードが追加されています。  
- **パフォーマンス** – ループで多数の画像を生成する際は、`Graphics2D` オブジェクトを再利用してオブジェクト割り当てのオーバーヘッドを最小化します。  
- **メモリ使用量** – 非常に大きなバッチの場合、各バーコードを一時ファイルに書き出し、ストリーミング API を使用して合成することで、すべての `BufferedImage` オブジェクトを同時にメモリに保持するのを回避します。

## よくある質問

**Q: 生成された画像内の個々のバーコードの外観をカスタマイズできますか？**  
A: はい。`BarcodeGenerator` の `setBarColor`、`setBackgroundColor`、`setXDimension` などのプロパティを使用して、キャンバスに追加する前に各バーコードを個別にスタイル設定できます。

**Q: Aspose.BarCode はさまざまなバーコードシンボロジーに対応していますか？**  
A: もちろんです。このライブラリは CODE_39、DATA_MATRIX、QR、CODE_128、EAN_13、AZTEC など、50 以上のシンボロジーをサポートしています。

**Q: Aspose.BarCode を Java プロジェクトに統合するにはどうすればよいですか？**  
A: Aspose.BarCode for Java ライブラリのダウンロードページから JAR を取得し、プロジェクトのクラスパスに追加し、「名前空間のインポート」セクションに示したように必要な名前空間をインポートしてください。

**Q: Aspose.BarCode を商用アプリケーションで使用できますか？**  
A: はい。Aspose.BarCode のライセンス購入ページからライセンスを購入すれば、トライアルの制限が解除され、フルサポートが受けられます。

**Q: Aspose.BarCode のトライアルオプションはありますか？**  
A: もちろんです。Aspose.BarCode の無料トライアルダウンロードページから無料トライアルライセンスを取得でき、評価のためにフル API にアクセスできます。

**Q: 印刷用の高解像度 QR コードを生成するにはどうすればよいですか？**  
A: `generateBarCodeImage()` を呼び出す前に `BarcodeGenerator` の `setResolutionDpi` プロパティを設定し、PNG などのロスレス形式で結果を保存してください。

**Q: 結合画像が切り取られているように見える場合はどうすればよいですか？**  
A: `offset` とキャンバスサイズの計算がすべてのバーコード高さを正しく考慮しているか確認してください。キャンバスの高さを増やすか、個々のバーコードサイズを縮小すれば、ほとんどの切り取り問題は解決します。

## 関連記事

- [Java でバーコード画像を作成する方法 – Aspose で枠線を追加](/barcode/java/image-manipulation/adding-borders-barcode-image/)
- [Java でバーコードを生成する方法: Aspose.BarCode でストリームに保存](/barcode/java/advanced-settings-and-optimization/saving-barcode-image-streams/)
- [Java でバーコードを生成し、Aspose でバーコードを印刷する方法](/barcode/java/barcode-rendering-techniques/rendering-barcode-printer/)

**最終更新日:** 2026-12-19  
**テスト環境:** Aspose.BarCode for Java 24.11  
**作者:** Aspose

```java
File outputfile = new File(dataDir + "output.png");
ImageIO.write(resultBitmap, "png", outputfile);
```

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}