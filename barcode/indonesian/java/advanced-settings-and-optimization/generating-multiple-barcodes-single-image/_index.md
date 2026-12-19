---
date: 2026-12-19
description: Pelajari cara membuat QR code java dan menghasilkan beberapa barcode
  dalam satu gambar menggunakan Aspose.BarCode for Java. Termasuk pengaturan, kode,
  dan pemecahan masalah.
images:
- /java/advanced-settings-and-optimization/generating-multiple-barcodes-single-image/og-image.png
keywords:
- create qr code java
- java barcode library
- generate multiple barcodes
- aspose trial license
- how to create qr
lastmod: 2026-12-19
linktitle: Menghasilkan beberapa barcode dalam satu gambar
og_description: Buat QR code java dan gabungkan beberapa jenis barcode menjadi satu
  gambar menggunakan Aspose.BarCode for Java. Panduan langkah demi langkah ini menampilkan
  cuplikan kode, tips konfigurasi, dan saran pemecahan masalah untuk menghasilkan
  barcode yang handal.
og_image_alt: Screenshot of a Java application generating a QR code and other barcodes
  on one combined image
og_title: Buat QR code java – menghasilkan beberapa barcode dalam gambar
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: Learn how to create QR code java and generate multiple barcodes on
    a single image using Aspose.BarCode for Java. Includes setup, code, and troubleshooting.
  headline: Create QR code java – generate multiple barcodes on one image
  type: TechArticle
- questions:
  - answer: Yes. Use the `BarcodeGenerator` properties such as `setBarColor`, `setBackgroundColor`,
      and `setXDimension` to style each barcode independently before adding it to
      the canvas.
    question: Can I customize the appearance of individual barcodes in the generated
      image?
  - answer: Absolutely. The library supports 50+ symbologies, including CODE_39, DATA_MATRIX,
      QR, CODE_128, EAN_13, and AZTEC, as demonstrated in this tutorial.
    question: Is Aspose.BarCode compatible with different barcode symbologies?
  - answer: Download the JAR from the Aspose.BarCode for Java library download page,
      add it to your project’s classpath, and import the required namespaces as shown
      in the “Import namespaces” section.
    question: How do I integrate Aspose.BarCode into my Java project?
  - answer: Yes. Purchase a license from the Aspose.BarCode license purchase page
      to remove trial limitations and obtain full production support.
    question: Can I use Aspose.BarCode for commercial applications?
  - answer: Certainly. A free trial license is available from the Aspose.BarCode free
      trial download page, giving you full API access for evaluation.
    question: Are there trial options available for Aspose.BarCode?
  type: FAQPage
second_title: Aspose.BarCode Java API
tags:
- create qr code
- aspose barcode
- java barcode generation
- multiple barcodes image
title: Buat QR code java – menghasilkan beberapa barcode dalam satu gambar
url: /id/java/advanced-settings-and-optimization/generating-multiple-barcodes-single-image/
weight: 19
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Buat QR code java – menghasilkan beberapa barcode dalam satu gambar

## Pendahuluan

Dalam tutorial ini Anda akan belajar **cara membuat QR code java** dan menggabungkan beberapa jenis barcode yang berbeda ke dalam satu kanvas menggunakan **Aspose.BarCode for Java**. Baik Anda memerlukan label QR yang kompak, barcode produk, atau kombinasi simbol 2‑D dan linear, panduan ini akan memandu Anda melalui setiap langkah—dari penyiapan proyek hingga menyimpan gambar gabungan akhir—sehingga Anda dapat mulai mengintegrasikan pembuatan barcode ke dalam aplikasi Java Anda segera. Pendekatan ini bekerja pada Java 8 dan yang lebih baru, dan kode yang sama dapat digunakan kembali di lingkungan desktop, server, atau Android.

