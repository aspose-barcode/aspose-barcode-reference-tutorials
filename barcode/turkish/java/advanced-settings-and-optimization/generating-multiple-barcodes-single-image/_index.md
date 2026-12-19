---
date: 2026-12-19
description: Aspose.BarCode for Java kullanarak QR code java oluşturmayı ve tek bir
  görüntüde birden fazla barkod oluşturmayı öğrenin. Kurulum, kod ve sorun giderme
  konularını içerir.
images:
- /java/advanced-settings-and-optimization/generating-multiple-barcodes-single-image/og-image.png
keywords:
- create qr code java
- java barcode library
- generate multiple barcodes
- aspose trial license
- how to create qr
lastmod: 2026-12-19
linktitle: Tek bir görüntüde birden fazla barkod oluşturma
og_description: Aspose.BarCode for Java kullanarak QR code java oluşturun ve çeşitli
  barkod türlerini tek bir görüntüde birleştirin. Bu adım adım kılavuz, kod parçacıklarını,
  yapılandırma ipuçlarını ve güvenilir barkod oluşturma için sorun giderme tavsiyelerini
  gösterir.
og_image_alt: Screenshot of a Java application generating a QR code and other barcodes
  on one combined image
og_title: QR code java oluşturma – görüntüde birden fazla barkod oluşturma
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
title: QR code java oluşturma – tek bir görüntüde birden fazla barkod oluşturma
url: /tr/java/advanced-settings-and-optimization/generating-multiple-barcodes-single-image/
weight: 19
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# QR kod oluşturma java – tek bir görüntüde birden fazla barkod oluşturma

## Giriş

Bu öğreticide **QR kod oluşturma java** nasıl yapılır ve **Aspose.BarCode for Java** kullanarak farklı barkod türlerini tek bir tuvalde birleştireceğinizi öğreneceksiniz. İster kompakt bir QR etiketi, ister ürün barkodu, ister 2‑D ve doğrusal sembolojilerin karışımı olsun, bu kılavuz proje kurulumundan son birleşik görüntünün kaydedilmesine kadar her adımı size gösterir—böylece barkod oluşturmayı Java uygulamalarınıza hemen entegre etmeye başlayabilirsiniz. Yaklaşım Java 8 ve üzeri sürümlerde çalışır ve aynı kod masaüstü, sunucu veya Android ortamlarında yeniden kullanılabilir.

## Hızlı cevaplar
- **Hangi kütüphane kullanılmalı?** Aspose.BarCode for Java, en kapsamlı semboloji setini sunar.  
- **Farklı barkod türlerini birlikte oluşturabilir miyim?** Evet, tek bir tuvalde CODE_39, QR, AZTEC ve daha fazlasını karıştırabilirsiniz.  
- **Geliştirme için lisansa ihtiyacım var mı?** Test için ücretsiz deneme sürümü yeterlidir; üretim için ticari lisans gereklidir.  
- **Hangi Java sürümü destekleniyor?** Java 8 ve üzeri tamamen uyumludur.  
- **Çıktı formatı yapılandırılabilir mi?** Birleşik görüntüyü PNG, JPEG, BMP veya TIFF olarak dışa aktarabilirsiniz.

## create QR code java nedir?

`create QR code java` bir metin dizesini akıllı telefonların veya barkod tarayıcıların okuyabileceği iki boyutlu bir matrise dönüştürme sürecidir. Java’da bu matris bir görüntü dosyası olarak işlenir ve görüntülenebilir, yazdırılabilir veya diğer belgeler içine gömülebilir. Aspose.BarCode for Java, kodlamayı, hata düzeltme seviyesini ve piksel renderını yönetir; böylece düşük seviyeli görüntü işleme ile uğraşmanız gerekmez.

## Java’da barkod oluşturmak için Aspose.BarCode Java neden kullanılmalı?

Aspose.BarCode, QR, Data Matrix, Code 128, AZTEC ve geleneksel doğrusal kodlar dahil 50’den fazla semboloji destekler—bu da onu çok yönlü bir Java barkod kütüphanesi yapar. Anti‑aliaslı görüntüleri 1200 dpi’ye kadar render eder ve 2000 × 2000 piksel’e kadar raster dosyaları üretebilir. Saf‑Java API’si, yerel sunuculardan bulut konteynerlerine kadar her JVM’de çalışır.

Ek faydalar arasında yüksek çözünürlüklü çıktı, kapsamlı özelleştirme seçenekleri ve tüm büyük platformlarda sorunsuz çalışan basit bir API bulunur.

## Önkoşullar

Başlamadan önce şunların kurulu olduğundan emin olun:

- Java temellerine sağlam bir hakimiyet.  
- `PATH` içinde yapılandırılmış JDK 8 veya daha yeni bir sürüm.  
- Aspose.BarCode for Java JAR’ı (resmi Aspose.BarCode for Java indirme sayfasından indirilebilir).  
- Örnek kodu düzenlemek ve çalıştırmak için IntelliJ IDEA veya Eclipse gibi bir IDE.  
- (İsteğe bağlı) Kısıtlamasız tam özellik setini değerlendirmek için bir deneme lisans dosyası.

## İsim alanlarını içe aktar

İçe aktarma ifadeleri Aspose.BarCode sınıflarını kapsam içine alır, böylece tam nitelikli adlar kullanmadan onlara referans verebilirsiniz.  

- `BarcodeGenerator`, veri dizelerinden barkod görüntüleri oluşturan temel sınıftır.  
- `EncodeTypes`, hangi barkod sembolojisinin üretileceğini belirten bir enum’dur.  
- `BarCodeImageFormat`, üretilen barkodun çıktı görüntü formatını tanımlar.

## Adım 1: kaynak dizinini ayarla

**Kaynak dizini**, oluşturulan tüm barkod görüntülerinin yazılacağı dosya sistemi klasörüdür. Bunu bir kez tanımlamak, projenizi düzenli tutar ve eski dosyaları temizlemeyi kolaylaştırır.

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

## Adım 2: barkod koleksiyonu oluştur

`HashMap<String, EncodeTypes>` her barkodun veri dizesini ve kullanmak istediğiniz sembolojiyi birlikte saklar. `HashMap`, anahtarları değerlere eşleyen bir Java koleksiyonudur. Bu koleksiyon, ardından gelen üretim döngüsünü yönlendirir.

```java
// The path to the resource directory.
String dataDir = Utils.getDataDir(GenerateMultipleBarcodesOnASingleImage.class)
        + "BarcodeReader/advanced_features/";
```

## Adım 3: barkod görüntülerini oluştur

Üretim döngüsü `HashMap` üzerinde yineleme yapar, her giriş için bir `BarcodeGenerator` oluşturur ve `generateBarCodeImage()` metodunu çağırarak bir `BufferedImage` elde eder.  

`BarcodeGenerator`, Aspose.BarCode for Java’da veri dizelerinden barkod görüntüsü oluşturan çekirdek sınıftır.  

`BufferedImage`, bellekte bir görüntüyü temsil eden Java sınıfıdır; daha sonra başka bir tuval üzerine çizilebilir. Tüm görüntüler, daha sonra birleştirme için bir `ArrayList<BufferedImage>` içine eklenir. `ArrayList`, Java’da yeniden boyutlandırılabilir bir liste uygulamasıdır.

```java
HashMap<String, EncodeTypes> collection = new HashMap<>();
collection.put("ONE123", EncodeTypes.CODE_39_STANDARD);
collection.put("Process Collection", EncodeTypes.DATA_MATRIX);
collection.put("Dictionary Collection", EncodeTypes.QR);
collection.put("X06712AT", EncodeTypes.CODE_128);
collection.put("979026000043", EncodeTypes.EAN_13);
collection.put("Aztec BarCode", EncodeTypes.AZTEC);
```

## Adım 4: birleştirilmiş görüntü oluştur

İlk olarak algoritma, tüm barkod görüntüleri arasındaki **maksimum genişliği** ve dikey olarak istiflemek için gereken **toplam yüksekliği** (isteğe bağlı boşluklarla birlikte) hesaplar. Ardından bu boyutta bir `BufferedImage` oluşturur ve her barkodu bir `Graphics2D` nesnesi kullanarak tuval üzerine çizer.  

`Graphics2D`, şekil ve görüntü çizmek için 2D render yetenekleri sağlayan bir Java sınıfıdır. Tek bir `Graphics2D` örneği yeniden kullanılarak nesne tahsis maliyeti azaltılır ve onlarca barkod işlenirken performans artırılır.

```java
ArrayList<BufferedImage> images = new ArrayList<>();
for (Object key : collection.keySet()) {
    BarcodeGenerator bb = new BarcodeGenerator((BaseEncodeType) collection.get(key));
    bb.setCodeText((String) key);
    images.add(bb.generateBarCodeImage());
}
```

## Adım 5: sonucu kaydet

Son olarak, birleşik görüntü `ImageIO.write` ile diske yazılır; format olarak belirttiğiniz (PNG, JPEG, BMP veya TIFF) seçenek kullanılır. `ImageIO.write`, bir `BufferedImage`ı seçilen formatta dosyaya yazar. Dosya yolu, daha önce tanımlanan kaynak dizinine göre görecelidir; böylece geliştirme ortamınızdan çıktıyı kolayca bulabilirsiniz.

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

