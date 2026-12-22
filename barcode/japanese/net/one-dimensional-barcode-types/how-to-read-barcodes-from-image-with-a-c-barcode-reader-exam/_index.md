---
category: general
date: 2026-12-22
description: C#で画像からバーコードを読み取る方法を、Macro PDF417 フィールドに対応した完全なバーコードリーダーの例を使って学びましょう。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- read barcodes from image
- c# barcode reader example
- macro pdf417 decoding
- barcode processing C#
- Aspose.BarCode tutorial
language: ja
lastmod: 2026-12-22
og_description: C# を使用したフルバーコードリーダーの例で画像からバーコードを読み取ります。ステップバイステップのガイドに従って Macro PDF417
  をデコードし、拡張フィールドにアクセスします。
og_image_alt: Screenshot showing C# console output after reading barcodes from an
  image
og_title: C#で画像からバーコードを読み取る – 完全なバーコードリーダーの例
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Learn how to read barcodes from image in C# using a complete barcode
    reader example that handles Macro PDF417 fields.
  headline: How to read barcodes from image with a C# barcode reader example
  type: TechArticle
tags:
- barcode
- C#
- image processing
title: C# バーコードリーダーの例で画像からバーコードを読み取る方法
url: /ja/net/one-dimensional-barcode-types/how-to-read-barcodes-from-image-with-a-c-barcode-reader-exam/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# C# バーコードリーダーの例で画像からバーコードを読み取る方法

.NET アプリケーションで **画像からバーコードを読み取る** 必要がある場合、このガイドではすぐに実行できる C# バーコードリーダーの例を示します。チュートリアルの最後までに、Macro PDF417 バーコードをデコードし、基本データを出力し、拡張 Macro PDF417 フィールドを抽出するコンソールプログラムが完成します。

画像からバーコードを読み取ることは、在庫管理システム、文書のデジタル化、モバイルスキャンアプリなどで一般的な要件です。ここで示す手法は、バーコードライブラリがサポートする任意の画像ファイルで動作し、他のバーコードシンボルにも適用できます。

## 前提条件

開始する前に、以下が揃っていることを確認してください：

* .NET 6 SDK 以降がインストールされていること（コードは .NET Framework 4.7.2+ でもコンパイル可能）
* Visual Studio 2022、Visual Studio Code、Rider などの C# 開発環境
* **Aspose.BarCode for .NET** NuGet パッケージ（`BarCodeReader`、`DecodeType`、`BarCodeResult` クラスを提供）
* Macro PDF417 バーコードを含む画像ファイル（例: `MacroPdf417.png`）

プロジェクトにライブラリを追加するには、次のコマンドを実行します：

```bash
dotnet add package Aspose.BarCode
```

## 画像からバーコードを読み取る – リーダーの設定

新しいコンソールプロジェクトを作成し、バーコードライブラリを参照します。

```bash
dotnet new console -n BarcodeReaderDemo
cd BarcodeReaderDemo
dotnet add package Aspose.BarCode
```

`Program.cs` を開き、必要な `using` ディレクティブを追加します：

```csharp
using System;
using Aspose.BarCode.BarCodeRecognition;
```

これらの名前空間により、使用する `BarCodeReader`、`DecodeType`、および結果クラスが利用可能になります。

## 手順 1: Macro PDF417 画像用に C# バーコードリーダーを初期化する

画像ファイルを指し示し、ライブラリに対象のシンボルを指定する `BarCodeReader` インスタンスを作成します。

```csharp
// Path to the image that contains the Macro PDF417 barcode
const string imagePath = @"YOUR_DIRECTORY\MacroPdf417.png";

// Create a barcode reader configured for Macro PDF417
using (BarCodeReader macroReader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
{
    // The reader is ready – proceed to decode the image
}
```

*なぜ重要か*: `DecodeType.MacroPdf417` を指定することでスキャン対象を Macro PDF417 形式に限定でき、パフォーマンスが向上し、他のバーコードタイプからの誤検出を防ぎます。

## 手順 2: 画像内に存在するすべてのバーコードをデコードする

1 つの画像に複数の Macro PDF417 シンボルが含まれることがあります。`ReadBarCodes()` が返すコレクションを反復処理して、各シンボルを処理します。

```csharp
// Decode every barcode found in the image
foreach (BarCodeResult barcode in macroReader.ReadBarCodes())
{
    // Process each barcode instance
}
```