## Jawaban cepat
- **Perpustakaan apa yang harus saya gunakan?** Aspose.BarCode for Java menyediakan set simbol paling lengkap.  
- **Bisakah saya menghasilkan berbagai jenis barcode secara bersamaan?** Ya, Anda dapat mencampur CODE_39, QR, AZTEC, dan lainnya pada satu kanvas.  
- **Apakah saya memerlukan lisensi untuk pengembangan?** Lisensi percobaan gratis dapat digunakan untuk pengujian; lisensi komersial diperlukan untuk produksi.  
- **Versi Java mana yang didukung?** Java 8 dan yang lebih baru sepenuhnya kompatibel.  
- **Apakah format output dapat dikonfigurasi?** Anda dapat mengekspor gambar gabungan sebagai PNG, JPEG, BMP, atau TIFF.

## Apa itu create QR code java?

`create QR code java` adalah proses mengubah string teks menjadi matriks dua‑dimensi yang dapat dibaca oleh smartphone atau pemindai barcode. Di Java, matriks ini dirender sebagai file gambar yang dapat ditampilkan, dicetak, atau disematkan dalam dokumen lain. Aspose.BarCode for Java menangani pengkodean, tingkat koreksi kesalahan, dan rendering piksel, sehingga Anda tidak perlu mengelola manipulasi gambar tingkat rendah secara manual.

## Mengapa menggunakan Aspose.BarCode Java untuk menghasilkan barcode java?

Aspose.BarCode mendukung lebih dari 50 simbol—termasuk QR, Data Matrix, Code 128, AZTEC, dan kode linear tradisional—menjadikannya perpustakaan barcode Java yang serbaguna. Ia merender gambar anti‑aliased hingga 1200 dpi dan dapat menghasilkan file raster hingga 2000 × 2000 piksel. API murni Java berjalan pada JVM apa pun, dari server on‑premise hingga kontainer cloud.

Manfaat tambahan meliputi output resolusi tinggi, opsi kustomisasi yang luas, dan API yang sederhana yang bekerja di semua platform utama.

## Prasyarat

Sebelum Anda memulai, pastikan Anda memiliki:

- Pemahaman yang kuat tentang dasar‑dasar Java.  
- JDK 8 atau yang lebih baru terpasang dan dikonfigurasi di `PATH` Anda.  
- JAR Aspose.BarCode for Java (unduh dari halaman resmi unduhan Aspose.BarCode for Java).  
- IDE seperti IntelliJ IDEA atau Eclipse untuk mengedit dan menjalankan contoh.  
- (Opsional) File lisensi percobaan jika Anda ingin mengevaluasi semua fitur tanpa batasan.

## Impor namespace

Pernyataan impor membawa kelas Aspose.BarCode ke dalam ruang lingkup, memungkinkan Anda merujuknya tanpa nama lengkap.

- `BarcodeGenerator` adalah kelas inti yang membuat gambar barcode dari string data.  
- `EncodeTypes` adalah enum yang menentukan simbol barcode mana yang akan dihasilkan.  
- `BarCodeImageFormat` mendefinisikan format gambar output untuk barcode yang dihasilkan.

## Langkah 1: mengatur direktori sumber daya

Direktori **resource** adalah folder pada sistem file Anda tempat semua gambar barcode yang dihasilkan akan ditulis. Menetapkannya sekali menjaga proyek Anda tetap terorganisir dan memudahkan pembersihan file lama.

```java
import java.awt.Color;
import java.awt.Graphics;
import java.awt.image.BufferedImage;
import java.io.File;
import java.util.ArrayList;
import java.util.HashMap;

import javax.imageio.ImageIO;

import com.aspose.barcode.BaseEncodeType;
import com.aspose.barcode.EncodeTypes;


import com.aspose.barcode.generation.BarcodeGenerator;
```

## Langkah 2: membuat koleksi barcode

`HashMap<String, EncodeTypes>` menyimpan setiap string data barcode bersama dengan simbol yang ingin Anda gunakan. `HashMap` adalah koleksi Java yang memetakan kunci ke nilai. Koleksi ini menggerakkan loop generasi yang akan datang.

```java
// The path to the resource directory.
String dataDir = Utils.getDataDir(GenerateMultipleBarcodesOnASingleImage.class)
        + "BarcodeReader/advanced_features/";
```

