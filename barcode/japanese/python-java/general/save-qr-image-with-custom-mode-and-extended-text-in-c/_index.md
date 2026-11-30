---
category: general
date: 2026-11-30
description: C#でQRモードを設定し、バーコードをカスタマイズし、UTF‑8テキストを使用した拡張QRコードを作成してQR画像を保存する。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- save QR image
- how set QR mode
- how customize QR
- create extended QR code
- how to add UTF8
language: ja
lastmod: 2026-11-30
og_description: QRモードを設定し、バーコードをカスタマイズし、UTF‑8テキストを追加して拡張QRコードを作成し、C#でQR画像を保存する。
og_image_alt: Screenshot showing a saved QR image generated with custom mode and extended
  text
og_title: C#でカスタムモードを使用してQR画像を保存する
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Save QR image in C# by setting QR mode, customizing the barcode, and
    creating an extended QR code with UTF‑8 text.
  headline: Save QR image with custom mode and extended text in C#
  type: TechArticle
- description: Save QR image in C# by setting QR mode, customizing the barcode, and
    creating an extended QR code with UTF‑8 text.
  name: Save QR image with custom mode and extended text in C#
  steps:
  - name: Prerequisites
    text: '- .NET 6.0 or later (the sample targets .NET 6) - Aspose.BarCode for .NET
      NuGet package (`Install-Package Aspose.BarCode`) - An IDE or editor of your
      choice (Visual Studio, VS Code, Rider, etc.)'
  - name: Full source code
    text: '```csharp using System; using Aspose.BarCode.Generation; using Aspose.BarCode.Encoding;'
  - name: How to set QR mode for extended codetext
    text: 'The QR specification defines several encoding modes (Numeric, Alphanumeric,
      Byte, Kanji). When you need to mix character sets, you must enable the **ExtendedCodetext**
      mode:'
  - name: How to customize QR appearance
    text: 'Customizing a QR code is more than just changing its size. You can control:'
  - name: Create extended QR code with multiple encodings
    text: 'The `QrExtCodetextBuilder` abstracts the low‑level ECI syntax. Each call
      to `AddECICodetext` creates a segment:'
  - name: How to add UTF‑8 text to a QR code
    text: 'Adding UTF‑8 is a single line:'
  - name: Verify that the image was saved
    text: 'After running the program, you should see a file named `QrEncodeModeExtendedCodetext.png`
      in the execution directory. Opening the file reveals a QR symbol with three
      distinct text blocks encoded inside it. Scanning the code with a modern QR reader
      displays:'
  type: HowTo
tags:
- QR code
- C#
- Aspose.BarCode
- barcode generation
title: C#でカスタムモードと拡張テキストを使用してQR画像を保存する
url: /ja/python-java/general/save-qr-image-with-custom-mode-and-extended-text-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# カスタムモードと拡張テキストで QR 画像を保存する（C#）

エンコーディングモードを制御しながら **QR 画像を保存** したい場合、本ガイドではその手順を詳しく解説します。QR モードの設定方法、バーコードの外観カスタマイズ方法、UTF‑8 テキストを含む複数文字セットを混在させた拡張 QR コードの作成方法を学べます。

異なるエンコーディングを含む QR コードを生成すると、1 つのシンボルに多言語データを埋め込むことができます。以下の例は Aspose.BarCode for .NET ライブラリを使用していますが、拡張コードテキストに対応した任意の QR 生成 API でも同様の概念が適用できます。

## Save QR image – step‑by‑step guide

以下のセクションでは、必要な操作を順に説明します。すべてのコードスニペットは完全で、すぐに実行可能です。

### Prerequisites

- .NET 6.0 以降（サンプルは .NET 6 を対象）
- Aspose.BarCode for .NET NuGet パッケージ（`Install-Package Aspose.BarCode`）
- お好みの IDE またはエディタ（Visual Studio、VS Code、Rider など）

### Full source code

