---
category: general
date: 2026-12-19
description: C#でバーコード画像を作成する方法を学びましょう—バーコードを生成し、列と行を設定し、Aspose.BarCodeを使用してPNGファイルを保存します。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create barcode image
- how to generate barcode
- how to set columns
- how to set rows
- barcode generator c#
language: ja
lastmod: 2026-12-19
og_description: C# でバーコード画像を素早く作成します。このチュートリアルでは、バーコードの生成、列の設定、行の設定、そして Aspose.BarCode
  を使用して PNG ファイルを保存する方法を示します。
og_image_alt: C# code generating a barcode image with custom column and row settings
og_title: C#でバーコード画像を作成する – ステップバイステップガイド
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: Learn how to create barcode image in C#—generate a barcode, set columns,
    set rows, and save PNG files using Aspose.BarCode.
  headline: How to create barcode image in C# with Aspose.BarCode
  type: TechArticle
tags:
- barcode
- C#
- Aspose.BarCode
title: Aspose.BarCode を使用して C# でバーコード画像を作成する方法
url: /ja/python-java/general/how-to-create-barcode-image-in-c-with-aspose-barcode/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# C# と Aspose.BarCode でバーコード画像を作成する方法

.NET アプリケーションで **バーコード画像を作成** する必要がある場合、このガイドでは完全で実行可能なソリューションを示します。**バーコードを生成** し、列数を調整し、行数を変更し、結果を PNG ファイルとして保存する方法を、C# 用 Aspose.BarCode ライブラリを使って学びます。

バーコードの生成は在庫管理システム、チケットプラットフォーム、POS 端末などで一般的な要件です。このチュートリアルの最後までに、DataBar Expanded Stacked バーコードのレイアウトを制御する方法を示す 2 つの PNG ファイル（`DatabarCols4.png` と `DatabarRows3.png`）が作成されます。

## 前提条件

開始する前に、以下を用意してください。

* .NET 6.0 SDK 以降（コードは .NET Framework 4.6+ でも動作します）
* Visual Studio 2022 または任意の C# 対応 IDE
* **Aspose.BarCode** への NuGet 参照（開発用の無料トライアルで利用可能）

コマンドラインからパッケージを追加できます。

```bash
dotnet add package Aspose.BarCode
```

> **プロのコツ:** バッチで多数のバーコードを生成する場合、単一の `BarcodeGenerator` インスタンスを再利用し、変更が必要なパラメータだけを差し替えてください。これによりメモリ割り当てが削減されます。

## 手順 1: 出力フォルダーの設定

まず、PNG ファイルを書き込む場所を決めます。以下のコードは、フォルダーが存在しない場合に作成します。

```csharp
using System;
using System.IO;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

string outputDir = Path.Combine(Environment.CurrentDirectory, "Barcodes");

// Ensure the folder exists
Directory.CreateDirectory(outputDir);
Console.WriteLine($"Output directory: {outputDir}");
```

## 手順 2: バーコードジェネレータを作成し、基本バーコードを生成する

**バーコード生成** の手順では `EncodeTypes.DatabarExpandedStacked` を使用します。このタイプは列と行の設定をサポートしており、後で変更します。

```csharp
// Step 2: Create a DataBar Expanded Stacked barcode generator
var barcodeGenerator = new BarcodeGenerator(
    EncodeTypes.DatabarExpandedStacked,
    "Databar Expanded Stacked long");

// The generator now holds a barcode object ready for customization
Console.WriteLine("Barcode generator instantiated.");
```

## 手順 3: 列の設定 – 4 列に構成する方法

DataBar バーコードは複数の列に分割できます。デフォルトは 1 列ですが、`Columns` プロパティで変更できます。

```csharp
// Step 3: Set the number of columns (default rows remain unchanged)
barcodeGenerator.Parameters.Barcode.DataBar.Columns = 4;

// Save the image that reflects the column change
string colsPath = Path.Combine(outputDir, "DatabarCols4.png");
barcodeGenerator.Save(colsPath, BarCodeImageFormat.Png);
Console.WriteLine($"Barcode with 4 columns saved to {colsPath}");
```

**列が重要な理由:** 列数を増やすとデータが横方向に広がり、広いラベルに合わせる必要がある場合や、スキャナーが特定のレイアウトを期待する場合に有用です。

## 手順 4: 行の設定 – 3 行に構成する方法

列調整後の画像を保存したら、行数を変更できます。**行の設定** 手順でこれを実演します。

```csharp
// Step 4: Change the barcode to use a specific number of rows
barcodeGenerator.Parameters.Barcode.DataBar.Rows = 3;

// Save the image that reflects the row change
string rowsPath = Path.Combine(outputDir, "DatabarRows3.png");
barcodeGenerator.Save(rowsPath, BarCodeImageFormat.Png);
Console.WriteLine($"Barcode with 3 rows saved to {rowsPath}");
```

**行が重要な理由:** 行を追加するとバーコードが縦方向に積み重なり、画像全体の幅が縮小され、狭い面でも読み取りやすくなります。

## 手順 5: 簡単にコピー＆ペーストできる完全なソースコード

以下は完全に自己完結したプログラムです。新しいコンソールプロジェクト（`dotnet new console`）に貼り付けて実行してください。`Barcodes` フォルダーに 2 つの PNG ファイルが生成されます。

