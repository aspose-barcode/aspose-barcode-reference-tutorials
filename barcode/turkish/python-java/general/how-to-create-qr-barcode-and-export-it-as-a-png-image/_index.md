---
category: general
date: 2026-11-30
description: C#'ta QR barkod oluşturun ve PNG görüntüsü olarak kaydedin. QR nasıl
  oluşturulur, mikro QR nasıl oluşturulur ve Aspose.BarCode ile QR görüntüsü nasıl
  oluşturulur öğrenin.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create QR barcode
- how to generate QR
- generate micro QR
- create QR image
language: tr
lastmod: 2026-11-30
og_description: C#'ta QR barkod oluşturun ve PNG olarak kaydedin. QR kodu, mikro QR
  kodu oluşturmayı ve QR görüntüsü yaratmayı öğrenmek için bu adım adım rehberi izleyin.
og_image_alt: Screenshot of a generated QR barcode saved as a PNG file
og_title: QR barkod nasıl oluşturulur ve PNG olarak dışa aktarılır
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
title: QR barkodu nasıl oluşturulur ve PNG görüntüsü olarak dışa aktarılır
url: /tr/python-java/general/how-to-create-qr-barcode-and-export-it-as-a-png-image/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# QR barkod nasıl oluşturulur ve PNG görüntüsü olarak dışa aktarılır

Bir .NET uygulamasında **QR barkod oluşturmanız** gerektiğinde, bu kılavuz **QR** kodlarının nasıl üretileceğini, **Micro QR** sürümünün nasıl yapılandırılacağını ve raporlar, mobil uygulamalar veya basılı materyallerde kullanılabilecek **QR görüntü** dosyalarının nasıl oluşturulacağını adım adım gösterir. Çözüm, en yeni Aspose.BarCode for .NET (v23.9) ile çalışır ve yalnızca birkaç satır C# kodu gerektirir.

Bu öğreticiyi tamamladığınızda, “ASPOSE” metnini kodlayan bir Micro QR (M4) içeren hazır bir PNG dosyanız olacak. Aynı yaklaşım, herhangi bir dize, herhangi bir QR sürümü ve desteklenen herhangi bir görüntü formatı için geçerlidir.

## Önkoşullar

Kod yazmaya başlamadan önce şunların yüklü olduğundan emin olun:

| Gereksinim | Açıklama |
|-------------|----------|
| .NET 6.0 SDK veya daha yenisi | C# projeleri için çalışma zamanını sağlar. |
| Visual Studio 2022 (veya .NET destekleyen herhangi bir IDE) | Proje oluşturma ve hata ayıklamayı kolaylaştırır. |
| Aspose.BarCode for .NET NuGet paketi | Örnekte kullanılan `BarcodeGenerator` sınıfını sağlar. |
| Hedef klasöre yazma izni | `qrGenerator.Save(...)` metodunun başarılı olması için gereklidir. |

NuGet paketini aşağıdaki CLI komutuyla ekleyebilirsiniz:

```bash
dotnet add package Aspose.BarCode
```

> **Pro ipucu:** CI/CD boru hattında çalışıyorsanız, beklenmedik kırılma değişikliklerinden kaçınmak için paket sürümünü sabitleyin.

## Adım 1: QR barkod oluşturucusunu başlatın

İlk satır, bir QR kodu (`EncodeTypes.QR`) üretmesi gerektiğini ve kodlanacak yükün `"ASPOSE"` dizesi olduğunu bilen bir `BarcodeGenerator` örneği oluşturur.

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

