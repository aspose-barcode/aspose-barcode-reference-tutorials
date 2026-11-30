---
category: general
date: 2026-11-30
description: Pelajari cara menghasilkan barcode PDF417 di C# dan mengurangi ukuran
  barcode. Tutorial langkah demi langkah ini menunjukkan cara mengatur ukuran barcode
  dan menyimpan gambar.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- generate pdf417 barcode
- how to generate barcode image
- how to reduce barcode size
- how to set barcode size
language: id
lastmod: 2026-11-30
og_description: Buat kode batang PDF417 dalam C# dengan cepat. Ikuti panduan ini untuk
  belajar cara menghasilkan gambar kode batang, mengurangi ukuran kode batang, dan
  mengatur ukuran kode batang untuk hasil optimal.
og_image_alt: generate pdf417 barcode example showing a compact PNG image
og_title: Buat kode batang PDF417 di C# – panduan langkah demi langkah lengkap
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Learn how to generate PDF417 barcode in C# and reduce barcode size.
    This step‑by‑step tutorial shows how to set barcode size and save the image.
  headline: How to generate PDF417 barcode in C# – a complete guide
  type: TechArticle
tags:
- barcode
- PDF417
- C#
- image generation
title: Cara menghasilkan barcode PDF417 di C# – panduan lengkap
url: /id/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-a-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cara menghasilkan barcode PDF417 di C# – panduan lengkap

Jika Anda perlu **menghasilkan barcode PDF417** untuk tiket seluler, kartu identitas, atau label inventaris, tutorial ini menunjukkan secara tepat cara melakukannya. Anda akan melihat cara menghasilkan gambar barcode, memperkecil ukurannya, dan mengatur dimensi barcode secara tepat dengan hanya beberapa baris kode C#.

Pada bagian‑bagian berikut Anda akan mempelajari cara mengonfigurasi generator barcode, menyesuaikan dimensi modul, memilih jumlah kolom, mengaktifkan mode kompak, dan akhirnya menyimpan hasilnya sebagai file PNG. Tidak diperlukan alat eksternal—hanya pustaka Aspose.BarCode untuk .NET (atau API kompatibel lainnya) dan lingkungan pengembangan .NET.

---

## Apa yang Anda perlukan

Sebelum memulai, pastikan Anda memiliki:

* .NET 6.0 atau yang lebih baru (kode ini bekerja dengan .NET Core dan .NET Framework)
* Referensi ke paket NuGet **Aspose.BarCode untuk .NET** (`Aspose.BarCode`)
* Familiaritas dasar dengan sintaks C# dan Visual Studio (atau IDE pilihan Anda)

Prasyarat ini memastikan kode dapat dikompilasi tanpa konfigurasi tambahan.

---

## Menghasilkan barcode PDF417 dengan C# (langkah utama)

