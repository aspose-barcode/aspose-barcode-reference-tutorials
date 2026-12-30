---
category: general
date: 2026-12-30
description: Pelajari cara membuat barcode dengan checksum di C# dengan menghasilkan
  barcode Macro PDF417 yang mencakup metadata tingkat file dan checksum CCITT‑16.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create barcode with checksum
- macro PDF417 barcode
- Aspose.BarCode C#
- barcode metadata in C#
- barcode checksum example
language: id
lastmod: 2026-12-30
og_description: Buat barcode dengan checksum di C# menggunakan Aspose.BarCode. Tutorial
  ini menunjukkan cara mengonfigurasi barcode Macro PDF417, mengatur metadata, dan
  menambahkan checksum CCITT‑16.
og_image_alt: Macro PDF417 barcode generated in C# that includes a CCITT‑16 checksum
og_title: Buat barcode dengan checksum di C# – panduan langkah demi langkah
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Learn how to create barcode with checksum in C# by generating a Macro
    PDF417 barcode that includes file‑level metadata and a CCITT‑16 checksum.
  headline: How to create barcode with checksum using Aspose.BarCode for C#
  type: TechArticle
tags:
- barcode
- C#
- Aspose
title: Cara membuat barcode dengan checksum menggunakan Aspose.BarCode untuk C#
url: /id/net/compact-pdf417-encoding/how-to-create-barcode-with-checksum-using-aspose-barcode-for/
---

# Cara membuat barcode dengan checksum menggunakan Aspose.BarCode untuk C#

Jika Anda perlu **membuat barcode dengan checksum** dalam aplikasi .NET, panduan ini akan memandu Anda melalui proses lengkap. Anda akan menghasilkan barcode Macro PDF417, menambahkan metadata tingkat file, dan menyematkan checksum CCITT‑16 — semuanya dengan Aspose.BarCode untuk C#.

Membuat barcode yang berisi checksum menjamin integritas data saat kode dipindai oleh sistem hilir. Tutorial ini mencakup semua hal mulai dari penyiapan proyek hingga gambar PNG akhir, sehingga Anda dapat menyalin kode langsung ke proyek Anda.

## Apa yang akan Anda pelajari

* Cara menginstal dan mereferensikan pustaka Aspose.BarCode.  
* Cara mengonfigurasi **Macro PDF417 barcode** dengan teks khusus.  
* Cara mengatur tampilan barcode, seperti lebar modul dan jumlah kolom.  
* Cara menambahkan metadata tingkat file (file ID, segment ID, nama file, dll.).  
* Cara menyematkan **barcode checksum** menggunakan algoritma CCITT‑16.  
* Cara menyimpan barcode sebagai gambar PNG.

## Prasyarat

