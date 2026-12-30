---
category: general
date: 2026-12-30
description: Mendekode barcode Macro PDF417 menggunakan contoh pembaca barcode C#
  yang menunjukkan cara mengekstrak semua bidang Macro PDF417 dari gambar.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- decode macro PDF417 barcode
- c# barcode reader example
- macro pdf417 extended properties
- read barcode in C#
- barcode decoding tutorial
language: id
lastmod: 2026-12-30
og_description: Dekode barcode Macro PDF417 dengan contoh pembaca barcode C#. Ikuti
  panduan langkah demi langkah untuk membaca semua metadata Macro PDF417 dari sebuah
  gambar.
og_image_alt: Diagram showing decode macro PDF417 barcode process in C#
og_title: Mendekode barcode macro PDF417 dengan C# – contoh pembaca lengkap
schemas:
- author: GroupDocs
  dateModified: '2026-12-30'
  description: Decode macro PDF417 barcode using a C# barcode reader example that
    shows how to extract all Macro PDF417 fields from an image.
  headline: Decode macro PDF417 barcode with C# barcode reader example
  type: TechArticle
tags:
- barcode
- C#
- PDF417
title: Mendekode barcode macro PDF417 dengan contoh pembaca barcode C#
url: /id/net/compact-pdf417-encoding/decode-macro-pdf417-barcode-with-c-barcode-reader-example/
---

# Dekode barcode macro PDF417 dengan contoh pembaca barcode C#

Jika Anda perlu **dekode macro PDF417 barcode** dalam aplikasi .NET, tutorial ini menunjukkan contoh pembaca barcode C# yang lengkap dan siap dijalankan. Anda akan melihat cara mengkonfigurasi pembaca, mengiterasi simbol yang terdeteksi, dan mengambil setiap properti Macro PDF417 yang diperluas seperti file ID, segment ID, checksum, dan timestamp.

Membaca data macro‑PDF417 umum dilakukan saat memindai label pengiriman, boarding pass, atau dokumen apa pun yang membagi payload besar ke beberapa simbol. Panduan ini mencakup seluruh alur kerja sehingga Anda dapat mengintegrasikan solusi ke dalam sistem point‑of‑sale, aplikasi pemindaian seluler, atau proses batch back‑office.

