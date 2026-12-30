---
category: barcode
date: 2026-12-30
description: Buat kode batang PDF417 dalam C# menggunakan Aspose.BarCode, konfigurasikan
  kolom kustom, atur ukuran modul, dan ekspor hasilnya sebagai gambar PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create PDF417 barcode
- custom columns
- export PNG
- Aspose.BarCode
- C# barcode generation
language: id
lastmod: 2026-12-30
og_description: Buat kode batang PDF417 di C# dengan kolom khusus, sesuaikan ukuran
  modul, dan ekspor sebagai gambar PNG menggunakan Aspose.BarCode.
og_image_alt: Generated PDF417 barcode saved as a PNG file
og_title: Buat kode batang PDF417 – kolom khusus & ekspor PNG
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Create PDF417 barcode in C# using Aspose.BarCode, configure custom
    columns, set module size, and export the result as a PNG image.
  headline: Create PDF417 barcode with custom columns and export as PNG
  type: TechArticle
tags:
- PDF417
- barcode
- C#
- Aspose
title: Buat kode batang PDF417 dengan kolom khusus dan ekspor sebagai PNG
url: /id/net/compact-pdf417-encoding/create-pdf417-barcode-with-custom-columns-and-export-as-png/
---

# Buat barcode PDF417 dengan kolom khusus dan ekspor sebagai PNG

Jika Anda perlu **membuat barcode PDF417** dalam proyek .NET, panduan ini menunjukkan secara tepat cara melakukannya. Anda akan belajar cara mengonfigurasi kolom khusus, mengatur ukuran modul, dan mengekspor barcode sebagai gambar PNG—semua dalam beberapa baris C#.

Membuat barcode PDF417 umum dilakukan ketika Anda ingin mengkodekan sejumlah besar data untuk dipindai pada perangkat seluler atau pemindai khusus. Tutorial ini mencakup semua hal mulai dari menginisialisasi generator hingga menyesuaikan tata letak dan akhirnya menyimpan gambar, sehingga Anda dapat menyalin kode langsung ke dalam aplikasi Anda.

## Apa yang Anda perlukan

- .NET 6.0 atau yang lebih baru (kode ini juga bekerja dengan .NET Core dan .NET Framework)  
- **Aspose.BarCode for .NET** – paket NuGet gratis yang mendukung pembuatan PDF417  
- Lingkungan pengembangan seperti Visual Studio atau VS Code  

## Langkah 1: Membuat instance generator PDF417

Langkah pertama adalah membuat `BarcodeGenerator` untuk simbol PDF417 dan menyediakan teks yang ingin Anda enkode.

```csharp
using Aspose.BarCode.Generation;

// Step 1: Create a PDF417 barcode generator with the desired text
var generator = new BarcodeGenerator(EncodeTypes.Pdf417, "Åspóse.Barcóde©");
```

**Mengapa ini penting:** `EncodeTypes.Pdf417` memberi tahu perpustakaan simbol apa yang akan digunakan. String dapat berisi karakter Unicode apa pun; di sini kami mendemonstrasikan penanganan karakter aksen untuk membuktikan bahwa generator mendukung UTF‑8 penuh.

## Langkah 2: Mengatur ukuran modul (dimensi X)

`XDimension` menentukan lebar satu modul barcode dalam milimeter. Menyesuaikannya mengubah ukuran gambar secara keseluruhan tanpa memengaruhi kepadatan data.

```csharp
// Step 2: Define the width of each module (0.5 mm is a common choice)
generator.Parameters.Barcode.XDimension = 0.5f;
```

**Mengapa Anda mengatur dimensi X:** Nilai yang lebih kecil menghasilkan gambar dengan resolusi lebih tinggi, yang berguna untuk pencetakan berkapasitas tinggi. Nilai yang lebih besar mengurangi ukuran file dan mempercepat proses rendering.

## Langkah 3: Mengonfigurasi kolom dan baris khusus

PDF417 memungkinkan Anda mengontrol jumlah kolom data dan baris. Hal ini secara langsung memengaruhi bentuk dan rasio aspek barcode.

```csharp
// Step 3: Configure a custom layout – set the number of columns and rows
generator.Parameters.Barcode.Pdf417.Columns = 4; // four data columns
generator.Parameters.Barcode.Pdf417.Rows    = 9; // nine rows
```

**Mengapa Anda mengonfigurasi kolom dan baris:**  
- **Keterbacaan:** Lebih sedikit kolom menghasilkan barcode yang lebih tinggi, yang dapat lebih mudah dipindai oleh beberapa pemindai.  
- **Keterbatasan ruang:** Lebih banyak kolom menghasilkan barcode yang lebih lebar namun lebih pendek, cocok untuk label lebar.

Anda dapat bereksperimen dengan nilai antara 1 hingga 30 kolom dan 3 hingga 90 baris. Perpustakaan akan memvalidasi kombinasi tersebut dan melempar pengecualian jika tata letak tidak dapat menampung data.

