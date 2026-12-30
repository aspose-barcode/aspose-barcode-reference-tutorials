---
category: general
date: 2026-12-30
description: Tutorial generator barcode Python menunjukkan cara menghasilkan barcode
  Planet, membuat bar kosong, dan menyimpan gambar barcode sebagai PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- barcode generator python
- how to generate planet barcode
- create planet barcode
- barcode image save
- how to create empty barcode
language: id
lastmod: 2026-12-30
og_description: Generator barcode Python memungkinkan Anda menghasilkan barcode Planet,
  mengatur bar kosong, dan menyimpan gambar barcode. Ikuti tutorial langkah demi langkah
  ini untuk menguasai pembuatan barcode di Python.
og_image_alt: barcode generator python example output showing empty Planet barcode
  PNG
og_title: Generator barcode Python – panduan lengkap membuat barcode Planet
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Barcode generator python tutorial shows how to generate a Planet barcode,
    create empty bars, and save the barcode image as PNG.
  headline: 'Barcode generator python: generate a Planet barcode'
  type: TechArticle
tags:
- barcode
- python
- imaging
title: 'Generator barcode Python: buat barcode Planet'
url: /id/python-java/general/barcode-generator-python-generate-a-planet-barcode/
---

# Barcode generator python: menghasilkan barcode Planet

Jika Anda perlu **menghasilkan barcode Planet** dari kode Python, **barcode generator python** mempermudahnya. Tutorial ini menunjukkan secara tepat **cara menghasilkan barcode planet** dengan bar kosong dan bagaimana **barcode image save** hasilnya sebagai file PNG.

Anda akan belajar cara:

* Menginstal pustaka Aspose.BarCode untuk Python.
* Membuat **planet barcode** menggunakan generator.
* Menyesuaikan lebar bar dan beralih ke bar kosong (tidak terisi).
* Menyimpan gambar barcode dengan metode **barcode image save**.
* Memperluas contoh untuk ukuran, format, atau data khusus yang berbeda.

Panduan ini mengasumsikan pengetahuan dasar Python dan lingkungan pengembangan yang berfungsi (Python 3.8+ disarankan).

---

## Prerequisites

| Persyaratan | Mengapa penting |
|-------------|-----------------|
| Python 3.8 atau lebih baru | Paket Aspose.BarCode Python menargetkan Python 3.8+. |
| `pip` (manajer paket Python) | Diperlukan untuk menginstal pustaka barcode. |
| Izin menulis ke folder tempat PNG akan disimpan | Langkah **barcode image save** menulis file ke disk. |

Jika Anda memenuhi prasyarat ini, Anda siap memulai.

---

## Step 1 – install the barcode library

Langkah 1 – instal pustaka barcode

Cara paling andal untuk mendapatkan **barcode generator python** adalah melalui PyPI. Jalankan perintah berikut di terminal Anda:

```bash
pip install aspose-barcode
```

Paket `aspose-barcode` menyertakan kelas `BarcodeGenerator` yang digunakan di seluruh tutorial ini. Setelah instalasi, Anda dapat mengimpor simbol yang diperlukan:

```python
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat
```

> **Pro tip:** Gunakan lingkungan virtual (`python -m venv venv`) untuk menjaga dependensi terisolasi dari proyek lain.

---

## Step 2 – create planet barcode with barcode generator python

Langkah 2 – buat barcode planet dengan barcode generator python

Setelah pustaka tersedia, buat instance generator dengan format **planet barcode** dan data yang ingin Anda enkode:

```python
# Step 2: Initialise a Planet barcode with the data "123456"
barcode_generator = BarcodeGenerator(EncodeTypes.Planet, "123456")
```

*`EncodeTypes.Planet`* memberi tahu generator untuk menggunakan simbol Planet, yang biasanya digunakan untuk layanan pos. Argumen kedua adalah string data mentah; Anda dapat mengganti `"123456"` dengan string numerik apa pun yang sesuai dengan spesifikasi Planet.

---

## Step 3 – how to create empty barcode – configure empty (unfilled) bars

Langkah 3 – cara membuat barcode kosong – konfigurasikan bar kosong (tidak terisi)

Barcode Planet tipikal mencetak bar solid, tetapi banyak sistem pos memerlukan **bar kosong** (bar yang tidak terisi). Baris berikut mengubah perilaku tersebut:

```python
# Step 3: Configure the barcode to use empty (unfilled) bars
barcode_generator.parameters.barcode.filled_bars = False
```

Menetapkan `filled_bars` ke `False` memberi instruksi kepada renderer untuk menggambar hanya kontur setiap bar, meninggalkan bagian dalam transparan. Ini adalah inti dari **cara membuat barcode kosong** dalam format Planet.

---

## Step 4 – set bar width (pixels) for better readability

Langkah 4 – atur lebar bar (piksel) untuk keterbacaan yang lebih baik

Anda dapat mengontrol berat visual setiap bar menggunakan properti `x_dimension`. Nilai `4` piksel bekerja baik untuk kebanyakan tampilan layar:

```python
# Step 4: Set the width of each bar (in pixels)
barcode_generator.parameters.barcode.x_dimension.pixels = 4
```

Jika Anda membutuhkan tampilan yang lebih halus atau lebih kasar, sesuaikan nilai integer tersebut. Angka yang lebih besar menghasilkan bar yang lebih tebal, yang dapat membantu saat mencetak pada printer beresolusi rendah.

