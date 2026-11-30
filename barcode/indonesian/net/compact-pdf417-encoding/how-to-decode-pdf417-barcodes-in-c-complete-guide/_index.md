---
category: general
date: 2026-11-30
description: Pelajari cara mendekode barcode PDF417 di C# dengan Aspose.BarCode. Panduan
  langkah demi langkah ini juga menunjukkan cara membaca gambar barcode dan membaca
  banyak barcode secara efisien.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to decode pdf417
- how to read barcode
- read multiple barcodes
language: id
lastmod: 2026-11-30
og_description: Cara mendekode barcode PDF417 di C# menggunakan Aspose.BarCode. Ikuti
  panduan ini untuk belajar cara membaca gambar barcode dan membaca beberapa barcode
  dalam satu langkah.
og_image_alt: Screenshot showing how to decode PDF417 barcodes in C#
og_title: Cara mendekode barcode PDF417 di C# – panduan cepat dan lengkap
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Learn how to decode PDF417 barcodes in C# with Aspose.BarCode. This
    step‑by‑step guide also shows how to read barcode images and read multiple barcodes
    efficiently.
  headline: How to decode PDF417 barcodes in C# – complete guide
  type: TechArticle
- description: Learn how to decode PDF417 barcodes in C# with Aspose.BarCode. This
    step‑by‑step guide also shows how to read barcode images and read multiple barcodes
    efficiently.
  name: How to decode PDF417 barcodes in C# – complete guide
  steps:
  - name: Create a `BarCodeReader` for a Macro PDF417 image
    text: '```csharp using Aspose.BarCode; using Aspose.BarCode.ReadEngine;'
  - name: Read all barcodes found in the image
    text: Macro PDF417 can embed several segments into a single image, so you must
      iterate over the results.
  - name: Output basic information and Macro PDF417 metadata
    text: '```csharp foreach (BarCodeResult barcodeResult in barcodeReader.ReadBarCodes())
      { Console.WriteLine($"CodeType: {barcodeResult.CodeTypeName}"); Console.WriteLine($"CodeText:
      {barcodeResult.CodeText}");'
  - name: Handle edge cases and common pitfalls
    text: '| Situation | What to watch for | Recommended fix | |-----------|-------------------|-----------------|
      | **No barcode found** | `ReadBarCodes()` returns an empty collection. | Check
      `if (!barcodeReader.ReadBarCodes().Any())` and log a friendly message. | | **Corrupted
      segment** | Some fields (e.g.,'
  - name: Assemble the full program
    text: Below is the complete, self‑contained console application. Copy it into
      a new `.csproj` and run it; it will decode the PDF417 image and print every
      piece of metadata.
  - name: Example filter for
    text: ' ## What Should You Learn Next?


      The following tutorials cover closely related topics that build on the techniques
      demonstrated in this guide. Each resource includes complete working code examples
      with step-by-step explanations to help you master additional API features and
      explore alternative implementation approaches in your own projects.

      - [How to decode PDF417 and read multiple barcodes in C#](/barcode/english/net/compact-pdf417-encoding/read-multiple-barcodes-c-complete-guide-with-pdf417/)
      - [How to generate PDF417 barcodes in C# with Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcodes-in-c-with-aspose-barcode/)
      - [How to read macro PDF417 barcode in C# with Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-read-macro-pdf417-barcode-in-c-with-aspose-barcode/)

      {{< /blocks/products/pf/tutorial-page-section >}} {{< /blocks/products/pf/main-container
      >}} {{< /blocks/products/pf/main-wrap-class >}} {{< blocks/products/products-backtop-button
      >}}'
  type: HowTo
tags:
- barcode decoding
- PDF417
- C#
title: Cara mendekode barcode PDF417 di C# – panduan lengkap
url: /id/net/compact-pdf417-encoding/how-to-decode-pdf417-barcodes-in-c-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cara mendekode barcode PDF417 di C# – panduan lengkap

Jika Anda perlu mengetahui **cara mendekode PDF417** barcode dalam aplikasi .NET, tutorial ini memberi Anda solusi siap‑jalankan. Anda akan melihat secara tepat cara membaca gambar barcode, mengekstrak metadata Macro PDF417 yang diperluas, dan **membaca beberapa barcode** dari gambar yang sama.

Contoh ini menggunakan pustaka Aspose.BarCode .NET, yang mendukung spesifikasi PDF417 lengkap, termasuk ekstensi Macro PDF417 yang membawa informasi tingkat‑file. Pada akhir panduan ini Anda dapat menempatkan kode ke dalam proyek C# mana pun dan mulai mendekode kode PDF417 secara langsung.

## Prasyarat

Sebelum memulai, pastikan Anda memiliki:

* .NET 6.0 atau lebih baru (kode juga berfungsi dengan .NET Framework 4.7+)
* Versi terbaru dari paket NuGet **Aspose.BarCode for .NET**  
  ```bash
  dotnet add package Aspose.BarCode
  ```
* File gambar yang berisi barcode Macro PDF417 (misalnya `ExtPDF417Meta.png`)
* Familiaritas dasar dengan aplikasi konsol C#

Tidak diperlukan SDK atau alat eksternal tambahan.

## Cara mendekode barcode PDF417 – langkah‑demi‑langkah

Bagian-bagian berikut menjelaskan setiap bagian proses. Kata kunci utama muncul di judul untuk memenuhi SEO, sementara kata kunci sekunder disisipkan secara alami di seluruh teks.

### Langkah 1: Buat `BarCodeReader` untuk gambar Macro PDF417

```csharp
using Aspose.BarCode;
using Aspose.BarCode.ReadEngine;

// Specify the path to your barcode image and the decode type.
using (BarCodeReader barcodeReader = new BarCodeReader(
           "YOUR_DIRECTORY/ExtPDF417Meta.png",
           DecodeType.MacroPdf417))
{
    // The reader is now ready to scan the image.
}
```

**Mengapa langkah ini penting** – Kelas `BarCodeReader` adalah titik masuk untuk **cara membaca barcode**. Dengan memberikan `DecodeType.MacroPdf417` Anda memberi tahu mesin untuk mencari format PDF417 **dan** ekstensi Macro‑nya, yang membawa metadata tingkat‑file seperti ID segmen dan cap waktu.

### Langkah 2: Baca semua barcode yang ditemukan dalam gambar

Macro PDF417 dapat menyematkan beberapa segmen ke dalam satu gambar, sehingga Anda harus mengiterasi hasilnya.

```csharp
// Step 2: Read all barcodes found in the image
foreach (BarCodeResult barcodeResult in barcodeReader.ReadBarCodes())
{
    // Process each barcodeResult inside the loop.
}
```

**Bagaimana ini menangani “membaca beberapa barcode”** – `ReadBarCodes()` mengembalikan koleksi, bukan hanya satu hasil. Ini adalah cara yang direkomendasikan untuk **membaca beberapa barcode** ketika mereka muncul bersamaan (mis., simbol PDF417 yang ditumpuk).

### Langkah 3: Tampilkan informasi dasar dan metadata Macro PDF417

```csharp
foreach (BarCodeResult barcodeResult in barcodeReader.ReadBarCodes())
{
    Console.WriteLine($"CodeType: {barcodeResult.CodeTypeName}");
    Console.WriteLine($"CodeText: {barcodeResult.CodeText}");

    // Macro PDF417 specific fields
    Console.WriteLine($"MacroPdf417FileID: {barcodeResult.Extended.Pdf417.MacroPdf417FileID}");
    Console.WriteLine($"MacroPdf417SegmentID: {barcodeResult.Extended.Pdf417.MacroPdf417SegmentID}");
    Console.WriteLine($"MacroPdf417SegmentsCount: {barcodeResult.Extended.Pdf417.MacroPdf417SegmentsCount}");
    Console.WriteLine($"MacroPdf417FileName: {barcodeResult.Extended.Pdf417.MacroPdf417FileName}");
    Console.WriteLine($"MacroPdf417Checksum: {barcodeResult.Extended.Pdf417.MacroPdf417Checksum}");
    Console.WriteLine($"MacroPdf417FileSize: {barcodeResult.Extended.Pdf417.MacroPdf417FileSize}");
    Console.WriteLine($"MacroPdf417TimeStamp: {barcodeResult.Extended.Pdf417.MacroPdf417TimeStamp}");
    Console.WriteLine($"MacroPdf417Addressee: {barcodeResult.Extended.Pdf417.MacroPdf417Addressee}");
    Console.WriteLine($"MacroPdf417Sender: {barcodeResult.Extended.Pdf417.MacroPdf417Sender}");
    Console.WriteLine($"MacroPdf417Terminator: {barcodeResult.Extended.Pdf417.MacroPdf417Terminator}");
}
```

**Penjelasan** – Setiap `BarCodeResult` berisi bidang generik (`CodeTypeName`, `CodeText`) serta objek `Extended.Pdf417` yang menyimpan metadata Macro PDF417. Properti‑properti ini memungkinkan Anda merekonstruksi file asli yang dibagi menjadi beberapa segmen PDF417.

#### Output konsol yang diharapkan

```
CodeType: MacroPdf417
CodeText: https://example.com/document.pdf
MacroPdf417FileID: 12345
MacroPdf417SegmentID: 1
MacroPdf417SegmentsCount: 3
MacroPdf417FileName: document.pdf
MacroPdf417Checksum: 0x1A2B
MacroPdf417FileSize: 254321
MacroPdf417TimeStamp: 2023-04-01T12:34:56Z
MacroPdf417Addressee: John Doe
MacroPdf417Sender: Acme Corp
MacroPdf417Terminator: True
```

Jika gambar berisi tiga segmen, loop akan mencetak tiga blok serupa, masing‑masing dengan `MacroPdf417SegmentID` yang berbeda.

### Langkah 4: Tangani kasus tepi dan jebakan umum

| Situation | What to watch for | Recommended fix |
|-----------|-------------------|-----------------|
| **Tidak ada barcode ditemukan** | `ReadBarCodes()` mengembalikan koleksi kosong. | Periksa `if (!barcodeReader.ReadBarCodes().Any())` dan catat pesan yang ramah. |
| **Segmen rusak** | Beberapa bidang (mis., `MacroPdf417Checksum`) mungkin `null`. | Lindungi setiap properti dengan operator null‑coalescing (`?? "N/A"`). |
| **Gambar besar** | Proses dekoding dapat lebih lambat pada PNG beresolusi tinggi. | Ubah ukuran gambar menjadi lebar maksimum 1500 px sebelum diberikan ke pembaca. |
| **Berbagai jenis barcode** | Gambar mungkin juga berisi kode QR. | Inisialisasi pembaca dengan `DecodeType.AllSupported` dan saring hasil berdasarkan `CodeTypeName`. |

Tips ini meningkatkan keandalan saat Anda mengimplementasikan logika **cara membaca barcode** dalam sistem produksi.

### Langkah 5: Susun program lengkap

Berikut adalah aplikasi konsol lengkap yang berdiri sendiri. Salin ke dalam proyek `.csproj` baru dan jalankan; aplikasi ini akan mendekode gambar PDF417 dan mencetak setiap potongan metadata.

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.ReadEngine;

class Program
{
    static void Main()
    {
        // Path to the image that contains one or more Macro PDF417 barcodes.
        const string imagePath = "YOUR_DIRECTORY/ExtPDF417Meta.png";

        // Initialise the reader for MacroPdf417.
        using (BarCodeReader barcodeReader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
        {
            var results = barcodeReader.ReadBarCodes();

            if (results.Count == 0)
            {
                Console.WriteLine("No PDF417 barcodes were detected in the image.");
                return;
            }

            // Iterate over each detected barcode – this is how you read multiple barcodes.
            foreach (BarCodeResult result in results)
            {
                Console.WriteLine($"CodeType: {result.CodeTypeName}");
                Console.WriteLine($"CodeText: {result.CodeText}");

                // Macro PDF417 metadata – may be null if the image lacks extensions.
                var pdf417 = result.Extended?.Pdf417;
                if (pdf417 != null)
                {
                    Console.WriteLine($"MacroPdf417FileID: {pdf417.MacroPdf417FileID ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417SegmentID: {pdf417.MacroPdf417SegmentID ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417SegmentsCount: {pdf417.MacroPdf417SegmentsCount ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417FileName: {pdf417.MacroPdf417FileName ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417Checksum: {pdf417.MacroPdf417Checksum ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417FileSize: {pdf417.MacroPdf417FileSize ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417TimeStamp: {pdf417.MacroPdf417TimeStamp ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417Addressee: {pdf417.MacroPdf417Addressee ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417Sender: {pdf417.MacroPdf417Sender ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417Terminator: {pdf417.MacroPdf417Terminator ?? "N/A"}");
                }
                else
                {
                    Console.WriteLine("Macro PDF417 metadata not available.");
                }

                Console.WriteLine(new string('-', 40));
            }
        }
    }
}
```

**Mengapa ini adalah pendekatan yang direkomendasikan** – Program mengikuti urutan tepat yang diperlukan untuk **cara mendekode PDF417**: membuat pembaca, memanggil `ReadBarCodes()`, melakukan loop pada hasil, dan mengakses bidang yang diperluas dengan aman. Semua direktif `using` yang diperlukan sudah ada, dan kode dapat dikompilasi dengan satu referensi NuGet.

## Cara membaca gambar barcode secara efisien

Ketika Anda hanya perlu mendeteksi satu jenis barcode, ganti `DecodeType.MacroPdf417` dengan `DecodeType.Pdf417`. Jika Anda menginginkan pemindai universal yang secara otomatis memilih algoritma terbaik, gunakan `DecodeType.AllSupported`. Fleksibilitas ini memungkinkan Anda menjawab pertanyaan yang lebih luas **cara membaca barcode** dalam banyak skenario tanpa mengubah logika inti.

## Membaca beberapa barcode dari satu gambar

Metode `ReadBarCodes()` mengembalikan `BarCodeResultCollection`. Bahkan jika gambar hanya berisi satu simbol PDF417, koleksi tetap berfungsi, yang berarti Anda selalu dapat menulis kode yang **membaca beberapa barcode** tanpa kondisi tambahan. Untuk gambar yang menggabungkan simbol berbeda (mis., PDF417 + QR), loop yang sama akan menampilkan masing‑masing, dan Anda dapat menyaringnya berdasarkan `result.CodeTypeName`.

### Contoh filter untuk

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}