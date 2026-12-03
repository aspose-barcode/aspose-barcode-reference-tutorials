---
category: general
date: 2026-12-03
description: Aspose menghasilkan kode QR dengan dukungan ECI di Python – pelajari
  cara menambahkan ECI dan membuat barcode QR dari string yang berisi teks bahasa
  campuran.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- aspose generate qr
- how to add eci
- qr barcode from string
- qr code with eci
- mixed language qr
language: id
lastmod: 2026-12-03
og_description: Aspose menghasilkan kode QR dengan ECI di Python. Panduan ini menunjukkan
  cara menambahkan ECI, membuat barcode QR dari string, dan menangani data bahasa
  campuran.
og_image_alt: QR code generated with Aspose showing mixed language text and ECI
og_title: Aspose menghasilkan QR – QR bahasa campuran dengan ECI di Python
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
title: 'Aspose generate QR: buat kode QR bahasa campuran dengan ECI di Python'
url: /id/python/general/aspose-generate-qr-create-a-mixed-language-qr-code-with-eci/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose generate QR: buat kode QR bahasa campuran dengan ECI di Python

Jika Anda perlu **aspose generate qr** gambar yang berisi lebih dari satu bahasa, panduan ini menunjukkan cara melakukannya hanya dengan beberapa baris Python. Anda akan belajar cara menambahkan segmen ECI (Extended Channel Identifier), menggabungkan teks biasa dan teks terenkode, dan akhirnya menghasilkan QR barcode dari string yang menampilkan karakter bahasa Inggris dan Rusia.

Membuat kode QR dengan data bahasa campuran merupakan kebutuhan umum untuk label pengiriman internasional, materi pemasaran multibahasa, atau aplikasi apa pun yang harus menyematkan teks Unicode dalam satu simbol. Pada akhir tutorial ini Anda akan memiliki skrip yang berfungsi penuh untuk membuat kode QR dengan dukungan ECI, dan Anda akan memahami mengapa setiap langkah penting.

## Prasyarat

- Python 3.8 atau yang lebih baru terpasang.
- Lisensi **Aspose.BarCode for Python via .NET** yang aktif (evaluasi gratis dapat digunakan untuk belajar).
- `pip install aspose.barcode` dijalankan di lingkungan virtual Anda.
- Familiaritas dasar dengan standar kode QR (opsional namun membantu).

> **Pro tip:** Jaga versi Aspose Anda tetap terbaru; rilis terbaru (per Desember 2026) mencakup perbaikan bug untuk penanganan ECI.

## Langkah 1: Impor namespace Aspose yang diperlukan

Hal pertama yang Anda lakukan saat **aspose generate qr** adalah mengimpor kelas-kelas pembuatan barcode. Mengimpor hanya apa yang Anda butuhkan membuat skrip menjadi ringan.

```python
import aspose.barcode as barcode
from aspose.barcode.generation import ExtCodetextBuilder
```

- `aspose.barcode` menyediakan kelas `BarcodeGenerator` yang benar‑benar merender simbol.
- `ExtCodetextBuilder` memungkinkan Anda membangun segmen **qr code with eci**, yang penting untuk data bahasa campuran.

## Langkah 2: Bangun codetext yang diperluas

Sebuah **qr barcode from string** dapat berisi teks biasa, teks yang dienkode ECI, atau kombinasi keduanya. `ExtCodetextBuilder` menyederhanakan sintaks tingkat‑rendah yang diperlukan oleh spesifikasi QR.

```python
# Create a builder instance
builder = ExtCodetextBuilder()

# Add a plain (un‑encoded) segment – the basic English data
builder.add_plain_codetext("HELLO")

# Add an ECI segment for UTF‑8 (ECI value 26) and the Russian greeting
builder.add_eci_codetext(26, " – Привет")
```

### Mengapa menggunakan `add_eci_codetext`?

Langkah **how to add eci** sangat penting karena kode QR secara default menggunakan enkoding ISO‑8859‑1. Dengan menentukan ECI 26 Anda memberi tahu decoder bahwa byte berikutnya adalah UTF‑8, sehingga karakter seperti “Привет” dapat diinterpretasikan dengan benar. Melewatkan langkah ini akan menghasilkan output yang berantakan pada kebanyakan pemindai.

## Langkah 3: Dapatkan codetext yang diperluas gabungan

Setelah builder memiliki segmen teks biasa dan ECI, Anda mengekstrak satu string tunggal yang dapat dikonsumsi oleh generator.