---

## Step 5 – barcode image save – export the barcode to PNG

Langkah 5 – barcode image save – ekspor barcode ke PNG

Akhirnya, tulis gambar yang dihasilkan ke disk. Metode **barcode image save** menerima jalur target dan format gambar yang diinginkan:

```python
# Step 5: Save the barcode image as a PNG file
output_path = "output/PostalPlanetEmptyBars.png"
barcode_generator.save(output_path, BarCodeImageFormat.PNG)
print(f"Barcode saved to {output_path}")
```

Pastikan direktori `output` ada sebelum menjalankan skrip, atau Python akan mengeluarkan `FileNotFoundError`. Anda dapat membuat folder secara programatis:

```python
import os
os.makedirs(os.path.dirname(output_path), exist_ok=True)
```

File PNG yang dihasilkan berisi barcode Planet dengan bar kosong yang terlihat seperti ini (hanya ilustrasi):

![barcode generator python example output showing empty Planet barcode PNG](https://example.com/planet-empty.png "Empty Planet barcode generated by barcode generator python")

*Teks alternatif: contoh output barcode generator python yang menampilkan PNG barcode Planet kosong.*

---

## Full working example

## Contoh lengkap yang berfungsi

Menggabungkan semuanya, berikut adalah skrip lengkap yang dapat dijalankan yang mendemonstrasikan **cara menghasilkan barcode planet**, **membuat barcode planet** dengan bar kosong, dan **barcode image save** hasilnya:

```python
# full_example.py
import os
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

def generate_planet_barcode(data: str, output_file: str, bar_width: int = 4,
                            filled: bool = False) -> None:
    """
    Generates a Planet barcode with the given data and saves it as a PNG.

    Args:
        data: Numeric string to encode (e.g., "123456").
        output_file: Full path where the PNG will be stored.
        bar_width: Width of each bar in pixels (default 4).
        filled: When False, creates an empty (unfilled) barcode.
    """
    # Initialise the generator with Planet symbology
    generator = BarcodeGenerator(EncodeTypes.Planet, data)

    # Configure bar width
    generator.parameters.barcode.x_dimension.pixels = bar_width

    # Choose filled or empty bars
    generator.parameters.barcode.filled_bars = filled

    # Ensure the output directory exists
    os.makedirs(os.path.dirname(output_file), exist_ok=True)

    # Save the image as PNG
    generator.save(output_file, BarCodeImageFormat.PNG)
    print(f"Barcode saved to {output_file}")

if __name__ == "__main__":
    # Example usage
    generate_planet_barcode(
        data="123456",
        output_file="output/PostalPlanetEmptyBars.png",
        bar_width=4,
        filled=False  # This creates an empty barcode
    )
```

Menjalankan `python full_example.py` membuat `output/PostalPlanetEmptyBars.png`. Buka file tersebut dengan penampil gambar apa pun untuk memverifikasi bahwa barcode telah dirender dengan benar.

---

## Common questions & edge‑case handling

## Pertanyaan umum & penanganan kasus tepi

| Pertanyaan | Jawaban |
|------------|---------|
| **Bisakah saya menghasilkan barcode Planet yang terisi?** | Set `filled=True` (atau hapus baris tersebut) untuk menggunakan bar solid. |
| **Format apa yang didukung untuk `barcode image save`?** | Aspose.BarCode mendukung PNG, JPEG, BMP, GIF, TIFF, dan SVG. Ubah `BarCodeImageFormat.PNG` ke nilai enum lain. |
| **Bagaimana jika data saya berisi karakter non‑numerik?** | Barcode Planet hanya menerima data numerik. Menyertakan huruf akan menyebabkan error validasi. |
| **Bagaimana cara mengubah ukuran gambar tanpa memengaruhi lebar bar?** | Sesuaikan properti `generator.parameters.image.width` dan `height`; bar akan berskala secara proporsional. |
| **Apakah ada cara menambahkan keterangan yang dapat dibaca manusia?** | Gunakan `generator.parameters.caption.visible = True` dan set `generator.parameters.caption.text = "Your text"` sebelum menyimpan. |

---

## Tips for production use

## Tips untuk penggunaan produksi

* **Cache generator** jika Anda perlu membuat banyak barcode dengan pengaturan yang sama; menggunakan kembali instance mengurangi beban.
* **Validasi input** sebelum memanggil `generate_planet_barcode` untuk menghindari pengecualian runtime.
* **Pemrosesan batch**: Loop melalui daftar string data dan tulis setiap PNG ke file dengan nama unik.
* **Kinerja**: Untuk batch besar, pertimbangkan

## What Should You Learn Next?

## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik yang terkait erat yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber menyertakan contoh kode lengkap yang berfungsi dengan penjelasan langkah demi langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda sendiri.

- [Tutorial lengkap barcode generator untuk membuat barcode Planet di Python](/barcode/english/python-java/general/complete-barcode-generator-tutorial-for-creating-a-planet-ba/)
- [Cara menyimpan PNG dari contoh barcode generator di Python](/barcode/english/python-java/general/how-to-save-png-from-a-barcode-generator-example-in-python/)
- [Cara membuat barcode dengan teks menggunakan format Planet di Python](/barcode/english/python-java/general/how-to-create-barcode-with-text-using-the-planet-format-in-p/)