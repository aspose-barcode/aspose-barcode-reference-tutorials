---
category: barcode
date: 2026-12-30
description: Aspose.BarCode kullanarak C#'ta PDF417 barkod oluşturun, özel sütunları
  yapılandırın, modül boyutunu ayarlayın ve sonucu PNG görüntüsü olarak dışa aktarın.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create PDF417 barcode
- custom columns
- export PNG
- Aspose.BarCode
- C# barcode generation
language: tr
lastmod: 2026-12-30
og_description: C#'ta özel sütunlarla PDF417 barkod oluşturun, modül boyutunu ayarlayın
  ve Aspose.BarCode kullanarak PNG görüntüsü olarak dışa aktarın.
og_image_alt: Generated PDF417 barcode saved as a PNG file
og_title: PDF417 barkodu oluştur – özel sütunlar ve PNG dışa aktarımı
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Create PDF417 barcode in C# using Aspose.BarCode, configure custom
    columns, set module size, and export the result as a PNG image.
  headline: Create PDF417 barcode with custom columns and export as PNG
  type: TechArticle
tags:
- PDF417
- barcode
- C#
- Aspose
title: Özel sütunlarla PDF417 barkod oluştur ve PNG olarak dışa aktar
url: /tr/net/compact-pdf417-encoding/create-pdf417-barcode-with-custom-columns-and-export-as-png/
---

# Özel sütunlarla PDF417 barkod oluştur ve PNG olarak dışa aktar

Bir .NET projesinde **PDF417 barkod oluşturmanız** gerekiyorsa, bu kılavuz tam olarak nasıl yapılacağını gösterir. Özel sütunları nasıl yapılandıracağınızı, modül boyutunu nasıl ayarlayacağınızı ve barkodu PNG görüntüsü olarak nasıl dışa aktaracağınızı öğreneceksiniz—hepsi birkaç C# satırıyla.

Büyük miktarda veriyi mobil cihazlar veya özel tarayıcılar üzerinde tarama için kodlamak istediğinizde PDF417 barkod oluşturmak yaygındır. Bu öğretici, oluşturucunun başlatılmasından düzenin ayarlanmasına ve nihayetinde görüntünün kaydedilmesine kadar her şeyi kapsar, böylece kodu doğrudan kendi uygulamanıza kopyalayabilirsiniz.

## Gereksinimler

- .NET 6.0 veya daha yeni bir sürüm (kod .NET Core ve .NET Framework ile de çalışır)  
- **Aspose.BarCode for .NET** – PDF417 oluşturmayı destekleyen ücretsiz bir NuGet paketi  
- Visual Studio veya VS Code gibi bir geliştirme ortamı  

## Adım 1: PDF417 oluşturucuyu örnekleyin

İlk adım, PDF417 sembolü için bir `BarcodeGenerator` oluşturmak ve kodlamak istediğiniz metni sağlamaktır.

```csharp
using Aspose.BarCode.Generation;

// Step 1: Create a PDF417 barcode generator with the desired text
var generator = new BarcodeGenerator(EncodeTypes.Pdf417, "Åspóse.Barcóde©");
```

**Neden önemli:** `EncodeTypes.Pdf417` kütüphaneye hangi sembolün kullanılacağını söyler. Dize herhangi bir Unicode karakteri içerebilir; burada aksanlı karakterlerin işlenmesini göstererek oluşturucunun tam UTF‑8 desteğine sahip olduğunu kanıtlıyoruz.

## Adım 2: Modül (X‑dimension) boyutunu ayarlayın

`XDimension`, tek bir barkod modülünün milimetre cinsinden genişliğini tanımlar. Bunu ayarlamak, veri yoğunluğunu etkilemeden genel görüntü boyutunu değiştirir.

```csharp
// Step 2: Define the width of each module (0.5 mm is a common choice)
generator.Parameters.Barcode.XDimension = 0.5f;
```

**Neden X‑dimension ayarlıyorsunuz:** Daha küçük bir değer, yüksek çözünürlüklü bir görüntü üretir; bu, yüksek yoğunluklu baskı için faydalıdır. Daha büyük bir değer dosya boyutunu azaltır ve işleme hızını artırır.

## Adım 3: Özel sütun ve satırları yapılandırın

PDF417, veri sütunları ve satırlarının sayısını kontrol etmenize izin verir. Bu, barkodun şekli ve en‑boy oranı üzerinde doğrudan etkili olur.

```csharp
// Step 3: Configure a custom layout – set the number of columns and rows
generator.Parameters.Barcode.Pdf417.Columns = 4; // four data columns
generator.Parameters.Barcode.Pdf417.Rows    = 9; // nine rows
```

**Neden sütun ve satırları yapılandırıyorsunuz:**  
- **Okunabilirlik:** Daha az sütun, daha uzun bir barkod üretir; bu, belirli tarayıcılar için daha kolay olabilir.  
- **Alan kısıtlamaları:** Daha fazla sütun, daha geniş ancak daha kısa bir barkod oluşturur; geniş etiketlerde daha iyi yerleşir.

1 ile 30 sütun ve 3 ile 90 satır arasında değerlerle deney yapabilirsiniz. Kütüphane kombinasyonu doğrular ve düzen verileri barındıramazsa bir istisna fırlatır.

