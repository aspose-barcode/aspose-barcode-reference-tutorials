---
category: general
date: 2026-08-22
description: Aspose.BarCode を使用して C# で FCC 11 バーコードを作成します。ステップバイステップのコードを学び、サイズを設定し、Australia
  Post 用の PNG 画像を生成します。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create fcc 11 barcode
- Australia Post barcode
- Aspose.BarCode C#
- FCC 59 barcode
- FCC 62 barcode
- N‑Table encoding
- C‑Table encoding
language: ja
lastmod: 2026-08-22
og_description: C# と Aspose.BarCode を使用して FCC 11 バーコードを作成します。この簡潔なチュートリアルに従って、オーストラリアポスト向けの
  PNG バーコード（FCC 59 と FCC 62 のバリエーションを含む）を生成しましょう。
og_image_alt: Screenshot showing a generated FCC 11 barcode image
og_title: C#でFCC 11バーコードを作成 – 完全なAspose.BarCodeガイド
schemas:
- author: Aspose
  dateModified: '2026-08-22'
  description: Create FCC 11 barcode in C# using Aspose.BarCode. Learn step‑by‑step
    code, configure dimensions, and generate PNG images for Australia Post.
  headline: How to create FCC 11 barcode in C# with Aspose.BarCode
  type: TechArticle
- description: Create FCC 11 barcode in C# using Aspose.BarCode. Learn step‑by‑step
    code, configure dimensions, and generate PNG images for Australia Post.
  name: How to create FCC 11 barcode in C# with Aspose.BarCode
  steps:
  - name: 4.1 FCC 59 with N‑Table encoding
    text: '```csharp barcodeGenerator = new BarcodeGenerator( EncodeTypes.AustraliaPost,
      "590123456701234"); // FCC 59 data (prefix 59 + 13‑digit payload)'
  - name: 4.2 FCC 62 with N‑Table encoding
    text: '```csharp barcodeGenerator = new BarcodeGenerator( EncodeTypes.AustraliaPost,
      "620123456701234"); // FCC 62 data (prefix 62 + 13‑digit payload)'
  - name: 4.3 FCC 62 with C‑Table encoding
    text: '```csharp barcodeGenerator = new BarcodeGenerator( EncodeTypes.AustraliaPost,
      "6201234567ASPOSE"); // FCC 62 data with alphanumeric suffix'
  - name: 4.4 FCC 62 with Other encoding
    text: '```csharp barcodeGenerator = new BarcodeGenerator( EncodeTypes.AustraliaPost,
      "6201234567321032103210"); // Long payload for "Other" table'
  type: HowTo
tags:
- barcode
- C#
- Aspose
- AustraliaPost
title: C# と Aspose.BarCode を使用して FCC 11 バーコードを作成する方法
url: /ja/python-java/general/how-to-create-fcc-11-barcode-in-c-with-aspose-barcode/
---

# C# と Aspose.BarCode で FCC 11 バーコードを作成する方法

.NET アプリケーションで **FCC 11 バーコードを作成** する必要がある場合、このガイドでは必要なコードを正確に示します。バーコードのサイズ設定、適切なエンコーディングテーブルの選択、結果を PNG ファイルとして保存する方法が分かります。

Australia Post のバーコード生成は、物流、郵送システム、在庫管理で一般的な要件です。このチュートリアルでは FCC 11 フォーマットを取り上げ、さらに異なるエンコーディングテーブルを使用して FCC 59 と FCC 62 バーコードを生成する方法も示すので、他の郵便サービスでも同じパターンを再利用できます。

## 必要なもの

開始する前に、以下を確認してください。

* .NET 6.0 SDK 以降がインストールされていること  
* Visual Studio 2022（または任意の C# 対応 IDE）  
* **Aspose.BarCode for .NET** の有効なライセンス（評価用には Community エディションで可）  
* PNG ファイルを保存するフォルダーへの書き込み権限  

これらの前提条件により、コードが追加設定なしでコンパイルおよび実行できることが保証されます。

## 手順 1: Aspose.BarCode NuGet パッケージをインストールする

プロジェクトフォルダーでターミナルを開き、次のコマンドを実行します。

```bash
dotnet add package Aspose.BarCode
```

このコマンドは、ライブラリの最新安定版をプロジェクトファイルに追加します。パッケージには本チュートリアル全体で使用する `BarcodeGenerator` クラスが含まれています。