```python
extended_text = builder.get_extended_codetext()
print("Extended codetext:", extended_text)
```

Nilai yang dicetak terlihat serupa dengan:

```
Extended codetext: HELLO[ECI26] – Привет
```

Bagian dalam tanda kurung adalah representasi internal dari segmen ECI; Anda tidak perlu memanipulasinya secara manual lagi.

## Langkah 4: Hasilkan QR barcode menggunakan Aspose

Sekarang Anda sudah memiliki **qr barcode from string**, serahkan ke `BarcodeGenerator`. Anda juga menentukan tipe enkoding (`QR`) dan opsional mengatur dimensi gambar atau level koreksi kesalahan.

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

### Apa yang dilakukan kode ini

- `EncodeTypes.QR` memberi tahu Aspose untuk menggunakan simbol QR.
- `error_correction = H` memaksimalkan redundansi, yang berguna ketika QR berisi data multibahasa.
- Metode `save` menulis file PNG yang dapat Anda buka dengan penampil gambar apa pun.

## Langkah 5: Verifikasi hasil

Buka `qr_extended.png` dengan pemindai smartphone atau decoder QR daring yang mendukung ECI (misalnya demo daring ZXing). Anda seharusnya melihat:

```
HELLO – Привет
```

Baik kata bahasa Inggris **HELLO** maupun salam Rusia **Привет** muncul dengan benar, mengonfirmasi bahwa **qr code with eci** berhasil dihasilkan.

## Kesalahan umum dan cara menghindarinya

| Masalah | Penyebab | Solusi |
|-------|-------|-----|
| Teks Rusia berantakan | Nilai ECI hilang atau salah | Gunakan `add_eci_codetext(26, ...)` untuk UTF‑8 |
| Pemindai tidak dapat membaca kode | Tingkat koreksi kesalahan rendah | Atur `error_correction` ke `Q` atau `H` |
| File tidak tersimpan | Direktori tidak ada | Buat folder target (`os.makedirs("output", exist_ok=True)`) sebelum menyimpan |
| Kesalahan impor Aspose | Versi paket tidak tepat | Tingkatkan dengan `pip install --upgrade aspose.barcode` |

## Memperluas contoh

Anda dapat menambahkan lebih banyak segmen bahasa dengan memanggil `add_eci_codetext` berulang kali:

```python
builder.add_eci_codetext(26, " – こんにちは")   # Japanese Hiragana
builder.add_eci_codetext(26, " – 你好")        # Chinese Simplified
```

Setiap pemanggilan menambahkan segmen ECI lain, memungkinkan Anda membuat **mixed language qr** yang sesungguhnya berisi bahasa Inggris, Rusia, Jepang, dan Cina dalam satu simbol.

## Skrip lengkap untuk salin‑tempel cepat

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

Jalankan skrip dengan `python generate_qr.py`. Gambar output akan berada di folder `output`.

## Kesimpulan

Anda kini tahu cara **aspose generate qr** kode yang menggabungkan segmen teks biasa dan terenkode ECI, memungkinkan **qr barcode from string** yang berisi konten bahasa campuran. Dengan menggunakan `ExtCodetextBuilder` dan metode `add_eci_codetext`, Anda dapat secara andal membuat **qr code with eci** untuk teks Unicode apa pun yang Anda perlukan.

Selanjutnya, jelajahi fitur Aspose lainnya seperti warna khusus, penyematan logo, atau pembuatan batch kode QR dari data CSV. Topik‑topik tersebut secara alami memperluas konsep yang dibahas di sini dan memungkinkan Anda membangun solusi barcode multibahasa yang kuat untuk lingkungan produksi.

---

## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik terkait yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber menyertakan contoh kode lengkap yang berfungsi dengan penjelasan langkah‑demi‑langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda sendiri.

- [Cara Menghasilkan Gambar Kode QR di Python dengan Aspose.Barcode – Panduan Lengkap](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)
- [gunakan extcodetextbuilder aspose: Hasilkan Kode QR dengan Teks ECI Campuran](/barcode/english/python/general/use-extcodetextbuilder-aspose-generate-qr-codes-with-mixed-e/)
- [Cara menghasilkan barcode dengan ECI menggunakan Aspose.Barcode Python](/barcode/english/python/general/how-to-generate-barcode-with-eci-using-aspose-barcode-python/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}