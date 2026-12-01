---
category: general
date: 2026-11-30
description: Pelajari cara membuat kode batang micro PDF417 di C# dan membuat gambar
  kode batang C# dengan contoh lengkap yang dapat dijalankan.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create micro PDF417 barcode
- create barcode image C#
- Micro PDF417 C# example
- barcode generator C#
- barcode X‑dimension pixels
language: id
lastmod: 2026-11-30
og_description: Buat kode batang micro PDF417 dalam C# dan buat gambar kode batang
  C# dengan tutorial lengkap ini yang mencakup kode sumber lengkap serta tips praktik
  terbaik.
og_image_alt: Screenshot of a generated micro PDF417 barcode saved as a PNG file
og_title: Buat barcode micro PDF417 di C# – panduan langkah demi langkah
schemas:
- author: GroupDocs
  dateModified: '2026-11-30'
  description: Learn how to create micro PDF417 barcode in C# and create barcode image
    C# with a complete, runnable example.
  headline: How to create micro PDF417 barcode in C# and generate a barcode image
  type: TechArticle
tags:
- barcode
- C#
- PDF417
title: Cara membuat barcode micro PDF417 di C# dan menghasilkan gambar barcode
url: /id/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-in-c-and-generate-a-barco/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cara membuat micro PDF417 barcode di C# dan menghasilkan gambar barcode

Jika Anda perlu **membuat micro PDF417 barcode** dalam aplikasi .NET, panduan ini menunjukkan secara tepat cara melakukannya dan cara **membuat barcode image C#** yang dapat digunakan dalam laporan, label, atau aplikasi seluler. Anda akan melihat contoh lengkap yang siap‑to‑run, memahami mengapa setiap pengaturan penting, dan belajar cara menyesuaikan kode untuk kebutuhan yang berbeda.

Tutorial ini mencakup:

* Menyiapkan pustaka generator barcode  
* Mengonfigurasi X‑dimension dan jumlah kolom untuk simbol Micro PDF417  
* Menyimpan hasil sebagai file PNG  
* Tips menangani karakter Unicode dan menskalakan gambar  

Tidak diperlukan dokumentasi eksternal—cukup salin kode, jalankan, dan Anda akan memiliki gambar barcode di disk.

## Prasyarat

Sebelum memulai, pastikan Anda memiliki:

* .NET 6.0 atau yang lebih baru (kode juga berfungsi dengan .NET Framework 4.7+)
* Referensi ke pustaka generasi barcode yang mendukung Micro PDF417, seperti **Aspose.BarCode for .NET** atau **GroupDocs.Barcode**. Contoh ini menggunakan namespace Aspose, tetapi pemanggilan API serupa di pustaka lain.
* IDE atau editor yang Anda nyaman gunakan (Visual Studio, Rider, atau VS Code)

## Langkah 1: Instal pustaka barcode

Tambahkan paket NuGet ke proyek Anda:

```bash
dotnet add package Aspose.BarCode
```

Paket ini menyediakan kelas `BarcodeGenerator`, enumerasi `EncodeTypes`, dan enum `BarCodeImageFormat` yang digunakan nanti.

## Langkah 2: Inisialisasi generator dan pilih format Micro PDF417

Membuat **Micro PDF417 barcode** dimulai dengan konstruktor `BarcodeGenerator`. Anda memberikan nilai enum `EncodeTypes.MicroPdf417` dan teks yang ingin dienkode.

```csharp
using Aspose.BarCode.Generation;
using Aspose.BarCode;

class Program
{
    static void Main()
    {
        // Step 2: Initialize the generator with Micro PDF417 and the data string
        var generator = new BarcodeGenerator(EncodeTypes.MicroPdf417, "Åspóse.Barcóde©");
```

*Mengapa ini penting*: `EncodeTypes.MicroPdf417` memberi tahu pustaka untuk menghasilkan versi kompak PDF417, yang ideal untuk label kecil atau layar seluler. String data dapat berisi karakter Unicode; generator secara otomatis memilih mode enkoding yang sesuai.

