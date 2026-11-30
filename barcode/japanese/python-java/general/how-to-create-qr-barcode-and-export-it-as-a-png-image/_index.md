---
category: general
date: 2026-11-30
description: C#でQRバーコードを作成し、PNG画像として保存します。QRコードの生成、マイクロQRの生成、そして Aspose.BarCode を使用した
  QR 画像の作成方法を学びましょう。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create QR barcode
- how to generate QR
- generate micro QR
- create QR image
language: ja
lastmod: 2026-11-30
og_description: C#でQRコードを作成し、PNG画像として保存します。ステップバイステップのガイドに従って、QRコードの生成、マイクロQRコードの生成、QR画像の作成方法を学びましょう。
og_image_alt: Screenshot of a generated QR barcode saved as a PNG file
og_title: QRバーコードの作成方法とPNG画像へのエクスポート
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Create QR barcode in C# and save it as a PNG image. Learn how to generate
    QR, generate micro QR, and create QR image with Aspose.BarCode.
  headline: How to create QR barcode and export it as a PNG image
  type: TechArticle
- description: Create QR barcode in C# and save it as a PNG image. Learn how to generate
    QR, generate micro QR, and create QR image with Aspose.BarCode.
  name: How to create QR barcode and export it as a PNG image
  steps:
  - name: '**Validate input length** before assigning it to the generator. If the
      string exceeds the capacity of the chosen version, the library throws an exception.'
    text: '**Validate input length** before assigning it to the generator. If the
      string exceeds the capacity of the chosen version, the library throws an exception.'
  - name: '**Wrap the generation in a `try/catch` block** to surface meaningful errors
      (e.g., out‑of‑memory, invalid path).'
    text: '**Wrap the generation in a `try/catch` block** to surface meaningful errors
      (e.g., out‑of‑memory, invalid path).'
  - name: '**Cache the generator** if you need to produce many QR codes with the same
      settings; only the payload string needs to change.'
    text: '**Cache the generator** if you need to produce many QR codes with the same
      settings; only the payload string needs to change.'
  - name: '**Dispose of the generator** when done (it implements `IDisposable`) to
      free native resources:'
    text: '**Dispose of the generator** when done (it implements `IDisposable`) to
      free native resources:'
  type: HowTo
tags:
- QR code
- C#
- Aspose.BarCode
- barcode generation
title: QRバーコードを作成し、PNG画像としてエクスポートする方法
url: /ja/python-java/general/how-to-create-qr-barcode-and-export-it-as-a-png-image/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# QRバーコードを作成し、PNG画像としてエクスポートする方法

If you need to **create QR barcode** in a .NET application, this guide shows you exactly **how to generate QR** codes, configure a **Micro QR** version, and **create QR image** files that can be used in reports, mobile apps, or printed materials. The solution works with the latest Aspose.BarCode for .NET (v23.9) and requires only a few lines of C# code.

.NET アプリケーションで **QR バーコードを作成** する必要がある場合、このガイドでは **QR コードの生成方法**、**Micro QR** バージョンの設定方法、そしてレポート、モバイルアプリ、印刷物で使用できる **QR 画像** ファイルの作成方法を正確に示します。ソリューションは最新の Aspose.BarCode for .NET (v23.9) と共に動作し、C# の数行のコードだけで実現できます。

You’ll finish this tutorial with a ready‑to‑use PNG file that contains a Micro QR (M4) encoding the text “ASPOSE”. The same approach works for any string, any QR version, and any supported image format.

このチュートリアルを完了すると、テキスト “ASPOSE” をエンコードした Micro QR (M4) を含む、すぐに使用できる PNG ファイルが得られます。同じアプローチは任意の文字列、任意の QR バージョン、サポートされている画像形式すべてで機能します。

## 前提条件

Before writing code, make sure you have:

| 要件 | 理由 |
|-------------|--------|
| .NET 6.0 SDK 以降 | C# プロジェクトのランタイムを提供します。 |
| Visual Studio 2022（または .NET をサポートする任意の IDE） | プロジェクト作成とデバッグが容易になります。 |
| Aspose.BarCode for .NET NuGet package | サンプルで使用される `BarcodeGenerator` クラスを提供します。 |
| 対象フォルダーへの書き込み権限 | `qrGenerator.Save(...)` が成功するために必要です。 |

You can add the NuGet package with the following CLI command:

```bash
dotnet add package Aspose.BarCode
```

> **プロのヒント:** CI/CD パイプラインで作業する場合、予期しない破壊的変更を防ぐためにパッケージバージョンを固定してください。

## 手順 1: QR バーコードジェネレータの初期化

The first line creates a `BarcodeGenerator` instance that knows it must produce a QR code (`EncodeTypes.QR`) and that the encoded payload is the string `"ASPOSE"`.

最初の行は `BarcodeGenerator` インスタンスを作成し、QR コード（`EncodeTypes.QR`）を生成する必要があることと、エンコードされるペイロードが文字列 `"ASPOSE"` であることを認識させます。

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

