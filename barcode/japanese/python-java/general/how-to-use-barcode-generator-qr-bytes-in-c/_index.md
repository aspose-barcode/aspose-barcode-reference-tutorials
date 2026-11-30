---
category: general
date: 2026-11-30
description: バーコードジェネレーター QR バイトチュートリアルでは、Aspose.BarCode を使用して C# で生のバイトデータをエンコードし、QR
  コードのサイズをカスタマイズする方法を示します。ステップバイステップで学びましょう。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- barcode generator qr bytes
- customize qr code size
language: ja
lastmod: 2026-11-30
og_description: バーコードジェネレーター QR バイトチュートリアルでは、Raw バイトのエンコードと Aspose.BarCode を使用した QR
  コードサイズのカスタマイズについて説明します。完全な C# の例をご覧ください。
og_image_alt: barcode generator QR bytes example showing a generated QR code in C#
og_title: C#でのバーコードジェネレータ QRバイト 完全ガイド
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: barcode generator qr bytes tutorial shows how to encode raw byte data
    and customize QR code size using Aspose.BarCode in C#. Learn step‑by‑step.
  headline: How to use barcode generator QR bytes in C#
  type: TechArticle
- description: barcode generator qr bytes tutorial shows how to encode raw byte data
    and customize QR code size using Aspose.BarCode in C#. Learn step‑by‑step.
  name: How to use barcode generator QR bytes in C#
  steps:
  - name: '**Define raw bytes** – The `rawBytes` array contains the exact byte values
      you want the QR code to represent. Using the *bytes* mode ensures no character‑set
      conversion alters the data.'
    text: '**Define raw bytes** – The `rawBytes` array contains the exact byte values
      you want the QR code to represent. Using the *bytes* mode ensures no character‑set
      conversion alters the data.'
  - name: '**Convert to a string** – Aspose.BarCode expects a `string` input. The
      `StringBuilder` loop casts each byte to a `char` and builds the string without
      changing the underlying values.'
    text: '**Convert to a string** – Aspose.BarCode expects a `string` input. The
      `StringBuilder` loop casts each byte to a `char` and builds the string without
      changing the underlying values.'
  - name: '**Instantiate `BarcodeGenerator`** – The constructor receives `EncodeTypes.QR`
      to indicate a QR barcode and the `dataToEncode` string.'
    text: '**Instantiate `BarcodeGenerator`** – The constructor receives `EncodeTypes.QR`
      to indicate a QR barcode and the `dataToEncode` string.'
  - name: '**Customize QR code size** – `XDimension.Pixels` controls how many pixels
      each QR module occupies. Increasing this value makes the QR code larger and
      easier to scan on low‑resolution displays. The default is 2 pixels; setting
      it to 4 pixels doubles the overall size.'
    text: '**Customize QR code size** – `XDimension.Pixels` controls how many pixels
      each QR module occupies. Increasing this value makes the QR code larger and
      easier to scan on low‑resolution displays. The default is 2 pixels; setting
      it to 4 pixels doubles the overall size.'
  - name: '**Set encode mode to Bytes** – `QrEncodeMode.Bytes` tells the generator
      to treat the input as raw bytes rather than trying to interpret it as text or
      numeric data.'
    text: '**Set encode mode to Bytes** – `QrEncodeMode.Bytes` tells the generator
      to treat the input as raw bytes rather than trying to interpret it as text or
      numeric data.'
  - name: '**Add a label** – `TwoDDisplayText` places a human‑readable caption underneath
      the QR symbol, which can be useful for debugging or user interfaces.'
    text: '**Add a label** – `TwoDDisplayText` places a human‑readable caption underneath
      the QR symbol, which can be useful for debugging or user interfaces.'
  - name: '**Save as PNG** – The `Save` method writes the QR code to a file. You can
      change the format to `Jpeg`, `Bmp`, or `Svg` by using a different `BarCodeImageFormat`
      value.'
    text: '**Save as PNG** – The `Save` method writes the QR code to a file. You can
      change the format to `Jpeg`, `Bmp`, or `Svg` by using a different `BarCodeImageFormat`
      value.'
  type: HowTo
- questions:
  - answer: The generator will produce a QR code that encodes an empty string. Scanners
      return no data, which is a valid outcome. You may want to validate the input
      before creating the barcode.
    question: What if the byte array is empty?
  - answer: QR codes support mixed modes, but when you set `QrEncodeMode.Bytes`, the
      library treats the entire payload as raw bytes. To mix, keep the mode at `Auto`
      and let the library decide.
    question: Can I combine bytes with text?
  - answer: Use `qrGenerator.Parameters.Barcode.QR.ErrorLevel = QRCorrectionLevel.High;`
      (or `Medium`, `Quartile`, `Low`). Higher correction levels increase resilience
      to damage but reduce data capacity.
    question: How do I change the error‑correction level?
  - answer: No. Replace `BarCodeImageFormat.Png` with `Jpeg`, `Bmp`, or `Svg` depending
      on your downstream requirements.
    question: Is the PNG format mandatory?
  type: FAQPage
