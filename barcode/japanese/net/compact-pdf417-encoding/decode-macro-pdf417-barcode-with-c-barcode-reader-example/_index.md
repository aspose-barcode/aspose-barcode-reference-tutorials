---
category: general
date: 2026-12-30
description: 画像からすべての Macro PDF417 フィールドを抽出する方法を示す C# バーコードリーダーのサンプルを使用して、Macro PDF417
  バーコードをデコードする。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- decode macro PDF417 barcode
- c# barcode reader example
- macro pdf417 extended properties
- read barcode in C#
- barcode decoding tutorial
language: ja
lastmod: 2026-12-30
og_description: C# バーコードリーダーのサンプルでマクロ PDF417 バーコードをデコードします。ステップバイステップのガイドに従って、画像からすべてのマクロ
  PDF417 メタデータを読み取ります。
og_image_alt: Diagram showing decode macro PDF417 barcode process in C#
og_title: C#でマクロPDF417バーコードをデコード – 完全なリーダーサンプル
schemas:
- author: GroupDocs
  dateModified: '2026-12-30'
  description: Decode macro PDF417 barcode using a C# barcode reader example that
    shows how to extract all Macro PDF417 fields from an image.
  headline: Decode macro PDF417 barcode with C# barcode reader example
  type: TechArticle
tags:
- barcode
- C#
- PDF417
title: C# バーコードリーダーの例でマクロ PDF417 バーコードをデコード
url: /ja/net/compact-pdf417-encoding/decode-macro-pdf417-barcode-with-c-barcode-reader-example/
---

# Decode macro PDF417 barcode with C# barcode reader example

.NET アプリケーションで **macro PDF417 バーコードをデコード** する必要がある場合、このチュートリアルでは、すぐに実行できる完全な C# バーコードリーダーのサンプルを示します。リーダーの設定方法、検出されたシンボルの反復処理、ファイル ID、セグメント ID、チェックサム、タイムスタンプなど、拡張 Macro PDF417 プロパティの取得方法が分かります。

macro‑PDF417 データの読み取りは、出荷ラベル、搭乗券、または大きなペイロードを複数のシンボルに分割した文書をスキャンする際に一般的です。このガイドは、POS システム、モバイルスキャンアプリ、バックオフィスのバッチプロセッサへ統合できるよう、全体のワークフローを網羅しています。

