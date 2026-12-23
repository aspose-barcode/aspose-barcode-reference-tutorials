---
category: general
date: 2026-12-22
description: Pelajari cara menghasilkan barcode di Python, mengatur kolom, mengatur
  baris, dan menyimpan gambar menggunakan generator barcode.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to generate barcode
- how to set columns
- how to set rows
- barcode generator python
language: id
lastmod: 2026-12-22
og_description: Cara menghasilkan barcode di Python, mengatur kolom dan baris, serta
  mengekspor sebagai PNG dengan generator barcode.
og_image_alt: Python code generating a Databar Expanded Stacked barcode saved as PNG
og_title: Cara membuat barcode dengan Python – atur kolom & baris
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Learn how to generate barcode in Python, set columns, set rows, and
    save the image using a barcode generator.
  headline: How to generate barcode with Python, set columns and rows
  type: TechArticle
- description: Learn how to generate barcode in Python, set columns, set rows, and
    save the image using a barcode generator.
  name: How to generate barcode with Python, set columns and rows
  steps:
  - name: '**Validate input** – never trust external data for `columns` and `rows`.
      Ensure they fall within the allowed range.'
    text: '**Validate input** – never trust external data for `columns` and `rows`.
      Ensure they fall within the allowed range.'
  - name: '**Cache generated images** – if the same barcode is requested repeatedly,
      store the PNG on disk or in memory to avoid recomputation.'
    text: '**Cache generated images** – if the same barcode is requested repeatedly,
      store the PNG on disk or in memory to avoid recomputation.'
  - name: '**Thread safety** – `BarcodeGenerator` instances are not thread‑safe. Create
      a new instance per request in a web service.'
    text: '**Thread safety** – `BarcodeGenerator` instances are not thread‑safe. Create
      a new instance per request in a web service.'
  - name: '**Performance** – Rendering a barcode takes ~10‑30 ms on a modern CPU.
      For batch processing, consider reusing a single generator and only updating
      the `text` property.'
    text: '**Performance** – Rendering a barcode takes ~10‑30 ms on a modern CPU.
      For batch processing, consider reusing a single generator and only updating
      the `text` property.'
  type: HowTo
tags:
- barcode
- python
- image generation
title: Cara menghasilkan barcode dengan Python, mengatur kolom dan baris
url: /id/python-java/general/how-to-generate-barcode-with-python-set-columns-and-rows/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cara menghasilkan barcode dengan Python, mengatur kolom dan baris

Jika Anda perlu **cara menghasilkan barcode** dalam aplikasi Python, panduan ini menunjukkan alur kerja lengkap. Anda akan melihat cara mengatur kolom, cara mengatur baris, dan cara mengekspor hasilnya sebagai file PNG menggunakan pustaka pembuat barcode yang populer.

Membuat barcode secara programatik menghilangkan langkah manual menggunakan alat desktop dan memungkinkan Anda menyematkan gambar langsung ke dalam laporan, faktur, atau aplikasi seluler. Contoh di bawah menggunakan paket `aspose-barcode`, yang mendukung format Databar Expanded Stacked, tetapi konsepnya berlaku untuk pustaka apa pun yang menyediakan API bergaya `BarcodeGenerator`.

## Prasyarat

Sebagai persiapan, pastikan Anda memiliki:

* Python 3.8 atau yang lebih baru terpasang.
* Lingkungan yang kompatibel dengan pip (virtualenv, conda, atau interpreter sistem).
* Akses internet untuk menginstal paket `aspose-barcode` (atau generator barcode lain yang mengikuti pola yang sama).

```bash
pip install aspose-barcode
```

> **Pro tip:** Jika Anda lebih suka implementasi murni Python, paket `python-barcode` juga berfungsi, tetapi saat ini tidak mendukung simbolologi Databar Expanded Stacked yang digunakan dalam tutorial ini.

## Langkah 1: Impor pustaka dan buat generator (cara menghasilkan barcode)

