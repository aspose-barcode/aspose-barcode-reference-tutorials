---
category: general
date: 2026-12-19
description: C# のバーコードジェネレーターでバーコードの高さを設定し、Planet バーコード画像を生成する方法を学びましょう。完全なコード付きのステップバイステップガイドです。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- barcode generator C#
- generate planet barcode
- how to set barcode height
- C# barcode library
- Aspose.BarCode C#
language: ja
lastmod: 2026-12-19
og_description: Barcode generator C# は、Planet バーコード画像を生成し、バーの高さを制御できます。このガイドに従って正確な高さを設定し、PNG
  ファイルとして保存しましょう。
og_image_alt: Sample output of barcode generator C# creating a Planet barcode with
  custom height
og_title: バーコードジェネレーター C# – Planet と RM4SCC バーコードを作成
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: Learn how to set barcode height with a barcode generator C# and generate
    Planet barcode images. Complete step‑by‑step guide with full code.
  headline: How to use a barcode generator C# for Planet and RM4SCC barcodes
  type: TechArticle
- description: Learn how to set barcode height with a barcode generator C# and generate
    Planet barcode images. Complete step‑by‑step guide with full code.
  name: How to use a barcode generator C# for Planet and RM4SCC barcodes
  steps:
  - name: Expected output
    text: '| File name | Description | |-----------|-------------| | `PlanetAutoHeight.png`
      | Planet barcode with automatically calculated height. | | `RM4SCCAutoHeight.png`
      | RM4SCC barcode with automatic height. | | `PlanetHeight100.png` | Planet barcode
      forced to 100 px bar height. | | `RM4SCCHeight100.png`'
  - name: Changing DPI for high‑resolution printing
    text: 'If your final output is a print‑ready PDF, increase the image resolution
      before saving:'
  - name: Using other image formats
    text: The `BarCodeImageFormat` enum supports `Jpeg`, `Bmp`, `Gif`, and `Tiff`.
      Choose the format that matches your downstream workflow.
  - name: Handling invalid input
    text: The generator throws `ArgumentException` when the data string does not meet
      the symbology’s requirements. Wrap calls in `try / catch` to provide graceful
      error messages.
  type: HowTo
tags:
- barcode
- C#
- Aspose
title: Planet と RM4SCC バーコード用 C# バーコードジェネレーターの使い方
url: /ja/python-java/general/how-to-use-a-barcode-generator-c-for-planet-and-rm4scc-barco/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Planet と RM4SCC バーコード用の C# バーコードジェネレータの使い方

If you need a **barcode generator C#** that lets you generate Planet barcode images and control the exact bar height, this tutorial shows you exactly how. You’ll see both automatic sizing and fixed‑height techniques, plus the reasoning behind each setting.

Planet バーコード画像を生成し、バーの高さを正確に制御できる **barcode generator C#** が必要な場合、このチュートリアルでその方法を詳しく解説します。自動サイズ設定と固定高さの両方の手法と、各設定の背後にある考え方が分かります。

A barcode generator C# is useful for postal applications, inventory systems, and any scenario where you must embed machine‑readable data in a document. By the end of this guide you can:

barcode generator C# は、郵便アプリケーション、在庫管理システム、文書に機械可読データを埋め込む必要があるあらゆるシナリオで役立ちます。このガイドの最後までに以下ができるようになります：

* Generate Planet and RM4SCC barcodes programmatically.  
* Choose between automatic height calculation and a custom height of 100 px.  
* Save the results as PNG files ready for printing or web use.

* Planet と RM4SCC バーコードをプログラムで生成する。  
* 自動高さ計算と 100 px のカスタム高さのどちらかを選択できる。  
* 結果を PNG ファイルとして保存し、印刷やウェブで使用できる。

No external documentation is required—everything you need is included in the code snippets below.

外部ドキュメントは不要です—必要なものはすべて以下のコードスニペットに含まれています。

## Prerequisites

### 前提条件