Langkah pertama adalah membuat instance `BarcodeGenerator` dan menentukan tipe `EncodeTypes.Pdf417`. Ini memberi tahu pustaka simbol apa yang akan digunakan.

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Step 1: Create a PDF417 barcode generator with the desired text
        BarcodeGenerator barcodeGenerator = new BarcodeGenerator(
            EncodeTypes.Pdf417,               // PDF417 symbology
            "Åspóse.Barcóde©");               // Data to encode (Unicode supported)

        // The rest of the configuration is handled in the next sections
    }
}
```

*Mengapa ini penting*: Menginstansiasi generator dengan `EncodeTypes.Pdf417` secara otomatis memilih aturan enkoding yang tepat untuk PDF417, yang merupakan barcode linear berlapis yang dapat menyimpan sejumlah besar data.

---

## Cara mengatur ukuran barcode – menyesuaikan dimensi modul

Ukuran visual sebuah barcode ditentukan oleh **dimensi modul (X)**, yang mendefinisikan lebar elemen terkecil. Anda dapat mengontrolnya dalam piksel:

```csharp
// Step 2: Define the module (X) dimension in pixels
barcodeGenerator.Parameters.Barcode.XDimension.Pixels = 2;
```

Menetapkan `XDimension.Pixels` ke **2** menghasilkan barcode yang kompak namun tetap terbaca. Nilai yang lebih besar meningkatkan lebar keseluruhan, sementara nilai yang lebih kecil membuat barcode lebih rapat. Sesuaikan nilai ini agar cocok dengan DPI printer atau resolusi layar.

---

## Cara menghasilkan gambar barcode – memilih kolom dan format

PDF417 memungkinkan Anda menentukan jumlah kolom, yang memengaruhi keseimbangan tinggi dan lebar barcode. Lebih sedikit kolom menghasilkan barcode yang lebih tinggi; lebih banyak kolom membuatnya lebih lebar.

```csharp
// Step 3: Set the number of columns for the PDF417 code
barcodeGenerator.Parameters.Barcode.Pdf417.Columns = 3;
```

Setelah mengonfigurasi kolom, Anda dapat menghasilkan gambar dalam format apa pun yang didukung (PNG, JPEG, BMP, dll.). PNG bersifat loss‑less dan bekerja dengan baik untuk kebanyakan skenario UI.

---

## Cara memperkecil ukuran barcode – mengaktifkan mode kompak

Ketika Anda membutuhkan jejak yang lebih kecil, aktifkan **mode kompak** dengan memotong barcode. Ini menghapus padding yang tidak diperlukan dan mengurangi ukuran gambar akhir tanpa mengorbankan integritas data.

```csharp
// Step 4: Enable compact mode by truncating the barcode (reduces size)
barcodeGenerator.Parameters.Barcode.Pdf417.Truncate = true;
```

*Tip*: Mode kompak sangat berguna untuk aplikasi seluler di mana ruang layar terbatas.

---

## Menyimpan barcode yang dihasilkan – langkah akhir

Akhirnya, tulis barcode ke sebuah file. Metode `Save` menerima jalur file dan enum format gambar.

```csharp
// Step 5: Save the generated barcode as a PNG image
string outputPath = @"C:\Barcodes\CompactPdf417.png";
barcodeGenerator.Save(outputPath, BarCodeImageFormat.Png);
```

Saat Anda menjalankan program, `CompactPdf417.png` akan berisi barcode PDF417 yang tajam dan menghormati pengaturan ukuran yang Anda definisikan.

---

## Contoh lengkap yang dapat dijalankan

Menggabungkan semua bagian menghasilkan program mandiri yang dapat Anda salin, tempel, dan jalankan:

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Create the generator with the desired text
        BarcodeGenerator barcodeGenerator = new BarcodeGenerator(
            EncodeTypes.Pdf417,
            "Åspóse.Barcóde©");

        // Set module size (how to set barcode size)
        barcodeGenerator.Parameters.Barcode.XDimension.Pixels = 2;

        // Choose column count (affects overall dimensions)
        barcodeGenerator.Parameters.Barcode.Pdf417.Columns = 3;

        // Reduce visual footprint (how to reduce barcode size)
        barcodeGenerator.Parameters.Barcode.Pdf417.Truncate = true;

        // Save as PNG (how to generate barcode image)
        string outputPath = @"C:\Barcodes\CompactPdf417.png";
        barcodeGenerator.Save(outputPath, BarCodeImageFormat.Png);

        Console.WriteLine($"Barcode saved to {outputPath}");
    }
}
```

**Output yang diharapkan**: Konsol mencetak jalur file, dan gambar PNG menampilkan barcode PDF417 kompak yang mengenkode string `"Åspóse.Barcóde©"`.

---

## Pertanyaan umum dan penanganan kasus tepi

