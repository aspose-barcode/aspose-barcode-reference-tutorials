---
category: general
date: 2026-11-30
description: C#'ta QR barkod oluşturmayı, QR kod görüntüsü üretmeyi ve ECI kodlamasını
  etkinleştirmeyi öğrenin. Tam kaynak kodlu adım adım rehber.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create qr barcode
- generate qr code image
- how to generate qr
- how to export qr
- how to enable eci
language: tr
lastmod: 2026-11-30
og_description: Bu kapsamlı öğretici ile C#'ta QR barkod oluşturun. QR kod görüntüsü
  oluşturmayı, ECI kodlamasını etkinleştirmeyi ve sonucu dışa aktarmayı öğrenin.
og_image_alt: Screenshot showing a generated QR barcode created with C# code
og_title: C#'ta QR barkod oluşturma – görüntüleri oluşturma ve dışa aktarma için tam
  rehber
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
title: C#'ta QR barkod nasıl oluşturulur ve görüntü olarak dışa aktarılır
url: /tr/python-java/general/how-to-create-qr-barcode-and-export-it-as-an-image-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# QR barkod nasıl oluşturulur ve C#'ta görüntü olarak dışa aktarılır

Bir pazarlama kampanyası, envanter sistemi veya kimlik doğrulama akışı için **QR barkod oluşturmanız** gerektiğinde, bu kılavuz tam olarak nasıl yapılacağını gösterir. QR kod görüntüsü oluşturmayı, UTF‑8 karakterler için ECI'yi etkinleştirmeyi ve sonucu bir PNG dosyasına dışa aktarmayı adım adım anlatacağız—tüm bunlar Aspose.BarCode kütüphanesinin **BarcodeGenerator** sınıfı ile.

Kılavuzu, bir web sayfasına gömebileceğiniz, bir etikete basabileceğiniz veya e-posta ile gönderebileceğiniz net bir QR görüntüsü üreten, çalıştırmaya hazır bir C# programı ile tamamlayacaksınız. Adımlar ayrıca **ECI nasıl etkinleştirilir** konusunu da kapsar; bu, QR yükünün ASCII dışı metin içermesi durumunda yaygın bir gereksinimdir.

## Önkoşullar

* .NET 6.0 veya daha yenisi (kod .NET Framework 4.7+ ile de çalışır)
* Visual Studio 2022 veya herhangi bir C# IDE
* **Aspose.BarCode for .NET** NuGet paketi (`Install-Package Aspose.BarCode`)

Ek bir yapılandırma gerekmez; kütüphane QR kodlamasını kutudan çıkar çıkmaz yönetir.

## Adım 1: QR barkod oluşturucu oluşturma – **create qr barcode**'ın çekirdeği

İlk işlem, `BarcodeGenerator`'ı `EncodeTypes.QR` türü ve kodlamak istediğiniz metinle örneklemektir.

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

*Bu adım neden?*  
`BarcodeGenerator`, tüm barkod oluşturma görevleri için giriş noktasıdır. `EncodeTypes.QR`'yi geçirerek, kütüphaneye bir QR matrisi oluşturmasını söylersiniz ve ikinci argüman yükü (payload) sağlar. Bu, **create QR barcode**'ın temel kısmıdır.

## Adım 2: Modül boyutunu ayarlama – **generate QR code image** yaparken okunabilirliği artırır

Bir QR kodu, modül adı verilen küçük karelerden oluşur. Piksel boyutunu (`XDimension.Pixels`) ayarlamak, her bir modülün son görüntüde ne kadar büyük görüneceğini kontrol eder.

```csharp
        // Step 2: Set the module size (pixel dimension) for better readability
        generator.Parameters.Barcode.XDimension.Pixels = 4;
```

`4` piksel per modül değeri, tipik kısa bir yük için 200 × 200 piksel bir görüntü üretir; bu, dosya boyutu ve tarama güvenilirliğini dengeler. Daha büyük baskılar için değeri artırabilir veya ekranda kompakt görüntüleme için azaltabilirsiniz.

## Adım 3: ECI kodlamasını etkinleştirme – **how to enable eci** sorusunun cevabı

ECI (Extended Channel Interpretation), bir QR tarayıcısına verinin belirli bir karakter kümesi (ör. UTF‑8) kullandığını bildirir. Bu, yükünüzde aksanlı karakterler, emoji'ler veya herhangi bir ASCII dışı sembol bulunduğunda kritik öneme sahiptir.

```csharp
        // Step 3: Enable ECI encoding mode and specify UTF‑8 as the character set
        generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ECIEncoding;
        generator.Parameters.Barcode.QR.QrECIEncoding = ECIEncodings.UTF8;
```

*Neden ECI etkinleştirilmeli?*  
ECI olmadan, QR okuyucu ISO‑8859‑1 varsayar ve bu çok dilli metni bozabilir. `QrEncodeMode`'u `ECIEncoding` olarak ayarlamak ve `UTF8` seçmek, kodlanan baytların orijinal dizeyle eşleşmesini garanti eder.

## Adım 4: QR kod görüntüsünü kaydetme – **how to export qr**'ın son parçası

