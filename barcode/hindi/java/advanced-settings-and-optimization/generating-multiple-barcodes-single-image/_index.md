---
date: 2026-12-19
description: Aspose.BarCode for Java का उपयोग करके QR code java बनाना और एकल छवि पर
  कई बारकोड उत्पन्न करना सीखें। सेटअप, कोड और ट्रबलशूटिंग शामिल हैं।
images:
- /java/advanced-settings-and-optimization/generating-multiple-barcodes-single-image/og-image.png
keywords:
- create qr code java
- java barcode library
- generate multiple barcodes
- aspose trial license
- how to create qr
lastmod: 2026-12-19
linktitle: एकल छवि पर कई बारकोड उत्पन्न करना
og_description: Create QR code java और Aspose.BarCode for Java का उपयोग करके कई बारकोड
  प्रकारों को एकल छवि में संयोजित करें। यह चरण‑दर‑चरण गाइड कोड स्निपेट्स, कॉन्फ़िगरेशन
  टिप्स, और विश्वसनीय बारकोड जेनरेशन के लिए ट्रबलशूटिंग सलाह दिखाता है।
og_image_alt: Screenshot of a Java application generating a QR code and other barcodes
  on one combined image
og_title: Create QR code java – छवि पर कई बारकोड उत्पन्न करें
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
title: Create QR code java – एक छवि पर कई बारकोड उत्पन्न करें
url: /hi/java/advanced-settings-and-optimization/generating-multiple-barcodes-single-image/
weight: 19
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# QR कोड जावा बनाएं – एक छवि पर कई बारकोड उत्पन्न करें

## परिचय

इस ट्यूटोरियल में आप **how to create QR code java** सीखेंगे और **Aspose.BarCode for Java** का उपयोग करके कई विभिन्न बारकोड प्रकारों को एक ही कैनवास पर मिलाएंगे। चाहे आपको एक कॉम्पैक्ट QR लेबल, एक प्रोडक्ट बारकोड, या 2‑D और लीनियर सिम्बोलॉजीज़ का मिश्रण चाहिए, यह गाइड आपको प्रोजेक्ट सेटअप से लेकर अंतिम संयुक्त छवि को सेव करने तक हर कदम पर ले जाता है—ताकि आप तुरंत अपने जावा एप्लिकेशन्स में बारकोड जेनरेशन को इंटीग्रेट करना शुरू कर सकें। यह तरीका Java 8 और उसके बाद के संस्करणों पर काम करता है, और वही कोड डेस्कटॉप, सर्वर या एंड्रॉइड वातावरण में पुन: उपयोग किया जा सकता है।

## त्वरित उत्तर
- **What library should I use?** Aspose.BarCode for Java सबसे पूर्ण symbologies सेट प्रदान करता है।  
- **Can I generate different barcode types together?** हाँ, आप CODE_39, QR, AZTEC और अधिक को एक ही कैनवास पर मिला सकते हैं।  
- **Do I need a license for development?** परीक्षण के लिए एक फ्री ट्रायल काम करता है; उत्पादन के लिए एक कमर्शियल लाइसेंस आवश्यक है।  
- **Which Java version is supported?** Java 8 और नए संस्करण पूरी तरह संगत हैं।  
- **Is the output format configurable?** आप संयुक्त छवि को PNG, JPEG, BMP, या TIFF के रूप में एक्सपोर्ट कर सकते हैं।

## create QR code java क्या है?

`create QR code java` वह प्रक्रिया है जिसमें टेक्स्ट स्ट्रिंग को दो‑आयामी मैट्रिक्स में बदल दिया जाता है जिसे स्मार्टफ़ोन या बारकोड स्कैनर पढ़ सकते हैं। जावा में, यह मैट्रिक्स एक इमेज फ़ाइल के रूप में रेंडर किया जाता है जिसे प्रदर्शित, प्रिंट या अन्य दस्तावेज़ों में एम्बेड किया जा सकता है। Aspose.BarCode for Java एन्कोडिंग, एरर‑कोर्रेक्शन लेवल और पिक्सेल रेंडरिंग को संभालता है, इसलिए आपको लो‑लेवल इमेज मैनिपुलेशन स्वयं करने की आवश्यकता नहीं है।

## Aspose.BarCode Java का उपयोग क्यों करें बारकोड जावा उत्पन्न करने के लिए?

