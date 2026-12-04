---
category: general
date: 2026-12-03
description: Baca kode batang dari gambar C# menggunakan Aspose.BarCode. Ikuti panduan
  langkah demi langkah ini untuk mendekode kode batang Macro PDF417 di .NET.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- read barcode from image c#
- Aspose.BarCode
- Macro PDF417 decoding
- BarCodeReader C#
- C# barcode decoding
language: id
lastmod: 2026-12-03
og_description: Baca barcode dari gambar C# dengan Aspose.BarCode. Panduan ini memandu
  Anda melalui proses decoding barcode Macro PDF417, kode lengkap, dan praktik terbaik.
og_image_alt: Screenshot of a C# console app decoding a barcode image
og_title: Baca barcode dari gambar C# – tutorial lengkap Aspose.BarCode
schemas:
- author: Aspose
  dateModified: '2026-12-03'
  description: Read barcode from image C# using Aspose.BarCode. Follow this step‑by‑step
    guide to decode Macro PDF417 barcodes in .NET.
  headline: How to read barcode from image C# with Aspose.BarCode
  type: TechArticle
tags:
- barcode
- C#
- Aspose
- image processing
title: Cara membaca barcode dari gambar C# dengan Aspose.BarCode
url: /id/net/one-dimensional-barcode-types/how-to-read-barcode-from-image-c-with-aspose-barcode/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cara membaca barcode dari gambar C# dengan Aspose.BarCode

Jika Anda perlu **membaca barcode dari gambar C#**, tutorial ini menunjukkan solusi siap‑jalan. Anda akan belajar cara memuat file PNG, memanggil `BarCodeReader` Aspose.BarCode, dan mengekstrak metadata Macro PDF417 yang banyak digunakan oleh sistem pengiriman dan inventaris.

Membaca barcode dari gambar adalah tugas umum dalam logistik, ritel, dan manajemen dokumen. Pada akhir panduan ini Anda akan memiliki aplikasi konsol yang mencetak jenis kode, teks terdekripsi, dan Macro File ID untuk setiap simbol Macro PDF417 yang ditemukan dalam gambar.

## Apa yang dibahas dalam tutorial ini

* Paket NuGet yang tepat diperlukan untuk dekode barcode.  
* Cara mengkonfigurasi `BarCodeReader` untuk deteksi **Macro PDF417**.  
* Kode langkah‑demi‑langkah dengan komentar inline yang menjelaskan *mengapa* setiap baris ada.  
* Tips untuk menangani banyak barcode dalam satu gambar dan untuk memecahkan masalah umum.  

**Prasyarat**

* .NET 6.0 SDK atau yang lebih baru terpasang.  
* Familiaritas dasar dengan proyek konsol C#.  
* Akses ke file gambar yang berisi barcode (misalnya, `ExtPDF417Meta.png`).  

Jika Anda sudah memiliki semua ini, Anda dapat mulai menulis kode segera.

## Langkah 1: Instal paket Aspose.BarCode

Buka terminal di folder proyek Anda dan jalankan:

```bash
dotnet add package Aspose.BarCode
```

Paket ini menyediakan kelas `BarCodeReader` dan enumerasi `DecodeType` yang digunakan nanti dalam tutorial. Menginstalnya sekali membuat pustaka tersedia untuk seluruh solusi.

## Langkah 2: Buat aplikasi konsol baru

Buat proyek konsol baru sehingga contoh tetap terisolasi:

```bash
dotnet new console -n BarcodeDemo
cd BarcodeDemo
```

Perintah ini menghasilkan `Program.cs` dan file proyek yang menargetkan .NET 6.0 secara default.

## Langkah 3: Tambahkan kode pembacaan barcode

Ganti isi `Program.cs` dengan contoh lengkap berikut. Setiap region diberi anotasi untuk memperjelas tujuannya.

```csharp
using System;
using Aspose.BarCode.BarCodeImage;
using Aspose.BarCode.ReadRecognition;

namespace BarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // -------------------------------------------------
            // 1️⃣ Specify the path to the barcode image.
            // -------------------------------------------------
            // Update this string to point at your own PNG/JPEG/TIFF file.
            string imagePath = "YOUR_DIRECTORY/ExtPDF417Meta.png";

            // -------------------------------------------------
            // 2️⃣ Initialize BarCodeReader for Macro PDF417 barcodes.
            // -------------------------------------------------
            // DecodeType.MacroPdf417 tells the library to look for
            // the extended Macro PDF417 fields (File ID, Segment ID, etc.).
            using (BarCodeReader reader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
            {
                // -------------------------------------------------
                // 3️⃣ Iterate through each detected barcode.
                // -------------------------------------------------
                // The ReadBarCodes method returns an IEnumerable<BarCodeResult>.
                foreach (BarCodeResult result in reader.ReadBarCodes())
                {
                    // Output basic information.
                    Console.WriteLine($"Code Type: {result.CodeTypeName}");
                    Console.WriteLine($"Code Text: {result.CodeText}");

                    // -------------------------------------------------
                    // 4️⃣ Access Macro PDF417 specific metadata.
                    // -------------------------------------------------
                    // The Extended property holds format‑specific data.
                    // For Macro PDF417 we can read the File ID, Segment ID,
                    // and other optional fields.
                    Console.WriteLine($"Macro File ID: {result.Extended.Pdf417.MacroPdf417FileID}");
                    Console.WriteLine($"Macro Segment ID: {result.Extended.Pdf417.MacroPdf417SegmentID}");
                    Console.WriteLine($"Macro Segment Count: {result.Extended.Pdf417.MacroPdf417SegmentCount}");

                    // Add a separator for readability when multiple barcodes exist.
                    Console.WriteLine(new string('-', 40));
                }
            }

            // -------------------------------------------------
            // 5️⃣ Keep the console window open.
            // -------------------------------------------------
            Console.WriteLine("Decoding finished. Press any key to exit.");
            Console.ReadKey();
        }
    }
}
```

