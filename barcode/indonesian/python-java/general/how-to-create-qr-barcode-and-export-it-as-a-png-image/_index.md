---
category: general
date: 2026-11-30
description: Buat kode batang QR dalam C# dan simpan sebagai gambar PNG. Pelajari
  cara menghasilkan QR, menghasilkan micro QR, dan membuat gambar QR dengan Aspose.BarCode.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create QR barcode
- how to generate QR
- generate micro QR
- create QR image
language: id
lastmod: 2026-11-30
og_description: Buat kode QR dalam C# dan simpan sebagai gambar PNG. Ikuti panduan
  langkah demi langkah ini untuk mempelajari cara menghasilkan QR, menghasilkan micro
  QR, dan membuat gambar QR.
og_image_alt: Screenshot of a generated QR barcode saved as a PNG file
og_title: Cara membuat kode QR dan mengekspornya sebagai gambar PNG
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Create QR barcode in C# and save it as a PNG image. Learn how to generate
    QR, generate micro QR, and create QR image with Aspose.BarCode.
  headline: How to create QR barcode and export it as a PNG image
  type: TechArticle
- description: Create QR barcode in C# and save it as a PNG image. Learn how to generate
    QR, generate micro QR, and create QR image with Aspose.BarCode.
  name: How to create QR barcode and export it as a PNG image
  steps:
  - name: '**Validate input length** before assigning it to the generator. If the
      string exceeds the capacity of the chosen version, the library throws an exception.'
    text: '**Validate input length** before assigning it to the generator. If the
      string exceeds the capacity of the chosen version, the library throws an exception.'
  - name: '**Wrap the generation in a `try/catch` block** to surface meaningful errors
      (e.g., out‑of‑memory, invalid path).'
    text: '**Wrap the generation in a `try/catch` block** to surface meaningful errors
      (e.g., out‑of‑memory, invalid path).'
  - name: '**Cache the generator** if you need to produce many QR codes with the same
      settings; only the payload string needs to change.'
    text: '**Cache the generator** if you need to produce many QR codes with the same
      settings; only the payload string needs to change.'
  - name: '**Dispose of the generator** when done (it implements `IDisposable`) to
      free native resources:'
    text: '**Dispose of the generator** when done (it implements `IDisposable`) to
      free native resources:'
  type: HowTo
tags:
- QR code
- C#
- Aspose.BarCode
- barcode generation
title: Cara membuat kode QR dan mengekspornya sebagai gambar PNG
url: /id/python-java/general/how-to-create-qr-barcode-and-export-it-as-a-png-image/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cara membuat barcode QR dan mengekspornya sebagai gambar PNG

Jika Anda perlu **membuat barcode QR** dalam aplikasi .NET, panduan ini menunjukkan secara tepat **cara menghasilkan QR** kode, mengonfigurasi versi **Micro QR**, dan **membuat file gambar QR** yang dapat digunakan dalam laporan, aplikasi seluler, atau materi cetak. Solusi ini bekerja dengan Aspose.BarCode untuk .NET terbaru (v23.9) dan hanya memerlukan beberapa baris kode C#.

Anda akan menyelesaikan tutorial ini dengan file PNG siap‑pakai yang berisi Micro QR (M4) yang mengkodekan teks “ASPOSE”. Pendekatan yang sama berlaku untuk string apa pun, versi QR apa pun, dan format gambar yang didukung.

## Prasyarat

Sebelum menulis kode, pastikan Anda memiliki:

| Persyaratan | Alasan |
|-------------|--------|
| SDK .NET 6.0 atau yang lebih baru | Menyediakan runtime untuk proyek C#. |
| Visual Studio 2022 (atau IDE apa pun yang mendukung .NET) | Mempermudah pembuatan proyek dan debugging. |
| Aspose.BarCode untuk .NET paket NuGet | Menyediakan kelas `BarcodeGenerator` yang digunakan dalam contoh. |
| Izin menulis ke folder target | Diperlukan agar `qrGenerator.Save(...)` berhasil. |

Anda dapat menambahkan paket NuGet dengan perintah CLI berikut:

```bash
dotnet add package Aspose.BarCode
```

> **Tip profesional:** Jika Anda bekerja dalam pipeline CI/CD, pin versi paket untuk menghindari perubahan yang tidak terduga.

## Langkah 1: Inisialisasi generator barcode QR

Baris pertama membuat instance `BarcodeGenerator` yang mengetahui bahwa ia harus menghasilkan kode QR (`EncodeTypes.QR`) dan bahwa payload yang dikodekan adalah string `"ASPOSE"`.

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