## Langkah 3: Atur X‑dimension (lebar modul) dalam piksel

X‑dimension mengontrol lebar setiap modul barcode. Nilai 2 piksel menghasilkan gambar yang jelas dan dapat dipindai sambil menjaga ukuran keseluruhan tetap kecil.

```csharp
        // Step 3: Define the module width (X‑dimension) in pixels
        generator.Parameters.Barcode.XDimension.Pixels = 2;
```

**Tip**: Jika Anda membutuhkan barcode yang lebih besar untuk pencetakan pada poster, tingkatkan nilai ini menjadi 4 atau 5 piksel. Menurunkannya di bawah 1 piksel dapat membuat barcode tidak dapat dibaca oleh sebagian besar pemindai.

## Langkah 4: Pilih jumlah kolom

Micro PDF417 memungkinkan Anda menentukan berapa banyak kolom yang harus dimiliki simbol. Empat kolom menyeimbangkan keterbacaan dan kekompakan untuk kebanyakan kasus penggunaan.

```csharp
        // Step 4: Set the number of columns (4 is a common default)
        generator.Parameters.Barcode.Pdf417.Columns = 4;
```

**Kasus khusus**: Saat mengenkripsi string yang sangat panjang, pustaka mungkin secara otomatis meningkatkan jumlah kolom. Anda dapat menimpa perilaku ini dengan juga mengatur `Rows` jika memerlukan tata letak tetap.

## Langkah 5: Simpan barcode sebagai gambar PNG

Akhirnya, tulis barcode ke file. PNG mempertahankan tepi tajam yang diperlukan untuk pemindaian yang dapat diandalkan.

```csharp
        // Step 5: Save the generated barcode as a PNG file
        string outputPath = Path.Combine(
            Environment.GetFolderPath(Environment.SpecialFolder.Desktop),
            "MicroPdf417.png");

        generator.Save(outputPath, BarCodeImageFormat.Png);
        Console.WriteLine($"Barcode saved to {outputPath}");
    }
}
```

Setelah menjalankan program, Anda akan menemukan `MicroPdf417.png` di desktop Anda. Membuka file tersebut menampilkan simbol Micro PDF417 yang bersih yang mengenkripsi teks Unicode asli.

## Contoh lengkap yang dapat dijalankan

Menggabungkan semua bagian, berikut file sumber lengkap yang dapat Anda salin ke proyek konsol baru:

```csharp
using System;
using System.IO;
using Aspose.BarCode.Generation;
using Aspose.BarCode;

namespace BarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // Initialize generator with Micro PDF417 and sample data
            var generator = new BarcodeGenerator(EncodeTypes.MicroPdf417, "Åspóse.Barcóde©");

            // Configure visual properties
            generator.Parameters.Barcode.XDimension.Pixels = 2;   // module width
            generator.Parameters.Barcode.Pdf417.Columns = 4;    // column count

            // Determine output location (desktop for convenience)
            string outputPath = Path.Combine(
                Environment.GetFolderPath(Environment.SpecialFolder.Desktop),
                "MicroPdf417.png");

            // Save as PNG
            generator.Save(outputPath, BarCodeImageFormat.Png);

            Console.WriteLine($"Barcode saved to {outputPath}");
        }
    }
}
```

### Output yang diharapkan

Menjalankan program mencetak baris konfirmasi:

```
Barcode saved to C:\Users\<YourUser>\Desktop\MicroPdf417.png
```

Membuka PNG menampilkan barcode Micro PDF417 yang kompak yang mengenkripsi string `Åspóse.Barcóde©`.

## Pertanyaan umum dan cara menanganinya