Aspose.BarCode 50 से अधिक सिम्बोलॉजीज़ का समर्थन करता है—जिसमें QR, Data Matrix, Code 128, AZTEC और पारंपरिक लीनियर कोड शामिल हैं—जिससे यह एक बहुमुखी जावा बारकोड लाइब्रेरी बनती है। यह एंटी‑एलियास्ड इमेजेज़ को 1200 dpi तक रेंडर करता है और 2000 × 2000 पिक्सेल तक रास्टर फ़ाइलें जनरेट कर सकता है। शुद्ध‑जावा API किसी भी JVM पर चलती है, चाहे वह ऑन‑प्रेमाइसेस सर्वर हो या क्लाउड कंटेनर।

अतिरिक्त लाभों में हाई‑रेज़ोल्यूशन आउटपुट, विस्तृत कस्टमाइज़ेशन विकल्प, और एक सरल API शामिल है जो सभी प्रमुख प्लेटफ़ॉर्म पर काम करता है।

## आवश्यकताएँ

शुरू करने से पहले सुनिश्चित करें कि आपके पास है:

- जावा मूलभूत सिद्धांतों की ठोस समझ।  
- JDK 8 या नया स्थापित और आपके `PATH` में कॉन्फ़िगर किया हुआ।  
- Aspose.BarCode for Java JAR (आधिकारिक Aspose.BarCode for Java डाउनलोड पेज से डाउनलोड करें)।  
- IntelliJ IDEA या Eclipse जैसे IDE, जिससे आप सैंपल को एडिट और रन कर सकें।  
- (वैकल्पिक) एक ट्रायल लाइसेंस फ़ाइल, यदि आप बिना प्रतिबंधों के पूरी फ़ीचर सेट का मूल्यांकन करना चाहते हैं।

## नेमस्पेस आयात करें

Import स्टेटमेंट्स Aspose.BarCode क्लासेज़ को स्कोप में लाते हैं, जिससे आप उन्हें पूरी‑क्वालिफाइड नामों के बिना रेफ़र कर सकते हैं।  

- `BarcodeGenerator` वह कोर क्लास है जो डेटा स्ट्रिंग से बारकोड इमेज बनाता है।  
- `EncodeTypes` एक enum है जो बताता है कि कौन सी बारकोड सिम्बोलॉजी जनरेट करनी है।  
- `BarCodeImageFormat` जनरेट किए गए बारकोड के आउटपुट इमेज फ़ॉर्मेट को परिभाषित करता है।

## चरण 1: रिसोर्स डायरेक्टरी सेट करें

**resource directory** वह फ़ोल्डर है जहाँ सभी जनरेट किए गए बारकोड इमेजेज़ लिखे जाएंगे। इसे एक बार परिभाषित करने से आपका प्रोजेक्ट व्यवस्थित रहता है और पुरानी फ़ाइलें साफ़ करना आसान हो जाता है।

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

## चरण 2: बारकोड्स का संग्रह बनाएं

`HashMap<String, EncodeTypes>` प्रत्येक बारकोड की डेटा स्ट्रिंग को उसकी सिम्बोलॉजी के साथ स्टोर करता है। `HashMap` जावा का एक कलेक्शन है जो कुंजियों को मानों से मैप करता है। यह कलेक्शन आगे के जनरेशन लूप को ड्राइव करता है।

```java
// The path to the resource directory.
String dataDir = Utils.getDataDir(GenerateMultipleBarcodesOnASingleImage.class)
        + "BarcodeReader/advanced_features/";
```

## चरण 3: बारकोड छवियां उत्पन्न करें

जनरेशन लूप `HashMap` पर इटरेट करता है, प्रत्येक एंट्री के लिए एक `BarcodeGenerator` बनाता है, और `generateBarCodeImage()` को कॉल करके एक `BufferedImage` प्राप्त करता है।  

`BarcodeGenerator` Aspose.BarCode for Java में कोर क्लास है जो डेटा स्ट्रिंग से बारकोड इमेज बनाता है।  

`BufferedImage` जावा क्लास है जो मेमोरी में इमेज का प्रतिनिधित्व करता है, जिसे आप बाद में किसी अन्य कैनवास पर ड्रॉ कर सकते हैं। सभी इमेजेज़ को बाद में कॉम्पोज़िंग के लिए `ArrayList<BufferedImage>` में जोड़ा जाता है। `ArrayList` जावा में एक रिसाइज़ेबल लिस्ट इम्प्लीमेंटेशन है।