## Birden fazla barkod oluşturmanın yaygın kullanım senaryoları

- **Paketleme etiketleri** – ürün, parti ve nakliye kodlarını tek bir etiket üzerinde birleştirerek baskı maliyetlerini düşürür.  
- **Etkinlik biletleri** – farklı tarama istasyonları için QR, Data Matrix ve Code 128 kimliklerini aynı bilette barındırır.  
- **Envanter yönetimi** – SKU, RFID etiketi verisi ve seri numaralarını birlikte göstererek hızlı denetim ve izlenebilirlik sağlar.  
- **Perakende fiyat etiketleri** – bir UPC barkodunun yanında çevrimiçi ürün detaylarına yönlendiren bir QR kodu gösterir; tümü tek bir baskı sayfasında yer alır.

## Sorun giderme ve ipuçları

- **Görüntü boyutu sorunları** – barkodlar arasındaki boşluğu artırmak veya azaltmak için `offset` değişkenini ayarlayın.  
- **Desteklenmeyen semboloji** – Aspose.BarCode sürümünüzün istediğiniz barkod tipini desteklediğini doğrulayın; yeni sürümler ek 2‑D kodlar ekler.  
- **Performans** – döngü içinde birçok görüntü üretirken tek bir `Graphics2D` nesnesi yeniden kullanarak nesne tahsis maliyetini en aza indirin.  
- **Bellek tüketimi** – çok büyük partilerde, tüm `BufferedImage` nesnelerini bellekte tutmak yerine her barkodu geçici bir dosyaya yazarak ve akış API’leriyle birleştirerek bellek kullanımını azaltın.

## Sıkça sorulan sorular

**S: Oluşturulan görüntüde tek tek barkodların görünümünü özelleştirebilir miyim?**  
C: Evet. `BarcodeGenerator` özelliklerini (`setBarColor`, `setBackgroundColor`, `setXDimension` vb.) kullanarak her barkodu tuvale eklemeden önce bağımsız olarak stil verebilirsiniz.

**S: Aspose.BarCode farklı barkod sembolojileriyle uyumlu mu?**  
C: Kesinlikle. Kütüphane, CODE_39, DATA_MATRIX, QR, CODE_128, EAN_13 ve AZTEC dahil 50+ sembolojiyi destekler; bu öğreticide gösterildiği gibi.

**S: Aspose.BarCode’u Java projemde nasıl entegre ederim?**  
C: Aspose.BarCode for Java indirme sayfasından JAR’ı indirin, projenizin sınıf yoluna ekleyin ve “İsim alanlarını içe aktar” bölümünde gösterildiği gibi gerekli sınıfları içe aktarın.

**S: Aspose.BarCode’u ticari uygulamalarda kullanabilir miyim?**  
C: Evet. Deneme sınırlamalarını kaldırmak ve tam üretim desteği almak için Aspose.BarCode lisans satın alma sayfasından bir lisans edinin.

**S: Aspose.BarCode için deneme seçenekleri mevcut mu?**  
C: Elbette. Aspose.BarCode ücretsiz deneme indirme sayfasından tam API erişimi sağlayan bir deneme lisansı alabilirsiniz.

**S: Yazdırma için yüksek çözünürlüklü bir QR kod nasıl oluşturulur?**  
C: `generateBarCodeImage()` metodunu çağırmadan önce `BarcodeGenerator` üzerindeki `setResolutionDpi` özelliğini ayarlayın, ardından kaybı önleyen bir format (ör. PNG) ile kaydedin.

**S: Birleştirilmiş görüntü kesilmiş gibi görünüyor, ne yapmalıyım?**  
C: `offset` ve tuval boyutu hesaplamalarının tüm barkod yüksekliklerini doğru şekilde kapsadığını doğrulayın; tuval yüksekliğini artırmak veya bireysel barkod boyutlarını küçültmek çoğu kesilme sorununu çözer.

## İlgili makaleler

- [How to Create Barcode Image Java – Add Border with Aspose](/barcode/java/image-manipulation/adding-borders-barcode-image/)
- [How to Generate Barcode Java: Save to Streams with Aspose.BarCode](/barcode/java/advanced-settings-and-optimization/saving-barcode-image-streams/)
- [How to Generate Barcode Java and Print Barcode with Aspose](/barcode/java/barcode-rendering-techniques/rendering-barcode-printer/)

**Son Güncelleme:** 2026-12-19  
**Test Edilen:** Aspose.BarCode for Java 24.11  
**Yazar:** Aspose

```java
File outputfile = new File(dataDir + "output.png");
ImageIO.write(resultBitmap, "png", outputfile);
```

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}