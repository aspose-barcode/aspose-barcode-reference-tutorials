---
category: general
date: 2026-11-30
description: Aspose.BarCode を使用して C# で PDF417 バーコードをデコードする方法を学びましょう。このステップバイステップガイドでは、バーコード画像の読み取り方法や、複数のバーコードを効率的に読み取る方法も紹介しています。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to decode pdf417
- how to read barcode
- read multiple barcodes
language: ja
lastmod: 2026-11-30
og_description: Aspose.BarCode を使用して C# で PDF417 バーコードをデコードする方法。このガイドに従って、バーコード画像の読み取り方法と、1
  回の手順で複数のバーコードを読み取る方法を学びましょう。
og_image_alt: Screenshot showing how to decode PDF417 barcodes in C#
og_title: C#でPDF417バーコードをデコードする方法 – 簡単・完全ガイド
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Learn how to decode PDF417 barcodes in C# with Aspose.BarCode. This
    step‑by‑step guide also shows how to read barcode images and read multiple barcodes
    efficiently.
  headline: How to decode PDF417 barcodes in C# – complete guide
  type: TechArticle
- description: Learn how to decode PDF417 barcodes in C# with Aspose.BarCode. This
    step‑by‑step guide also shows how to read barcode images and read multiple barcodes
    efficiently.
  name: How to decode PDF417 barcodes in C# – complete guide
  steps:
  - name: Create a `BarCodeReader` for a Macro PDF417 image
    text: '```csharp using Aspose.BarCode; using Aspose.BarCode.ReadEngine;'
  - name: Read all barcodes found in the image
    text: Macro PDF417 can embed several segments into a single image, so you must
      iterate over the results.
  - name: Output basic information and Macro PDF417 metadata
    text: '```csharp foreach (BarCodeResult barcodeResult in barcodeReader.ReadBarCodes())
      { Console.WriteLine($"CodeType: {barcodeResult.CodeTypeName}"); Console.WriteLine($"CodeText:
      {barcodeResult.CodeText}");'
  - name: Handle edge cases and common pitfalls
    text: '| Situation | What to watch for | Recommended fix | |-----------|-------------------|-----------------|
      | **No barcode found** | `ReadBarCodes()` returns an empty collection. | Check
      `if (!barcodeReader.ReadBarCodes().Any())` and log a friendly message. | | **Corrupted
      segment** | Some fields (e.g.,'
  - name: Assemble the full program
    text: Below is the complete, self‑contained console application. Copy it into
      a new `.csproj` and run it; it will decode the PDF417 image and print every
      piece of metadata.
  - name: Example filter for
    text: ' ## What Should You Learn Next?


      The following tutorials cover closely related topics that build on the techniques
      demonstrated in this guide. Each resource includes complete working code examples
      with step-by-step explanations to help you master additional API features and
      explore alternative implementation approaches in your own projects.

      - [How to decode PDF417 and read multiple barcodes in C#](/barcode/english/net/compact-pdf417-encoding/read-multiple-barcodes-c-complete-guide-with-pdf417/)
      - [How to generate PDF417 barcodes in C# with Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcodes-in-c-with-aspose-barcode/)
      - [How to read macro PDF417 barcode in C# with Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-read-macro-pdf417-barcode-in-c-with-aspose-barcode/)

      {{< /blocks/products/pf/tutorial-page-section >}} {{< /blocks/products/pf/main-container
      >}} {{< /blocks/products/pf/main-wrap-class >}} {{< blocks/products/products-backtop-button
      >}}'
  type: HowTo
tags:
- barcode decoding
- PDF417
- C#
title: C#でPDF417バーコードをデコードする方法 – 完全ガイド
url: /ja/net/compact-pdf417-encoding/how-to-decode-pdf417-barcodes-in-c-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# C# で PDF417 バーコードをデコードする方法 – 完全ガイド

.NET アプリケーションで **PDF417 のデコード方法** を知りたい場合、このチュートリアルはすぐに実行できるソリューションを提供します。バーコード画像の読み取り方法、拡張 Macro PDF417 メタデータの抽出方法、そして同じ画像から **複数のバーコードを読み取る** 方法が正確に分かります。

この例では Aspose.BarCode .NET ライブラリを使用しています。このライブラリは PDF417 の完全な仕様をサポートし、ファイルレベルの情報を保持する Macro PDF417 拡張も含まれます。本ガイドの最後までに、コードを任意の C# プロジェクトに貼り付けるだけで、すぐに PDF417 コードのデコードを開始できるようになります。

## 前提条件

開始する前に、以下が揃っていることを確認してください：

* .NET 6.0 以降（コードは .NET Framework 4.7+ でも動作します）
* **Aspose.BarCode for .NET** の最新バージョンの NuGet パッケージ  
  ```bash
  dotnet add package Aspose.BarCode
  ```
* Macro PDF417 バーコードを含む画像ファイル（例: `ExtPDF417Meta.png`）
* C# コンソールアプリケーションの基本的な知識

追加の SDK や外部ツールは必要ありません。

## PDF417 バーコードをデコードする方法 – ステップバイステップ

以下のセクションでは、プロセスの各部分を順に解説します。主要キーワードは見出しに入れて SEO を満たし、二次キーワードは本文中に自然に織り交ぜています。

### 手順 1: Macro PDF417 画像用の `BarCodeReader` を作成する

```csharp
using Aspose.BarCode;
using Aspose.BarCode.ReadEngine;

// Specify the path to your barcode image and the decode type.
using (BarCodeReader barcodeReader = new BarCodeReader(
           "YOUR_DIRECTORY/ExtPDF417Meta.png",
           DecodeType.MacroPdf417))
{
    // The reader is now ready to scan the image.
}
```

**このステップが重要な理由** – `BarCodeReader` クラスは **バーコードの読み取り方法** のエントリーポイントです。`DecodeType.MacroPdf417` を指定することで、エンジンに PDF417 フォーマット **および** ファイルレベルのメタデータ（セグメント ID やタイムスタンプなど）を保持する Macro 拡張を検索させます。

### 手順 2: 画像内で検出されたすべてのバーコードを読み取る

```csharp
// Step 2: Read all barcodes found in the image
foreach (BarCodeResult barcodeResult in barcodeReader.ReadBarCodes())
{
    // Process each barcodeResult inside the loop.
}
```

**「複数のバーコードを読み取る」への対応方法** – `ReadBarCodes()` は単一の結果ではなくコレクションを返します。これにより、複数のバーコードが同時に存在する場合（例: スタックされた PDF417 シンボル）に **複数のバーコードを読み取る** 推奨方法となります。

### 手順 3: 基本情報と Macro PDF417 メタデータを出力する

```csharp
foreach (BarCodeResult barcodeResult in barcodeReader.ReadBarCodes())
{
    Console.WriteLine($"CodeType: {barcodeResult.CodeTypeName}");
    Console.WriteLine($"CodeText: {barcodeResult.CodeText}");

    // Macro PDF417 specific fields
    Console.WriteLine($"MacroPdf417FileID: {barcodeResult.Extended.Pdf417.MacroPdf417FileID}");
    Console.WriteLine($"MacroPdf417SegmentID: {barcodeResult.Extended.Pdf417.MacroPdf417SegmentID}");
    Console.WriteLine($"MacroPdf417SegmentsCount: {barcodeResult.Extended.Pdf417.MacroPdf417SegmentsCount}");
    Console.WriteLine($"MacroPdf417FileName: {barcodeResult.Extended.Pdf417.MacroPdf417FileName}");
    Console.WriteLine($"MacroPdf417Checksum: {barcodeResult.Extended.Pdf417.MacroPdf417Checksum}");
    Console.WriteLine($"MacroPdf417FileSize: {barcodeResult.Extended.Pdf417.MacroPdf417FileSize}");
    Console.WriteLine($"MacroPdf417TimeStamp: {barcodeResult.Extended.Pdf417.MacroPdf417TimeStamp}");
    Console.WriteLine($"MacroPdf417Addressee: {barcodeResult.Extended.Pdf417.MacroPdf417Addressee}");
    Console.WriteLine($"MacroPdf417Sender: {barcodeResult.Extended.Pdf417.MacroPdf417Sender}");
    Console.WriteLine($"MacroPdf417Terminator: {barcodeResult.Extended.Pdf417.MacroPdf417Terminator}");
}
```

**説明** – 各 `BarCodeResult` には汎用フィールド（`CodeTypeName`、`CodeText`）に加えて、Macro PDF417 メタデータを保持する `Extended.Pdf417` オブジェクトが含まれます。これらのプロパティを使用すると、複数の PDF417 セグメントに分割された元のファイルを再構築できます。

#### 期待されるコンソール出力

```
CodeType: MacroPdf417
CodeText: https://example.com/document.pdf
MacroPdf417FileID: 12345
MacroPdf417SegmentID: 1
MacroPdf417SegmentsCount: 3
MacroPdf417FileName: document.pdf
MacroPdf417Checksum: 0x1A2B
MacroPdf417FileSize: 254321
MacroPdf417TimeStamp: 2023-04-01T12:34:56Z
MacroPdf417Addressee: John Doe
MacroPdf417Sender: Acme Corp
MacroPdf417Terminator: True
```

画像に 3 つのセグメントが含まれている場合、ループは 3 つの類似ブロックを出力し、それぞれ異なる `MacroPdf417SegmentID` が表示されます。

### 手順 4: エッジケースと一般的な落とし穴への対処

| Situation | What to watch for | Recommended fix |
|-----------|-------------------|-----------------|
| **バーコードが見つからない** | `ReadBarCodes()` が空のコレクションを返す。 | `if (!barcodeReader.ReadBarCodes().Any())` をチェックし、フレンドリーなメッセージをログに記録する。 |
| **破損したセグメント** | 一部のフィールド（例: `MacroPdf417Checksum`）が `null` になる可能性がある。 | 各プロパティを null 合体演算子（`?? "N/A"`）で保護する。 |
| **大きな画像** | 高解像度 PNG ではデコードが遅くなることがある。 | リーダーに渡す前に画像の幅を最大 1500 px にリサイズする。 |
| **複数のバーコードタイプ** | 画像に QR コードが含まれている可能性がある。 | `DecodeType.AllSupported` でリーダーを初期化し、`CodeTypeName` で結果をフィルタリングする。 |

これらのヒントは、実稼働システムで **バーコードの読み取り方法** ロジックを実装する際の信頼性を向上させます。

### 手順 5: 完全なプログラムを組み立てる

以下に完全な単体コンソールアプリケーションを示します。新しい `.csproj` にコピーして実行してください。PDF417 画像をデコードし、すべてのメタデータを出力します。

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.ReadEngine;

class Program
{
    static void Main()
    {
        // Path to the image that contains one or more Macro PDF417 barcodes.
        const string imagePath = "YOUR_DIRECTORY/ExtPDF417Meta.png";

        // Initialise the reader for MacroPdf417.
        using (BarCodeReader barcodeReader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
        {
            var results = barcodeReader.ReadBarCodes();

            if (results.Count == 0)
            {
                Console.WriteLine("No PDF417 barcodes were detected in the image.");
                return;
            }

            // Iterate over each detected barcode – this is how you read multiple barcodes.
            foreach (BarCodeResult result in results)
            {
                Console.WriteLine($"CodeType: {result.CodeTypeName}");
                Console.WriteLine($"CodeText: {result.CodeText}");

                // Macro PDF417 metadata – may be null if the image lacks extensions.
                var pdf417 = result.Extended?.Pdf417;
                if (pdf417 != null)
                {
                    Console.WriteLine($"MacroPdf417FileID: {pdf417.MacroPdf417FileID ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417SegmentID: {pdf417.MacroPdf417SegmentID ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417SegmentsCount: {pdf417.MacroPdf417SegmentsCount ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417FileName: {pdf417.MacroPdf417FileName ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417Checksum: {pdf417.MacroPdf417Checksum ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417FileSize: {pdf417.MacroPdf417FileSize ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417TimeStamp: {pdf417.MacroPdf417TimeStamp ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417Addressee: {pdf417.MacroPdf417Addressee ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417Sender: {pdf417.MacroPdf417Sender ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417Terminator: {pdf417.MacroPdf417Terminator ?? "N/A"}");
                }
                else
                {
                    Console.WriteLine("Macro PDF417 metadata not available.");
                }

                Console.WriteLine(new string('-', 40));
            }
        }
    }
}
```

**このアプローチが推奨される理由** – プログラムは **PDF417 のデコード方法** に必要な正確な手順に従っています：リーダーの作成、`ReadBarCodes()` の呼び出し、結果のループ処理、拡張フィールドへの安全なアクセス。必要な `using` ディレクティブはすべて揃っており、単一の NuGet 参照でコンパイルできます。

## バーコード画像を効率的に読み取る方法

単一のバーコードタイプだけを検出したい場合は、`DecodeType.MacroPdf417` を `DecodeType.Pdf417` に置き換えます。最適なアルゴリズムを自動的に選択する汎用スキャナーが必要な場合は、`DecodeType.AllSupported` を使用します。この柔軟性により、コアロジックを変更せずに多くのシナリオで広範な質問 **バーコードの読み取り方法** に答えることができます。

## 1 つの画像から複数のバーコードを読み取る

`ReadBarCodes()` メソッドは `BarCodeResultCollection` を返します。画像に PDF417 シンボルが 1 つだけ含まれていても、コレクションは機能するため、余分な条件分岐なしで常に **複数のバーコードを読み取る** コードを書けます。異なるシンボル（例: PDF417 + QR）を組み合わせた画像でも、同じループでそれぞれを取得でき、`result.CodeTypeName` でフィルタリングできます。

### フィルタ例

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}