| Pertanyaan | Jawaban |
|------------|---------|
| **Apakah saya dapat menghasilkan format gambar lain?** | Ya. Ganti `BarCodeImageFormat.Png` dengan `Jpeg`, `Bmp`, atau `Gif` tergantung pada kebutuhan selanjutnya. |
| **Bagaimana jika barcode terlihat terlalu kecil pada layar high‑DPI?** | Tingkatkan `XDimension.Pixels` atau atur `generator.Parameters.Barcode.YDimension.Pixels` untuk mengontrol skala vertikal. |
| **Apakah saya perlu mengatur koreksi kesalahan secara manual?** | Micro PDF417 menggunakan koreksi kesalahan bawaan; pustaka secara otomatis memilih tingkat optimal berdasarkan panjang data Anda. |
| **Bagaimana cara menyematkan PNG dalam laporan PDF?** | Gunakan pustaka PDF (misalnya, iText7) untuk menambahkan aliran gambar yang dikembalikan oleh `generator.GenerateBarCodeImage()` alih-alih menyimpan ke disk terlebih dahulu. |
| **Apakah teks Unicode aman untuk semua pemindai?** | Sebagian besar pemindai modern mendukung UTF‑8 dalam PDF417. Jika Anda menemukan masalah kompatibilitas, gantilah karakter khusus dengan padanan ASCII‑nya sebelum mengenkripsi. |

## Tips pro: gunakan kembali generator untuk pemrosesan batch

Jika Anda perlu membuat banyak barcode (mis., untuk katalog produk), buat instance `BarcodeGenerator` sekali, ubah `generator.CodeText` untuk setiap item, dan panggil `Save` berulang kali. Ini menghindari beban pembuatan ulang objek dan mempercepat pekerjaan batch.

```csharp
var generator = new BarcodeGenerator(EncodeTypes.MicroPdf417, string.Empty);
generator.Parameters.Barcode.XDimension.Pixels = 2;
generator.Parameters.Barcode.Pdf417.Columns = 4;

foreach (var product in productList)
{
    generator.CodeText = product.Sku;          // set new data
    string fileName = $"{product.Sku}.png";
    generator.Save(Path.Combine(outputFolder, fileName), BarCodeImageFormat.Png);
}
```

## Kesimpulan

Anda kini tahu cara **membuat micro PDF417 barcode** di C# dan **membuat barcode image C#** yang siap untuk pencetakan, penyematan, atau distribusi digital. Contoh ini menunjukkan langkah‑langkah penting—menginisialisasi generator, mengonfigurasi X‑dimension dan kolom, serta menyimpan gambar PNG—serta mencakup variasi umum seperti format gambar berbeda, penskalaan, dan pemrosesan batch.

### Apa yang dapat dieksplorasi selanjutnya

* **Pindai barcode** dengan SDK seluler (mis., ZXing.Net) untuk memverifikasi keterbacaan.  
* **Hasilkan simbol 2‑D lain** seperti QR Code atau Data Matrix menggunakan kelas `BarcodeGenerator` yang sama.  
* **Sesuaikan warna** dengan mengatur `generator.Parameters.Barcode.ForeColor` dan `BackColor`.  
* **Integrasikan dengan ASP.NET Core** untuk menyajikan gambar barcode sesuai permintaan melalui endpoint API.  

Silakan bereksperimen dengan pengaturan, ganti teks contoh, dan gabungkan kode ke dalam proyek Anda sendiri. Selamat coding!

## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik yang sangat terkait yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber mencakup contoh kode lengkap yang berfungsi dengan penjelasan langkah demi langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda.

- [Cara membuat micro PDF417 barcode dan mengonversinya ke PNG di C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-and-convert-it-to-png-in/)
- [Buat PNG barcode di C# – panduan lengkap untuk GS1 Micro PDF417](/barcode/english/net/gs1-barcode-encoding/create-barcode-png-in-c-full-guide-to-gs1-micro-pdf417/)
- [Cara membuat micro PDF417 barcode di C# – panduan langkah demi langkah](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-in-c-step-by-step-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}