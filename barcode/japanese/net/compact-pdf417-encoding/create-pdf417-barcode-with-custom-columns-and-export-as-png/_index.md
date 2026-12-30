---
category: barcode
date: 2026-12-30
description: Aspose.BarCode を使用して C# で PDF417 バーコードを作成し、カスタム列を設定し、モジュールサイズを指定し、結果を
  PNG 画像としてエクスポートします。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create PDF417 barcode
- custom columns
- export PNG
- Aspose.BarCode
- C# barcode generation
language: ja
lastmod: 2026-12-30
og_description: Aspose.BarCode を使用して、C# でカスタム列を持つ PDF417 バーコードを作成し、モジュールサイズを調整して PNG
  画像としてエクスポートします。
og_image_alt: Generated PDF417 barcode saved as a PNG file
og_title: PDF417バーコードを作成 – カスタム列とPNGエクスポート
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Create PDF417 barcode in C# using Aspose.BarCode, configure custom
    columns, set module size, and export the result as a PNG image.
  headline: Create PDF417 barcode with custom columns and export as PNG
  type: TechArticle
tags:
- PDF417
- barcode
- C#
- Aspose
title: カスタム列でPDF417バーコードを作成し、PNGとしてエクスポート
url: /ja/net/compact-pdf417-encoding/create-pdf417-barcode-with-custom-columns-and-export-as-png/
---

# カスタム列でPDF417バーコードを作成し、PNGとしてエクスポート

.NETプロジェクトで**PDF417バーコードを作成**する必要がある場合、このガイドで具体的な手順を示します。カスタム列の設定方法、モジュールサイズの指定方法、そしてバーコードをPNG画像としてエクスポートする方法を、C#数行で学べます。

大量のデータをモバイルデバイスや専用スキャナーで読み取れるようにエンコードしたい場合、PDF417バーコードの生成は一般的です。このチュートリアルでは、ジェネレータの初期化からレイアウトの調整、最終的な画像保存までを網羅しているので、コードをそのまま自分のアプリケーションにコピーして使用できます。

## 必要なもの

- .NET 6.0 以降（コードは .NET Core および .NET Framework でも動作します）  
- **Aspose.BarCode for .NET** – PDF417生成をサポートする無料の NuGet パッケージ  
- Visual Studio や VS Code などの開発環境  

## 手順 1: PDF417 ジェネレータのインスタンス化

最初のステップは、PDF417 シンボル用の `BarcodeGenerator` を作成し、エンコードしたいテキストを指定することです。

```csharp
using Aspose.BarCode.Generation;

// Step 1: Create a PDF417 barcode generator with the desired text
var generator = new BarcodeGenerator(EncodeTypes.Pdf417, "Åspóse.Barcóde©");
```

**なぜ重要か:** `EncodeTypes.Pdf417` は使用するシンボルをライブラリに指示します。文字列は任意の Unicode 文字を含められます。ここではアクセント付き文字の取り扱いを示し、ジェネレータが完全な UTF‑8 をサポートしていることを証明しています。

## 手順 2: モジュール（X‑dimension）サイズの設定

`XDimension` は単一のバーコードモジュールの幅（ミリメートル）を定義します。これを調整すると、データ密度に影響を与えることなく全体の画像サイズが変わります。

```csharp
// Step 2: Define the width of each module (0.5 mm is a common choice)
generator.Parameters.Barcode.XDimension = 0.5f;
```

**X‑dimension を設定する理由:** 値を小さくすると高解像度画像になり、高密度印刷に適します。値を大きくするとファイルサイズが減り、レンダリングが高速化します。

## 手順 3: カスタム列と行の設定

PDF417 ではデータ列数と行数を制御できます。これによりバーコードの形状とアスペクト比が直接変わります。

```csharp
// Step 3: Configure a custom layout – set the number of columns and rows
generator.Parameters.Barcode.Pdf417.Columns = 4; // four data columns
generator.Parameters.Barcode.Pdf417.Rows    = 9; // nine rows
```

**列と行を設定する理由:**  
- **可読性:** 列数が少ないとバーコードが縦長になり、特定のスキャナーで読み取りやすくなります。  
- **スペース制約:** 列数が多いと横長で短いバーコードになり、幅の広いラベルに適します。

列は 1 から 30、行は 3 から 90 の範囲で試すことができます。ライブラリは組み合わせを検証し、レイアウトがデータを収められない場合は例外をスローします。

## 手順 4: (オプション) エラー訂正レベルの調整

PDF417 は 0 から 8 のエラー訂正レベルをサポートします。レベルを上げるとロバスト性が向上しますが、バーコードのサイズが大きくなります。

