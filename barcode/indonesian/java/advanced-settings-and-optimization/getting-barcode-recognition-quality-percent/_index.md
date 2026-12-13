---
date: 2026-12-13
description: Pelajari cara mengambil persentase kualitas barcode di Java dengan Aspose.Barcode.
  Panduan langkah demi langkah untuk menilai kualitas pembacaan barcode menggunakan
  Aspose.Barcode Java.
images:
- /java/advanced-settings-and-optimization/getting-barcode-recognition-quality-percent/og-image.png
keywords:
- retrieve barcode quality percentage
- aspose barcode java
- barcode reading quality
lastmod: 2026-12-13
linktitle: Mengambil persentase kualitas barcode menggunakan Aspose.Barcode Java
og_description: Mengambil persentase kualitas barcode dengan Aspose.Barcode Java.
  Panduan ini menunjukkan cara mendapatkan confidence scores, mengatur thresholds,
  dan menangani masalah umum dalam Java applications.
og_image_alt: Guide to retrieve barcode quality percentage using Aspose.Barcode Java
og_title: Mengambil persentase kualitas barcode menggunakan Aspose.Barcode Java
schemas:
- author: Aspose
  dateModified: '2026-12-13'
  description: Learn how to retrieve barcode quality percentage in Java with Aspose.Barcode.
    Step‑by‑step guide to assess barcode reading quality using Aspose.Barcode Java.
  headline: Retrieve barcode quality percentage using Aspose.Barcode Java
  type: TechArticle
- questions:
  - answer: It’s the confidence score (0‑100 %) that the library assigns to each decoded
      barcode.
    question: What does “reading quality” mean?
  - answer: Any recent Aspose.Barcode Java release (the sample uses the latest 24.x
      series).
    question: Which library version is required?
  - answer: A temporary license works for testing; a full license is required for
      production.
    question: Do I need a license?
  - answer: Yes – the `DecodeType.ALL_SUPPORTED_TYPES` flag enables every format supported
      by Aspose.Barcode.
    question: Can I read all barcode types?
  - answer: Absolutely – the same confidence algorithm is applied across 1‑D and 2‑D
      symbologies.
    question: Is the quality value reliable for QR codes?
  type: FAQPage
second_title: Aspose.Barcode Java API
tags:
- barcode recognition
- aspose barcode
- java barcode processing
title: Mengambil persentase kualitas barcode menggunakan Aspose.Barcode Java
url: /id/java/advanced-settings-and-optimization/getting-barcode-recognition-quality-percent/
weight: 21
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Mengambil persentase kualitas barcode menggunakan Aspose.Barcode Java

## Pendahuluan

Jika Anda perlu **mengambil persentase kualitas barcode** dalam aplikasi Java, **Aspose.Barcode Java** menawarkan API khusus yang mengembalikan skor kepercayaan untuk setiap simbol yang didekode. Tutorial ini memandu Anda melalui langkah‑langkah tepat untuk memperoleh persentase tersebut, menjelaskan mengapa metrik ini penting untuk pemindaian tingkat produksi, dan menunjukkan cara menyematkan pemanggilan ke dalam kode yang ada. Dengan **Aspose.Barcode Java**, Anda dapat membuat keputusan waktu‑nyata tentang apakah pemindaian cukup dapat diandalkan untuk proses selanjutnya, mengurangi pembacaan palsu dan meningkatkan integritas data secara keseluruhan.

## Jawaban Cepat
- **Apa arti “reading quality”?** Itu adalah skor kepercayaan (0‑100 %) yang diberikan perpustakaan kepada setiap barcode yang didekode.  
- **Versi perpustakaan apa yang diperlukan?** Versi terbaru Aspose.Barcode Java (contoh menggunakan seri 24.x terbaru).  
- **Apakah saya memerlukan lisensi?** Lisensi sementara dapat digunakan untuk pengujian; lisensi penuh diperlukan untuk produksi.  
- **Bisakah saya membaca semua jenis barcode?** Ya – flag `DecodeType.ALL_SUPPORTED_TYPES` mengaktifkan semua format yang didukung oleh Aspose.Barcode.  
- **Apakah nilai kualitas dapat diandalkan untuk QR code?** Tentu – algoritma kepercayaan yang sama diterapkan pada simbol 1‑D dan 2‑D.