tags:
- QR code
- barcode
- C#
title: C#でバーコードジェネレータのQRバイトを使用する方法
url: /ja/python-java/general/how-to-use-barcode-generator-qr-bytes-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# C# で barcode generator QR bytes を使用する方法

QR バーコードで生のバイトデータを扱う必要がある場合、**barcode generator QR bytes** アプローチを使用すると、提供したデータをそのままエンコードできます。このチュートリアルでは、バイト配列から QR コードを作成し、C# で **QR コードのサイズをカスタマイズ**する方法をステップバイステップで説明します。

バイトペイロードの準備、ジェネレーターの設定、モジュールの寸法調整、画像としての保存方法を学びます。本ガイドは、Aspose.BarCode for .NET ライブラリがインストールされており、C# の構文に関する基本的な理解があることを前提としています。

## 必要なもの

- .NET 6.0 以降（コードは .NET Framework 4.6+ でも動作します）
- Aspose.BarCode for .NET（NuGet パッケージ `Aspose.BarCode`）
- C# をサポートする任意の IDE（Visual Studio、Rider、VS Code など）

これらの前提条件が揃っていれば、追加設定なしでサンプルをコンパイルできます。

## C# で barcode generator QR bytes を使用する方法

以下は、**barcode generator QR bytes** のワークフローを示し、**QR コードのサイズをカスタマイズ**する方法を示す、完全な実行可能プログラムです。

```csharp
using System;
using System.Text;
using Aspose.BarCode.Generation;

namespace QrBytesExample
{
    class Program
    {
        static void Main()
        {
            // Step 1: Define the raw data to encode (bytes mode)
            byte[] rawBytes = { 0xFF, 0xFE, 0xFD, 0xFC, 0xFB, 0xFA, 0xF9 };

            // Step 2: Convert the byte array to a string that the generator can consume
            StringBuilder sb = new StringBuilder();
            foreach (byte b in rawBytes)
                sb.Append((char)b);
            string dataToEncode = sb.ToString();

            // Step 3: Create a QR barcode generator with the prepared data
            BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, dataToEncode);

            // Step 4: Adjust the size of the QR modules (pixels per module)
            // This is where we **customize QR code size**.
            qrGenerator.Parameters.Barcode.XDimension.Pixels = 4; // 4 pixels per module

            // Step 5: Set the encoding mode to Bytes so the raw byte values are used directly
            qrGenerator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.Bytes;

            // Step 6: Provide a human‑readable label that will appear below the QR code
            qrGenerator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "Bytes mode";

            // Step 7: Save the generated QR code as a PNG image
            qrGenerator.Save("QrEncodeModeBytes.png", BarCodeImageFormat.Png);

            Console.WriteLine("QR code generated successfully: QrEncodeModeBytes.png");
        }
    }
}
```

### 各ステップの説明

1. **Define raw bytes** – `rawBytes` 配列には、QR コードで表現したい正確なバイト値が含まれます。*bytes* モードを使用することで、文字セット変換によってデータが変更されることはありません。  
2. **Convert to a string** – Aspose.BarCode は `string` 入力を期待します。`StringBuilder` ループは各バイトを `char` にキャストし、基になる値を変更せずに文字列を構築します。  
3. **Instantiate `BarcodeGenerator`** – コンストラクタは QR バーコードを示すために `EncodeTypes.QR` と `dataToEncode` 文字列を受け取ります。  
4. **Customize QR code size** – `XDimension.Pixels` は各 QR モジュールが占めるピクセル数を制御します。この値を増やすと QR コードが大きくなり、低解像度ディスプレイでもスキャンしやすくなります。デフォルトは 2 ピクセルで、4 ピクセルに設定すると全体のサイズが倍になります。  
5. **Set encode mode to Bytes** – `QrEncodeMode.Bytes` は、入力をテキストや数値データとして解釈しようとせず、生のバイトとして扱うようジェネレーターに指示します。  
6. **Add a label** – `TwoDDisplayText` は QR シンボルの下に人が読めるキャプションを配置します。デバッグやユーザーインターフェイスで役立ちます。  
7. **Save as PNG** – `Save` メソッドは QR コードをファイルに書き出します。別の `BarCodeImageFormat` 値を使用すれば、`Jpeg`、`Bmp`、`Svg` などの形式に変更できます。

#### 期待される出力