## 手順 2: 出力フォルダーを定義する

生成された画像を保存するフォルダーを作成します。パスは絶対パスでも実行ファイルからの相対パスでも構いません。

```csharp
// Step 2: Define the output folder
string outputPath = Path.Combine(Environment.CurrentDirectory, "Barcodes");
Directory.CreateDirectory(outputPath);
```

`Directory.CreateDirectory` はフォルダーが存在することを保証し、`Save` メソッドがファイルを書き込む際のランタイムエラーを防止します。

## 手順 3: FCC 11 バーコードを生成する

FCC 11 フォーマットは Australia Post の郵便バーコードのデフォルトエンコーディングです。以下のコードは数値文字列 `1101234567` をエンコードしたバーコードを作成します。

```csharp
// Step 3: Create a BarcodeGenerator for FCC 11
BarcodeGenerator barcodeGenerator = new BarcodeGenerator(
    EncodeTypes.AustraliaPost,      // Use the Australia Post symbology
    "1101234567");                  // Data for FCC 11

// Configure visual appearance
barcodeGenerator.Parameters.Barcode.XDimension.Pixels = 4;   // Width of a single module
barcodeGenerator.Parameters.Barcode.BarHeight.Pixels = 50; // Height of the barcode

// Save as PNG
string fcc11Path = Path.Combine(outputPath, "PostalAustraliaPostFCC11.png");
barcodeGenerator.Save(fcc11Path, BarCodeImageFormat.Png);
```

**このコードが機能する理由:**
* `EncodeTypes.AustraliaPost` はライブラリに Australia Post のエンコーディング規則を適用させます。  
* データ文字列 `1101234567` は FCC 11 仕様に従っています：最初の 2 桁（`11`）がフォーマットを示し、続く 7 桁が顧客参照です。  
* `XDimension` と `BarHeight` は印刷されたバーコードのサイズを制御し、スキャナの読み取りやすさに重要です。  

プログラムを実行すると、`Barcodes` フォルダーに `PostalAustraliaPostFCC11.png` が作成されます。画像は以下のようになります。

## 手順 4: 追加の Australia Post バーコードを作成する（オプション）

主目的は **FCC 11 バーコードを作成** することですが、異なるメールクラス向けに FCC 59 や FCC 62 バーコードが必要になることがあります。以下のコードは同じ `BarcodeGenerator` インスタンスを再利用し、データ文字列とオプションのエンコーディングテーブルだけを変更します。

### 4.1 N‑Table エンコーディングによる FCC 59

```csharp
barcodeGenerator = new BarcodeGenerator(
    EncodeTypes.AustraliaPost,
    "590123456701234"); // FCC 59 data (prefix 59 + 13‑digit payload)

barcodeGenerator.Parameters.Barcode.XDimension.Pixels = 4;
barcodeGenerator.Parameters.Barcode.BarHeight.Pixels = 50;

// Use N‑Table for customer information interpretation
barcodeGenerator.Parameters.Barcode.AustralianPost.AustralianPostEncodingTable =
    CustomerInformationInterpretingType.NTable;

string fcc59Path = Path.Combine(outputPath, "PostalAustraliaPostFCC59NTable.png");
barcodeGenerator.Save(fcc59Path, BarCodeImageFormat.Png);
```

### 4.2 N‑Table エンコーディングによる FCC 62

```csharp
barcodeGenerator = new BarcodeGenerator(
    EncodeTypes.AustraliaPost,
    "620123456701234"); // FCC 62 data (prefix 62 + 13‑digit payload)

barcodeGenerator.Parameters.Barcode.XDimension.Pixels = 4;
barcodeGenerator.Parameters.Barcode.BarHeight.Pixels = 50;
barcodeGenerator.Parameters.Barcode.AustralianPost.AustralianPostEncodingTable =
    CustomerInformationInterpretingType.NTable;

string fcc62NPath = Path.Combine(outputPath, "PostalAustraliaPostFCC62NTable.png");
barcodeGenerator.Save(fcc62NPath, BarCodeImageFormat.Png);
```

### 4.3 C‑Table エンコーディングによる FCC 62