## Langkah 3: menghasilkan gambar barcode

Loop generasi mengiterasi `HashMap`, membuat `BarcodeGenerator` untuk setiap entri, dan memanggil `generateBarCodeImage()` untuk memperoleh `BufferedImage`.

`BarcodeGenerator` adalah kelas inti di Aspose.BarCode for Java yang membuat gambar barcode dari string data.

`BufferedImage` adalah kelas Java yang mewakili gambar dalam memori, yang kemudian dapat Anda gambar ke kanvas lain. Semua gambar ditambahkan ke `ArrayList<BufferedImage>` untuk komposit selanjutnya. `ArrayList` adalah implementasi daftar yang dapat diubah ukurannya di Java.

```java
HashMap<String, EncodeTypes> collection = new HashMap<>();
collection.put("ONE123", EncodeTypes.CODE_39_STANDARD);
collection.put("Process Collection", EncodeTypes.DATA_MATRIX);
collection.put("Dictionary Collection", EncodeTypes.QR);
collection.put("X06712AT", EncodeTypes.CODE_128);
collection.put("979026000043", EncodeTypes.EAN_13);
collection.put("Aztec BarCode", EncodeTypes.AZTEC);
```

## Langkah 4: membuat gambar gabungan

Pertama, algoritma menghitung **lebar maksimum** di antara semua gambar barcode dan **tinggi total** yang diperlukan untuk menumpuknya secara vertikal dengan spasi opsional. Kemudian ia membuat `BufferedImage` dengan ukuran tersebut dan menggambar setiap barcode ke kanvas menggunakan objek `Graphics2D`.

`Graphics2D` adalah kelas Java yang menyediakan kemampuan rendering 2D untuk menggambar bentuk dan gambar. Dengan menggunakan satu instance `Graphics2D` secara berulang Anda meminimalkan overhead alokasi objek dan meningkatkan kinerja saat memproses puluhan barcode.

```java
ArrayList<BufferedImage> images = new ArrayList<>();
for (Object key : collection.keySet()) {
    BarcodeGenerator bb = new BarcodeGenerator((BaseEncodeType) collection.get(key));
    bb.setCodeText((String) key);
    images.add(bb.generateBarCodeImage());
}
```

## Langkah 5: menyimpan hasil

Akhirnya, gambar komposit ditulis ke disk dengan `ImageIO.write`, menggunakan format yang Anda tentukan (PNG, JPEG, BMP, atau TIFF). `ImageIO.write` menulis `BufferedImage` ke file dalam format yang dipilih. Jalur file relatif terhadap direktori sumber daya yang didefinisikan sebelumnya, memudahkan Anda menemukan output dari lingkungan pengembangan.

```java
int maxWidth = 0;
int sumHeight = 0;
for (BufferedImage bmp : images) {
    sumHeight += bmp.getHeight();
    if (maxWidth < bmp.getWidth())
        maxWidth = bmp.getWidth();
}

int offset = 10;
BufferedImage resultBitmap = new BufferedImage(maxWidth + offset * 2, sumHeight + offset * images.size(),
        BufferedImage.TYPE_INT_ARGB);
Graphics g = resultBitmap.getGraphics();
g.setColor(Color.white);
g.fillRect(0, 0, resultBitmap.getWidth(), resultBitmap.getHeight());

int yPosition = offset;
for (int i = 0; i < images.size(); ++i) {
    BufferedImage currentBitmap = images.get(i);
    g.drawImage(currentBitmap, offset, yPosition, null);
    yPosition += currentBitmap.getHeight() + offset;
}
```

## Kasus penggunaan umum untuk menghasilkan beberapa barcode

- **Label kemasan** – gabungkan kode produk, batch, dan pengiriman pada satu label untuk mengurangi biaya cetak.  
- **Tiket acara** – sematkan QR, Data Matrix, dan identifier Code 128 untuk stasiun pemindaian yang berbeda di venue.  
- **Manajemen inventaris** – tampilkan SKU, data tag RFID, dan nomor seri bersama untuk audit cepat dan pelacakan.  
- **Label harga ritel** – tunjukkan barcode UPC bersama QR code yang menautkan ke detail produk online, semuanya pada satu lembar cetak.

