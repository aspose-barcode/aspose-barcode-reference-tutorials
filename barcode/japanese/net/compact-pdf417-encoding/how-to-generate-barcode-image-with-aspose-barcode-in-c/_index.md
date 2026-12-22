---
category: general
date: 2026-12-22
description: Aspose.BarCode for .NET を使用してバーコード画像を生成する方法。MacroPdf417 フィールドを持つ PDF417
  バーコードを作成し、PNG として保存する方法を学びます。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to generate barcode image
- how to create pdf417 barcode
- Aspose.BarCode C#
- MacroPdf417 example
- barcode image PNG
language: ja
lastmod: 2026-12-22
og_description: .NET 用 Aspose.BarCode を使用してバーコード画像を生成し、MacroPdf417 PNG を作成する方法。完全なステップバイステップのチュートリアルをご覧ください。
og_image_alt: Screenshot of a generated MacroPdf417 barcode image produced by Aspose.BarCode
  in C#
og_title: Aspose.BarCodeでバーコード画像を生成する方法 – C# ガイド
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: How to generate barcode image using Aspose.BarCode for .NET. Learn
    to create a PDF417 barcode with MacroPdf417 fields and save it as PNG.
  headline: How to generate barcode image with Aspose.BarCode in C#
  type: TechArticle
tags:
- barcode
- C#
- Aspose
- PDF417
title: C#でAspose.BarCodeを使用してバーコード画像を生成する方法
url: /ja/net/compact-pdf417-encoding/how-to-generate-barcode-image-with-aspose-barcode-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose.BarCode を使用した C# でのバーコード画像生成方法

ドキュメント自動化ワークフローで **バーコード画像の生成方法** が必要な場合、本ガイドでは正確な手順を示します。また、MacroPdf417 仕様に準拠した **pdf417 バーコードの作成方法** も、単一の自己完結型 C# プログラムで学べます。

バーコード画像の生成は、出荷ラベル、在庫管理システム、またはセキュア文書を作成する際に一般的な要件です。このチュートリアルを終える頃には、完全に構成された MacroPdf417 シンボルを含む PNG ファイルを出力するコンソール アプリケーションが実行可能な状態になります。

## 前提条件

開始する前に、以下がインストールされていることを確認してください。

* .NET 6.0 SDK 以降  
* Visual Studio 2022（または .NET をサポートする任意の IDE）  
* **Aspose.BarCode for .NET** の有効ライセンス（開発目的であれば無料トライアルで可）

プロジェクトに Aspose.BarCode NuGet パッケージを追加します:

```bash
dotnet add package Aspose.BarCode
```

このパッケージは、本チュートリアル全体で使用する `BarcodeGenerator` クラスを提供します。

## MacroPdf417 の概要

MacroPdf417 は標準的な PDF417 2‑D バーコードの拡張です。大容量データを複数のバーコード シンボルに分割し、後で再構成できるようにします。設定するマクロ フィールド（ファイル ID、セグメント ID、総セグメント数など）により、スキャナはシンボル間の関係を認識できます。

Aspose.BarCode はこれらのフィールドを `Parameters.Barcode.Pdf417` プロパティ グループで公開しているため、値を割り当てるだけでライブラリがエンコードとチェックサム計算を処理します。

## 手順 1: バーコード画像の生成 – ジェネレータの作成

最初のステップは、**MacroPdf417** シンボリティを指定した `BarcodeGenerator` インスタンスを作成し、エンコードしたいテキストを渡すことです。テキストには Unicode 文字を含めることができ、ライブラリはデフォルトでサポートします。

```csharp
using Aspose.BarCode.Generation;
using Aspose.BarCode;

// Create a generator for MacroPdf417 with Unicode text
using (BarcodeGenerator generator = new BarcodeGenerator(EncodeTypes.MacroPdf417, "Åspóse.Barcóde©"))
{
    // The generator is now ready for further configuration
```

> **重要ポイント:** 正しい `EncodeTypes` でジェネレータをインスタンス化すると、エンジンはデータを MacroPdf417 シンボルとして扱います。Unicode 文字列の例は、追加の手順なしで非 ASCII 文字を処理できることを示しています。

## 手順 2: バーコード画像の生成 – 基本的な外観の定義