| Pertanyaan | Jawaban |
|------------|---------|
| *Bagaimana jika data berisi lebih banyak karakter daripada satu simbol PDF417 dapat menampung?* | PDF417 secara otomatis membagi data menjadi beberapa baris. Anda dapat meningkatkan `Columns` atau membiarkan pustaka menangani overflow baris. |
| *Bisakah saya mengubah tingkat koreksi kesalahan?* | Ya. Gunakan `barcodeGenerator.Parameters.Barcode.Pdf417.ErrorLevel = Pdf417ErrorLevel.Level3;` (Level0–Level8). Tingkat yang lebih tinggi meningkatkan redundansi tetapi juga ukuran. |
| *Bagaimana cara menghasilkan barcode dengan latar belakang transparan?* | Set `barcodeGenerator.Parameters.Barcode.BackgroundColor = System.Drawing.Color.Transparent;` sebelum memanggil `Save`. |
| *Apakah Unicode didukung?* | Tentu saja. Contoh ini menggunakan karakter seperti `Å` dan `©`. Pustaka mengenkodenya menggunakan UTF‑8 secara internal. |
| *Bagaimana jika saya membutuhkan JPEG alih-alih PNG?* | Ganti `BarCodeImageFormat.Png` dengan `BarCodeImageFormat.Jpeg`. Sesuaikan kualitas melalui `barcodeGenerator.Parameters.Image.JpegQuality`. |

Jawaban‑jawaban ini mengantisipasi skenario “bagaimana jika” yang sering dihadapi pengembang saat bekerja dengan pembuatan barcode.

---

## Praktik terbaik dan tip kinerja

* **Gunakan kembali generator** jika Anda perlu membuat banyak barcode dalam sebuah loop—hanya ubah properti `CodeText` alih‑alih membuat objek baru.
* **Cache nilai XDimension** saat menghasilkan barcode untuk DPI printer yang sama guna menghindari perhitungan ulang ukuran.
* **Validasi data input** sebelum enkoding; PDF417 akan melempar pengecualian untuk string null atau kosong.
* **Dispose objek** setelah selesai (misalnya, bungkus generator dalam blok `using`) untuk membebaskan sumber daya native dengan cepat.

---

## Langkah selanjutnya

Sekarang Anda sudah tahu **cara menghasilkan gambar barcode**, **cara memperkecil ukuran barcode**, dan **cara mengatur ukuran barcode**, Anda dapat menjelajahi topik terkait:

* **Menyematkan barcode ke dalam PDF** – gunakan Aspose.PDF untuk menempatkan PNG langsung pada halaman dokumen.
* **Membaca barcode PDF417** – integrasikan `BarcodeReader` dari Aspose.BarCode untuk mendekode gambar yang baru saja Anda buat.
* **Pembuatan barcode dinamis di ASP.NET Core** – kembalikan PNG sebagai respons HTTP untuk rendering secara real‑time.

Setiap ekstensi ini dibangun di atas konsep yang dibahas dalam panduan ini dan memperluas kegunaan alur kerja barcode Anda.

---

## Kesimpulan

Anda kini memiliki metode lengkap dan siap produksi untuk **menghasilkan barcode PDF417** di C#. Dengan mengonfigurasi dimensi modul, jumlah kolom, dan mode kompak Anda mengontrol **cara mengatur ukuran barcode** dan **cara memperkecil ukuran barcode**, sementara pemanggilan `Save` menunjukkan **cara menghasilkan gambar barcode** dalam format PNG. Bereksperimenlah dengan berbagai pengaturan, integrasikan kode ke dalam layanan Anda, dan nikmati pembuatan barcode yang handal tanpa alat eksternal.


## Apa yang Harus Anda Pelajari Selanjutnya?


Tutorial berikut mencakup topik yang berhubungan erat dan membangun di atas teknik yang ditunjukkan dalam panduan ini. Setiap sumber menyertakan contoh kode lengkap yang berfungsi dengan penjelasan langkah‑demi‑langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda.

- [How to generate PDF417 barcode in C# and set barcode size](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-and-set-barcode-size/)
- [How to generate PDF417 barcode in C# – step‑by‑step guide](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-step-by-step-guide/)
- [How to generate micro PDF417 barcode in C# – step‑by‑step guide](/barcode/english/net/compact-pdf417-encoding/how-to-generate-micro-pdf417-barcode-in-c-step-by-step-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}