Langkah pertama adalah mengimpor kelas yang diperlukan dan menginstansiasi `BarcodeGenerator`. Konstruktor menerima dua argumen: tipe barcode (`EncodeTypes.DatabarExpandedStacked`) dan teks yang ingin Anda enkode.

```python
from aspose.barcode import BarCodeGenerator, EncodeTypes, BarCodeImageFormat

# Create a generator for a Databar Expanded Stacked barcode with the desired text
generator = BarCodeGenerator(
    EncodeTypes.DatabarExpandedStacked,
    "Databar Expanded Stacked long"
)
```

*Mengapa ini penting:* Menginstansiasi generator mengalokasikan mesin rendering internal dan mempersiapkannya untuk menerima parameter tata letak. Tanpa objek ini Anda tidak dapat mengubah kolom atau baris.

## Langkah 2: Konfigurasikan tata letak barcode – atur 4 kolom dan 3 baris (cara mengatur kolom, cara mengatur baris)

Sebagian besar barcode 2‑D memiliki properti tata letak seperti jumlah kolom dan baris. Dalam API Aspose properti ini diakses melalui `generator.parameters.barcode.data_bar`.

```python
# Set 4 columns
generator.parameters.barcode.data_bar.columns = 4

# Set 3 rows
generator.parameters.barcode.data_bar.rows = 3
```

*Mengapa Anda harus mengatur kolom dan baris:* Format Databar Expanded Stacked dapat mengenkode lebih banyak data ketika Anda meningkatkan ukuran matriksnya. Menyesuaikan kolom dan baris memungkinkan Anda menyeimbangkan keterbacaan dengan jumlah informasi yang disimpan.

### Memahami batas kolom dan baris

* **Kolom maksimum:** 9 (tergantung pada versi simbolologi).
* **Baris maksimum:** 9.
* **Nilai minimum:** 1 kolom dan 1 baris.

Jika Anda meminta nilai di luar rentang ini, pustaka akan melempar `ValueError`. Selalu validasi input pengguna sebelum menerapkannya.

## Langkah 3: Simpan barcode yang dihasilkan sebagai gambar PNG (barcode generator python)

Setelah mengonfigurasi tata letak, Anda dapat merender barcode ke file gambar. Metode `save` menerima jalur target dan format gambar yang diinginkan.

```python
# Save the generated barcode as a PNG image
output_path = "output/DatabarExpandedStacked_4x3.png"
generator.save(output_path, BarCodeImageFormat.Png)
print(f"Barcode saved to {output_path}")
```

*Mengapa PNG:* PNG mempertahankan kualitas lossless, yang penting bagi pemindai yang mengandalkan tepi yang tajam. Jika Anda membutuhkan file yang lebih kecil, Anda dapat beralih ke `BarCodeImageFormat.Jpeg`, tetapi perhatikan artefak kompresi.

### Output yang diharapkan

Membuka `DatabarExpandedStacked_4x3.png` akan menampilkan barcode hitam‑putih kontras tinggi dengan matriks 4 × 3. Memindai gambar dengan pembaca barcode standar harus mengembalikan teks asli `"Databar Expanded Stacked long"`.

