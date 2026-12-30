---
category: general
date: 2026-12-30
description: Pythonでバーコード画像を素早く作成—カスタム列でDatabar Expanded Stackedバーコードを生成し、テキストを追加し、PNGとして保存する方法を学ぶ。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create barcode image
- generate barcode with text
- how to configure columns
- barcode generator python
- how to save barcode
language: ja
lastmod: 2026-12-30
og_description: このチュートリアルでPythonを使ってバーコード画像を作成しましょう。テキスト付きバーコードの生成、列の設定、PNG形式での保存方法を学べます。
og_image_alt: Python‑generated Databar Expanded Stacked barcode with 4 columns saved
  as PNG
og_title: Pythonでバーコード画像を作成する – ステップバイステップガイド
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Create barcode image in Python quickly—generate a Databar Expanded
    Stacked barcode with custom columns, add text, and learn how to save barcode as
    PNG.
  headline: How to create barcode image in Python and configure columns
  type: TechArticle
tags:
- barcode
- python
- image-generation
title: Pythonでバーコード画像を作成し、列を設定する方法
url: /ja/python-java/general/how-to-create-barcode-image-in-python-and-configure-columns/
---

# Pythonでバーコード画像を作成し、列数を設定する方法

Pythonコードから **create barcode image** ファイルを作成する必要がある場合、このガイドが正確な手順を示します。カスタムテキストを含む Databar Expanded Stacked バーコードを生成し、列数を設定し、結果を PNG ファイルとして保存します。  

多くの開発者は、列数などのレイアウト詳細を制御しながら **generate barcode with text** を行う方法に疑問を持っています。このチュートリアルはその質問に答え、すぐに実行できるサンプルを提供します。

必要なライブラリのインストールからバーコードパラメータのカスタマイズ、最終的にディスクへ画像を書き込むまで、すべての手順を順に解説します。外部ドキュメントは不要です—コードをコピーして実行すれば、レポートやラベル、Web ページに埋め込めるバーコード画像が手に入ります。

## 前提条件

開始する前に、以下が揃っていることを確認してください。

* Python 3.8+ がインストールされていること。
* `python-barcode` パッケージまたは `BarcodeGenerator` クラスを提供する任意のバーコード SDK（例では仮想的な `aspose.barcode` スタイルの API を使用していますが、概念はほとんどのライブラリに適用できます）。
* 画像を保存したいディレクトリへの書き込み権限。

まだライブラリをインストールしていない場合は、次のコマンドを実行してください。

```bash
pip install aspose-barcode
```

> **Pro tip:** 依存関係を分離するために仮想環境（`python -m venv venv`）を使用してください。

## ステップ 1: バーコードクラスをインポートし、ジェネレータを作成する

**create barcode image** ファイルを作成するために最初に行うべきことは、目的のシンボルとエンコードしたいテキストを指定してジェネレータオブジェクトをインスタンス化することです。

```python
# Step 1: Import required classes
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

# Initialize the generator for Databar Expanded Stacked with custom text
generator = BarcodeGenerator(
    EncodeTypes.DatabarExpandedStacked,      # symbology
    "Databar Expanded Stacked long"         # text to encode
)
```

*Why this step matters*: `BarcodeGenerator` はバーコードタイプ（`EncodeTypes.DatabarExpandedStacked`）と人が読めるテキストを結び付けます。テキスト引数を省略すると、生成された画像は空になるかデフォルトデータが入るだけで、 **generating barcode with text** の目的が失われます。

## ステップ 2: バーコードの列数を設定する方法

デフォルトでは Databar Expanded Stacked 形式は単一列を使用します。視覚的密度を調整するには、`data_bar` パラメータグループの `columns` プロパティを設定します。

```python
# Step 2: Configure the barcode to use 4 columns
generator.parameters.barcode.data_bar.columns = 4
```

### 列設定の理解

* **何をするか:** 列数を増やすとエンコードされたデータがより多くの垂直スライスに分散され、バーコードは幅が広くなりますが、印刷サイズが大きい場合はスキャナが読み取りやすくなります。  
* **使用シーン:** ラベルに十分な横幅がある、またはスキャン信頼性を高めたい場合に列数の設定が推奨されます。  
* **エッジケース:** `columns` に許容範囲外（通常は 1‑4）の値を設定すると例外がスローされます。ユーザー入力から取得する場合は必ず値を検証してください。

## ステップ 3: バーコードを画像ファイルとして保存する方法

ジェネレータの設定が完了したら、**save barcode** 出力を PNG ファイル（またはサポートされている任意の形式）に保存できます。`save` メソッドは保存先パスと画像フォーマット列挙体を受け取ります。

```python
# Step 3: Save the generated barcode as a PNG image
output_path = "YOUR_DIRECTORY/DatabarExpandedCols4.png"
generator.save(output_path, BarCodeImageFormat.PNG)
print(f"Barcode image saved to {output_path}")
```

