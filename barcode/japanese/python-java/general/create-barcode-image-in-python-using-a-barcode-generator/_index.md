---
category: general
date: 2026-12-30
description: Pythonでバーコード画像をすばやく作成します。Pythonのバーコードジェネレーターを使ってバーコードを生成し、PNGとして保存する方法を学びましょう。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create barcode image
- how to generate barcode
- python barcode generator
- Databar Expanded Stacked Python
- barcode layout rows columns
language: ja
lastmod: 2026-12-30
og_description: この完全なチュートリアルでPythonを使ってバーコード画像を作成しましょう。バーコードの生成方法、行と列の設定方法、そしてPNGとして保存する方法を学べます。
og_image_alt: Generated Databar Expanded Stacked barcode saved as a PNG image
og_title: Pythonでバーコード画像を作成する – ステップバイステップガイド
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Create barcode image in Python quickly. Learn how to generate barcode
    with a Python barcode generator and save it as PNG.
  headline: Create barcode image in Python using a barcode generator
  type: TechArticle
tags:
- barcode
- python
- image generation
title: バーコードジェネレーターを使用してPythonでバーコード画像を作成する
url: /ja/python-java/general/create-barcode-image-in-python-using-a-barcode-generator/
---

# Python のバーコードジェネレータを使用してバーコード画像を作成する

Python で **バーコード画像を作成** したい場合は、このガイドに従って正確な手順を確認してください。Python のバーコードジェネレータで **バーコードを生成** し、レイアウトを設定し、結果を PNG ファイルに書き出す方法が分かります。

バーコードの生成は、在庫管理システムやチケットプラットフォーム、機械が読み取れる識別子が必要なあらゆるアプリケーションで一般的です。このチュートリアルで学べることは次のとおりです。

* 必要なライブラリをインストールする。
* Databar Expanded Stacked シンボロジー用のバーコードジェネレータを初期化する。
* 3 行 × 5 列のカスタムレイアウトを設定する。
* 最終的な **バーコード画像** を PNG ファイルとして保存する。

ライブラリの事前知識は不要です—Python 3 が動作すればすぐに始められます。

## 必要なライブラリのインストールとインポート

コードを書く前に、`BarcodeGenerator` を提供するライブラリを追加します。最も一般的な選択肢は **Aspose.BarCode for Python via .NET** です（以下の例は `aspose.barcode` パッケージを使用）。`pip` でインストールします。

```bash
pip install aspose-barcode
```

次に、必要なシンボルをインポートします。

```python
# Import the core classes from the Aspose.BarCode package
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat
```

*このインポートが重要な理由*：`BarcodeGenerator` はバーコードオブジェクトを作成し、`EncodeTypes` はシンボロジーを選択し、`BarCodeImageFormat` はライブラリに書き出す画像形式を指示します。

## Python バーコードジェネレータでバーコード画像を作成する

最初の実装ステップは、目的のシンボロジーとエンコードしたいテキストでジェネレータをインスタンス化することです。この例では、長い数値文字列に適した **Databar Expanded Stacked** タイプを使用します。

```python
# Step 1: Create a barcode generator for the Databar Expanded Stacked symbology
barcode_generator = BarcodeGenerator(
    EncodeTypes.DatabarExpandedStacked,
    "Databar Expanded Stacked long"
)
```

`EncodeTypes.DatabarExpandedStacked` 定数は、単純な線形バージョンよりも多くのデータを保持できるスタック型バーコードを生成するようエンジンに指示します。第2引数はエンコードされる人が読めるテキストです。

## バーコードレイアウトの行と列を調整する

スタック型バーコードはグリッド状に配置できます。行と列を制御することで、ラベルや UI コンポーネント上の特定の領域に画像を収められます。

```python
# Step 2: Configure the barcode layout – 3 rows and 5 columns
barcode_generator.parameters.barcode.data_bar.rows = 3
barcode_generator.parameters.barcode.data_bar.columns = 5
```

`rows = 3` と `columns = 5` を設定すると、3 × 5 のサブバー行列が作成されます。別の形状が必要な場合は、この 2 つのプロパティを変更するだけです。ライブラリは組み合わせを検証し、サポートされていないレイアウトの場合は情報豊富な例外がスローされます。

## バーコードを PNG 画像として保存する

最後に、生成した画像をディスクに書き出します。PNG はロスレスで広くサポートされているため、PDF への埋め込みや HTTP 経由での送信など、後続の処理に最適です。