* .NET 6.0 or later (the sample works with .NET Framework 4.7+ as well).  
* Visual Studio 2022 or any C# IDE you prefer.  
* The **Aspose.BarCode for .NET** NuGet package (the most widely‑used barcode generator C# library).  

* .NET 6.0 以降（サンプルは .NET Framework 4.7+ でも動作します）。  
* Visual Studio 2022 またはお好みの C# IDE。  
* **Aspose.BarCode for .NET** NuGet パッケージ（最も広く使用されている barcode generator C# ライブラリ）。

```bash
dotnet add package Aspose.BarCode
```

> **Pro tip:** Use the latest stable version of Aspose.BarCode to benefit from bug fixes and new barcode symbologies.

**Pro tip:** Aspose.BarCode の最新安定版を使用して、バグ修正や新しいバーコードシンボルの恩恵を受けましょう。

## Step 1: Set up the project and import namespaces

### 手順 1: プロジェクトの設定と名前空間のインポート

Create a new console application and add the required `using` directives. This step establishes the environment for the **barcode generator C#**.

新しいコンソールアプリケーションを作成し、必要な `using` ディレクティブを追加します。この手順で **barcode generator C#** の環境が整います。

```csharp
using System;
using Aspose.BarCode.Generation;
using Aspose.BarCode;
using Aspose.BarCode.Image;

namespace BarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // Define a folder where PNG files will be saved.
            string outputFolder = @"C:\Barcodes";
            // Ensure the folder exists.
            System.IO.Directory.CreateDirectory(outputFolder);
```

The `Aspose.BarCode.Generation` namespace contains the `BarcodeGenerator` class, the core of the **barcode generator C#** API.

`Aspose.BarCode.Generation` 名前空間には `BarcodeGenerator` クラスが含まれており、**barcode generator C#** API のコアです。

## Step 2: Generate a Planet barcode with automatic height

### 手順 2: 自動高さで Planet バーコードを生成する

When you don’t specify a height, the library calculates an optimal size based on the X‑dimension. This is the quickest way to **generate planet barcode** images.

高さを指定しない場合、ライブラリは X‑dimension に基づいて最適なサイズを計算します。これが **generate planet barcode** 画像を生成する最も手軽な方法です。

```csharp
            // Step 2‑a: Create a Planet barcode generator.
            BarcodeGenerator planetAuto = new BarcodeGenerator(EncodeTypes.Planet, "123456");
            // Set the narrow bar width (X‑dimension) to 4 px.
            planetAuto.Parameters.Barcode.XDimension.Pixels = 4;
            // Save as PNG; height is automatically determined.
            planetAuto.Save($"{outputFolder}\\PlanetAutoHeight.png", BarCodeImageFormat.Png);
```

**Why it works:** The `BarHeight` property remains at its default value (`-1`), which tells the engine to compute the height that best fits the chosen symbology and X‑dimension.

**動作理由:** `BarHeight` プロパティはデフォルト値（`-1`）のままで、エンジンに選択したシンボロジーと X‑dimension に最適な高さを計算させます。

## Step 3: Generate an RM4SCC barcode with automatic height

### 手順 3: 自動高さで RM4SCC バーコードを生成する

RM4SCC is the Finnish postal barcode. The same automatic‑height approach applies.

RM4SCC はフィンランドの郵便バーコードです。同じ自動高さのアプローチが適用されます。

```csharp
            // Step 3‑a: Create an RM4SCC barcode generator.
            BarcodeGenerator rm4sccAuto = new BarcodeGenerator(EncodeTypes.RM4SCC, "123456");
            rm4sccAuto.Parameters.Barcode.XDimension.Pixels = 4;
            rm4sccAuto.Save($"{outputFolder}\\RM4SCCAutoHeight.png", BarCodeImageFormat.Png);
```

Now you have two PNG files where the library chose the best bar height for each symbology.

これで、ライブラリが各シンボロジーに最適なバー高さを選択した 2 つの PNG ファイルが生成されました。

## Step 4: How to set barcode height – fixed 100 px for Planet

### 手順 4: バーコードの高さ設定 – Planet の固定 100 px

If you need a precise visual layout, you must answer **how to set barcode height**. The `BarHeight.Pixels` property lets you lock the height.

正確なレイアウトが必要な場合、**how to set barcode height** を設定する必要があります。`BarHeight.Pixels` プロパティを使用すると高さを固定できます。

```csharp
            // Step 4‑a: Planet barcode with a fixed height of 100 px.
            BarcodeGenerator planetFixed = new BarcodeGenerator(EncodeTypes.Planet, "123456");
            planetFixed.Parameters.Barcode.XDimension.Pixels = 4;
            planetFixed.Parameters.Barcode.BarHeight.Pixels = 100; // <-- fixed height
            planetFixed.Save($"{outputFolder}\\PlanetHeight100.png", BarCodeImageFormat.Png);
```

Setting `BarHeight.Pixels` overrides the automatic calculation, guaranteeing that the rendered bars are exactly 100 px tall regardless of the X‑dimension.

`BarHeight.Pixels` を設定すると自動計算が上書きされ、X‑dimension に関係なく描画されるバーが正確に 100 px の高さになることが保証されます。

## Step 5: How to set barcode height – fixed 100 px for RM4SCC

### 手順 5: バーコードの高さ設定 – RM4SCC の固定 100 px

The same property works for RM4SCC. This demonstrates that **how to set barcode height** is consistent across symbologies.

同じプロパティが RM4SCC でも機能します。これにより、**how to set barcode height** がシンボロジー間で一貫していることが示されます。

```csharp
            // Step 5‑a: RM4SCC barcode with a fixed height of 100 px.
            BarcodeGenerator rm4sccFixed = new BarcodeGenerator(EncodeTypes.RM4SCC, "123456");
            rm4sccFixed.Parameters.Barcode.XDimension.Pixels = 4;
            rm4sccFixed.Parameters.Barcode.BarHeight.Pixels = 100; // <-- fixed height
            rm4sccFixed.Save($"{outputFolder}\\RM4SCCHeight100.png", BarCodeImageFormat.Png);
        }
    }
}
```

### Expected output

### 期待される出力

| File name | Description |
|-----------|-------------|
| `PlanetAutoHeight.png` | Planet barcode with automatically calculated height. |
| `RM4SCCAutoHeight.png` | RM4SCC barcode with automatic height. |
| `PlanetHeight100.png` | Planet barcode forced to 100 px bar height. |
| `RM4SCCHeight100.png` | RM4SCC barcode forced to 100 px bar height. |
| `PlanetAutoHeight.png` | 自動計算された高さの Planet バーコード。 |
| `RM4SCCAutoHeight.png` | 自動高さの RM4SCC バーコード。 |
| `PlanetHeight100.png` | バー高さを 100 px に固定した Planet バーコード。 |
| `RM4SCCHeight100.png` | バー高さを 100 px に固定した RM4SCC バーコード。 |

Open any of the PNG files in an image viewer; you’ll see that the fixed‑height images have taller bars while the automatic versions keep the default proportions.

PNG ファイルを画像ビューアで開くと、固定高さの画像はバーが長く表示され、 自動高さのバージョンはデフォルトの比率を保っていることが分かります。

## Step 6: Common variations and edge cases

### 手順 6: 一般的なバリエーションとエッジケース

### Changing DPI for high‑resolution printing

#### 高解像度印刷のための DPI 変更

If your final output is a print‑ready PDF, increase the image resolution before saving:

最終出力が印刷用 PDF になる場合、保存前に画像解像度を上げます：

```csharp
planetFixed.Parameters.ImageResolution = 300; // DPI
planetFixed.Save($"{outputFolder}\\PlanetHeight100_300dpi.png", BarCodeImageFormat.Png);
```

### Using other image formats

#### 他の画像フォーマットの使用

The `BarCodeImageFormat` enum supports `Jpeg`, `Bmp`, `Gif`, and `Tiff`. Choose the format that matches your downstream workflow.

`BarCodeImageFormat` 列挙体は `Jpeg`、`Bmp`、`Gif`、`Tiff` をサポートしています。下流のワークフローに合ったフォーマットを選択してください。

### Handling invalid input

#### 無効な入力の処理

The generator throws `ArgumentException` when the data string does not meet the symbology’s requirements. Wrap calls in `try / catch` to provide graceful error messages.

データ文字列がシンボロジーの要件を満たさない場合、ジェネレータは `ArgumentException` をスローします。`try / catch` で呼び出しをラップし、適切なエラーメッセージを提供しましょう。

```csharp
try
{
    // generation code here
}
catch (ArgumentException ex)
{
    Console.WriteLine($"Invalid barcode data: {ex.Message}");
}
```

## Step 7: Pro tips for a robust barcode generator C# implementation

### 手順 7: 堅牢な barcode generator C# 実装のためのプロティップ

* **Consistent X‑dimension:** Keep the `XDimension.Pixels` value the same across all barcodes in a single document to avoid visual jitter.
* **Color customization:** Use `ForegroundColor` and `BackgroundColor` if you need non‑black bars.
* **Batch generation:** Loop over a collection of data strings to create a batch of PNG files—ideal for mailing labels.

* **一貫した X‑dimension:** 単一文書内のすべてのバーコードで `XDimension.Pixels` の値を同じに保ち、視覚的な揺れを防ぎます。  
* **カラーカスタマイズ:** 黒以外のバーが必要な場合は `ForegroundColor` と `BackgroundColor` を使用します。  
* **バッチ生成:** データ文字列のコレクションをループして PNG ファイルのバッチを作成します—郵便ラベルに最適です。

```csharp
string[] values = { "123456", "654321", "112233" };
foreach (var val in values)
{
    var gen = new BarcodeGenerator(EncodeTypes.Planet, val);
    gen.Parameters.Barcode.XDimension.Pixels = 4;
    gen.Parameters.Barcode.BarHeight.Pixels = 100;
    gen.Save($"{outputFolder}\\Planet_{val}.png", BarCodeImageFormat.Png);
}
```

## Conclusion

### 結論

You now have a complete **barcode generator C#** example that shows both how to **generate planet barcode** images and **how to set barcode height** for precise layout control. By adjusting `BarHeight.Pixels` you can switch between automatic sizing and a fixed 100 px height for any supported symbology.

これで、**barcode generator C#** の完全な例が完成し、**generate planet barcode** 画像の生成方法と、正確なレイアウト制御のための **how to set barcode height** の設定方法の両方が示されました。`BarHeight.Pixels` を調整することで、任意のサポート対象シンボロジーに対して自動サイズと固定 100 px 高さを切り替えられます。

Next, explore other features of Aspose.BarCode such as:

次に、Aspose.BarCode の以下のような他の機能を探ってみましょう：

* Adding human‑readable text beneath the barcode.  
* Exporting directly to PDF for printable shipping labels.  
* Using the `EncodeTypes` enum to generate QR codes, Code‑128, DataMatrix, and more.

* バーコード下に人が読めるテキストを追加する。  
* 印刷可能な配送ラベル用に PDF へ直接エクスポートする。  
* `EncodeTypes` 列挙体を使用して QR コード、Code‑128、DataMatrix などを生成する。

Experiment with different X‑dimensions, colors, and output formats to tailor the **barcode generator C#** to your project’s exact requirements. Happy coding!

さまざまな X‑dimension、カラー、出力フォーマットを試して、**barcode generator C#** をプロジェクトの正確な要件に合わせてカスタマイズしてください。コーディングを楽しんで！

## What Should You Learn Next?

### 次に学ぶべきことは？

The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step-by-step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

以下のチュートリアルは、本ガイドで示した手法を基にした密接に関連するトピックを扱っています。各リソースには、ステップバイステップの解説付きの完全なコード例が含まれており、追加の API 機能を習得し、プロジェクトで代替実装アプローチを検討するのに役立ちます。

- [How to set width and generate a Planet barcode in C#](/barcode/english/python-java/general/how-to-set-width-and-generate-a-planet-barcode-in-c/)
- [Barcode generator example in C# – set width and height](/barcode/english/python-java/general/barcode-generator-example-in-c-set-width-and-height/)
- [How to save barcode images with Barcode Generator C# – step‑by‑step guide](/barcode/english/python-java/general/how-to-save-barcode-images-with-barcode-generator-c-step-by/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}