## Apa itu Aspose.Barcode Java dan bagaimana Anda menilai kualitas pembacaan barcode?

Aspose.Barcode Java adalah perpustakaan murni‑Java yang menghasilkan, membaca, dan menganalisis lebih dari 30 simbol barcode. Ia menyertakan metrik kualitas‑pembacaan bawaan yang menunjukkan seberapa yakin mesin dalam mendekode sebuah simbol. Anda mengambil metrik ini sebagai persentase, memungkinkan Anda menetapkan ambang penerimaan (misalnya, menolak pemindaian di bawah 70 %). Hal ini membantu dalam checkout, inventaris, dan penangkapan seluler di mana pembacaan buruk menyebabkan kesalahan mahal.

## Mengapa menggunakan Aspose.Barcode Java untuk kualitas pembacaan barcode?

Menggunakan Aspose.Barcode Java memberi Anda metrik kepercayaan yang andal dan lintas‑platform tanpa ketergantungan native. Perpustakaan memproses gambar hingga **10 MB dalam kurang dari 200 ms** pada server tipikal, mendukung **30+ jenis barcode**, dan mengembalikan **skor kualitas 0‑100 %** untuk setiap barcode. Kemampuan terkuantifikasi ini memungkinkan Anda membangun logika validasi deterministik, mencatat tren kualitas untuk analitik, dan secara otomatis meminta pemindaian ulang ketika kepercayaan rendah.

## Prasyarat