読み取り可能なバーコードには適切なモジュール サイズと列数が必要です。`XDimension` プロパティは単一モジュール（最小のバーまたはスペース）の幅を制御します。`Columns` を調整すると全体の形状とデータ容量が変わります。

```csharp
    // Define basic appearance
    generator.Parameters.Barcode.XDimension = 2.0;   // width of a single module in points
    generator.Parameters.Barcode.Pdf417.Columns = 5; // number of columns in the symbol
```

> **プロのコツ:** `XDimension` を 2 ポイントに設定すると、画面表示用 PNG に最適です。高解像度の印刷出力が必要な場合はこの値を上げてください。

## 手順 3: pdf417 バーコードの作成 – MacroPdf417 固有フィールドの設定

MacroPdf417 ではいくつかの補助フィールドが必要です。これらは通常の PDF417 ではオプションですが、データを複数のバーコードに分割する場合はマクロ対応シンボルとして必須になります。

```csharp
    // MacroPdf417 fields
    generator.Parameters.Barcode.Pdf417.MacroPdf417FileID = 12345678;               // unique file identifier
    generator.Parameters.Barcode.Pdf417.MacroPdf417SegmentID = 12;                  // this segment's index (0‑based)
    generator.Parameters.Barcode.Pdf417.MacroPdf417SegmentsCount = 20;             // total number of segments
    generator.Parameters.Barcode.Pdf417.MacroPdf417FileName = "file01";             // logical file name
    generator.Parameters.Barcode.Pdf417.MacroPdf417Checksum = 1234;                // optional CCITT‑16 checksum
    generator.Parameters.Barcode.Pdf417.MacroPdf417FileSize = 400_000;              // file size in bytes
    generator.Parameters.Barcode.Pdf417.MacroPdf417TimeStamp = new DateTime(2019, 11, 1);
    generator.Parameters.Barcode.Pdf417.MacroPdf417Addressee = "street";
    generator.Parameters.Barcode.Pdf417.MacroPdf417Sender = "aspose";
    generator.Parameters.Barcode.Pdf417.MacroPdf417Terminator = Pdf417MacroTerminator.Set;
```

> **各フィールドが重要な理由:**  
> * `MacroPdf417FileID` は全セグメントにわたるデータセットを一意に識別します。  
> * `MacroPdf417SegmentID` はデコーダに対し、シンボルがシーケンスのどの部分かを示します。  
> * `MacroPdf417SegmentsCount` はスキャナに対し、全セットが揃ったかどうかを判断させます。  
> * `MacroPdf417Checksum` はエラー検出機能を追加し、特に大容量ファイルで有用です。

これらのフィールドのいずれかを省略すると、生成されたバーコードは有効な PDF417 にはなりますが、マクロ シンボルとしては準拠リーダで認識されません。

## 手順 4: バーコード画像の生成 – PNG ファイルの保存

最後に、バーコードを画像ファイルとして書き出します。Aspose.BarCode は PNG、JPEG、BMP、GIF、TIFF をサポートしています。PNG はロスレスで、後続の処理に最適です。

```csharp
    // Save the barcode as PNG
    generator.Save("MacroPdf417.png", BarCodeImageFormat.Png);
}
```

生成されたファイル **MacroPdf417.png** には、印刷や PDF への埋め込みに適した、はっきりとした高コントラストの MacroPdf417 シンボルが含まれます。

## 完全な実行可能サンプル

以下のコードを新しいコンソール プロジェクト（`dotnet new console`）に貼り付けて実行してください。プログラムはプロジェクトの出力フォルダーに PNG を作成します。



## 次に学ぶべきこと

以下のチュートリアルは、本ガイドで示した手法を基にした密接に関連するトピックを扱っています。各リソースには完全な動作コード例とステップバイステップの解説が含まれており、追加の API 機能を習得したり、独自プロジェクトで代替実装アプローチを検討したりするのに役立ちます。

- [How to generate a PDF417 barcode image with Aspose.BarCode in .NET](/barcode/english/net/compact-pdf417-encoding/how-to-create-barcode-image-with-aspose-barcode-pdf417/)
- [How to generate barcode image with MacroPdf417 in C#](/barcode/english/net/compact-pdf417-encoding/how-to-generate-barcode-image-with-macropdf417-in-c/)
- [How to create micro pdf417 barcode and generate PNG in C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-and-generate-png-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}