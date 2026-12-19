---
category: general
date: 2026-12-19
description: Pelajari cara membuat gambar barcode di C#—menghasilkan barcode, mengatur
  kolom, mengatur baris, dan menyimpan file PNG menggunakan Aspose.BarCode.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create barcode image
- how to generate barcode
- how to set columns
- how to set rows
- barcode generator c#
language: id
lastmod: 2026-12-19
og_description: Buat gambar barcode di C# dengan cepat. Tutorial ini menunjukkan cara
  menghasilkan barcode, mengatur kolom, mengatur baris, dan menyimpan file PNG dengan
  Aspose.BarCode.
og_image_alt: C# code generating a barcode image with custom column and row settings
og_title: Buat gambar barcode di C# – panduan langkah demi langkah
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: Learn how to create barcode image in C#—generate a barcode, set columns,
    set rows, and save PNG files using Aspose.BarCode.
  headline: How to create barcode image in C# with Aspose.BarCode
  type: TechArticle
tags:
- barcode
- C#
- Aspose.BarCode
title: Cara membuat gambar barcode di C# dengan Aspose.BarCode
url: /id/python-java/general/how-to-create-barcode-image-in-c-with-aspose-barcode/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cara membuat gambar barcode di C# dengan Aspose.BarCode

Jika Anda perlu **membuat gambar barcode** dalam aplikasi .NET, panduan ini menunjukkan solusi lengkap yang siap dijalankan. Anda akan melihat cara **menghasilkan barcode**, menyesuaikan jumlah kolomnya, mengubah jumlah baris, dan menyimpan hasilnya sebagai file PNG—semua dengan library Aspose.BarCode untuk C#.

Menghasilkan barcode adalah kebutuhan umum untuk sistem inventaris, platform tiket, dan terminal point‑of‑sale. Pada akhir tutorial ini Anda akan memiliki dua file PNG (`DatabarCols4.png` dan `DatabarRows3.png`) yang menggambarkan cara mengontrol tata letak barcode DataBar Expanded Stacked.

## Prasyarat

* .NET 6.0 SDK atau yang lebih baru (kode juga berfungsi dengan .NET Framework 4.6+)
* Visual Studio 2022 atau IDE kompatibel C# apa pun
* Referensi NuGet ke **Aspose.BarCode** (versi percobaan gratis dapat digunakan untuk pengembangan)

Anda dapat menambahkan paket dari baris perintah:

```bash
dotnet add package Aspose.BarCode
```

> **Tips profesional:** Jika Anda berencana menghasilkan banyak barcode dalam satu batch, gunakan kembali satu instance `BarcodeGenerator` dan hanya ubah parameter yang berbeda. Ini mengurangi alokasi memori.

## Langkah 1: Siapkan folder output

Pertama, tentukan di mana file PNG akan disimpan. Kode di bawah ini membuat direktori jika belum ada.

```csharp
using System;
using System.IO;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

string outputDir = Path.Combine(Environment.CurrentDirectory, "Barcodes");

// Ensure the folder exists
Directory.CreateDirectory(outputDir);
Console.WriteLine($"Output directory: {outputDir}");
```

## Langkah 2: Buat generator barcode dan hasilkan barcode dasar

Langkah **cara menghasilkan barcode** menggunakan `EncodeTypes.DatabarExpandedStacked`. Tipe ini mendukung konfigurasi kolom dan baris, yang akan kami ubah nanti.

```csharp
// Step 2: Create a DataBar Expanded Stacked barcode generator
var barcodeGenerator = new BarcodeGenerator(
    EncodeTypes.DatabarExpandedStacked,
    "Databar Expanded Stacked long");

// The generator now holds a barcode object ready for customization
Console.WriteLine("Barcode generator instantiated.");
```

## Langkah 3: Cara mengatur kolom – konfigurasikan 4 kolom

Barcode DataBar dapat dibagi menjadi beberapa kolom. Defaultnya adalah 1 kolom, tetapi Anda dapat mengubahnya dengan properti `Columns`.

```csharp
// Step 3: Set the number of columns (default rows remain unchanged)
barcodeGenerator.Parameters.Barcode.DataBar.Columns = 4;

// Save the image that reflects the column change
string colsPath = Path.Combine(outputDir, "DatabarCols4.png");
barcodeGenerator.Save(colsPath, BarCodeImageFormat.Png);
Console.WriteLine($"Barcode with 4 columns saved to {colsPath}");
```

**Mengapa kolom penting:** Lebih banyak kolom menyebarkan data secara horizontal, yang dapat berguna ketika barcode harus muat pada label lebar atau ketika perangkat pemindai mengharapkan tata letak tertentu.

## Langkah 4: Cara mengatur baris – konfigurasikan 3 baris

Setelah menyimpan gambar yang telah disesuaikan kolomnya, Anda dapat mengubah jumlah baris. Langkah **cara mengatur baris** menunjukkan hal ini.

```csharp
// Step 4: Change the barcode to use a specific number of rows
barcodeGenerator.Parameters.Barcode.DataBar.Rows = 3;

// Save the image that reflects the row change
string rowsPath = Path.Combine(outputDir, "DatabarRows3.png");
barcodeGenerator.Save(rowsPath, BarCodeImageFormat.Png);
Console.WriteLine($"Barcode with 3 rows saved to {rowsPath}");
```

**Mengapa baris penting:** Menambahkan baris menumpuk barcode secara vertikal, yang dapat mengurangi lebar keseluruhan gambar dan meningkatkan keterbacaan pada permukaan sempit.

## Langkah 5: Kode sumber lengkap untuk salin‑tempel cepat