*Why this matters*: `save` 操作はラスタ表現をディスクに書き込み、PDF、HTML ページへの埋め込みや直接印刷が可能になります。`BarCodeImageFormat.PNG` を使用するとロスレス圧縮と広い互換性が確保されます。

### 期待される出力

上記の 3 つのステップを実行すると、`DatabarExpandedCols4.png` という名前のファイルが生成されます。ファイルを開くと、以下のイラストに似た **barcode image** が表示されます。

![Databar Expanded Stacked barcode with 4 columns](databar_expanded_cols4.png){alt="Pythonで生成されたDatabar Expanded Stackedバーコード（4列）PNGとして保存"}

画像にはバーの下にエンコードされたテキスト “Databar Expanded Stacked long” が表示されており、 **generated barcode with text** に成功したことが確認できます。

## 完全な実行可能サンプル

すべてをまとめた自己完結型スクリプトを `create_barcode.py` にコピーして実行してください。

```python
"""
Full example: create barcode image in Python,
configure columns, and save as PNG.
"""

from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

def create_databar_expanded_stacked(output_dir: str, filename: str = "DatabarExpandedCols4.png"):
    # Initialize generator with desired text
    generator = BarcodeGenerator(
        EncodeTypes.DatabarExpandedStacked,
        "Databar Expanded Stacked long"
    )

    # Configure to use 4 columns
    generator.parameters.barcode.data_bar.columns = 4

    # Build full output path
    output_path = f"{output_dir}/{filename}"

    # Save as PNG
    generator.save(output_path, BarCodeImageFormat.PNG)
    print(f"Barcode image saved to {output_path}")

if __name__ == "__main__":
    # Replace with your actual directory
    create_databar_expanded_stacked("YOUR_DIRECTORY")
```

このスクリプトを実行すると、前述の PNG ファイルが生成されます。`columns` の値、`EncodeTypes` 列挙体、テキスト文字列を変更して、独自のユースケースに合わせて調整してください。

## よくある質問とトラブルシューティング

| 質問 | 回答 |
|----------|--------|
| **他のバーコードタイプも生成できますか？** | はい。`EncodeTypes.DatabarExpandedStacked` を `EncodeTypes.Code128` や `EncodeTypes.QR` など、サポートされている任意の列挙値に置き換えてください。 |
| **ディレクトリが存在しない場合はどうなりますか？** | `save` メソッドは `FileNotFoundError` をスローします。事前に `os.makedirs(output_dir, exist_ok=True)` でディレクトリを作成してください。 |
| **画像フォーマットを変更するには？** | `BarCodeImageFormat.JPEG` や `BarCodeImageFormat.BMP` など、別の `BarCodeImageFormat` 値を `save` に渡してください。 |
| **画像解像度を設定する方法はありますか？** | `save` を呼び出す前に `generator.parameters.image.resolution` を調整してください。 |
| **バーコードを PDF に埋め込むには？** | まず PNG を生成し、`reportlab` などの PDF ライブラリで画像を挿入してください。 |

## 本番環境での使用時のヒント

* **入力の検証** – ユーザーが制御する場合は、ジェネレータに渡すテキストを必ずサニタイズし、インジェクション攻撃を防止してください。  
* **生成画像のキャッシュ** – 同じバーコードが頻繁に要求される場合は、PNG を保存してディスクまたは CDN から配信すると効率的です。  
* **バッチ処理** – ループで生成ロジックをラップし、複数のバーコードを一度に作成できます。パフォーマンス向上のために単一の `BarcodeGenerator` インスタンスを再利用してください。

## 結論

Python で **create barcode image** ファイルを作成し、**generate barcode with text**、列数の **configure columns**、そして PNG として **save barcode** する方法が分かりました。ジェネレータの初期化、列数の調整、画像の書き出しという 3 ステップのプロセスに従うだけで、在庫管理システムから自動レポート生成まで、あらゆる Python 主導のワークフローにバーコードを組み込めます。

さらに学びたいですか？ QR コードの生成、色の調整、`reportlab` を使った PDF への直接埋め込みなどに挑戦してみてください。ここで紹介した基礎があれば、拡張もスムーズに行えます。

Happy coding!

## 次に学ぶべきことは？

以下のチュートリアルは、本ガイドで示したテクニックを基にした関連トピックを扱っています。各リソースには完全なコード例とステップバイステップの解説が含まれており、API の追加機能を習得したり、別の実装アプローチを自分のプロジェクトに取り入れたりするのに役立ちます。

- [PythonでAspose.BarCodeを使用してバーコード画像を作成する方法](/barcode/english/python-java/general/how-to-create-barcode-image-in-python-with-aspose-barcode/)
- [QRバーコードを作成し、PNG画像としてエクスポートする方法](/barcode/english/python-java/general/how-to-create-qr-barcode-and-export-it-as-a-png-image/)
- [Pythonで郵便バーコード画像を作成する方法](/barcode/english/python-java/general/how-to-create-postal-barcode-image-with-python/)