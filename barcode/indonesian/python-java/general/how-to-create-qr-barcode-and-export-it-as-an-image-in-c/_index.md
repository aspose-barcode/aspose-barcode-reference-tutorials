---
category: general
date: 2026-11-30
description: Pelajari cara membuat barcode QR, menghasilkan gambar kode QR, dan mengaktifkan
  enkoding ECI di C#. Panduan langkah demi langkah dengan kode sumber lengkap.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create qr barcode
- generate qr code image
- how to generate qr
- how to export qr
- how to enable eci
language: id
lastmod: 2026-11-30
og_description: Buat barcode QR di C# dengan tutorial lengkap ini. Pelajari cara menghasilkan
  gambar kode QR, mengaktifkan enkoding ECI, dan mengekspor hasilnya.
og_image_alt: Screenshot showing a generated QR barcode created with C# code
og_title: Buat kode QR di C# – panduan lengkap untuk menghasilkan dan mengekspor gambar
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Learn how to create QR barcode, generate QR code image, and enable
    ECI encoding in C#. Step‑by‑step guide with full source code.
  headline: How to create QR barcode and export it as an image in C#
  type: TechArticle
tags:
- QR code
- C#
- BarcodeGenerator
title: Cara membuat barcode QR dan mengekspornya sebagai gambar di C#
url: /id/python-java/general/how-to-create-qr-barcode-and-export-it-as-an-image-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cara membuat QR barcode dan mengekspornya sebagai gambar di C#

Jika Anda perlu **create QR barcode** untuk kampanye pemasaran, sistem inventaris, atau alur otentikasi, panduan ini menunjukkan secara tepat cara melakukannya. Kami akan menjelaskan cara menghasilkan gambar kode QR, mengaktifkan ECI untuk karakter UTF‑8, dan mengekspor hasilnya ke file PNG—semua dengan kelas **BarcodeGenerator** dari pustaka Aspose.BarCode.

Anda akan menyelesaikan tutorial dengan program C# yang siap dijalankan dan menghasilkan gambar QR yang tajam yang dapat Anda sematkan di halaman web, cetak pada label, atau kirim via email. Langkah‑langkah juga mencakup **how to enable eci**, sebuah kebutuhan umum ketika payload QR berisi teks non‑ASCII.

## Prasyarat

* .NET 6.0 atau lebih baru (kode juga berfungsi dengan .NET Framework 4.7+)
* Visual Studio 2022 atau IDE C# apa pun
* Paket NuGet **Aspose.BarCode for .NET** (`Install-Package Aspose.BarCode`)

Tidak ada konfigurasi tambahan yang diperlukan; pustaka menangani enkoding QR secara otomatis.

## Langkah 1: Buat generator barcode QR – inti dari **create qr barcode**

Operasi pertama adalah menginstansiasi `BarcodeGenerator` dengan tipe `EncodeTypes.QR` dan teks yang ingin Anda enkode.

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Step 1: Create a QR barcode generator with the desired text
        BarcodeGenerator generator = new BarcodeGenerator(EncodeTypes.QR, "Example text");
```

*Mengapa langkah ini?*  
`BarcodeGenerator` adalah titik masuk untuk semua tugas pembuatan barcode. Dengan memberikan `EncodeTypes.QR`, Anda memberi tahu pustaka untuk membangun matriks QR, dan argumen kedua menyediakan payload. Ini adalah bagian penting dari **create QR barcode**.

## Langkah 2: Atur ukuran modul – meningkatkan keterbacaan saat Anda **generate QR code image**

Kode QR terdiri dari kotak‑kotak kecil yang disebut modul. Menyesuaikan dimensi piksel (`XDimension.Pixels`) mengontrol seberapa besar setiap modul muncul dalam gambar akhir.

```csharp
        // Step 2: Set the module size (pixel dimension) for better readability
        generator.Parameters.Barcode.XDimension.Pixels = 4;
```

Nilai `4` piksel per modul menghasilkan gambar 200 × 200 piksel untuk payload pendek yang umum, yang menyeimbangkan ukuran file dan keandalan pemindaian. Anda dapat meningkatkan nilai tersebut untuk cetakan yang lebih besar atau menguranginya untuk tampilan layar yang kompak.

## Langkah 3: Aktifkan enkoding ECI – jawaban untuk **how to enable eci**

ECI (Extended Channel Interpretation) memberi tahu pemindai QR bahwa data menggunakan set karakter tertentu, seperti UTF‑8. Ini penting ketika payload Anda berisi karakter aksen, emoji, atau simbol non‑ASCII apa pun.

```csharp
        // Step 3: Enable ECI encoding mode and specify UTF‑8 as the character set
        generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ECIEncoding;
        generator.Parameters.Barcode.QR.QrECIEncoding = ECIEncodings.UTF8;
