---
category: general
date: 2026-12-03
description: Aspose, Python'da ECI desteğiyle QR kodu oluşturur – ECI eklemeyi ve
  karışık dil metni içeren bir dizeden QR barkod oluşturmayı öğrenin.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- aspose generate qr
- how to add eci
- qr barcode from string
- qr code with eci
- mixed language qr
language: tr
lastmod: 2026-12-03
og_description: Aspose, Python'da ECI ile QR kodu oluşturur. Bu kılavuz, ECI eklemeyi,
  dizeden QR barkod oluşturmayı ve karışık dil verilerini işlemeyi gösterir.
og_image_alt: QR code generated with Aspose showing mixed language text and ECI
og_title: Aspose QR oluşturma – Python'da ECI ile çok dilli QR
schemas:
- author: Aspose
  dateModified: '2026-12-03'
  description: Aspose generate QR code with ECI support in Python – learn how to add
    ECI and build a QR barcode from string containing mixed language text.
  headline: 'Aspose generate QR: create a mixed‑language QR code with ECI in Python'
  type: TechArticle
tags:
- Aspose
- QR code
- Python
- Barcode generation
title: 'Aspose QR oluşturma: Python''da ECI ile çok dilli QR kodu oluştur.'
url: /tr/python/general/aspose-generate-qr-create-a-mixed-language-qr-code-with-eci/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose generate QR: ECI ile Python’da karışık‑dilli QR kodu oluşturma

Birden fazla dil içeren **aspose generate qr** görüntülerine ihtiyacınız varsa, bu kılavuz sadece birkaç Python satırıyla nasıl yapacağınızı gösterir. ECI (Extended Channel Identifier) segmentlerini nasıl ekleyeceğinizi, düz ve kodlanmış metni nasıl birleştireceğinizi ve sonunda hem İngilizce hem de Rusça karakterleri gösteren bir QR barkodu oluşturmayı öğreneceksiniz.

Karışık dil verileriyle QR kodları oluşturmak, uluslararası gönderi etiketleri, çok dilli pazarlama materyalleri veya tek bir sembolde Unicode metni gömmesi gereken herhangi bir uygulama için yaygın bir gereksinimdir. Bu öğreticinin sonunda, ECI desteğiyle bir QR kodu oluşturan tam işlevsel bir betiğe sahip olacak ve her adımın neden önemli olduğunu anlayacaksınız.

## Önkoşullar

- Python 3.8 veya daha yeni bir sürüm yüklü.
- Aktif bir **Aspose.BarCode for Python via .NET** lisansı (ücretsiz değerlendirme öğrenme için çalışır).
- `pip install aspose.barcode` komutunu sanal ortamınızda çalıştırın.
- QR kod standartları hakkında temel bilgi (isteğe bağlı ancak faydalı).

> **Pro ipucu:** Aspose sürümünüzü güncel tutun; en son sürüm (Aralık 2026 itibarıyla) ECI işleme için hata düzeltmeleri içerir.

## Adım 1: Gerekli Aspose ad alanlarını içe aktarın

İlk olarak **aspose generate qr** yaparken barkod oluşturma sınıflarını içe aktarırsınız. Sadece ihtiyacınız olanları içe aktarmak betiği hafif tutar.

```python
import aspose.barcode as barcode
from aspose.barcode.generation import ExtCodetextBuilder
```

- `aspose.barcode`, sembolü gerçek anlamda oluşturan `BarcodeGenerator` sınıfını sağlar.
- `ExtCodetextBuilder`, **qr code with eci** segmentlerini oluşturmanıza olanak tanır; bu, karışık dil verileri için gereklidir.

## Adım 2: Genişletilmiş kod metnini oluşturun

Bir **qr barcode from string**, düz metin, ECI‑kodlu metin veya her ikisinin bir kombinasyonunu içerebilir. `ExtCodetextBuilder`, QR spesifikasyonu tarafından gerektiren düşük seviyeli sözdizimini soyutlar.

```python
# Create a builder instance
builder = ExtCodetextBuilder()

# Add a plain (un‑encoded) segment – the basic English data
builder.add_plain_codetext("HELLO")

# Add an ECI segment for UTF‑8 (ECI value 26) and the Russian greeting
builder.add_eci_codetext(26, " – Привет")
```

### Neden `add_eci_codetext` kullanılır?

**how to add eci** adımı kritiktir çünkü QR kodları varsayılan olarak ISO‑8859‑1 kodlamasını kullanır. ECI 26’yı belirterek, dekodere sonraki baytların UTF‑8 olduğunu söylersiniz; bu da “Привет” gibi karakterlerin doğru yorumlanmasını sağlar. Bu adımı atlamak, çoğu tarayıcıda bozuk çıktı ile sonuçlanır.

## Adım 3: Birleştirilmiş genişletilmiş kod metnini alın

Builder hem düz hem de ECI segmentlerine sahip olduğunda, jeneratörün tüketebileceği tek bir dize çıkarırsınız.

```python
extended_text = builder.get_extended_codetext()
print("Extended codetext:", extended_text)
```

Yazdırılan değer aşağıdakine benzer:

```
Extended codetext: HELLO[ECI26] – Привет
```

Köşeli parantez içindeki kısım, ECI segmentinin iç temsilidir; bunu manuel olarak bir daha değiştirmeniz gerekmez.

## Adım 4: Aspose kullanarak QR barkodu oluşturun

Artık **qr barcode from string**'e sahip olduğunuzda, bunu `BarcodeGenerator`'a geçirin. Ayrıca kodlama tipini (`QR`) belirtebilir ve isteğe bağlı olarak görüntü boyutlarını veya hata düzeltme seviyesini ayarlayabilirsiniz.

