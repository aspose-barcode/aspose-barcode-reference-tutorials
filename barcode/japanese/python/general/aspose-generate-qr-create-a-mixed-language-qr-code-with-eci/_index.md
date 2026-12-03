---
category: general
date: 2026-12-03
description: Aspose を使用して Python で ECI 対応の QR コードを生成する – ECI を追加し、混在した言語テキストを含む文字列から
  QR バーコードを作成する方法を学びましょう。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- aspose generate qr
- how to add eci
- qr barcode from string
- qr code with eci
- mixed language qr
language: ja
lastmod: 2026-12-03
og_description: Aspose を使用して Python で ECI を含む QR コードを生成します。このガイドでは、ECI の追加方法、文字列から
  QR バーコードを作成する方法、そして混合言語データの処理方法を示します。
og_image_alt: QR code generated with Aspose showing mixed language text and ECI
og_title: AsposeでQR生成 – PythonでECIを使用した混合言語QR
schemas:
- author: Aspose
  dateModified: '2026-12-03'
  description: Aspose generate QR code with ECI support in Python – learn how to add
    ECI and build a QR barcode from string containing mixed language text.
  headline: 'Aspose generate QR: create a mixed‑language QR code with ECI in Python'
  type: TechArticle
tags:
- Aspose
- QR code
- Python
- Barcode generation
title: AsposeでQRコード生成：PythonでECIを使用した多言語QRコードを作成
url: /ja/python/general/aspose-generate-qr-create-a-mixed-language-qr-code-with-eci/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose generate QR: ECI を使用した Python での混合言語 QR コードの作成

複数の言語を含む **aspose generate qr** 画像が必要な場合、このガイドでは Python の数行で実装する方法を示します。ECI（Extended Channel Identifier）セグメントの追加方法、プレーンテキストとエンコードテキストの組み合わせ、そして最終的に英語とロシア語の文字の両方を表示する文字列から QR バーコードを生成する方法を学びます。

混合言語データを含む QR コードの生成は、国際的な出荷ラベルや多言語マーケティング資料、あるいは単一シンボルに Unicode テキストを埋め込む必要があるあらゆるアプリケーションで一般的な要件です。このチュートリアルの最後までに、ECI 対応の QR コードを作成する完全に機能するスクリプトを手に入れ、各ステップの重要性を理解できるようになります。

## 前提条件

開始する前に、以下を確認してください。

- Python 3.8 以降がインストールされていること。
- アクティブな **Aspose.BarCode for Python via .NET** ライセンス（学習目的なら無料評価版で可）。
- 仮想環境で `pip install aspose.barcode` を実行済みであること。
- QR コード規格に関する基本的な知識（任意だがあると便利）。

> **プロのコツ:** Aspose のバージョンは常に最新に保ちましょう。2026 年 12 月時点の最新リリースには ECI 処理に関するバグ修正が含まれています。

## ステップ 1: 必要な Aspose 名前空間をインポートする

**aspose generate qr** を行う最初の作業は、バーコード生成クラスをインポートすることです。必要なものだけをインポートすることで、スクリプトを軽量に保てます。

```python
import aspose.barcode as barcode
from aspose.barcode.generation import ExtCodetextBuilder
```

- `aspose.barcode` は実際にシンボルを描画する `BarcodeGenerator` クラスを提供します。
- `ExtCodetextBuilder` は **qr code with eci** セグメントを構築できるため、混合言語データに必須です。

## ステップ 2: 拡張コードテキストを構築する

**qr barcode from string** はプレーンテキスト、ECI エンコードテキスト、またはその組み合わせを含めることができます。`ExtCodetextBuilder` は QR 仕様が要求する低レベル構文を抽象化します。

```python
# Create a builder instance
builder = ExtCodetextBuilder()

# Add a plain (un‑encoded) segment – the basic English data
builder.add_plain_codetext("HELLO")

# Add an ECI segment for UTF‑8 (ECI value 26) and the Russian greeting
builder.add_eci_codetext(26, " – Привет")
```

### `add_eci_codetext` を使用する理由

**how to add eci** のステップは重要です。QR コードはデフォルトで ISO‑8859‑1 エンコードになるため、ECI 26 を指定してデコーダに続くバイト列が UTF‑8 であることを知らせます。これにより「Привет」などの文字が正しく解釈されます。このステップを省略すると、ほとんどのスキャナで文字化けが発生します。

## ステップ 3: 結合された拡張コードテキストを取得する

ビルダーがプレーンセグメントと ECI セグメントの両方を保持したら、ジェネレータが受け取れる単一文字列を抽出します。

```python
extended_text = builder.get_extended_codetext()
print("Extended codetext:", extended_text)
```

出力例は次のようになります：

```
Extended codetext: HELLO[ECI26] – Привет
```

角括弧で囲まれた部分は ECI セグメントの内部表現であり、以後手動で操作する必要はありません。

## ステップ 4: Aspose を使用して QR バーコードを生成する