プログラムを実行すると、プロジェクトの出力フォルダーに **QrEncodeModeBytes.png** という名前のファイルが作成されます。この画像には QR コードが含まれ、スキャンすると元のバイトシーケンスが取得されます。キャプションの “Bytes mode” がシンボルの下に表示されます。

![barcode generator QR bytes example](images/qr-example.png){: .align-center alt="barcode generator QR bytes の例"}

## XDimension で QR コードのサイズをカスタマイズ

QR コードのサイズは 2 つの要因で決まります：

| 要因 | 調整方法 |
|------|----------|
| **モジュールのピクセルサイズ** | `qrGenerator.Parameters.Barcode.XDimension.Pixels = <int>` |
| **全体の画像サイズ** | Use `qrGenerator.Save(..., BarCodeImageFormat.Png, new Size(width, height))` (optional) |

`Pixels` をデフォルトの **2** から **4** に増やす（例参照）と、QR マトリックスの幅と高さが倍になります。特定の印刷領域に合わせた QR コードが必要な場合は、**2** から **10** の間で値を試してみてください。値が大きいほど画面上の可読性は向上しますが、ファイルサイズも大きくなります。

**Pro tip:** QR コードを PDF に埋め込む、またはラベルに印刷する場合は、`Pixels` を対象の DPI に合わせた値に設定してください。300 DPI の印刷では、ピクセルサイズを **6** または **8** にすると、通常は鮮明な結果が得られます。

## エッジケースとよくある質問の対処

- **バイト配列が空の場合はどうなりますか？**  
  ジェネレーターは空文字列をエンコードした QR コードを生成します。スキャナーはデータを返さず、これは有効な結果です。バーコードを作成する前に入力を検証した方が良いでしょう。

- **バイトとテキストを組み合わせられますか？**  
  QR コードは混合モードをサポートしていますが、`QrEncodeMode.Bytes` を設定すると、ライブラリはペイロード全体を生のバイトとして扱います。混合したい場合は、モードを `Auto` に保ち、ライブラリに自動判定させてください。

- **エラー訂正レベルはどう変更しますか？**  
  `qrGenerator.Parameters.Barcode.QR.ErrorLevel = QRCorrectionLevel.High;`（または `Medium`, `Quartile`, `Low`）を使用します。高い訂正レベルは損傷に対する耐性を高めますが、データ容量は減少します。

- **PNG 形式は必須ですか？**  
  いいえ。下流の要件に応じて、`BarCodeImageFormat.Png` を `Jpeg`、`Bmp`、または `Svg` に置き換えてください。

## 完全なソース一覧

便利なように、プログラム全体を 1 つのブロックで示します。新しいコンソールプロジェクトにコピーし、Aspose.BarCode NuGet パッケージを追加して実行してください。

```csharp
using System;
using System.Text;
using Aspose.BarCode.Generation;

namespace QrBytesExample
{
    class Program
    {
        static void Main()
        {
            byte[] rawBytes = { 0xFF, 0xFE, 0xFD, 0xFC, 0xFB, 0xFA, 0xF9 };
            StringBuilder sb = new StringBuilder();
            foreach (byte b in rawBytes)
                sb.Append((char)b);
            string dataToEncode = sb.ToString();

            BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, dataToEncode);
            qrGenerator.Parameters.Barcode.XDimension.Pixels = 4;
            qrGenerator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.Bytes;
            qrGenerator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "Bytes mode";
            qrGenerator.Save("QrEncodeModeBytes.png", BarCodeImageFormat.Png);

            Console.WriteLine("QR code generated successfully: QrEncodeModeBytes.png");
        }
    }
}
```

## 結論

これで、生のバイトデータをエンコードし、`XDimension.Pixels` プロパティを使用して **QR コードのサイズをカスタマイズ**できる完全な **barcode generator QR bytes** ソリューションが手に入りました。ピクセルサイズやオプションでエラー訂正レベルを調整することで、視覚的要件と

## 次に学ぶべきことは？

以下のチュートリアルは、本ガイドで示した手法を基にした、密接に関連するトピックをカバーしています。各リソースには、完全な動作コード例とステップバイステップの解説が含まれており、追加の API 機能を習得し、独自プロジェクトで代替実装アプローチを検討するのに役立ちます。

- [Barcode Generator .NET を使用した Aztec バイトのエンコード方法](/barcode/english/net/aztec-barcode-encoding/aztec-bytes-encoding/)
- [Aspose バーコード生成を使用して C# でバーコードサイズをカスタマイズする方法](/barcode/english/python-java/general/how-to-use-aspose-barcode-generation-to-customize-barcode-si/)
- [バーコードジェネレーターチュートリアル：バーコードの作成とカスタマイズ](/barcode/english/python-java/general/barcode-generator-tutorial-create-and-customize-barcodes/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}