---
category: general
date: 2026-11-30
description: C#でQRバーコードの作成方法、QRコード画像の生成方法、ECIエンコーディングの有効化方法を学びましょう。ステップバイステップのガイドと完全なソースコード付き。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create qr barcode
- generate qr code image
- how to generate qr
- how to export qr
- how to enable eci
language: ja
lastmod: 2026-11-30
og_description: この完全なチュートリアルでC#を使ってQRバーコードを作成しましょう。QRコード画像の生成方法、ECIエンコーディングの有効化、そして結果のエクスポート方法を学べます。
og_image_alt: Screenshot showing a generated QR barcode created with C# code
og_title: C#でQRコードを作成 – 画像の生成とエクスポートの完全ガイド
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Learn how to create QR barcode, generate QR code image, and enable
    ECI encoding in C#. Step‑by‑step guide with full source code.
  headline: How to create QR barcode and export it as an image in C#
  type: TechArticle
tags:
- QR code
- C#
- BarcodeGenerator
title: C#でQRコードを作成し、画像としてエクスポートする方法
url: /ja/python-java/general/how-to-create-qr-barcode-and-export-it-as-an-image-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# C# で QR バーコードを作成し画像としてエクスポートする方法

マーケティングキャンペーン、在庫システム、認証フローなどで **QR バーコードを作成** する必要がある場合、本ガイドではその手順を正確に示します。QR コード画像の生成、UTF‑8 文字用の ECI の有効化、結果を PNG ファイルとしてエクスポートする方法を、Aspose.BarCode ライブラリの **BarcodeGenerator** クラスを使って解説します。

チュートリアルの最後には、ウェブページに埋め込んだり、ラベルに印刷したり、メールで送信したりできる鮮明な QR 画像を生成する、すぐに実行できる C# プログラムが完成します。また、QR ペイロードに非 ASCII テキストが含まれる場合に一般的に必要となる **ECI の有効化方法** についても説明します。

## 前提条件

* .NET 6.0 以降（コードは .NET Framework 4.7+ でも動作します）
* Visual Studio 2022 または任意の C# IDE
* **Aspose.BarCode for .NET** NuGet パッケージ (`Install-Package Aspose.BarCode`)

追加の設定は不要です。ライブラリが標準で QR エンコードを処理します。

## 手順 1: QR バーコードジェネレータの作成 – **create qr barcode** のコア

最初の操作は、`EncodeTypes.QR` タイプとエンコードしたいテキストを指定して `BarcodeGenerator` のインスタンスを作成することです。

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Step 1: Create a QR barcode generator with the desired text
        BarcodeGenerator generator = new BarcodeGenerator(EncodeTypes.QR, "Example text");
```

*このステップの理由は？*  
`BarcodeGenerator` はすべてのバーコード作成タスクのエントリーポイントです。`EncodeTypes.QR` を渡すことで、ライブラリに QR マトリックスの生成を指示し、第二引数でペイロードを提供します。これが **create QR barcode** の本質的な部分です。

## 手順 2: モジュールサイズの設定 – **generate QR code image** 時の可読性向上

QR コードはモジュールと呼ばれる小さな正方形で構成されています。ピクセル寸法（`XDimension.Pixels`）を調整することで、最終画像内の各モジュールの大きさを制御できます。

```csharp
        // Step 2: Set the module size (pixel dimension) for better readability
        generator.Parameters.Barcode.XDimension.Pixels = 4;
```

`4` ピクセル/モジュールの値は、典型的な短いペイロードの場合、200 × 200 ピクセルの画像を生成し、ファイルサイズとスキャン信頼性のバランスが取れます。印刷物を大きくしたい場合は値を上げ、画面上でコンパクトに表示したい場合は下げることができます。

## 手順 3: ECI エンコーディングの有効化 – **how to enable eci** の答え

ECI（Extended Channel Interpretation）は、QR スキャナにデータが特定の文字セット（例: UTF‑8）を使用していることを通知します。ペイロードにアクセント文字、絵文字、または非 ASCII 記号が含まれる場合に重要です。

```csharp
        // Step 3: Enable ECI encoding mode and specify UTF‑8 as the character set
        generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ECIEncoding;
        generator.Parameters.Barcode.QR.QrECIEncoding = ECIEncodings.UTF8;
