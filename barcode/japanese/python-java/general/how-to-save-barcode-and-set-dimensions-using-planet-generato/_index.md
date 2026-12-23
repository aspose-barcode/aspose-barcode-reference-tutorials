---
category: general
date: 2026-12-22
description: シンプルなPythonジェネレータを使ってPlanetバーコードを作成する際の、バーコードの保存方法とサイズ設定方法を学びましょう。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to save barcode
- how to set dimensions
- create planet barcode
- barcode generator usage
language: ja
lastmod: 2026-12-22
og_description: バーコードをすばやく保存する方法：このガイドでは、寸法の設定方法とPythonでPlanetバーコードを生成する手順を示します。
og_image_alt: Screenshot showing a saved Planet barcode PNG created by the tutorial
og_title: Planetジェネレーターを使用してバーコードを保存し、寸法を設定する方法
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Learn how to save barcode and how to set dimensions when creating a
    Planet barcode with a simple Python generator.
  headline: How to save barcode and set dimensions using Planet generator
  type: TechArticle
- description: Learn how to save barcode and how to set dimensions when creating a
    Planet barcode with a simple Python generator.
  name: How to save barcode and set dimensions using Planet generator
  steps:
  - name: Expected output
    text: Running the script creates a file named `PostalPlanetAutoHeight.png` inside
      `YOUR_DIRECTORY`. Opening the image shows a clean Planet barcode that encodes
      `123456`, with each module 4 px wide and the height automatically calculated.
  - name: Changing the image format
    text: 'If your workflow requires JPEG for web delivery, modify the `save` call:'
  - name: Adding a border or background color
    text: 'The generator’s `parameters` object offers many visual tweaks:'
  - name: Handling errors gracefully
    text: 'When writing production‑grade code, wrap the save operation in a try‑except
      block to catch I/O errors:'
  - name: Next steps
    text: '* Explore other `EncodeTypes` to generate QR codes or Code128 barcodes.
      * Experiment with `generator.parameters` to customize colors, margins, and text
      captions. * Integrate the generator into a Flask or Django web service for on‑demand
      barcode creation.'
  type: HowTo
tags:
- barcode
- Python
- Aspose
title: Planetジェネレータでバーコードを保存し、寸法を設定する方法
url: /ja/python-java/general/how-to-save-barcode-and-set-dimensions-using-planet-generato/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Planet ジェネレータを使用したバーコードの保存とサイズ設定方法

**バーコードの保存方法**は、プログラムでバーコードを生成する際に頻繁に行う作業です。このチュートリアルでは、Aspose.BarCode Python API を使って **サイズを設定**し、**Planet バーコード**画像を作成し、PNG ファイルとしてディスクに保存する方法を学びます。

SDK のインストールから X‑dimension のカスタマイズ、最終的な画像の永続化まで、すべての手順を順を追って説明します。最後まで実行すれば、任意の Python プロジェクトに組み込める完全な実行可能スクリプトが手に入ります。外部ドキュメントは不要で、執筆時点の最新バージョン Aspose.BarCode 22.9 に対応しています。

## 前提条件

開始する前に、以下を確認してください。

* Python 3.8 以上がインストールされていること。
* 有効な Aspose.BarCode for Python ライセンス（または 30 日間の評価キー）。
* Python のインポート文やオブジェクト指向コードに関する基本的な知識。

SDK をインストールする必要がある場合は、次を実行します。

```bash
pip install aspose-barcode
```

> **プロのコツ:** 仮想環境 (`python -m venv .venv`) を使用して依存関係を分離しましょう。

## 手順 1: ライブラリをインポートし、Planet バーコードジェネレータをインスタンス化

**Planet バーコード**画像を作成する最初のステップは、`BarcodeGenerator` オブジェクトを作成することです。コンストラクタは 2 つの引数を受け取ります。バーコードタイプ (`EncodeTypes.Planet`) とエンコードしたいデータです。

```python
# Step 1: Create a Planet barcode generator with the data to encode
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

# The string "123456" is the payload that will be encoded in the Planet symbol
generator = BarcodeGenerator(EncodeTypes.Planet, "123456")
```

*重要ポイント:* `BarcodeGenerator` はすべてのバーコード設定を保持するコアオブジェクトです。`EncodeTypes.Planet` を指定することで、郵便用途に最適な Planet シンボルが使用されます。

## 手順 2: サイズ設定 – X‑dimension（モジュール幅）の調整

Planet バーコードは X‑dimension に基づいて高さを自動計算します。X‑dimension に特定のピクセル値を設定すれば、手動で高さを算出せずに全体サイズを制御できます。

```python
# Step 2: Set the X‑dimension (module width) to 4 pixels for automatic height scaling
generator.parameters.barcode.x_dimension.pixels = 4
```

*解説:*  
* `generator.parameters.barcode.x_dimension` は、単一モジュールの幅を制御するプロパティ グループです。  
* `4` ピクセルを割り当てると、各バー（またはスペース）が 4 px の幅になります。ライブラリはこの幅に比例して高さをスケーリングし、Planet シンボルの正しいアスペクト比を保ちます。

> **よくある質問:** *もっと大きなバーコードが必要な場合は？*  
> ピクセル値を増やす（例: `8` や `12`）だけで高さも自動的に調整されるため、別途高さロジックを記述する必要はありません。

## 手順 3: バーコードの保存 – PNG 形式で画像を永続化

ジェネレータの設定が完了したら、**バーコードをファイルに保存**できます。`save` メソッドはファイルパスと画像形式の列挙値を受け取ります。

