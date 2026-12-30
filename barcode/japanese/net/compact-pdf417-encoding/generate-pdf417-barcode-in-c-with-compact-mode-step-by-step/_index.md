---
category: barcode
date: 2026-12-30
description: C#でPDF417バーコードを素早く生成します。コンパクトモードの有効化、列数の設定、結果をPNG画像として保存する方法を学びましょう。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- generate PDF417 barcode in C#
- PDF417 column count
- compact mode PDF417
- Aspose.BarCode C#
- barcode image format PNG
language: ja
lastmod: 2026-12-30
og_description: Aspose.BarCode を使用して C# で PDF417 バーコードを生成します。このガイドでは、コンパクトモードの有効化、列数の設定、PNG
  画像の生成方法を示します。
og_image_alt: Compact PDF417 barcode rendered as a PNG image
og_title: C#でPDF417バーコードを生成する – コンパクトモードのチュートリアル
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Generate PDF417 barcode in C# quickly. Learn how to enable compact
    mode, set column count, and save the result as a PNG image.
  headline: Generate PDF417 barcode in C# with compact mode – step‑by‑step guide
  type: TechArticle
- description: Generate PDF417 barcode in C# quickly. Learn how to enable compact
    mode, set column count, and save the result as a PNG image.
  name: Generate PDF417 barcode in C# with compact mode – step‑by‑step guide
  steps:
  - name: '**Unicode characters not rendering** – Ensure the source string is encoded
      as UTF‑8. The `BarcodeGenerator` constructor handles this automatically, but
      if you read the text from a file, open it with `Encoding.UTF8`.'
    text: '**Unicode characters not rendering** – Ensure the source string is encoded
      as UTF‑8. The `BarcodeGenerator` constructor handles this automatically, but
      if you read the text from a file, open it with `Encoding.UTF8`.'
  - name: '**X‑dimension too small** – Values below `1` pixel can produce blurry output
      on high‑resolution printers. Stick to `1` px or higher.'
    text: '**X‑dimension too small** – Values below `1` pixel can produce blurry output
      on high‑resolution printers. Stick to `1` px or higher.'
  - name: '**Scanner incompatibility with compact mode** – Test with the actual hardware.
      If a scanner fails, set `Truncate = false` as a fallback.'
    text: '**Scanner incompatibility with compact mode** – Test with the actual hardware.
      If a scanner fails, set `Truncate = false` as a fallback.'
  - name: '**File‑path issues** – Use an absolute path or `Path.Combine(Environment.CurrentDirectory,
      "output.png")` to avoid permission errors.'
    text: '**File‑path issues** – Use an absolute path or `Path.Combine(Environment.CurrentDirectory,
      "output.png")` to avoid permission errors.'
  type: HowTo
tags:
- PDF417
- C#
- barcode
- image generation
title: C#でコンパクトモードを使用してPDF417バーコードを生成する – ステップバイステップガイド
url: /ja/net/compact-pdf417-encoding/generate-pdf417-barcode-in-c-with-compact-mode-step-by-step/
---

# Generate PDF417 barcode in C# with compact mode – step‑by‑step guide

C# で **PDF417 バーコードを生成** する必要がある場合、このガイドは実行可能な完全なソリューションをステップバイステップで案内します。Aspose.BarCode ライブラリがコンパクトな PDF417 シンボルを作成し、モジュールサイズをカスタマイズし、結果を PNG ファイルとして保存する方法を確認できます。

PDF417 バーコードの生成は、チケット、搭乗券、在庫ラベルなど大量のデータをエンコードする必要がある場面で一般的です。このチュートリアルの最後までに、数行のコードだけでコンパクトな PDF417 バーコード画像を生成するスタンドアロンのコンソール プログラムが完成します。

## What this tutorial covers

* **Aspose.BarCode** NuGet パッケージのインストール。  
* X‑dimension（モジュールサイズ）と列数の設定。  
* シンボルを切り詰めてコンパクトモードを有効化。  
* バーコードを PNG 画像として保存し、出力を検証。  

**Prerequisites**: .NET 6+ SDK、C# 対応 IDE（Visual Studio、VS Code、Rider）、および NuGet パッケージをインストールするためのインターネット接続。バーコードの事前知識は不要です。

## Step 1: Install the Aspose.BarCode library

プロジェクト フォルダーでターミナルを開き、次のコマンドを実行します。

```bash
dotnet add package Aspose.BarCode
```

`Aspose.BarCode` パッケージは、サンプルで使用する `BarcodeGenerator`、`EncodeTypes`、`BarCodeImageFormat` 列挙体を提供します。

## Step 2: Create a console‑application skeleton

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

namespace Pdf417Demo
{
    class Program
    {
        static void Main(string[] args)
        {
            GeneratePdf417();
        }

        /// <summary>
        /// Generates a compact PDF417 barcode and saves it as a PNG file.
        /// </summary>
        private static void GeneratePdf417()
        {
            // -----------------------------------------------------------------
            // Step 3: Initialise the generator with PDF417 and the payload text
            // -----------------------------------------------------------------
            var generator = new BarcodeGenerator(EncodeTypes.Pdf417, "Åspóse.Barcóde©");

            // -----------------------------------------------------------------
            // Step 4: Set the module size (X‑dimension) in pixels
            // -----------------------------------------------------------------
            generator.Parameters.Barcode.XDimension.Pixels = 2;   // 2 px per module

            // -----------------------------------------------------------------
            // Step 5: Define the column count for the PDF417 symbol
            // -----------------------------------------------------------------
            generator.Parameters.Barcode.Pdf417.Columns = 3;      // fewer columns → narrower barcode

            // -----------------------------------------------------------------
            // Step 6: Activate compact mode by truncating empty rows
            // -----------------------------------------------------------------
            generator.Parameters.Barcode.Pdf417.Truncate = true;

            // -----------------------------------------------------------------
            // Step 7: Save the generated barcode as a PNG image
            // -----------------------------------------------------------------
            string outputPath = "CompactPdf417.png";
            generator.Save(outputPath, BarCodeImageFormat.Png);

            Console.WriteLine($"PDF417 barcode saved to {outputPath}");
        }
    }
}
```

