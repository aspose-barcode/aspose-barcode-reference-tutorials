---
category: general
date: 2026-11-30
description: C#でPDF417バーコードを生成し、バーコードのサイズを縮小する方法を学びましょう。このステップバイステップのチュートリアルでは、バーコードのサイズ設定と画像の保存方法を示します。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- generate pdf417 barcode
- how to generate barcode image
- how to reduce barcode size
- how to set barcode size
language: ja
lastmod: 2026-11-30
og_description: C#でPDF417バーコードを素早く生成します。このガイドに従って、バーコード画像の生成方法、バーコードサイズの縮小、最適な結果を得るためのバーコードサイズ設定を学びましょう。
og_image_alt: generate pdf417 barcode example showing a compact PNG image
og_title: C#でPDF417バーコードを生成する – 完全ステップバイステップガイド
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Learn how to generate PDF417 barcode in C# and reduce barcode size.
    This step‑by‑step tutorial shows how to set barcode size and save the image.
  headline: How to generate PDF417 barcode in C# – a complete guide
  type: TechArticle
tags:
- barcode
- PDF417
- C#
- image generation
title: C#でPDF417バーコードを生成する方法 – 完全ガイド
url: /ja/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-a-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# C# で PDF417 バーコードを生成する – 完全ガイド

モバイルチケット、IDカード、在庫ラベル用に **PDF417 バーコードを生成** する必要がある場合、このチュートリアルでその手順を正確に示します。数行の C# コードだけで、バーコード画像の生成、サイズの縮小、正確なバーコード寸法の設定方法が分かります。

以下のセクションでは、バーコードジェネレータの設定、モジュール寸法の調整、列数の選択、コンパクトモードの有効化、そして最終的に PNG ファイルとして保存する方法を学びます。外部ツールは不要で、Aspose.BarCode for .NET ライブラリ（または互換性のある API）と .NET 開発環境だけで完了します。

---

## 必要なもの

開始する前に、以下を用意してください：

* .NET 6.0 以降（コードは .NET Core と .NET Framework でも動作します）
* **Aspose.BarCode for .NET** NuGet パッケージへの参照（`Aspose.BarCode`）
* C# の構文と Visual Studio（またはお好みの IDE）に関する基本的な知識

これらの前提条件により、追加設定なしでコードがコンパイルできます。

---

## C# で PDF417 バーコードを生成する（第一ステップ）

最初のステップは `BarcodeGenerator` のインスタンスを作成し、`EncodeTypes.Pdf417` タイプを指定することです。これにより、ライブラリに使用するシンボロジーが指示されます。

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Step 1: Create a PDF417 barcode generator with the desired text
        BarcodeGenerator barcodeGenerator = new BarcodeGenerator(
            EncodeTypes.Pdf417,               // PDF417 symbology
            "Åspóse.Barcóde©");               // Data to encode (Unicode supported)

        // The rest of the configuration is handled in the next sections
    }
}
```

*Why this matters*（重要な理由）: `EncodeTypes.Pdf417` でジェネレータをインスタンス化すると、PDF417 用の正しいエンコーディング規則が自動的に選択されます。PDF417 は大量のデータを格納できるスタック型リニアバーコードです。

---

## バーコードサイズの設定 – モジュール寸法の調整

バーコードの視覚的サイズは **モジュール (X) 寸法** によって決まり、最小要素の幅を定義します。ピクセル単位で制御できます。

```csharp
// Step 2: Define the module (X) dimension in pixels
barcodeGenerator.Parameters.Barcode.XDimension.Pixels = 2;
```

`XDimension.Pixels` を **2** に設定すると、コンパクトながら読み取り可能なバーコードになります。値を大きくすると全体幅が広がり、小さくするとバーコードが密になります。この値はプリンターの DPI や画面解像度に合わせて調整してください。

---

## バーコード画像の生成 – 列数とフォーマットの選択

PDF417 では列数を指定でき、これがバーコードの高さと幅のバランスに影響します。列数が少ないとバーコードは高くなり、列数が多いと幅が広くなります。

```csharp
// Step 3: Set the number of columns for the PDF417 code
barcodeGenerator.Parameters.Barcode.Pdf417.Columns = 3;
```

列を設定した後、サポートされている任意のフォーマット（PNG、JPEG、BMP など）で画像を生成できます。PNG はロスレスで、ほとんどの UI シナリオに適しています。

---

## バーコードサイズの縮小 – コンパクトモードの有効化

フットプリントを小さくしたい場合は、バーコードを切り詰めて **コンパクトモード** を有効にします。これにより不要な余白が除去され、データの完全性を損なうことなく最終画像サイズが縮小されます。

```csharp
// Step 4: Enable compact mode by truncating the barcode (reduces size)
barcodeGenerator.Parameters.Barcode.Pdf417.Truncate = true;
```

*Tip*: コンパクトモードは、画面領域が限られたモバイルアプリケーションで特に有用です。

---

## 生成したバーコードの保存 – 最終ステップ

最後に、バーコードをファイルに書き出します。`Save` メソッドはファイルパスと画像フォーマットの列挙型を受け取ります。

```csharp
// Step 5: Save the generated barcode as a PNG image
string outputPath = @"C:\Barcodes\CompactPdf417.png";
barcodeGenerator.Save(outputPath, BarCodeImageFormat.Png);
```

プログラムを実行すると、`CompactPdf417.png` に、設定したサイズを反映した鮮明な PDF417 バーコードが保存されます。

---

## 完全な実行可能サンプル

すべての要素を組み合わせると、コピーして貼り付け、実行できる自己完結型プログラムが得られます。

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Create the generator with the desired text
        BarcodeGenerator barcodeGenerator = new BarcodeGenerator(
            EncodeTypes.Pdf417,
            "Åspóse.Barcóde©");

        // Set module size (how to set barcode size)
        barcodeGenerator.Parameters.Barcode.XDimension.Pixels = 2;

        // Choose column count (affects overall dimensions)
        barcodeGenerator.Parameters.Barcode.Pdf417.Columns = 3;

        // Reduce visual footprint (how to reduce barcode size)
        barcodeGenerator.Parameters.Barcode.Pdf417.Truncate = true;

        // Save as PNG (how to generate barcode image)
        string outputPath = @"C:\Barcodes\CompactPdf417.png";
        barcodeGenerator.Save(outputPath, BarCodeImageFormat.Png);

        Console.WriteLine($"Barcode saved to {outputPath}");
    }
}
```