```csharp
using System;
using System.IO;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

namespace BarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // -----------------------------------------------------------------
            // 1️⃣ Set up output directory
            // -----------------------------------------------------------------
            string outputDir = Path.Combine(Environment.CurrentDirectory, "Barcodes");
            Directory.CreateDirectory(outputDir);
            Console.WriteLine($"Output directory: {outputDir}");

            // -----------------------------------------------------------------
            // 2️⃣ Create the generator (how to generate barcode)
            // -----------------------------------------------------------------
            var barcodeGenerator = new BarcodeGenerator(
                EncodeTypes.DatabarExpandedStacked,
                "Databar Expanded Stacked long");

            // -----------------------------------------------------------------
            // 3️⃣ Set columns (how to set columns)
            // -----------------------------------------------------------------
            barcodeGenerator.Parameters.Barcode.DataBar.Columns = 4;
            string colsPath = Path.Combine(outputDir, "DatabarCols4.png");
            barcodeGenerator.Save(colsPath, BarCodeImageFormat.Png);
            Console.WriteLine($"Saved barcode with 4 columns → {colsPath}");

            // -----------------------------------------------------------------
            // 4️⃣ Set rows (how to set rows)
            // -----------------------------------------------------------------
            barcodeGenerator.Parameters.Barcode.DataBar.Rows = 3;
            string rowsPath = Path.Combine(outputDir, "DatabarRows3.png");
            barcodeGenerator.Save(rowsPath, BarCodeImageFormat.Png);
            Console.WriteLine($"Saved barcode with 3 rows → {rowsPath}");

            // -----------------------------------------------------------------
            // 5️⃣ Finish
            // -----------------------------------------------------------------
            Console.WriteLine("Barcode image creation complete.");
        }
    }
}
```

### 期待される出力

プログラムを実行すると、以下のようなコンソールメッセージが表示されます。

```
Output directory: C:\Projects\BarcodeDemo\Barcodes
Barcode generator instantiated.
Saved barcode with 4 columns → C:\Projects\BarcodeDemo\Barcodes\DatabarCols4.png
Saved barcode with 3 rows → C:\Projects\BarcodeDemo\Barcodes\DatabarRows3.png
Barcode image creation complete.
```

2 つの PNG ファイルを開いて視覚的な違いを確認してください。

* **DatabarCols4.png** – 1 行が横方向に 4 列に分割されたもの。  
* **DatabarRows3.png** – 同じデータが縦方向に 3 行に積み重ねられたもの。

どちらの画像も有効な **バーコード画像** であり、標準的な DataBar リーダーでスキャン可能です。

## よくある質問とエッジケース

| 質問 | 回答 |
|----------|--------|
| *別のバーコードタイプは使用できますか？* | はい。`EncodeTypes.DatabarExpandedStacked` を任意のサポート対象タイプ（例: `EncodeTypes.Code128`）に置き換えてください。列/行設定は DataBar 系列にのみ適用されます。 |
| *別の画像形式が必要な場合は？* | `BarCodeImageFormat.Png` を `Jpeg`、`Bmp`、または `Gif` に変更してください。`Save` メソッドが自動的に変換を行います。 |
| *ジェネレータを破棄する必要がありますか？* | `BarcodeGenerator` は `IDisposable` を実装しています。長時間稼働するサービスでは `using` ブロックで囲むか、使用後に `Dispose()` を呼び出してください。 |
| *画像サイズはどう設定しますか？* | `Save` を呼び出す前に `barcodeGenerator.Parameters.Image.Width` と `Height` を設定します。 |
| *無料トライアルは本番環境で十分ですか？* | トライアル版は透かしが無効化されており、開発には問題ありません。本番利用にはライセンス購入が必要です。 |

## 結論

これで C# と Aspose.BarCode を使用して **バーコード画像** を作成し、**バーコードを生成**、**列を設定**、**行を設定**する方法が分かりました。完全なサンプルは、プロジェクトのセットアップから PNG ファイルの保存までの全工程を示しています。

次に試してみると良いでしょう：

* カスタム **バーコードカラー** を設定する（`Parameters.Barcode.ForeColor` / `BackColor`）
* Aspose.PDF を使ってバーコードを PDF に埋め込む
* ループで複数のバーコードを生成し、在庫ラベリングを一括処理する

コーディングを楽しんで、他のバーコードシンボルや画像設定でも自由に実験してください！

## 次に学ぶべきことは？

以下のチュートリアルは、本ガイドで示した手法を基にした密接に関連するトピックをカバーしています。各リソースには、ステップバイステップの解説と完全な動作コード例が含まれており、追加の API 機能を習得したり、プロジェクトで代替実装アプローチを探求したりするのに役立ちます。

- [C# BarcodeGenerator でバーコードの列と行を設定する方法](/barcode/english/python-java/general/how-to-set-barcode-columns-and-rows-with-c-barcodegenerator/)
- [C# でカスタムサイズを設定してバーコード画像を保存する方法](/barcode/english/python-java/general/how-to-generate-barcode-set-custom-size-and-save-image-in-c/)
- [C# で Aspose.Barcode を使用してバーコード画像を作成する方法](/barcode/english/python-java/general/how-to-create-barcode-image-with-aspose-barcode-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}