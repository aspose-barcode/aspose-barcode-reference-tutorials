---
category: general
date: 2026-12-22
description: Planetシンボロジーを使用してPythonでバーコードを生成する方法を学びましょう。このステップバイステップガイドでは、空白のバーを持つPlanetバーコードの作成方法も示しています。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to generate barcode
- create planet barcode
- Python barcode library
- Planet symbology
- empty bar barcode
- barcode image format PNG
language: ja
lastmod: 2026-12-22
og_description: Planetシンボロジーを使用してPythonでバーコードを生成する方法。このガイドに従って、カスタムサイズと空白バーを持つPlanetバーコードを作成しましょう。
og_image_alt: Python code generating a Planet barcode saved as PNG
og_title: PythonでPlanetバーコードを使用してバーコードを生成する方法
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Learn how to generate barcode in Python using the Planet symbology.
    This step‑by‑step guide also shows how to create planet barcode with empty bars.
  headline: How to generate barcode with a Planet barcode in Python
  type: TechArticle
- description: Learn how to generate barcode in Python using the Planet symbology.
    This step‑by‑step guide also shows how to create planet barcode with empty bars.
  name: How to generate barcode with a Planet barcode in Python
  steps:
  - name: Install the Aspose.BarCode package
    text: '```bash pip install aspose-barcode ```'
  - name: Expected output
    text: Running the script creates a file similar to the one shown below (the image
      is a placeholder for illustration purposes).
  - name: Adjusting image size and background color
    text: '```python barcode_generator.parameters.image.width = 300 # width in pixels
      barcode_generator.parameters.image.height = 150 # height in pixels barcode_generator.parameters.image.background_color
      = System.Drawing.Color.LightGray ```'
  - name: Changing the foreground color
    text: '```python barcode_generator.parameters.barcode.bar_color = System.Drawing.Color.DarkBlue
      ```'
  - name: Exporting to other formats
    text: '```python barcode_generator.save("PlanetBarcode.jpg", BarCodeImageFormat.JPEG)
      barcode_generator.save("PlanetBarcode.tif", BarCodeImageFormat.TIFF) ```'
  - name: Handling non‑numeric data
    text: Planet barcodes only accept up to six numeric characters. Attempting to
      encode `"ABC123"` raises an `ArgumentException`. Validate your input before
      calling `generate_planet_barcode`.
  type: HowTo
tags:
- barcode
- Python
- Aspose.BarCode
- image generation
title: PythonでPlanetバーコードを使用してバーコードを生成する方法
url: /ja/python-java/general/how-to-generate-barcode-with-a-planet-barcode-in-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# PythonでPlanetバーコードを生成する方法

Pythonで**バーコードの生成方法**を知りたい場合、このガイドではプロセス全体を順を追って説明します。また、**Planetバーコード**をカスタマイズ可能なサイズと空白バーで作成し、結果をPNG画像として保存する方法も示します。

プログラムでバーコードを生成することで、グラフィックエディタを使用する手作業の工程が不要になり、すべてのスキャンが一貫したものになることが保証されます。このチュートリアルの最後までに、以下ができるようになります：

* 必要なライブラリをインストールする。
* 独自のデータでPlanetバーコードジェネレータを初期化する。
* 細部を表現するためにX‑dimensionを調整する。
* 空白（未塗りつぶし）バーでバーコードを描画する。
* 画像をディスクに保存し、出力を検証する。

この例では、**Aspose.BarCode for Python via .NET** ライブラリを使用しています。このライブラリは150以上のバーコードシンボロジーをサポートしており、稀に使用されるPlanetフォーマットも含まれます。

## 前提条件

| 要件 | 理由 |
|------|------|
| Python 3.9 以上 | ライブラリは .NET 6+ を対象としており、`pythonnet` を通じて Python から利用できます。 |
| `pip` (Python パッケージマネージャ) | Aspose.BarCode パッケージをインストールするためです。 |
| 出力画像用の書き込み可能ディレクトリ | スクリプトは PNG ファイルをこの場所に保存します。 |

### Aspose.BarCode パッケージのインストール

```bash
pip install aspose-barcode
```

`ImportError` で .NET ランタイムが見つからない旨のエラーが出た場合は、Microsoft のサイトから最新の .NET 6 SDK をインストールし、`dotnet` が PATH に含まれていることを確認してください。

## バーコード生成方法 – 完全な Python 例

以下のスクリプトは、**Planetバーコードを作成**し、空白バーを設定し、画像を `PlanetEmptyBars.png` として書き出す、自己完結型の実行可能な例です。

```python
# barcode_planet_example.py
import os
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

