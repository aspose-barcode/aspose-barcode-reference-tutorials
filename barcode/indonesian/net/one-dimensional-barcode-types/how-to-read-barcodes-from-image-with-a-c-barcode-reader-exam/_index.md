---
category: general
date: 2026-12-22
description: Pelajari cara membaca kode batang dari gambar di C# menggunakan contoh
  pembaca kode batang lengkap yang menangani bidang Macro PDF417.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- read barcodes from image
- c# barcode reader example
- macro pdf417 decoding
- barcode processing C#
- Aspose.BarCode tutorial
language: id
lastmod: 2026-12-22
og_description: Baca kode batang dari gambar dengan C# menggunakan contoh pembaca
  kode batang lengkap. Ikuti panduan langkah demi langkah untuk mendekode Macro PDF417
  dan mengakses bidang tambahan.
og_image_alt: Screenshot showing C# console output after reading barcodes from an
  image
og_title: Baca kode batang dari gambar di C# – contoh lengkap pembaca kode batang
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Learn how to read barcodes from image in C# using a complete barcode
    reader example that handles Macro PDF417 fields.
  headline: How to read barcodes from image with a C# barcode reader example
  type: TechArticle
tags:
- barcode
- C#
- image processing
title: Cara membaca barcode dari gambar dengan contoh pembaca barcode C#
url: /id/net/one-dimensional-barcode-types/how-to-read-barcodes-from-image-with-a-c-barcode-reader-exam/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cara membaca barcode dari gambar dengan contoh pembaca barcode C# 

Jika Anda perlu **membaca barcode dari gambar** dalam aplikasi .NET, panduan ini menunjukkan contoh pembaca barcode C# yang siap dijalankan. Pada akhir tutorial Anda akan memiliki program konsol yang mendekode barcode Macro PDF417, mencetak data dasar, dan mengekstrak bidang Macro PDF417 yang diperluas.

Membaca barcode dari gambar adalah kebutuhan umum untuk sistem inventaris, digitalisasi dokumen, dan aplikasi pemindaian seluler. Pendekatan yang ditunjukkan di sini bekerja dengan file gambar apa pun yang didukung oleh pustaka barcode dan dapat disesuaikan untuk simbol barcode lainnya.

## Prasyarat

Sebelum Anda memulai, pastikan Anda memiliki:

* .NET 6 SDK atau yang lebih baru terpasang (kode juga dapat dikompilasi dengan .NET Framework 4.7.2+)
* Lingkungan pengembangan C# seperti Visual Studio 2022, Visual Studio Code, atau Rider
* Paket NuGet **Aspose.BarCode for .NET** (menyediakan kelas `BarCodeReader`, `DecodeType`, dan `BarCodeResult`)
* File gambar yang berisi barcode Macro PDF417 (misalnya, `MacroPdf417.png`)

Tambahkan pustaka ke proyek Anda dengan perintah berikut:

```bash
dotnet add package Aspose.BarCode
```

## Membaca barcode dari gambar – menyiapkan pembaca

Buat proyek konsol baru dan referensikan pustaka barcode.

```bash
dotnet new console -n BarcodeReaderDemo
cd BarcodeReaderDemo
dotnet add package Aspose.BarCode
```

Buka `Program.cs` dan tambahkan direktif `using` yang diperlukan:

```csharp
using System;
using Aspose.BarCode.BarCodeRecognition;
```

Namespace ini mengekspos kelas `BarCodeReader`, `DecodeType`, dan result yang akan Anda gunakan.

## Langkah 1: Inisialisasi pembaca barcode C# untuk gambar Macro PDF417

Buat instance `BarCodeReader` yang menunjuk ke file gambar dan memberi tahu pustaka simbol mana yang harus dicari.

```csharp
// Path to the image that contains the Macro PDF417 barcode
const string imagePath = @"YOUR_DIRECTORY\MacroPdf417.png";

// Create a barcode reader configured for Macro PDF417
using (BarCodeReader macroReader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
{
    // The reader is ready – proceed to decode the image
}
```

*Mengapa ini penting*: Menentukan `DecodeType.MacroPdf417` membatasi pemindaian ke format Macro PDF417, yang meningkatkan kinerja dan menghindari hasil positif palsu dari tipe barcode lain.

## Langkah 2: Dekode semua barcode yang ada dalam gambar

Sebuah gambar tunggal dapat berisi beberapa simbol Macro PDF417. Iterasi melalui koleksi yang dikembalikan oleh `ReadBarCodes()` untuk menangani masing‑masing.

```csharp
// Decode every barcode found in the image
foreach (BarCodeResult barcode in macroReader.ReadBarCodes())
{
    // Process each barcode instance
}
```

`ReadBarCodes()` mengembalikan `IEnumerable<BarCodeResult>` yang dapat Anda iterasi dengan aman di dalam blok `using`.

## Langkah 3: Tampilkan informasi barcode dasar

Di dalam loop, cetak bidang yang paling umum: nama tipe dan teks yang telah didekode.

```csharp
Console.WriteLine($"CodeType: {barcode.CodeTypeName}");
Console.WriteLine($"CodeText: {barcode.CodeText}");
```

`CodeTypeName` memberi tahu Anda simbol yang tepat (misalnya, “MacroPdf417”), sedangkan `CodeText` berisi data mentah yang dikodekan dalam barcode.

## Langkah 4: Akses bidang tambahan khusus Macro PDF417

Macro PDF417 menambahkan metadata yang membantu merekonstruksi dokumen multi‑segmen. Aspose.BarCode SDK mengekspos bidang‑bidang ini melalui properti `Extended.Pdf417`.

```csharp
Console.WriteLine($"MacroPdf417FileID: {barcode.Extended.Pdf417.MacroPdf417FileID}");
Console.WriteLine($"MacroPdf417SegmentID: {barcode.Extended.Pdf417.MacroPdf417SegmentID}");
Console.WriteLine($"MacroPdf417SegmentCount: {barcode.Extended.Pdf417.MacroPdf417SegmentCount}");
Console.WriteLine($"MacroPdf417FileName: {barcode.Extended.Pdf417.MacroPdf417FileName}");
```

*Mengapa bidang‑bidang ini berguna*  

* **MacroPdf417FileID** secara unik mengidentifikasi file logis di seluruh segmen.  
* **MacroPdf417SegmentID** menunjukkan nomor urutan segmen saat ini.  
* **MacroPdf417SegmentCount** mengungkapkan berapa banyak segmen yang termasuk dalam file.  
* **MacroPdf417FileName** menyimpan nama file asli, yang dapat digunakan untuk rekonstruksi.

## Contoh lengkap yang dapat dijalankan

Berikut adalah file `Program.cs` lengkap yang menggabungkan semua langkah. Ganti `YOUR_DIRECTORY` dengan jalur sebenarnya ke gambar Anda.



Tutorial berikut mencakup topik yang terkait erat yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber menyertakan contoh kode lengkap yang berfungsi dengan penjelasan langkah demi langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda sendiri.

- [tutorial pembaca barcode c# – membaca barcode Macro PDF417 langkah demi langkah menggunakan GroupDocs.Barcode](/barcode/english/net/compact-pdf417-encoding/c-barcode-reader-tutorial-read-macro-pdf417-barcodes-step-by/)
- [Cara membaca barcode macro PDF417 di C# dengan Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-read-macro-pdf417-barcode-in-c-with-aspose-barcode/)
- [Cara mendekode barcode PDF417 di C# dan membaca gambar barcode C#](/barcode/english/net/compact-pdf417-encoding/how-to-decode-pdf417-barcodes-in-c-and-read-barcode-image-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}