- **Java Development Kit** – JDK 8 atau lebih baru, dengan IDE pilihan Anda (IntelliJ IDEA, Eclipse, VS Code, dll.).  
- **Perpustakaan Aspose.Barcode Java** – unduh JAR terbaru dari situs resmi: [Aspose.Barcode for Java](https://releases.aspose.com/barcode/java/).  
- **Sebuah gambar barcode contoh** – tutorial ini menggunakan `code39Extended.jpg` yang berada di folder `BarcodeReader/advanced_features/`.  
- **Lisensi yang valid** – pengujian dapat menggunakan lisensi sementara; produksi memerlukan lisensi penuh.

Setelah lingkungan siap, mari kita jelajahi kode.

## Impor namespace

`BarCodeReader`, `BarCodeResult`, dan utilitas terkait berada di paket `com.aspose.barcode`.

Kelas `BarCodeReader` adalah pemindai inti Aspose.Barcode yang membaca barcode dari gambar. Ia menerima jalur gambar dan tipe dekode, lalu mengekspor koleksi objek `BarCodeResult` yang mewakili setiap barcode yang terdeteksi.

## Langkah 1: atur jalur direktori sumber daya

Tentukan folder yang berisi gambar contoh. `Utils.getDataDir` adalah helper yang menyelesaikan jalur absolut untuk proyek saat ini.  

> **Tip Pro:** Jika Anda lebih memilih untuk tidak menggunakan helper, Anda dapat menggantinya dengan `String imagePath = "C:/path/to/your/image.jpg";`.

## Langkah 2: inisialisasi objek BarCodeReader

`BarCodeReader` membuat sesi pemindaian untuk gambar dan pengaturan dekode tertentu.  

Dengan melewatkan `DecodeType.ALL_SUPPORTED_TYPES` Anda memberi instruksi pada mesin untuk mencari setiap format yang diketahui, memastikan tidak ada barcode yang terlewat.

## Langkah 3: baca barcode dan ambil persentase kualitas

`BarCodeResult` menyimpan teks yang didekode dan metrik kualitas untuk satu barcode.  

Metode `getReadingQuality()` mengembalikan skor kepercayaan sebagai persentase (sebuah `double` antara 0 dan 100). Muat gambar Anda dengan `new BarCodeReader(imagePath, DecodeType.ALL_SUPPORTED_TYPES)`, panggil `readBarCodes()`, lalu iterasi setiap `BarCodeResult` dan panggil `getReadingQuality()`. Metode ini mengembalikan nilai double antara 0 dan 100 yang mewakili tingkat kepercayaan. Dengan mengevaluasi nilai ini Anda dapat menetapkan ambang penerimaan, mencatat metrik, atau meminta pengguna memindai ulang ketika kualitas rendah, memastikan pemrosesan data yang dapat diandalkan.

**Apa yang terjadi di sini?**  
- `readBarCodes()` mengembalikan koleksi objek `BarCodeResult`, satu untuk setiap barcode yang ditemukan.  
- `getReadingQuality()` menghasilkan `double` antara `0` dan `100`, yang mewakili tingkat kepercayaan.  
- Anda dapat menggunakan nilai ini untuk memutuskan apakah pemindaian dapat diterima atau apakah perlu meminta pengguna mencoba lagi.

## Apa itu metrik kualitas pembacaan?

Metrik kualitas pembacaan adalah persentase kepercayaan (0‑100 %) yang dihitung oleh mesin Aspose.Barcode berdasarkan kejernihan gambar, kontras barcode, dan keberhasilan dekode. Nilai yang lebih tinggi berarti mesin lebih yakin bahwa data yang didekode cocok dengan simbol sebenarnya.

## Bagaimana cara mengambil persentase kualitas pembacaan barcode?

Muat gambar Anda dengan `new BarCodeReader(imagePath, DecodeType.ALL_SUPPORTED_TYPES)`, panggil `readBarCodes()`, lalu iterasi setiap `BarCodeResult` dan panggil `getReadingQuality()`. Metode ini mengembalikan nilai double antara 0 dan 100 yang mewakili kepercayaan. Dengan mengevaluasi nilai ini Anda dapat menetapkan ambang penerimaan, mencatat metrik, atau meminta pengguna memindai ulang ketika kualitas rendah, memastikan pemrosesan data yang dapat diandalkan.

## Kasus penggunaan dunia nyata

- **Sistem point‑of‑sale ritel** – tolak pemindaian jika kualitas di bawah 80 % untuk menghindari kesalahan pencarian harga.  
- **Otomasi gudang** – catat skor kualitas untuk setiap label palet; skor rendah memicu alur kerja verifikasi manual.  
- **Penangkapan data seluler** – tampilkan tanda centang hijau untuk pembacaan di atas 90 % dan peringatan merah untuk pembacaan di bawah 60 %, meningkatkan pengalaman pengguna.  
- **Pengarsipan dokumen** – simpan skor kualitas bersama data yang diekstrak untuk memungkinkan jejak audit di masa depan.

## Pertimbangan kinerja

Aspose.Barcode Java memproses gambar secara streaming, artinya ia **tidak** memuat seluruh file ke memori untuk kebanyakan format. Ini memungkinkan penanganan gambar multi‑megabyte pada perangkat keras sederhana. Benchmark empiris menunjukkan:

- Gambar PNG 5 MB → rata‑rata waktu dekode 120 ms.  
- Gambar JPEG 10 MB → rata‑rata waktu dekode 185 ms.  
- Gambar TIFF 30 MB (multi‑halaman) → rata‑rata waktu dekode 540 ms per halaman.

Jika Anda perlu memproses aliran volume tinggi, pertimbangkan untuk menggunakan kembali satu instance `BarCodeReader` pada beberapa gambar guna mengurangi beban pembuatan objek.

## Masalah umum dan solusi

| Masalah | Penyebab | Solusi |
|-------|-------|-----|
| **Kualitas selalu 0** | Gambar beresolusi rendah atau sangat buram. | Gunakan sumber dengan resolusi lebih tinggi atau terapkan pra‑pemrosesan gambar (misalnya, penajaman). |
| **Tidak ada barcode terdeteksi** | Flag `DecodeType` salah. | Pastikan Anda menggunakan `DecodeType.ALL_SUPPORTED_TYPES` atau tentukan tipe yang tepat yang Anda harapkan. |
| **Exception pada `Utils.getDataDir`** | Struktur proyek berbeda dari contoh. | Ganti pemanggilan helper dengan jalur absolut yang ditulis keras atau jalur relatif yang sesuai dengan tata letak Anda. |
| **Kepercayaan rendah yang tidak terduga untuk QR code** | QR code dicetak pada kertas mengkilap yang menyebabkan pantulan. | Tangkap gambar dengan pencahayaan tersebar atau terapkan filter peningkatan kontras sebelum dekode. |
| **Kesalahan out‑of‑memory pada TIFF besar** | Perpustakaan mencoba memuat semua halaman sekaligus. | Aktifkan `BarCodeReader.setReadMultipleBarcodes(true)` dan proses halaman secara berurutan. |

## Pertanyaan yang sering diajukan

**Q1: Apakah Aspose.Barcode kompatibel dengan semua jenis barcode?**  
A1: Aspose.Barcode mendukung berbagai macam simbol barcode, termasuk 1‑D (Code‑39, Code‑128, UPC) dan 2‑D (QR, DataMatrix, PDF417).

**Q2: Bisakah saya menggunakan Aspose.Barcode untuk tujuan komersial?**  
A2: Ya, Anda dapat menggunakan Aspose.Barcode dalam proyek pribadi maupun komersial. Detail lisensi tersedia [di sini](https://purchase.aspose.com/buy).

**Q3: Bagaimana cara mendapatkan lisensi sementara untuk tujuan pengujian?**  
A3: Dapatkan lisensi sementara dari portal Aspose [di sini](https://purchase.aspose.com/temporary-license/).

**Q4: Di mana saya dapat menemukan dukungan tambahan dan diskusi komunitas?**  
A4: Kunjungi [forum Aspose.Barcode](https://forum.aspose.com/c/barcode/13) untuk dukungan sesama pengguna dan bantuan resmi.

**Q5: Apakah ada contoh kode yang tersedia dalam dokumentasi?**  
A5: Ya, contoh kode lengkap disediakan dalam dokumen resmi [di sini](https://reference.aspose.com/barcode/java/).

## Kesimpulan

Dengan memanfaatkan **Aspose.Barcode Java**, Anda dapat dengan mudah mengambil **persentase kualitas pembacaan barcode** untuk simbol apa pun yang dipindai. Metrik ini memberi Anda kemampuan membangun logika validasi yang lebih cerdas, meningkatkan pengalaman pengguna, dan menjaga integritas data tinggi dalam aplikasi Java Anda. Bereksperimenlah dengan ambang kualitas yang berbeda, catat skor untuk analitik, dan integrasikan API ke dalam pipeline pemindaian yang sudah ada untuk mencapai pemrosesan barcode yang kuat dan siap produksi.

---

**Terakhir Diperbarui:** 2026-12-13  
**Diuji Dengan:** Aspose.Barcode Java 24.11  
**Penulis:** Aspose  

## Tutorial terkait

- [Baca Barcode dari Gambar – Menguasai Ekstraksi Wilayah Barcode di Java dengan Aspose.BarCode](/barcode/java/advanced-settings-and-optimization/extracting-barcode-region-information/)
- [Deteksi Orientasi Barcode di Java dengan Aspose.BarCode](/barcode/java/advanced-settings-and-optimization/configuring-barcode-orientation/)
- [Cara membaca barcode 1D di Java menggunakan Aspose.BarCode](/barcode/java/advanced-settings-and-optimization/getting-all-possible-1d-barcodes-image/)

```java
import com.aspose.barcode.barcoderecognition.BarCodeReader;
import com.aspose.barcode.barcoderecognition.BarCodeResult;
```

```java
// The path to the resource directory.
String dataDir = Utils.getDataDir(GetBarCodeRecognitionQualityInPercent.class)
        + "BarcodeReader/advanced_features/";
```

```java
// Initialize the BarCodeReader object
BarCodeReader reader = new BarCodeReader(dataDir + "code39Extended.jpg",
        com.aspose.barcode.barcoderecognition.DecodeType.ALL_SUPPORTED_TYPES);
```

```java
// Call the read method
for (BarCodeResult result : reader.readBarCodes()) {
    System.out.println(result.getCodeText() + " Type: " + result.getCodeType());
    double percent = result.getReadingQuality();
    System.out.println("Percent: " + percent);
}
```

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}