### Why each line matters

* **Initialise the generator** – `EncodeTypes.Pdf417` が PDF417 シンボルを選択します。サンプル テキストは Unicode 対応を示しており、PDF417 は任意の 8 ビット文字セットをエンコードできます。  
* **X‑dimension** – 各モジュール（最小の黒または白の正方形）の物理サイズを制御します。`2` ピクセルの値は、ほとんどの画面に適した鮮明な画像を生成します。  
* **Columns** – バーコードの幅を調整します。列数を減らすとシンボルは狭くなりますが、行数が増加します。  
* **Compact mode** – `Truncate = true` を設定すると不要なパディング行が除去され、シンボルがコンパクトになります。  
* **Save** – `Save` メソッドが画像をディスクに書き込みます。`BarCodeImageFormat.Png` はロスレス圧縮を提供し、後続の処理や印刷に最適です。

## Additional PDF417 settings you may find useful

| Setting | Description | Typical value |
|---------|-------------|---------------|
| `generator.Parameters.Barcode.Pdf417.Rows` | 最大行数。`0` にするとライブラリが自動計算します。 | `0` |
| `generator.Parameters.Barcode.Pdf417.ErrorLevel` | 誤り訂正レベル (0‑8)。数値が大きいほど冗長性が増します。 | `2` |
| `generator.Parameters.Barcode.Pdf417.SecurityLevel` | 誤り訂正コードワード数。 | `2` |
| `generator.Parameters.Barcode.Pdf417.Margin` | バーコード周囲の白い余白（ピクセル）。 | `10` |

これらの値を調整して、特定のスキャナー要件や視覚的制約に合わせてください。

## How compact mode works – deeper dive

コンパクトモードは、**最後のデータ行の後でシンボルを切り詰める** ことで機能します。ライブラリはペイロードを格納するために必要な最小行数を算出し、空のパディング行を破棄します。これにより全体の高さが削減され、画面領域が限られるモバイルチケットなどで特に有用です。

> **Pro tip:** `Truncate` を有効にしたら、必ず対象スキャナーでバーコードをテストしてください。レガシーなスキャナーの中にはフルサイズシンボルを前提としており、切り詰められたバージョンを拒否するものがあります。最新のスキャナーはコンパクト PDF417 を問題なく処理します。

## Dynamically calculating column count

特定の幅に収める必要がある場合は、目的のモジュールサイズに基づいて列数を計算します。

```csharp
int targetWidthInPixels = 300; // Approx. 2 inches at 150 dpi
int moduleSize = 2;            // Must match XDimension.Pixels
int columns = targetWidthInPixels / moduleSize;
generator.Parameters.Barcode.Pdf417.Columns = Math.Max(1, columns);
```

実行時に列数を調整することで、ラベルサイズや UI コンポーネントに合わせてバーコードを自動的に生成できます。

## Expected output

プログラムを実行すると、プロジェクト フォルダーに **CompactPdf417.png** という名前のファイルが作成されます。画像は以下のイラストに似ています。

![PNG画像としてレンダリングされたコンパクトPDF417バーコード](https://example.com/placeholder.png){: .center-image alt="PNG画像としてレンダリングされたコンパクトPDF417バーコード"}

バーコードには Unicode 文字列 `"Åspóse.Barcóde©"` が含まれ、コンパクトモードでレンダリングされているため、標準的な PDF417 シンボルよりも行数が少なくなっています。

## Common pitfalls and how to avoid them

1. **Unicode characters not rendering** – ソース文字列が UTF‑8 でエンコードされていることを確認してください。`BarcodeGenerator` コンストラクタは自動的に処理しますが、ファイルからテキストを読み込む場合は `Encoding.UTF8` で開く必要があります。  
2. **X‑dimension too small** – `1` ピクセル未満の値は高解像度プリンターでぼやけた出力になる可能性があります。`1` ピクセル以上を使用してください。  
3. **Scanner incompatibility with compact mode** – 実機ハードウェアでテストを行いましょう。スキャナーが失敗した場合は、フォールバックとして `Truncate = false` に設定します。  
4. **File‑path issues** – 絶対パスまたは `Path.Combine(Environment.CurrentDirectory, "output.png")` を使用して、権限エラーを回避してください。

## Full source code recap



## What Should You Learn Next?

以下のチュートリアルは、本ガイドで示した手法を基にした、密接に関連するトピックをカバーしています。各リソースには、ステップバイステップの解説と完全な動作コード例が含まれており、追加の API 機能を習得したり、プロジェクトで代替実装アプローチを検討したりするのに役立ちます。

- [Generate PDF417 Barcodes with Aspose.BarCode for .NET – Compact PDF417 Encoding](/barcode/english/net/compact-pdf417-encoding/)
- [Generate PDF417 barcode as PNG in C# – step‑by‑step guide](/barcode/english/net/compact-pdf417-encoding/generate-pdf417-barcode-as-png-in-c-step-by-step-guide/)
- [How to generate micro pdf417 barcode in C# – step‑by‑step guide](/barcode/english/net/compact-pdf417-encoding/how-to-generate-micro-pdf417-barcode-in-c-step-by-step-guide/)