`ReadBarCodes()` は `IEnumerable<BarCodeResult>` を返し、`using` ブロック内で安全に列挙できます。

## 手順 3: 基本的なバーコード情報を出力する

ループ内で、最も一般的なフィールドであるタイプ名とデコードされたテキストを出力します。

```csharp
Console.WriteLine($"CodeType: {barcode.CodeTypeName}");
Console.WriteLine($"CodeText: {barcode.CodeText}");
```

`CodeTypeName` は正確なシンボル名（例: “MacroPdf417”）を示し、`CodeText` はバーコードにエンコードされた生データを含みます。

## 手順 4: Macro PDF417 固有の拡張フィールドにアクセスする

Macro PDF417 は、マルチセグメント文書の再構築に役立つメタデータを追加します。Aspose.BarCode SDK はこれらのフィールドを `Extended.Pdf417` プロパティで公開しています。

```csharp
Console.WriteLine($"MacroPdf417FileID: {barcode.Extended.Pdf417.MacroPdf417FileID}");
Console.WriteLine($"MacroPdf417SegmentID: {barcode.Extended.Pdf417.MacroPdf417SegmentID}");
Console.WriteLine($"MacroPdf417SegmentCount: {barcode.Extended.Pdf417.MacroPdf417SegmentCount}");
Console.WriteLine($"MacroPdf417FileName: {barcode.Extended.Pdf417.MacroPdf417FileName}");
```

*これらのフィールドが有用な理由*  

* **MacroPdf417FileID** は、すべてのセグメントにわたる論理ファイルを一意に識別します。  
* **MacroPdf417SegmentID** は現在のセグメントのシーケンス番号を示します。  
* **MacroPdf417SegmentCount** はファイルに含まれるセグメント数を示します。  
* **MacroPdf417FileName** は元のファイル名を保持し、再構築に利用できます。

## 完全に実行可能なサンプル

以下は、すべての手順を組み合わせた完全な `Program.cs` ファイルです。`YOUR_DIRECTORY` を画像への実際のパスに置き換えてください。

```csharp
using System;
using Aspose.BarCode.BarCodeRecognition;

namespace BarcodeReaderDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // Path to the image that contains the Macro PDF417 barcode
            const string imagePath = @"YOUR_DIRECTORY\MacroPdf417.png";

            // Create a barcode reader configured for Macro PDF417
            using (BarCodeReader macroReader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
            {
                // Decode every barcode found in the image
                foreach (BarCodeResult barcode in macroReader.ReadBarCodes())
                {
                    // Basic information
                    Console.WriteLine($"CodeType: {barcode.CodeTypeName}");
                    Console.WriteLine($"CodeText: {barcode.CodeText}");

                    // Extended Macro PDF417 fields
                    Console.WriteLine($"MacroPdf417FileID: {barcode.Extended.Pdf417.MacroPdf417FileID}");
                    Console.WriteLine($"MacroPdf417SegmentID: {barcode.Extended.Pdf417.MacroPdf417SegmentID}");
                    Console.WriteLine($"MacroPdf417SegmentCount: {barcode.Extended.Pdf417.MacroPdf417SegmentCount}");
                    Console.WriteLine($"MacroPdf417FileName: {barcode.Extended.Pdf417.MacroPdf417FileName}");


## 次に学ぶべきことは？

以下のチュートリアルは、本ガイドで示した手法を基にした密接に関連するトピックを取り上げています。各リソースには、ステップバイステップの解説と完全な動作コード例が含まれており、追加の API 機能を習得し、独自プロジェクトで代替実装アプローチを検討するのに役立ちます。

- [c# バーコードリーダーチュートリアル – GroupDocs.Barcode を使用して Macro PDF417 バーコードをステップバイステップで読み取る](/barcode/english/net/compact-pdf417-encoding/c-barcode-reader-tutorial-read-macro-pdf417-barcodes-step-by/)
- [Aspose.BarCode を使用した C# での Macro PDF417 バーコードの読み取り方法](/barcode/english/net/compact-pdf417-encoding/how-to-read-macro-pdf417-barcode-in-c-with-aspose-barcode/)
- [C# で PDF417 バーコードをデコードし、バーコード画像を読み取る方法](/barcode/english/net/compact-pdf417-encoding/how-to-decode-pdf417-barcodes-in-c-and-read-barcode-image-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}