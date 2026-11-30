---
category: general
date: 2026-11-30
description: Tutorial generator barcode QR bytes menunjukkan cara mengkodekan data
  byte mentah dan menyesuaikan ukuran kode QR menggunakan Aspose.BarCode di C#. Pelajari
  langkah demi langkah.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- barcode generator qr bytes
- customize qr code size
language: id
lastmod: 2026-11-30
og_description: Tutorial barcode generator QR bytes menjelaskan cara mengkodekan byte
  mentah dan menyesuaikan ukuran QR code dengan Aspose.BarCode. Ikuti contoh lengkap
  C#.
og_image_alt: barcode generator QR bytes example showing a generated QR code in C#
og_title: Generator barcode QR byte di C# – panduan lengkap
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: barcode generator qr bytes tutorial shows how to encode raw byte data
    and customize QR code size using Aspose.BarCode in C#. Learn step‑by‑step.
  headline: How to use barcode generator QR bytes in C#
  type: TechArticle
- description: barcode generator qr bytes tutorial shows how to encode raw byte data
    and customize QR code size using Aspose.BarCode in C#. Learn step‑by‑step.
  name: How to use barcode generator QR bytes in C#
  steps:
  - name: '**Define raw bytes** – The `rawBytes` array contains the exact byte values
      you want the QR code to represent. Using the *bytes* mode ensures no character‑set
      conversion alters the data.'
    text: '**Define raw bytes** – The `rawBytes` array contains the exact byte values
      you want the QR code to represent. Using the *bytes* mode ensures no character‑set
      conversion alters the data.'
  - name: '**Convert to a string** – Aspose.BarCode expects a `string` input. The
      `StringBuilder` loop casts each byte to a `char` and builds the string without
      changing the underlying values.'
    text: '**Convert to a string** – Aspose.BarCode expects a `string` input. The
      `StringBuilder` loop casts each byte to a `char` and builds the string without
      changing the underlying values.'
  - name: '**Instantiate `BarcodeGenerator`** – The constructor receives `EncodeTypes.QR`
      to indicate a QR barcode and the `dataToEncode` string.'
    text: '**Instantiate `BarcodeGenerator`** – The constructor receives `EncodeTypes.QR`
      to indicate a QR barcode and the `dataToEncode` string.'
  - name: '**Customize QR code size** – `XDimension.Pixels` controls how many pixels
      each QR module occupies. Increasing this value makes the QR code larger and
      easier to scan on low‑resolution displays. The default is 2 pixels; setting
      it to 4 pixels doubles the overall size.'
    text: '**Customize QR code size** – `XDimension.Pixels` controls how many pixels
      each QR module occupies. Increasing this value makes the QR code larger and
      easier to scan on low‑resolution displays. The default is 2 pixels; setting
      it to 4 pixels doubles the overall size.'
  - name: '**Set encode mode to Bytes** – `QrEncodeMode.Bytes` tells the generator
      to treat the input as raw bytes rather than trying to interpret it as text or
      numeric data.'
    text: '**Set encode mode to Bytes** – `QrEncodeMode.Bytes` tells the generator
      to treat the input as raw bytes rather than trying to interpret it as text or
      numeric data.'
  - name: '**Add a label** – `TwoDDisplayText` places a human‑readable caption underneath
      the QR symbol, which can be useful for debugging or user interfaces.'
    text: '**Add a label** – `TwoDDisplayText` places a human‑readable caption underneath
      the QR symbol, which can be useful for debugging or user interfaces.'
  - name: '**Save as PNG** – The `Save` method writes the QR code to a file. You can
      change the format to `Jpeg`, `Bmp`, or `Svg` by using a different `BarCodeImageFormat`
      value.'
    text: '**Save as PNG** – The `Save` method writes the QR code to a file. You can
      change the format to `Jpeg`, `Bmp`, or `Svg` by using a different `BarCodeImageFormat`
      value.'
  type: HowTo
- questions:
  - answer: The generator will produce a QR code that encodes an empty string. Scanners
      return no data, which is a valid outcome. You may want to validate the input
      before creating the barcode.
    question: What if the byte array is empty?
  - answer: QR codes support mixed modes, but when you set `QrEncodeMode.Bytes`, the
      library treats the entire payload as raw bytes. To mix, keep the mode at `Auto`
      and let the library decide.
    question: Can I combine bytes with text?
  - answer: Use `qrGenerator.Parameters.Barcode.QR.ErrorLevel = QRCorrectionLevel.High;`
      (or `Medium`, `Quartile`, `Low`). Higher correction levels increase resilience
      to damage but reduce data capacity.
    question: How do I change the error‑correction level?
  - answer: No. Replace `BarCodeImageFormat.Png` with `Jpeg`, `Bmp`, or `Svg` depending
      on your downstream requirements.
    question: Is the PNG format mandatory?
  type: FAQPage
