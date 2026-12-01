---
category: general
date: 2026-11-30
description: Simpan gambar QR di C# dengan mengatur mode QR, menyesuaikan barcode,
  dan membuat kode QR yang diperluas dengan teks UTF‑8.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- save QR image
- how set QR mode
- how customize QR
- create extended QR code
- how to add UTF8
language: id
lastmod: 2026-11-30
og_description: Simpan gambar QR di C# dengan mengatur mode QR, menyesuaikan barcode,
  dan menambahkan teks UTF‑8 untuk membuat kode QR yang diperluas.
og_image_alt: Screenshot showing a saved QR image generated with custom mode and extended
  text
og_title: Simpan gambar QR dengan mode khusus di C#
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Save QR image in C# by setting QR mode, customizing the barcode, and
    creating an extended QR code with UTF‑8 text.
  headline: Save QR image with custom mode and extended text in C#
  type: TechArticle
- description: Save QR image in C# by setting QR mode, customizing the barcode, and
    creating an extended QR code with UTF‑8 text.
  name: Save QR image with custom mode and extended text in C#
  steps:
  - name: Prerequisites
    text: '- .NET 6.0 or later (the sample targets .NET 6) - Aspose.BarCode for .NET
      NuGet package (`Install-Package Aspose.BarCode`) - An IDE or editor of your
      choice (Visual Studio, VS Code, Rider, etc.)'
  - name: Full source code
    text: '```csharp using System; using Aspose.BarCode.Generation; using Aspose.BarCode.Encoding;'
  - name: How to set QR mode for extended codetext
    text: 'The QR specification defines several encoding modes (Numeric, Alphanumeric,
      Byte, Kanji). When you need to mix character sets, you must enable the **ExtendedCodetext**
      mode:'
  - name: How to customize QR appearance
    text: 'Customizing a QR code is more than just changing its size. You can control:'
  - name: Create extended QR code with multiple encodings
    text: 'The `QrExtCodetextBuilder` abstracts the low‑level ECI syntax. Each call
      to `AddECICodetext` creates a segment:'
  - name: How to add UTF‑8 text to a QR code
    text: 'Adding UTF‑8 is a single line:'
  - name: Verify that the image was saved
    text: 'After running the program, you should see a file named `QrEncodeModeExtendedCodetext.png`
      in the execution directory. Opening the file reveals a QR symbol with three
      distinct text blocks encoded inside it. Scanning the code with a modern QR reader
      displays:'
  type: HowTo
tags:
- QR code
- C#
- Aspose.BarCode
- barcode generation
title: Simpan gambar QR dengan mode khusus dan teks yang diperluas di C#
url: /id/python-java/general/save-qr-image-with-custom-mode-and-extended-text-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Simpan gambar QR dengan mode khusus dan teks yang diperluas di C#

Jika Anda perlu **menyimpan gambar QR** sambil mengontrol mode enkoding, panduan ini menunjukkan secara tepat cara melakukannya. Anda akan belajar cara mengatur mode QR, menyesuaikan tampilan barcode, dan membuat QR code yang diperluas yang menggabungkan beberapa set karakter—termasuk teks UTF‑8.

Membuat QR code yang berisi enkoding berbeda berguna ketika Anda ingin menyematkan data multibahasa dalam satu simbol. Contoh di bawah menggunakan pustaka Aspose.BarCode untuk .NET, namun konsepnya berlaku untuk API pembuatan QR apa pun yang mendukung codetext yang diperluas.

## Simpan gambar QR – panduan langkah demi langkah

Bagian-bagian berikut akan memandu Anda melalui setiap tindakan yang diperlukan. Setiap potongan kode lengkap dan siap dijalankan.

### Prasyarat

- .NET 6.0 atau yang lebih baru (contoh menargetkan .NET 6)
- Paket NuGet Aspose.BarCode untuk .NET (`Install-Package Aspose.BarCode`)
- IDE atau editor pilihan Anda (Visual Studio, VS Code, Rider, dll.)

### Kode sumber lengkap

