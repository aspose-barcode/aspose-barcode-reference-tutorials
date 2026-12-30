---
category: barcode
date: 2026-12-30
description: Buat barcode PDF417 di C# dengan cepat. Pelajari cara mengaktifkan mode
  kompak, mengatur jumlah kolom, dan menyimpan hasilnya sebagai gambar PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- generate PDF417 barcode in C#
- PDF417 column count
- compact mode PDF417
- Aspose.BarCode C#
- barcode image format PNG
language: id
lastmod: 2026-12-30
og_description: Hasilkan kode batang PDF417 dalam C# menggunakan Aspose.BarCode. Panduan
  ini menunjukkan cara mengaktifkan mode kompak, mengatur kolom, dan menghasilkan
  gambar PNG.
og_image_alt: Compact PDF417 barcode rendered as a PNG image
og_title: Menghasilkan barcode PDF417 di C# – tutorial mode kompak
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Generate PDF417 barcode in C# quickly. Learn how to enable compact
    mode, set column count, and save the result as a PNG image.
  headline: Generate PDF417 barcode in C# with compact mode – step‑by‑step guide
  type: TechArticle
- description: Generate PDF417 barcode in C# quickly. Learn how to enable compact
    mode, set column count, and save the result as a PNG image.
  name: Generate PDF417 barcode in C# with compact mode – step‑by‑step guide
  steps:
  - name: '**Unicode characters not rendering** – Ensure the source string is encoded
      as UTF‑8. The `BarcodeGenerator` constructor handles this automatically, but
      if you read the text from a file, open it with `Encoding.UTF8`.'
    text: '**Unicode characters not rendering** – Ensure the source string is encoded
      as UTF‑8. The `BarcodeGenerator` constructor handles this automatically, but
      if you read the text from a file, open it with `Encoding.UTF8`.'
  - name: '**X‑dimension too small** – Values below `1` pixel can produce blurry output
      on high‑resolution printers. Stick to `1` px or higher.'
    text: '**X‑dimension too small** – Values below `1` pixel can produce blurry output
      on high‑resolution printers. Stick to `1` px or higher.'
  - name: '**Scanner incompatibility with compact mode** – Test with the actual hardware.
      If a scanner fails, set `Truncate = false` as a fallback.'
    text: '**Scanner incompatibility with compact mode** – Test with the actual hardware.
      If a scanner fails, set `Truncate = false` as a fallback.'
  - name: '**File‑path issues** – Use an absolute path or `Path.Combine(Environment.CurrentDirectory,
      "output.png")` to avoid permission errors.'
    text: '**File‑path issues** – Use an absolute path or `Path.Combine(Environment.CurrentDirectory,
      "output.png")` to avoid permission errors.'
  type: HowTo
tags:
- PDF417
- C#
- barcode
- image generation
title: Membuat barcode PDF417 di C# dengan mode kompak – panduan langkah demi langkah
url: /id/net/compact-pdf417-encoding/generate-pdf417-barcode-in-c-with-compact-mode-step-by-step/
---

# Menghasilkan barcode PDF417 di C# dengan mode kompak – panduan langkah demi langkah

Jika Anda perlu **menghasilkan barcode PDF417 di C#**, panduan ini akan membawa Anda melalui solusi lengkap yang siap dijalankan. Anda akan melihat bagaimana pustaka Aspose.BarCode membuat simbol PDF417 kompak, menyesuaikan ukuran modul, dan menyimpan hasilnya sebagai file PNG.

Membuat barcode PDF417 umum dilakukan ketika Anda harus mengkodekan sejumlah besar data untuk tiket, boarding pass, atau label inventaris. Pada akhir tutorial ini Anda akan memiliki program konsol mandiri yang menghasilkan gambar barcode PDF417 kompak dengan hanya beberapa baris kode.

## Apa yang dibahas dalam tutorial ini

* Menginstal paket NuGet **Aspose.BarCode**.  
* Mengonfigurasi X‑dimension (ukuran modul) dan jumlah kolom.  
* Mengaktifkan mode kompak dengan memotong simbol.  
* Menyimpan barcode sebagai gambar PNG dan memverifikasi output.  

**Prasyarat**: SDK .NET 6+ , IDE yang kompatibel dengan C# (Visual Studio, VS Code, Rider), dan koneksi internet untuk menginstal paket NuGet. Tidak diperlukan pengalaman barcode sebelumnya.

## Langkah 1: Instal pustaka Aspose.BarCode

Buka terminal di folder proyek Anda dan jalankan:

```bash
dotnet add package Aspose.BarCode
```

Paket `Aspose.BarCode` menyediakan `BarcodeGenerator`, `EncodeTypes`, dan enum `BarCodeImageFormat` yang digunakan dalam contoh.

## Langkah 2: Buat kerangka aplikasi konsol

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

namespace Pdf417Demo
{
    class Program
    {
        static void Main(string[] args)
        {
            GeneratePdf417();
        }

        /// <summary>
        /// Generates a compact PDF417 barcode and saves it as a PNG file.
        /// </summary>
        private static void GeneratePdf417()
        {
            // -----------------------------------------------------------------
            // Step 3: Initialise the generator with PDF417 and the payload text
            // -----------------------------------------------------------------
            var generator = new BarcodeGenerator(EncodeTypes.Pdf417, "Åspóse.Barcóde©");

            // -----------------------------------------------------------------
            // Step 4: Set the module size (X‑dimension) in pixels
            // -----------------------------------------------------------------
            generator.Parameters.Barcode.XDimension.Pixels = 2;   // 2 px per module

            // -----------------------------------------------------------------
            // Step 5: Define the column count for the PDF417 symbol
            // -----------------------------------------------------------------
            generator.Parameters.Barcode.Pdf417.Columns = 3;      // fewer columns → narrower barcode

            // -----------------------------------------------------------------
            // Step 6: Activate compact mode by truncating empty rows
            // -----------------------------------------------------------------
            generator.Parameters.Barcode.Pdf417.Truncate = true;

            // -----------------------------------------------------------------
            // Step 7: Save the generated barcode as a PNG image
            // -----------------------------------------------------------------
            string outputPath = "CompactPdf417.png";
            generator.Save(outputPath, BarCodeImageFormat.Png);

            Console.WriteLine($"PDF417 barcode saved to {outputPath}");
        }
    }
}
```