![Python barcode generator output showing Databar Expanded Stacked barcode](https://example.com/images/databar-expanded-stacked.png){.align-center alt="Output generator barcode Python menampilkan barcode Databar Expanded Stacked"}

## Skrip lengkap yang dapat dijalankan

Menggabungkan semua bagian memberikan Anda satu skrip yang dapat Anda salin, tempel, dan jalankan:

```python
# -*- coding: utf-8 -*-
"""
How to generate barcode in Python, set columns and rows,
and save as PNG using Aspose.BarCode.
"""

from aspose.barcode import BarCodeGenerator, EncodeTypes, BarCodeImageFormat
import os

def main():
    # Ensure the output directory exists
    out_dir = "output"
    os.makedirs(out_dir, exist_ok=True)

    # Step 1: create the generator (how to generate barcode)
    generator = BarCodeGenerator(
        EncodeTypes.DatabarExpandedStacked,
        "Databar Expanded Stacked long"
    )

    # Step 2: configure layout (how to set columns, how to set rows)
    generator.parameters.barcode.data_bar.columns = 4  # set 4 columns
    generator.parameters.barcode.data_bar.rows = 3     # set 3 rows

    # Step 3: save as PNG (barcode generator python)
    output_file = os.path.join(out_dir, "DatabarExpandedStacked_4x3.png")
    generator.save(output_file, BarCodeImageFormat.Png)

    print(f"Barcode generated and saved to: {output_file}")

if __name__ == "__main__":
    main()
```

Menjalankan skrip menghasilkan file PNG yang dijelaskan sebelumnya. Anda dapat mengubah nilai `columns` dan `rows` untuk bereksperimen dengan ukuran matriks yang berbeda.

## Variasi umum dan kasus tepi

| Situasi | Apa yang diubah | Mengapa |
|-----------|----------------|-----|
| **Simbolologi berbeda** | Ganti `EncodeTypes.DatabarExpandedStacked` dengan `EncodeTypes.QR` atau `EncodeTypes.Code128`. | Memungkinkan Anda menghasilkan QR code, Code‑128, dll., menggunakan pola generator yang sama. |
| **Teks dinamis** | Berikan variabel alih-alih string yang ditulis keras. | Berguna saat mengenkode nomor pesanan, URL, atau ID pengguna. |
| **Warna khusus** | Gunakan `generator.parameters.barcode.back_color = Color.White` dan `generator.parameters.barcode.fore_color = Color.Blue`. | Meningkatkan integrasi visual dengan pedoman merek. |
| **Penanganan error** | Bungkus blok generasi dalam `try/except` untuk menangkap `ValueError` pada nomor kolom/baris yang tidak valid. | Mencegah crash ketika input pengguna berada di luar rentang. |

## Tips untuk penggunaan produksi

1. **Validasi input** – jangan pernah mempercayai data eksternal untuk `columns` dan `rows`. Pastikan mereka berada dalam rentang yang diizinkan.
2. **Cache gambar yang dihasilkan** – jika barcode yang sama diminta berulang kali, simpan PNG di disk atau memori untuk menghindari perhitungan ulang.
3. **Keamanan thread** – instance `BarcodeGenerator` tidak thread‑safe. Buat instance baru per permintaan dalam layanan web.
4. **Kinerja** – Merender barcode memakan ~10‑30 ms pada CPU modern. Untuk pemrosesan batch, pertimbangkan untuk menggunakan kembali satu generator dan hanya memperbarui properti `text`.

## Kesimpulan

Anda kini tahu **cara menghasilkan barcode** di Python, cara **mengatur kolom**, cara **mengatur baris**, dan cara menyimpan hasilnya dengan pustaka **barcode generator python**. Skrip lengkap menunjukkan alur end‑to‑end—dari menginstal paket hingga menghasilkan file PNG siap dipindai.

Selanjutnya, jelajahi topik terkait seperti **cara menghasilkan QR code di Python**, **cara menyematkan barcode dalam laporan PDF**, atau **cara membuat barcode secara dinamis dalam Flask API**. Masing‑masing topik ini dibangun di atas langkah dasar yang sama yang dibahas di sini, sehingga Anda dapat memperluas solusi dengan percaya diri.

Selamat coding, dan semoga pemindaian Anda selalu bebas error!

## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik yang sangat terkait yang dibangun di atas teknik yang ditunjukkan dalam panduan ini. Setiap sumber menyertakan contoh kode yang lengkap dan berfungsi dengan penjelasan langkah demi langkah untuk membantu Anda menguasai fitur API tambahan dan menjelajahi pendekatan implementasi alternatif dalam proyek Anda.

- [Cara menghasilkan gambar barcode di Python menggunakan Aspose.BarCode](/barcode/english/python-java/general/how-to-generate-barcode-images-in-python-using-aspose-barcod/)
- [Cara menyimpan PNG dari contoh generator barcode di Python](/barcode/english/python-java/general/how-to-save-png-from-a-barcode-generator-example-in-python/)
- [Cara Menghasilkan Gambar QR Code di Python dengan Aspose.Barcode – Panduan Lengkap](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}