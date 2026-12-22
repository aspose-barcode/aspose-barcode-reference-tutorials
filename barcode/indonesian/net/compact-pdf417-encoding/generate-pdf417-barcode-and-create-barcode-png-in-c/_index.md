---
category: barcode
date: 2026-12-22
description: Buat kode batang PDF417 di C# dan pelajari cara membuat gambar PNG dengan
  tata letak khusus—panduan singkat untuk pembuatan kode batang.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- generate PDF417 barcode
- how to create pdf417
- create barcode png
- PDF417 C# example
- Aspose.BarCode tutorial
language: id
lastmod: 2026-12-22
og_description: Buat kode batang PDF417 di C# dan pelajari cara membuat gambar PNG
  dengan tata letak khusus. Ikuti contoh lengkap untuk mendapatkan file kode batang
  siap pakai.
og_image_alt: Generated PDF417 barcode saved as a PNG file
og_title: Menghasilkan barcode PDF417 dan membuat PNG barcode di C# – panduan langkah
  demi langkah
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Generate PDF417 barcode in C# and learn how to create a PNG image with
    custom layout—quick guide for barcode generation.
  headline: Generate PDF417 barcode and create barcode PNG in C#
  type: TechArticle
tags:
- PDF417
- barcode
- C#
title: Hasilkan kode batang PDF417 dan buat PNG kode batang di C#
url: /id/net/compact-pdf417-encoding/generate-pdf417-barcode-and-create-barcode-png-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hasilkan kode batang PDF417 dan buat PNG kode batang di C#

Jika Anda perlu **menghasilkan kode batang PDF417** untuk boarding pass, tiket, atau tag inventaris, panduan ini menunjukkan secara tepat cara melakukannya di C#. Pada beberapa baris pertama Anda akan melihat contoh lengkap yang dapat dijalankan yang membuat kode batang PDF417 dan menyimpannya sebagai gambar PNG. Anda juga akan belajar **cara membuat PDF417** dengan tata letak khusus sehingga kode batang sesuai dengan ukuran tepat yang Anda butuhkan.

Tutorial ini mencakup semua yang Anda perlukan:

* Paket NuGet yang diperlukan dan namespace.  
* Kode langkah‑demi‑langkah yang menginisialisasi generator, mengonfigurasi kolom, baris, dan koreksi‑kesalahan, serta menulis file PNG.  
* Tips untuk menangani string data besar, menyesuaikan resolusi gambar, dan menyematkan kode batang dalam dokumen PDF.

Tidak diperlukan pengalaman sebelumnya dengan perpustakaan kode batang—hanya lingkungan pengembangan .NET dasar.

## Prasyarat

* .NET 6.0 SDK atau yang lebih baru (kode juga bekerja dengan .NET Core 3.1+).  
* Visual Studio 2022, VS Code, atau IDE apa pun yang kompatibel dengan C#.  
* Paket NuGet **Aspose.BarCode for .NET** (atau perpustakaan apa pun yang menyediakan `BarcodeGenerator` dengan `EncodeTypes.Pdf417`). Instal dengan:

```bash
dotnet add package Aspose.BarCode
```

## Langkah 1: Inisialisasi generator kode batang PDF417

Baris pertama membuat instance `BarcodeGenerator`, memberi tahu perpustakaan untuk menggunakan simbol PDF417, dan menyediakan data yang ingin Anda enkode.

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

// ...

// Step 1: Initialize a PDF417 barcode generator with the desired data
BarcodeGenerator generator = new BarcodeGenerator(
    EncodeTypes.Pdf417,
    "https://example.com/flight/AB1234");
```

**Mengapa ini penting** – `EncodeTypes.Pdf417` memilih standar 2‑D PDF417, yang dapat menyimpan hingga 1 800 karakter. Konstruktor juga memvalidasi panjang data, sehingga Anda mendapatkan pengecualian lebih awal jika string terlalu panjang.

## Langkah 2: Konfigurasikan tata letak khusus (kolom, baris, dan koreksi kesalahan)

PDF417 memungkinkan Anda mengontrol jumlah kolom dan baris, yang secara langsung memengaruhi lebar dan tinggi kode batang. Menyesuaikan nilai-nilai ini membantu Anda menyesuaikan kode batang ke dalam ukuran label yang telah ditentukan.

```csharp
// Step 2: Configure a custom layout by setting columns, rows, and error correction
generator.Parameters.Barcode.Pdf417.Columns = 4;          // Number of data columns
generator.Parameters.Barcode.Pdf417.Rows = 9;             // Number of rows (height)
generator.Parameters.Barcode.Pdf417.ErrorLevel = 5;      // Range 0‑8, higher = more redundancy
```

**Mengapa Anda mungkin mengubah pengaturan ini**  

* **Columns** memengaruhi ukuran horizontal; lebih sedikit kolom membuat kode batang lebih sempit.  
* **Rows** memengaruhi ukuran vertikal; lebih banyak baris meningkatkan tinggi tetapi meningkatkan keterbacaan pada pemindai beresolusi rendah.  
* **ErrorLevel** menambahkan data redundan, berguna ketika kode batang mungkin rusak atau dicetak pada media berkualitas rendah.

## Langkah 3: Simpan kode batang sebagai gambar PNG

PNG bersifat lossless, menjadikannya ideal untuk pencetakan dan tampilan layar. Metode `Save` menulis gambar yang dihasilkan ke disk.

```csharp
using System;
using System.IO;