### Mengapa setiap baris penting

* **Inisialisasi generator** – `EncodeTypes.Pdf417` memilih simbolologi PDF417. Teks contoh menunjukkan dukungan Unicode; PDF417 dapat mengkodekan set karakter 8‑bit apa pun.  
* **X‑dimension** – Mengontrol ukuran fisik setiap modul (kotak hitam atau putih terkecil). Nilai `2` pixel menghasilkan gambar tajam yang cocok untuk kebanyakan layar.  
* **Columns** – Menyesuaikan lebar barcode. Lebih sedikit kolom membuat simbol lebih sempit tetapi meningkatkan jumlah baris.  
* **Compact mode** – Menetapkan `Truncate = true` menghapus baris padding yang tidak diperlukan, menghasilkan simbol yang lebih rapat.  
* **Save** – Metode `Save` menulis gambar ke disk. `BarCodeImageFormat.Png` memberikan kompresi lossless, ideal untuk pemrosesan lebih lanjut atau pencetakan.

## Pengaturan PDF417 tambahan yang mungkin berguna

| Pengaturan | Deskripsi | Nilai tipikal |
|------------|-----------|----------------|
| `generator.Parameters.Barcode.Pdf417.Rows` | Baris maksimum; `0` membiarkan pustaka menghitung secara otomatis. | `0` |
| `generator.Parameters.Barcode.Pdf417.ErrorLevel` | Tingkat koreksi kesalahan (0‑8). Nilai lebih tinggi meningkatkan redundansi. | `2` |
| `generator.Parameters.Barcode.Pdf417.SecurityLevel` | Jumlah kode koreksi kesalahan. | `2` |
| `generator.Parameters.Barcode.Pdf417.Margin` | Margin putih di sekitar barcode (pixel). | `10` |

