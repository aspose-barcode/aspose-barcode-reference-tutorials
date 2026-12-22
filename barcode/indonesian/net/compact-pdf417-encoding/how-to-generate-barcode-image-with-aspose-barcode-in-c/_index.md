---
category: general
date: 2026-12-22
description: Cara menghasilkan gambar barcode menggunakan Aspose.BarCode untuk .NET.
  Pelajari cara membuat barcode PDF417 dengan bidang MacroPdf417 dan menyimpannya
  sebagai PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to generate barcode image
- how to create pdf417 barcode
- Aspose.BarCode C#
- MacroPdf417 example
- barcode image PNG
language: id
lastmod: 2026-12-22
og_description: Cara menghasilkan gambar barcode dan membuat PNG MacroPdf417 menggunakan
  Aspose.BarCode untuk .NET. Ikuti tutorial lengkap langkah demi langkah ini.
og_image_alt: Screenshot of a generated MacroPdf417 barcode image produced by Aspose.BarCode
  in C#
og_title: Cara menghasilkan gambar barcode dengan Aspose.BarCode – Panduan C#
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: How to generate barcode image using Aspose.BarCode for .NET. Learn
    to create a PDF417 barcode with MacroPdf417 fields and save it as PNG.
  headline: How to generate barcode image with Aspose.BarCode in C#
  type: TechArticle
tags:
- barcode
- C#
- Aspose
- PDF417
title: Cara menghasilkan gambar barcode dengan Aspose.BarCode di C#
url: /id/net/compact-pdf417-encoding/how-to-generate-barcode-image-with-aspose-barcode-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cara menghasilkan gambar barcode dengan Aspose.BarCode di C#

Jika Anda perlu **cara menghasilkan gambar barcode** untuk alur kerja otomatisasi dokumen, panduan ini menunjukkan langkah‑langkah yang tepat. Anda juga akan mempelajari **cara membuat data barcode pdf417** yang mematuhi spesifikasi MacroPdf417, semuanya dengan satu program C# yang berdiri sendiri.

Menghasilkan gambar barcode adalah kebutuhan umum saat Anda membuat label pengiriman, sistem inventaris, atau dokumen aman. Pada akhir tutorial ini Anda akan memiliki aplikasi konsol yang dapat dijalankan dan menghasilkan file PNG yang berisi simbol MacroPdf417 yang telah dikonfigurasi sepenuhnya.

## Prerequisites

Sebelum memulai, pastikan Anda memiliki:

* .NET 6.0 SDK atau yang lebih baru terpasang  
* Visual Studio 2022 (atau IDE apa pun yang mendukung .NET)  
* Lisensi aktif untuk **Aspose.BarCode for .NET** (versi percobaan gratis cukup untuk pengembangan)

Tambahkan paket NuGet Aspose.BarCode ke proyek Anda:

```bash
dotnet add package Aspose.BarCode
```

Paket ini menyediakan kelas `BarcodeGenerator` yang digunakan sepanjang tutorial ini.

## Overview of MacroPdf417

MacroPdf417 adalah ekstensi dari barcode PDF417 2‑D standar. Ia memungkinkan Anda membagi muatan data yang besar ke beberapa simbol barcode dan kemudian menyusunnya kembali nanti. bidang makro yang Anda atur—file ID, segment ID, total segment count, dll.—memungkinkan pemindai mengenali hubungan antar simbol.

Aspose.BarCode mengekspos bidang‑bidang ini melalui grup properti `Parameters.Barcode.Pdf417`, sehingga Anda hanya perlu menetapkan nilai; perpustakaan akan menangani proses enkoding dan perhitungan checksum.

## Step 1: How to generate barcode image – create the generator

Langkah pertama adalah membuat instance `BarcodeGenerator` untuk simbol **MacroPdf417** dan menyediakan teks yang ingin Anda enkode. Teks tersebut dapat berisi karakter Unicode, yang didukung secara native oleh perpustakaan.

```csharp
using Aspose.BarCode.Generation;
using Aspose.BarCode;

// Create a generator for MacroPdf417 with Unicode text
using (BarcodeGenerator generator = new BarcodeGenerator(EncodeTypes.MacroPdf417, "Åspóse.Barcóde©"))
{
    // The generator is now ready for further configuration
```

> **Why this matters:** Menginstansiasi generator dengan `EncodeTypes` yang tepat memberi tahu mesin untuk memperlakukan data sebagai simbol MacroPdf417. String Unicode menunjukkan bahwa perpustakaan dapat menangani karakter non‑ASCII tanpa langkah tambahan.