// Step 1 – create the QR barcode generator with the desired text
BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, "ASPOSE");
```

**Mengapa ini penting:**  
`EncodeTypes.QR` memberi tahu perpustakaan untuk menggunakan simbol QR. Jika Anda melewatkan argumen ini, generator akan kembali ke default (Code128), dan gambar yang dihasilkan tidak akan dapat dipindai sebagai kode QR.

## Langkah 2: Tentukan ukuran modul (dimensi piksel)

Kode QR terdiri dari modul persegi. Properti `XDimension` mengontrol berapa banyak piksel yang ditempati setiap modul. Mengaturnya ke `4` menghasilkan modul 4 × 4 piksel, yang menyeimbangkan keterbacaan di layar dan ukuran file.

```csharp
// Step 2 – adjust the size of each QR module (pixel dimension)
qrGenerator.Parameters.Barcode.XDimension.Pixels = 4;
```

**Mengapa ini penting:**  
Jika ukuran modul terlalu kecil (mis., 1 piksel), kode dapat menjadi tidak terbaca pada tampilan beresolusi rendah. Sebaliknya, modul yang sangat besar (mis., 10 piksel) memperbesar ukuran gambar tanpa menambah manfaat praktis.

## Langkah 3: Pilih versi Micro QR yang Anda butuhkan

Kode Micro QR hadir dalam empat versi (M1‑M4). Versi M4 dapat menyimpan hingga 35 karakter numerik atau 21 karakter alfanumerik, menjadikannya ideal untuk pengidentifikasi pendek. Baris berikut memaksa generator untuk menggunakan **versi Micro QR M4**.

```csharp
// Step 3 – select the specific Micro QR version (M4) to control data capacity
qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.VersionM4;
```

**Mengapa ini penting:**  
Tanpa secara eksplisit mengatur versi, perpustakaan memilih versi terkecil yang cocok dengan data. Untuk tata letak deterministik—terutama ketika Anda membutuhkan jumlah modul yang diketahui untuk penyelarasan dengan grafik lain—menentukan `VersionM4` menjamin dimensi yang sama setiap kali.

## Langkah 4: Simpan barcode sebagai gambar PNG

Langkah akhir menulis kode QR yang dihasilkan ke disk. PNG bersifat loss‑less, yang mempertahankan tepi tajam yang diperlukan untuk pemindaian yang dapat diandalkan.

```csharp
// Step 4 – save the generated QR code as a PNG image
qrGenerator.Save("YOUR_DIRECTORY/QRVersionM4.png", BarCodeImageFormat.Png);
```

> **Penting:** Ganti `YOUR_DIRECTORY` dengan jalur absolut atau relatif yang ada di mesin yang menjalankan kode. Metode `Save` akan melempar `DirectoryNotFoundException` jika folder tidak ada.

### Output yang Diharapkan

Setelah program dijalankan, Anda akan menemukan file bernama **QRVersionM4.png** di folder target. Membukanya di penampil gambar apa pun menampilkan Micro QR (M4) yang bersih mengkodekan kata “ASPOSE”. Memindai gambar dengan pembaca QR pada smartphone mengembalikan teks yang sama.

![Kode QR yang dihasilkan oleh Aspose.BarCode menampilkan teks “ASPOSE”. Gambar disimpan sebagai file PNG.](/images/qr-version-m4.png){: .center width="250"}

*Teks alt gambar (untuk SEO & aksesibilitas):* **Barcode QR yang dihasilkan dengan Aspose.BarCode menunjukkan cara membuat barcode QR dan menyimpannya sebagai gambar PNG**.

## Contoh lengkap yang dapat dijalankan

Berikut adalah aplikasi konsol mandiri yang menggabungkan keempat langkah. Salin kode ke file `Program.cs` baru, pulihkan paket NuGet, dan jalankan.

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

namespace QrBarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // 1️⃣ Create the QR barcode generator with the desired text
            BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, "ASPOSE");

            // 2️⃣ Adjust the size of each QR module (pixel dimension)
            qrGenerator.Parameters.Barcode.XDimension.Pixels = 4;

            // 3️⃣ Select the specific Micro QR version (M4) to control data capacity
            qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.VersionM4;

            // 4️⃣ Save the generated QR code as a PNG image
            string outputPath = "QRVersionM4.png";
            qrGenerator.Save(outputPath, BarCodeImageFormat.Png);

            Console.WriteLine($"QR barcode saved to {outputPath}");
        }
    }
}
```

**Penjelasan contoh lengkap**

* Pernyataan `using` mengimpor namespace Aspose.BarCode.
* Semua konfigurasi dilakukan melalui properti `Parameters`, yang mengelompokkan pengaturan khusus barcode.
* Metode `Save` menerima dua argumen: nama file (termasuk jalur) dan format gambar yang diinginkan (`BarCodeImageFormat.Png`).