### Mengapa setiap bagian penting

* **`DecodeType.MacroPdf417`** – Tanpa flag ini pembaca akan memperlakukan barcode sebagai PDF417 biasa dan mengabaikan bidang makro.  
* **`result.Extended.Pdf417`** – Objek `Extended` menampilkan ekstensi spesifik format; untuk Macro PDF417 ini menyediakan pengidentifikasi seluruh file yang menghubungkan beberapa segmen.  
* **`using` statement** – Menjamin bahwa sumber daya native (handle file, buffer gambar) dilepaskan segera, yang mencegah kebocoran memori pada layanan yang berjalan lama.

## Langkah 4: Bangun dan jalankan aplikasi

Kompilasi proyek:

```bash
dotnet build
```

Jalankan:

```bash
dotnet run
```

Dengan asumsi gambar berisi simbol Macro PDF417 yang valid, Anda akan melihat output serupa dengan:

```
Code Type: MacroPdf417
Code Text: https://example.com/invoice/12345
Macro File ID: 42
Macro Segment ID: 1
Macro Segment Count: 3
----------------------------------------
Decoding finished. Press any key to exit.
```

Jika tidak ada barcode yang terdeteksi, pastikan jalur gambar benar dan barcode cukup jelas untuk pengenalan optik. Meningkatkan kontras gambar atau mengonversi gambar ke grayscale sering meningkatkan tingkat deteksi.

## Langkah 5: Tangani banyak barcode dalam satu gambar (opsional)

Beberapa label pengiriman menyematkan beberapa simbol Macro PDF417 berdampingan. Loop `foreach` yang sama sudah memproses setiap hasil, tetapi Anda mungkin ingin mengumpulkannya ke dalam daftar untuk agregasi nanti:

```csharp
var macroBarcodes = new List<BarCodeResult>();
foreach (BarCodeResult result in reader.ReadBarCodes())
{
    macroBarcodes.Add(result);
}

// Example: concatenate all decoded texts.
string combinedText = string.Join("; ", macroBarcodes.Select(r => r.CodeText));
Console.WriteLine($"Combined Text: {combinedText}");
```

Pola ini memungkinkan Anda memperlakukan gambar sebagai wadah data terkait, skenario umum dalam sistem pemindaian batch.

## Tips profesional dan jebakan umum

* **Kualitas gambar penting** – Aspose.BarCode bekerja paling baik dengan minimal 300 dpi. Gunakan editor gambar untuk meningkatkan resolusi pemindaian rendah sebelum memberi ke pembaca.  
* **Tentukan `DecodeType` yang tepat** – Jika Anda beralih ke PDF417 standar, ganti `DecodeType.MacroPdf417` dengan `DecodeType.Pdf417`. Pustaka kemudian akan mengabaikan bidang makro.  
* **Keamanan thread** – Instance `BarCodeReader` tidak thread‑safe. Buat pembaca terpisah per thread saat mendekode gambar secara paralel.  
* **Penegakan lisensi** – Mode evaluasi gratis menambahkan watermark kecil pada hasil dekode. Terapkan lisensi Aspose yang valid untuk menghilangkannya di produksi.  

## Kesimpulan

Anda kini tahu cara **membaca barcode dari gambar C#** menggunakan Aspose.BarCode, mengkonfigurasi pembaca untuk Macro PDF417, dan mengekstrak baik teks yang dapat dibaca manusia maupun metadata makro. Kode lengkap yang dapat dijalankan menunjukkan praktik terbaik seperti pembuangan sumber daya, pencatatan terperinci, dan penanganan opsional banyak barcode.

Selanjutnya, jelajahi topik terkait seperti **dekode barcode C#** untuk QR code, DataMatrix, atau Code128 dengan mengubah enumerasi `DecodeType`. Anda juga dapat mengintegrasikan logika ini ke dalam API ASP.NET Core untuk menyediakan layanan pemindaian barcode secara langsung bagi aplikasi seluler atau portal web. Selamat coding!

## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik yang sangat terkait yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber mencakup contoh kode lengkap yang berfungsi dengan penjelasan langkah demi langkah untuk membantu Anda menguasai fitur API tambahan dan menjelajahi pendekatan implementasi alternatif dalam proyek Anda.

- [Cara membaca barcode macro PDF417 di C# dengan Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-read-macro-pdf417-barcode-in-c-with-aspose-barcode/)
- [Cara mendekode barcode PDF417 di C# dan membaca gambar barcode C#](/barcode/english/net/compact-pdf417-encoding/how-to-decode-pdf417-barcodes-in-c-and-read-barcode-image-c/)
- [Hasilkan gambar barcode PDF417 dengan Aspose.BarCode di C# – panduan langkah demi langkah](/barcode/english/net/compact-pdf417-encoding/how-to-create-barcode-image-with-pdf417-in-c-step-by-step-gu/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}