![Proses dekode barcode macro PDF417 dalam C#](placeholder.png "Proses dekode barcode macro PDF417 dalam C#")

## Prasyarat

Sebelum memulai, pastikan Anda memiliki:

* .NET 6.0 SDK atau yang lebih baru (kode juga berfungsi dengan .NET Framework 4.7+)
* IDE C# (Visual Studio, Rider, atau VS Code dengan ekstensi C#)
* Paket NuGet **GroupDocs.Barcode**, yang menyediakan `BarCodeReader`, `DecodeType`, dan grup properti `Extended.Pdf417`
* File gambar yang berisi barcode Macro PDF417 (contoh menggunakan `ExtPDF417Meta.png`)

> **Pro tip:** Jika Anda tidak memiliki contoh gambar, buat satu dengan generator Macro PDF417 online gratis dan simpan sebagai PNG.

## Langkah 1: Instal pustaka barcode

Buka terminal di folder proyek dan jalankan:

```bash
dotnet add package GroupDocs.Barcode
```

## Langkah 2: Buat proyek konsol baru

```bash
dotnet new console -n MacroPdf417Demo
cd MacroPdf417Demo
```

## Langkah 3: Tambahkan path gambar dan inisialisasi pembaca

```csharp
using System;
using GroupDocs.Barcode;
using GroupDocs.Barcode.Enums;

class Program
{
    static void Main()
    {
        // Define the path to the image that contains a Macro PDF417 barcode
        string imagePath = "YOUR_DIRECTORY/ExtPDF417Meta.png";

        // Create a BarCodeReader for the image, specifying the MacroPdf417 decode type
        using (BarCodeReader reader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
        {
            // Iterate through all detected barcodes in the image
            foreach (BarCodeResult result in reader.ReadBarCodes())
            {
                // Basic barcode information
                Console.WriteLine($"Code type: {result.CodeTypeName}");
                Console.WriteLine($"Code text: {result.CodeText}");

                // Macro PDF417 specific extended properties
                Console.WriteLine($"Macro file ID: {result.Extended.Pdf417.MacroPdf417FileId}");
                Console.WriteLine($"Macro segment ID: {result.Extended.Pdf417.MacroPdf417SegmentId}");
                Console.WriteLine($"Macro segments count: {result.Extended.Pdf417.MacroPdf417SegmentsCount}");
                Console.WriteLine($"Macro file name: {result.Extended.Pdf417.MacroPdf417FileName}");
                Console.WriteLine($"Macro checksum: {result.Extended.Pdf417.MacroPdf417Checksum}");
                Console.WriteLine($"Macro file size: {result.Extended.Pdf417.MacroPdf417FileSize}");
                Console.WriteLine($"Macro timestamp: {result.Extended.Pdf417.MacroPdf417TimeStamp}");
                Console.WriteLine($"Macro addressee: {result.Extended.Pdf417.MacroPdf417Addressee}");
                Console.WriteLine($"Macro sender: {result.Extended.Pdf417.MacroPdf417Sender}");
                Console.WriteLine($"Macro terminator: {result.Extended.Pdf417.MacroPdf417Terminator}");
            }
        }
    }
}
```

### Mengapa ini berhasil

* **`DecodeType.MacroPdf417`** memberi tahu pustaka untuk mencari varian macro, yang berisi metadata tambahan di luar payload PDF417 biasa.  
* **`result.Extended.Pdf417`** menampilkan bidang tambahan yang didefinisikan oleh standar ISO/IEC 15438 untuk simbol macro. Mengaksesnya secara langsung menghilangkan kebutuhan parsing manual.

## Langkah 4: Bangun dan jalankan contoh

```bash
dotnet run
```

Anda akan melihat output serupa dengan berikut (nilai tergantung pada gambar sumber):

```
Code type: MacroPdf417
Code text: https://example.com/track?id=12345
Macro file ID: 42
Macro segment ID: 1
Macro segments count: 3
Macro file name: shipment_data.pdf
Macro checksum: 0x1A2B
Macro file size: 204800
Macro timestamp: 2023-04-12T08:45:00Z
Macro addressee: Warehouse A
Macro sender: Logistics Co.
Macro terminator: True
```

Konsol mencetak baik payload yang dapat dibaca manusia (`CodeText`) maupun setiap **properti ekstended Macro PDF417**. Anda kini dapat menyimpan nilai-nilai ini ke dalam basis data, memvalidasi checksum, atau menyatukan kembali file yang terpisah.

## Contoh pembaca barcode C#: menangani banyak simbol

Dalam skenario dunia nyata, satu gambar dapat berisi beberapa simbol Macro PDF417 (misalnya, dokumen multi‑halaman). Loop `foreach` yang sama sudah memproses setiap simbol, tetapi Anda mungkin ingin mengelompokkan mereka berdasarkan `MacroPdf417FileId` untuk merekonstruksi data asli.

```csharp
using System.Collections.Generic;
using System.Linq;

// Assume the reader has already been created as shown above
var segments = new SortedDictionary<int, BarCodeResult>();

foreach (BarCodeResult result in reader.ReadBarCodes())
{
    int fileId = result.Extended.Pdf417.MacroPdf417FileId;
    int segmentId = result.Extended.Pdf417.MacroPdf417SegmentId;
    // Store the result by its segment order
    segments[segmentId] = result;
}

// Reassemble the payload in correct order
string fullPayload = string.Concat(
    segments.OrderBy(kvp => kvp.Key)
            .Select(kvp => kvp.Value.CodeText));

Console.WriteLine($"Reassembled payload: {fullPayload}");
```

**Penjelasan**

* Dictionary menggunakan segment ID sebagai kunci, menjamin urutan yang benar.  
* `OrderBy` memastikan segmen digabungkan dalam urutan yang ditentukan oleh spesifikasi barcode.  
* Pola ini adalah cara yang direkomendasikan untuk membangun kembali pesan besar yang terbagi di beberapa simbol Macro PDF417.

## Kesalahan umum dan cara menghindarinya

| Masalah | Mengapa terjadi | Solusi |
|-------|----------------|-----|
| **Tidak ada hasil yang dikembalikan** | Gambar terlalu buram atau `DecodeType` diatur ke `Pdf417` bukan `MacroPdf417`. | Pastikan Anda menggunakan `DecodeType.MacroPdf417` dan menyediakan gambar beresolusi tinggi (≥300 dpi). |
| **Properti ekstended bernilai null** | Versi pustaka lebih lama dari ekstensi khusus macro. | Upgrade ke paket GroupDocs.Barcode terbaru. |
| **Urutan segmen tidak tepat** | Mengandalkan urutan `ReadBarCodes()` alih-alih segment ID. | Gunakan segment ID (`MacroPdf417SegmentId`) untuk mengurutkan, seperti ditunjukkan di atas. |
| **Checksum tidak cocok** | Barcode rusak atau level koreksi kesalahan tidak cocok. | Validasi `MacroPdf417Checksum` terhadap checksum yang dihitung; jika gagal, minta gambar dipindai ulang. |

## Memperluas contoh

Anda dapat menggabungkan pembaca macro dengan tipe decode lain dalam satu panggilan:

```csharp
using (BarCodeReader reader = new BarCodeReader(
    imagePath,
    DecodeType.MacroPdf417 | DecodeType.QR | DecodeType.Code128))
{
    // The same loop now returns QR codes, Code128, and Macro PDF417 symbols.
}
```

Ini berguna ketika label mencampur QR code untuk akses URL cepat dan blok Macro PDF417 untuk data massal. Ini juga menunjukkan bagaimana Anda dapat **membaca barcode dalam C#** lintas banyak simbol tanpa membuat pembaca terpisah.

## Kesimpulan

## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik yang sangat terkait yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber menyertakan contoh kode lengkap yang berfungsi dengan penjelasan langkah demi langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda.

- [tutorial pembaca barcode c# – membaca barcode Macro PDF417 langkah demi langkah menggunakan GroupDocs.Barcode](/barcode/english/net/compact-pdf417-encoding/c-barcode-reader-tutorial-read-macro-pdf417-barcodes-step-by/)
- [Buat barcode C# dengan Macro PDF417 – contoh lengkap](/barcode/english/net/compact-pdf417-encoding/generate-barcode-c-with-macro-pdf417-full-example/)
- [Cara membaca barcode macro PDF417 dalam C# dengan Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-read-macro-pdf417-barcode-in-c-with-aspose-barcode/)