// Step 1 – create the QR barcode generator with the desired text
BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, "ASPOSE");
```

**Neden önemli:**  
`EncodeTypes.QR`, kütüphaneye QR sembolünü kullanmasını söyler. Bu argüman atlanırsa, oluşturucu varsayılan (Code128) sürüme geri döner ve ortaya çıkan görüntü bir QR kodu olarak taranamaz.

## Adım 2: Modül boyutunu (piksel boyutu) tanımlayın

Bir QR kodu kare modüllerden oluşur. `XDimension` özelliği, her bir modülün kaç piksel kapladığını kontrol eder. `4` olarak ayarlandığında 4 × 4 piksel modül elde edilir; bu, ekrandaki okunabilirlik ile dosya boyutu arasında iyi bir denge sağlar.

```csharp
// Step 2 – adjust the size of each QR module (pixel dimension)
qrGenerator.Parameters.Barcode.XDimension.Pixels = 4;
```

**Neden önemli:**  
Modül boyutu çok küçük olursa (ör. 1 piksel), düşük çözünürlüklü ekranlarda kod okunamaz hale gelebilir. Tam tersine, çok büyük bir modül (ör. 10 piksel) görüntü boyutunu artırır ancak pratik bir fayda sağlamaz.

## Adım 3: İhtiyacınız olan Micro QR sürümünü seçin

Micro QR kodları dört sürümde (M1‑M4) gelir. M4 sürümü, en fazla 35 sayısal karakter ya da 21 alfanümerik karakter depolayabilir; bu da kısa tanımlayıcılar için idealdir. Aşağıdaki satır, oluşturucunun **Micro QR sürüm M4** kullanmasını zorlar.

```csharp
// Step 3 – select the specific Micro QR version (M4) to control data capacity
qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.VersionM4;
```

**Neden önemli:**  
Sürüm açıkça ayarlanmazsa, kütüphane veriye sığan en küçük sürümü seçer. Özellikle diğer grafiklerle hizalama için bilinen bir modül sayısına ihtiyaç duyduğunuzda, `VersionM4` belirtilmesi her seferinde aynı boyutları garanti eder.

## Adım 4: Barkodu PNG görüntüsü olarak kaydedin

Son adım, oluşturulan QR kodunu diske yazar. PNG kayıpsızdır ve güvenilir tarama için gereken keskin kenarları korur.

```csharp
// Step 4 – save the generated QR code as a PNG image
qrGenerator.Save("YOUR_DIRECTORY/QRVersionM4.png", BarCodeImageFormat.Png);
```

> **Önemli:** `YOUR_DIRECTORY` ifadesini, kodun çalıştığı makinede mevcut olan mutlak ya da göreli bir yol ile değiştirin. `Save` metodu, klasör bulunamazsa bir `DirectoryNotFoundException` fırlatır.

### Beklenen çıktı

Program çalıştıktan sonra hedef klasörde **QRVersionM4.png** adlı bir dosya bulacaksınız. Herhangi bir görüntü görüntüleyicide açtığınızda, “ASPOSE” kelimesini kodlayan temiz bir Micro QR (M4) görürsünüz. Akıllı telefon QR okuyucusuyla tarandığında aynı metin döner.

![QR code generated by Aspose.BarCode showing the text “ASPOSE”. The image is saved as a PNG file.](/images/qr-version-m4.png){: .center width="250"}

*Görsel alt metni (SEO ve erişilebilirlik için):* **Aspose.BarCode ile oluşturulmuş QR barkodu; QR barkod nasıl oluşturulur ve PNG görüntüsü olarak kaydedilir gösteriyor**.

## Tam, çalıştırılabilir örnek

Aşağıda, dört adımı bir araya getiren bağımsız bir konsol uygulaması yer alıyor. Kodu yeni bir `Program.cs` dosyasına kopyalayın, NuGet paketlerini geri yükleyin ve çalıştırın.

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

**Tam örnek açıklaması**

* `using` ifadeleri Aspose.BarCode ad alanını içe aktarır.
* Tüm yapılandırma, barkod‑özel ayarları gruplayan `Parameters` özelliği üzerinden yapılır.
* `Save` metodu iki argüman alır: dosya adı (yol dahil) ve istenen görüntü formatı (`BarCodeImageFormat.Png`).

Program çalıştırıldığında şu çıktı verir:

```
QR barcode saved to QRVersionM4.png
```

ve yürütülebilir dosyanın bulunduğu klasörde görüntü dosyasını oluşturur.

## Yaygın varyasyonların ele alınması

| Durum | Ne değiştirilmeli | Sebep |
|-----------|----------------|--------|
| **Farklı yük** | `"ASPOSE"` ifadesini istediğiniz UTF‑8 dizesiyle değiştirin (ör. `"https://example.com"`). | QR kodları URL, iletişim bilgisi veya kısa metin gibi her şeyi kodlayabilir. |
| **Daha büyük QR sürümü** | `qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.Version7;` (veya Micro olmayan başka bir sürüm) olarak ayarlayın. | Veri, Micro QR kapasitesini aştığında gerekir. |
| **Yüksek çözünürlük** | `XDimension.Pixels` değerini `6` ya da `8` olarak artırın. | Büyük yüzeylerde baskı yapılırken her modülün net görülmesi için faydalıdır. |
| **Farklı görüntü formatı** | `BarCodeImageFormat.Jpeg` ya da `BarCodeImageFormat.Bmp` kullanın. | JPEG, web için dosya boyutunu azaltır; BMP eski sistemler tarafından istenebilir. |
| **Şeffaf arka plan** | `qrGenerator.Parameters.Barcode.BackgroundColor = Color.Transparent;` olarak ayarlayın. | QR kodunun beyaz kutu olmadan renkli UI öğelerinin üzerine yerleştirilmesini sağlar. |

### Kenar‑durumları

* **Klasör izinleri:** Uygulama kısıtlı bir hizmet hesabı altında çalışıyorsa, hedef klasörün yazma izni olduğundan emin olun.
* **Unicode karakterleri:** Aspose.BarCode UTF‑8 destekler, ancak bazı eski tarayıcılar belirli scriptleri işleyemeyebilir. Hedef tarayıcı donanımıyla test edin.
* **Sürüm‑otomatik seçimi:** `QrVersion` ayarı atlandığında, kütüphane sığan en küçük sürümü seçer. Bu, dinamik veri için uygundur ancak son görüntü boyutunu öngörülemez kılar.

## Üretim kodu için en iyi uygulamalar

1. **Girdi uzunluğunu doğrulayın** ve jeneratöre atamadan önce kontrol edin. Dize, seçilen sürümün kapasitesini aşarsa kütüphane bir istisna fırlatır.
2. **Oluşturmayı `try/catch` bloğu içinde sarın**; anlamlı hataları (ör. bellek yetersizliği, geçersiz yol) ortaya çıkarın.
3. **Jeneratörü önbelleğe alın**; aynı ayarlarla çok sayıda QR kodu üretmeniz gerekiyorsa yalnızca yük dizesi değişir.
4. **Jeneratörü dispose edin**; `IDisposable` uygular ve yerel kaynakları serbest bırakır:

   ```csharp
   using (BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, data))
   {
       // configuration and Save calls
   }
   ```

## Sonuç

Artık **QR barkod oluşturma**, boyut kontrolü, **Micro QR** sürüm seçimi ve C# içinde **QR görüntü** dosyası oluşturma konularını biliyorsunuz. Başlatma, modül boyutu, sürüm seçimi ve kaydetme adımlarını izleyerek QR kodlarını e‑posta eklerinden ekran üstü bindirmelere kadar uygulamanızın ihtiyaç duyduğu her yere yerleştirebilirsiniz.

Sonraki adımda, farklı hata‑düzeltme seviyeleriyle **QR kodu üretme**, QR sembollerine logo ekleme veya CSV listesinden toplu QR görüntüsü üretme gibi konuları keşfedin. Bu konular, burada ele alınan temeller üzerine inşa edilir ve aynı Aspose.BarCode API’si ile uygulanabilir.

Modül boyutlarını, alternatif formatları veya dinamik veri kaynaklarını denemekten çekinmeyin. Sorularınız olursa, Aspose.BarCode belgeleri ve topluluk forumları ayrıntılı örnekler ve sorun giderme ipuçları sunar. Kodlamanın tadını çıkarın!

## Bir Sonraki Öğrenmeniz Gerekenler

Aşağıdaki öğreticiler, bu kılavuzda gösterilen tekniklere dayanarak yakın ilişkili konuları kapsar. Her kaynak, ek API özelliklerini ustalaşmanıza ve projelerinizde alternatif uygulama yaklaşımlarını keşfetmenize yardımcı olacak tam çalışan kod örnekleri ve adım adım açıklamalar içerir.

- [How to create barcode image with Aspose.Barcode – step‑by‑step guide](/barcode/english/python-java/general/how-to-create-barcode-image-with-aspose-barcode-step-by-step/)
- [Create barcode image and save PNG format in C# with Aspose.BarCode](/barcode/english/net/one-dimensional-barcode-types/create-barcode-image-and-save-png-format-in-c/)
- [How to create micro pdf417 barcode and generate PNG in C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-and-generate-png-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}