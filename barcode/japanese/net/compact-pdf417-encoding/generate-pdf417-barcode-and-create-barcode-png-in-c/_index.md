---
category: barcode
date: 2026-12-22
description: C#でPDF417バーコードを生成し、カスタムレイアウトのPNG画像の作成方法を学ぼう—バーコード生成のクイックガイド
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- generate PDF417 barcode
- how to create pdf417
- create barcode png
- PDF417 C# example
- Aspose.BarCode tutorial
language: ja
lastmod: 2026-12-22
og_description: C#でPDF417バーコードを生成し、カスタムレイアウトのPNG画像の作成方法を学びましょう。完全な例に従って、すぐに使えるバーコードファイルを取得してください。
og_image_alt: Generated PDF417 barcode saved as a PNG file
og_title: C#でPDF417バーコードを生成し、バーコードPNGを作成する – ステップバイステップガイド
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Generate PDF417 barcode in C# and learn how to create a PNG image with
    custom layout—quick guide for barcode generation.
  headline: Generate PDF417 barcode and create barcode PNG in C#
  type: TechArticle
tags:
- PDF417
- barcode
- C#
title: C#でPDF417バーコードを生成し、バーコードPNGを作成する
url: /ja/net/compact-pdf417-encoding/generate-pdf417-barcode-and-create-barcode-png-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# C# で PDF417 バーコードを生成し、バーコード PNG を作成する

搭乗券、チケット、在庫タグなどの **PDF417 バーコードを生成** する必要がある場合、このガイドでは C# での具体的な手順を示します。最初の数行で、PDF417 バーコードを作成し PNG 画像として保存する完全な実行可能サンプルが確認できます。また、**カスタムレイアウトで PDF417 を作成** し、必要なサイズに合わせる方法も学べます。

このチュートリアルでは必要な項目をすべてカバーします：

* 必要な NuGet パッケージと名前空間。  
* ジェネレータを初期化し、列・行・エラー訂正を設定し、PNG ファイルを書き出すステップバイステップのコード。  
* 大量データ文字列の処理、画像解像度の調整、PDF ドキュメントへのバーコード埋め込みに関するヒント。

バーコードライブラリの事前知識は不要です—基本的な .NET 開発環境さえあれば始められます。

## 前提条件

* .NET 6.0 SDK 以降（コードは .NET Core 3.1+ でも動作します）。  
* Visual Studio 2022、VS Code、または任意の C# 対応 IDE。  
* **Aspose.BarCode for .NET** NuGet パッケージ（または `BarcodeGenerator` と `EncodeTypes.Pdf417` を提供する任意のライブラリ）。以下でインストールします：

```bash
dotnet add package Aspose.BarCode
```

## 手順 1: PDF417 バーコードジェネレータの初期化

最初の行で `BarcodeGenerator` のインスタンスを作成し、ライブラリに PDF417 シンボルを使用するよう指示し、エンコードしたいデータを渡します。

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

// ...

// Step 1: Initialize a PDF417 barcode generator with the desired data
BarcodeGenerator generator = new BarcodeGenerator(
    EncodeTypes.Pdf417,
    "https://example.com/flight/AB1234");
```

**この重要性** – `EncodeTypes.Pdf417` は 2‑D PDF417 標準を選択し、最大 1 800 文字まで保存できます。コンストラクタはデータ長も検証するため、文字列が長すぎる場合は早期に例外が発生します。

## 手順 2: カスタムレイアウトの設定（列、行、エラー訂正）

PDF417 では列数と行数を制御でき、これがバーコードの幅と高さに直接影響します。これらの値を調整することで、バーコードを事前に決めたラベルサイズに合わせられます。

```csharp
// Step 2: Configure a custom layout by setting columns, rows, and error correction
generator.Parameters.Barcode.Pdf417.Columns = 4;          // Number of data columns
generator.Parameters.Barcode.Pdf417.Rows = 9;             // Number of rows (height)
generator.Parameters.Barcode.Pdf417.ErrorLevel = 5;      // Range 0‑8, higher = more redundancy
```

**設定を変更する理由**  

* **Columns（列）** は横幅に影響し、列が少ないほどバーコードは狭くなります。  
* **Rows（行）** は縦高さに影響し、行が多いほど高さが増しますが、低解像度スキャナでの読み取り性が向上します。  
* **ErrorLevel（エラーレベル）** は冗長データを追加し、バーコードが損傷したり低品質媒体に印刷された場合に有用です。

## 手順 3: バーコードを PNG 画像として保存

PNG はロスレス形式で、印刷や画面表示に最適です。`Save` メソッドは生成された画像をディスクに書き出します。

```csharp
using System;
using System.IO;

