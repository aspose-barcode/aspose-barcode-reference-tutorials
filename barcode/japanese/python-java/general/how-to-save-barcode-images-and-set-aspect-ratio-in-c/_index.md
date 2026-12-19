---
category: general
date: 2026-12-19
description: C#でバーコード画像を保存する方法と、DataBar Stacked Omnidirectionalバーコードのアスペクト比を設定する方法を、完全な実行可能サンプルとともに学びましょう。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to save barcode
- how to set aspect ratio
- DataBar Stacked Omnidirectional barcode
- C# barcode generation
- barcode image format
language: ja
lastmod: 2026-12-19
og_description: C#でバーコード画像を保存する方法と、DataBar Stacked Omnidirectionalバーコードのアスペクト比を設定する方法
  – 完全なコード付きのステップバイステップガイド。
og_image_alt: Example showing how to save barcode image with aspect ratio 15
og_title: C#でバーコード画像を保存し、アスペクト比を設定する方法
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: Learn how to save barcode images in C# and how to set aspect ratio
    for DataBar Stacked Omnidirectional barcodes with a complete, runnable example.
  headline: How to save barcode images and set aspect ratio in C#
  type: TechArticle
tags:
- barcode
- C#
- Aspose.BarCode
title: C#でバーコード画像を保存し、アスペクト比を設定する方法
url: /ja/python-java/general/how-to-save-barcode-images-and-set-aspect-ratio-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# C# でバーコード画像を保存し、アスペクト比を設定する方法

C# で **バーコードを保存する方法** を知りたい場合、このガイドでは正確な手順を示します。また、DataBar Stacked Omnidirectional バーコードの **アスペクト比を設定する方法** もカバーし、生成されたシンボルの視覚的密度を制御できるようにします。チュートリアルの最後までに、異なるアスペクト比を持つ 2 つの PNG ファイルが、任意のフォルダーに保存されます。

このチュートリアルは、最新バージョンの Aspose.BarCode for .NET ライブラリがインストールされており、C# の基本的な理解があることを前提としています。外部サービスは不要で、すべてローカルで実行されます。以下を学びます：

* 出力ディレクトリを安全に定義する。
* サンプルデータで DataBar Stacked Omnidirectional バーコードを生成する。
* 最小バー幅 (X‑Dimension) を調整して鮮明に描画する。
* **アスペクト比** を DataBar シンボルに変更する。
* 正しい画像フォーマットでバーコードを PNG ファイルとして保存する。

---

## C# でバーコード画像を保存する方法

最初のステップは、ファイル保存の環境を準備することです。以下のコードは、出力フォルダーが存在しない場合に作成し、続いてバーコードジェネレーターを初期化します。

```csharp
using System;
using System.IO;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Step 1: Define the output folder and ensure it exists
        string outputFolder = Path.Combine(
            Environment.GetFolderPath(Environment.SpecialFolder.Desktop),
            "Barcodes");

        if (!Directory.Exists(outputFolder))
        {
            Directory.CreateDirectory(outputFolder);
        }

        // Step 2: Create a DataBar Stacked Omnidirectional barcode generator
        BarcodeGenerator barcode = new BarcodeGenerator(
            EncodeTypes.DatabarStackedOmniDirectional,
            "(01)12345678901231");

        // Step 3: Set the smallest bar width (X‑Dimension) to 2 pixels
        barcode.Parameters.Barcode.XDimension.Pixels = 2;

        // The remaining steps are explained in the next section.
    }
}
```

**なぜ重要か:**  
*フォルダーをプログラムで作成する* ことで、`Save` 呼び出し時の `FileNotFoundException` を防げます。`XDimension` 設定は最小バー幅を制御し、保存された画像の可読性に直接影響します。

---

## DataBar バーコードのアスペクト比を設定する方法

DataBar シンボルは **AspectRatio** プロパティを使用して高さと幅の関係を制御できます。この値を変更すると、エンコードされたデータには影響せずにバーコードの「高さ」が変わります。

```csharp
        // Step 4: Set aspect ratio to 15 and save the first image
        barcode.Parameters.Barcode.DataBar.AspectRatio = 15;
        string file15 = Path.Combine(outputFolder, "DatabarAspectRatio15.png");
        barcode.Save(file15, BarCodeImageFormat.Png);

        // Step 5: Change aspect ratio to 30 and save the second image
        barcode.Parameters.Barcode.DataBar.AspectRatio = 30;
        string file30 = Path.Combine(outputFolder, "DatabarAspectRatio30.png");
        barcode.Save(file30, BarCodeImageFormat.Png);

        Console.WriteLine($"Barcodes saved to: {outputFolder}");
    }
}
```

**アスペクト比を設定すべき理由:**  
デフォルトのアスペクト比では、特定のスキャナーや印刷プロセスでバーコードが過度に圧縮されて見えることがあります。比率を調整することで、次のことが可能です：