Menjalankan program mencetak:

```
QR barcode saved to QRVersionM4.png
```

dan membuat file gambar di folder yang sama dengan executable.

## Menangani variasi umum

| Situasi | Apa yang diubah | Alasan |
|-----------|----------------|--------|
| **Payload berbeda** | Ganti `"ASPOSE"` dengan string UTF‑8 apa pun (mis., `"https://example.com"`). | Kode QR dapat mengkodekan URL, info kontak, atau teks pendek apa pun. |
| **Versi QR lebih besar** | Atur `qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.Version7;` (atau versi non‑Micro apa pun). | Diperlukan ketika data melebihi kapasitas Micro QR. |
| **Resolusi lebih tinggi** | Tingkatkan `XDimension.Pixels` menjadi `6` atau `8`. | Berguna untuk mencetak pada permukaan besar di mana setiap modul harus terlihat jelas. |
| **Format gambar berbeda** | Gunakan `BarCodeImageFormat.Jpeg` atau `BarCodeImageFormat.Bmp`. | JPEG mengurangi ukuran file untuk penggunaan web, BMP mungkin diperlukan oleh sistem lama. |
| **Latar belakang transparan** | Set `qrGenerator.Parameters.Barcode.BackgroundColor = Color.Transparent;`. | Memungkinkan kode QR ditempatkan di atas elemen UI berwarna tanpa kotak putih. |

### Pertimbangan kasus tepi

* **Izin direktori:** Jika aplikasi berjalan di bawah akun layanan terbatas, pastikan folder target memberikan izin menulis.
* **Karakter Unicode:** Aspose.BarCode mendukung UTF‑8, tetapi beberapa pemindai lama mungkin tidak menangani skrip tertentu. Uji dengan perangkat keras pemindai yang dimaksud.
* **Pemilihan versi otomatis:** Ketika Anda mengabaikan pengaturan `QrVersion`, perpustakaan memilih versi terkecil yang cocok. Ini nyaman untuk data dinamis tetapi membuat ukuran gambar akhir tidak dapat diprediksi.

## Praktik terbaik untuk kode produksi

1. **Validasi panjang input** sebelum menetapkannya ke generator. Jika string melebihi kapasitas versi yang dipilih, perpustakaan akan melempar pengecualian.
2. **Bungkus proses pembuatan dalam blok `try/catch`** untuk menampilkan kesalahan yang berarti (mis., kehabisan memori, jalur tidak valid).
3. **Cache generator** jika Anda perlu menghasilkan banyak QR code dengan pengaturan yang sama; hanya string payload yang perlu diubah.
4. **Dispose generator** setelah selesai (ia mengimplementasikan `IDisposable`) untuk membebaskan sumber daya native:

```csharp
   using (BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, data))
   {
       // configuration and Save calls
   }
   ```

## Kesimpulan

Anda sekarang tahu cara **membuat barcode QR**, mengontrol ukurannya, memilih versi **Micro QR**, dan **membuat file gambar QR** dalam C#. Dengan mengikuti empat langkah—inisialisasi, penentuan ukuran modul, pemilihan versi, dan penyimpanan—Anda dapat menyematkan QR code di mana saja aplikasi Anda membutuhkannya, mulai dari lampiran email hingga overlay di layar.

Selanjutnya, jelajahi topik terkait seperti **cara menghasilkan QR** kode dengan tingkat koreksi kesalahan yang berbeda, menyematkan logo di dalam simbol QR, atau menghasilkan QR image secara batch dari daftar CSV. Masing‑masing ini dibangun di atas dasar yang dibahas di sini dan dapat diimplementasikan dengan API Aspose.BarCode yang sama.

Silakan bereksperimen dengan modul yang lebih besar, format alternatif, atau sumber data dinamis. Jika Anda memiliki pertanyaan, dokumentasi Aspose.BarCode dan forum komunitas menyediakan contoh terperinci serta tips pemecahan masalah. Selamat coding!

## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik yang sangat terkait yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber menyertakan contoh kode lengkap yang berfungsi dengan penjelasan langkah demi langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda.

- [Cara membuat gambar barcode dengan Aspose.Barcode – panduan langkah demi langkah](/barcode/english/python-java/general/how-to-create-barcode-image-with-aspose-barcode-step-by-step/)
- [Buat gambar barcode dan simpan dalam format PNG di C# dengan Aspose.BarCode](/barcode/english/net/one-dimensional-barcode-types/create-barcode-image-and-save-png-format-in-c/)
- [Cara membuat barcode micro pdf417 dan menghasilkan PNG di C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-and-generate-png-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}