## Step 2: How to generate barcode image – define basic appearance

Barcode yang dapat dibaca memerlukan ukuran modul dan jumlah kolom yang tepat. Properti `XDimension` mengontrol lebar satu modul (garis atau ruang terkecil). Menyesuaikan `Columns` memengaruhi bentuk keseluruhan dan kapasitas data.

```csharp
    // Define basic appearance
    generator.Parameters.Barcode.XDimension = 2.0;   // width of a single module in points
    generator.Parameters.Barcode.Pdf417.Columns = 5; // number of columns in the symbol
```

> **Pro tip:** `XDimension` sebesar 2 point bekerja baik untuk PNG yang ditampilkan di layar. Tingkatkan nilai tersebut untuk output cetak resolusi tinggi.

## Step 3: How to create pdf417 barcode – set MacroPdf417 specific fields

MacroPdf417 memerlukan beberapa bidang tambahan. Bidang‑bidang ini opsional pada PDF417 biasa tetapi wajib untuk simbol yang di‑macro‑kan ketika Anda berniat membagi data ke beberapa barcode.

```csharp
    // MacroPdf417 fields
    generator.Parameters.Barcode.Pdf417.MacroPdf417FileID = 12345678;               // unique file identifier
    generator.Parameters.Barcode.Pdf417.MacroPdf417SegmentID = 12;                  // this segment's index (0‑based)
    generator.Parameters.Barcode.Pdf417.MacroPdf417SegmentsCount = 20;             // total number of segments
    generator.Parameters.Barcode.Pdf417.MacroPdf417FileName = "file01";             // logical file name
    generator.Parameters.Barcode.Pdf417.MacroPdf417Checksum = 1234;                // optional CCITT‑16 checksum
    generator.Parameters.Barcode.Pdf417.MacroPdf417FileSize = 400_000;              // file size in bytes
    generator.Parameters.Barcode.Pdf417.MacroPdf417TimeStamp = new DateTime(2019, 11, 1);
    generator.Parameters.Barcode.Pdf417.MacroPdf417Addressee = "street";
    generator.Parameters.Barcode.Pdf417.MacroPdf417Sender = "aspose";
    generator.Parameters.Barcode.Pdf417.MacroPdf417Terminator = Pdf417MacroTerminator.Set;
```

> **Why each field is important:**  
> * `MacroPdf417FileID` secara unik mengidentifikasi seluruh set data di semua segmen.  
> * `MacroPdf417SegmentID` memberi tahu decoder bagian mana dari urutan yang diwakili simbol ini.  
> * `MacroPdf417SegmentsCount` memberi tahu pemindai kapan semua segmen telah terkumpul.  
> * `MacroPdf417Checksum` menambahkan kemampuan deteksi kesalahan, sangat berguna untuk file berukuran besar.

Jika Anda menghilangkan salah satu bidang ini, barcode yang dihasilkan tetap akan menjadi PDF417 yang valid, tetapi tidak akan dikenali sebagai simbol makro oleh pembaca yang mendukung.

## Step 4: How to generate barcode image – save the PNG file

Akhirnya, tuliskan barcode ke file gambar. Aspose.BarCode mendukung PNG, JPEG, BMP, GIF, dan TIFF. PNG bersifat lossless dan ideal untuk pemrosesan lebih lanjut.

```csharp
    // Save the barcode as PNG
    generator.Save("MacroPdf417.png", BarCodeImageFormat.Png);
}
```

File yang dihasilkan, **MacroPdf417.png**, berisi simbol MacroPdf417 yang jelas dan kontras tinggi, siap untuk dicetak atau disisipkan ke dalam PDF.

## Full, runnable example

Salin kode di bawah ini ke proyek konsol baru (`dotnet new console`) dan jalankan. Program akan membuat PNG di folder output proyek.



## What Should You Learn Next?

Tutorial berikut mencakup topik terkait yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber menyertakan contoh kode lengkap yang berfungsi dengan penjelasan langkah‑demi‑langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda sendiri.

- [Cara menghasilkan gambar barcode PDF417 dengan Aspose.BarCode di .NET](/barcode/english/net/compact-pdf417-encoding/how-to-create-barcode-image-with-aspose-barcode-pdf417/)
- [Cara menghasilkan gambar barcode dengan MacroPdf417 di C#](/barcode/english/net/compact-pdf417-encoding/how-to-generate-barcode-image-with-macropdf417-in-c/)
- [Cara membuat barcode micro pdf417 dan menghasilkan PNG di C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-and-generate-png-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}