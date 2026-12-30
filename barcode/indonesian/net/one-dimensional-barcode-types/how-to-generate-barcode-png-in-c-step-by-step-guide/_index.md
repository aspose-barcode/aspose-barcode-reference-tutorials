---
category: general
date: 2026-12-30
description: Pelajari cara menghasilkan barcode PNG di C# dengan Aspose.BarCode. Tutorial
  ini menunjukkan cara membuat gambar barcode C# dengan cepat dan andal.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- generate barcode png
- create barcode image c#
- Aspose.BarCode C#
- MicroPdf417 barcode
- PNG barcode export
language: id
lastmod: 2026-12-30
og_description: Hasilkan barcode PNG dalam C# menggunakan Aspose.BarCode. Ikuti panduan
  lengkap ini untuk membuat gambar barcode C# dalam hitungan menit.
og_image_alt: Example of generate barcode PNG using C# code
og_title: Buat barcode PNG di C# – panduan lengkap langkah demi langkah
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Learn how to generate barcode PNG in C# with Aspose.BarCode. This tutorial
    shows you how to create barcode image C# quickly and reliably.
  headline: How to generate barcode PNG in C# – step‑by‑step guide
  type: TechArticle
- description: Learn how to generate barcode PNG in C# with Aspose.BarCode. This tutorial
    shows you how to create barcode image C# quickly and reliably.
  name: How to generate barcode PNG in C# – step‑by‑step guide
  steps:
  - name: '**Cache the generator** – If you generate many barcodes with the same settings,
      reuse a single `BarcodeGenerator` instance to reduce memory allocation.'
    text: '**Cache the generator** – If you generate many barcodes with the same settings,
      reuse a single `BarcodeGenerator` instance to reduce memory allocation.'
  - name: '**Use async I/O** – Replace `Save` with `SaveAsync` (available in newer
      versions) to avoid blocking UI threads in desktop or web apps.'
    text: '**Use async I/O** – Replace `Save` with `SaveAsync` (available in newer
      versions) to avoid blocking UI threads in desktop or web apps.'
  - name: '**Compress PNG further** – Pass a `PngOptions` object with `CompressionLevel
      = 9` for smaller files without visual loss.'
    text: '**Compress PNG further** – Pass a `PngOptions` object with `CompressionLevel
      = 9` for smaller files without visual loss.'
  - name: '**Validate input length** – MicroPdf417 supports up to 1,500 characters.
      Trim or split longer strings before encoding.'
    text: '**Validate input length** – MicroPdf417 supports up to 1,500 characters.
      Trim or split longer strings before encoding.'
  type: HowTo
tags:
- barcode
- C#
- PNG
- Aspose
title: Cara menghasilkan barcode PNG di C# – panduan langkah demi langkah
url: /id/net/one-dimensional-barcode-types/how-to-generate-barcode-png-in-c-step-by-step-guide/
---

# Cara menghasilkan barcode PNG di C# – panduan langkah demi langkah

Jika Anda perlu **menghasilkan barcode PNG** dari kode C#, panduan ini menunjukkan solusi lengkap. Baik Anda sedang membangun sistem label pengiriman atau pemindai inventaris, Anda akan belajar cara **membuat barcode image C#** proyek yang menghasilkan output PNG yang tajam dengan hanya beberapa baris kode.

Dalam tutorial ini Anda akan:

* Menginstal paket NuGet yang diperlukan.  
* Menginisialisasi `BarcodeGenerator` untuk format MicroPdf417.  
* Menyesuaikan ukuran, jumlah kolom, dan parameter lainnya.  
* Menyimpan hasil sebagai file PNG.  
* Memverifikasi output dan menangani kasus tepi umum.

Langkah-langkah ini bekerja dengan .NET 6+ dan perpustakaan gratis Aspose.BarCode untuk .NET, tetapi konsepnya berlaku untuk SDK generasi barcode apa pun yang mendukung ekspor PNG.

## Prasyarat

Sebelum Anda memulai, pastikan Anda memiliki:

* Visual Studio 2022 (atau IDE apa pun yang mendukung .NET 6+).  
* SDK .NET 6 terinstal.  
* Akses internet untuk mengunduh paket NuGet Aspose.BarCode.  
* Izin menulis ke folder tempat Anda berencana menyimpan file PNG.

Tidak ada file konfigurasi tambahan yang diperlukan—semuanya diatur secara programatis.

## Langkah 1: Tambahkan paket NuGet Aspose.BarCode

Langkah pertama untuk **menghasilkan barcode PNG** adalah merujuk ke perpustakaan yang dapat merender barcode. Aspose.BarCode adalah pilihan yang matang dan lengkap fiturnya.

```bash
dotnet add package Aspose.BarCode
```

Perintah tersebut menambahkan versi stabil terbaru (saat ini 23.12) ke file proyek Anda. Setelah proses restore selesai, Anda dapat mengakses namespace `Aspose.BarCode` dalam file sumber C# Anda.

> **Pro tip:** Jika Anda lebih suka alternatif bebas komersial, cari `ZXing.Net` atau `BarcodeLib`. API-nya berbeda, tetapi alur keseluruhan (initialize → configure → save) tetap sama.

## Langkah 2: Inisialisasi generator untuk barcode MicroPdf417

Sekarang Anda dapat membuat instance `BarcodeGenerator` yang akan **create barcode image C#** untuk Anda. Contoh di bawah menggunakan teks `"Åspóse.Barcóde©"` untuk mendemonstrasikan penanganan Unicode.

```csharp
using Aspose.BarCode.Generation;