```python
# Step 3: Save the generated barcode as a PNG image
output_path = "YOUR_DIRECTORY/DatabarExpandedRows3Cols5.png"
barcode_generator.save(output_path, BarCodeImageFormat.PNG)
print(f"Barcode image saved to {output_path}")
```

スクリプトが完了すると、指定したフォルダーに `DatabarExpandedRows3Cols5.png` という名前のファイルが作成されます。ファイルを開くと、スキャン可能な鮮明で高コントラストなバーコードが表示されます。

### 期待される出力

完全なスクリプトを実行すると、コンソールに次のような行が表示されます。

```
Barcode image saved to YOUR_DIRECTORY/DatabarExpandedRows3Cols5.png
```

PNG ファイルは概念的なイラストとして以下のようになります。

```
+---------------------------------------------------+
| █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ |
| █           Databar Expanded Stacked long       █ |
+---------------------------------------------------+
```

正確なピクセルサイズはライブラリのデフォルト DPI（通常 300 dpi）に依存します。ファイルサイズを小さくしたい場合は、`barcode_generator.save(..., resolution=200)` のように DPI を変更できます。

## 代替シンボロジーでバーコードを生成する方法

同じパターンは、Aspose.BarCode がサポートするすべてのシンボロジーで機能します。`EncodeTypes.DatabarExpandedStacked` を別の定数に置き換えるだけです。例として `EncodeTypes.QR`（QR コード）や `EncodeTypes.Code128`（従来の線形バーコード）があります。

```python
# Example: generate a QR code instead
qr_generator = BarcodeGenerator(EncodeTypes.QR, "https://example.com")
qr_generator.save("qr_example.png", BarCodeImageFormat.PNG)
```

**ヒント**：シンボロジーを切り替えると、レイアウトプロパティ（`rows`、`columns`）が適用されない場合があります。必ず API ドキュメントで選択したタイプの仕様を確認してください。

## よくある落とし穴とトラブルシューティング

| 症状 | 考えられる原因 | 対策 |
|--------|--------------|-----|
| `AttributeError: 'BarcodeGenerator' object has no attribute 'parameters'` | `aspose-barcode` のバージョンが古い | `pip install --upgrade aspose-barcode` でアップグレード |
| 保存した画像が真っ白または空白になる | テキスト文字列が選択したシンボロジーの容量を超えている | データを短くするか、容量の大きいシンボロジー（例：`DatabarExpandedStacked`）に変更 |
| PNG のサイズが巨大になる | デフォルト DPI が 300 である | `save()` の `resolution` 引数に低い値（例：`resolution=150`）を指定 |
| スキャナがバーコードを読み取れない | コントラストがスキャナに対して低すぎる | 背景を白、前景を黒にし、アンチエイリアス設定を避ける |

これらの問題に早めに対処すれば、バーコード作成を大規模なワークフローに組み込む際の時間を大幅に節約できます。

## 次のステップと関連トピック

プログラムで **バーコード画像を作成** できるようになったので、以下のような拡張も検討してみてください。

* **PNG を PDF レポートに埋め込む** – 「Python で画像を PDF に追加する方法」のガイドをご参照ください。  
* **Flask API でリアルタイムにバーコードを生成** – PNG を HTTP 応答として返す方法を学びます。  
* **CSV の商品コード一覧を一括処理** – 行をループし、各エントリに同じジェネレータを呼び出す方法。

これらすべての拡張は、ここで学んだコアパターン（ジェネレータをインスタンス化し、設定し、結果を保存）をそのまま利用します。

--- 

*これで、専用のバーコードジェネレータを使って Python で **バーコード画像を生成** する方法が分かりました。行/列設定を変えてみたり、他のシンボロジーに挑戦したり、コードを自分のアプリケーションに統合して実験してみてください。*

## 次に学ぶべきことは？

以下のチュートリアルは、本ガイドで示した手法を基にした、密接に関連するトピックを扱っています。各リソースには、ステップバイステップの解説と完全な動作コード例が含まれており、追加の API 機能を習得したり、代替実装アプローチを自分のプロジェクトで試したりするのに役立ちます。

- [Python のバーコードジェネレータ例から PNG を保存する方法](/barcode/english/python-java/general/how-to-save-png-from-a-barcode-generator-example-in-python/)
- [Python で QR バーコードを生成し画像を保存する](/barcode/english/python/general/generate-qr-barcode-and-save-image-with-python/)
- [Python でバーコードを生成し、列と行を設定する方法](/barcode/english/python-java/general/how-to-generate-barcode-with-python-set-columns-and-rows/)