---
category: general
date: 2026-12-30
description: Buat gambar barcode di Python dengan cepat—hasilkan barcode Databar Expanded
  Stacked dengan kolom khusus, tambahkan teks, dan pelajari cara menyimpan barcode
  sebagai PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create barcode image
- generate barcode with text
- how to configure columns
- barcode generator python
- how to save barcode
language: id
lastmod: 2026-12-30
og_description: Buat gambar barcode di Python dengan tutorial ini. Pelajari cara menghasilkan
  barcode dengan teks, mengatur kolom, dan menyimpan barcode sebagai PNG.
og_image_alt: Python‑generated Databar Expanded Stacked barcode with 4 columns saved
  as PNG
og_title: Buat gambar barcode di Python – panduan langkah demi langkah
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
title: Cara membuat gambar barcode di Python dan mengonfigurasi kolom
url: /id/python-java/general/how-to-create-barcode-image-in-python-and-configure-columns/
---

# Cara membuat gambar barcode di Python dan mengonfigurasi kolom

Jika Anda perlu **membuat gambar barcode** dari kode Python, panduan ini menunjukkan cara tepatnya. Kami akan menghasilkan barcode Databar Expanded Stacked yang menyertakan teks khusus, mengonfigurasi jumlah kolom, dan kemudian menyimpan hasilnya sebagai file PNG.  

Banyak pengembang bertanya‑tanya bagaimana **menghasilkan barcode dengan teks** sekaligus mengontrol detail tata letak seperti jumlah kolom. Tutorial ini menjawab pertanyaan tersebut dan menyediakan contoh siap‑jalankan.

Anda akan melalui setiap langkah, mulai dari menginstal pustaka yang diperlukan hingga menyesuaikan parameter barcode dan akhirnya menulis gambar ke disk. Tidak diperlukan dokumentasi eksternal—cukup salin kode, jalankan, dan Anda akan memiliki gambar barcode yang dapat Anda sematkan dalam laporan, label, atau halaman web.

## Prasyarat

Sebelum Anda mulai, pastikan Anda memiliki:

* Python 3.8+ terinstal.
* Akses ke paket `python-barcode` atau SDK barcode apa pun yang menyediakan kelas `BarcodeGenerator` (contoh menggunakan API bergaya `aspose.barcode` hipotetik, tetapi konsepnya berlaku untuk sebagian besar pustaka).
* Izin menulis ke direktori tempat Anda berencana menyimpan gambar.

Jika Anda belum menginstal pustaka tersebut, jalankan:

```bash
pip install aspose-barcode
```

> **Tip profesional:** Gunakan lingkungan virtual (`python -m venv venv`) untuk menjaga ketergantungan terisolasi.

## Langkah 1: Impor kelas barcode dan buat generator

Hal pertama yang harus Anda lakukan untuk **membuat gambar barcode** adalah menginstansiasi objek generator dengan simbol yang diinginkan dan teks yang ingin Anda enkode.

```python
# Step 1: Import required classes
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

# Initialize the generator for Databar Expanded Stacked with custom text
generator = BarcodeGenerator(
    EncodeTypes.DatabarExpandedStacked,      # symbology
    "Databar Expanded Stacked long"         # text to encode
)
```

*Mengapa langkah ini penting*: `BarcodeGenerator` menggabungkan tipe barcode (`EncodeTypes.DatabarExpandedStacked`) dengan teks yang dapat dibaca manusia. Jika Anda melewatkan argumen teks, gambar yang dihasilkan akan kosong atau berisi data default, yang menghilangkan tujuan **menghasilkan barcode dengan teks**.

## Langkah 2: Cara mengonfigurasi kolom untuk barcode

Secara default format Databar Expanded Stacked menggunakan satu kolom. Untuk menyesuaikan kepadatan visual, Anda dapat mengatur properti `columns` pada grup parameter `data_bar`.

```python
# Step 2: Configure the barcode to use 4 columns
generator.parameters.barcode.data_bar.columns = 4
```

### Memahami pengaturan kolom

* **Apa yang dilakukannya:** Meningkatkan jumlah kolom menyebarkan data yang dienkode ke lebih banyak irisan vertikal, membuat barcode lebih lebar tetapi lebih mudah dibaca pemindai ketika dicetak pada ukuran lebih besar.  
* **Kapan menggunakannya:** Jika label Anda memiliki ruang horizontal yang cukup atau Anda memerlukan keandalan pemindaian yang lebih tinggi, mengonfigurasi kolom disarankan.  
* **Kasus tepi:** Menetapkan `columns` ke nilai di luar rentang yang diizinkan (biasanya 1‑4) akan memicu pengecualian. Selalu validasi nilai tersebut jika berasal dari input pengguna.

## Langkah 3: Cara menyimpan barcode sebagai file gambar

Sekarang generator telah dikonfigurasi sepenuhnya, Anda dapat **menyimpan barcode** ke file PNG (atau format lain yang didukung). Metode `save` menerima jalur target dan enumerasi format gambar.

