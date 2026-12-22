---
category: general
date: 2026-12-22
description: Pelajari cara menghasilkan barcode di Python menggunakan simbol Planet.
  Panduan langkah demi langkah ini juga menunjukkan cara membuat barcode Planet dengan
  bar kosong.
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
language: id
lastmod: 2026-12-22
og_description: Cara menghasilkan barcode di Python menggunakan simbol Planet. Ikuti
  panduan ini untuk membuat barcode Planet dengan dimensi khusus dan garis kosong.
og_image_alt: Python code generating a Planet barcode saved as PNG
og_title: Cara membuat barcode dengan barcode Planet di Python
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
title: Cara membuat barcode dengan barcode Planet di Python
url: /id/python-java/general/how-to-generate-barcode-with-a-planet-barcode-in-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cara menghasilkan barcode dengan barcode Planet di Python

Jika Anda perlu mengetahui **cara menghasilkan barcode** di Python, panduan ini akan memandu Anda melalui seluruh proses. Kami juga akan menunjukkan cara **membuat barcode planet** dengan dimensi yang dapat disesuaikan dan bar kosong, kemudian menyimpan hasilnya sebagai gambar PNG.

Men‑generate barcode secara programatik menghilangkan langkah manual menggunakan editor grafis dan menjamin setiap pemindaian konsisten. Pada akhir tutorial ini Anda akan dapat:

* Menginstal pustaka yang diperlukan.
* Menginisialisasi generator barcode Planet dengan data Anda sendiri.
* Menyesuaikan dimensi X untuk detail yang lebih halus.
* Merender barcode dengan bar kosong (tidak terisi).
* Menyimpan gambar ke disk dan memverifikasi output.

Contoh ini menggunakan pustaka **Aspose.BarCode for Python via .NET**, yang mendukung lebih dari 150 simbol barcode, termasuk format Planet yang jarang digunakan.

## Prasyarat

| Requirement | Reason |
|-------------|--------|
| Python 3.9 atau lebih baru | Pustaka ini menargetkan .NET 6+, yang diekspos ke Python melalui `pythonnet`. |
| `pip` (pengelola paket Python) | Untuk menginstal paket Aspose.BarCode. |
| Direktori yang dapat ditulisi untuk gambar output | Script menyimpan file PNG ke lokasi ini. |

### Instal paket Aspose.BarCode

```bash
pip install aspose-barcode
```

Jika Anda menemui `ImportError` tentang runtime .NET yang hilang, instal .NET 6 SDK terbaru dari situs Microsoft dan pastikan `dotnet` ada di PATH Anda.

## Cara menghasilkan barcode – contoh lengkap Python

Script berikut adalah contoh yang berdiri sendiri dan dapat dijalankan yang **membuat barcode Planet**, mengonfigurasi bar kosong, dan menulis gambar sebagai `PlanetEmptyBars.png`.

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

**Mengapa setiap langkah penting**

1. **Membuat generator** – Kelas `BarcodeGenerator` adalah titik masuk untuk setiap jenis barcode. Dengan memberikan `EncodeTypes.PLANET` Anda memberi tahu pustaka untuk menggunakan simbol Planet, yang ideal untuk layanan pos di beberapa negara.
2. **Menetapkan dimensi X** – Properti `x_dimension.pixels` mengontrol lebar satu modul. Nilai `4` menghasilkan barcode dengan resolusi lebih tinggi yang tetap dapat dipindai sambil memberikan detail visual lebih banyak.
3. **Rendering bar kosong** – Menetapkan `filled_bars` ke `False` memberi tahu renderer untuk menggambar hanya kontur bar. Ini berguna ketika Anda membutuhkan tampilan “kosong” untuk branding atau batasan desain.
4. **Menyimpan sebagai PNG** – `BarCodeImageFormat.PNG` menghasilkan gambar lossless, mempertahankan tepi tajam yang diperlukan untuk pemindaian yang dapat diandalkan.

### Output yang diharapkan

Menjalankan script membuat file yang mirip dengan yang ditampilkan di bawah (gambar adalah placeholder untuk tujuan ilustrasi).

![Barcode Planet dengan bar kosong yang dihasilkan oleh Python](/images/planet-empty-bars.png){: .align-center alt="Kode Python yang menghasilkan barcode Planet disimpan sebagai PNG"}

Buka `output/PlanetEmptyBars.png` di penampil gambar apa pun; Anda akan melihat pola persegi panjang bar yang tidak terisi yang mewakili string numerik `123456`. Memindai gambar dengan pembaca barcode yang mendukung Planet akan mengembalikan data asli.

## Langkah-langkah membuat barcode planet dengan opsi khusus

Jika Anda perlu menyesuaikan barcode lebih lanjut, API Aspose.BarCode menawarkan banyak parameter tambahan. Di bawah ini adalah variasi umum yang mungkin Anda temui saat **membuat barcode planet**.