tags:
- QR code
- barcode
- C#
title: Cara menggunakan byte QR generator barcode di C#
url: /id/python-java/general/how-to-use-barcode-generator-qr-bytes-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cara menggunakan barcode generator QR bytes di C#

Jika Anda perlu bekerja dengan data byte mentah dalam barcode QR, pendekatan **barcode generator QR bytes** memungkinkan Anda meng‑encode tepat apa yang Anda berikan. Tutorial ini memandu Anda membuat kode QR dari array byte dan **menyesuaikan ukuran kode QR** di C#.

Anda akan belajar cara menyiapkan payload byte, mengonfigurasi generator, menyesuaikan dimensi modul, dan menyimpan hasilnya sebagai gambar. Panduan ini mengasumsikan Anda telah menginstal library Aspose.BarCode untuk .NET dan memiliki pemahaman dasar tentang sintaks C#.

## Apa yang Anda butuhkan

- .NET 6.0 atau lebih baru (kode ini juga bekerja dengan .NET Framework 4.6+)
- Aspose.BarCode untuk .NET (paket NuGet `Aspose.BarCode`)
- IDE apa pun yang mendukung C# (Visual Studio, Rider, VS Code, dll.)

Memiliki prasyarat ini memastikan contoh dapat dikompilasi tanpa konfigurasi tambahan.

## Cara menggunakan barcode generator QR bytes di C#

Berikut adalah program lengkap yang dapat dijalankan yang mendemonstrasikan alur kerja **barcode generator QR bytes** dan menunjukkan cara **menyesuaikan ukuran kode QR**.

```csharp
using System;
using System.Text;
using Aspose.BarCode.Generation;

namespace QrBytesExample
{
    class Program
    {
        static void Main()
        {
            // Step 1: Define the raw data to encode (bytes mode)
            byte[] rawBytes = { 0xFF, 0xFE, 0xFD, 0xFC, 0xFB, 0xFA, 0xF9 };

            // Step 2: Convert the byte array to a string that the generator can consume
            StringBuilder sb = new StringBuilder();
            foreach (byte b in rawBytes)
                sb.Append((char)b);
            string dataToEncode = sb.ToString();

            // Step 3: Create a QR barcode generator with the prepared data
            BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, dataToEncode);

            // Step 4: Adjust the size of the QR modules (pixels per module)
            // This is where we **customize QR code size**.
            qrGenerator.Parameters.Barcode.XDimension.Pixels = 4; // 4 pixels per module

            // Step 5: Set the encoding mode to Bytes so the raw byte values are used directly
            qrGenerator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.Bytes;

            // Step 6: Provide a human‑readable label that will appear below the QR code
            qrGenerator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "Bytes mode";

            // Step 7: Save the generated QR code as a PNG image
            qrGenerator.Save("QrEncodeModeBytes.png", BarCodeImageFormat.Png);

            Console.WriteLine("QR code generated successfully: QrEncodeModeBytes.png");
        }
    }
}
```

### Penjelasan setiap langkah

1. **Define raw bytes** – Array `rawBytes` berisi nilai byte tepat yang ingin Anda representasikan dalam kode QR. Menggunakan mode *bytes* memastikan tidak ada konversi set karakter yang mengubah data.  
2. **Convert to a string** – Aspose.BarCode mengharapkan input berupa `string`. Loop `StringBuilder` meng‑cast setiap byte menjadi `char` dan membangun string tanpa mengubah nilai dasarnya.  
3. **Instantiate `BarcodeGenerator`** – Konstruktor menerima `EncodeTypes.QR` untuk menunjukkan barcode QR dan string `dataToEncode`.  
4. **Customize QR code size** – `XDimension.Pixels` mengontrol berapa banyak piksel yang ditempati setiap modul QR. Meningkatkan nilai ini membuat kode QR lebih besar dan lebih mudah dipindai pada tampilan beresolusi rendah. Nilai default adalah 2 piksel; mengatur menjadi 4 piksel menggandakan ukuran keseluruhan.  
5. **Set encode mode to Bytes** – `QrEncodeMode.Bytes` memberi tahu generator untuk memperlakukan input sebagai byte mentah alih‑alih mencoba menginterpretasikannya sebagai teks atau data numerik.  
6. **Add a label** – `TwoDDisplayText` menempatkan keterangan yang dapat dibaca manusia di bawah simbol QR, yang dapat berguna untuk debugging atau antarmuka pengguna.  
7. **Save as PNG** – Metode `Save` menulis kode QR ke sebuah file. Anda dapat mengubah format menjadi `Jpeg`, `Bmp`, atau `Svg` dengan menggunakan nilai `BarCodeImageFormat` yang berbeda.  

#### Output yang diharapkan

Menjalankan program akan membuat file bernama **QrEncodeModeBytes.png** di folder output proyek. Gambar tersebut berisi kode QR yang, ketika dipindai, menghasilkan urutan byte asli. Keterangan “Bytes mode” muncul di bawah simbol.

