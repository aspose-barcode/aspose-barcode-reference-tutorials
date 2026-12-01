---
category: general
date: 2026-11-30
description: QR modunu ayarlayarak, barkodu özelleştirerek ve UTF‑8 metinle genişletilmiş
  bir QR kodu oluşturarak C#'ta QR görüntüsünü kaydedin.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- save QR image
- how set QR mode
- how customize QR
- create extended QR code
- how to add UTF8
language: tr
lastmod: 2026-11-30
og_description: QR modunu ayarlayarak, barkodu özelleştirerek ve UTF‑8 metin ekleyerek
  genişletilmiş bir QR kodu oluşturmak için C#'ta QR görüntüsünü kaydedin.
og_image_alt: Screenshot showing a saved QR image generated with custom mode and extended
  text
og_title: C#'ta özel modda QR görüntüsünü kaydet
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
title: C#'ta özel mod ve genişletilmiş metinle QR görüntüsünü kaydet
url: /tr/python-java/general/save-qr-image-with-custom-mode-and-extended-text-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Özel mod ve genişletilmiş metinle QR görüntüsü kaydetme C#'ta

Kodlama modunu kontrol ederken **QR görüntüsü kaydetmek** istiyorsanız, bu kılavuz tam olarak nasıl yapılacağını gösterir. QR modunu nasıl ayarlayacağınızı, barkodun görünümünü nasıl özelleştireceğinizi ve birkaç karakter setini—UTF‑8 metni dahil—karıştıran genişletilmiş bir QR kodu nasıl oluşturacağınızı öğreneceksiniz.

Farklı kodlamalar içeren bir QR kodu oluşturmak, tek bir sembolde çok dilli veri yerleştirmek istediğinizde faydalıdır. Aşağıdaki örnek Aspose.BarCode for .NET kütüphanesini kullanıyor, ancak kavramlar genişletilmiş kod metnini destekleyen herhangi bir QR‑oluşturma API'sine uygulanabilir.

## QR görüntüsü kaydetme – adım adım kılavuz

Aşağıdaki bölümler, gerekli her adımı size adım adım gösterir. Her kod parçacığı eksiksiz ve çalıştırılmaya hazırdır.

### Önkoşullar

- .NET 6.0 veya üzeri (örnek .NET 6 hedefli)
- Aspose.BarCode for .NET NuGet paketi (`Install-Package Aspose.BarCode`)
- Tercih ettiğiniz bir IDE veya editör (Visual Studio, VS Code, Rider, vb.)

### Tam kaynak kodu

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

**Programın yaptığı şey**

1. **Genişletilmiş QR kod metni için bir oluşturucu oluşturma** – `QrExtCodetextBuilder`, birden fazla ECI (Extended Channel Interpretations) segmentini birleştirmenizi sağlar.
2. Windows‑1251, UTF‑8 ve UTF‑16BE için **ECI ekleme**, diğer kodlamalarla birlikte **UTF8 nasıl eklenir** gösterir.
3. **Düz metin ekleme** (`"!!!"`) – ECI işaretleyicisine ihtiyaç duymayan.
4. `EncodeTypes.QR` ve birleştirilmiş kod metniyle `BarcodeGenerator` **örneklemesi**.
5. QR kodlama modunu `ExtendedCodetext` olarak **ayarla**, **QR modu nasıl ayarlanır** sorusuna yanıt verir.
6. **Barkodu özelleştir** – piksel boyutu ve insan tarafından okunabilir gösterim metni **QR nasıl özelleştirilir** örneklerini gösterir.
7. **QR görüntüsünü** PNG dosyası olarak **kaydet**, **QR görüntüsü kaydet** ana hedefini gerçekleştirir.

### Genişletilmiş kod metni için QR modunu nasıl ayarlarsınız

QR spesifikasyonu, birkaç kodlama modu tanımlar (Numeric, Alphanumeric, Byte, Kanji). Karakter setlerini karıştırmanız gerektiğinde **ExtendedCodetext** modunu etkinleştirmeniz gerekir:

```csharp
generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ExtendedCodetext;
```

Bu özelliği ayarlamak, jeneratöre `QrExtCodetextBuilder` ile eklediğiniz ECI işaretleyicilerine saygı göstermesini söyler. Bu mod olmadan, kütüphane tüm dizeyi tek bir bayt dizisi olarak ele alır ve amaçlanan çok dilli düzeni kaybeder.

### QR görünümünü nasıl özelleştirirsiniz

Bir QR kodunu özelleştirmek sadece boyutunu değiştirmekten daha fazlasıdır. Şunları kontrol edebilirsiniz:

| Özellik                               | Etki |
|---------------------------------------|------|
| `XDimension.Pixels`                   | Tek bir QR modülünün (piksel) genişliği |
| `CodeTextParameters.TwoDDisplayText` | QR sembolünün altında gösterilen metin |
| `BarCodeColor` (optional)            | Çubukların ön plan rengi |
| `BackgroundColor` (optional)         | Arka plan doldurma rengi |

Koddan örnek:

```csharp
generator.Parameters.Barcode.XDimension.Pixels = 4;
generator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "ExtendedCodetext mode";
```

Bu ayarlar, taranabilir ve UI'nizle estetik olarak uyumlu bir QR kodu sağlar.

### Birden fazla kodlama ile genişletilmiş QR kodu oluşturma

`QrExtCodetextBuilder`, düşük seviyeli ECI sözdizimini soyutlar. `AddECICodetext` çağrısı her seferinde bir segment oluşturur:

```csharp
qrBuilder.AddECICodetext(ECIEncodings.Win1251, "Aspose");
qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");
qrBuilder.AddECICodetext(ECIEncodings.UTF16BE, "を行く");
```

- **Win1251** – Kiril alfabesi için faydalıdır.
- **UTF‑8** – çoğu modern dili kapsar, bu yüzden sıkça **UTF8 nasıl eklenir** sorusunu sorarsınız.
- **UTF‑16BE** – belirli Doğu Asya karakterleri için gereklidir.

`GetExtendedCodetext()` çağrıldığında, oluşturucu uygun ECI işaretleyicilerini içeren tek bir dize döndürür. QR jeneratörü daha sonra her segmenti tam olarak tanımlandığı gibi gömer.

### QR koduna UTF‑8 metin nasıl eklenir

UTF‑8 eklemek tek bir satırdır:

```csharp
qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");
```

QR jeneratörü zaten **ExtendedCodetext** modunda olduğundan, UTF‑8 segmenti doğru ECI tanımlayıcısı (26) ile kodlanır. Bu, ECI'yi anlayan tarayıcıların metni doğru şekilde çözümlemesini sağlar.

### Görüntünün kaydedildiğini doğrulama

Programı çalıştırdıktan sonra, yürütme dizininde `QrEncodeModeExtendedCodetext.png` adlı bir dosya görmelisiniz. Dosyayı açmak, içinde üç ayrı metin bloğu kodlanmış bir QR sembolü gösterir. Kodu modern bir QR okuyucu ile taradığınızda şu görüntülenir:

```
Aspose
常に先
を行く!!!
```

Dosya eksikse, uygulamanın hedef klasöre yazma izni olduğundan emin olmak için iki kez kontrol edin.

## Yaygın tuzaklar ve profesyonel ipuçları

- **`QrEncodeMode` ayarlamayı unutmayın** – bunu yapmazsanız, ECI işaretleyicileri göz ardı edilir ve QR düz bir bayt akışı haline gelir.
- **Piksel boyutu önemlidir** – 2 px'den düşük bir değer, düşük çözünürlüklü ekranlarda sembolün okunamaz olmasına neden olabilir.
- **UTF‑8 vs UTF‑16** – özel bir UTF‑16 ihtiyacınız yoksa UTF‑8 seçin, çünkü UTF‑8 daha küçük bir QR sembolü üretir.
- **Test** – oluşturulan QR kodunu en az iki farklı tarayıcı uygulamasıyla (ör. Android Kamera, ZXing) test edin; tüm ECI segmentlerinin doğru yorumlandığını doğrulayın.

## Sonuç

Artık QR modunu kontrol ederken, görsel özellikleri özelleştirerek ve birkaç karakter kodlamasını—**UTF8 nasıl eklenir** metni dahil—karıştıran bir **genişletilmiş QR kodu** oluşturarak **QR görüntüsü kaydetmeyi** biliyorsunuz. Tam örnek, genişletilmiş kod metnini oluşturma aşamasından son PNG dosyasını kaydetmeye kadar her adımı gösterir.

Buradan aşağıdaki konuları keşfedebilirsiniz:

- Hata düzeltme seviyeleri ekleme (`generator.Parameters.Barcode.QR.ErrorLevel`)
- QR sembolünün içine logo veya görüntü yerleştirme
- Benzer genişletilmiş metin teknikleriyle diğer 2‑D barkodları (DataMatrix, Aztec) oluşturma

Farklı ECİ'ler, modül boyutları ve renklerle uygulamanızın markasına uygun şekilde denemeler yapmaktan çekinmeyin. İyi kodlamalar!

## Sonraki Öğrenmeniz Gerekenler

Aşağıdaki öğreticiler, bu kılavuzda gösterilen tekniklere dayanan yakından ilgili konuları kapsar. Her kaynak, ek API özelliklerini öğrenmenize ve kendi projelerinizde alternatif uygulama yaklaşımlarını keşfetmenize yardımcı olmak için adım adım açıklamalar içeren tam çalışan kod örnekleri sunar.

- [Barkodu görüntü olarak kaydetme – tam C# kılavuzu](/barcode/english/net/compact-pdf417-encoding/how-to-save-barcode-as-an-image-complete-c-guide/)
- [C# ile barkod görüntüsü oluşturma ve PNG formatında kaydetme – Aspose.BarCode](/barcode/english/net/one-dimensional-barcode-types/create-barcode-image-and-save-png-format-in-c/)
- [Python ile QR Kod Görüntüsü Oluşturma – Aspose.Barcode – Tam Kılavuz](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}