**Expected output**（期待される出力）: コンソールにファイルパスが表示され、PNG 画像には文字列 `"Åspóse.Barcóde©"` をエンコードしたコンパクトな PDF417 バーコードが表示されます。

---

## よくある質問とエッジケースの対処

| 質問 | 回答 |
|----------|--------|
| *単一の PDF417 シンボルが保持できる文字数をデータが超える場合はどうなりますか？* | PDF417 は自動的にデータを複数の行に分割します。`Columns` を増やすか、ライブラリに行オーバーフローを任せてください。 |
| *エラー訂正レベルを変更できますか？* | はい。`barcodeGenerator.Parameters.Barcode.Pdf417.ErrorLevel = Pdf417ErrorLevel.Level3;` のように設定します（Level0〜Level8）。レベルが高いほど冗長性が増しますが、サイズも大きくなります。 |
| *背景を透明にしたバーコードはどう生成しますか？* | `Save` を呼び出す前に `barcodeGenerator.Parameters.Barcode.BackgroundColor = System.Drawing.Color.Transparent;` を設定します。 |
| *Unicode はサポートされていますか？* | もちろんです。例では `Å` や `©` などの文字を使用しています。ライブラリは内部で UTF‑8 にエンコードします。 |
| *PNG の代わりに JPEG が必要な場合はどうすればよいですか？* | `BarCodeImageFormat.Png` を `BarCodeImageFormat.Jpeg` に置き換えます。品質は `barcodeGenerator.Parameters.Image.JpegQuality` で調整できます。 |

これらの回答は、バーコード生成時に開発者がよく直面する「もしも」のシナリオを想定しています。

---

## ベストプラクティスとパフォーマンスのヒント

* **ジェネレータを再利用** してください。ループで多数のバーコードを作成する場合、オブジェクトを再生成せずに `CodeText` プロパティだけを変更します。
* 同じプリンター DPI 用にバーコードを生成する際は、**XDimension** の値をキャッシュしてサイズ再計算を避けます。
* エンコード前に **入力データを検証** してください。PDF417 は null または空文字列に対して例外をスローします。
* 使用後は **オブジェクトを破棄** してください（例: ジェネレータを `using` ブロックでラップ）。これによりネイティブリソースが速やかに解放されます。

---

## 次のステップ

これで **バーコード画像の生成方法**、**バーコードサイズの縮小方法**、**バーコードサイズの設定方法** が分かったので、関連トピックを探求できます。

* **バーコードを PDF に埋め込む** – Aspose.PDF を使用して PNG を文書ページに直接配置します。
* **PDF417 バーコードのスキャン** – 作成した画像をデコードするために Aspose.BarCode の `BarcodeReader` を統合します。
* **ASP.NET Core での動的バーコード生成** – PNG を HTTP 応答として返し、オンザフライでレンダリングします。

これらの拡張は本ガイドで取り上げた概念を基にしており、バーコードワークフローの有用性を拡大します。

---

## 結論

これで C# で **PDF417 バーコードを生成** するための完全な本番対応手法が手に入りました。モジュール寸法、列数、コンパクトモードを設定することで **バーコードサイズの設定方法** と **バーコードサイズの縮小方法** を制御でき、`Save` 呼び出しにより PNG 形式で **バーコード画像の生成方法** が示されます。さまざまな設定を試し、コードを自分のサービスに統合し、外部ツールなしで信頼性の高いバーコード生成を楽しんでください。

## 次に学ぶべきことは？

以下のチュートリアルは、本ガイドで示した手法を基にした密接に関連するトピックを扱っています。各リソースには、ステップバイステップの解説付きの完全な動作コード例が含まれており、追加の API 機能を習得し、プロジェクトで代替実装アプローチを検討するのに役立ちます。

- [C# で PDF417 バーコードを生成し、バーコードサイズを設定する方法](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-and-set-barcode-size/)
- [C# で PDF417 バーコードを生成する – ステップバイステップガイド](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-step-by-step-guide/)
- [C# でマイクロ PDF417 バーコードを生成する – ステップバイステップガイド](/barcode/english/net/compact-pdf417-encoding/how-to-generate-micro-pdf417-barcode-in-c-step-by-step-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}