## Pemecahan masalah & tips

- **Masalah ukuran gambar** – sesuaikan variabel `offset` untuk menambah atau mengurangi spasi antar barcode.  
- **Simbol tidak didukung** – pastikan versi Aspose.BarCode Anda mendukung tipe barcode yang diinginkan; rilis terbaru menambahkan kode 2‑D tambahan.  
- **Kinerja** – gunakan kembali satu objek `Graphics2D` saat menghasilkan banyak gambar dalam loop untuk meminimalkan overhead alokasi objek.  
- **Konsumsi memori** – untuk batch sangat besar, pertimbangkan menulis setiap barcode ke file sementara dan menggabungkannya menggunakan API streaming untuk menghindari menyimpan semua objek `BufferedImage` di memori sekaligus.

## Pertanyaan yang sering diajukan

**T: Bisakah saya menyesuaikan tampilan barcode individual dalam gambar yang dihasilkan?**  
J: Ya. Gunakan properti `BarcodeGenerator` seperti `setBarColor`, `setBackgroundColor`, dan `setXDimension` untuk menata setiap barcode secara independen sebelum menambahkannya ke kanvas.

**T: Apakah Aspose.BarCode kompatibel dengan berbagai simbol barcode?**  
J: Tentu saja. Perpustakaan ini mendukung lebih dari 50 simbol, termasuk CODE_39, DATA_MATRIX, QR, CODE_128, EAN_13, dan AZTEC, seperti yang ditunjukkan dalam tutorial ini.

**T: Bagaimana cara mengintegrasikan Aspose.BarCode ke dalam proyek Java saya?**  
J: Unduh JAR dari halaman unduhan perpustakaan Aspose.BarCode for Java, tambahkan ke classpath proyek Anda, dan impor namespace yang diperlukan seperti pada bagian “Impor namespace”.

**T: Dapatkah saya menggunakan Aspose.BarCode untuk aplikasi komersial?**  
J: Ya. Beli lisensi dari halaman pembelian lisensi Aspose.BarCode untuk menghapus batasan percobaan dan mendapatkan dukungan produksi penuh.

**T: Apakah ada opsi percobaan untuk Aspose.BarCode?**  
J: Tentu. Lisensi percobaan gratis tersedia di halaman unduhan percobaan gratis Aspose.BarCode, memberikan akses penuh ke API untuk evaluasi.

**T: Bagaimana cara menghasilkan QR code resolusi tinggi untuk pencetakan?**  
J: Atur properti `setResolutionDpi` pada `BarcodeGenerator` sebelum memanggil `generateBarCodeImage()`, lalu simpan hasilnya dalam format lossless seperti PNG.

**T: Apa yang harus saya lakukan jika gambar gabungan tampak terpotong?**  
J: Pastikan perhitungan `offset` dan ukuran kanvas memperhitungkan semua tinggi barcode; meningkatkan tinggi kanvas atau mengurangi ukuran barcode individual biasanya menyelesaikan masalah pemotongan.

## Artikel terkait

- [Cara Membuat Gambar Barcode Java – Menambahkan Border dengan Aspose](/barcode/java/image-manipulation/adding-borders-barcode-image/)
- [Cara Menghasilkan Barcode Java: Simpan ke Stream dengan Aspose.BarCode](/barcode/java/advanced-settings-and-optimization/saving-barcode-image-streams/)
- [Cara Menghasilkan Barcode Java dan Mencetak Barcode dengan Aspose](/barcode/java/barcode-rendering-techniques/rendering-barcode-printer/)

**Terakhir Diperbarui:** 2026-12-19  
**Diuji Dengan:** Aspose.BarCode for Java 24.11  
**Penulis:** Aspose

```java
File outputfile = new File(dataDir + "output.png");
ImageIO.write(resultBitmap, "png", outputfile);
```

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}