Bereksperimenlah dengan nilai-nilai ini untuk memenuhi persyaratan pemindai tertentu atau batasan visual.

## Cara kerja mode kompak – penjelasan mendalam

Mode kompak bekerja dengan **memotong** simbol setelah baris data terakhir. Pustaka menentukan jumlah baris minimal yang diperlukan untuk menyimpan payload Anda dan membuang semua baris padding yang kosong. Ini mengurangi tinggi keseluruhan, yang sangat berguna untuk tiket seluler di mana ruang layar terbatas.

> **Pro tip:** Saat Anda mengaktifkan `Truncate`, selalu uji barcode dengan pemindai target Anda. Beberapa pemindai lama mengharapkan simbol berukuran penuh dan mungkin menolak versi yang dipotong. Pemindai modern, bagaimanapun, menangani PDF417 kompak tanpa masalah.

## Menghitung jumlah kolom secara dinamis

Jika Anda memerlukan barcode yang sesuai dengan lebar tertentu, hitung jumlah kolom berdasarkan ukuran modul yang diinginkan:

```csharp
int targetWidthInPixels = 300; // Approx. 2 inches at 150 dpi
int moduleSize = 2;            // Must match XDimension.Pixels
int columns = targetWidthInPixels / moduleSize;
generator.Parameters.Barcode.Pdf417.Columns = Math.Max(1, columns);
```

Menyesuaikan jumlah kolom pada waktu berjalan memungkinkan Anda menghasilkan barcode yang beradaptasi dengan ukuran label atau komponen UI yang berbeda.

## Output yang diharapkan

Menjalankan program akan membuat file bernama **CompactPdf417.png** di folder proyek. Gambar tersebut terlihat mirip dengan ilustrasi di bawah:

![Barcode PDF417 kompak yang dirender sebagai gambar PNG](https://example.com/placeholder.png){: .center-image alt="Barcode PDF417 kompak yang dirender sebagai gambar PNG"}

Barcode tersebut berisi string Unicode `"Åspóse.Barcóde©"` dan dirender dalam mode kompak, sehingga menempati lebih sedikit baris dibandingkan simbol PDF417 standar.

## Kesalahan umum dan cara menghindarinya

1. **Karakter Unicode tidak tampil** – Pastikan string sumber dienkode sebagai UTF‑8. Konstruktor `BarcodeGenerator` menangani ini secara otomatis, tetapi jika Anda membaca teks dari file, buka dengan `Encoding.UTF8`.  
2. **X‑dimension terlalu kecil** – Nilai di bawah `1` pixel dapat menghasilkan output buram pada printer resolusi tinggi. Gunakan `1` px atau lebih.  
3. **Ketidakcocokan pemindai dengan mode kompak** – Uji dengan perangkat keras sebenarnya. Jika pemindai gagal, setel `Truncate = false` sebagai cadangan.  
4. **Masalah jalur file** – Gunakan jalur absolut atau `Path.Combine(Environment.CurrentDirectory, "output.png")` untuk menghindari kesalahan izin.

## Ringkasan kode sumber lengkap



## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik yang terkait erat yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber daya menyertakan contoh kode lengkap yang berfungsi dengan penjelasan langkah demi langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda sendiri.

- [Menghasilkan Barcode PDF417 dengan Aspose.BarCode untuk .NET – Enkoding PDF417 Kompak](/barcode/english/net/compact-pdf417-encoding/)
- [Menghasilkan barcode PDF417 sebagai PNG di C# – panduan langkah demi langkah](/barcode/english/net/compact-pdf417-encoding/generate-pdf417-barcode-as-png-in-c-step-by-step-guide/)
- [Cara menghasilkan barcode micro pdf417 di C# – panduan langkah demi langkah](/barcode/english/net/compact-pdf417-encoding/how-to-generate-micro-pdf417-barcode-in-c-step-by-step-guide/)