```python
# Step 3: Save the generated barcode as a PNG image
output_path = "YOUR_DIRECTORY/DatabarExpandedCols4.png"
generator.save(output_path, BarCodeImageFormat.PNG)
print(f"Barcode image saved to {output_path}")
```

*Mengapa ini penting*: Operasi `save` menulis representasi raster ke disk, memungkinkan Anda menyematkan file dalam PDF, halaman HTML, atau mencetaknya langsung. Menggunakan `BarCodeImageFormat.PNG` memastikan kompresi lossless dan kompatibilitas luas.

### Output yang diharapkan

Menjalankan tiga langkah di atas menghasilkan file bernama `DatabarExpandedCols4.png`. Membuka file tersebut menampilkan **gambar barcode** yang mirip dengan ilustrasi di bawah:

![Databar Expanded Stacked barcode with 4 columns](databar_expanded_cols4.png){alt="Barcode Databar Expanded Stacked yang dihasilkan oleh Python dengan 4 kolom disimpan sebagai PNG"}

Gambar tersebut berisi teks yang dienkode “Databar Expanded Stacked long” di bawah bar, mengonfirmasi bahwa kami berhasil **menghasilkan barcode dengan teks**.

## Contoh lengkap yang dapat dijalankan

Menggabungkan semuanya, berikut skrip mandiri yang dapat Anda salin‑tempel ke `create_barcode.py` dan jalankan:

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

Menjalankan skrip ini menghasilkan file PNG yang sama seperti yang dijelaskan sebelumnya. Silakan ubah nilai `columns`, enum `EncodeTypes`, atau string teks untuk menyesuaikan dengan kebutuhan Anda.

## Pertanyaan umum dan pemecahan masalah

| Pertanyaan | Jawaban |
|----------|--------|
| **Apakah saya dapat menghasilkan tipe barcode lain?** | Ya. Ganti `EncodeTypes.DatabarExpandedStacked` dengan nilai enum yang didukung, seperti `EncodeTypes.Code128` atau `EncodeTypes.QR`. |
| **Bagaimana jika direktori tidak ada?** | Metode `save` akan melempar `FileNotFoundError`. Buat direktori terlebih dahulu (`os.makedirs(output_dir, exist_ok=True)`). |
| **Bagaimana cara mengubah format gambar?** | Berikan nilai `BarCodeImageFormat` yang berbeda, misalnya `BarCodeImageFormat.JPEG` atau `BarCodeImageFormat.BMP`. |
| **Apakah ada cara untuk mengatur resolusi gambar?** | Ya. Sesuaikan `generator.parameters.image.resolution` sebelum memanggil `save`. |
| **Bagaimana jika saya perlu menyematkan barcode dalam PDF?** | Hasilkan PNG terlebih dahulu, kemudian gunakan pustaka PDF (seperti `reportlab`) untuk menyisipkan gambar. |

## Tips untuk penggunaan produksi

* **Validasi input** – selalu sanitasi teks yang Anda berikan ke generator untuk menghindari serangan injeksi jika sumbernya dikontrol pengguna.  
* **Cache gambar yang dihasilkan** – jika barcode yang sama diminta berulang kali, simpan PNG dan layani dari disk atau CDN.  
* **Pemrosesan batch** – bungkus logika pembuatan dalam loop untuk menghasilkan beberapa barcode dalam satu kali jalan, menggunakan satu instance `BarcodeGenerator` untuk kinerja.

## Kesimpulan

Anda kini tahu cara **membuat gambar barcode** di Python, **menghasilkan barcode dengan teks**, **mengonfigurasi kolom**, dan **menyimpan barcode** sebagai PNG. Dengan mengikuti proses tiga langkah—menginisialisasi generator, menyesuaikan jumlah kolom, dan menulis gambar—Anda dapat menyematkan barcode dalam alur kerja berbasis Python apa pun, mulai dari sistem inventaris hingga pembuatan laporan otomatis.

Siap menjelajah lebih jauh? Cobalah menghasilkan kode QR, menyesuaikan warna, atau mengintegrasikan output langsung ke PDF menggunakan `reportlab`. Setiap ekstensi ini dibangun di atas dasar yang sama yang dibahas di sini, memastikan kurva belajar yang mulus.

Selamat coding!

## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik terkait erat yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber menyertakan contoh kode lengkap yang berfungsi dengan penjelasan langkah demi langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda.

- [Cara membuat gambar barcode di Python dengan Aspose.BarCode](/barcode/english/python-java/general/how-to-create-barcode-image-in-python-with-aspose-barcode/)
- [Cara membuat barcode QR dan mengekspornya sebagai gambar PNG](/barcode/english/python-java/general/how-to-create-qr-barcode-and-export-it-as-a-png-image/)
- [Cara membuat gambar barcode pos dengan Python](/barcode/english/python-java/general/how-to-create-postal-barcode-image-with-python/)