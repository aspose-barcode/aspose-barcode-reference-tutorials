---
category: general
date: 2026-12-30
description: C# barkod okuyucu örneğiyle makro PDF417 barkodunu çözerek bir görüntüden
  tüm Makro PDF417 alanlarını nasıl çıkaracağınızı gösterir.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- decode macro PDF417 barcode
- c# barcode reader example
- macro pdf417 extended properties
- read barcode in C#
- barcode decoding tutorial
language: tr
lastmod: 2026-12-30
og_description: C# barkod okuyucu örneğiyle macro PDF417 barkodunu çözün. Görüntüden
  tüm Macro PDF417 meta verilerini okumak için adım adım kılavuzu izleyin.
og_image_alt: Diagram showing decode macro PDF417 barcode process in C#
og_title: C# ile macro PDF417 barkodu çöz – tam okuyucu örneği
schemas:
- author: GroupDocs
  dateModified: '2026-12-30'
  description: Decode macro PDF417 barcode using a C# barcode reader example that
    shows how to extract all Macro PDF417 fields from an image.
  headline: Decode macro PDF417 barcode with C# barcode reader example
  type: TechArticle
tags:
- barcode
- C#
- PDF417
title: C# barkod okuyucu örneğiyle macro PDF417 barkodunu çöz
url: /tr/net/compact-pdf417-encoding/decode-macro-pdf417-barcode-with-c-barcode-reader-example/
---

# C# barkod okuyucu örneği ile macro PDF417 barkodunu çözme

Bir .NET uygulamasında **macro PDF417 barkodunu çözmeniz** gerekiyorsa, bu öğretici size eksiksiz, doğrudan çalıştırılabilir bir C# barkod okuyucu örneği gösterir. Okuyucuyu nasıl yapılandıracağınızı, algılanan sembolleri nasıl döngüyle işleyeceğinizi ve dosya kimliği, segment kimliği, kontrol toplamı ve zaman damgası gibi her genişletilmiş Macro PDF417 özelliğini nasıl çekeceğinizi göreceksiniz.

Macro‑PDF417 verilerini okumak, gönderi etiketleri, biniş kartları veya büyük bir yükü birden fazla sembole bölen herhangi bir belge taranırken yaygındır. Bu kılavuz, çözümü bir satış noktası sistemine, mobil tarama uygulamasına veya bir arka ofis toplu işlemcisine entegre edebilmeniz için tüm iş akışını kapsar.

