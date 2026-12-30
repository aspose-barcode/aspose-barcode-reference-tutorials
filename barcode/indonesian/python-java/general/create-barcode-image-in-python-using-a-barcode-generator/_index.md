---
category: general
date: 2026-12-30
description: Buat gambar barcode di Python dengan cepat. Pelajari cara menghasilkan
  barcode dengan generator barcode Python dan menyimpannya sebagai PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create barcode image
- how to generate barcode
- python barcode generator
- Databar Expanded Stacked Python
- barcode layout rows columns
language: id
lastmod: 2026-12-30
og_description: Buat gambar barcode di Python dengan tutorial lengkap ini. Pelajari
  cara menghasilkan barcode, mengatur baris dan kolom, serta menyimpan sebagai PNG.
og_image_alt: Generated Databar Expanded Stacked barcode saved as a PNG image
og_title: Buat gambar barcode di Python – panduan langkah demi langkah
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
title: Buat gambar kode batang di Python menggunakan generator kode batang
url: /id/python-java/general/create-barcode-image-in-python-using-a-barcode-generator/
---

# Membuat gambar barcode di Python menggunakan generator barcode

Jika Anda perlu **membuat gambar barcode** di Python, panduan ini menunjukkan langkah‑langkah tepatnya. Anda akan melihat cara **menghasilkan barcode** dengan generator barcode Python, mengonfigurasi tata letaknya, dan menulis hasilnya ke file PNG.

Membuat barcode umum dilakukan saat Anda membangun sistem inventaris, platform tiket, atau aplikasi apa pun yang memerlukan pengenal yang dapat dibaca mesin. Dalam tutorial ini Anda akan belajar untuk:

* Menginstal pustaka yang diperlukan.  
* Menginisialisasi generator barcode untuk simbolologi Databar Expanded Stacked.  
* Menetapkan tata letak khusus 3 baris × 5 kolom.  
* Menyimpan **gambar barcode** akhir sebagai file PNG.

Tidak diperlukan pengalaman sebelumnya dengan pustaka ini—hanya instalasi Python 3 yang berfungsi.

## Instal dan impor pustaka yang diperlukan

Sebelum menulis kode apa pun, tambahkan pustaka yang menyediakan `BarcodeGenerator`. Pilihan paling populer adalah **Aspose.BarCode for Python via .NET** (contoh di bawah menggunakan paket `aspose.barcode`). Instal dengan `pip`:

```bash
pip install aspose-barcode
```

Sekarang impor simbol‑simbol yang Anda perlukan:

```python
# Import the core classes from the Aspose.BarCode package
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat
```

*Mengapa impor ini penting*: `BarcodeGenerator` membuat objek barcode, `EncodeTypes` memilih simbolologi, dan `BarCodeImageFormat` memberi tahu pustaka format gambar mana yang akan ditulis.

## Membuat gambar barcode dengan generator barcode Python

Langkah fungsional pertama adalah menginstansiasi generator dengan simbolologi yang diinginkan dan teks yang ingin Anda enkode. Pada contoh ini kami menggunakan tipe **Databar Expanded Stacked**, yang bekerja baik untuk string numerik panjang.

```python
# Step 1: Create a barcode generator for the Databar Expanded Stacked symbology
barcode_generator = BarcodeGenerator(
    EncodeTypes.DatabarExpandedStacked,
    "Databar Expanded Stacked long"
)
```

Konstanta `EncodeTypes.DatabarExpandedStacked` memberi tahu mesin untuk menghasilkan barcode bertumpuk yang dapat menampung lebih banyak data dibandingkan versi linear sederhana. Argumen kedua adalah teks yang dapat dibaca manusia yang akan dienkode.

## Mengatur baris dan kolom untuk tata letak barcode

Barcode bertumpuk dapat diatur dalam bentuk grid. Mengontrol baris dan kolom memungkinkan Anda menyesuaikan gambar ke ruang tertentu pada label atau komponen UI.

```python
# Step 2: Configure the barcode layout – 3 rows and 5 columns
barcode_generator.parameters.barcode.data_bar.rows = 3
barcode_generator.parameters.barcode.data_bar.columns = 5
```

Menetapkan `rows = 3` dan `columns = 5` membuat matriks 3 × 5 sub‑bars. Jika Anda memerlukan bentuk lain, cukup ubah dua properti tersebut. Pustaka akan memvalidasi kombinasi ini, sehingga Anda akan menerima pengecualian informatif bila tata letak tidak didukung.

## Menyimpan barcode sebagai gambar PNG

Akhirnya, tulis gambar yang dihasilkan ke disk. PNG bersifat loss‑less dan didukung secara luas, menjadikannya ideal untuk pemrosesan lanjutan (misalnya, menyematkan dalam PDF atau mengirim lewat HTTP).