def generate_planet_barcode(data: str, output_path: str, x_pixels: int = 4, filled: bool = False):
    """
    Generates a Planet barcode with the given data.

    Args:
        data: The string to encode (Planet supports numeric data up to 6 digits).
        output_path: Full file path where the PNG image will be saved.
        x_pixels: Width of a single module (X‑dimension) in pixels. Default is 4 for finer detail.
        filled: When False the bars are rendered empty (unfilled). When True they are solid.
    """
    # Step 1: Create a Planet barcode generator with the desired data
    barcode_generator = BarcodeGenerator(EncodeTypes.PLANET, data)

    # Step 2: Set the module (X) dimension to the requested pixel size
    barcode_generator.parameters.barcode.x_dimension.pixels = x_pixels

    # Step 3: Configure the barcode to render empty (unfilled) bars
    barcode_generator.parameters.barcode.filled_bars = filled

    # Ensure the output directory exists
    os.makedirs(os.path.dirname(output_path), exist_ok=True)

    # Step 4: Save the generated barcode as a PNG image
    barcode_generator.save(output_path, BarCodeImageFormat.PNG)

    print(f"Barcode saved to {output_path}")

if __name__ == "__main__":
    # Example usage – change the values as needed
    data_to_encode = "123456"                     # Planet accepts up to 6 numeric characters
    output_file = "output/PlanetEmptyBars.png"   # Adjust the directory to your preference

    generate_planet_barcode(
        data=data_to_encode,
        output_path=output_file,
        x_pixels=4,        # finer detail than the default 2‑pixel module
        filled=False      # render empty bars (the core of this tutorial)
    )
```

**各ステップが重要な理由**

1. **ジェネレータの作成** – `BarcodeGenerator` クラスはすべてのバーコードタイプのエントリーポイントです。`EncodeTypes.PLANET` を渡すことで、ライブラリにPlanetシンボロジーを使用させます。これは一部の国の郵便サービスに最適です。
2. **X‑dimension の設定** – `x_dimension.pixels` プロパティは単一モジュールの幅を制御します。`4` の値は、スキャン可能なままより高解像度のバーコードを生成し、視覚的なディテールを増やします。
3. **空白バーの描画** – `filled_bars` を `False` に設定すると、バーの輪郭だけが描画されます。ブランドやデザイン上の制約で「空洞」外観が必要な場合に便利です。
4. **PNG で保存** – `BarCodeImageFormat.PNG` はロスレス画像を生成し、信頼できるスキャンに必要な鮮明なエッジを保持します。

### 期待される出力

スクリプトを実行すると、以下に示すようなファイルが作成されます（画像は説明用のプレースホルダーです）。

![Pythonで生成された空白バー付きPlanetバーコード](/images/planet-empty-bars.png){: .align-center alt="PNGとして保存されたPlanetバーコードを生成するPythonコード"}

`output/PlanetEmptyBars.png` を任意の画像ビューアで開くと、数値文字列 `123456` を表す未塗りつぶしのバーが矩形パターンで表示されます。Planet をサポートするバーコードリーダーで画像をスキャンすると、元のデータが返されます。

## カスタムオプションでPlanetバーコードを作成する手順

バーコードをさらに調整したい場合、Aspose.BarCode API は多数の追加パラメータを提供しています。以下は **Planetバーコード** 画像を作成する際に遭遇しやすい一般的なバリエーションです。

### 画像サイズと背景色の調整

```python
barcode_generator.parameters.image.width = 300   # width in pixels
barcode_generator.parameters.image.height = 150  # height in pixels
barcode_generator.parameters.image.background_color = System.Drawing.Color.LightGray
```

### 前景色の変更

```python
barcode_generator.parameters.barcode.bar_color = System.Drawing.Color.DarkBlue
```

### 他のフォーマットへのエクスポート

```python
barcode_generator.save("PlanetBarcode.jpg", BarCodeImageFormat.JPEG)
barcode_generator.save("PlanetBarcode.tif", BarCodeImageFormat.TIFF)
```

### 非数値データの取り扱い

Planetバーコードは最大6桁の数値文字のみ受け付けます。`"ABC123"` をエンコードしようとすると `ArgumentException` が発生します。`generate_planet_barcode` を呼び出す前に入力を検証してください。

```python
if not data.isdigit() or len(data) > 6:
    raise ValueError("Planet barcode requires 1‑6 numeric characters.")