```csharp
barcodeGenerator = new BarcodeGenerator(
    EncodeTypes.AustraliaPost,
    "6201234567ASPOSE"); // FCC 62 data with alphanumeric suffix

barcodeGenerator.Parameters.Barcode.XDimension.Pixels = 4;
barcodeGenerator.Parameters.Barcode.BarHeight.Pixels = 50;
barcodeGenerator.Parameters.Barcode.AustralianPost.AustralianPostEncodingTable =
    CustomerInformationInterpretingType.CTable;

string fcc62CPath = Path.Combine(outputPath, "PostalAustraliaPostFCC62CTable.png");
barcodeGenerator.Save(fcc62CPath, BarCodeImageFormat.Png);
```

### 4.4 その他のエンコーディングによる FCC 62

```csharp
barcodeGenerator = new BarcodeGenerator(
    EncodeTypes.AustraliaPost,
    "6201234567321032103210"); // Long payload for "Other" table

barcodeGenerator.Parameters.Barcode.XDimension.Pixels = 4;
barcodeGenerator.Parameters.Barcode.BarHeight.Pixels = 50;
barcodeGenerator.Parameters.Barcode.AustralianPost.AustralianPostEncodingTable =
    CustomerInformationInterpretingType.Other;

string fcc62OtherPath = Path.Combine(outputPath, "PostalAustraliaPostFCC62OtherTable.png");
barcodeGenerator.Save(fcc62OtherPath, BarCodeImageFormat.Png);
```

4 つの画像はすべて同じフォルダーに横並びで保存されるため、視覚的な違いを簡単に比較できます。

## 手順 5: エンコーディングテーブルを理解する

Australia Post は 3 つのエンコーディングテーブルを定義しています。

* **N‑Table** – 数字のみの顧客情報を解釈します。ペイロードが数字だけの場合に使用します。  
* **C‑Table** – 英数字をサポートし、文字を含む参照番号に便利です。  
* **Other** – カスタムまたは拡張データ形式のフォールバックです。

正しいテーブルを選択することで、バーコードスキャナが情報を意図通りにデコードできます。`AustralianPostEncodingTable` プロパティを省略すると、ライブラリはデフォルトで N‑Table を使用し、数字以外の文字が切り捨てられる可能性があります。

## ヒント、エッジケース、一般的な落とし穴

| Situation | Recommended approach |
|-----------|----------------------|
| データ文字列の長さが必要な長さより短い | FCC 仕様を満たすように、数字部分を先頭にゼロでパディングします。 |
| 印刷時にバーコードがぼやけて見える | `XDimension` を 5 または 6 ピクセルに増やし、プリンタの DPI 設定を確認します。 |
| スキャナが「無効な形式」と返す | データペイロードに対して正しいエンコーディングテーブル（N‑Table、C‑Table、Other）が使用されているか確認します。 |
| GUI なしの Linux で実行する | `System.Drawing.Common` パッケージが参照されていることを確認するか、ディスプレイコンテキストを必要としない `BarCodeImageFormat.Png` を使用した `Save` メソッドを利用します。 |
| 別の画像形式が必要 | 必要に応じて `BarCodeImageFormat.Png` を `BarCodeImageFormat.Jpeg` または `BarCodeImageFormat.Tiff` に置き換えます。 |

これらの実用的なヒントは、実際の郵便バーコードソリューションの導入経験に基づいています。

## 完全に実行可能なサンプル

以下は新しいコンソールプロジェクト（`dotnet new console`）にコピーして、変更なしで実行できる自己完結型プログラムです。

## 次に学ぶべきことは？

以下のチュートリアルは、本ガイドで示した手法を基にした密接に関連するトピックをカバーしています。各リソースには、完全な動作コード例とステップバイステップの解説が含まれており、追加の API 機能を習得し、独自プロジェクトで代替実装アプローチを検討するのに役立ちます。

- [Java でバーコードを生成する方法 – Aspose を使用した Australia Post バーコード](/barcode/english/java/barcode-configuration/generating-australia-post-barcode/)
- [Aspose.BarCode を使用した 1 次元 Databar GS1 エンコーディングの作成](/barcode/english/net/one-dimensional-barcode-types/one-dimensional-databar-gs1-encoding/)
- [Aspose.BarCode を使用した .NET の Code 16K 用バーコードクワイエットゾーンの作成](/barcode/english/net/code-16k-encoding/code-16k-quiet-zone-settings/)