![C# içinde macro PDF417 barkod çözme süreci](placeholder.png "C# içinde macro PDF417 barkod çözme süreci")

## Önkoşullar

Başlamadan önce şunların olduğundan emin olun:

* .NET 6.0 SDK veya daha yeni bir sürüm (kod .NET Framework 4.7+ ile de çalışır)
* Bir C# IDE (Visual Studio, Rider veya C# uzantılı VS Code)
* **GroupDocs.Barcode** NuGet paketi, `BarCodeReader`, `DecodeType` ve `Extended.Pdf417` özellik grubunu sağlar
* Macro PDF417 barkod içeren bir görüntü dosyası (örnek `ExtPDF417Meta.png` dosyasını kullanır)

> **Pro ipucu:** Örnek bir görüntünüz yoksa, ücretsiz bir çevrimiçi Macro PDF417 oluşturucu ile bir tane oluşturun ve PNG olarak kaydedin.

## Adım 1: Barkod kütüphanesini kurun

Proje klasöründe bir terminal açın ve şu komutu çalıştırın:

```bash
dotnet add package GroupDocs.Barcode
```

Paket, `BarCodeReader` sınıfını, `DecodeType` enum'ını ve `Extended.Pdf417` makro alanlarını ortaya çıkaran `BarCodeResult` nesnesini ekler.

## Adım 2: Yeni bir konsol projesi oluşturun

```bash
dotnet new console -n MacroPdf417Demo
cd MacroPdf417Demo
```

Bu, demo kodunu yerleştireceğiniz bir `Program.cs` dosyası oluşturur.

## Adım 3: Görüntü yolunu ekleyin ve okuyucuyu başlatın

```csharp
using System;
using GroupDocs.Barcode;
using GroupDocs.Barcode.Enums;

class Program
{
    static void Main()
    {
        // Define the path to the image that contains a Macro PDF417 barcode
        string imagePath = "YOUR_DIRECTORY/ExtPDF417Meta.png";

        // Create a BarCodeReader for the image, specifying the MacroPdf417 decode type
        using (BarCodeReader reader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
        {
            // Iterate through all detected barcodes in the image
            foreach (BarCodeResult result in reader.ReadBarCodes())
            {
                // Basic barcode information
                Console.WriteLine($"Code type: {result.CodeTypeName}");
                Console.WriteLine($"Code text: {result.CodeText}");

                // Macro PDF417 specific extended properties
                Console.WriteLine($"Macro file ID: {result.Extended.Pdf417.MacroPdf417FileId}");
                Console.WriteLine($"Macro segment ID: {result.Extended.Pdf417.MacroPdf417SegmentId}");
                Console.WriteLine($"Macro segments count: {result.Extended.Pdf417.MacroPdf417SegmentsCount}");
                Console.WriteLine($"Macro file name: {result.Extended.Pdf417.MacroPdf417FileName}");
                Console.WriteLine($"Macro checksum: {result.Extended.Pdf417.MacroPdf417Checksum}");
                Console.WriteLine($"Macro file size: {result.Extended.Pdf417.MacroPdf417FileSize}");
                Console.WriteLine($"Macro timestamp: {result.Extended.Pdf417.MacroPdf417TimeStamp}");
                Console.WriteLine($"Macro addressee: {result.Extended.Pdf417.MacroPdf417Addressee}");
                Console.WriteLine($"Macro sender: {result.Extended.Pdf417.MacroPdf417Sender}");
                Console.WriteLine($"Macro terminator: {result.Extended.Pdf417.MacroPdf417Terminator}");
            }
        }
    }
}
```

### Neden bu çalışır

* **`DecodeType.MacroPdf417`** kütüphaneye, normal PDF417 yükünün ötesinde ekstra meta veri içeren macro varyantını aramasını söyler.  
* **`result.Extended.Pdf417`** macro semboller için ISO/IEC 15438 standardı tarafından tanımlanan ek alanları ortaya çıkarır. Bu alanlara doğrudan erişmek, manuel ayrıştırma ihtiyacını ortadan kaldırır.

## Adım 4: Örneği derleyin ve çalıştırın

```bash
dotnet run
```

Aşağıdaki gibi bir çıktı görmelisiniz (değerler kaynak görüntüye bağlıdır):

```
Code type: MacroPdf417
Code text: https://example.com/track?id=12345
Macro file ID: 42
Macro segment ID: 1
Macro segments count: 3
Macro file name: shipment_data.pdf
Macro checksum: 0x1A2B
Macro file size: 204800
Macro timestamp: 2023-04-12T08:45:00Z
Macro addressee: Warehouse A
Macro sender: Logistics Co.
Macro terminator: True
```

Konsol, insan tarafından okunabilir yükü (`CodeText`) ve her **Macro PDF417 genişletilmiş özelliğini** yazdırır. Artık bu değerleri bir veritabanına kaydedebilir, kontrol toplamını doğrulayabilir veya bölünmüş dosyaları yeniden birleştirebilirsiniz.

## C# barkod okuyucu örneği: birden fazla sembolü işleme

Gerçek dünyada tek bir görüntü birden fazla Macro PDF417 sembolü içerebilir (örneğin çok sayfalı bir belge). Aynı `foreach` döngüsü zaten her sembolü işler, ancak orijinal veriyi yeniden oluşturmak için `MacroPdf417FileId` ile gruplamak isteyebilirsiniz.

```csharp
using System.Collections.Generic;
using System.Linq;

// Assume the reader has already been created as shown above
var segments = new SortedDictionary<int, BarCodeResult>();

foreach (BarCodeResult result in reader.ReadBarCodes())
{
    int fileId = result.Extended.Pdf417.MacroPdf417FileId;
    int segmentId = result.Extended.Pdf417.MacroPdf417SegmentId;
    // Store the result by its segment order
    segments[segmentId] = result;
}

// Reassemble the payload in correct order
string fullPayload = string.Concat(
    segments.OrderBy(kvp => kvp.Key)
            .Select(kvp => kvp.Value.CodeText));

Console.WriteLine($"Reassembled payload: {fullPayload}");
```

**Açıklama**

* Sözlük, doğru sıralamayı garanti etmek için segment kimliğini anahtar olarak kullanır.  
* `OrderBy`, segmentlerin barkod spesifikasyonunda tanımlanan sırayla birleştirilmesini sağlar.  
* Bu desen, birden fazla Macro PDF417 sembolüne bölünmüş büyük bir mesajı yeniden oluşturmanın önerilen yoludur.

## Yaygın tuzaklar ve nasıl önlenir

| Sorun | Neden olur | Çözüm |
|-------|------------|-------|
| **Sonuç döndürülmedi** | Görüntü çok bulanık veya `DecodeType` `MacroPdf417` yerine `Pdf417` olarak ayarlanmış. | `DecodeType.MacroPdf417` kullandığınızdan emin olun ve yüksek çözünürlüklü bir görüntü (≥300 dpi) sağlayın. |
| **Genişletilmiş özellikler null** | Kütüphane sürümü macro‑özel uzantılardan önceki bir sürüm. | En son GroupDocs.Barcode paketine yükseltin. |
| **Yanlış segment sırası** | `ReadBarCodes()` sırasına güvenmek, segment kimliğine göre değil. | Yukarıdaki gibi segment kimliğini (`MacroPdf417SegmentId`) kullanarak sıralayın. |
| **Kontrol toplamı uyuşmazlığı** | Bozuk barkod veya uyumsuz hata düzeltme seviyesi. | `MacroPdf417Checksum` değerini hesaplanan kontrol toplamıyla doğrulayın; başarısız olursa yeniden taranmış bir görüntü isteyin. |

## Örneği genişletme

Macro okuyucuyu tek bir çağrıda diğer çözüm türleriyle birleştirebilirsiniz:

```csharp
using (BarCodeReader reader = new BarCodeReader(
    imagePath,
    DecodeType.MacroPdf417 | DecodeType.QR | DecodeType.Code128))
{
    // The same loop now returns QR codes, Code128, and Macro PDF417 symbols.
}
```

Bu, bir etiketin hızlı URL erişimi için bir QR kodu ve toplu veri için bir Macro PDF417 bloğu karıştırdığı durumlarda kullanışlıdır. Ayrıca **C# içinde barkod okuma** işlemini, ayrı okuyucular oluşturmadan birden fazla semboloji üzerinde nasıl gerçekleştirebileceğinizi gösterir.

## Sonuç

## Sonra Ne Öğrenmelisiniz?

Aşağıdaki öğreticiler, bu kılavuzda gösterilen tekniklere dayanan ve yakından ilgili konuları kapsar. Her kaynak, ek API özelliklerini ustalaşmanız ve kendi projelerinizde alternatif uygulama yaklaşımlarını keşfetmeniz için adım adım açıklamalar içeren eksiksiz çalışan kod örnekleri sunar.

- [c# barkod okuyucu öğreticisi – GroupDocs.Barcode kullanarak Macro PDF417 barkodlarını adım adım okuma](/barcode/english/net/compact-pdf417-encoding/c-barcode-reader-tutorial-read-macro-pdf417-barcodes-step-by/)
- [Macro PDF417 ile C# barkod oluşturma – tam örnek](/barcode/english/net/compact-pdf417-encoding/generate-barcode-c-with-macro-pdf417-full-example/)
- [C# ile Aspose.BarCode kullanarak macro PDF417 barkodu okuma](/barcode/english/net/compact-pdf417-encoding/how-to-read-macro-pdf417-barcode-in-c-with-aspose-barcode/)