```

*Mengapa mengaktifkan ECI?*  
Tanpa ECI, pembaca QR mengasumsikan ISO‑8859‑1, yang dapat merusak teks multibahasa. Menetapkan `QrEncodeMode` ke `ECIEncoding` dan memilih `UTF8` menjamin bahwa byte yang dienkode cocok dengan string asli.

## Langkah 4: Simpan gambar kode QR – bagian akhir untuk **how to export qr**

Setelah mengonfigurasi generator, Anda cukup memanggil `Save`. Metode ini menerima jalur file dan enum format gambar.

```csharp
        // Step 4: Save the generated QR code image to a file
        generator.Save("QrEncodeModeECIEncoding.png", BarCodeImageFormat.Png);
    }
}
```

Format PNG mempertahankan tepi yang tajam, yang disukai pemindai. File `QrEncodeModeECIEncoding.png` akan muncul di folder output proyek (biasanya `bin\Debug\net6.0`).

## Contoh lengkap – dari **create qr barcode** ke gambar siap‑pakai

Menggabungkan semua bagian, berikut adalah program lengkap yang berdiri sendiri:

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Create a QR barcode generator with the desired text
        BarcodeGenerator generator = new BarcodeGenerator(EncodeTypes.QR, "Пример текста с Unicode 🚀");

        // Adjust module size for clearer rendering
        generator.Parameters.Barcode.XDimension.Pixels = 5;

        // Enable ECI encoding (UTF‑8) to support Unicode characters
        generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ECIEncoding;
        generator.Parameters.Barcode.QR.QrECIEncoding = ECIEncodings.UTF8;

        // Export the QR code as a PNG image
        generator.Save("UnicodeQr.png", BarCodeImageFormat.Png);
    }
}
```

### Output yang diharapkan

Menjalankan program membuat `UnicodeQr.png`. Membuka file tersebut menampilkan matriks QR standar yang, ketika dipindai dengan smartphone, didekode menjadi:

```
Пример текста с Unicode 🚀
```

Karena kami **enabled ECI**, pemindai menampilkan karakter Cyrillic dan emoji roket dengan benar.

## Cara menghasilkan gambar kode QR dalam format berbeda

Jika Anda memerlukan JPEG, BMP, atau SVG alih-alih PNG, cukup ubah argumen `BarCodeImageFormat`:

```csharp
generator.Save("QrCode.jpg", BarCodeImageFormat.Jpeg);
generator.Save("QrCode.svg", BarCodeImageFormat.Svg);
```

Semua format mempertahankan pengaturan enkoding yang sama, sehingga **how to generate QR** tetap konsisten di semua tipe gambar.

## Cara mengekspor QR untuk aplikasi web

API web sering mengembalikan gambar QR sebagai array byte. Anda dapat menyesuaikan kode sebelumnya sebagai berikut:

```csharp
using System.IO;

// Generate the image in memory
using (MemoryStream ms = new MemoryStream())
{
    generator.Save(ms, BarCodeImageFormat.Png);
    byte[] qrBytes = ms.ToArray();

    // Example: write the bytes to an ASP.NET Core response
    // context.Response.ContentType = "image/png";
    // await context.Response.Body.WriteAsync(qrBytes);
}
```

Potongan kode ini menjawab **how to export QR** dari endpoint sisi‑server tanpa menyentuh sistem file.

## Kesalahan umum dan praktik terbaik

| Masalah | Mengapa terjadi | Solusi |
|-------|----------------|-----|
| Pemindai mengembalikan teks berantakan | ECI tidak diaktifkan ketika payload berisi Unicode | Atur `QrEncodeMode = ECIEncoding` dan `QrECIEncoding = UTF8` |
| Gambar tampak buram setelah skala | Nilai `XDimension.Pixels` terlalu rendah | Tingkatkan dimensi piksel (misalnya, `6` atau `8`) sebelum menyimpan |
| Jalur file menghasilkan `UnauthorizedAccessException` | Mencoba menulis di luar direktori yang dapat ditulis aplikasi | Gunakan jalur relatif atau folder `%TEMP%` |
| Ukuran file PNG besar | Ukuran modul tinggi + tanpa kompresi | Gunakan `BarCodeImageFormat.Jpeg` untuk kompresi lossy, atau turunkan `XDimension` |

### Tips profesional

Saat Anda **create QR barcode** untuk pencetakan pada media fisik, hasilkan format vektor (`Svg`) dan biarkan printer menangani rasterisasi. Gambar vektor dapat diskalakan tanpa kehilangan ketajaman, memastikan QR tetap dapat dipindai pada ukuran apa pun.

## Langkah selanjutnya

* **Generate QR code image** dengan warna khusus (`generator.Parameters.Barcode.ForeColor = Color.Blue;`).
* Tambahkan logo di tengah QR menggunakan `generator.Parameters.Barcode.QR.QrLogo`.
* Jelajahi tipe barcode lain (DataMatrix, PDF417) menggunakan kelas `BarcodeGenerator` yang sama.

Dengan menguasai **create QR barcode**, **generate QR code image**, **how to enable ECI**, dan **how to export QR**, Anda dapat menyematkan kode QR yang kuat dan multibahasa ke dalam aplikasi .NET apa pun.

---

## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik yang terkait erat yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber menyertakan contoh kode lengkap yang berfungsi dengan penjelasan langkah demi langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda.

- [Cara Menghasilkan Gambar Kode QR dalam Python dengan Aspose.Barcode – Panduan Lengkap](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)
- [Cara menghasilkan kode QR java menggunakan pustaka Aspose.BarCode](/barcode/english/java/barcode-rendering-techniques/)
- [Cara membuat gambar barcode PDF417 di C# – panduan lengkap](/barcode/english/net/compact-pdf417-encoding/generate-pdf417-barcode-in-c-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}