### Menyesuaikan ukuran gambar dan warna latar belakang

```python
barcode_generator.parameters.image.width = 300   # width in pixels
barcode_generator.parameters.image.height = 150  # height in pixels
barcode_generator.parameters.image.background_color = System.Drawing.Color.LightGray
```

### Mengubah warna latar depan

```python
barcode_generator.parameters.barcode.bar_color = System.Drawing.Color.DarkBlue
```

### Mengekspor ke format lain

```python
barcode_generator.save("PlanetBarcode.jpg", BarCodeImageFormat.JPEG)
barcode_generator.save("PlanetBarcode.tif", BarCodeImageFormat.TIFF)
```

### Menangani data non‑numerik

Barcode Planet hanya menerima hingga enam karakter numerik. Mencoba mengkodekan `"ABC123"` akan memicu `ArgumentException`. Validasi input Anda sebelum memanggil `generate_planet_barcode`.

```python
if not data.isdigit() or len(data) > 6:
    raise ValueError("Planet barcode requires 1‑6 numeric characters.")
```

## Kesalahan umum dan tips profesional

| Pitfall | How to avoid it |
|---------|-----------------|
| **Runtime .NET yang hilang** | Instal .NET 6 SDK terbaru dan verifikasi `dotnet --info` berjalan tanpa error. |
| **Panjang data yang tidak tepat** | Barcode Planet menerima maksimum enam digit; potong atau pad string sesuai kebutuhan. |
| **Kesalahan izin file** | Pastikan direktori tempat Anda menulis ada dan Anda memiliki izin menulis. Gunakan `os.makedirs(..., exist_ok=True)` seperti yang ditunjukkan. |
| **Ukuran gambar yang tidak terduga** | Ukuran gambar default mungkin terlalu kecil untuk pencetakan; secara eksplisit atur `image.width` dan `image.height`. |
| **Flag `filled_bars` yang membingungkan** | `True` menghasilkan bar solid; `False` menghasilkan kontur. Periksa kembali flag untuk gaya visual yang Anda butuhkan. |

**Tip pro:** Saat menghasilkan banyak barcode secara batch, gunakan kembali satu instance `BarcodeGenerator` dan hanya perbarui properti `code_text`. Ini mengurangi overhead pembuatan objek dan mempercepat proses.

## Verifikasi barcode berfungsi

Setelah menyimpan PNG, Anda dapat menggunakan aplikasi pemindai barcode gratis apa pun (mis., ZXing Companion) untuk mengonfirmasi data:

1. Buka aplikasi pemindai di perangkat seluler Anda.
2. Arahkan kamera ke `PlanetEmptyBars.png` yang ditampilkan di monitor Anda.
3. Aplikasi harus menampilkan `123456` (atau data apa pun yang Anda kodekan).

Jika pemindai melaporkan error, periksa bahwa:

* Gambar tidak terkompresi (gunakan PNG untuk kualitas lossless).
* Dimensi X tidak diatur terlalu rendah (nilai < 2 piksel dapat menjadi tidak terbaca).
* Data barcode mematuhi aturan hanya numerik Planet.

## Kesimpulan

Dalam tutorial ini Anda belajar **cara menghasilkan barcode** di Python dan, secara khusus, cara **membuat barcode planet** dengan bar kosong, ukuran modul khusus, dan output PNG. Contoh lengkap yang dapat dijalankan menunjukkan setiap langkah yang diperlukan—dari menginstal paket Aspose.BarCode hingga memverifikasi gambar akhir.

Anda sekarang dapat memperluas fondasi ini untuk:

* Menghasilkan simbol lain (QR, Code128, DataMatrix) dengan mengganti `EncodeTypes.PLANET`.
* Mengintegrasikan pembuatan barcode ke layanan web atau pipeline pemrosesan batch.
* Menyesuaikan warna, ukuran, dan format gambar agar sesuai dengan pedoman merek Anda.

Selamat coding, semoga pemindaian Anda selalu tepat!

## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik yang sangat terkait yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber mencakup contoh kode lengkap yang berfungsi dengan penjelasan langkah demi langkah untuk membantu Anda menguasai fitur API tambahan dan menjelajahi pendekatan implementasi alternatif dalam proyek Anda.

- [Cara membuat barcode planet PNG dengan Python](/barcode/english/python-java/general/how-to-create-planet-barcode-png-with-python/)
- [Cara membuat barcode dengan teks menggunakan format Planet di Python](/barcode/english/python-java/general/how-to-create-barcode-with-text-using-the-planet-format-in-p/)
- [Cara membuat barcode planet dengan bar terisi dan kosong](/barcode/english/python-java/general/how-to-create-planet-barcode-with-filled-and-empty-bars/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}