* .NET 6.0 atau lebih baru (kode juga berfungsi dengan .NET Framework 4.6+).  
* Visual Studio 2022 (atau IDE apa pun yang mendukung C#).  
* Lisensi NuGet aktif untuk **Aspose.BarCode** atau kunci evaluasi gratis.  
* Pemahaman dasar tentang sintaks C#.

## Langkah 1: Instal Aspose.BarCode melalui NuGet

Buka Package Manager Console dan jalankan:

```powershell
Install-Package Aspose.BarCode
```

Paket ini menambahkan namespace `Aspose.BarCode.Generation`, yang berisi kelas `BarcodeGenerator` yang digunakan sepanjang tutorial ini.

## Langkah 2: Buat generator barcode untuk Macro PDF417

Blok kode pertama membuat instance `BarcodeGenerator` yang menghasilkan **Macro PDF417 barcode**. Enum `EncodeTypes.MacroPdf417` memberi tahu pustaka simbol apa yang akan digunakan, dan argumen kedua menyediakan teks yang dapat dibaca manusia.

```csharp
using Aspose.BarCode.Generation;
using System;

class Program
{
    static void Main()
    {
        // Step 2: Create a barcode generator for Macro PDF417 with the desired text
        using (BarcodeGenerator barcodeGenerator =
               new BarcodeGenerator(EncodeTypes.MacroPdf417, "Åspóse.Barcóde©"))
        {
            // Subsequent steps are performed inside this using block
```

**Mengapa ini penting:** Menginisialisasi generator di dalam pernyataan `using` menjamin bahwa sumber daya tak terkelola (seperti buffer gambar) dilepaskan secara otomatis.

## Langkah 3: Atur tampilan dasar barcode

Menyesuaikan lebar modul (`XDimension`) dan jumlah kolom menentukan ukuran keseluruhan dan kepadatan barcode. Pengaturan ini penting ketika barcode harus muat pada ukuran label tertentu.

```csharp
            // Step 3: Set the basic barcode appearance
            barcodeGenerator.Parameters.Barcode.XDimension.Pixels = 2;   // module width
            barcodeGenerator.Parameters.Barcode.Pdf417.Columns = 5;    // number of columns
```

**Mengapa ini penting:** `XDimension` yang lebih kecil menghasilkan barcode yang lebih kompak, sementara lebih banyak kolom meningkatkan ruang horizontal yang dibutuhkan. Pilih nilai yang sesuai dengan perangkat keras pencetakan Anda.

## Langkah 4: Definisikan metadata tingkat file Macro PDF417

Macro PDF417 memungkinkan Anda membagi kumpulan data besar menjadi beberapa simbol barcode. bidang metadata (FileId, SegmentId, dll.) memungkinkan pemindai merekonstruksi file asli.

```csharp
            // Step 4: Define Macro PDF417 file‑level metadata
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417FileId = 12345678;
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417SegmentId = 12;
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417SegmentsCount = 20;
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417FileName = "file01";
```

**Mengapa ini penting:** Tanpa metadata yang tepat, pemindai tidak dapat menentukan urutan simbol yang tersegmentasi, yang dapat menyebabkan kehilangan data.

## Langkah 5: Tambahkan checksum dan informasi makro tambahan

Checksum memvalidasi integritas data yang dikodekan. Untuk Macro PDF417 algoritma default adalah CCITT‑16, yang dapat Anda atur secara eksplisit melalui properti `MacroPdf417Checksum`.

```csharp
            // Step 5: Add additional macro information (checksum, size, timestamp, etc.)
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417Checksum = 1234; // CCITT‑16 example
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417FileSize = 400_000; // bytes
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417TimeStamp = new DateTime(2019, 11, 1);
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417Addressee = "street";
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417Sender = "aspose";
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417Terminator = Pdf417MacroTerminator.Set;
```

**Mengapa ini penting:** Checksum (`MacroPdf417Checksum`) memungkinkan pemindai mendeteksi kesalahan transmisi. Bidang lain (ukuran file, timestamp, pengirim, dll.) bersifat opsional tetapi sering diperlukan dalam sistem logistik atau manajemen dokumen.

## Langkah 6: Simpan barcode sebagai gambar PNG

Akhirnya, ekspor barcode yang dihasilkan ke file PNG. Anda dapat mengubah format menjadi JPEG, BMP, atau TIFF dengan mengganti `BarCodeImageFormat.Png`.

```csharp
            // Step 6: Save the generated barcode as a PNG image
            barcodeGenerator.Save("ExtPDF417Meta.png", BarCodeImageFormat.Png);
        } // End of using block – resources are released here
    }
}
```

### Output yang Diharapkan


## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik yang sangat terkait yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber daya menyertakan contoh kode lengkap yang berfungsi dengan penjelasan langkah demi langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda sendiri.

- [Cara membuat macro PDF417 barcode di C# menggunakan Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-create-macro-pdf417-barcode-in-c-using-aspose-barcode/)
- [Cara membuat gambar barcode PDF417 di C# dengan opsi Macro PDF417](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-image-in-c-with-macro-pdf417-op/)
- [Cara Membuat Barcode PDF417 dengan Aspose – Panduan Lengkap Langkah‑per‑Langkah](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-with-aspose-complete-step-by-st/)