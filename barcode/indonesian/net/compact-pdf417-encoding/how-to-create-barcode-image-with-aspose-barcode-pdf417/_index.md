---
category: general
date: 2026-11-30
description: Buat gambar kode batang menggunakan Aspose.BarCode PDF417 di C#. Ikuti
  tutorial generator kode batang ini untuk hasil cepat.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create barcode image
- barcode generator tutorial
- aspose barcode pdf417
language: id
lastmod: 2026-11-30
og_description: Buat gambar barcode menggunakan Aspose.BarCode PDF417 di C#. Tutorial
  generator barcode ini menunjukkan langkah demi langkah.
og_image_alt: Screenshot showing a generated barcode image created with Aspose Barcode
  PDF417
og_title: Cara membuat gambar barcode dengan Aspose Barcode PDF417
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Create barcode image using Aspose.BarCode PDF417 in C#. Follow this
    barcode generator tutorial for quick results.
  headline: How to create barcode image with Aspose Barcode PDF417
  type: TechArticle
- description: Create barcode image using Aspose.BarCode PDF417 in C#. Follow this
    barcode generator tutorial for quick results.
  name: How to create barcode image with Aspose Barcode PDF417
  steps:
  - name: Initialise the barcode generator
    text: Create a `BarcodeGenerator` instance for the `MacroPdf417` symbology and
      supply the text you want to encode. The constructor automatically configures
      the generator for PDF417‑type barcodes.
  - name: Set basic appearance parameters
    text: Adjust the visual size of the barcode. `XDimension.Pixels` controls the
      width of a single module, while `Pdf417.Columns` sets how many columns appear
      in each row.
  - name: Define Macro PDF417 metadata (file segmentation)
    text: Macro PDF417 lets you embed information such as file ID, segment number,
      total segments, and a checksum. These fields are optional but essential when
      you need to split a large file across multiple barcodes.
  - name: Save the barcode as a PNG image
    text: Finally, write the generated barcode to disk. The `BarCodeImageFormat.Png`
      option produces a lossless image that retains sharp edges.
  type: HowTo
tags:
- barcode
- Aspose
- PDF417
title: Cara membuat gambar barcode dengan Aspose Barcode PDF417
url: /id/net/compact-pdf417-encoding/how-to-create-barcode-image-with-aspose-barcode-pdf417/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cara membuat gambar barcode dengan Aspose Barcode PDF417

Jika Anda perlu **membuat gambar barcode** dalam aplikasi .NET, Aspose.BarCode membuat pekerjaan ini menjadi mudah. Panduan ini memandu Anda melalui **tutorial generator barcode** lengkap yang menghasilkan barcode Macro PDF417, menyimpannya sebagai PNG, dan memungkinkan Anda menyesuaikan semua metadata yang relevan.

Anda akan belajar cara menginstal pustaka, mengkonfigurasi parameter Macro PDF417, dan memverifikasi output. Tidak diperlukan alat eksternal—hanya runtime .NET terbaru dan paket NuGet Aspose.BarCode.

## Prasyarat