- スキャナーの許容範囲を高めるために垂直スペースを増やす (`AspectRatio = 30`)。
- コンパクトなラベルが必要なときに垂直スペースを減らす (`AspectRatio = 15`)。

**エッジケースのヒント:** 10〜40 の範囲外の値は歪みや描画エラーの原因となります。必ず対象のスキャナーで生成画像をテストしてください。

---

## 完全な実行可能サンプル

以下はコピー＆ペーストして実行できる完全なプログラムです。必要な `using` ディレクティブ、フォルダー処理、バーコード設定、保存ロジックがすべて含まれています。

```csharp
using System;
using System.IO;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Define and create the output folder
        string outputFolder = Path.Combine(
            Environment.GetFolderPath(Environment.SpecialFolder.Desktop),
            "Barcodes");

        if (!Directory.Exists(outputFolder))
        {
            Directory.CreateDirectory(outputFolder);
        }

        // Initialize the barcode generator with sample GTIN data
        BarcodeGenerator barcode = new BarcodeGenerator(
            EncodeTypes.DatabarStackedOmniDirectional,
            "(01)12345678901231");

        // Set the smallest bar width to 2 pixels for crisp edges
        barcode.Parameters.Barcode.XDimension.Pixels = 2;

        // First image – aspect ratio 15
        barcode.Parameters.Barcode.DataBar.AspectRatio = 15;
        string file15 = Path.Combine(outputFolder, "DatabarAspectRatio15.png");
        barcode.Save(file15, BarCodeImageFormat.Png);

        // Second image – aspect ratio 30
        barcode.Parameters.Barcode.DataBar.AspectRatio = 30;
        string file30 = Path.Combine(outputFolder, "DatabarAspectRatio30.png");
        barcode.Save(file30, BarCodeImageFormat.Png);

        Console.WriteLine($"Barcodes saved to: {outputFolder}");
    }
}
```

**期待される出力**

プログラムを実行すると、`~/Desktop/Barcodes` に 2 つの PNG ファイルが作成されます：

- `DatabarAspectRatio15.png` – 比較的コンパクトなバーコード。
- `DatabarAspectRatio30.png` – 垂直余白が多く、より高いバーコード。

両ファイルとも同じエンコードデータ `(01)12345678901231` を含み、DataBar 対応リーダーでスキャン可能です。

---

## よくある落とし穴と実用的なヒント

| Issue | How to avoid / fix |
|-------|--------------------|
| **出力フォルダーが存在しない** | `Directory.CreateDirectory` を示した通りに使用します。冪等です。 |
| **書き込み権限が不足している** | ユーザーが書き込み可能な場所（例: デスクトップや `Environment.SpecialFolder.MyDocuments`）に保存します。 |
| **画像フォーマットが不正** | `BarCodeImageFormat.Png` はロスレス画像を生成します。ファイルサイズが問題になる場合のみ `Jpeg` に切り替えてください。 |
| **アスペクト比が範囲外** | 値は 10〜40 の間に保ち、最適な比率を見つけるためにスキャナーでテストしてください。 |
| **バーコードがぼやけている** | 印刷媒体などで高解像度が必要な場合は `XDimension.Pixels` を増やします（例: 3 または 4）。 |

---

## 結論

これで C# で **バーコードを保存する方法** と DataBar Stacked Omnidirectional シンボルの **アスペクト比を設定する方法** が分かりました。完全なサンプルは、フォルダーの準備、バーコードの作成、アスペクト比の操作、ファイル保存をすべて単一の自己完結型プログラムで示しています。

ここからは以下を検討できます：

- 他のバーコードタイプの生成（`EncodeTypes.QR`、`EncodeTypes.Code128` など）。
- 追加フォーマットへのエクスポート（`BarCodeImageFormat.Jpeg`、`BarCodeImageFormat.Svg`）。
- 出力解像度に基づく `XDimension` の動的調整。
- 生成した画像を PDF やレポートに統合する。

プロジェクトのスキャン要件に合わせて、さまざまなアスペクト比や画像フォーマットを自由に試してみてください。コーディングを楽しんで！

## 次に学ぶべきことは？

以下のチュートリアルは、本ガイドで示した手法を基にした密接に関連するトピックを扱っています。各リソースには、ステップバイステップの解説と完全な動作コード例が含まれ、追加の API 機能を習得し、独自プロジェクトで代替実装アプローチを検討するのに役立ちます。

- [DataBar Stacked Omni‑Directional を使用した C# でのバーコード画像生成方法](/barcode/english/python-java/general/how-to-generate-barcode-image-in-c-with-databar-stacked-omni/)
- [C# でバーコード画像を作成し、アスペクト比を調整する方法](/barcode/english/python-java/general/how-to-create-barcode-image-and-adjust-its-aspect-ratio-in-c/)
- [BarcodeGenerator API を使用した C# でのバーコード画像保存方法](/barcode/english/python-java/general/how-to-save-barcode-images-in-c-using-the-barcodegenerator-a/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}