// Step 1 – create the QR barcode generator with the desired text
BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, "ASPOSE");
```

**なぜ重要か:**  
`EncodeTypes.QR` はライブラリに QR シンボルを使用するよう指示します。この引数を省略すると、ジェネレータはデフォルト（Code128）にフォールバックし、結果として得られる画像は QR コードとしてスキャンできなくなります。

## 手順 2: モジュールサイズ（ピクセル寸法）の定義

A QR code consists of square modules. The `XDimension` property controls how many pixels each module occupies. Setting it to `4` yields a 4 × 4 pixel module, which balances readability on screen and file size.

QR コードは正方形のモジュールで構成されます。`XDimension` プロパティは各モジュールが占めるピクセル数を制御します。`4` に設定すると 4 × 4 ピクセルのモジュールとなり、画面上の可読性とファイルサイズのバランスが取れます。

```csharp
// Step 2 – adjust the size of each QR module (pixel dimension)
qrGenerator.Parameters.Barcode.XDimension.Pixels = 4;
```

**なぜ重要か:**  
モジュールサイズが小さすぎる（例: 1 ピクセル）と、低解像度ディスプレイでコードが読めなくなる可能性があります。逆に、非常に大きなモジュール（例: 10 ピクセル）は実用的な利点がなく、画像サイズだけが増大します。

## 手順 3: 必要な Micro QR バージョンの選択

Micro QR codes come in four versions (M1‑M4). Version M4 can store up to 35 numeric characters or 21 alphanumeric characters, making it ideal for short identifiers. The following line forces the generator to use **Micro QR version M4**.

Micro QR コードは 4 つのバージョン（M1‑M4）があります。バージョン M4 は最大 35 桁の数字または 21 文字の英数字を格納でき、短い識別子に最適です。次の行はジェネレータに **Micro QR バージョン M4** を使用させます。

```csharp
// Step 3 – select the specific Micro QR version (M4) to control data capacity
qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.VersionM4;
```

**なぜ重要か:**  
バージョンを明示的に設定しない場合、ライブラリはデータに合う最小のバージョンを自動選択します。決定的なレイアウトが必要な場合、特に他のグラフィックと整合させるために既知のモジュール数が必要なときは、`VersionM4` を指定することで毎回同じ寸法が保証されます。

## 手順 4: バーコードを PNG 画像として保存

The final step writes the generated QR code to disk. PNG is loss‑less, which preserves the crisp edges required for reliable scanning.

最終ステップでは生成された QR コードをディスクに書き込みます。PNG はロスレス形式で、信頼できるスキャンに必要な鮮明なエッジを保持します。

```csharp
// Step 4 – save the generated QR code as a PNG image
qrGenerator.Save("YOUR_DIRECTORY/QRVersionM4.png", BarCodeImageFormat.Png);
```

> **重要:** `YOUR_DIRECTORY` をコードを実行しているマシン上に存在する絶対パスまたは相対パスに置き換えてください。フォルダーが存在しない場合、`Save` メソッドは `DirectoryNotFoundException` をスローします。

### 期待される出力

After the program runs, you’ll find a file named **QRVersionM4.png** in the target folder. Opening it in any image viewer shows a clean Micro QR (M4) encoding the word “ASPOSE”. Scanning the image with a smartphone QR reader returns the same text.

プログラム実行後、対象フォルダーに **QRVersionM4.png** という名前のファイルが作成されます。任意の画像ビューアで開くと、単語 “ASPOSE” をエンコードしたクリーンな Micro QR (M4) が表示されます。スマートフォンの QR リーダーで画像をスキャンすると同じテキストが取得できます。

![Aspose.BarCode によって生成された QR コードで、テキスト “ASPOSE” を示しています。画像は PNG ファイルとして保存されています.](/images/qr-version-m4.png){: .center width="250"}

*画像の代替テキスト（SEO とアクセシビリティ用）:* **Aspose.BarCode で生成された QR バーコードで、QR バーコードの作成方法と PNG 画像として保存する方法を示しています**。

## 完全な実行可能サンプル

Below is a self‑contained console application that puts all four steps together. Copy the code into a new `Program.cs` file, restore NuGet packages, and run it.

以下は、4 つの手順すべてを組み合わせた自己完結型コンソールアプリケーションです。コードを新しい `Program.cs` ファイルにコピーし、NuGet パッケージを復元して実行してください。

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

namespace QrBarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // 1️⃣ Create the QR barcode generator with the desired text
            BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, "ASPOSE");

            // 2️⃣ Adjust the size of each QR module (pixel dimension)
            qrGenerator.Parameters.Barcode.XDimension.Pixels = 4;

            // 3️⃣ Select the specific Micro QR version (M4) to control data capacity
            qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.VersionM4;

            // 4️⃣ Save the generated QR code as a PNG image
            string outputPath = "QRVersionM4.png";
            qrGenerator.Save(outputPath, BarCodeImageFormat.Png);

            Console.WriteLine($"QR barcode saved to {outputPath}");
        }
    }
}
```