* .NET 6.0 SDK atau yang lebih baru terpasang (kode juga berfungsi dengan .NET Framework 4.6+).  
* Visual Studio 2022 (atau IDE apa pun yang mendukung C#).  
* Akses internet untuk mengunduh paket NuGet **Aspose.BarCode**.

Jika ada yang belum terpasang, instal terlebih dahulu; sisa tutorial mengasumsikan lingkungan pengembangan yang berfungsi.

## Tutorial generator barcode: instal Aspose.BarCode

1. Buka solusi Anda di Visual Studio.  
2. Klik kanan pada proyek → **Manage NuGet Packages…**.  
3. Cari `Aspose.BarCode` dan klik **Install**.  
4. Setelah paket dipulihkan, tambahkan direktif `using` yang diperlukan di bagian atas file Anda:

```csharp
using System;
using Aspose.BarCode.Generation;
using Aspose.BarCode;
```

> **Pro tip:** Target `net6.0` atau lebih tinggi untuk memanfaatkan peningkatan kinerja terbaru di Aspose.BarCode.

## Cara membuat gambar barcode dengan Aspose Barcode PDF417

Inti dari tutorial ini adalah proses empat langkah yang mencerminkan cuplikan kode asli tetapi menambahkan konteks, penanganan kesalahan, dan komentar.

### Langkah 1: Inisialisasi generator barcode

Buat instance `BarcodeGenerator` untuk simbol `MacroPdf417` dan berikan teks yang ingin Anda enkode. Konstruktor secara otomatis mengkonfigurasi generator untuk barcode tipe PDF417.

```csharp
// Initialise the generator with Macro PDF417 and the payload text
using (BarcodeGenerator generator = new BarcodeGenerator(
           EncodeTypes.MacroPdf417,
           "Åspóse.Barcóde©"))
{
    // All further configuration occurs inside this using block
```

*Mengapa ini penting:* Enum `EncodeTypes.MacroPdf417` memberi tahu Aspose untuk menggunakan format Macro PDF417, yang mendukung metadata segmentasi file yang berguna untuk dokumen besar.

### Langkah 2: Atur parameter tampilan dasar

Sesuaikan ukuran visual barcode. `XDimension.Pixels` mengontrol lebar satu modul, sementara `Pdf417.Columns` menentukan berapa banyak kolom yang muncul di setiap baris.

```csharp
    // Visual appearance
    generator.Parameters.Barcode.XDimension.Pixels = 2;   // module width
    generator.Parameters.Barcode.Pdf417.Columns = 5;    // columns per row
```

*Mengapa ini penting:* `XDimension` yang lebih kecil menghasilkan gambar dengan resolusi lebih tinggi, tetapi nilai yang sangat kecil dapat membuat barcode tidak terbaca pada pemindai dengan dpi rendah.

### Langkah 3: Definisikan metadata Macro PDF417 (segmentasi file)

Macro PDF417 memungkinkan Anda menyematkan informasi seperti ID file, nomor segmen, total segmen, dan checksum. Field ini opsional tetapi penting ketika Anda perlu membagi file besar menjadi beberapa barcode.

```csharp
    // Macro PDF417 metadata
    generator.Parameters.Barcode.Pdf417.MacroPdf417FileID = 12345678;
    generator.Parameters.Barcode.Pdf417.MacroPdf417SegmentID = 12;
    generator.Parameters.Barcode.Pdf417.MacroPdf417SegmentsCount = 20;
    generator.Parameters.Barcode.Pdf417.MacroPdf417FileName = "file01";
    generator.Parameters.Barcode.Pdf417.MacroPdf417Checksum = 1234; // CCITT‑16 example
    generator.Parameters.Barcode.Pdf417.MacroPdf417FileSize = 400_000; // bytes
    generator.Parameters.Barcode.Pdf417.MacroPdf417TimeStamp = new DateTime(2019, 11, 1);
    generator.Parameters.Barcode.Pdf417.MacroPdf417Addressee = "street";
    generator.Parameters.Barcode.Pdf417.MacroPdf417Sender = "aspose";
    generator.Parameters.Barcode.Pdf417.MacroPdf417Terminator = Pdf417MacroTerminator.Set;
```

*Mengapa ini penting:* Setiap properti langsung memetakan ke segmen blok kontrol Macro PDF417. Ketika pemindai membaca barcode, ia dapat merekonstruksi file asli menggunakan nilai-nilai ini.

### Langkah 4: Simpan barcode sebagai gambar PNG

Akhirnya, tulis barcode yang dihasilkan ke disk. Opsi `BarCodeImageFormat.Png` menghasilkan gambar lossless yang mempertahankan tepi yang tajam.

```csharp
    // Persist the barcode as PNG
    string outputPath = @"YOUR_DIRECTORY\ExtPDF417Meta.png";
    generator.Save(outputPath, BarCodeImageFormat.Png);
}
```

> **Hasil:** Setelah menjalankan program, `ExtPDF417Meta.png` muncul di folder yang ditentukan. Membuka file menunjukkan barcode Macro PDF417 berkontras tinggi yang mengenkode baik teks payload maupun metadata yang Anda atur.

## aspose barcode pdf417: memverifikasi hasil

Anda dapat memastikan bahwa barcode berisi data yang diharapkan menggunakan aplikasi pemindai PDF417 apa pun (banyak aplikasi seluler gratis tersedia). Pindai PNG dan periksa bahwa:

* Teks yang dapat dibaca manusia cocok dengan **Åspóse.Barcóde©**.  
* Field metadata (File ID, Segment ID, dll.) muncul di tampilan detail pemindai.

Jika pemindai melaporkan kesalahan, periksa kembali hal berikut:

* `XDimension` tidak diatur di bawah 1 piksel.  
* Semua nilai metadata numerik berada dalam rentang yang ditentukan oleh spesifikasi PDF417 (mis., File ID ≤ 2³²‑1).  
* Jalur file dapat ditulisi; jika tidak, `UnauthorizedAccessException` akan dilempar.

## Variasi umum dan kasus tepi

| Situasi | Penyesuaian |
|-----------|------------|
| **Karakter Unicode menyebabkan masalah enkoding** | Pastikan file sumber disimpan dengan enkoding UTF‑8 dan gunakan `EncodeTypes.MacroPdf417` (yang mendukung Unicode). |
| **File besar memerlukan lebih dari 20 segmen** | Tingkatkan `MacroPdf417SegmentsCount` sesuai kebutuhan; nilai maksimum yang didukung adalah 999. |
| **Resolusi lebih tinggi diperlukan untuk pencetakan** | Naikkan `XDimension.Pixels` menjadi 4 atau 5 dan ekspor sebagai `BarCodeImageFormat.Tiff` untuk output yang kompatibel dengan CMYK. |
| **Menjalankan pada .NET Framework 4.6** | Kode yang sama berfungsi; cukup referensikan versi DLL Aspose.BarCode yang sesuai. |

## Contoh lengkap yang dapat dijalankan

Salin blok di bawah ke dalam proyek konsol baru (`dotnet new console`) dan ganti `YOUR_DIRECTORY` dengan jalur folder yang valid di mesin Anda.

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

namespace BarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // Initialise the generator for Macro PDF417
            using (BarcodeGenerator generator = new BarcodeGenerator(
                       EncodeTypes.MacroPdf417,
                       "Åspóse.Barcóde©"))
            {
                // Appearance settings
                generator.Parameters.Barcode.XDimension.Pixels = 2;
                generator.Parameters.Barcode.Pdf417.Columns = 5;

                // Macro PDF417 metadata
                generator.Parameters.Barcode.Pdf417.MacroPdf417FileID = 12345678;
                generator.Parameters.Barcode.Pdf417.MacroPdf417SegmentID = 12;
                generator.Parameters.Barcode.Pdf417.MacroPdf417SegmentsCount = 20;
                generator.Parameters.Barcode.Pdf417.MacroPdf417FileName = "file01";
                generator.Parameters.Barcode.Pdf417.MacroPdf417Checksum = 1234;
                generator.Parameters.Barcode.Pdf417.MacroPdf417FileSize = 400_000;
                generator.Parameters.Barcode.Pdf417.MacroPdf417TimeStamp = new DateTime(2019, 11, 1);
                generator.Parameters.Barcode.Pdf417.MacroPdf417Addressee = "street";
                generator.Parameters.Barcode.Pdf417.MacroPdf417Sender = "aspose";
                generator.Parameters.Barcode.Pdf417.MacroPdf417Terminator = Pdf417MacroTerminator.Set;

                // Save as PNG
                string outputPath = @"YOUR_DIRECTORY\ExtPDF417Meta.png";
                generator.Save(outputPath, BarCodeImageFormat.Png);
                Console.WriteLine($"Barcode image saved to: {outputPath}");
            }
        }
    }
}
```

Menjalankan program mencetak baris konfirmasi dan membuat file PNG. Buka gambar dengan penampil gambar apa pun untuk melihat barcode yang dihasilkan.

## Kesimpulan

Tutorial ini menunjukkan cara **membuat gambar barcode** menggunakan implementasi **Macro PDF417** dari Aspose.BarCode. Anda telah menginstal pustaka, mengkonfigurasi tampilan dan metadata, menyimpan hasil, dan memverifikasi output.  

Dari sini Anda dapat menjelajahi **tutorial generator barcode** tambahan

## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik yang sangat terkait yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber mencakup contoh kode lengkap yang berfungsi dengan penjelasan langkah demi langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda sendiri.

- [Buat barcode PDF417 di C# menggunakan Aspose.BarCode – panduan langkah demi langkah](/barcode/english/net/compact-pdf417-encoding/create-pdf417-barcode-in-c-using-aspose-barcode-step-by-step/)
- [Cara membuat gambar barcode PDF417 di C# dengan opsi Macro PDF417](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-image-in-c-with-macro-pdf417-op/)
- [Cara membaca barcode dari gambar menggunakan C# dengan Aspose.BarCode – panduan langkah demi langkah](/barcode/english/net/one-dimensional-barcode-types/how-to-read-barcodes-from-image-using-c-step-by-step-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}