```java
HashMap<String, EncodeTypes> collection = new HashMap<>();
collection.put("ONE123", EncodeTypes.CODE_39_STANDARD);
collection.put("Process Collection", EncodeTypes.DATA_MATRIX);
collection.put("Dictionary Collection", EncodeTypes.QR);
collection.put("X06712AT", EncodeTypes.CODE_128);
collection.put("979026000043", EncodeTypes.EAN_13);
collection.put("Aztec BarCode", EncodeTypes.AZTEC);
```

## चरण 4: संयुक्त छवि बनाएं

पहले, एल्गोरिद्म सभी बारकोड इमेजेज़ में **अधिकतम चौड़ाई** और **कुल ऊँचाई** (वर्टिकल स्टैकिंग के साथ वैकल्पिक स्पेसिंग) की गणना करता है। फिर वह उस आकार की एक `BufferedImage` बनाता है और प्रत्येक बारकोड को `Graphics2D` ऑब्जेक्ट का उपयोग करके कैनवास पर ड्रॉ करता है।  

`Graphics2D` जावा क्लास है जो 2D रेंडरिंग क्षमताएँ प्रदान करता है। एक ही `Graphics2D` इंस्टेंस को पुनः उपयोग करने से ऑब्जेक्ट अलोकेशन ओवरहेड कम होता है और कई बारकोड प्रोसेस करने पर प्रदर्शन सुधरता है।

```java
ArrayList<BufferedImage> images = new ArrayList<>();
for (Object key : collection.keySet()) {
    BarcodeGenerator bb = new BarcodeGenerator((BaseEncodeType) collection.get(key));
    bb.setCodeText((String) key);
    images.add(bb.generateBarCodeImage());
}
```

## चरण 5: परिणाम सहेजें

अंत में, कॉम्पोज़िट इमेज को `ImageIO.write` के साथ डिस्क पर लिखा जाता है, जिस फ़ॉर्मेट को आपने निर्दिष्ट किया है (PNG, JPEG, BMP, या TIFF)। `ImageIO.write` एक `BufferedImage` को चुने हुए फ़ॉर्मेट में फ़ाइल में लिखता है। फ़ाइल पाथ पहले परिभाषित रिसोर्स डायरेक्टरी के सापेक्ष होता है, जिससे आपके डेवलपमेंट एनवायरनमेंट से आउटपुट को ढूँढ़ना आसान हो जाता है।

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

## कई बारकोड उत्पन्न करने के सामान्य उपयोग केस

- **पैकेजिंग लेबल** – प्रोडक्ट, बैच और शिपिंग कोड को एक ही लेबल पर मिलाकर प्रिंटिंग लागत कम करें।  
- **इवेंट टिकट** – विभिन्न स्कैनिंग स्टेशनों के लिए QR, Data Matrix, और Code 128 आइडेंटिफ़ायर एम्बेड करें।  
- **इन्वेंटरी मैनेजमेंट** – तेज़ ऑडिट और ट्रेसेबिलिटी के लिए SKU, RFID टैग डेटा और सीरियल नंबर एक साथ दिखाएँ।  
- **रिटेल प्राइस टैग** – एक UPC बारकोड के साथ QR कोड दिखाएँ जो ऑनलाइन प्रोडक्ट विवरण से लिंक करता है, सब कुछ एक प्रिंटेबल शीट पर।

## समस्या निवारण और टिप्स

- **Image size issues** – `offset` वैरिएबल को समायोजित करके बारकोड्स के बीच की स्पेसिंग बढ़ाएँ या घटाएँ।  
- **Unsupported symbology** – सुनिश्चित करें कि आपका Aspose.BarCode संस्करण इच्छित बारकोड प्रकार का समर्थन करता है; नए रिलीज़ अतिरिक्त 2‑D कोड जोड़ते हैं।  
- **Performance** – लूप में कई इमेजेज़ जनरेट करते समय एक ही `Graphics2D` ऑब्जेक्ट को पुनः उपयोग करके ऑब्जेक्ट अलोकेशन ओवरहेड को न्यूनतम रखें।  
- **Memory consumption** – बहुत बड़े बैच के लिए, प्रत्येक बारकोड को एक टेम्पररी फ़ाइल में लिखने और स्ट्रीमिंग API का उपयोग करके कॉम्पोज़िट करने पर विचार करें, ताकि सभी `BufferedImage` ऑब्जेक्ट्स को एक साथ मेमोरी में रखने से बचा जा सके।