Berikut adalah program lengkap yang berdiri sendiri. Salin ke dalam proyek konsol baru (`dotnet new console`) dan jalankan. Dua file PNG akan muncul di folder `Barcodes`.

```csharp
using System;
using System.IO;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

namespace BarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // -----------------------------------------------------------------
            // 1️⃣ Set up output directory
            // -----------------------------------------------------------------
            string outputDir = Path.Combine(Environment.CurrentDirectory, "Barcodes");
            Directory.CreateDirectory(outputDir);
            Console.WriteLine($"Output directory: {outputDir}");

            // -----------------------------------------------------------------
            // 2️⃣ Create the generator (how to generate barcode)
            // -----------------------------------------------------------------
            var barcodeGenerator = new BarcodeGenerator(
                EncodeTypes.DatabarExpandedStacked,
                "Databar Expanded Stacked long");

            // -----------------------------------------------------------------
            // 3️⃣ Set columns (how to set columns)
            // -----------------------------------------------------------------
            barcodeGenerator.Parameters.Barcode.DataBar.Columns = 4;
            string colsPath = Path.Combine(outputDir, "DatabarCols4.png");
            barcodeGenerator.Save(colsPath, BarCodeImageFormat.Png);
            Console.WriteLine($"Saved barcode with 4 columns → {colsPath}");

            // -----------------------------------------------------------------
            // 4️⃣ Set rows (how to set rows)
            // -----------------------------------------------------------------
            barcodeGenerator.Parameters.Barcode.DataBar.Rows = 3;
            string rowsPath = Path.Combine(outputDir, "DatabarRows3.png");
            barcodeGenerator.Save(rowsPath, BarCodeImageFormat.Png);
            Console.WriteLine($"Saved barcode with 3 rows → {rowsPath}");

            // -----------------------------------------------------------------
            // 5️⃣ Finish
            // -----------------------------------------------------------------
            Console.WriteLine("Barcode image creation complete.");
        }
    }
}
```

### Output yang diharapkan

Menjalankan program mencetak pesan konsol serupa dengan:

```
Output directory: C:\Projects\BarcodeDemo\Barcodes
Barcode generator instantiated.
Saved barcode with 4 columns → C:\Projects\BarcodeDemo\Barcodes\DatabarCols4.png
Saved barcode with 3 rows → C:\Projects\BarcodeDemo\Barcodes\DatabarRows3.png
Barcode image creation complete.
```

Buka dua file PNG untuk melihat perbedaan visual:

* **DatabarCols4.png** – satu baris tunggal yang dibagi menjadi empat kolom horizontal.  
* **DatabarRows3.png** – data yang sama ditumpuk dalam tiga baris vertikal.

Kedua gambar merupakan **gambar barcode** yang valid dan dapat dipindai oleh pembaca DataBar standar mana pun.

## Pertanyaan umum & kasus tepi

| Question | Answer |
|----------|--------|
| *Apakah saya dapat menggunakan tipe barcode yang berbeda?* | Ya. Ganti `EncodeTypes.DatabarExpandedStacked` dengan tipe yang didukung apa pun (misalnya, `EncodeTypes.Code128`). Pengaturan kolom/baris hanya berlaku untuk keluarga DataBar. |
| *Bagaimana jika saya membutuhkan format gambar yang berbeda?* | Ubah `BarCodeImageFormat.Png` menjadi `Jpeg`, `Bmp`, atau `Gif`. Metode `Save` secara otomatis menangani konversi. |
| *Apakah saya perlu membuang (dispose) generator?* | `BarcodeGenerator` mengimplementasikan `IDisposable`. Dalam layanan yang berjalan lama, bungkus dalam blok `using` atau panggil `Dispose()` saat selesai. |
| *Bagaimana cara mengatur ukuran gambar?* | Gunakan `barcodeGenerator.Parameters.Image.Width` dan `Height` sebelum memanggil `Save`. |
| *Apakah versi percobaan gratis cukup untuk produksi?* | Versi percobaan menonaktifkan watermark dan cukup untuk pengembangan. Beli lisensi untuk penggunaan produksi. |

## Kesimpulan

Anda sekarang tahu cara **membuat file gambar barcode** di C# menggunakan Aspose.BarCode, cara **menghasilkan barcode**, cara **mengatur kolom**, dan cara **mengatur baris**. Contoh lengkap menunjukkan seluruh alur kerja dari penyiapan proyek hingga file PNG yang disimpan.

Selanjutnya, Anda mungkin ingin mengeksplorasi:

* Menambahkan **warna barcode** khusus (`Parameters.Barcode.ForeColor` / `BackColor`)
* Menyematkan barcode ke dalam PDF dengan Aspose.PDF
* Menghasilkan banyak barcode dalam loop untuk pelabelan inventaris massal

Selamat coding, dan silakan bereksperimen dengan simbol barcode lain serta pengaturan gambar!

## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik yang terkait erat yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber mencakup contoh kode lengkap yang berfungsi dengan penjelasan langkah demi langkah untuk membantu Anda menguasai fitur API tambahan dan menjelajahi pendekatan implementasi alternatif dalam proyek Anda.

- [Cara mengatur kolom dan baris barcode dengan C# BarcodeGenerator](/barcode/english/python-java/general/how-to-set-barcode-columns-and-rows-with-c-barcodegenerator/)
- [Cara menghasilkan barcode dengan ukuran khusus dan menyimpan gambar di C#](/barcode/english/python-java/general/how-to-generate-barcode-set-custom-size-and-save-image-in-c/)
- [Cara membuat gambar barcode dengan Aspose.Barcode di C#](/barcode/english/python-java/general/how-to-create-barcode-image-with-aspose-barcode-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}