// Step 3: Save the generated barcode as a PNG image
string outputPath = Path.Combine(Directory.GetCurrentDirectory(), "CustomPdf417.png");
generator.Save(outputPath, BarCodeImageFormat.Png);
Console.WriteLine($"Barcode saved to {outputPath}");
```

**Apa yang akan Anda lihat** – Sebuah file bernama `CustomPdf417.png` muncul di folder proyek Anda. Membukanya menampilkan kode batang PDF417 bersih yang mengenkode URL yang Anda berikan.

## Contoh lengkap yang dapat dijalankan

Buat proyek konsol baru (`dotnet new console`), ganti `Program.cs` yang dihasilkan dengan kode di bawah ini, dan jalankan. Program akan membuat file PNG di folder yang sama dengan executable.

```csharp
using System;
using System.IO;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Initialize the generator with the data to encode
        BarcodeGenerator generator = new BarcodeGenerator(
            EncodeTypes.Pdf417,
            "https://example.com/flight/AB1234");

        // Configure layout: 4 columns, 9 rows, medium error correction
        generator.Parameters.Barcode.Pdf417.Columns = 4;
        generator.Parameters.Barcode.Pdf417.Rows = 9;
        generator.Parameters.Barcode.Pdf417.ErrorLevel = 5;

        // Optional: increase image resolution for high‑quality prints
        generator.Parameters.ImageResolution = 300; // DPI

        // Save as PNG
        string outputPath = Path.Combine(Directory.GetCurrentDirectory(), "CustomPdf417.png");
        generator.Save(outputPath, BarCodeImageFormat.Png);

        Console.WriteLine($"Barcode saved to {outputPath}");
    }
}
```

**Expected console output**

```
Barcode saved to C:\Path\To\Your\Project\CustomPdf417.png
```

Buka file PNG dengan penampil gambar apa pun untuk memverifikasi bahwa kode batang dihasilkan dengan benar.

## Menangani string data besar

PDF417 dapat mengenkode hingga 1 800 karakter, tetapi pengaturan kolom/baris default mungkin tidak cukup untuk string yang sangat panjang. Jika Anda menerima `ArgumentException` tentang baris yang tidak cukup, biarkan perpustakaan menghitung ukuran optimal:

```csharp
generator.Parameters.Barcode.Pdf417.AutoSize = true;
```

Menetapkan `AutoSize` ke `true` memungkinkan Aspose secara otomatis memilih kombinasi kolom/baris yang sesuai dengan data, menghilangkan kebutuhan penyesuaian manual.

## Menyematkan kode batang dalam PDF (opsional)

Jika Anda memerlukan kode batang di dalam laporan PDF, Anda dapat menyimpannya ke `MemoryStream` dan menambahkannya ke dokumen Aspose.PDF tanpa menulis file perantara:

```csharp
using System.IO;
using Aspose.Pdf;
using Aspose.Pdf.Text;

// ...

using (MemoryStream ms = new MemoryStream())
{
    // Write PNG data to the memory stream
    generator.Save(ms, BarCodeImageFormat.Png);
    ms.Position = 0; // reset stream for reading

    // Create a new PDF document
    Document pdfDoc = new Document();
    Page page = pdfDoc.Pages.Add();

    // Add the barcode image to the PDF page
    Image pdfImage = new Image
    {
        ImageStream = ms,
        Width = 200,
        Height = 100,
        HorizontalAlignment = HorizontalAlignment.Center
    };
    page.Paragraphs.Add(pdfImage);

    // Save the PDF
    string pdfPath = Path.Combine(Directory.GetCurrentDirectory(), "BarcodeReport.pdf");
    pdfDoc.Save(pdfPath);
    Console.WriteLine($"PDF with barcode saved to {pdfPath}");
}
```

Pendekatan ini menyimpan semuanya di memori, yang lebih cepat untuk layanan web yang menghasilkan PDF secara dinamis.

## Kesalahan umum dan cara menghindarinya

| Masalah                              | Penyebab                                 | Solusi |
|--------------------------------------|------------------------------------------|--------|
| Kode batang terlihat buram saat dicetak | PNG disimpan dengan DPI rendah           | Setel `generator.Parameters.ImageResolution = 300;` sebelum `Save`. |
| Pemindai tidak dapat membaca kode batang | Koreksi kesalahan tidak cukup            | Tingkatkan `ErrorLevel` (0‑8). |
| Pengecualian file tidak ditemukan    | Path output tidak valid                  | Gunakan `Path.Combine(Directory.GetCurrentDirectory(), ...)` atau berikan path absolut. |
| Data terpotong                       | Data melebihi 1 800 karakter              | Pisahkan data menjadi beberapa kode batang atau beralih ke simbol dengan kapasitas lebih tinggi (mis., QR). |

## Tip pro: Menambahkan teks yang dapat dibaca manusia

Jika Anda ingin nilai yang dienkode muncul di bawah kode batang, aktifkan caption:

```csharp
generator.Parameters.Barcode.CodeText = "Flight AB1234";
generator.Parameters.Barcode.ShowCodeText = true;
```

Teks akan dirender secara otomatis ketika Anda menyimpan gambar.

## Kesimpulan

Anda sekarang tahu cara **menghasilkan kode batang PDF417** di C# dan **membuat file PNG kode batang** dengan tata letak khusus. Contoh lengkap mencakup inisialisasi, konfigurasi tata letak, penyesuaian koreksi kesalahan, resolusi gambar, dan penyimpanan file. Bagian opsional

## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik yang terkait erat yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber mencakup contoh kode lengkap yang berfungsi dengan penjelasan langkah demi langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda sendiri.

- [Cara Menghasilkan Kode Batang PDF417 dengan Aspose – Panduan Lengkap](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-with-aspose-complete-guide/)
- [Buat kode batang PDF417 dengan tata letak khusus di C# menggunakan Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-with-custom-layout-in-c/)
- [Cara menghasilkan kode batang PDF417 di C# – contoh ringkas](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-compact-example/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}