![barcode generator QR bytes example](images/qr-example.png){: .align-center alt="barcode generator QR bytes example"}

## Sesuaikan ukuran QR code dengan XDimension

Ukuran kode QR ditentukan oleh dua faktor:

| Faktor                         | Cara menyesuaikan                                 |
|--------------------------------|---------------------------------------------------|
| **Module pixel size**          | `qrGenerator.Parameters.Barcode.XDimension.Pixels = <int>` |
| **Overall image dimensions**  | Gunakan `qrGenerator.Save(..., BarCodeImageFormat.Png, new Size(width, height))` (opsional) |

Meningkatkan `Pixels` dari default **2** ke **4** (seperti yang ditunjukkan dalam contoh) menggandakan lebar dan tinggi matriks QR. Jika Anda membutuhkan kode QR yang sesuai dengan area cetak tertentu, coba nilai antara **2** dan **10**. Nilai yang lebih besar meningkatkan keterbacaan pada layar tetapi meningkatkan ukuran file.

**Pro tip:** Saat Anda berencana menyematkan kode QR dalam PDF atau mencetaknya pada label, atur `Pixels` ke nilai yang cocok dengan DPI target. Untuk pencetakan 300 DPI, ukuran piksel **6** atau **8** biasanya menghasilkan hasil yang tajam.

## Menangani kasus tepi dan pertanyaan umum

- **What if the byte array is empty?**  
  Generator akan menghasilkan kode QR yang meng‑encode string kosong. Pemindai tidak mengembalikan data, yang merupakan hasil yang valid. Anda mungkin ingin memvalidasi input sebelum membuat barcode.  

- **Can I combine bytes with text?**  
  Kode QR mendukung mode campuran, tetapi ketika Anda mengatur `QrEncodeMode.Bytes`, library memperlakukan seluruh payload sebagai byte mentah. Untuk mencampur, biarkan mode pada `Auto` dan biarkan library yang memutuskan.  

- **How do I change the error‑correction level?**  
  Gunakan `qrGenerator.Parameters.Barcode.QR.ErrorLevel = QRCorrectionLevel.High;` (atau `Medium`, `Quartile`, `Low`). Level koreksi yang lebih tinggi meningkatkan ketahanan terhadap kerusakan tetapi mengurangi kapasitas data.  

- **Is the PNG format mandatory?**  
  Tidak. Ganti `BarCodeImageFormat.Png` dengan `Jpeg`, `Bmp`, atau `Svg` tergantung pada kebutuhan Anda selanjutnya.  

## Daftar sumber lengkap

Untuk kemudahan, berikut seluruh program dalam satu blok. Salin ke proyek konsol baru, tambahkan paket NuGet Aspose.BarCode, dan jalankan.

```csharp
using System;
using System.Text;
using Aspose.BarCode.Generation;

namespace QrBytesExample
{
    class Program
    {
        static void Main()
        {
            byte[] rawBytes = { 0xFF, 0xFE, 0xFD, 0xFC, 0xFB, 0xFA, 0xF9 };
            StringBuilder sb = new StringBuilder();
            foreach (byte b in rawBytes)
                sb.Append((char)b);
            string dataToEncode = sb.ToString();

            BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, dataToEncode);
            qrGenerator.Parameters.Barcode.XDimension.Pixels = 4;
            qrGenerator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.Bytes;
            qrGenerator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "Bytes mode";
            qrGenerator.Save("QrEncodeModeBytes.png", BarCodeImageFormat.Png);

            Console.WriteLine("QR code generated successfully: QrEncodeModeBytes.png");
        }
    }
}
```

## Kesimpulan

Anda kini memiliki solusi **barcode generator QR bytes** lengkap yang meng‑encode data byte mentah dan memungkinkan Anda **menyesuaikan ukuran QR code** melalui properti `XDimension.Pixels`. Dengan menyesuaikan ukuran piksel dan secara opsional level koreksi kesalahan, Anda dapat menghasilkan kode QR yang memenuhi kebutuhan visual dan

## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik yang terkait erat yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber mencakup contoh kode lengkap yang berfungsi dengan penjelasan langkah demi langkah untuk membantu Anda menguasai fitur API tambahan dan menjelajahi pendekatan implementasi alternatif dalam proyek Anda sendiri.

- [Cara Meng-Encode Aztec Bytes Menggunakan Barcode Generator .NET](/barcode/english/net/aztec-barcode-encoding/aztec-bytes-encoding/)
- [Cara menggunakan generasi barcode Aspose untuk menyesuaikan ukuran barcode di C#](/barcode/english/python-java/general/how-to-use-aspose-barcode-generation-to-customize-barcode-si/)
- [Tutorial generator barcode: membuat dan menyesuaikan barcode](/barcode/english/python-java/general/barcode-generator-tutorial-create-and-customize-barcodes/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}