```python
# Initialize the generator with QR type and the extended text
generator = barcode.BarcodeGenerator(barcode.EncodeTypes.QR, extended_text)

# Optional: increase error correction to level H for better resilience
generator.parameters.get_barcode().get_qr().error_correction = barcode.QRErrorCorrectionLevel.H

# Save the QR image to disk
output_path = "output/qr_extended.png"
generator.save(output_path)
print(f"QR code saved to {output_path}")
```

### Kodun yaptığı şey

- `EncodeTypes.QR`, Aspose'a QR sembolünü kullanmasını söyler.
- `error_correction = H`, yedekliliği en üst düzeye çıkarır; bu, QR çok dilli veri içerdiğinde faydalıdır.
- `save` yöntemi, herhangi bir görüntü görüntüleyicide açabileceğiniz bir PNG dosyası yazar.

## Adım 5: Sonucu doğrulayın

`qr_extended.png` dosyasını bir akıllı telefon tarayıcısı veya ECI destekleyen bir çevrimiçi QR çözücü (ör. ZXing’in çevrimiçi demosu) ile açın. Şu şekilde görmelisiniz:

```
HELLO – Привет
```

İngilizce kelime **HELLO** ve Rusça selam **Привет** doğru şekilde görünür, bu da **qr code with eci**'nin başarıyla oluşturulduğunu doğrular.

## Yaygın tuzaklar ve nasıl kaçınılır

| Sorun | Neden | Çözüm |
|-------|-------|-----|
| Bozuk Rusça metin | Eksik veya yanlış ECI değeri | UTF‑8 için `add_eci_codetext(26, ...)` kullanın |
| Tarayıcı kodu okuyamıyor | Düşük hata düzeltme seviyesi | `error_correction`'ı `Q` veya `H` olarak ayarlayın |
| Dosya kaydedilmedi | Dizin mevcut değil | Kaydetmeden önce hedef klasörü oluşturun (`os.makedirs("output", exist_ok=True)`) |
| Aspose içe aktarma hatası | Yanlış paket sürümü | `pip install --upgrade aspose.barcode` ile yükseltin |

## Örneği genişletmek

`add_eci_codetext`'i tekrarlayarak daha fazla dil segmenti ekleyebilirsiniz:

```python
builder.add_eci_codetext(26, " – こんにちは")   # Japanese Hiragana
builder.add_eci_codetext(26, " – 你好")        # Chinese Simplified
```

Her çağrı başka bir ECI segmenti ekler ve tek bir sembolde İngilizce, Rusça, Japonca ve Çince içeren gerçek bir **mixed language qr** oluşturmanıza olanak tanır.

## Hızlı kopyala‑yapıştır için tam betik

```python
import os
import aspose.barcode as barcode
from aspose.barcode.generation import ExtCodetextBuilder

# Ensure output directory exists
os.makedirs("output", exist_ok=True)

# 1️⃣ Build extended codetext
builder = ExtCodetextBuilder()
builder.add_plain_codetext("HELLO")
builder.add_eci_codetext(26, " – Привет")   # Russian text using UTF‑8 ECI

# 2️⃣ Retrieve combined text
extended_text = builder.get_extended_codetext()
print("Extended codetext:", extended_text)

# 3️⃣ Generate QR with Aspose
generator = barcode.BarcodeGenerator(barcode.EncodeTypes.QR, extended_text)
generator.parameters.get_barcode().get_qr().error_correction = barcode.QRErrorCorrectionLevel.H

# 4️⃣ Save image
output_file = "output/qr_extended.png"
generator.save(output_file)
print(f"QR code saved to {output_file}")
```

Betik'i `python generate_qr.py` ile çalıştırın. Çıktı görüntüsü `output` klasöründe bulunacaktır.

## Sonuç

Artık düz ve ECI‑kodlu segmentleri birleştiren **aspose generate qr** kodlarını nasıl oluşturacağınızı biliyorsunuz; bu, karışık dil içeriği içeren bir **qr barcode from string** oluşturmanızı sağlar. `ExtCodetextBuilder` ve `add_eci_codetext` metodunu kullanarak, ihtiyacınız olan herhangi bir Unicode metin için güvenilir bir şekilde **qr code with eci** oluşturabilirsiniz.

Sonra, özel renkler, logo ekleme veya CSV verilerinden toplu QR kodu oluşturma gibi diğer Aspose özelliklerini keşfedin. Bu konular, burada ele alınan kavramları doğal olarak genişletir ve üretim ortamları için sağlam, çok dilli barkod çözümleri oluşturmanıza olanak tanır.

---

## Sonra Ne Öğrenmelisiniz?

Aşağıdaki öğreticiler, bu kılavuzda gösterilen tekniklere dayanarak yakından ilgili konuları kapsar. Her kaynak, ek API özelliklerini öğrenmenize ve kendi projelerinizde alternatif uygulama yaklaşımlarını keşfetmenize yardımcı olmak için adım adım açıklamalar içeren tam çalışan kod örnekleri sunar.

- [Python’da Aspose.Barcode ile QR Kod Görüntüsü Oluşturma – Tam Kılavuz](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)
- [extcodetextbuilder aspose kullanımı: Karışık ECI Metinli QR Kodları Oluşturma](/barcode/english/python/general/use-extcodetextbuilder-aspose-generate-qr-codes-with-mixed-e/)
- [Aspose.Barcode Python ile ECI kullanarak barkod oluşturma](/barcode/english/python/general/how-to-generate-barcode-with-eci-using-aspose-barcode-python/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}