```python
# Step 3: Save the generated barcode as a PNG image
output_path = "YOUR_DIRECTORY/DatabarExpandedRows3Cols5.png"
barcode_generator.save(output_path, BarCodeImageFormat.PNG)
print(f"Barcode image saved to {output_path}")
```

Setelah skrip selesai, Anda akan menemukan file bernama `DatabarExpandedRows3Cols5.png` di folder yang Anda tentukan. Membuka file tersebut menampilkan barcode yang tajam dan kontras tinggi, siap untuk dipindai.

### Output yang diharapkan

Menjalankan skrip lengkap menghasilkan baris konsol serupa dengan:

```
Barcode image saved to YOUR_DIRECTORY/DatabarExpandedRows3Cols5.png
```

Dan file PNG terlihat seperti ini (ilustrasi konseptual):

```
+---------------------------------------------------+
| █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ |
| █           Databar Expanded Stacked long       █ |
+---------------------------------------------------+
```

Dimensi piksel tepat tergantung pada DPI default pustaka (biasanya 300 dpi). Anda dapat mengubah DPI melalui `barcode_generator.save(..., resolution=200)` jika memerlukan file yang lebih kecil.

## Cara menghasilkan barcode dengan simbolologi alternatif

Pola yang sama berlaku untuk simbolologi apa pun yang didukung oleh Aspose.BarCode. Ganti `EncodeTypes.DatabarExpandedStacked` dengan konstanta lain, seperti `EncodeTypes.QR` untuk kode QR atau `EncodeTypes.Code128` untuk barcode linear klasik.

```python
# Example: generate a QR code instead
qr_generator = BarcodeGenerator(EncodeTypes.QR, "https://example.com")
qr_generator.save("qr_example.png", BarCodeImageFormat.PNG)
```

**Tip**: Saat Anda beralih simbolologi, properti tata letak (`rows`, `columns`) mungkin tidak berlaku. Selalu konsultasikan dokumentasi API untuk tipe spesifik yang Anda pilih.

## Kesalahan umum dan pemecahan masalah

| Gejala | Penyebab yang mungkin | Solusi |
|--------|-----------------------|-------|
| `AttributeError: 'BarcodeGenerator' object has no attribute 'parameters'` | Menggunakan versi `aspose-barcode` yang usang. | Tingkatkan dengan `pip install --upgrade aspose-barcode`. |
| Gambar yang disimpan kosong atau seluruhnya putih | String teks melebihi kapasitas simbolologi yang dipilih. | Perpendek data atau pilih simbolologi dengan kapasitas data lebih tinggi (mis., `DatabarExpandedStacked`). |
| Ukuran PNG sangat besar | DPI default adalah 300. | Berikan argumen `resolution` yang lebih rendah pada `save()` (mis., `resolution=150`). |
| Pemindai tidak dapat membaca barcode | Kontras terlalu rendah untuk perangkat pemindai. | Pastikan latar belakang putih dan latar depan hitam; hindari pengaturan anti‑aliasing. |

Menangani masalah ini sejak awal menghemat waktu ketika Anda mengintegrasikan pembuatan barcode ke dalam alur kerja yang lebih besar.

## Langkah selanjutnya dan topik terkait

Sekarang Anda dapat **membuat gambar barcode** secara programatis, Anda mungkin ingin:

* **Menyematkan PNG dalam laporan PDF** – lihat panduan kami tentang “How to add images to PDF with Python”.  
* **Menghasilkan barcode secara dinamis dalam Flask API** – pelajari cara mengembalikan PNG sebagai respons HTTP.  
* **Memproses batch daftar kode produk dalam CSV** – iterasi baris dan panggil generator yang sama untuk setiap entri.

Semua ekstensi ini menggunakan pola inti yang sama yang baru saja Anda pelajari: menginstansiasi generator, mengonfigurasinya, dan menyimpan hasilnya.

--- 

*Anda kini tahu cara **menghasilkan gambar barcode** di Python menggunakan generator barcode khusus. Bereksperimenlah dengan pengaturan baris/kolom yang berbeda, coba simbolologi lain, dan integrasikan kode ke dalam aplikasi Anda sendiri.*

## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik terkait yang erat dan membangun di atas teknik yang ditunjukkan dalam panduan ini. Setiap sumber menyertakan contoh kode lengkap dengan penjelasan langkah‑demi‑langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda.

- [How to save PNG from a barcode generator example in Python](/barcode/english/python-java/general/how-to-save-png-from-a-barcode-generator-example-in-python/)
- [Generate QR barcode and save image with Python](/barcode/english/python/general/generate-qr-barcode-and-save-image-with-python/)
- [How to generate barcode with Python, set columns and rows](/barcode/english/python-java/general/how-to-generate-barcode-with-python-set-columns-and-rows/)