```python
# Step 3: Save the barcode as a PNG image
output_path = "YOUR_DIRECTORY/PostalPlanetAutoHeight.png"
generator.save(output_path, BarCodeImageFormat.Png)
print(f"Barcode saved to {output_path}")
```

*この方法を選ぶ理由:* PNG はロスレス圧縮を提供し、印刷やウェブ表示に適した鮮明なバーコードを生成します。別の形式（JPEG、BMP、TIFF）が必要な場合は、`BarCodeImageFormat.Png` を該当する列挙値に置き換えてください。

### 期待される出力

スクリプトを実行すると、`YOUR_DIRECTORY` 内に `PostalPlanetAutoHeight.png` という名前のファイルが作成されます。画像を開くと、`123456` をエンコードしたクリーンな Planet バーコードが表示され、各モジュールは 4 px の幅で高さは自動計算されています。

## 完全な実行可能サンプル

以下のプログラムを `generate_planet_barcode.py` という名前で保存し、実行できます。

```python
# generate_planet_barcode.py
# -------------------------------------------------
# Complete example: create, configure, and save a Planet barcode
# -------------------------------------------------

from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat
import os

def main():
    # Ensure the output directory exists
    output_dir = "output"
    os.makedirs(output_dir, exist_ok=True)

    # 1️⃣ Create the generator with the payload
    generator = BarcodeGenerator(EncodeTypes.Planet, "123456")

    # 2️⃣ Set the X‑dimension to control size (4 px = moderate size)
    generator.parameters.barcode.x_dimension.pixels = 4

    # 3️⃣ Save as PNG
    output_file = os.path.join(output_dir, "PostalPlanetAutoHeight.png")
    generator.save(output_file, BarCodeImageFormat.Png)

    print(f"✅ Barcode saved successfully: {output_file}")

if __name__ == "__main__":
    main()
```

`python generate_planet_barcode.py` を実行すると次が出力されます。

```
✅ Barcode saved successfully: output/PostalPlanetAutoHeight.png
```

生成された画像は、郵便ラベル、物流ソフトウェア、または Planet バーコードを受け付ける任意のシステムで使用できます。

## 応用編（任意）

### 画像形式の変更

ウェブ配信で JPEG が必要な場合は、`save` 呼び出しを次のように変更します。

```python
generator.save(output_file.replace(".png", ".jpg"), BarCodeImageFormat.Jpeg)
```

### 境界線や背景色の追加

ジェネレータの `parameters` オブジェクトには多くのビジュアル調整オプションがあります。

```python
# Add a light gray background
generator.parameters.barcode.back_color = (220, 220, 220)  # RGB tuple

# Add a thin black border
generator.parameters.barcode.border_width = 1
generator.parameters.barcode.border_color = (0, 0, 0)
```

これらの設定は、カラー用紙上にバーコードを表示する必要がある場合に便利です。

### エラーを優雅に処理する

本番レベルのコードを書く際は、保存処理を try‑except ブロックで囲み、I/O エラーを捕捉しましょう。

```python
try:
    generator.save(output_path, BarCodeImageFormat.Png)
except Exception as e:
    print(f"❌ Failed to save barcode: {e}")
```

## FAQ（よくある質問）

| 質問 | 回答 |
|----------|--------|
| **高さを手動で指定する必要がありますか？** | いいえ。Planet バーコードは X‑dimension から高さを導出するため、`x_dimension.pixels` を設定すれば十分です。 |
| **もっと長い文字列をエンコードできますか？** | Planet シンボルは最大 12 桁の数字をサポートします。これを超えると `ArgumentException` がスローされます。 |
| **生成された PNG はプリンターに適していますか？** | はい。PNG はロスレスで、解像度は X‑dimension に依存します。より高 DPI が必要な場合はピクセル値を上げてください。 |
| **他にどんなバーコードタイプが生成できますか？** | 同じ `BarcodeGenerator` クラスで QR、Code128、DataMatrix など多数のタイプを生成できます。`EncodeTypes.Planet` を別の列挙値に変更するだけです。 |

## 結論

これで **バーコードの保存方法**、**サイズ設定方法**、そして Aspose.BarCode Python ライブラリを使った **Planet バーコード**シンボルの作成方法がマスターできました。完全なスクリプトは、開始から終了までの **バーコードジェネレータの使用方法** を示しており、必要に応じて他の形式や色、エラーハンドリングシナリオへ拡張可能です。

### 次のステップ

* `EncodeTypes` を変えて QR コードや Code128 バーコードの生成を試す。  
* `generator.parameters` を操作し、色、余白、テキストキャプションをカスタマイズする。  
* Flask や Django のウェブサービスに統合し、オンデマンドでバーコードを生成できるようにする。

Happy coding, and enjoy the crisp, printable barcodes you can now generate with just a few lines of Python!

## 次に学ぶべきこと

以下のチュートリアルは、本ガイドで示したテクニックを基にした関連トピックを扱っています。各リソースには完全な動作コード例とステップバイステップの解説が含まれており、API の追加機能を習得したり、独自の実装アプローチを探求したりするのに役立ちます。

- [How to save PNG from a barcode generator example in Python](/barcode/english/python-java/general/how-to-save-png-from-a-barcode-generator-example-in-python/)
- [How to create planet barcode PNG with Python](/barcode/english/python-java/general/how-to-create-planet-barcode-png-with-python/)
- [How to create barcode with text using the Planet format in Python](/barcode/english/python-java/general/how-to-create-barcode-with-text-using-the-planet-format-in-p/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}