![Decode macro PDF417 barcode process in C#](placeholder.png "Decode macro PDF417 barcode process in C#")

## Prerequisites

開始する前に、以下を用意してください。

* .NET 6.0 SDK 以降（コードは .NET Framework 4.7+ でも動作します）
* C# IDE（Visual Studio、Rider、または C# 拡張機能付き VS Code）
* **GroupDocs.Barcode** NuGet パッケージ（`BarCodeReader`、`DecodeType`、`Extended.Pdf417` プロパティ グループを提供）
* Macro PDF417 バーコードを含む画像ファイル（例では `ExtPDF417Meta.png` を使用）

> **Pro tip:** サンプル画像がない場合は、無料のオンライン Macro PDF417 ジェネレータで作成し、PNG として保存してください。

## Step 1: Install the barcode library

プロジェクト フォルダーでターミナルを開き、次のコマンドを実行します。

```bash
dotnet add package GroupDocs.Barcode
```

このパッケージにより、`BarCodeReader` クラス、`DecodeType` 列挙体、そしてマクロ フィールドを公開する `BarCodeResult` オブジェクトが追加されます。

## Step 2: Create a new console project

```bash
dotnet new console -n MacroPdf417Demo
cd MacroPdf417Demo
```

これにより、デモコードを配置する `Program.cs` ファイルが作成されます。

## Step 3: Add the image path and initialize the reader

```csharp
using System;
using GroupDocs.Barcode;
using GroupDocs.Barcode.Enums;

class Program
{
    static void Main()
    {
        // Define the path to the image that contains a Macro PDF417 barcode
        string imagePath = "YOUR_DIRECTORY/ExtPDF417Meta.png";

        // Create a BarCodeReader for the image, specifying the MacroPdf417 decode type
        using (BarCodeReader reader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
        {
            // Iterate through all detected barcodes in the image
            foreach (BarCodeResult result in reader.ReadBarCodes())
            {
                // Basic barcode information
                Console.WriteLine($"Code type: {result.CodeTypeName}");
                Console.WriteLine($"Code text: {result.CodeText}");

                // Macro PDF417 specific extended properties
                Console.WriteLine($"Macro file ID: {result.Extended.Pdf417.MacroPdf417FileId}");
                Console.WriteLine($"Macro segment ID: {result.Extended.Pdf417.MacroPdf417SegmentId}");
                Console.WriteLine($"Macro segments count: {result.Extended.Pdf417.MacroPdf417SegmentsCount}");
                Console.WriteLine($"Macro file name: {result.Extended.Pdf417.MacroPdf417FileName}");
                Console.WriteLine($"Macro checksum: {result.Extended.Pdf417.MacroPdf417Checksum}");
                Console.WriteLine($"Macro file size: {result.Extended.Pdf417.MacroPdf417FileSize}");
                Console.WriteLine($"Macro timestamp: {result.Extended.Pdf417.MacroPdf417TimeStamp}");
                Console.WriteLine($"Macro addressee: {result.Extended.Pdf417.MacroPdf417Addressee}");
                Console.WriteLine($"Macro sender: {result.Extended.Pdf417.MacroPdf417Sender}");
                Console.WriteLine($"Macro terminator: {result.Extended.Pdf417.MacroPdf417Terminator}");
            }
        }
    }
}
```

### Why this works

* **`DecodeType.MacroPdf417`** は、通常の PDF417 ペイロードに加えて追加メタデータを含むマクロ バリアントを検索するようライブラリに指示します。  
* **`result.Extended.Pdf417`** は、ISO/IEC 15438 標準で定義されたマクロ シンボル用の追加フィールドを公開します。直接取得できるため、手動でのパースが不要になります。

## Step 4: Build and run the example

```bash
dotnet run
```

以下のような出力が表示されます（値は元画像に依存）。

```
Code type: MacroPdf417
Code text: https://example.com/track?id=12345
Macro file ID: 42
Macro segment ID: 1
Macro segments count: 3
Macro file name: shipment_data.pdf
Macro checksum: 0x1A2B
Macro file size: 204800
Macro timestamp: 2023-04-12T08:45:00Z
Macro addressee: Warehouse A
Macro sender: Logistics Co.
Macro terminator: True
```

コンソールは、人が読めるペイロード（`CodeText`）とすべての **Macro PDF417 拡張プロパティ** を出力します。これらの値をデータベースに保存したり、チェックサムを検証したり、分割されたファイルを再構築したりできます。

## C# barcode reader example: handling multiple symbols

実際のシナリオでは、1 枚の画像に複数の Macro PDF417 シンボルが含まれることがあります（例：マルチページ文書）。同じ `foreach` ループで各シンボルは処理されますが、元データを復元するために `MacroPdf417FileId` でグループ化したい場合があります。

```csharp
using System.Collections.Generic;
using System.Linq;

// Assume the reader has already been created as shown above
var segments = new SortedDictionary<int, BarCodeResult>();

foreach (BarCodeResult result in reader.ReadBarCodes())
{
    int fileId = result.Extended.Pdf417.MacroPdf417FileId;
    int segmentId = result.Extended.Pdf417.MacroPdf417SegmentId;
    // Store the result by its segment order
    segments[segmentId] = result;
}

// Reassemble the payload in correct order
string fullPayload = string.Concat(
    segments.OrderBy(kvp => kvp.Key)
            .Select(kvp => kvp.Value.CodeText));

Console.WriteLine($"Reassembled payload: {fullPayload}");
```

**Explanation**

* 辞書はセグメント ID をキーに使用し、正しい順序を保証します。  
* `OrderBy` により、バーコード仕様で定義されたシーケンス通りにセグメントが結合されます。  
* このパターンは、複数の Macro PDF417 シンボルに分割された大きなメッセージを再構築する推奨手法です。

## Common pitfalls and how to avoid them

| Issue | Why it happens | Fix |
|-------|----------------|-----|
| **No results returned** | 画像がぼやけている、または `DecodeType` が `Pdf417` になっている | `DecodeType.MacroPdf417` を指定し、解像度が高い画像（≥300 dpi）を使用してください |
| **Extended properties are null** | ライブラリのバージョンがマクロ固有の拡張に対応していない | 最新の GroupDocs.Barcode パッケージにアップグレード |
| **Incorrect segment order** | `ReadBarCodes()` の返す順序に依存している | 上記のようにセグメント ID（`MacroPdf417SegmentId`）でソート |
| **Checksum mismatch** | バーコードが破損している、または誤ったエラー訂正レベル | `MacroPdf417Checksum` を計算したチェックサムと比較し、失敗した場合は再スキャンを依頼 |

## Extending the example

他のデコードタイプと同時にマクロリーダーを呼び出すことも可能です。

```csharp
using (BarCodeReader reader = new BarCodeReader(
    imagePath,
    DecodeType.MacroPdf417 | DecodeType.QR | DecodeType.Code128))
{
    // The same loop now returns QR codes, Code128, and Macro PDF417 symbols.
}
```

これは、ラベルに URL 用の QR コードと大量データ用の Macro PDF417 ブロックが混在しているケースで便利です。また、**C# でバーコードを読み取る** 方法を、シンボルごとに別々のリーダーを作成せずに実現できます。

## Conclusion
## What Should You Learn Next?

以下のチュートリアルは、本ガイドで示した手法を踏まえてさらに深く学べる関連トピックです。各リソースには、ステップバイステップの解説と完全な動作コード例が含まれており、API の追加機能を習得したり、独自プロジェクトで代替実装を検討したりするのに役立ちます。

- [c# barcode reader tutorial – read Macro PDF417 barcodes step by step using GroupDocs.Barcode](/barcode/english/net/compact-pdf417-encoding/c-barcode-reader-tutorial-read-macro-pdf417-barcodes-step-by/)
- [Generate barcode C# with Macro PDF417 – full example](/barcode/english/net/compact-pdf417-encoding/generate-barcode-c-with-macro-pdf417-full-example/)
- [How to read macro PDF417 barcode in C# with Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-read-macro-pdf417-barcode-in-c-with-aspose-barcode/)