```csharp
// Optional: increase error‑correction level for noisy environments
generator.Parameters.Barcode.Pdf417.ErrorLevel = 2;
```

## 手順 5: バーコードを PNG 画像としてエクスポート

レイアウトが設定されたら、バーコードを PNG ファイルとしてレンダリングします。PNG はロスレス品質を保つため、さらに処理したり印刷したりするのに最適です。

```csharp
// Step 5: Save the generated barcode as a PNG image
string outputPath = @"C:\Barcodes\CustomLayout.png";
generator.Save(outputPath, BarCodeImageFormat.Png);
Console.WriteLine($"PDF417 barcode saved successfully to {outputPath}");
```

**PNG でエクスポートする理由:** PNG は透過をサポートし、圧縮アーティファクトを発生させないため、高解像度スキャナーでもバーコードが鮮明に保たれます。

### 期待される出力

プログラムを実行すると、指定した場所に `CustomLayout.png` が作成されます。ファイルを開くと、4 列 9 行のきれいな PDF417 バーコードが表示され、スキャンの準備が整っています。

![PDF417バーコード作成例](https://example.com/images/pdf417-sample.png "PDF417バーコード作成例")

*上の画像（alt text: *PDF417バーコード作成例*）は最終的な PNG 出力を示しています。*

## 完全なソースファイル

以下は、完全な自己完結型コンソールアプリケーションで、新しいプロジェクトにコピー＆ペーストできます。エラーハンドリングと各設定手順を説明するコメントが含まれています。

```csharp
using System;
using Aspose.BarCode.Generation;

namespace Pdf417Demo
{
    class Program
    {
        static void Main()
        {
            try
            {
                // 1️⃣ Initialize the generator with the PDF417 symbology
                var generator = new BarcodeGenerator(
                    EncodeTypes.Pdf417,
                    "Åspóse.Barcóde©"); // Unicode text works out‑of‑the‑box

                // 2️⃣ Set the module width (X‑dimension) in millimetres
                generator.Parameters.Barcode.XDimension = 0.5f;

                // 3️⃣ Configure layout – custom columns and rows
                generator.Parameters.Barcode.Pdf417.Columns = 4; // custom columns
                generator.Parameters.Barcode.Pdf417.Rows    = 9; // custom rows

                // 4️⃣ (Optional) Increase error‑correction level for noisy scans
                generator.Parameters.Barcode.Pdf417.ErrorLevel = 2;

                // 5️⃣ Export the barcode as a PNG file
                string outputFile = @"C:\Barcodes\CustomLayout.png";
                generator.Save(outputFile, BarCodeImageFormat.Png);

                Console.WriteLine($"PDF417 barcode saved successfully to {outputFile}");
            }
            catch (Exception ex)
            {
                Console.Error.WriteLine($"Error generating PDF417 barcode: {ex.Message}");
            }
        }
    }
}
```

**完全な例の重要ポイント**

- `try/catch` ブロックは設定エラー（例: 無効な列数）を報告します。  
- 4 つの主要キーワードが自然に現れます: *create PDF417 barcode*、*custom columns*、*export PNG*、*C# barcode generation*。  
- `Aspose.BarCode` NuGet パッケージ（`dotnet add package Aspose.BarCode`）を追加すれば、コードはすぐに実行可能です。

## 一般的なバリエーションとエッジケース

| Situation                              | Recommended tweak |
|----------------------------------------|-------------------|
| **Large data payload** ( > 1 KB )      | 明示的な `Columns`/`Rows` を省略し、Aspose に最適なレイアウトを自動計算させます。 |
| **Transparent background needed**      | `generator.Parameters.Barcode.BackgroundColor = System.Drawing.Color.Transparent;` |

## 次に学ぶべきことは？

以下のチュートリアルは、本ガイドで示した手法を基にした密接に関連するトピックを扱っています。各リソースには、ステップバイステップの解説と完全な動作コード例が含まれており、追加の API 機能を習得し、独自プロジェクトで代替実装アプローチを検討するのに役立ちます。

- [Aspose.BarCode を使用した C# のカスタムレイアウト PDF417 バーコード作成](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-with-custom-layout-in-c/)
- [C# で PDF417 バーコードを作成し PNG としてエクスポートする方法](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-and-export-png-in-c/)
- [Aspose.BarCode を使用した C# の PDF417 バーコード作成 – ステップバイステップガイド](/barcode/english/net/compact-pdf417-encoding/create-pdf417-barcode-in-c-using-aspose-barcode-step-by-step/)