// Step 2: Initialize the generator for a MicroPdf417 barcode with the desired text
var barcodeGenerator = new BarcodeGenerator(
    EncodeTypes.MicroPdf417,
    "Åspóse.Barcóde©");
```

*Mengapa ini penting:* Enum `EncodeTypes.MicroPdf417` memberi tahu perpustakaan untuk menggunakan varian PDF417 kompak, yang ideal untuk label kecil. Konstruktor juga menerima data yang ingin Anda enkode, menangani UTF‑8 secara otomatis.

## Langkah 3: Atur X‑dimension (lebar modul)

X‑dimension mengontrol lebar satu modul barcode (garis terkecil). Nilai 2 piksel menghasilkan gambar yang dapat dibaca tanpa ukuran file yang berlebihan.

```csharp
// Step 3: Set the X‑dimension (module width) to 2 pixels
barcodeGenerator.Parameters.Barcode.XDimension.Pixels = 2;
```

Meningkatkan jumlah piksel membuat barcode lebih besar dan lebih mudah dipindai pada tampilan beresolusi rendah, sementara menguranginya menghemat ruang. Cobalah nilai antara 1 hingga 4 untuk menyesuaikan DPI printer Anda.

## Langkah 4: Pilih jumlah kolom untuk tata letak PDF417

MicroPdf417 dapat dirender dalam 1‑4 kolom. Lebih banyak kolom menghasilkan barcode yang lebih kotak, yang mungkin lebih cocok pada label berbentuk persegi.

```csharp
// Step 4: Choose the number of columns (1‑4) for the PDF417 layout
barcodeGenerator.Parameters.Barcode.Pdf417.Columns = 4;
```

Jika Anda membutuhkan barcode yang lebih tinggi, kurangi jumlah kolom. Perpustakaan secara otomatis menyeimbangkan baris untuk menampung data yang dienkode.

## Hasilkan barcode PNG dengan Aspose.BarCode

Langkah terakhir adalah mengekspor barcode ke file PNG. PNG mempertahankan tepi yang tajam dan mendukung transparansi, menjadikannya format pilihan untuk web dan cetak.

```csharp
using System.IO;

// Define output directory and file name
string outputDir = Path.Combine(Directory.GetCurrentDirectory(), "Barcodes");
Directory.CreateDirectory(outputDir);               // Ensure the folder exists
string outputPath = Path.Combine(outputDir, "MicroPdf417.png");

// Step 5: Save the generated barcode as a PNG image
barcodeGenerator.Save(outputPath, BarCodeImageFormat.Png);
Console.WriteLine($"Barcode saved to: {outputPath}");
```

Enum `BarCodeImageFormat.Png` menjamin kompresi lossless, yang penting untuk pemindaian yang dapat diandalkan.

### Output yang diharapkan

Setelah menjalankan program, Anda akan melihat file bernama `MicroPdf417.png` yang terlihat mirip dengan placeholder di bawah:

![Generate barcode PNG example](placeholder.png){alt="Contoh menghasilkan barcode PNG menggunakan kode C#"}

Buka file tersebut di penampil gambar apa pun untuk memastikan bahwa barcode tajam dan teks yang dienkode cocok dengan `"Åspóse.Barcóde©"`.

## Langkah 6: Verifikasi barcode secara programatis (opsional)

Jika Anda ingin secara otomatis memastikan bahwa PNG yang disimpan dapat didekode, Anda dapat menggunakan `BarcodeReader` dari perpustakaan yang sama:

```csharp
using Aspose.BarCode.BarCodeRecognition;

