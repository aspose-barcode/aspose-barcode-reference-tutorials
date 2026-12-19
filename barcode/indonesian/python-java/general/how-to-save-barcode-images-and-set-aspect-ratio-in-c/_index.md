---
category: general
date: 2026-12-19
description: Pelajari cara menyimpan gambar barcode di C# dan cara mengatur rasio
  aspek untuk barcode DataBar Stacked Omnidirectional dengan contoh lengkap yang dapat
  dijalankan.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to save barcode
- how to set aspect ratio
- DataBar Stacked Omnidirectional barcode
- C# barcode generation
- barcode image format
language: id
lastmod: 2026-12-19
og_description: Cara menyimpan gambar barcode di C# dan cara mengatur rasio aspek
  untuk barcode DataBar Stacked Omnidirectional – panduan langkah demi langkah dengan
  kode lengkap.
og_image_alt: Example showing how to save barcode image with aspect ratio 15
og_title: Cara menyimpan gambar barcode dan mengatur rasio aspek di C#
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: Learn how to save barcode images in C# and how to set aspect ratio
    for DataBar Stacked Omnidirectional barcodes with a complete, runnable example.
  headline: How to save barcode images and set aspect ratio in C#
  type: TechArticle
tags:
- barcode
- C#
- Aspose.BarCode
title: Cara menyimpan gambar barcode dan mengatur rasio aspek di C#
url: /id/python-java/general/how-to-save-barcode-images-and-set-aspect-ratio-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cara menyimpan gambar barcode dan mengatur rasio aspek di C#

Jika Anda perlu mengetahui **cara menyimpan barcode** dalam bentuk gambar di C#, panduan ini menunjukkan langkah‑langkah tepatnya. Kami juga akan membahas **cara mengatur rasio aspek** untuk barcode DataBar Stacked Omnidirectional, sehingga Anda dapat mengontrol kepadatan visual simbol yang dihasilkan. Pada akhir tutorial Anda akan memiliki dua file PNG—masing‑masing dengan rasio aspek yang berbeda—tersimpan di folder pilihan Anda.

Tutorial ini mengasumsikan Anda memiliki versi terbaru dari pustaka Aspose.BarCode untuk .NET dan pemahaman dasar tentang C#. Tidak diperlukan layanan eksternal; semuanya berjalan secara lokal. Anda akan belajar cara:

* Mendefinisikan direktori output dengan aman.
* Menghasilkan barcode DataBar Stacked Omnidirectional dengan data contoh.
* Menyesuaikan lebar bar terkecil (X‑Dimension) untuk tampilan yang tajam.
* Mengubah **rasio aspek** simbol DataBar.
* Menyimpan barcode sebagai file PNG menggunakan format gambar yang tepat.

---

## Cara menyimpan gambar barcode di C#

Langkah pertama adalah menyiapkan lingkungan untuk menyimpan file. Kode di bawah ini membuat folder output jika belum ada, kemudian menginisialisasi generator barcode.

```csharp
using System;
using System.IO;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Step 1: Define the output folder and ensure it exists
        string outputFolder = Path.Combine(
            Environment.GetFolderPath(Environment.SpecialFolder.Desktop),
            "Barcodes");

        if (!Directory.Exists(outputFolder))
        {
            Directory.CreateDirectory(outputFolder);
        }

        // Step 2: Create a DataBar Stacked Omnidirectional barcode generator
        BarcodeGenerator barcode = new BarcodeGenerator(
            EncodeTypes.DatabarStackedOmniDirectional,
            "(01)12345678901231");

        // Step 3: Set the smallest bar width (X‑Dimension) to 2 pixels
        barcode.Parameters.Barcode.XDimension.Pixels = 2;

        // The remaining steps are explained in the next section.
    }
}
```

**Mengapa ini penting:**  
*Membuat folder secara programatik* mencegah `FileNotFoundException` saat Anda memanggil `Save`. Pengaturan `XDimension` mengontrol lebar bar minimum, yang secara langsung memengaruhi keterbacaan gambar yang disimpan.

---

## Cara mengatur rasio aspek untuk barcode DataBar

Simbol DataBar memungkinkan Anda mengontrol hubungan tinggi‑dengan‑lebar melalui properti **AspectRatio**. Mengubah nilai ini mengubah seberapa “tinggi” barcode terlihat tanpa memengaruhi data yang dikodekan.

```csharp
        // Step 4: Set aspect ratio to 15 and save the first image
        barcode.Parameters.Barcode.DataBar.AspectRatio = 15;
        string file15 = Path.Combine(outputFolder, "DatabarAspectRatio15.png");
        barcode.Save(file15, BarCodeImageFormat.Png);

        // Step 5: Change aspect ratio to 30 and save the second image
        barcode.Parameters.Barcode.DataBar.AspectRatio = 30;
        string file30 = Path.Combine(outputFolder, "DatabarAspectRatio30.png");
        barcode.Save(file30, BarCodeImageFormat.Png);

        Console.WriteLine($"Barcodes saved to: {outputFolder}");
    }
}
```

**Mengapa Anda harus mengatur rasio aspek:**  
Rasio aspek default dapat menghasilkan barcode yang tampak terlalu terkompresi untuk pemindai atau proses pencetakan tertentu. Dengan menyesuaikan rasio, Anda dapat:

* Menambah ruang vertikal untuk toleransi pemindai yang lebih baik (`AspectRatio = 30`).
* Mengurangi ruang vertikal ketika Anda membutuhkan label yang kompak (`AspectRatio = 15`).

**Tips kasus tepi:** Nilai di luar rentang 10–40 dapat menyebabkan distorsi atau kesalahan rendering. Selalu uji gambar yang dihasilkan dengan pemindai target Anda.

---

## Contoh lengkap yang dapat dijalankan

Berikut adalah program lengkap yang dapat Anda salin, tempel, dan jalankan. Program ini mencakup semua direktif `using` yang diperlukan, penanganan folder, konfigurasi barcode, dan logika penyimpanan.

```csharp
using System;
using System.IO;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Define and create the output folder
        string outputFolder = Path.Combine(
            Environment.GetFolderPath(Environment.SpecialFolder.Desktop),
            "Barcodes");

        if (!Directory.Exists(outputFolder))
        {
            Directory.CreateDirectory(outputFolder);
        }

        // Initialize the barcode generator with sample GTIN data
        BarcodeGenerator barcode = new BarcodeGenerator(
            EncodeTypes.DatabarStackedOmniDirectional,
            "(01)12345678901231");

        // Set the smallest bar width to 2 pixels for crisp edges
        barcode.Parameters.Barcode.XDimension.Pixels = 2;

        // First image – aspect ratio 15
        barcode.Parameters.Barcode.DataBar.AspectRatio = 15;
        string file15 = Path.Combine(outputFolder, "DatabarAspectRatio15.png");
        barcode.Save(file15, BarCodeImageFormat.Png);

        // Second image – aspect ratio 30
        barcode.Parameters.Barcode.DataBar.AspectRatio = 30;
        string file30 = Path.Combine(outputFolder, "DatabarAspectRatio30.png");
        barcode.Save(file30, BarCodeImageFormat.Png);

        Console.WriteLine($"Barcodes saved to: {outputFolder}");
    }
}
```

**Output yang diharapkan**

Menjalankan program akan membuat dua file PNG di `~/Desktop/Barcodes`:

* `DatabarAspectRatio15.png` – barcode yang relatif kompak.
* `DatabarAspectRatio30.png` – barcode yang lebih tinggi dengan padding vertikal lebih banyak.

Kedua file berisi data yang sama `(01)12345678901231` dan dapat dipindai oleh pembaca yang kompatibel dengan DataBar.

---

## Kesalahan umum dan tips praktis

| Masalah | Cara menghindari / memperbaiki |
|-------|--------------------|
| **Folder output tidak ada** | Gunakan `Directory.CreateDirectory` seperti yang ditunjukkan; metode ini idempotent. |
| **Izin menulis tidak cukup** | Simpan ke lokasi yang dapat ditulis pengguna (misalnya Desktop atau `Environment.SpecialFolder.MyDocuments`). |
| **Format gambar tidak tepat** | `BarCodeImageFormat.Png` menghasilkan gambar lossless; beralih ke `Jpeg` hanya jika ukuran file menjadi perhatian. |
| **Rasio aspek di luar rentang** | Jaga nilai antara 10 dan 40; uji dengan pemindai Anda untuk menemukan rasio optimal. |
| **Barcode terlihat buram** | Tingkatkan `XDimension.Pixels` (misalnya menjadi 3 atau 4) untuk resolusi lebih tinggi, terutama untuk media cetak. |

---

## Kesimpulan

Anda kini mengetahui **cara menyimpan barcode** dalam bentuk gambar di C# dan **cara mengatur rasio aspek** untuk simbol DataBar Stacked Omnidirectional. Contoh lengkap menunjukkan persiapan folder, pembuatan barcode, manipulasi rasio‑aspek, dan penyimpanan file—semuanya dalam satu program mandiri.

Dari sini Anda dapat menjelajahi:

* Menghasilkan tipe barcode lain (`EncodeTypes.QR`, `EncodeTypes.Code128`, dll.).
* Mengekspor ke format tambahan (`BarCodeImageFormat.Jpeg`, `BarCodeImageFormat.Svg`).
* Menyesuaikan `XDimension` secara dinamis berdasarkan resolusi output.
* Mengintegrasikan gambar yang dihasilkan ke dalam PDF atau laporan.

Silakan bereksperimen dengan rasio aspek dan format gambar yang berbeda untuk menyesuaikan kebutuhan pemindaian proyek Anda. Selamat coding!

## Apa yang Harus Anda Pelajari Selanjutnya?

- [Cara menghasilkan gambar barcode di C# dengan DataBar Stacked Omni‑Directional](/barcode/english/python-java/general/how-to-generate-barcode-image-in-c-with-databar-stacked-omni/)
- [Cara membuat gambar barcode dan mengatur rasio aspeknya di C#](/barcode/english/python-java/general/how-to-create-barcode-image-and-adjust-its-aspect-ratio-in-c/)
- [Cara menyimpan gambar barcode di C# menggunakan API BarcodeGenerator](/barcode/english/python-java/general/how-to-save-barcode-images-in-c-using-the-barcodegenerator-a/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}