```csharp
using System;
using Aspose.BarCode.Generation;
using Aspose.BarCode.Encoding;

namespace QRCodeDemo
{
    class Program
    {
        static void Main()
        {
            // Step 1: Build an extended codetext that mixes several encodings
            QrExtCodetextBuilder qrBuilder = new QrExtCodetextBuilder();

            // Add an ECI segment for Windows‑1251 (Cyrillic) text
            qrBuilder.AddECICodetext(ECIEncodings.Win1251, "Aspose");

            // Add an ECI segment for UTF‑8 text – this answers the “how to add UTF8” question
            qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");

            // Add an ECI segment for UTF‑16BE text
            qrBuilder.AddECICodetext(ECIEncodings.UTF16BE, "を行く");

            // Append plain (non‑ECI) text at the end of the QR code
            qrBuilder.AddPlainCodetext("!!!");

            // Step 2: Create a QR barcode generator using the extended codetext
            BarcodeGenerator generator = new BarcodeGenerator(
                EncodeTypes.QR,
                qrBuilder.GetExtendedCodetext()
            );

            // Step 3: Configure the QR mode – this shows “how set QR mode”
            generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ExtendedCodetext;

            // Step 4: Customize visual appearance – this demonstrates “how customize QR”
            generator.Parameters.Barcode.XDimension.Pixels = 4; // size of a single module
            generator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "ExtendedCodetext mode";

            // Step 5: Save the generated QR code image – the core “save QR image” operation
            string outputPath = "QrEncodeModeExtendedCodetext.png";
            generator.Save(outputPath, BarCodeImageFormat.Png);

            Console.WriteLine($"QR code saved to {outputPath}");
        }
    }
}
```

**Apa yang dilakukan program**

1. **Membuat builder untuk teks QR yang diperluas** – `QrExtCodetextBuilder` memungkinkan Anda menggabungkan beberapa segmen ECI (Extended Channel Interpretations).
2. **Menambahkan ECI** untuk Windows‑1251, UTF‑8, dan UTF‑16BE, menunjukkan secara tepat **cara menambahkan UTF8** teks bersama enkoding lain.
3. **Menambahkan teks biasa** (`"!!!"`) yang tidak memerlukan penanda ECI.
4. **Membuat instance `BarcodeGenerator`** dengan `EncodeTypes.QR` dan codetext yang digabungkan.
5. **Mengatur mode enkoding QR** ke `ExtendedCodetext`, menjawab **cara mengatur mode QR**.
6. **Menyesuaikan barcode** – ukuran piksel dan teks tampilan yang dapat dibaca manusia menggambarkan **cara menyesuaikan QR**.
7. **Menyimpan gambar QR** sebagai file PNG, memenuhi tujuan utama **menyimpan gambar QR**.

### Cara mengatur mode QR untuk codetext yang diperluas

Spesifikasi QR mendefinisikan beberapa mode enkoding (Numeric, Alphanumeric, Byte, Kanji). Ketika Anda perlu mencampur set karakter, Anda harus mengaktifkan mode **ExtendedCodetext**:

```csharp
generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ExtendedCodetext;
```

Mengatur properti ini memberi tahu generator untuk menghormati penanda ECI yang Anda tambahkan dengan `QrExtCodetextBuilder`. Tanpa mode ini, pustaka akan memperlakukan seluruh string sebagai satu urutan byte, sehingga kehilangan tata letak multibahasa yang dimaksud.

### Cara menyesuaikan tampilan QR

Menyesuaikan QR code lebih dari sekadar mengubah ukurannya. Anda dapat mengontrol:

| Properti                               | Efek |
|----------------------------------------|------|
| `XDimension.Pixels`                    | Lebar satu modul QR (pixel) |
| `CodeTextParameters.TwoDDisplayText`  | Teks yang ditampilkan di bawah simbol QR |
| `BarCodeColor` (optional)             | Warna latar depan bar |
| `BackgroundColor` (optional)          | Warna latar belakang |

Example from the code:

```csharp
generator.Parameters.Barcode.XDimension.Pixels = 4;
generator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "ExtendedCodetext mode";
```

Pengaturan ini memberikan QR code yang dapat dipindai dan secara estetika selaras dengan UI Anda.

### Buat QR code yang diperluas dengan beberapa enkoding