```csharp
using System;
using Aspose.BarCode.Generation;
using Aspose.BarCode.Encoding;

namespace QRCodeDemo
{
    class Program
    {
        static void Main()
        {
            // Step 1: Build an extended codetext that mixes several encodings
            QrExtCodetextBuilder qrBuilder = new QrExtCodetextBuilder();

            // Add an ECI segment for Windows‑1251 (Cyrillic) text
            qrBuilder.AddECICodetext(ECIEncodings.Win1251, "Aspose");

            // Add an ECI segment for UTF‑8 text – this answers the “how to add UTF8” question
            qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");

            // Add an ECI segment for UTF‑16BE text
            qrBuilder.AddECICodetext(ECIEncodings.UTF16BE, "を行く");

            // Append plain (non‑ECI) text at the end of the QR code
            qrBuilder.AddPlainCodetext("!!!");

            // Step 2: Create a QR barcode generator using the extended codetext
            BarcodeGenerator generator = new BarcodeGenerator(
                EncodeTypes.QR,
                qrBuilder.GetExtendedCodetext()
            );

            // Step 3: Configure the QR mode – this shows “how set QR mode”
            generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ExtendedCodetext;

            // Step 4: Customize visual appearance – this demonstrates “how customize QR”
            generator.Parameters.Barcode.XDimension.Pixels = 4; // size of a single module
            generator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "ExtendedCodetext mode";

            // Step 5: Save the generated QR code image – the core “save QR image” operation
            string outputPath = "QrEncodeModeExtendedCodetext.png";
            generator.Save(outputPath, BarCodeImageFormat.Png);

            Console.WriteLine($"QR code saved to {outputPath}");
        }
    }
}
```

**プログラムの概要**

1. **拡張 QR コードテキスト用ビルダーの作成** – `QrExtCodetextBuilder` を使って複数の ECI（Extended Channel Interpretation）セグメントを連結します。  
2. Windows‑1251、UTF‑8、UTF‑16BE 用の **ECI を追加** し、**UTF8 テキストを他のエンコーディングと共に追加する方法** を示します。  
3. ECI マーカーが不要なプレーンテキスト（`"!!!"`）を **追加**。  
4. `BarcodeGenerator` を `EncodeTypes.QR` と結合したコードテキストで **インスタンス化**。  
5. QR エンコーディングモードを `ExtendedCodetext` に **設定**し、**QR モードの設定方法** に回答します。  
6. バーコードを **カスタマイズ** – ピクセルサイズとヒューマンリーダブル表示テキストで **QR のカスタマイズ方法** を実演。  
7. QR 画像を PNG ファイルとして **保存**し、**QR 画像の保存** という主目的を達成します。

### How to set QR mode for extended codetext

QR 仕様では複数のエンコーディングモード（Numeric、Alphanumeric、Byte、Kanji）が定義されています。文字セットを混在させる場合は **ExtendedCodetext** モードを有効にする必要があります。

```csharp
generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ExtendedCodetext;
```

このプロパティを設定すると、`QrExtCodetextBuilder` で追加した ECI マーカーがジェネレータに認識されます。モードを有効にしないと、ライブラリは文字列全体を単一のバイト列として扱い、意図した多言語レイアウトが失われます。

### How to customize QR appearance

QR コードのカスタマイズはサイズ変更だけではありません。次の項目を制御できます。

| プロパティ                              | 効果 |
|---------------------------------------|--------|
| `XDimension.Pixels`                   | 1 つの QR モジュール（ピクセル）の幅 |
| `CodeTextParameters.TwoDDisplayText` | QR シンボル下に表示されるテキスト |
| `BarCodeColor` (optional)            | バーの前景色 |
| `BackgroundColor` (optional)         | 背景塗りつぶし色 |

コード例：

```csharp
generator.Parameters.Barcode.XDimension.Pixels = 4;
generator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "ExtendedCodetext mode";
```

これらの設定により、スキャン可能でありながら UI に合わせた美観を持つ QR コードが生成できます。