Oluşturucuyu yapılandırdıktan sonra, sadece `Save` metodunu çağırırsınız. Metot bir dosya yolu ve bir görüntü formatı enum'ı alır.

```csharp
        // Step 4: Save the generated QR code image to a file
        generator.Save("QrEncodeModeECIEncoding.png", BarCodeImageFormat.Png);
    }
}
```

PNG formatı keskin kenarları korur, bu da tarayıcıların tercih ettiği bir özelliktir. `QrEncodeModeECIEncoding.png` dosyası projenin çıktı klasöründe (genellikle `bin\Debug\net6.0`) görünecektir.

## Tam örnek – **create qr barcode**'dan kullanıma hazır bir görüntüye

Tüm parçaları bir araya getirerek, işte tam, bağımsız program:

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

### Beklenen çıktı

Programı çalıştırmak `UnicodeQr.png` dosyasını oluşturur. Dosyayı açtığınızda, bir akıllı telefonla tarandığında şu şekilde çözülen standart bir QR matrisi görürsünüz:

```
Пример текста с Unicode 🚀
```

ECI'yi **etkinleştirdiğimiz** için, tarayıcı Kiril karakterlerini ve roket emoji'sini doğru şekilde gösterir.

## Farklı formatlarda QR kod görüntüsü nasıl oluşturulur

PNG yerine JPEG, BMP veya SVG'ye ihtiyacınız varsa, sadece `BarCodeImageFormat` argümanını değiştirin:

```csharp
generator.Save("QrCode.jpg", BarCodeImageFormat.Jpeg);
generator.Save("QrCode.svg", BarCodeImageFormat.Svg);
```

Tüm formatlar aynı kodlama ayarlarını korur, bu yüzden **how to generate QR** görüntü türleri arasında tutarlı kalır.

## Web uygulamaları için QR nasıl dışa aktarılır

Web API'leri genellikle QR görüntüsünü bir bayt dizisi olarak döndürür. Önceki kodu aşağıdaki gibi uyarlayabilirsiniz:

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

Bu snippet, dosya sistemine dokunmadan bir sunucu tarafı uç noktadan **how to export QR** sorusuna yanıt verir.

## Yaygın tuzaklar ve en iyi uygulamalar

| Sorun | Neden olur | Çözüm |
|-------|------------|------|
| Tarayıcılar bozuk metin döndürür | Yük Unicode içerdiğinde ECI etkinleştirilmemiş | Set `QrEncodeMode = ECIEncoding` and `QrECIEncoding = UTF8` |
| Görüntü ölçeklendikten sonra bulanık görünür | Düşük `XDimension.Pixels` değeri | Kaydetmeden önce piksel boyutunu artırın (ör. `6` veya `8`) |
| Dosya yolu `UnauthorizedAccessException` hatası verir | Uygulamanın yazılabilir dizini dışına yazmaya çalışmak | Göreli bir yol veya `%TEMP%` klasörünü kullanın |
| PNG dosya boyutu büyük | Yüksek modül boyutu + sıkıştırma yok | `BarCodeImageFormat.Jpeg`'i kayıplı sıkıştırma için kullanın veya `XDimension`'ı düşürün |

### Pro ipucu

Fiziksel medyada baskı için **create QR barcode** yaptığınızda, bir vektör formatı (`Svg`) oluşturun ve rasterleştirmeyi yazıcıya bırakın. Vektör görüntüler keskinliğini kaybetmeden ölçeklenir, bu da QR kodunun herhangi bir boyutta taranabilir olmasını sağlar.

## Sonraki adımlar

* **Generate QR code image** özel renklerle (`generator.Parameters.Barcode.ForeColor = Color.Blue;`).
* `generator.Parameters.Barcode.QR.QrLogo` kullanarak QR kodun ortasına bir logo ekleyin.
* Aynı `BarcodeGenerator` sınıfını kullanarak diğer barkod tiplerini (DataMatrix, PDF417) keşfedin.

**create QR barcode**, **generate QR code image**, **how to enable ECI** ve **how to export QR** konularında uzmanlaşarak, herhangi bir .NET uygulamasına sağlam, çok dilli QR kodları yerleştirebilirsiniz.

---

## Sonra Ne Öğrenmelisiniz?

Aşağıdaki öğreticiler, bu kılavuzda gösterilen tekniklere dayanan ve yakından ilgili konuları kapsar. Her kaynak, ek API özelliklerini öğrenmenize ve kendi projelerinizde alternatif uygulama yaklaşımlarını keşfetmenize yardımcı olacak adım adım açıklamalar içeren tam çalışan kod örnekleri sunar.

- [Python ile QR Kod Görüntüsü Nasıl Oluşturulur – Aspose.Barcode – Tam Kılavuz](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)
- [Java ile QR kod nasıl oluşturulur – Aspose.BarCode kütüphanesi kullanarak](/barcode/english/java/barcode-rendering-techniques/)
- [C#'ta PDF417 barkod görüntüsü nasıl oluşturulur – tam kılavuz](/barcode/english/net/compact-pdf417-encoding/generate-pdf417-barcode-in-c-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}