## Langkah 4: (Opsional) Menyesuaikan tingkat koreksi kesalahan

PDF417 mendukung tingkat koreksi kesalahan dari 0 hingga 8. Tingkat yang lebih tinggi meningkatkan ketahanan dengan mengorbankan ukuran barcode.

```csharp
// Optional: increase error‑correction level for noisy environments
generator.Parameters.Barcode.Pdf417.ErrorLevel = 2;
```

## Langkah 5: Mengekspor barcode sebagai gambar PNG

Setelah tata letak diatur, render barcode ke file PNG. PNG mempertahankan kualitas loss‑less, menjadikannya ideal untuk pemrosesan atau pencetakan lebih lanjut.

```csharp
// Step 5: Save the generated barcode as a PNG image
string outputPath = @"C:\Barcodes\CustomLayout.png";
generator.Save(outputPath, BarCodeImageFormat.Png);
Console.WriteLine($"PDF417 barcode saved successfully to {outputPath}");
```

**Mengapa mengekspor sebagai PNG:** PNG mendukung transparansi dan tidak menambahkan artefak kompresi, memastikan barcode tetap tajam untuk pemindai beresolusi tinggi.

### Output yang diharapkan

Menjalankan program akan membuat `CustomLayout.png` di lokasi yang ditentukan. Membuka file tersebut menampilkan barcode PDF417 yang bersih dengan empat kolom dan sembilan baris, siap untuk dipindai.

![Create PDF417 barcode example](https://example.com/images/pdf417-sample.png "Create PDF417 barcode example")

*Gambar di atas (teks alt: *Create PDF417 barcode example*) memperlihatkan output PNG akhir.*

## File sumber lengkap

Berikut adalah aplikasi konsol lengkap yang dapat Anda salin‑tempel ke proyek baru. Ia mencakup penanganan error dan komentar yang menjelaskan setiap langkah konfigurasi.

```csharp
using System;
using Aspose.BarCode.Generation;

namespace Pdf417Demo
{
    class Program
    {
        static void Main()
        {
            try
            {
                // 1️⃣ Initialize the generator with the PDF417 symbology
                var generator = new BarcodeGenerator(
                    EncodeTypes.Pdf417,
                    "Åspóse.Barcóde©"); // Unicode text works out‑of‑the‑box

                // 2️⃣ Set the module width (X‑dimension) in millimetres
                generator.Parameters.Barcode.XDimension = 0.5f;

                // 3️⃣ Configure layout – custom columns and rows
                generator.Parameters.Barcode.Pdf417.Columns = 4; // custom columns
                generator.Parameters.Barcode.Pdf417.Rows    = 9; // custom rows

                // 4️⃣ (Optional) Increase error‑correction level for noisy scans
                generator.Parameters.Barcode.Pdf417.ErrorLevel = 2;

                // 5️⃣ Export the barcode as a PNG file
                string outputFile = @"C:\Barcodes\CustomLayout.png";
                generator.Save(outputFile, BarCodeImageFormat.Png);

                Console.WriteLine($"PDF417 barcode saved successfully to {outputFile}");
            }
            catch (Exception ex)
            {
                Console.Error.WriteLine($"Error generating PDF417 barcode: {ex.Message}");
            }
        }
    }
}
```

**Poin penting dalam contoh lengkap**

- Blok `try/catch` melaporkan kesalahan konfigurasi (misalnya, jumlah kolom yang tidak valid).  
- Semua empat kata kunci utama muncul secara alami: *create PDF417 barcode*, *custom columns*, *export PNG*, dan *C# barcode generation*.  
- Kode siap dijalankan setelah menambahkan paket NuGet `Aspose.BarCode` (`dotnet add package Aspose.BarCode`).

## Variasi umum dan kasus tepi

| Situasi                                 | Penyesuaian yang disarankan |
|----------------------------------------|------------------------------|
| **Payload data besar** ( > 1 KB )      | Hapus penetapan eksplisit `Columns`/`Rows` dan biarkan Aspose menghitung tata letak optimal secara otomatis. |
| **Diperlukan latar belakang transparan** | `generator.Parameters.Barcode.BackgroundColor = System.Drawing.Color.Transparent;` |

## Apa yang Harus Anda Pelajari Selanjutnya?


Tutorial berikut mencakup topik terkait yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber menyertakan contoh kode lengkap dengan penjelasan langkah demi langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda.

- [Create a PDF417 barcode with custom layout in C# using Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-with-custom-layout-in-c/)
- [How to create PDF417 barcode and export PNG in C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-and-export-png-in-c/)
- [Create PDF417 barcode in C# using Aspose.BarCode – step‑by‑step guide](/barcode/english/net/compact-pdf417-encoding/create-pdf417-barcode-in-c-using-aspose-barcode-step-by-step/)