**完全なサンプルの説明**

* `using` 文は Aspose.BarCode 名前空間をインポートします。
* すべての設定は `Parameters` プロパティを通じて行われ、バーコード固有の設定をまとめます。
* `Save` メソッドは 2 つの引数を受け取ります：ファイル名（パスを含む）と希望する画像形式（`BarCodeImageFormat.Png`）。

Running the program prints:

```
QR barcode saved to QRVersionM4.png
```

and creates the image file in the same folder as the executable.

実行可能ファイルと同じフォルダーに画像ファイルが作成されます。

## 一般的なバリエーションの取り扱い

| 状況 | 変更点 | 理由 |
|-----------|----------------|--------|
| **異なるペイロード** | `"ASPOSE"` を任意の UTF‑8 文字列（例: `"https://example.com"`）に置き換えます。 | QR コードは URL、連絡先情報、または任意の短いテキストをエンコードできます。 |
| **より大きな QR バージョン** | `qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.Version7;`（または任意の非 Micro バージョン）を設定します。 | データが Micro QR の容量を超える場合に必要です。 |
| **高解像度** | `XDimension.Pixels` を `6` または `8` に増やします。 | 各モジュールをはっきりと見える必要がある大判印刷に有用です。 |
| **異なる画像形式** | `BarCodeImageFormat.Jpeg` または `BarCodeImageFormat.Bmp` を使用します。 | JPEG はウェブ用にファイルサイズを削減し、BMP はレガシーシステムで必要になる場合があります。 |
| **透明な背景** | `qrGenerator.Parameters.Barcode.BackgroundColor = Color.Transparent;` を設定します。 | 白いボックスなしでカラー UI 要素上に QR コードを配置できます。 |

### エッジケースの考慮事項

* **ディレクトリ権限:** アプリケーションが制限されたサービスアカウントで実行される場合、対象フォルダーに書き込み権限が付与されていることを確認してください。
* **Unicode 文字:** Aspose.BarCode は UTF‑8 をサポートしていますが、古いスキャナーでは特定のスクリプトに対応していない場合があります。対象のスキャナハードウェアでテストしてください。
* **バージョン自動選択:** `QrVersion` 設定を省略すると、ライブラリは最小の適合バージョンを選択します。動的データには便利ですが、最終的な画像サイズが予測できなくなります。

## 本番コードのベストプラクティス

1. ジェネレータに割り当てる前に入力文字列の長さを検証します。文字列が選択したバージョンの容量を超える場合、ライブラリは例外をスローします。
2. 生成処理を `try/catch` ブロックで囲み、意味のあるエラー（例: メモリ不足、無効なパス）を表出させます。
3. 同じ設定で多数の QR コードを生成する必要がある場合はジェネレータをキャッシュします。ペイロード文字列だけを変更すれば済みます。
4. 使用後はジェネレータを破棄します（`IDisposable` を実装）。これによりネイティブリソースが解放されます：

```csharp
   using (BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, data))
   {
       // configuration and Save calls
   }
   ```

## 結論

これで **QR バーコードの作成**、サイズの制御、**Micro QR** バージョンの選択、そして C# での **QR 画像** ファイルの作成方法が分かりました。初期化、モジュールサイズ設定、バージョン選択、保存の 4 つの手順に従うことで、メール添付や画面オーバーレイなど、アプリケーションが必要とするあらゆる場所に QR コードを埋め込むことができます。

次に、エラー訂正レベルが異なる **QR コードの生成方法**、QR シンボル内へのロゴ埋め込み、CSV リストからの QR 画像のバッチ生成など、関連トピックを探求してください。これらはすべて本稿で扱った基本に基づき、同じ Aspose.BarCode API で実装できます。

より大きなモジュール、別の形式、動的データソースで自由に試してみてください。質問がある場合は、Aspose.BarCode のドキュメントやコミュニティフォーラムで詳細な例やトラブルシューティングのヒントが提供されています。コーディングを楽しんでください！

## 次に学ぶべきことは？

以下のチュートリアルは、本ガイドで示した手法を基にした密接に関連するトピックを取り上げています。各リソースには、ステップバイステップの解説付きの完全なコード例が含まれており、追加の API 機能を習得し、独自プロジェクトで代替実装アプローチを検討するのに役立ちます。

- [Aspose.Barcode でバーコード画像を作成する方法 – ステップバイステップガイド](/barcode/english/python-java/general/how-to-create-barcode-image-with-aspose-barcode-step-by-step/)
- [Aspose.BarCode を使用して C# でバーコード画像を作成し PNG 形式で保存する](/barcode/english/net/one-dimensional-barcode-types/create-barcode-image-and-save-png-format-in-c/)
- [C# で micro pdf417 バーコードを作成し PNG を生成する方法](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-and-generate-png-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}