```

## よくある落とし穴とプロのコツ

| 落とし穴 | 回避方法 |
|----------|----------|
| **.NET ランタイムが見つからない** | 最新の .NET 6 SDK をインストールし、`dotnet --info` がエラーなく実行できることを確認してください。 |
| **データ長が不正** | Planetバーコードは最大6桁を受け付けます。必要に応じて文字列を切り詰めるかパディングしてください。 |
| **ファイル権限エラー** | 書き込み先ディレクトリが存在し、書き込み権限があることを確認してください。例のように `os.makedirs(..., exist_ok=True)` を使用します。 |
| **予期しない画像サイズ** | デフォルトの画像サイズは印刷には小さすぎる場合があります。`image.width` と `image.height` を明示的に設定してください。 |
| **`filled_bars` フラグの混乱** | `True` は実線バー、`False` は輪郭のみを描画します。必要なビジュアルスタイルに合わせてフラグを再確認してください。 |

**プロのコツ:** バッチで多数のバーコードを生成する場合、単一の `BarcodeGenerator` インスタンスを再利用し、`code_text` プロパティだけを更新してください。これによりオブジェクト生成のオーバーヘッドが削減され、処理速度が向上します。

## バーコードが機能するか確認する

PNG を保存した後、任意の無料バーコードスキャナーアプリ（例: ZXing Companion）を使用してデータを確認できます。

1. モバイルデバイスでスキャナーアプリを開く。
2. モニタに表示された `PlanetEmptyBars.png` にカメラを向ける。
3. アプリは `123456`（またはエンコードしたデータ）を表示するはずです。

スキャナーがエラーを報告した場合、以下を確認してください：

* 画像が圧縮されていないこと（ロスレス品質の PNG を使用）。
* X‑dimension が低すぎないこと（2 ピクセル未満の値は読めなくなる可能性があります）。
* バーコードデータが Planet の数値のみの規則に従っていること。

## 結論

このチュートリアルでは、Pythonで**バーコードの生成方法**を学び、特に**空白バー、カスタムモジュールサイズ、PNG 出力**を備えた Planet バーコードの作成方法を学びました。完全な実行可能例は、Aspose.BarCode パッケージのインストールから最終画像の検証まで、必要なすべての手順を示しています。

以下のようにこの基盤を拡張できます：

* `EncodeTypes.PLANET` を他のシンボロジーに置き換えて、QR、Code128、DataMatrix などを生成する。
* バーコード生成をウェブサービスやバッチ処理パイプラインに統合する。
* ブランドガイドラインに合わせて色、サイズ、画像フォーマットをカスタマイズする。

コーディングを楽しんで、スキャンが常に完璧でありますように！

## 次に学ぶべきことは？

以下のチュートリアルは、本ガイドで示した手法を基にした密接に関連するトピックを扱っています。各リソースには、ステップバイステップの解説と完全な動作コード例が含まれており、追加の API 機能を習得し、独自プロジェクトで代替実装アプローチを検討するのに役立ちます。

- [PythonでPlanetバーコードPNGを作成する方法](/barcode/english/python-java/general/how-to-create-planet-barcode-png-with-python/)
- [PythonでPlanetフォーマットを使用してテキスト付きバーコードを作成する方法](/barcode/english/python-java/general/how-to-create-barcode-with-text-using-the-planet-format-in-p/)
- [塗りつぶしバーと空白バーを持つPlanetバーコードの作成方法](/barcode/english/python-java/general/how-to-create-planet-barcode-with-filled-and-empty-bars/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}