### Create extended QR code with multiple encodings

`QrExtCodetextBuilder` は低レベルの ECI 構文を抽象化します。`AddECICodetext` の呼び出しごとに 1 セグメントが作成されます。

```csharp
qrBuilder.AddECICodetext(ECIEncodings.Win1251, "Aspose");
qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");
qrBuilder.AddECICodetext(ECIEncodings.UTF16BE, "を行く");
```

- **Win1251** – キリル文字に有用。  
- **UTF‑8** – 現代のほとんどの言語をカバーし、**UTF8 を追加する方法** が頻繁に問われます。  
- **UTF‑16BE** – 特定の東アジア文字に必要。

`GetExtendedCodetext()` が呼び出されると、ビルダーは適切な ECI マーカーを含む単一文字列を返します。QR ジェネレータはその文字列をそのまま埋め込みます。

### How to add UTF‑8 text to a QR code

UTF‑8 の追加は 1 行で完了します。

```csharp
qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");
```

QR ジェネレータがすでに **ExtendedCodetext** モードになっているため、UTF‑8 セグメントは正しい ECI 識別子（26）でエンコードされます。これにより、ECI を理解できるスキャナはテキストを正しくデコードします。

### Verify that the image was saved

プログラム実行後、実行ディレクトリに `QrEncodeModeExtendedCodetext.png` という名前のファイルが生成されているはずです。ファイルを開くと、3 つの異なるテキストブロックがエンコードされた QR シンボルが表示されます。最新の QR リーダーでスキャンすると以下が表示されます。

```
Aspose
常に先
を行く!!!
```

ファイルが見当たらない場合は、アプリケーションが対象フォルダに書き込み権限を持っているか確認してください。

## Common pitfalls and pro tips

- **`QrEncodeMode` の設定を忘れない** – これが無いと ECI マーカーが無視され、QR が単なるバイトストリームになります。  
- **ピクセルサイズは重要** – 2 px 未満にすると、低解像度ディスプレイでシンボルが読めなくなることがあります。  
- **UTF‑8 と UTF‑16 の選択** – 特別な要件がない限り UTF‑8 を選びましょう。UTF‑8 の方が QR シンボルが小さくなります。  
- **テスト** – 少なくとも 2 種類のスキャナアプリ（例：Android カメラ、ZXing）で生成 QR をテストし、すべての ECI セグメントが正しく解釈されることを確認してください。

## Conclusion

QR モードを制御しながら **QR 画像を保存** し、外観プロパティをカスタマイズし、**拡張 QR コード**（複数文字エンコーディング混在）を構築する方法が理解できました。**UTF8 テキストの追加方法** も含め、拡張コードテキストの構築から最終 PNG ファイルの保存まで、すべての手順を実例で示しています。

ここからさらに進められること：

- エラーレベルの設定（`generator.Parameters.Barcode.QR.ErrorLevel`）  
- QR シンボル内部へのロゴや画像の埋め込み  
- DataMatrix、Aztec など他の 2‑D バーコードを同様の拡張テキスト手法で生成  

さまざまな ECI、モジュールサイズ、カラーを試して、アプリケーションのブランディングに合わせてください。コーディングを楽しんでください！

## What Should You Learn Next?

以下のチュートリアルは、本ガイドで示したテクニックを応用した関連トピックを扱っています。各リソースには、ステップバイステップの解説と完全なコード例が含まれており、API の追加機能習得や別実装アプローチの探求に役立ちます。

- [How to save barcode as an image – complete C# guide](/barcode/english/net/compact-pdf417-encoding/how-to-save-barcode-as-an-image-complete-c-guide/)
- [Create barcode image and save PNG format in C# with Aspose.BarCode](/barcode/english/net/one-dimensional-barcode-types/create-barcode-image-and-save-png-format-in-c/)
- [How to Generate QR Code Image in Python with Aspose.Barcode – Full Guide](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}