**qr barcode from string** を取得したら、`BarcodeGenerator` に渡します。エンコードタイプ (`QR`) を指定し、必要に応じて画像サイズや誤り訂正レベルも設定できます。

```python
# Initialize the generator with QR type and the extended text
generator = barcode.BarcodeGenerator(barcode.EncodeTypes.QR, extended_text)

# Optional: increase error correction to level H for better resilience
generator.parameters.get_barcode().get_qr().error_correction = barcode.QRErrorCorrectionLevel.H

# Save the QR image to disk
output_path = "output/qr_extended.png"
generator.save(output_path)
print(f"QR code saved to {output_path}")
```

### コードの動作概要

- `EncodeTypes.QR` は Aspose に QR シンボルを使用させます。
- `error_correction = H` は冗長性を最大化し、QR に多言語データが含まれる場合に有効です。
- `save` メソッドは PNG ファイルを書き出し、任意の画像ビューアで開くことができます。

## ステップ 5: 結果を検証する

`qr_extended.png` をスマートフォンのスキャナまたは ECI 対応のオンライン QR デコーダ（例: ZXing のオンラインデモ）で開きます。以下が表示されるはずです：

```
HELLO – Привет
```

英語の **HELLO** とロシア語の挨拶 **Привет** が正しく表示され、**qr code with eci** が正常に生成されたことが確認できます。

## よくある落とし穴と回避方法

| 問題 | 原因 | 対策 |
|------|------|------|
| ロシア語テキストが文字化け | ECI 値が欠落または誤っている | UTF‑8 用に `add_eci_codetext(26, ...)` を使用 |
| スキャナがコードを読めない | 誤り訂正レベルが低い | `error_correction` を `Q` または `H` に設定 |
| ファイルが保存されない | ディレクトリが存在しない | 保存前に `os.makedirs("output", exist_ok=True)` でフォルダ作成 |
| Aspose のインポートエラー | パッケージバージョンが不正 | `pip install --upgrade aspose.barcode` でアップグレード |

## サンプルの拡張

`add_eci_codetext` を繰り返し呼び出すことで、さらに多くの言語セグメントを追加できます：

```python
builder.add_eci_codetext(26, " – こんにちは")   # Japanese Hiragana
builder.add_eci_codetext(26, " – 你好")        # Chinese Simplified
```

各呼び出しは別の ECI セグメントを付加し、英語、ロシア語、日本語、中文を単一シンボルに含む真の **mixed language qr** を作成できます。

## クイックコピー用フルスクリプト

```python
import os
import aspose.barcode as barcode
from aspose.barcode.generation import ExtCodetextBuilder

# Ensure output directory exists
os.makedirs("output", exist_ok=True)

# 1️⃣ Build extended codetext
builder = ExtCodetextBuilder()
builder.add_plain_codetext("HELLO")
builder.add_eci_codetext(26, " – Привет")   # Russian text using UTF‑8 ECI

# 2️⃣ Retrieve combined text
extended_text = builder.get_extended_codetext()
print("Extended codetext:", extended_text)

# 3️⃣ Generate QR with Aspose
generator = barcode.BarcodeGenerator(barcode.EncodeTypes.QR, extended_text)
generator.parameters.get_barcode().get_qr().error_correction = barcode.QRErrorCorrectionLevel.H

# 4️⃣ Save image
output_file = "output/qr_extended.png"
generator.save(output_file)
print(f"QR code saved to {output_file}")
```

`python generate_qr.py` でスクリプトを実行してください。出力画像は `output` フォルダに保存されます。

## 結論

これで **aspose generate qr** コードをプレーンテキストと ECI エンコードセグメントの組み合わせで生成し、混合言語コンテンツを含む **qr barcode from string** を作成できるようになりました。`ExtCodetextBuilder` と `add_eci_codetext` メソッドを活用すれば、必要な任意の Unicode テキストに対して信頼性の高い **qr code with eci** を作成できます。

次は、カスタムカラー、ロゴ埋め込み、CSV データからの QR コード一括生成など、他の Aspose 機能を探求してください。これらのトピックは本ガイドで扱った概念を自然に拡張し、実稼働環境向けの堅牢な多言語バーコードソリューション構築に役立ちます。

---


## 次に学ぶべきことは？

以下のチュートリアルは、本ガイドで示した手法を基にした密接に関連するトピックを取り上げています。各リソースには完全な動作コード例とステップバイステップの解説が含まれており、追加の API 機能を習得したり、プロジェクトで代替実装アプローチを検討したりするのに役立ちます。

- [How to Generate QR Code Image in Python with Aspose.Barcode – Full Guide](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)
- [use extcodetextbuilder aspose: Generate QR Codes with Mixed ECI Text](/barcode/english/python/general/use-extcodetextbuilder-aspose-generate-qr-codes-with-mixed-e/)
- [How to generate barcode with ECI using Aspose.Barcode Python](/barcode/english/python/general/how-to-generate-barcode-with-eci-using-aspose-barcode-python/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}