// Step 3: Save the generated barcode as a PNG image
string outputPath = Path.Combine(Directory.GetCurrentDirectory(), "CustomPdf417.png");
generator.Save(outputPath, BarCodeImageFormat.Png);
Console.WriteLine($"Barcode saved to {outputPath}");
```

**期待される結果** – プロジェクトフォルダーに `CustomPdf417.png` というファイルが作成されます。開くと、指定した URL をエンコードしたきれいな PDF417 バーコードが表示されます。

## 完全な実行可能サンプル

新しいコンソールプロジェクト（`dotnet new console`）を作成し、生成された `Program.cs` を以下のコードに置き換えて実行します。プログラムは実行ファイルと同じフォルダーに PNG ファイルを作成します。

```csharp
using System;
using System.IO;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Initialize the generator with the data to encode
        BarcodeGenerator generator = new BarcodeGenerator(
            EncodeTypes.Pdf417,
            "https://example.com/flight/AB1234");

        // Configure layout: 4 columns, 9 rows, medium error correction
        generator.Parameters.Barcode.Pdf417.Columns = 4;
        generator.Parameters.Barcode.Pdf417.Rows = 9;
        generator.Parameters.Barcode.Pdf417.ErrorLevel = 5;

        // Optional: increase image resolution for high‑quality prints
        generator.Parameters.ImageResolution = 300; // DPI

        // Save as PNG
        string outputPath = Path.Combine(Directory.GetCurrentDirectory(), "CustomPdf417.png");
        generator.Save(outputPath, BarCodeImageFormat.Png);

        Console.WriteLine($"Barcode saved to {outputPath}");
    }
}
```

**期待されるコンソール出力**

```
Barcode saved to C:\Path\To\Your\Project\CustomPdf417.png
```

任意の画像ビューアで PNG ファイルを開き、バーコードが正しく生成されていることを確認してください。

## 大量データ文字列の処理

PDF417 は最大 1 800 文字までエンコードできますが、デフォルトの列/行設定では非常に長い文字列に対応できない場合があります。`ArgumentException` が「行が不足している」と出た場合は、ライブラリに最適サイズの計算を任せましょう：

```csharp
generator.Parameters.Barcode.Pdf417.AutoSize = true;
```

`AutoSize` を `true` に設定すると、Aspose がデータに合わせた列/行の組み合わせを自動的に選択し、手動で調整する必要がなくなります。

## バーコードを PDF に埋め込む（オプション）

PDF レポート内にバーコードを入れたい場合、`MemoryStream` に保存し、途中ファイルを書き出さずに Aspose.PDF ドキュメントに追加できます：

```csharp
using System.IO;
using Aspose.Pdf;
using Aspose.Pdf.Text;

// ...

using (MemoryStream ms = new MemoryStream())
{
    // Write PNG data to the memory stream
    generator.Save(ms, BarCodeImageFormat.Png);
    ms.Position = 0; // reset stream for reading

    // Create a new PDF document
    Document pdfDoc = new Document();
    Page page = pdfDoc.Pages.Add();

    // Add the barcode image to the PDF page
    Image pdfImage = new Image
    {
        ImageStream = ms,
        Width = 200,
        Height = 100,
        HorizontalAlignment = HorizontalAlignment.Center
    };
    page.Paragraphs.Add(pdfImage);

    // Save the PDF
    string pdfPath = Path.Combine(Directory.GetCurrentDirectory(), "BarcodeReport.pdf");
    pdfDoc.Save(pdfPath);
    Console.WriteLine($"PDF with barcode saved to {pdfPath}");
}
```

この方法はすべてメモリ上で完結するため、オンデマンドで PDF を生成する Web サービスにとって高速です。

## よくある落とし穴と回避策

| 問題                                 | 原因                                   | 対策 |
|--------------------------------------|----------------------------------------|------|
| 印刷時にバーコードがぼやける          | PNG が低 DPI で保存されている           | `Save` の前に `generator.Parameters.ImageResolution = 300;` を設定する。 |
| スキャナがバーコードを読み取れない    | エラー訂正が不十分                     | `ErrorLevel` を増やす（0‑8）。 |
| ファイルが見つからない例外            | 出力パスが無効                         | `Path.Combine(Directory.GetCurrentDirectory(), ...)` を使用するか、絶対パスを指定する。 |
| データが切り捨てられる                | データが 1 800 文字を超えている         | データを複数のバーコードに分割するか、容量の大きいシンボル（例: QR）に切り替える。 |

## プロのコツ: 人が読めるテキストの追加

エンコードされた値をバーコードの下に表示したい場合は、キャプションを有効にします：

```csharp
generator.Parameters.Barcode.CodeText = "Flight AB1234";
generator.Parameters.Barcode.ShowCodeText = true;
```

画像を保存すると、テキストが自動的に描画されます。

## 結論

これで C# で **PDF417 バーコードを生成**し、カスタムレイアウトで **バーコード PNG** ファイルを作成する方法が分かりました。完全なサンプルは初期化、レイアウト設定、エラー訂正の調整、画像解像度、ファイル保存を網羅しています。オプションのセクションも含まれます。

## 次に学ぶべきことは？

以下のチュートリアルは本ガイドで示した手法を基にした、密接に関連するトピックを取り上げています。各リソースには完全な動作コード例とステップバイステップの解説が含まれ、追加の API 機能を習得し、独自プロジェクトで代替実装アプローチを検討するのに役立ちます。

- [Aspose を使用した PDF417 バーコード生成 – 完全ガイド](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-with-aspose-complete-guide/)
- [Aspose.BarCode を使用した C# カスタムレイアウト PDF417 バーコード作成](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-with-custom-layout-in-c/)
- [C# で PDF417 バーコードを生成 – コンパクト例](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-compact-example/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}