// Load the saved PNG and attempt to decode
using var reader = new BarcodeReader(outputPath, DecodeType.MicroPdf417);
if (reader.Read())
{
    Console.WriteLine($"Decoded text: {reader.GetCodeText()}");
}
else
{
    Console.WriteLine("Failed to decode the barcode.");
}
```

Menjalankan potongan kode ini harus mencetak teks asli, membuktikan bahwa proses **generate barcode PNG** berhasil dari awal hingga akhir.

## Menangani kasus tepi umum

| Situasi                                 | Hal yang perlu diperhatikan                                 | Perbaikan yang disarankan |
|-----------------------------------------|------------------------------------------------------------|---------------------------|
| Karakter Unicode menjadi rusak          | Input berisi karakter di luar BMP (misalnya, emoji).      | Pastikan file sumber disimpan sebagai UTF‑8 dan set `barcodeGenerator.Parameters.Barcode.CodeTextEncoding = Encoding.UTF8;`. |
| File PNG kosong atau rusak              | Folder tujuan tidak ada atau Anda tidak memiliki izin menulis. | Panggil `Directory.CreateDirectory(Path.GetDirectoryName(outputPath));` sebelum `Save`. |
| Barcode terlalu kecil untuk dipindai    | X‑dimension diatur ke 1 piksel pada printer beresolusi rendah. | Tingkatkan `XDimension.Pixels` menjadi 3 atau 4, atau beralih ke format beresolusi lebih tinggi seperti TIFF. |
| Terlalu banyak kolom menyebabkan “Data exceeds capacity” | Anda memilih 4 kolom untuk string data yang sangat panjang. | Kurangi jumlah kolom atau bagi data ke beberapa barcode. |

Dengan mengantisipasi skenario ini, Anda dapat membuat solusi **create barcode image C#** Anda menjadi kuat dalam lingkungan produksi.

## Pro tip untuk implementasi siap produksi

1. **Cache generator** – Jika Anda menghasilkan banyak barcode dengan pengaturan yang sama, gunakan kembali satu instance `BarcodeGenerator` untuk mengurangi alokasi memori.  
2. **Gunakan async I/O** – Ganti `Save` dengan `SaveAsync` (tersedia pada versi terbaru) untuk menghindari pemblokiran thread UI pada aplikasi desktop atau web.  
3. **Kompres PNG lebih lanjut** – Berikan objek `PngOptions` dengan `CompressionLevel = 9` untuk file yang lebih kecil tanpa kehilangan visual.  
4. **Validasi panjang input** – MicroPdf417 mendukung hingga 1.500 karakter. Potong atau bagi string yang lebih panjang sebelum enkoding.  

## Contoh lengkap yang berfungsi

Berikut adalah aplikasi konsol mandiri yang menggabungkan semua langkah. Salin kode ke dalam `.csproj` baru dan jalankan; aplikasi akan menghasilkan `MicroPdf417.png` di folder `Barcodes` proyek Anda.

```csharp
using System;
using System.IO;
using System.Text;
using Aspose.BarCode.Generation;
using Aspose.BarCode.BarCodeRecognition;

class Program
{
    static void Main()
    {
        // 1️⃣ Define output path and ensure the directory exists
        string outputDir = Path.Combine(Directory.GetCurrentDirectory(), "Barcodes");
        Directory.CreateDirectory(outputDir);
        string outputPath = Path.Combine(outputDir, "MicroPdf417.png");

        // 2️⃣ Initialize generator with Unicode text
        var generator = new BarcodeGenerator(EncodeTypes.MicroPdf417, "Åspóse.Barcóde©");
        generator.Parameters.Barcode.CodeTextEncoding = Encoding.UTF8; // guarantee proper encoding

        // 3️⃣ Configure size and layout
        generator.Parameters.Barcode.XDimension.Pixels = 2;   // module width
        generator.Parameters.Barcode.Pdf417.Columns = 4;    // column count

        // 4️⃣ Save as PNG
        generator.Save(outputPath, BarCodeImageFormat.Png);
        Console.WriteLine($"Barcode saved to: {outputPath}");

        // 5️⃣ Optional verification
        using var reader = new BarcodeReader(outputPath, DecodeType.MicroPdf417);
        if (reader.Read())
        {
            Console.WriteLine($"Decoded text: {reader.GetCodeText()}");
        }
        else
        {
            Console.WriteLine("Failed to decode the generated barcode.");
        }
    }
}
```

Menjalankan program menghasilkan file PNG dan mencetak teks yang didekode, mengonfirmasi bahwa alur kerja **generate barcode PNG** berfungsi dengan sempurna.

## Kesimpulan

Anda kini tahu cara **menghasilkan barcode PNG** dalam C# dan cara **create barcode image C#** solusi yang andal, dapat dikonfigurasi, dan siap produksi. Dengan menginstal Aspose.BarCode, menginisialisasi generator, menyesuaikan dimensi, memilih tata letak kolom, dan menyimpan sebagai PNG, Anda memperoleh barcode berkualitas tinggi dengan kode minimal.

**Langkah selanjutnya yang dapat Anda jelajahi**

* Buat barcode image C# untuk simbol lain seperti QR, Code128, atau DataMatrix.  
* Integrasikan pembuatan PNG ke dalam ASP.NET

## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik terkait yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber menyertakan contoh kode lengkap dengan penjelasan langkah demi langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda.

- [Cara membuat barcode micro pdf417 dan menghasilkan PNG di C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-and-generate-png-in-c/)
- [Hasilkan barcode PDF417 sebagai PNG di C# – panduan langkah demi langkah](/barcode/english/net/compact-pdf417-encoding/generate-pdf417-barcode-as-png-in-c-step-by-step-guide/)
- [Buat barcode image dan simpan format PNG di C# dengan Aspose.BarCode](/barcode/english/net/one-dimensional-barcode-types/create-barcode-image-and-save-png-format-in-c/)