`QrExtCodetextBuilder` menyederhanakan sintaks ECI tingkat rendah. Setiap pemanggilan `AddECICodetext` membuat sebuah segmen:

```csharp
qrBuilder.AddECICodetext(ECIEncodings.Win1251, "Aspose");
qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");
qrBuilder.AddECICodetext(ECIEncodings.UTF16BE, "を行く");
```

- **Win1251** – berguna untuk skrip Cyrillic.
- **UTF‑8** – mencakup sebagian besar bahasa modern, itulah mengapa Anda sering menanyakan **cara menambahkan UTF8**.
- **UTF‑16BE** – diperlukan untuk karakter Asia Timur tertentu.

Ketika `GetExtendedCodetext()` dipanggil, builder mengembalikan satu string yang berisi penanda ECI yang sesuai. Generator QR kemudian menyisipkan setiap segmen persis seperti yang Anda definisikan.

### Cara menambahkan teks UTF‑8 ke QR code

Menambahkan UTF‑8 hanya satu baris:

```csharp
qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");
```

Karena generator QR sudah berada dalam mode **ExtendedCodetext**, segmen UTF‑8 dienkode menggunakan identifier ECI yang benar (26). Ini memastikan pemindai yang memahami ECI akan mendekode teks dengan benar.

### Verifikasi bahwa gambar telah disimpan

Setelah menjalankan program, Anda harus melihat file bernama `QrEncodeModeExtendedCodetext.png` di direktori eksekusi. Membuka file tersebut menampilkan simbol QR dengan tiga blok teks terpisah yang dienkode di dalamnya. Memindai kode dengan pembaca QR modern menampilkan:

```
Aspose
常に先
を行く!!!
```

Jika file tidak ada, periksa kembali bahwa aplikasi memiliki izin menulis ke folder target.

## Kesalahan umum dan tips profesional

- **Jangan lupa mengatur `QrEncodeMode`** – tanpa ini, penanda ECI diabaikan dan QR menjadi aliran byte biasa.
- **Ukuran piksel penting** – nilai di bawah 2 px dapat membuat simbol tidak dapat dibaca pada tampilan beresolusi rendah.
- **UTF‑8 vs UTF‑16** – pilih UTF‑8 kecuali Anda memiliki kebutuhan khusus untuk UTF‑16, karena UTF‑8 menghasilkan simbol QR yang lebih kecil.
- **Pengujian** – selalu uji QR code yang dihasilkan dengan setidaknya dua aplikasi pemindai berbeda (mis., Kamera Android, ZXing) untuk memastikan semua segmen ECI diinterpretasikan dengan benar.

## Kesimpulan

Anda kini tahu cara **menyimpan gambar QR** sambil mengontrol mode QR, menyesuaikan properti visual, dan membangun **QR code yang diperluas** yang menggabungkan beberapa enkoding karakter—termasuk **cara menambahkan UTF8** teks. Contoh lengkap menunjukkan setiap langkah mulai dari membangun codetext yang diperluas hingga menyimpan file PNG akhir.

Dari sini Anda dapat menjelajahi:

- Menambahkan tingkat koreksi kesalahan (`generator.Parameters.Barcode.QR.ErrorLevel`)
- Menyematkan logo atau gambar di dalam simbol QR
- Menghasilkan barcode 2‑D lainnya (DataMatrix, Aztec) dengan teknik teks yang diperluas serupa

Silakan bereksperimen dengan berbagai ECI, ukuran modul, dan warna untuk menyesuaikan merek aplikasi Anda. Selamat coding!

## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik yang terkait erat dan membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber mencakup contoh kode lengkap yang berfungsi dengan penjelasan langkah demi langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda.

- [How to save barcode as an image – complete C# guide](/barcode/english/net/compact-pdf417-encoding/how-to-save-barcode-as-an-image-complete-c-guide/)
- [Create barcode image and save PNG format in C# with Aspose.BarCode](/barcode/english/net/one-dimensional-barcode-types/create-barcode-image-and-save-png-format-in-c/)
- [How to Generate QR Code Image in Python with Aspose.Barcode – Full Guide](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}