```

*なぜ ECI を有効にするのか？*  
ECI が無い場合、QR リーダーは ISO‑8859‑1 と仮定し、多言語テキストが破損する可能性があります。`QrEncodeMode` を `ECIEncoding` に設定し、`UTF8` を選択することで、エンコードされたバイト列が元の文字列と一致することが保証されます。

## 手順 4: QR コード画像の保存 – **how to export qr** の最終ステップ

ジェネレータの設定が完了したら、単に `Save` を呼び出すだけです。このメソッドはファイルパスと画像フォーマットの列挙値を受け取ります。

```csharp
        // Step 4: Save the generated QR code image to a file
        generator.Save("QrEncodeModeECIEncoding.png", BarCodeImageFormat.Png);
    }
}
```

PNG 形式はエッジを鮮明に保ち、スキャナに好まれます。ファイル `QrEncodeModeECIEncoding.png` はプロジェクトの出力フォルダー（通常は `bin\Debug\net6.0`）に生成されます。

## 完全な例 – **create qr barcode** から実用的な画像まで

すべての要素を組み合わせた、完全で自己完結型のプログラムは以下の通りです：

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Create a QR barcode generator with the desired text
        BarcodeGenerator generator = new BarcodeGenerator(EncodeTypes.QR, "Пример текста с Unicode 🚀");

        // Adjust module size for clearer rendering
        generator.Parameters.Barcode.XDimension.Pixels = 5;

        // Enable ECI encoding (UTF‑8) to support Unicode characters
        generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ECIEncoding;
        generator.Parameters.Barcode.QR.QrECIEncoding = ECIEncodings.UTF8;

        // Export the QR code as a PNG image
        generator.Save("UnicodeQr.png", BarCodeImageFormat.Png);
    }
}
```

### 期待される出力

プログラムを実行すると `UnicodeQr.png` が作成されます。ファイルを開くと標準的な QR マトリックスが表示され、スマートフォンでスキャンすると以下の内容がデコードされます：

```
Пример текста с Unicode 🚀
```

私たちが **ECI を有効化** したため、スキャナはキリル文字とロケット絵文字を正しく表示します。

## 異なるフォーマットで QR コード画像を生成する方法

PNG の代わりに JPEG、BMP、SVG が必要な場合は、`BarCodeImageFormat` 引数を変更するだけです：

```csharp
generator.Save("QrCode.jpg", BarCodeImageFormat.Jpeg);
generator.Save("QrCode.svg", BarCodeImageFormat.Svg);
```

すべてのフォーマットで同じエンコード設定が保持されるため、**how to generate QR** は画像タイプに関係なく一貫しています。

## Web アプリケーション向けに QR をエクスポートする方法

Web API では QR 画像をバイト配列として返すことが一般的です。前述のコードを以下のように適用できます：

```csharp
using System.IO;

// Generate the image in memory
using (MemoryStream ms = new MemoryStream())
{
    generator.Save(ms, BarCodeImageFormat.Png);
    byte[] qrBytes = ms.ToArray();

    // Example: write the bytes to an ASP.NET Core response
    // context.Response.ContentType = "image/png";
    // await context.Response.Body.WriteAsync(qrBytes);
}
```

このスニペットは、ファイルシステムに触れずにサーバー側エンドポイントから **how to export QR** する方法に答えています。

## よくある落とし穴とベストプラクティス

| Issue | Why it happens | Fix |
|-------|----------------|-----|
| スキャナが文字化けしたテキストを返す | ペイロードに Unicode が含まれる場合に ECI が有効化されていない | `QrEncodeMode = ECIEncoding` と `QrECIEncoding = UTF8` を設定する |
| 拡大縮小後に画像がぼやける | `XDimension.Pixels` の値が低い | 保存前にピクセル寸法を増やす（例: `6` または `8`） |
| ファイルパスで `UnauthorizedAccessException` がスローされる | アプリの書き込み可能ディレクトリ外に書き込もうとしている | 相対パスまたは `%TEMP%` フォルダーを使用する |
| PNG ファイルサイズが大きい | モジュールサイズが大きく、圧縮が行われていない | 非可逆圧縮のために `BarCodeImageFormat.Jpeg` を使用するか、`XDimension` を下げる |

### プロのコツ

物理メディアに印刷するために **QR バーコードを作成** する場合は、ベクターフォーマット（`Svg`）を生成し、ラスタライズはプリンターに任せましょう。ベクター画像はサイズを変えても鮮明さを失わず、どのサイズでも QR がスキャン可能であることを保証します。

## 次のステップ

* カスタムカラー（`generator.Parameters.Barcode.ForeColor = Color.Blue;`）で **Generate QR code image** を生成する。
* `generator.Parameters.Barcode.QR.QrLogo` を使用して QR の中心にロゴを追加する。
* 同じ `BarcodeGenerator` クラスを使って他のバーコードタイプ（DataMatrix、PDF417）を探索する。

**create QR barcode**、**generate QR code image**、**how to enable ECI**、そして **how to export QR** を習得すれば、堅牢で多言語対応の QR コードを任意の .NET アプリケーションに組み込むことができます。

---

## 次に学ぶべきことは？

以下のチュートリアルは、本ガイドで示した手法を基にした密接に関連するトピックを取り上げています。各リソースには、ステップバイステップの解説と完全な動作コード例が含まれており、追加の API 機能を習得し、プロジェクトで代替実装アプローチを検討するのに役立ちます。

- [Python で Aspose.Barcode を使用して QR コード画像を生成する方法 – 完全ガイド](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)
- [Java で Aspose.BarCode ライブラリを使用して QR コードを生成する方法](/barcode/english/java/barcode-rendering-techniques/)
- [C# で PDF417 バーコード画像を作成する方法 – 完全ガイド](/barcode/english/net/compact-pdf417-encoding/generate-pdf417-barcode-in-c-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}