## अक्सर पूछे जाने वाले प्रश्न

**Q: क्या मैं जनरेट की गई इमेज में व्यक्तिगत बारकोड्स की उपस्थिति को कस्टमाइज़ कर सकता हूँ?**  
A: हाँ। `BarcodeGenerator` की प्रॉपर्टीज़ जैसे `setBarColor`, `setBackgroundColor`, और `setXDimension` का उपयोग करके प्रत्येक बारकोड को कैनवास में जोड़ने से पहले स्वतंत्र रूप से स्टाइल कर सकते हैं।

**Q: क्या Aspose.BarCode विभिन्न बारकोड सिम्बोलॉजीज़ के साथ संगत है?**  
A: बिल्कुल। लाइब्रेरी 50+ सिम्बोलॉजीज़ का समर्थन करती है, जिसमें CODE_39, DATA_MATRIX, QR, CODE_128, EAN_13, और AZTEC शामिल हैं, जैसा कि इस ट्यूटोरियल में दर्शाया गया है।

**Q: मैं Aspose.BarCode को अपने जावा प्रोजेक्ट में कैसे इंटीग्रेट करूँ?**  
A: Aspose.BarCode for Java लाइब्रेरी डाउनलोड पेज से JAR डाउनलोड करें, उसे अपने प्रोजेक्ट की क्लासपाथ में जोड़ें, और “Import namespaces” सेक्शन में दिखाए अनुसार नेमस्पेस आयात करें।

**Q: क्या मैं Aspोसे.BarCode को कमर्शियल एप्लिकेशन्स में उपयोग कर सकता हूँ?**  
A: हाँ। ट्रायल लिमिटेशन्स हटाने और पूर्ण प्रोडक्शन सपोर्ट पाने के लिए Aspose.BarCode लाइसेंस पेज से लाइसेंस खरीदें।

**Q: क्या Aspose.BarCode के लिए ट्रायल विकल्प उपलब्ध हैं?**  
A: बिल्कुल। Aspose.BarCode फ्री ट्रायल डाउनलोड पेज से एक फ्री ट्रायल लाइसेंस उपलब्ध है, जो आपको मूल्यांकन के लिए पूरी API एक्सेस देता है।

**Q: प्रिंटिंग के लिए हाई‑रेज़ोल्यूशन QR कोड कैसे जनरेट करूँ?**  
A: `BarcodeGenerator` पर `setResolutionDpi` प्रॉपर्टी सेट करें, फिर `generateBarCodeImage()` कॉल करें, और परिणाम को PNG जैसे लॉसलेस फ़ॉर्मेट में सहेजें।

**Q: यदि संयुक्त छवि कट गई दिखे तो मुझे क्या करना चाहिए?**  
A: सुनिश्चित करें कि `offset` और कैनवास साइज की गणना सभी बारकोड ऊँचाइयों को सही ढंग से शामिल करती है; कैनवास की ऊँचाई बढ़ाने या व्यक्तिगत बारकोड साइज घटाने से अधिकांश ट्रंकेशन समस्याएँ हल हो जाती हैं।

## संबंधित लेख

- [जावा में बारकोड इमेज कैसे बनाएं – Aspose के साथ बॉर्डर जोड़ें](/barcode/java/image-manipulation/adding-borders-barcode-image/)
- [जावा में बारकोड जनरेट करें: Aspose.BarCode के साथ स्ट्रीम्स में सेव करें](/barcode/java/advanced-settings-and-optimization/saving-barcode-image-streams/)
- [जावा में बारकोड जनरेट करें और Aspose के साथ प्रिंट करें](/barcode/java/barcode-rendering-techniques/rendering-barcode-printer/)

**अंतिम अद्यतन:** 2026-12-19  
**परीक्षित संस्करण:** Aspose.BarCode for Java 24.11  
**लेखक:** Aspose

```java
File outputfile = new File(dataDir + "output.png");
ImageIO.write(resultBitmap, "png", outputfile);
```

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}