## Adım 4: (İsteğe bağlı) hata‑düzeltme seviyesini ayarlayın

PDF417, 0 ile 8 arasında hata‑düzeltme seviyelerini destekler. Daha yüksek bir seviye, barkod boyutu pahasına dayanıklılığı artırır.

```csharp
// Optional: increase error‑correction level for noisy environments
generator.Parameters.Barcode.Pdf417.ErrorLevel = 2;
```

## Adım 5: Barkodu PNG görüntüsü olarak dışa aktar

Düzen ayarlandıktan sonra, barkodu bir PNG dosyasına render edin. PNG, kayıpsız kaliteyi korur ve bu da onu ek işleme veya baskı için ideal kılar.

```csharp
// Step 5: Save the generated barcode as a PNG image
string outputPath = @"C:\Barcodes\CustomLayout.png";
generator.Save(outputPath, BarCodeImageFormat.Png);
Console.WriteLine($"PDF417 barcode saved successfully to {outputPath}");
```

**Neden PNG olarak dışa aktarılıyor:** PNG şeffaflığı destekler ve sıkıştırma artefaktları eklemez; bu, barkodun yüksek çözünürlüklü tarayıcılar için net kalmasını sağlar.

### Beklenen çıktı

Programı çalıştırdığınızda belirtilen konumda `CustomLayout.png` oluşturulur. Dosyayı açtığınızda dört sütun ve dokuz satırdan oluşan temiz bir PDF417 barkod görürsünüz; taramaya hazır.

![PDF417 barkod oluşturma örneği](https://example.com/images/pdf417-sample.png "PDF417 barkod oluşturma örneği")

*Yukarıdaki görüntü (alt metin: *PDF417 barkod oluşturma örneği*) nihai PNG çıktısını göstermektedir.*

## Tam kaynak dosyası

Aşağıda, yeni bir projeye kopyalayıp yapıştırabileceğiniz tam, bağımsız bir konsol uygulaması bulunmaktadır. Hata yönetimi ve her yapılandırma adımını açıklayan yorumlar içerir.

```csharp
using System;
using Aspose.BarCode.Generation;

namespace Pdf417Demo
{
    class Program
    {
        static void Main()
        {
            try
            {
                // 1️⃣ Initialize the generator with the PDF417 symbology
                var generator = new BarcodeGenerator(
                    EncodeTypes.Pdf417,
                    "Åspóse.Barcóde©"); // Unicode text works out‑of‑the‑box

                // 2️⃣ Set the module width (X‑dimension) in millimetres
                generator.Parameters.Barcode.XDimension = 0.5f;

                // 3️⃣ Configure layout – custom columns and rows
                generator.Parameters.Barcode.Pdf417.Columns = 4; // custom columns
                generator.Parameters.Barcode.Pdf417.Rows    = 9; // custom rows

                // 4️⃣ (Optional) Increase error‑correction level for noisy scans
                generator.Parameters.Barcode.Pdf417.ErrorLevel = 2;

                // 5️⃣ Export the barcode as a PNG file
                string outputFile = @"C:\Barcodes\CustomLayout.png";
                generator.Save(outputFile, BarCodeImageFormat.Png);

                Console.WriteLine($"PDF417 barcode saved successfully to {outputFile}");
            }
            catch (Exception ex)
            {
                Console.Error.WriteLine($"Error generating PDF417 barcode: {ex.Message}");
            }
        }
    }
}
```

**Tam örnekteki ana noktalar**

- `try/catch` bloğu yapılandırma hatalarını rapor eder (ör. geçersiz sütun sayısı).  
- Dört ana anahtar kelime doğal olarak görünür: *create PDF417 barcode*, *custom columns*, *export PNG*, ve *C# barcode generation*.  
- Kod, `Aspose.BarCode` NuGet paketi (`dotnet add package Aspose.BarCode`) eklendikten sonra çalıştırılmaya hazırdır.

## Yaygın varyasyonlar ve uç durumlar

| Durum                              | Önerilen ayar |
|------------------------------------|---------------|
| **Büyük veri yükü** ( > 1 KB )      | Açık `Columns`/`Rows` ayarını atlayın ve Aspose'un optimal düzeni otomatik olarak hesaplamasına izin verin. |
| **Şeffaf arka plan gerekli**        | `generator.Parameters.Barcode.BackgroundColor = System.Drawing.Color.Transparent;` |

## Sonra Ne Öğrenmelisiniz?

Aşağıdaki öğreticiler, bu kılavuzda gösterilen tekniklere dayanan yakından ilgili konuları kapsar. Her kaynak, ek API özelliklerini öğrenmenize ve kendi projelerinizde alternatif uygulama yaklaşımlarını keşfetmenize yardımcı olmak için adım adım açıklamalar içeren tam çalışan kod örnekleri sunar.

- [C# kullanarak Aspose.BarCode ile özel düzenli PDF417 barkod oluştur](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-with-custom-layout-in-c/)
- [C# ile PDF417 barkod oluşturma ve PNG dışa aktarma](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-and-export-png-in-c/)
- [Aspose.BarCode kullanarak C# ile PDF417 barkod oluştur – adım adım rehber](/barcode/english/net/compact-pdf417-encoding/create-pdf417-barcode-in-c-using-aspose-barcode-step-by-step/)